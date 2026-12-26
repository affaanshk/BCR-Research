# BCR Research: Mammography Image Analysis & Deep Learning

A collection of research implementations exploring mammography image preprocessing, anatomical segmentation, and deep learning-based breast cancer classification.

This repository serves as the central overview of a broader Medical Image Analysis and Deep Learning research project, connecting three complementary technical implementations into one research workflow.

## Research Overview

The research explores computational methods for processing mammography images, identifying anatomical structures, and evaluating deep learning architectures for downstream classification.

The work is organized into three interconnected components.

## Research Components

### 1. Mammography Preprocessing Pipeline

**Repository:** [Mammography-Preprocessing-Pipeline](https://github.com/affaanshk/Mammography-Preprocessing-Pipeline)

A modular preprocessing framework designed to standardize mammography images for downstream deep learning workflows.

**Key components:**
- Acquisition artifact removal and suppression.
- Pectoral muscle suppression.
- Distance-transform-based mask blending and boundary feathering.
- Morphological image-processing operations.
- Image resizing, intensity mapping, and normalization.
- Integrated preprocessing workflow.

**Implementation:** Python, PyTorch, OpenCV, NumPy, SciPy.

### 2. Pectoral Muscle Segmentation

**Repository:** [Mammography-Pectoral-Segmentation-U-Net](https://github.com/affaanshk/Mammography-Pectoral-Segmentation-U-Net)

A deep learning-based framework for automatic pectoral muscle segmentation in mediolateral oblique (MLO) mammograms.

**Key components:**
- Manual polygon annotation workflow using LabelMe.
- U-Net architecture with a ResNet-18 encoder.
- Multi-class segmentation of background, pectoral muscle, and acquisition artifacts.
- Morphological mask refinement and post-processing.
- Feathered boundary blending.
- Segmentation visualization and qualitative comparison.

**Implementation:** Python, PyTorch, Torchvision, OpenCV, NumPy.

### 3. AF-ViT-MAGNet: Breast Cancer Classification

**Repository:** [AF-ViT-MAGNet-Breast-Cancer-Classification](https://github.com/affaanshk/AF-ViT-MAGNet-Breast-Cancer-Classification)

An experimental Adaptive-Fusion Vision Transformer architecture exploring mask-guided feature extraction for mammography classification and BI-RADS-aligned prediction.

**Key components:**
- ViT-B/16-based transformer architecture.
- Mask-Attention Gating (MAG) module using segmentation priors.
- Multi-aggregation feature fusion.
- Classification loss with segmentation regularization.
- Patient-wise stratified dataset partitioning.
- Comparative benchmarking of CNNs, Vision Transformers, and MLP-Mixer architectures.
- Evaluation using multi-class classification metrics.

**Implementation:** Python, PyTorch, Torchvision, timm, scikit-learn.

## Overall Research Workflow

The three repositories address complementary stages of the broader mammography analysis workflow.

```mermaid
flowchart TD
    A["Mammography Image"] --> B["Image Preprocessing"]
    B --> C["Artifact Suppression"]
    C --> D["Pectoral Muscle Segmentation"]
    D --> E["Mask Refinement & Blending"]
    E --> F["Image Normalization"]
    F --> G["Deep Learning Classification"]
    G --> H["AF-ViT-MAGNet & Benchmark Models"]
    H --> I["BI-RADS-Aligned Prediction & Evaluation"]
```

The preprocessing and segmentation components prepare and refine mammography images, while the classification component explores transformer-based and alternative deep learning architectures.

Refer to the individual repositories for implementation details, model configurations, and experimental documentation.

## Technologies and Research Methods

- **Programming:** Python
- **Deep Learning:** PyTorch, Torchvision
- **Computer Vision:** OpenCV, NumPy, SciPy
- **Segmentation:** U-Net, ResNet-18
- **Transformers:** Vision Transformer (ViT-B/16), Swin Transformer, DeiT
- **Classification Architectures:** CNNs, ResNet, ConvNeXt, EfficientNet, MLP-Mixer
- **Image Processing:** Morphological operations, distance transforms, Gaussian filtering, mask blending, normalization
- **Annotation:** LabelMe and polygon-based mask generation
- **Evaluation:** Accuracy, Precision, Recall, F1-score

## Research Context

This work was conducted in the context of a Research Internship in Medical Image Analysis and Deep Learning at **Bharati Vidyapeeth (Deemed to be University)**.

**Internship period:** June 2025 – June 2026

The associated research manuscript is documented in the individual technical repositories as under review. Publication and citation details will be updated when available.

## Repository Organization

| Repository | Research Focus |
|---|---|
| Mammography-Preprocessing-Pipeline | Image preparation and standardization |
| Mammography-Pectoral-Segmentation-U-Net | Anatomical segmentation |
| AF-ViT-MAGNet-Breast-Cancer-Classification | Classification and model benchmarking |

This repository is an overview and navigation point. The actual implementations and their technical documentation are maintained in the linked repositories.

## Data and Usage Disclaimer

This repository does not distribute the underlying mammography datasets or patient-identifiable medical images.

Access to datasets, annotations, model weights, and other research materials is subject to their respective permissions and usage restrictions.

The documented methods and experimental models are research implementations and are not clinically validated diagnostic systems. They should not be used for clinical decision-making.

## Acknowledgements

This research was conducted in the context of a research internship at Bharati Vidyapeeth (Deemed to be University). Institutional, supervisory, and collaborator acknowledgements should be included where applicable and authorized.
