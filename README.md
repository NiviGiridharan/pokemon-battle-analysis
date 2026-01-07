# To Train Them Is My Cause: Exploring Pokémon Battles

A comprehensive statistical analysis using multiple regression techniques to predict Pokémon battle outcomes based on their combat statistics and type combinations.

## 📊 Project Overview

This project applies advanced regression modeling to understand what factors determine a Pokémon's success in battle. Using a dataset of Pokémon combat statistics and battle outcomes, we built and compared multiple predictive models to identify the key attributes that influence winning percentage.

**Context:** Master's degree coursework project for Applied Regression Analysis

### Why Pokémon?

Growing up, Pokémon was a huge part of my childhood. From watching the anime series to playing Pokémon Diamond on my Nintendo DS, battling with trading cards in 4th and 5th grade, and watching all the movies, I've been a fan for years. When given the opportunity to choose our own dataset for this regression analysis project, using Pokémon data was an obvious choice. It turns out that combining a topic you're passionate about with rigorous statistical analysis makes for both better work and a more engaging project.

## 🎯 Key Questions

1. Which individual stats (HP, Attack, Defense, Special Attack, Special Defense, Speed) are the strongest predictors of battle success?
2. Do Pokémon type combinations significantly influence winning percentage?
3. Are there interaction effects between different stats that contribute to battle outcomes?
4. Can regularization techniques improve model performance and reduce overfitting?

## 🔍 Methodology

### Models Compared

1. **Linear Regression with Individual Stats** - Baseline model using six combat statistics
2. **Linear Regression with Type Combinations** - Examining the effect of elemental type pairings
3. **Linear Regression with Interaction Effects** - Testing for synergistic relationships between stats
4. **Lasso Regression** - L1 regularization for feature selection
5. **Ridge Regression** - L2 regularization to handle multicollinearity

### Statistical Rigor

- Comprehensive assumption checking (linearity, normality, homoscedasticity, independence)
- Variance Inflation Factor (VIF) analysis for multicollinearity detection
- Cross-validation for model selection
- Multiple performance metrics (RMSE, AIC, BIC, R²)

## 📈 Key Findings

### Primary Result
**Speed is the dominant predictor of battle success** with a coefficient of **0.77** (p < 2e-16), meaning each additional Speed point increases winning percentage by 0.77%.

### Model Performance
The final model (Linear Regression with Individual Stats) achieved:
- **R² = 0.903** (explains 90.3% of variance in winning percentage)
- **RMSE = 7.84** (lowest among all models tested)
- All predictors showed appropriate VIF values (<2), indicating no multicollinearity issues

### Statistical Significance of Predictors
| Stat | Coefficient | p-value | Significance |
|------|-------------|---------|--------------|
| **Speed** | 0.770 | <2e-16 | ⭐⭐⭐ Highly significant |
| **Attack** | 0.107 | <2e-16 | ⭐⭐⭐ Highly significant |
| **HP** | 0.034 | 0.011 | ⭐ Significant |
| Defense | 0.022 | 0.071 | Marginally significant |
| Sp. Def | 0.025 | 0.087 | Not significant |
| Sp. Atk | -0.018 | 0.127 | Not significant |

### Type Combination Analysis
- Certain type combinations show significantly higher/lower winning percentages
- Model explains ~36% of variance (R² = 0.356)
- F-statistic significant (p < 2.99e-12), confirming type matters, but less than individual stats

## 🛠️ Technical Implementation

### Technologies
- **R** (primary language)
- **Libraries:** dplyr, glmnet, caret, lmtest, car, corrplot, psych
- **R Markdown** for reproducible analysis and reporting

### Data
- **Source:** [Kaggle - Pokemon Dataset](https://www.kaggle.com/datasets)
- 778 Pokémon observations
- Features: Combat stats (6), Type classifications (2), Legendary status, Generation
- Target variable: Winning Percentage (calculated from battle history)

## 📁 Repository Structure

```
pokemon-battle-analysis/
│
├── Final_Project_Report.Rmd    # Complete analysis with code
├── Final-Project-Report.pdf    # Rendered report (24 pages)
├── Pokemon.csv                  # Dataset from Kaggle
└── README.md                    # This file
```

## 🚀 Running the Analysis

### Prerequisites
```r
install.packages(c("dplyr", "glmnet", "caret", "lmtest", "car", "corrplot", "psych"))
```

### Execution
1. Ensure `Pokemon.csv` is in the same directory as the .Rmd file
2. Open `Final_Project_Report.Rmd` in RStudio
3. Click "Knit" to generate the full report

Or run directly:
```r
rmarkdown::render("Final_Project_Report.Rmd")
```

## 📊 Visualizations

The analysis includes:
- Distribution of winning percentages across the dataset
- Boxplots comparing winning rates by type and legendary status
- Scatter plots showing relationships between each stat and winning percentage
- Correlation matrices revealing multicollinearity patterns
- Diagnostic plots for model assumption validation
- Regularization path plots for Lasso and Ridge regression

## 🎓 Academic Context

This project demonstrates proficiency in:
- Multiple linear regression
- Model comparison and selection
- Statistical assumption testing and validation
- Regularization techniques (Lasso/Ridge)
- Data visualization and interpretation
- R programming and R Markdown
- Communicating statistical results

## 💡 Insights & Applications

### For Players
- Prioritize Speed when building competitive teams
- Attack stat has secondary importance
- Type combinations matter, but individual stats matter more

### For Game Developers
- Speed stat may be overpowered and could benefit from rebalancing
- Type effectiveness system creates meaningful strategic diversity
- Individual stats explain most battle outcomes (90%), suggesting a well-balanced combat system

## ⚠️ Limitations

- Model assumes linear relationships (some interactions may be nonlinear)
- Dataset may not represent all battle formats/scenarios
- Regularization assumes sparsity that may not reflect true underlying relationships
- External validity limited to the specific combat scenarios in the dataset

## 🔮 Future Work

- Include additional features (abilities, moves, held items)
- Analyze different battle formats separately (singles vs. doubles)
- Apply machine learning techniques (random forests, gradient boosting)
- Time-series analysis of meta shifts across game generations

## 👥 Team

This was a collaborative group project completed with:
- Jothiswaran Arumugam
- Likhith Kumar Yaramala  
- Nandhini Muralidharan
- Niveda Giridharan

*Note: This repository represents the team's work. If you were part of this project and would prefer different attribution, please reach out.*

## 📚 Data Source

The Pokémon dataset used in this analysis was obtained from Kaggle. The dataset includes comprehensive combat statistics and battle outcome data for Pokémon across multiple generations.

## ⚠️ Academic Integrity Notice

**This repository contains completed coursework from a graduate-level Applied Regression Analysis course.**

**For Current Students:**
- This project is shared publicly for **educational reference and portfolio purposes only**
- **DO NOT** submit this work or any derivative of it as your own
- Use this as a learning resource to understand methodology and approach
- Academic dishonesty violations can result in serious consequences including expulsion
- Your professor can easily detect plagiarism through code similarity tools

**For Educators:**
If you are teaching a similar course and would like me to temporarily make this repository private during your term, please reach out.

**For Employers/Recruiters:**
This project demonstrates my ability to conduct rigorous statistical analysis, document my work professionally, and maintain academic integrity standards.

## 📝 License

This project is shared under the following terms:

**For Educational Reference:** You may view this code to learn regression analysis techniques and R programming approaches.

**Attribution Required:** If you reference this work in any capacity, you must provide clear attribution to this repository and its authors.

**Academic Use Prohibited:** This work may not be submitted, in whole or in part, as coursework for any academic program.

**Commercial Use:** Please contact for permission.

---

**Copyright © 2024** - This project represents original academic work completed for graduate coursework.

---

**Note:** This analysis uses Pokémon battle data for educational demonstration of regression techniques. Pokémon is property of Nintendo/Game Freak/The Pokémon Company.