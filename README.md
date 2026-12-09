# Explainable Deep Learning for Breast Ultrasound Classification

## Overview
This reproducible research pilot compares a lightweight convolutional neural network (CNN) trained from scratch with an ImageNet-pretrained ResNet50 using a frozen backbone. The models classify BreastMNIST ultrasound images into malignant and normal/benign categories. Grad-CAM is used to explore the spatial regions associated with their predictions.

**Status:** Initial experiment completed (single seed). This is an educational research benchmark, not a clinically validated diagnostic tool or a claim of methodological novelty.

## Research question
How do a lightweight CNN and a pretrained ResNet50 compare in classification performance, and what image regions are associated with correct and incorrect predictions?

## Methodology
- Dataset: BreastMNIST (780 images; official training/validation/test splits of 546/78/156).
- Input: 128 × 128 RGB-converted images; malignant is the positive class.
- Models: custom CNN and ImageNet-pretrained ResNet50 with a frozen backbone.
- Training: weighted cross-entropy, 8 epochs, batch size 32, learning rate 0.001, seed 42; checkpoint selection using validation ROC-AUC.
- Evaluation: accuracy, precision, recall (sensitivity), F1-score, ROC-AUC and confusion matrices.
- Explainability: qualitative Grad-CAM visualizations of selected correct and incorrect predictions.

## Results
The following metrics are from the completed experiment on the official 156-image test split.

| Metric | CNN | ResNet50 |
|---|---:|---:|
| Accuracy | 78.21% | 91.67% |
| Precision (malignant) | 56.90% | 87.18% |
| Recall (malignant) | 78.57% | 80.95% |
| F1-score (malignant) | 0.6600 | 0.8395 |
| ROC-AUC | 0.8450 | 0.9355 |
| Specificity | 78.07% | 95.61% |

![Model comparison](results/model_comparison.png)

ResNet50 achieved higher values for all reported metrics, with an accuracy improvement of 13.46 percentage points and a ROC-AUC increase of 0.0904. The main improvement was a reduction in false-positive malignant predictions rather than a large increase in malignant-case detection.

### Error analysis

| Test outcome | CNN | ResNet50 |
|---|---:|---:|
| True negatives | 89 | 109 |
| False positives | 25 | 5 |
| False negatives | 9 | 8 |
| True positives | 33 | 34 |

![Confusion matrices](results/confusion_matrices.png)

The test split contains 114 normal/benign and 42 malignant images. ResNet50 reduced false positives by 80% but detected only one additional malignant image. It still missed eight of 42 malignant images, illustrating why accuracy alone is insufficient in medical image classification.

### Training and discrimination

![Training curves](results/training_curves.png)

ResNet50 training loss decreased from 0.599 to 0.251, compared with 0.628 to 0.521 for the CNN. ResNet50 also achieved a higher validation ROC-AUC throughout the eight epochs, reaching 0.967. CNN validation ROC-AUC fluctuated more and reached 0.892 in the final epoch. These trends are consistent with stronger performance in this particular experiment, not proof of superior generalization across datasets.

![ROC curves](results/roc_curves.png)

### Qualitative explainability

![Grad-CAM examples](results/gradcam_visualizations.png)

Six selected test images illustrate different prediction outcomes:
- Test #0: ResNet50 correctly predicts malignancy while the CNN does not. ResNet50 highlights an upper image region; localization accuracy is unverified.
- Test #1: ResNet50 correctly predicts normal/benign while the CNN predicts malignancy. The heatmaps show different spatial activation patterns, including areas surrounding the visible dark region.
- Test #7: The CNN correctly predicts malignancy, whereas ResNet50 does not.
- Test #24: Both models incorrectly predict normal/benign for a malignant image; activations extend into lower image regions.

The visualizations suggest that both models can rely on regions outside the apparent lesion. They do not establish that one model provides more medically meaningful explanations. No lesion-mask comparison or clinician assessment was performed, and the six examples are illustrative rather than a representative quantitative evaluation.

## Reproduce the experiment
1. Open [Google Colab](https://colab.research.google.com/) and upload `research.ipynb`.
2. Select Runtime → Change runtime type → GPU, if available.
3. Run all cells. The notebook downloads the dataset and pretrained weights.
4. Download `research_results.zip` from the Files sidebar.

For local execution, install `requirements.txt` and open the notebook with Jupyter. The `%pip` cell can be skipped if MedMNIST is already installed.

The recorded run configuration, per-epoch training histories, test predictions and measured metrics are available in `results/`.

## Limitations and future work
- Single random seed and a small test set; uncertainty across training runs has not been estimated.
- Different architectures and initialization strategies confound the effect of transfer learning. A randomly initialized ResNet50 versus a pretrained ResNet50 would provide a more controlled comparison.
- No independent external validation or clinical assessment.
- Qualitative Grad-CAM alone does not establish faithful explanations or lesion localization.

Future experiments could evaluate multiple seeds, compare matched architectures with and without pretraining, quantify attribution localization using suitable lesion annotations, and assess robustness to image perturbations.

## References
- Yang et al. MedMNIST v2 (2023): https://doi.org/10.1038/s41597-022-01721-8
- Al-Dhabyani et al. Dataset of breast ultrasound images (2020): https://doi.org/10.1016/j.dib.2019.104863
- He et al. ResNet (2016): https://arxiv.org/abs/1512.03385
- Selvaraju et al. Grad-CAM (2017): https://arxiv.org/abs/1610.02391
- Dataset repository: https://github.com/MedMNIST/MedMNIST

Dataset and pretrained weights retain their original terms. Check the applicable dataset terms before publicly redistributing example images or visualizations containing them.
