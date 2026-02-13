# Airline Delay Cause Analysis

This project analyzes the causes of airline delays using data from the Bureau of Transportation Statistics (assuming source based on data context). It includes data cleaning, exploratory data analysis, and predictive modeling.

## Project Structure

- **`Code.ipynb`**: The main Jupyter Notebook containing the analysis code.
- **`data/`**: Directory containing the dataset files.
  - `Airline_Delay_Cause.csv`: Main dataset.
  - `Download_Column_Definitions.csv/xlsx`: Column descriptions.
- **`docs/`**: Project documentation and reports.
- **`images/`**: Generated visualizations and plots.
- **`requirements.txt`**: List of Python dependencies.

## Installation and Usage

1.  Clone the repository.
2.  Install the required dependencies:
    ```bash
    pip install -r requirements.txt
    ```
3.  Open and run the `Code.ipynb` notebook:
    ```bash
    jupyter notebook Code.ipynb
    ```

## Analysis Overview

The analysis covers:
- Data loading and preprocessing.
- Exploratory Data Analysis (EDA) of delay causes.
- Correlation analysis.
- Modeling using Logistic Regression and Random Forest.
- SHAP value analysis for model interpretation.

## Results
Visualizations of the analysis results can be found in the `images/` directory.
