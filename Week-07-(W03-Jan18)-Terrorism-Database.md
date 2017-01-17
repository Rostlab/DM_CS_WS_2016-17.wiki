# Summary & Index:
In this week we continued the predictive phase of our work. The main conclusions achieved are:

- ...
- ...

## Wiki Status - In progress

# Weekly work 

# 1 - Number of kills prediction

To start the task of predicting the number of kills in a terrorist attack we checked the frequencies for this variable (Fig. 1). The majority of the attacks does not have mortal victims.

##### Figure 1 - Frequencies of the number of kills
[![ScreenShot](http://i.imgur.com/q3FO23r.png)](http://i.imgur.com/q3FO23r.png)

When we tried to conceive a model for prediction we were facing some problems:
- the large amount of incidents with 0 or 1 mortal victim. This was a problem because in this case the model tended to always guess with these values, which implied a large amount of error.
- few attacks were  having a large amount of victims (e. g. less than 1% of the attacks has more than 32 victims). Therefore we consider >32 victims outliers and not regarded in our model.

In order to simplify our problem we decided to divide this problem in two subtasks:
1) Predict if the attack has no victims (0 victims); low victim number [1;32[; or high victim number [32;inf[.
2) Predict the number of victims when it is in the low cathegory [1;32[. 

With this approach we need to develop two models, one for each subtask as we can see in Fig. 2.

##### Figure 2 - Strategy for the number of kills prediction.
[![ScreenShot](http://i.imgur.com/aEO5AgLm.png)](http://i.imgur.com/aEO5AgLm.png)

We then started the first task.


### 1) Task 1: Are there mortal victims?

As we can see (Fig.3) the number of attacks "with no victims" and "low victim number" is similar. However there is only a minority of attacks with a "high victim number". Because of this we aim to develop a model that performs good for "with no victims" and "low victim number". We consider attacks with more than 32 victims outliers. 

##### Figure 3 - Frequencies of the number of kills
[![ScreenShot](http://i.imgur.com/yGuXfsF.png)](http://i.imgur.com/yGuXfsF.png)

We build the model for this classification problem.
The algorithm that achieved the best solution was Random Forest. We can see in Fig. 4 and 5 the performance of this algorithm.

##### Figure 4 - Performance of random forest
[![ScreenShot](http://i.imgur.com/BtMKW87.png)](http://i.imgur.com/BtMKW87.png)

##### Figure 5 - Confusion matrix with random forest
[![ScreenShot](http://i.imgur.com/gbKMlVL.png)](http://i.imgur.com/gbKMlVL.png)

We can conclude that the obtained model is good to solve this problem (e. g. has an accuracy of 80%). Besides, we should also point out that it does not perform well for attacks with high number of victims. However, this is not problematic in our point of view, due to the low frequency of this type of attacks.

### 2) Predict the number of victims when it is a "low victim number"

For this specific task we used different algorithms, in the Fig. 4 we can see that the linear regression was the one that performed better. 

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

