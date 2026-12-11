# Titanic: Machine Learning from Disaster

A beginner data science project that predicts which passengers survived the sinking of the Titanic. I built it for the Kaggle Titanic competition to practise the full workflow, from exploring the data to submitting predictions.

Competition: https://www.kaggle.com/competitions/titanic

## Approach

1. **Exploratory data analysis:** I checked for missing values and looked at how survival differed by sex, passenger class, age and fare.
2. **Feature engineering:** I used regular expressions to extract passenger titles (such as Mr, Mrs and Miss) from the name column. 
3. **Modelling:** I started with a decision tree, then improved the results with a random forest. 

## Results

- Kaggle public score:  0.73923

## How to run

The data is not included because of Kaggle's competition rules. Download train.csv and test.csv from the competition page, put them in the same folder as the notebook, and open it in Jupyter or upload it to Kaggle.

Libraries used: pandas, numpy, scikit-learn.
