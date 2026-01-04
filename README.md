# Threshold-Based Time Series Sensor Data Anomalies

![Anomaly dashboard](reports/dashboard.png)

## Overview

This project demonstrates **unsupervised, statistical anomaly detection** on raw time-series sensor data, without using machine learning or labeled examples. The goal is to replicate how real-world monitoring systems operate when:

- Labeled anomalies are unavailable  
- Models cannot be trained or maintained  
- Explainability and robustness are critical  

Using only robust statistics and domain-aware rules, the system detects, classifies, and visualizes multiple types of anomalies over time.

---

## Key Features

- No machine learning, no training phase  
- Works directly on raw time-series sensor signals  
- Detects multiple anomaly types (not just spikes)  
- Context-aware baselines:
  - Time of day  
  - Weekend vs weekday  
  - Temperature regimes  
- Clear reason codes for each anomaly  
- Monitoring-style dashboard visualization  
- Exportable anomaly table for downstream use  

---

## Dataset

**Metro Interstate Traffic Volume Dataset**

- Hourly traffic volume measurements with associated weather data  
- Timestamped sensor-like signal (`traffic_volume`)  
- Environmental context:
  - Temperature  
  - Rain  
  - Snow  
  - Cloud coverage  
- Long historical span with seasonality and regime changes  

This dataset is treated as **raw telemetry**, similar to industrial sensor streams.

---

## Anomaly Types Detected

### 1. Point Anomalies (Spikes / Drops)

Detects sudden, isolated deviations using:

- Rolling median baseline  
- Robust MAD-based residual z-score  

**Typical causes:**

- Sensor glitches  
- Abrupt traffic disruptions  
- Data ingestion errors  

---

### 2. Level Shift Anomalies

Detects sustained changes in the mean level of the signal using:

- Rolling mean comparison  
- Persistence requirements to avoid false positives  

**Typical causes:**

- Structural changes in system behavior  
- Long-term operational changes  

---

### 3. Variance Anomalies

Detects periods of abnormally high volatility using:

- Rolling standard deviation  
- Robust z-scoring  

**Typical causes:**

- Unstable operating conditions  
- Degraded or noisy sensors  

---

### 4. Contextual Anomalies

Detects deviations relative to operating context, using:

- Hour of day  
- Weekday vs weekend  
- Temperature regime  

Each context has its own robust baseline (median) and variability (MAD).

**Typical causes:**

- Abnormal behavior under otherwise normal conditions  
- Context-specific failures  

---

## Combined Anomaly Logic

All anomaly signals are combined into a single monitoring score:

- **Combined score:** maximum of all anomaly scores  
- **Anomaly flag:** any method triggers  
- **Anomaly type:** method with strongest evidence  

This ensures:

- High sensitivity to critical events  
- Interpretable reason codes  
- No black-box decisions  

---

## Monitoring Dashboard

The final output is a **three-panel monitoring dashboard**:

1. **Raw Signal + Baselines**
   - Rolling median baseline  
   - Context-aware median baseline  
   - Detected anomalies highlighted in red  

2. **Combined Anomaly Score**
   - Reference threshold shown  
   - Useful for alert tuning  

3. **Anomaly Type Timeline**
   - Point spike/drop  
   - Level shift  
   - Variance spike  
   - Context outlier  

A sample dashboard image is saved in the `reports/` directory.

---

## Project Structure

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

## How to Run

1. Clone the repository
2. Install dependencies: pip install pandas numpy matplotlib
3. Run notebooks in order:
    -exploration.ipynb

    -point_anomalies.ipynb

    -level_shifts.ipynb

    -variance_anomalies.ipynb

    -contextual_analysis.ipynb

    -combined_dashboard.ipynb

## Why No Machine Learning?

-This design choice is intentional.

-In many production environments:

    -Labeled anomaly data does not exist

    -Models drift and require retraining

    -Explainability is mandatory

    -Monitoring must be stable and auditable

-Statistical methods are often:

    -Easier to deploy

    -Easier to explain

    -More robust under data drift

-This project reflects those constraints.

## Limitations

-Thresholds are rule-based and require tuning

-Contextual grouping may become sparse in rare conditions

-Complex non-linear dependencies are not modeled

-These trade-offs are explicitly accepted in favor of transparency and reliability.

## Possible Extensions

-Adaptive thresholds per context

-Streaming / real-time implementation

-Alert aggregation and severity scoring

-Comparison with ML-based approaches:

    -Isolation Forest

    -Autoencoders

## Author Notes

This project is designed as a monitoring system prototype, not a Kaggle-style model. It emphasizes:

-Signal understanding

-Statistical robustness

-Explainable decisions

-Production-oriented thinking

