# Customer Churn Prediction using Spark ML on Amazon EMR

## Dataset
- **Source**: Bank Customer Churn Dataset from Kaggle
- **URL**: https://www.kaggle.com/datasets/shrutimechlearn/churn-modelling
- **Records**: 10,000 customers
- **Target**: Exited (0 = No churn, 1 = Churn)
- **Features**: CreditScore, Geography, Gender, Age, Balance, etc.

## ML Pipeline Architecture

### Pipeline Stages

1. **Data Loading**
   - Read CSV from HDFS
   - Infer schema automatically
   - Split into 80% train / 20% test

2. **Categorical Encoding**
   - `StringIndexer` for Geography and Gender
   - `OneHotEncoder` for categorical variables

3. **Feature Vector Assembly**
   - Combine all features into single vector
   - Handle missing values with "skip" strategy

4. **Feature Scaling**
   - `StandardScaler` with standardization
   - Zero mean, unit variance normalization

5. **Model Training**
   - Baseline: Logistic Regression
   - Experiment: Random Forest Classifier

6. **Prediction & Evaluation**
   - Multiple metrics: Accuracy, Precision, Recall, F1
   - Confusion matrix analysis


## Setup Instructions

### 1. Upload dataset to HDFS
```bash
hdfs dfs -mkdir -p /user/hadoop/churn_input
hdfs dfs -put Churn_Modelling.csv /user/hadoop/churn_input/
```

### 2. Run baseline model
```bash
spark-submit \
  --master yarn \
  --deploy-mode client \
  churn_pipeline.py
```

### 3. Run experiment (Model Comparison)
```bash
spark-submit \
  --master yarn \
  --deploy-mode client \
  churn_pipeline_rf.py
```

## Results

### Logistic Regression
- Accuracy: 0.7881
- Precision: 0.7329 
- Recall: 0.7881 
- F1 Score: 0.7365 

### Random Forest
- Accuracy: 0.8417
- Precision: 0.8360 
- Recall: 0.8417 
- F1 Score: 0.8121 


### Key Observation
- Random Forest achieved **6.8% higher accuracy** than Logistic Regression
- Better handling of non-linear relationships in data
- Feature importance revealed Age and NumOfProducts as top predictors


## EMR Cluster Configuration
- Master: 1 x m4.large
- Core: 2 x m4.large
- Applications: Spark 3.x, Hadoop 3.x