# Diabetic Retinopathy Grading from Fundus Photographs

Five-class diabetic retinopathy (DR) severity grading on EyePACS fundus images: a controlled benchmark of CNN, residual, and transformer models trained from scratch, and lightweight ResNet-18 variants designed for a better accuracy-per-FLOP trade-off.

**Status:** undergraduate capstone research (CSE499, University of Liberal Arts Bangladesh, 2022–2023). Unpublished; a journal manuscript is in preparation.
**Authors:** Md. Mutasim Billah Abu Noman Akanda (first and corresponding author; ran all experiments), supervised by Dr. Mohammed Ashikur Rahman.

## Why this problem

DR is a leading cause of preventable blindness. Screening depends on specialists reading fundus photographs, which is slow and scarce where diabetes prevalence is high and ophthalmologists are few. The aim here is a grader that is accurate under class imbalance and cheap enough to run on modest hardware.

## Data and protocol

- **Dataset:** EyePACS (Kaggle), 35,126 high-resolution fundus images, five severity classes (No DR, Mild, Moderate, Severe, Proliferative).
- **Preprocessing:** resize to 224×224 for baselines and 512×512 for the proposed models, random horizontal flip, ImageNet mean/std normalization, 80/20 train/test split.
- **Training:** all models trained from scratch (no pretrained weights).
- **Metric:** F1 rather than accuracy, because the class distribution is heavily skewed toward No DR and accuracy rewards predicting the majority class.

## Models compared

Custom CNN · ResNet-18 / 34 / 101 / 152 · EfficientNet-B0 / B1 · Vision Transformer (ViT-16)

**RevampResNet18V2** modifies ResNet-18:
- larger first-convolution kernel (7→8) and stride (2→3), derived from the convolution output-size formula to shrink early feature maps and cut FLOPs;
- 512×512 input, so regional lesion clusters stay visible after the more aggressive stem;
- a 256→128→5 classifier head;
- weighted cross-entropy for class imbalance, dropout 0.5, weight decay 1e-4, Adam (lr 1e-5), 30 epochs.

**ResManNet10** is a second lightweight architecture, built for the same efficiency goal.

## Results (test set)

| Model | Test F1 | FLOPs |
|---|---|---|
| ResNet-18 (baseline) | 83% | 1.79B |
| RevampResNet18V2 | **89%** | **894M** |
| ResManNet10 | 86% | 862M |

## Notebooks

| File | Model |
|---|---|
| `DR_Noman_customCNN.ipynb` | Custom CNN |
| `dr-noman-resnet18-kg.ipynb` | ResNet-18 |
| `dr-noman-resnet34-kg-ap.ipynb` | ResNet-34 |
| `DR_Noman_ResNet101.ipynb` | ResNet-101 |
| `dr-noman-resnet152-kg.ipynb` | ResNet-152 |
| `dr-noman-efficientnet-kg.ipynb` | EfficientNet |
| `dr-noman-visiontransformer-kg-v1.ipynb` | Vision Transformer (ViT-16) |

## Limitations

- Single dataset with one 80/20 split: no external validation cohort, no k-fold cross-validation, and no confidence intervals or significance tests between models.
- No lesion-level interpretability (e.g. Grad-CAM) and no calibration analysis.
- Not compared against 2023 and later DR literature. The results are a controlled internal benchmark, not a state-of-the-art claim.

Planned next steps: external validation on Messidor-2, IDRiD, and APTOS-2019; k-fold evaluation with confidence intervals; per-class confusion analysis; Grad-CAM; on-device latency and energy measurement.

## Disclaimer

This is research code and a technical prototype. It is not clinically validated, not a medical device, and must not be used for diagnosis.
