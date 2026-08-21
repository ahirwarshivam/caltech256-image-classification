# Caltech256 Image Classification using PyTorch

## 1. Project Overview

This project implements an image classification pipeline using the Caltech256 dataset and PyTorch.

The project explores image preprocessing, data augmentation, dataset splitting, CNN-based classification, and transfer learning using a pre-trained ResNet50 model.

The performance of the trained models is evaluated using standard classification metrics.

---

## 2. Objective

The main objectives of this project are:

- To perform image classification using Deep Learning.
- To understand image preprocessing and data augmentation.
- To implement and train a CNN model from scratch.
- To apply transfer learning using a pre-trained ResNet50 model.
- To evaluate and compare model performance using standard classification metrics.

---

## 3. Dataset

The project uses the **Caltech256** image dataset.

The dataset is downloaded automatically using `torchvision` when the notebook is executed.

The dataset is divided into:

- **70% Training**
- **15% Validation**
- **15% Testing**

A batch size of **64** is used for training and evaluation.

---

## 4. Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook / Google Colab
- CUDA/GPU (when available)

---

## 5. Data Preprocessing

The images are resized to **224 × 224** and converted to RGB format.

For training, the following data augmentation techniques are applied:

- Random Horizontal Flip
- Random Rotation
- Color Jitter

The images are then converted into tensors and normalized using ImageNet mean and standard deviation.

For validation and testing, only resizing, RGB conversion, tensor conversion, and normalization are applied.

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
Train / Validation / Test Split
        ↓
DataLoader
        ↓
Deep Learning Model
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

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score

### Performance Comparison

| Model | Accuracy | Precision | Recall | F1-Score |
|-------|----------|-----------|--------|----------|
| CNN from Scratch | To be updated | To be updated | To be updated | To be updated |
| ResNet50 | To be updated | To be updated | To be updated | To be updated |
| ResNet50 Fine-Tuned | To be updated | To be updated | To be updated | To be updated |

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

Open `Caltech256_Image_Classification.ipynb` using Jupyter Notebook or Google Colab.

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
├── Caltech256_Image_Classification.ipynb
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


