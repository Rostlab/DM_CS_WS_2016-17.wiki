# Week 9 (W1 Jan18) Crimes in the UK

Note: For unknown abbreviations and terms, please consider the [[glossary|Crimes-in-the-UK---Glossary]]. If anything is missing, just create an issue or write us an email and we will add it. A list of our data attributes can be found [here](https://github.com/Rostlab/DM_CS_WS_2016-17/wiki/Crimes-in-the-UK-Data-Attributes).

## Content

1. [Feature Selection](#deature-selection)

***
## Geographical Granularity

-As we have written in [[Week 07 (W51 Dec28) Crimes in the UK]], we want to examine the connection between the demographic structure of an area and the number of crimes. Thereby, there area a lot of possibilities to divide UK in areas. Some area types are described in [[Week 03 (W48 Nov30) Crimes in the UK]], furthermore we have also experimented with "Local Authory Areas" during the last weeks and months. Each of the granularities have certainly some advantages; for example, we wanted to use postcode areas at the beginning of the lab, because it is a well known area type, and it is easy to find out which postcode a certain location has.
-
-Unfortunately, there are very few data about postcode areas available. Thus, we have decided to use MSOA and LSOA instead; for them, there are tons of data provided from the [census 2011](https://www.nomisweb.co.uk/census/2011).
-
-As preparation to predict the number of crimes in such an area, we firstly have computed the attributes using the datasets we already had:
-
-* Number of crimes broken down to the crime types
-* Number of stop and searches in total as well as for each ethnicity, age range and outcome
-* Number of point of interests in tatal as well as for 36 categories
-
-For the computation, we have downloaded the boundaries of the areas ([MSOA](http://geoportal.statistics.gov.uk/datasets/826dc85fb600440889480f4d9dbb1a24_0), [LSOA](http://geoportal.statistics.gov.uk/datasets/da831f80764346889837c72508f046fa_0)) from the Open Geography Portal and performed the calculations using PostGIS.
-
-A MSOA has an average size of 21km² and a LSOA an average size of 4km². Here is a map of the centrum of London where the border of MSOA are black: (Open the images in a new tab to see them in a larger size!)
-
-![MSOA](https://raw.githubusercontent.com/chaoran-chen/data-mining-lab-ws1617-crimes-in-uk/master/wiki/week-09/ausschnitt_london_1.png)
-
-Here are the LSOA (red borders):
-
-![LSOA](https://raw.githubusercontent.com/chaoran-chen/data-mining-lab-ws1617-crimes-in-uk/master/wiki/week-09/ausschnitt_london_2.png)
-
-In the following map, the points of interests are displayed as circles. The white triangles are locations, where a crime was marked:

-![POI+Crimes](https://raw.githubusercontent.com/chaoran-chen/data-mining-lab-ws1617-crimes-in-uk/master/wiki/week-09/ausschnitt_london_3.png)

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
* Start working on the next prediction goals.