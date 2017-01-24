# Week 10 (W4 Jan25) Crimes in the UK

Note: For unknown abbreviations and terms, please consider the [[glossary|Crimes-in-the-UK---Glossary]]. If anything is missing, just create an issue or write us an email and we will add it. A list of our data attributes can be found [here](https://github.com/Rostlab/DM_CS_WS_2016-17/wiki/Crimes-in-the-UK-Data-Attributes).

## Content

1. ...

***
## Predicting Number of Crimes

Concerning our [first prediction goal](https://github.com/Rostlab/DM_CS_WS_2016-17/wiki/Week-07-%28W51-Dec28%29-Crimes-in-the-UK) to predict the number of crimes between 09/2011 and 09/2016, we have run several prediction algorithms that are available in RapidMiner using different settings and parameters. Then, we have evaluated the model and its performance.

Our general RapidMiner-process looks as following:

![](https://github.com/chaoran-chen/data-mining-lab-ws1617-crimes-in-uk/blob/master/wiki/week-10/general-process.png?raw=true)

* Retrieve data: We have worked both with the MSOAs (~7200 tuples) and LSOAs (~35,000 tuples), thereby, the data were retrieved from CSV files.
* Select Attributes: three types of attributes were used:
    - The attribute that should be predicted: number_crimes or number_robbery or number_bulgary ...
    - Demographic data: 150 attributes in case of MSOA and 100 attributes in case of LSOA, which are selected by a [feature selection algorithm](Week-09-%28W2-Jan18%29-Crimes-in-the-UK#feature-selection).
    - Number of points of interst: the total number as well as for 36 categories
* Set Role: Here, we set the attribute that should be predicted and "msoa_code"/"lsoa_code" as ID.
* Split Data: We have split the data in a training set (70%) and a test set (30%).
* Cross Validation: See below.
* Apply Model: This operator takes the test set and uses the learned model to predict the values.
* Generate Attributes: We computed the squared error for every tuple in the test set.
* Performance: It computes various performance measures.


Inside of the Cross Validation, there is on the one side the training operator...

![](https://github.com/chaoran-chen/data-mining-lab-ws1617-crimes-in-uk/blob/master/wiki/week-10/cross-validation-training.png?raw=true)

... and on the other side the operators to measure the performance for a validation iteration:

![](https://github.com/chaoran-chen/data-mining-lab-ws1617-crimes-in-uk/blob/master/wiki/week-10/cross-validation-testing.png?raw=true)

We have worked with the Deep Learning, Linear Regression, Polynomial Regression and SVM operator, and after testing different parameters, we found that Deep Learning with MSOA performs best. We have tried to find patterns for mispredictions by looking into the data manually. Thereby, we used the squared error that we have computed with the Generate Attribute operator. In the following map, the gray areas were used for training and the remaining areas for testing, and the redder the area the worst the prediction. Unfortunately, we could not found any pattern.

![](https://github.com/chaoran-chen/data-mining-lab-ws1617-crimes-in-uk/blob/master/wiki/week-10/misprediction-map.png?raw=true)

For the model, the most important variables are:

* Number of cars in households with the household type "Other"
* Number of public service buildings
* Number of shopping supermarkets
* Number of atomates
* Number of other shopping facilities
* Number of males between 35 and 49 who have no cars in the household.

In total, we got the following performance result:

* Root mean − squared error: 1424
* Root relative - squared error: 37.3%
* Correlation (between the predicted and actual value): 93.5%

![](https://github.com/chaoran-chen/data-mining-lab-ws1617-crimes-in-uk/blob/master/wiki/week-10/prediction-result.png?raw=true)

We have also run the prediction for every crime_type - the performance of all of those predictions were quite similar.

**Violence and sexual offences**

![](https://github.com/chaoran-chen/data-mining-lab-ws1617-crimes-in-uk/blob/master/wiki/week-10/prediciton-result-number_violence_sexual_offences.png?raw=true)

**Criminal demage and arson**

![](https://github.com/chaoran-chen/data-mining-lab-ws1617-crimes-in-uk/blob/master/wiki/week-10/prediction-result-number_criminal_demage.png?raw=true)