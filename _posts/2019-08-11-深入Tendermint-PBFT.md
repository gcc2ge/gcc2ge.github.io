---
layout: post
title:  "深入Tendermint --- PBFT共识算法"
date:   2019-08-12 12:00:00
categories: Tendermint
tags: Tendermint 区块链共识算法
author: 吴寿鹤
---

* content
{:toc}

## 共识算法

分布式一致性算法一般可以分为两类：拜占庭容错和非拜占庭容错。非拜占庭容错算法如 Paxos, Raft 等在当前的分布式系统中已经广泛使用，而拜占庭容错算法的实际应用范围相对来说小很多(特别是在区块链问世之前)。Tendermint 属于拜占庭容错算法，它针对传统的PBFT算法做了优化，只需要有两轮投票即可达成共识，目前Tendermint算法主要应用在区块链系统中，这篇文章就从原理上来介绍 Tendermint的共识机制。

## BFT共识



![pbft](/assets/2019-08-11/pbft.png)

## 不会分叉

## 总结
