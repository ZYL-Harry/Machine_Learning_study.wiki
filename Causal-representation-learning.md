# Causality

# Causal representation learning
* Paper: [Towards Causal Representation Learning](https://arxiv.org/abs/2102.11107#:~:text=A%20central%20problem%20for%20AI%20and%20causality%20is,%20thus,%20causal)
* Goal: discover high-level causal variables (a representation (partially) exposing the unknown causal structure, which variables describe the system and their relations) from high-dimensional and low-level observations.

# Invariant risk minimization (IRM)
* Paper: [Invariant Risk Minimization](https://arxiv.org/abs/1907.02893)
* A side point: mixing and shuffling dataset from different environment can discard what information is stable across training environments. 
  > Shuffling is used to make the distribution of training data and test data similar based on the i.i.d. assumption of machine learning, but when collecting data from different environment (not i.i.d.) and mixing them to receive a big dataset and shuffling them when training, we destroy how the data distribution changes across data sources.
  
  **This side point motivates that each environment should be considered separately.**
* **IRM principle:** _To learn invariances across environments, ﬁnd a data representation such that the optimal classiﬁer on top of that representation matches for all environments._
* Assumption: the data from all the environments share the same underlying structural equation model.
## Basic formulation of the problem
* Datasets: \
  ![](https://s2.loli.net/2024/10/02/mfjZHcK81V9qnS4.png)
* Goal: learn a predictor Y ≈ f(x) to minimize the maximum loss of the predictor in all environments \
  ![](https://s2.loli.net/2024/10/02/s8f1QVYnXh2uc6O.png)
## IRM formulation
* Formal goal: \
  ![](https://s2.loli.net/2024/10/03/NAjMslPfOUhWqm4.png) \
  This thought searching for invariance clarifies common **induction methods** in science.
* Constrained optimization problem: \
  The formal goal can be achieved with two steps: \
  &ensp; 1: Mind for **the data representation Φ** to predict well; \
  &ensp; 2: Elicit **an invariant predictor ω** among the useful representations. \
  Then, the constrained optimization problem is to **minimize empirical risk but subject to invariant predictors**, which can be stated as: \
    ![](https://s2.loli.net/2024/10/03/hOUMEzSjni7Pb8X.png) \
  As this formulation of IRM is a hard solved bi-leveled optimization problem, then it need to be instantiate into some practical version.
* IRMv1: \
  ![](https://s2.loli.net/2024/10/03/IxciJq4daMkFuwB.png) \
  In this version, Φ becomes the entire invariant predictor, and ω =1.0 is a scalar and fixed "dummy" classifier. The theoretical process for IRMv1 is stated as follows: 
  > **Step 1: translate IRM into the penalized loss** \
  > &ensp;&ensp;&ensp;![](https://s2.loli.net/2024/10/03/UoSunkzrP2J6yOT.png) \
  > **Step 2: assume ω as a linear-least squares regression and design the penalty** \
  > &ensp;&ensp;&ensp;![](https://s2.loli.net/2024/10/03/L8OguIXkv39yn1M.png) \
  > &ensp;&ensp;&ensp;Then, choose a simple penalty based on discrepancy between classifiers of each environment and the optimal one: \
  > &ensp;&ensp;&ensp;![](https://s2.loli.net/2024/10/03/QYcqr54dfptiOeH.png) \
  > &ensp;&ensp;&ensp;However, as the existence of matrix inversion in the explicit solution of ω, this penalty results in a discontinuous case. Therefore, it can be simplified by multiplying both sides to construct a new version: \
  > &ensp;&ensp;&ensp;![](https://s2.loli.net/2024/10/03/i9e7Nc5Z8mqB3Cn.png) \
  > **Step 3: fix the linear classifier ω with an invertible mapping** \
  > &ensp;&ensp;&ensp;Due to the problem of over-parameterization, rewriting the invariant predictor with an invertible mapping Ψ as: \
  > &ensp;&ensp;&ensp;![](https://s2.loli.net/2024/10/03/UdFDuwE9IBJmAcr.png) \
  > &ensp;&ensp;&ensp;Then, the relaxed version of IRM becomes: \
  > &ensp;&ensp;&ensp;![](https://s2.loli.net/2024/10/03/9QlSJPwNbTZrg84.png) \
  > **Step 4: set fixed classifier to monitor invariance** \
  > &ensp;&ensp;&ensp;The authors supposed \
  > &ensp;&ensp;&ensp;![](https://s2.loli.net/2024/10/04/wexyC1HQiJsPl72.png) \
  > &ensp;&ensp;&ensp;Then, they proposed theorem 4 as \
  > &ensp;&ensp;&ensp;![](https://s2.loli.net/2024/10/03/T1dh8cX9ZfNeUgH.png) \
  > &ensp;&ensp;&ensp;Proof: \
  > &ensp;&ensp;&ensp;&ensp;&ensp;&ensp;![](https://s2.loli.net/2024/10/04/g9BGMcQrA1uDhNZ.png) \
  > &ensp;&ensp;&ensp;From theorem 4, the dimension of classifier ω is unspecified and is selected with the dimension of representation Φ. Then, to simplify the problem, ω is set to be fixed scalar 1.0, and the optimization object becomes: \
  > &ensp;&ensp;&ensp;![](https://s2.loli.net/2024/10/03/vXQb6cdk4ETqGNi.png) \
  > **Step 5: extend to general loss** \
  > &ensp;&ensp;&ensp;Using the penalty obtained in Step 2, the general function of loss can be written as: \
  > &ensp;&ensp;&ensp;![](https://s2.loli.net/2024/10/03/kZWGHix6hdvwptC.png) \
  > &ensp;&ensp;&ensp;Proof: \
  > &ensp;&ensp;&ensp;![](https://s2.loli.net/2024/10/05/RAXoUJr8FHsPxtj.png)
## Environment inference
### Environment inference
* Paper: [Environment Inference for Invariant Learning](https://arxiv.org/abs/2010.07249)
* Idea: Using a probability distribution q to a soft assignment of environments, which is obtained by capturing the worst-case environments for a fixed classifier

### Heterogeneous Risk Minimization
* Paper: [Heterogeneous Risk Minimization](https://arxiv.org/abs/2105.03818)


# The risks of invariant risk minimization
* Paper: [The Risks of Invariant Risk Minimization](https://arxiv.org/abs/2010.05761#:~:text=Recently,%20Arjovsky%20et%20al.%20(2019)%20proposed%20Invariant%20Risk%20Minimization%20(IRM),)

# Information bottleneck for invariant risk minimization (IB-IRM)
* Paper: [Invariance Principle Meets Information Bottleneck for Out-of-Distribution Generalization](https://arxiv.org/abs/2106.06607v2)

# Bayesian invariant risk minimization (BayesionIRM)
* Paper: [Bayesian Invariant Risk Minimization](https://ieeexplore.ieee.org/document/9878543)
  
# Sparse invariant risk minimization (SparseIRM)
* Paper: [Sparse Invariant Risk Minimization](https://proceedings.mlr.press/v162/zhou22e.html#:~:text=In%20this%20paper,%20we%20propose%20a%20simple%20yet%20effective%20paradigm)
## Problem setting
* Problem: IRM performs poorly in the case of over-parameterized deep neural netowrk. \
  ![](https://s2.loli.net/2024/10/05/mwpO1G8XVbrEa6i.png)
  > **Empirical verification:** \
  > ![](https://s2.loli.net/2024/10/05/BwEiI28VtaJY7Sq.png) \
  > **Theoretical proof:** \
  > &ensp;&ensp;&ensp; \
  > **In addition, the authors find out that the reason of overfitting is mistakenly using some spurious features.** \
  > ![](https://s2.loli.net/2024/10/05/SugKZqyicOR875v.png) \
  > **Theoretical proof:** \
  > &ensp;&ensp;&ensp;
  
## Solution
  * Key idea: The authors use **sparsity constraint in the training process to make the subnetwork small** so that the spurious and random features is prevented from leaking into the subnetwork and **the network has to identify and focus on invariant features to achieve smaller loss**.
  * Sparse invariant risk minimization objective: \
    ![](https://s2.loli.net/2024/10/05/2Qo3fU7jKuBrzml.png) \
    where m is a binary mask to perform feature selection, K is used to control the total model size. In practice, m is reparameterized to be a independent Bernoulli random variables and transform the optimization objective as : \
    ![](https://s2.loli.net/2024/10/05/UpWXPx2T7QqsFlj.png)

# Structured representation
* Paper: [Structure by Architecture: Structured Representations without Regularization](https://arxiv.org/abs/2006.07796#:~:text=We%20design%20a%20novel%20autoencoder%20architecture%20capable%20of%20learning%20a)

# CausalVAE
* Paper: [CausalVAE: Structured Causal Disentanglement in Variational Autoencoder](https://arxiv.org/abs/2004.08697#:~:text=We%20thus%20propose%20a%20new%20VAE%20based%20framework%20named%20CausalVAE,)

# CITRIS
* Paper: [CITRIS: Causal Identifiability from Temporal Intervened Sequences](https://arxiv.org/abs/2202.03169#:~:text=In%20this%20paper,%20we%20propose%20CITRIS,%20a%20variational%20autoencoder%20framework)
* **TRIS: temporal intervened sequences** \
  Data generated by a latent temporal causal process with causal factors.
  <p align="center">
  <img src="https://s2.loli.net/2024/10/07/CH8V5RL3F2AvJBf.png" width="300;" />
  </p>


# iCITRIS
* Paper: [iCITRIS: Causal Representation Learning for Instantaneous Temporal Effects](https://arxiv.org/abs/2206.06169v1)
* **iTRIS: instantaneous temporal intervened sequences** \
  Data generated by a latent temporal causal process with **causal factors**, including causal relations **across time steps (i.e. temporal)** and **within a time step (i.e. instantaneous)**.
  <p align="center">
  <img src="https://s2.loli.net/2024/10/07/QGSBNxtPViYsCdj.png" width="300;" />
  </p>

# CRP model
* Paper: [Time Series Prediction With Events Disturbance Based Causal Representation Learning](https://openreview.net/forum?id=vgD20RxsC0)
