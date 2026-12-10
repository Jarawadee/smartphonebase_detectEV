# EVDetNet: A Domain-Guided Geometric Feature Transformation Framework for Automated Enterobius vermicularis Egg Detection in Smartphone Microscopy

## Overview

This repository contains the source code accompanying the manuscript entitled **“EVDetNet: A Domain-Guided Geometric Feature Transformation Framework for Automated Enterobius vermicularis Egg Detection in Smartphone Microscopy.”**

The proposed framework is designed to automatically classify and localize *Enterobius vermicularis* (pinworm) eggs in smartphone-acquired microscopy images obtained using the Scotch tape technique.

EVDetNet incorporates the concept of Expert Domain Transformation (EDT), which translates domain-specific parasitological knowledge into computational feature extraction mechanisms to enhance morphology-related representations within a convolutional neural network.

## Authors

Jarawadee Muenjak, Pongphan Pongpanitanont, Natthida Khampeeramao, Tongjit Thanchomnang, Sakhone Laymanivong, Wanchai Maleewong, and Penchom Janwan.

## Project Workflow

The proposed framework consists of four main stages:

1. **Data acquisition:** Microscopic images were acquired using an Olympus CX31 light microscope at 400× magnification and a smartphone camera, producing images with a resolution of 4,080 × 2,296 pixels.

2. **Data preprocessing:** Images were cropped into 500 × 500-pixel patches and divided into training and testing subsets using an 80:20 stratified split. Data augmentation expanded the training dataset from 2,264 to 54,336 images.

3. **Model development and classification:** Five CNN architectures were developed and evaluated for binary classification of pinworm eggs and background artifacts.

4. **Patch-based object detection:** Trained classification models were integrated into a sliding-window framework to detect and localize pinworm eggs in full-resolution microscopy images.

## Model Architectures

The following CNN architectures are included:

- Custom CNN
- ResNet-50
- MobileNet
- DenseNet-121
- EVDetNet (proposed model)

The proposed EVDetNet architecture comprises five principal components:

- MobileNetV3Small backbone
- Refractile Contour Stem
- Lightweight Feature Pyramid Network (LightFPN)
- Convolutional Block Attention Module (CBAM)
- Multiscale classification head

## Repository Contents

| File | Description |
|---|---|
| Model_EVDetNet_(Image_classification)_2026_12_10.ipynb | Data preprocessing, augmentation, model development, training, cross-validation, and image classification evaluation. |
| Model_EVDetNet_(Object_detection)_2026_12_10.ipynb | Patch-based sliding-window detection, bounding-box post-processing, localization evaluation, and statistical comparison. |

## Dataset Summary

The study uses two datasets:

- **Image classification dataset:** 2,830 cropped microscopy images, comprising 1,415 pinworm egg images and 1,415 artifact images.
- **Object detection evaluation dataset:** 247 uncropped microscopy images containing one or more pinworm eggs, with expert-annotated ground-truth bounding boxes.

The classification dataset was divided into 2,264 training images and 566 independent test images.

## Experimental Configuration

| Parameter | Configuration |
|---|---|
| Development platform | Google Colaboratory |
| GPU | NVIDIA Tesla T4 |
| Model input size | 64 × 64 × 3 |
| Training epochs | 100 |
| Batch size | 100 |
| Validation split | 0.20 |
| Cross-validation | Five-fold |
| Sliding-window size | 500 × 500 pixels |
| Sliding-window stride | 50 pixels |
| Classification confidence threshold | 0.95 |
| NMS IoU threshold | 0.10 |

## Software Requirements

- Python
- TensorFlow
- Keras
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- SciPy

## Usage

1. Download the source code and the corresponding microscopy image datasets.
2. Upload the datasets to Google Drive.
3. Open the image classification notebook in Google Colaboratory.
4. Enable GPU acceleration and mount Google Drive.
5. Modify the dataset and output paths according to the local directory structure.
6. Execute the classification notebook to train and evaluate the CNN models.
7. Save the trained model weights.
8. Open the object detection notebook and configure the paths to the trained models, full-resolution microscopy images, and expert-annotated reference images.
9. Execute the detection and evaluation procedures.

## Evaluation Metrics

Image classification performance is evaluated using accuracy, precision, recall, F1-score, confusion matrices, and ROC-AUC.

Object detection performance is evaluated using intersection over union (IoU), mean average precision at an IoU threshold of 0.50 (mAP@0.50), and mean average precision across IoU thresholds from 0.50 to 0.95 (mAP@0.50:0.95).

## Key Results

EVDetNet achieved 99.82% accuracy, precision, recall, and F1-score, with a ROC-AUC of 1.00 on the independent classification test set.

For full-frame object detection, EVDetNet achieved a reported mean IoU of 0.6075, demonstrating competitive localization performance compared with DenseNet-121 and MobileNet.

## Ethical Approval

The study was approved by the Ethics Committee in Human Research, Walailak University, Thailand (Protocol No. WUEC-23-051-01, approved on February 20, 2023). Written informed consent was obtained from the parents or legal guardians of participating children before specimen collection.

## Funding

This work was supported by:

- Walailak University Graduate Scholarships (Grant 09/2025).
- Walailak University Graduate Research Fund (Grant CGS-RF-2026/11).
- National Research Council of Thailand (NRCT), High-Potential Research Team Grant Program (Contract N42A670561).

## Citation

If you use this code or framework in your research, please cite the associated manuscript and repository record once their permanent bibliographic information and DOI become available.

## Contact

**Corresponding author:** Penchom Janwan

Walailak University, Thailand

Email: penchom.ja@wu.ac.th

## Disclaimer

This framework was developed for research purposes and has not been established as a standalone clinical diagnostic system.
