###Summary:
* **Categorization by scenes** :  
* **Downloading and cleaning** : The issue from last week arouse due to large memory consumption. Using python csv parser instead of pandas.DataFrame _could_ solve the problem. 
* **Word prediction** : 

###Categorization by scenes:


  
###Downloading and cleaning:
During last week's presentation it has become apparent that the downloading issue is due to high memory consumption. We figured that the python pandas library that has been used in almost all scripts so far consumes much memory since it creates a pandas.DataFrame of the _entire_ csv-file, which costs, of course, a lot of memory. The python csv parser parses a csv file line by line instead of pulling the entire file into memory and reading from there. So, the script has been changed using the python csv- parser (see more info about it here: https://docs.python.org/2/library/csv.html). 


###Word Prediction:


### This week's presentation

