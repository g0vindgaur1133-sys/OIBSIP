# Customer Segmentation Analysis

## Internship Details
- Organization: Oasis Infobyte (OIBSIP)
- Domain: Data Analytics
- Level: 1
- Task: 02
- Author: Govind Gaur

## Project Overview
This project analyzes online retail customer behavior
using RFM analysis and K-Means clustering to develop
targeted marketing strategies and improve customer retention.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- OpenPyXL
- Jupyter Notebook

## Dataset Summary
- Original Records: 541,909
- Cleaned Records: 392,692
- Total Customers: 4,338
- Missing Values After Cleaning: 0
- Duplicate Records After Cleaning: 0

## Analysis Performed
- Dataset exploration and data cleaning
- Customer purchase statistics
- Recency, Frequency and Monetary (RFM) analysis
- RFM scoring and rule-based segmentation
- Log transformation
- Feature standardization using StandardScaler
- Elbow Method
- K-Means clustering
- Cluster profiling and interpretation
- Customer cluster visualization
- Targeted marketing recommendations

## Customer Purchase Statistics
- Average Purchase Value: £479.56
- Average Purchase Frequency: 4.27 orders
- Average Historical Customer Value: £2,048.69

## K-Means Cluster Results

| Customer Segment | Customers |
|---|---:|
| Recent Low-Frequency Customers | 897 |
| Regular Customers | 1,174 |
| Inactive Customers | 1,549 |
| High-Value Loyal Customers | 718 |
| Total | 4,338 |

## Key Findings
- Four customer clusters were selected using the Elbow Method.
- Inactive Customers form the largest cluster.
- High-Value Loyal Customers have the highest
  average spending of £8,011.89.
- RFM scoring identifies five rule-based customer segments.

## Visualizations
- RFM segment distribution bar chart
- RFM segment distribution pie chart
- Purchase value by RFM segment
- Elbow Method line chart
- Recency vs Monetary scatter plot
- Frequency vs Monetary scatter plot
- K-Means cluster distribution bar chart

## Testing
- All 43 code cells executed successfully.
- Seven visualizations generated.
- No execution errors.

## Limitations
Customer value represents historical spending during
the observed period, not predicted lifetime value.
Cancelled transactions and returns are excluded.

## Project Files
- Customer_Segmentation.ipynb
- Online Retail.xlsx
- README.md

## Dataset Attribution
Chen, D. (2015). Online Retail.
UCI Machine Learning Repository.

Source: https://doi.org/10.24432/C5BW33

License: CC BY 4.0
https://creativecommons.org/licenses/by/4.0/

## How to Run

Install the required Python libraries:

    pip install pandas numpy matplotlib seaborn scikit-learn openpyxl notebook

Keep the dataset and notebook in the same folder.
Open the notebook in Jupyter and run all cells.

## Conclusion
RFM analysis and K-Means clustering help businesses
understand customer behavior, improve customer retention,
identify high-value customers, and develop effective
targeted marketing strategies.