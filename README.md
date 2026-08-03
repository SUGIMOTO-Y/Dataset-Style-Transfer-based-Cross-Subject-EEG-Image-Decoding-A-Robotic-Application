# EEG-Image Dataset

This repository provides the EEG and image data used in our study.

The dataset contains EEG recordings from three participants. The data are divided into 160 training stimuli and 40 test stimuli.

## Download

The dataset files are available from the GitHub Release page:

[Download EEG Dataset v1.0.0](../../releases/tag/v1.0.0)

## EEG Data

The EEG data are stored as NumPy arrays in `.npy` format.

Each EEG array has the following dimensions:

```text
(number of stimuli, number of EEG repetitions, number of EEG channels, number of time samples)
```

| File | Shape | Data type |
|---|---:|---|
| `sub-01_train.npy` | `(160, 36, 8, 100)` | `float64` |
| `sub-01_test.npy` | `(40, 36, 8, 100)` | `float64` |
| `sub-02_train.npy` | `(160, 40, 8, 100)` | `float64` |
| `sub-02_test.npy` | `(40, 40, 8, 100)` | `float64` |
| `sub-03_train.npy` | `(160, 40, 8, 100)` | `float64` |
| `sub-03_test.npy` | `(40, 40, 8, 100)` | `float64` |

Participant 1 contains 36 EEG repetitions per stimulus, whereas Participants 2 and 3 contain 40 repetitions per stimulus.

## Image and Label Data

| File | Shape | Data type | Description |
|---|---:|---|---|
| `TrainImg.npy` | `(160, 128, 128, 3)` | `float64` | Image data used for model training |
| `conceptlabel.npy` | `(200,)` | `int64` | Concept labels for the 200 stimuli |
| `Image_metadata.npy` | `(200,)` | Unicode string | Metadata for the 200 stimuli |
| `stimuli.zip` | — | Image files | Stimulus images used in the EEG experiment |

The first 160 entries in `conceptlabel.npy` and `Image_metadata.npy` correspond to the training set. The remaining 40 entries correspond to the test set.

The order of the first dimension of each EEG array corresponds to the order of the associated stimuli and label entries.

## Dataset Structure

```text
EEG-Image-Dataset/
├── sub-01_train.npy
├── sub-01_test.npy
├── sub-02_train.npy
├── sub-02_test.npy
├── sub-03_train.npy
├── sub-03_test.npy
├── TrainImg.npy
├── conceptlabel.npy
├── Image_metadata.npy
├── stimuli.zip
├── LICENSE.md
└── README.md
```

## Loading the Dataset

The files can be loaded using NumPy as follows:

```python
import numpy as np

# Load EEG data
eeg_train = np.load("sub-01_train.npy", allow_pickle=False)
eeg_test = np.load("sub-01_test.npy", allow_pickle=False)

# Load image, label, and metadata files
train_images = np.load("TrainImg.npy", allow_pickle=False)
concept_labels = np.load("conceptlabel.npy", allow_pickle=False)
image_metadata = np.load("Image_metadata.npy", allow_pickle=False)

# Divide the labels and metadata into training and test sets
train_labels = concept_labels[:160]
test_labels = concept_labels[160:]

train_metadata = image_metadata[:160]
test_metadata = image_metadata[160:]

print("Training EEG shape:", eeg_train.shape)
print("Test EEG shape:", eeg_test.shape)
print("Training image shape:", train_images.shape)
print("Concept label shape:", concept_labels.shape)
print("Image metadata shape:", image_metadata.shape)
```

The stimulus images can be extracted from `stimuli.zip`.

## License

The EEG recordings, labels, metadata, and other materials created by the authors are licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0).

See [LICENSE.md](LICENSE.md) for details.

Third-party materials, including stimulus images obtained from external sources, are not covered by this license and remain subject to their original licenses and copyrights.

