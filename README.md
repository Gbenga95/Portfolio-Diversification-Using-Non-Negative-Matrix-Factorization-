# 📊 Portfolio Diversification Using Non-Negative Matrix Factorization (NMF)

## 🧠 Project Overview

This project explores the use of **Non-Negative Matrix Factorization (NMF)** to uncover hidden structures (latent factors) in financial markets and apply them to portfolio diversification.

Instead of relying on traditional sector-based diversification, this approach identifies **underlying statistical relationships between assets** using correlation and factor decomposition.

---

## 📌 Objective

- Collect historical stock data for major US equities
- Compute daily returns and correlation structure
- Apply NMF to extract latent market factors
- Identify top contributing assets for each factor
- Interpret factors for diversification insights

---

## 📊 Assets Used

The following stocks were analyzed:

- AAPL (Apple)
- MSFT (Microsoft)
- GOOG (Alphabet/Google)
- AMZN (Amazon)
- TSLA (Tesla)
- META (Meta Platforms)
- JPM (JPMorgan Chase)

Data was sourced using the **Yahoo Finance API** via `yfinance`.

---

## ⚙️ Methodology

### 1. Data Collection
Historical closing prices were downloaded using `yfinance`.

### 2. Data Transformation
- Converted price data into **daily percentage returns**
- Removed missing values
- Constructed a return matrix

### 3. Correlation Analysis
A correlation matrix was computed to measure relationships between assets.

### 4. Factor Extraction (NMF)
Applied **Non-Negative Matrix Factorization (NMF)** to the correlation matrix:

- Extracted 5 latent factors
- Derived asset loadings for each factor

### 5. Interpretation
For each factor, the top 3 contributing assets were identified to interpret economic meaning.

---

## 📈 Key Steps in Code

```python
# Download data
data = yf.download(tickers, start='2025-01-01', end='2026-01-01')['Close']

# Compute returns
returns_df = data.pct_change().dropna()

# Correlation matrix
correlation_matrix = returns_df.corr()

# Apply NMF
model = NMF(n_components=5, init='random', random_state=0)
W = model.fit_transform(correlation_matrix)

# Convert to DataFrame
W_df = pd.DataFrame(W, index=returns_df.columns)

# Top contributing assets per factor