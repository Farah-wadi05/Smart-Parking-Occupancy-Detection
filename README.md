
# Smart Parking Occupancy Detection

CpE 433 - Computer Vision  
Kuwait University - Fall 2026

## Project Overview

The project aims to classify parking spaces as occupied or empty using deep learning. It compares a trivial baseline, a pretrained ResNet18 model with a frozen backbone, and a fully fine-tuned ResNet18 model.

The project also investigates Active Learning as a beyond-lecture technique and uses Grad-CAM as an extra component for model interpretability and failure analysis.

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

### Dataset Preparation

- `PKLot_Data_Preparation.ipynb`: Dataset preparation code.
- `DATA_CARD.md`: Dataset documentation.
- `Dataset_Split.csv`: Selected image paths, splits, and labels.
- `Example_Images.png`: Sample images from both classes.

### Project Notebooks

- `Smart_Parking_Occupancy_Classification_Milestone.ipynb`: Milestone project notebook.
- `_____Copy_of_Smart_Parking_Occupancy_____.ipynb`: Final project notebook containing model training, fine-tuning, Active Learning, and KU evaluation.

### Baseline Results

- `baseline_results.csv`: Comparison of baseline models.
- `baseline_comparison.png`: Baseline performance comparison.
- `baseline_training_history.csv`: Training and validation metrics for each epoch.
- `training_history.png`: Training and validation learning curves.
- `resnet_classification_report.csv`: Per-class ResNet18 evaluation metrics.
- `trivial_classification_report.csv`: Per-class trivial baseline metrics.
- `validation_errors.csv`: Misclassified validation samples.
- `validation_predictions.csv`: Validation predictions and ground-truth labels.

### Fine-Tuning Results

- `fine_tuning_classification_report.csv`: Fine-tuned model classification report.
- `fine_tuning_comparison.png`: Comparison of baseline and fine-tuned models.
- `fine_tuning_confusion_matrix.png`: Fine-tuned model validation confusion matrix.
- `fine_tuning_errors.csv`: Misclassified validation images.
- `fine_tuning_history.csv`: Fine-tuning training and validation history.
- `fine_tuning_summary.json`: Fine-tuning configuration and final results.
- `fine_tuning_predictions.csv`: Fine-tuned model validation predictions.
- `fine_tuning_training_history.png`: Fine-tuning learning curves.
### Model Checkpoints

The two trained ResNet18 model checkpoints are provided below:

- `resnet18_frozen_baseline.pth` – Frozen ResNet18 baseline model.
- https://drive.google.com/file/d/1mazCdgUp8FMgMj19kXYnt_xjdIirGVbl/view?usp=sharing
- `resnet18_fine_tuned_best.pth` – Best-performing Fine-Tuned ResNet18 model.
- https://drive.google.com/file/d/1_IcVhv_2bDYiETTFsOgadHC6J3Z-pgvK/view?usp=drive_link

These files contain the trained model weights and can be used to load the models for evaluation and prediction.

**Note:** Both checkpoint files are uploaded separately because they could not be attached directly to the README.
### Active Learning Results

- `comparison.png`: Active Learning and Random Selection comparison.
- `config.json`: Active Learning experimental configuration.
- `results.csv`: Results for individual rounds and random seeds.
- `summary.csv`: Mean and standard deviation of experimental results.

### Kuwait University Evaluation Results

- `evaluation_metrics.json`: Earlier model evaluation results.
- `ku_confusion_matrix.png`: Frozen ResNet18 KU confusion matrix.
- `ku_error_summary.csv`: Summary of KU prediction errors.
- `ku_evaluation_metrics.json`: Frozen ResNet18 KU evaluation metrics.
- `ku_final_summary.csv`: Summary of KU evaluation results.
- `ku_misclassified_images.csv`: Misclassified KU images.
- `ku_real_errors.csv`: Prediction errors on real KU images.
- `ku_real_predictions.csv`: Predictions on real KU images.
- `ku_results_comparison.csv`: Comparison of real and augmented KU images.
- `fine_tuned_confusion_matrix.png`: Fine-tuned model KU confusion matrix.
- `fine_tuned_metrics.json`: Fine-tuned model KU evaluation metrics.
- `fine_tuned_predictions.csv`: Fine-tuned model KU predictions.
- `test_set_files.txt`: Test image manifest.
- `test_set_sha256.txt`: Test set manifest SHA-256 hash.

## Dataset Preparation

1. Download PKLot from [https://huggingface.co/datasets/teenygrad/pklot](https://huggingface.co/datasets/teenygrad/pklot).
2. Upload the archive to Google Drive.
3. Open `PKLot_Data_Preparation.ipynb` in Google Colab.
4. Mount Google Drive and update the dataset path if needed.
5. Run the notebook cells in order.

## Models

### Constant-Empty Baseline

A trivial classifier that predicts all parking spaces as Empty. It provides a simple reference for evaluating the performance of the deep learning models.

### Frozen ResNet18 (Linear Probe)

An ImageNet-pretrained ResNet18 with a frozen backbone and a trainable final classification layer.

Only the final classification layer is trained to classify parking spaces as Empty or Occupied. The best model checkpoint is selected using validation Macro-F1.

### Fine-Tuned ResNet18

A ResNet18 initialized using the trained frozen baseline weights. All model layers are unfrozen and trained using a reduced learning rate.

Early stopping is applied to monitor validation Macro-F1 and restore the best-performing checkpoint.

## Training Configuration

| Parameter | Frozen ResNet18 | Fine-Tuned ResNet18 |
|---|---|---|
| Architecture | ResNet18 | ResNet18 |
| Initialization | ImageNet weights | Trained frozen baseline |
| Training samples | 20,000 | 20,000 |
| Validation samples | 4,000 | 4,000 |
| Input size | 224 x 224 | 224 x 224 |
| Batch size | 64 | 64 |
| Maximum epochs | 15 | 15 |
| Completed epochs | 15 | 15 |
| Learning rate | 0.001 | 0.0001 |
| Optimizer | Adam | Adam |
| Loss function | Cross-Entropy | Cross-Entropy |
| Total parameters | 11,177,538 | 11,177,538 |
| Trainable parameters | 1,026 | 11,177,538 |
| Early stopping | No | Yes |
| Patience | N/A | 5 epochs |
| Monitoring metric | Validation Macro-F1 | Validation Macro-F1 |
| Checkpoint selection | Best validation Macro-F1 | Best validation Macro-F1 |
| Best epoch | 5 | 10 |
| Random seed | 42 | 42 |

A smaller learning rate is used during fine-tuning to update the pretrained weights gradually and reduce the risk of losing useful learned features.

The independent Kuwait University test set is excluded from training and model tuning.

## Running the Project

1. Open `Smart_Parking_KU_Evaluation.ipynb` in Google Colab.
2. Enable the GPU runtime.
3. Upload the prepared PKLot dataset (`PKLot_Prepared.zip`).
4. Update the dataset path if necessary.
5. Run the preprocessing and data-loading cells.
6. Evaluate the Constant-Empty baseline.
7. Train and evaluate the Frozen ResNet18 model.
8. Load the best frozen baseline checkpoint.
9. Unfreeze all model layers and perform full fine-tuning.
10. Restore the best fine-tuned checkpoint.
11. Run the Active Learning experiment.
12. Upload the KU dataset and run the independent test evaluation.
13. Run Grad-CAM and failure analysis.

The following model checkpoints are generated during training:

- `resnet18_frozen_baseline.pth`
- `resnet18_fine_tuned_best.pth`

## PKLot Validation Results

All three models were evaluated on the same 4,000-image PKLot validation set.

| Model | Accuracy | Macro-F1 |
|---|---:|---:|
| Constant-Empty Baseline | 50.00% | 33.33% |
| Frozen ResNet18 | 99.55% | 99.55% |
| Fine-Tuned ResNet18 | 99.75% | 99.75% |

The fine-tuned model achieved the highest validation performance, with an improvement of 0.20 percentage points in both Accuracy and Macro-F1 compared with the frozen baseline.

### Fine-Tuning Results

- Best epoch: 10
- Completed epochs: 15
- Early stopping patience: 5 epochs
- Training time: approximately 18.74 minutes
- Correct predictions: 3,990
- Incorrect predictions: 10

The best checkpoint was obtained at epoch 10. Training stopped at epoch 15 after five consecutive epochs without improvement in validation Macro-F1.

## Beyond-Lecture Technique: Active Learning

Active Learning was implemented to investigate whether selecting uncertain images can achieve competitive classification performance using fewer labeled training samples.

The experiment uses the PKLot training set as a simulated unlabeled pool, with labels revealed only for selected samples. A fresh ImageNet-pretrained ResNet18 is used as a frozen feature extractor, while a linear classifier is trained on the selected samples.

Two selection methods were compared:

- **Active Learning:** Selects images with the lowest prediction confidence.
- **Random Selection:** Selects images randomly from the remaining training pool.

Both methods use the same initial labeled samples and experimental settings for each random seed.

### Active Learning Configuration

| Parameter | Value |
|---|---|
| Feature extractor | Frozen ImageNet ResNet18 |
| Selection strategy | Least Confidence |
| Initial labeled images | 500 |
| Images added per round | 500 |
| Number of acquisition rounds | 3 |
| Final labeled images | 2,000 |
| Epochs per training stage | 15 |
| Learning rate | 0.001 |
| Batch size | 64 |
| Optimizer | Adam |
| Loss function | Cross-Entropy |
| Random seeds | 42, 43, 44 |
| Validation samples | 4,000 |

The KU dataset was not used during the Active Learning experiment.

### Active Learning Results

The reported results represent the mean performance across three random seeds.

| Labeled Images | Active Learning Accuracy | Active Learning Macro-F1 | Random Accuracy | Random Macro-F1 |
|---:|---:|---:|---:|---:|
| 500 | 99.21% | 99.21% | 99.21% | 99.21% |
| 1,000 | 97.65% | 97.65% | 99.14% | 99.14% |
| 1,500 | 99.30% | 99.30% | 99.03% | 99.03% |
| 2,000 | 99.12% | 99.12% | 99.23% | 99.23% |

### Macro-F1 Variability

Values are reported as mean +/- standard deviation in percentage points.

| Labeled Images | Active Learning | Random Selection |
|---:|---:|---:|
| 500 | 99.21 +/- 0.05 | 99.21 +/- 0.05 |
| 1,000 | 97.65 +/- 0.34 | 99.14 +/- 0.18 |
| 1,500 | 99.30 +/- 0.04 | 99.03 +/- 0.13 |
| 2,000 | 99.12 +/- 0.31 | 99.23 +/- 0.24 |

Active Learning achieved its highest mean Macro-F1 at 1,500 labeled images. However, it did not consistently outperform Random Selection across all labeling budgets.

## Ablation Experiments

### Ablation 1: Effect of the Sampling Strategy

Active Learning and Random Selection were compared using the same number of labeled images and the same model configuration.

At 1,500 labeled images:

| Sampling strategy | Mean Macro-F1 |
|---|---:|
| Random Selection | 99.03% |
| Active Learning | 99.30% |

Active Learning achieved a higher mean Macro-F1 by approximately 0.27 percentage points at this labeling budget. However, the results at other budgets show that uncertainty-based selection does not consistently outperform random selection.

### Ablation 2: Effect of the Labeling Budget

The number of labeled training images was varied while keeping the Random Selection strategy and model configuration unchanged.

| Labeled Images | Mean Macro-F1 |
|---:|---:|
| 500 | 99.21% |
| 1,000 | 99.14% |
| 1,500 | 99.03% |
| 2,000 | 99.23% |

The results show that increasing the labeling budget from 500 to 2,000 images produced only a small improvement in mean Macro-F1 for the random selection method.

Performance was already high with the initial 500 labeled images.

## Kuwait University Test Evaluation

### Kuwait University Dataset

The project includes parking-space images collected at Kuwait University for independent model evaluation.

The dataset contains:

- **Original Cropped Images:** 751 real parking-space crops.
- **Confirmed Images:** 744 images, including 184 Empty and 560 Occupied samples.
- **Needs Review:** 7 images excluded from the main evaluation.
- **Augmented Copies:** 249 additional augmented images generated from existing real crops. These copies are not considered independent test samples.

The dataset is available through Google Drive:

- Original Images: [Google Drive](https://drive.google.com/drive/folders/1zCYGb8c2vN3-RgmAwPSYb-oFTKPRDRnx?usp=drive_link)

- Cropped Images: [Google Drive](https://drive.google.com/drive/folders/1YsIOcxsN76Aj2CQ52J_V1WhgYwI-k8-Z?usp=sharing)

- Augmented_Copies: [Google Drive](https://drive.google.com/drive/folders/1w8YWzAkmlYdg4E2EfHg3QrwmwovC4TIM?usp=sharing)

### Model Evaluation Results

The Frozen ResNet18 and Fine-Tuned ResNet18 models were evaluated on the same independent Kuwait University test set containing 744 confirmed real parking-space crops.

| Model | Accuracy | Macro-Precision | Macro-Recall | Macro-F1 |
|---|---:|---:|---:|---:|
| Frozen ResNet18 | 94.09% | 95.81% | 88.41% | 91.40% |
| Fine-Tuned ResNet18 | 96.91% | 94.97% | 97.03% | 95.94% |

The Constant-Empty baseline achieved 24.73% Accuracy and 19.83% Macro-F1 on the KU test set.

The fine-tuned model improved Accuracy by approximately 2.82 percentage points and Macro-F1 by approximately 4.55 percentage points compared with the frozen model.

| Model | Correct Predictions | Incorrect Predictions |
|---|---:|---:|
| Frozen ResNet18 | 700 | 44 |
| Fine-Tuned ResNet18 | 721 | 23 |

### Bootstrap Confidence Intervals

The Frozen ResNet18 model achieved the following 95% bootstrap confidence intervals:

- Accuracy: 0.9198–0.9599
- Macro-F1: 0.8822–0.9426

These confidence intervals correspond to the frozen baseline evaluation.

### Augmented Image Evaluation

The 249 augmented KU images were evaluated separately using the frozen baseline and compared with their corresponding real source images.

| Image Group | Samples | Accuracy | Macro-F1 |
|---|---:|---:|---:|
| Real source crops | 249 | 96.79% | 94.92% |
| Augmented copies | 249 | 96.39% | 94.33% |

Augmented copies were not included in the main independent test results or model training.

## Grad-CAM and Failure Analysis

Grad-CAM was implemented using the last convolutional block of ResNet18 to visualize the image regions influencing the model's predictions.

### Frozen ResNet18 Errors

The frozen model produced 44 incorrect predictions:

- Empty classified as Occupied: 42
- Occupied classified as Empty: 2

### Fine-Tuned ResNet18 Errors

The fine-tuned model produced 23 incorrect predictions:

- Empty classified as Occupied: 5
- Occupied classified as Empty: 18

Full fine-tuning reduced the total number of incorrect predictions from 44 to 23 and substantially reduced the number of Empty parking spaces classified as Occupied.

However, the number of Occupied spaces classified as Empty increased, indicating that further improvement is needed to reduce this type of error.

The Grad-CAM visualization suggests that nearby vehicles may influence the model's predictions instead of focusing only on the target parking space. This is a possible explanation for some classification errors rather than a confirmed cause.

## Inference Time Evaluation

The frozen ResNet18 model's inference time was measured during the forward pass, excluding image loading and preprocessing.

The latest notebook recorded:

- **Average Inference Time:** 1.068 ms per image
- **Throughput:** 936.23 images per second
- **Number of runs:** 10
- **Device:** CUDA GPU

These results represent batched GPU inference performance rather than complete end-to-end system latency.

## Frozen Test Set

The current independent Kuwait University test set contains 744 confirmed real images:

- Occupied: 560 images
- Empty: 184 images

The test set manifest is stored in:

- `test_set_files.txt`

The SHA-256 hash is stored in:

- `test_set_sha256.txt`

**SHA-256:**

`dbeb87ebefa34b741fc127bd43c372ec0764fc5a947ef82463c405269a96274d`

This hash identifies the 744-image evaluation manifest.

The KU test images were kept separate from training and model tuning. Augmented copies were excluded from the main test results to avoid treating modified versions of existing images as independent samples.

## Limitations

- Differences between PKLot and Kuwait University images may affect model performance.
- Nearby vehicles, shadows, lighting, and partial visibility may influence predictions.
- The KU dataset contains an imbalance between Empty and Occupied samples.
- Active Learning does not consistently outperform Random Selection.
- The measured inference time depends on the available GPU and batch configuration.

## Conclusion

The project demonstrated that transfer learning can effectively classify parking spaces as Empty or Occupied.

The Fine-Tuned ResNet18 model achieved 99.75% Macro-F1 on the PKLot validation set and 95.94% Macro-F1 on the independent Kuwait University test set.

Active Learning achieved competitive performance with a limited labeling budget, although it did not consistently outperform Random Selection.

Grad-CAM and failure analysis provided insight into model predictions and identified opportunities for future improvements.

## References

- Almeida et al. (2015). PKLot - A robust dataset for parking lot classification.

- Gildenblat, J. et al. PyTorch library for CAM methods. GitHub repository: [https://github.com/jacobgil/pytorch-grad-cam](https://github.com/jacobgil/pytorch-grad-cam).
