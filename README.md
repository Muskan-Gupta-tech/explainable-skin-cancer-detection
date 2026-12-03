# 🩺 Trustworthy Dermatology AI

### Explainable Deep Learning for Skin Cancer Detection on the MILK10K Dataset

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-27338e?style=for-the-badge&logo=opencv&logoColor=white)

## 📌 Project Overview

This research project explores deep learning-based skin cancer detection using EfficientNet-B0 transfer learning on the MILK10K dataset.

The system performs binary classification of skin lesion images into Cancer and Non-Cancer categories. The research focuses on trustworthy dermatology AI, lesion-level evaluation, model reliability and explainability.

The objective is to investigate the potential of artificial intelligence in supporting early skin cancer detection through medical image analysis.

## 🎯 Key Features

- EfficientNet-B0 transfer learning
- Binary skin cancer classification
- Automated medical image preprocessing
- Exploratory Data Analysis (EDA)
- Class imbalance analysis
- Lesion-level evaluation
- Prediction confidence analysis
- ROC and Precision-Recall curve evaluation
- Confusion matrix visualization
- Training and validation performance analysis
- ISIC-ID-based metadata lookup
- Configurable prediction threshold

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning | TensorFlow, Keras |
| Model Architecture | EfficientNet-B0 |
| Image Processing | OpenCV, Pillow |
| Data Processing | NumPy, Pandas |
| Machine Learning | Scikit-learn |
| Data Visualization | Matplotlib, Seaborn |
| Development Environment | Jupyter Notebook |
| Dataset | MILK10K |

## 🧠 Model Architecture

```mermaid
flowchart TD
    A[MILK10K Dataset] --> B[Image Preprocessing]
    B --> C[Image Resizing 224 x 224]
    C --> D[EfficientNet-B0]
    D --> E[Feature Extraction]
    E --> F[Binary Classification]
    F --> G[Non-Cancer]
    F --> H[Cancer]
    F --> I[Model Evaluation]
    I --> J[Confusion Matrix]
    I --> K[ROC Curve]
    I --> L[Precision-Recall Curve]
```

## ⚙️ Model Configuration

| Parameter | Configuration |
|---|---|
| Base Model | EfficientNet-B0 |
| Input Image Size | 224 × 224 |
| Learning Approach | Transfer Learning |
| Classification Type | Binary Classification |
| Prediction Threshold | 0.5 |
| Class 0 | Non-Cancer |
| Class 1 | Cancer |
| Framework | TensorFlow / Keras |

Metadata is used exclusively for exact ISIC-ID-based lookup and display. It is not used as an input to the classification model.

## 📊 Dataset

The project uses the MILK10K dataset for skin lesion image classification and medical image analysis.

**Official Dataset:** [MILK10K - ISIC Archive](https://api.isic-archive.com/doi/milk10k/)

The original medical imaging dataset and metadata are not included in this repository. Users must obtain the dataset from its official source and comply with the applicable dataset license.

## 📈 Model Evaluation

The model evaluation workflow includes:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix
- Precision-Recall Curve
- Training and Validation Curves
- Prediction Confidence Distribution

### Confusion Matrix

![Confusion Matrix](outputs/confusion_matrix.png)

### ROC Curve

![ROC Curve](outputs/roc_curve.png)

### Precision-Recall Curve

![Precision Recall Curve](outputs/pr_curve.png)

### Training and Validation Performance

![Training Curves](outputs/training_curves.png)

### Prediction Confidence Distribution

![Confidence Distribution](outputs/confidence_distribution.png)

### Dataset Class Distribution

![Class Distribution](outputs/class_distribution.png)

## 📂 Project Structure

```text
skin-cancer-detection-MILK10K/
│
├── skin_cancer_milk10k_public.ipynb
├── milk10k_config.json
├── requirements.txt
├── README.md
├── .gitignore
│
└── outputs/
    ├── confusion_matrix.png
    ├── roc_curve.png
    ├── pr_curve.png
    ├── training_curves.png
    ├── confidence_distribution.png
    ├── class_distribution.png
    └── split_class_distribution.png
```

## 🚀 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Muskan-Gupta-tech/skin-cancer-detection-MILK10K.git
```

### 2. Navigate to the project directory

```bash
cd skin-cancer-detection-MILK10K
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the project

- Download the MILK10K dataset.
- Configure the dataset and metadata paths.
- Open the Jupyter notebook.
- Execute the preprocessing and training cells.
- Evaluate model performance.
- Analyze predictions and visualizations.

## 🔬 Research Focus

- Artificial Intelligence in Healthcare
- Medical Image Classification
- Transfer Learning
- Trustworthy Artificial Intelligence
- Explainable AI
- Lesion-Level Evaluation
- Model Reliability
- Responsible AI in Dermatology

## 🔮 Future Enhancements

- Grad-CAM-based visual explanations
- Advanced attention mechanisms
- Multimodal feature fusion
- External dataset validation
- Skin tone-based fairness evaluation
- Model optimization for real-time inference
- Interactive web application for image classification
- Clinical validation and assessment

## 👩‍💻 Author

**Muskan Gupta**

Master of Computer Applications (MCA)  
Vellore Institute of Technology, Chennai

[![GitHub](https://img.shields.io/badge/GitHub-Muskan--Gupta--tech-181717?style=for-the-badge&logo=github)](https://github.com/Muskan-Gupta-tech)

## ⚠️ Medical Disclaimer

This project is developed strictly for academic and research purposes. It is not a clinically validated medical diagnostic system and should not be used as a substitute for professional medical advice, diagnosis or treatment.

## ⭐ Support

If you find this project useful, consider giving the repository a star.

---

Developed with Python, Deep Learning and a research-driven approach to Trustworthy AI.
