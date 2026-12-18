---
layout: post
title:  "在substrate上添加contract runtime"
date:   2020-07-26 09:00:00
categories: Substrate
tags: Substrate contract runtime WASM
author: 吴寿鹤
---

* content
{:toc}

在上一章中介绍了如何使用`node-template`运行`substrate`私链，接下来将介绍如何在`substrate`私链上部署并调用智能合约。在默认的`node-template`中只包含以下几个runtime模块： -
sudo：用于由单账户执行一些需要root执行或者委托其他账户执行的函数。 -
balances：处理账号与余额相关 -
grandpa：用于扩展grandpa共识并且管理共识验证人 -
aura：扩展了aura共识算法 - timestamp：获取与设置链上时间 -
transaction-payment：用于计算交易费用的基础逻辑。

![](/assets/2020-07-26/15963636000760.png)

为了在`node-template`中部署，执行合约，需要添加一个新的`runtime`，在上图的`FRAME pallets`中有一个`contract pallet`可以用于部署和执行`webAssembly`智能合约。

## contracts pallet介绍

`contract pallet`扩展了账户功能，在账户的基础上增加了智能合约功能。所以`contract pallet`既具有普通账户的功能：“可以与其他账户进行转账操作”，也具备智能合约功能：“可以由外部交易调用合约方法，也可以调用其他合约”。

### 合约部署

编译后的智能合约代码通过`put_code`上传到链上并返回`code_hash`，通过返回的`code_hash`可以多次实例化相同的合约。这里与以太坊做一个对比就可以看出`substrate`现将代码存储到链上，然后在进行实例化的好处。在以太坊上有很多逻辑相同的合约，比如`ERC20`，每个`ERC20`的逻辑都是相同的，只是在代币名称，代币发行总量等参数的值上有些差别，但在以太坊上部署`ERC20`合约的时候，每次都需要将相同的合约代码上传到链，这会浪费链上宝贵的存储资源。

[TABLE]

### 合约实例化

合约实例化通过`instantiate`方法，`instantiate`首先会创建一个合约账户，然后通过`code_hash`获取合约代码，并调用合约代码中的`deploy`函数对合约进行初始化。在初始化合约的时候需要向合约账户转一点币，由于系统会根据合约账户消耗的存储空间收取一定比例的租金，当前合约账户余额低于一个规定的额度的时候，合约账户状态会从活着（"Alive"）就会变成墓碑（"tombstone"），并且合约的状态会被清空。让合约从墓碑状态恢复的办法是：“向合约提供被清理的数据，同时向合约账户中提供足够的资金用于支付租赁费用”。

### 合约执行

合约调用通过`call`方法，当智能合约被调用的时候会通过`code_hash`获取合约中的相关函数代码并执行，合约执行后会改变合约账户的存储状态。由于合约执行时需要消耗一定的`gas`，所以当用户每次调用合约时需要指明`gas limit`，未使用的`gas`会返回给用户，当在合约执行的过程中发现`gas`不够，那么合约仅仅会回滚当前的状态，不会向上回滚整个调用栈，例如：合约`A`调用合约`B`时，在执行合约`B`的过程中发生`gas`不足的错位，那么仅仅会回滚合约`B`的状态，合约`A`的状态不会被回滚。

## 添加contracts pallet

在上一章中介绍了如果编译`node-template`，接下来我们将向`node-template`中加入`contracts pallet`模块，之前没有下载`node-template`的可以执行以下命令，编译`node-template`所需要的依赖库可以参考上一章。

[TABLE]

添加`contract pallet`一共需要修改两处地方：

- runtime：在现有runtime中加入`contract pallet`模块
- node：
  - rpc：提供RPC接口给外部程序查询合约状态
  - genesis：将合约模块的配置信息放到创世块中

下面是`node-template`目录的结构，对需要修改的文件做了标注

[TABLE]

### 导入contract依赖

向`runtime`中加入`contract`依赖，将下面的代码拷贝到`runtime/Cargo.toml`文件中。

文件：`runtime/Cargo.toml`

[TABLE]

在`runtime/Cargo.toml`文件的`[features]`中加入下面代码

文件：runtime/Cargo.toml

[TABLE]

\### 导入contract到runtime
现在我们已经成功导入了`contract pallet`依赖包，接下来需要将`contract`导入到`runtime`中，在`lib.rs`中通过`pub use`语句导入`contracts::Schedule`

runtime/src/lib.rs

[TABLE]

在`lib.rs`中实现`contract`的相关`Trait`,`Trait`可以简单理解为面向对象中的接口

文件：runtime/src/lib.rs

[TABLE]

[TABLE]

最后将`contract`加入到`construct_runtime!`宏中

文件：runtime/src/lib.rs

[TABLE]

`contract`模块需要暴露`runtime API`接口给外部程序读取合约状态，首先在`runtime/Cargo.toml`中导入`API`依赖包

文件：runtime/Cargo.toml

[TABLE]

文件：runtime/Cargo.toml

[TABLE]

合约`runtime API`的返回值类型是`ContractExecResult`

文件：runtime/src/lib.rs

[TABLE]

在`impl_runtime_apis!`宏中实现`runtime API`相关接口

[TABLE]

### node配置

将`contracts`加入到`runtime`后，接下来需要在`node`中暴露`RPC`端口，以及在创世块中加入`contract`的配置

#### 暴露RPC端口

在`node`中添加`RPC`服务，以便外部节点可以调用`runtime API`，首先在`node/Cargo.toml`中添加相关依赖包。

文件：node/Cargo.toml

[TABLE]

文件：node/src/service.rs

[TABLE]

`substrate`中提供`RPC`端口让外部与`node`进行交互，但是在默认的`RPC`实现中，并没有实现对`contract`的访问，为了让外部能通过`RPC`端口与`contract`交互，我们需要扩展`RPC`实现，增加对`contracts`模块访问的实现。

[TABLE]

### 创世区块配置

创世块配置在`node/src/chain_spec.rs`文件中，我们需要修改这个文件，在文件头部中导入`ContractsConfig`

文件：node/src/chain_spec.rs

[TABLE]

在`testnet_genesis`方法中添加`contract`默认配置

[TABLE]

### 编译，运行node-template

`contract`模块添加完成后，执行以下命令，编译`node-template`

[TABLE]

编译完成后，运行`node-template`

[TABLE]

现在`contract`模块已经添加到`node-template`中了，在下一章中将介绍如何编写`substrate`智能合约，并部署在`node-template`节点中。

相关文章推荐

- [什么是Substrate](/posts/e5605cc7.html)

- [运行substrate私链](/posts/e9b4c4d6.html)
