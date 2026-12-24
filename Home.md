Welcome to the Slabvolt wiki!

**Slabvolt™** (formerly Ohmforge) is an open-source, true-to-life [ESP32 circuit simulator](https://github.com/slabvolt/slabvolt) written in Rust. It runs unmodified ESP32 firmware against a SPICE-grade analog solver in one deterministic simulation, and every placed part is a real, orderable part, so the bill of materials (MPN, supplier, ZAR cost) and a build checklist come straight from the design.

The analog solver (`slabvolt-analog`) is checked against ngspice as an external reference. The RISC-V core (`slabvolt-cpu-riscv`) passes the official riscv-tests. The ESP32-C3 model (`slabvolt-soc-esp32c3`) boots firmware from an ELF or an ESP flash image: a blinky drives a simulated LED and resistor end to end, and timer interrupts and watchdogs behave as on the chip. Espressif's real boot ROM can run on the model and boot firmware from simulated SPI flash. Unmodified esp-hal firmware reads a push button, a potentiometer through the calibrated ADC, and dims or fades an LED with LEDC PWM, with every PWM edge reaching the circuit at its exact time. The desktop app shows the schematic, UART0 output, a configurable bench supply, and click-to-place virtual meters. Its **Open circuit...** command opens any `.circuit.toml` file from disk.

Firmware is written in your own editor and toolchain, then loaded into Slabvolt.

## Status

Slabvolt is **pre-alpha**. There are no released binaries yet; you build it from source. The repository moved to [`slabvolt/slabvolt`](https://github.com/slabvolt/slabvolt) in December 2026, and the old `sjnorval/Ohmforge` URLs redirect here, except old issue links.

P2 (ESP32-C3 MVP) is closing out; the Arduino-ESP32 and ESP-IDF MVP demos ([#60](https://github.com/slabvolt/slabvolt/issues/60)) remain. P3 Editor (0.2), the schematic editor, is under way. P0, the RISC-V core, and P1 (the analog core) are done. On 10 December 2026, P3 was refocused on the schematic editor (0.2), and the breadth work moved to a new phase, P3b (0.3). P4 and P5 both exit at 0.4.

| Phase | Status | What it covers | Release |
| --- | --- | --- | --- |
| P0 Foundations | Done (leftovers remain) | Repo, CI, RFCs, parts validation | n/a |
| RISC-V core (phase one) | Done | RV32IMC, 75 of 77 riscv-tests | n/a |
| P1 Analog core | Done | DC, AC and transient analyses within 1 % of ngspice | n/a |
| P2 ESP32-C3 MVP | Closing out | Boot, GPIO, ADC, PWM, UART, live demo, BOM; Arduino and ESP-IDF demos remain | 0.1 |
| P3 Editor | Under way | Schematic editor: place, wire, edit, save and run a circuit from scratch | 0.2 |
| P3b Breadth | Planned | Classic ESP32, I2C/SPI/RMT, breadboard, examples, part creator, firmware parts in the editor | 0.3 |
| P4 Own Xtensa core and web | Planned | Own Xtensa core, web app, Wi-Fi, MicroPython on the C3 | 0.4 |
| P5 Realism | Planned | Monte Carlo, thermal model, fault injection, IBIS, converter switch mode | 0.4 |
| P6 1.0 | Planned | Stable API, ESP32-S3 and ESP32-C6, standalone part creator | 1.0 |

The full checklist is in [`docs/ROADMAP.md`](https://github.com/slabvolt/slabvolt/blob/main/docs/ROADMAP.md). What has landed on `main` is listed in [`CHANGELOG.md`](https://github.com/slabvolt/slabvolt/blob/main/CHANGELOG.md) under Unreleased. The original design is in [`docs/DESIGN_AND_PLAN.md`](https://github.com/slabvolt/slabvolt/blob/main/docs/DESIGN_AND_PLAN.md).

The repository also has an [mdBook skeleton](https://github.com/slabvolt/slabvolt/blob/main/docs/src/SUMMARY.md) under `docs/src` that links into those design notes. Full user and part-authoring guides are scheduled in P6. This wiki is the shorter, practical entry point.

## In this wiki

- [[Getting-Started|Getting started]]: prerequisites, build commands, the `gui` feature, fetching the ESP32-C3 ROM legally, and running the demos.
- [[Parts-and-BOM|Parts and BOM]]: the parts library format, datasheet-fitted models, adding a part, and exporting a bill of materials.
- [[Circuits-and-Firmware|Circuits and firmware]]: `*.circuit.toml` files, `[sim]` options, loading firmware, and running a SPICE netlist.
- [[Simulation-Accuracy|Simulation accuracy]]: the true-to-life rule, integration methods (TR-BDF2, trapezoidal, Gear-2), and golden tests.
- [[Contributing]]: pull requests, Conventional Commits, Developer Certificate of Origin, and licensing.
- [[FAQ]]: common questions.

## Also in the repository

- [README](https://github.com/slabvolt/slabvolt/blob/main/README.md)
- [Architecture diagrams](https://github.com/slabvolt/slabvolt/blob/main/docs/architecture.md)
- [Common components checklist](https://github.com/slabvolt/slabvolt/blob/main/docs/COMPONENTS.md)
- [Discussions](https://github.com/slabvolt/slabvolt/discussions) for questions and ideas
- [Issue forms](https://github.com/slabvolt/slabvolt/issues/new/choose) for bugs, features and part requests
