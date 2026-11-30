# Comparative Analysis of Predictive Models for EUR/USD Forecasting

A collaborative time-series forecasting project evaluating statistical, state-space, and machine learning models on weekly **EUR/USD** exchange rate movements.

## Overview

Developed as a group project, this work compares how distinct modeling approaches capture weekly currency dynamics and macroeconomic relationships:

- **ARIMA:** Classical statistical time-series modeling following the Box-Jenkins workflow (stationarity testing, differencing, ACF/PACF inspection, order selection, and residual diagnostics).
- **Kalman Filter:** State-space dynamic linear regression with a time-varying state vector (`level` and `beta`), modeling sensitivity to the US–German interest rate differential motivated by Uncovered Interest Rate Parity (UIP).
- **Random Forest:** Tree-based ensemble learning for capturing non-linear relationships across engineered features.
- **LSTM:** Deep learning time-series model trained on sequences of macroeconomic drivers and technical indicators to capture temporal patterns.





