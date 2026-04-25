# Satellite Parking Slot Detection and Extraction Pipeline

## Overview

![Sample Output: Detected and Recovered Parking Slots](outputs/ge_0004_quimper_parking_tourbie_png.rf.QjomIsUyWPGS3gcAEIKP.png)

Welcome to the Satellite Parking Slot Detection and Extraction Pipeline. This project represents an end-to-end computer vision system designed to accurately map parking slots from aerial and satellite imagery. 

While standard deep learning models perform well on clearly visible, occupied parking spaces, they frequently struggle with empty slots, low-contrast street parking, and regions with sparse visual features. To solve this, I developed a custom pipeline that pairs state-of-the-art deep learning architectures (YOLOv8-OBB and U-Net) with a robust mathematical post-processing engine. This geometric engine actively reasons about the spatial relationships of the detected objects to infer and recover missing parking slots, significantly boosting recall without sacrificing precision.

This project was built to demonstrate advanced proficiency in applied artificial intelligence, specifically in handling the inherent failure modes of standard neural networks by integrating domain-specific geometric logic.

## Technical Architecture

The system operates in a multi-stage pipeline:

1. **Semantic Segmentation (U-Net)**
   Produces a binary mask of parkable areas, clearly defining where parking slots can theoretically exist and filtering out roads, buildings, and vegetation.

2. **Oriented Object Detection (YOLOv8-OBB)**
   A YOLOv8 model fine-tuned for Oriented Bounding Boxes (OBB) detects visible parking slots, classifying them as either empty or occupied. It effectively captures the dimensions, centers, and angles of the slots.

3. **Custom Geometric Post-Processing Engine**
   This is the core algorithmic component I developed to bridge the gap between model predictions and real-world ground truth. The engine executes a four-stage recovery process:
   
   * **Spot Clustering and Row Estimation:** Groups individual YOLO detections into coherent rows based on orientation and spatial proximity, calculating per-row spacing and depth.
   * **Gap Filling and Extrapolation:** Walks along the established row axes bidirectionally. It uses distance transform arrays to ensure placements remain within the valid parking mask, filling internal gaps and extending rows where the neural network failed to detect slots.
   * **Uncovered Mask Recovery:** Identifies valid parking regions where the model produced zero detections. It utilizes Principal Component Analysis (PCA) on the mask shape to determine the dominant axis and propagates slot generation accordingly.
   * **Deduplication and Validation:** Merges overlapping slots using polygon intersection calculations and validates all center points against the segmented mask, ensuring high precision.

## Repository Structure

* `geometric_engine.py`: The core post-processing logic containing the clustering, extrapolation, and recovery algorithms.
* `parking_spot_obb_training.ipynb`: The training pipeline for the YOLOv8-OBB model, handling dataset loading, model fine-tuning, and performance evaluation.
* `implementation_slot_extraction.md`: Comprehensive technical documentation detailing the math, logic, and architecture behind the post-processing layer.
* `data.yaml`: Dataset configuration for training the YOLO model.

## Core Competencies Demonstrated

This project highlights several key areas of my expertise in artificial intelligence and computer vision:

* **Applied Deep Learning:** Training and deploying state-of-the-art models (YOLOv8) for oriented object detection.
* **Algorithmic Problem Solving:** Designing complex, multi-stage heuristics to compensate for the limitations of pure deep learning approaches.
* **Spatial and Geometric Reasoning:** Utilizing OpenCV, distance transforms, connected components, and PCA to analyze shapes and spatial distributions mathematically.
* **System Architecture:** Building modular, scalable pipelines where machine learning and classical computer vision complement each other to achieve production-ready accuracy.

## Usage

To utilize the geometric engine, provide an input aerial image, its corresponding binary mask, and the trained YOLOv8-OBB model weights. The engine will process the inputs and generate a comprehensive map of all parking slots, outputting visualized results and coordinate data.

## Conclusion

By combining the feature extraction capabilities of modern neural networks with strict geometric reasoning, this pipeline provides a highly reliable solution for automated urban mapping. It reflects my approach to AInot just training models, but building robust systems that understand and adapt to the underlying structure of the data.
