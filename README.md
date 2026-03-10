# Detection Transformer (DETR)

A small PyTorch notebook project that reproduces the core ideas of **DETR (Detection Transformer)** for object detection.

The project includes:
- a notebook implementation of a DETR-like architecture
- loading of pretrained demo weights
- image preprocessing and prediction helpers
- bounding-box visualization on a sample image

## Project structure

- `main.ipynb` — main notebook with the full DETR demo
- `images/cats.png` — local example image for detection
- `data/` — optional folder for your own test images or datasets
- `models/` — optional folder for saved models or downloaded assets
- `requirements.txt` — Python dependencies

## Requirements

- Python 3.10+
- pip
- internet access for downloading pretrained DETR weights from Facebook AI's public URL

## Setup

Create and activate a virtual environment, then install the dependencies.

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

### Windows CMD

```bat
python -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Run the notebook

### Start Jupyter

```bash
jupyter notebook
```

Then open `main.ipynb` and run the cells from top to bottom.

## Default example image

The notebook is configured to run on the local image:

- `images/cats.png`

You can also switch to your own file in the image-loading cell, for example:

```python
image_source = 'data/my_image.jpg'
```

## What the notebook does

1. Defines a DETR-style model with a ResNet-50 backbone and transformer
2. Loads pretrained demo weights
3. Preprocesses the input image
4. Predicts object classes and bounding boxes
5. Draws the detected objects on the image

## Publish to Git

Suggested Git workflow:

```bash
git init
git add README.md requirements.txt .gitignore main.ipynb images/cats.png data/.gitkeep models/.gitkeep
git commit -m "Prepare DETR notebook project for publication"
```

If you want to push to GitHub:

```bash
git remote add origin <your-repository-url>
git branch -M main
git push -u origin main
```

## Notes

- The pretrained weights are downloaded at runtime and are **not** stored in this repository.
- Large datasets and generated files should stay out of Git.
- `data/` and `models/` are kept in the repo with placeholder files so the structure stays clear.

## Acknowledgements

- [DETR: End-to-End Object Detection with Transformers](https://github.com/facebookresearch/detr)
- PyTorch and TorchVision
- COCO class labels used for visualization

