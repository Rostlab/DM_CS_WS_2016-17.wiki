# 0 - Summary
During this week we focused on cleaning up the dataset and gaining a more in-depth understanding by looking at relationships between attributes and taking a closer look at outliers. Even though we made good progress on the cleanup, there is still more work to do. We also created a python script that allows us to create wordclouds and bar charts more easily, including the ability to select multiple intervals (e.g. creating a separate wordcloud from the brand-names of all food items that contain 0-1000, 1001-2000, 2001-max kJ of energy per 100g respectively). [TODO: add overview over outliers]

# 1. Weekly Work
## 1.1 - Dataset cleanup

We managed to remove commata from the end of entries where they didn't belong. [TODO: Describe how we did it, talk about what else we did; I think we cleaned some country info, right?]

The dataset still requires more cleanup. Some attributes contain entries with different units (e.g. "20g", "23 mL", "1 L") that should be converted into one single unit. Some of these entries contain more complex units like [TODO: look up exact example; it was something with 5 words of text or so]. In addition, some information is written in different languages (e.g. Plastik and plastic or Milk and Lait) or spelled differently; some entries use accents while others don't, like laît vs lait.

### 1.1.1 - Dataset summary

The Open Food facts is a database for food products and are for everyone to use and contribute. It contains information about the origin of the various food items, allergens, ingredients, nutritional content etc. It is developed by a non-profit association of volunteers. This database can help us in planning our diets based on requirements of our body.

### 1.1.2 - Dataset description

* Size: 267 MB
* Attributes: 159
* Format: csv
* Entry-count: 106458
* Missing Values: 12818231 cells 