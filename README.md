# House Sales Price Analysis — King County

Analysis of house sales data from King County, USA, to understand what factors influence house prices and build a regression model to estimate sale price from property features.

## Dataset

`kc_house_data.csv` — house sale records for King County, including features such as:
- Square footage (living space, lot, above/basement)
- Number of bedrooms and bathrooms
- Location (zip code, latitude/longitude)
- Condition and grade
- Year built / renovated

## Workflow

- **Data wrangling** — handling missing values, dropping irrelevant columns, type conversions
- **Exploratory data analysis (EDA)** — examining correlations between features and price, visualizing distributions and relationships
- **Model development** — building linear and polynomial regression models to predict price
- **Model evaluation & refinement** — using Ridge regression and evaluating with R² and MSE to reduce overfitting

## Tools

Python · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn