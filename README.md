## README: Transfer Learning CNN Notebook

This repository contains the notebook `Transfer_learning_CNN.ipynb`, which demonstrates how to use transfer learning with Convolutional Neural Networks (CNNs) for image classification.

### Overview
- **Transfer Learning**: The notebook walks through using a pre-trained ResNet model as a feature extractor and then fine-tuning it for a small image dataset (flowers classification).
- **Dataset**: Small dataset (<5000 images), with five classes: daisy, tulip, dandelion, sunflower, and rose.
- **Model Architecture**: ResNet-50 from torchvision, with its head replaced for custom classification.
- **Two Training Phases**:
    1. **Head Training**: Freeze the backbone, train the new fully-connected head.
    2. **Fine-Tuning**: Unfreeze the backbone, train the entire network with a reduced learning rate.
- **Comparison**: The notebook compares transfer learning results with training a model from scratch.

### Main Features
- **Dependency Installation**: Installs required packages from `requirements.txt`.
- **Data Loading**: Uses helper functions to load images and compute normalization statistics.
- **Training Utilities**: Includes learning rate finder, optimizer setup, and training routines.
- **Performance Visualization**: Plots loss curves and displays test accuracy after each phase.

### Results
- **Transfer Learning**: Achieves ~95% accuracy with fine-tuning.
- **Training from Scratch**: Achieves lower accuracy (~87%) despite longer training.


### Key Concepts Illustrated
- Transfer learning with CNNs
- Model freezing and fine-tuning
- Practical comparison of pre-trained vs. scratch training
- Visualization of loss and accuracy

---
This README summarizes the workflow and purpose of the notebook, making it easier for users to understand and reproduce the transfer learning pipeline.
