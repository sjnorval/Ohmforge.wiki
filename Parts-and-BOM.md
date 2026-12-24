# Parts and BOM

Every part in Slabvolt is meant to be a **real, orderable part**. Parameters are taken from the datasheet (min/typ/max where the file records them), models are fitted to that data, and the bill of materials uses the part's manufacturer part number (MPN), supplier links and a ZAR price snapshot.

The library lives in [`parts/`](https://github.com/slabvolt/slabvolt/tree/main/parts) and has 30 parts. See [`parts/README.md`](https://github.com/slabvolt/slabvolt/blob/main/parts/README.md) for the current list, and [`docs/COMPONENTS.md`](https://github.com/slabvolt/slabvolt/blob/main/docs/COMPONENTS.md) for the parts the project plans to grow to.

## Layout and pack format

One folder per part:

- `parts/<category>/<manufacturer>-<part>/part.toml` for a manufacturer's part
- `parts/<category>/<part>/` for generic parts, for example `parts/passives/resistor`

Every part is a **format-1 pack**:

- top-level `format = 1`
- `[part]` with `api = 1`, the part `id`, and the `capabilities` it uses
- pins, electrical parameters, and at least one `[[variant]]` with an MPN (unless the part is bench equipment)
- a `[license]` block
- a `[symbol]` the schematic draws from shape data

The schema is implemented in `crates/slabvolt-parts`. The format is described in [`docs/design/component-packs.md`](https://github.com/slabvolt/slabvolt/blob/main/docs/design/component-packs.md). Parts the analog solver should simulate also have an `[analog]` section (see `AGENTS.md` section 3b and, for example, [`parts/passives/resistor/part.toml`](https://github.com/slabvolt/slabvolt/blob/main/parts/passives/resistor/part.toml)).

Instrument profiles (multimeter, scope, PSU, logic analyser) live under `parts/instruments/` as `instrument.toml`. Symbols that are not parts (the ground mark) live in `parts/symbols/<name>/symbol.toml`.

Bench equipment such as the bench PSU uses `bom = false` and has no orderable variant.

Under the engine plan ([`docs/design/engine-components.md`](https://github.com/slabvolt/slabvolt/blob/main/docs/design/engine-components.md)) each part is a component on one engine API, so a pack lists **every pin**, including supply and ground. There are no hidden connections to ground.

Validate the tree with:

```sh
cargo run -p slabvolt-cli -- validate-parts parts/
```

That walks every `part.toml`, runs the loader checks and the official-pack rules (format 1, `api`, capabilities this build runs, a `[symbol]`, CC-BY-SA-4.0 data and artwork, an orderable variant unless `bom = false`, and the model and bench files it names). A successful run prints `ok` for each part and a count of validated packs.

## Datasheet-fitted models

Models are written to match the datasheet, with tests against those figures. Examples already in the library (see the parts README for the full table):

- Discrete semiconductors fitted to onsemi datasheets (2N3904, P2N2222A, BC547B, 2N7002, and the 1N4148 diode)
- TI 74HC logic (HC00, HC04, HC14) and the SN74HC595 shift register, fitted to the TI datasheets, including a Cpd check against TI's 400 pF typical
- Regulator macromodels: AMS1117-3.3, and the Torex XC6206 fitted to ETR03005-008b
- The NE555 macromodel, checked against TI SLFS022K
- The 24LC02B EEPROM, fitted to Microchip DS21709J
- The BME280, fitted to Bosch BST-BME280-DS001-24 (bare LGA and the GY-BME280 breakout)
- The BPW34 PIN photodiode, the Mabuchi FA-130RA DC motor, and the L293D and TB6612FNG motor drivers
- LEDs whose symbol and glow use the pack's peak wavelength, so the colour on the schematic is the LED's real colour

Link the datasheet from the pack; **do not commit the datasheet PDF**. Do not commit vendor SPICE models with restrictive terms. Encrypted model files are refused; public unencrypted models need a licence and checksum record ([`docs/design/model-and-waveform-interop.md`](https://github.com/slabvolt/slabvolt/blob/main/docs/design/model-and-waveform-interop.md)).

Do not add SnapEDA, Component Search Engine, or other non-redistributable symbol or footprint content to official packs.

## Adding a part

A guided part creator (CLI first, then a desktop window) is planned; see [`docs/design/part-creator.md`](https://github.com/slabvolt/slabvolt/blob/main/docs/design/part-creator.md). Until it exists, the hand-written flow in [`CONTRIBUTING.md`](https://github.com/slabvolt/slabvolt/blob/main/CONTRIBUTING.md) applies:

1. Create `parts/<category>/<manufacturer>-<part>/part.toml` (or a generic folder), copying something close such as `parts/sensors/bosch-bme280/part.toml`. Check `docs/COMPONENTS.md` and the JLCSearch-guided backlog in [`docs/design/ecosystem-integrations.md`](https://github.com/slabvolt/slabvolt/blob/main/docs/design/ecosystem-integrations.md) before picking a new official part.
2. Fill in pins and electrical parameters with min/typ/max from the datasheet, at least one `[[variant]]` with an MPN, and the `[license]` block (`data` and `artwork` both `CC-BY-SA-4.0`).
3. Link the datasheet; do not commit it. Follow the model-licence rules above.
4. If the part needs behaviour beyond the generic models, add a Rust model in `crates/slabvolt-components` or a WASM model. Declare all pins. Do not add per-demo glue in `slabvolt-ui`.
5. Add a small test circuit with expected readings (see `crates/slabvolt-components/tests/`). Bench-measured parts should include a capture.
6. Make it a format-1 pack: `format = 1`, `[part] api = 1`, the `capabilities` it uses, and a `[symbol]` (copy one from a similar part).
7. Run `cargo run -p slabvolt-cli -- validate-parts parts/` and confirm the part prints `ok`.

A new pack can be checked with the CLI and used from a circuit file, which you run with `slabvolt run` or open in the desktop app with **Open circuit...**. Placing parts from a palette is part of the schematic editor planned for 0.2.

To request a part, open a [New part or model](https://github.com/slabvolt/slabvolt/issues/new?template=new_part.yml) issue (MPN, datasheet, model type, suppliers).

## BOM export

`slabvolt-bom` builds a bill of materials from a circuit file: MPN, supplier links, ZAR snapshots, and an optional Markdown build checklist. Each component buys the variant that matches its value.

```sh
cargo run -p slabvolt-cli -- bom circuits/demos/dimmer.circuit.toml --out bom.csv
cargo run -p slabvolt-cli -- bom dimmer --checklist dimmer.md
```

The argument is a `*.circuit.toml` path or a demo name. The demo names are `blink`, `dimmer`, `fade`, `button` and `button-irq`. Optional flags: `--parts DIR` (defaults to `parts/`), `--out FILE.csv`, `--checklist FILE.md`.

If a component's value has no variant with a price snapshot in the library, `slabvolt bom` reports it and does not write a BOM. Today that happens for the four NE555 demos, which use resistor and capacitor values the library has no snapshot for. Live supplier checks and scheduled stock and price updates are planned ([`docs/design/parts-availability.md`](https://github.com/slabvolt/slabvolt/blob/main/docs/design/parts-availability.md)).

Parts data and artwork are CC-BY-SA-4.0; see [`parts/LICENSE.md`](https://github.com/slabvolt/slabvolt/blob/main/parts/LICENSE.md).
