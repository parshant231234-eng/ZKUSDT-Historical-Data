# ZKUSDT 1-Minute Historical Kline Dataset

An institutional-grade, open-source archive of cleaned, standardized, and validated **1-minute intraday historical kline data** for **ZKUSDT** (Binance Spot).

---

## 📊 Dataset Specifications
- **Symbol:** `ZKUSDT`
- **Market:** Binance Spot
- **Timeframe:** 1 Minute (`1m`)
- **Total Months:** `31` months
- **Total Candles:** `1,295,400` 1-minute candles
- **Historical Range:** `2024-06-17 10:00:00` to `2026-12-05 23:59:00` (UTC)
- **Schema:** `timestamp, datetime_utc, open, high, low, close, volume, quote_volume, trade_count, taker_buy_volume, taker_buy_quote_volume`

---

## 🏛️ Directory Hierarchy
```text
ZKUSDT-Historical-Data/
├── README.md
└── 1m/
    └── <YYYY>/
        └── <MM>/
            └── ZKUSDT_1m_<YYYY-MM>.csv
```

---

## ⚡ 1-Line Pandas Stream Loader
Load any month directly from GitHub's raw CDN without cloning the repository:

```python
import pandas as pd

url = "https://raw.githubusercontent.com/parshant231234-eng/ZKUSDT-Historical-Data/main/1m/2026/12/ZKUSDT_1m_2026-12.csv"
df = pd.read_csv(url)
print(df.head())
```
