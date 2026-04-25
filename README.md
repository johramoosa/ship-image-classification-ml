# Ship Image Classification (Deep Learning)

This project focuses on multi-class ship image classification using deep learning techniques. The goal is to evaluate different convolutional neural network (CNN) architectures and analyze trade-offs between model performance and computational efficiency under constrained environments.

---

## Overview

- Dataset: Public ship image dataset (multi-class classification)
- Task: Classify images into different ship categories
- Approach: Deep learning with CNN-based architectures
- Environment: Resource-constrained (Kaggle/limited compute)

---

## Methods

The project explores multiple deep learning models, including:

- ResNet18
- MobileNetV2
- ShuffleNetV2

Key techniques applied:
- Transfer learning
- Learning rate scheduling
- Regularization (weight decay)
- Early stopping
- Model comparison and benchmarking

---

## Evaluation

Models were evaluated using:

- Validation accuracy
- Cross-entropy loss
- Confusion matrix analysis

The project includes a comparative analysis of:
- Model accuracy
- Generalization performance
- Computational efficiency

---

## Key Insights

- Lightweight architectures (e.g., MobileNetV2) provide strong performance with lower computational cost.
- Deeper models (e.g., ResNet18) achieve higher accuracy but require more resources.
- Class imbalance impacts performance and can be improved with better data balancing strategies.
- Model selection depends on the trade-off between accuracy and deployment constraints.
- MobileNetV2 and ResNet18 provided the best balance between accuracy and computational efficiency under constrained resources.
- Model performance is influenced by dataset imbalance, as observed in confusion matrix analysis.
- Efficient architectures are more suitable for deployment in resource-constrained environments.
---

## Skills Demonstrated

- Deep learning (CNNs)
- Model evaluation and benchmarking
- Transfer learning and optimization
- Working with high-dimensional image data
- Performance vs efficiency trade-off analysis

---

## Project Structure

- `Ship_Image_Classification.ipynb` — Main notebook containing data preprocessing, model training, and evaluation

---

## Future Improvements

- Address class imbalance with augmentation or re-sampling
- Hyperparameter tuning for further optimization
- Experiment with more advanced architectures
- Deploy best-performing model for real-time inference

---

## Tech Stack

- Python
- PyTorch / TensorFlow (depending on implementation)
- NumPy, Pandas
- Matplotlib / Seaborn

---

## Notes

This project is based on a publicly available dataset and is intended to demonstrate applied machine learning and deep learning skills in a practical setting.
