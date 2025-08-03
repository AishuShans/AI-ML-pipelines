# AI-ML-pipelines
pipeline and hyperparameter tuning
libraries used :
1.	from sklearn.pipeline import Pipeline, make_pipeline
2.	from sklearn.preprocessing import StandardScaler, OneHotEncoder
3.	from sklearn.linear_model import LogisticRegression
4.	from sklearn.decomposition import PCA
5.	from sklearn.svm import SVC
6.	from sklearn.impute import SimpleImputer
7.	from sklearn.compose import ColumnTransformer
8.	from sklearn.datasets import make_classification
9.	from sklearn.model_selection import train_test_split
10.	import numpy as np

steps:
1.	Import libraries
2.	 Create synthetic classification data
3.	Build a simple pipeline (scaling + logistic regression) 
4.	Build a pipeline with PCA + SVM
5.	Create separate pipelines for numerical and categorical data preprocessing
6.	Combine numerical & categorical pipelines using ColumnTransformer
7.	Build final pipeline with preprocessing + logistic regression

