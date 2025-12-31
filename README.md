# House Price Prediction Assignment

This project is for Assignment 2 in Data Science. It predicts house prices using the Ames Housing dataset. We use machine learning models to find the best way to guess prices.

## Data

The data is from Kaggle's Ames Housing dataset. It has 1,460 houses with features like size, quality, and location. The target is SalePrice.

- File: `data/train.csv`
- Features: 79 original, plus dummies after prep.
- Target: SalePrice (house price in dollars).

## What We Did

1. **Data Prep**: Load data, fix missing values, make dummies, split train/test (80/20), scale features.
2. **Baseline Models**: Try Linear, Ridge, Lasso. Check scores.
3. **Advanced Models**: Try Decision Tree, Random Forest, XGBoost. Show features, check overfit.
4. **Tuning**: Tune XGBoost with GridSearchCV.
5. **Compare**: Table and plots of all models.
6. **Residual Check**: Plots for best model.
7. **Report**: Final thoughts on models, features, overfit, next steps.

## Models Used

- Linear Regression
- Ridge Regression
- Lasso Regression
- Decision Tree
- Random Forest
- XGBoost
- Tuned XGBoost (best)

Best model: Tuned XGBoost with test R² 0.912.

## How to Run

1. Install Python and libraries: pandas, numpy, matplotlib, seaborn, scikit-learn, xgboost, scipy.
2. Open `Assignment2_EDA.ipynb` in Jupyter.
3. Run cells from top to bottom.
4. See results in outputs and plots.

## Libraries Needed

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- xgboost
- scipy

Install with: `pip install pandas numpy matplotlib seaborn scikit-learn xgboost scipy`

## Results Summary

- Tuned XGBoost best with R² 0.912, RMSE ~25,960.
- Top features: OverallQual, GrLivArea, TotalBsmtSF.
- Overfit in Linear and Tree; fixed with regularization and ensembles.
- Tuning helped a lot.

## Files

- `Assignment2_EDA.ipynb`: Main notebook.
- `data/train.csv`: Data file.
- `output/`: For any outputs.
- `README.md`: This file.

## Notes

This is for learning. Models may not work on new data. For real use, test more.

Made by [Your Name] for Assignment 2.