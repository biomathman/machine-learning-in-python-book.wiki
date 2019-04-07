Known errors and typos. 


| Page | Version | Correction | First Version Fixed in |
|------|---------|------------|------------------------|
| 29 | 0.0.3916 | Equation 2.11 last index should be a_{p-1} not a_{n-1} | 0.0.3920 |
| 30 | 0.0.3916 | Equation 2.15 y_i should not be bold faced | 0.0.3921 |
| 30 | 0.0.3916 | Between 2.16 and 2.17, "solving the" should be "solving for the" | 0.0.3922|
| 37 | 0.0.3916 | Equation 3.2 upper limit should be n-1 | 0.0.3923 |
| 39 | 0.0.3916 | Line after eq. 3.12, "time" should be "term" | 0.0.3924 |
| 46 | 0.0.3916 | Equation 3.26, right bracket "]" is missing just to left of equal sign | 0.0.3925|
| 52 | 0.0.3916 | First line in section "Constrained ( ...", lower case x_0 should be upper case X_0 | 0.0.3929 |
| 61 | 0.0.3916 | Line under equation 5.1 "are p undetermined" should read as "are p+1 undetermined" | 0.0.3930 |
| 72 | 0.0.3916 | Figure 5.4, label on both figures, x-axis, should be "value of ridge parameter" | 0.0.3932 |
| 84 | 0.0.3916 | Equation 8.1 limits on sum should be 0 to n-1 | 0.0.3942 |
| 85ff | 0.0.3916 | Entire discussion on Hill functions, exponent should be m and not n; in denominator of 8.2, a should be a^m | 0.0.3942 |
| 86ff | 0.0.4669 | Adding several pages discussing gradient descent and optimization | 0.0.4803 |
| 89 | 0.0.3916 | Equation 8.4 final x_i should be y_i | 0.0.3942 |
| 98 | 0.0.3916 | First code box should have DISP=X[:,0]; HP=X[:,1] and not the other way around; order of arguments to call to cluster_Center(u, DISP, HP, p); print statement has headers of HP and DISP reversed; second code block definitions of xmax/ymax and xmin/ymin are reversed | 0.0.3950 |
| 95 | 0.0.3916 | Figure 9.3 enlarged and in color | 0.0.3955 |
| 99 | | New code block [[find_plateau_centers]] added to put labels in center of plateau. Corresponding figure 9.4 modified and pushed to following page (previously blank). | 0.0.3952 |
| 101 | 0.0.3916 | references to "Chapters ??, ??, and ??" (near bottom of page) should just be to Chapter (20) | 0.0.3959 |
| 114 | 0.0.3916 | Enumerated list describing ROC algorithm, Step 5 should begin: "For each (y_j , p_j) in in the list of k pairs:"| 0.0.3968 |
| 114 | 0.0.3916 | Enumerated list describing ROC algorithm, Step 5a should read as: "If y j = 1 then at the threshold of p_j the prediction will be a true positive (TP); increment TP . If y_j = 0, a prediction of 1 at a threshold of p_j will be a false positive (FP); increment FP." | 0.0.3968 |
| 114 | 0.0.3916 | Enumerated list describing ROC algorithm.  In step 5b, replace TP/N with FP/N in two locations, as in "Plot the point (FP/N, TP/P)". Same correction in step 6 with index i. The subsequent code block is correct. | 0.0.3964 | 
| 114 | 0.0.3916 | Code for ROC curve made more pythonic and readable (see [[ROC CURVE]]) | 0.0.3972 |
| 118ff | 0.0.3916 | Figures 12.1/2, equation in center of neuron should start with w_0, not x_0 | 0.0.3972 |
| 118ff | 0.0.3916 | Figure 12.1 is replaced by figure 12.2; old figure 12.1 removed. | 0.0.4083 |
| 118ff | | Figure 12.2 is replaced with new example illustrating linear separation and two new figures (incrementing subsequent figure numbers). | 0.0.4083 |
| 126 | 0.0.3916 | Figure 12.5 (now figure 12.6) is updated to include ROC curves for logistic regression in addition to neural network. | 0.0.4083 |
| 130 | 0.0.3916 | The text before the middle code block should say three layers of nine nodes to be consistent with the actual code shown | 0.0.4083 |
| 132 | 0.0.3916 | Paragraphs reordered for clarity | 0.0.4083 | 
| 117-136 | 0.0.3916 | Chapter 12 Neural Nets rewritten to include corrected description of learning algorithm; example of  how perceptron works; comparison of red wine example with logistic regression feature by feature | 0.0. 4119 |
| 137-140 | 0.0.3916 | Chapter 13 Naive Bayes significantly extended to include additional material including 1-Hot Encoding example; ICA analysis. New pages 137-148 | 0.0.4231 |
| 148ff | 0.0.3916 | Above eq. 15.4, between 15.4 and 15.5, and in eqs. 15.4 and 15.5, references to vector x should be to scalar x. In eq. 15.8 the scalar x on the LHS should be a vector x | 0.0.4233 |
| 149 | 0.0.3916 | Incorrect page reference for visualize_classifier_contours fixed | 0.0.4313 |
| 149ff | 0.0.3916 | Single runs for LDA and QDA replaced by 100 train/test splits | 0.0.4313 | 
| 164f | 0.0.3916 | Added discussion of curse of dimensionality to end of chapter on PCA (new pages 175ff) | 0.0.4931 |
| 165ff | 0.0.3916 | In ch 17. Replaces all occurrences of "cluster","clusters",clustering with "class", "classes",classification. Word "as" on next to last line of parag. 1 is misspelled. Remove reference to kmeans in parag. 1 as not relevant. Paragraph between 17.11 and 17.12, sentence ending "point" should be "data point." Equation between 17.11 and 17.12, replace c with w. Before eq. 17.12, missing a space between "vector" and x. Fix spacing above eq. 17.14. | 0.0.4408 | 
| 173-4 | 0.0.3916 | Decision tree models modified to demonstrate average errors of 100 train/test splits. | 0.0.4421 |
| 209ff | 0.0.4669 | Added new chapter 20 (between old chapters 20 and 21) comparing classifiers, heart-disease model from ML/UCI model. | 0.0.4803 | 
| 226ff | 0.0.4669 | Add discussion of CH measure as ratio of dispersions (sums of variances) | 0.0.4231 |
| 218ff | 0.0.3916 | Appendix A revised to include definitions of skewness, kurtosis, and formulas for explicit calculation of variance and standard deviation | 0.0.4231 |