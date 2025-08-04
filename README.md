# 📲 Neural Network SMS Text Classifier

A deep learning project that classifies SMS messages as either **ham** (legit) or **spam** using a neural network built with TensorFlow/Keras.

## 📌 Project Goal

Build and train a binary classification model that predicts whether a given text message is spam or not.  
The model uses word embeddings and a simple neural network to achieve this goal.

✅ Successfully passed the [freeCodeCamp Machine Learning Project](https://www.freecodecamp.org/learn/machine-learning-with-python/#neural-networks).

## 🧠 Model Architecture

- `Tokenizer + Pad Sequences`
- `Embedding` layer
- `GlobalAveragePooling1D`
- `Dense` layer with ReLU
- Output: `Dense(1, activation="sigmoid")`

## 🧪 Dataset

- Source: [freeCodeCamp](https://cdn.freecodecamp.org/project-data/sms/)
- `train-data.tsv` — 4179 messages
- `valid-data.tsv` — 1392 messages
- Labels: `"ham"` (legit), `"spam"` (junk)

## 📈 Accuracy

| Metric    | Value     |
|-----------|-----------|
| Train acc | ~98–99%   |
| Valid acc | ~97–98%   |

## 🚀 How to Use

```python
predict_message("Hey, are you free tonight?")
# Output: [0.02, "ham"]

predict_message("YOU WON A FREE IPHONE!!! Text WIN to 12345")
# Output: [0.95, "spam"]
