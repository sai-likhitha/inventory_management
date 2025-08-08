Question: A company is facing challenges in managing its inventory effectively. Due to
fluctuating demand patterns, regulatory constraints, and varying lead times, the company often
experiences stockouts or overstock situations, leading to high holding costs and missed sales
opportunities. The objective is to build a predictive model to optimize inventory levels, forecast
demand accurately, and reduce wastage while ensuring regulatory compliance. 


Answer:
1.I am taking the dataset “retail_store_inventory.csv” from the Kaggle.it has no null values.
2.To the above problem system I will go with “Random  Forest” algorithm or with” XG-Boost “algorithm.
3.I have taken dataset with 73100 rows and 15 columns.out of 15 columns,6 columns are categorical and one column is date.Remaining all are numerical features..I have checked the correlation also where “Demand_Forecast” and “Inventory Level” are important.”Discount” and “Demand Forecast” are correlated.Usinh heatmap I have observed that.
4.Here the target variable is “Inventory Level”.
5.I am using random forest regressor and XGboost because the problem which we have to predict is “continuous variable”.
6.Using bloxplot I have checked the ouliers and handles those one.
7.With the help of IQR I handled the outliers.
8.I have converted the categorical features into the numerical formate using label_encoder technique.
9.Seasonality and Category are such important categorical features using label encoding I have converted into numerical formate.
10.Date I have converted the feature into specific Day,Month and year using “to_datetime”.
11.I have added some feature engineering by creating new features like “"Sales_to_Forecast_Ratio","Discount_Percentage","Net_Price",”DayOfWeek”,”Month”
12.I have splitted the dataset into X_train,y_train,x_test,y_test
13.I have given the hyperparameters for RandomizedSearchCV using  Xgboost and Randomforest .I have trained .(Initially I have taken the gridsearch but while it is training or(fit)it takes lot of time.mostly randomizedSearchcv is suggestable.
14.Finally after training the model,I have got the R2 score of 35% and 34% which is very less.






