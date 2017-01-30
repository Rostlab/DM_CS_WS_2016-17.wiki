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
- fuel import
- income

We concluded that with this variables in the model the results got a little bit better, as we can see in the Table 1.

##### Table 1 - Comparison between the different strategies
| Linear Regression Evaluation | first approach  | bucket|      limit | demographic features |
|------------------------------|------------|------------|------------|----------------------|
| Correlation coefficient      | 0.39       | 0.45       | 0.39       |0.39       |
| Mean Absolute error          | 2.54       | 5.32       | 0.39       |0.39       |
| Root mean sq. error          | 4.10       | 6.96       | 6.90       |0.39       |
| Relative absolute error      | 88.53%     | 84.18%     | 89.11%     |0.39       |
| Root relative sq. error      | 92.82%     | 89.62%     | 92.07%     |0.39       |

We concluded that the first approach (1.1 - bucket) allowed us to slightly improve the results from the last week. However, in the second one (1.2 - limit) that was not the case. After conducting these different experiments, we also tried with different algorithms (e. g. REPtree, Multilayer Perceptron), and also different Feature Selection techniques (e. g. PCA, ReliefF), without any improvement in the model.
We then concluded that probably we do not have some features that would be important for this prediction task.



# 2 - Terrorist group prediction



# 3 - World bank dataset


# 4 - Weekly Presentation

...

# 5 - Perceived Feedback

- ...

