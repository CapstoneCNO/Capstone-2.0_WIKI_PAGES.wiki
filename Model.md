# 🧠 Model Architecture Wiki

## Prov-GigaPath_HRSeg: High-Resolution Whole Slide Image Segmentation

This document provides a comprehensive overview of the machine learning model architecture used in the **AI-Driven Atherosclerosis Plaque Segmentation** project. 

---

## 📋 Table of Contents

1.  [Overview](#overview)
2. [Architecture Diagram](#architecture-diagram)
3. [Core Components](#core-components)
   - [Tile Backbone](#1-tile-backbone)
   - [Slide Encoder](#2-slide-encoder)
   - [FiLM Decoder](#3-film-decoder)
4. [Model Variants](#model-variants)
5. [Training Pipeline](#training-pipeline)
6. [Inference Pipeline](#inference-pipeline)
7. [Fine-tuning](#fine-tuning)
8. [Hyperparameters](#hyperparameters)
9. [Loss Functions](#loss-functions)
10. [API Reference](#api-reference)

---

## Overview

**Prov-GigaPath_HRSeg** is a high-resolution segmentation framework built upon [prov-gigapath](https://github.com/prov-gigapath/prov-gigapath).  It enables efficient whole-slide image (WSI) tiling, model training, fine-tuning, inference, and stitching into full-resolution segmentation outputs.

### Key Features

| Feature | Description |
|---------|-------------|
| **Foundation Model** | Built on DINOv2-ViT Giant (1.5B parameters) |
| **Tile Processing** | 256×256 px tiles with multi-level resolution support |
| **Slide-Level Context** | LongNet-based slide encoder for global context |
| **Conditional Decoding** | FiLM (Feature-wise Linear Modulation) for adaptive segmentation |
| **Skip Connections** | Multi-layer feature fusion for fine-grained segmentation |

---

## Architecture Diagram

```mermaid
flowchart TB
    subgraph Input["📥 Input Layer"]
        WSI["Whole Slide Image<br/>(WSI)"]
        Tiles["Image Tiles<br/>[B, 3, 256, 256]"]
    end

    subgraph TileEncoder["🔲 Tile Backbone (Frozen)"]
        ViT["DINOv2-ViT Giant<br/>(1536-dim)"]
        CLS["CLS Token<br/>[B, 1536]"]
        PatchTokens["Patch Tokens<br/>[B, N, 1536]"]
        FMap["Feature Map<br/>[B, 1536, 16, 16]"]
    end

    subgraph SlideEncoder["🖼️ Slide Encoder (Frozen)"]
        LongNet["LongNet Transformer"]
        SlideEmbed["Slide Embedding<br/>[1, 768]"]
    end

    subgraph Decoder["🎯 FiLM Decoder (Trainable)"]
        FiLM0["FiLM Layer 0"]
        Up1["Up Block 1<br/>1536→768"]
        FiLM1["FiLM Layer 1"]
        Up2["Up Block 2<br/>768→384"]
        FiLM2["FiLM Layer 2"]
        Up3["Up Block 3<br/>384→192"]
        FiLM3["FiLM Layer 3"]
        Up4["Up Block 4<br/>192→96"]
        FiLM4["FiLM Layer 4"]
        Head["Segmentation Head<br/>96→N_classes"]
    end

    subgraph Output["📤 Output"]
        Logits["Logits<br/>[B, K, H, W]"]
        Mask["Segmentation Mask"]
    end

    WSI --> Tiles
    Tiles --> ViT
    ViT --> CLS
    ViT --> PatchTokens
    PatchTokens --> FMap
    CLS --> LongNet
    LongNet --> SlideEmbed

    FMap --> FiLM0
    SlideEmbed --> FiLM0
    FiLM0 --> Up1
    SlideEmbed --> FiLM1
    Up1 --> FiLM1
    FiLM1 --> Up2
    SlideEmbed --> FiLM2
    Up2 --> FiLM2
    FiLM2 --> Up3
    SlideEmbed --> FiLM3
    Up3 --> FiLM3
    FiLM3 --> Up4
    SlideEmbed --> FiLM4
    Up4 --> FiLM4
    FiLM4 --> Head
    Head --> Logits
    Logits --> Mask
```

---

## Core Components

### 1. Tile Backbone

The **TileBackbone** wraps a pretrained DINOv2-ViT model to extract dense feature representations from image tiles. 

```python
class TileBackbone(nn. Module):
    def __init__(self, base_model):
        super().__init__()
        self.base = base_model

    def forward(self, x):
        # x: [B, 3, 256, 256]
        # Returns:
        #   cls_token: [B, C]      - Global tile representation
        #   fmap: [B, C, H, W]     - Dense feature map (16×16 for 256px input)
```

#### Key Features

| Attribute | Value |
|-----------|-------|
| **Input Size** | 256 × 256 pixels |
| **Embedding Dimension** | 1536 (ViT-Giant) |
| **Output Feature Map** | 16 × 16 spatial resolution |
| **Pretrained Weights** | DINOv2-ViT-Giant from HuggingFace |
| **Trainable** | ❌ Frozen during training |

#### Hook-Based Feature Extraction

The backbone uses PyTorch forward hooks to extract intermediate representations:

```python
def hook(module, inp, out):
    feats["tokens_pre_norm"] = out  # [B, 1+N, C]

handle = self.base.blocks[-1].register_forward_hook(hook)
```

---

### 2.  Slide Encoder

The **Slide Encoder** (LongNet) aggregates tile-level CLS tokens into a single slide-level embedding that captures global context. 

| Attribute | Value |
|-----------|-------|
| **Architecture** | LongNet Transformer |
| **Input** | All tile CLS tokens from a slide |
| **Output Dimension** | 768 |
| **Purpose** | Provides slide-level context for FiLM conditioning |
| **Trainable** | ❌ Frozen during training |

---

### 3.  FiLM Decoder

The **SegDecoderWithFiLM** is the core trainable component that performs semantic segmentation using Feature-wise Linear Modulation (FiLM). 

#### FiLM Mechanism

FiLM applies learned affine transformations conditioned on the slide embedding:

```python
class FiLM(nn.Module):
    def __init__(self, d_in, c_out, limit=0.5, use_ln=True):
        super().__init__()
        self. ln = nn.LayerNorm(d_in) if use_ln else nn.Identity()
        self.fc1 = nn.Linear(d_in, c_out)
        self.act = nn.GELU()
        self.fc2 = nn. Linear(c_out, 2 * c_out)
        self.limit = limit

    def forward(self, cond):  # cond: [B, d_in]
        cond = self.ln(cond)
        gb = self.fc2(self.act(self.fc1(cond)))  # [B, 2C]
        gamma, beta = gb. chunk(2, dim=-1)
        gamma = torch.tanh(gamma) * self.limit  # [-0.5, 0.5]
        beta = torch.tanh(beta) * self.limit
        return gamma, beta

def apply_film(f, gamma, beta):
    # f: [B, C, H, W]; gamma/beta: [B, C]
    return (1 + gamma). unsqueeze(-1). unsqueeze(-2) * f + \
           beta.unsqueeze(-1). unsqueeze(-2)
```

#### Decoder Architecture

```python
class SegDecoderWithFiLM(nn.Module):
    def __init__(self, slide_dim=768, in_ch=1536, 
                 chs=(768, 384, 192, 96), n_cls=None):
        # 5 FiLM layers (input + 4 upsampling stages)
        self.films = nn.ModuleList([
            FiLM(slide_dim, c) for c in (in_ch,) + tuple(chs)
        ])
        
        # Progressive upsampling: 16×16 → 32 → 64 → 128 → 256
        self.up1 = Up(in_ch, chs[0])   # 1536 → 768
        self.up2 = Up(chs[0], chs[1])  # 768  → 384
        self.up3 = Up(chs[1], chs[2])  # 384  → 192
        self. up4 = Up(chs[2], chs[3])  # 192  → 96
        
        # Final classification head
        self.head = nn.Conv2d(chs[3], n_cls, 1)
```

#### Up Block

Each upsampling block doubles spatial resolution and reduces channels:

```python
class Up(nn.Module):
    def __init__(self, c_in, c_out):
        super().__init__()
        self.conv = nn.Sequential(
            nn. Conv2d(c_in, c_out, 3, padding=1),
            nn.GroupNorm(8, c_out),
            nn. GELU(),
            nn.Conv2d(c_out, c_out, 3, padding=1),
            nn.GroupNorm(8, c_out),
            nn.GELU(),
        )
    
    def forward(self, x):
        x = F.interpolate(x, scale_factor=2, mode='bilinear', 
                          align_corners=False)
        return self.conv(x)
```

---

## Model Variants

### Standard Decoder (`film_decoder. py`)

Basic FiLM decoder without skip connections. 

### Skip-Connection Decoder (`film_decoder_sc.py`)

Enhanced decoder with multi-layer ViT skip connections:

```python
class SegDecoderWithFiLM(nn.Module):
    def __init__(self, .. ., skip_layers=(5, 11, 23, 39), skip_in_ch=1536):
        # Skip projections for each stage
        self.skip_proj = nn.ModuleList([
            nn.Conv2d(skip_in_ch, chs[i], 1, bias=False)
            for i in range(4)
        ])
        
        # Fusion blocks after concatenation
        self. fuse1 = _Fuse(chs[0] + chs[0], chs[0])
        self. fuse2 = _Fuse(chs[1] + chs[1], chs[1])
        self. fuse3 = _Fuse(chs[2] + chs[2], chs[2])
        self. fuse4 = _Fuse(chs[3] + chs[3], chs[3])
```

### Multi-Layer Tile Backbone (`tile_backbone_sc.py`)

Extracts features from multiple ViT layers for skip connections:

```python
class TileBackbone(nn.Module):
    def __init__(self, base_model, layers=None):
        # layers: e.g., [5, 11, 23, 39] for ViT-Giant
        self.layers = sorted(set(layers)) if layers else None
    
    def forward(self, x):
        # Returns: cls_token, fmap, cls_dict, fmap_dict
        # where *_dict contains features from specified layers
```

---

## Training Pipeline

### Entry Point: `main.py`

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

### Training Loop

```python
for epoch in range(args.epochs):
    # 1. Train one epoch
    tr_loss = train_one_epoch(train_dl, tile_backbone, decoder, 
                               optimizer, scaler, loss_fn, slide_encoder)
    
    # 2.  Update learning rate
    scheduler.step()
    
    # 3. Validate periodically
    if (epoch + 1) % args.val_frequency == 0:
        val_stats = val_one_epoch(val_dl, tile_backbone, decoder, 
                                   loss_fn, slide_encoder, args.NUM_CLASSES)
        
        # 4.  Save best model by F1 score
        if val_stats['F1'] > best_score:
            torch.save(checkpoint, output_dir / "best_model.pth")
```

---

## Inference Pipeline

### Entry Point: `inference.py`

```bash
python inference.py \
    --checkpoint best_model.pth \
    --val_dir /path/to/test/slides \
    --out_root ./predicted_masks \
    --num_classes 2 \
    --batch_size 16
```

### Inference Flow

```python
# 1. Load pretrained models
tile_backbone = TileBackbone(tile_encoder). eval()
decoder = SegDecoderWithFiLM(slide_dim=768, in_ch=1536, n_cls=num_classes)
decoder.load_state_dict(checkpoint["model_state_dict"])

# 2. For each slide
for slide in slides:
    # Extract tile embeddings
    cls_tokens = tile_backbone(tiles)
    
    # Get slide embedding
    slide_embed = slide_encoder(cls_tokens)
    
    # Generate predictions
    for tile_batch in tile_loader:
        _, fmap = tile_backbone(tiles)
        logits = decoder(fmap, slide_embed)
        
        # Upsample to original resolution
        logits_upsampled = F.interpolate(logits, size=img_size, 
                                          mode="bilinear")
        pred_mask = logits_upsampled. argmax(dim=1)
        
        # Save tile predictions
        save_mask(pred_mask, output_path)
```

---

## Fine-tuning

### Entry Point: `finetune.py`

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

### Fine-tuning Strategy

| Component | Strategy |
|-----------|----------|
| **Tile Backbone** | ❄️ Frozen |
| **Slide Encoder** | ❄️ Frozen |
| **FiLM Decoder** | 🔥 Trainable |
| **Learning Rate** | 1e-4 (lower than training) |
| **Checkpoint Loading** | Non-strict (allows head size changes) |

---

## Hyperparameters

### Default Training Configuration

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

```python
scheduler = torch.optim.lr_scheduler.OneCycleLR(
    optimizer,
    max_lr=learning_rate,
    epochs=epochs,
    steps_per_epoch=len(train_dl),
    pct_start=0.05,        # 5% warmup
    div_factor=10.0,       # Initial LR = max_lr / 10
    final_div_factor=1e2,  # Final LR = max_lr / 100
)
```

---

## Loss Functions

### Focal Loss (Default)

Addresses class imbalance by down-weighting easy examples:

```python
class FocalLoss(nn.Module):
    def __init__(self, alpha=0.25, gamma=2.0):
        self.alpha = alpha
        self.gamma = gamma
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `alpha` | 0. 25 | Balancing factor for positive class |
| `gamma` | 2.0 | Focusing parameter (higher = more focus on hard examples) |

### CE + Dice Loss

Combined Cross-Entropy and Dice loss:

```python
class CE_DiceLoss(nn.Module):
    # Combines pixel-wise CE with region-based Dice
```

---

## API Reference

### TileBackbone

```python
TileBackbone(base_model: nn.Module, layers: Optional[List[int]] = None)
```

**Parameters:**
- `base_model`: Pretrained DINOv2-ViT model
- `layers`: Optional list of layer indices for skip connections

**Returns:**
- `cls_token`: `[B, C]` - Global tile representation
- `fmap`: `[B, C, H, W]` - Dense feature map
- `cls_dict` (optional): Per-layer CLS tokens
- `fmap_dict` (optional): Per-layer feature maps

---

### SegDecoderWithFiLM

```python
SegDecoderWithFiLM(
    slide_dim: int = 768,
    in_ch: int = 1536,
    chs: Tuple[int] = (768, 384, 192, 96),
    n_cls: int = None,
    skip_layers: Tuple[int] = (5, 11, 23, 39),  # SC variant only
    skip_in_ch: int = 1536                       # SC variant only
)
```

**Parameters:**
- `slide_dim`: Dimension of slide embedding (FiLM conditioning)
- `in_ch`: Input feature map channels
- `chs`: Channel progression through upsampling stages
- `n_cls`: Number of output classes
- `skip_layers`: ViT layer indices for skip connections (SC variant)
- `skip_in_ch`: Channel dimension of skip features (SC variant)

**Forward Signature:**
```python
def forward(self, fmap, slide_vec, skip_fmaps=None):
    # fmap: [B, in_ch, H, W]
    # slide_vec: [B, slide_dim]
    # skip_fmaps: Optional dict of layer_idx -> [B, C, H, W]
    # Returns: [B, n_cls, H_out, W_out]
```

---

## Directory Structure

```
prov-gigapath_HRSeg/
├── models/
│   ├── tile_backbone.py      # Standard tile encoder wrapper
│   ├── tile_backbone_sc.py   # Multi-layer skip connection variant
│   ├── film_decoder.py       # Standard FiLM decoder
│   └── film_decoder_sc.py    # Skip connection FiLM decoder
├── gigapath/
│   ├── pipeline.py           # Model loading & data utilities
│   ├── slide_encoder.py      # LongNet slide encoder
│   ├── pos_embed.py          # Positional embeddings
│   └── classification_head.py
├── engines/
│   ├── train.py              # Training loop & loss functions
│   └── val. py                # Validation metrics
├── data/
│   └── dataloader_. py        # Dataset classes
├── utils/
│   └── training_stats.py     # Metric tracking & visualization
├── tools/
│   ├── tiling_img_inference.py
│   ├── process_img.py
│   ├── process_mask.py
│   ├── stitches. py
│   └── RGBtoClass.py
├── main.py                   # Training entry point
├── main_2. 0.py               # Enhanced training
├── inference.py              # Inference entry point
├── inference_2.0. py          # Enhanced inference
├── finetune.py               # Fine-tuning entry point
└── finetune_2. 0.py           # Enhanced fine-tuning
```

---

## References

- [Prov-GigaPath](https://github.com/prov-gigapath/prov-gigapath) - Foundation model
- [DINOv2](https://github.com/facebookresearch/dinov2) - Vision Transformer backbone
- [FiLM: Visual Reasoning with a General Conditioning Layer](https://arxiv.org/abs/1709.07871) - FiLM mechanism