# Tomato Disease Detection

## Overview
A deep learning model that detects tomato leaf diseases using CNN and MobileNetV2 Transfer Learning achieving 99.44% accuracy.

## Classes
- 🔴 Early Blight
- 🟠 Late Blight  
- 🟢 Healthy

## Dataset
- PlantVillage Dataset (Kaggle)
- 1000 images per class (3000 total)
- 80/20 train/test split

## Model
- Base: MobileNetV2 (pretrained on ImageNet)
- Transfer Learning + Fine-tuning (last 30 layers)
- Data Augmentation applied

## Results
- Test Accuracy: **99.44%**
- Early Blight F1: 0.99
- Late Blight F1: 0.99
- Healthy F1: 1.00

## Issues Encountered & Fixes
- **Domain Gap**: Model trained on lab images struggled with internet images → Fixed by adding rule-based condition (if no Early/Late Blight detected → Healthy)
- **Class Imbalance**: Initially used 1000 images per class to keep dataset balanced
- **White Background Images**: Model trained on natural backgrounds → Added threshold condition per sir's suggestion

## Results Screenshots

![Early Blight Detection](early_result.png)
![Late Blight Detection](late_result.png)
![Healthy Detection](healthy_result.png)
![Confusion Matrix](confusion_matrix.png)
