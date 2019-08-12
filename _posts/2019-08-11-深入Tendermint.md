---
layout: post
title:  "深入tendermint"
date:   2019-08-11 12:00:00
categories: Tendermint
tags: Tendermint 区块链共识算法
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

validator可以配置一个或多个，但只会有一个Validator被选中作为proposer出块，那么如何选择proposer呢？Tendermint采取round-robin策略选择proposer，


下面这张图演示了如何选择proposer的过程：

![validators](/assets/2019-08-11/validators.jpg)

例：Validator集合={A:1,B:2,C:3}

首先假设我们在创世块中一个配置了三个Validator分别是A，B，C他们的stake分别是1，2，3。stake是什么？之前提到过Tendermint的共识算法是POS+BFT，这里的stake就是POS算法的权重，类似于POW算法的算力，用来衡量一个节点的权重的。



出块人的顺序与验证人的Accum参数相关，谁的Accum大，谁先出块，而Accum的值与VotingPower（投票力）又紧密相连。 在节点运行起来之前，会进行初始化，初始化的时候每个验证人的Accum与验证人的VotingPower一样。0高度第一轮的出块人是Accum值最大的那个验证人。 Accum每轮都会进行改变，每轮的出块人也会改变。 选出来了一组validator节点后，全网所有validator节点都会存一份，比如放在一个循环数组里。 一般一个区块大部分情况下只需要一轮(round)就能产生，网络不好的时候可能要多轮才能出一个块。无论如何，每一轮都会有一个新的validator作为proposer, 轮换规则就是很简单的依次递增，第一轮，会选择数组中第0个validator作为proposer, 第二轮选择第1个validator,一次类推，到达最后一个后，重置为0，这样无限循环。

然后开始共识算法，第0轮回选择位置为0的validator 作为proposer节点，第1轮选择位置为1的validator, 第2轮选择位置为2的validator作为proposer, 到达最后一个后在重置为0，无限循环。 这种round-robin 策略，能有效的略过超时的proposer节点。如果一个proposer节点挂了或者所在网络很差，大部分节点都不能按时收到一个新快，于是超时后每个验证节点会在本机构造出一个空块，并广播投票消息出去，经过pre-vote和pre-commit两轮投票之后，最后commit一个空块，等价于什么不做，高度不变，开始新一轮。由于每开始新一轮，都会按顺序换成下一个proposer，这样就自然跳过了挂掉的proposer节点，算法能自动进行下去。



#### PBFT算法

### 状态机复制
### ABCI接口

## 亲自动手实现一个公链
