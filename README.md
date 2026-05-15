# Deep Learning for Human Action Recognition

## Overview

This project explores deep learning approaches for human action recognition using video classification techniques. Multiple neural network architectures were implemented and evaluated, including Convolutional Neural Networks (CNNs), Long Short-Term Memory networks (LSTMs), Transformer-based models, and 3D Convolutional Neural Networks (3D CNNs).

The project focuses on understanding how spatial and temporal feature learning impact video classification performance using the UCF-101 benchmark dataset. Experiments were conducted using multiple temporal frame sampling ratios to evaluate how sequential motion information affects model accuracy and generalization.

The primary objective of this research was to compare the effectiveness of different deep learning architectures for recognizing human actions from video sequences while emphasizing the importance of temporal modeling in modern computer vision systems.

---

# Features

- Human action recognition using deep learning
- Video preprocessing and frame extraction pipeline
- CNN, LSTM, Transformer, and 3D CNN implementations
- Temporal frame ratio analysis
- Model training and evaluation system
- Confusion matrix and classification metrics
- Real-time prediction and visualization demo
- PyTorch-based implementation
- GPU accelerated training and inference

---

# Dataset

This project uses the **UCF-101** dataset, a benchmark action recognition dataset containing:

- 13,000+ video clips
- 101 human action categories
- Real-world YouTube video footage

Example action classes include:
- Basketball
- Diving
- SoccerJuggling
- Typing
- PlayingGuitar
- Surfing
- TennisSwing

Dataset Source:
- https://www.crcv.ucf.edu/data/UCF101.php

---

# Models Implemented

## CNN
A baseline Convolutional Neural Network used for spatial feature extraction from individual frames.

## LSTM
A recurrent neural network architecture designed to capture temporal relationships across sequential video frames.

## Transformer
A self-attention-based sequence learning architecture used for temporal dependency modeling.

## 3D CNN
A spatiotemporal deep learning architecture that performs 3D convolutions across height, width, and time simultaneously.

---

# Technologies Used

- Python
- PyTorch
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn
- Seaborn

---

# Experimental Setup

- Dataset Split: 80% Training / 20% Testing
- Frame Resolution: 112 × 112
- Temporal Sampling Ratios:
  - 25%
  - 50%
  - 75%
- Optimizer: Adam
- Loss Function: Cross Entropy Loss
- GPU: NVIDIA RTX 4090

---

# Results

Experimental results demonstrated that the 3D CNN architecture achieved the strongest overall performance due to its ability to jointly learn spatial and temporal features directly from video sequences.

The project also demonstrated that increasing temporal frame information generally improved action recognition performance.

---

# Future Improvements

Potential future work includes:

- Transfer learning with pretrained video models
- Real-time webcam inference
- Higher resolution frame inputs
- Advanced Transformer architectures
- Multi-GPU distributed training
- Additional benchmark datasets

---

# Author

Jarrod Romero

---

# License

This project is intended for educational and research purposes.
