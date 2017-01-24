# 0 - Summary  

We visualized clustering around attributes we can use for prediction for white chocolate, milk chocolate and all foods and updated the visualization for dark chocolate to be more concise and include more attributes. We looked into using more attributes for prediction, including attributes that aren't numbers, but the high amount of N/A values made this futile.

Next we built random forests for white chocolate and milk chocolate, which don't perform as well as our predictor for dark chocolate. We might remove the white chocolate predictor as we have very few samples of white chocolate.  [work in progress: assembling the three forests to create one predictor of chocolate & comparing that to our original chocolate predictor]

# 1 - Weekly Work

## 1.1 Visualization of attributes to find clusters for prediction

![all-foods](http://i.imgur.com/FWDkJzs.png)
First we created this visualization of all foods as a reference value, since clusters are only useful for prediction if they're unique to the item we want to predict.

![Dark-Chocolate](http://i.imgur.com/fxXbbXP.png)
We already visualized dark chocolate last week, but used several different graphs and fewer attributes. Now we have all of them in one graph. We can see clearly that especially salt and proteins in dark chocolate differ greatly from the distribution of all foods and should therefore be useful for predicting dark chocolate.

![White-Chocolate](http://i.imgur.com/zLnOhni.png)
All attributes differ from the distribution of all foods. In salt and fat white chocolate is very similar to dark chocolate, whereas it seems to differ in sugar and carbohydrates. This could also be due to the low number of white chocolate samples.

![Milk-Chocolate](http://i.imgur.com/THRwXhA.png)
Milk chocolate seems very similar to dark chocolate, except that there are fewer items with low sugar or carbohydrates. Also the cluster around fat is tighter.


## 1.2 Random Forests for White Chocolate and Milk Chocolate

First we created a random forest to predict white chocolate using energy, fat, sugar, salt, carbohydrates and proteins. The prediction quality was very poor:

* recall: 0.133
* precision:  1.0
* f1_score:  0.235

We tried different combinations of attributes and adding new attributes like the nutrition score. We also tried using a larger forest (500 trees instead of 100). Sadly, all of these made the prediction quality even worse. We also looked into using non-number attributes like the packaging, but the high amount of N/A values reduced the sample size too much. This is especially a problem for white chocolate, as we only have 76 samples of white chocolate in our database. Due to this low number we are considering to just drop white chocolate prediction altogether.

Next we created a random forest to predict milk chocolate. After some optimization we found that we got the best f1-score using sugar, salt, fat, energy and proteins (no carbohydrates) and 500 instead of 100 trees for prediction. Using these parameters we achieved the following results:

* recall: 0.487
* precision:  0.661
* f1_score:  0.561

Recall below 50% is unsatisfying. If we remove energy as a prediction attribute, we can boost recall in exchange for precision with a marginally lower f1-score:

* recall: 0.504
* precision:  0.628
* f1_score:  0.560

## 1.3 Combining the chocolate sub-type predictors into one chocolate predictor

# 2 - Future Work