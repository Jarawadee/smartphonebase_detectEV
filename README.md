
# Smartphone-based artificial intelligence system for automated detection of pinworm eggs in microscopy images

This repository contains the code accompanying the manuscript entitled **"Smartphone-based artificial intelligence system for automated detection of pinworm eggs in microscopy images"** (Muenjak J, Pongpanitanont P, Khampeeramao N, Thanchomnang T, Yamasaki H, Maleewong W, Janwan P).

The proposed system detects and localizes *Enterobius vermicularis* (pinworm) eggs in smartphone-captured microscopic images obtained using the Scotch tape technique. The framework consists of two main phases: (1) image classification and (2) patch-based object detection and localization.

## Overview

The proposed pipeline follows a four-stage process:

1. **Data acquisition** — Microscopic images (4,080 × 2,296 pixels) were captured at 400× magnification using an Olympus CX31 compound light microscope equipped with a smartphone camera.

2. **Data preprocessing** — Images were cropped into 500 × 500-pixel patches and partitioned into training and testing subsets at an 80:20 ratio using stratified random sampling. Data augmentation expanded the training dataset from 2,264 to 54,336 images.

3. **Model training and evaluation** — Five CNN architectures (Custom CNN, ResNet-50, MobileNet, DenseNet-121, and the proposed EVDetNet) were trained and evaluated for binary classification (pinworm egg vs. artifact). Classification performance was assessed using five-fold cross-validation, accuracy, precision, recall, F1-score, and the area under the receiver operating characteristic curve (ROC-AUC).

4. **Object detection and localization** — All five trained CNN models were integrated into a patch-based sliding-window framework to detect and localize pinworm eggs in full-resolution microscopic images. The framework incorporates grayscale intensity screening, patch classification, non-maximum suppression (NMS), and connected bounding-box merging. Localization performance was evaluated using mean Intersection over Union (mIoU), mAP@0.50, and mAP@0.50:0.95.

## Proposed Model: EVDetNet

EVDetNet is a lightweight convolutional neural network specifically designed to distinguish *Enterobius vermicularis* eggs from morphologically similar artifacts in microscopic images.

The proposed architecture integrates:

- MobileNetV3Small backbone
- Refractile Contour Stem
- Lightweight Feature Pyramid Network (LightFPN)
- Convolutional Block Attention Module (CBAM)
- Multiscale Classification Head

## Dataset

The study comprises 3,077 original microscopic images, organized into two datasets.

### 1. Image Classification Dataset (Cropped Images)

A total of 2,830 cropped microscopic images (500 × 500 pixels):

- **class0_artifact:** 1,415 images
- **class1_evegg:** 1,415 images

Dataset partitioning:

| Subset | Artifact | Pinworm egg | Total |
|---|---:|---:|---:|
| Training (80%) | 1,132 | 1,132 | 2,264 |
| Testing (20%) | 283 | 283 | 566 |
| Total | 1,415 | 1,415 | 2,830 |

The training dataset was expanded to 54,336 images through data augmentation.

### 2. Object Detection and Localization Dataset

A total of 247 original, uncropped microscopic images (4,080 × 2,296 pixels), each containing one or more *Enterobius vermicularis* eggs.

Ground-truth bounding boxes were manually annotated by medical technologists and used as the reference standard for evaluating object localization performance.

The object localization dataset was maintained separately from the classification training and testing subsets.

## Key Results

- EVDetNet achieved the highest classification accuracy, precision, recall, and F1-score of 99.82%, with a ROC-AUC of 1.00.
- EVDetNet achieved a mean five-fold cross-validation accuracy of 99.91 ± 0.12%.
- DenseNet-121 achieved the highest object localization performance, with a mean IoU of 0.6121.
- EVDetNet achieved a mean IoU of 0.6075 within the patch-based localization framework.

## Intended Use

This repository is intended to support research in deep learning, medical image analysis, automated parasite egg detection, and smartphone-assisted microscopy.

The proposed framework is a research proof of concept and is not intended to replace professional laboratory diagnosis.
