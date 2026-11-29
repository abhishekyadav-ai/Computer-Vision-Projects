# Computer Vision Projects

A collection of computer vision projects built with Python, OpenCV and PyTorch. Each project lives in its own folder with its own README, so it can be run independently.

## Projects

| Project | Description | Tech |
|---------|-------------|------|
| [Burglar Detection](Burglar-Detection/) | Detects motion in video footage using frame differencing, draws bounding boxes and saves the frames where motion occurs | Python, OpenCV |
| [Object Detection](Object-Detection-Tracking/) | Detects everyday objects in images, a live webcam feed and video files using a pretrained YOLOv8 model | Python, OpenCV, YOLOv8 |
| [Image Segmentation](Image-Segmentation/) | U-Net built from scratch that separates pets from their background pixel by pixel, reaching a validation IoU of 0.8622 on Oxford-IIIT Pet | Python, PyTorch, Albumentations |

More projects will be added here as I build them.

## Getting Started

Clone the repository:

```bash
git clone https://github.com/abhishekyadav-ai/Computer-Vision-Projects.git
cd Computer-Vision-Projects
```

Create and activate a virtual environment (Windows):

```bash
python -m venv venv
venv\Scripts\activate
```

On macOS or Linux, activate it with `source venv/bin/activate` instead.

Then open the folder of the project you want to run and follow its README, which lists the dependencies and the commands to run it. For example:

```bash
cd Object-Detection-Tracking
pip install ultralytics opencv-python
python simple_object_detection.py
```

## Repository Structure

```
Computer-Vision-Projects/
├── Burglar-Detection/
│   ├── burglar_detection.py
│   ├── requirements.txt
│   └── README.md
├── Object-Detection-Tracking/
│   ├── simple_object_detection.py
│   ├── live_camera_feed.py
│   ├── multi_object_detection.py
│   ├── street.mp4
│   ├── bottles.mp4
│   └── README.md
├── Image-Segmentation/
│   ├── U-Net-Oxford-Pets.ipynb
│   ├── prediction.png
│   └── README.md
├── .gitignore
└── README.md
```

## Author

Abhishek Yadav
GitHub: [abhishekyadav-ai](https://github.com/abhishekyadav-ai)