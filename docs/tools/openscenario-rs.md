# openscenario-rs

A Rust library for parsing, validating, and manipulating [ASAM OpenSCENARIO](https://www.asam.net/standards/detail/openscenario/) files.

- **Repository:** [github.com/RI-SE/openscenario-rs](https://github.com/RI-SE/openscenario-rs)
- **License:** GPL-3.0
- **Language:** Rust
- **Package:** [crates.io/crates/openscenario-rs](https://crates.io/crates/openscenario-rs)

## Summary

Provides a type-safe data model for OpenSCENARIO documents (actions, conditions, entities, distributions),
parameter resolution with expression support, and catalog reference resolution. Ships with CLI tools
(`xosc-validate`, `scenario_analyzer`) and an optional builder API for constructing scenarios programmatically.
