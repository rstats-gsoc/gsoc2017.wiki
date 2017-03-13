# Risk and Performance Standard Errors for Serially Correlated Returns

This project is focused on developing a Risk/Performance Standard Errors (RPSE) package that implements a new methodology based on statistical influence functions and generalized linear model with elastic net for gamma distributions GLM-GAM/EN for the reliable computation of finite sample standard errors for risk and performance measure estimators for serially correlated returns.  The RSPE package will be integrated into the PerformanceAnalytics package in such a way that the user will have the option to use the new standard errors methodology for the risk and performance measures in PerformanceAnalytics.

## Background

The new theory and methodology for computing standard errors of risk and performance measures with serially correlated data was created by University of Washington PhD student Xin Chen as a chapter of his PhD dissertation, under the direction of his PhD Advisor Doug Martin.  A version of the corresponding paper is being submitted for long presentation at the R-Finance 2017 conference.  Xin Chen was awarded a GSoC 2016 award to create a first version of the RPSE package (called the Standard Errors package then). Chen successfully completed a first version of the package that works with the VaR, StdDev, SharpeRatio, SortinoRatio, CVaR, OmegaRatio functions in PerformanceAnalytics, as documented in the final report of that GSoC 2016 project.

A major limitation of the above initial version of the RPSE package is associated with the fact that the method requires an extension of a generalized linear model (GLM) for exponential distributions to an elastic net version (GLM-EXP/EN).   There was no existing R code or package for GLM-EXP/EN fitting, and development of such code was not feasible during the GsoC 2016 projectd due to time constraints.  Thus, the GLM-EXP/EN functionality was based on the R package ‘h2o’, which relies on an external JAVA library called H2O.  What is needed is a fast Rcpp based generalized linear model with elastic net method for fitting exponential distributions, and more generally for gamma distributions. 

## Related work
Related work exists in the nse R package of Ardia and Bluteau (2017).  The proposed RPSE package goes well beyond the nse package in the following important ways:

- The focus is on risk and performance measures and use of their influence function representations as keys for computing standard errors for serially correlated returns. 
- RPSE is based on an advanced method of estimating the spectral density at the origin based on a GLM-GAM/EN method that embodies automatic model selection.
- The RPSE performance is considerably superior to the HAC Newey-West time-domain kernel type estimators.
- RPSE will contain a method for integrating standard error calculations for risk and performance estimators in the PerformanceAnalytics package.

## Details of the coding project
The main effort will be to implement and fully test a GLM-GAM/EN algorithm using Rcpp as a package and use in the RPSE package. There are three main steps for the algorithm. 

1. Generate a grid of potential coefficients for the elastic net regularization. 

2. For each potential EN coefficient, use cross validation to compute an estimate of the prediction error for that particular EN coefficient.

3. Compute fitted model optimal EN coefficients and use the zero-frequency intercept as the predictor of the spectral density at frequency zero.

The optimization method needs to be carefully designed for the following reasons.  First of all, the classic IRWLS does not work here because the standard design matrix for the polynomial regression is a Vandermonde matrix, which is very ill-conditioned. Furthermore, the objective function is non-smooth because of the Elastic Net (EN) regularization.   However, the objective function is of the form h(x) = f(x) + g(x), where f(x) is a smooth convex function and g(x) is a simple convex function with an efficiently computable proximity operator.  One can take advantage of this by using a proximal gradient method or accelerated variants, which exploit both smoothness of f(x) and structure of g(x).  For an overview, see Parikh, N., &amp; Boyd, S. (2014). Proximal algorithms. Foundations and Trends in Optimization, 1(3), 127-239. These methods converge at a linear rate for EN optimization, and an accelerated proximal gradient method is very well suited to ill-conditioned problems.  
The GLM-GAM/EN method of computing standard errors needs to work seamlessly with the full range of risk and performance measures contained in PerformanceAnalytics.  This can be done by using a method identical to, or similar to, the method used in the previous GSoC 2016 project for the six PerformanceAnalytics functions  VaR, StdDev, SharpeRatio, SortinoRatio, CVaR, and OmegaRatio. 

Finally, the PerformanceAnalytics interface method used above needs to be designed to support seamless use of any of the five nse package functions: nse.geyer, nse.spec0, nse.nw, nse.andrews, nse.hiruk, nse.boot.

##Milestones

###Phase 1

Complete the Rcpp implementation of the GLM-EXP/EN method and verify that it yields the same or similar better performance than the Newey-West method when computed with “h20” package that relies on an external JAVA library called H2O, as described in the Chen and Martin (2017) paper submitted for presentation at the 2017 R-Finance Conference.

###Phase 2

Complete the RPSE package interface for PerformanceAnalytics so that RPSE can be used seamlessly by the large majority of risk and performance measures in PerformanceAnalytics.  If possible, extend the GLM-EXP/EN optimization to the full family of gamma distributions (GLM-GAM/EN).

###Phase 3

Finalize the RPSE package by commenting the code and testing that the code works successfully for a large majority of the PerformanceAnalytics risk and performance measures.  Extend the PerformanceAnalytics integration of Phase 2 so as to support use of the five “nse” package functions: nse.geyer, nse.spec0, nse.nw, nse.andrews, nse.hiruk, nse.boot.  Write a very complete vignette for RPSE.

## Expected impact
This package solves a major open problem in accurately estimating the standard errors of risk and performance measure estimators in the well-established and much used PerformanceAnalytics package when the returns are serially correlated, and at the same time provides accurate standard error estimators when the returns are serially uncorrelated.  This will considerable extend the range of usefulness of the PerformanceAnalytics package by financial risk management researchers and professions.

##Mentors

R. Douglas Martin, Professor Emeritus, Departments of Applied Mathematics and Statistics, University of Washington.

Aleksandr Aravkin, Assistant Professor of Applied Mathematics, University of Washington (theoretical guidance for development of GLM-EN code).

Daniel Hanson, Teaching Associate, Applied Mathematics, University of Washington (extensive professional software development experience with C, C++, R, Rcpp)

Brian Peterson, primary author of PerformanceAnalytics