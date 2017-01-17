# Summary & Index:
In this week we continued the predictive phase of our work. The main conclusions achieved are:

- ...
- ...

## Wiki Status - In progress

## Index 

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

With this approach we need to develop two models, one for each subtask.

### 1) Classify the attack as "with no victims", "low victim number" or "high victim number"

As we can see (Fig.2) the number of attacks "with no victims" and "low victim number" is similar. However there is only a minority of attacks with a "high victim number". Because of this we aim to develop a model that performs good for "with no victims" and "low victim number".

##### Figure 2 - Frequencies of the number of kills
[![ScreenShot](http://i.imgur.com/yGuXfsF.png)](http://i.imgur.com/yGuXfsF.png)

We build the model for this classification problem.
The algorithm that achieved the best solution was Random Forest:

### 2) Predict the number of victims when it is a "low victim number"

For this specific task we used different algorithms, but none of them achieved good results. The example from the neural networks: 

=== Cross-validation ===
=== Summary ===

Correlation coefficient                  0.0001
Mean absolute error                      2.7976
Root mean squared error                  4.5952
Relative absolute error                 97.3914 %
Root relative squared error            103.9877 %
Total Number of Instances            10000     

##### Figure 3- ...
[![ScreenShot](http://i.imgur.com/C7YJowD.png)](http://i.imgur.com/C7YJowD.png)

FOr the REPtrees
=== Cross-validation ===
=== Summary ===

Correlation coefficient                  0.3989
Mean absolute error                      0.0207
Root mean squared error                  0.103 
Relative absolute error                 83.2437 %
Root relative squared error             92.3634 %
Total Number of Instances            10000


# 2 - Terrorist group prediction

# 3 - Geographic prediction


# 4 - Weekly Presentation


# 5 - Perceived Feedback

- ...

