# Titanic: Machine Learning from Disaster

My first Kaggle competition project. The goal is to predict which passengers survived the sinking of the Titanic, using details such as sex, age, passenger class and fare.

Competition: https://www.kaggle.com/competitions/titanic

## Result

Kaggle public score: 0.73923

## Approach

1. Extracted each passenger's title (Mr, Miss, Mrs, Master) from the Name column and grouped the uncommon titles into one "Rare" category.
2. Filled in missing values: Age with the median age, Embarked with S (the most common port), and the one missing Fare in the test set with the median fare.
3. Converted the text columns (Sex, Embarked and Title) into numbers so the model can use them.
4. Dropped the columns I did not use: Name, Ticket, PassengerId and Cabin.
5. Trained a Random Forest classifier with 100 trees using scikit-learn, then used it to predict survival for the test set and create the submission file.

## How to run

The data is not included because of Kaggle's competition rules. Download train.csv and test.csv from the competition page. The notebook reads the files from /kaggle/input/competitions/titanic/, so if you run it outside Kaggle, change those paths to wherever you saved the files.

Libraries used: pandas and scikit-learn.
