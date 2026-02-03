# apple-stock-prediction

# (Alpaca)

A simple end-to-end Python project that:
- pulls historical daily bars for **AAPL** from the **Alpaca Market Data API**
- engineers basic technical features (returns, rolling volatility, moving averages)
- trains a **RandomForestRegressor** to predict the **next-day close**
- evaluates performance using **Mean Absolute Error (MAE)**
- plots **actual vs predicted** prices

---

## Features
- Data source: Alpaca historical stock bars (daily timeframe)
- Feature engineering:
  - daily returns
  - 5-day rolling volatility
  - 5/10/20-day moving averages
- Model: `RandomForestRegressor`
- Metric: Mean Absolute Error (MAE)
- Visualization: Matplotlib line plot of actual vs predicted closes
- Next-day forecast using the latest available feature row

---

## Requirements
- Python 3.9+ recommended
- Alpaca Market Data API credentials (API key + secret)

Libraries used:
- pandas, numpy, matplotlib
- scikit-learn
- alpaca-py

---

## Setup

### 1) Create and activate a virtual environment
**macOS/Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell)**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 2) Install dependencies
```bash
pip install -r requirements.txt
```

---

## Environment Variables (IMPORTANT)

**Do not hardcode API keys in your code.**  
Set environment variables instead:

### macOS/Linux
```bash
export ALPACA_API_KEY="YOUR_KEY"
export ALPACA_API_SECRET="YOUR_SECRET"
```

### Windows (PowerShell)
```powershell
setx ALPACA_API_KEY "YOUR_KEY"
setx ALPACA_API_SECRET "YOUR_SECRET"
```

Then update your script to read:
```python
import os
API_KEY = os.getenv("ALPACA_API_KEY")
API_SECRET = os.getenv("ALPACA_API_SECRET")
```

---

## Running the Script
```bash
python main.py
```

Expected output:
- Prints MAE (Mean Absolute Error)
- Displays a chart: Actual vs Predicted prices
- Prints next-day predicted close
