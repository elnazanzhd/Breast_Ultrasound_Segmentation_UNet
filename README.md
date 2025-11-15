
# Breast Ultrasound Segmentation with UNet (PyTorch)

This repository contains a clean, minimal, and fully reproducible
implementation of UNet for breast ultrasound lesion segmentation.\
The purpose of this project is to build a solid baseline that is easy to
read, easy to modify, and suitable for learning or further
experimentation.

The dataset used in this project is publicly available on Kaggle:\
**Breast Ultrasound Images Dataset**\
https://www.kaggle.com/datasets/sabahesaraki/breast-ultrasound-images-dataset

------------------------------------------------------------------------

## About UNet

UNet is widely used in biomedical image segmentation because it performs
well on limited datasets and noisy modalities like ultrasound. Its
architecture combines:

-   **A contracting (encoder) path** that extracts deep semantic
    features.
-   **An expanding (decoder) path** that restores spatial resolution.
-   **Skip connections** that link encoder and decoder stages to improve
    edge localization and preserve fine details.

This structure allows UNet to detect subtle lesion boundaries while
still understanding the overall context of the breast ultrasound image.

------------------------------------------------------------------------

## Project Structure

    unet-ultrasound-seg/
    │
    ├─ src/
    │   └─ model_unet.py        # UNet architecture
    │
    ├─ notebooks/
    │   └─ seg.ipynb            # main notebook for loading data, training, and inference
    │
    │
    ├─ samples/                 
    │
    └─ README.md

At this stage, the project does not include a `checkpoints/` directory
or a standalone training script; the entire workflow runs inside the
notebook.

------------------------------------------------------------------------

## Dataset Preparation

1.  Download the dataset from Kaggle.\
2.  Place the files as follows:

```{=html}
<!-- -->
```
    data/
      images/
        *.png
      masks/
        *.png

Images and masks must share the same filenames.\
Masks should be binary (0 = background, 255 = lesion), and the notebook
will convert them to 0/1 during preprocessing.

------------------------------------------------------------------------

## Training & Inference

All training happens inside the notebook:

    notebooks/seg.ipynb

The notebook includes:

-   data loading and preprocessing\
-   train/validation splitting\
-   UNet construction\
-   training loop\
-   Dice score calculation\
-   prediction visualization\
-   saving sample outputs



------------------------------------------------------------------------



## Installation

Install the required dependencies:

``` bash
pip install -r requirements.txt
```

Ensure your PyTorch installation matches your system's CUDA version if
running on GPU.

------------------------------------------------------------------------

## Notes

-   The project intentionally avoids unnecessary frameworks and focuses
    on clarity.\
-   Data and models are excluded from Git versioning to keep the
    repository clean.\

