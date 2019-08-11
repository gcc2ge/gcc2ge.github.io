---
layout: post
title:  "深入tendermint"
date:   2019-08-11 12:00:00
categories: Tendermint
tags: Tendermint
author: 吴寿鹤
---

* content
{:toc}

现在将从三个方面深入介绍Tendermint

- 共识算法
  - 出块节点选择
  - PBFT算法
- 状态机复制
- ABCI接口




### 共识算法

分布式一致性算法一般可以分为两类：拜占庭容错和非拜占庭容错。 非拜占庭容错算法如 Paxos, Raft 等在当前的分布式系统中已经广泛使用，而拜占庭容错算法的实际应用范围相对来说小很多(特别是在区块链问世之前)。 Tendermint 属于拜占庭容错算法，它针对传统的 PBFT 算法做了优化，只需要有两轮投票即可达成共识，目前 Tendermint 算法主要应用在区块链系统中，这篇文章就从原理上来介绍 Tendermint 的共识机制。

#### 出块节点选择

Tendermint本身是BFT+POS共识，在BFT之前需要先通过POS方法选出一个proposer来进行提案，proposer是从Validator节点中选出的，Validator是在创世区块（genesis.json)中配置的。

这里有两个概念区分一下：
- validator：所有参与共识验证的节点
- proposer：出块节点，validator中选出来的出块节点

validator可以配置一个或多个，但只会有一个Validator被选中作为proposer出块，那么如何选择proposer呢？下面这张图演示了如何选择proposer的过程：

![validators](/assets/2019-08-11/validators.jpg)


#### PBFT算法

### 状态机复制
### ABCI接口

## 亲自动手实现一个公链
