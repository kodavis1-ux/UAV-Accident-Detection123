# UAV Vehicle Detection and Accident Scene Monitoring

An AI-powered UAV computer vision research project utilizing deep learning and YOLO architectures to detect vehicles, identify traffic accidents, and support emergency response through aerial scene monitoring.

## Final model: YOLOv11 Nano (YOLO11n)

The project team reports that the annotated Roboflow dataset was imported into Google Colab and trained using YOLOv11 Nano. The notebook records 25- and 50-epoch configurations at 640 pixels, batch size 8, and seed 42. Earlier YOLO experiments are retained as research history.

## Research overview
North Carolina A&T State University — UAV computer vision research. The project explores aerial object detection as a potential aid to traffic incident monitoring and emergency response.

## Annotated dataset
[Roboflow Universe — UAV Accident Detection](https://universe.roboflow.com/kenneths-workspace-z2z91/uav-accident-detection-123)

The final dataset workflow in the notebook downloads version 2, merges duplicate `Car` and `car` class IDs, and checks annotation structure. Corrected classes: accident, car, fire, largecar, person. The assignment requires at least 200 images and 50 contributions per student; The team reports 200 images and working annotations on Roboflow. Individual contributions and annotation quality have not been independently audited.

## Source code
[Open in Google Colab](https://colab.research.google.com/github/kodavis1-ux/UAV-Accident-Detection123/blob/main/notebooks/UAV_Vehicle_drone_detection.ipynb) | [Source notebook](notebooks/UAV_Vehicle_drone_detection.ipynb) — original experimental workflow, with credentials and saved outputs removed for safe sharing.

| Model | Training configuration recorded in notebook |
|---|---|
| YOLOv8 nano | 25 epochs, 640 pixels, batch 16 |
| YOLOv12 nano | 25- and 100-epoch configurations, 640 pixels |
| YOLOv11 medium | 25 epochs, 640 pixels, batch 8 |
| YOLOv11 nano (final dataset) | 25- and 50-epoch configurations, 640 pixels, batch 8, seed 42 |

These are configured experiments, not a claim that every run completed. Earlier experiments use different datasets and are not directly comparable. No YOLO26 training code was found in the supplied notebook.

## Running in Google Colab
1. Open the notebook in Colab using File > Upload notebook.
2. Select a GPU runtime.
3. In Colab Secrets, add `ROBOFLOW_API_KEY` and `ROBOFLOW_API_KEY_V2` with your own authorized keys and enable notebook access.
4. For the final dataset workflow, run cells starting with the installation immediately before the version 2 download (original cell index 79, zero-based), then download, inspect, correct and validate the dataset. Mount Google Drive and run the desired training configuration (25 or 50 epochs).
5. Earlier cells are historical experiments with separate datasets and paths; do not run all cells blindly.

## Results and limitations
Model weights and verified final metrics are not included in this repository. Training outputs were cleared for privacy. GPU training was not rerun during packaging. This is a research prototype, not a validated emergency-response system.
