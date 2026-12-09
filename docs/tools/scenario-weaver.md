# Scenario-Weaver

**ScenarioWeaver**

Automatically generates diverse, safety-critical driving test scenarios from high-level YAML specifications
using Linear Temporal Logic (LTL) and the Z3 SMT solver.

- **Repository:** [github.com/ashfaqfarooqui/Scenario-Weaver](https://github.com/ashfaqfarooqui/Scenario-Weaver)
- **License:** GPL-3.0-or-later
- **Language:** Rust (Z3 SMT solver)
- **Package:** [crates.io/crates/scenario-weaver](https://crates.io/crates/scenario-weaver)

## Summary

Describe actors, lanes, speeds, and constraints declaratively; Z3 finds valid trajectories, with built-in
time-to-collision and minimum-distance checks at every step. Supports adversarial generation (intentionally
violating constraints to probe edge cases) and multi-scenario diversity via blocking clauses. Outputs JSON,
OpenSCENARIO, OpenDRIVE, SVG, GIF, and OpenLabel.

The OpenSCENARIO output is built with [openscenario-rs](openscenario-rs.md).
