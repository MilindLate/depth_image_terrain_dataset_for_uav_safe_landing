# Depth Image Terrain Dataset for UAV Safe Landing

A public dataset of aerial depth images and terrain data designed to train and evaluate computer vision and machine learning models for autonomous Unmanned Aerial Vehicle (UAV) safe landing zone detection.

## 📥 Download Dataset

The complete dataset is hosted via GitHub Releases (`v1.0.0`):

* **[Download Dataset v1.0 (`depth_image_terrain_dataset_for_uav_safe_landing.zip` — 187 MB)](https://github.com)**

### Quick Download & Extract via Terminal

```bash
# Download the dataset archive
wget https://github.com

# Unzip into a dataset directory
unzip depth_image_terrain_dataset_for_uav_safe_landing.zip -d uav_depth_dataset
```

## 📂 Dataset Overview

* **Task:** Safe Landing Zone (SLZ) Detection / Terrain Segmentation / Traversability Estimation
* **Modality:** Depth Imagery
* **Archive Size:** 187 MB (`.zip`)
* **Version:** `v1.0.0`

```text
depth_image_terrain_dataset_for_uav_safe_landing/
├── images/        # Depth image frames
├── labels/        # Ground-truth annotations / masks
└── README.md
```

## 🚀 Intended Use

This dataset is built for researchers and developers working on:
* Autonomous drone landing spot identification and hazard avoidance.
* Depth-based terrain flatness and slope estimation.
* Training lightweight real-time segmentation or object detection models (e.g., YOLO-seg, U-Net) for onboard UAV deployment.

## 📝 Citation

If you use this dataset in your research, academic paper, or project, please cite it as:

```bibtex
@misc{late2026uavdepth,
  author       = {Milind Late},
  title        = {Depth Image Terrain Dataset for UAV Safe Landing},
  year         = {2026},
  publisher    = {GitHub},
  howpublished \(= {\url{https://github.com/MilindLate/depth_image_terrain_dataset_for_uav_safe_landing}},\)
  note         = {Version 1.0.0}
}
```

## 📄 License

This dataset is made publicly available for research and development. Please refer to the repository terms or contact the author for commercial usage inquiries.
