# Rusty Bargain – Vehicle Price Prediction

## Project Description

This project focuses on developing a machine learning model to predict the market value of used vehicles based on their technical specifications and characteristics.

The objective is to help Rusty Bargain develop an application that provides customers with fast and reliable vehicle price estimates.

The project compares multiple regression models, evaluating not only prediction accuracy but also training and prediction speed.

## Business Problem

Rusty Bargain wants to attract new customers through an application that allows users to quickly estimate the market value of their used vehicles.

To support this initiative, the company needs a predictive model that balances accuracy and computational efficiency.

## Project Objectives

- Explore and clean historical used-car data.
- Prepare numerical and categorical features for machine learning.
- Develop and compare different regression models.
- Evaluate prediction accuracy using Root Mean Squared Error (RMSE).
- Measure model training and prediction times.
- Select the model offering the best balance between accuracy and performance.

## Tools & Technologies

- Python
- Pandas
- Scikit-learn
- SciPy
- LightGBM
- CatBoost
- Jupyter Notebook

## Methodology

1. **Data Exploration & Cleaning:** Analyzed the dataset, handled missing values and duplicates, and filtered inconsistent vehicle information.
2. **Feature Preparation:** Processed numerical and categorical variables using One-Hot Encoding.
3. **Data Splitting:** Divided the dataset into training (60%), validation (20%), and test (20%) sets.
4. **Model Development:** Trained and compared Linear Regression, Random Forest, LightGBM, and CatBoost.
5. **Performance Evaluation:** Compared models based on RMSE, training time, and prediction time.
6. **Final Model Testing:** Evaluated the selected model using the independent test dataset.

## Key Results

LightGBM achieved the lowest prediction error among the evaluated models and was selected for final testing.

### Model Comparison

| Model | Validation RMSE | Training Time (s) | Prediction Time (s) |
|---|---:|---:|---:|
| Linear Regression | 2,994.52 | 0.30 | 0.0017 |
| Random Forest | 1,943.63 | 17.61 | 0.0438 |
| LightGBM | **1,728.74** | 2.03 | 0.2020 |
| CatBoost | 1,845.76 | 2.26 | 0.0500 |

### Final Test Results – LightGBM

| Metric | Result |
|---|---:|
| Test RMSE | 1,717.11 |
| Prediction Time | 0.1785 seconds |

LightGBM provided the best prediction accuracy among the tested models, while other models achieved shorter prediction times.

*Note: Execution times reflect the recorded notebook environment and may vary depending on hardware and system conditions.*

## Business Insights & Applications

The results demonstrate how machine learning can support used-vehicle pricing decisions.

Potential business applications include:

- Providing customers with automated vehicle price estimates.
- Supporting more consistent and data-driven pricing decisions.
- Helping evaluate the trade-off between prediction accuracy and computational efficiency.
- Supporting the development of responsive vehicle valuation applications.

## Project Structure

```text
rusty-bargain-vehicle-price-prediction/
│
├── rustybargain_sprint15.ipynb
└── README.md
```

## Local Execution

1. Clone the repository:

```bash
git clone https://github.com/vicenteRmanzo/rusty-bargain-vehicle-price-prediction.git
```

2. Install the required libraries:

```bash
pip install pandas scikit-learn scipy lightgbm catboost jupyter
```

3. Download the original dataset (`car_data.csv`) and make it available at the path referenced in the notebook (`/datasets/car_data.csv`), or update the file path to match your local environment.

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `rustybargain_sprint15.ipynb` and run the analysis.

**Note:** The original dataset is not included in this repository.

## Project Outcome

Developed and evaluated multiple machine learning regression models to estimate used-vehicle market prices.

LightGBM achieved the lowest RMSE, with a final test result of 1,717.11, demonstrating the value of comparing predictive accuracy alongside computational performance when selecting a model for a business application.
