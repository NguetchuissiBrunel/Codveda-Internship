# Level 3: Advanced Data Science Tasks

This folder contains complex projects involving Natural Language Processing (NLP) and Deep Learning (Neural Networks).

## Task 2: Natural Language Processing (NLP)
**Dataset**: `Sentiment dataset.csv`

### Objective
Perform sentiment analysis to classify text data into sentiment categories (e.g., Positive, Negative, Neutral).

### Methodology
1. **Text Preprocessing**:
   - Cleaning: Removed special characters, numbers, and converted to lowercase.
   - Tokenization: Split text into individual words.
   - Stopword Removal: Removed common words (e.g., "is", "the") using the NLTK library.
   - Stemming: Reduced words to their root form (e.g., "waiting" -> "wait").
2. **Feature Extraction**: Applied `TfidfVectorizer` to convert text into a numerical representation emphasizing important words.
3. **Classification**: Trained a `MultinomialNB` (Naive Bayes) model, which is highly efficient for text-based features.
4. **Evaluation**: Used a detailed classification report to measure performance across all sentiment classes.

---

## Task 3: Neural Networks with TensorFlow/Keras
**Dataset**: `iris.csv`

### Objective
Design and train a Multi-Layer Perceptron (MLP) to classify data using deep learning techniques.

### Methodology
1. **Architecture**:
   - **Input Layer**: 4 neurons (sepal/petal features).
   - **Hidden Layers**: Two dense layers with ReLU activation to learn complex patterns.
   - **Output Layer**: 3 neurons with Softmax activation for probability distribution over the 3 species.
2. **Optimization**: Used the `Adam` optimizer and `categorical_crossentropy` as the loss function.
3. **Training Process**: Trained for 50 epochs with a batch size of 5.
4. **Validation**: Monitored accuracy and loss curves for both training and validation sets to detect overfitting.

### Key Results
- The neural network reached high convergence accuracy.
- Learning curves showed a steady decline in loss, proving effective backpropagation.

## Tools Used
- TensorFlow & Keras
- NLTK (Natural Language Toolkit)
- Scikit-learn (TF-IDF, Split)
- Pandas & Matplotlib
