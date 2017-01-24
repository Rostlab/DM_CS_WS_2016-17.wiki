# Week 09 (W54 Jan25) Global Climate Dataset

## 1- Summary

This week we worked further on our prediction model and fixed some mistakes of the previous week. We followed three approaches for our prediction model: i) Predict emissions over the years with linear regression of a rolling window to deal with the concept drift. ii) use of auto-regression model for time series to predict temperature over the years. iii) employs PLSR to predict average temperature rise according to emissions rate. 
We split our data into training, testing and validating. For i) we followed a 3-fold validation, while for PLSR a 10-fold validation. The results are pretty satisfying achieving small least square error. What we need to do further is combine our 3 distinct models into one to form more accurate conclusions.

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
According to our analysis of previous weeks linear regression seemed a good fit for this purpose. Last week however our approach gave bad results.

## 4 - PLSR

## 5 - Abhi


## 6 - Next Week Goals
* Combine models and finalize prediction model

## 7 - Presentation Link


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