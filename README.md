# Trader Behavior Insights Based on Market Sentiment

**Author**: Adarsh Kesharwani  
**Email**: akesherwani900@gmail.com  
**GitHub**: [github.com/Adarshh9](https://github.com/Adarshh9)  
**Portfolio**: [adarshhme.vercel.app](https://adarshhme.vercel.app/)

---

## 🎯 Project Overview

Analysis of the relationship between trader performance on Hyperliquid and Bitcoin market sentiment (Fear & Greed Index) to discover actionable trading patterns.

### Research Questions
1. How does trader performance correlate with market sentiment?
2. What volume and activity patterns emerge across sentiment categories?
3. Do traders adjust position sizes based on market mood?
4. Can we identify profitable trading opportunities from sentiment signals?

### Datasets
- **Bitcoin Fear & Greed Index**: Historical sentiment classifications (Extreme Fear, Fear, Neutral, Greed, Extreme Greed)
- **Hyperliquid Trading Data**: Transaction history with execution prices, sizes, PnL, and timestamps

---

## 📁 Project Structure

```
ds_adarsh_kesharwani/
├── notebook_1.ipynb              # Complete analysis (Google Colab)
├── csv_files/                    # Processed outputs
│   ├── merged_analysis_data.csv
│   ├── performance_by_sentiment.csv
│   ├── risk_analysis_by_sentiment.csv
│   └── top_traders_analysis.csv
├── outputs/                      # Visualizations (300 DPI)
│   ├── sentiment_timeline.png
│   ├── performance_boxplot.png
│   ├── volume_by_sentiment.png
│   ├── correlation_matrix.png
│   ├── win_rate_by_sentiment.png
│   └── risk_return_scatter.png
├── ds_report.pdf                 # Final report
└── README.md                     # This file
```

---

## 🔬 Methodology

**Data Processing**
- Merged Fear & Greed Index with Hyperliquid trading data on date
- Created derived metrics: profit_ratio, is_profitable, large_trade
- Cleaned missing values and validated merge success (100% coverage)

**Analysis Techniques**
- Performance analysis by sentiment category
- Statistical significance testing (ANOVA)
- Correlation analysis between key variables
- Top trader identification and behavior patterns
- Time-series volume analysis

**Visualizations**
- 6 publication-quality charts (300 DPI)
- Sentiment timeline with Fear/Greed zones
- Performance distributions by sentiment
- Volume trends over time
- Win rate comparisons
- Risk vs return analysis

---

## 📊 Key Findings

**Performance by Sentiment**
- **Best Performance**: Extreme Greed (avg PnL: $67.89/trade)
- **Worst Performance**: Neutral (avg PnL: $34.31/trade)
- **Highest Win Rate**: Extreme Greed (46.49%)
- **Statistical Significance**: ANOVA p-value < 0.000001 ✓

**Trading Volume Patterns**
- **Highest Volume**: Fear periods ($483M total)
- **Largest Avg Trade**: Fear ($7,816 per trade)
- **Smallest Avg Trade**: Extreme Greed ($3,112 per trade)

**Risk Behavior**
- Traders use larger position sizes during Fear (inverse of expectations)
- More frequent large trades (>75th percentile) during Fear (27.1%) and Extreme Fear (27.0%)
- Contrarian opportunities emerge during extreme sentiment periods

---

## 💡 Trading Strategy Recommendations

1. **Contrarian Approach**: Take positions opposite to extreme sentiment (< 25 or > 75 on index)
2. **Position Sizing**: Reduce trade sizes during Fear periods to manage risk
3. **Volume Signals**: Monitor volume spikes as potential reversal indicators
4. **Win Rate Focus**: Extreme Greed periods show highest probability of profitable trades
5. **Risk-Adjusted Returns**: Account for position sizes when evaluating performance

---

## 🚀 How to Run

### Prerequisites
- Python 3.8+
- Google Colab (recommended)
- Datasets: `fear_greed_index.csv`, `historical_data.csv`

### Instructions
1. Open `notebook_1.ipynb` in [Google Colab](https://colab.research.google.com/drive/1T-o-zx-RRzuY76TlFeUBzGDLPksxPcxx?usp=sharing)
2. Upload both CSV files
3. Run all cells sequentially
4. Outputs save automatically to `csv_files/` and `outputs/`

### Local Execution
```bash
pip install pandas numpy matplotlib seaborn scipy
mkdir -p csv_files outputs
jupyter notebook notebook_1.ipynb
```

---

## 📈 Visualizations

All visualizations are high-resolution (300 DPI) and saved in `outputs/`:

1. **sentiment_timeline.png**: Fear & Greed Index evolution with zones
2. **performance_boxplot.png**: PnL distribution by sentiment
3. **volume_by_sentiment.png**: Daily volume trends
4. **correlation_matrix.png**: Variable relationships
5. **win_rate_by_sentiment.png**: Success rates comparison
6. **risk_return_scatter.png**: Average trade size vs profit ratio

---

## 🛠️ Technical Stack

- **Data**: pandas, numpy
- **Statistics**: scipy.stats
- **Visualization**: matplotlib, seaborn
- **Environment**: Google Colab / Jupyter

---

## 📧 Contact

**Adarsh Kesharwani**  
📧 akesherwani900@gmail.com  
💻 [github.com/Adarshh9](https://github.com/Adarshh9)  
🌐 [adarshhme.vercel.app](https://adarshhme.vercel.app/)

---

**Last Updated**: October 28, 2025  
**Status**: ✅ Complete and Ready for Submission
