#Proposal: Various enhancements for scikit-learn
* Author: Maniteja Nandana
* Date Created: 2016-03-21

Feedback on Github or  mailing list welcome!

#Proposed projects

I have looked at various stalled PRs that were widely discussed upon and perceived as a useful and viable addition to the library. I would sincerely appreciate if anyone has other issues and PRs to add related to the above topics or which I missed that are of prime utility to the users

## Semi-supervised Naive Bayes using Expectation Maximization

**Issues and PRs**:  [#430](https://github.com/scikit-learn/scikit-learn/pull/430)

###Goal
Implement a naive bayes model for semi supervised learning using EM method

###Motivation
As mentioned by Larsmans, This Expectation-Maximization(EM) algorithm fits an initial model, then iteratively uses the current to predict fractional  class memberships fits a new model on its own predictions until convergence checked by computing the log-likelihood of the model given the training samples.

###Implementation
It is used a meta estimator to train  ``BernoulliNB``or ``MultinomialNB

##Meta-estimator for semi-supervised learning 

**Issues and PRs**: [#1243](https://github.com/scikit-learn/scikit-learn/issues/1243)

###Goal
Implement a self-taught learner to turn any estimator into a semi-supervised one.

###Motivation
Implementing the Yarowsky Algorithm mentioned [here](www.vinartus.net/spa/03c-v7.pdf). Though it is not implemented as of now, would develop the present module that has only label propagation and label spreading currently in the semi supervised module.

###Implementation:
The implementation is similar to the approach to take a set of labelled samples L and unlabelled samples U with output -1 and do the iterations until convergence. In the tests, we have to compare the accuracy of the self trained model and the supervised model using only the labeled examples.

## Use Bayesian priors in Nearest Neighbors classifier 
**Issues and PRs** [#399](https://github.com/scikit-learn/scikit-learn/issues/399) [#970](https://github.com/scikit-learn/scikit-learn/pull/970)

The k-Nearest-Neighbors and Radius Neighbors classifiers now make explicit use of the Bayesian prior probabilities of the classes (self.class_prior_). By default, each of these prior probabilities (for a given class) is set to the proportion of sample points which are in the given class; but they can also be set to other values by the class user.
This PR is quite old and I would like to know if there is still interest in adding this feature.

##Matrix factorization with missing values
**Issues and PRs**: [#4237](https://github.com/scikit-learn/scikit-learn/pull/4237) [#2387](https://github.com/scikit-learn/scikit-learn/pull/2387)

###Goal
The PR adds Matrix Factorization support. The problem is to factorize a matrix with missing values into product of 2 matrices of lower rank in order to restore missing values (perform imputation).using ALS Alternating Least squares and ALS1 algorithms

###Implementation
new transformers sklearn.decomposition.MatrixFactorization and sklearn.preprocessing.FactorizationImputer.
FactorizationImputer is implemented similar to Imputer in case of row-statistics and the  algorithms used are :
sgd and sgd_adagrad are variants of stochastic gradient descent, the later one uses AdaGrad learning rate adjustment.  ALS and ALS1 are variants of Alternating Least Squares


##Metric Learning  NCA
**Issues and PRs**: [#4789](https://github.com/scikit-learn/scikit-learn/pull/4789) [#5276](https://github.com/scikit-learn/scikit-learn/pull/5276)

###Goal
Neighbourhood Component Analysis is to learn a distance metric by optimizing the leave-one-out performance on the training data.

###Implementation
Artem Sobolev (barmaley-exe) has worked on NCA last year. Since it is one of the popular metric learning algorithms and has also been implemented in other packages, I would take up this with permission to complete the remaining work in this PR.

## Add KNN strategy for imputation 
**Issues and PRs**: [#4844](https://github.com/scikit-learn/scikit-learn/4844)

###Goal
According to Tian Wang , this algorithm is to find all rows with full features as complete set, and impute the missing features in a row by taking the mean of those features among its K-nearest neighbors in complete set, based on [Hastie](http://web.stanford.edu/~hastie/Papers/missing.pdf)

###Implementation
It is currently using the sum of squared differences, and the goal is to implement the Hastie's approach. Now it can impute with setting 'strategy' to be KNN, but KNN would not be a 'strategy', but as a neighbor selection which other imputation methods (eg. mean, median,..) would use.
There seems to be a need for rework of API here but does look like a good addition if there can be some consensus reached there.

##  random neural network algorithm 
**Issues and PRs**: [#4703](https://github.com/scikit-learn/scikit-learn/pull/4703)

###Goal
Implementation of this [algorithm](http://homepage.tudelft.nl/a9p19/papers/icpr_92_random.pdf)

###Implementation
It fits on the input data by considering the number of features and then randomly generates an n_features x n_activated coefficient matrix where n_activated is the number of the "hidden layer" features defined by the user.
The coefficient matrix can be used to transform the input data to a different space.

##Classifier Chain for multi-label problems
**Issues and PRs**: [#3727](https://github.com/scikit-learn/scikit-learn/pull/3727) [#4759](https://github.com/scikit-learn/scikit-learn/issues/4759)

###Goal
Chih-Wei (Bert) Chang has implemented this strategy but seems to have been stalled. Classifier chain train first classifiers on X, and append predict(X) to X. And then use this "new X" to train second classifier, and so on. In this way, we can leverage the dependencies among labels.

###Implementation
Some issues to be addressed here are : 

1. Here you use the order of the label to make the chain. One option is to randomize the chain order as to make an ensemble of classifier chains (multi-output bagging + a classifier chain.
2. Should it use the predict, predict_proba or decision_score to make the chain? 
3. Note also estimator chain could naturally support multioutput classification/regression.
4. Compare it in binary relevance with OvR meta estimator

##Label power set multilabel classification strategy
**Issues and PRs**: [#2461](https://github.com/scikit-learn/scikit-learn/pull/2461)

###Goal
LabelPowerSetClassifier is a multilabel problem transformation method: each label set of the training is associated to one class.

###Motivation
Once the output is transformed, the LabelPowerSetClassifier fits one classifier on the multi-class task. At prediction time, the classifier predicts the most relevant class which is translated to the corresponding label set. 
Since the number of generated classes is equal to ``O(min(2^n_labels), n_samples)``, this method suffers from the combinatorial explosion of possible label sets and overfit over the data. Nevertheless, this allows to take into account the label correlation contrarily to One-Vs-The-Rest.

###Implementation
Arnaud Joly has implemented this common multi-label classification strategy which uses a multi-class classifier as a base estimator. I would like to ask if it would be possible to work on this as I have some experience working on MultiOutputClassifier

## Multioutput bagging
**Issues and PRs**: [#4848](https://github.com/scikit-learn/scikit-learn/pull/4848)

Again Arnaud Joly has implemented multi-output support (#3449) to the bagging meta estimators.Sorry for stepping onto your PRs, but this again seems like a handy addition from the discussion in the PR. 

## Add "grouped" option to Scaler classes 
**Issues and PRs**: [#4963](https://github.com/scikit-learn/scikit-learn/pull/4963)

Add a "per_feature" option to the Scaler classes. When False (defaults to the previous behavior of True), this modifies behavior such that scaling is based on a consideration of the entire data array at once, instead of one feature at a time. Also allow "axis=None" in addition to axis=0 or axis=1 in the standalone scaling functions.

stephen-hoover has almost completed the  PR includes tweaks to functions in the "sparsefuncs" module where it makes axis=None behavior easier to code, by adding "per_feature" option to RobustScaler, StandardScaler, MaxAbsScaler and "axis=None" option to preprocessing.data.scale, preprocessing.data.maxabs_scale and preprocessing.data.robust_scale.

## Metric precision at k score 
**Issues and PRs**: [#4975](https://github.com/scikit-learn/scikit-learn/pull/4975)

The  function precision_at_k_score computes the precision for the top k ranked labels, the k labels that have been given the highest score. This is useful if you have to give a score in a large label space and are only interested in the top k labels as in web search. 
Arnaud Joly has implemented precision at k score for multilabel classification. If he is fine with it, I can work on this.


## Add resample to preprocessing. 
**Issues and PRs**: [#1454](https://github.com/scikit-learn/scikit-learn/1454) [#6568](https://github.com/scikit-learn/scikit-learn/issues/6568)

Class rebalancing using under/oversampling. This utility function addresses most of the use cases with replacement from a dataset. This helps to deal with skewed input data where there is a need to re-weight sample training data. There seems also a need as mentioned recently in [#6568](https://github.com/scikit-learn/scikit-learn/issues/6568)

## Added metrics support for multiclass-multioutput classification 
**Issues and PRs**: [#3681](https://github.com/scikit-learn/scikit-learn/pull/3681)

At present, no metric supports the multioutput-multiclass classification task. This PR enables multiclass multioutput support for accuracy_score and zero_one loss. This can be completed and also the possibility of adding it to the other classification metrics can be tried. I have faced this need while working on MultiOutputClassifier at [#6127](https://github.com/scikit-learn/scikit-learn/pull/6127)

## Added 'average' option to passive aggressive classifier/regressor. 
**Issues and PRs**: [#4939](https://github.com/scikit-learn/scikit-learn/pull/4939)

The PassiveAggressiveClassifier (and PassivieAggressiveRegressor) does not expose the 'average' option of the BaseSGD class. The 'average' option helps smoothing out the impact of rarely observed variables. looks like it is LGTM, so can help in merging it.

## Implement haversine metric in pairwise 
**Issues and PRs**: [#4458](https://github.com/scikit-learn/scikit-learn/pull/4458) [#4453](https://github.com/scikit-learn/scikit-learn/issues/4453)

The metric is in Tree module but is missing in pairwise metrics. There seems to be a stalled PR to implement haversine metric. If there is sufficient interest, will continue this.

##Time line

* Community Bonding Period (April 22, 2016 - May 22, 2016)
  * Continue my current pull requests, help in the contribution process to scikit learn by playing my part in reviewing the pull requests
  
* Week 1-3(May 23, 2016 - June 13, 2016)
  * Metric learning NCA
  * Matrix Factorisation

* Week 4-6(June 14, 2016 - July 4, 2016)
  * Semi supervised naive bayes
  * KNN strategy for imputation

* Week 7-9(July 5, 2016 - July 25, 2016)
  * Multi label algorithms - Classifier chain / Label Power Set / Multioutput Bagging
  * Bayesian prior in Nearest neighbours
  * Random activation function

* Week 10-12(July 26, 2016 - August 15, 2016)
  * Grouped option to Scalers
  * Resample in preprocessing
  * Precision at k-score
  * Multiclass-multioutput support to classification metrics

* Week 13(August 16, 2016 - August 23, 2016)
  * Easy issues like haversine distance and average option to Passive aggressive classifier

#Student Information:

**Name**: Maniteja Nandana

**Email**: maniteja.modesty067@gmail.com

**Telephone**: +91 9912304125

**Time Zone**: GMT/UTC +05:30 IST

**Blog**: http://www.inspiremaniteja.wordpress.com ; https://sites.google.com/site/inspiremaniteja/

**LinkedIn** : https://www.linkedin.com/in/modestymaniteja

**University**: Birla Institute of Technology and Sciences, India

**Degree**: Bachelors of Engineering

**Major**: Computer Science

**Current Year**: Senior (4th year)

Expected Graduation date: 2016

Degree: Bachelor

I am Maniteja, a final year undergraduate studying Computer Science at BITS Pilani, India. I have started Machine Learning from college curriculum and from online courses.

In addition to my research experience, I have also interned at Bhabha Atomic Research Center, India; Amazon, India and currently am a project trainee at Center for Artificial Intelligence, India. I have implemented basic algorithms like decision tree, vector space retrieval model and candidate elimination, which can be found in my github repositories.

I started contributing to open source since last year and to scikit-learn from December, 2015. I have used the library  for some of my college projects.

Scikit-learn has been awesome community to work with and have learnt a lot about machine learning that ever before from contributing to this community. I would be grateful if provided the opportunity to contribute my skills to the project and help in the development of the library. Having worked with the open source, I have familiarity with the contribution guidelines, coding styles and review process. I would strive to deliver to the best of my abilities and will take feedback from the experienced people to ensure the implementations done would be in the best interests of the users.

Experience

1. Summer Internship at Bhabha Atomic Research Centre - 2014 
Worked on network security model using Django, RESTful API and PostGRESQL 
2. Summer Internship at Amazon India - 2015 
Worked on online interviewing system to automate the process of automating the test cases generated for different data structures for competitive programming questions 
3. Semester internship at Center for Artificial Intelligence and Robotics. 
Worked on Multi agent robotics using JADE and Semantic service oriented architecture in JENA
4. Projects in college: 
  1. Prediction of defect occurrence patterns in open source software using bug prediction models 
  2. Classification of open source contributors based on the recurring patterns in their commit history
  3. Development of a pipelined multiprocessor based on the x8086 model in SystemC, a high level description language in Cpp.
5. I have been contributing to Scipy since 2015 and recently been contributing to scikit learn. 
6. I have also completed many courses related to ML, AI and NLP on Coursera, Udacity and EdX, including Andrew Ng course on Machine learning, Columbia university course on NLP, Sebastian Thrun course on Introduction to AI robotics  and Univer
