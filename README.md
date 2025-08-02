Download Link: https://assignmentchef.com/product/SOLVED-Eece5644-assignment-1

<p>Question 1 (30%)<br/>
The probability density function (pdf) for a 4-dimensional real-valued random vector X is as<br/>
follows: p(x) = p(x|L = 0)P(L = 0) + p(x|L = 1)P(L = 1). Here L is the true class label that<br/>
indicates which class-label-conditioned pdf generates the data.<br/>
The class priors are P(L = 0) = 0.35 and P(L = 1) = 0.65. The class class-conditional pdfs are<br/>
p(x|L = 0) = g(x|m0,C0) and p(x|L = 1) = g(x|m1,C1), where g(x|m,C) is a multivariate Gaussian probability density function with mean vector m and covariance matrix C. The parameters of<br/>
the class-conditional Gaussian pdfs are:<br/>
m0 =<br/>
<br/>
<br/>
<br/>
<br/>
−1<br/>
−1<br/>
−1<br/>
−1<br/>
<br/>
<br/>
<br/>
<br/>
C0 =<br/>
<br/>
<br/>
<br/>
<br/>
2 −0.5 0.3 0<br/>
−0.5 1 −0.5 0<br/>
0.3 −0.5 1 0<br/>
0 0 0 2<br/>
<br/>
<br/>
<br/>
<br/>
m1 =<br/>
<br/>
<br/>
<br/>
<br/>
1<br/>
1<br/>
1<br/>
1<br/>
<br/>
<br/>
<br/>
<br/>
C1 =<br/>
<br/>
<br/>
<br/>
<br/>
1 0.3 −0.2 0<br/>
0.3 2 0.3 0<br/>
−0.2 0.3 1 0<br/>
0 0 0 3<br/>
<br/>
<br/>
<br/>
<br/>
For numerical results requested below, generate 10000 samples according to this data distribution, keep track of the true class labels for each sample. Save the data and use the same data set in<br/>
all cases.<br/>
Part A: ERM classification using the knowledge of true data pdf:<br/>
1. Specify the minimum expected risk classification rule in the form of a likelihood-ratio test:<br/>
p(x|L=1)<br/>
p(x|L=0)<br/>
?<br/>
&gt; γ, where the threshold γ is a function of class priors and fixed (nonnegative) loss<br/>
values for each of the four cases D = i|L = j where D is the decision label that is either 0 or<br/>
1, like L.<br/>
2. Implement this classifier and apply it on the 10K samples you generated. Vary the threshold γ gradually from 0 to ∞, and for each value of the threshold compute the true positive<br/>
(detection) probability P(D = 1|L = 1; γ) and the false positive (false alarm) probability<br/>
P(D = 1|L = 0; γ). Using these paired values, trace/plot an approximation of the ROC curve<br/>
of the minimum expected risk classifier. Note that at γ = 0 The ROC curve should be at (<br/>
1<br/>
1<br/>
),<br/>
and as gamma increases it should traverse towards (<br/>
0<br/>
0<br/>
). Due to the finite number of samples<br/>
used to estimate probabilities, your ROC curve approximation should reach this destination<br/>
value for a finite threshold value. Keep track of (D = 0|L = 1; γ) and P(D = 1|L = 0; γ)<br/>
values for each gamma value for use in the next section.<br/>
3. Determine the threshold value that achieves minimum probability of error, and on the ROC<br/>
curce, superimpose clearly (using a different color/shape marker) the true positive and false<br/>
positive values attained by this minimum-P(error) classifier. Calculate and report an estimate<br/>
of the minimum probability of error that is achievable for this data distribution. Note that<br/>
P(error; γ) = P(D = 1|L = 0; γ)P(L = 0) + P(D = 0|L = 1; γ)P(L = 1). How does your<br/>
empirically selected γ value that minimizes P(error) compare with the theoretically optimal<br/>
threshold you compute from priors and loss values?<br/>
Part B: ERM classification attempt using incorrect knowledge of data distribution (Naive<br/>
Bayesian Classifier, which assumes features are independent given each class label)… For this<br/>
1<br/>
part, assume that you know the true class prior probabilities, but for some reason you think that<br/>
the class conditional pdfs are both Gaussian with the true means, but (incorrectly) with covariance<br/>
matrices that are diagonal (with diagonal entries equal to true variances, off-diagonal entries equal<br/>
to zeros, consistent with the independent feature assumption of Naive Bayes). Analyze the impact<br/>
of this model mismatch in this Naive Bayesian (NB) approach to classifier design by repeating<br/>
the same steps in Part A on the same 10K sample data set you generated earlier. Report the same<br/>
results, answer the same questions. Did this model mismatch negatively impact your ROC curve<br/>
and minimum achievable probability of error?<br/>
Part C: In the third part of this exercise, repeat the same steps as in the previous two cases,<br/>
but this time using a Fisher Linear Discriminant Analysis (LDA) based classifier. Using the 10K<br/>
available samples, estimate the class conditional pdf mean and covariance matrices using sample<br/>
average estimators for mean and covariance. From these estimated mean vectors and covariance<br/>
matrices, determine the Fisher LDA projection weight vector (via the generalized eigendecomposition of within and between class scatter matrices): wLDA. For the classification rule w<br/>
T<br/>
LDAx<br/>
compared to a threshold τ, which takes values from −∞ to ∞, trace the ROC curve. Identify the<br/>
threshold at which the probability of error (based on sample count estimates) is minimized, and<br/>
clearly mark that operating point on the ROC curve estimate. Discuss how this LDA classifier<br/>
performs relative to the previous two classifiers.<br/>
Note: When finding the Fisher LDA projection matrix, do not be concerned about the difference<br/>
in the class priors. When determining the between-class and within-class scatter matrices, use<br/>
equal weights for the class means and covariances, like we did in class.<br/>
2<br/>
Question 2 (40%)<br/>
A 3-dimensional random vector X takes values from a mixture of four Gaussians. One of these<br/>
Gaussians represent the class-conditional pdf for class 1, and another Gaussian represents the classconditional pdf for class 2. Class 3 data originates from a mixture of the remaining 2 Gaussian<br/>
components with equal weights. For this setting where labels L ∈ {1,2,3}, pick your own classconditional pdfs p(x|L = j), j ∈ {1,2,3} as described. Try to approximately set the distances<br/>
between means of pairs of Gaussians to approximately 2 to 3 times the average standard deviation<br/>
of the Gaussian compoenents, so that there is some significant overlap between class-conditional<br/>
pdfs. Set class priors to 0.3,0.3,0.4.<br/>
Part A: Minimum probability of error classification (0-1 loss, also referred to as Bayes Decision rule or MAP classifier).<br/>
1. Generate 10000 samples from this data distribution and keep track of the true labels of each<br/>
sample.<br/>
2. Specify the decision rule that achieves minimum probability of error (i.e., use 0-1 loss),<br/>
implement this classifier with the true data distribution knowledge, classify the 10K samples<br/>
and count the samples corresponding to each decision-label pair to empirically estimate the<br/>
confusion matrix whose entries are P(D = i|L = j) for i, j ∈ {1,2,3}.<br/>
3. Provide a visualization of the data (scatter-plot in 3-dimensional space), and for each sample<br/>
indicate the true class label with a different marker shape (dot, circle, triangle, square) and<br/>
whether it was correctly (green) or incorrectly (red) classified with a different marker color<br/>
as indicated in parentheses.<br/>
Part B: Repeat the exercise for the ERM classification rule with the following loss matrices<br/>
which respectively care 10 times or 100 times more about not making mistakes when L = 3:<br/>
Λ10 =<br/>
<br/>
<br/>
0 10 10<br/>
1 0 10<br/>
1 1 0<br/>
<br/>
 and Λ100 =<br/>
<br/>
<br/>
0 100 100<br/>
1 0 100<br/>
1 1 0<br/>
<br/>
 (1)<br/>
Note that, the (i, j)<br/>
th entry of the loss matrix indicates the loss incurred by deciding on class<br/>
i when the true label is j. For this part, using the 10K samples, estimate the minimum expected<br/>
risk that this optimal ERM classification rule will achieve. Present your results with visual and<br/>
numerical reprentations. Briefly discuss interesting insights, if any.<br/>
3<br/>
Question 3 (30%)<br/>
Download the following datasets…<br/>
• Wine Quality dataset located at https://archive.ics.uci.edu/ml/datasets/<br/>
Wine+Quality consists of 11 features, and class labels from 0 to 10 indicating wine<br/>
quality scores. There are 4898 samples.<br/>
• Human Activity Recognition dataset located at https://archive.ics.uci.edu/<br/>
ml/datasets/Human+Activity+Recognition+Using+Smartphones consists<br/>
of 561 features, and 6 activity labels. There are 10299 samples.<br/>
Implement minimum-probability-of-error classifiers for these problems, assuming that the class<br/>
conditional pdf of features for each class you encounter in these examples is a Gaussian. Using all<br/>
available samples from a class, with sample averages, estimate mean vectors and covariance matrices. Using sample counts, also estimate class priors. In case your sample estimates of covariance<br/>
matrices are ill-conditioned, consider adding a regularization term to your covariance estimate as<br/>
in: CRegularized = CSampleAverage +λI where λ &gt; 0 is a small regularization parameter that ensures<br/>
the regularized covariance matrix CRegularized has all eigenvalues larger than this parameter.<br/>
With these estimated (trained) Gaussian class conditional pdfs and class priors, apply the<br/>
minimum-P(error) classification rule on all (training) samples, count the errors, and report the<br/>
error probability estimate you obtain for each problem. Also report the confusion matrices for<br/>
both datasets, for this classification rule.<br/>
Visualize the datasets in various 2 or 3 dimensional projections (either subsets of features, or<br/>
using the first few principal components). Discuss if Gaussian class conditional models are appropriate for these datasets and how your model choice might have influenced the confusion matrix<br/>
and probability of error values you obtained in the experiments conducted above. Make sure you<br/>
explain in rigorous detail what your modeling assumptions are, how you estimated/selected necessary parameters for your model and classification rule, and describe your analyses in mathematical<br/>
terms supplemented by numerical and visual results in a way that conveys your understanding of<br/>
what you have accomplished and demonstrated.<br/>
Hint: Later in the course, we will talk about how to select regularization/hyper-parameters.<br/>
For now, you may consider using a value on the order of arithmetic average of sample covariance<br/>
matrix estimate non-zero eigenvalues λ = αtrace(CSampleAverage)/rank(CSampleAverage) or geometric average of sample covariance matrix estimate non-zero eigenvalues, where 0 &lt; α &lt; 1 is a small<br/>
real number. This makes your regularization term proportional to the eigenvalues observed in the<br/>
sample covariance estimate.</p>

Contact Email: Contact@assignmentchef.com