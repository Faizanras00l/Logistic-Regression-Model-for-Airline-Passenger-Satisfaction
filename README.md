# ✈️ Airline Passenger Satisfaction Prediction

Welcome to the **Airline Passenger Satisfaction Prediction** project! This repository contains everything you need to train, evaluate, and deploy a machine learning model to predict airline passenger satisfaction.

---

## 📁 Project Structure

```
Airline_Satisfaction.ipynb
Dataset CSV/
    train.csv
    test.csv
Matrices/
    Confusion Metrics.png
    ROC Curve.png
    Precision Recall.png
    Evaluation Metrics.png
Weights/
    logistic_model.pkl
    scaler.pkl
```

### 📄 Files & Folders

- **Airline_Satisfaction.ipynb**: Main Jupyter notebook with all code for data processing, model training, evaluation, and prediction.
- **Dataset CSV/**: Contains the training and test datasets (`train.csv`, `test.csv`).
- **Weights/**: Contains pre-trained model weights (`logistic_model.pkl`) and scaler (`scaler.pkl`).
- **Matrices/**: Contains images of evaluation matrices:
  - `Confusion Metrics.png`
  - `ROC Curve.png`
  - `Precision Recall.png`
  - `Evaluation Metrics.png`

---

## 🚀 Getting Started

### 1. Install Dependencies

Open the notebook and run the first cell to install required packages:
```python
!pip install pandas scikit-learn matplotlib joblib
```

---

### 2. Data Preparation & Preprocessing

- **Loads data** from `Dataset CSV/train.csv`.
- Drops the `id` column if present.
- Removes missing values.
- Maps the `satisfaction` column to binary values (`0` for "neutral or dissatisfied", `1` for "satisfied").
- Separates features (`X`) and target (`y`).
- Applies one-hot encoding to categorical features.

---

### 3. Model Training & Evaluation

- **Splits data** into training and test sets.
- **Scales features** using `StandardScaler`.
- **Trains a Logistic Regression model**.
- **Evaluates the model** using:
  - Classification report
  - Confusion matrix
  - ROC curve
  - Precision-recall curve
  - Metrics barplot

All plots are saved in the `Matrices/` folder.

---

### 4. Saving Model & Scaler

- The trained model and scaler are saved in the `Weights/` folder:
  - `logistic_model.pkl`
  - `scaler.pkl`

---

### 5. Custom Prediction

- Shows how to load the saved model and scaler.
- Prepares custom passenger data.
- Applies one-hot encoding and scaling.
- Predicts satisfaction and prints the result with an emoji.

---

## 📊 Matrices Explained

All evaluation plots are saved in the `Matrices/` folder:

- **Confusion Metrics.png**: Confusion Matrix  
  Shows the number of correct and incorrect predictions for each class.

- **ROC Curve.png**: ROC Curve  
  Illustrates the trade-off between true positive rate and false positive rate.

- **Precision Recall.png**: Precision-Recall Curve  
  Visualizes the balance between precision and recall.

- **Evaluation Metrics.png**: Metrics Barplot  
  Summarizes accuracy, precision, recall, and F1 score.

---

## 📦 Dataset

- **train.csv**: Used for training the model.
- **test.csv**: Can be used for further evaluation or validation.

---

## 🏆 Model & Scaler

- **logistic_model.pkl**: Trained logistic regression model.
- **scaler.pkl**: StandardScaler used for feature scaling.

---

## 🧑‍💻 How to Use

1. **Clone the repository**  
   ```sh
   git clone https://github.com/yourusername/airline-satisfaction-prediction.git
   cd airline-satisfaction-prediction
   ```

2. **Open `Airline_Satisfaction.ipynb` in Jupyter or VS Code**  
   Run each cell step by step to train, evaluate, and test the model.

3. **Use Pre-trained Model**  
   The `Weights/` folder contains a pre-trained logistic regression model and scaler. You can load these directly for predictions without retraining.

   ```python
   import joblib
   model = joblib.load("Weights/logistic_model.pkl")
   scaler = joblib.load("Weights/scaler.pkl")
   ```

4. **View Evaluation Matrices**  
   Check the `Matrices/` folder for visualizations of model performance.

---

## 🤝 Contributing

Feel free to fork the repo, open issues, or submit pull requests!

---

## 📧 Contact

For questions or suggestions, open an issue or reach out via GitHub.

---

## 🎉