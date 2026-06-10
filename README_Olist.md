# Olist E-Commerce Analysis
### Exploring Revenue, Delivery Performance, and Customer Satisfaction

An end-to-end SQL + Python analysis of 100k+ real Brazilian e-commerce transactions from the Olist platform (2016–2018).

---

## Overview

This project analyses the Olist e-commerce dataset to answer key business questions around revenue growth, delivery performance, and customer satisfaction. All data is queried using **SQL via SQLite**, with **Python** used for visualisation.

---

## Analyses

| # | Question | Key Finding |
|---|----------|-------------|
| 1 | How did revenue evolve over time? | ~20x growth from 2016 to 2018, with a Black Friday spike in Nov 2017 |
| 2 | Which product categories drive the most revenue? | Bed & Bath and Beauty & Health are the top earners |
| 3 | How does delivery time vary by state? | São Paulo (8.8 days) vs Roraima (29.4 days) — a 3x gap |
| 4 | Which states have the highest late delivery rates? | Northeast states (AL, MA, PI) have the worst on-time performance |
| 5 | Does delivery time affect review scores? | Clear negative relationship — longer deliveries → lower scores |
| 6 | What payment methods do customers use? | Credit card dominates at 73.9% |

---

## Repository Structure

```
├── Olist.ipynb        # Full analysis notebook
├── README.md          # This file
└── data/              # Dataset files (not included — see below)
```

---

## Dataset

Data comes from the **Olist Brazilian E-Commerce Public Dataset**, available for free on Kaggle:
[https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

> Download the CSV files and place them in a `data/` folder next to the notebook to reproduce the analysis.

---

## Requirements

```bash
pip install pandas matplotlib seaborn
```

SQLite is included in Python's standard library — no additional installation needed.

---

## Author

**Iliana Fargettas**  
MSc Data Science, Wageningen University & Research  
[LinkedIn](https://linkedin.com/in/iliana-fargettas-634a002a7)
