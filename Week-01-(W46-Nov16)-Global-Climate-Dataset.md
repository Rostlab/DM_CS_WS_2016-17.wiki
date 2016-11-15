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

## Data Structure and Collection
Our dataset consists of many .dly files. Each .dly file contains data for one station. The name of the file corresponds to a station's identification code.  For example, "USC00026481.dly" contains the data for the station with the identification code USC00026481.

In order to make use of our dataset we decided to merge the .dly files into one using `cat * > merged_dataset.dly`
Then using data frames, every entry contains all the measurements of a station for all the available dates.
Additionally, we decided to create a script to directly download the desired dataset for any station from the source through ftp.

The format of a typical entry looks like the following: 
`‘X1': 'CA002303986198503PRCP   90  C    0  C    0  C    0  C    4  C    0  C    2  C    8  C    0  C   80  C    0  C    0  C    0  C    0  C    0  C   12  C  122  C  186  C    0  C    0  C    0T C    0  C    0  C   57  C   13  C    0  C    0  C    0  C    0  C   26  C    0  C'`

where CA002303986198503PRCP is the ID. First two letters, declare the country (here Canada), next 11 characters contain the station-specific ID, next 4 the year of the record, next 2 the month of the record and finally last 4 characters describes the element measured. These records repeat for all the available features and for 31 days for each (!) wether measurements were taken or not. The rest of the columns contain values and flags. Each entry has the format VVVVF1F2F3, a sequence of 4 numbers followed by the 3 different flags (optional).

## Instance Related Issues

1. There are missing values for many days and there are missing values for meteorological elements. The missing values are marked with -9999. There are obvious outliers for our data.
2. Flags are not important to our purposes, as they contain information about the conditions and efficiency of the measurements. They can be integers or alphabetical or blank if there are none. They need to be filtered out. An issue arises here if they are integers (ex. 0, 6, 7) as there might be conflict with the actual values of the elements and lead to faulty or noisy data.
3. There are values of the elements for every day of the month in each record. However, there are 31 values each time, and depending on the number of days each month has, the remaining are missing. This creates an issue in data structures and corrupts the actual date representation in the visualization.



