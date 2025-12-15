# Dublin Bikes Availability Prediction 🚲

## Overview
This project analyses historical Dublin Bikes data to predict bike availability levels across stations and time. The goal is to understand usage patterns, peak demand periods, and key drivers of bike availability, and to build machine learning models that classify station availability into actionable categories.

The project follows an end-to-end data analytics workflow including exploratory data analysis, feature engineering, supervised learning, unsupervised clustering, and model explainability.

---

## Problem Statement
Dublin Bikes users often experience:
- No bikes available at a station
- No empty docks to return bikes

From an operational perspective, this leads to inefficient redistribution. This project aims to predict availability status (LOW / MEDIUM / HIGH) and identify temporal and station-level patterns to support smarter rebalancing strategies.

---

## Dataset
- Source: Smart Dublin – Dublin Bikes Historical Data
- Time Period: February 2024
- Records: 158,574 observations
- Stations: 117
- Features: 11 attributes (capacity, availability, location, timestamps)
- Data Quality: No missing values

---

## Feature Engineering
Derived features include:
- Hour of day
- Day of week
- Availability ratios

Availability classes:
- LOW: 0–11 bikes (high demand)
- MEDIUM: 12–21 bikes (balanced)
- HIGH: 22–40 bikes (low demand)

Class distribution is balanced, ensuring reliable model training.

---

## Exploratory Data Analysis (EDA)
Key findings:
- Most observations fall between 0–15 available bikes
- Clear morning (7–9 AM) and evening (5–7 PM) demand peaks
- Weekends show higher availability than weekdays
- Heatmaps reveal strong cyclical hourly and weekly patterns

These insights motivated the inclusion of temporal features in the models.

---

## Machine Learning Models
Task: Multi-class classification (LOW / MEDIUM / HIGH)

Models implemented:
1. Neural Network (MLP Classifier)
   - Accuracy: 85.2%

2. Random Forest Classifier
   - Accuracy: 86.1%
   - Most stable and best-performing model

3. K-Means Clustering (Unsupervised)
   - Identified three station groups:
     - Downtown hubs
     - Neighbourhood stations
     - Peripheral stations

---

## Model Evaluation
| Model | Accuracy | F1-Score |
|------|---------|----------|
| Random Forest | 86.1% | 86.1% |
| Neural Network | 85.2% | 84.9% |
| Baseline (Random) | 33.3% | 33.3% |

Random Forest was selected due to higher accuracy, stability, and faster inference.

---

## Explainability
Feature importance analysis using:
- Permutation Importance
- Gini Importance

Key drivers:
1. Available Bikes
2. Hour of Day
3. Station Capacity
4. Day of Week

Time-based features contribute more than geographic location.

---

## Practical Insights
- Best rebalancing window: late night / early morning
- Time and current bike count dominate predictions
- Station clusters require different operational strategies

---

## Tech Stack
- Python
- Pandas, NumPy
- Scikit-Learn
- Matplotlib, Seaborn
- Jupyter Notebook

---

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook
```

Open:
```
Dublin-Bikes-Availabilty-Prediction-CA-Project.ipynb
```

---

## Limitations
- Single-month dataset
- No weather or event data
- No future-time forecasting

---

## Future Work
- Integrate weather and event data
- Multi-step forecasting
- API or dashboard deployment
- Cluster-specific models

