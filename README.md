# bitcoin-rainbow-powerlaw-growth

A peak-calibrated Bitcoin valuation model based on long-term logarithmic power-law growth.

The framework models Bitcoin as a long-duration adoption asset governed by scale-invariant growth dynamics rather than short-term speculative cycles.

This project builds a Bitcoin Rainbow Chart using:

- Genesis block time reference (Jan 3, 2009)
- Log-log power law regression
- Early-cycle fitting (pre-2016)
- Historical cycle peak calibration (2013, 2017, 2021)
- Dynamic lower bound from full historical deviations
- 10 logarithmic valuation bands
- Log-scale visualization

---

## Data Source

Daily BTC/USD price data is pulled directly from Stooq.
No local CSV files are required.


## Model Logic

The model approximates long-term Bitcoin price dynamics using a power-law regression:

    log P(t) = a + b log t

which implies:

    P(t) = C * t^b

where:

- \( t \) = days since Genesis (Jan 3, 2009)  
- \( a, b \) = regression coefficients fitted on early cycle data  
- Upper bands are calibrated using historical cycle peaks (2013, 2017, 2021)  
- The lower bound is derived from the maximum historical negative log-deviation from trend  

10 logarithmic valuation bands are constructed between these extremes.

---

## Example Code Snippet

```python
# Create 10 logarithmic valuation bands
offsets = np.linspace(lower_offset, upper_offset, 10)

bands = []
for off in offsets:
    band = np.exp(trend_log + off)
    bands.append(band)

# Plot bands
for band, label in zip(bands[::-1], labels):
    ax.plot(df["open_time"], band, linewidth=1, label=label)
```

---

## How to Run

### 1. Install dependencies

```bash
pip install pandas numpy matplotlib
```

### 2. Run the script

```bash
jupyter notebook bitcoin_rainbow_powerlaw_growth.ipynb
```

---
## Project Structure

```
bitcoin-rainbow-powerlaw-growth/
│
├── bitcoin_rainbow_powerlaw_growth.ipynb
├── bitcoin_rainbow_chart.png
├── requirements.txt
└── README.md
```

---
## Disclaimer

This project is for research and educational purposes only.
It does not constitute financial advice.
