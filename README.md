# Sales-Forecasting
A comprehensive forecasting exercise on historical sales data utilizing ARIMA, Random Forest, and XGBoost models for prediction. 
Excel files are provided in repository for testing code and confirming results. 
Material, names, descriptions have been altered and do not effect overall project.

Files should be ran in the following order: 
Forecast_Monthly_ARIMA.ipynb
RandomForest_Monthly_LRBP_forecast.ipynb
XGBoost_monthly_LRBP_forecast.ipynb

Additional files are provided which were used create the final Model_Dataset used in Random Forest and XGBoost models: 
historical_inventory_calculator.ipynb
historical_orders_calculator.ipynb
Inventory Value Extract.xlsx
Orders Extract.xlsx

Findings: 
Reviewing the Forecast_Monthly_ARIMA.ipynb the highest performing model was the STL Decomposition and SARIMAX model. 
This model is stable compared to the others with p-values resulting in >.05 except for ar.L3 which possesses a value of .057 which is borderline.
The MAE value of .35 is equivalent to a ~350k average miss from actuals month by month. 
I believe this model while capable does not account for enough variation in monthly sales to deploy to for LRBP planning. 
Further research is needed for a more accurate model to be deployed. 



