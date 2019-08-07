Using tutorial from tensorflow with DP:
[tensorflow tutorial](https://github.com/tensorflow/privacy/tree/master/tutorials)
The tutorial include:
* Learn a language model with DP
* Learn a CNN on MNIST with DP: I'm studying on this one
* Learn a CNN on MNIST with DP using Eager mode
* Learn a CNN on MNIST with DP using Keras

In addition to normal CNN training parameters: learning rate, batch size, and epoch. Training a CNN with DP has 3 more parameters:
1. Noise: amount of noise added during training. This control how much noise is sampled and added to gradient before they are applied by the optimizer. Random noise is sampled with Gaussian distribution. More noise, better privacy. Should in [0.3, ...]
2. L2 norm clip: use to bound the optimizer's sensitivity to individual training point. This bound how much a training point can possibly impact model parameters. Should in [0.5, 1.0].
How L2 norm calculated:
Given a list of tensor t_list and a clipping ratio clip_norm, l2_norm for DP is calculated by:
t_list[i] = t_list[i] * clip_norm / max(global_norm, clip_norm)
global_norm = sqrt(sum([l2norm(t)**2 for t in t_list]))
https://www.tensorflow.org/api_docs/python/tf/clip_by_global_norm

3. Microbatch size: this change the running time a lot for per-sample clipping.

Two parameters use to define privacy:
1. Delta: bounds the probability of our privacy guarantee **not holding**. should be smaller 1/number_of_data_sample: 1/60000 for MNIST. I use 1e-5 for my study.
2. Epsilon (privacy loss): strength of privacy (measures the strength of our privacy guarantee). how much the probability of a particular model output can vary by including (or removing) a single training example. A smaller epsilon means better privacy. Large value still ok. But it should be < 10.



Conclusion: Smaller noise, larger (worst) privacy.
