# 🌍 Global Health Indicators Analysis

A comprehensive analysis of global health metrics exploring relationships between life expectancy, healthcare spending, and mortality rates across countries.

---

## 📋 Overview

This project analyzes global health indicators to understand what factors influence population health outcomes worldwide. Using data from multiple countries, the analysis examines correlations between healthcare expenditure, GDP, mortality rates, and life expectancy.

**Key Metrics Analyzed:**
- 💰 Healthcare expenditure per capita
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
| **Healthcare-Life Expectancy Correlation** | Strong positive relationship observed |
| **Regional Disparities** | Significant gaps in child mortality between regions |
| **Life Expectancy Trends** | Steady improvement globally, with variation by region |
| **Maternal Mortality** | Inversely related to healthcare spending per capita |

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
| **Libraries** | `dplyr`, `ggplot2`, `tidyr`, `readr` |
| **Visualization** | ggplot2 |
| **Output** | HTML report, PNG plots |

---

## 🔧 Data Preparation

Steps performed:
- ✅ Cleaned and standardized country names
- ✅ Handled missing values using appropriate methods
- ✅ Normalized healthcare spending values
- ✅ Created regional groupings for comparative analysis
- ✅ Extracted temporal trends from multi-year data

---

## 📈 Analysis Components

### 1️⃣ **Health Spending vs Life Expectancy**
Scatterplot revealing the relationship between per capita health expenditure and longevity across countries.  
- Strong positive correlation observed
- Diminishing returns at higher spending levels
- Identifies outlier countries with exceptional/poor performance

📁 `plot1_health_spending_vs_life_expectancy.png`

---

### 2️⃣ **Child Mortality by Region**
Comparative analysis of under-5 mortality rates across different world regions.  
- Highlights regional disparities in child health outcomes
- Shows impact of healthcare infrastructure
- Identifies regions needing urgent intervention

📁 `plot2_child_mortality_by_region.png`

---

### 3️⃣ **Life Expectancy Trends Over Time**
Time series analysis showing how global life expectancy has evolved.  
- Demonstrates steady improvements in most regions
- Reveals periods of setbacks (conflicts, epidemics)
- Projects future trends based on historical data

📁 `plot3_life_expectancy_trends.png`

---

### 4️⃣ **Maternal Mortality vs Healthcare Spending**
Analysis of the relationship between healthcare investment and maternal death rates.  
- Strong inverse correlation identified
- Shows impact of basic healthcare access
- Highlights cost-effective interventions

📁 `plot4_maternal_mortality_vs_spending.png`

---

## 🚀 Usage

### Prerequisites
- R (version 4.0 or higher)
- Required packages: `ggplot2`, `dplyr`, `tidyr`, `readr`, `knitr`

### Running the Analysis
```r
# Install required packages
install.packages(c("ggplot2", "dplyr", "tidyr", "readr", "knitr"))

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

- **Economic investment matters**: Countries with higher healthcare spending per capita consistently show better health outcomes across all indicators
- **Diminishing returns**: Beyond ~$2,000 per capita spending, additional investment yields smaller improvements in life expectancy
- **Regional inequalities**: Sub-Saharan Africa and South Asia face the highest child and maternal mortality rates
- **Progress is possible**: Even low-income countries with focused interventions can achieve significant health improvements

**Actionable Findings:**
- Targeted maternal health programs show highest ROI in low-spending countries
- Basic healthcare infrastructure reduces child mortality more effectively than advanced treatments
- Regional collaboration can accelerate progress in neighboring countries

---

## 📊 Data Sources

- World Health Organization (WHO) Global Health Observatory
- World Bank Development Indicators
- United Nations Population Division
- Institute for Health Metrics and Evaluation (IHME)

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
