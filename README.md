# Decision Tree Classification on Bank Marketing Data

##  Introduction
This project focuses on building a **Decision Tree classifier** to predict whether a customer will subscribe to a banking product based on demographic and behavioral attributes.  
The task demonstrates data preprocessing, model training, evaluation, and visualization using Python and scikit-learn.

##  Dataset Description
- **Dataset Name:** Bank Marketing Dataset  
- **Source:** Kaggle (originally from UCI Machine Learning Repository)  
- **Target Variable:** `deposit`
  - `yes` → Customer subscribed to the product  
  - `no` → Customer did not subscribe  

The dataset contains customer-related features such as age, job, marital status, balance, contact type, and campaign information.

##  Methodology
1. Loaded and explored the dataset  
2. Encoded categorical variables  
3. Split data into training and testing sets using **stratified sampling**  
4. Trained a Decision Tree classifier using **entropy** as the splitting criterion  
5. Evaluated model performance using accuracy, confusion matrix, and classification report  
6. Visualized the trained decision tree  

##  Model Configuration
- Algorithm: Decision Tree Classifier  
- Criterion: Entropy  
- Maximum Depth: 5  
- Random State: 42
  
The depth constraint helps prevent overfitting while maintaining interpretability.

##  Results and Observations
- The model successfully learned meaningful decision rules  
- Tree depth: 5  
- Number of leaf nodes: 31  
- Stratified splitting ensured balanced class distribution  
- The decision tree visualization provides clear insight into decision paths  

##  Tools and Libraries
- Python  
- pandas  
- numpy  
- scikit-learn  
- matplotlib  

##  Conclusion
The Decision Tree model effectively predicts customer subscription behavior and offers strong interpretability. This makes it suitable for marketing decision-support systems where transparency is important.


