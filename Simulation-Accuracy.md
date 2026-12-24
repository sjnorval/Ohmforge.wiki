# Simulation accuracy

Slabvolt aims to be **true to life**. Readings should match the real circuit: datasheet figures, the hardware on the bench, and, for the analog core, an independent ngspice run on the same netlist. The project does not invent or smooth results to look tidy. If a method rings, leaks, or comes out late, that shows in the numbers until the model or the method is fixed.

Consequences of that rule, already in the tree:

- Part models are **datasheet-fitted** and tested against those figures. An LED's symbol and glow use its real peak wavelength.
- The analog solver is compared with ngspice on a reference set and is required to stay **within 1 %**.
- Errors name the schematic components. They must not block the UI or cause stutter or layout shift.
- Firmware runs **unmodified**. The ESP32-C3 model boots through the same ROM and bootloader path a real chip uses, when that path is selected.
- When a test was wrong, the test is fixed, not the part. The SN74HC595 Cpd check is an example: a 1 F integrating capacitor left a voltage the solver could not resolve; with a well-conditioned integrator the pack's clock charge was adjusted so the part still measures 400 pF as TI specifies.

If a result differs from ngspice, a datasheet or hardware, that is an accuracy issue (label `accuracy` on GitHub).

## Integration methods

The transient solver does not follow time continuously. It jumps from one solved point to the next (up to 5 µs at a time in the blink demo) and, at each jump, has to say how much charge every capacitor gained in between. The rule that turns `i = dq/dt` into an equation between the start and the end of the step is the **integration method**.

The method matters most for **stiff** parts of a circuit: parts that settle much faster than the step. The blink demo's LED has about 20 pF of junction capacitance behind roughly 37 Ω, a time constant of about 0.75 ns, so a 5 µs step is thousands of time constants. The voltage is settled long before the end of the step; what the method does with that leftover mode decides whether the currents are clean.

Slabvolt implements three methods. Circuit files select them with `[sim] method` (default `trbdf2`):

```toml
[sim]
method = "trbdf2"        # the default; may be omitted
# method = "trapezoidal"
# method = "gear2"
```

On a SPICE netlist, `.options method=trbdf2` (or `tr-bdf2`) selects TR-BDF2; without the option, `slabvolt run` stays **trapezoidal**, as in SPICE.

### Trapezoidal

The SPICE default. It averages the slope at both ends of the step. It is accurate on slow changes and on real fast edges, but it is not L-stable: a stiff mode (the LED junction at a 5 µs step) **rings**, flipping sign each step and barely shrinking. In the blink demo that showed up as a fake 1.27 to 1.79 µA gap between the supply and the LED, a KCL violation that cannot exist. The node voltages were right; the currents read from the step were not.

Use trapezoidal when you want to compare a netlist against SPICE point by point.

### Gear-2 (BDF2)

Second-order backward differentiation. It is L-stable, so those stiff modes decay at once, and the blink demo's supply-minus-LED becomes the real pad leakage (a few picoamps). The cost is that its errors on real edges all lag, so switching delays come out late at SPICE's default step control. Tightening its tolerance to fix the 74HC595 edges caused the NE555 demos to fail or to run for many minutes. Gear-2 is kept for comparison, not used as the default.

### TR-BDF2 (the default)

Each step is split in two: a trapezoidal stage, then a BDF2 stage (Bank et al., 1985), with the split chosen so both stages share the same Jacobian scale. The trapezoidal stage keeps the edge accuracy; the BDF2 stage damps what would have rung. It is second order and L-stable. On the blink demo, supply minus LED is a flat 6.5 pA of pad leakage. On the 74HC595 switching tests, edges stay within about 1 % of a tightly converged reference. The NE555 demos all converge.

A shared matrix factorisation means the two stages (and the next step, when the step size is unchanged) reuse one LU, and the solver factors again only when convergence slows. In a release build, TR-BDF2 then runs within about 1.5× of trapezoidal on the measured suites, and slightly faster on the 555 demos.

The design note, including the diagrams and the measured tables, is:

- [`docs/design/integration-methods.md`](https://github.com/slabvolt/slabvolt/blob/main/docs/design/integration-methods.md)
- Diagram: [integration methods](https://github.com/slabvolt/slabvolt/blob/main/docs/design/img/integration-methods.png) (source: [`integration-methods.html`](https://github.com/slabvolt/slabvolt/blob/main/docs/design/img/integration-methods.html))
- Diagram: [Jacobian reuse](https://github.com/slabvolt/slabvolt/blob/main/docs/design/img/jacobian-reuse.png) (source: [`jacobian-reuse.html`](https://github.com/slabvolt/slabvolt/blob/main/docs/design/img/jacobian-reuse.html))

Choose trapezoidal to compare against SPICE, Gear-2 when only damping matters, and TR-BDF2 otherwise.

## Golden tests

Two kinds of recorded reference matter:

**Analog reference against ngspice.** `crates/slabvolt-analog/tests/ngspice_compare.rs` compares Slabvolt with CSV files generated by ngspice 41, run only as an **external program**. Slabvolt does not link, vendor, port or ship any ngspice code. The inputs are the decks in `crates/slabvolt-analog/tests/circuits/`; the goldens and the generator are documented in [`crates/slabvolt-analog/tests/golden/README.md`](https://github.com/slabvolt/slabvolt/blob/main/crates/slabvolt-analog/tests/golden/README.md). New analog features are expected to add an analytic test and an ngspice golden circuit within 1 % (see the pull request template). Regenerating those goldens is a deliberate step (`scripts/gen-ngspice-golden.sh`) and should be reviewed.

**Demo traces, meters and supply-face readings.** The desktop demos have recorded traces and meter values. After TR-BDF2 became the default, those recordings were re-taken under TR-BDF2 so they no longer include the trapezoidal ringing. UART text and edge counts stayed the same, apart from one button-irq edge 12.5 ns earlier. Some parity golden headers still carry the old `ohmforge` and `OF_` names. Re-recording goldens is not a casual edit; the integration-methods note describes the last pass.

The RISC-V core is checked with the official **riscv-tests** suite (75 of 77 passing; two are expected-unsupported). SoC and firmware tests live under `crates/slabvolt-soc-esp32c3/tests/` and, where they boot the real ROM, need the fetched ROM described in [[Getting-Started]].
