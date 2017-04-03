# Background

Multivariate Bayesian Hierarchical Models are being increasingly investigated to solve problems in finance.  
These models offer potential advantages over many other model types in that they will adapt to new data
automatically over time, and that the researcher does not necessarily need to identify all the factors or
features which are important to the model before model development begins.

# Related work

R has strong support for the [STAN](http://mc-stan.org/) modeling language via the [rstan](https://cran.r-project.org/web/packages/rstan/index.html) package.  We do not feel that there are deficiencies in this 
package, and intend to use it for this project.

# Details of your coding project

This project will be a research replication project where the student will plan to replicate three or more 
papers using Bayesian Hierarchical Models in finance using [rstan](https://cran.r-project.org/web/packages/rstan/index.html).  The replication should follow, to the degree possible, 
the process outlined [here](https://goo.gl/tRzyCP).

The primary goal is to produce a documented, rigorous, replication of three or more papers in this area, including such things as literature review, hypothesis summary, hypothesis tests, and reproducible code (likely as [rmarkdown](http://rmarkdown.rstudio.com/) vignettes.

It is unclear whether this reproducible research should live in its own R package, or be integrated into 
another existing package such as  [PortfolioAnalytics](https://cran.r-project.org/web/packages/PortfolioAnalytics/index.html).

# Expected impact

Reproducible research has its own value, of course.  The primary additional value to the R (finance) community will be a set of fully documented examples of reproduced research backed up with code which can be used to build further models, or fit on other data.  Eventually, this could become the template for a more standardized workflow for creating multivariate Bayesian Hierarchical models, but I do not feel that a GSoC student will be able to get that far in three months.

# Mentors

Brian Peterson (brian@braverock.com) is the primary author of PortfolioAnalytics.

Michael Weylandt 

# Tests

- provide code to demonstrate a multivariate Bayesian Hierarchical model using R and STAN.  It does not need to be on of the target papers for the project, and can be a different model flavor, but must demonstrate skill in R, STAN, and rmarkdown or LaTeX.

# Solutions of tests

Students, please post a link to your test results here.

- Abhinav Gupta: [Test Solution](https://github.com/agrocks23/Bayesian-Hierarchical-Models-in-Finance/tree/master/Tests)
- Yun Yan: Solution webpage (see [here](https://puriney.github.io/gsoc-r-2017-bayes-finance/index.html)) | Source Codes at repo (see [here](https://github.com/Puriney/gsoc-r-2017-bayes-finance/tree/99b1845ac17af181bcc614e42618e80ce7bb52ab))