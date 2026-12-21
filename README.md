# Financial Portfolio Analysis and Principal Component Analysis

## Overview

This project applies linear algebra, statistical analysis, and Principal Component Analysis (PCA) to evaluate the relationships between seven publicly traded equities.

The objective is to examine how individual stock returns, volatility, and correlations influence portfolio risk and diversification, while identifying the principal components responsible for the majority of variation in stock returns.

## Key Results

| Metric | Result |
|---|---:|
| Stocks Analyzed | 7 |
| Trading Days | 20 |
| Average Daily Portfolio Return | 0.0212% |
| Daily Portfolio Volatility | 0.8261% |
| Variance Explained by PC1 | 46.58% |
| Variance Explained by PC2 | 23.66% |
| Cumulative Variance Explained by First Two Components | 70.24% |
| Cumulative Variance Explained by First Three Components | 83.45% |

The equally weighted portfolio exhibited lower daily volatility than every individual stock in the sample.

## Technologies Used

- Python
- NumPy
- pandas
- Matplotlib
- Seaborn
- Jupyter Notebook
- openpyxl

## Dataset

The dataset contains daily opening and closing prices for seven equities over 20 trading days, from September 4 through October 2, 2026.

| Ticker | Company |
|---|---|
| AAPL | Apple |
| MSFT | Microsoft |
| LITE | Lumentum Holdings |
| WMT | Walmart |
| XOM | Exxon Mobil |
| SPCX | SpaceX |
| MP | MP Materials |

Daily returns were calculated using opening and closing prices, excluding overnight price changes.

The original dataset is not included due to data redistribution restrictions. Instructions for recreating the dataset are provided in the How to Run section.

## Methodology

### 1. Daily Return Calculation

Daily stock returns were calculated using the following formula:

<img width="187" height="52" alt="image" src="https://github.com/user-attachments/assets/a0c9aa3e-1cc5-4d6d-a12a-650a0b30866d" />

### 2. Covariance and Correlation Analysis

The return matrix was centered by subtracting the mean return of each stock.

The sample covariance matrix was calculated as:

<img width="97" height="38" alt="image" src="https://github.com/user-attachments/assets/da3edc32-b275-4152-95df-bd6580288049" />

The correlation matrix was obtained by standardizing the covariance matrix using individual stock volatilities.

<img width="152" height="31" alt="image" src="https://github.com/user-attachments/assets/c8e5141a-aa16-462b-be02-a42227b8c053" />

### 3. Portfolio Risk Analysis

An equally weighted portfolio was constructed with each stock assigned a weight of 1/7.

Portfolio variance was calculated using:

<img width="124" height="36" alt="image" src="https://github.com/user-attachments/assets/5eaee636-6b09-4f64-af01-bf7d1a303603" />

### 4. Principal Component Analysis

PCA was implemented through eigenvalue decomposition of the covariance matrix using NumPy.

Eigenvalues and eigenvectors were sorted in descending order to identify the directions of greatest variation in stock returns.

The explained variance ratio was calculated as:

<img width="165" height="40" alt="image" src="https://github.com/user-attachments/assets/8b56898a-3cff-40f4-8758-fb3b3fea8b06" />

## Visualizations

### Correlation Matrix

![Correlation Heatmap](correlation-heatmap.png)

AAPL and MSFT exhibited the strongest positive correlation at approximately 0.4409, while MSFT and LITE exhibited the strongest negative correlation at approximately -0.3443.

### Explained Variance by Principal Component

![Explained Variance](explained-variance.png)

The first principal component accounted for approximately 46.58% of total variance, followed by the second component at 23.66%.

### Cumulative Explained Variance

![Cumulative Explained Variance](cumulative-explained-variance.png)

The first three principal components explained approximately 83.45% of total variance, demonstrating the potential for dimensionality reduction within the dataset.

## Key Findings

- LITE exhibited the highest average daily return and volatility among the seven equities.
- The equally weighted portfolio achieved lower volatility than any individual stock in the sample.
- Negative and weak correlations contributed to portfolio diversification.
- The first two principal components explained 70.24% of total variance.
- Three principal components captured over 83% of total variance across seven original variables.

## Limitations

- The analysis is limited to a sample of 20 trading days.
- Daily returns exclude overnight price movements.
- Portfolio weights are fixed and equally distributed.
- Historical relationships may change under different market conditions.
- The analysis does not account for transaction costs or taxes.

## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/hamleypacheco/financial-portfolio-pca.git
cd financial-portfolio-pca
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Prepare the Dataset

Historical stock prices can be obtained from [Yahoo Finance](https://finance.yahoo.com/).

Collect daily opening and closing prices for the following equities:

- AAPL
- MSFT
- LITE
- WMT
- XOM
- SPCX
- MP

**Date Range:** September 4, 2026 – October 2, 2026  
**Frequency:** Daily  
**Trading Days:** 20

Create an Excel workbook named `stocks.xlsx` containing two worksheets:

- `Open` — Daily opening prices
- `Close` — Daily closing prices

Both worksheets must follow the same structure:

| Date | AAPL | MSFT | LITE | WMT | XOM | SPCX | MP |
|------|------|------|------|-----|-----|------|----|
| 2026-09-04 | ... | ... | ... | ... | ... | ... | ... |
| 2026-09-08 | ... | ... | ... | ... | ... | ... | ... |
| 2026-09-09 | ... | ... | ... | ... | ... | ... | ... |

Use the Close column rather than Adjusted Close.

Place `stocks.xlsx` in the same directory as the Jupyter Notebook.

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `financial_portfolio_pca.ipynb` and select **Restart Kernel and Run All Cells** to execute the complete analysis.

## Author

**Hamley Pacheco**  
B.S. in Mathematical Sciences
Florida International University Student - Honors College

[GitHub](https://github.com/hamleypacheco)
