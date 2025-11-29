# 📘 Model Handover Guide

## Prov-GigaPath_HRSeg: AI-Driven Atherosclerosis Plaque Segmentation

---

## 📋 Table of Contents

1.  [Executive Summary](#executive-summary)
2. [Quick Start](#quick-start)
3. [Environment Setup](#environment-setup)
4. [Data Pipeline](#data-pipeline)
5.  [Training Guide](#training-guide)
6. [Inference Guide](#inference-guide)
7. [Evaluation & Metrics](#evaluation--metrics)
8.  [Configuration Reference](#configuration-reference)
9. [Troubleshooting](#troubleshooting)
10. [Future Work](#future-work)
11. [References & Resources](#references--resources)

---

## Executive Summary

### Project Purpose

This project provides an AI-powered pipeline for automated segmentation of atherosclerotic plaque regions in whole-slide images (WSI).  It is designed for researchers at the University of Ottawa Heart Institute to streamline plaque analysis workflows. 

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
- **Primary Metric:** F1 Score

### Known Limitations

- Requires GPU with sufficient VRAM (recommended: 16GB+)
- Large WSIs require significant processing time
- Currently optimized for plaque segmentation; other tissue types may need fine-tuning

> 📖 **For detailed model architecture, see [Model Architecture Wiki](./Model-Architecture-Wiki.md)**

---

## Quick Start

### Training (Minimal Example)

```bash
cd prov-gigapath_HRSeg

python main.py \
    --epochs 100 \
    --NUM_CLASSES 2 \
    --slide_dir_train ./data/train/slides \
    --mask_dir_train ./data/train/masks \
    --slide_dir_val ./data/val/slides \
    --mask_dir_val ./data/val/masks
```

### Inference (Minimal Example)

```bash
python inference.py \
    --checkpoint best_model.pth \
    --val_dir ./data/test/slides \
    --out_root ./predictions
```

---

## Environment Setup

### Hardware Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **GPU** | 8GB VRAM | 16GB+ VRAM |
| **RAM** | 16GB | 32GB+ |
| **Storage** | 50GB | 200GB+ (for WSI datasets) |

### Software Requirements

| Software | Version |
|----------|---------|
| Python | 3.9+ |
| PyTorch | 2.0+ |
| CUDA | 11.8+ |
| Node.js | 18+ (for frontend) |

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/CapstoneCNO/Capstone-2.0_SOURCE_CODE.git
cd Capstone-2.0_SOURCE_CODE
```

**2. Install Python dependencies**

```bash
pip install -r requirements.txt
```

**3. Install ML-specific dependencies**

```bash
cd prov-gigapath_HRSeg
pip install -r requirements. txt
```

**4. Set up HuggingFace token**

The model uses pretrained weights from HuggingFace.  Set your token:

```bash
export HF_TOKEN="your_huggingface_token"
```

Or pass it via command line: `--HF_TOKEN your_token`

**5.  (Optional) Install frontend dependencies**

```bash
cd frontend
npm install
```

---

## Data Pipeline

### Expected Directory Structure

```
data/
├── train/
│   ├── slides/
│   │   ├── slide_001/
│   │   │   └── output/
│   │   │       ├── tile_00000x_00000y.png
│   │   │       ├── tile_00256x_00000y.png
│   │   │       └── ...
│   │   └── slide_002/
│   │       └── output/
│   └── masks/
│       ├── slide_001/
│       │   └── output/
│       │       ├── tile_00000x_00000y.png
│       │       └── ...
│       └── slide_002/
│           └── output/
├── val/
│   ├── slides/
│   └── masks/
└── test/
    └── slides/
```

### Preparing New Data

**Step 1: Tile WSIs**

Use the tiling tool to break WSIs into 256×256 tiles:

```bash
python tools/tiling_img_inference.py \
    --input /path/to/wsi. tiff \
    --output /path/to/output/folder \
    --level 1
```

**Step 2: Tile Masks (for training)**

```bash
python tools/process_mask. py \
    --input /path/to/mask.tiff \
    --output /path/to/mask/tiles
```

**Step 3: Align Images and Masks**

Ensure matching filenames:

```bash
python tools/imgmask_same. py \
    --img_dir /path/to/tiles \
    --mask_dir /path/to/masks
```

**Step 4: Convert RGB Masks (if needed)**

```bash
python tools/RGBtoClass.py \
    --input /path/to/rgb_masks \
    --output /path/to/class_masks
```

### Supported Formats

| Format | Extension | Notes |
|--------|-----------|-------|
| TIFF | . tif, .tiff | Preferred |
| SVS | .svs | Aperio format |
| NDPI | .ndpi | Hamamatsu format |
| PNG | .png | For tiles |

---

## Training Guide

### Full Training Command

```bash
python main.py \
    --epochs 100 \
    --NUM_CLASSES 2 \
    --slide_dir_train ./data/train/slides \
    --mask_dir_train ./data/train/masks \
    --slide_dir_val ./data/val/slides \
    --mask_dir_val ./data/val/masks \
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
[Epoch 010] train_loss=0.2341 | val_loss=0. 1987 | mIoU=0.7823 | F1=0.8456 | Acc=0.9234
✅ New best model saved at epoch 10, F1=0.8456
```

### Expected Training Time

| Dataset Size | GPU | Approximate Time |
|--------------|-----|------------------|
| 100 slides | RTX 3090 | ~4 hours |
| 500 slides | RTX 3090 | ~20 hours |
| 1000 slides | A100 | ~15 hours |

> 📖 **For architecture details, see [Model Architecture Wiki](./Model-Architecture-Wiki. md)**

---

## Inference Guide

### Running Inference

```bash
python inference.py \
    --checkpoint best_model.pth \
    --val_dir ./data/test/slides \
    --out_root ./predictions \
    --num_classes 2 \
    --batch_size 16
```

### Output Structure

```
predictions/
├── predicted_mask_slide_001/
│   ├── 00000x_00000y.png
│   ├── 00256x_00000y. png
│   └── ...
└── predicted_mask_slide_002/
    └── ... 
```

### Stitching Tile Predictions

Merge tile predictions into full-resolution masks:

```bash
python tools/stitches. py \
    --input ./predictions/predicted_mask_slide_001 \
    --output ./full_masks/slide_001_mask. png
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

### Memory Optimization

If running out of GPU memory:

1.  Reduce batch size: `--batch_size 4`
2. Use mixed precision (enabled by default via `torch.cuda.amp`)
3. Process fewer tiles per slide

### Debugging Tips

- Check tile/mask alignment with `tools/imgmask_same.py`
- Visualize predictions before stitching
- Monitor GPU usage with `nvidia-smi`

---

## Future Work

### Known Issues

- [ ] Backend API needs full integration with ML pipeline
- [ ] Large WSI stitching can be slow
- [ ] No multi-GPU training support yet

### Planned Improvements

- [ ] Add REST API endpoints for segmentation
- [ ] Implement multi-GPU distributed training
- [ ] Add support for more WSI formats
- [ ] Improve stitching performance

### Research Directions

- Experiment with skip-connection decoder variant
- Fine-tune on additional tissue types
- Explore lighter backbone alternatives for faster inference

---

## References & Resources

### Documentation

- [Model Architecture Wiki](./Model-Architecture-Wiki.md) — Detailed model architecture
- [Prov-GigaPath README](./prov-gigapath_HRSeg/README.md) — ML pipeline documentation

### Papers

1. H. Xu, S. Usuyama, J. Bagber, S. Zhang, R. Rao, T. Naumann, C. Wong, Z. Gero, J. González, Y. Gu, Y. Xu, M. Wei, W. Wang, S. Ma, F. Wei, J. Yang, C. Li, J. Gao, J. Rosemon, N. Oren, H. Poon, "[A whole-slide foundation model for digital pathology from real-world data](https://www.nature.com/articles/s41586-024-07441-w)," Nature, Vol. 630, pp. 181-188, 2024. 

2. M. Oquab, T. Darcet, T. Moutakanni, H. Vo, M. Szafraniec, V. Khalidov, P. Fernandez, D. Haziza, F. Massa, A. El-Nouby, M. Assran, N. Ballas, W. Galuba, R. Howes, P. Huang, S. Li, I. Misra, M. Rabbat, V. Sharma, G. Synnaeve, H. Xu, H. Jégou, J. Mairal, P. Labatut, A. Joulin, P. Bojanowski, "[DINOv2: Learning Robust Visual Features without Supervision](https://arxiv.org/abs/2304.07193)," arXiv preprint arXiv:2304.07193, 2023.

3. E. Perez, F. Strub, H. de Vries, V.  Dumoulin, A.  Courville, "[FiLM: Visual Reasoning with a General Conditioning Layer](https://arxiv. org/abs/1709.07871)," Proceedings of the AAAI Conference on Artificial Intelligence, Vol.  32, No. 1, 2018.

### External Links

- [HuggingFace Model Hub](https://huggingface.co/) — Pretrained weights
- [OpenSlide](https://openslide.org/) — WSI reading library

### Project Team

| Name | Role | Email |
|------|------|-------|
| Alejandra Carolina González González | Project Manager | agonz024@uottawa.ca |
| Nicholas Beaulieu | QA Manager | nbeau066@uottawa. ca |
| Omar Ouadouha | Lead Developer | oouad032@uottawa. ca |

### Customer

**Dr. Christopher Sun**  
Assistant Professor, Telfer School of Management, University of Ottawa  
Scientist, University of Ottawa Heart Institute  
Email: sun@telfer.uottawa.ca