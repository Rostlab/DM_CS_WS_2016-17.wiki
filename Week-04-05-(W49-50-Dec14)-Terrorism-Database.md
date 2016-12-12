# Summary & Index:


## Wiki Status - concluded

## Index 
###[**1 - Targets of terrorism description**](https://github.com/Rostlab/DM_CS_WS_2016-17/wiki/Week-03-(W48-Nov30)-Terrorism-Database#1---targets-of-terrorism-description-1)
####[**1.1 - Research Questions**](https://github.com/Rostlab/DM_CS_WS_2016-17/wiki/Week-03-(W48-Nov30)-Terrorism-Database#11---research-questions-1)


# Weekly work 

# 1 - Groups of terrorists description

### 1.1 - Research Questions

### 1.5 Clustering of Terrorist groups
Using the reduced set of interesting terrorist groups, we performed clustering based on various parameters. 
Clustering methodology: K-means clustering. 
Processing of raw data: 1-hot-encoding of the categorical variables (weapontype[1-4], targettype[1-3], attacktype[1-3]) was done and a profile was created for each group based on the frequency of each type. 
K-means clustering algorithm was applied on the group profiles with different values of k, to obtain meaningful cluster centers. 

#### 1.5.1 Based on Weapons Used 
In the [**figure below**](http://i.imgur.com/hYyVALT.png) we can see the description of the cluster centers. 
![Description of cluster centers](http://i.imgur.com/hYyVALT.png)

We can classify the groups into 3 major categories (with some of the major groups):

a. Firearms Users: Boko Haram, Communist Party of India - Maoist (CPI-Maoist), New People's Army (NPA), Kurdistan Workers' Party (PKK), Liberation Tigers of Tamil Eelam (LTTE)

b. Explosives Users: Taliban, Shining Path (SL), Islamic State of Iraq and the Levant (ISIL), Farabundo Marti National Liberation Front (FMLN), Revolutionary Armed Forces of Colombia (FARC)

c. Incendiary Users: Sandinista National Liberation Front (FSLN), Muttahida Qami Movement (MQM), Animal Liberation Front (ALF), Earth Liberation Front (ELF), Jamaat-E-Islami (Bangladesh)
(Number of events for this category is low ~100)

#### 1.5.2 Based on Attack type 
In the [**figure below**](http://i.imgur.com/aftVEPB.png) we can see the description of the cluster centers. 
![Description of cluster centers](http://i.imgur.com/aftVEPB.png)

We can classify the groups into 4 major categories (with some of the major groups):

a. Bombers: Shining Path (SL), Islamic State of Iraq and the Levant (ISIL), Farabundo Marti National Liberation Front, Basque Fatherland and Freedom (ETA), National Liberation Army of Colombia (ELN)

b. Armed Assaulters: Taliban, Boko Haram, Communist Party of India - Maoist (CPI-Maoist), Kurdistan Workers' Party (PKK), Liberation Tigers of Tamil Eelam (LTTE)

c. Mixed (Most frequent style - Assassinations): Revolutionary Armed Forces of Colombia (FARC), Irish Republican Army (IRA), New People's Army (NPA), Al-Shabaab, Al-Qaida in the Arabian Peninsula (AQAP)

d. Infrastructure/Facility Attackers: Animal Liberation Front (ALF), Earth Liberation Front (ELF), United Front for Democracy Against Dictatorship, Independent Armed Revolutionary Commandos (CRIA), Senki ("Battle Flag")
(Number of events is low ~100)

#### 1.5.3 Based on Target type 
In the [**figure below**](http://i.imgur.com/LbYBZxp.png) we can see the description of the cluster centers. 
![Description of cluster centers](http://i.imgur.com/LbYBZxp.png)

We can classify the groups into 6 major categories (with some of the major groups):

a. Police: Taliban, African National Congress (South Africa), Al-Gama'at al-Islamiyya (IG), Algerian Islamic Extremists, Islamic Salvation Front (FIS)
(Private Citizens and property are the secondary point of attack for this group, followed by Government(General) and Businesses)

b. Business: Basque Fatherland and Freedom (ETA)', 1905), ('Corsican National Liberation Front (FLNC)', 627), ('Tupac Amaru Revolutionary Movement (MRTA)', 522), ('Dev Sol', 233), ('Red Brigades', 212)]
(Businesses are the secondary point of attack for this group, followed by Government(General) and Private Citizens and property)

c. Mixed (Most frequently attacks Citizens): Shining Path (SL), Farabundo Marti National Liberation Front (FMLN), Revolutionary Armed Forces of Colombia (FARC), Irish Republican Army (IRA), Communist Party of India - Maoist (CPI-Maoist)
(Government(General), Businesses and Police are also often attacked)

d. Private Citizens and Property: Islamic State of Iraq and the Levant (ISIL), Boko Haram, Al-Qaida in Iraq, Death Squad, Moro Islamic Liberation Front (MILF)
(They also sometimes attack Governments and Businesses)

e. Government (General): Independent Armed Revolutionary Commandos (CRIA), Popular Militia (Colombia), Supporters of Ex-President Gamsakhurdial, Tamil Nadu Liberation Army, All Burma Students' Democratic Front (ABSDF)
(Low number of events ~10)

f. Government (Diplomatic): Justice Commandos for the Armenian Genocide, Croatian Nationalists, Islamic Jihad Group (IJG), Maruseido (Marxist Youth League), Union of Congolese Patriots (UPC)
(Also attacks Private Citizens and Property. Number of incidents are low ~10)

# 2 - Exploratory analysis - continuation

### 2.1 - Variable doubtterrorism 

### 2.2 - Define main variables

### 2.3 - Variables that should be handle as one

# 3 - Action on Previous Feedback 

# 4 - Weekly Presentation

# 5 - Perceived Feedback

#### Professor wrote