# Task 4.4 - Body Mass Index

## Use Case
![BMI UC](https://user-images.githubusercontent.com/60743070/76059872-d820da00-5f77-11ea-858f-dae3acb74e61.PNG)

## Class Diagram
![BMI class diagram](https://user-images.githubusercontent.com/60743070/76061653-e670f500-5f7b-11ea-8f20-9ce1cd70c2b2.PNG)

## Program Implementation
![BMI 4 4](https://user-images.githubusercontent.com/60743070/76043995-f2938d00-5f50-11ea-9e1f-d907f0f31496.PNG)
![BMI 4 4 2](https://user-images.githubusercontent.com/60743070/76044022-017a3f80-5f51-11ea-8046-30863b1c0ec9.PNG)

## Software Testing
| Test                 | Data               | Expected     | Actual      | Comment            |
|----------------------|--------------------|--------------|-------------|--------------------|
| Metric Measurement   | 120kg, 2m          | 30.0         | 30          | Did not include .0 |
| Imperial Measurement | 70lb, 40"          | 30.75625     | 30.75625    | Works as expected  |
| BMI Display          | Measurements above | Output obese | As expected | Works as expected  |