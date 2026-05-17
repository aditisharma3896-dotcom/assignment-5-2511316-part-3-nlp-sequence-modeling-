# Part 3: NLP and Sequence Modeling Mini Project

## Objective
The objective of this project is to build a basic NLP pipeline and compare traditional text vectorization with sequence-based deep learning.

## Dataset
Dataset used: customer_support_text_classification.csv

Input text column: customer_message  
Target column: sentiment_label

Classes:
- positive
- neutral
- negative

## Tasks Performed
1. Dataset understanding
2. Text preprocessing
3. TF-IDF vectorization
4. Baseline model using Logistic Regression
5. LSTM sequence model
6. Attention and transformer reflection
7. Sample predictions

## Text Preprocessing
The text was converted to lowercase. Special characters and numbers were removed. Extra spaces were cleaned.

## Text Vectorization
TF-IDF was used to convert text into numerical vectors. Text must be converted into numbers because machine learning models cannot directly process raw words.

## Baseline Model
A Logistic Regression model was trained using TF-IDF features.

## Sequence Model
An LSTM model was created using:
- Tokenizer
- Padding
- Embedding layer
- LSTM layer
- Dense output layer

## CNN / NLP Concept Explanation

### Why do RNNs struggle with long-term dependencies?
RNNs process text step by step and may lose earlier information in long sequences.

### How do LSTMs help?
LSTMs use memory gates to decide what to remember and what to forget.

### What does attention solve?
Attention helps the model focus on important words while making predictions.

### Why are transformers important?
Transformers use attention to understand context efficiently and are widely used in modern NLP and Generative AI.

## Results
The results folder contains:
- model_evaluation.csv
- sample_predictions.txt