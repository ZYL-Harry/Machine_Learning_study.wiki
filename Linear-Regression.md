# Linear regression with one variable
## Process of a supervised learning algorithm
1. given a training set
2. feed the training set to the learning algorithm
3. from the learning algorithm, get an output function h(hypothesis)
4. with the hypothesis and an input, get output(the estimated value)
![image](https://user-images.githubusercontent.com/78890300/199028046-a03d3678-2bdc-4ac4-a552-f8cbe3b0ba29.png)

_Start with fitting linear functions, and then build on this to more complex models and more complex learning algorithms_

## How to represent hypothesis
Hypothesis: use to make predictions

![image](https://user-images.githubusercontent.com/78890300/199167638-ff5b0a4d-a21b-4d76-8f05-b8f51d501fd7.png)
### How to chose θ
**Goal**: find the values of θs so that cost function is minimized

![image](https://user-images.githubusercontent.com/78890300/199170255-79a121b3-a433-4bf8-9b3f-43c38d3fac66.png)

**cost function**: 
1. **Squared error function**:the average of sum of the square errors between the predictions on the training set minus the actual values on the training set

![image](https://user-images.githubusercontent.com/78890300/199171761-c02fd0fa-b932-4395-a7f1-34f4c059484b.png)
