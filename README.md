# PyTorch-Based MNIST Digit Recognition

This project showcases a straightforward deep learning solution for recognizing handwritten digits from the MNIST dataset using PyTorch. MNIST serves as a standard benchmark for computer vision tasks.

## Project Summary

This initiative trains a convolutional neural network (CNN) to identify digits (0-9) from handwritten images in the MNIST collection. Leveraging PyTorch and the Adam optimizer, the workflow covers data preparation, model design, training, testing, model persistence, and image prediction.

Key components include:
- Fetching and normalizing MNIST data
- Constructing a CNN architecture
- Optimizing model weights via training
- Assessing test set performance
- Model serialization and deserialization
- Single-image classification

## Prerequisites
- Python 3.x
- PyTorch 1.x or later
- torchvision
- Pillow (PIL)

## Setup Instructions
1. Clone the project repository:
   ```
   git clone https://github.com/your-username/mnist-classification-pytorch.git
   ```
2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

## Running the Project
1. **Data Setup**: MNIST downloads automatically on first execution. Customize paths or transforms in the code as needed.
2. **Model Training**: Execute the training script, tweaking epochs, learning rate, or batch size directly in the configuration.
3. **Performance Check**: Test metrics display post-training, showing classification accuracy.
4. **Inference**: Load the saved model and classify new digit images via the prediction script, supplying an image path.
