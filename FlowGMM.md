* Definition: an end-to-end approach to generative semi-supervised learning with normalizing flows, using a latent Gaussian mixture model
* Paper: [Semi-Supervised Learning with Normalizing Flows](https://arxiv.org/abs/1912.13025)

## Normalizing flow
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
  As **the latent _Z_ is a normalized Gaussian distribution**, this method is called "Normalizing flow". By the way, in FlowGMM, the amount of flow _K_ is 1.

## FlowGMM
### Maximum object
As the latent _Z_ is a Gaussian distribution as \
![](https://imgos.cn/2024/08/15/66bdf28ac47bd.png) \
The likelihood for labeled data and unlabeled data are calculated respectively:
  * For labeled data, \
  ![](https://imgos.cn/2024/08/15/66bdf13b858de.png)
  * For unlabeled data, \
  ![](https://imgos.cn/2024/08/15/66bdf8d35aebe.png)

Then, the object is to maximize: \
![](https://imgos.cn/2024/08/15/66bdfc176c9c4.png)

## Code
* Official code: [https:// github.com/izmailovpavel/flowgmm](https:// github.com/izmailovpavel/flowgmm)