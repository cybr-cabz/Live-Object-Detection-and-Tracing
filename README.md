# Machine Learning Object Detection App

## Developer
- Dan Ranier Cababan, BSCS3C

## Overview
This repository includes `machine-learning.py`, a Streamlit-based live object detection app using YOLOv8.

## Features
- Live webcam object detection and tracking
- Choice of YOLOv8 model versions:
  - `yolov8n.pt`
  - `yolov8s.pt`
  - `yolov8m.pt`
- Configurable confidence threshold via sidebar slider
- Automatic saving of annotated images when non-person objects are detected
- Saved captures are stored in `saved_detections/`

## How It Works
- The app loads a YOLO model using `ultralytics.YOLO(model_name)`
- It receives video frames from the webcam via `streamlit-webrtc`
- Detection is performed with `model.track(...)`
- Results are displayed in real time with bounding boxes
- If a non-person object is detected, the app starts a 3-second countdown and saves an annotated image

## Required Files
- `machine-learning.py`
- `yolov8n.pt`
- `yolov8s.pt`
- `yolov8m.pt`
- `saved_detections/` folder (created automatically by the app)

## Dependencies
Install the required Python packages before running the app:
```bash
pip install streamlit streamlit-webrtc ultralytics opencv-python av
```

## Run the App
```bash
streamlit run machine-learning.py
```

## Notes
- The file `yolov8l.pt` exists in the repository but is not currently used by `machine-learning.py`.
- If a selected model file is missing, the app may fail to load or attempt to download the model.
- Keep the listed `.pt` files in the same directory as `machine-learning.py` for reliable local execution.
