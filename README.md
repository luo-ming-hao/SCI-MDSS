# SCI-MDSS

**A Two-Stage Multimodal MRI-Based Clinical Decision Support System for Spinal Cord Injury Lesion Segmentation**

## Overview

SCI-MDSS is a two-stage deep learning framework designed for automated spinal cord injury (SCI) analysis using multimodal magnetic resonance imaging (MRI).

The framework integrates representative slice screening and lesion segmentation into a unified processing pipeline, aiming to reduce redundant image processing and improve the accuracy of SCI lesion identification.

SCI-MDSS consists of two main components:

- **SCI-RSSNet (Stage 1): Representative Slice Screening Network.** Automatically identifies one representative MRI slice from multiple candidate slices for each patient.
- **MMSCI-Net (Stage 2): Multimodal SCI Lesion Segmentation Network.** Performs pixel-level segmentation of SCI lesions on the selected representative MRI images.

The framework supports three MRI modalities: T1-weighted imaging (T1WI), T2-weighted imaging (T2WI), and short tau inversion recovery (STIR). Each modality is processed using single-channel image inputs.



## Key Components

### 1. SCI-RSSNet: Representative Slice Screening

SCI-RSSNet is designed to identify representative MRI slices from patient-level candidate images.

**Main functions:**

- Binary classification of representative and non-representative slices.
- Automated screening of candidate MRI slices.
- Selection of one representative slice per patient.
- Reduction of redundant image inputs for subsequent segmentation.

### 2. MMSCI-Net: Lesion Segmentation

MMSCI-Net is designed for automated SCI lesion segmentation across different MRI modalities.

The network incorporates three specialized modules:

- **SASE:** Enhances lesion-related feature representation.
- **CSSA:** Improves spatial feature discrimination.
- **AGBR:** Enhances lesion boundary representation.

**Main functions:**

- Single-channel MRI input.
- Adaptation to T1WI, T2WI, and STIR modalities.
- Automated pixel-level lesion segmentation.
- Generation of binary lesion masks.