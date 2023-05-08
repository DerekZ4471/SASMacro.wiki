# Introduction

Analysis methods with categorical responses

# Univariate, Randomization-based

Methods for a single categorical response variable without any model assumptions. Theses methods are essential for general data analysis with categorical response data in **testing** correspondence and correlation.


## Table methods

Most of the methods are correlated with contingency tables. Contingency tables are essential tools for most cases data analysis work. Part of the reason is that you can hardly collect or compute the event table stored in databases since most of them is extremely large. But collecting frequency is much more easier with merely SQL knowledges.

Also methods based on contingency tables are well developed, so you can fully trust the result with statistics offered if you do select the right method.

Table methods are aim to examine the association and between the response variable and factors through hypothesis tests. If you’re interested in estimating effects then turn to the model-based methods.

Table methods are flexible but most of the time proper with cross-section data. Make sure that you are applying it properly.

### Sample size and exact test

Vanilla correspondence test with contingency tables is based on Chi-square distribution approximation, which requires
- enough samples for each cell
- enough samples for the whole table
While the rule of thumb for each restriction is given by ‘at least 5’ and ‘at least 50’, An experimental design with error rate by 0.05, power by 0.8 and tested correlation level by 0.1, requires at least 800 samples for whole.

If the sample size is too small or some of the cells has zero or small samples, then you should consider the exact test. Exact tests are developed for occasions when theoretical sample size is not approximately equal to your collected data (that means the Chi-square distribution approximation can not be used)

Some of the exact tests
- Fisher exact test
- Boschloo exact test
- 


## Table: 2x2
## Table: Rx2
## Table: RxC
 

# Univariate, Model-based

Methods for a single categorical response variable with some model assumptions. Theses methods are essential for general data analysis with categorical response data in **estimating** correlation and effects.