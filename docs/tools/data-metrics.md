# data-metrics

**Quality metrics for video and OmegaPrime datasets**

Computes data quality metrics for MP4 video and OmegaPrime (MCAP) recordings, aggregates them into
dataset-level summaries, and derives traffic density metrics for a scene.

- **Repository:** [github.com/das-rise/data-metrics](https://github.com/das-rise/data-metrics)
- **License:** MIT
- **Language:** Python 3.9+
- **Status:** Beta

## Summary

data-metrics provides three standalone command-line tools:

- **data-metrics** — quality metrics for a single video or OmegaPrime MCAP file, written as JSON
  (temporal completeness, temporal distortion, duplicate records, sensor consistency and degradation for
  video; attribute/record/class/temporal completeness, format consistency, duplicate rate, object type
  coverage and trajectory plausibility for OmegaPrime)
- **data-metrics-summary** — aggregates many such metric JSON files under a directory into a dataset-level
  summary, flagging sub-threshold values
- **traffic-density** — traffic density, speed, flow and level of service (LOS) for a scene from vehicle
  trajectories (OmegaPrime MCAP or ASAM OpenLABEL) grounded on an OpenDRIVE map, with per-road, per-junction
  and roundabout analysis

Expected object classes can be declared per campaign in a dataset spec file. Developed as part of the
SYNERGIES project.
