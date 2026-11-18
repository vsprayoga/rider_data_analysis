# Rider Data Analysis

## Summary
I tested three methods for detecting faulty sensor readings and found that Isolation Forest caught 91% of simulated faults.

## 1. Problem
What question are you answering, and why does it matter? (2-3 sentences, written for a non-technical reader.)

## 2. Data
- Source: Open-Meteo historical API (link)
- Period: 2015-2024, 5 stations
- Size: ~18,000 daily records
- Limitations: faults in this dataset are simulated, not real

## 3. Method
1. Cleaned missing values and removed duplicate timestamps
2. Injected synthetic drift and stuck readings
3. Compared rolling z-score, IQR, and Isolation Forest

## 4. Key findings
- Finding 1 with a number
- Finding 2 with a number

![Detection results](images/results.png)

## 5. Limitations and next steps
What this analysis cannot tell you, and what you'd do next.

## 6. How to run
pip install -r requirements.txt, then open notebooks/01_cleaning.ipynb

## Tools
Python, pandas, scikit-learn, matplotlib