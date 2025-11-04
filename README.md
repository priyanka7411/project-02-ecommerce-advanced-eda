# 📊 Project 2: E-commerce Advanced EDA & Customer Segmentation

## 🎯 Project Overview
Comprehensive analysis of 541K+ e-commerce transactions with advanced exploratory data analysis, RFM customer segmentation, and actionable business insights for strategic decision-making.

## 📁 Dataset
- **Source:** Kaggle - Online Retail Dataset
- **Original Size:** 541,909 transactions
- **Cleaned Size:** 392,692 transactions (27.5% cleaned)
- **Time Period:** December 2010 - December 2011
- **Columns:** 8 original → 16 engineered features
- **Scope:** 4,338 customers, 3,665 products, 37 countries

## 🛠️ Technologies & Techniques Used

### Libraries:
- **Python 3.11+**
- **Pandas & NumPy** - Data manipulation and cleaning
- **Matplotlib & Seaborn** - Advanced visualizations
- **Jupyter Notebook** - Interactive analysis

### Advanced Techniques:
- ✅ Large-scale data cleaning (500K+ rows)
- ✅ Feature engineering (time-based features)
- ✅ RFM Analysis (Recency, Frequency, Monetary)
- ✅ Customer segmentation (5 segments)
- ✅ Geographic revenue analysis
- ✅ Time-series trend analysis
- ✅ Heatmap visualizations
- ✅ Multi-panel advanced charts

## 🔍 Key Business Findings

### 💰 Revenue Metrics
- **Total Revenue:** $8,887,208.89
- **Average Order Value:** $479.56
- **Peak Month:** November 2011 ($1.16M)
- **Growth Pattern:** Strong seasonal trends

### 👥 Customer Segmentation (RFM Analysis)

| Segment | Count | % | Avg Spend | Strategy |
|---------|-------|---|-----------|----------|
| **Champions** | 933 | 21.5% | $6,690 | VIP rewards, exclusives |
| **Loyal Customers** | 1,010 | 23.3% | $1,389 | Upsell, referral programs |
| **Potential Loyalists** | 1,088 | 25.1% | $807 | Nurture, loyalty incentives |
| **At Risk** | 763 | 17.6% | $341 | Re-engagement campaigns |
| **Lost** | 544 | 12.5% | $191 | Win-back offers |

### 🛍️ Top Products
1. **Paper Craft Little Birdie** - $168K revenue, 81K units
2. **Regency Cakestand 3 Tier** - $142K revenue
3. **White Hanging Heart T-Light Holder** - $100K revenue

### 🌍 Geographic Insights
- **UK Dominance:** 82% of total revenue
- **37 Countries** served globally
- **Netherlands:** Highest average per customer ($88K!)
- **Top 5 countries** account for 93% of revenue

### ⏰ Time-Based Patterns
- **Peak Hour:** 12 PM (lunchtime)
- **Peak Day:** Thursday
- **Business Hours:** 6 AM - 8 PM
- **B2B Focus:** No weekend sales

## 📈 Visualizations Created

### 1. Revenue Analysis
![Monthly Revenue Trend](images/monthly_revenue_trend.png)

### 2. Product Performance
![Top Products](images/top_products.png)

### 3. Customer Segmentation
![Customer Segmentation](images/customer_segmentation.png)
*Multi-panel visualization showing distribution, revenue, and behavior patterns*

### 4. Geographic Analysis
![Geographic Analysis](images/geographic_analysis.png)
*UK dominance and international opportunities*

### 5. Time-Based Patterns
![Time Analysis](images/time_analysis.png)
*Includes heatmap showing peak hours by day of week*

### 6. Data Quality
![Missing Values](images/missing_values.png)

## 💡 Strategic Recommendations

### 🎯 Customer Strategy
1. **Champions (933):** Implement VIP program with exclusive benefits
2. **Potential Loyalists (1,088):** Largest growth opportunity - targeted nurturing
3. **At Risk (763):** Urgent re-engagement with personalized offers
4. **Lost (544):** Win-back campaigns with special incentives

### 🌍 Geographic Strategy
1. **Reduce UK dependency** - Currently 82% concentration risk
2. **Expand European markets** - Germany, France showing potential
3. **Replicate Netherlands model** - High-value customer acquisition
4. **Test new markets** - 37 countries but low penetration outside top 5

### 🛍️ Product Strategy
1. **Stock optimization** - Focus on top 20 products (80/20 rule)
2. **Seasonal planning** - Peak months Sep-Nov require 2x inventory
3. **Bundle offerings** - Combine popular decorative items
4. **Product mix** - Decorative items drive revenue

### ⏰ Operations Strategy
1. **Staffing optimization** - Heavy coverage 10 AM - 2 PM
2. **Thursday preparation** - Highest sales day
3. **Marketing timing** - Align campaigns with peak hours
4. **B2B focus** - No weekend operations needed

## 🧹 Data Cleaning Process
```python
Original Dataset:     541,909 rows
├─ Missing CustomerID: -135,080 rows
├─ Missing Description: -1,454 rows
├─ Cancelled Orders:   -8,905 rows
├─ Invalid Data:       -3,778 rows
└─ Final Clean Data:   392,692 rows (72.5% retained)
```

**Quality improvements:**
- Removed 27.5% of invalid/incomplete data
- Handled missing values strategically
- Removed business logic errors (negative quantities, cancellations)
- Created 8 new engineered features

## 📂 Project Structure
```
project-02-ecommerce-advanced-eda/
│
├── data/
│   └── ecommerce_data.csv
│
├── notebooks/
│   └── advanced_analysis.ipynb
│
├── images/
│   ├── missing_values.png
│   ├── monthly_revenue_trend.png
│   ├── top_products.png
│   ├── customer_segmentation.png
│   ├── geographic_analysis.png
│   └── time_analysis.png
│
└── README.md
```

## 🚀 How to Run

1. **Clone the repository**
```bash
git clone https://github.com/priyanka7411/project-02-ecommerce-advanced-eda.git
cd project-02-ecommerce-advanced-eda
```

2. **Install dependencies**
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. **Launch Jupyter Notebook**
```bash
jupyter notebook notebooks/advanced_analysis.ipynb
```

4. **Run all cells** to reproduce the analysis

## 📊 Skills Demonstrated

### Technical Skills:
- ✅ Large-scale data cleaning (500K+ rows)
- ✅ Feature engineering
- ✅ Advanced pandas operations (groupby, pivot, merge)
- ✅ Statistical analysis
- ✅ RFM customer segmentation
- ✅ Multi-panel visualizations
- ✅ Heatmap creation
- ✅ Time-series analysis

### Business Skills:
- ✅ Customer segmentation strategy
- ✅ Revenue optimization recommendations
- ✅ Geographic expansion analysis
- ✅ Operational efficiency insights
- ✅ Executive-level reporting

## 🎓 What Makes This Project Advanced

**Compared to basic EDA projects:**
- ✅ 50x larger dataset (500K vs 10K rows)
- ✅ Advanced customer segmentation (RFM)
- ✅ Multi-dimensional analysis (time, geography, customer)
- ✅ Business strategy recommendations
- ✅ Production-quality visualizations
- ✅ Executive summary delivery

## 👤 Author

**Priyanka Malavade**
- 🎓 BCA Graduate (2024)
- 📚 Master of Data Science - GUVI (2024)
- 💼 LinkedIn: [linkedin.com/in/priyanka-malavade-b34677298](https://www.linkedin.com/in/priyanka-malavade-b34677298/)
- 💻 GitHub: [github.com/priyanka7411](https://github.com/priyanka7411)

## 📧 Contact

Interested in discussing this project or potential opportunities? Feel free to reach out!

---

⭐ **If you found this project helpful, please give it a star!**

*Part of my Data Science Portfolio - Building real-world analytical solutions*