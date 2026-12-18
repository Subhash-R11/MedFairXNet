# MedFairXNet

## Explainable, Uncertainty-Aware and Fairness-Oriented Deep Learning Framework for Melanoma Detection

---

## About the Project

MedFairXNet is a research project focused on computer-aided melanoma detection from dermoscopic images. The study develops and evaluates a proposed hybrid CNN–Transformer architecture, **MelanoFusion**, against five established deep-learning benchmark models across three dermoscopic datasets.

**MedFairXNet is the GitHub repository name, while MelanoFusion is the model and manuscript name. Both refer to the same research project and codebase.**

The project investigates melanoma classification alongside lesion preprocessing and segmentation, explainability, calibration, confidence analysis, subgroup evaluation, and architectural ablation.

The research does **not assume that the proposed model must outperform every benchmark**. Model performance is analysed using the experimental results obtained from the research workflow.

---

## Research Objective

The primary objective is to develop and evaluate a multi-dataset deep-learning framework for melanoma detection and compare the proposed MelanoFusion architecture against established CNN and Transformer-based models.

The study aims to:

- Evaluate melanoma classification across multiple dermoscopic datasets.
- Compare the proposed hybrid architecture with established deep-learning models.
- Analyse sensitivity, specificity, ROC-AUC, precision, recall, and F1-score.
- Investigate model calibration and confidence behaviour.
- Evaluate lesion segmentation as a separate research task.
- Examine explainability and available demographic subgroup behaviour.
- Conduct matched multi-seed experiments and architectural ablation.

The study does **not claim that the proposed architecture is superior or clinically ready**.

---

## Datasets

Three dermoscopic datasets are used in this research.

### 1. HAM10000

HAM10000 is a large multi-source dermoscopic image dataset containing **10,015 images**.

| Partition | Images | Melanoma Cases |
|---|---:|---:|
| Training | 7,000 | 778 |
| Validation | 1,505 | 167 |
| Testing | 1,510 | 168 |
| **Total** | **10,015** | — |

The split follows a 70:15:15 partitioning strategy at the lesion level.

Dataset: https://www.kaggle.com/datasets/kmader/skin-cancer-mnist-ham10000

### 2. ISIC 2018

The ISIC 2018 Task 3 dataset is used as a held-out classification evaluation cohort.

- Test images: **1,512**
- Melanoma cases: **171**

ISIC 2018 is treated as a held-out same-distribution cohort rather than a fully independent-site validation dataset.

Dataset: https://challenge.isic-archive.com/data/

### 3. PH² Dataset

The PH² dataset is used for external classification and segmentation evaluation.

- Total images: **200**
- Melanoma cases: **40**

Dataset: https://www.kaggle.com/datasets/spacesurfer/ph2-dataset

### Dataset Usage

The datasets are obtained from their respective third-party sources. They are not redistributed as part of this repository. Users should follow the original dataset terms and licensing conditions.

---

## Proposed Model: MelanoFusion

MelanoFusion is a hybrid CNN–Transformer architecture designed for dermoscopic image classification.

The architecture combines convolutional feature extraction with hierarchical Transformer representations.

### Architecture Components

- EfficientNetV2-S convolutional feature extraction branch.
- Swin Transformer (Swin-T) feature extraction branch.
- Feature projection layers.
- Eight-head cross-attention mechanism.
- Learned spatial lesion-attention block.
- Multi-scale feature-pyramid processing.
- Two-layer Transformer encoder.
- Melanoma classification head.
- Auxiliary uncertainty head in the originally submitted configuration.

The submitted model contains **65,287,373 parameters**.

### Important Implementation Notes

- The auxiliary uncertainty head in the submitted configuration did not receive a supervised training signal and was not used during inference.
- Fairness regularisation was inactive in the main submitted training because validated protected-group labels were unavailable.
- The study does not claim that the model establishes fairness across demographic or skin-tone groups.
- Matched-protocol experiments investigate whether the proposed architecture demonstrates an advantage under a shared training procedure.

---

## Benchmark Models

MelanoFusion is compared against five established deep-learning architectures.

| Model | Architecture |
|---|---|
| DenseNet121 | Dense Convolutional Neural Network |
| ResNet101 | Residual Convolutional Neural Network |
| EfficientNetV2-S | Efficient Convolutional Neural Network |
| ConvNeXt-Tiny | Modern Convolutional Neural Network |
| Swin Transformer | Hierarchical Vision Transformer |
| **MelanoFusion** | **Hybrid CNN–Transformer Architecture** |

---

## Research Workflow

The research workflow consists of the following stages:

1. Collection and loading of dermoscopic image datasets.
2. Dataset organisation and binary melanoma/non-melanoma label preparation.
3. Lesion-level training, validation, and testing partitioning.
4. Image preprocessing and standardisation.
5. Lesion segmentation using a U-Net-based approach.
6. Training of the five benchmark classification models.
7. Training and evaluation of MelanoFusion.
8. Classification performance evaluation across the three datasets.
9. Calibration, confidence, and subgroup analysis.
10. Explainability analysis and architectural ablation.
11. Matched three-seed experiments for comparative evaluation.

### Image Preprocessing

The documented preprocessing workflow includes:

- Hair removal.
- Median filtering using a 3 × 3 kernel.
- Contrast Limited Adaptive Histogram Equalization (CLAHE).
- Reference-based colour normalisation.
- Centre-aware watershed localisation.
- Image resizing to 224 × 224 pixels.

### Segmentation Distinction

The U-Net segmentation model is evaluated as a separate research endpoint.

The segmentation model receives the preprocessed RGB image and watershed prior as a four-channel input.

**The predicted segmentation mask and watershed prior are not fed into the classification models.** MelanoFusion receives a 224 × 224 RGB image for classification.

---

## Model Training and Computational Environment

The revised manuscript reports experiments conducted in a Kaggle Linux environment.

| Component | Configuration |
|---|---|
| Python | 3.12.13 |
| PyTorch | 2.10.0+cu128 |
| CUDA | 12.8 |
| GPU Environment | NVIDIA Tesla T4 GPUs |
| Input Image Size | 224 × 224 |
| Submitted Checkpoint Seed | 42 |
| Matched Protocol Seeds | 42, 123, 456 |

### Submitted Benchmark Training

The benchmark models were initialised using ImageNet pretrained weights.

The reported training configuration includes:

- Optimiser: AdamW.
- Learning rate: 1 × 10⁻⁴.
- Weight decay: 1 × 10⁻⁴.
- Batch size: 32.
- Maximum epochs: 10.
- Early stopping patience: 3.
- Loss function: Class-weighted binary cross-entropy.
- Data augmentation: Horizontal/vertical flips and small rotations.

The submitted MelanoFusion checkpoint used a different configuration, including frozen pretrained encoders, physical batch size 4 with gradient accumulation, and a learning rate of 5 × 10⁻⁶.

### Matched Three-Seed Experiments

All six models were also retrained using a shared experimental protocol.

- ImageNet pretrained initialisation.
- All model parameters trainable.
- AdamW optimiser.
- Learning rate: 1 × 10⁻⁴.
- Weight decay: 1 × 10⁻⁴.
- Cosine annealing learning-rate schedule.
- Eight training epochs.
- Batch size: 32.
- Class-weighted binary cross-entropy.
- Gradient clipping at 1.0.
- ImageNet normalisation.
- Three random seeds: 42, 123, and 456.
- Checkpoint selection based on validation ROC-AUC.

A hyperparameter search of equal effort was not performed across all models.

---

## Evaluation Metrics

### Classification Metrics

- Accuracy.
- Precision.
- Sensitivity (Recall).
- Specificity.
- F1-score.
- ROC-AUC.
- Average Precision (AP).

### Calibration and Confidence Metrics

- Brier Score.
- Expected Calibration Error (ECE).
- Predictive entropy.
- Confidence analysis.
- Temperature-scaling analysis where input scaling was verified.

### Segmentation Metrics

- Dice Score.
- Intersection over Union (IoU).
- Sensitivity.
- Specificity.
- Boundary Accuracy.
- Symmetric Hausdorff Distance.

### Statistical Analysis

The revised manuscript reports:

- 95% bootstrap confidence intervals for ROC-AUC and average precision.
- Wilson confidence intervals for sensitivity and specificity.
- Holm correction for specified multiple comparisons.
- Lesion-clustered bootstrap resampling for HAM10000.

The classification threshold is selected using the HAM10000 validation set by maximising sensitivity subject to validation specificity of at least 0.80. The selected threshold is then applied unchanged to the test cohorts.

This is an experimental operating point and is not a clinically validated threshold.

---

## Experimental Results

### Submitted-Checkpoint ROC-AUC

| Dataset | MelanoFusion | Swin Transformer |
|---|---:|---:|
| HAM10000 | 0.687 | 0.770 |
| ISIC 2018 | 0.733 | 0.872 |
| PH² | 0.850 | 0.878 |

### Melanoma Cases Missed

At the validation-selected operating point, the submitted MelanoFusion checkpoint missed:

| Dataset | Melanoma Cases Missed |
|---|---:|
| HAM10000 | 83 of 168 |
| ISIC 2018 | 138 of 171 |
| PH² | 17 of 40 |

These results demonstrate why ROC-AUC should be interpreted alongside sensitivity and the number of missed melanoma cases.

### Matched-Protocol Results

Under the matched three-seed protocol, MelanoFusion achieved a HAM10000 ROC-AUC of:

**0.737 ± 0.003**

The result was within seed variability of some single-backbone models.

The matched structural ablation did not show a resolved component-level ROC-AUC effect larger than 0.012.

### Interpretation of Results

- The submitted MelanoFusion checkpoint did not outperform all benchmark models.
- The submitted-checkpoint comparison showed MelanoFusion below all five baselines on HAM10000 ROC-AUC after Holm correction.
- The revised evaluation corrected earlier external evaluation errors associated with input-normalisation mismatches.
- The matched experiments do not establish a clear architectural advantage for MelanoFusion.
- Calibration performance should be interpreted against an appropriate reference.
- The uncertainty analysis does not demonstrate that the auxiliary uncertainty head is effective.
- Age- and sex-based subgroup analyses do not establish fairness.
- Validated skin-tone fairness evaluation was not available.

The results are presented as a comparative research evaluation rather than evidence of clinical superiority.

---

## Explainability Analysis

Explainability is considered as part of the broader evaluation of model behaviour.

The revised manuscript includes:

- Grad-CAM.
- LIME.
- SHAP.
- Attention visualisation.
- Occlusion analysis.

### Interpretation and Limitations

- Quantitative Grad-CAM measurements were performed on 336 HAM10000 test images.
- MelanoFusion's Grad-CAM results did not pass the reported faithfulness deletion criterion.
- LIME and SHAP analyses on benchmark models, and attention and occlusion illustrations for MelanoFusion, are qualitative examples involving four cases.
- Visual explanations alone do not establish model faithfulness or clinical usefulness.

The study does not claim that all explanation methods were quantitatively validated.

---

## Reproducibility and Repository Structure

The revised manuscript's Code Availability statement describes the release as containing:

- Training and evaluation workflows.
- Model configuration files.
- Dataset split files containing image and lesion identifiers.
- Trained model weights and hashes.
- Inference entry point.
- Pinned dependency versions.
- Per-image predictions, true labels, probabilities, thresholds, and predicted classes.
- Matched-protocol training scripts.
- Random seed configurations.
- Per-seed predictions and validation histories.
- Calibration and confidence analysis workflows.
- Subgroup audit workflows.
- Architectural ablation workflows.
- Figure-generation workflows.
- SHA-256 manifests.

The actual repository directory structure and available execution instructions should be checked against the published files.

### Clone the Repository

```bash
git clone https://github.com/Subhash-R11/MedFairXNet.git

cd MedFairXNet
