Threshold Based Time Series Sensor Data Anomalies

![Anomaly dashboard](reports/dashboard.png)

# Overview

This project demonstrates unsupervised, statistical anomaly detection on raw time-series sensor data, without using machine learning or labeled examples.

The goal is to replicate how real-world monitoring systems operate when:

labeled anomalies are unavailable,

models cannot be trained or maintained,

explainability and robustness are critical.

Using only robust statistics and domain-aware rules, the system detects, classifies, and visualizes multiple types of anomalies over time.

# Key Features

No machine learning, no training phase

Works directly on raw time-series sensor signals

Detects multiple anomaly types, not just spikes

Context-aware baselines (time-of-day, weekend, temperature)

Clear reason codes for each anomaly

Monitoring-style dashboard visualization

Exportable anomaly table for downstream use

# Dataset

Metro Interstate Traffic Volume Dataset
Hourly traffic volume measurements with associated weather data.

Timestamped sensor-like signal (traffic_volume)

Environmental context (temperature, rain, snow, clouds)

Long historical span with seasonality and regime changes

This dataset is treated as raw telemetry, similar to industrial sensor streams.

# Anomaly Types Detected
1. Point Anomalies (Spikes / Drops)

Detects sudden, isolated deviations using:

rolling median baseline

robust MAD-based residual z-score

Typical causes:

sensor glitches

abrupt traffic disruptions

data ingestion errors

2. Level Shift Anomalies

Detects sustained changes in the mean level of the signal using:

rolling mean comparison

persistence requirements to avoid false positives

Typical causes:

structural changes in system behavior

long-term operational changes

3. Variance Anomalies

Detects periods of abnormally high volatility using:

rolling standard deviation

robust z-scoring

Typical causes:

unstable operating conditions

degraded or noisy sensors

4. Contextual Anomalies

Detects deviations relative to operating context, using:

hour of day

weekday vs weekend

temperature regime

Each context has its own robust baseline (median) and variability (MAD).

# Typical causes:

abnormal behavior under otherwise normal conditions

context-specific failures

Combined Anomaly Logic

All anomaly signals are combined into a single monitoring score:

Combined score = maximum of all anomaly scores

Anomaly flag = any method triggers

Anomaly type = method with strongest evidence

This ensures:

high sensitivity to critical events

interpretable reason codes

no black-box decisions

# Monitoring Dashboard

The final output is a three-panel monitoring dashboard:

Raw signal + baselines

Rolling median baseline

Context-aware median baseline

Detected anomalies highlighted in red

Combined anomaly score

Reference threshold shown

Useful for alert tuning

Anomaly type timeline

Point spike/drop

Level shift

Variance spike

Context outlier

A sample dashboard image is saved in the reports/ directory.

# Project Structure
Time Series Anomalies/
├── data/
│   ├── Metro_Interstate_Traffic_Volume.csv
│   └── anomalies_detected.csv
├── notebook/
│   ├── exploration.ipynb
│   ├── point_anomalies.ipynb
│   ├── level_shifts.ipynb
│   ├── variance_anomalies.ipynb
│   ├── contextual_analysis.ipynb
│   └── combined_dashboard.ipynb
├── reports/
│   └── combined_anomaly_dashboard_2016-01-01_2016-01-15.png
└── README.md

# How to Run

Clone the repository

Install dependencies:

pip install pandas numpy matplotlib


Run notebooks in order:

exploration.ipynb

point_anomalies.ipynb

level_shifts.ipynb

variance_anomalies.ipynb

contextual_analysis.ipynb

combined_dashboard.ipynb

All results are reproducible.

# Why No Machine Learning?

This design choice is intentional.

In many production environments:

labeled anomaly data does not exist,

models drift and require retraining,

explainability is mandatory,

monitoring must be stable and auditable.

Statistical methods are often:

easier to deploy,

easier to explain,

more robust under data drift.

This project reflects those constraints.

# Limitations

Thresholds are rule-based and require tuning

Contextual grouping may become sparse in rare conditions

Complex non-linear dependencies are not modeled

These trade-offs are explicitly accepted in favor of transparency and reliability.

# Possible Extensions

Adaptive thresholds per context

Streaming / real-time implementation

Alert aggregation and severity scoring

Comparison with ML-based approaches (Isolation Forest, Autoencoders)

# Author Notes

This project is designed as a monitoring system prototype, not a Kaggle-style model.

It emphasizes:

signal understanding,

statistical robustness,

explainable decisions,

production-oriented thinking.