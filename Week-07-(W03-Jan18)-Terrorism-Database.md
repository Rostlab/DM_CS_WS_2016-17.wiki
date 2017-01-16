# Summary & Index:
In this week we started the predictive phase of our work. The main conclusions achieved are:

- A preliminary experience in predicting the number of victims achieved good results.
- In the future it is also important to know how to predict the terrorist group.

## Wiki Status - Concluded waiting for feedback

## Index 

# Weekly work 

# 1 - Number of kills prediction

##### Figure 1 - Frequencies of the number of kills
[![ScreenShot](http://i.imgur.com/q3FO23r.png)](http://i.imgur.com/q3FO23r.png)

##### Figure 2 - Frequencies of the number of kills
[![ScreenShot](http://i.imgur.com/k7AStX9.png)](http://i.imgur.com/k7AStX9.png)

Sub problem

FOR Naive bayes:

=== Stratified cross-validation ===
=== Summary ===

Correctly Classified Instances       96196               76.6203 %
Incorrectly Classified Instances     29353               23.3797 %
Kappa statistic                          0.5302
Mean absolute error                      0.2547
Root mean squared error                  0.4109
Relative absolute error                 51.446  %
Root relative squared error             82.5816 %
Total Number of Instances           125549     
Ignored Class Unknown Instances               6995     

=== Detailed Accuracy By Class ===

               TP Rate   FP Rate   Precision   Recall  F-Measure   ROC Area  Class
                 0.77      0.237      0.727     0.77      0.748      0.85     [1,inf[
                 0.763     0.23       0.802     0.763     0.782      0.821    0.0
Weighted Avg.    0.766     0.233      0.768     0.766     0.767      0.834

=== Confusion Matrix ===

     a     b   <-- classified as
 43527 13029 |     a = [1,inf[
 16324 52669 |     b = 0.0

For Random Forest

=== Stratified cross-validation ===
=== Summary ===

Correctly Classified Instances      101464               80.8163 %
Incorrectly Classified Instances     24085               19.1837 %
Kappa statistic                          0.6118
Mean absolute error                      0.245 
Root mean squared error                  0.3674
Relative absolute error                 49.4807 %
Root relative squared error             73.847  %
Total Number of Instances           125549     
Ignored Class Unknown Instances               6995     

=== Detailed Accuracy By Class ===

               TP Rate   FP Rate   Precision   Recall  F-Measure   ROC Area  Class
                 0.777     0.166      0.793     0.777     0.785      0.881    [1,inf[
                 0.834     0.223      0.82      0.834     0.827      0.856    0.0
Weighted Avg.    0.808     0.197      0.808     0.808     0.808      0.867

=== Confusion Matrix ===

     a     b   <-- classified as
 43942 12614 |     a = [1,inf[
 11471 57522 |     b = 0.0

ADABOOST

=== Stratified cross-validation ===
=== Summary ===

Correctly Classified Instances       92907               74.0006 %
Incorrectly Classified Instances     32642               25.9994 %
Kappa statistic                          0.4622
Mean absolute error                      0.3718
Root mean squared error                  0.4202
Relative absolute error                 75.0973 %
Root relative squared error             84.46   %
Total Number of Instances           125549     
Ignored Class Unknown Instances               6995     

=== Detailed Accuracy By Class ===

               TP Rate   FP Rate   Precision   Recall  F-Measure   ROC Area  Class
                 0.581     0.129      0.786     0.581     0.668      0.799    [1,inf[
                 0.871     0.419      0.717     0.871     0.786      0.786    0.0
Weighted Avg.    0.74      0.289      0.748     0.74      0.733      0.792

=== Confusion Matrix ===

     a     b   <-- classified as
 32838 23718 |     a = [1,inf[
  8924 60069 |     b = 0.0



# 2 - Terrorist group prediction

# 3 - Geographic prediction


# 4 - Weekly Presentation


# 5 - Perceived Feedback

- ...

