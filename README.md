# Depth Image Terrain Dataset for UAV Safe Landing

[![DOI](https://zenodo.org)](https://doi.org)

A public dataset of aerial depth images designed for computer vision and machine learning research in Unmanned Aerial Vehicle (UAV) terrain analysis and safe landing zone detection.

## 📥 Download Dataset

The complete dataset is hosted via GitHub Releases (`v1.0.0`) and archived on [Zenodo](https://doi.org):

* **[Download Dataset v1.0 (`depth_image_terrain_dataset_for_uav_safe_landing.zip` — 187 MB)](https://github.com)**

### Quick Download & Extract via Terminal

```bash
# Download the dataset archive
wget https://github.com

# Unzip into a dataset directory
unzip depth_image_terrain_dataset_for_uav_safe_landing.zip -d uav_depth_dataset
```

## 📂 Dataset Overview

* **Contents:** Raw / processed aerial depth images only (unlabeled)
* **Modality:** Depth Imagery
* **Archive Size:** 187 MB (`.zip`)
* **Version:** `v1.0.0`
* **DOI:** `10.5281/zenodo.25750187`

```text
depth_image_terrain_dataset_for_uav_safe_landing/
└── images/        # Aerial depth image frames (unlabeled)
```

## 🚀 Intended Use

This unlabeled depth dataset is suitable for:
* Custom annotation and labeling for Safe Landing Zone (SLZ) detection or terrain segmentation.
* Self-supervised, semi-supervised, or unsupervised terrain representation learning.
* Depth-based terrain flatness, roughness, and slope estimation experiments.

## 📝 Citation

If you use this dataset in your research, academic paper, or project, please cite it using the Zenodo DOI:

```bibtex
@dataset{late2026uavdepth,
  author       = {Milind Late},
  title        = {Depth Image Terrain Dataset for UAV Safe Landing},
  year         = {2026},
  publisher    = {Zenodo},
  version      = {v1.0.0},
  doi          = {10.5281/zenodo.25750187},
  url          = {https://doi.org}
}
```

## 📄 License

This dataset is made publicly available for research and development. Please refer to the repository terms or contact the author for commercial usage inquiries.
