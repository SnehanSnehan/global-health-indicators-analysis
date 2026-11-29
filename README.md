# 🌍 Global Health Indicators Analysis

A comprehensive analysis of global health metrics exploring relationships between life expectancy, healthcare spending, and mortality rates across countries.

---

## 📋 Overview

This project analyzes global health indicators to describe how population health outcomes vary between countries and regions. Using data from multiple countries, the analysis examines correlations between healthcare expenditure (% of GDP), mortality rates, and life expectancy.

**Key Metrics Analyzed:**
- 💰 Healthcare expenditure (% of GDP)
- 📊 Life expectancy trends over time
- 👶 Child mortality rates by region
- 🤰 Maternal mortality vs healthcare spending

---

## 🔍 Research Questions

- How does healthcare spending correlate with life expectancy?
- What regional differences exist in child mortality rates?
- How has life expectancy changed over time globally?
- Is there a relationship between maternal mortality and healthcare investment?

---

## 📊 Key Findings

| Metric | Finding |
|--------|---------|
| **Healthcare-Life Expectancy Correlation** | Positive but weak (r = 0.29; Spearman 0.42; 145 countries, 2019) |
| **Regional Disparities** | Africa's median under-5 mortality (55.6 per 1,000) is about 9x North America's (6.5) and about 15x Europe's (3.8) |
| **Life Expectancy Trends** | All six regions improved from 2000 to 2019; Africa gained about 9 years and the Europe-Africa gap narrowed from about 21 to about 17 years |
| **Maternal Mortality** | Moderate negative relationship with health spending as % of GDP (Spearman -0.44; 143 countries) |

---

## 📁 Repository Structure
```
global-health-indicators-analysis/
├── README.md                                           # Project documentation
├── world_health_data.csv                              # Raw health indicators dataset
├── global_health_indicators code.Rmd                  # R Markdown analysis script
├── health_indicators_report.html                      # Generated HTML report
├── plot1_health_spending_vs_life_expectancy.png      # Spending correlation plot
├── plot2_child_mortality_by_region.png               # Regional mortality comparison
├── plot3_life_expectancy_trends.png                  # Temporal trends analysis
└── plot4_maternal_mortality_vs_spending.png          # Maternal health analysis
```

---

## 🛠️ Tools & Technologies

| Category | Tools |
|----------|-------|
| **Language** | R |
| **Libraries** | `dplyr`, `ggplot2`, `tidyr`, `readr`, `tidyverse`, `knitr`, `rmarkdown` |
| **Visualization** | ggplot2 |
| **Output** | HTML report, PNG plots |

---

## 🔧 Data Preparation

Steps performed:
- ✅ Filtered to 2019 records with life expectancy, health expenditure and infant mortality available
- ✅ Excluded aggregates, and 38 countries and territories that pass the 2019 filter but are not on the code's six region lists
- ✅ Created regional groupings for comparative analysis
- ✅ Extracted temporal trends from multi-year data

---

## 📈 Analysis Components

### 1️⃣ **Health Spending vs Life Expectancy**
Scatterplot showing the relationship between health expenditure (% of GDP) and longevity across countries.  
- Positive but weak (r = 0.29; Spearman 0.42; 145 countries, 2019)
- No further gain among countries spending 10% of GDP or more: within that group, higher spending does not go with higher life expectancy (r = -0.54; n = 21)

📁 `plot1_health_spending_vs_life_expectancy.png`

---

### 2️⃣ **Child Mortality by Region**
Comparative analysis of under-5 mortality rates across different world regions.  
- Highlights regional disparities in child health outcomes
- Africa's median (55.6 per 1,000) is about 9x North America's (6.5) and about 15x Europe's (3.8)
- Africa's median is much higher than any other region's; Oceania's is second (21.4)
- North America has only 3 countries here and Oceania 12

📁 `plot2_child_mortality_by_region.png`

---

### 3️⃣ **Life Expectancy Trends Over Time**
Time series analysis showing how average life expectancy has changed by region.  
- All six regions improved between 2000 and 2019 (values shown for 2000, 2005, 2010, 2015 and 2019)
- Africa gained about 9 years, the largest gain, and the Europe-Africa gap narrowed from about 21 to about 17 years

📁 `plot3_life_expectancy_trends.png`

---

### 4️⃣ **Maternal Mortality vs Healthcare Spending**
Analysis of the relationship between healthcare spending (% of GDP) and maternal death rates.  
- Moderate negative relationship (Spearman -0.44; 143 countries)
- Africa has the highest median maternal mortality (294 per 100,000 births) and Europe the lowest (5)

📁 `plot4_maternal_mortality_vs_spending.png`

---

## 🚀 Usage

### Prerequisites
- R (version 4.0 or higher)
- Required packages: `ggplot2`, `dplyr`, `tidyr`, `readr`, `knitr`, `tidyverse`, `rmarkdown`

### Running the Analysis
```r
# Install required packages
install.packages(c("ggplot2", "dplyr", "tidyr", "readr", "knitr", "tidyverse", "rmarkdown"))

# Clone the repository
git clone https://github.com/SnehanSnehan/global-health-indicators-analysis.git

# Set working directory
setwd("global-health-indicators-analysis")

# Open the R Markdown file
# File -> Open -> global_health_indicators code.Rmd

# Knit to generate the report
```

### Quick Start
1. Clone this repository
2. Ensure all required packages are installed
3. Open `global_health_indicators code.Rmd` in RStudio
4. Click "Knit" to reproduce the full analysis
5. View output in `health_indicators_report.html`

---

## 💡 Key Insights

This analysis reveals critical patterns in global health:

- **Spending and life expectancy**: the relationship with health expenditure (% of GDP) is positive but weak (r = 0.29; Spearman 0.42; 145 countries, 2019)
- **No further gain at high spending**: among the 21 countries spending 10% of GDP or more, higher spending does not go with higher life expectancy (r = -0.54)
- **Regional inequalities**: of the six regions, Africa has the highest median under-5 mortality (55.6 per 1,000) and maternal mortality (294 per 100,000 births), followed by Oceania on both
- **Progress since 2000**: average life expectancy rose in all six regions; Africa gained about 9 years

These are associations between countries in a single year and do not show that spending causes better outcomes.

---

## 📊 Data Sources

- World Bank Global Health Indicators Dataset (Kaggle)

*Dataset: `world_health_data.csv`*

---

## 🔮 Future Improvements

- [ ] Add interactive visualizations using Plotly or Shiny
- [ ] Incorporate vaccination coverage data
- [ ] Build predictive models for life expectancy forecasting
- [ ] Add statistical significance testing for correlations
- [ ] Include disease-specific mortality analysis
- [ ] Create regional deep-dive reports
- [ ] Add healthcare system type comparison (universal vs private)

---

## 👤 Author

**Snehan**  
📅 November 2025

---

## 📄 License

This project is for educational and analytical purposes.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!  
Feel free to check the [issues page](../../issues).

---

## 📧 Contact

Questions or suggestions? Feel free to reach out or open an issue.

---

**⭐ If you find this analysis valuable, please consider starring the repository!**
