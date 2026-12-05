# 🥔 Potato Disease Classification Using Deep Learning

A deep learning project that classifies potato leaf diseases from images. The model is a Convolutional Neural Network (CNN) built with TensorFlow and Keras.

## 📌 Table of Contents
- [Problem Statement](#-problem-statement)
- [Dataset](#-dataset)
- [Model Architecture](#-model-architecture)
- [Key Steps](#-key-steps)
- [Features](#-features)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Model Evaluation](#-model-evaluation)
- [Contributing](#-contributing)
- [License](#-license)

## 🎯 Problem Statement

Potato farming is one of the most important agricultural practices, but crop yields are often reduced by disease. This project helps farmers identify potato leaf diseases using deep learning, enabling early detection and preventive action.

## 📂 Dataset

The dataset consists of potato leaf images sourced from the [PlantVillage dataset on Kaggle](https://www.kaggle.com/datasets/arjuntejaswi/plant-village).

**Classes:**

| Class | Description |
|-------|-------------|
| Healthy | Images of healthy potato leaves |
| Early Blight | Leaves affected by Early Blight |
| Late Blight | Leaves affected by Late Blight |

## 🧠 Model Architecture

The classifier is a Convolutional Neural Network (CNN), well suited to image classification. The architecture is tuned to give accurate predictions on the potato disease dataset.

## 🔑 Key Steps

1. **Data Preprocessing** – Images are resized, normalized, and augmented to improve model performance.
2. **Model Training** – A multi-layer CNN is trained with TensorFlow/Keras to extract features from the images.
3. **Model Evaluation** – Performance is measured on test data using accuracy, precision, recall, and F1-score.

## ✨ Features

- CNN-based image classification of potato leaf diseases
- Data augmentation (rotation, zoom, flip) for better generalization
- Model saved in `.h5` format for easy deployment and inference
- Optional FastAPI backend for serving predictions through a web interface

## 🗂️ Project Structure

```
Potato-Disease-Classification/
├── data/             # Dataset files
├── models/           # Saved model files
├── notebooks/        # Jupyter notebooks for EDA and model evaluation
├── src/              # Source code for training and preprocessing
├── deploy/           # Deployment files (FastAPI)
├── app.py            # Runs inference and serves predictions
├── requirements.txt  # Python dependencies
└── README.md         # Project documentation
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/Potato-Disease-Classification.git
cd Potato-Disease-Classification
```

### 2. Install dependencies

Make sure Python 3.x is installed, then create a virtual environment and install the requirements:

```bash
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Run the model

```bash
python app.py
```

This starts the server, where you can upload leaf images to classify.

### 4. Deploy (optional)

To deploy the model with FastAPI, follow the steps in the `deploy/` folder.

## 📊 Model Evaluation

The model was evaluated using accuracy, precision, recall, and F1-score. It achieves **over 90% accuracy** on the test set, making it suitable for real-world use.

## 🤝 Contributing

Contributions are welcome! Fork the repository and submit a pull request with your improvements.

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
