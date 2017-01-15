# 0 - Summary

We changed our method of evaluating how good our predictions are from accuracy to precision/recall/f1-score. Accuracy is nearly meaningless because the vast majority of items in our database are going to be true negatives if we predict chocolate, thus inflating accuracy even if our prediction performs poorly on predicting actual chocolate items.

Next we visualized chocolates to see whether we could find clusters that would indicate whether chocolates can be predicted.

Then we created a random forest for predicting dark chocolate instead of all chocolate types and applied the above to it as well in addition to trying out different combinations of attributes for prediction. 

# 1 - Weekly Work

## 1.1 Predicting Dark Chocolate
- regular choc did poorly on new metrics
- regular choc didnt look promising on visualization (add images here)
- made a dark choc forest, played around with prediction-attributes, describe how well it did in comparison (mention #of_chocolates vs #of_dark_chocolates in total)

# 2 - Future Work