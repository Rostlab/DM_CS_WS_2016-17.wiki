# Week 09 (W54 Jan25) Global Climate Dataset

## 1- Summary

<p align="justify">This week we worked further on our prediction model and fixed some mistakes of the previous week. We followed three approaches for our prediction model: 
i) Predict emissions over the years with linear regression of a rolling window to deal with the concept drift. 
ii) Employs PLSR to predict average temperature rise according to emissions rate. 
iii) Use of auto-regression model for time series to predict temperature over the years. 
We split our data into training, testing and validating. For i) we followed a 3-fold validation, while for ii) PLSR a 10-fold validation. The results are pretty satisfying achieving small mean square error. What we need to do further is combine our 3 distinct models to derive more accurate predictions and conclusions for specific locations.</p>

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

<p align="justify">According to our analysis of previous weeks linear regression seemed a good fit for the purpose of modeling emissions over the years for most cases. Last week however our approach gave bad results. This is because we trained for a wide number of years and tried to predict a pretty big range also. More specifically, we split our data and we trained from 1960 to 2006 and tried to predict 2007-2016 with linear regression. As a result we had a huge mean least square error, because we did not take into account the concept drift. This week we implemented linear regression (scikit-learn Python library) with a rolling window of 3 years. We also tried a 5 years window, but 3 years provided more accurate results. We applied a 3-fold validation and tried to predict our test data point for year 2016. The accuracy for 2016 prediction of CO2 emissions in Brazil was really good. We achieved a 0.04% relative error and and mean square error of 67182.82. </p>

![](https://scontent.xx.fbcdn.net/v/t34.0-12/16244259_10154729584860269_1860160609_n.png?oh=1aa1d81ba73ccc61ba56882e4baa7f5d&oe=5889A031)

## 4 - Prediction of average temperature rise based on emissions
<p align="justify">
We employed PLSR to predict the average temperature rise based on the distinct and total emissions. PLSR is a method for relating two data matrices, X and Y, by a linear multivariate model, but goes beyond traditional regression in that it models also the structure of X and Y. PLSR derives its usefulness from its ability to analyze data with many, noisy, collinear, and even incomplete variables in both X and Y [www.libpls.net]. What we did is take the mean of all aggregated emissions of all years for a country and correlate it with average temperature rise for that specific country to quantify the effect of climate warming. We will also do the same for all emissions of all countries at a specific year and correlate it with a local temperature rise. We followed a 10-fold validation for this purpose. Our results for predicting the average temperature rise for two countries (Azerbaijan and Panama) are shown in the following graph. Fitted value is the one of PLSR, while observed is the actual value from our data. PLSR gives us the total error based on weights we get. The estimated mean square prediction error of our PLSR model is 0.035. </p>

![](https://scontent.xx.fbcdn.net/v/t35.0-12/16196748_1209679902421086_1412061947_o.jpg?oh=64f0c73fe2b6d79e4507dd3e2370f152&oe=5889B9D8)

## 5 - Prediction of country temperatures over the years
<p align="justify">
Finally we attempted to predict directly the average local temperature, based on the temperature trend of previous years independent of emissions. In order to predict the temperature of a country over the years we employed an auto-regression model for time series. We trained data from 1960 to 2015 and tried to validate with data of 2016. The results achieved were satisfactory with mean square error of 0.255. This model could work as an extra validation point for our previous two models. 
More specifically we attempted to predict the average temperature of India. We cleaned and structured the Avg.Temperature Data for India till 2015 and we tried to predict temperature for 2016 using an Autoregression Model for Time Series Forecasting (AR from statsmodels library). </p>
<p align="justify">
Autoregression is a time series model that uses observations from previous time steps as input to a regression equation to predict the value at the next time step. It is a very simple idea that can result in accurate forecasts on a range of time series problems.
A regression model, such as linear regression, models an output value based on a linear combination of input values.
For example: </p>
yh = b0 + b1*X<br/>
Where yh is the prediction, b0 and b1 are coefficients found by optimizing the model on training data, and X is an input value.<br/>

<p align="justify">
This technique can be used on time series where input variables are taken as observations at previous time steps, called lag variables.

For example, we can predict the value for the next time step (t+1) given the observations at the last two time steps (t-1 and t-2). As a regression model, this would look as follows: </p>

X(t+1) = b0 + b1*X(t-1) + b1*X(t-2)

X(t+1) = b0 + b1*X(t-1) + b1*X(t-2)

<p align="justify">
Because the regression model uses data from the same input variable at previous time steps, it is referred to as an autoregression (regression of self). </p>

**A line Plot of Dataset with example of Data** :

![]( https://github.com/SinghAbhilasha/Time-Series/blob/master/Screen%20Shot%202017-01-24%20at%203.23.28%20PM.png)

**To check if there is an autocorrelation in our time series dataset** :

Temperature data (t) on the x-axis against the temperature on the previous year (t-1) on the y-axis. 

![]( https://github.com/SinghAbhilasha/Time-Series/blob/master/Screen%20Shot%202017-01-24%20at%203.35.57%20PM.png)

<p align="justify">
We can see a large ball of observations along a diagonal line of the plot. It clearly shows a relationship or some correlation.

Next, we divided our data in test data and training data , test data Contains last 7 years from 2009 to 2015 and Training Data contains all other data. </p>

**Autoregression  model giving Mean Squared error** = 0.255

year 2009 - predicted=24.519, expected=24.650 <br/>
year 2010 - predicted=24.544, expected=24.406 <br/>
year 2011 - predicted=24.481, expected=25.147 <br/>
year 2012 - predicted=24.441, expected=25.051 <br/>
year 2013 - predicted=24.467, expected=24.416 <br/>
year 2014 - predicted=24.507, expected=24.641 <br/>
year 2015 - predicted=24.459, expected=25.413


**and Graph Looks like**: 

![]( https://github.com/SinghAbhilasha/Time-Series/blob/master/Screen%20Shot%202017-01-24%20at%203.48.02%20PM.png)

According to this model the predicted average temperature for India in 2016 is **24.457** degrees Celsius.

## 6 - Overview
<p align="justify">
Our models gave satisfactory results. However, several assumptions were made about the contribution of the emissions to temperature rise, concerning the geographical distance of the emissions source and their effect on specific locations. For example, the case of China emissions affecting all countries uniformly. In addition to this, we assume the trend of rising emissions and temperature will keep going on like previous years. All these are necessary to create our models, although they might not totally have a valid physical point. We deal with the concept drift through a regression of rolling window, and it seems to provide low errors in our tests, in compare to previous week when we did not use it. Further, we need to adapt the models of predicting the impact (emissions, temperature rise) on specific locations, taking into account a distance parameter. Finally, we need to combine our models, meaning: the model of predicting emissions over the years feed the model of PLSR for predicting average temperature rise according to emissions rates. Finally, compare the latter prediction with the prediction of the model of predicting temperature over the years. In addition to this, our final model will show the biggest contributors-countries to a specific country's temperature rise (based on their emissions and distance to the country).</p>

## 7 - Next Week Goals
* Divide into best and worst case scenario
* Combine models and finalize prediction models

## 8 - Presentation Link
[https://docs.google.com/presentation/d/1CG5PhNvzAhNSg_LmW62u7ZPe5yFdyQU20gcYnohhBxc/edit#slide=id.g20b4ecb7a4_0_0](https://docs.google.com/presentation/d/1CG5PhNvzAhNSg_LmW62u7ZPe5yFdyQU20gcYnohhBxc/edit#slide=id.g20b4ecb7a4_0_0)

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