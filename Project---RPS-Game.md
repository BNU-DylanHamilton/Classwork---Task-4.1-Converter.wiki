# Project - RPS Game

## Use Case


## Class Diagram
![RPS class diagram](https://user-images.githubusercontent.com/60743070/76063831-5e411e80-5f80-11ea-8355-f4add7e26264.PNG)

## Program Implementation
### Outcome - Draw
![RPS Current win draw](https://user-images.githubusercontent.com/60743070/76046952-34283600-5f59-11ea-867f-54015540a2cc.PNG)

### Outcome - Player Win
![RPS Player win](https://user-images.githubusercontent.com/60743070/76047024-6cc80f80-5f59-11ea-9963-6abd2a0a2a8e.PNG)

### Outcome - Computer Win
![RPS Computer win](https://user-images.githubusercontent.com/60743070/76047043-7e111c00-5f59-11ea-90ea-8789de00bbec.PNG)

### Final Outcome - Draw
![RPS Final Drawing](https://user-images.githubusercontent.com/60743070/76047095-ac8ef700-5f59-11ea-8e6a-e499edc3e058.PNG)

### Final Outcome - Win
![RPS Final Win](https://user-images.githubusercontent.com/60743070/76047108-badd1300-5f59-11ea-9af0-43010a7450e8.PNG)

### Final Outcome - Lose
![RPS Final Lose](https://user-images.githubusercontent.com/60743070/76047125-c92b2f00-5f59-11ea-9de4-97981e0682e5.PNG)


## Software Testing
| Test               | Data                    | Expected     | Actual       | Comment           |
|--------------------|-------------------------|--------------|--------------|-------------------|
| Player Win (R-S)   | Player - R Computer - S | Player win   | Player win   | Works as expected |
| Player Win (S-P)   | Player - S Computer - P | Player win   | Player win   | Works as expected |
| Player Win (P-R)   | Player - P Computer - R | Player win   | Player win   | Works as expected |
| Computer Win (R-S) | Player - S Computer - R | Computer win | Computer win | Works as expected |
| Computer Win (S-P) | Player - P Computer - S | Computer win | Computer win | Works as expected |
| Computer Win (P-R) | Player - P Computer - R | Computer win | Computer win | Works as expected |
| Draw               | Player - R Computer - R | Draw         | Draw         | Works as expected |