Intrusion Detection System (IDS) Review and Comparative Analysis
---------------------------------------------------------------

Project Overview:
This project presents a comprehensive review and experimental study of Intrusion Detection Systems (IDS) using the UNSW-NB15 dataset. 
The focus is on evaluating a wide range of Machine Learning (ML) and Deep Learning (DL) algorithms to compare their effectiveness in 
classifying normal vs. attack traffic. The results provide insights into which techniques are more effective for IDS in terms of 
accuracy, speed, and robustness.

Datasets:
- Training data: stored in the `datasets/` folder 
  Example: `datasets/UNSW_NB_15_train_JA_SMOTE_ENN.csv`
- Testing data: `UNSW_NB_15_test_JA.csv` (used for evaluation)

The training dataset is pre-processed (SMOTE, ENN, IPF, etc.) to balance classes. 
Labels include `0 = Normal` and `1 = Attack`, with categorical fields such as protocol, service, state, and numerical features 
representing traffic behavior.

Code Description:
The main script `UNSW_NB_15_Train_Test_Validation_60_20_20_ML_Algos.py`:
1. Loads the dataset, splits it into Train/Test/Validation (60/20/20).
2. Trains and evaluates 40+ ML/DL algorithms, including:
   - Classical ML: Decision Tree, Logistic Regression, Random Forest, KNN, SVM, Gradient Boosting, XGBoost, Naive Bayes, 
     Passive Aggressive, Ridge Classifier, Nearest Centroid, ExtraTrees, LightGBM, Cost-sensitive methods, etc.
   - Shallow/Deep Neural Networks: ANN, DNN, CNN, RNN (LSTM, GRU), Feedforward NN, Autoencoders, Deep Belief Networks, 
     Boltzmann Machines, RBMs, Stochastic Gradient, etc.
   - Ensembles: Bagging, AdaBoost, CSBC, EDLNs (ensemble of deep networks).
   - Advanced methods: Domain Adversarial Neural Networks (DANN), Fuzzy C-means clustering, Gaussian Mixture Models (GMM), 
     Extreme Learning Machines (ELM).
3. For each algorithm, computes metrics such as:
   - Accuracy, Precision, Recall, F1-score
   - Balanced Accuracy, Cohen’s Kappa, Matthews Correlation
   - Hamming Loss, Jaccard Score, Zero-One Loss
   - Mean Absolute Error, RMSE, R² Score
   - Training and Prediction time
4. Saves metrics into a single CSV file for comparison:
   Example: `UNSW_NB_15_train_JA_SMOTE_ENN_Train_Test_Validation_60_20_20_Metrics_output.csv`
5. Generates confusion matrices for each algorithm and saves them as `.png` images.

Sample Dataset (first 2 rows):
srcip,sport,dstip,dsport,proto,state,dur,sbytes,dbytes,attack_cat,label
149.171.126.14,513,175.45.176.3,21,tcp,FIN,0,20,40,Normal,0
175.45.176.2,49154,149.171.126.6,80,tcp,CON,1,500,1000,Generic,1


Sample Output (metrics file excerpt):
algo vs matrices,time to train(sec),time to predic(sec),accuracy_score,precision_score,recall_score,f1_score,val accuracy
Random Forest,12.45,0.56,0.957,0.955,0.958,0.956,0.954
XGBoost,14.21,0.62,0.962,0.961,0.963,0.962,0.960
CNN,320.54,2.35,0.971,0.972,0.971,0.971,0.969


How to Run:
1. Place datasets in the `datasets/` folder.
2. Edit the dataset selection in the script (choose between SMOTE_ENN or SMOTE_IPF versions).
3. Run the script:
   python UNSW_NB_15_Train_Test_Validation_60_20_20_ML_Algos.py
4. Outputs:
- CSV file of metrics (comparisons of all algorithms).
- Confusion matrix plots in PNG format (one per algorithm).

Dependencies:
Install required libraries via:
pip install -r requirements.txt

Key dependencies: numpy, pandas, scikit-learn, xgboost, lightgbm, tensorflow, keras, matplotlib, seaborn, scikit-fuzzy.

Notes:
- The datasets and some parts of the code were received during internship work, but this project customizes and extends them for a 
  comprehensive IDS review.
- Majority of the testing and training is added newly for the purpose of finding the best algorithm for an Intrusion Detection System
- The goal is comparative evaluation: no single "best" model is assumed, but insights can be drawn from results across 
  multiple approaches.
- This project contributes as a review paper with experimental validation of IDS algorithms.
- This project is part of a review paper on IDS prepared as academic work (currently unpublished).

Author:
- Atreyee Phukan

