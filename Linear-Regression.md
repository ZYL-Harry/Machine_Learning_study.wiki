# Linear regression with one variable
## Process of a supervised learning algorithm
1. given **a training set**
2. feed the training set to **the learning algorithm**
3. from the learning algorithm, get an output function **h(hypothesis)**
4. with the hypothesis and an input, get **output(the estimated value)**

![image](https://user-images.githubusercontent.com/78890300/199028046-a03d3678-2bdc-4ac4-a552-f8cbe3b0ba29.png)

_Start with fitting linear functions, and then build on this to more complex models and more complex learning algorithms_

## How to represent hypothesis
Hypothesis: use to make predictions

![image](https://user-images.githubusercontent.com/78890300/199167638-ff5b0a4d-a21b-4d76-8f05-b8f51d501fd7.png)
### How to chose θ
**Method**: find the values of θs so that cost function is minimized\
![image](https://user-images.githubusercontent.com/78890300/199170255-79a121b3-a433-4bf8-9b3f-43c38d3fac66.png)\
**cost function**: Squared error function: \
![image](https://user-images.githubusercontent.com/78890300/199171761-c02fd0fa-b932-4395-a7f1-34f4c059484b.png)

#### Cost function
To better visulize the cost function, we do this:\
![image](https://user-images.githubusercontent.com/78890300/199174704-64f6e439-e2dc-42a5-b2ac-7765dc4d37eb.png)

Discuss **simplized hypothesis** and **cost function**:\
For each value of θ, it corresponds to a different hypothesis and a different value of cost function\
![image](https://user-images.githubusercontent.com/78890300/199177214-b97bc611-c357-4b4c-9ea0-2412ade334cc.png)

***

![image](https://user-images.githubusercontent.com/78890300/199179018-a3ac00ab-c758-458d-86bb-54deaca76f06.png)

***

![image](https://user-images.githubusercontent.com/78890300/199179257-ac6057d5-7c3f-481e-bc34-e53aaafe38c0.png)

***

![image](https://user-images.githubusercontent.com/78890300/199179486-00a2dbb9-3831-4c2a-89b5-2a2307574553.png)

***

Then, it is easy to find the value of θ which can minimize the cost function and find the proper hypothesis

***

If there are two θs, then the cost function will be **a 3-dimensional surface plot-a convex function**:

![image](https://user-images.githubusercontent.com/78890300/199205836-d07424a1-8aab-42da-8940-1bcaeba487ec.png)

To better visualize it, **the contour figure** is often used:

![image](https://user-images.githubusercontent.com/78890300/199207123-07abe90c-08a7-4650-9990-518c0c0e3647.png)

#### Gradient descent
* Function: minimizing the cost function
* Procedure: 
> 1. Find an initial point to start
> 2. Take a step in the direction of steepest descent
> 3. Repeat step2, until converge to a local optimum

* Mathematical expression:

![image](https://user-images.githubusercontent.com/78890300/199241910-c1647f4f-a6ec-4ba2-89d0-fcbfc8445e66.png#pic_center) 
> * **α** is called **the learning rate**, which controls how big a step we take downhill with gradient descent(updating the parameter θj), it is always a positive number
> ![image](https://user-images.githubusercontent.com/78890300/199378227-944a56bf-1ae0-400a-8c6f-3d4be9094014.png)\
> _**Q**: If the parameter θ is already at a local minimum, what will on step of gradient descent do?_\
> _**A**: Then, the parameter θ won't change, it will **keep the solution at the local optimum**._\
>![image](https://user-images.githubusercontent.com/78890300/199378995-ef017576-0272-4b4a-925f-901db245b7d9.png)
>![image](https://user-images.githubusercontent.com/78890300/199380585-fd25ed36-a6b6-4730-a74e-d83d8450e922.png)\
> * Gradient descent => simultaneous update
> * **The derivative term**:\
>![image](https://user-images.githubusercontent.com/78890300/199377677-aaf49b00-0418-4c56-b49e-4d099742536a.png)

#### Gradient descent for linear regression
Then, put together **gradient descent** with **the cost function** to get **an algorithm for linear regression** for fitting a straight line to our data\
![image](https://user-images.githubusercontent.com/78890300/199412840-5781565b-5a56-421a-ac2f-78fa8bdd310a.png)
* Key: the derivative term:\
![image](https://user-images.githubusercontent.com/78890300/199414036-6f8c20e6-a382-4488-a83c-a46bc5c8b9a1.png)\
![image](https://user-images.githubusercontent.com/78890300/199414504-7d46fa75-bfb1-4513-b5ee-b1cf4f88f831.png)\
Then, update the parameter θs simultaneously\
The process in the contour figure is shown:\
![image](https://user-images.githubusercontent.com/78890300/199417843-887eeb06-e043-43fc-926d-84ad32e01cd8.png)

_**Tip**:_

* _"Batch" Gradient Descent---**Each step** of gradient descent uses **all the training examples**_
* _Gradient Descent is better when solving problems with **large data set**_
* _There are also **some other methods** to solve the minimum of the cost function, like normal equations methods_

## Exercise by python
### 1. Create a 5*5 identity matrix
```
A = np.eye(5)
```python
Output: \
>[[1. 0. 0. 0. 0.]\
  [0. 1. 0. 0. 0.]\
  [0. 0. 1. 0. 0.]\
  [0. 0. 0. 1. 0.]\
  [0. 0. 0. 0. 1.]]\

### 2. Linear regression with one variable
