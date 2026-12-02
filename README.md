# SENTIMENT-ANALYSIS
Natural Language Processing using TF-IDF and Logistic Regression

COMPANY: CODTECH IT SOLUTIONS

NAME: ANUSHA ASHOK SANNINGAPPANAVAR

INTERN ID: CITS7383

DOMAIN: DATA ANALYTICS

DURATION: 8 WEEKS

MENTOR: NEELA SANTOSH

**PROJECT OVERVIEW:**
This project performs sentiment analysis on IMDb movie reviews using Natural Language Processing (NLP) and Machine Learning.

**OBJECTIVES:**
• Load and inspect a labelled IMDb movie-review dataset. 
• Prepare review text for analysis. 
• Convert text into numerical TF-IDF features. 
• Train a Logistic Regression sentiment classifier. 
• Evaluate the model using classification metrics and a confusion matrix. 
• Save evaluation results and sample predictions.

**METHODOLOGY:**
1. Text preprocessing:
Text preprocessing prepares raw review text for numerical analysis. It can include handling missing text, making text 
consistent, and removing unwanted noise according to the notebook's preprocessing steps. The cleaned reviews are 
passed to the feature-extraction stage. 
2. TF-IDF feature extraction: 
TF-IDF converts words into numerical weights. Term Frequency represents how often a term occurs in a review, 
while Inverse Document Frequency reduces the weight of terms that appear in many documents. This produces a 
numerical feature matrix that a machine-learning algorithm can process. 
3. Logistic Regression: 
Logistic Regression is a supervised classification algorithm. It learns the relationship between TF-IDF features and 
the known sentiment labels in the training data. It then predicts whether an unseen review is positive or negative. 
4. Model evaluation: 
The model is evaluated on a held-out test set. Accuracy measures the overall proportion of correct predictions. 
Precision measures how many predicted positive reviews are truly positive. Recall measures how many actual 
positive reviews are identified. The F1-score balances precision and recall. A confusion matrix displays correct and 
incorrect predictions for both classes.

**OUTPUTS:**
The completed notebook reported the following results on 25,000 test reviews: 
• Accuracy: 0.9002 (90.02%),
• Positive-class precision: 0.8964 (89.64%),
• Positive-class recall: 0.9049 (90.49%),
• Positive-class F1-score: 0.9006 (90.06%).

<img width="1800" height="1500" alt="confusion_matrix" src="https://github.com/user-attachments/assets/05bcbaee-e1f2-4579-a77e-fec6fc54ba01" />

**FUTURE SCOPES:** 
• Test the model on reviews from other sources to examine generalisation. 
• Compare Logistic Regression with Naive Bayes and Support Vector Machines. 
• Experiment with word n-grams and different TF-IDF settings. 
• Explore context-aware models such as recurrent neural networks and transformer-based models.

**REFERENCES:** 
1. Maas, A. L., Daly, R. E., Pham, P. T., Huang, D., Ng, A. Y., and Potts, C. (2011). Learning Word Vectors for 
Sentiment Analysis. Proceedings of the 49th Annual Meeting of the Association for Computational Linguistics: 
Human Language Technologies, 142–150. 
2. Pedregosa, F., et al. (2011). Scikit-learn: Machine Learning in Python. Journal of Machine Learning Research, 12, 
2825–2830. 
3. Scikit-learn Developers. TfidfVectorizer documentation. Scikit-learn. 
4. Scikit-learn Developers. LogisticRegression documentation. Scikit-learn. 
5. Scikit-learn Developers. Classification metrics and confusion matrix documentation. Scikit-learn. 

