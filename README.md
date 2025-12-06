# Brain Tumor Detection and Segmentation using YOLOv11

A state-of-the-art brain tumor detection and segmentation system using YOLOv11 with advanced preprocessing techniques on the Figshare Brain Tumor dataset.

## Overview

This project implements an automated brain tumor detection and segmentation system that can classify three types of brain tumors from T1-weighted contrast-enhanced MRI images:
- **Meningioma**
- **Glioma**
- **Pituitary Tumor**

## Dataset

- **Source**: Figshare Brain Tumor Dataset
- **Total Images**: 3,064 T1-weighted contrast-enhanced MRI images
- **Patients**: 233
- **Image Resolution**: 512×512 pixels
- **Class Distribution**:
  - Meningioma: 708 slices (23.11%)
  - Glioma: 1,426 slices (46.54%)
  - Pituitary: 930 slices (30.35%)

## Features

- **Advanced Preprocessing Pipeline**:
  - Log transformation for intensity enhancement
  - Histogram equalization for contrast improvement
  - Edge-based ROI extraction using Canny edge detection
  - Morphological dilation for complete tumor coverage

- **YOLOv11 Architecture**:
  - Hybrid backbone with CNN + Vision Transformers (ViT)
  - C2PSA modules for enhanced spatial focus
  - SPFF blocks for multi-scale information aggregation
  - Real-time inference capability

- **Comprehensive Evaluation**:
  - Bounding box detection
  - Instance segmentation
  - Multi-class classification
  - Performance metrics (Precision, Recall, mAP)

## Project Structure

```
yolo3/
├── dataset/
│   └── data/                      # Original MATLAB .mat files
├── processed_data/                # Preprocessed images and visualizations
├── yolo_dataset/                  # YOLO format dataset
│   ├── train/
│   │   ├── images/
│   │   └── labels/
│   ├── val/
│   │   ├── images/
│   │   └── labels/
│   ├── test/
│   │   ├── images/
│   │   └── labels/
│   └── brain_tumor.yaml           # Dataset configuration
├── runs/
│   └── segment/
│       └── brain_tumor_yolov11/   # Training results
├── Brain_Tumor_Detection_Segmentation_YOLOv11.ipynb
├── yolo11n-seg.pt                 # Pre-trained model weights
└── README.md
```

## Requirements

- Python 3.8+
- PyTorch
- Ultralytics YOLOv11
- OpenCV
- NumPy
- Matplotlib
- h5py
- scikit-learn
- Pillow
- pandas

## Installation

1. Clone this repository
2. Install required packages:
```bash
pip install torch torchvision torchaudio
pip install ultralytics
pip install opencv-python numpy matplotlib h5py scikit-learn pillow pandas
```

## Usage

### Training

The main notebook `Brain_Tumor_Detection_Segmentation_YOLOv11.ipynb` contains the complete pipeline:

1. **Environment Setup**: Hardware configuration and library imports
2. **Dataset Exploration**: Statistical analysis and visualization
3. **Preprocessing**: Advanced image enhancement pipeline
4. **YOLO Dataset Preparation**: Convert MATLAB format to YOLO format
5. **Model Training**: Train YOLOv11 segmentation model
6. **Evaluation**: Comprehensive performance analysis
7. **Visualization**: Prediction results and comparisons

### Quick Start

```python
from ultralytics import YOLO

# Load trained model
model = YOLO('runs/segment/brain_tumor_yolov11/weights/best.pt')

# Predict on new image
results = model.predict('path/to/mri_image.jpg', conf=0.25)

# Display results
results[0].show()
```

## Model Performance

### Overall Metrics

| Metric | Box Detection | Segmentation |
|--------|--------------|--------------|
| Precision | 0.8984 | 0.9005 |
| Recall | 0.8561 | 0.8583 |
| mAP@0.5 | 0.9232 | 0.9250 |
| mAP@0.5:0.95 | 0.6532 | 0.6447 |

### Class-wise Performance (Segmentation)

| Class | Precision | Recall | mAP@0.5 |
|-------|-----------|--------|---------|
| Meningioma | 0.9467 | 0.8963 | 0.9671 |
| Glioma | 0.8504 | 0.7316 | 0.8338 |
| Pituitary | 0.9044 | 0.9470 | 0.9739 |

### Inference Time

- **Average**: ~77 ms per image
- **Range**: 66-158 ms
- **Suitable for real-time clinical applications**

## Training Configuration

- **Epochs**: 50
- **Image Size**: 512×512
- **Batch Size**: 16
- **Learning Rate**: 0.0001
- **Optimizer**: SGD with momentum (0.9)
- **Weight Decay**: 0.0005
- **Dataset Split**: 70% train, 15% val, 15% test

## Preprocessing Pipeline

1. **Log Transformation**: Enhances low-intensity tumor regions
2. **Histogram Equalization**: Improves overall contrast
3. **Edge Detection**: Canny edge detection for ROI extraction
4. **Morphological Operations**: Dilation to ensure complete tumor coverage
5. **Normalization**: Standardize pixel intensity values

## Clinical Applications

- **Emergency Diagnostics**: Fast inference enables immediate diagnosis
- **Surgical Planning**: Precise tumor boundaries aid in procedure planning
- **Treatment Monitoring**: Track tumor progression over time
- **Second Opinion**: Assist radiologists with automated classification

## Results Visualization

The project generates comprehensive visualizations:
- Class distribution charts
- Preprocessing pipeline comparison
- Training curves and metrics
- Confusion matrices
- Prediction results with ground truth comparison
- Inference time analysis

## References

- Figshare Brain Tumor Dataset
- YOLOv11 Architecture (Ultralytics)
- Research Paper: s41598-025-13155-4.pdf

## License

This project is for educational and research purposes.

## Acknowledgments

- Dataset providers: Figshare Brain Tumor Dataset
- Ultralytics team for YOLOv11 framework
- AASTU Final Year Project

## Contact

For questions or collaboration, please reach out through the repository.
