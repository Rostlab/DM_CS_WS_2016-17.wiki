# Summary:
* As our first predictive task, we decided to try and fill in the missing area measurement values for the listings using Probabilistic Neural Network. However, the predictions were not very accurate and therefore we decided that they can not cannot be used to fill in the missing values.
* We also downloaded fresh data off the Zoopla server to incorporate into our existing corpus. Around 10,000 listings were added.
# Details of work done:

## Area measurement prediction using PNN
Area measurements were not explicitly provided in the data set, but some property agents mentioned these in the property descriptions, which we were able to then extract by processing the description text and saving as a separate attribute. Area for around 35% of  the listings were attained by this method.
Because we believe that the area measurements for a property being either sold or rented is extremely important in making a decision, we decided to try and find the missing values for this attribute. 
We used the following attributes:
* Property type
* Number of bedrooms
* Property district
* Price
* Area measurement (derived attribute by us, also the target column)

Once we had the predicted values, a mere accuracy of only 0.28 was achieved. we believe this is because of the very small corpus of Area measurements. Thus we have decided to discard this approach and will look for alternatives.

## Price prediction using regression
This week we also tried using Sci-kit-learn in attempt to predict ``property_rental_prices_per_month`` using regression.

### K-means clustering and PCA
First, we decided to look at clustering to get a general idea on how our data set looks.  This was done using the K-means model with the numeric data in our dataset.  For the number of clusters we chose to do five.
To display it in a plot, we created a principle component analysis model in order to reduce the dimensions of the set.

![image of the clusters](https://raw.githubusercontent.com/Rostlab/DM_CS_WS_2016-17/londonre/k-means_clustering_.png)

Here, we can see the distinct clusters.  We can at a later time look into what factors are causing these listings to be listed together in each cluster.

### Regression 
Afterwards, we decided to venture into using regression to predict our ``property_rental_prices_per_month`` variable.