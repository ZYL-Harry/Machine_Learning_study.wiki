* Definition: an end-to-end approach to generative semi-supervised learning with normalizing flows, using a latent Gaussian mixture model
* Paper: [Semi-Supervised Learning with Normalizing Flows](https://arxiv.org/abs/1912.13025)

## Normalizing flow
* The change of variable theorem: \
  ![](https://imgos.cn/2024/08/15/66bdde3e968d5.png)
  > Detailed proof: [https://0809zheng.github.io/2022/04/30/variable.html](https://0809zheng.github.io/2022/04/30/variable.html)
* Parameterize likelihood as flow: \
  To maximize the likelihood p(x) as shown above \
  ![](https://imgos.cn/2024/08/15/66bdde3e968d5.png) \
  First, take the log of both sides and get \
  ![](https://imgos.cn/2024/08/15/66bde881e8d41.png)
  

## FlowGMM

## Code
