## Background

Forecasting economic and financial variables based on the sentiment expressed in the qualitative information available in a large number of texts is a challenging endeavor. It requires transforming the words in the texts into a meaningful sentiment qualification. Then it requires to aggregate the sentiment into an overall sentiment, and importantly aggregate the sentiment values per text per data into a reliable prediction of the variable of interest. There is a voluminous literature on methods of sentiment qualification, sentiment aggregation and the use of sentiment to forecast. Researchers present their contribution often by focusing on only one component, while the practical use of text-based forecasting by deciphering the sentiment in the text that is informative of the variable to forecast requires an integrated approach that can handle with the large dimensionality of the possible sentiment values that can be constructed. 

Ardia, Boudt and Bluteau have built a first version of the code to achieve this. The objective of the Sentometrics GSOC project is to transform this code into a user-friendly package called “Sentometrics”.   

The Sentometrics package should provide an integrated framework for textual sentiment-based forecasting using various types of weighting approaches (across libraries, across words in a text, across time) and sparse regression approaches to map the large number of possible sentiment values that can be obtained into an optimal forecast based a variety of objective functions that can be chosen. 

## Related work

The package provides a unique framework to compute the many types of sentiment measures. The final sentiment measure is an aggregation of the many sentiment measures that exist. The R package is complementary to the packages [textmining](https://CRAN.R-project.org/package=textmining), [tm](https://CRAN.R-project.org/package=tm) and [tidytext](https://CRAN.R-project.org/package=tidytext) in terms of sentiment calculation and the [glmnet](https://CRAN.R-project.org/package=glmnetpackage) for the estimation and selection of the optimal sentiment combinations for forecasting the variable of interest.  The R package Sentometrics will have a dependence with respect to them and use their functionalities to treat the input texts and prepare them for sentiment analysis. Other packages: [RSentiment](https://github.com/cran/RSentiment) and [sentimentr](https://github.com/trinker/sentimentr).

## Details of your coding project

Create the R package Sentometrics which has four types of functionality.

First, it can produce attributes to the texts included in the corpus of text provided by the user. The attributes consist of:
1. content in terms of keywords used in the text, 
2. data and time of publication, 
3. structure of the text, and 
4. the sentiment attached to each word in the text based on various word lists. 

Second, it has functionalities to aggregate:
1. the words into a sentiment per text,
2. the various sentiment measures obtained using different methodology for the same text
3. the sentiment at different times. 

This leads to a possibly hundreds of textual sentiment based predictor variables. The crucial step is then to use the glmnet package for the estimation and selection of the optimal sentiment combinations for forecasting the variable of interest, as well as goodness of fit evaluation:

1. forecast accuracy (visual and tables with different loss functions),
2. attribution analysis of the most contributing texts to the forecast.  

The package needs to be well documented in terms of test cases and a vignette. 

## Expected impact

The package Sentometrics has the ambition to become the go-to package for text-based forecasting. It is an integrated package that should make this analysis as simple as automated ARIMA forecasting using the Box-Jenkins approach: Provide the corpus with time stamps, provide the variable to forecast and an optimized text based forecasting model with predictions and an interpretable estimated forecasting equation will result.  

## Mentors

[Kris Boudt](https://github.com/kboudt), [David Ardia](https://github.com/ArdiaD) and [Keven Bluteau](https://github.com/keblu)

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

* Easy: Create a function to calculate the positive and negative sentiment of a set of text with a time dimension using the tm package. Plot the positive and negative sentiment over time;
* Medium: Create a sentiment engine that identifies the tense of the document (past, present, future) with unsupervised method;
* Hard: Create a sophisticated sentiment engine (lexicon based) leveraging or not the other packages. The engine should differentiate positive and negative sentiment, consider valence words, the tense of the document (past, present ,future), multiple lexicons, and the time dimension.

## Solutions of tests

Students, please post a link to your test results here.
