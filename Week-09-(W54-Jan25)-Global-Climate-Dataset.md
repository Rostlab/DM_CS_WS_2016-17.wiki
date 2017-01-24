# Week 09 (W54 Jan25) Global Climate Dataset

## 1- Summary

This week we worked further on our prediction model and fixed some mistakes of the previous week. We followed three approaches for our prediction model: 
i) Predict emissions over the years with linear regression of a rolling window to deal with the concept drift. 
ii) Employs PLSR to predict average temperature rise according to emissions rate. 
iii) Use of auto-regression model for time series to predict temperature over the years. 
We split our data into training, testing and validating. For i) we followed a 3-fold validation, while for ii) PLSR a 10-fold validation. The results are pretty satisfying achieving small mean square error. What we need to do further is combine our 3 distinct models to derive more accurate predictions and conclusions for specific locations.

## 2 - Dataset Stats
**Global Climate Data (GCD) : Main Dataset**
* Number of files: 100.791
* Format: .dly files (Complete Works Wordprocessing Template)
* Size: 26.5 GB
* Features: 46
* Source Date: 1763 - 2015

**World Bank (WB) : Complementary Dataset**
* Number of files: 1
* Format: .csv
* Size: ~15 MB
* Features: 82
* Source Date: 1960 - 2015

## 3 - Prediction of emissions over the years

According to our analysis of previous weeks linear regression seemed a good fit for the purpose of modeling emissions over the years for most cases. Last week however our approach gave bad results. This is because we trained for a wide number of years and tried to predict a pretty big range also. More specifically, we split our data and we trained from 1960 to 2006 and tried to predict 2007-2016 with linear regression. As a result we had a huge mean least square error, because we did not take into account the concept drift. This week we implemented linear regression with a rolling window of 3 years. We also tried with 5 years, but 3 provided more accurate results. We also applied a 3-fold validation and tried to predict our test data point for year 2016. The accuracy for 2016 prediction of CO2 emissions in Brazil was really good. We achieved a 0.04% relative error and and mean square error of 67182. 

## 4 - Prediction of average temperature rise based on emissions

We employed PLSR to predict the average temperature rise based on the distinct and total emissions. PLSR is a method for relating two data matrices, X and Y, by a linear multivariate model, but goes beyond traditional regression in that it models also the structure of X and Y. PLSR derives its usefulness from its ability to analyze data with many, noisy, collinear, and even incomplete variables in both X and Y [www.libpls.net]. What we did is take the mean of all aggregated emissions of all countries and correlate it with average temperature rise for a specific country to quantify the effect of climate warming. We followed a 10-fold validation for this purpose. Our results for predicting the average temperature rise for two countries (Azerbaijan and Panama) are shown in the following graph:

![](https://scontent.xx.fbcdn.net/v/t35.0-12/16196748_1209679902421086_1412061947_o.jpg?oh=64f0c73fe2b6d79e4507dd3e2370f152&oe=5889B9D8)

## 5 - Prediction of country temperatures over the years
Finally we attempted to predict directly the average local temperature, based on the temperature trend of previous years independent of emissions. In order to predict the temperature of a country over the years we employed an auto-regression model for time series. We trained data from 1960 to 2015 and tried to validate with data of 2016. The results achieved were satisfactory with mean square error of 0.255. This model could work as an extra validation point for our previous two models. For example,  

## 6 - Overview

Our models gave satisfactory results. However, several assumptions were made about the contribution of the emissions to temperature rise, concerning the geographical distance of the emissions source and their effect on specific locations. For example, the case of China emissions affecting all countries uniformly. In addition to this, we assume the trend of rising emissions and temperature will keep going on like previous years. All these are necessary to create our models, although they might not totally have a valid physical point. We deal with the concept drift through a regression of rolling window, and it seems to provide low errors in our tests, in compare to previous week when we did not use it. Further, we need to adapt the models of predicting the impact (emissions, temperature rise) on specific locations, taking into account a distance parameter. Finally, we need to combine our models, meaning: the model of predicting emissions over the years feed the model of PLSR for predicting average temperature rise according to emissions rates. Finally, compare the latter prediction with the prediction of the model of predicting temperature over the years.

## 7 - Next Week Goals
* Divide into best and worst case scenario
* Combine models and finalize prediction models

## 8 - Presentation Link


## References
1. Menne, M.J., I. Durre, R.S. Vose, B.E. Gleason, and T.G. Houston, 2012:  An overview 
of the Global Historical Climatology Network-Daily Database.  Journal of Atmospheric 
and Oceanic Technology, 29, 897-910, doi:10.1175/JTECH-D-11-00103.1.
2. Menne, M.J., I. Durre, B. Korzeniewski, S. McNeal, K. Thomas, X. Yin, S. Anthony, R. Ray, 
R.S. Vose, B.E.Gleason, and T.G. Houston, 2012: Global Historical Climatology Network - 
Daily (GHCN-Daily), Version 3. [indicate subset used following decimal, 
e.g. Version 3.12]. NOAA National Climatic Data Center. http://doi.org/10.7289/V5D21VHZ
3. WB Dataset - http://data.worldbank.org
4. Correlation Analysis - http://sphweb.bumc.bu.edu/otlt/MPH-Modules/BS/BS704_Multivariable/BS704_Multivariable5.html
5. Climate change impacts on Austrian ski areas, Robert Steiger & Bruno Abegg ([Link](http://www.zobodat.at/pdf/IGF-Forschungsberichte_4_0288-0297.pdf))
6. HFCs? Curbing Them Is Key to Climate-Change Strategy (Op-Ed), Hallie Kennan, Energy Innovation: Policy and Technology ([Link](http://www.livescience.com/38519-refrigerant-hfcs-devastating-to-climate.html))
7. How do we know more CO2 is causing warming? ([Link](https://www.skepticalscience.com/empirical-evidence-for-co2-enhanced-greenhouse-effect.htm))
8. [Does CO2 always correlate with temperature (and if not, why not?)](https://www.skepticalscience.com/co2-temperature-correlation.htm)
9. [Earth itself is telling us there’s nothing to worry about in doubled, or even quadrupled, atmospheric CO2](http://images.google.de/imgres?imgurl=http%3A%2F%2Fnoconsensus.files.wordpress.com%2F2011%2F05%2Fimage1.png&imgrefurl=https%3A%2F%2Fwattsupwiththat.com%2F2011%2F06%2F02%2Fearth-itself-is-telling-us-there%25E2%2580%2599s-nothing-to-worry-about-in-doubled-or-even-quadrupled-atmospheric-co2%2F&h=464&w=728&tbnid=gYUsrd5307Kh7M%3A&vet=1&docid=xveKUdso0rpENM&ei=QeRzWM-HCIfuUs3OoLgG&tbm=isch&client=ubuntu&iact=rc&uact=3&dur=140&page=8&start=170&ndsp=23&ved=0ahUKEwiPrIvt5bXRAhUHtxQKHU0nCGc4ZBAzCFooWDBY&bih=671&biw=1301)
10. [China Exports Pollution to U.S., Study Finds](https://www.nytimes.com/2014/01/21/world/asia/china-also-exports-pollution-to-western-us-study-finds.html?_r=0)