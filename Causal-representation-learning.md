# Causality

# Causal representation learning
* Paper: [Towards Causal Representation Learning](https://arxiv.org/abs/2102.11107#:~:text=A%20central%20problem%20for%20AI%20and%20causality%20is,%20thus,%20causal)
* Goal: discover high-level causal variables (a representation (partially) exposing the unknown causal structure, which variables describe the system and their relations) from high-dimensional and low-level observations.

# Invariant risk minimization (IRM)
* Paper: [Invariant Risk Minimization](https://arxiv.org/abs/1907.02893)
* A side point: mixing and shuffling dataset from different environment can discard what information is stable across training environments. 
  > Shuffling is used to make the distribution of training data and test data similar based on the i.i.d. assumption of machine learning, but when collecting data from different environment (not i.i.d.) and mixing them to receive a big dataset and shuffling them when training, we destroy how the data distribution changes across data sources.
* IRM principle: To learn invariances across environments, ﬁnd a data representation such that the optimal classiﬁer on top of that representation matches for all environments.
## Basic formulation of the problem
* Datasets: \
  ![](https://s2.loli.net/2024/10/02/mfjZHcK81V9qnS4.png)
* Goal: learn a predictor Y ≈ f(x) to minimize the maximum loss of the predictor in all environments \
  ![](https://s2.loli.net/2024/10/02/s8f1QVYnXh2uc6O.png)
## IRM formulation


# Structured representation
* Paper: [Structure by Architecture: Structured Representations without Regularization](https://arxiv.org/abs/2006.07796#:~:text=We%20design%20a%20novel%20autoencoder%20architecture%20capable%20of%20learning%20a)

# CausalVAE
* Paper: [CausalVAE: Structured Causal Disentanglement in Variational Autoencoder](https://arxiv.org/abs/2004.08697#:~:text=We%20thus%20propose%20a%20new%20VAE%20based%20framework%20named%20CausalVAE,)
