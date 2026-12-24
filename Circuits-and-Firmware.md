# Circuits and firmware

A **circuit file** (`*.circuit.toml`) describes a circuit for both the simulation and the schematic: placed parts with typed parameters, firmware by path and SHA-256, nets in router order, per-instance schematic geometry, keepouts and probes. The format is [RFC 0003](https://github.com/slabvolt/slabvolt/blob/main/rfcs/0003-circuit-file.md), `format = 1`.

The files shipped with the project live in [`circuits/demos/`](https://github.com/slabvolt/slabvolt/tree/main/circuits/demos) and are documented in [`circuits/README.md`](https://github.com/slabvolt/slabvolt/blob/main/circuits/README.md). There are nine built-in demos, and the desktop app draws and runs them from those files (its path since engine phase E4d). `slabvolt-circuit` loads and builds circuit files, and the format itself lives in `slabvolt-circuit-format`. Circuit files are CC-BY-SA-4.0 ([`circuits/LICENSE.md`](https://github.com/slabvolt/slabvolt/blob/main/circuits/LICENSE.md)).

## What is in a file

A typical file has:

- `format = 1`
- `[circuit]`: display `name`, `ground` (default `gnd`), optional `description`
- `[sim]`: solver and kernel settings (optional; defaults apply if omitted)
- `[[component]]`: each placed part: `ref`, `part` (library id), optional `at`, `params`, `seed`, `firmware`, `nc`, and schematic geometry
- `[[symbol]]`: schematic-only marks such as ground
- `[[net]]`: nets in router order, with `name`, optional `label`, `kind` (`signal`, `power` or `ground`), and `pins` as `REF.PIN`
- `[[probe]]` and `[[instrument]]`: optional measurement points and instruments (scope, meters, logic analyser, UART console)

[`circuits/demos/blink.circuit.toml`](https://github.com/slabvolt/slabvolt/blob/main/circuits/demos/blink.circuit.toml) is a short example: an ESP32-C3, a 330 Ω resistor, a red 0603 LED, and the bench PSU.

A pin left open on purpose (a datasheet NC pin, or an unused output) goes in the component's `nc` list, for example `nc = ["3Y", "4Y"]`, instead of on a net. Each sits on its own node with a 1 TΩ tie to ground. Supply pins cannot be no-connect, and an `nc` pin cannot also be on a net.

`fmt` does not keep comments; put anything worth keeping in a `description` or `note` field.

## `[sim]` options

`[sim]` is defined in `crates/slabvolt-circuit-format` ([`format.rs`](https://github.com/slabvolt/slabvolt/blob/main/crates/slabvolt-circuit-format/src/format.rs)). Unknown fields are rejected. The fields are:

| Field | Meaning | Default |
| --- | --- | --- |
| `quantum_us` | Kernel quantum, in microseconds | `50` |
| `max_step` | Analog maximum step, in seconds | `5e-6` |
| `method` | Integration method: `"trbdf2"`, `"trapezoidal"` or `"gear2"` | `"trbdf2"` |
| `corner` | Parameter corner: `"typ"`, `"min"` or `"max"` | `"typ"` |
| `temperature_c` | Ambient temperature in °C; omit to keep the solver default | unset |
| `seed` | Base seed; per-component seeds default to this | `0` |
| `uic` | If `true`, start from initial conditions instead of a DC operating point: every net at 0 V unless listed in `ic`, supplies applied at t = 0 | `false` |
| `ic` | Net voltages at t = 0 when `uic` is set (a table of net name to volts) | empty |

`uic = true` is required for circuits that have no DC operating point, such as a 555 astable. The NE555 demo files use it.

The default integration method is **TR-BDF2**. It is L-stable (it does not leave the trapezoidal ringing that used to show up as a fake microamp gap on the LED supply) and keeps edge timing accurate. Trapezoidal is the SPICE default and is still available for point-by-point comparisons. Gear-2 is L-stable but delays fast edges at default tolerances. A short explanation, with links to the diagrams and measurements, is on [[Simulation-Accuracy]]. In a file:

```toml
[sim]
method = "trbdf2"        # the default; may be omitted
# method = "trapezoidal" # SPICE's default; rings on stiff parts
# method = "gear2"       # L-stable, edges late at default tolerances
max_step = 5e-6
```

## Check, format and run

```sh
cargo run -p slabvolt-cli -- circuit check circuits
cargo run -p slabvolt-cli -- circuit fmt --check circuits
cargo run -p slabvolt-cli -- circuit fmt circuits
cargo run -p slabvolt-cli -- circuit fmt --update-hashes FILE
```

`circuit check` parses every `*.circuit.toml` under the paths you give and reports structural, parts-library, firmware-hash and signal problems as `file:line:column: message`. `circuit fmt` rewrites files in canonical form; `--check` only reports files that would change; `--update-hashes` recomputes firmware SHA-256 values after you changed an image on purpose. All of these accept `--parts DIR`.

Run a file headless:

```sh
cargo run -p slabvolt-cli -- run circuits/demos/blink.circuit.toml --until 3ms --uart
cargo run -p slabvolt-cli -- run circuits/demos/dimmer.circuit.toml --until 20ms --out dimmer.csv
cargo run -p slabvolt-cli -- run circuits/demos/blink.circuit.toml --log led.csv
```

Options for a circuit file: `--until` (default 10 ms), `--step` (default 10 µs), `--out FILE.csv`, `--vcd FILE.vcd`, `--log FILE.csv` or `--log FILE.vcd`, `--uart`, `--parts DIR`. Times look like `10ms`, `250us` or `1e-3`. `--uart` prints UART0 text. `--log` records the file's probes and instruments. ROM-booted firmware needs the fetched ESP32-C3 ROM; see [[Getting-Started]].

The desktop app runs the nine built-in demos, and **Open circuit...** in the header opens any other `.circuit.toml` from disk. You can write a new board as a circuit file by starting from a copy of one in `circuits/demos/`, check it with `slabvolt circuit check`, and run it with `slabvolt run` or open it in the app. Starting a new schematic in the app is not available yet; that is the P3 Editor (0.2) work.

## Loading firmware

Firmware is referenced from an MCU component by **path and hash, never by embedding the bytes** in the circuit file.

```toml
[component.firmware]
app = "../../firmware/esp32c3-blink-1hz/blink_1hz.elf"
app_sha256 = "…"           # lower-case hex SHA-256 of app
boot = "direct"            # or "rom"
# partitions = "../../firmware/…/partitions.bin"   # required for boot = "rom"
# partitions_sha256 = "…"
# ready_text = "ohmforge esp-hal pot dimmer\n"     # optional; boot is complete once UART0 prints this
```

- `app` is relative to the circuit file, with `/` separators. Use an **ELF** for `boot = "direct"`, and a flash **`.bin`** for `boot = "rom"`.
- `boot = "direct"` loads the ELF straight onto the model (the 1 Hz blink demo and the 555 clock work this way).
- `boot = "rom"` boots through Espressif's real mask ROM and the ESP-IDF second-stage bootloader. Those blobs are fetched, never committed; see [[Getting-Started]]. The dimmer, fade, button and button-irq demos use this path, with `partitions` and `partitions_sha256`.
- The esp-hal firmware still prints `ohmforge` in its UART banners, and the demo files match that text in `ready_text`. The banners keep the old name until the firmware is rebuilt with zig 0.17.1.

Test firmware that ships in the repo is documented in [`firmware/README.md`](https://github.com/slabvolt/slabvolt/blob/main/firmware/README.md). In short:

| Kind | Examples | Notes |
| --- | --- | --- |
| Bare-metal assembly | `esp32c3-blink-1hz`, `esp32c3-clock-counter`, `esp32c3-xip-blinky`, and several SoC tests | Source, linker script, `build.sh` and the built ELF are committed (a few KB) so tests need no RISC-V toolchain. Rebuild with zig 0.17.1. |
| Unmodified **esp-hal** 1.2.2 | blinky, button poll/irq, pot dimmer, LED fade | Built with cargo and espflash 4.7.0. Committed `partitions.bin` and app `.bin` files; the bootloader is fetched. |
| **ESP-IDF** v5.3.2 | `esp32c3-idf-blinky` | Built with `idf.py` (or the `espressif/idf:v5.3.2` Docker image); committed `partitions.bin` and `app.bin`. |
| Unmodified **esp-hal** I²C | `esp32c3-esp-hal-i2c` (BME280 and 24LC02B apps) | Used by the I²C work on `main`. |

**Arduino-ESP32** counterparts of the MVP demos (button, dimmer, fade, and further ESP-IDF apps) are still open ([#60](https://github.com/slabvolt/slabvolt/issues/60), design: [`docs/design/arduino-idf-mvp-demos.md`](https://github.com/slabvolt/slabvolt/blob/main/docs/design/arduino-idf-mvp-demos.md)). **MicroPython** on the ESP32-C3 is scheduled in P4. Loading firmware from VS Code or the Arduino IDE as if Slabvolt were a real board is planned for P3b and P4 ([`docs/design/editor-integration.md`](https://github.com/slabvolt/slabvolt/blob/main/docs/design/editor-integration.md)).

Third-party binaries are never committed. If you change committed firmware under `firmware/`, rebuild it with that folder's `build.sh` and commit the source and the rebuilt image together; CI checks the committed files rebuild byte for byte.

## SPICE netlists

`slabvolt run` also runs a **SPICE netlist** (`.cir`):

```sh
cargo run -p slabvolt-cli -- run crates/slabvolt-analog/tests/circuits/rc_step.cir --out rc.csv --vcd waves.vcd
```

It runs every analysis in the deck (`.op`, `.dc` including nested sweeps, `.ac`, `.tran`). Operating points print as a table; sweeps and transients go to `--out` (or standard output) as CSV, and optionally to `--vcd`. `.ac` results are CSV with magnitude and phase (degrees).

This **runs** the deck in Slabvolt's solver. It does not convert the deck into a `*.circuit.toml` file, and a netlist cannot include an ESP32-C3 or firmware.

For a SPICE deck, `.options method=trbdf2` (or `tr-bdf2`) selects TR-BDF2; `method=gear` or `method=trap` select the others. **Without** that option, `slabvolt run` on a netlist stays trapezoidal, as in SPICE. Circuit files default to TR-BDF2 instead.

A licence-recorded import of public unencrypted `.model` / `.subckt` / `.lib` files, a refusal of encrypted models, and a planned part-creator SPICE import are described in [`docs/design/model-and-waveform-interop.md`](https://github.com/slabvolt/slabvolt/blob/main/docs/design/model-and-waveform-interop.md) and [`docs/design/part-creator/spice-import.md`](https://github.com/slabvolt/slabvolt/blob/main/docs/design/part-creator/spice-import.md). Those import tools are not a shipping CLI command yet.
