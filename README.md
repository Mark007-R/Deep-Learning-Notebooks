# Deep-Learning-Notebooks

A collection of deep learning and machine learning notebooks built using Python and popular libraries like TensorFlow, Keras, and Scikit-learn. The projects cover a range of supervised learning tasks such as classification and regression, as well as incident root cause analysis.

## 📁 Projects

### 1. **Iris Flower Classification**
- **File**: `Iris_Predictor/iris_classifier.ipynb`
- **Dataset**: `Iris_Predictor/iris.csv`
- **Description**: Uses a neural network model to classify Iris flowers into three species based on petal and sepal measurements.

### 2. **Spam SMS Text Classification**
- **File**: `Spam_Classification/Spam_Classifier.ipynb`
- **Dataset**: `Spam_Classification/Spam-Classification.csv`
- **Description**: NLP-based binary classification to detect spam messages using text preprocessing and deep learning.

### 3. **Sales Prediction**
- **File**: `Sales_Predictor/sales_pred.ipynb`
- **Dataset**: `Sales_Predictor/sales.csv`
- **Description**: Predicts future sales using a regression model built with Keras.

### 4. **Incident Root Cause Analysis**
- **File**: `Root Cause_Identifier/root_cause_identifier.ipynb`
- **Dataset**: `Root Cause_Identifier/root_cause_analysis.csv`
- **Description**: Identifies the root cause of system incidents using binary features and classification logic.

### 5. **Restaurant Chatbot**
- **File:** `Sentiment Chatbot/restaurant_chatbot.py`  
- **Library Used:** `TextBlob` (for sentiment analysis)  
- **Input:** User's typed message  
- **Output:** Predefined response based on matched keywords or message sentiment

### 6. **Bank Customer Churn Prediction (ANN)**
- **File**: `Churn_Predictor_ANN/ANN.ipynb`
- **Dataset**: [Churn Modelling](https://www.kaggle.com/datasets/shubh0799/churn-modelling), downloaded inside the notebook with `kagglehub`
- **Description**: Feed-forward neural network built with Keras that predicts whether a bank customer will leave.

## ⚙️ Setup

```bash
git clone https://github.com/Mark007-R/Deep-Learning-Notebooks.git
cd Deep-Learning-Notebooks
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Open a notebook from its own folder so the relative CSV paths resolve. The churn notebook needs Kaggle access for `kagglehub` (see the [kagglehub docs](https://github.com/Kaggle/kagglehub#authenticate)). Run the chatbot with:

```bash
cd "Sentiment Chatbot"
python restaurant_chatbot.py
```

📌 Note
Each notebook is self-contained with its own dataset and explanation. Ideal for beginners looking to explore hands-on deep learning use cases.

📬 Contact
For suggestions or collaboration:
📧 [markrodrigues2004@gmail.com]

⭐ Give this repo a star if you find it useful!
