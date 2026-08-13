# SAVANT

**Semi-Automated Video ANnotation Toolkit**

A toolkit for 2D annotation of video with rotated bounding boxes and object tagging, focused on aerial
traffic video.

- **Repository:** [github.com/RI-SE/SAVANT](https://github.com/RI-SE/SAVANT)
- **License:** AGPL-3.0
- **Language:** Python 3.10+

## Summary

SAVANT is split into three components:

- **markit** — automated annotation (YOLO object detection/classification, optical flow motion detection,
  ArUco geotag detection, VLM-based scene/scenario tagging)
- **edit** — manual annotation, correction of pre-annotated video, and quality assurance
- **trainit** — dataset management and training of object detection models

The default AI model and object ontology target vehicle annotation from aerial perspective video, with
ASAM OpenLabel as the output format.
