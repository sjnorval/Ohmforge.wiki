# FAQ

## What is Slabvolt?

An open-source, true-to-life ESP32 circuit simulator in Rust, formerly called Ohmforge. It runs unmodified ESP32 firmware against a SPICE-grade analog circuit in one deterministic simulation, and builds a bill of materials from real, orderable parts. See [[Home]].

## Where did Ohmforge go?

Ohmforge was renamed to Slabvolt, and the repository moved from `sjnorval/Ohmforge` to [`slabvolt/slabvolt`](https://github.com/slabvolt/slabvolt) in December 2026. The old URLs redirect, except old issue links. A few names in the code still use the old name: the esp-hal firmware prints `ohmforge` in its UART banners until it is rebuilt with zig 0.17.1, and some environment variables and parity golden headers still start with `OF_`, such as `OF_ESP_ROM_DIR` and `OF_NO_SPLASH`.

## What is the current status?

**Pre-alpha.** There is no 0.1 release and no published binary yet; you build from `main`. P2 (ESP32-C3 MVP) is closing out; the Arduino-ESP32 and ESP-IDF MVP demos ([#60](https://github.com/slabvolt/slabvolt/issues/60)) remain. P3 Editor (0.2), the schematic editor, is under way, and the breadth work deferred from P3 is now P3b (0.3). The checklist is in [`docs/ROADMAP.md`](https://github.com/slabvolt/slabvolt/blob/main/docs/ROADMAP.md); what has landed is in [`CHANGELOG.md`](https://github.com/slabvolt/slabvolt/blob/main/CHANGELOG.md) under Unreleased.

## How do I build and run it?

See [[Getting-Started]]. In short: Rust 1.95 or newer, `git clone https://github.com/slabvolt/slabvolt.git` and `cd slabvolt`, `cargo run -p slabvolt-app --features gui` for the desktop app, and `cargo run -p slabvolt-cli -- …` for the headless CLI (binary name `slabvolt`). On Windows, load the MSVC Build Tools environment first.

## Why do some tests and demos need a downloaded ROM?

The ESP32-C3's mask ROM is Espressif's, is not open source, and is never committed. A pinned release and espflash's ESP-IDF bootloader are fetched by `scripts/fetch-esp-rom-elfs.sh` (or `.ps1`), with SHA-256 checks. The blink demo and the NE555 circuits do not need it; the ROM-booted esp-hal demos (dimmer, fade, button, button-irq) do. Details are on [[Getting-Started]].

## Can I run my own firmware?

Yes. Write or copy a `*.circuit.toml` that points at your image by path and SHA-256, and run it with `slabvolt run`, or open it in the desktop app with **Open circuit...**. `boot = "direct"` loads an ELF; `boot = "rom"` boots a flash `.bin` through the fetched ROM and bootloader. See [[Circuits-and-Firmware]].

Supported in the tree today are bare-metal ELF images, unmodified **esp-hal** apps, and an **ESP-IDF** blinky. Arduino-ESP32 MVP apps are still open ([#60](https://github.com/slabvolt/slabvolt/issues/60)). MicroPython on the ESP32-C3 is scheduled in P4.

## Can I edit a schematic in the app?

Not yet. The app runs the nine built-in demos and opens any `.circuit.toml` with **Open circuit...**, but it cannot create or save a new schematic. You can hand-edit a `*.circuit.toml` (starting from a copy in `circuits/demos/`) and check it with `slabvolt circuit check`. A from-scratch schematic editor is the goal of P3 Editor (0.2); the preview is [Your first schematic](https://github.com/slabvolt/slabvolt/blob/main/docs/src/guide/first-schematic.md).

## Is the startup animation on?

No. The EILIi load screen is switched off for now (`slabvolt_ui::splash::ENABLED` is `false`), so the app opens straight to the main window until a new Slabvolt animation replaces it.

## How do I export a bill of materials?

```sh
cargo run -p slabvolt-cli -- bom circuits/demos/dimmer.circuit.toml --out bom.csv --checklist dimmer.md
```

`slabvolt bom` takes a `*.circuit.toml` path or a demo name (`blink`, `dimmer`, `fade`, `button` or `button-irq`). If a component's value has no priced variant in the library, the command reports it instead of writing a BOM; the four NE555 demos are in that position today. See [[Parts-and-BOM]].

## How do I add a part?

Write a format-1 pack under `parts/`, fit it to the datasheet, add tests, and run `cargo run -p slabvolt-cli -- validate-parts parts/`. Do not commit datasheet PDFs or restrictively licensed vendor models. The steps are on [[Parts-and-BOM]] and in [`CONTRIBUTING.md`](https://github.com/slabvolt/slabvolt/blob/main/CONTRIBUTING.md).

## Does Slabvolt use ngspice or QEMU?

Not as a library. The analog solver is Slabvolt's own (`slabvolt-analog`). **ngspice** is an external program used only to generate and compare golden data; it is never linked, vendored or shipped. **QEMU** is not linked either; a planned Classic ESP32 path would talk to a QEMU sidecar in a separate process and repository.

## Why is TR-BDF2 the default integration method?

Trapezoidal integration, the SPICE default, rings on stiff parts such as an LED's junction capacitance at a 5 µs step, and that ringing showed up as a fake microamp error on the supply current. TR-BDF2 damps those modes and keeps edge timing accurate, and with Jacobian reuse it stays close to trapezoidal's runtime in release builds. You can still select `trapezoidal` or `gear2` in `[sim]`. See [[Simulation-Accuracy]] and the [design note](https://github.com/slabvolt/slabvolt/blob/main/docs/design/integration-methods.md).

## Is there a web app?

`slabvolt-web` is a stub on `main`. A WASM web app from the same simulation core is planned in P4.

## What are the licences?

Code is AGPL-3.0-or-later, except the interop crates (`slabvolt-netlist`, `slabvolt-parts`, `slabvolt-bom`, `slabvolt-kicad`, `slabvolt-circuit-format`), which are MIT OR Apache-2.0. Parts data, circuit files, artwork and docs are CC-BY-SA-4.0. The optional theme font is under the SIL Open Font License 1.1. Contributions are accepted under the Developer Certificate of Origin (`git commit -s`). See [[Contributing]] and [`NOTICE`](https://github.com/slabvolt/slabvolt/blob/main/NOTICE).

## Where should I ask a question or report a bug?

- Questions and ideas: [Discussions](https://github.com/slabvolt/slabvolt/discussions) (see [`SUPPORT.md`](https://github.com/slabvolt/slabvolt/blob/main/SUPPORT.md)).
- Bugs, features and part requests: an [issue form](https://github.com/slabvolt/slabvolt/issues/new/choose).
- Security problems: privately, as described in [`SECURITY.md`](https://github.com/slabvolt/slabvolt/blob/main/SECURITY.md). Do not open a public issue for those.
