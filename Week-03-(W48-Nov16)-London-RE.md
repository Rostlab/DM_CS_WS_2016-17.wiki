# Week 03 - Summary:
* Numerical Derivations/Visualizations:
This week we focused on gathering useful numerical derivations from our dataset. In turn, to be used for visualizations that would enable a deeper insight into the what our data offers and what further crunching can be done.
* Data cleanup:
Further text pre-processing on the textual description was done and appropriate visualizations developed. 
* Feature derivation:
Apart from that we have also discovered that there are some important features that are not distinctly available in our dataset, but can be derived for the listings from the description.

# Details of work in week 03:

## Numerical Derivations/Visualizations:
This week we focused on making numerical derivations to be able to make concrete conclusions and gain a better understanding of the data at hand. These derivations would help us with the future goals of our project, for this purpose, the following values were defined:
* **Average price of listings by each agent**
* **Average price of listings per N number of rooms**
* **Average price of listings**

Visualizations depicting correlations among different features have also been made. These are:
* Price/Area
* Price/Agent

## Further Data pre-processing:
Last week the html tags had been removed from our dataset to allow easier understanding. However, further processing was still required to be able to gain a better grip. This week the following data cleaning was done:

* **Eliminating special characters:**
There were certain special characters that were just taking up space in the text and would have been a hurdle in the way during the descriptive and analysis phase. For instance, some agents used "____" to separate paragraphs in the property descriptions that they wrote. The following characters were eliminated in the long and short property descriptions:
  a) _
  b) !
  c) *
  d) .
  e) ,
  f) ( and )
  g) 

* **Removing stop words:**
In order to remove words that do not add substance to the description, stop words were removed from the property descriptions. Some further tweaking is, of course, still needed, and a word cloud for the remaining descriptions words was done by use of converting all strings into Bag of Words and term frequency. A threshold level of minimum frequency was used to filter the top most occurring words and then used for making the word cloud, which gave the following result: 

![Word cloud](http://i.imgur.com/QqPkfIu.png)

* **Feature derivations:**
In case of properties, the per unit area measurements is very important for making meaningful conclusions about the listing. However, our data does not distinctly provide this information. However, a lot of the agents in their ads have mentioned the area measurements of the property in the property descriptions. We decided to extract this data from the description and record it as new feature for the properties in our dataset. There are, however, certain issues that we face in taking this approach.
