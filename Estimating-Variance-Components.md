[**Return**](https://github.com/G-String-Legacy/GS_MV/wiki/Understanding-Generalizability-Analysis)

Most of the 'heavy lifting' of G_String is done in step 9 by a C++ routine called urGenova designed by Prof. Robert L. Brennan, who has kindly given his permission to include it in this software. From the raw score data, and the full set of design parameters urGenova extracts estimates of the variance components for each facet and their combinations. The variance components, in turn, are then used to calculate the G-Coefficients and perform D-Analysis.

The concept of 'variance components' stems from a mathematical theory called 'General Linear Model'. Although its general form is simple to write as a mathematical formula, it is somewhat obscure for non-mathematicians to understand. We will instead explore the concept for the [example of a simple multiple choice exam](https://github.com/G-String-Legacy/GS_MV/wiki/Multiple-Choice-Exam-on-Tort-Law), and then chat loosely about its extension to a more complex case. Fine details are not that important, and G_String knows how todo it.

So, let's start with the 58 students answering 30 MCQ questions either correctly (score 1), or incorrectly (score 0). Thus, each student can get a minimum total score of 0, and a maximum of 30. The data file will have 58 rows and 31 columns. The first column contains the corresponding student index (to be ignored), the subsequent fields the individual question scores (0 or 1). The mean score over all the students and questions is 0.58966 = &mu;<sub>0</sub>, which also corresponds to the probability of an average student getting the answer to an average question right.

But 'average' student, and 'average' question are artificial are theoretical constructs. In reality, students differ by their ability (a), questions by their easiness (e), and different students have different predilections (p) for different kinds of questions. In generalizabilty jargons, these deviations from average are called 'effects.

In fact, there is a set of effects (&epsilon;) associated with each facet, as well as with their various permitted combinations. Thus, the General Linear Model postulates that the probability for student _i_ getting the answer to question _j_ correctly is:
 P<sub>ij</sub> = &mu;<sub>0</sub> + &epsilon;<sup>a</sup><sub>i</sub> + &epsilon;<sup>e</sup><sub>j</sub> + &epsilon;<sup>p</sup><sub>i,j</sub>


