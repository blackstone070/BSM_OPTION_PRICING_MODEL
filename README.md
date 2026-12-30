# Black-Scholes Options Pricer

A Streamlit app that loads a live option chain from Yahoo Finance, prices contracts with the Black-Scholes-Merton model, and charts the risk.

**[Open the app](https://bsmpricingmodel.streamlit.app)** (it sleeps when idle, so the first visit may need a click to wake it)

## Features

- Call and put prices compared with the market price
- Delta, gamma, theta (per day), vega and rho (per 1% move)
- Implied volatility solved with Brent's method when the market value is missing
- Payoff diagram, volatility skew and implied volatility surface

## Model

```text
Call = S·N(d1) − K·e^(−rT)·N(d2)
Put  = K·e^(−rT)·N(−d2) − S·N(−d1)

d1 = [ln(S/K) + (r + σ²/2)·T] / (σ·√T)
d2 = d1 − σ·√T
```

The model assumes European exercise, constant volatility and no dividends. US stock options are American style, so prices for them are approximate.

## Run it

```bash
git clone https://github.com/blackstone070/BSM_OPTION_PRICING_MODEL.git
cd BSM_OPTION_PRICING_MODEL
pip install -r requirements.txt
streamlit run app.py
```

## Code

| Path | Contents |
|---|---|
| `app.py` | Streamlit interface |
| `bsm/pricer.py` | Prices and Greeks |
| `bsm/iv_solver.py` | Implied volatility solver |
| `data/fetcher.py` | Option chain download |
| `charts/visualisations.py` | Plotly charts |
