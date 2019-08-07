# Differential Privacy
* DP is a tool/ruler to calibrate "privacy" tolerant of our algorithm.
* Privacy is guaranteed by adding noise to either input or output.
* The outcome statistic from a query is independent of each individual contributor. Whether a single person contribute her data to the study or not will not change the result of the output.
* DP let us learn about the entire population without compromising individual user privacy. DP can mask out individual user contributions
* Adversary can not re-identify individual information.
* The goal of privacy-preserving statistical database is to enable the user to learn properties of the population as a whole while protecting the privacy of the individual contributors.
* DP has a maximum number of queries allowed parameter that allows a trade-off between precision of result and amount of leakage.

# DP properties:
* Composition: When 2 answers are returned to an adversary, the total privacy loss is twice as large (2*epsilon), and the privacy guarantee is half as strong. While the amount of “information leakage” from a single query can be bounded by a small value, this value is not zero. Each time you query the database on some function, the total “leakage” increase- and can never go down. Over time, as you make more queries, this leakage can start to add up.
* Protection against arbitrary risk, moving beyond protection against re-identification
* Automatic neutralization of linkage attack, including all those attempted with all past, present, and future datasets and other forms and sources of auxiliary information.
* Quantification of privacy loss. Quantify base on measure of privacy loss. For a fixed bound on privacy loss, which technique provides better accuracy, better privacy? What can be learned about an individual as a result of her private information being included in a differential private analysis is limited. And it quantified by a privacy loss parameter (epsilon). Privacy loss can grow as an individual’s information is used in multiple analyses.
* Group privacy


# How does DP compare to FHE or MPC:
* Amount of data is very important to DP. DP can't work well for a limited dataset.
* The result from a query is not an exact answer (low precision) which is not the case of FHE or MPC.
It is the truth answer + noise.
* Computation require in DP is much faster compare to FHE and MPC.

# Companies using DP:
* Apple: Siri (digital personal assistant), faceID, quick type and emoji suggestion on the keyboard, collect popular health datatype from health apps.
* Google chrome: collect behavioral statistics from Chrome browsers using RAPPOR.
https://github.com/google/rappor. Using local DP into chrome to report statistic such as: which websites cause the browser to crash most often.
* Uber: developed a globally private system to allow its engineer to study large scale ride patterns without touching raw user data. Using Elastic Sensitivity for SQL queries. This help to limit the data access of staff who direct interact with company's data. On github: https://github.com/uber/sql-differential-privacy
* DP is not a good option for start-up with just few hundred users and a tight budget.


# Terminology:
* Epsilon: privacy loss (which is == ln(Pr[output with query on dataset D1]/Pr[output with query on dataset D2]). A small value of epsilon means good privacy. If epsilon == 0, mean the probability of output from a query on dataset with and without 1 row is equal likely the same.
* Delta: probability that we leak addition amount of data (on condition that it satisfied epsilon-privacy).
* Query: is a function to be applied to the database.
* Sensitivity: maximum different between output of any 2 datasets (which different in 1 row). For example: we have a dataset of 100 rows, where each row can only have 1 or 0. The sensitivity of the sum will be 1 because the difference between 100-rows-dataset sum and 99-rows-dataset sum is 1.

# Why anonymized data won't be enough to protect privacy:
* One example is from Netflix ran a competition to develop a better film recommendation algorithm. They released an “anonymized” dataset (which removed identifying information). However, people can re-identify sensitive information using auxiliary information (IMDB data).
* Anonymize the data won’t be enough if we have auxiliary information from other data sources. How can anyone defend against an adversary who has unknown, and possible unlimited help from outside world? **DP offer a solution**.
* DP algorithm can fight against attack that use auxiliary information.
* The algorithm use random noise (adding noise to ground truth) into the mix so that everything an adversary receive becomes noise and imprecise. However, the adversary will be able to estimate the ground truth if he keep repeatly queries. This “estimation from repeated queries” is one of the fundamental limitations of DP. If the adversary can make enough queries to a DP database, they can still estimate the sensitive data. With more and more queries, data is breached.

# Note
* Noise is added to preserve privacy. How much noise should be added? It depends on: 
  * Sensitivity (noise added should depend on the sensitivity of mechanism/algorithm M); 
  * type of noise (Laplace (delta = 0), Gaussian) Laplace guarantee that we won’t leak more data than the amount of epsilon; 
     * Random noise mechanism: which create an error ~ O(sqrt(N))
     * Laplace mechanism: which create a constant error.

  * Desired epsilon; 
  * Desired delta.

# Type of DP: 
* **Local DP** (input perturbation): data are randomly modified and answer to questions are computed using modified data. There is no trusted party. Each person add noise to their own data before they share it. The untrusted aggregator collect data from big group of people. Each person can add noise via "random respond", answer YES/NO based on coin flip. Then each participant true answer is protected.
* **Global DP** (output perturbation): correct answer to queries are computed exactly from the real data, but noisy version of these are reported.
One trusted party (curator) has access to raw data from many people. She does analysis on raw data and add noise to answer. Noise is added by a random number (using probability distribution, which both parties know). She adds random noise to real count and give a noisy sum answer. The answer that untrusted querier received is close to real answer. However, even the untrusted querier know the exact answer of 99 (out of 100) people, with the received answer, he still can't inferred the real answer for the single missing person.
* **Compare between the 2**: 
  * Global DP:
     * Pros: more accurate result because only small amount of noise need to be added at the end of process.
     * Cons: everyone involved has to trust the curator
  * Local DP:
     * Pros: More conservative, safer model
     * Cons: Each individual data point is extremely noisy, not useful on its own.
* Local DP need more data than global DP. Size of the dataset allow us to add more or less noise to dataset.

In the image below, raw data stay safely protected within the green box, and untrusted red parties only see noisy, differential private information
![](https://www.accessnow.org/cms/assets/uploads/2017/10/local-vs-global-cropped.png)
Image credit: Bennett Cyphers


# Challenge in using DP:
by masking outliers, it can sometimes remove relevant or interesting data, especially in a varied datasets, like those involve language. DP means it’s impossible for a system to learn about anything that happens just once in the dataset. 
* Do you have to go get more data of a certain type (**how could we know we have good/enough data**)? 
* How relevant or useful are those unique properties in the dataset?
* If you ask many questions, need large datasets to be able to can give accurate and private answers to all of them (privacy losses accumulate over questions asked)
* DP may not be appropriate if multiple examples correspond to same individual (search queries, restaurant review, ...)
* The more interconnected our data is (A and B are friends because of person C), the trickier it becomes to reason about privacy.
* DP only works to answer simple questions. For a complex data, the methods just add more noise and the results are useless.
* 3 issues need to think about for protecting user privacy:
  * Accumulated knowledge: with enough queries, real information will be revealed. Hence, **privacy budget have to be permanent**. Once untrusted querier use all of their budget, they should never allowed to ask question again.
  * Collusion
  * Correlated data: any 2 data points that are correlated with each other have to be treated, for privacy purposes, as the same data point.


# References:
* A brief introduction to DP, medium
https://medium.com/georgian-impact-blog/a-brief-introduction-to-differential-privacy-eacf8722283b
* Video lectures from Cynthia Dwork
Video about DP: Cynthia videos
https://www.microsoft.com/en-us/research/people/dwork/?from=http%3A%2F%2Fresearch.microsoft.com%2Fen-us%2Fpeople%2Fdwork%2F#!videos
* Calibrating noise to sensitivity in private data analysis
https://www.microsoft.com/en-us/research/wp-content/uploads/2006/03/dmns06.pdf
* Google github example for privacy ML.
https://github.com/tensorflow/privacy


