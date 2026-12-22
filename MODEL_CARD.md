
# Model Card — Smart Parking Occupancy Detection

## 1. Model Details

- Project: Smart Parking Occupancy Detection
- Course: CpE 433 - Computer Vision
- Institution: Kuwait University
- Semester: Fall 2026
- Developers: Farah, Dalal, and Batoul
- Architecture: ResNet18
- Framework: PyTorch
- Task: Binary image classification
- Classes: Empty and Occupied
- Final model: Fine-Tuned ResNet18

## 2. Intended Use

The model is designed to classify individual parking-space images as Empty or Occupied.

It is intended for academic research and smart parking occupancy detection.

It is not intended for vehicle identification, personal surveillance, or safety-critical decisions.

## 3. Model Architecture

The model uses an ImageNet-pretrained ResNet18 architecture with a final classification layer containing two outputs.

Two training strategies were implemented:

- Frozen ResNet18: Only the final classification layer is trained.
- Fine-Tuned ResNet18: All model layers are unfrozen and trained.

The final model contains 11,177,538 trainable parameters.

## 4. Training Data

The PKLot dataset was used for training and validation.

- Training images: 20,000
- Validation images: 4,000
- Classes: Empty and Occupied
- Random seed: 42

Kuwait University images were used only for independent testing.

## 5. Input and Output

### Input

- RGB parking-space image
- Image size: 224 x 224 pixels
- ImageNet normalization

Mean: [0.485, 0.456, 0.406]

Standard deviation: [0.229, 0.224, 0.225]

### Output

The model produces two classification scores.

Class mapping:

- 0: Empty
- 1: Occupied

The predicted class is selected using the highest output score.

## 6. Training Configuration

| Parameter | Fine-Tuned ResNet18 |
|---|---|
| Initialization | Trained frozen ResNet18 |
| Learning rate | 0.0001 |
| Batch size | 64 |
| Maximum epochs | 15 |
| Completed epochs | 15 |
| Best epoch | 10 |
| Optimizer | Adam |
| Loss function | Cross-Entropy |
| Early stopping | Yes |
| Patience | 5 epochs |
| Monitoring metric | Validation Macro-F1 |
| Random seed | 42 |
| Training device | CUDA GPU |

The best checkpoint was restored based on validation Macro-F1.

## 7. Evaluation Results

### PKLot Validation

| Model | Accuracy | Macro-F1 |
|---|---:|---:|
| Constant-Empty Baseline | 50.00% | 33.33% |
| Frozen ResNet18 | 99.55% | 99.55% |
| Fine-Tuned ResNet18 | 99.75% | 99.75% |

### Kuwait University Test Set

Both ResNet18 models were evaluated on the same expanded final test set of 744 confirmed real images.

| Metric | Frozen ResNet18 | Fine-Tuned ResNet18 |
|---|---:|---:|
| Accuracy | 94.09% | 96.91% |
| Macro-Precision | 95.81% | 94.97% |
| Macro-Recall | 88.41% | 97.03% |
| Macro-F1 | 91.40% | 95.94% |
| Incorrect predictions | 44 | 23 |

The fine-tuned model achieved better overall classification performance on the KU test set.

## 8. Active Learning

Active Learning was investigated as a separate beyond-lecture experiment using a frozen ImageNet-pretrained ResNet18 feature extractor.

Least-confidence sampling was compared with random selection across three random seeds and four labeling budgets.

Active Learning achieved its highest mean Macro-F1 of 99.30% using 1,500 labeled images.

However, it did not consistently outperform random selection.

## 9. Interpretability and Failure Analysis

Grad-CAM was used to visualize the image regions influencing the model's predictions.

The results suggest that nearby vehicles and surrounding image regions may influence some occupancy predictions.

Fine-tuning reduced the total number of incorrect KU predictions from 44 to 23. However, the number of Occupied spaces classified as Empty increased from 2 to 18.

## 10. Limitations and Biases

- Performance may decrease under unfamiliar lighting or camera conditions.
- Nearby vehicles, shadows, and partial visibility may affect predictions.
- The KU test set contains more Occupied than Empty images.
- Evaluation is limited to the available parking locations and images.
- The model requires further testing before real-world deployment.

## 11. Privacy and Ethical Considerations

The model is intended only for parking-space occupancy classification.

Visible license plates should be blurred before publishing campus images, and applicable photography permissions should be respected.

The model should not be used to identify or track individuals.

## 12. Reproducibility

Main notebook:

- Smart_Parking_KU_Evaluation.ipynb

Model checkpoints generated during training:

- resnet18_frozen_baseline.pth
- resnet18_fine_tuned_best.pth

Dataset documentation:

- DATA_CARD.md
- Dataset_Split.csv

Final KU evaluation manifest SHA-256:

dbeb87ebefa34b741fc127bd43c372ec0764fc5a947ef82463c405269a96274d

## 13. Reference

Almeida et al. (2015). PKLot - A robust dataset for parking lot classification.
