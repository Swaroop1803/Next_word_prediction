# Next Word Prediction using LSTM and RNN

## Project Overview

This project implements a Deep Learning-based Next Word Prediction system using Natural Language Processing (NLP) techniques. It uses Recurrent Neural Networks (RNN) and Long Short-Term Memory (LSTM) networks to learn word patterns and generate the next word based on a given input sequence.

The model is trained on a dataset containing 3,038 quotes from different authors. By learning contextual relationships and word sequences, the trained LSTM model can predict the next word and generate text based on a user-provided seed sentence.

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Natural Language Processing (NLP)

## Project Workflow

### 1. Data Loading and Preprocessing
- Loaded a dataset containing 3,038 quotes and their respective authors.
- Extracted the quote text for training.
- Converted all text to lowercase.
- Removed punctuation to standardize the text.
- Used the Keras Tokenizer to convert words into numerical sequences.
- Created a vocabulary of 10,000 words.

### 2. Sequence Generation
- Converted quotes into numerical sequences.
- Generated input-output pairs by using preceding words as input and the next word as the target.
- Generated 85,271 training sequences.
- Applied padding to ensure uniform input sequence lengths.

### 3. Model Architecture

Implemented two Deep Learning architectures for next-word prediction:

**Simple Recurrent Neural Network (RNN)**
- Embedding Layer: Converts word indices into dense vector representations.
- SimpleRNN Layer: Learns sequential dependencies in text.
- Dense Layer: Uses Softmax activation to predict the next word from the vocabulary.

**Long Short-Term Memory (LSTM)**
- Embedding Layer: Learns dense word representations.
- LSTM Layer: Captures sequential patterns and longer-term dependencies.
- Dense Layer: Uses Softmax activation to generate next-word probability predictions.

### 4. Model Configuration
- Vocabulary Size: 10,000
- Embedding Dimension: 50
- RNN/LSTM Units: 128
- Optimizer: Adam
- Loss Function: Categorical Crossentropy
- Output Activation: Softmax

### 5. Text Generation
- Developed a prediction function that takes a seed sentence as input.
- Converts the input text into numerical sequences.
- Applies padding before passing the sequence to the trained model.
- Predicts the most probable next word using the model's output.
- Repeatedly predicts and appends words to generate longer text sequences.

### 6. Model Serialization
Saved the trained model and supporting preprocessing components for reuse:
- `lstm_model.h5` – Saved LSTM model.
- `tokenizer.pkl` – Fitted text tokenizer.
- `max_len.pkl` – Maximum input sequence length.

## Sample Output

**Input:**
"what are you"

**Predicted Next Word:**
"worrying"

The project also supports generating multiple consecutive words from a given seed sentence.

## Key Learnings

- Understanding NLP preprocessing and text tokenization.
- Converting text data into numerical sequences.
- Learning how RNNs and LSTMs process sequential data.
- Implementing embedding layers for text representation.
- Building next-word prediction models using TensorFlow/Keras.
- Generating text using autoregressive word prediction.
- Saving and reusing trained Deep Learning models.

## Future Scope

- Train on larger and more diverse text datasets.
- Experiment with Bidirectional LSTMs and GRU architectures.
- Improve text generation using temperature-based sampling.
- Implement beam search for improved prediction diversity.
- Develop an interactive text-generation application using Streamlit.
- Explore Transformer-based language models for more context-aware predictions.

## Author

**Swaroop Totade**


