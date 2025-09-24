## Description  
This project builds a basic machine learning model to predict music genre preferences based on demographic data such as age and gender. Using Python and widely-used data science libraries, the dataset was cleaned, split, and used to train a decision tree classifier capable of categorizing users into genres like HipHop, Jazz, Classical, and more. The project focuses on supervised learning, model evaluation, and interpretability through visualization. It also demonstrates how to persist trained models for future use and test predictions on new user inputs.

### Python Libraries: Pandas, Scikit-learn, Joblib, Matplotlib

## Objectives  
* Predict music genre preferences based on age and gender  
* Train and test a decision tree classifier using labeled data  
* Evaluate model performance using accuracy metrics  
* Visualize the trained decision tree to interpret decision rules  
* Demonstrate real-time predictions with new input values  
* Save and reload the trained model using joblib for future use  

## Data Analyst Skills Demonstrated  
* **Data Acquisition:** Loaded a clean CSV dataset containing demographic data and genre labels  
* **Data Cleaning & Preprocessing:**  
  - Dropped non-feature columns to isolate input features (age, gender)  
  - Separated input features (X) and target labels (y)  
  - Split the dataset into training and testing subsets using train_test_split  
* **Model Training & Evaluation:**  
  - Trained a decision tree classifier using the DecisionTreeClassifier from Scikit-learn  
  - Evaluated model accuracy on a held-out test set using accuracy_score  
* **Model Persistence:**  
  - Saved the trained model with joblib to avoid retraining on each run  
  - Reloaded the model from file and confirmed it worked with new inputs  
* **Prediction & Real-Time Inference:**  
  - Used the model to predict the music genre for a new user input (e.g., 22-year-old male)  
  - Interpreted and printed the predicted genre for real-world applicability  
* **Data Visualization:**  
  - Visualized the decision tree using plot_tree() with labeled features and classes  
  - Highlighted decision paths and classification logic with color-coded nodes  
* **Insight Generation & Communication:**  
  - Demonstrated that user demographics can offer predictive insights into music preferences  
  - Presented results through code, printed outputs, and visual decision trees  
  - Created a reproducible script for both experimentation and deployment use cases  
