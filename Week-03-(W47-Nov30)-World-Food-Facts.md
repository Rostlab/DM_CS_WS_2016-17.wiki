# 0 - Summary

* Gathered foods classified as "sweets" or "candy", inspected those sweets & compared them to the rest of our dataset


# 1 - Weekly Work

## 1.1 Gathering and inspecting food classified as "sweets"

The dataset contains a column called "categories_tags". Some of the tags can be used to classify food as "sweets", such as "en:desserts", "en:chocolates" or "en:pies". Using these tags we managed to find 661 sweet foods. Considering there are 106458 foods in the dataset it stands to reason that many sweets are not tagged as such and need to be found by other means.

To achieve that we inspected the sweets we found through tags and compared them to all other items. First we plotted a general comparison. All nutritional values are per 100g, each bar represents the average value of the respective set. Unsurprisingly, sweets contain more sugar and less salt than other foods. What wasn't expected is the higher average nutrition score.
![sweets vs others Comparison](http://i.imgur.com/vIi36wq.png)

Of course these averages can be misleading. For example if cake and pies contain a large amount of carbohydrates and other sweets contain a low amount, the average will show a medium amount of carbohydrates. If we look for items with medium amounts of carbohydrates we will miss both cake/pies and other sweets.

To avoid that mistake we created histograms to examine the distribution of sweets regarding their nutritional values.

![candy_carbs_histo](http://i.imgur.com/4s5NY0G.png)

![candy_sugar_histo](http://i.imgur.com/dhBxs0a.png)

![candy_fat_histo](http://i.imgur.com/tBhJETS.png)