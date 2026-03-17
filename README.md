# mini_project_iris_flower_classification_KNN_NB

# 🌸 Iris Flower Classification (Mini Project)
# 📌 Overview

 - This project is a Machine Learning classification model that predicts the species of an Iris flower based on its features:

 - Sepal Length

 - Sepal Width

 - Petal Length
 - Petal Width
 
 - **The model is trained using the famous Iris dataset and uses:**
    1. **K-Nearest Neighbors (KNN)**
    2. **Naive Bayes**

# 🚀 Features

 - Data preprocessing and cleaning
 - Label encoding of target variable
 - Model training and testing
 - Accuracy evaluation
 - Confusion matrix & classification report
 - Model saving using pickle
 - Prediction on custom input

# 📂 Dataset

 - The dataset used is the Iris dataset, which contains:
 - 150 samples
 - 3 classes:
 - Each class has 50 samples
 - Iris-setosa
 - Iris-versicolor
 - Iris-virginica
   
# 🛠️ Technologies Used

 - Python 
 - NumPy
 - Pandas
 - Scikit-learn
 - Pickle

# 🤖 K-Nearest Neighbors (KNN)

 - K-Nearest Neighbors (KNN) is a supervised machine learning algorithm used for classification tasks.
 - In this project, KNN is used to predict the species of an Iris flower based on its physical features.
 - KNN is a lazy learning algorithm, meaning it does not build a model during training.
 - Instead, it stores the dataset and makes predictions when new data is provided.

# ⚙️ How It Works

 - The KNN algorithm follows these steps:
 - Choose a value for K (number of neighbors and default is 5)
 - Calculate the distance between the new data point and all training data points
 - Select the K nearest neighbors
 - Assign the class based on majority voting
 - **Euclidean Distance:**
 - <img width="350" height="144" alt="image" src="https://github.com/user-attachments/assets/c78c9bb7-3427-42f6-a2fe-8aaa6d0bd71d" />

# Choosing the Value of K

 - Selecting the right value of K is important for model performance:
 - Small K (e.g., K=1,3,5,7,9,.. only odfd values)
 - In this project, multiple K values were tested, and the best one was selected based on accuracy score.

# 📊 Application in This Project

 - The KNN model was trained using the Iris dataset
 - Different values of K were evaluated
 - The model with the best accuracy was selected
 - Predictions were made on test data and new input samples

# Naive Bayes

 - Gaussian Naive Bayes is a probabilistic machine learning algorithm based on Bayes’ Theorem.
 - It is used for classification tasks and assumes that the features follow a normal (Gaussian) distribution.
 - In this project, Gaussian Naive Bayes is used to classify Iris flowers into different species based on their measurements.

# ⚙️ Working Principle

 Gaussian Naive Bayes is based on Bayes’ Theorem:
-
- <img width="302" height="167" alt="image" src="https://github.com/user-attachments/assets/2ada33af-8b2a-4c35-bf24-8060ac6437b1" />

# 🔍 Gaussian Assumption

 - Since the dataset contains continuous values, the algorithm assumes that each feature follows a Gaussian (normal) distribution.

 - This means:
 - Each feature is represented using its mean and variance
 - Probabilities are calculated using the normal distribution curve
 - This assumption makes the model simple and efficient.

# 📊 Application in This Project

 - The model is trained on flower measurements:
 - Sepal Length
 - Sepal Width
 - Petal Length
 - Petal Width

# For a new flower:

 - The model calculates probability for each class (Setosa, Versicolor, Virginica)
 - Compares the probabilities
 - Predicts the class with the highest value

# 📈 Performance & Insights

 - Gaussian Naive Bayes performs fast and efficiently
 - Works well as a baseline model
 - In this project:
 - It gives good accuracy
 - Slightly less accurate than KNN
 - Suitable for small and clean datasets like Iris

# 📌 1. Results / Conclusion
# 📊 Results

 - Both KNN and Gaussian Naive Bayes models were successfully implemented
 - KNN achieved higher accuracy compared to Naive Bayes
 - The dataset was well-structured, leading to good model performance

# 🧾 Conclusion

 - This project demonstrates how machine learning algorithms can be used to solve classification problems. Among the models used, KNN performed better, while Naive Bayes provided a fast and efficient baseline.
