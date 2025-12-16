# Beyond the Price Tag: Does Higher Healthcare Spending Guarantee Longer Lives?


---
##  Project Overview

Global healthcare expenditure has increased dramatically over the last few decades, yet improvements in life expectancy remain uneven across regions and countries. While some nations achieve exceptional longevity with relatively modest healthcare spending, others invest heavily without corresponding health gains.

This project investigates a fundamental question:

> **Does higher healthcare spending actually lead to longer life expectancy?**

We explore this relationship at a **global, continental, and country-specific level**, with a deep comparative analysis between **Japan** and the **United States**, two countries representing opposite ends of healthcare efficiency.

---

## Objectives

- Analyze the relationship between **healthcare spending and life expectancy** across countries and continents  
- Examine how **healthcare financing structure** (public vs out-of-pocket spending) affects health outcomes  
- Identify **efficient and inefficient healthcare systems** using performance quadrants  
- Compare **Japan and the United States** to understand why higher spending does not always translate into longer lives  
- Quantify the impact of **behavioral risk factors** (smoking, alcohol consumption, obesity) using a **Behavioral Risk Index (BRI)**  

---

##  Data Sources

The analysis integrates data from globally recognized and reliable sources:

- **World Bank – World Development Indicators**  
  https://databank.worldbank.org/source/world-development-indicators  

- **WHO – Global Health Expenditure Database**  
  https://apps.who.int/nha/database  

- **OECD Health Statistics**  
  https://www.oecd.org/en/data/datasets/oecd-health-statistics.html  

- **World Obesity Federation**  
  https://www.worldobesity.org/  

- **Academic Literature & Policy Reports**
  - Out-of-Pocket Health Expenditure and Associated Factors  
    https://pmc.ncbi.nlm.nih.gov/articles/PMC11683796/  
  - Understanding Out-of-Pocket Expenditure in India  
    https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2025.1594542/full  

---
## 🔬 Methodology

We adopted a **“peeling the onion” analytical approach**, gradually moving from macro-level patterns to micro-level explanations.

### 1. Global & Continental Analysis
- Scatterplots of **healthcare spending per capita vs life expectancy**
- Trendlines to identify global patterns and regional outliers
- Continental clustering to compare systemic differences

### 2. Healthcare Spending Composition
- Breakdown of healthcare financing into:
  - Government/Public spending
  - Out-of-pocket (OOP) spending
  - Private & external sources
- Comparison across continents to assess financial protection levels

### 3. Healthcare Efficiency Evaluation
- Residual analysis comparing **life expectancy vs GDP**
- Identification of countries that outperform or underperform relative to economic capacity
- Construction of **global health performance quadrants**:
  - Star Performers
  - Hyper-efficient systems
  - Inefficient systems

### 4. Japan vs United States Comparative Study
- Time-series analysis of healthcare expenditure and life expectancy
- Polynomial trend analysis to identify diminishing returns
- Policy-level comparison to explain systemic differences

---

##  Behavioral Risk Index (BRI)

To go beyond healthcare spending alone, we implemented a **Behavioral Risk Index (BRI)** to measure lifestyle-related years of life lost.

### Risk Factors Included
- Obesity  
- Alcohol consumption  
- Smoking  

### Regression Coefficients (from academic literature)
- Obesity: **-0.059**
- Alcohol: **-0.262**
- Smoking: **-0.046**

The BRI was calculated annually for **Japan and the USA (2000–2022)** to track how lifestyle behaviors contribute to longevity gaps.

 Reference Study:  
https://emerginginvestigators.org/articles/19-062/pdf  

---

##  Key Findings

###  Global Insights
- Higher healthcare spending is **positively correlated** with life expectancy, but with significant variation
- Regions with **higher public financing** consistently outperform those with high OOP spending

###  Financing Matters
- Countries relying heavily on **out-of-pocket spending** face:
  - Financial barriers to care
  - Delayed treatment
  - Increased inequality
- Publicly financed systems deliver **better health outcomes per dollar spent**

###  Japan vs 🇺🇸 United States
- **Japan** achieves rising life expectancy with controlled spending
- **USA** shows stagnation and decline despite increasing expenditure
- Lifestyle risks—especially **obesity and alcohol consumption**—explain much of this divergence

###  Behavioral Risk Trends
- USA BRI increased by **14.5%** over 22 years
- Japan BRI decreased by **22.5%**, reflecting strong preventive health behavior

---

##  Policy Insights

### Why Japan Performs Better
- Universal health insurance (since 1961)
- Regulated pricing via national fee schedules
- Strong preventive policies (Metabo Law)
- Nationwide health promotion programs (Health Japan 21)

 References:
- https://www.commonwealthfund.org/international-health-policy-center/countries/japan  
- https://www.stptax.com/metabo-law/  
- https://www.mhlw.go.jp/www1/english/wp_5/vol1/p2c6s4.html  

### Why the U.S. Struggles
- Fragmented healthcare system
- Lack of universal coverage
- High administrative and personal costs
- Underinvestment in preventive care

---

##  Conclusion

Higher healthcare spending alone does not guarantee longer or healthier lives. Beyond a certain threshold, **returns diminish unless preventive care, equity, and lifestyle risks are addressed**.

Countries like Japan demonstrate that **efficient spending, universal access, and strong prevention policies** are far more impactful than expenditure volume alone. True health progress requires balancing medical investment with policies that keep populations healthy before disease develops.

---

##  Additional Resources

- Derived plots & analysis notebooks:   https://drive.google.com/drive/folders/1A9pYpu-gGTljEimENeHUZ0COQRBzhFXp  
- code:   https://lightning.ai/202418026/vision-model/studios/military-pink-s074g/code?source=copylink
