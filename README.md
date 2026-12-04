# Data-Cleaning-Machine-Learning

## Project Overview
Data cleaning and preprocessing of the Titanic dataset, and its effect on Machine Learning models.

## What was done
- Missing values imputation (median, most frequent)
- Numeric scaling with RobustScaler
- One-Hot Encoding of categorical features
- Models: Logistic Regression, Random Forest, Gradient Boosting
- Random Forest tuning with GridSearchCV

Note: the "before cleaning" baseline uses numeric features only, while the "after cleaning" version also uses Sex and Embarked.

## Technologies Used
Python, Pandas, Scikit-learn, Matplotlib, Seaborn, Google Colab

## Project Structure
- `data/`: original dataset
- `notebooks/`: notebook
- `results/`: cleaned dataset

## Data Source
Titanic dataset: [titanic.csv](https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv)
