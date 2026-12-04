# FAQ

## What is Ohmforge?

An open-source, true-to-life ESP32 circuit simulator in Rust. It runs unmodified ESP32 firmware against a SPICE-grade analog circuit in one deterministic simulation, and builds a bill of materials from real, orderable parts. See [[Home]].

## What is the current status?

**Pre-alpha.** There is no 0.1 release and no published binary yet; you build from `main`. The current phase is P2 (ESP32-C3 MVP), still in progress. P1 (the analog core) is done. Some later-phase work, including circuit files, instruments and the first I²C models, is already on `main`. The checklist is in [`docs/ROADMAP.md`](https://github.com/sjnorval/Ohmforge/blob/main/docs/ROADMAP.md); what has landed is in [`CHANGELOG.md`](https://github.com/sjnorval/Ohmforge/blob/main/CHANGELOG.md) under Unreleased.

## How do I build and run it?

See [[Getting-Started]]. In short: Rust 1.95 or newer, `cargo run -p of-app --features gui` for the desktop demos, and `cargo run -p of-cli -- …` for the headless CLI. On Windows, load the MSVC Build Tools environment first.

## Why do some tests and demos need a downloaded ROM?

The ESP32-C3's mask ROM is Espressif's, is not open source, and is never committed. A pinned release and espflash's ESP-IDF bootloader are fetched by `scripts/fetch-esp-rom-elfs.sh` (or `.ps1`), with SHA-256 checks. The blink demo and the NE555 circuits do not need it; the ROM-booted esp-hal demos (dimmer, fade, button, button-irq) do. Details are on [[Getting-Started]].

## Can I run my own firmware?

Yes, if you write or copy a `*.circuit.toml` that points at your image by path and SHA-256, and run it with `ohmforge run`. `boot = "direct"` loads an ELF; `boot = "rom"` boots a flash `.bin` through the fetched ROM and bootloader. The desktop app still shows only the built-in demos; it cannot yet open an arbitrary circuit file. See [[Circuits-and-Firmware]].

Supported in the tree today include bare-metal ELF images, unmodified **esp-hal** apps, and an **ESP-IDF** blinky. Arduino-ESP32 MVP apps are planned ([#60](https://github.com/sjnorval/Ohmforge/issues/60)). MicroPython on the ESP32-C3 is scheduled in P4.

## Can I edit a schematic in the app?

Not yet. The app runs the built-in demos from embedded circuit files. You can hand-edit a `*.circuit.toml` (starting from a copy in `circuits/demos/`), check it with `ohmforge circuit check`, and run it with the CLI. A from-scratch schematic editor is planned; the preview is [Your first schematic](https://github.com/sjnorval/Ohmforge/blob/main/docs/src/guide/first-schematic.md).

## How do I export a bill of materials?

```sh
cargo run -p of-cli -- bom dimmer --out bom.csv --checklist dimmer.md
```

That works for the demo boards `blink`, `dimmer`, `fade` and `button`. A BOM for an arbitrary circuit is planned. See [[Parts-and-BOM]].

## How do I add a part?

Write a format-1 pack under `parts/`, fit it to the datasheet, add tests, and run `cargo run -p of-cli -- validate-parts parts/`. Do not commit datasheet PDFs or restrictively licensed vendor models. The steps are on [[Parts-and-BOM]] and in [`CONTRIBUTING.md`](https://github.com/sjnorval/Ohmforge/blob/main/CONTRIBUTING.md).

## Does Ohmforge use ngspice or QEMU?

Not as a library. The analog solver is Ohmforge's own (`of-analog`). **ngspice** is an external program used only to generate and compare golden data; it is never linked, vendored or shipped. **QEMU** is not linked either; a planned Classic ESP32 path would talk to a QEMU sidecar in a separate process and repository.

## Why is TR-BDF2 the default integration method?

Trapezoidal integration, the SPICE default, rings on stiff parts such as an LED's junction capacitance at a 5 µs step, and that ringing showed up as a fake microamp error on the supply current. TR-BDF2 damps those modes and keeps edge timing accurate, and with Jacobian reuse it stays close to trapezoidal's runtime in release builds. You can still select `trapezoidal` or `gear2` in `[sim]`. See [[Simulation-Accuracy]] and the [design note](https://github.com/sjnorval/Ohmforge/blob/main/docs/design/integration-methods.md).

## Is there a web app?

`of-web` is a stub on `main`. A WASM web app from the same simulation core is planned in P4.

## What are the licences?

Code is AGPL-3.0-or-later. Parts data, circuit files, artwork and docs are CC-BY-SA-4.0. The optional theme font is under the SIL Open Font License 1.1. Contributions are accepted under the Developer Certificate of Origin (`git commit -s`). See [[Contributing]] and [`NOTICE`](https://github.com/sjnorval/Ohmforge/blob/main/NOTICE).

## Where should I ask a question or report a bug?

- Questions and ideas: [Discussions](https://github.com/sjnorval/Ohmforge/discussions) (see [`SUPPORT.md`](https://github.com/sjnorval/Ohmforge/blob/main/SUPPORT.md)).
- Bugs, features and part requests: an [issue form](https://github.com/sjnorval/Ohmforge/issues/new/choose).
- Security problems: privately, as described in [`SECURITY.md`](https://github.com/sjnorval/Ohmforge/blob/main/SECURITY.md). Do not open a public issue for those.
