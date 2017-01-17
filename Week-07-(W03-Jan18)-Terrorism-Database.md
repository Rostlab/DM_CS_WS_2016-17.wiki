# Summary & Index:
In this week we continued the predictive phase of our work. The main conclusions achieved are:

- ...
- ...

## Wiki Status - In progress

# Weekly work 

# 1 - Number of kills prediction

To start the task of predicting the number of kills in a terrorist attack we checked the frequencies for this variable (Fig. 1). The majority of the attacks do not have mortal victims.

##### Figure 1 - Frequencies of the number of kills
[![ScreenShot](http://i.imgur.com/q3FO23r.png)](http://i.imgur.com/q3FO23r.png)

When we try to conceive a model of prediction we were facing some problems:
- the large amount of incidents with 0 or 1 mortal victim. This was a problem because in this case the model tended to always guess with this values, which implied a large amount of error.
- few attacks were  having a large amount of victims, which we can consider outliers.

In order to simplify our problem we decided to divide this problem in two subtasks:
1) Predict if the attack has no victims; low victim number; or high victim number.
2) Predict the number of victims when it is in the low cathegory. 

With this approach we need to develop two models, one for each subtask as we can see in Fig. 2.

##### Figure 2 - Frequencies of the number of kills
[![ScreenShot](http://i.imgur.com/aEO5AgL.png)](http://i.imgur.com/aEO5AgL.png)


### 1) Task 1: Are there mortal victims?

As we can see (Fig.3) the number of attacks "with no victims" and "low victim number" is similar. However there is only a minority of attacks with a "high victim number". Because of this we aim to develop a model that performs good for "with no victims" and "low victim number".

##### Figure 3 - Frequencies of the number of kills
[![ScreenShot](http://i.imgur.com/yGuXfsF.png)](http://i.imgur.com/yGuXfsF.png)

We build the model for this classification problem.
The algorithm that achieved the best solution was Random Forest:

### 2) Predict the number of victims when it is a "low victim number"

For this specific task we used different algorithms, in the Fig. 4 we can see that the linear regression performed better than the other algorithms. 

##### Figure 4 - Metrics obtained when performed Linear Regression, Multilayer Perceptron and RepTrees.
[![ScreenShot](http://i.imgur.com/rUM81hV.png)](http://i.imgur.com/rUM81hV.png)

In the Fig. 5 we can see that, despite linear regression being the algorithm with better performance, the results are far from ideal. 

##### Figure 5 - Comparison between Real value (x axis) and predicted value (y axis) using Linear Regression.
[![ScreenShot](http://i.imgur.com/E4VNMqY.png)](http://i.imgur.com/E4VNMqY.png)

In the next week we will try to find a way to improve this model (e. g. Feature Extraction or Selection)

# 2 - Terrorist group prediction

# 3 - Geographic prediction


# 4 - Weekly Presentation


# 5 - Perceived Feedback

- ...

