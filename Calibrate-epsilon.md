### This page try to make clear about what is epsilon = x mean?

If we make a comparison between Tensorflow and IBM library based on epsilon value alone, it's unfair.
The "relaxed"-DP version added in Delta which make epsilon smaller (because noise is smaller) but at the same time, the data is sensitive/vulnerable to adversary.

To be fair, if we want to compare privacy performance of different privacy model/mechanism, it's the best to compare how many individual members are exposed to adversary by using different attach mechanism (membership attack or attribute attack).

From result [UVa paper](https://arxiv.org/pdf/1902.08874.pdf), which used membership attack on MNIST dataset, the fair comparison will be epsilon = 500 for epsilon-DP and epsilon = 10 for (epsilon, delta)-DP mechanism.

The bottom line is privacy is proportional to how much noise the mechanism added in the implementation.
The "relaxed"-DP make epsilon smaller for same utility but also exposed more members to adversary.