# Experimental Results and Explainable AI Visualizations

This directory contains the experimental outputs, model evaluation results, and Explainable Artificial Intelligence (XAI) visualizations generated during the comparative analysis of three deep learning architectures on the NEU Surface Defect Dataset.

## Model Results

The results are organized into three model-specific directories:

### 1. MobileNetV3-Large
Contains classification predictions, XAI visualizations, and quantitative evaluation results.

[View MobileNetV3-Large Results](MobileNetV3_Large/)

### 2. ConvNeXt-Tiny
Contains classification predictions, XAI visualizations, and quantitative evaluation results.

[View ConvNeXt-Tiny Results](ConvNeXt_Tiny/)

### 3. Swin-Tiny Transformer
Contains classification predictions, XAI visualizations, and quantitative evaluation results.

[View Swin-Tiny Transformer Results](Swin_Transformer_Tiny/)

## Explainable AI Methods

The repository includes visual explanations generated using:

- Grad-CAM
- Grad-CAM++
- GradientSHAP
- Integrated Gradients
- LIME
- Attention Rollout (Swin-Tiny)

## Quantitative Evaluation Files

The model-specific directories include available CSV files containing:

- Test predictions
- Selected XAI samples
- XAI faithfulness metrics
- XAI method similarity
- XAI summary results

## Purpose

These results support the comparison of classification performance, computational efficiency, and explanation behavior across the evaluated deep learning architectures.
