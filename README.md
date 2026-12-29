# stock-decline-prediction
Predicting future stock declines using corporate financial indicators and machine learning.
# Predicting Future Stock Declines Using Financial Indicators

## About the Project

For this project, I wanted to explore whether a company's financial information can help predict a future drop in its stock price.

I used financial statement data from publicly traded US companies and applied three machine learning models to see how well they could identify companies with a future stock decline.

## Research Question

Can financial indicators and a company's industry sector help predict future stock-price declines?

## Dataset

The dataset used is **Fin-JEPA Study 0: XBRL Financial Distress Dataset**, obtained from Hugging Face.

[Dataset link](https://huggingface.co/datasets/elroyg/fin-jepa-study0)

The dataset contains:

- 35,709 company-year observations
- 34 variables
- 4,520 unique companies
- Financial records covering 2012–2024

It includes information such as total assets, liabilities, revenue, net income, cash flow, and industry sector.

## What I Did

The project was completed using Python in Google Colab.

The main steps included:

- Exploring the dataset and checking for missing values.
- Studying the financial variables and their distributions.
- Creating and examining financial ratios.
- Preparing the data for machine learning.
- Training and comparing three classification models.
- Evaluating the models using different performance metrics.
- Looking at the financial indicators that contributed to the selected model's predictions.

## Models Used

I compared the following models:

- Logistic Regression
- Decision Tree
- Random Forest

Logistic Regression was selected because it achieved the highest F1-score on the validation data.

## Project Files

```text
stock-decline-prediction/
│
├── stock_decline_prediction.ipynb
├── README.md
└── data/
    └── financial_dataset.csv
```

## Limitations

The project predicts stock-price declines, not bankruptcy. Some financial values are missing, and some observations contain extreme values. Companies also appear in more than one dataset split, which may affect how well the results generalize to completely new companies.

The results are useful for exploring possible patterns, but the model should not be treated as a tool for making financial decisions.

## Tools Used

- Python
- Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Hugging Face Datasets
