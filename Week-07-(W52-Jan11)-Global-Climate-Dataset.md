# Week 07 (W52 Jan11) Global Climate Dataset

## 1- Summary
The past few weeks we have been working on the analysis of various emissions that affect the environment and are directly correlated with global warming. At the same time we were trying to detect how the local temperature may be affected not only by the emissions of neighboring countries, but also by the global emissions. This is necessary to set up our prediction model which will have as input the targeted country, the target year and as output the projected temperature in that year as well as the list of biggest contributors to its climate change. In order to do this we have to make several assumptions about our model. After extensive research in various online sources there is no common and explicit conclusion or approach about how emissions are moving around the atmosphere or how long does it take to see the effect of temperature rise due to increased emissions. Based on our analysis we see that emissions increase linearly and in some cases exponentially over the years, while the temperature change rate is increasing linearly with oscillations at the same time. This implies maybe a semi-sinusoidal function to fit in the change. We use this as a base to set up our prediction model. Apart from that, this week we also identified the biggest contributors of emissions as well as the average heating of all the countries based on our data. Following we present our analysis and the correlation results.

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

## 3 - Goals achieved
* 
* 

## 4 - Biggest contributors to emissions

We extracted data about emissions linked to global warming (carbon dioxide, methane, SF6 gas, nitrous oxide, HFC gas) and visualized them on the map based on the countries latitude and longitude with a library on R. We can see the countries with the highest emissions rates, thus the biggest contributors to global warming. As expected USA and China hold the leading position in the emissions. Apart from those, India, Russia, Brazil have also increased emissions but not at the same scale. These countries are also some with the highest population. It makes sense that population is correlated with the emissions in the modern world. Following are the visualized data on maps.

![](https://raw.githubusercontent.com/magiob/DataMining/80ab8a59208141532aa1d1871033d29b42c1afe6/15935130_1443297709015260_1765076755_o.png)

![](https://raw.githubusercontent.com/magiob/DataMining/80ab8a59208141532aa1d1871033d29b42c1afe6/15933891_1443298025681895_369128557_o.png)

![](https://raw.githubusercontent.com/magiob/DataMining/80ab8a59208141532aa1d1871033d29b42c1afe6/15942650_1443297739015257_1325460662_o.png)

![](https://raw.githubusercontent.com/magiob/DataMining/80ab8a59208141532aa1d1871033d29b42c1afe6/15943083_1443297789015252_1303679516_o.png)

## 5 - Correlation of local average temperature (Austria, India) with global emissions

Last week we correlated the average temperature of Austria with the neighboring countries. We could find some noticeable correlation of the total emissions of the neighbors and the temperature of Austria. This time we made use again of the data of previous weeks (climate data for Austria and India) and correlated them with the global emissions. Based on the literature we found, a percentage of emissions can travel through long distances even along oceans through the atmosphere. It is hard to predict though where they will move to as it is affected by a number of complicated factors. With this motivation we decided to correlate the temperature with the regional and global emissions. Following is the correlation analysis for India and Austria respectively. We observe that the correlation results are still not clear, as for some emissions in some regions we have positive correlation, while for others negative or hard to tell. Focusing on the global ones, we can see a slight positive correlation, which is actually the expected result based on the research on climate change.

![](https://raw.githubusercontent.com/magiob/DataMining/2957c35c0d18bf2e91e5e7d13dd056c895820df6/15878051_1191896440866099_550493289_o.png)

![](https://raw.githubusercontent.com/magiob/DataMining/2957c35c0d18bf2e91e5e7d13dd056c895820df6/15902691_1191896454199431_286710648_o.png)

A different more detailed view of the correlation analysis is presented in the following graphs. It is a map visualization of the correlation coefficients for each country separately. Thus, the effect of every country's emissions on the average temperature of Austria. We notice that for some the correlation makes sense, while others do not agree to the expected result. For example we expected a high positive correlation coefficient for USA and China which have the biggest emissions globally, based on the analysis of the previous section. However, this is not the case.

![](https://raw.githubusercontent.com/magiob/DataMining/2957c35c0d18bf2e91e5e7d13dd056c895820df6/15933951_1193510520704691_2130171575_o.png)

![](https://raw.githubusercontent.com/magiob/DataMining/2957c35c0d18bf2e91e5e7d13dd056c895820df6/15934280_1193510527371357_872857458_o.png)

![](https://raw.githubusercontent.com/magiob/DataMining/2957c35c0d18bf2e91e5e7d13dd056c895820df6/15909307_1193510524038024_1537497740_o.png)

![](https://raw.githubusercontent.com/magiob/DataMining/2957c35c0d18bf2e91e5e7d13dd056c895820df6/15877853_1193510530704690_1833773004_o.png)

## 6 - Next Week Goals
* 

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