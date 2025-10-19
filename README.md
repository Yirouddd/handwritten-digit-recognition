# Handwritten Digit Recognition System

A deep learning-based handwritten digit recognition system implemented with TensorFlow and Keras, trained on the MNIST dataset.

## Prerequisites

- Python 3.7 or higher
- TensorFlow 2.x
- OpenCV
- NumPy
- Matplotlib

## Installation

### Method 1: Using requirements.txt

#### Clone or download this project
    cd handwritten-digit-recognition

#### Install dependencies
    pip install -r requirements.txt

### Method 2: Manual installation

    pip install tensorflow opencv-python numpy matplotlib

## Usage Guide

### Step 1: Train the Model
    cd src
    python 01_train_mnist_model.py

#### What this does:

- Downloads the MNIST dataset (70,000 handwritten digit images)

- Preprocesses the data (normalizes pixel values to 0-1 range)

- Builds a neural network model

- Trains the model for 3 epochs

- Saves the trained model as handwritten.keras

#### Expected output:

    Epoch 1/3
    1875/1875 [==============================] - 3s 1ms/step - loss: 0.2602 - accuracy: 0.9245
    Epoch 2/3
    1875/1875 [==============================] - 2s 1ms/step - loss: 0.1066 - accuracy: 0.9672
    Epoch 3/3
    1875/1875 [==============================] - 2s 1ms/step - loss: 0.0731 - accuracy: 0.9773
    Model saved as handwritten.keras

### Step 2: Evaluate Model Performance
    cd src
    python 02_evaluate_on_testset.py

#### What this does:

- Loads the trained model from handwritten.keras

- Evaluates model performance on MNIST test dataset

- Prints loss and accuracy metrics

#### Expected output:

    text
    313/313 [==============================] - 0s 1ms/step - loss: 0.0921 - accuracy: 0.9724
    Loss: 0.0921
    Accuracy: 0.9724


### Step 3: Predict Custom Handwritten Digits
    cd src
    python 03_predict_handwritten_images.py

#### What this does:

- Loads the trained model

- Processes images from ../data/digits/ directory

- Makes predictions and displays results

#### Expected output:

    text
    This digit is probably a 5
    [Shows image visualization]
    This digit is probably a 3
    [Shows image visualization]


## Model Architecture
    Input: 28×28 pixels
        │
        ▼
    Flatten Layer (784 nodes)
        │
        ▼
    Dense Layer (128 neurons, ReLU activation)
        │
        ▼
    Dense Layer (128 neurons, ReLU activation)
        │
        ▼
    Output Layer (10 neurons, Softmax activation)
        │
        ▼
    Digits 0-9 probabilities
    
## Performance Expectations
- Training Accuracy: ~97-98% after 3 epochs

- Test Accuracy: ~97% on MNIST test set

- Training Time: ~10-15 seconds on CPU

- Prediction Time: ~1-2 ms per image

## Image Requirements for Prediction
For accurate predictions, your custom handwritten digit images should:

- Format: PNG format

- Size: 28×28 pixels

- Color: Grayscale

- Background: Black (#000000)

- Digit Color: White (#FFFFFF)

- Naming Convention: digit1.png, digit2.png, digit3.png, etc.

## Troubleshooting

### Common Issues:
1. "File not found" error

    - Ensure images are in data/digits/ directory

    - Check file naming convention

2. Low prediction accuracy on custom images

    - Verify image format (28×28, black background, white digits)

    - Ensure digits are centered

3. Import errors

    - Confirm all dependencies are installed: pip list

    - Check Python version: python --version

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.