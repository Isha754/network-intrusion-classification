# Finding the Threat: Network Intrusion Classification

Analyzing network session data to identify behavioral predictors of intrusion attempts, as a step toward a full classification pipeline.

## Overview

This project works with the [Cybersecurity Intrusion Detection Dataset](https://www.kaggle.com/datasets/dnkumars/cybersecurity-intrusion-detection-dataset) (Kaggle), which contains 9,537 network session records labeled as normal traffic or a detected intrusion attempt.

**Target variable:** `attack_detected` (1 = intrusion, 0 = normal)
**Class balance:** 55.3% normal / 44.7% intrusion

## What's been done so far

- **Data cleaning:** handled missing values (median/mode imputation), checked and removed duplicate sessions, treated outliers using the IQR (Winsorization) method
- **Encoding:** label-encoded categorical features (`protocol_type`, `encryption_used`, `browser_type`)
- **Exploratory analysis:** correlation heatmap, class distribution plots, boxplots of top features by attack status, and attack-rate breakdowns by categorical feature

## Key findings

- `failed_logins` (r = 0.364) and `login_attempts` (r = 0.277) are the strongest correlates of an intrusion — pointing toward brute-force-style behavior rather than traffic-level anomalies
- Features initially hypothesized to matter — `network_packet_size` and `unusual_time_access` — turned out to have near-zero correlation with the target (r = -0.007 and r = 0.009), ruling them out as useful signals
- `protocol_type` and `encryption_used` showed almost identical attack rates (44–46%) across every category, suggesting connection type alone doesn't characterize intrusions in this dataset

## Tech stack

Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn

## Status / Next steps

EDA and preprocessing are complete. Next phase: train and evaluate classification models (e.g. Random Forest, Logistic Regression) on the cleaned dataset using the features identified above, and report accuracy/precision/recall on a held-out test split.

## Author

Isha Minocha
