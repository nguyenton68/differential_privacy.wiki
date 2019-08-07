Use 2 available DP libraries: IBM and Tensorflow to compare their utilities vs Plaintext on different datasets.
## Tensorflow

|MNIST Dataset   | Accuracy  |  
|---|---|
|  Plaintext | 0.92  |
| Private(5, 1e-5)-DP  |  0.74 |
| DP/Plaintext  |  80% | 


where setting for DP are: 

| Learning rate | Batch size | Noise multiplier | L2 norm | Epoch |
|---|---|---|---|---|
| 0.001 | 10 | 0.5 | 1.0 | 20 |


|  APS Dataset | Accuracy  |  Recall | Precision   |  AUC |
|---|---|---|---|---|
|  Plaintext |  0.98 | 0.31  | 0.71  | 0.66  |
|  Private (6, 1e-5)-DP |  0.97 | 0.19  | 0.31  | 0.58  |
|  DP/Plaintext | 99%  | 61%  | 44%  |  88% |


| Learning rate | Batch size | Noise multiplier | L2 norm | Epoch |
|---|---|---|---|---|
| 0.1 | 125 | 0.6 | 5.0 | 20 |

## IBM:
|MNIST Dataset   | Accuracy  |  Parameters |
|---|---|---|
|  Plaintext | 0.92  | Data norm = 18 |
| Private(5, 0)-DP  |  0.42 | Data norm = 18 |
| DP/Plaintext  |  46% | 

|  APS Dataset | Accuracy  |  Recall | Precision   |  AUC | Parameters |
|---|---|---|---|---|---|
|  Plaintext |  0.99 | 0.64  | 0.82  | 0.82  | Data norm = 500 |
|  Private (5, 0)-DP |  0.88 | 0.42  | 0.06  | 0.65  | Data norm = 500 |
|  DP/Plaintext | 88%  | 66%  | 7%  |  79% |


* AUC (area under the curve === Receiver Operating Characteristic):
  * The curve with y-axis: TPR (True Positive Rate) = TP/(TP + FN). For 1 threshold, what is percentage of True distribution, how many we predict **RIGHT** over all **RIGHT**.
  * x-axis: FPR (False Positive Rate) = FP/(FP + TN)