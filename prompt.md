# Prompt: Home Prices Analysis Jupyter Notebook

Create a Jupyter notebook in Python that performs a complete data analysis workflow on home prices data.

## Requirements

### 1. Generate Fake Home Prices Data
- Create a synthetic dataset with at least 500 home records
- Include the following features:
  - Square footage (sqft)
  - Number of bedrooms
  - Number of bathrooms
  - Age of home (years)
  - Lot size
  - Distance to city center (miles)
  - Home price (target variable)
- Add realistic relationships between features and price
- Introduce some missing values and outliers for cleaning practice

### 2. Load Data into Pandas
- Generate data using numpy/faker or similar
- Create a pandas DataFrame
- Display first few rows and basic info
- Show data types and shape

### 3. Data Cleaning
- Identify and handle missing values
- Detect and address outliers
- Check for duplicate records
- Validate data types
- Document cleaning decisions

### 4. Exploratory Data Analysis
- Generate descriptive statistics (mean, median, std, etc.)
- Analyze distributions of key variables
- Examine correlations between features and price
- Identify patterns and relationships
- Create a correlation heatmap

### 5. Linear Regression Model
- Split data into training and testing sets (80/20 split)
- Prepare features (scaling if needed)
- Train a linear regression model
- Make predictions on test set
- Calculate performance metrics:
  - R² score
  - Mean Absolute Error (MAE)
  - Root Mean Squared Error (RMSE)
- Display model coefficients and interpretation

### 6. Visualizations
Create the following plots:
- Distribution plots for numeric features
- Scatter plots of features vs. price
- Correlation heatmap
- Actual vs. Predicted prices scatter plot
- Residuals plot
- Feature importance (coefficients) bar chart

## Expected Libraries
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- faker (optional, for data generation)

## Output
A well-documented Jupyter notebook with:
- Clear section headers
- Markdown explanations for each step
- Clean, readable code
- Informative visualizations
- Summary of findings and model performance
