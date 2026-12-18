---
layout: post
title:  "运行substrate私链"
date:   2020-07-25 09:00:00
categories: Substrate
tags: Substrate 私链 运行
author: 吴寿鹤
---

* content
{:toc}

上一篇简要说明了什么是`substrate`，在这一篇中将从实践角度近距离接触一下`substrate`，在本篇中我们将手动编译运行一个`substrat`私有节点，并且验证以下几个功能：

- 基于`substrate node-template`搭建一个私有节点
- 启动多个节点组成网络
- 自定义出块节点
  - 生成 `ed25519` 和`sr25519` 密钥对
- 自定义创世区块，创建`chainspec.json`文件

## rust安装

`substrate`是用`rust`语言编程的，在搭建`substrate`私链的时候需要先编译`substrate`，所以需要安装`rust`相关编译环境。但是一般我们不单独下载`rust`的编译器，而是使用一个叫`rustup`的工具安装`rust`相关的一整套工具链，包括编译器、标准库、`cargo`等。使用这个工具，我们还可以轻易地更新版本、切换渠道、多工具链管理等。

`rustup`安装

[TABLE]

为了让下载更顺畅，可以配置国内源。在~/.profile中添加如下两行：

[TABLE]

## 安装依赖

编译安装`substrate`需要一些预装依赖。`substrate`提供了快速安装和完全安装两种形式，都是傻瓜式一键安装

### 快速安装

快速安装仅安装依赖项，而不编译`substrate`。

[TABLE]

从`https://getsubstrate.io`脚本中可以看出，脚本安装了以下三个依赖库：

- OpenSSL 包含了一系列的软件包来实现安全通信，还是一个通用的加密库
- CMake 是一个跨平台的编译打包工具
- LLVM 是一个编译器框架，用来生成虚拟机字节码或者二进制机器码

### 完全安装

完全安装花费的时间很长，需要大概几分钟到十几分钟，具体时间取决于运行脚本的硬件，因为它还会编译`substrate`框架所需的所有`rust`库

[TABLE]

完整安装除了包含上面的内容，还将安装以下两个工具：

- `subKey`：用于创建`substrate`私钥的命令行工具
- `substrate node`：预配置的`substrate`节点，可以直接接入`substrate`测试网络

安装完成后执行命令检查安装是否正确:

[TABLE]

默认情况下，`substrate`和工具程序安装在`~/.cargo/bin`目录中，执行以下命令看一下安装的程序：

[TABLE]

你会注意到除了`substrate`和`subkey`，还有`substrate-node-new`和`substrate-module-new`这两个程序，接下来我们将使用这些程序来创建新的私有节点。

> 由于完全安装的方式消耗时间很长，我们可以选择快速安装，需要的程序可以在使用到的时候在手动编译安装

## 安装node-template

`substrate`作为一个标准的区块链开发框架，不仅提供了必备的底层公共组件（如数据库、共识、`P2P`、交易池）和通用的`runtime`模块（如资产相关的`balances`，治理相关的`democracy`等），还提供了将各个功能组件连接起来的节点模板程序（`node-template`）。

从`github`上下载节点模板代码`Substrate Node Template (version v2.0.0-rc4)`

[TABLE]

`substrate`采用最新稳定版`rust`进行编译。为保证`rust`编译器是最新的，运行如下命令：

[TABLE]

`substrate`会使用到`WebAssembly(Wasm)`，需要配置`rust`编译器使用`nightly`版本进行编译，命令如下：

[TABLE]

接下来就可以进行编译了：

[TABLE]

编译过程大概需要15到30分钟，具体视网络和机器性能而定。

编译过程中需要从`cartes.io`中下载一些依赖包，如果`crates`里面包下载过慢，可更改为国内源，修改`~/.cargo/config`文件，文件内容：

[TABLE]

其中`http`下`check-revoke=false`的设置是为了解决有些包无法下载的问题。

## 单节点启动

编译完成后，接下来开始启动一个单节点，首先执行以下命令清除数据：

[TABLE]

然后通过以下命令运行节点，`--dev`表示启动一个本地开发链：

[TABLE]

看到高度一直在增加，说明链已经在生产新的区块了，启动成功。从浏览器中打开[https://polkadot.js.org/apps/#/settings?rpc=ws://127.0.0.1:9944](https://polkadot.js.org/apps/#/settings?rpc=ws://127.0.0.1:9944)链接，其中`rpc=ws://127.0.0.1:9944`表示通过`websocket`方式连接你本地节点

![](/assets/2020-07-25/28473.png)

打开Accounts选项卡，你会看到已经有几个内置账号，并且账号有`Token`：

![](/assets/2020-07-25/28456.png)

点击"添加账号"按钮创建一个自己的账号:

![](/assets/2020-07-25/28480.png)

创建完成后点击右边导航"交易"菜单向你的账号转账，转账从`Alice`转给`gcc2ge`

![](/assets/2020-07-25/28484.png)

转账成功后会收到转账成功的通知

![](/assets/2020-07-25/28490.png)

至此你的第一个Substrate链就算创建完成了。

## 多节点启动

接下来演示使用两个内置的账户`Alice`与`Bob`作为出块节点组成区块链网络。

在启动`Alice`节点之前先清空数据：

[TABLE]

启动`Alice`节点：

[TABLE]

命令行参数的解释如下：

- `--base-path /tmp/alice`：节点数据存储的位置
- `--chain=local`：指定了节点所处的网络类型，这里`local`表示本地测试网络，`dev`表示本地开发，`staging`表示公开测试网络
- `--alice`：模块节点程序启动时需要私钥，这里我们用了预置的`Alice`用户私钥
- `--port 30333`：指定`p2p`协议的`TCP`端口
- `--ws-port 9944`：指定`websocket`接听端口
- `--rpc-port 9933`：指定`rpc`监听端口
- `--telemetry-url 'ws://telemetry.polkadot.io:1024 0'`：将节点的监控数据发送到指定的监控服务器
- `--validator`：启用`validator`模式，参与区块生产

启动完成后，输出如下：

[TABLE]

> `2020-07-20 11:39:46 🔨 Initializing Genesis block/state (state: 0x4a9b…7ece, header-hash: 0x2d08…1087)`，表示当前节点正在使用的创世块信息，当启动另一个节点的时候可以验证两个节点使用的创世块是否一致。
>
> `2020-07-20 11:39:46 🏷 Local node identity is: 12D3KooWSXvKQoxGzG7vwpuLNTP4uf7Z2aLroqEf2VJGZA5dXc8W (legacy representation: QmXkF8Q7g4gGSAgSRhqGrPKiNpcjeRAD8wcS7hUH5umjEe)`表示当前节点`Alice`的`peer id`信息，当另一个节点需要加入网络的时候需要得到`Alice`的`peer id`
>
> `2020-07-20 11:49:38 💤 Idle (0 peers), best: #0 (0x2d08…1087), finalized #0 (0x2d08…1087), ⬇ 0 ⬆ 0`，当前节点处于空闲状态，并没有产生区块，需要另一个节点加入到网络中时候才开始产生区块

打开一个新的命令行窗口，启动`Bob`节点，同样在启动之前先清空数据：

[TABLE]

启动`Bob`节点：

[TABLE]

`Bob`的启动参数中大多数与`Alice`是相同的，下面对一些不同点做解释： -
由于`Alice`与`Bob`运行在同一台机器上，所以为Bob节点指定了不同的数据存储路径、p2p端口等。 -
`--bootnodes`指明了依赖的启动节点信息，这里使用了`Alice`节点作为启动节点 -
`<Alices IP Address>`：`Alice`的`IP`地址，127.0.0.1 -
`<Alices Port>`：`Alice`的端口`30333` -
`<Alices Peer ID>`：`Alice`的节点`ID`为`12D3KooWSXvKQoxGzG7vwpuLNTP4uf7Z2aLroqEf2VJGZA5dXc8W`

`Bob`完整的启动命令如下：

[TABLE]

如果一切正常，你应该能够看到：

[TABLE]

> `2020-07-20 12:03:08 🔍 Discovered new external address for our node: /ip4/127.0.0.1/tcp/30334/p2p/12D3KooWFXtZhw1D1Abx7kEPwcMKopKg47VgbvLCv6PaRr8zd98d`表示`Bob`已经连接上了`Alice`的节点
>
> `2020-07-20 12:03:11 💤 Idle (1 peers), best: #0 (0x2d08…1087), finalized #0 (0x2d08…1087), ⬇ 1.3kiB/s ⬆ 1.3kiB/s`表示`Bob`已经同步了`Alice`的创世块，可以与上面`Alice`的创世块信息做对比看是否两个创世块的信息是否一致。

同样可以在浏览器中打开[https://polkadot.js.org/apps/#/settings?rpc=ws://127.0.0.1:9944](https://polkadot.js.org/apps/#/settings?rpc=ws://127.0.0.1:9944)链接，查看区块状态。

## 私钥生成

目前我们使用的是内置的账户作为区块生产者，现在我们将生成自己的账户，并且将账户作为区块生产者加入到区块链网络中。

### 方法一：subkey

`subkey`是一个生成私钥的工具，首先需要编译生成`subkey`，这个过程需要大概15分钟。

[TABLE]

接下来将生成两种类型地址，分别用于区块生产，区块最终确认。

#### sr25519

`sr25519`用于`Aura`共识算法区块生成，执行下面命令将生产一个助记符，并且生成`sr25519`相关的公钥以及地址

[TABLE]

\#### Ed25519

`ed25519`用于`GRANDPA`算法做区块最终确认，使用上面的助记符生成`ed25519`相关的公钥以及地址。

> sr25519与ed25519使用的都是同一条椭圆曲线curve25519。

[TABLE]

### 方法二：Polkadot-JS 页面

由于`subkey`编译生成时间较长，为了快速生成相关私钥可以在浏览器中打开[https://polkadot.js.org/apps/#/settings?rpc=ws://127.0.0.1:9944](https://polkadot.js.org/apps/#/settings?rpc=ws://127.0.0.1:9944)链接。点击左侧账户，生成相关私钥。

![](/assets/2020-07-25/28521.png)

### 方法三：预生成地址

如果以上两种方法生成地址失败，可以暂时使用下面预生成的地址，用于继续学习下面的内容

**地址一**

| Key | Value |
|----|----|
| Secret phrase | `clip organ olive upper oak void inject side suit toilet stick narrow` |
| Secret seed | `0x4bd2b2c1dad3dbe3fa37dc6ad5a4e32ddd8ad84b938179ac905b0622880e86e7` |
| **SR25519** |  |
| Public key | `0x9effc1668ca381c242885516ec9fa2b19c67b6684c02a8a3237b6862e5c8cd7e` |
| SS58 Address | `5FfBQ3kwXrbdyoqLPvcXRp7ikWydXawpNs2Ceu3WwFdhZ8W4` |
| **ED25519** |  |
| Public key | `0xb48004c6e1625282313b07d1c9950935e86894a2e4f21fb1ffee9854d180c781` |
| SS58 Address | `5G9NWJ5P9uk7am24yCKeLZJqXWW6hjuMyRJDmw4ofqxG8Js2` |

**地址二**

| Key | Value |
|----|----|
| Secret phrase | `paper next author index wedding frost voice mention fetch waste march tilt` |
| Secret seed | `0x4846fedafeed0cf307da3e2b5dfa61415009b239119242006fc8c0972dde64b0` |
| **SR25519** |  |
| Public key | `0x74cca68a32156615a5923c67024db70da5e7ed36e70c8cd5bcf3556df152bb6d` |
| SS58 Address | `5EhrCtDaQRYjVbLi7BafbGpFqcMhjZJdu8eW8gy6VRXh6HDp` |
| **ED25519** |  |
| Public key | `0x0fe9065f6450c5501df3efa6b13958949cb4b81a2147d68c14ad25366be1ccb4` |
| SS58 Address | `5CRZoFgJs4zLzCCAGoCUUs2MRmuD5BKAh17pWtb62LMoCi9h` |

## 自定义创世块

之前启动节点的时候用到了`--chain local`，这是一个预定义的`chain spec`，在这个创世块文件中将`Alice`与`Bob`作为验证着，现在我们可以基于这个创世块模板做修改，创建我们自己的创世块文件，首先将`local`内置的创世块文件导出：

[TABLE]

执行`cat customSpec.json`命令，打开`customSpec.json`文件：

[TABLE]

接下来我们将`customSpec.json`文件中的`aura`与`grandpa`字段里面的地址改成我们的，修改完成后将`customSpec.json`做格式转化：

[TABLE]

接下来向其他节点分发`customSpecRaw.json`文件，其他节点启动的时候需要指定`customSpecRaw.json`作为创世文件。

[TABLE]

- `--chain`指定`customSpecRaw.json`作为创世文件

启动成功后，输出如下：

[TABLE]

## Keystore

由于`substrate`共识算法的特性，在生成区块的时候`aura`需要节点的私钥来签名区块，在对区块做最终确认的时候`GRANDPA`也需要节点的私钥对区块进行签名，所以我们需要将两个私钥分别上传到`keystore`目录中。

### 方法一：Polkadot-JS Apps UI

同样在浏览器中打开[https://polkadot.js.org/apps/#/settings?rpc=ws://127.0.0.1:9944](https://polkadot.js.org/apps/#/settings?rpc=ws://127.0.0.1:9944)链接，点击左侧“工具箱”，在右侧页面中分别选择`auther`与`insertkey`，在表格中分别填写相关信息，首先填写`sr25519`

![](/assets/2020-07-25/28528.png)

接下来用同样的方法填写`ed25519`

![](/assets/2020-07-25/28526.png)

填写完成后，在`Keystore`目录中可以看到上传的私钥信息

[TABLE]

### 方法二：CURL

通过`curl`方式提交私钥到`keystore`

[TABLE]

接下来通过同样的方式启动第二个节点：

[TABLE]

到这一步我们已经完成了自定义私有区块链网络。

相关文章推荐

- [什么是Substrate](/posts/e5605cc7.html)

- [在substrate上添加contract runtime](/posts/d126a292.html)
