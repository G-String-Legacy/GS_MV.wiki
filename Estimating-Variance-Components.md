[**Return**](https://github.com/G-String-Legacy/GS_MV/wiki/Understanding-Generalizability-Analysis)

Most of the 'heavy lifting' of G_String is done in step 9 by a C++ routine called urGenova designed by Prof. Robert L. Brennan, who has kindly given his permission to include it in this software. From the raw score data, and the full set of design parameters urGenova extracts estimates of the variance components for each facet and their combinations. The variance components, in turn, are then used to calculate the G-Coefficients and perform D-Analysis.

The concept of 'variance components' stems from a mathematical theory called 'General Linear model'. Although its general form is simple to write as a mathematical formula, it is somewhat obscure for non-mathematicians to understand. We will instead explore the concept for the example of a simple multiple choice exam, and then chat loosely about its extension to a more complex case. Fine details are not that important, and G_String knows how todo it.

This sentence uses `$` delimiters to show math inline:  $\sqrt{3x-1}+(1+x)^2$
