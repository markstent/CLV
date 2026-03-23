# Customer Lifetime Value (CLV) Analysis

End-to-end Customer Lifetime Value analysis notebook built as a learning resource. Uses real transactional data from a UK online retailer (2009-2011) to walk through CLV calculation methods, from simple formula-based approaches to industry-standard probabilistic models.

## What's Covered

| Section | Description |
|---------|-------------|
| **Data Cleaning** | Handling cancellations, missing IDs, invalid values, and why each step matters for CLV accuracy |
| **Exploratory Analysis** | Revenue trends, purchase frequency distributions, spend patterns, geographic concentration |
| **RFM Segmentation** | Recency, Frequency, Monetary scoring with quartile-based customer segments |
| **Simple CLV** | The AOV x Frequency x Lifespan formula - aggregate and per-customer, with its limitations |
| **Probabilistic CLV** | BG/NBD model (purchase prediction) + Gamma-Gamma model (monetary prediction) |
| **Business Insights** | CLV-based segmentation by value and churn risk, at-risk customer identification |

## Key Visualisations

- Monthly revenue trends with seasonality
- Purchase frequency and spend distributions
- RFM heatmaps and segment breakdowns
- BG/NBD frequency/recency matrices
- Probability alive distributions
- Predicted vs actual monetary value
- CLV vs churn risk segmentation scatter
- At-risk high-value customer identification

## Dataset

[Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) from the UCI Machine Learning Repository.

~1M transactional records from a UK-based online retailer covering December 2009 to December 2011. Each row represents a line item from an invoice.

| Column | Description |
|--------|-------------|
| Invoice | Invoice number (prefix 'C' = cancellation) |
| StockCode | Product code |
| Description | Product name |
| Quantity | Units purchased |
| InvoiceDate | Date and time of transaction |
| Price | Unit price in GBP |
| Customer ID | Unique customer identifier |
| Country | Customer country |

**Note:** The dataset is not included in this repository due to its size (~45MB). Download it from the UCI link above and place `online_retail_II.xlsx` in the project root.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook clv_analysis.ipynb
```

## Methods

### Simple CLV

```
CLV = Average Order Value x Annual Purchase Frequency x Customer Lifespan
```

Straightforward but treats all customers as equally active. Useful as a baseline.

### Probabilistic CLV (BG/NBD + Gamma-Gamma)

The BG/NBD model estimates future purchase counts by modelling two processes: a customer's individual purchase rate, and the probability they've permanently stopped buying. The Gamma-Gamma model estimates expected monetary value per transaction. Combined, they produce per-customer CLV predictions that account for churn risk.

```
Probabilistic CLV = E[future purchases] x E[average spend per purchase]
```

Built with the [lifetimes](https://github.com/CamDavidsonPilon/lifetimes) library.

## References

- Fader, Hardie & Lee (2005) - "Counting Your Customers the Easy Way" (BG/NBD model)
- Fader & Hardie (2013) - "The Gamma-Gamma Model of Monetary Value"

## License

This project is for educational purposes. The dataset is provided by the UCI Machine Learning Repository under their [citation policy](https://archive.ics.uci.edu/dataset/502/online+retail+ii).
