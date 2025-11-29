# Model Architecture Wiki

## Prov-GigaPath_HRSeg: High-Resolution Whole Slide Image Segmentation

---

## Table of Contents

1.  [Overview](#overview)
2. [Architecture Diagram](#architecture-diagram)
3. [Core Components](#core-components)
4. [Model Variants](#model-variants)
5. [Training Pipeline](#training-pipeline)
6. [Inference Pipeline](#inference-pipeline)
7. [Fine-tuning](#fine-tuning)
8. [Hyperparameters](#hyperparameters)
9. [Loss Functions](#loss-functions)
10. [Directory Structure](#directory-structure)

---

## Overview

**Prov-GigaPath_HRSeg** is a high-resolution segmentation framework built upon [prov-gigapath](https://github. com/prov-gigapath/prov-gigapath).  It enables efficient whole-slide image (WSI) tiling, model training, fine-tuning, inference, and stitching into full-resolution segmentation outputs.

### Key Features

| Feature | Description |
|---------|-------------|
| **Foundation Model** | Built on DINOv2-ViT Giant (1. 5B parameters) |
| **Tile Processing** | 256×256 px tiles with multi-level resolution support |
| **Slide-Level Context** | LongNet-based slide encoder for global context |
| **Conditional Decoding** | FiLM (Feature-wise Linear Modulation) for adaptive segmentation |
| **Skip Connections** | Multi-layer feature fusion for fine-grained segmentation |

---

## Architecture Diagram

```mermaid
flowchart LR
    subgraph Input
        WSI["Whole Slide Image"]
    end

    subgraph Encoding["Feature Extraction (Frozen)"]
        Tiles["256×256 Tiles"]
        TileEnc["Tile Backbone<br/>DINOv2-ViT"]
        SlideEnc["Slide Encoder<br/>LongNet"]
    end

    subgraph Decoding["Segmentation (Trainable)"]
        FiLM["FiLM Decoder<br/>4× Upsample + Conditioning"]
    end

    subgraph Output
        Mask["Segmentation Mask"]
    end

    WSI --> Tiles
    Tiles --> TileEnc
    TileEnc -->|"Feature Maps<br/>[B,1536,16,16]"| FiLM
    TileEnc -->|"CLS Tokens"| SlideEnc
    SlideEnc -->|"Slide Context<br/>[1,768]"| FiLM
    FiLM --> Mask
```

---

## Core Components

### 1. Tile Backbone

Wraps a pretrained DINOv2-ViT model to extract dense feature representations from image tiles.

| Attribute | Value |
|-----------|-------|
| **Input Size** | 256 × 256 pixels |
| **Embedding Dimension** | 1536 |
| **Output Feature Map** | 16 × 16 spatial |
| **Trainable** | ❌ Frozen |

**Outputs:**
- `cls_token` — Global tile representation
- `fmap` — Dense feature map for decoder

---

### 2.  Slide Encoder

Aggregates all tile CLS tokens from a slide into a single embedding using LongNet Transformer.

| Attribute | Value |
|-----------|-------|
| **Architecture** | LongNet Transformer |
| **Output Dimension** | 768 |
| **Purpose** | Slide-level context for FiLM conditioning |
| **Trainable** | ❌ Frozen |

---

### 3. FiLM Decoder

Performs semantic segmentation using Feature-wise Linear Modulation (FiLM), conditioning on the slide embedding.

| Attribute | Value |
|-----------|-------|
| **Input Channels** | 1536 |
| **Upsampling Stages** | 4 (16×16 → 256×256) |
| **Channel Progression** | 1536 → 768 → 384 → 192 → 96 |
| **Conditioning** | Slide embedding (768-dim) |
| **Trainable** | ✅ Yes |

**FiLM Mechanism:** Applies learned affine transformations (γ, β) to feature maps at each stage, conditioned on the slide embedding. This allows the decoder to adapt its behavior based on global slide context.

**Up Blocks:** Each stage doubles spatial resolution via bilinear interpolation, then refines with Conv2D + GroupNorm + GELU layers.

---

## Model Variants

### Standard Decoder

Basic FiLM decoder without skip connections.  Uses only the final layer features from the tile backbone. 

### Skip-Connection Decoder

Enhanced decoder with multi-layer ViT skip connections.  Extracts features from intermediate ViT layers (e.g., layers 5, 11, 23, 39) and fuses them with decoder features at each upsampling stage for improved fine-grained segmentation.

### Multi-Layer Tile Backbone

Extended tile backbone that extracts features from multiple ViT layers simultaneously, enabling skip connections in the decoder.

---

## Training Pipeline

### Command

```bash
python main.py \
    --epochs 100 \
    --NUM_CLASSES 2 \
    --slide_dir_train /path/to/train/slides \
    --mask_dir_train /path/to/train/masks \
    --slide_dir_val /path/to/val/slides \
    --mask_dir_val /path/to/val/masks \
    --batch_size 16 \
    --learning_rate 1e-3 \
    --loss_type focal \
    --output_dir ./training_output
```

### Training Flow

1. **Load Models** — Initialize frozen tile backbone and slide encoder from HuggingFace; create trainable FiLM decoder
2. **Prepare Data** — Load tiled WSIs and corresponding masks with augmentation transforms
3. **Train Loop** — For each epoch:
   - Forward pass through tile backbone → slide encoder → decoder
   - Compute loss and backpropagate (decoder only)
   - Update learning rate via OneCycleLR scheduler
4. **Validate** — Evaluate mIoU, F1, and accuracy at specified intervals
5. **Checkpoint** — Save best model based on F1 score

---

## Inference Pipeline

### Command

```bash
python inference.py \
    --checkpoint best_model.pth \
    --val_dir /path/to/test/slides \
    --out_root ./predicted_masks \
    --num_classes 2 \
    --batch_size 16
```

### Inference Flow

1.  **Load Models** — Load pretrained tile backbone, slide encoder, and trained decoder checkpoint
2. **Process Each Slide:**
   - Extract CLS tokens from all tiles
   - Generate slide embedding via slide encoder
   - For each tile batch: generate feature maps → decode with slide context → upsample logits
3. **Save Predictions** — Output per-tile masks with coordinate-based filenames
4. **Stitch** — Use `tools/stitches.py` to merge tile predictions into full-resolution WSI mask

---

## Fine-tuning

### Command

```bash
python finetune.py \
    --epochs 50 \
    --NUM_CLASSES 2 \
    --checkpoint pretrained_model.pth \
    --slide_dir_train /path/to/new/train \
    --mask_dir_train /path/to/new/masks \
    --slide_dir_val /path/to/new/val \
    --mask_dir_val /path/to/new/val/masks
```

### Strategy

| Component | Strategy |
|-----------|----------|
| **Tile Backbone** | ❄️ Frozen |
| **Slide Encoder** | ❄️ Frozen |
| **FiLM Decoder** | 🔥 Trainable |
| **Learning Rate** | 1e-4 (lower than initial training) |
| **Checkpoint Loading** | Non-strict (allows head size changes for different class counts) |

---

## Hyperparameters

### Training Configuration

| Parameter | Default | Description |
|-----------|---------|-------------|
| `epochs` | Required | Number of training epochs |
| `NUM_CLASSES` | Required | Number of segmentation classes |
| `batch_size` | 16 | Tiles per batch |
| `learning_rate` | 1e-3 | Peak learning rate |
| `weight_decay` | 1e-4 | L2 regularization |
| `val_frequency` | 5 | Validate every N epochs |
| `slide_dim` | 768 | Slide encoder output dimension |
| `in_ch` | 1536 | Tile backbone output channels |

### Learning Rate Schedule

Uses **OneCycleLR** with cosine annealing:
- **Warmup:** 5% of total training
- **Initial LR:** max_lr / 10
- **Final LR:** max_lr / 100

---

## Loss Functions

### Focal Loss (Default)

Addresses class imbalance by down-weighting easy examples. 

| Parameter | Default | Description |
|-----------|---------|-------------|
| `alpha` | 0. 25 | Balancing factor for positive class |
| `gamma` | 2. 0 | Focusing parameter (higher = more focus on hard examples) |

### CE + Dice Loss

Combines pixel-wise Cross-Entropy with region-based Dice loss for balanced optimization.

---

## Directory Structure

```
prov-gigapath_HRSeg/
├── models/
│   ├── tile_backbone.py        # Standard tile encoder wrapper
│   ├── tile_backbone_sc.py     # Multi-layer skip connection variant
│   ├── film_decoder.py         # Standard FiLM decoder
│   └── film_decoder_sc.py      # Skip connection FiLM decoder
├── gigapath/
│   ├── pipeline.py             # Model loading & data utilities
│   ├── slide_encoder.py        # LongNet slide encoder
│   ├── pos_embed.py            # Positional embeddings
│   └── classification_head.py
├── engines/
│   ├── train.py                # Training loop & loss functions
│   └── val.py                  # Validation metrics
├── data/
│   └── dataloader_. py          # Dataset classes
├── utils/
│   └── training_stats.py       # Metric tracking & visualization
├── tools/
│   ├── tiling_img_inference.py # Tile WSIs for inference
│   ├── process_img. py          # Image format conversion
│   ├── process_mask.py         # Mask format conversion
│   ├── stitches.py             # Merge tile predictions
│   └── RGBtoClass.py           # Convert RGB masks to class labels
├── main.py                     # Training entry point
├── inference.py                # Inference entry point
└── finetune. py                 # Fine-tuning entry point
```

---

## References

- [Prov-GigaPath](https://github.com/prov-gigapath/prov-gigapath) — Foundation model
- [DINOv2](https://github.com/facebookresearch/dinov2) — Vision Transformer backbone
- [FiLM: Visual Reasoning with a General Conditioning Layer](https://arxiv.org/abs/1709.07871) — FiLM mechanism