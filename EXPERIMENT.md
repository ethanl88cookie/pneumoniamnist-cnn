# Class-Weighted CNN Experiment

## Purpose

The PneumoniaMNIST training set contains 1,214 normal images and 3,494 pneumonia images. Because pneumonia is overrepresented, this experiment used class-weighted cross-entropy loss to give the less common normal class greater influence during training.

## Configuration

- Model: Convolutional neural network
- Training epochs: 15
- Batch size: 128
- Optimizer: Adam
- Learning rate: 0.001
- Normal class weight: 1.939
- Pneumonia class weight: 0.674
- Model selection: Lowest validation loss

## Results

- Best validation loss: 0.0932
- Validation accuracy at the selected epoch: 95.80%
- Test accuracy: 89.42%
- Test ROC AUC: 0.9452
- Normal recall: 75.64%
- Pneumonia recall: 97.69%

## Interpretation

The model detected most pneumonia cases, correctly classifying 381 of 390 pneumonia images. However, it incorrectly classified 57 normal images as pneumonia. The class weighting helped account for the training imbalance, but the model still showed stronger performance on the pneumonia class.
