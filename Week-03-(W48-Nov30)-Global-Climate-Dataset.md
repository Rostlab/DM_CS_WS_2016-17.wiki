# Week 03 (W48 Nov30) Global Climate Dataset

## 1 - Summary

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

## 3 - Goals Achieved This Week
* Merged the datasets GCD and WB from 1960 to 2015
*  

## 4 - Merging of Datasets

We extracted the data of the 5 core features (Tmax, Tmin, PRCP, SNOW, SNWD) of the GCD dataset for the 7 biggest cities of India (Week 02) with 43.87% missing values.  At the same time we extracted all features of the WB dataset with missing values 49.19%.
We converted the data to yearly average for GCD and kept the data from 1960 to 2015. Finally we merged both datasets into one data frame with common index (years). Below is the visualization of our dataframe, that shows the missing values. This visualization accommodates up to 50 labeled variables. Past that range labels begin to overlap or become unreadable, and by default large displays omit them.

[photo of missing]

We observe that we have a big amount of data missing from the cities of India, which results into less accurate conclusions based on data. Further we will try to interpolate some of the missing values of the features.

## 5 - Interpolation of Missing Values






## 8 - Next Week Goals
* Correlate data from the two datasets
* Apply interpolation to missing values
* Extend PCA, spectrum analysis 

## Analysis of Temperature , Precipitation of India's four biggest cities
    ![](http://images.google.de/imgres?imgurl=http%3A%2F%2Fhansacequity.com%2Fimages%2Fmap.jpg&imgrefurl=http%3A%2F%2Fhansacequity.com%2F&h=497&w=1352&tbnid=O1O2tPTkYiYaJM%3A&vet=1&docid=2q_px8wfoBpebM&ei=bRg8WKqZC-fUgAbSlIDgBQ&tbm=isch&iact=rc&uact=3&dur=431&page=0&start=0&ndsp=26&ved=0ahUKEwjqg-Ddr8vQAhVnKsAKHVIKAFwQMwg4KBcwFw&bih=726&biw=1280)
    

## 9 - Presentation Link


## References
1. Menne, M.J., I. Durre, R.S. Vose, B.E. Gleason, and T.G. Houston, 2012:  An overview 
of the Global Historical Climatology Network-Daily Database.  Journal of Atmospheric 
and Oceanic Technology, 29, 897-910, doi:10.1175/JTECH-D-11-00103.1.
2. Menne, M.J., I. Durre, B. Korzeniewski, S. McNeal, K. Thomas, X. Yin, S. Anthony, R. Ray, 
R.S. Vose, B.E.Gleason, and T.G. Houston, 2012: Global Historical Climatology Network - 
Daily (GHCN-Daily), Version 3. [indicate subset used following decimal, 
e.g. Version 3.12]. NOAA National Climatic Data Center. http://doi.org/10.7289/V5D21VHZ
3. http://data.worldbank.org
4. https://www.co2.earth/global-co2-emissions