# Messi-Match-Dataset
# Messi Match Dataset – Data Cleaning Project

## 1. Project Overview

This project focuses on cleaning a messy football match dataset based on Lionel Messi.

The dataset contains match information such as match date, player, club, opponent, competition, goals, assists, shots, passing accuracy, and match results.

The main purpose of this project is to practice data cleaning using Python and Pandas.

**Note:** This is a synthetic practice dataset, not verified historical football data.

## 2. Dataset Information

The dataset contains 200 rows and 15 columns.

| Column | Description |
|---|---|
| Match_ID | Unique ID for each match |
| Match_Date | Date of the match |
| Player | Player name |
| Club | Player's club |
| Opponent | Opponent team |
| Competition | Tournament or competition |
| Season | Football season |
| Minutes_Played | Minutes played |
| Goals | Goals scored |
| Assists | Assists provided |
| Shots | Total shots |
| Shots_On_Target | Shots that reached the goal |
| Pass_Accuracy_% | Passing accuracy percentage |
| Match_Rating | Player performance rating |
| Result | Match outcome (Win, Loss, Draw) |

## 3. Data Cleaning Tasks

The following cleaning operations were performed or investigated:

- Checked missing values.
- Checked duplicate records.
- Identified duplicate Match_ID values.
- Converted Match_Date into datetime format.
- Standardized player names.
- Checked numeric columns.
- Investigated incorrect and inconsistent values.
- Checked missing match results.

## 4. Missing Values

Some values were missing in the original dataset.

| Column | Missing Values | Action |
|---|---:|---|
| Match_Date | 8 | Kept as NaT |
| Match_ID | 1 | Kept as missing |
| Result | 8 | Predicted using a Random Forest model |
 
### Why did I keep the missing Match_Date values?

I kept the 8 missing dates as `NaT` because I could not confirm their actual dates.

I did not insert random or estimated dates because that could make the dataset incorrect.

### Why did I keep the missing Match_ID?

I kept the 1 missing Match_ID because I could not recover its original ID.

A Match_ID is an identifier, not a value that should be guessed.

### What about missing Result values?

I used a Random Forest Classifier to predict the 8 missing Result values.

These are model predictions, not verified match outcomes.

## 5. Duplicate Records

I checked duplicate records using Pandas.

Exact duplicate rows should be reviewed before removing them.

I also investigated duplicate Match_ID values because the same ID can appear on different records.

## 6. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Microsoft Excel

## 7. Final Outcome

Through this project, I learned how to:

- Identify and handle missing values.
- Detect duplicate records.
- Convert date columns into datetime format.
- Standardize inconsistent text values.
- Validate numeric columns.
- Use Machine Learning to predict missing categorical values.
- Make data-cleaning decisions without guessing unknown information.

## 8. Conclusion

This project helped me understand how real-world data can contain missing values, duplicate records, and inconsistent information.

I learned that cleaning data does not mean filling every missing value. Sometimes keeping a value missing is the most correct decision when the original information is unavailable.
