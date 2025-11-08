# JPMorgan Chase Stock Analysis (2000–2024)

## 📌 Purpose of the Project

This project performs a **quantitative and time-series analysis** of **JPMorgan Chase & Co. (JPM)** stock performance from **January 2000 to November 2024**.  
The goal is to uncover actionable insights on price behavior, volatility, trading-volume dynamics, and technical indicators relevant to investors, analysts, and quantitative researchers.

**Objectives**
- Measure **long-term performance** using CAGR and risk-adjusted returns.  
- Evaluate **annual and rolling returns** to identify cyclical patterns.  
- Quantify **volatility, drawdowns, and Value-at-Risk (VaR)**.  
- Examine **volume–price relationships** and **technical momentum** signals.  
- Generate **visual analytics and PDF reports** for reproducible insight.

---

## 📁 Folder Structure
```
JPMorgan-Chase-Stock-Analysis/
│
├── 📂 data/
│   └── JPMorgan_Chase_Combined_2000_2024.csv
│
├── 📂 notebooks/
│   └── JPM_Analysis.ipynb
│
├── 📂 images/
│   ├── q1_price.png
│   ├── q2_annual_returns.png
│   ├── q3_volatility.png
│   ├── q4_vol_vs_absret.png
│   ├── q5_monthly.png
│   ├── q6_smas.png
│   ├── q7_drawdown.png
│   ├── q9_rolling_1y.png
│
├── 📂 reports/
│   ├── JPM_Stakeholder_Report.pdf
│   ├── JPM_Analytical_Interpretation_Report.pdf
│
├── README.md
├── .gitignore
```

---

## 📸 Project Preview

| Metric | Visualization |
|---------|----------------|
| **Long-Term Price Trend (2000–2024)** | ![Price Chart](images/q1_price.png) |
| **Annual Returns Distribution** | ![Annual Returns](images/q2_annual_returns.png) |
| **Rolling Volatility (20-Day)** | ![Volatility](images/q3_volatility.png) |
| **Volume–Price Relationship** | ![Volume vs Abs Return](images/q4_vol_vs_absret.png) |
| **Seasonal Monthly Returns** | ![Monthly](images/q5_monthly.png) |
| **Moving-Average Crossovers (SMA 50 vs 200)** | ![SMA Cross](images/q6_smas.png) |
| **Drawdown Curve** | ![Drawdown](images/q7_drawdown.png) |
| **Rolling 1-Year Return** | ![Rolling Return](images/q9_rolling_1y.png) |

---

## 📌 Steps to Use This Project
1. Clone the repository  
   ```bash
   git clone https://github.com/your-username/JPMorgan-Chase-Stock-Analysis.git
   ```
2. Navigate to the directory  
   ```bash
   cd JPMorgan-Chase-Stock-Analysis
   ```
3. Open **`JPM_Analysis.ipynb`** in Jupyter Notebook or Google Colab.  
4. Run all cells to reproduce charts and metrics.  
5. Open the **PDF reports** for interpreted results.

---

## 🔍 Analysis Performed
1. **CAGR (2000–2024)** – Evaluated long-term compound growth.  
2. **Annual Return Distribution** – Tracked bull/bear cycles and crisis years (2008, 2020).  
3. **Rolling Volatility (20 Days)** – Captured short-term risk clustering.  
4. **Volume–Price Correlation** – Quantified liquidity–volatility linkage.  
5. **Seasonality Patterns** – Identified recurring performance by calendar month.  
6. **Technical Momentum (SMA 50 vs 200)** – Marked bullish/bearish regime transitions.  
7. **Risk Metrics (Sharpe, Max Drawdown, VaR)** – Quantified risk-adjusted efficiency.  
8. **High-Volume Events** – Mapped spikes around earnings/macroeconomic news.  
9. **Rolling 1-Year Return** – Illustrated recovery cycles and momentum phases.  
10. **Yearly Summary Table** – Aggregated yearly return, volatility, and volume.

---

## 📊 Key Results & Insights

| Category | Insight |
|-----------|----------|
| **CAGR (2000–2024)** | ≈ 8–9 % annualized growth with robust post-crisis recovery. |
| **Volatility Behavior** | Spikes coincide with 2008 & 2020 stress periods. |
| **Volume–Price Dynamics** | Positive correlation confirms liquidity-driven volatility. |
| **Momentum Signals** | Golden Cross → bullish shifts; Death Cross → downturns. |
| **Seasonality** | April & November historically show higher returns. |
| **Risk Metrics** | Max Drawdown ≈ –48 %; VaR (95 %) ≈ –2.9 %; Sharpe ≈ 0.65. |
| **Long-Term Trend** | Persistent upward trajectory reflects resilient fundamentals. |

---

## 💡 Technical Interpretations
1. **Volatility Clustering** – Confirms time-dependent risk, supporting GARCH modeling.  
2. **Liquidity Impact** – Volume spikes predict return dispersion; suitable for micro-alpha research.  
3. **Trend Regimes** – SMA crossovers serve as tactical trading signals.  
4. **Drawdown Analysis** – Depths align with macro regime shifts and policy cycles.  
5. **Rolling Returns** – Reveal mean-reverting yet momentum-sensitive dynamics.

---

## 🧰 Technologies Used
- **Python:** Pandas, NumPy, Matplotlib, ReportLab  
- **Stats & Finance:** CAGR, Sharpe Ratio, VaR, Volatility, Drawdown Metrics  
- **Visualization:** Line, Bar, Scatter, SMA Overlays  
- **Environment:** Google Colab / Jupyter Notebook  
- **Data Source:** Yahoo Finance daily prices for JPMorgan (2000–2024)

---

## 📈 Business & Analytical Value
This study enables:
- Deep insight into **risk–return trade-offs** for large-cap financial equities.  
- Data-driven **portfolio management** and **risk modeling**.  
- Quantitative support for **liquidity- and momentum-based strategies**.  
- Automated, reproducible workflows for **financial analytics pipelines**.

---

## 📄 Reports

| File | Description |
|------|--------------|
| `JPM_Stakeholder_Report.pdf` | Concise executive summary with visual insights. |
| `JPM_Analytical_Interpretation_Report.pdf` | Full technical report with detailed metrics and interpretations. |
