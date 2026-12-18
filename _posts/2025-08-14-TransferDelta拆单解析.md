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

用 DEX 聚合器换币的都知道它会把一笔大额订单拆成多条路径，一部分走 Uniswap，一部分走 Curve，可能再掺一跳跨池中转。拆完之后报价页显示"预计得到 0.0084 WBTC"，可用户**实际**拿到了多少？

这个问题对普通用户无所谓，差零点几个百分点骂一句就完了。但对做交易后端的人来说是个必须精确回答的问题：**对账要用这个数字，滑点保护（下单时设定的最低所得，低于就当失败）要用它，"报价与实际成交偏差"这个核心风控指标也离不开它。** 而链上数据看着一团乱麻，一笔交易里几十条 Transfer 事件，中间路径混着手续费和返佣。

**别试图理解交易做了什么，直接算用户地址的资产净变化。** 这个方法叫 Transfer Delta，实现不到 50 行。

## 方法：在单笔交易的 receipt 里累加

一笔交易是一个原子上下文，要么全执行要么全回滚。只要聚合器是在这一笔交易里拆路，所有路径就都发生在它的内部。于是解析逻辑简单得近乎暴力。读代码前先补一句背景。交易执行完，节点会返回一份 receipt，里面记录了这笔交易发出的全部事件日志（logs）；每条 log 的 topics[0] 是事件签名的哈希，topics[1] 和 topics[2] 分别是 Transfer 的转出方与接收方，data 是金额。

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

这段逻辑只统计**用户地址参与**的 Transfer 事件，转入为正、转出为负。跑完这笔交易，结果里只剩两类条目：用户付出的 token（负值）和用户收到的 token（正值）。

## 为什么中间代币不会冒出来

这是这个方法最漂亮的地方。看一笔 USDC → WBTC 经过 ETH 中转的拆单：

```
Transfer(user → aggregator, USDC, 1000)        ← 用户参与，记 -1000
Transfer(aggregator → DEX_1, USDC, 400)        ← 用户不参与，跳过
Transfer(DEX_1 → aggregator, ETH, 2)           ← 跳过
Transfer(aggregator → DEX_2, ETH, 2)           ← 跳过
Transfer(DEX_2 → aggregator, WBTC, 0.0034)     ← 跳过
Transfer(aggregator → DEX_3, USDC, 600)        ← 跳过
Transfer(DEX_3 → aggregator, WBTC, 0.005)      ← 跳过
Transfer(aggregator → user, WBTC, 0.0084)      ← 用户参与，记 +0.0084
```

结果：USDC -1000，WBTC +0.0084，**ETH 根本不出现在结果里**。

其中的道理是，中间代币只在聚合器合约内部流转，聚合器对它的净余额变化为零，进多少出多少。用户地址从未持有过它，所以"用户参与的 Transfer"这个过滤条件天然把整个中间层筛掉了。拆八条路也一样，只有进出用户地址的那几条 Transfer 会被统计，中间环节一律不计。

## 三个必须处理的盲区

方法简单，但直接上线会翻车，有三个盲区：

**原生 ETH 没有 Transfer 事件，要分三种情形。** 用户主动转出 ETH，看交易的 `tx.value`；走 WETH 包装，看 Deposit/Withdrawal 事件；而合约在内部调用里直接把原生 ETH 打给用户地址，receipt 里既没有事件也不在 `tx.value`，完全不可见，需要 `debug_traceTransaction` 或前后余额差才能抓到。这也是聚合器普遍绕 WETH 的原因，绕了就有事件可查。

**转账不等于交换。** 用户地址参与的 Transfer 里可能混着与交换无关的转账：成本侧，钱包自动带出的授权转出；收入侧，返佣、退款打到用户地址，会凭空多出一笔"收到"。要判断哪些转账真正构成这次交换，得结合交易的目标合约过滤，不能见 Transfer 就记。

**多笔交易一个意图。** 聚合器也可能把一单拆成多笔链上交易提交。单笔交易的 delta 只覆盖这一笔，整单的账要在外层按订单号把多笔 delta 合并。

## 拿到真实输出之后

这笔账算出来，下一步是把它接进对账，也就是拿链上实际数与内部记录逐笔核对：

```
报价说：给你 0.0084 WBTC
链上说：用户实际 +0.0082 WBTC
实际成交率 0.0082/0.0084 ≈ 97.6%，偏差 2.4% > 滑点保护 1%
→ 报警，并暂停采用该聚合器的报价
```

从此"实际成交率"有了可计算的口径，聚合器的路由质量如何，每个 DEX 源的真实滑点多大，哪些协议"报价好看执行拉胯"，都能由这个数算出来。

这套账的关键，不在理解交易想干什么，而在直接统计用户地址实际进出了什么，前提是上面三个盲区处理干净。
