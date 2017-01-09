###Summary:
* **Categorization by scenes** : The categorization algorithm was tested to classify scenes from Shakespeare play dataset.  
* **Downloading and cleaning** : Unfortunately, we couldn't get results yet due to problems with accessing the server last week and unexpected termination of screens, which were running the script. Currently, we started the downloading and cleaning scripts again. 
* **Word prediction** : We started working on developing an algorithm for following word prediction.

###Downloading and cleaning:

The Downloading is still progressing on the server. Unfortunately due to the memory issues, the running processes have been killed and had to be restarted. Since an error had ocurred during the time we were not able to log in no cleaned tables are available yet.

###Word Prediction:

We decided to predict the word that follows a sample word in the two different contexts of our dataset. Once, we will use our algorithm to predict which word a sample will most likely be followed in a Shakespeare play and once we will predict the following word in terms of Google's NGrams. 

We will write the algorithm as MATLAB code and create a GUI in which a user can type a word and get the following word of both contexts displayed. MATLAB will be used here because the GUI code can be compiled into C code and be used on any machine where the Open Source Matlab runtime is installed (https://de.mathworks.com/products/compiler/mcr.html).

Our first attempt to implement the algorithm will be based on Markov Chains. The idea is very well explained here: https://sookocheff.com/post/nlp/ngram-modeling-with-markov-chains/.
This algorithm can be used for our Tasks 4) and 2). 
In 2) we want to analyze by which words Shakespeare words could have been replaced according to Google's N-Grams. Our first idea was to always take the second word of the bigram and search for all words that precede that second word in Google's N-Grams. This will be extremely time consuming. With the Markov Algorithm we can establish a probability model of which words will most likely precede and follow our sample in both contexts - Shakespeare and Google's N-Gram database. We can then analyze the replacements over time. 
In task 4) we want to predict predecessors and successors of samples. So we will fuse these two tasks and program a GUI which will give us results for these two tasks.
