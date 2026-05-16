# 🏃 Aerofit Customer Analysis — Business Case Study

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?style=for-the-badge)
![Statistics](https://img.shields.io/badge/Statistics-FF6B6B?style=for-the-badge)

## 📌 Project Overview

A comprehensive business case study analyzing Aerofit treadmill customer data using Descriptive Statistics, Probability Analysis, and Correlation Analysis to understand customer behavior and improve product recommendations.

## 🎯 Business Problem

Aerofit wants to:
- Understand customer demographics and purchasing behavior
- Identify target customers for each treadmill model (KP281, KP481, KP781)
- Improve marketing and personalized product recommendations
- Optimize sales targeting strategy

## 📊 Dataset

| Feature | Details |
|---|---|
| Total Customers | 180 |
| Features | 9 |
| Missing Values | None |
| Products Analyzed | KP281, KP481, KP781 |

## 📂 Data Source

**Download Dataset:**
👉 [Aerofit Treadmill Dataset](https://drive.google.com/file/d/1z2M_IHl6Y_FPbVLAzkNTxxl7CstBfgJ4/view?usp=drive_link)

**Or load directly in notebook:**
```python
!gdown 1z2M_IHl6Y_FPbVLAzkNTxxl7CstBfgJ4
df = pd.read_csv('aerofit_treadmill.csv')
```

**Dataset Features:**
| Column | Type | Description |
|---|---|---|
| Product | Categorical | Treadmill model (KP281/KP481/KP781) |
| Age | Numerical | Customer age in years |
| Gender | Categorical | Male/Female |
| Education | Numerical | Years of education |
| MaritalStatus | Categorical | Single/Partnered |
| Usage | Numerical | Weekly usage frequency |
| Fitness | Numerical | Self rated fitness (1-5) |
| Income | Numerical | Annual income in USD |
| Miles | Numerical | Weekly miles planned |

## 🔍 Key Findings

### Product Distribution
- 🥇 KP281 — 44.44% (Most Popular — Mass Market)
- 🥈 KP481 — 33.33% (Mid Range)
- 🥉 KP781 — 22.22% (Premium — High Performance)

### Customer Demographics
- 👥 Average Age — 28.8 years (Young Adults dominate)
- 💰 Average Income — $53,719 (Middle Income)
- 🏃 Average Usage — 3.46 times/week
- 📏 Average Miles — 103 miles/week

### Probability Insights
- KP781 strongly preferred by Males — 82.5% male customers
- Partnered customers dominate all product categories
- Higher income directly linked to premium product choice

### Strong Correlations Found
| Variables | Correlation | Strength |
|---|---|---|
| Miles & Fitness | 0.79 | Strong |
| Miles & Usage | 0.76 | Strong |
| Usage & Fitness | 0.67 | Strong |
| Income & Education | 0.63 | Moderate |
| Fitness & Income | 0.54 | Moderate |

## 👤 Customer Profiles

| Product | Profile |
|---|---|
| KP281 | Entry level, balanced gender, moderate income, moderate fitness |
| KP481 | Regular users, medium fitness, slightly more male |
| KP781 | Premium, mostly male (82.5%), high income, high fitness, heavy usage |

## 💡 Business Recommendations

1. **Position KP281 as Mass Market Product** — Broad marketing campaigns targeting general fitness audience
2. **Position KP781 as Premium Product** — Target high income professionals and fitness enthusiasts
3. **Increase Female Engagement for KP781** — Female adoption currently only 17.5%
4. **Use Personalized Marketing** — Recommend products based on fitness level and income
5. **Focus on Young Adults** — Core customer segment is 20-35 years
6. **Leverage Partnered Customers** — 59.44% are partnered — target couples in campaigns

## 🛠️ Tech Stack

- **Python** — Pandas, NumPy
- **Visualization** — Matplotlib, Seaborn
- **Statistics** — IQR Outlier Detection, Descriptive Statistics
- **Probability** — Marginal Probability, Conditional Probability
- **Environment** — Jupyter Notebook
- **Version Control** — GitHub

## 📁 Project Structure
Aerofit-Customer-Analysis/
├── Aerofit.ipynb        # Main analysis notebook
├── README.md            # Project documentation
└── aerofit_treadmill.csv  # Dataset (or download from link above)

## 📈 Analysis Performed

- ✅ Descriptive Statistics — Mean, Median, Std Dev, IQR
- ✅ Outlier Detection — IQR Method + Boxplots
- ✅ Univariate Analysis — Distribution of all features
- ✅ Bivariate Analysis — Age vs Income, Usage vs Miles, Fitness vs Income
- ✅ Marginal Probability — Product, Gender, Marital Status distributions
- ✅ Conditional Probability — Gender given Product, Product given Marital Status
- ✅ Correlation Analysis — Heatmap with insights
- ✅ Customer Profiling — Detailed profiles for KP281, KP481, KP781

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/gaurav7979077511/Aerofit-Customer-Analysis

# Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# Run the notebook
jupyter notebook Aerofit.ipynb
```

## 👨‍💻 Author

**Kumar Gaurav**
Senior Data Analyst | BFSI Domain | 9 Years Experience
- 🔗 LinkedIn: [linkedin.com/in/kgaurav314](https://linkedin.com/in/kgaurav314)
- 💻 GitHub: [github.com/gaurav7979077511](https://github.com/gaurav7979077511)
- ✉️ Email: kr.gaurav00@gmail.com
