A good test has to measure what it claims to measure. Performance tests provide mean test scores for candidates $\overline X_{i} =\frac{1}{30} \sum \limits_{j=0}^{29}X_{i,j}$, but claim to rate their ability. The more the test scores of candidates reflect their abilities, the more generalizable is the test.

The test results of record are the mean scores of each student. But desired ranking of students depends on their ability. So the indicator of test quality (G Coefficient) is the ratio of the variance of student ability effect to the variance of their mean scores. In other words: "how much of the test score variance is explained by the ability effect variance?". Mathematically, that looks like this:

$$
\huge
\text{G Coefficient} = \frac{\sigma^2_s}{\sigma^2_{\overline{X_i}}}
\qquad {(5)}
$$

More generally speaking, the literature recognizes two types of G Coefficients: E&rho;<sup>2</sup>, anf &Phi;, depending on how the student score variance has been defined. Unfortunately we don't get around looking more carefully at 'variance', and how it is calculated. 

Let us consider a set of N random numbers y<sub>k</sub>, where k ranges from 0 to N-1. 
As we have seen, its arithmetic mean is calculated as: 

$$\large \overline y =\frac{1}{N} \sum \limits_{k=0}^{N-1}y_{k} \qquad {(6)}$$
and its variance:

$$\large \sigma^2 (y) = \frac{1}{N-1} \sum \limits_{k=0}^{N-1}(y_{k}-\overline y)^{2} \qquad {(7)}$$

It turns out, however, that the mean $\overline y$ no longer has a fixed value, it now has its own, admittedly smaller variance (variance of the mean):

$$\large \sigma^{2} (\overline y)=\frac{\sigma^2 (y)}{N} \qquad {(8)}$$

Let us now get back to the output of urGenova, after it has processed the data entered, we are looking at the variance components for the two facets - student, question, and their interaction:

![Variance Components](img/mcqResults.png)

We are left with figuring out, how to express $\sigma^2_{\overline{X_i}}$ in terms of the calculated variance components. We must keep in mind that we are interested in the variance of the facet of differentiation in relationship to the total score variance, i.e. averaged over all facets of generalisation. This leads us to the following expression:

$$
\huge
\text{G Coefficient} = \frac{\sigma^2 (\tau)}{\sigma^2(\tau)+ \sigma^2(rest)}
\qquad {(9)}
$$

where &sigma;<sup>2</sup>(&tau;); stands for the sum of all variance components that contain the facet of differentiation, but not any facets of generalization (**Brennan's Rule I.**). 

Depending on the type of G Coefficient we want to calculate, formula (9) becomes:

$$
\large
\text{Generalization coefficient:   } 
\huge\qquad
E\rho^2 = \frac{\sigma^2 (\tau)}{\sigma^2(\tau)+ \sigma^2(\delta)}
\qquad {(10)}
$$

or

$$
\large
\text{Index of dependability:   } 
\huge\qquad
\Phi = \frac{\sigma^2 (\tau)}{\sigma^2(\tau)+ \sigma^2(\Delta)}
\qquad {(11)}
$$

where &sigma;<sup>2</sup>(&Delta;) is the sum of all variance components, except for &sigma;<sup>2</sup>(&tau;) itself, divided by the size product of the respective facets of generalization (**Brennan's Rule II.**), and &sigma;<sup>2</sup>(&delta;) the sum of all variance components that contains the facet of differentiation and at least one facet of generalization, divided by the sample size product of such (**Brennan's Rule III.**)

**As a general convention, E&rho;<sup>2</sup> should have at least a value of 0.80 for 'High Stakes Exams'.**

[**Next**](https://github.com/G-String-Legacy/GS_MV/wiki/D-Studies)


