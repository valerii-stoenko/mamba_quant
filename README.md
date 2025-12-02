# Mamba Quant: Equity Factor Research and Portfolio Optimization Framework

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Status](https://img.shields.io/badge/Status-Research-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

Полноценный quantitative-pipeline для построения, тестирования и оптимизации equity-портфелей на российском рынке. 
Содержит: загрузку данных, факторную инженерию, ковариационное моделирование, mean–variance оптимизацию, Monte Carlo риск-моделирование.

-------------------------------------------------------------------------------

## Requirements

pip install -r requirements.txt

-------------------------------------------------------------------------------

## Pipeline Overview

Raw OHLCV
 → Price Matrices
 → Log Returns
 → Factors
 → Alpha Score (μ)
 → Covariance Matrix (Σ)
 → Portfolio Optimization
 → Weights
 → Monte Carlo Simulation

-------------------------------------------------------------------------------

## Key Formulas

Mean–variance objective:
    max_w: μᵀw − λ · wᵀΣw

Portfolio variance:
    σ² = wᵀΣw

Sharpe ratio:
    Sharpe = E[r] / σ

Beta:
    β = cov(r_asset, r_market) / var(r_market)

-------------------------------------------------------------------------------

## Features

Factor Engineering:
    Momentum (multi-horizon), Low Volatility, Low Beta, Liquidity (20-day turnover).
    Все факторы стандартизируются (z-score) и агрегируются в composite alpha.

Expected Returns (μ):
    Composite alpha используется как proxy ожидаемой доходности.

Risk Model (Σ):
    Историческая ковариационная матрица с optional diagonal shrinkage.

Portfolio Optimization:
    Классический mean–variance подход с ограничениями по весам.
    Результаты:
        data/processed/optimized_weights_simple.csv
        data/processed/optimized_weights_target_vol.csv

Manual Portfolio Analytics:
    Annualized return, volatility, Sharpe ratio.

Monte Carlo Simulation:
    Многомерная нормальная модель, тысячи симуляций.
    Метрики: expected return, volatility, P(r ≥ 30%), VaR(5%), CVaR(5%).

-------------------------------------------------------------------------------

## Example Outputs

Historical portfolio:
    Return ≈ 31%
    Volatility ≈ 40%
    Sharpe ≈ 0.78

Monte Carlo simulation:
    Expected return ≈ 10%
    Volatility ≈ 20%
    P(r ≥ 30%) ≈ 15%
    VaR(5%) ≈ −19%
    CVaR(5%) ≈ −25%

-------------------------------------------------------------------------------

## Quickstart

pip install -r requirements.txt

Run notebooks in order:
    01_fundamental_analysis.ipynb
    02_download_ohlcv.ipynb
    03_build_price_matrices.ipynb
    04_portfolio_optimization.ipynb

-------------------------------------------------------------------------------

## Data Locations

data/raw/ohlcv/    — raw OHLCV  
data/processed/    — matrices, returns, optimized weights  
data/universe/     — custom universes  

-------------------------------------------------------------------------------

## Roadmap

[ ] Black–Litterman model  
[ ] Transaction cost model  
[ ] Block-bootstrap simulation  
[ ] Risk-parity and factor-neutral constraints  
[ ] API for automated rebalancing
