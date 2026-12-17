# Data-201---Final-Project

Productivity Prediction Among Garment Employees

This project uses the Productivity Prediction of Garment Employees dataset from the UCI Machine Learning Repository to predict the percentage of employee productivity. The dataset contains 1,197 observations and includes information about garment manufacturing operations and employee performance. The variables used to predict employee productivity included the number of workers on each team, the number of product style changes, daily productivity targets, overtime in minutes, financial incentives in Bangladeshi Taka, production idle time, the number of idle workers, standard minute value (time allocated to complete a task), work in progress (number of unfinished products), day of the week, department, quarter of the month, and team number. The target variable was actual productivity, which represents the percentage of productivity achieved by employees.

The project involved developing a Neural Network (MLPRegressor) to predict employee productivity and comparing its performance against a Random Forest Regressor baseline. After hyperparameter tuning, the best neural network consisted of 20 hidden units and a learning rate of 0.01. Model performance was evaluated using Root Mean Squared Error (RMSE), where a lower RMSE indicates more accurate predictions.

The results showed that the neural network did not outperform the Random Forest baseline. The Random Forest achieved a lower test RMSE, meaning it made fewer prediction errors on unseen data and produced more accurate productivity predictions. This difference in accuracy is important because inaccurate predictions could lead to poor management decisions regarding staffing, employee raises, and productivity goals. Overall, the Random Forest model proved to be the more effective approach for predicting garment employee productivity.

Link to dataset: https://archive.ics.uci.edu/dataset/597/productivity+prediction+of+garment+employees
