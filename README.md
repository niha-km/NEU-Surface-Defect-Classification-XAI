# Comparative Analysis of Deep Learning Models for Surface Defect Classification on the NEU Dataset with Explainable AI

##  Project Overview

Early and accurate detection of surface defects is essential for maintaining product quality, reducing material waste, and improving industrial manufacturing efficiency.

This project presents a comparative analysis of three deep learning architectures for automated steel surface defect classification using the NEU Surface Defect Dataset.

The study evaluates MobileNetV3-Large, ConvNeXt-Tiny, and Swin-Tiny Transformer based on their classification performance, computational complexity, and inference time.

Additionally, Explainable Artificial Intelligence (XAI) techniques are implemented to understand and interpret model predictions, making the classification process more transparent and interpretable.

##  Project Objectives

- Develop an automated steel surface defect classification system.
- Train and evaluate three different deep learning architectures.
- Compare model performance across six defect categories.
- Evaluate classification performance using multiple evaluation metrics.
- Analyze computational complexity and inference time.
- Implement Explainable AI techniques to interpret model predictions.
- Compare attribution behavior and faithfulness across different explanation methods.

##  Dataset

**NEU Surface Defect Dataset**

The dataset contains six categories of steel surface defects:

| Class | Defect Category |
|---|---|
| 1 | Crazing |
| 2 | Inclusion |
| 3 | Patches |
| 4 | Pitted Surface |
| 5 | Rolled-in Scale |
| 6 | Scratches |

##  Deep Learning Models

Three deep learning architectures are evaluated:

### 1. MobileNetV3-Large
A lightweight and computationally efficient convolutional neural network designed to provide strong performance with fewer parameters and lower computational requirements.

### 2. ConvNeXt-Tiny
A modern convolutional neural network architecture that incorporates design improvements for effective visual representation learning.

### 3. Swin-Tiny Transformer
A hierarchical vision transformer that uses shifted-window self-attention mechanisms to capture visual features at different scales.

##  Model Performance Comparison

The three architectures are evaluated on the test dataset.

| Model | Test Accuracy |
|---|---:|
| MobileNetV3-Large | 99.17% |
| ConvNeXt-Tiny | 99.17% |
| Swin-Tiny | **99.72%** |

**Key Result:**

Swin-Tiny achieved the highest test accuracy of 99.72%, correctly classifying 359 out of 360 test images.

MobileNetV3-Large demonstrated computational efficiency with fewer parameters and lower computational requirements among the evaluated architectures.

##  Evaluation Metrics

The models are compared using the following performance metrics:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Loss
- Computational Complexity
- Inference Time

##  Explainable Artificial Intelligence (XAI)

To improve model interpretability, multiple Explainable AI techniques are employed to analyze how the deep learning models make classification decisions.

### Gradient-Based Explanation Methods

- **Grad-CAM:** Highlights important image regions contributing to model predictions.
- **Grad-CAM++:** Provides improved class-discriminative visual explanations.
- **GradientSHAP:** Estimates feature contributions using gradient-based attribution.
- **Integrated Gradients:** Attributes predictions to input features using integrated gradients.

### Model-Agnostic Explanation Method

- **LIME:** Explains individual predictions by approximating model behavior locally.

### Transformer-Specific Explanation Method

- **Attention Rollout:** Visualizes attention flow through the Swin-Tiny Transformer to understand important image regions.

The XAI analysis investigates attribution behavior and faithfulness across different models and explanation methods.

##  Technologies Used

- Python
- Google Colab
- Deep Learning
- Computer Vision
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Explainable Artificial Intelligence

Refer to the individual notebooks for the exact deep learning framework and package dependencies.

##  Repository Structure

```text
NEU-Surface-Defect-Classification-XAI/
│
├── ConvNeXt_Tiny/
│
├── MobileNetV3_Large/
│
├── Swin_Transformer_Tiny/
│
├── convnext_tiny_surface_defect.ipynb
├── mobilenetv3_surface_defect.ipynb
├── swin_tiny_surface_defect.ipynb
│
├── model_comparison.xlsx
│
├── README.md
└── .gitignore
```

The model folders contain the corresponding project artifacts and supporting outputs.

##  Key Findings

- Swin-Tiny achieved the highest classification accuracy of 99.72%.
- ConvNeXt-Tiny and MobileNetV3-Large achieved 99.17% accuracy.
- Swin-Tiny correctly classified 359 of the 360 test images.
- MobileNetV3-Large demonstrated lower parameter count and computational requirements.
- Multiple XAI techniques provided insights into model predictions and feature attribution.
- The study highlights the importance of balancing predictive performance, computational efficiency, and interpretability.

##  Applications
This research can contribute to:

Automated industrial quality inspection.

Steel surface defect identification.

Manufacturing quality control.

Intelligent visual inspection systems.

Explainable deep learning applications.

## Project Resources

Dataset: NEU Surface Defect Dataset.

Development Environment: Google Colab.

Implementation: Refer to the individual Jupyter notebooks.

Experimental Results: Refer to the model folders and model_comparison.xlsx.

## Author

Niha K M

GitHub: @niha-km

## Conclusion

This project presents a comparative study of three deep learning architectures for steel surface defect classification, incorporating Explainable AI to improve prediction interpretability.

The experimental findings demonstrate the effectiveness of deep learning for automated defect classification while highlighting the importance of computational efficiency and model explainability in industrial applications.
