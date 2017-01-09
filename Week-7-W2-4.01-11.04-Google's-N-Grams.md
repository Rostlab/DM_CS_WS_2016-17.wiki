###Summary:
* **Categorization by scenes** : The categorization algorithm was tested to classify scenes from Shakespeare play dataset.  
* **Downloading and cleaning** : Unfortunately, we couldn't get results yet due to problems with accessing the server last week and unexpected termination of screens, which were running the script. Currently, we started the downloading and cleaning scripts again. 
* **Word prediction** : We started working on developing an algorithm for following word prediction.


###Word Prediction:
We decided to predict the word that follows a sample word in the two different contexts of our dataset. Once, we will use our algorithm to predict which word a sample will most likely be followed in a Shakespeare play and once we will predict the following word in terms of Google's NGrams. 

We will write the algorithm as MATLAB code and create a GUI in which a user can type a word and get the following word of both contexts displayed. MATLAB will be used here because the GUI code can be compiled into C code and be used on any machine where the Open Source Matlab runtime is installed (https://de.mathworks.com/products/compiler/mcr.html).

Our first attempt to implement the algorithm will be based on Markov Chains. The idea is very well explained here: https://sookocheff.com/post/nlp/ngram-modeling-with-markov-chains/.
