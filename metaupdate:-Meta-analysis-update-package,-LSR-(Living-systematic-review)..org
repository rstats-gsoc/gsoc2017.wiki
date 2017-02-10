** Background
The current systematic reviews approaches present some inaccuracies due to the out-of date of the systematic reviews. Living systematic review is a new approach to deal with this problem. The main idea  is keep up to date the systematic review as new research becomes available. Our approach to a living systematic review will implemented in an R package. 

The R package we propose (metaupdate) will be available on CRAN to be used for anyone who want a easy and effective way to display a living systematic review available in a web-based display. This allows to reach to a wider community because it is free and one of the most used statistical software.

Three main task are needed to have an effective living systematic review; contains dynamic reports,  available online and updated frequently. The package we propose will cover these tree task integrated in a friendly web based environment for the final user. 

This package is not a new meta analysis package instead will be flexible enough to read different output models from the most used meta-analysis packages in R, organize the information and display the  results in an user driven interactive dash board. The main function of this package will display a modern web-based application for update a living systematic review. This package combines the power of R and shiny to get a dynamic reports and up to date meta-analysis results remaining user friendly.


** Related work
There are a lot of packages in R to do meta-analysis =meta=, =metafor=, =metanet= among others.
 but there is not R package to do a Living Systematic Review (LSR). 

Most of the meta-analysis packages focused on fit models and visualize the results but as far as we know there is not a package that allows to get living systematic review. 

** Details of your coding project

- *Tidy data*: a couple of functions would be expected to facilitate the data structure after fitting a meta-analysis model with the most used R packages.  

- *Visualization*: With the model information some interactive visualizations will be available using =ggplot2=, =plotly= and =shiny= packages. Interactive visualization is relevant in LSR because we want the user to explore the results from different updates and be able to check the information mousing over the plot.
- *Report =kntr=* easy display to do an update report based on LSR proposed structure.

The final user product our package will provide is a web application using =shiny= with three modules or tabsets, 

1)	Report: this first tablset will display an environment to make an interactive report using kntr. You will write your update report in the web application to be available online and the user can download the report in different formats as they need it. Also the previous reports will be available to be modified using the shiny interactive functionalities.

2)	Pairwise meta-analysis: In this second tabset the main results from a pairwise meta-analysis will be displayed. The user can interact in the application to self discover the main results, selecting the update results and treatments to explore. Model fit and interactive plots will be available.

3)	Network meta-analysis: If network meta analysis is needed this third tabset will be available. The main results from a network meta-analysis will be displayed. The user can interact in the application to self discover the main results, selecting the update results to explore. Model fit and interactive plots will be available.




** Expected impact
Since will be the first R package to do a LSR we expect an important impact in the systematic review community. This package will facilitate and organize all the information together to have a real update for any long term meta-analysis


** Mentors

- Dr Heike Hofmann, Visualization, statistical computing 
- Dr Annette O'Connor, meta-analysis, systematic review

** Tests

NA

** Solutions of tests

NA