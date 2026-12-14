# 🐱 Dogs vs Dogs? No! Dogs vs Cats CNN Classifier 🐶

A Deep Learning image classification project that uses a **Convolutional Neural Network (CNN)** built with TensorFlow and Keras to classify images as either a cat or a dog.

The model learns visual features from images through convolutional layers, batch normalization, and pooling, followed by fully connected layers for binary classification.

## 🚀 Project Overview

This project implements an end-to-end image classification pipeline, including:

- Dataset loading and preprocessing
- Image resizing and normalization
- CNN architecture development
- Batch Normalization for training stability
- Dropout for regularization
- Binary classification using Sigmoid activation
- Model training and validation
- Interactive image prediction using Gradio

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Programming language |
| TensorFlow | Deep Learning framework |
| Keras | CNN model development |
| NumPy | Numerical operations |
| Matplotlib | Visualization |
| OpenCV | Image processing |
| Gradio | Interactive web interface |
| Google Colab | Model training environment |

## 📂 Dataset

The project uses the Dogs vs Cats image classification dataset.

Dataset source: [Kaggle Dogs vs Cats Dataset](https://www.kaggle.com/datasets/salader/dogs-vs-cats)

### Dataset Distribution

| Dataset | Cats | Dogs | Total |
|---|---:|---:|---:|
| Training | 10,000 | 10,000 | 20,000 |
| Testing / Validation | 2,500 | 2,500 | 5,000 |
| **Total** | **12,500** | **12,500** | **25,000** |

### Dataset Structure

```text
dataset/
│
├── train/
│   ├── cats/
│   └── dogs/
│
└── test/
    ├── cats/
    └── dogs/
```

## 🧠 CNN Architecture

The model consists of three convolutional blocks followed by fully connected layers.

| Layer | Configuration |
|---|---|
| Conv2D | 32 filters, 3×3 kernel, ReLU |
| BatchNormalization | Normalizes activations |
| MaxPooling2D | 2×2 pooling |
| Conv2D | 64 filters, 3×3 kernel, ReLU |
| BatchNormalization | Normalizes activations |
| MaxPooling2D | 2×2 pooling |
| Conv2D | 128 filters, 3×3 kernel, ReLU |
| BatchNormalization | Normalizes activations |
| MaxPooling2D | 2×2 pooling |
| Flatten | Converts feature maps into a vector |
| Dense | 128 neurons, ReLU |
| Dropout | 10% |
| Dense | 64 neurons, ReLU |
| Dropout | 10% |
| Dense | 1 neuron, Sigmoid |

### Model Configuration

- Input Image Size: 256 × 256 × 3
- Output: Binary classification
- Activation Function: Sigmoid
- Loss Function: Binary Crossentropy
- Optimizer: Specify the optimizer used in your notebook's compile cell
- Batch Size: 32

## ⚙️ Data Preprocessing

Images are loaded using Keras `image_dataset_from_directory()`.

Preprocessing includes:

1. Resizing images to 256 × 256 pixels
2. Loading images in batches of 32
3. Inferring labels from directory names
4. Converting pixel values from `[0, 255]` to `[0, 1]`
5. Casting image tensors to `float32`

## 💻 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/dogs-vs-cats-cnn.git
cd dogs-vs-cats-cnn
```

### 2. Install Dependencies

```bash
pip install tensorflow numpy matplotlib opencv-python gradio
```

### 3. Download the Dataset

Download the dataset from Kaggle:

[Dogs vs Cats Dataset](https://www.kaggle.com/datasets/salader/dogs-vs-cats)

Extract it into the required folder structure.

### 4. Run the Notebook

Open the project notebook in Google Colab.

Configure the dataset paths and execute the notebook cells to:

- Load the dataset
- Preprocess images
- Build the CNN
- Compile the model
- Train and validate the model

## 🌐 Interactive Web Application

The project includes a Gradio-based interface that allows users to upload an image and get a prediction.

### Features

- Image upload
- Cat or Dog prediction
- Prediction confidence scores
- Interactive browser-based interface

### Example Prediction

```text
Input: Cat Image

Prediction:
Cat 🐱

Confidence:
96.4%
```

*Example output only; actual confidence depends on the trained model.*

## 📈 Results

Training and validation accuracy and loss can be visualized using Matplotlib.

Add your actual results here after training:

- Training Accuracy: To be updated
- Validation Accuracy: To be updated
- Training Loss: To be updated
- Validation Loss: To be updated

## 🔮 Future Improvements

- Data Augmentation
- Hyperparameter Optimization
- Transfer Learning using MobileNetV2 or EfficientNet
- Model Performance Comparison
- Improved Generalization
- Deploy the application using Hugging Face Spaces
- Add prediction history and confidence visualization

## 👨‍💻 Author

Satyam Pal

---

⭐ If you find this project useful, consider giving the repository a star!
