# Week 9 (W1 Jan18) Crimes in the UK

Note: For unknown abbreviations and terms, please consider the [[glossary|Crimes-in-the-UK---Glossary]]. If anything is missing, just create an issue or write us an email and we will add it. A list of our data attributes can be found [here](https://github.com/Rostlab/DM_CS_WS_2016-17/wiki/Crimes-in-the-UK-Data-Attributes).

## Content

1. [Feature Selection](#deature-selection)

***

## Feature Selection

Last week we automatically parsed all the LSOA and MSOA data that was available from the census 2011. After merging the downloaded files we had 130244 features for each MSOA. 

We prepared the data for our [first prediction goal](https://github.com/Rostlab/DM_CS_WS_2016-17/wiki/Week-07-%28W51-Dec28%29-Crimes-in-the-UK). Thus, we did a feature selection where we have chosen the 150 most relevant features for predicting the number of crimes. For this, we used the python libary "scikit learn". The feature selection we did is based on univariate statistical tests. We used the [mutual_info_regression](http://scikit-learn.org/stable/modules/generated/sklearn.feature_selection.mutual_info_regression.html#sklearn.feature_selection.mutual_info_regression) function that relies on nonparametric methods based on entropy estimation from k-nearest neighbors distances. Now, we have 150 Features, sorted by relevance, which we will use for the first prediction goal. The features can be found [here](https://github.com/chaoran-chen/data-mining-lab-ws1617-crimes-in-uk/blob/master/wiki/week-09/SelectedFeatures.log).

### Difficulties

The same as the "Google's N Grams" team, we were not able to use the server. The server always killed our process. However, we used our own powers and created a monster VM in Microsoft Azure that we used to compute the feature selection. It took 340 minutes, with an average RAM usage of 33Gb, to compute the feature selection.

## Evaluation

Effects of demographic structure on criminal behaviour:
Anomaly detection
Stop and Search Probability for a person that visits an area
Qualitative assessment of police forces

## Next steps
    * Testing different algorithms on the dataset that we prepared this week for the first prediction goal.
    * Afterwards, we will compare the different algorithms and choose a winner.
    * Start working on the next prediction goals