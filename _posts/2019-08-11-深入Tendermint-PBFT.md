---
layout: post
title:  "深入Tendermint---PBFT共识算法"
date:   2019-08-12 12:00:00
categories: Tendermint
tags: Tendermint 区块链共识算法
author: 吴寿鹤
---

* content
{:toc}


分布式一致性算法一般可以分为两类：拜占庭容错和非拜占庭容错。非拜占庭容错算法如 Paxos, Raft 等在当前的分布式系统中已经广泛使用，而拜占庭容错算法的实际应用范围相对来说小很多(特别是在区块链问世之前)。Tendermint 属于拜占庭容错算法，它针对传统的PBFT算法做了优化，只需要有两轮投票即可达成共识，目前Tendermint算法主要应用在区块链系统中，这篇文章就从原理上来介绍 Tendermint的共识机制。




## Round-based协议

在Tendermint中一共有三种类型的投票：prevote,precommit和commit。当一个block被全网络commit的话，以为着这个block已经被全网超过2/3的Validator签名并广播了。

vote数据结构如下：

![vote](/assets/2019-08-11/vote.jpg)

在链达到一个新的Height时候，系统会运行一个round-based协议来决定下一个block。round-based协议由以下三个步骤构成：proposal，prevote，precommit。以及两个特殊步骤：commit，NewHeight。其中propose，prevote和precommit会分别占用整个round 1/3时间。每一round的时间会比上一round的时间长一点，这是为了让网络在部分同步的情况下最终达成一致性共识。

round-based协议运行过程如下：

![round](/assets/2019-08-11/round.jpg)

## Proposal

在每一轮开始前会通过round-robin方式选出一个proposer，选出的proposal会提交这一轮的proposal。proposer的选择规则请查看之前的一篇文章[出块节点选择](http://www.whatsblockchain.com/2019/08/12/深入Tendermint-Validator/)

proposal的数据结构如下：

![round](/assets/2019-08-11/proposal.jpg)

Round-based协议的第一个步骤是Propose，在propose开始阶段，被选中的proposer会给全网络广播一个proposal。如果proposer锁定在上一轮中的block上，那么proposer在本轮中发起的proposal会是锁定的block，并且在proposal中加上proof-of-lock字段。

## prevote

在Prevote开始阶段，每个Validator会判断自己是否锁定在上一轮的proposed区块上，如果锁定在之前的proposal区块中，那么在本轮中继续为之前锁定的proposal区块签名并广播prevote投票。否则为当前轮中接收到的proposal区块签名并广播prevote投票。如果由于某些原因当前Validator并没有收到任何proposal区块，那么签名并广播一个空的prevote投票。

## Precommit

在precommit开始阶段，每个Validator会判断，是否

## Commit

![pbft](/assets/2019-08-11/pbft.png)

prevote 收到2/3 prevote投票，表示有2/3的Validator对proposal进行确认，但是这是不能直接进行commit，因为这时不能确认是否有2/3的Validator都收到2/3prevote。
这时需要再发起一轮投票，确保有2/3的Validator都收到了

## 不会分叉

## 总结
