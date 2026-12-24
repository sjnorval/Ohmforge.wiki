# Contributing

Thank you for helping. Slabvolt (formerly Ohmforge) is pre-alpha, so the best contributions right now are design feedback, part definitions and small, well-tested building blocks. The full guide is [`CONTRIBUTING.md`](https://github.com/slabvolt/slabvolt/blob/main/CONTRIBUTING.md) in the repository.

## Ground rules

- Be kind; everyone follows the [Code of Conduct](https://github.com/slabvolt/slabvolt/blob/main/CODE_OF_CONDUCT.md).
- **Sign off every commit** (Developer Certificate of Origin, https://developercertificate.org): `git commit -s`.
- Use **Conventional Commits**: `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`.
- Big changes (component API, file formats, the QEMU sync protocol) start as an RFC in [`rfcs/`](https://github.com/slabvolt/slabvolt/tree/main/rfcs).
- Questions and open-ended ideas go to [Discussions](https://github.com/slabvolt/slabvolt/discussions) ([`SUPPORT.md`](https://github.com/slabvolt/slabvolt/blob/main/SUPPORT.md)). Security problems are reported **privately** ([`SECURITY.md`](https://github.com/slabvolt/slabvolt/blob/main/SECURITY.md)), not in public issues.

## Issues

Open issues with the [forms](https://github.com/slabvolt/slabvolt/issues/new/choose): **Bug report**, **Feature request**, or **New part or model**. Blank issues are turned off. Looking for something to work on? Try [`good first issue`](https://github.com/slabvolt/slabvolt/labels/good%20first%20issue) or [`help wanted`](https://github.com/slabvolt/slabvolt/labels/help%20wanted), and say in the issue that you are taking it.

## Licensing

- **Code** you contribute is licensed [AGPL-3.0-or-later](https://github.com/slabvolt/slabvolt/blob/main/LICENSE).
- **Part data, artwork, circuit files and docs** are [CC-BY-SA-4.0](https://github.com/slabvolt/slabvolt/blob/main/parts/LICENSE.md).
- The optional Cyber-brutalist theme's font is [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) under the SIL Open Font License 1.1, and is not covered by the AGPL. See [`NOTICE`](https://github.com/slabvolt/slabvolt/blob/main/NOTICE).
- If you distribute Slabvolt or a modified version, or offer it to users over a network, you must share the complete corresponding source under the AGPL. For closed-source commercial use, see NOTICE about a separate commercial licence.
- The interop crates `slabvolt-netlist`, `slabvolt-parts`, `slabvolt-bom`, `slabvolt-kicad` and `slabvolt-circuit-format` are MIT OR Apache-2.0.

Licence hygiene:

- Only add dependencies with licences on the `deny.toml` allow list (permissive licences plus AGPL-3.0). **Never** add a GPL-2.0-only or LGPL dependency. `cargo deny check` enforces this.
- Do not copy or translate code from GPL projects (Falstad CircuitJS, SimulIDE, QEMU) or proprietary ones (Wokwi). Ideas and published algorithms are fine; code is not.
- QEMU integration, when it comes, will live in a separate repository and process; this workspace will only contain the IPC client (`slabvolt-cpu-qemu-ipc`). Never link or `dlopen` QEMU.
- ngspice is only an external tool for golden data. Do not link, vendor or ship it.
- Do not commit vendor SPICE models with restrictive terms, KiCad library files, datasheet PDFs, or ROM / bootloader blobs.

## Before you open a pull request

```sh
cargo fmt --all
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo deny check        # if cargo-deny is installed; CI always runs it
```

UI changes also need:

```sh
cargo clippy -p slabvolt-ui -p slabvolt-app --features slabvolt-ui/gui,slabvolt-app/gui --all-targets -- -D warnings
cargo test -p slabvolt-ui --features gui
```

If you change firmware under `firmware/`, rebuild its images with that folder's `build.sh` (zig 0.17.1 for the assembly images; see [`firmware/README.md`](https://github.com/slabvolt/slabvolt/blob/main/firmware/README.md)). CI checks the committed files rebuild byte for byte.

## Pull request template

Every pull request uses [`.github/pull_request_template.md`](https://github.com/slabvolt/slabvolt/blob/main/.github/pull_request_template.md). It asks for a summary, the type of change, how it was tested, and this checklist:

- Every commit is signed off (`git commit -s`) and uses Conventional Commits.
- Tests added or updated (new analog features: an analytic test and an ngspice golden circuit within 1 %).
- `cargo fmt --all --check`, `cargo clippy --workspace --all-targets -- -D warnings` and `cargo test --workspace` pass.
- UI changes: the `slabvolt-ui` / `slabvolt-app` clippy command and `cargo test -p slabvolt-ui --features gui` pass.
- `cargo deny check` passes (or it could not be run locally and CI will).
- New dependencies, if any, are AGPL-compatible, and no code is copied from QEMU, CircuitJS, SimulIDE or Wokwi.
- ngspice is not linked, vendored or shipped.
- Committed firmware images are rebuilt if their source changed, and are byte-identical.
- Docs updated: README, `AGENTS.md`, `.grok/rules/slabvolt.md` and `docs/ROADMAP.md` where the change affects them.
- `CHANGELOG.md` has an entry under **Unreleased** for any user-visible change (Keep a Changelog sections: Added, Changed, Deprecated, Removed, Fixed, Security).

Every pull request needs the maintainer's review before it merges (`.github/CODEOWNERS`). CI on a first-time contributor's pull request starts once the maintainer approves the workflow run.

Work goes on a feature branch off `main` and reaches `main` only through a pull request. Labels (type, phase, area) are listed in `CONTRIBUTING.md`; the maintainer sets them during triage.

## Adding a part

The step-by-step pack format and `validate-parts` command are on [[Parts-and-BOM]].
