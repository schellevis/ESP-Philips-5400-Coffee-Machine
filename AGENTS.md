# Repository agent guide

This file provides guidance to coding agents working in this repository. Keep
`AGENTS.md` and `CLAUDE.md` byte-for-byte identical.

## What this is

This is an **ESPHome external component** that turns an ESP32 into a
man-in-the-middle controller for a Philips Series 5400 espresso machine. The
ESP32 is wired between the display panel and the mainboard, on the two UART
buses that normally connect them directly. It transparently relays traffic,
parses machine status, and injects brew commands so Home Assistant can monitor
the machine and start drinks remotely.

There is no standalone firmware project in this repository. ESPHome compiles
`components/philips_series_5400/` together with a user YAML configuration into
an ESP32 firmware image.

## Repository layout

- `components/philips_series_5400/` contains the external component.
  `__init__.py` defines the ESPHome schema and code generation; the `.h` and
  `.cpp` files contain the runtime implementation.
- `Config/ESPHome/` contains four user-facing example configurations. `-en`
  and `-ru` select English/Russian labels; `-servo` variants add an MG90S servo
  and automatic spout-water drainage.
- `Config/Home Assistant/` contains Home Assistant templates, groups, and
  scripts. These files are not compiled into the ESP32 firmware.
- `Protocol/` contains reverse-engineered packet tables and captures.
- `Documentation/`, `Image/`, `Schemes/`, and `3D Model/` contain service
  manuals, wiring diagrams, photographs, and printable parts. They are
  reference material rather than firmware source.
- `README.md` is Russian and `README_EN.md` is English. They are the end-user
  wiring, installation, and usage guides and should remain functionally in
  sync.

## Safety and scope

This code controls a mains-powered appliance that heats water and can start a
drink without somebody touching the machine. Treat upload and real-hardware
testing as state-changing operations.

- Use `esphome config` and `esphome compile` for normal validation.
- Do **not** use `esphome run`, OTA upload, serial upload, or send live packets
  unless the user explicitly asks for it and the target hardware is known.
- Do not test speculative recipes or counter changes on a machine casually.
  Broken packet-counter handling can fault the machine or interrupt brewing.
- Never place Wi-Fi credentials or other secrets in tracked files. The example
  configurations require `wifi_ssid`, `wifi_password`, and `ap_esp_password`,
  while `secrets.yaml` is not currently ignored by `.gitignore`; always check
  `git status` before finishing.

## Build and validation

The supported target is ESP32 with the **Arduino** framework. Both UARTs must
be 115200 baud, 8 data bits, no parity, and 1 stop bit. The current code and all
four examples were tested with ESPHome 2026.5.3 and Arduino core 3.x.

From the repository root, after providing local test secrets:

```bash
esphome config  Config/ESPHome/coffee-philips-5400-en.yaml
esphome compile Config/ESPHome/coffee-philips-5400-en.yaml
```

The checked-in examples use a Git `external_components` source, so those
commands otherwise fetch the remote component rather than test working-tree
changes. For a YAML file that remains in `Config/ESPHome/`, use this source:

```yaml
external_components:
  - source:
      type: local
      path: ../../components
    components: [philips_series_5400]
```

Local paths are resolved relative to the YAML file, not the shell's current
working directory. An absolute path is also acceptable for a temporary local
test. Do not leave machine-specific absolute paths or test credentials in the
examples.

There is no unit-test suite or CI workflow. For component/schema changes,
validate all four example configurations and compile at least a representative
non-servo configuration; compile a servo variant too when shared configuration
or ESPHome compatibility changes. Final protocol verification requires real
hardware and should be reported as unverified when it was not performed.

## UART proxy and wire framing

`PhilipsSeries5400::loop()` contains two independent proxies:

- `display_uart_` is read and forwarded toward `mainboard_uart_`.
- `mainboard_uart_` is read and forwarded toward `display_uart_`.

A wire frame is:

```text
AA AA AA | type counter data_length ...data | CRC32 (4 bytes) | 55
```

In the complete framed buffer, index `3` is the packet type, index `4` is the
counter, and index `5` is the number of data bytes following the three-byte
payload header. It is not the length of the complete payload. The expected
wire-frame length is therefore `buffer[5] + 11`.

The receive paths currently use fixed buffers:

- display to mainboard: `BUFFER_BOARD_SIZE == 23`
- mainboard to display: `BUFFER_DISPL_SIZE == 40`

Overflow resets packet accumulation. If a new protocol packet can be larger,
review these limits before adding parsing for it. Framing is intentionally
simple: incoming CRC values and CRC byte order are **not validated**. A packet
is accepted after the preamble/length/postamble conditions match. Unhandled
packets are forwarded with their original framing and CRC.

Parsing uses `buffer + 3`, skipping the preamble. `send_packet_main()` and
`send_packet_displ()` take an **unframed payload**, then add the preamble, a
newly calculated CRC, and the `0x55` postamble.

CRC32 uses polynomial `0x04c11db7` with input/output bit reversal through the
`BitReverse` table (`start_crc`, `add_crc`, and `calc_crc`). Intercepted packets
whose counters are rewritten must always be re-CRC'd.

## Packet types and counters

The first unframed payload byte identifies the packet:

- `0x90`, `0x91`, and `0x93` are display-to-mainboard recipe and brew-progress
  packets.
- Other `0x9X` packets follow the same display-to-mainboard counter path.
- `0xFF` is the related mainboard acknowledgement sent toward the display.
- `0xB0` carries machine status; `0xB5` is interpreted for error/status codes.
- All other `0xBX` packets, not only `0xBA`, are published through `BA_msg`
  when that sensor exists.
- `0xFE` represents power-on/off traffic and resets the display-side counters.

Counter rewriting is the most fragile part of the component. The ESP relays
display packets and injects its own packets, so each side must see a consistent
monotonic sequence. `send_packet_9X()` and `send_packet_FF()` rewrite bytes in
place using `main_cnt`, `disp_cnt`, `old_disp_cnt`, and several function-static
counters. Read the reverse-engineering material in `Protocol/` and understand
the complete handshake before changing this logic.

The component is effectively **single-instance only**. CRC state, the recipe
buffer, packet counters, and several parser/state-machine variables are global
or function-static and are shared by every hypothetical instance.

## Brew injection

Pressing the component start button, or calling `prepare()` with a raw recipe,
sets `coffe_route` to `1`. `loop()` advances it through steps 1-9, waiting at
least 12 ms between packets and at least one second after the previous drink
finished. The injected sequence is:

```text
93, 90 recipe, 91, 93, 90 recipe, 91, 93, 90 recipe, 91
```

In other words, the `93 / recipe / 91` triple is sent three times. The current
counter values for all three packet types are captured when step 1 starts.
Completion of a panel-started drink is inferred from the observed `0x91`
packet, and the injected route is blocked while `coffee_ready` is false.

The public methods used from YAML lambdas have strict contracts:

- `prepare(uint8_t *data)` unconditionally copies exactly **10 recipe bytes**;
  it has no length argument or bounds check.
- `send_packet_main(data, size)` and `send_packet_displ(data, size)` expect an
  unframed payload. Supplying `AA AA AA`, a CRC, or `55` would double-frame it.
- `send_packet_main()` bypasses the `0x9X` counter-rewrite helper. The example
  uses it directly only for the three-byte `FE 00 00` power command.

## Recipe encoding

`CoffePattern[14][4]` maps protocol identifiers and the maximum cup-option
index for each drink. Its row indexes must match `OPTIONS_PRODUCT` in
`__init__.py`. Protocol enum indexes also give meaning to `OPTIONS_STERENGTH`
(four entries) and `OPTIONS_CUPS` (three entries).

Translated/custom `options` may change labels only. Preserve their exact
length and order:

- products: 14 entries
- strength/grind: 4 entries
- cups: 3 entries

The schema currently validates only that an options list is non-empty, so a
short or reordered list may validate but produce incorrect recipes or missing
display text. Keep `CoffePattern`, all three option arrays, and translated YAML
lists synchronized.

`coffee_build()` creates the ten recipe bytes from product, strength/grind,
cups, coffee volume, and milk volume. Americano stores a fixed 40 ml coffee
portion plus the configured drink/water volume in bytes normally used for the
second liquid. Milk foam and hot water force the protocol's `Ground` strength
value and do not use the configured milk-volume field.

`coffee_decode()` recognizes a recipe by bytes 0, 3, and 4. It is not a strict
inverse for Americano: the displayed volume is the fixed 40 ml coffee portion
plus the value stored in the second-liquid bytes.

## ESPHome entities and configuration

The entity pipeline is `CONFIG_SCHEMA` in `__init__.py` -> `to_code()` -> the
setters/register methods in the header -> runtime publication in the C++ file.
Configuration keys such as `Coffee_volume`, `Milk_volume`, `Display_product`,
`Strength_select`, `Cups_select`, `Product_select`, and `Start_key` are
case-sensitive public API. Do not rename them without migrating all examples
and documenting the breaking change.

The component can expose:

- a numeric `state_sensor`, whose integer values are translated by YAML
  lambdas into Home Assistant-facing state entities;
- `B0_msg`, `B5_msg`, `BA_msg`, `90_msg`, `91_msg`, and `93_msg` text sensors;
- the decoded `Display_product` text sensor;
- coffee/milk numbers, product/strength/cups selects, and a start button.

The debug sensor formats are asymmetric and existing consumers may depend on
that: incoming `B0`/`B5`/other-`BX` sensors receive the complete framed packet,
while `90`/`91`/`93` sensors receive the unframed payload beginning with the
packet type.

`pubStat()` ignores status 0 and suppresses consecutive duplicates. If no
protocol traffic is seen for 15 seconds, `loop()` publishes status 2 (off).
Status meanings are shared with the `state_sensor` lambda in **all four**
ESPHome YAML files.

Known current mismatch: C++ publishes status `37` for a `B5` packet whose byte
10 is `0x01`, but none of the four example lambdas handles `x == 37`. Do not
assume the current YAML mapping is exhaustive; either add a deliberate mapping
when the meaning is known or preserve and document the unknown status.

## Persistence and debugging

Top-level `philips_series_5400.restore_value: true` enables persistence of
coffee volume, milk volume, grind, cups, and product via an
`ESPPreferenceObject`. `loop()` checks for changes roughly once per second;
this is periodic throttling, not a true debounce. Restored number values and
select indexes are validated against the configured entities.

The nested `value` and `restore_value` options accepted under `Coffee_volume`
and `Milk_volume` are currently not consumed by `to_code()`. Until that code is
changed, top-level `restore_value` is the switch that controls the component's
flash persistence, and an unrestored number falls back to its configured
minimum rather than the schema's nominal `value: 100`.

There are two distinct debug mechanisms:

- YAML `debug: true` calls `coffee_build()` whenever a drink parameter changes
  and publishes the resulting recipe to `90_msg`; it does not start brewing.
- Compile-time `NEED_LOG` in the C++ file logs raw relayed packets. It is
  disabled by default and is independent of YAML `debug`.

## Cross-file conventions

- Match the language and style of surrounding comments. Runtime C++ comments
  are predominantly Russian; English/Russian example YAML comments follow
  their respective file language.
- Keep the four ESPHome examples functionally synchronized. Shared component,
  status, recipe, relay, and entity changes normally belong in English,
  Russian, servo, and non-servo variants; servo-only behavior belongs only in
  the two servo variants.
- The example pin contract is display UART RX/TX GPIO16/GPIO17, mainboard UART
  RX/TX GPIO14/GPIO5, relay GPIO26, and servo GPIO27. Pin changes require
  checking the wiring documentation and every affected example.
- The logger's serial baud rate is deliberately disabled so it does not claim
  a UART used by the machine. Do not enable serial logging casually.
- Home Assistant YAML hard-codes generated entity IDs. Renaming ESPHome entity
  names can therefore require coordinated edits under `Config/Home Assistant/`
  and in README dashboard examples.
- The web server is intentionally disabled because the coffee machine can cut
  ESP power abruptly. Do not re-enable it casually.
- Preserve unrelated user changes and do not modify binary protocol/reference
  assets merely to reformat them.
