# Getting started

Slabvolt is pre-alpha: there are no released binaries yet. You build it from the [source repository](https://github.com/slabvolt/slabvolt). This page covers what works today. You can open any circuit file in the desktop app with **Open circuit...**, but creating or saving a new schematic there is still planned; see [Your first schematic](https://github.com/slabvolt/slabvolt/blob/main/docs/src/guide/first-schematic.md) for the planned workflow and a "what works today" table.

## Prerequisites

- **Rust 1.95 or newer** (edition 2024; egui 0.38 needs 1.95). The repo's [`rust-toolchain.toml`](https://github.com/slabvolt/slabvolt/blob/main/rust-toolchain.toml) selects the stable toolchain with `rustfmt`, `clippy` and the `wasm32-unknown-unknown` target.
- On Windows, build from a shell with the **MSVC Build Tools** environment loaded. Details for that are in [`AGENTS.md`](https://github.com/slabvolt/slabvolt/blob/main/AGENTS.md) section 9. Do not switch to the GNU toolchain to avoid this.
- A clone of the repository:

```sh
git clone https://github.com/slabvolt/slabvolt.git
cd slabvolt
```

Optional tools, only when you need them:

- The ESP32-C3 **boot ROM and espflash bootloader**, for ROM-booted firmware and those tests (see below). Never committed in the repo.
- **zig 0.17.1** (`pip install ziglang==0.17.1`) only if you rebuild the assembly test firmware under `firmware/`.
- **espflash 4.7.0** only if you rebuild the esp-hal firmware images.
- **cargo-deny** for local licence checks (`cargo deny check`); CI always runs it.
- **ngspice** only as an external program if you regenerate analog golden data. Slabvolt does not link, vendor or ship ngspice.

## Build and check

From the repository root:

```sh
cargo check --workspace
cargo test --workspace
cargo run -p slabvolt-cli -- --version
```

The CLI crate is `slabvolt-cli`; the binary name is `slabvolt`. Until you install it, invoke it with `cargo run -p slabvolt-cli -- <command>` (add `--release` for a faster binary).

Useful checks from the [README](https://github.com/slabvolt/slabvolt/blob/main/README.md#quickstart):

```sh
cargo run -p slabvolt-cli -- run crates/slabvolt-analog/tests/circuits/rc_step.cir --out rc.csv
cargo run -p slabvolt-cli -- circuit check circuits/
cargo run -p slabvolt-cli -- validate-parts parts/
cargo run -p slabvolt-cli -- bom circuits/demos/dimmer.circuit.toml --out bom.csv
cargo test -p slabvolt-soc-esp32c3
```

`cargo test -p slabvolt-soc-esp32c3` runs the blinky, timer-interrupt, XIP and button firmware on the ESP32-C3 model. Tests that need the real ROM skip if it has not been fetched.

Contributor checks (`cargo fmt`, clippy, the full test suite) are listed on [[Contributing]].

## The desktop app (`gui` feature)

The windowed app lives in `slabvolt-app` and needs the `gui` feature:

```sh
cargo run -p slabvolt-app --features gui
```

Or, for a release build, which is quicker to run once it is compiled:

```sh
cargo run --release -p slabvolt-app --features gui
```

The app opens straight to the demo picker. The startup animation (the EILIi load screen) is switched off for now (`slabvolt_ui::splash::ENABLED` is `false`) until a new Slabvolt animation replaces it. The picker has nine built-in demos: the LED blink, potentiometer dimmer, LED fade, push button (poll and irq), four NE555 circuits (astable, monostable, PWM dimmer and the ESP32-C3 555 clock), all run from the embedded files in [`circuits/demos/`](https://github.com/slabvolt/slabvolt/tree/main/circuits/demos).

To open another circuit file, choose **Open circuit...** in the header and pick a `.circuit.toml` file. Slabvolt reads the file where it is, looks for a `parts` folder beside it or up to five folders above it, and finds the firmware the file names relative to the file. **Recent** lists the last eight opened files. See [[Circuits-and-Firmware]].

Useful in-app controls (from the README):

- Press `~`, or click the status strip, for the log console (filters, pause, export). Click an entry to see the circuit at that moment; **Live** or Esc returns.
- Tick **Current flow** in the header for voltage-tinted wires with moving current dots (hover a wire for V and I).

Classic is the default look; an optional Cyber-brutalist theme and a Dashboard layout are available in the header.

## Fetching the ESP32-C3 ROM (legally, without committing blobs)

Some firmware, and the tests that boot it, need Espressif's **mask ROM** and the **ESP-IDF second-stage bootloader** that espflash ships for the ESP32-C3.

- The ROM code is Espressif's and **is not open source**. It is **never committed** to the Slabvolt repository.
- The official helper scripts download a **pinned release**, check its **SHA-256**, and unpack it outside `target/` (build caches restore `target/`):
  - [`scripts/fetch-esp-rom-elfs.sh`](https://github.com/slabvolt/slabvolt/blob/main/scripts/fetch-esp-rom-elfs.sh)
  - [`scripts/fetch-esp-rom-elfs.ps1`](https://github.com/slabvolt/slabvolt/blob/main/scripts/fetch-esp-rom-elfs.ps1) on Windows
- The ROM tarball comes from the official [espressif/esp-rom-elfs](https://github.com/espressif/esp-rom-elfs) releases (Apache-2.0 tarball packaging). The bootloader is the pinned file from the [espflash](https://github.com/esp-rs/espflash) repository (Espressif's code, Apache-2.0, built from ESP-IDF). Both checksums are pinned in the scripts and in the SoC crate.

```sh
scripts/fetch-esp-rom-elfs.sh         # Unix
# or, on Windows:
# .\scripts\fetch-esp-rom-elfs.ps1
```

By default the files land in `<repo>/.cache/esp-rom-elfs/<release>` (the release folder is currently `20260528`). You can point `OF_ESP_ROM_DIR` at another directory instead. In CI the scripts also honour `RUNNER_TEMP`. The tests and `slabvolt run` look in those same places.

Which demos need this:

- **LED blink** (`boot = "direct"`) and the **NE555** circuits (no microcontroller) do not need the ROM.
- **Dimmer**, **fade**, **button** and **button-irq** boot through the real ROM and the fetched bootloader, so fetch the ROM first.
- The ESP32-C3 **555 clock** uses direct boot and does not need the ROM.

After fetching, you can also run:

```sh
cargo test -p slabvolt-soc-esp32c3 --test rom_boot --test esp_hal_blinky
```

Do not add the downloaded ROM or bootloader blobs to git.

## Running demos headless

From [`circuits/README.md`](https://github.com/slabvolt/slabvolt/blob/main/circuits/README.md):

```sh
cargo run -p slabvolt-cli -- run circuits/demos/blink.circuit.toml --until 3ms --uart
cargo run -p slabvolt-cli -- run circuits/demos/dimmer.circuit.toml --until 20ms --out dimmer.csv
```

`--uart` prints the MCU's UART0 text. `--until` and `--step` accept times such as `10ms` or `250us` (defaults: 10 ms and 10 µs). `--log FILE.csv` or `--log FILE.vcd` records the file's probes and instruments. ROM-booted files need the fetched ROM, as above.

Example SPICE netlists checked against ngspice live in `crates/slabvolt-analog/tests/circuits/` (for example `led_dc.cir`, `rc_step.cir`, `mvp_board.cir`):

```sh
cargo run -p slabvolt-cli -- run crates/slabvolt-analog/tests/circuits/rc_step.cir --out rc.csv --vcd waves.vcd
```

A netlist cannot contain an ESP32-C3 or firmware; use a circuit file for that.

## Next

- [[Parts-and-BOM]]: the library and exporting a BOM.
- [[Circuits-and-Firmware]]: the circuit file format and firmware references.
- [[Simulation-Accuracy]]: why the default solver method is TR-BDF2.
- [[FAQ]]
