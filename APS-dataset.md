# Dataset properties:
1. Training set: 60000 events = 59000 (negative class) + 1000 (positive class). Where positive class means (+) failure occur due to components related to APS; negative class means (-) failure is not related to components of APS
2. There are 171 features/columns

# Challenges for the dataset:
  * Correctly predict failures for records that are very close to the non-failure class.
  * Problem with the dataset: missing values and imbalanced class problems. Dataset contains up to 80% missing value for some attributes.
  * How to handle missing values and imbalanced class?

# Score:
  * Falsely predict a failure has a cost of 10 (False positive), missing a failure has cost of 500 (False Negative).
  * Need to do cost minimization.
  * The best result is the minimum of score = 10**False_Positive + 500*False_Negative

# Detail:
| True Positive (TP) | False Positive (FP) |
| -------------------|---------------------|
| False Negative (FN)| True Negative (TN)  |

  * Recall = TP/(TP + FP)
  * Precision = TP/(TP + FN)
  * In order to achieve minimum score, we need to have as less FN as possible
