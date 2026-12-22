# Smart Parking Occupancy Detection

CpE 433 - Computer Vision
Kuwait University - Fall 2026

## Project Overview
The project aims to classify parking spaces as occupied or empty using deep learning.

## Team Members
- Farah
- Dalal
- Batoul

## Dataset

We use PKLot for training and validation, and Kuwait University parking images for independent testing.

- **Training:** 20,000 images
- **Validation:** 4,000 images
- **KU real cropped images:** 751 images
- **KU images needing review:** 7 images
- **KU frozen test set:** 744 confirmed images
  - Empty: 184 images
  - Occupied: 560 images
- **Augmented KU copies:** 249 images (excluded from the main test evaluation)
- **Classes:** Occupied and Empty
- **Random seed:** 42

## Repository Files

- `PKLot_Data_Preparation.ipynb`: Dataset preparation code.
- `DATA_CARD.md`: Dataset documentation.
- `Dataset_Split.csv`: Selected image paths, splits, and labels.
- `Example_Images.png`: Sample images from both classes.
- `Smart_Parking_Occupancy_Classification_Milestone.ipynb`: Main project notebook for model training and evaluation.
- `baseline_results.csv`: Comparison of baseline models.
- `baseline_comparison.png`: Baseline performance comparison.
- `baseline_training_history.csv`: Training and validation metrics for each epoch.
- `training_history.png`: Training and validation learning curves.
- `resnet_classification_report.csv`: Per-class ResNet18 evaluation metrics.
- `trivial_classification_report.csv`: Per-class trivial baseline metrics.
- `validation_errors.csv`: Misclassified validation samples.
- `validation_predictions.csv`: Validation predictions and ground-truth labels.
- `evaluation_metrics.json`: Model evaluation results.
- `ku_confusion_matrix.png`: KU confusion matrix.
- `ku_error_summary.csv`: Summary of KU prediction errors.
- `ku_evaluation_metrics.json`: KU evaluation metrics.
- `ku_final_summary.csv`: Summary of KU evaluation results.
- `ku_misclassified_images.csv`: Misclassified KU images.
- `ku_real_errors.csv`: Prediction errors on real KU images.
- `ku_real_predictions.csv`: Predictions on real KU images.
- `ku_results_comparison.csv`: Comparison of KU evaluation results.
- `test_set_files.txt`: Frozen test image list.
- `test_set_sha256.txt`: Frozen test set hash.
  
## Dataset Preparation
1. Download PKLot from https://huggingface.co/datasets/teenygrad/pklot.
2. Upload the archive to Google Drive.
3. Open PKLot_Data_Preparation.ipynb in Google Colab.
4. Mount Google Drive and update the dataset path if needed.
5. Run the notebook cells in order.

## Models
Constant-Empty Baseline: A trivial classifier that predicts all parking spaces as Empty.

Frozen ResNet18 (Linear Probe): An ImageNet-pretrained ResNet18 with a frozen backbone and a trainable final classification layer.

Fine-Tuned ResNet18: A ResNet18 initialized using the trained frozen baseline weights, with all layers unfrozen and trained using a reduced learning rate and early stopping.

1. Open "Smart_Parking_Baseline.ipynb" in Google Colab.
2. Enable the GPU runtime.
3. Upload the prepared PKLot dataset ("PKLot_Prepared.zip").
4. Update the dataset path if necessary.
5. Run all notebook cells in order.

### Training Configuration

| Parameter | Frozen ResNet18 | Fine-Tuned ResNet18 |
|---|---|---|
| Architecture | ResNet18 | ResNet18 |
| Initialization | ImageNet weights | Trained frozen baseline |
| Training samples | 20,000 | 20,000 |
| Validation samples | 4,000 | 4,000 |
| Input size | 224 × 224 | 224 × 224 |
| Batch size | 64 | 64 |
| Maximum epochs | 5 | 20 |
| Learning rate | 0.001 | 0.0001 |
| Optimizer | Adam | Adam |
| Loss function | Cross-Entropy | Cross-Entropy |
| Total parameters | 11,177,538 | 11,177,538 |
| Trainable parameters | 1,026 | 11,177,538 |
| Early stopping | No | Yes |
| Patience | N/A | 5 epochs |
| Monitoring metric | N/A | Validation Macro-F1 |
| Checkpoint selection | Final epoch | Best validation Macro-F1 |
| Random seed | 42 | 42 |

The fine-tuned model uses validation Macro-F1 for early stopping and best-checkpoint selection. The independent Kuwait University test set is excluded from training and model tuning.
  
## Evaluation

### Model Training

1. Open the main project notebook in Google Colab.
2. Enable the GPU runtime.
3. Upload the prepared PKLot dataset (PKLot_Prepared.zip).
4. Update the dataset path if necessary.
5. Run the preprocessing and data-loading cells.
6. Train and evaluate the Constant-Empty and Frozen ResNet18 baselines.
7. Load the trained frozen ResNet18 weights.
8. Unfreeze all model layers and perform full fine-tuning.
9. Apply early stopping based on validation Macro-F1.
10. Restore the best model checkpoint for evaluation.

### Kuwait University Test Evaluation

### Kuwait University Dataset

The project includes parking-space images collected at Kuwait University for independent model evaluation.

The dataset contains:
- **Original Cropped Images:** 751 real parking-space crops.
- **Confirmed Images:** 744 images, including 184 Empty and 560 Occupied samples.
- **Needs Review:** 7 images excluded from the main evaluation.
- **Augmented Copies:** 249 additional augmented images generated from existing real crops. These copies are not considered independent test samples.

The dataset is available through Google Drive:

The dataset is available through Google Drive:
- Original Images: https://drive.google.com/drive/folders/1zCYGb8c2vN3-RgmAwPSYb-oFTKPRDRnx?usp=drive_link
  
- Cropped Images: https://drive.google.com/drive/folders/1YsIOcxsN76Aj2CQ52J_V1WhgYwI-k8-Z?usp=sharing
  
- Augmented_Copies : https://drive.google.com/drive/folders/1w8YWzAkmlYdg4E2EfHg3QrwmwovC4TIM?usp=sharing
### Model Evaluation Results

The ResNet18 model was evaluated on a separate Kuwait University test set containing 744 confirmed real parking-space crops, including 184 Empty and 560 Occupied samples.

The model achieved the following results:

- **Accuracy:** 94.09%
- **Macro-Precision:** 95.81%
- **Macro-Recall:** 88.41%
- **Macro-F1:** 91.40%

The confusion matrix showed 44 incorrect predictions. These included 42 Empty spaces classified as Occupied and 2 Occupied spaces classified as Empty.

The model achieved a 95% bootstrap confidence interval of 0.8822–0.9426 for Macro-F1 and 0.9198–0.9599 for Accuracy.

### Grad-CAM and Failure Analysis

Grad-CAM was implemented using the last convolutional block of ResNet18 to visualize the image regions influencing the model's predictions.

The failure analysis identified 44 incorrect predictions. Most errors involved Empty parking spaces classified as Occupied (42 cases), while only 2 Occupied spaces were classified as Empty.

The Grad-CAM visualization suggests that nearby vehicles may influence the model's predictions instead of focusing only on the parking space itself. This is a possible explanation for some classification errors, rather than a confirmed cause.

### Inference Time Evaluation

The model's inference time was measured directly during the forward pass, excluding image loading and preprocessing.

The results were:
- **Average Inference Time:** 0.921 ms per image.
- **Throughput:** 1086.17 images per second.
- **Device:** CUDA GPU.

These results indicate that the model can classify parking-space images efficiently.

### Frozen Test Set

The independent Kuwait University test set contains 744 confirmed real images:
- **Occupied:** 560 images.
- **Empty:** 184 images.

The test set manifest is stored in:
- `test_set_files.txt`

The frozen test set was kept separate from training and model tuning and was used for the final evaluation. Augmented copies were excluded from the main test results to avoid treating modified versions of existing images as independent samples.

## Next Steps

- Implement Active Learning using a separate unlabeled dataset.
- Compare Active Learning with random sampling.
- Improve the model based on validation results.
- Complete the final evaluation and documentation.
  
## Reference
-Almeida et al. (2015). PKLot - A robust dataset for parking lot classification.

-Gildenblat, J. et al. PyTorch library for CAM methods. GitHub repository: https://github.com/jacobgil/pytorch-grad-cam.
