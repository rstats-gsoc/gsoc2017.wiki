** Background

Applying traditional modeling approaches alone to data is problematic because models are replete with assumptions that they alone cannot call into question. Fortunately, effective visualization techniques enable analysts to see things they may not have seen with traditional modeling. By plotting the data, analysts can determine whether or not the applied models are sensible; they can work between visualizations and modeling, enhancing the models based on feedback from the visuals. In sum, graphics are essential for analysts to check the quality of the data, assess the model diagnostics, and compare results from different methods.

Large multivariate datasets are becoming increasingly common across numerous disciplinary fields. Unfortunately, in many cases, the popular and accepted data visualization techniques in these fields are inadequate, if not misleading, if not entirely disregarded. In this project, we aim to develop more useful and meaningful visualization techniques for large datasets, in particular with the use of interactivity. We have been exploring these new interactive visualization techniques on large RNA-sequencing datasets, and plan to explore them further using large multivariate datasets from additional fields of study.

** Related work

What other R packages with similar functionality already exist? Why
aren't they good enough?

Side-by-side
boxplots are often used for this purpose, but they can hide potential problems that
could still be lurking in the data after normalization. This is because most RNAsequencing
normalization methods are conducted at the sample-level, and side-by-side
boxplots do not show connections between the samples. Consequently, boxplots may
deceive analysts to believe that the normalization succeeded in cases where alternative
plots (such as parallel coordinate plots) would have otherwise indicated that the
normalization was in fact unsuccessful due to the presence of inconsistencies (crossings)
between replicates.

Even though popular tools to visualize parallel coordinate
plots (such as the ggparcoord function in the GGally package) can be very useful for many datasets, they are not always helpful for large RNA-sequencing datasets (Schloerke et al. 2016).

** Details of your coding project

We are focusing on exploring and developing three main types of interactive plots for large multivariate data.

1) Parallel coordinate plots

Parallel coordinate plots (Inselberg 1985, Wegman 1990) are an essential visual tool when checking the initial normalization process of multivariate data. If the normalization is adequate, then the connections between replications should be flat, and we should only see crossings between treatment groups.

The tools currently available for constructing parallel coordinate plots to assess large multivariate data are severely limited: Namely, the large amount of data can cause constraints in space and time. With one line being drawn for each observation, our resulting plots will have too many lines being drawn to even view patterns of interest in the first place. Moreover, the construction of these plots can be consuming in computation and time, often requiring analysts to wait for minutes before they can view the over-crowded output. As a result, our goal is to develop a new approach that both quickly and meaningfully displays the key pieces of information for RNA-sequencing data with parallel coordinate plots

2) Pairwise scatterplots

We aim to develop visuals that can effectively plot replicates against each other. We can do this by generating pairwise scatterplots for replicates. If the data has low variability between replicates as desired, then we would expect negligent differences between replicate values. This would result in a scatterplot where the read counts from replicates fall along the x=y relationship. Deviations from this expectation would indicate undesirably large variability between replicates in the data.

With this second goal we face the same challenges that we did with the first goal: Available plotting techniques are not tailored for large datasets. As a result, we again face space (overplotting) and time (computational speed) constraints, and our goal would be to tailor the scatterplot matrix to adapt to large amounts of data. In addition, overplotting represents an additional problem in that we cannot determine how many points fall that extreme distances from the x=y line. Data should demonstrate larger deviation from the x=y relationship across treatment groups than between replicates, and we may not necessarily see this if we cannot see the number of observations that fall the furthest away from the x=y relationship.

3) Replicate line plots

We aim to build upon a new type of plot for gene expression analysis called the replicate line plot, which was developed fairly recently (Cook et al. 2007). This plot can be used to visually mine for observations of interest that have small variability between replicates but large variability across treatments. While this plot has been developed and shown
to be useful for two replicates, we would wish to expand upon this so that it can be used for more than two replicates.

** Expected impact

Mentors, please explain how this project will produce a useful package
for the R community.

** Mentors

Each project needs 2 mentors. Ideally one should be an expert R programmer with previous package development experience, and the other can be a domain expert in some other field or application area (optimization, bioinformatics, machine learning, data viz, etc).

** Tests

Several tests that potential students can do to demonstrate their capabilities for this particular project. Please modify the suggestions below to make them specific for your project.
- Easy: something that any useR should be able to do, e.g. download some existing package listed in the Related Work, and run it on some example data.
- Medium: something a bit more complicated. You can encourage students to write a script or some functions that show their R coding abilities.
- Hard: Can the student write a package with Rd files, tests, and vigettes? If your package interfaces with non-R code, can the student write in that other language?

** Solutions of tests

Students, please post a link to your test results here.
