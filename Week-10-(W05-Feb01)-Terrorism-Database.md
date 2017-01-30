# Summary & Index:
In this week we continued the predictive phase of our work. The main conclusions achieved are:

- ...

# Wiki status: still being written

# Weekly work 

## Index 
###[**1 - Number of kills prediction**](https://github.com/Rostlab/DM_CS_WS_2016-17/wiki/Week-09-(W04-Jan25)-Terrorism-Database#1---number-of-kills-prediction-1)

# 1 - Number of kills prediction

We concluded that it would be better if we develop two models for prediction of the number of victims as we can see in Fig. 1.

##### Figure 1 - Strategy for the number of kills prediction.
[![ScreenShot](http://i.imgur.com/8KKv2JPm.png)](http://i.imgur.com/8KKv2JPm.png)

We continue with this prediction task, focusing on the second part: predicting the number of victims.
For this subtask, we are only considering the attacks with victims in the range [1;32[.
In the previous week, we already concluded that it would be important to make a more balanced dataset, with buckets and equal frequencies of this buckets.

In the present week we decided to add three different features related with demographic data.
The features are:
- population
- fuel importation
- income

We concluded that with this variables in the model the results got slightle better, as we can see in the Table 1.

##### Table 1 - Comparison between the different strategies
| Linear Regression Evaluation | first approach  | bucket|      limit | demographic features |
|------------------------------|------------|------------|------------|----------------------|
| Correlation coefficient      | 0.39       | 0.45       | 0.39       |0.47       |
| Mean Absolute error          | 2.54       | 5.32       | 0.39       |5.31       |
| Root mean sq. error          | 4.10       | 6.96       | 6.90       |6.92       |
| Relative absolute error      | 88.53%     | 84.18%     | 89.11%     |83.52%       |
| Root relative sq. error      | 92.82%     | 89.62%     | 92.07%     |88.91%       |

In this week, other experiments were conducted. We tried to work with a smaller sample, which was a professor recommendation. Sometimes this can have a better result due to the more appropriate balance between sample size and number of features.
We can conclude that for this prediction task we were not able of improving the results. 



# 2 - Terrorist group prediction



# 3 - World bank dataset


# 4 - Weekly Presentation

...

# 5 - Perceived Feedback

- ...

