# Implementation of Multivariate Linear Regression
## Aim
To write a python program to implement multivariate linear regression and predict the output.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step1 Start the program.
<br>

### Step2 Import the required libraries such as NumPy and LinearRegression from Scikit-learn.
<br>

### Step3  Create a linear regression model using the LinearRegression() function and train the model using the given dataset.
<br>

### Step4 Create a linear regression model using the LinearRegression() function and train the model using the given dataset.
<br>

### Step5  Predict the output for the given input values using the predict() function and display the result.
<br>

## Program:
```


import pandas as pd
from sklearn import linear_model
df = pd.read_csv("carsemission.csv")
X = df[['Weight', 'Volume']]
y = df['CO2']
regr = linear_model.LinearRegression()
regr.fit(X, y)
print('Coefficients:', regr.coef_)
print('Intercept:', regr.intercept_)
input_data = pd.DataFrame({'Weight': [3300], 'Volume': [1300]})
predictedCO2 = regr.predict(input_data)
print('Predicted CO2 for the corresponding weight and volume:', predictedCO2)












```
## Output:
<img width="967" height="552" alt="image" src="https://github.com/user-attachments/assets/2998aef0-acd4-41f5-9af9-eef687bc0512" />




## Result
Thus the multivariate linear regression is implemented and predicted the output using python program.
