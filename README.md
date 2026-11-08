# ADA---Nonlinear-Pass-Through-of-Hydrocarbon-Shocks

Nonlinear Pass-Through of Hydrocarbon Shocks

​This repository contains the code, data, paper, and presentation video for my UNIL Advanced Data Analytics (Fall 2026) final project. The project investigates how global energy supply shocks (Brent Crude) asymmetrically impact safe-haven currency stress (CHF/USD).
  
​Standard linear macroeconomic models often assume symmetric pass-through, but this project tests that assumption by comparing traditional ensemble baselines against deep sequence models and unsupervised clustering.
  
​Tech Stack & Methods:
​Data Pipeline: yfinance (Futures) and FRED API (Macroeconomic indicators), handling asynchronous market holidays.
  
​Baseline Models: Decision Trees, Random Forests, and AdaBoost.
  
​Deep Learning: Long Short-Term Memory (LSTM) networks for 30-day trailing sequence modeling.
  
​Unsupervised Learning: Gaussian Mixture Models (GMM) via Expectation-Maximization to identify latent high-volatility market regimes.
  