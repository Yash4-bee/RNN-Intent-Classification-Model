# RNN-Intent-Classification-Model
RNN Based Intent Classification Model(NLP):
A simple Recurrent Neural Network (RNN) based Natural Language Processing project that classifies user text into different intents such as Order, Support, and Greeting.
This project demonstrates the complete end-to-end NLP pipeline, from raw text preprocessing to model training and real-time predictions using TensorFlow/Keras.

# Problem Statement

Customer queries often come as free-text messages.
We need to automatically identify the intent of each message to route it correctly.

Example:
Text and Intent

I want to buy a phone: Order

My delivery is late : Support

Hi there: Greeting

# Tech Stack

Python

Pandas

NumPy

TensorFlow, Keras

NLP Tokenization & Padding

SimpleRNN

# WorkFlow:
    1. Data Loading

      Read dataset using Pandas

      Text + intent labels

    2. Text Cleaning

      Lowercase conversion

      Remove punctuation

      Remove special characters

      Remove extra spaces

    3. Label Encodin
      order → 0
      support → 1
      greeting → 2

    4. Tokenization

      Convert words → integer tokens

    5. Sequence Padding

      Fixed sentence length for neural network

    6. Model Architecture
      Embedding Layer
           ↓
      SimpleRNN Layer
           ↓
      Dense (Softmax)

    7. Training

      Loss: sparse_categorical_crossentropy

      Optimizer: Adam

      Metric: Accuracy

# Results

Training Accuracy: ~100%

Successfully predicts intents for unseen sentences

Example predictions:

Input and	Predicted

I want to order shoes:	Order

Need refund for my order: 	Support

Hello support team: 	Greeting

# Key Learnings

Text preprocessing techniques

Tokenization & padding

Embedding layer

RNN for sequence modeling

Multi-class classification

Real-time prediction pipeline

# Notebook Link
https://colab.research.google.com/drive/1v1desr1mU2UZ24f0Emaz8PrfFlvAPwfC?usp=sharing
