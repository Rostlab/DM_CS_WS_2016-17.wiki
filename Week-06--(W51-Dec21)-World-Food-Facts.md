# 0 - Summary   
Previous week we looked into attributes "Sugar" and "Energy" distribution in beverages and now we tried to use other attributes to calculate the Nutrition Grade in beverages ( the formula for calculating Nutrition grade given by [Nutrition Grade Formula](http://fr.openfoodfacts.org/score-nutritionnel-france) ). Based on the website, the formula for calculating the Nutritional score were sent to openfoodfact contributor by the team of Professor Hercberg. This formula has been the subject of studies and adaptations for the French market.   
To find Nutrition Grade in beverages, we need to find the value of "**Sugars per 100g**", "**Energy per 100g**", "**Fruits, Nuts, Vegetables per 100g**" then put it into the threshold that the website given, after that we could see the Nutrition Grade in the beverages, except beverages that contains "Milk". Based on [Nutrition Grade Formula](http://fr.openfoodfacts.org/score-nutritionnel-france) website the formula for calculating beverages that contains "Milk"  we need to use formula  for calculating other beverages products Nutrition Grade. So then we also looked into "**Saturated Fat per 100g**", "**Sodium per 100g**", "**Fibre per 100g**", "**Protein per 100g**".   
   
## 1. Weekly Work   
### 1.1 We divided beverages into 5 categories, such as:   
* Soda Drinks    :   
 * Coca Cola   
 * Sprite   
 * Pepsi   
 * Diet Coke   
* Morning Drinks :   
 * Milk   
 * Chocolate Milk   
 * Coffee Drink   
 * Chocolate Drink   
* Healthy Drink  :   
 * Tea   
 * Juice   
 * Smoothie   
* Protein and Energy Drink :   
 * Protein Shake, Body building   
 * Power Drink   
* Other Drinks :   
 * Alcoholic Drink   
 * Sirop   
 * Coconut Drink