# 🎬 Movie Revenue Prediction
### Machine Learning Project | Regression & Model Evaluation

## 📌 Project Overview

**Movie Revenue Prediction** is a Machine Learning project that aims to predict a movie's financial revenue based on its production characteristics and metadata.

The project explores how different factors, such as production budget, runtime, genres, production companies, director, cast, and other movie-related information, can contribute to predicting revenue.

The main goal is to build, evaluate, and compare multiple regression models to identify effective approaches for predicting movie revenue.

---

## 🎯 Project Objectives

- Explore and analyze movie industry data.
- Perform data inspection, cleaning, and preprocessing.
- Identify relevant features for revenue prediction.
- Apply regression algorithms to predict movie revenue.
- Compare multiple Machine Learning models using consistent evaluation metrics.
- Perform cross-validation to assess model performance.
- Apply hyperparameter tuning to improve selected models.
- Evaluate model performance and discuss the limitations of revenue prediction.

---

## 📊 Dataset

The project uses movie metadata and financial information derived from the TMDB movie dataset.

### Dataset Source

[TMDB Movie Metadata — Kaggle](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata)

### Dataset Files

The project workflow uses the following CSV files:

| File | Description |
|---|---|
| `movies_metadata.csv` | Original movie metadata |
| `credits.csv` | Movie cast and crew information |
| `movies_cleaneddd.csv` | Cleaned dataset used in the project workflow |
| `Train_Data.csv` | Prepared training dataset |
| `Test_Data.csv` | Prepared testing dataset |

The prepared training and testing datasets are used in the model development and evaluation stages.

---

## 🛠️ Technologies & Libraries

The project was developed using Python and Google Colab.

Main libraries:

- **Pandas** — Data manipulation and analysis
- **NumPy** — Numerical computing
- **Matplotlib** — Data visualization
- **Seaborn** — Statistical data visualization
- **Scikit-learn** — Machine Learning, preprocessing, evaluation, and model selection
- **Google Colab** — Cloud-based notebook development
- **Google Drive** — Dataset storage and file access

---

## 🔄 Project Workflow

The project is organized into six main stages:

### 1. Data Inspection & Initial EDA
- Inspect the dataset structure.
- Explore column names and data types.
- Examine dataset dimensions.
- Identify initial data quality issues.
- Perform preliminary exploratory analysis.

### 2. Data Cleaning & Preprocessing
- Handle missing and inconsistent data.
- Prepare relevant numerical and categorical features.
- Transform selected variables when necessary.
- Prepare the dataset for Machine Learning algorithms.

### 3. Exploratory Data Analysis (EDA)
- Analyze distributions of important variables.
- Explore relationships between movie characteristics and revenue.
- Investigate the relationship between budget and revenue.
- Identify patterns, trends, and potential influential features.
- Visualize findings using charts and statistical plots.

### 4. Linear Regression & Evaluation
- Establish Linear Regression as a baseline model.
- Prepare the input features and target variable.
- Train the regression model.
- Evaluate its predictive performance using regression metrics.

### 5. Regression Model Comparison
Train and compare multiple regression algorithms, including:

- Linear Regression
- Polynomial Regression
- Support Vector Regression (SVR)
- Neural Network Regression (MLP)
- Decision Tree Regression
- Random Forest Regression
- Extra Trees Regression
- Gradient Boosting Regression

The models are evaluated using a consistent training and validation approach to support fair comparison.

### 6. Model Evaluation & Hyperparameter Tuning
- Perform cross-validation on selected models.
- Apply Grid Search Cross-Validation for hyperparameter optimization.
- Compare model performance before and after tuning.
- Analyze evaluation results.
- Identify promising models for the final prediction task.

---

## 🧠 Machine Learning Approach

### Problem Type
Supervised Learning — Regression

### Target Variable
`log_revenue`

Revenue is represented using a logarithmic transformation to help manage its highly skewed distribution and large differences between movie revenues.

### Feature Engineering

The prepared features include information such as:

- `log_budget`
- `runtime`
- `original_language`
- `production_companies`
- `production_countries`
- `spoken_languages`
- `is_collection`
- `director`
- `top_cast`
- Encoded genre features

### Data Preprocessing

The workflow includes techniques such as:

- Numerical feature scaling
- Categorical feature encoding
- Feature preparation and transformation
- Pipeline-based preprocessing and model training

Post-release performance indicators, such as popularity and rating-related information, are excluded from the prediction features to reduce data leakage and keep the prediction task more realistic.

---

## 📏 Evaluation Metrics

The project uses standard regression evaluation metrics:

| Metric | Description |
|---|---|
| MAE | Mean Absolute Error |
| MSE | Mean Squared Error |
| RMSE | Root Mean Squared Error |
| R² Score | Coefficient of Determination |

These metrics provide different perspectives on prediction error and model performance.

---

## 📁 Project Structure

```text
Movie_Revenue_Prediction/
│
├── 01_Data_Inspection_and_Initial_EDA/
│
├── 02_Data_Cleaning_and_Preprocessing/
│
├── 03_Exploratory_Data_Analysis/
│
├── 04_Linear_Regression_and_Evaluation/
│
├── 05_Regression_Model_Comparison/
│
├── 06_Model_Evaluation_and_Hyperparameter_Tuning/
│
├── 07_Final_Model_Integration/
│
├── dataset/
│   ├── movies_metadata.csv
│   ├── credits.csv
│   ├── movies_cleaneddd.csv
│   ├── Train_Data.csv
│   └── Test_Data.csv
│
├── Movie_Revenue_Prediction_Team_Final_Merged.ipynb
│
└── README.md
```

---

## ▶️ How to Run the Project

### 1. Open Google Colab

Open the final merged notebook:

`Movie_Revenue_Prediction_Team_Final_Merged.ipynb`

### 2. Prepare Google Drive

Upload the required dataset files to your Google Drive project folder.

### 3. Connect Google Drive

Run the Google Drive mounting cell in the notebook to allow Colab to access the project datasets.

### 4. Verify Dataset Paths

Ensure the notebook paths correctly point to the required CSV files.

### 5. Run the Notebook

Execute the notebook cells in order, starting with data loading and preprocessing, followed by model training, comparison, evaluation, and hyperparameter tuning.

**Note:** Some model training and cross-validation stages may require significant computational resources and execution time.

---

## ⚠️ Limitations

- Movie revenue is influenced by many factors that are not fully represented in the dataset.
- Historical financial and production information may not accurately represent future market conditions.
- The dataset may contain selection bias because movies with complete financial information are more likely to be included.
- Revenue prediction is inherently uncertain and should be interpreted as an estimate rather than a guaranteed financial outcome.
- Model performance depends on the dataset quality, feature representation, and evaluation methodology.

---

## 👥 Team Project

This project was developed collaboratively by a team of six members.

The work was organized into separate stages covering data inspection, cleaning, exploratory analysis, baseline regression, model comparison, and model evaluation with hyperparameter tuning.

The final merged notebook integrates the team's workflow into a unified project structure.

---

## 📌 Conclusion

This project demonstrates an end-to-end Machine Learning workflow for movie revenue prediction, from dataset inspection and preprocessing to regression modeling, cross-validation, model comparison, and hyperparameter tuning.

It provides a practical exploration of regression algorithms and highlights the importance of data quality, feature engineering, fair model evaluation, and understanding the limitations of predictive models.

---

## 📚 References

- [TMDB Movie Metadata Dataset — Kaggle](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Google Colab](https://colab.research.google.com/)
