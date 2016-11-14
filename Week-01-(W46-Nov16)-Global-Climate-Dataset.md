# Week 01 (W46 Nov16) Global Climate Dataset

## Summary

This week we downloaded and explored our datasets. We mainly focused on our main dataset, which the Global Climate Daily Dataset. We examined the features, their types and figured out efficient ways to collect the data, organize in data structures, pre-process them and visualize. We particularly examined a major feature of our dataset (Maximum Temperature), identified problems, figured out transformations to solve some of them by visualizing the features and executing some transformations. Additionally we tried to filter the data to try fit an appropriate distribution. 

## Dataset Stats
**Global Climate Data : Main Dataset**
* Number of files: 100.791
* Format: .dly files (Complete Works Wordprocessing Template)
* Size: 26.5 GB
* Features: 46
* Source Date: 1763 - 2015

**World Bank : Complementary Dataset**
* Number of files: 1
* Format: .csv
* Size: ~15 MB
* Features: 82
* Source Date: 1960 - 2015

## Feauture Types

### Core Feautures
* ID : _Nominal_ (station identification code)
* YEAR : _Integer_  (year of the record)
* MONTH : _Integer_ (month of the record)
* PRCP : _ratio-scaled_ (Precipitation (tenths of mm))
* SNOW : _ratio-scaled_ (Snowfall (mm))
* SNWD : _ratio-scaled_ (Snow depth (mm))
* TMAX : _interval-scaled_ (Maximum temperature (tenths of degrees C))
* TMIN : _interval-scaled_ (Minimum temperature (tenths of degrees C))

* MFLAG : _Nominal_,_Integer_ (measurement flag)
* QFLAG : _Nominal_,_Integer_ (quality flag)
* SFLAG : _Nominal_,_Integer_ (source flag)

Rest of the features also belong to the _Integer_, _Nominal_, _interval-scaled_ and _ratio-scaled_ type. We are not writing them for now due to space restrictions, but might invoke them for analysis-shake in future work.

## Instance Related Issues


