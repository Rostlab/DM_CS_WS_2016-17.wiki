* Proposer: Imke Helene Drave - @ImkeHelene - imke.drave@tum.de
* Team:
  0. Imke Helene Drave @ImkeHelene
  0. Bibigul Shektybaeva @brosequartz
  0. Ishaan Raj @ishaanraj
  0. Muhammad Asad @muhammadasad1
* Votes: 1. @brosequartz, 2. @magiob, 3. @avradips, 4. @muhammadasad1, 5. @vivek-sethia

1. **❗Please all teammates write your username handles**
2. **‼️ so far the terrorism dataset had already 4 members. Lothar and I will have to carefully decide on the number of teammates per group. Very much ideally, only one group holds 4 team members**


## Summary

A data set that contains all N-grams for N from 1 to 5 taken from the Google Books corpus. It is a publicly available data set.  
N-gram models can be used for various tasks such as spelling correction, text recognition, word breaking, text summarization and even machine learning.


## Prediction Goals

* Which word will most likely follow e.g _Hello_ (or any other example word you choose)?
* How did our diction change over the years? Meaning, which words or phrases disappeared / changed over the years?
* Which words are most commonly used? 
* In which year was a certain text written? How exact is the answer we can retrieve from mining over N-grams?
* ...


## Weekly Progress
[[Week 1 W45 46 9.11 16.11   Google's N Grams]] -- Summary:
* Shakespeare Plays dataset is proposed for text analysis based on Google N-Grams
* This project will focus on British uni- and bi-grams
* Uni-grams were extracted from Shakespeare Plays dataset
* As first test subset uni-grams starting from letter t were explored
* Visualisations for Google N-Grams and Shakespeare Plays datasets were constructed

## Long Description

An N-gram is a sequence of N consecutive segments of a text, e.g. for the sentence "_Everyday friendly cows eat grapes._" All the 2-grams that can be found are
* Everyday friendly,
* friendly cows,
* cows eat and
* eat grapes.
One can now search for all N-grams in an entire book or any other text corpora. What comes out is what is called an N-gram model that can be used for various tasks, as mentioned before. 
In 2009 Google started to collect all 1- to 5-grams from the Google Books corpus and established a huge database. 

The dataset contains multiple tables for various languages, including british and american english, english fiction, german, chinese, hebrew, ... .

The tables are sorted by N (1 to 5) and alphabetically. Within the tables, the N-grams are sorted chronologically and the items of the database are of the following structure:

_ngram_ TAB _year_ TAB _match-count_ TAB _page-count_ TAB _volume_count

So, if we have, for example, these  two lines from a unigram model:
circumvallate   1978   335    91
circumvallate   1979   261    91, 
 
we can read it as:
In _1978_ the word _circumvallate_ appeared a total of _335_ times in _91_ distinct samples from Google Books.

The entire set is very large (2.2 TB) but, it would not make sense to examine across languages. Also, it makes sense to answer the prediction questions to just pick one to two different N's. This would then yield a reasonably sized database (e.g. the british english bigrams data is approximately 100-120 GB of size).

## Links

The datasets can be downloaded here:
http://storage.googleapis.com/books/ngrams/books/datasetsv2.html

There exists a python application that enables downloading user-defined subsets:
https://pypi.python.org/pypi/google-ngram-downloader/
