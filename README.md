# MoodSense

Predict the mood of a text using a custom neural network

MoodSense is a small but effective machine learning project that predicts the mood of short text inputs, such as daily notes, messages, or diary entries. The project uses a custom neural network trained on TF-IDF features, allowing for quick and accurate classification into moods like happy, sad, neutral, anxiety, fear, anger, excited, and relaxed.

Custom Neural Network: Lightweight, beginner-friendly, with dropout layers to reduce overfitting.

CSV Dataset Support: Easily use your own text dataset in CSV format.

TF-IDF (Term Frequency – Inverse Document Frequency)

Converts text into numerical vectors for machine learning.

Gives higher weight to important words that appear less frequently across all texts.

Custom Neural Network (Feedforward Dense Network)

Input layer = TF-IDF vector size

Hidden layers with ReLU activation + Dropout for overfitting prevention

Output layer = Softmax activation for multi-class mood prediction
