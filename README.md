# Explainable Deep Learning for Breast Ultrasound Classification

## Overview
A lightweight research pilot comparing a CNN trained from scratch and an ImageNet-pretrained ResNet50 with a frozen backbone on BreastMNIST. Grad-CAM is used to examine image regions associated with predictions. The work extends my interests in medical imaging and explainable AI.

**Status:** Implementation prepared; experimental results pending execution and review. This is an educational benchmark, not a clinical tool or a claim of research novelty.

## Research question
How do a lightweight CNN and a pretrained ResNet50 compare in classification performance, and what regions influence their predictions?

## Methodology
- BreastMNIST: 780 ultrasound images; official train/validation/test splits (546/78/156).
- 128 × 128 RGB-converted images; malignant mapped to positive class.
- Weighted cross-entropy; one fixed random seed; validation AUC checkpoint selection.
- Accuracy, precision, recall, F1, ROC-AUC, confusion matrices and Grad-CAM.

## Run in Google Colab
1. Open https://colab.research.google.com/ and upload `research.ipynb`.
2. Choose Runtime → Change runtime type → GPU, if available.
3. Run all cells. The notebook downloads the dataset and pretrained weights automatically.
4. Review the outputs and download `research_results.zip` from the Files sidebar.
5. Extract and add the `results/` folder to this repository. Save the executed notebook if desired.

For local execution, install the dependencies in `requirements.txt` and open the notebook with Jupyter. The `%pip` cell can be skipped if MedMNIST is already installed.

## Results
Pending. After execution, add the measured metrics from `results/model_comparison.csv`, inspect the confusion matrices and Grad-CAM examples, and summarize the observations in your own words. Do not report unverified scores.

## Limitations
This pilot changes both model architecture and pretraining, so it cannot isolate the effect of transfer learning. One seed, small sample size, no external validation, and qualitative heatmaps limit conclusions. Grad-CAM does not prove clinical correctness. Future work: matched architecture ablation, multiple seeds, quantitative explainability evaluation and external validation.

## References
- Yang et al. MedMNIST v2 (2023): https://doi.org/10.1038/s41597-022-01721-8
- Al-Dhabyani et al. Dataset of breast ultrasound images (2020): https://doi.org/10.1016/j.dib.2019.104863
- He et al. ResNet (2016): https://arxiv.org/abs/1512.03385
- Selvaraju et al. Grad-CAM (2017): https://arxiv.org/abs/1610.02391
- Dataset repository: https://github.com/MedMNIST/MedMNIST

Dataset and pretrained weights retain their original terms. Do not redistribute data or weights without checking their licenses.
