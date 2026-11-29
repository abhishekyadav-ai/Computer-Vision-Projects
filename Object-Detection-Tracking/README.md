# Object Detection with YOLOv8

Detect everyday objects in an image, a live camera feed and a video file using a pretrained YOLOv8 model, OpenCV and Python.

Each script is short and does one job, so you can read it top to bottom and see exactly how detection works.

## Demo

| Input | Link |
|-------|------|
| Street video used by `multi_object_detection.py` | [street.mp4](street.mp4) |
| Bottles video | [bottles.mp4](bottles.mp4) |

Annotated output previews will be added here soon.

## What's Inside

| Script | What it does | Input |
|--------|--------------|-------|
| `simple_object_detection.py` | Detects objects in a single image and shows the result | Image file |
| `live_camera_feed.py` | Detects objects in real time from your webcam | Webcam |
| `multi_object_detection.py` | Detects multiple objects frame by frame in a video | Video file |

## How It Works

All three scripts use **YOLOv8n**, the smallest and fastest model in the YOLOv8 family. It is pretrained on the COCO dataset, so it already recognises 80 common classes such as person, car, bottle, chair and laptop. No training is needed.

The image script runs the model once. The camera and video scripts repeat the same loop:

1. Read a frame with OpenCV
2. Pass the frame to YOLOv8 to get boxes, class names and confidence scores
3. Draw the results on the frame with `results[0].plot()`
4. Show the frame in a window and repeat until you press `q`

## Setup

You need Python 3.8 or newer.

```bash
# Create and activate a virtual environment (recommended)
python -m venv venv
venv\Scripts\activate          # Windows
source venv/bin/activate       # macOS / Linux

# Install the dependencies
pip install ultralytics opencv-python
```

The model file `yolov8n.pt` downloads automatically the first time you run a script, so you do not need to download it yourself.

## How to Run

Run these from inside this folder.

**Image**
```bash
python simple_object_detection.py
```
Change the image filename inside the script to use your own picture. Press any key to close the window.

**Live camera**
```bash
python live_camera_feed.py
```
Uses your default webcam. Press `q` to quit.

**Video**
```bash
python multi_object_detection.py
```
Reads `street.mp4` and resizes the display to 1280x720. Press `q` to quit.

## Project Structure

```
Object-Detection-Tracking/
├── simple_object_detection.py
├── live_camera_feed.py
├── multi_object_detection.py
├── street.mp4
└── bottles.mp4
```

## Tech Stack

- Python
- OpenCV for reading frames and displaying results
- Ultralytics YOLOv8 for detection
