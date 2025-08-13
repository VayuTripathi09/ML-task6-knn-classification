# Task 6: K-Nearest Neighbors (KNN) Classification

## 📌 Objective
Understand and implement the K-Nearest Neighbors (KNN) algorithm for classification problems using Scikit-learn, including performance evaluation and visualization.

## 🛠 Tools & Libraries
- Python 3.x
- Scikit-learn
- Matplotlib
- NumPy

## 📂 Dataset
- **Iris Dataset** (Loaded from Scikit-learn)
- Features used for visualization: Sepal length and Sepal width

## 🚀 Implementation Steps
1. Load the Iris dataset.
2. Split data into training and test sets.
3. Train the KNN model with a specified `k`.
4. Predict and evaluate model accuracy.
5. Tune `k` and plot **Accuracy vs k**.
6. Visualize decision boundaries in 2D.

## 📊 Results
- Accuracy score printed for the chosen `k`.
- Classification report for model evaluation.
- Decision boundary plot for intuitive understanding.

## 📸 Example Output
Accuracy vs k plot:  
![Accuracy Plot](images/accuracy_vs_k.png)  

Decision boundary visualization:  
![Decision Boundary](images/decision_boundary.png)

## ▶️ How to Run
```bash
# Clone repository
git clone https://github.com/your-username/ml-task6-knn-classification.git

# Navigate into folder
cd ml-task6-knn-classification

# Install dependencies
pip install -r requirements.txt

# Run Jupyter Notebook
jupyter notebook knn_classification.ipynb
