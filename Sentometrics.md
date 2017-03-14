## Background

The sentiment attached to a text is an aggregation of the sentiment in the individual words. The sentometrics package should provide an integrated framework for using various types of weighting approaches (across libraries, across words in a text, across time) to construct a large number of sentiment indices and then optimize the choice of weighting according to a variety of objective functions. 

## Related work

The package provides a unique framework to compute the many types of sentiment measures. The final sentiment measure is an aggregation of the many sentiment measures that exist.
The R package is complementary to the packages [textmining](https://CRAN.R-project.org/package=textmining), [tm](https://CRAN.R-project.org/package=tm) and [tidytext](https://CRAN.R-project.org/package=tidytext). The R package sentometrics will have a dependence with respect to them and use their functionalities to treat the input texts and prepare them for sentiment analysis. Other packages: [RSentiment](https://github.com/cran/RSentiment) and [sentimentr](https://github.com/trinker/sentimentr).

## Details of your coding project

Create the R package sentometrics which has four types of functionality.

First, it can produce attributes to the texts included in the corpus of text provided by the user. The attributes consist of:
1. content in terms of keywords used in the text, 
2. data and time of publication, 
3. structure of the text, and 
4. the sentiment attached to each word in the text based on various word lists. 

Second, it has functionality to aggregate:
1. the words into a sentiment per text,
2. the various sentiment measures obtained using different methodology for the same text
3. the sentiment at different times. 

Third, it needs to have functionalities to evaluate the aggregation in terms of forecasting accuracy.

The package needs to be well documented in terms of test cases and a vignette. 

## Expected impact

Mentors, please explain how this project will produce a useful package for the R community.

## Mentors

[David Ardia](https://github.com/ArdiaD), [Keven Bluteau](https://github.com/keblu) and [Kris Boudt](https://github.com/kboudt)

## Tests

Applicants have to be able to show that they have:

* A good working knowledge of programming in R, Rcpp and C++; 
* A good working knowledge of Roxygen for the documentation;
* A good working knowledge of knitr/LaTeX for the vignette;
* Familiarities with the construction of R packages;
* Good coding standards (Google’s C++ and R style guide);
* Familiarities with text sentiment analysis; 
* Familiarities with packages textmining, tm and/or tidytext. 

Students should show their motivation by following the points below:

* Easy: Create a function to calculate the positive and negative sentiment of a set of text with a time dimension using the tm package. Plot the positive and negative sentiment in time;
* Medium: Create a sentiment engine that identifies the tense of the document (past, present, future) with unsupervised method;
* Hard: Create a sophisticate sentiment engine (lexicon based) leveraging or not the other packages. The engine should differentiate positive and negative sentiment, consider valence words, the tense of the document (past, present ,future), multiple lexicons, and the time dimension.

## Solutions of tests

Students, please post a link to your test results here.
