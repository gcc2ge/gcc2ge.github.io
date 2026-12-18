---
layout: post
title:  "聚合器把一单拆成八条路，你怎么算清用户到底拿到多少"
date:   2025-08-14 09:00:00
categories: 链上交易
tags: DEX 聚合器 对账 Transfer事件
author: 吴寿鹤
---

* content
{:toc}

用 DEX 聚合器换币的都知道它会把一笔大额订单拆成多条路径：一部分走 Uniswap，一部分走 Curve，可能再掺一跳跨池中转。拆完之后报价页显示"预计得到 0.05 WBTC"——但用户**实际**拿到了多少？

这个问题对普通用户无所谓，差零点几个百分点骂一句就完了。但对做交易后端的人来说是个必须精确回答的问题：**对账要它、滑点保护要它、"报价与实际成交偏差"这个核心风控指标也要它。** 而链上数据看起来一团乱麻——一笔交易里几十条 Transfer 事件，中间路径、手续费、返佣混在一起。

先给结论：**别试图理解交易做了什么，直接算用户地址的资产净变化。** 这个方法叫 Transfer Delta，实现不到 50 行。

## 方法：在单笔交易的 receipt 里累加

一笔交易是一个原子上下文——要么全执行要么全回滚。聚合器无论拆多少条路，都发生在这笔交易的内部。于是解析逻辑简单得近乎暴力：

```python
def parse_swap_delta(tx_receipt, user_address):
    deltas = {}
    for log in tx_receipt.logs:
        if log.topics[0] == TRANSFER_EVENT_SIG:
            _from, _to = address(log.topics[1]), address(log.topics[2])
            value, token = uint256(log.data), log.address
            if _from == user_address:
                deltas[token] = deltas.get(token, 0) - value
            if _to == user_address:
                deltas[token] = deltas.get(token, 0) + value
    return deltas   # token 地址 -> 净变化
```

只统计**用户地址参与**的 Transfer 事件，转入为正、转出为负。跑完这笔交易，结果里只剩两类条目：用户付出的 token（负值）和用户收到的 token（正值）。

## 为什么中间代币不会冒出来

这是这个方法最漂亮的地方。看一笔 USDC → WBTC 经过 ETH 中转的拆单：

```
Transfer(user → aggregator, USDC, 1000)     ← 用户参与，记 -1000
Transfer(aggregator → DEX_1, USDC, 400)     ← 用户不参与，跳过
Transfer(DEX_1 → aggregator, ETH, 2)        ← 跳过
Transfer(aggregator → DEX_2, ETH, 2)        ← 跳过
Transfer(DEX_2 → aggregator, WBTC, 0.05)    ← 跳过
Transfer(aggregator → user, WBTC, 0.05)     ← 用户参与，记 +0.05
```

结果：USDC -1000，WBTC +0.05，**ETH 根本不出现在结果里**。

原因一句话：中间代币只在聚合器合约内部流转，聚合器对它的净余额变化为零——进多少出多少。用户地址从未持有过它，所以"用户参与的 Transfer"这个过滤条件天然把整个中间层筛掉了。拆单拆八条路也一样：拆 N 次就累加 N 次，净值还是最终值。

## 三个必须处理的盲区

方法简单，但直接上线会翻车，有三个盲区：

**原生 ETH 没有 Transfer 事件。** ETH 的转移要么在交易的 `value` 字段里，要么以 WETH 的 Deposit/Withdrawal 事件出现。所以解析要补两路：`tx.value` 计入 ETH delta，WETH 的 Deposit/Withdrawal 事件映射成 ETH 的进出。

**转账不等于交换。** 用户地址参与的 Transfer 里可能混着纯粹的转账（返佣、退款、攻击者的干扰事件）。Delta 方法算出的"付出/收到"要判断哪些构成一次交换，需要结合交易的目标合约——只发给普通地址的转出不能算进成本。

**多笔交易一个意图。** 聚合器也可能把一单拆成多笔链上交易提交。单笔交易的原子性只保证单条路径内正确，跨交易要在外层按订单号把多笔的 delta 再合并一次。

## 拿到真实输出之后

Transfer Delta 的真正价值不在解析本身，而在它给对账闭环提供了**链上权威事实**：

```
报价说：给你 0.0500 WBTC
链上说：用户实际 +0.0487 WBTC
偏差 2.6% > 滑点保护 1% → 报警/拒算这笔报价
```

从此"实际成交率"这个指标有了可计算的口径，聚合器路由质量、每个 DEX 源的真实滑点、甚至"报价好看执行拉胯"的协议，全部可以从这个数里长出来。

链上系统做数据解析有个通用原则，这次又验证了一遍：**不要解析意图，要解析事实。** 交易想干什么不重要，用户地址的余额实际怎么变，才是唯一可信的账本。
