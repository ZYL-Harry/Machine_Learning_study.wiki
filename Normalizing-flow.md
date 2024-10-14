# Generative model
Generative model is a kind of model used in self-supervised learning, it is mainly based on the idea of "**generate x based on given feature z with a network G**", which is shown in the following picture. \
![](https://krseoul.imgtbl.com/i/2024/07/15/6694a3ae6b28d.png) \
In theory, the object is to maximize P(x) as \
![](https://krseoul.imgtbl.com/i/2024/07/15/6694ab69e352b.png) \
**_For flow-based models, they directly optimize the objective function._**

# Introduction
Given data _X_ and latent feature _Z_, an invertible mapping _f: X→Z_, which is formulated as \
  ![](https://imgos.cn/2024/08/15/66bdebb519eb7.png)
* The change of variable theorem: \
  ![](https://imgos.cn/2024/08/15/66bdde3e968d5.png)
  > Detailed proof: [https://0809zheng.github.io/2022/04/30/variable.html](https://0809zheng.github.io/2022/04/30/variable.html)
* Parameterize likelihood as flow: \
  To maximize the likelihood p(x) as shown above \
  ![](https://imgos.cn/2024/08/15/66bdde3e968d5.png) \
  First, take the log of both sides and get \
  ![](https://imgos.cn/2024/08/15/66bde881e8d41.png) \
  This setting allows us to **directly train the model via maximum likelihood** as we can compute the log marginal likelihood exactly. \
  As **the latent _Z_ is a normalized Gaussian distribution**, this method is called "Normalizing flow".

# NICE
* Paper: [NICE: Non-linear Independent Components Estimation](https://arxiv.org/abs/1410.8516)

# Real NVP
* Paper: [Density estimation using Real NVP](https://arxiv.org/abs/1605.08803)

# Glow
* Paper: [Glow: Generative Flow with Invertible 1x1 Convolutions](https://arxiv.org/abs/1807.03039)
