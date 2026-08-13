# open-road-editor

**OpenRoadEditor**

An interactive OSM and OpenDRIVE road-network editor, built on top of [ORBIT](orbit.md) and PyQt6.

- **Repository:** [github.com/das-rise/open-road-editor](https://github.com/das-rise/open-road-editor)
- **License:** GPL-3.0
- **Language:** Python 3.12+ (PyQt6)

## Summary

Combines OSM editing with live OpenDRIVE (`.xodr`) preview: edits to the OSM layer trigger a live
re-conversion (via SUMO's `netconvert`) and update the OpenDRIVE overlay in real time. Also supports
imagery layers (ESRI tiles, CARLA bird's-eye-view tiles via WayWiseR) and project persistence.
