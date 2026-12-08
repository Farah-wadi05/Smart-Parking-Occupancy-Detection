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

We use PKLot for training and validation, and Kuwait University parking images for testing.

- Training: 20,000 images
- Validation: 4,000 images
- KU cropped images: 683
- KU frozen test set: 321 images
- Classes: Occupied and Empty
- Random seed: 42

## Repository Files

- PKLot_Data_Preparation.ipynb: Dataset preparation code.
- DATA_CARD.md: Dataset documentation.
- Dataset_Split.csv: Selected image paths, splits, and labels.
- Example_Images.png: Sample images from both classes.
- Smart_Parking_Baseline.ipynb: Baseline model code.
- baseline_results.csv: Comparison of the trivial and pretrained ResNet18 baselines.
- baseline_comparison.png: Baseline performance comparison.
- baseline_training_history.csv": Training and validation metrics for each epoch.
- training_history.png: Training and validation learning curves.
- confusion_matrices.png: Confusion matrices for both baseline models.
- resnet_classification_report.csv: Per-class ResNet18 evaluation metrics.
- trivial_classification_report.csv: Per-class trivial baseline metrics.
- validation_errors.csv: Misclassified validation samples.
- validation_predictions.csv: Validation predictions and ground-truth labels.
- confusion_matrix.png: Confusion matrix.
- evaluation_metrics.json: Model evaluation results.
- failure_analysis.csv: Incorrect predictions analysis.
- ku_failure_analysis.png: Failure analysis visualization.
- ku_prediction_gallery.png: KU prediction examples.
- ku_predictions.csv: KU test predictions.
- test_set_files.txt: Frozen test image list.
- test_set_sha256.txt: Frozen test set hash.
  
## Dataset Preparation
1. Download PKLot from https://huggingface.co/datasets/teenygrad/pklot.
2. Upload the archive to Google Drive.
3. Open PKLot_Data_Preparation.ipynb in Google Colab.
4. Mount Google Drive and update the dataset path if needed.
5. Run the notebook cells in order.

## Baseline Models
- Constant-Empty Baseline (Trivial Baseline).
- ImageNet-pretrained ResNet18 with a frozen backbone and a trained final classification layer (Linear Probe).
Baseline Training

1. Open "Smart_Parking_Baseline.ipynb" in Google Colab.
2. Enable the GPU runtime.
3. Upload the prepared PKLot dataset ("PKLot_Prepared.zip").
4. Update the dataset path if necessary.
5. Run all notebook cells in order.

Training Configuration

- Architecture: ResNet18
- Pretrained weights: ImageNet
- Training samples: 20,000
- Validation samples: 4,000
- Input size: 224 × 224
- Batch size: 64
- Epochs: 5
- Optimizer: Adam
- Loss function: Cross-Entropy Loss
- Training strategy: Frozen backbone with a trainable classification head.
- Total parameters: 11,177,538
- Trainable parameters: 1,026
  
## Evaluation

### Baseline Evaluation

The trivial baseline predicted all validation images as Empty and achieved 50.00% accuracy and 33.33% Macro-F1. The frozen ResNet18 baseline, which uses pretrained ImageNet features and a trained final classification layer, achieved 99.55% accuracy and 99.55% Macro-F1 on the 4,000-image PKLot validation set.

### Kuwait University Test Evaluation

 ### Kuwait University Dataset

The project includes parking images collected at Kuwait University.

- Original Images: Images before cropping.
- Cropped Images: 683 parking-space images after cropping.
- Frozen Test Set: 321 selected images used for model evaluation.

The dataset is available through Google Drive:
- Original Images: https://drive.google.com/drive/folders/1zCYGb8c2vN3-RgmAwPSYb-oFTKPRDRnx?usp=drive_link
  
- Cropped Images: https://drive.google.com/drive/folders/1BxwyVzlmj_FAEJjs0IOnwcB6Gz_CNyZB?usp=drive_link
The model was evaluated on a separate Kuwait University test set containing 321 parking-space crops, including 66 Empty and 255 Occupied samples. It achieved 96.26% accuracy, 97.75% Macro-Precision, 90.91% Macro-Recall, and 93.85% Macro-F1. The confusion matrix showed 12 incorrect predictions. All errors were Empty spaces classified as Occupied.

 ### Grad-CAM and Failure Analysis

Grad-CAM was implemented using the last convolutional block of ResNet18 to visualize the regions influencing an incorrect prediction. The failure analysis identified 12 errors, all involving Empty spaces predicted as Occupied. Nearby vehicles, shadows, lighting conditions, and surrounding objects may have contributed to these errors, although these factors are possible explanations rather than confirmed causes.

## Frozen Test Set

The Kuwait University frozen test set contains 321 images:
- Occupied: 255 images
- Empty: 66 images

The test image list and its SHA-256 hash are stored in:
- test_set_files.txt
- test_set_sha256.txt

The frozen test set must not be used for training or model tuning.

## Next Steps

- Implement Active Learning using a separate unlabeled dataset.
- Compare Active Learning with random sampling.
- Improve the model based on validation results.
- Complete the final evaluation and documentation.
  
## Reference
-Almeida et al. (2015). PKLot - A robust dataset for parking lot classification.

-Gildenblat, J. et al. PyTorch library for CAM methods. GitHub repository: https://github.com/jacobgil/pytorch-grad-cam.
