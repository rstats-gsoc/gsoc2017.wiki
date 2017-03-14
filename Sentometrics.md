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

Third, it needs to have functionality to evaluate the aggregation in terms of forecasting accuracy…. 
The package needs to be well documented in terms of test cases and a vignette. 

## Expected impact

Mentors, please explain how this project will produce a useful package for the R community.

## Mentors

[David Ardia](https://github.com/ArdiaD), [Keven Bluteau](https://github.com/keblu) and [Kris Boudt](https://github.com/kboudt)

## Tests

Several tests that potential students can do to demonstrate their capabilities for this particular project. Ask some hard questions that will give you insight about how the students write code to solve problems. You’ll see that the harder the questions that you ask, the easier it will be for you to choose between the students that apply for your project! Please modify the suggestions below to make them specific for your project.
•	Easy: something that any useR should be able to do, e.g. download some existing package listed in the Related Work, and run it on some example data.
•	Medium: something a bit more complicated. You can encourage students to write a script or some functions that show their R coding abilities.
•	Hard: Can the student write a package with Rd files, tests, and vigettes? If your package interfaces with non-R code, can the student write in that other language?

## Solutions of tests

Students, please post a link to your test results here.
