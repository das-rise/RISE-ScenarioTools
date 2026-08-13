# dataprov

A lightweight Python library for tracking data provenance through processing pipelines.

- **Repository:** [github.com/RI-SE/dataprov](https://github.com/RI-SE/dataprov)
- **License:** MIT
- **Language:** Python 3.10+
- **Package:** [pypi.org/project/dataprov](https://pypi.org/project/dataprov/)

!!! note "Cross-cutting utility"
    Unlike the other tools on this site, dataprov isn't itself a scenario-testing tool — it's the
    provenance layer used across pipelines *built with* those tools, to record how raw data (e.g. aerial
    video, imagery, annotations) was transformed into the final datasets and scenarios.

## Summary

Records tool executions, file transformations, and lineage from raw data to final outputs using the
W3C PROV standard (PROV-JSON format). Includes SHA256 file integrity checks, optional Data Readiness Level
(0–9) tracking, and CLI tools for chain management, conversion, and visualization (GraphViz/HTML reports).
Zero runtime dependencies beyond the Python standard library.
