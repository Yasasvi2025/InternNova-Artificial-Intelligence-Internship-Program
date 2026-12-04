# Iris Flower Classification Using Artificial Neural Network (ANN)

**Week-4 Assignment – Task 5: Mini Project**

* **Student Name:** Nune Venkata Yasasvi
* **Project Title:** Iris Flower Classification Using Artificial Neural Network (ANN)
* **Dataset:** Iris Dataset (30 Records)
* **Algorithm:** Artificial Neural Network using `MLPClassifier`
* **Technology:** Python
* **Development Environment:** Jupyter Notebook

---

## 1. Project Overview
This project focuses on building an Artificial Neural Network (ANN) model to classify Iris flowers into three species: **Setosa**, **Versicolor**, and **Virginica**.

The model uses four flower measurements as input features: sepal length, sepal width, petal length, and petal width. The ANN learns patterns from the dataset and predicts the appropriate flower species.

## 2. Problem Statement
To develop and evaluate an Artificial Neural Network classification model that predicts the species of Iris flowers based on their measurements. The project demonstrates data preprocessing, model training, prediction, and performance evaluation.

## 3. Dataset Description
The Iris dataset is obtained from the Scikit-learn library. A subset of 30 records is used for this project, with 10 records from each species.

| Dataset Details | Description |
| :--- | :--- |
| **Total Records** | 30 |
| **Input Features** | 4 |
| **Target Column** | Species |
| **Number of Classes** | 3 |
| **Setosa** | 10 records |
| **Versicolor** | 10 records |
| **Virginica** | 10 records |

### Input Features
* Sepal Length
* Sepal Width
* Petal Length
* Petal Width

### Target Classes
* Setosa
* Versicolor
* Virginica

## 4. Technologies and Libraries Used
* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

## 5. Data Preprocessing
The following preprocessing steps were performed:
1. Loaded the Iris dataset.
2. Selected 30 records, with 10 records from each species.
3. Checked for missing values and duplicate records.
4. Separated input features and target labels.
5. Applied `LabelEncoder` to convert species names into numerical labels.
6. Applied `StandardScaler` to standardize the input features.

The preprocessed dataset was saved as `iris_cleaned.csv`.

## 6. Train-Test Split
The dataset was divided into training and testing sets using an 80:20 ratio.
* **Training Data:** 80%
* **Testing Data:** 20%
* **Random State:** 42
* **Stratification:** Applied to maintain class distribution.

## 7. Neural Network Architecture
The project uses the `MLPClassifier` algorithm from Scikit-learn to build an Artificial Neural Network.

| Component | Configuration |
| :--- | :--- |
| **Input Layer** | 4 Features |
| **Hidden Layer 1** | 16 Neurons |
| **Hidden Layer 2** | 8 Neurons |
| **Output Layer** | 3 Classes |
| **Activation Function** | ReLU |
| **Optimizer** | Adam |
| **Training Epochs** | 100 |

The network learns relationships between the flower measurements and their corresponding species.

## 8. Model Training
The ANN model was trained using the training dataset for 100 epochs. During training, the model's accuracy and loss values were recorded to observe its learning progress.

The trained model was used to predict the Iris species in the testing dataset.

## 9. Accuracy and Loss Visualization
Two graphs were generated to understand the model's training performance:
* `accuracy_graph.png` – Displays training and testing accuracy across epochs.
* `loss_graph.png` – Displays the model's training loss across epochs.

These graphs help visualize how the model learns and improves during training.

## 10. Model Predictions
The trained ANN model generated predictions for the testing dataset.

The actual species labels and predicted species labels were compared to understand the model's classification performance.

## 11. Model Evaluation
The model was evaluated using the following classification metrics:
* **Accuracy:** Measures the overall correctness of predictions.
* **Precision:** Measures how many positive predictions were correct for each class.
* **Recall:** Measures how many actual samples were correctly identified.
* **F1-Score:** Represents the balance between precision and recall.

The classification results were saved in `classification_report.csv`.

## 12. Confusion Matrix
A confusion matrix was generated to compare actual and predicted Iris species.

It helps identify correctly classified samples and misclassifications across the three species.

The visualization was saved as `confusion_matrix.png`.

## 13. Project Output Files

| File Name | Description |
| :--- | :--- |
| `iris_dataset.csv` | Original 30-record dataset |
| `iris_cleaned.csv` | Preprocessed dataset |
| `classification_report.csv` | Classification evaluation results |
| `accuracy_graph.png` | Training and testing accuracy graph |
| `loss_graph.png` | Training loss graph |
| `confusion_matrix.png` | Confusion matrix visualization |
| `Task-5-Mini Project.ipynb` | Complete Jupyter Notebook |

## 14. Conclusion
This project demonstrates how an Artificial Neural Network can be used for multiclass classification using the Iris dataset. The dataset was preprocessed using Label Encoding and StandardScaler before training the ANN model with two hidden layers.

The model was trained for 100 epochs, and its performance was evaluated using accuracy, precision, recall, F1-score, and a confusion matrix. Accuracy and loss graphs were also generated to understand the training process.

The project provided practical experience in dataset preparation, neural network architecture, model training, prediction, and evaluation using Python and Scikit-learn.

**Final Status:** The Iris Flower Classification project includes dataset preparation, ANN model development, training, prediction, evaluation, and visualization.