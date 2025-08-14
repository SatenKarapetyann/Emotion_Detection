# Emotion_Detection

Overview

This project implements a real-time emotion detection system using a Convolutional Neural Network (CNN). The system can detect 7 basic emotions (Angry, Disgust, Fear, Happy, Neutral, Sad, Surprise) from facial expressions in live video feed or static images.

Requirements

Python 3.7+
TensorFlow/Keras
OpenCV
NumPy
Pandas
Matplotlib
Seaborn

Model Architecture

The CNN model consists of:

4 Conv2D layers with ReLU activation
3 MaxPooling2D layers
2 Dropout layers for regularization
2 Dense layers (1024 and 7 units)

Training Details

Optimizer: Adam (learning_rate=0.0001)
Loss: Categorical Crossentropy
Metrics: Accuracy, Precision, Recall
Callbacks:
ReduceLROnPlateau
EarlyStopping
ModelCheckpoint

How to Use

1. Train the model

Run the model.py script to train the emotion detection model:

2. Real-time Emotion Detection

Run the camera.py script for live emotion detection using your webcam:

Performance

The model provides:

Real-time emotion classification
Face detection using Haar cascades
Multi-emotion recognition capabilities
Limitations

Performance depends on lighting conditions and face orientation
Requires frontal face visibility for best results
May have difficulty with extreme expressions or occlusions
Future Improvements

Implement more sophisticated face detection (e.g., MTCNN)
Add support for image batch processing
Implement data augmentation for better generalization
Deploy as a web application