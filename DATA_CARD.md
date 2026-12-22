# Smart Parking Occupancy Dataset Card

## 1. Dataset Summary

The PKLot dataset is used for parking space
occupancy classification.

The dataset contains two classes:
- Occupied: Parking space with a vehicle.
- Empty: Parking space without a vehicle.

## 2. Motivation and Task

The dataset is used to train and validate a
binary classification model that detects
whether a parking space is occupied or empty.

## 3. Dataset Source

Dataset: PKLot
Authors: Almeida et al. (2015)
Download source:
https://huggingface.co/datasets/teenygrad/pklot

## 4. Data Collection

The images were collected from three parking
locations: PUC, UFPR04, and UFPR05.

The dataset includes different weather conditions:
Sunny, Cloudy, and Rainy.

## 5. Dataset Composition and Statistics

Original PKLot dataset:

| Class | Number of Images |
|---|---:|
| Occupied | 337780 |
| Empty | 358071 |
| Total | 695851 |

Selected dataset:

| Split | Occupied | Empty | Total |
|---|---:|---:|---:|
| Training | 10000 | 10000 | 20000 |
| Validation | 2000 | 2000 | 4000 |
| Total | 12000 | 12000 | 24000 |

## 6. Labeling

PKLot provides pre-labeled parking space images.
The labels are Occupied and Empty.

A random sample of 10 training images was
visually inspected. All 10 labels matched
the visible parking space occupancy.

## 7. Preprocessing and Cleaning

- Pre-cropped parking space images were used.
- Images were randomly selected using seed 42.
- Duplicate file paths were removed before sampling.
- All 24000 selected images were checked.
- No corrupted images were found.
- Images were organized by split and class.
- No resizing or normalization was applied
  during dataset preparation.

## 8. Data Splits and Leakage Prevention

Training: PUC and UFPR05.
Validation: UFPR04.
Testing: Separate Kuwait University parking images.

The PKLot training and validation sets have
no overlapping parking locations.

The selected image paths are documented in
Dataset_Split.csv.

## 9. Gaps and Biases

- PKLot contains images from only three locations.
- Camera angles and lighting conditions may vary.
- Parking spaces in Kuwait may look different.
- The selected dataset is balanced by class,
  but not necessarily by weather or location.

## 10. Privacy and Ethics

PKLot contains images of parking spaces
and vehicles.

License plates must be blurred in published
campus images when visible.

Campus photography permissions must be confirmed.

## 11. Intended Use

The dataset is intended for academic research
and parking space occupancy classification.

It is not intended for vehicle identification
or surveillance of individuals.

## 12. Access and Versioning

Dataset files are stored in a shared
Google Drive folder.

Files:
- PKLot (1).tar.gz
- PKLot_Prepared.zip
- Dataset_Split.csv
- Example_Images.png

Random seed: 42.

The selected dataset contains 24000 images.

## Dataset License and Reference

The download source lists the PKLot dataset
under the Creative Commons Attribution
4.0 International (CC BY 4.0) license.

Reference:
Almeida et al. (2015).
PKLot - A robust dataset for parking lot
classification.
Expert Systems with Applications.

Download source:
https://huggingface.co/datasets/teenygrad/pklot

Modifications:
A balanced subset of 24000 images was selected
and organized into training and validation sets.


## 13. Kuwait University Dataset

Parking images were collected at Kuwait University to evaluate the model on a separate local dataset.

The initial milestone test set contained 321 confirmed parking-space images, including 255 Occupied and 66 Empty images.

The expanded final evaluation dataset contains:

- Original real cropped images: 751
- Confirmed real images: 744
- Images needing review: 7
- Augmented copies: 249
- Total image files: 1,000

### Final KU Test Set Distribution

| Class | Number of Images |
|---|---:|
| Occupied | 560 |
| Empty | 184 |
| Total | 744 |

Only confirmed real images were included in the main KU evaluation.

The seven images needing review were excluded, and the augmented copies were evaluated separately.

The KU dataset was not used for model training, fine-tuning, hyperparameter selection, or Active Learning.

## 14. Frozen Test Set and Versioning

The Kuwait University test dataset is separate from the PKLot training and validation sets.

### Milestone Test Set

- Total images: 321
- Occupied: 255
- Empty: 66

### Final Expanded Test Set

- Total images: 744
- Occupied: 560
- Empty: 184

The final evaluation manifest is documented in the following repository files:

- `test_set_files.txt`: List of the 744 confirmed test images.
- `test_set_sha256.txt`: SHA-256 hash of the final test manifest.

**SHA-256:**

`dbeb87ebefa34b741fc127bd43c372ec0764fc5a947ef82463c405269a96274d`

The Frozen ResNet18 and Fine-Tuned ResNet18 models were evaluated using the same 744-image test set.

The final expanded manifest is a separate version from the original milestone test manifest. The original milestone version should be retained for reproducibility.


