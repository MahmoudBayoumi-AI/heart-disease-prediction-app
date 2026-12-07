# Heart Disease Prediction App

Seven classifiers compared on the UCI heart disease dataset, with the best model deployed as a Streamlit app for real-time prediction.

## Result

- Models compared: seven classifiers (Logistic Regression, Naive Bayes, SVM, KNN, Decision Tree, Random Forest, XGBoost), plus KMeans for unsupervised exploration
- Best model: Naive Bayes (GaussianNB, `var_smoothing` 1e-09)
- Accuracy before tuning: 90.16 percent (notebook 04)
- Accuracy of the tuned model that ships in `Model/final_model.pkl`: 88.52 percent, with ROC AUC 90.84 (`Results/evaluation_metrics.txt`)

## Repo layout

- `Data/` the raw dataset and the cleaned versions before and after feature selection
- `notebooks/` preprocessing, PCA, feature selection, supervised learning, unsupervised learning, hyperparameter tuning
- `Model/final_model.pkl` the saved pipeline
- `Results/evaluation_metrics.txt` the metrics for the saved model
- `Ui_&_Deployment/app.py` the Streamlit app

## Run it

    pip install -r requirements.txt
    streamlit run "Ui_&_Deployment/app.py"

The quotes matter: the folder name contains an ampersand.

## Live app

https://heart-disease-prediction-app14.streamlit.app/

## Stack

Python, pandas, NumPy, scikit-learn, XGBoost, CatBoost, MLflow, Streamlit, Matplotlib, Seaborn
