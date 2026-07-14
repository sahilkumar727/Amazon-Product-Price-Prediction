
# Amazon Product Price Prediction

## Project Overview
This project predicts the actual price of Amazon products using Machine Learning. The dataset was collected from Kaggle and includes features such as discounted price, discount percentage, product rating, and rating count. Data preprocessing, visualization, and Linear Regression were used to build the prediction model. The model was evaluated using MAE, MSE, and RMSE metrics.

## Dataset
- Source: Kaggle
- Records: ~1500
- File: amazon.csv

## Features Used
- Discounted Price
- Discount Percentage
- Rating
- Rating Count

## Target Variable
- Actual Price

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Machine Learning Model
- Linear Regression

## Model Evaluation
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

## Data Preprocessing
- Missing value handling
- Data type conversion
- Feature selection
- MinMax Scaling

## Visualizations
Project graphs are available in the **Images** folder.

## Project Structure
```
Amazon-Product-Price-Prediction/
│── amazon.ipynb
│── amazon.csv
│── README.md
└── Images/
```

## Future Improvements
- Try Random Forest Regressor
- Compare multiple regression models
- Deploy the model using Streamlit
