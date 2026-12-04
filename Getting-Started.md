# Getting started

Ohmforge is pre-alpha: there are no released binaries yet. You build it from the [source repository](https://github.com/sjnorval/Ohmforge). This page covers what works today. Creating or saving a new schematic in the desktop app, and opening an arbitrary circuit file there, are still planned; see [Your first schematic](https://github.com/sjnorval/Ohmforge/blob/main/docs/src/guide/first-schematic.md) for the planned workflow and a “what works today” table.

## Prerequisites

- **Rust 1.95 or newer** (edition 2024; egui 0.37 needs 1.95). The repo's [`rust-toolchain.toml`](https://github.com/sjnorval/Ohmforge/blob/main/rust-toolchain.toml) selects the stable toolchain with `rustfmt`, `clippy` and the `wasm32-unknown-unknown` target.
- On Windows, build from a shell with the **MSVC Build Tools** environment loaded. Details for that are in [`AGENTS.md`](https://github.com/sjnorval/Ohmforge/blob/main/AGENTS.md) section 9. Do not switch to the GNU toolchain to dodge this.
- A clone of the repository:

```sh
git clone https://github.com/sjnorval/Ohmforge.git
cd Ohmforge
```

Optional tools, only when you need them:

- The ESP32-C3 **boot ROM and espflash bootloader**, for ROM-booted firmware and those tests (see below). Never committed in the repo.
- **zig 0.17.1** (`pip install ziglang==0.17.1`) only if you rebuild the assembly test firmware under `firmware/`.
- **espflash 4.7.0** only if you rebuild the esp-hal firmware images.
- **cargo-deny** for local licence checks (`cargo deny check`); CI always runs it.
- **ngspice** only as an external program if you regenerate analog golden data. Ohmforge does not link, vendor or ship ngspice.

## Build and check

From the repository root:

```sh
cargo check --workspace
cargo test --workspace
cargo run -p of-cli -- --version
```

The CLI crate is `of-cli`; the binary name is `ohmforge`. Until you install it, invoke it with `cargo run -p of-cli -- <command>` (add `--release` for a faster binary).

Useful checks from the [README](https://github.com/sjnorval/Ohmforge/blob/main/README.md#building):

```sh
cargo run -p of-cli -- run crates/of-analog/tests/circuits/rc_step.cir --out rc.csv
cargo run -p of-cli -- circuit check circuits/
cargo run -p of-cli -- validate-parts parts/
cargo run -p of-cli -- bom dimmer --out bom.csv
cargo test -p of-soc-esp32c3
```

`cargo test -p of-soc-esp32c3` runs the blinky, timer-interrupt, XIP and button firmware on the ESP32-C3 model. Tests that need the real ROM skip if it has not been fetched.

Contributor checks (`cargo fmt`, clippy, the full test suite) are listed on [[Contributing]].

## The desktop app (`gui` feature)

The windowed app lives in `of-app` and needs the `gui` feature:

```sh
cargo run -p of-app --features gui
```

Or, for a release build (recommended once you are using the demos rather than compiling often):

```sh
cargo run --release -p of-app --features gui
```

That opens the load screen, then a live demo picker. The demos on the picker are the LED blink, potentiometer dimmer, LED fade, push-button (poll and irq), NE555 circuits, and the ESP32-C3 555 clock counter, all run from the embedded files in [`circuits/demos/`](https://github.com/sjnorval/Ohmforge/tree/main/circuits/demos).

Useful options and in-app controls (from the README):

- Skip the load screen for this run with `--no-splash`, or set `OF_NO_SPLASH=1`. Uncheck **Show startup animation** in the app to persist that preference.
- Press `~`, or click the status strip, for the log console (filters, pause, export). Click an entry to see the circuit at that moment; **Live** or Esc returns.
- Tick **Current flow** in the header for voltage-tinted wires with moving current dots (hover a wire for V and I).

Classic is the default look; an optional Cyber-brutalist theme and a Dashboard layout are available in the header.

The app shows only those built-in demos. New boards with firmware can be written as a circuit file by hand and run with the CLI; see [[Circuits-and-Firmware]].

## Fetching the ESP32-C3 ROM (legally, without committing blobs)

Some firmware, and the tests that boot it, need Espressif's **mask ROM** and the **ESP-IDF second-stage bootloader** that espflash ships for the ESP32-C3.

- The ROM code is Espressif's and **is not open source**. It is **never committed** to the Ohmforge repository.
- The official helper scripts download a **pinned release**, check its **SHA-256**, and unpack it outside `target/` (build caches restore `target/`):
  - [`scripts/fetch-esp-rom-elfs.sh`](https://github.com/sjnorval/Ohmforge/blob/main/scripts/fetch-esp-rom-elfs.sh)
  - [`scripts/fetch-esp-rom-elfs.ps1`](https://github.com/sjnorval/Ohmforge/blob/main/scripts/fetch-esp-rom-elfs.ps1) on Windows
- The ROM tarball comes from the official [espressif/esp-rom-elfs](https://github.com/espressif/esp-rom-elfs) releases (Apache-2.0 tarball packaging). The bootloader is the pinned file from the [espflash](https://github.com/esp-rs/espflash) repository (Espressif's code, Apache-2.0, built from ESP-IDF). Both checksums are pinned in the scripts and in the SoC crate.

```sh
scripts/fetch-esp-rom-elfs.sh         # Unix
# or, on Windows:
# .\scripts\fetch-esp-rom-elfs.ps1
```

By default the files land in `<repo>/.cache/esp-rom-elfs/<release>` (the release folder is currently `20260528`). You can point `OF_ESP_ROM_DIR` at another directory instead. In CI the scripts also honour `RUNNER_TEMP`. The tests and `ohmforge run` look in those same places.

Which demos need this:

- **LED blink** (`boot = "direct"`) and the **NE555** circuits (no microcontroller) do not need the ROM.
- **Dimmer**, **fade**, **button** and **button-irq** boot through the real ROM and the fetched bootloader, so fetch the ROM first.
- The ESP32-C3 **555 clock counter** uses direct boot and does not need the ROM.

After fetching, you can also run:

```sh
cargo test -p of-soc-esp32c3 --test rom_boot --test esp_hal_blinky
```

Do not add the downloaded ROM or bootloader blobs to git.

## Running demos headless

From [`circuits/README.md`](https://github.com/sjnorval/Ohmforge/blob/main/circuits/README.md):

```sh
cargo run -p of-cli -- run circuits/demos/blink.circuit.toml --until 3ms --uart
cargo run -p of-cli -- run circuits/demos/dimmer.circuit.toml --until 20ms --out dimmer.csv
```

`--uart` prints the MCU's UART0 text. `--until` and `--step` accept times such as `10ms` or `250us` (defaults: 10 ms and 10 µs). `--log FILE.csv` or `--log FILE.vcd` records the file's probes and instruments. ROM-booted files need the fetched ROM, as above.

Example SPICE netlists checked against ngspice live in `crates/of-analog/tests/circuits/` (for example `led_dc.cir`, `rc_step.cir`, `mvp_board.cir`):

```sh
cargo run -p of-cli -- run crates/of-analog/tests/circuits/rc_step.cir --out rc.csv --vcd waves.vcd
```

A netlist cannot contain an ESP32-C3 or firmware; use a circuit file for that.

## Next

- [[Parts-and-BOM]] — the library and exporting a demo BOM.
- [[Circuits-and-Firmware]] — the circuit file format and firmware references.
- [[Simulation-Accuracy]] — why the default solver method is TR-BDF2.
- [[FAQ]]
