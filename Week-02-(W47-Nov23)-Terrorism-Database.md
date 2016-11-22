# 0 - Summary:

# 1 - Weekly work
## 1.1 - Dataset organization & description

### 1.1.1 - Dataset summary
The Global Terrorism Database provides a set of instances that describe terrorist attacks from 1970 until 2015, worldwide. This topic is very popular nowadays due to the terrorist attacks ocurring in the past years. Despite being a hard task, predict the ocurrence of terrorist attacks is the most thrilling question that this dataset can provide insight about.

### 1.1.2 - Dataset description

* Size: 73.9 MB
* Attributes: 137
* Rows: 156 773
* Format: xlsx
* Incidents from 1970 to 2015

## 1.2 - Descriptive analysis of the instances and features

### 1.2.1 Correlation analysis
Number of Kills vs Attack Type
1 = ASSASSINATION 2 = ARMED ASSAULT 3 = BOMBING/EXPLOSION 4 = HIJACKING 5 = HOSTAGE TAKING (BARRICADE INCIDENT) 6 = HOSTAGE TAKING (KIDNAPPING) 7 = FACILITY / INFRASTRUCTURE ATTACK 8 = UNARMED ASSAULT 9 = UNKNOWN
![Number of kills vs attack type](http://i.imgur.com/PW63PSJ.png)

Number of kills vs Number of perps
![Number of kills vs Number of perps](http://i.imgur.com/nEpYmiH.png)

Success vs Number of kills
![Success vs Number of Kills](http://i.imgur.com/7vXHG8k.png)

Success vs Number of perps
![Success vs Number of perps](http://i.imgur.com/FFraoc9.png)

## 1.3 - Missing values


## 1.4 - Outliers
Very few events in history have resulted in >1000 deaths.  

## 1.5 - Insights and ideas

....
## 1.6 - Which groups of terrorists are active between 1970 and the present?

In order to understand how terrorist attacks evolved over the years, we decided to analyze the active periods of terrorist groups in several regions. We define here active period of a terrorist group as the time period between the first recorded attack and the last in the terrorism database.

It's important to notice that 44% of the terrorist attacks don't have you information regarding the group/individuals behind it, with the field being filled with the keywords "Unknown" or "Other". Also, 3% of the terrorist attacks are not associated with an organized terrorist group ("Unaffiliated Individual(s)"). Given the scope of this analysis both these situations were not considered in this chapter.

For all of the plots present in this chapter, the top 30 terrorist attacks with bigger active periods were considered. Information regarding the number of attacks was also added in the plot (next to the organization's name).

### 1.6.1. Global data





<img src="http://imgur.com/D381Kcr.png" width="600">

#### Related Variables:

#### Clustering:

#### Possible prediction tasks:

#### Visualization:

#### Tasks:


#### Other: 


## 1.6 - Weekly Presentation

## 1.7 - Action on Previous Feedback
* Discrepancies seen in some plots due to ordering used by python dict. Data backs up the plots. The axes need to be sorted. 
* Missing data report: 
Around 30 columns are very sparse. 
![Missing data per column](http://i.imgur.com/OglhADa.png)

## 1.8 - Perceived Feedback
