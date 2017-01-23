# Summary & Index:
In this week we continued the predictive phase of our work. The main conclusions achieved are:

- ...

# Wiki status: on progress

# Weekly work 

# 1 - Number of kills prediction

In the last week we concluded that it would be better if we develop two models for prediction of the number of victims as we can see in Fig. 1.

##### Figure 1 - Strategy for the number of kills prediction.
[![ScreenShot](http://i.imgur.com/8KKv2JPm.png)](http://i.imgur.com/8KKv2JPm.png)

We continue with this prediction task, focusing on the second part: predicting the number of victims.
For this subtask we are only considering the attacks with victims in the range [1;32[.
In the previous week we already concluded that it would be important to make a more balanced dataset in what concerns to the number of victims. We then decided to better analyse the frequencies distribution within this set (Fig. 2).

##### Figure 2 - Frequencies of the number of kills in the range [1;32[
[![ScreenShot](http://i.imgur.com/XIw1U0Z.png)](http://i.imgur.com/XIw1U0Z.png)

We concluded that we should have a better balance between smaller and larger values, and see if this allows us to improve the model results.

We tested several different approaches:
- Undersample each of these buckets and have 1000 instances in each.
- Assure that each integer value has 500 or less instances in the dataset.

## 1.1 Undersample each bucket of data

To better understand this procedure, the achieved result is presented in the Fig. 3.

##### Figure 3 - Strategy of assuring that each folder is represented with 1000 instances.
| Bucket                                           | N          |
|--------------------------------------------------|------------|
| 1                                                | 1000       |
| [2;4[                                            | 1000       |
| [4;8[                                            | 1000       |
| [8;16[                                           | 1000       |
| [16;32[                                          | 1000       |

The real frequencies achieved for each integer value are presented in the Fig. 4

##### Figure 4 - Real frequencies in the sample, after balancing the buckets.
[![ScreenShot](http://i.imgur.com/DC8FrPt.png)](http://i.imgur.com/DC8FrPt.png)

## 1.2 Limit the number of repetitions for each integer value

In the previous section we undersample the data in a way that some values were still much more represented than the other. We then decided to assure that we would also test a more uniform distribution.
To better understand this procedure, the achieved result is presented in the Fig. 5.

##### Figure 5 - Real frequencies in the sample, after Limit the number of repetitions for each integer value.
[![ScreenShot](http://i.imgur.com/8P19tsN.png)](http://i.imgur.com/8P19tsN.png)

In the next subchapter we analyse the results achieved with this two different strategies.

## 1.3 Achieved results

As we can see in the Figure 6, the achieved results overcome the ones we had in the previous week.

##### Figure 6 - Comparison between the different undersampling strategies
| Linear Regression Evaluation | last week  |1.1 - bucket|1.2 - limit |
|------------------------------|------------|------------|------------|
| Correlation coefficient      | 0.39       | 0.45       | 0.39       |
| Mean Absolute error          | 2.54       | 5.32       | 5.36       |
| Root mean sq. error          | 4.10       | 6.96       | 6.90       |
| Relative absolute error      | 88.53%     | 84.18%     | 89.11%     |
| Root relative sq. error      | 92.82%     | 89.62%     | 92.07%     |

We concluded that the first approach (1.1 - bucket) allowed us to slighty improve the results from the last week. However in the second one (1.2 - limit) that was not the case. After conducting these different experiments, we also tried with different algorithms (e. g. REPtree, Multilayer Perceptron), and also different Feature Selection techniques (e. g. PCA, ReliefF), without any improvement in the model.
We then concluded that probably we do not have some features that would be important for this prediction task.

# 2 - Terrorist group prediction

During this week we also started researching on the prediction of the terrorist group, given the characteristics of the attack. This prediction task has 2 motivations behind it:

- Terrorist groups may not claim responsibility right away (or even never): our model can help tracking terrorists groups before they claim responsibility, in order (for example) for the police to track faster active cells of that terrorist group and catch potential perpetrators preparing to be on the run.
- Terrorist groups may claim responsibility falsely: our model can help detect terrorist groups that claim attacks they were not responsible for (which they may advertise for propaganda purposes) and help finding the real perpetrators.

## 2.1 - Methodology Definition

For this prediction task, we dropped all attacks that were marked as doubtful as whether they should be considered terrorist attacks or not. We also made a manual selection of the "real terrorist groups" by using search engines (for example, "Palestines" should not be considered a terrorist group) and we kept terrorist groups that were marked as "Other".

The top 10 most frequent groups worldwide are represented in the table below:

| Terrorist group                                  | Incidents  |
|--------------------------------------------------|------------|
| Other                                            | 14695      |
| Taliban                                          | 4762       |
| Shining Path (SL)                                | 4134       |
| Islamic State of Iraq and the Levant (ISIL)      | 2372       |
| Farabundo Marti National Liberation Front (FMLN) | 2129       |
| Revolutionary Armed Forces of Colombia (FARC)    | 2037       |
| Basque Fatherland and Freedom (ETA)              | 1903       |
| Irish Republican Army (IRA)                      | 1884       |
| Boko Haram                                       | 1700       |
| Communist Party of India - Maoist (CPI-Maoist)   | 1612       |

During this prediction task we used the following features:
- Year of the attack (Numeric)
- Existence of multiple attacks (Boolean)
- Success or not of the attack (Boolean)
- Existence of suicide regarding one or more perpetrators (Boolean)
- Number of perpetrators (Numeric)
- Number of perpetrators captured (Numeric)
- Number of killings (Numeric)
- Number of wounded (Numeric)
- Number of hostages kidnapped (Numeric)
- Asked ransom amount (Numeric)
- Paid ransom amount (Numeric)
- Number of released hostages (Numeric)
- Type of the attack (Categorical)
- Type of the target (Categorical)
- Nationality of the victims (Categorical)
- Type of the weapon (Categorical)
- Subtype of the weapon (Categorical)

The categorical features were encoded using One-hot enconding (meaning they were transformed in the boolean variables).

In order to solve this prediction problem, we divided the dataset according to the geographic region of the attack (12 in total) and modeled the problem as a multi-classification problem by building a different model for each regional sub-dataset and considering 5 different classes as the 4 terrorist groups with more incidents in each region, plus one class that includes all the other groups in each region ("Other").

We then trained a Random Forest model (using a One-vs-All Multiclass Classifier) for each geographical region (using the Training (60%), Validation (20%), Test (20%) methodology).

## 2.2 - Results

The accuracies over the Validation set are presented below::

| Geographical region | Accuracy fraction | Accuracy value |
|-----------------------------|-------------------|----------------|
| Sub-Saharan Africa          | 1040/1121         | 0.92774308653  |
| Middle East & North Africa  | 1488/1655         | 0.899093655589 |
| South Asia                  | 2058/2323         | 0.885923374946 |
| Central America & Caribbean | 681/770           | 0.884415584416 |
| North America               | 179/224           | 0.799107142857        |
| Western Europe              | 1141/1433         | 0.796231681786 |
| Southeast Asia              | 530/675           | 0.785185185185 |
| South America               | 1707/2177         | 0.784106568672 |
| Australasia & Oceania       | 9/12              | 0.75 |
| Eastern Europe              | 27/43             | 0.627906976744 |
| Central Asia                | 6/10              | 0.6            |
| East Asia                   | 17/32             | 0.53125        |

Given the high accuracy of the model when predicting terrorist groups in South Asia, as well as the high number of correctly predicted instances, we decided to study further the model in this geographic region.

### 2.2.1 - South Asia study case

First it's important to analyze the frequencies of the different classes in this region, which is presented below:

| Terrorist group                                | Incidents |
|------------------------------------------------|-----------|
| Taliban                                        | 4762      |
| Other                                          | 2790      |
| Communist Party of India - Maoist (CPI-Maoist) | 1612      |
| Liberation Tigers of Tamil Eelam (LTTE)        | 1085      |
| Tehrik-i-Taliban Pakistan (TTP)                | 990       |
| People's Liberation Front (JVP)                | 377       |

It's noticeable from this table that the classes "Taliban" and "Other" are the most dominant ones. An analysis of the confusion matrix (on the figure below) reveals that the model is balanced even with the class unbalance here. 

##### Figure 6 - Confusion matrix of the predicted group.
[![ScreenShot](http://i.imgur.com/haQzPyK.png)](http://i.imgur.com/haQzPyK.png)

# 3 - World bank dataset

In order to add some demographic data to our dataset we found the demographic data concerning the number of people living in a country, the fuel consumption and also the national income, that is provided by World Bank.
For the purpose of our work, we subselected the information between 1970 and 2015.
Concerning this new features we have in mind we plan for the next week:
- add this features to the nkill prediction regression model.
- try some more exploratory analysis.

# 3 - Weekly Presentation

https://docs.google.com/presentation/d/1IjsYMErD8Y69cW_of0e7M-JQgaChe7Z5S5RQw7QWSzU/edit?usp=sharing

# 4 - Perceived Feedback

- ...

