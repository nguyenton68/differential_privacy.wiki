There are 2 types of noise in DP:
* **Laplace noise**: use in epsilon-DP
    * Pros: 
    * Cons:
* **Gaussian noise**: use in (epsilon, delta)-DP. Gaussian mechanism add noise scaled to N(0, sigma^2) to each of the d components of the output. Where sigma >= c*sensitivity_2/epsilon. This mechanism is (epsilon, delta)-DP. sensitivity_2: sensitivity with norm L2. and c^2 > 2ln(1.25/delta)

    * Pros: amount of noise is bounded and the average absolute deviation is half of that needed for the Laplace noise, to achieve the same level of indistinguishability for the adversary (a prob of 1/2 may change to at most (1/2 + delta) by changing 1 input record).
    * Cons: a prob of 0 may change to delta by changing 1 record, which is not possible with Laplace noise