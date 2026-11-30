# PneumoniaMNIST CNN Classification

This project uses a convolutional neural network (CNN) to classify chest X-ray images from the PneumoniaMNIST dataset as normal or pneumonia. The model was developed and evaluated in Google Colab using PyTorch.

## Dataset

PneumoniaMNIST is part of the MedMNIST collection. It contains 5,856 grayscale chest X-ray images resized to 28 × 28 pixels.

The official dataset splits contain:

- 4,708 training images
- 524 validation images
- 624 test images
- Two classes: normal and pneumonia

More information is available at [MedMNIST](https://medmnist.com/).

## Model

The CNN contains:

- Two convolutional layers
- ReLU activation functions
- Two max-pooling layers
- One fully connected hidden layer
- A dropout layer
- A two-class output layer

Class-weighted cross-entropy loss was used because the training set contains more pneumonia images than normal images. The model was trained for 15 epochs using the Adam optimizer.

## Results

The selected model produced the following test-set results:

- Test accuracy: 89.42%
- ROC AUC: 0.9452
- Normal recall: 75.64%
- Pneumonia recall: 97.69%
- Correct normal predictions: 177 of 234
- Correct pneumonia predictions: 381 of 390

## Repository Contents

- `PneumoniaMNIST_CNN_Ethan_Lin.ipynb`: Google Colab notebook containing dataset exploration, model training, validation, testing, and visualizations
- `README.md`: Project description and results

## Running the Notebook

1. Open the notebook in Google Colab.
2. Select `Runtime > Change runtime type`.
3. Select a T4 GPU.
4. Run the cells in order.

The notebook installs the `medmnist` package and automatically downloads the PneumoniaMNIST dataset.

## Disclaimer

This project was completed as an educational deep-learning exercise. The model is not intended for clinical use.

## Author

Ethan Lin



