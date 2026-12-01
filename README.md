# Polyp Segmentation Using TransUNet

A deep learning-based approach for automatic pixel-level polyp segmentation in colonoscopy images using a hybrid CNN–Transformer architecture.

## Overview

Colorectal polyps are abnormal growths that can potentially develop into colorectal cancer. Accurate segmentation of polyps in colonoscopy images can support computer-assisted diagnosis by identifying their precise location and boundaries.

This research investigates a hybrid **TransUNet architecture** for automated polyp segmentation using the publicly available **Kvasir-SEG dataset**. The proposed model combines convolutional feature extraction through a ResNet-50 encoder with Transformer-based global context modelling and a U-Net-style decoder.

The proposed architecture is evaluated against Attention U-Net, ResUNet, and TransResNet under the experimental setup described in the paper.

## Research Objectives

- Develop a hybrid CNN–Transformer architecture for pixel-level polyp segmentation.
- Combine local spatial feature extraction with long-range contextual information.
- Evaluate segmentation performance using Dice Similarity Coefficient (DSC), Intersection over Union (IoU), F1-score, and pixel accuracy.
- Compare the proposed TransUNet model against CNN-based and Transformer-based segmentation architectures.

## Dataset

**Kvasir-SEG**

- 1,000 colonoscopy images with corresponding pixel-level segmentation masks.
- Binary segmentation task: polyp pixels are treated as foreground and the remaining pixels as background.
- Dataset split: 70% training, 15% validation, and 15% testing.
- Split performed using a fixed random seed of 42.

| Subset | Images |
|---|---:|
| Training | 700 |
| Validation | 150 |
| Testing | 150 |

### Preprocessing

- Images resized to 224 × 224 pixels.
- Images converted from BGR to RGB.
- Segmentation masks converted to grayscale and binarized using a threshold of 127.
- ImageNet mean and standard deviation used for normalization.
- Training augmentation included horizontal and vertical flips, 90° rotations, shift-scale-rotation transformations, and brightness/contrast adjustments.
- Validation and test images underwent resizing and normalization without augmentation.

## Proposed TransUNet Architecture

The proposed model consists of three major components:

### 1. ResNet-50 Encoder

- ImageNet-pretrained ResNet-50 used for hierarchical feature extraction.
- Initial convolutional stem followed by ResNet stages.
- Intermediate feature maps retained for skip connections with the decoder.
- Deep feature representation forwarded to the Transformer bridge.

### 2. Transformer Bridge

- Encoder features projected to a 768-dimensional embedding.
- Feature map flattened into 196 tokens.
- Learnable positional embeddings added to retain spatial information.
- Six Transformer encoder blocks with 12 attention heads each.
- MLP expansion ratio of 4, GELU activation, and dropout rate of 0.1.

### 3. Cascaded Upsampling Decoder

- U-Net-style decoder reconstructs the segmentation map.
- Bilinear upsampling and encoder skip connections used for feature fusion.
- Convolutional layers with batch normalization and ReLU activation.
- Final 1 × 1 convolution generates the single-channel binary segmentation output.

## Training Configuration

| Parameter | Configuration |
|---|---|
| Framework | PyTorch |
| Input resolution | 224 × 224 |
| Batch size | 8 |
| Training epochs | 40 |
| Optimizer | AdamW |
| Learning rate | 1 × 10⁻⁴ |
| Weight decay | 1 × 10⁻⁵ |
| Learning-rate scheduler | Cosine Annealing |
| Loss function | Binary Cross-Entropy + Dice Loss |
| Transformer blocks | 6 |
| Attention heads | 12 |
| Trainable parameters | Approximately 56.27 million |
| Binary mask threshold | 0.5 |

The model checkpoint with the highest validation Dice Similarity Coefficient was selected for final evaluation.

## Experimental Results

The proposed TransUNet achieved the following results on the held-out Kvasir-SEG test set of 150 images:

| Evaluation Metric | Test Result |
|---|---:|
| Dice Similarity Coefficient (DSC) | **0.8954** |
| Intersection over Union (IoU) | **0.8173** |
| F1-score | **0.8954** |
| Pixel Accuracy | **0.9691** |

The best validation DSC obtained during training was 0.9169 at epoch 35.

### Comparison with Other Architectures

| Model | DSC / F1 | IoU | Accuracy |
|---|---:|---:|---:|
| Attention U-Net | 0.6585 | 0.4909 | 0.9015 |
| ResUNet | 0.7320 | 0.7370* | 0.9090 |
| TransResNet | 0.8903 | 0.8023 | 0.9627 |
| **TransUNet** | **0.8954** | **0.8173** | **0.9691** |

The results indicate that TransUNet achieved the highest reported test-set performance among the four evaluated architectures in this experimental setup. The difference between TransUNet and TransResNet was relatively small.

## Key Observations

- The hybrid CNN–Transformer approach achieved higher Dice scores than the CNN-based models in the reported experiments.
- Transformer-based global context modelling may help capture relationships between distant image regions.
- Dice and IoU provide more informative measures of segmentation quality than pixel accuracy alone for this task.
- The test DSC of 0.8954 was lower than the best validation DSC of 0.9169, highlighting the importance of independent test-set evaluation.

## Limitations and Future Scope

- Evaluate the models across additional polyp segmentation datasets to examine generalization.
- Conduct repeated training runs with multiple random seeds and report mean and standard deviation.
- Recheck the ResUNet IoU calculation.
- Add qualitative comparisons using segmentation overlays.
- Investigate computational efficiency, inference time, and memory requirements.
- Standardize training configurations across evaluated architectures for more controlled comparisons.

## Research Publication

**Paper:** *Polyp Tumor Segmentation Using TransUNet*

**Conference:** International Conference on Emerging Trends in Technologies for Industry (ICETTI 2027)

**Conference Dates:** 4–5 June 2027

**Submission Status:** Submitted

## Authors

- Manav Doshi
- Lehar Savla
- Disha Patel
- Prayag Maru
- Satishkumar Chavan

**Department of Electronics and Telecommunication Engineering**  
Dwarkadas J. Sanghvi College of Engineering, Mumbai, Maharashtra, India.

## Disclaimer

This repository documents research submitted to ICETTI 2027. The reported results correspond to the experimental setup described in the manuscript and should not be interpreted as clinical validation or evidence of readiness for medical use.
