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

In order to add some demographic data to our dataset, we found data concerning the number of people living in a country, the fuel imports and also the national income. The data we found is provided by World Bank. For the purpose of our work, we subselected the information between 1970 and 2015. Concerning this new features we tried to improve the model in the task of number of kills prediction, as we already explained in the chapter 1.

With this new dataset we tried a new prediction task. We want to understand which features contribute more for the number of terrorist attacks in a country. For this precition task we used as features:

- Year
- country name
- income
- population
- fuel imports

We used as independent variable:
- number of terrorist attacks in the respective year and country

For compute this metric we took into consideration that some countries in some years do not have terrorist attacks. In this case we allocate 0 number of terrorist attacks to the pair country-year.

## 3.1 - Descriptive analyses

We concluded that the frequencies for the number of terrorist attacks in a country are also unbalanced as we can see in the Figure 1.

##### Figure 1 - Frequencies in the number of attacks.
[![ScreenShot](http://i.imgur.com/IxQRORbl.png)](http://i.imgur.com/IxQRORbl.png)

We decided to follow a similar strategy than in the prediction of the number of kills.
We divide this prediction task in two subtasks, as we can see in the Figure 2.

##### Figure 2 - Divide and conquer strategy followed to tackle the number of attacks prediction task.
[![ScreenShot](https://i.imgur.com/JD5Dfs7m.png)](https://i.imgur.com/JD5Dfs7m.png)

## 3.2 - Subtask 1 - Predict if a country in a particular year has terrorist attacks

Predicting if a country in a particular year has terrorist attacks is a classification problem. In this case we are dealing with only two classes: either the country in a particular year has terrorist attacks, either not.
For this subtask, we considered the features already presented in the previous chapter.
We used different models and, using random forests we achieved the confusion matrix that is presented on table 2.

##### Table 2 - Confusion matrix
| classified as -> | zero attacks | some attacks |
|------------------|--------------|--------------|
| zero attacks     | 8037         | 665          |
| some attacks     | 682          | 2742         | 

Several performance metrics were collected in the table 3.

##### Table 3 - Model evaluation
| Class | TP Rate  | FP Rate  | Precision |  Recall | F-Measure |  ROC Area |
|---------------|--------------|--------------|-----------|-----------|-----------|-----------|-----------|
| zero attacks | 0.924  |   0.199  |    0.922  |   0.924  |   0.923   |   0.943 |  
| some attacks | 0.801  |   0.076  |    0.805  |   0.801  |   0.803   |   0.943 |  
| Weighted Avg. | 0.889  |   0.165  |   0.889 |   0.889  |    0.889   |    0.943 | 

We concluded that this model has a different performance for both classes, however even in the case of the more uncommon class, we have 0.80 of true positives rate, therefore using random forest for this problem seems to be a good solution.

## 3.3 - Subtask 2 - Predict the number of terrorist attacks

After excluding the number of countries that do not have terrorist attacks in a certain year, we end up with around 3000 instances. In this case we use several different algorithms. We got the best results with the REPTree algorithm. We present it on the table 4.

##### Table 4 - Model evaluation
| Metrics | Value |
|------------------------------|------------|
| Correlation coefficient      | 0.76       | 
| Mean Absolute error          | 28.16      | 
| Root mean sq. error          | 92.59      |
| Relative absolute error      | 53.14%     | 
| Root relative sq. error      | 65.04%     |

Besides, we also analyse which feature is contributing more for the number of terrorist attacks.
We used a method for attributes seaching. The name of the attribute evaluator is CfsSubset Eval with the search method Exhaustive Search (Weka). The selected attributes were 3:
- Year
- Country_Name
- fuel_import 

Indeed, after removing the other not selected features (income and population) the performance results remained almost the same, as we can see in table 5.

##### Table 5 - Model evaluation
| Metrics | Value |
|------------------------------|------------|
| Correlation coefficient      | 0.76       | 
| Mean Absolute error          | 27.79      | 
| Root mean sq. error          | 92.42      |
| Relative absolute error      | 52.44%     | 
| Root relative sq. error      | 64.92%     |   

# 4 - Weekly Presentation

...

# 5 - Perceived Feedback

- ...

