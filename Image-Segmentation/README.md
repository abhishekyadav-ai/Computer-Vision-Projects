# Image Segmentation with U-Net

A U-Net built from scratch in PyTorch that separates a pet from its background, pixel by pixel, using the Oxford-IIIT Pet dataset.

Instead of drawing a box around an object, segmentation labels every pixel. The model here answers one question for each pixel: is this part of the pet, or the background?

## Demo

Each row shows the original image, the ground truth mask in green and the model prediction in red.

![Prediction results](prediction.png)

## Results

| Metric | Validation score |
|--------|------------------|
| IoU | 0.8622 |

IoU (Intersection over Union) measures how much the predicted mask overlaps the true mask. A score of 1 means a perfect match, and 0 means no overlap.

## Dataset

[Oxford-IIIT Pet](https://www.robots.ox.ac.uk/~vgg/data/pets/) is loaded directly through `torchvision`, with its segmentation masks.

- The original masks (trimaps) have three labels: pet, background and border
- I converted them to a binary mask: pet (labels 2 and 3) vs background (label 1)
- The trainval split is divided 90% training and 10% validation with a fixed seed (42), so results are reproducible
- The test split is kept separate

## Model

The model is a standard U-Net with three ideas:

- **Encoder:** repeated convolution and max pooling shrink the image so the network learns what is in it
- **Decoder:** transposed convolutions grow the features back to full size so the network learns where things are
- **Skip connections:** features from each encoder stage are joined to the matching decoder stage, which keeps fine details like edges and fur

Each block is two 3x3 convolutions with Batch Normalisation and ReLU. The final 1x1 convolution outputs one channel, which becomes the mask after a sigmoid and a 0.5 threshold.

## Training Setup

| Setting | Value |
|---------|-------|
| Image size | 384 x 384 (resized and padded) |
| Augmentation | Horizontal and vertical flip, 90 degree rotation, colour jitter, Gaussian blur |
| Normalisation | ImageNet mean and standard deviation |
| Loss | Binary Cross-Entropy + Dice loss |
| Optimiser | AdamW (learning rate 2e-4, weight decay 1e-4) |
| Scheduler | Cosine annealing |
| Batch size | 8 (training), 6 (validation) |
| Epochs | 10 |
| Hardware | GPU on Kaggle |

BCE and Dice are used together because the background usually covers most of the image. Dice focuses on the overlap of the pet itself, so the model cannot score well by predicting only background.

## How to Run

```bash
pip install torch torchvision albumentations opencv-python matplotlib tqdm pillow
```

1. Open `U-Net-Oxford-Pets.ipynb` in Jupyter or upload it to Kaggle
2. Turn on a GPU (training on CPU is very slow)
3. Run all cells from top to bottom. The dataset downloads automatically on the first run

The last cell loads the best saved checkpoint and plots random predictions.

## Project Structure

```
Image-Segmentation/
├── U-Net-Oxford-Pets.ipynb
├── prediction.png
└── README.md
```

## Tech Stack

- Python
- PyTorch
- Albumentations for augmentation
- OpenCV for drawing mask outlines
- Matplotlib for plots