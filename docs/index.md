# RISE Scenario Tools

An overview of open-source tools developed by **RISE Research Institutes of Sweden** for
scenario-based testing of automated driving systems — covering road-network authoring, scenario generation,
sensor data conversion, and video annotation.

## Map & road-network authoring

| Tool | Summary |
|---|---|
| [ORBIT](tools/orbit.md) | Build or edit ASAM OpenDRIVE 1.8 road networks visually from aerial imagery. |
| [open-road-editor](tools/open-road-editor.md) | Interactive OSM + OpenDRIVE road-network editor with live XODR rendering, built on ORBIT. |

## Scenario generation & conversion

| Tool | Summary |
|---|---|
| [openscenario-rs](tools/openscenario-rs.md) | A Rust library for parsing, validating, and manipulating ASAM OpenSCENARIO files. |
| [Scenario-Weaver](tools/scenario-weaver.md) | Generates diverse, safety-critical OpenSCENARIO test scenarios from YAML specs using a Z3 SMT solver. |
| [TRACE](tools/trace.md) | A scenario rule editor, currently under development. Will be released open source at a later date. |

## Simulation

| Tool | Summary |
|---|---|
| [RiRun](tools/rirun.md) | Creates parametrizable Carla simulation scenarios from real-world trajectory data, with PCLA driving agents and OSI/Omega-Prime export. |

## Data collection & annotation

| Tool | Summary |
|---|---|
| [SAVANT](tools/savant.md) | Semi-automated toolkit for annotating, correcting, and managing aerial traffic video datasets. |
| [COSMO](tools/cosmo.md) | Converts ASAM OpenLABEL annotations (optionally with an OpenDRIVE map) into Omega-Prime CSV or OSI/MCAP ground truth. |
| [data-metrics](tools/data-metrics.md) | Quality metrics for video and Omega-Prime datasets, dataset-level summaries, and traffic density/flow/LOS analysis. |



## Cross-cutting utilities

| Tool | Summary |
|---|---|
| [dataprov](tools/dataprov.md) | A data provenance tracking library, used to record lineage across pipelines built with the tools above. |

---

Each tool page links to its source repository, license, and a short summary of what it does. For full
installation and usage instructions, see the README in each tool's own repository.
