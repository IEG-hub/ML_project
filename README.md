# Machine Learning Project

The objective is to develop a machine learning project, from data acquisition to app prototyping. The general structure of the project is explained below.

##  ML Project

```
ML_project
├── data: Data in csv format.
|
├── notebooks
│   ├── 01_DataLoad.ipynb: For loading the data
│   ├── 02_EDA.ipynb: Exploration of the data
│   ├── 03_Training_and_Models.ipynb: Preprocessing and Models
│   └── 04_Evaluation.ipynb: 
├── src
│   ├── preprocessing.py
│   ├── training_and_evaluation.py: The models can be trained and evaluated automatically using functions
│   ├── evaluation.py.
│   
├── models
│   ├── Tree_clf_trained_model.pkl: Decision Tree model
│   ├── RF_trained_model.pkl: Random Forest model
|   ├── xgb_trained_model.pkl: XgBoost model
|   ├── voting_trained_model.pkl: Voting using RandomForest and XgBoost models
│   └── xgb_final_model.pkl: Selected final model
├── app
│   ├── CompanyResponse_ML_app.py: Code for app prototype.
│   ├── requirements.txt
│   
├── docs
│   ├── ML_Business_presentation.pdf: This is a summary of the ML project, with a focus on business.
│   └── References: 
|       ├── Scientific articles.
└── README.md
```

## Instructions

1. I use **UV** to create the environment and add the dependencies.
2. The requirements.txt file contains the needed dependencies  for the app prototype.
