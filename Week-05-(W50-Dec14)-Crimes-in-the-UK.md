# Week 04+05 (W50 Dec14) Crimes in the UK

Note: For unknown abbreviations and terms, please consider the [[glossary|Crimes-in-the-UK---Glossary]]. If anything is missing, just create an issue or write us an email and we will add it.

## Content

1. [Demographic Data](Demographic Data)
2. [Correlations](correlations)
3. [Follow up: Random forest for predicting crime outcome] (Follow up: Random forest for predicting crime outcome)
4. [Maps] (Maps)
5. [MonetDB and Rapidminer] (MonetDB and Rapidminer)
6. [Next steps] (Next steps)

___

## Demographic Data


## Correlations

The new data we added gave us many interesting correlation possibilities. 
Firstly, we had to prepare our data for the correlation. Therefore, we aggregated our data by local authorities. This means that each row in our table represents statistics from one local authority. The computed table has 175 attributes that have their meaning explained in our [TODO:]. 

We correlated the number of different crime types in a local authorities area with the data from the table described above.We computed the correlation for both the absolut number of each crime type and the number of each crime type pro 10000 persons. To compute the table we used RapidMiner. Our correlation table can be seen here [TODO: upload table]

It can be observed, that usually the correlation values for the crime types pro 10000 persons are smaller than the absolute values. The generated table still needs to be refined by transforming (merging) some of the attributes.
The following observations can be made from the generated correlation_matrix :
* having more cars is negatively correlated the number of crimes.

      Interpretation: People in these areas could have more prosperous live than in other regions and thei are not so predisposed to do a crime
* shopping POIs are positively correlated with rubbery  
* number of POIs is positively correlated with the number of crimes
* more people in their twenties is positively correlated with the number of bicycle thefts.
* the number of christian people is positively with number_criminal_damage[TODO:replace with meaning]
* Chinese ethnicity is positively correlated with the number of crimes


MAP Observations:
inspect possession_weapons_per_1000_persons.png one city very dark

More anti_social behavior in northern UK: anti_social_per_10000_persons.png

## Follow up: Random forest for predicting crime outcome
In our previous Wiki we described our first approach for predicting crimes outcome. we narrowed our experiment to the city of London (~21,500 samples), which we splitted into training and test datasets. We created a random forest with the help of the Scikit-learn Machine Learning library. We chose the following features as an input set: Crime type, number of POIS, and the three most effective outcome types of stop and searches incidents. As a result 10 decision trees were generated with i) cross validation accuracy on the training data set: 59%, ii) accuracy on the test dataset: 95.9%, and iii) weighted F1-score for the prediction model: 0.76478.

As planned, this week we analyzed the random forest and enriched it with the new data. Here are the respective findings:

1. Incorrect accuracy on the test dataset for the city of London:
We discovered a bug in our python code that resulted this high, yet false, prediction accuracy on the test dataset. Instead of comparing the predictions and true values of the test data, we only compared the first binary vector of the encoded crime_type (that was transformed to 15 binary columns using the OneHotEncoder). The correct test data accuracy of the initial random forest is 55.9% and not 95%

2. Enrichment of the data:
 * Input - categorial features: Crime type, postcode, local authority name
 * Input - 174 numerical features:
  * Number of stop and searches within 500m broken down by outcome type, ethnicity, person and vehicle searches.
  * Number of Points within 500m of Interest broken by the respective types.
  * Number of crimes in the respective postcode area broken by crime types
  * Demographic information in the respective local authority as mentioned in section 1
 * Prediction goal: crime outcome
 * Sample size: first we executed the script on the whole dataset ( ~ 35 Million samples). However, after receiving a memory error on the server, we drawn a sample of 5 Million entries

3. New results:
 * Accuracy of training data: 54.8%
 * Accuracy of test data: 55.2% 
 * Weighted F1-score 0.544804294657
 * Confusion matrix:
 * Image first tree:

4. Our current interpretation/conclusion:
We suspected that one can’t properly predict a crime outcome based on the data we have, which doesn’t include essential information about the crime like: Perpetrator’s and victim’s age, ethnicity, criminal and psychological history, witness statements, etc.. . This first prediction experiment confirmed that there are no correlation between the input features and the crime outcome. However, it was interesting to observe that the implemented random forest was not able to reach 65% accuracy (since 65% of the outcome type is “Investigation complete”), but Rapidminer was able to reach this expected number. 

## MonetDB and Rapidminer