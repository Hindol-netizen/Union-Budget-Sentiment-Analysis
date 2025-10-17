# Union Budget Sentiment and Market Reaction Analysis

This project applies **Natural Language Processing (NLP)** to analyze the sentiment of **Indian Union Budget speeches** and examine its relationship with **stock market reactions** (NIFTY returns) using an **event study framework** and a **Difference-in-Differences (DiD)** model.

## Methodology
- Text pre-processing and tokenization  
- Sentiment scoring using NLP techniques (spaCy, Loughran-McDonald lexicon, custom economic conditions) 
- Event window (-3 to +3) around Budget announcement dates  
- Regression (OLS + DiD) to measure market reaction to sentiment  

## Key Insights
- Budget sentiment correlates with short-term market returns.  
- INR-USD exchange rate and VIX used as control variables.  

## Tools
- Python, Pandas, Statsmodels, Matplotlib, nltk  
- Jupyter Notebook  

*(Dataset references excluded for confidentiality.)*
