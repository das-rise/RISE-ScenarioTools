# openscenario-rs

A Rust library and command-line tool for parsing, validating, and manipulating [ASAM OpenSCENARIO](https://www.asam.net/standards/detail/openscenario/) files.

- **Repository:** [github.com/RI-SE/openscenario-rs](https://github.com/RI-SE/openscenario-rs)
- **License:** MPL-2.0
- **Language:** Rust
- **Packages:** [crates.io/crates/openscenario-rs](https://crates.io/crates/openscenario-rs) (library),
  [crates.io/crates/openscenario-cli](https://crates.io/crates/openscenario-cli) (CLI)

## Summary

The project contains two tools:

- **`openscenario-rs` (library):** a type-safe data model for OpenSCENARIO 1.3 documents (actions, conditions,
  entities, distributions), parameter resolution with expression support, and catalog reference resolution.
  Optional features add a builder API to construct scenarios in code (`builder`), XSD schema validation
  (`validation`), and semantic checks (`analysis`).
- **`openscenario-cli`:** a command-line tool built on the library. `inspect` describes a scenario (entities,
  storyboard, parameters, catalogs). `validate` checks files against the schema and the semantic rules.
  Install it with `cargo install openscenario-cli`.

[Scenario-Weaver](scenario-weaver.md) uses `openscenario-rs` to write its OpenSCENARIO output.
