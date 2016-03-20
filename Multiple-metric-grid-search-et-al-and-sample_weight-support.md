#Proposal: multiple metric grid search et al and sample_weight support

* Author: Maniteja Nandana
* Date Created: 2016-03-20

Feedback on Github or  mailing list welcome!

#Proposed projects

## Multiple metric support to grid search

###Motivation

Search algorithms to optimize the model currently work only with a single metric. Including support for multiple metric would be really useful as a diagnostic tool to provide more insight into the parameter exploration.

###Goal
Implement multiple-metric grid search. This is important for finding the best-tuned estimator on a per metric basis without redoing the grid / randomized search from scratch for each metric.

###Implementation

Mathieu Blondel has already worked here at PR #2759. I would be incorporating required changes on his work to tackle the remaining issues that needs to be addressed based on further discussions.

1. Updates cross_val_score so as to support lists as scoring parameter.
2. Adds multiple metric support to GridSearchCV and RandomizedSearchCV.
3. Introduces _evaluate_scorers for computing several scorers without recomputing the predictions every time.
4. list or dict to handle the output ?
5. ``refit`` : refit all the models by taking ``"all"`` or ``idx`` as parameter or refit the model for the first entry in scoring list

## sample_weight support in grid_search et al.

###Motivation
Currently custom scorers which take in thesample_weight cannot be effectively used in grid search which does not support delegating the sample_weight parameter. This could hamper usability and hence needs to be fixed.

###Goal
Support delegating sample_weight (and related parameters(?)) to the scorers.

###Implementation:

Noel Dawe has done the intital work at PR #1574 and at PR #3524, Vlad Niculae has put forth a design that allows multiple parameters to be neatly passed to the scorer.

I have gone through this PR recently and it seems that the options are the following while the second option is curently implemented:

* adding sample_weight as parameter to GridSearchCV directly
* adding keyword arguments ``fit_params`` and ``scorer_params`` to allow multiple paramters to be given for ``sample_weight`` and ``sample_group``.

It would be really helpful if anyone has other issues and PRs to add related to the above topics or which are of prime utility to the users

## Other possible issues to work on
1. Semisupervised Naive Bayes using Expectation Maximization #430 
2. Meta-estimator for semi-supervised learning #1243 
3. 

##Time line

* Community Bonding Period (April 22, 2016 - May 22, 2016)
  * Continue my current pull requests, help in the contribution process to scikit learn by playing my part in reviewing the pull requests
    
* Week 1-3(May 23, 2016 - June 13, 2016)
  * Finalize the design of enabling multiple metric support to GridSearch
  * Add tests and examples for the new feature

* Week 4-6(June 14, 2016 - July 4, 2016)
  * Work on fit_params and scorer_params in learning_curve and RFECV
  * Modify the corresponding code and tests

* Week 7-9(July 5, 2016 - July 25, 2016)
  *

* Week 10-12(July 26, 2016 - August 15, 2016)
  *

* Week 13(August 16, 2016 - August 23, 2016)
  *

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