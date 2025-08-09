# Credit Card Default Prediction

This project analyzes and predicts credit card default risk using the UCI Credit Card dataset.

## Files

- [`ICA-Credit-Card-Default-Pred.ipynb`](ICA-Credit-Card-Default-Pred.ipynb): Jupyter notebook containing data exploration, preprocessing, modeling, and evaluation.
- [`UCI_Credit_Card.csv`](UCI_Credit_Card.csv): Dataset with 15,000 customer records and 23 features.

## Features

- **LIMIT_BAL**: Amount of given credit (NT dollars)
- **SEX**: Gender (1 = male, 2 = female)
- **EDUCATION**: Education level (1 = graduate school, 2 = university, 3 = high school)
- **MARRIAGE**: Marital status (0 = others, 1 = married, 2 = single, 3 = others)
- **AGE**: Age in years
- **PAY_0 to PAY_6**: Repayment status for recent months  
  - -2 = No consumption  
  - -1 = Paid in full  
  - 0 = Used revolving credit (paid minimum only)  
  - 1–9 = Payment delay (number of months)
- Other features: Bill amounts, payment amounts, and default status.

## Usage

1. Open [`ICA-Credit-Card-Default-Pred.ipynb`](ICA-Credit-Card-Default-Pred.ipynb) in Jupyter Notebook or VS Code.
2. Run the cells to explore the data, preprocess, and train models.
3. Review results and visualizations.

## Requirements

- Python 3.x
- pandas, numpy, matplotlib, seaborn, scikit-learn

Install dependencies:
```sh
pip install pandas numpy matplotlib seaborn scikit-learn
```

##
