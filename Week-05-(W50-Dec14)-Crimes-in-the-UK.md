# Week 04+05 (W50 Dec14) Crimes in the UK

Note: For unknown abbreviations and terms, please consider the [[glossary|Crimes-in-the-UK---Glossary]]. If anything is missing, just create an issue or write us an email and we will add it.

## Content

1. [Correlations](correlations)

___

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
