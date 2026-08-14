# RiRun

**RISE Carla Runner**

Creates parametrizable driving scenarios in the [Carla](https://carla.org/) simulator from real-world
automotive trajectory data.

- **Repository:** [github.com/das-rise/rise-carla-runner](https://github.com/das-rise/rise-carla-runner)
- **License:** GPL-3.0
- **Language:** Python 3.8 (Carla 0.9.15)
- **Status:** Beta

## Summary

RiRun replays recorded trajectories in Carla, with configurable movement modes, and supports multiple
autonomous driving agents via the [PCLA](https://github.com/MasoudJTehrani/PCLA) framework. Ego routes for
PCLA agents are authored with the included `xodr-plot` helper, which lets waypoints be placed on an
OpenDRIVE map. Simulation runs can be recorded from attached cameras.

Each run records trajectories as `.parquet` files, which can be converted to ASAM OSI or the Omega-Prime
file format using the [`osi-gen`](https://github.com/das-rise/osi-gen) `traj-convert` tool. Carla can be run
either from a local installation or from the provided Docker setup.

Developed as part of the SYNERGIES project.
