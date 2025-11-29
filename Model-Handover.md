# Model Handover Guide

## Prov-GigaPath_HRSeg: AI-Driven Atherosclerosis Plaque Segmentation

---

## Table of Contents

1.  [Executive Summary](#executive-summary)
2. [Quick Start](#quick-start)
3. [Environment Setup](#environment-setup)
4. [Data Pipeline](#data-pipeline)
5. [Training Guide](#training-guide)
6. [Inference Guide](#inference-guide)
7. [Evaluation & Metrics](#evaluation--metrics)
8. [Configuration Reference](#configuration-reference)
9. [Troubleshooting](#troubleshooting)
10. [Future Work](#future-work)
11. [References & Resources](#references--resources)

---

## Executive Summary

### Project Purpose

This project provides an AI-powered pipeline for automated segmentation of atherosclerotic plaque regions in whole-slide images (WSI). It is designed for researchers at the University of Ottawa Heart Institute to streamline plaque analysis workflows. 

### Current State

| Aspect | Status |
|--------|--------|
| **Model Training** | ✅ Functional |
| **Inference Pipeline** | ✅ Functional |
| **Fine-tuning** | ✅ Functional |
| **Desktop Application** | ✅ Functional (Electron + React) |
| **Backend API** | 🟡 Basic (Flask, ready for expansion) |

### Key Metrics

- **Architecture:** DINOv2-ViT Giant (1.5B params) + FiLM Decoder
- **Input:** 256×256 px tiles from WSIs
- **Output:** Per-pixel segmentation masks
- **Primary Metric:** F1 Score for v1.0, Dice Score for v2.0

### Known Limitations

- Requires GPU with sufficient VRAM (recommended: 16GB+)
- Large WSIs require significant processing time
- Currently optimized for plaque segmentation; other tissue types may need fine-tuning

> 📖 **For detailed model architecture, see [Model Architecture Wiki](./Model-Architecture-Wiki.md)**

---

## Quick Start

### Google Colab (Recommended)

The easiest way to run the pipeline is via the provided Colab notebook:

📓 **[Open workflow. ipynb in Colab](https://colab.research. google.com/drive/1CZeEeDWHyMiRb0DMe_UNh7Qlj7Ov194t? usp=sharing)**

### Local Training (Minimal Example)

```bash
cd prov-gigapath_HRSeg

python main.py \
    --epochs 100 \
    --NUM_CLASSES 2 \
    --slide_dir_train ./data/train_tiled/slides \
    --mask_dir_train ./data/train_tiled/masks \
    --slide_dir_val ./data/val_tiled/slides \
    --mask_dir_val ./data/val_tiled/masks
```

### Local Inference (Minimal Example)

```bash
python inference.py \
    --checkpoint best_model.pth \
    --val_dir ./data/test_tiled/slides \
    --out_root ./predictions
```

---

## Environment Setup

### Google Colab Setup (Recommended)

The workflow is designed to run on Google Colab with Google Drive integration. 

**1. Mount Google Drive**

```python
from google.colab import drive
drive.mount('/content/drive', force_remount=True)
```

**2. Add project to Python path**

```python
import sys
project_root = '/content/drive/MyDrive/prov-gigapath_HRSeg/'
sys.path. append(project_root)
```

**3. Install PyTorch with CUDA 12.4**

```bash
pip install torch==2.6.0 torchvision==0. 21.0 torchaudio==2. 6.0 \
    --index-url https://download. pytorch.org/whl/cu124
```

**4. Install other dependencies**

```bash
pip install seaborn einops timm huggingface_hub opencv-python \
    albumentations segmentation-models-pytorch pandas matplotlib \
    fairscale monai openslide-python openslide-bin pyvips tqdm "numpy<2"
```

**5. Install system libraries**

```bash
apt-get update -y
apt-get install -y libvips
```

**6. Install Flash Attention**

Use prebuilt wheels compatible with your CUDA/Python/PyTorch versions:

```bash
# Check versions first
nvcc --version
python --version
pip show torch

# Install compatible flash-attn wheel
uv pip install https://github.com/mjun0812/flash-attention-prebuild-wheels/releases/download/v0.0.8/flash_attn-2.4.3+cu124torch2.6-cp312-cp312-linux_x86_64.whl
```

### Hardware Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **GPU** | 8GB VRAM | 16GB+ VRAM (Colab Pro recommended) |
| **RAM** | 16GB | 32GB+ |
| **Storage** | 50GB | 200GB+ (for WSI datasets) |

### Software Requirements

| Software | Version |
|----------|---------|
| Python | 3.12 |
| PyTorch | 2.6.0 |
| CUDA | 12.4 |
| NumPy | <2. 0 (1.26. 4 recommended) |
| Node.js | 18+ (for frontend only) |

### Local Installation

**1. Clone the repository**

```bash
git clone https://github.com/CapstoneCNO/Capstone-2. 0_SOURCE_CODE.git
cd Capstone-2.0_SOURCE_CODE
```

**2. Install Python dependencies**

```bash
pip install -r requirements.txt
cd prov-gigapath_HRSeg
pip install -r requirements.txt
```

**3. Set up HuggingFace token**

```bash
export HF_TOKEN="your_huggingface_token"
```

---

## Data Pipeline

### Overview

The data pipeline consists of three main steps:
1. **Convert** — Transform `. tif` WSIs to OpenSlide-compatible format
2. **Tile** — Break WSIs into 256×256 px tiles at the appropriate level
3. **Align** — Ensure image and mask tiles match

### Directory Structure

```
data/
├── train_processed/          # Converted WSIs
│   ├── slides/
│   │   ├── plaqueImage1.tif
│   │   └── ... 
│   └── masks/
│       ├── mask_plaqueImage1.tif
│       └── ...
├── train_tiled/              # Tiled data (ready for training)
│   ├── slides/
│   │   ├── plaqueImage1/
│   │   │   └── output/
│   │   │       ├── 00000x_00000y. png
│   │   │       └── ...
│   │   └── ... 
│   └── masks/
│       ├── plaqueImage1/
│       │   └── output/
│       │       ├── 00000x_00000y. png
│       │       └── ... 
│       └── ... 
├── val_processed/
├── val_tiled/
└── ... 
```

### Step 1: Convert WSI Format

Convert `. tif` files to OpenSlide-compatible pyramidal TIFFs:

```bash
# Convert slide images
python tools/process_img.py

# Convert mask images
python tools/process_mask.py
```

**Output info per slide:**
```
[1/12] Converting: plaqueImage1.tif
    -> level_count=6
    -> level_dimensions=((4941, 5281), (2470, 2640), ...)
    -> level_downsamples=[1. 0, 2.0, 4.0, 8.0, 16.0, 32.0]
    -> level_mpp(approx)=['0.2700', '0.5401', '1.0802', ...]
```

### Step 2: Tile WSIs

Break slides into 256×256 tiles at level 1 (0.54 µm/px):

```bash
# The tiling is done via the workflow notebook or tiling scripts
python tools/tiling_img_inference.py \
    --input /path/to/slide. tif \
    --output /path/to/output \
    --level 1
```

**Tiling output:**
```
Processing slide plaqueImage1.tif at level 1 with tile size 256
Slide has been tiled.  110 tiles saved.
```

### Step 3: Align Images and Masks

Ensure tile counts and filenames match between images and masks:

```bash
python tools/imgmask_same. py \
    --img_dir ./data/train_tiled/slides \
    --mask_dir ./data/train_tiled/masks
```

### Supported Input Formats

| Format | Extension | Notes |
|--------|-----------|-------|
| TIFF | . tif, .tiff | Requires conversion via `process_img.py` |
| SVS | .svs | Aperio format (OpenSlide native) |
| NDPI | .ndpi | Hamamatsu format (OpenSlide native) |

### WSI Level Selection

Choose the appropriate level based on microns-per-pixel (MPP):

| Level | Approx MPP | Resolution | Use Case |
|-------|------------|------------|----------|
| 0 | 0.27 | Highest | Not recommended (too large) |
| 1 | 0.54 | High | **Recommended for training** |
| 2 | 1.08 | Medium | Faster processing |
| 3+ | 2.16+ | Low | Preview only |

---

## Training Guide

### Full Training Command

```bash
python main.py \
    --epochs 100 \
    --NUM_CLASSES 2 \
    --slide_dir_train ./data/train_tiled/slides \
    --mask_dir_train ./data/train_tiled/masks \
    --slide_dir_val ./data/val_tiled/slides \
    --mask_dir_val ./data/val_tiled/masks \
    --batch_size 16 \
    --learning_rate 1e-3 \
    --loss_type focal \
    --val_frequency 5 \
    --output_dir ./training_output
```

### Training Outputs

```
training_output/
├── best_model.pth       # Best checkpoint (by F1 score)
├── metrics.json         # Best metrics summary
└── training_stats.png   # Loss and metric plots
```

### Monitoring Training

Training logs print to console:

```
[Epoch 010] train_loss=0.2341 | val_loss=0.1987 | mIoU=0.7823 | F1=0.8456 | Acc=0.9234
✅ New best model saved at epoch 10, F1=0.8456
```

### Expected Training Time

| Dataset Size | GPU | Approximate Time |
|--------------|-----|------------------|
| 12 slides (~1400 tiles) | Colab T4 | ~2-3 hours |
| 100 slides | RTX 3090 | ~4 hours |
| 500 slides | A100 | ~10 hours |

> 📖 **For architecture details, see [Model Architecture Wiki](./Model-Architecture-Wiki. md)**

---

## Inference Guide

### Running Inference

```bash
python inference.py \
    --checkpoint best_model.pth \
    --val_dir ./data/val_tiled/slides \
    --out_root ./predictions \
    --num_classes 2 \
    --batch_size 16 \
    --level 1
```

### Output Structure

```
predictions/
├── predicted_mask_plaqueImage13/
│   ├── 00000x_00000y. png
│   ├── 00256x_00000y.png
│   └── ...
├── predicted_mask_plaqueImage14/
│   └── ...
└── ... 
```

### Stitching Tile Predictions

Merge tile predictions into full-resolution masks:

```bash
python tools/stitches. py \
    --input ./predictions/predicted_mask_plaqueImage13 \
    --output ./full_masks/plaqueImage13_mask. png
```

---

## Evaluation & Metrics

### Metrics Used

| Metric | Description |
|--------|-------------|
| **mIoU** | Mean Intersection over Union |
| **F1 Score** | Harmonic mean of precision and recall |
| **Accuracy** | Pixel-wise accuracy |
| **Val Loss** | Validation loss value |

### Interpreting Results

| F1 Score | Interpretation |
|----------|----------------|
| > 0.85 | Excellent |
| 0. 75 - 0.85 | Good |
| 0.65 - 0. 75 | Fair |
| < 0.65 | Needs improvement |

---

## Configuration Reference

### Training Arguments

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| `--epochs` | int | Required | Number of training epochs |
| `--NUM_CLASSES` | int | Required | Number of segmentation classes |
| `--slide_dir_train` | str | Required | Training slides directory |
| `--mask_dir_train` | str | Required | Training masks directory |
| `--slide_dir_val` | str | Required | Validation slides directory |
| `--mask_dir_val` | str | Required | Validation masks directory |
| `--batch_size` | int | 16 | Tiles per batch |
| `--learning_rate` | float | 1e-3 | Peak learning rate |
| `--weight_decay` | float | 1e-4 | L2 regularization |
| `--loss_type` | str | "focal" | Loss function ("focal" or "ce_dice") |
| `--val_frequency` | int | 5 | Validate every N epochs |
| `--output_dir` | str | "training_output" | Output directory |

### Inference Arguments

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| `--checkpoint` | str | Required | Path to model checkpoint |
| `--val_dir` | str | Required | Test slides directory |
| `--out_root` | str | "tiles_masks" | Output directory |
| `--num_classes` | int | 2 | Number of classes |
| `--batch_size` | int | 16 | Tiles per batch |
| `--level` | int | 1 | WSI pyramid level used during tiling |

---

## Troubleshooting

### Common Issues

| Problem | Cause | Solution |
|---------|-------|----------|
| **CUDA out of memory** | Batch size too large | Reduce `--batch_size` to 8 or 4 |
| **No valid slide directories found** | Incorrect folder structure | Ensure slides have `output/` subfolder with tiles |
| **HuggingFace token error** | Missing or invalid token | Set `HF_TOKEN` environment variable |
| **Slow training** | CPU bottleneck | Increase `--num_workers` |
| **NaN loss** | Learning rate too high | Reduce `--learning_rate` to 1e-4 |
| **Poor validation metrics** | Overfitting | Add more data or reduce epochs |
| **NumPy version conflict** | NumPy 2.x incompatibility | Install `numpy<2` (1.26.4) |
| **Flash attention install fails** | Wrong wheel version | Match CUDA/Python/PyTorch versions exactly |
| **dpkg interrupted error** | Colab package manager issue | Run `dpkg --configure -a` |

### Memory Optimization

If running out of GPU memory:

1.  Reduce batch size: `--batch_size 4`
2. Use mixed precision (enabled by default via `torch.cuda.amp`)
3. Process fewer tiles per slide
4. Use Colab Pro for more VRAM

### Debugging Tips

- Check tile/mask alignment with `tools/imgmask_same. py`
- Visualize predictions before stitching
- Monitor GPU usage with `nvidia-smi`
- Check WSI level info after conversion

---

## Future Work

### Known Issues

- [ ] Backend API needs full integration with ML pipeline
- [ ] Large WSI stitching can be slow
- [ ] No multi-GPU training support yet
- [ ] NumPy 2.x compatibility issues with some dependencies

### Planned Improvements

- [ ] Add REST API endpoints for segmentation
- [ ] Implement multi-GPU distributed training
- [ ] Add support for more WSI formats
- [ ] Improve stitching performance
- [ ] Upgrade to NumPy 2. x when dependencies support it

### Research Directions

- Experiment with skip-connection decoder variant
- Fine-tune on additional tissue types
- Explore lighter backbone alternatives for faster inference

---

## References & Resources

### Documentation

- [Model Architecture Wiki](./Model-Architecture-Wiki.md) — Detailed model architecture
- [Prov-GigaPath README](./prov-gigapath_HRSeg/README. md) — ML pipeline documentation
- [Workflow Notebook](https://colab.research.google.com/drive/1CZeEeDWHyMiRb0DMe_UNh7Qlj7Ov194t?usp=sharing) — Interactive Colab workflow

### Papers

1. H. Xu, S. Usuyama, J. Bagber, S. Zhang, R. Rao, T. Naumann, C. Wong, Z.  Gero, J. González, Y. Gu, Y. Xu, M. Wei, W. Wang, S.  Ma, F. Wei, J. Yang, C. Li, J. Gao, J.  Rosemon, N.  Oren, H.  Poon, "[A whole-slide foundation model for digital pathology from real-world data](https://www.nature.com/articles/s41586-024-07441-w)," Nature, Vol. 630, pp. 181-188, 2024.

2.  M. Oquab, T. Darcet, T. Moutakanni, H. Vo, M. Szafraniec, V. Khalidov, P.  Fernandez, D. Haziza, F. Massa, A. El-Nouby, M. Assran, N. Ballas, W. Galuba, R. Howes, P. Huang, S. Li, I. Misra, M. Rabbat, V. Sharma, G. Synnaeve, H. Xu, H. Jégou, J. Mairal, P. Labatut, A. Joulin, P. Bojanowski, "[DINOv2: Learning Robust Visual Features without Supervision](https://arxiv.org/abs/2304.07193)," arXiv preprint arXiv:2304.07193, 2023. 

3. E.  Perez, F.  Strub, H. de Vries, V.  Dumoulin, A. Courville, "[FiLM: Visual Reasoning with a General Conditioning Layer](https://arxiv.org/abs/1709.07871)," Proceedings of the AAAI Conference on Artificial Intelligence, Vol. 32, No. 1, 2018.

### External Links

- [HuggingFace Model Hub](https://huggingface.co/) — Pretrained weights
- [OpenSlide](https://openslide.org/) — WSI reading library
- [Flash Attention Prebuilt Wheels](https://github.com/mjun0812/flash-attention-prebuild-wheels) — Compatible flash-attn installations

### Project Team

| Name | Role | Email |
|------|------|-------|
| Alejandra Carolina González González | Project Manager | agonz024@uottawa. ca |
| Nicholas Beaulieu | QA Manager | nbeau066@uottawa.ca |
| Omar Ouadouha | Lead Developer | oouad032@uottawa. ca |

### Customer

**Dr.  Christopher Sun**  
Assistant Professor, Telfer School of Management, University of Ottawa  
Scientist, University of Ottawa Heart Institute  
Email: sun@telfer.uottawa.ca