# Caltech256 Image Classification using PyTorch

## 1. Project Overview

This project focuses on image classification using the **Caltech256 dataset** and **PyTorch**.

Two approaches are implemented and compared:

1. A **CNN model built from scratch**
2. A **pre-trained ResNet50 model** using transfer learning

The project also explores fine-tuning selected layers of the pre-trained ResNet50 model.

---

## 2. Objective

The main objectives of this project are:

- To perform image classification using Deep Learning.
- To understand image preprocessing and data augmentation.
- To implement a CNN model from scratch using PyTorch.
- To use a pre-trained ResNet50 model for transfer learning.
- To fine-tune selected layers of the pre-trained model.
- To evaluate model performance using standard classification metrics.

---

## 3. Dataset

The project uses the **Caltech256** image dataset.

The dataset is downloaded automatically using `torchvision`.

The dataset is divided into:

- **70% Training**
- **15% Validation**
- **15% Testing**

A batch size of **64** is used for the DataLoaders.

---

## 4. Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook / Google Colab
- CUDA / GPU (when available)

---

## 5. Data Preprocessing

All input images are resized to:

**224 × 224 pixels**

The images are converted to RGB format.

### Training Augmentation

The following transformations are applied to the training images:

- Random Horizontal Flip
- Random Rotation of 15 degrees
- Color Jitter
- Conversion to Tensor
- ImageNet normalization

### Validation and Testing

For validation and testing, augmentation is not applied.

The images are:

- Resized to 224 × 224
- Converted to RGB
- Converted to Tensor
- Normalized using ImageNet mean and standard deviation

---

## 6. Methodology

The overall workflow of the project is:

```text
Caltech256 Dataset
        ↓
Image Preprocessing
        ↓
Data Augmentation
        ↓
70% Train / 15% Validation / 15% Test
        ↓
DataLoader
        ↓
CNN / ResNet50
        ↓
Model Training
        ↓
Validation
        ↓
Testing
        ↓
Performance Evaluation
```

---

## 7. Models Implemented

### 7.1 CNN from Scratch

A custom CNN architecture is implemented using:

- Convolutional layers
- ReLU activation
- Batch Normalization
- Max Pooling
- Fully Connected layers
- Dropout

### 7.2 ResNet50 Transfer Learning

A pre-trained ResNet50 model with ImageNet weights is used.

Initially, the pre-trained parameters are frozen and the final classification layer is replaced according to the Caltech256 classification task.

The project also experiments with unfreezing the last blocks of the network for further fine-tuning.

---
## 8. Model Training

The models are trained using:

- **Optimizer:** Adam
- **Loss Function:** Cross Entropy Loss
- **Learning Rate:** 0.001
- **Batch Size:** 64
- **GPU:** Used when CUDA is available

Training and validation losses are recorded and visualized to observe model learning behaviour.

---
## 9. Results

The models are evaluated using Accuracy, Precision, Recall, and F1-Score.

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| CNN from Scratch | 5.88% | 0.46% | 5.88% | 0.85% |
| Pre-trained ResNet50 | 37.43% | 19.17% | 37.43% | 24.17% |
| Fine-tuned ResNet50 | 12.11% | 2.54% | 12.11% | 4.06% |

The **pre-trained ResNet50** achieved the best performance among the three models, with an accuracy of **37.43%** and an F1-score of **24.17%**.

Training and validation loss plots are included in the `results/` folder.

### Training Results

Important graphs and visualizations will be added to the `results/` folder.

---

## 10. Key Learnings

- Image preprocessing
- Data augmentation
- Dataset splitting
- PyTorch DataLoader
- CNN architecture
- Model training and validation
- Transfer learning
- ResNet50
- GPU-based training
- Classification metrics
- Model performance comparison

---

## 11. How to Run

### Step 1: Clone the Repository

```bash
git clone <https://github.com/ahirwarshivam/caltech256-image-classification>
```

### Step 2: Open the Notebook

Open `image_Classification.ipynb` using Jupyter Notebook or Google Colab.

### Step 3: Install Required Libraries

```bash
pip install torch torchvision numpy matplotlib scikit-learn
```

### Step 4: Run the Notebook

Execute the notebook cells sequentially. The Caltech256 dataset will be downloaded automatically.

---

## 12. Project Structure

```text
caltech256-image-classification/
│
├── README.md
├── image_Classification.ipynb
│
└── results/
    ├── training_loss.png
    ├── accuracy.png
    └── confusion_matrix.png
```

---

## 13. Project Type

**Academic / Deep Learning Project**

This project was developed as part of a Deep Learning assignment and demonstrates practical implementation of image classification using PyTorch, CNNs, and transfer learning with ResNet50.


