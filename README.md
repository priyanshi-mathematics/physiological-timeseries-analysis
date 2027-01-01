# Physiological Time-Series Analysis

A research-oriented Python project exploring simulated physiological time-series data, missing observations, multivariate relationships, and an assumed causal system.

## Project Overview

This project demonstrates introductory techniques for analysing physiological variables such as heart rate, activity level, and oxygen demand using simulated data.

**Note:** All observations are artificially generated. No real patient data is used.

## Experiments

### 1. Missing Data Analysis
- Generated simulated heart-rate time-series data.
- Introduced missing observations.
- Applied linear interpolation to handle missing values.
- Evaluated interpolation using Mean Absolute Error (MAE) and Root Mean Squared Error (RMSE).
- Visualised the original and interpolated time series.

### 2. Multivariate Time-Series Analysis
- Simulated activity level and heart-rate observations.
- Explored relationships through visualisation and correlation analysis.
- Applied simple linear regression.
- Obtained an estimated coefficient of approximately 3.7135 and an R² of approximately 0.7611 on the simulated dataset.

### 3. Simulated Causal System
- Constructed an assumed system: Activity → Heart Rate → Oxygen Demand.
- Examined relationships using correlation analysis and multiple linear regression.
- Explored a simulated intervention that increased activity while holding the noise terms fixed.
- Under the assumed equations, this intervention produces an expected heart-rate increase of 8 units and an oxygen-demand increase of 4 units.

These results demonstrate the behaviour of the simulated system, not empirically established causal effects.

## Tools and Technologies
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab
- GitHub

## Limitations
- All data are simulated.
- The causal structure is assumed and built into the data-generating process.
- Correlation and regression alone cannot establish causality.
- This is an introductory educational project, not a validated clinical model.

## Future Work
- Explore formal causal inference methods.
- Investigate more realistic missing-data mechanisms and sensor noise.
- Extend the analysis to suitable real-world longitudinal datasets.

## Author
Priyanshi Saini
