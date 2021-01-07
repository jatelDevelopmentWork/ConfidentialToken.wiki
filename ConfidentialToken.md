# 隐私交易使用手册

## 目录

<!-- START doctoc generated TOC please keep comment here to allow auto update -->

<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [前言](#%E5%89%8D%E8%A8%80)
- [简介](#%E7%AE%80%E4%BB%8B)
- [合约架构](#%E5%90%88%E7%BA%A6%E6%9E%B6%E6%9E%84)
    - [架构图](#%E6%9E%B6%E6%9E%84%E5%9B%BE)
- [算法原理](#%E7%AE%97%E6%B3%95%E5%8E%9F%E7%90%86)
    - [算法概念和定义](#%E7%AE%97%E6%B3%95%E6%A6%82%E5%BF%B5%E5%92%8C%E5%AE%9A%E4%B9%89)
    - [方案介绍](#%E6%96%B9%E6%A1%88%E4%BB%8B%E7%BB%8D)
        - [密钥和票据](#%E5%AF%86%E9%92%A5%E5%92%8C%E7%A5%A8%E6%8D%AE)
        - [DKSAP 的具体协议流程](#dksap-%E7%9A%84%E5%85%B7%E4%BD%93%E5%8D%8F%E8%AE%AE%E6%B5%81%E7%A8%8B)
        - [Transfer 交易流程](#transfer-%E4%BA%A4%E6%98%93%E6%B5%81%E7%A8%8B)
- [模型定义](#%E6%A8%A1%E5%9E%8B%E5%AE%9A%E4%B9%89)
- [合约交易](#%E5%90%88%E7%BA%A6%E4%BA%A4%E6%98%93)
    - [交易结构](#%E4%BA%A4%E6%98%93%E7%BB%93%E6%9E%84)
    - [合约交易证明构造过程](#%E5%90%88%E7%BA%A6%E4%BA%A4%E6%98%93%E8%AF%81%E6%98%8E%E6%9E%84%E9%80%A0%E8%BF%87%E7%A8%8B)
    - [合约执行流程](#%E5%90%88%E7%BA%A6%E6%89%A7%E8%A1%8C%E6%B5%81%E7%A8%8B)
    - [合约事件](#%E5%90%88%E7%BA%A6%E4%BA%8B%E4%BB%B6)
        - [MintEvent](#mintevent)
        - [BurnEvent](#burnevent)
        - [CreateNoteDetailEvent](#createnotedetailevent)
        - [CreateNoteEvent](#createnoteevent)
        - [DestroyNoteEvent](#destroynoteevent)
        - [MetaDataEvent](#metadataevent)
- [部署升级](#%E9%83%A8%E7%BD%B2%E5%8D%87%E7%BA%A7)
    - [合约概念和定义](#%E5%90%88%E7%BA%A6%E6%A6%82%E5%BF%B5%E5%92%8C%E5%AE%9A%E4%B9%89)
    - [官方合约部署](#%E5%AE%98%E6%96%B9%E5%90%88%E7%BA%A6%E9%83%A8%E7%BD%B2)
    - [官方合约升级](#%E5%AE%98%E6%96%B9%E5%90%88%E7%BA%A6%E5%8D%87%E7%BA%A7)
        - [ACL 合约升级](#acl-%E5%90%88%E7%BA%A6%E5%8D%87%E7%BA%A7)
        - [Validator / Storage 合约升级](#validator-storage-%E5%90%88%E7%BA%A6%E5%8D%87%E7%BA%A7)
    - [隐私代币合约部署](#%E9%9A%90%E7%A7%81%E4%BB%A3%E5%B8%81%E5%90%88%E7%BA%A6%E9%83%A8%E7%BD%B2)
    - [隐私代币合约升级](#%E9%9A%90%E7%A7%81%E4%BB%A3%E5%B8%81%E5%90%88%E7%BA%A6%E5%8D%87%E7%BA%A7)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## 前言

目前的主流公链项目不管是基于账户模型还是 [UTXO](https://en.wikipedia.org/wiki/Unspent_transaction_output) 模型，交易转账地址与金额都是公开信息，易于追踪。[Zcash](https://en.wikipedia.org/wiki/Zcash), [Monero](https://en.wikipedia.org/wiki/Monero) 等实现了隐私代币，在主链实现隐私代币有几个痛点：

- **算法升级：** 密码学算法发展较为迅速，新的算法应用到主链并且与现有系统适配需要很漫长的过程

- **漏洞修复：** 主链的漏洞升级需要协调矿工或验证人来配合升级，影响范围较广，周期较长

基于智能合约的隐私代币则能做到灵活的算法方案，快速的漏洞修复，影响面较小，只影响到该隐私代币的用户，是实现隐私代币的良好的平台。

## 简介

隐私交易基于 Alaya 的 WASM 智能合约平台 PIP-13 提案构建的隐私代币项目。该项目意在解决日益剧增的交易匿名化需求。通过零知识证明算法达到隐匿身份，算法插件化来满足多种隐私的需求；支持隐私代币的独立发行以及 ARC20 资产的隐私化；利用插件机制，做到算法的在线升级，做到对用户的无感升级。

## 合约架构

合约架构的主要满足以下几个目标：

- **可扩展**，整个框架能够适配更多的算法，扩展隐私交易的生态。

- **可升级**，对于由合约漏洞，如算法漏洞等，能够进行快速升级，及时避免漏洞导致经济损失。

- **易于发行**，代币的发行方不需要具备对算法原理的了解，仅需要判断算法是否满足需求，就能发行隐私代币。

### 架构图

![framework.png](./images/framework.png)

上述架构图中由如下模块组成

- **ConfidentialToken** 隐私代币合约，由代币发行方进行部署。

- **Registry** 注册表合约，ACL 合约地址会注册在 Registry, ConfidentialToken 每次交易都是通过 Registry 获取 ACL 最新地址，这样 ACL 可以进行动态升级。

- **ACL** 访问控制合约，负责管理隐私代币的注册信息，验证算法合约与存储合约版本。

- **TokenManager** 代币管理合约，ACL 关于 ARC20 合约存取操作都是通过 TokenManager 与 ARC20 合约进行交互。

- **Validator** 验证合约，实现对各种算法的验证功能，每种验证合约可以根据算法自定义账户地址。

- **Storage** 存储合约负责存储每笔转账的必要信息，用于验证是否存在双花操作

- **ARC20** 标准代币合约

从可扩展角度，开发者可以实现多种验证算法，注册到 ACL 合约中，就能供隐私代币发行方使用。

从可升级的角度，ACL，Validator，Storage 都可以进行动态升级。满足了功能扩展，漏洞修复等不同升级的需求。

从易于发行角度，项目方仅需要部署 ConfidentialToken，即可实现隐私代币。

## 算法原理

### 算法概念和定义

1. 票据 **note**: 借鉴 Bitcoin 的 UTXO 模型，一个票据 **"note"** 即是一个 UTXO，其是对金额的加密后的表示，逻辑上包括金额 **"value"**、属主 **"owner"**。金额就是该票据的密文形式；属主信息是由该票据的 spending key 决定，在后续章节会进一步描述；

2. JoinSplit 交易（简称“交易”）：在本方案中，借鉴 Zcash，定义一个交易为多个票据和其他信息的集合。其他信息是指为验证交易逻辑包含的必要的数据，包括零知识证明等。

3. 付款人**payer**，收款人**payee**: 在一个交易里，指花费了票据的人，和拥有花费新创建的票据的权利的人。这里付款人，需要与发送者 **sender** 进行区分，后者是发送了交易给区块链网络的人；因此，sender 可以与 payer 是同一个实体，也可以是被实际 payee 授权的一个第三方。

### 方案介绍

#### 密钥和票据

借鉴 DKSAP（Dual-Key Stealth Address Protocol） 协议，用户的钱包需要包括两个密钥对，spending key-pair  和 viewing key-pair：

- a spending key-pair: ![s_{sk}](https://latex.codecogs.com/gif.latex?s_{sk}), ![s_{pk}](https://latex.codecogs.com/gif.latex?s_{pk}); 用于授权一个交易。用户公开 ![s_{pk}](https://latex.codecogs.com/gif.latex?s_{pk})。

- a viewing key-pair: ![v_{sk}](https://latex.codecogs.com/gif.latex?v_{sk}), ![v_{pk}](https://latex.codecogs.com/gif.latex?v_{pk}); 用于审计 / 查看一个或者多个票据。 用户公开 ![v_{pk}](https://latex.codecogs.com/gif.latex?v_{pk})。

当 payer 需要创建一个新的票据 (output note) 时，首先生成一个临时密钥 ephemeral key pair, ![(e_{sk},e_{pk})](https://latex.codecogs.com/gif.latex?(e_{sk},e_{pk}))，用 payee 的 public viewing key ![v_{pk}](https://latex.codecogs.com/gif.latex?v_{pk}) 一起生成一个 shared secret （采用 Diffie-Hellman key agreement 原理）。 随后，用 shared secret 和 payee 的 ![s_{pk}](https://latex.codecogs.com/gif.latex?s_{pk}) 一起生成一个该新票据的 spending key-pair， 记为 ![nk](https://latex.codecogs.com/gif.latex?nk) 。注：每个票据都有一个独立的 spending key-pair，该 spending key-pair 定义了该票据的 ownership, 谁知道该 spending key-pair 的私钥部分，谁就具有花费该票据的权利。

#### DKSAP 的具体协议流程

假设 Bob (payee) 的密钥为： spending key-pair: ![(s, S= g^s)](https://latex.codecogs.com/gif.latex?(s,&space;S=&space;g^s)), viewing key-pair: ![(v, V= g^v)](https://latex.codecogs.com/gif.latex?(v,&space;V=&space;g^v))； ![g](https://latex.codecogs.com/gif.latex?g)为椭圆曲线群的生成元。

Alice (payer) 先生成一个临时密钥对 ![(r, g^r)](https://latex.codecogs.com/gif.latex?(r,&space;g^r)),  然后将公钥 ![R=g^r](https://latex.codecogs.com/gif.latex?R=g^r) 部分与放入 Note 数据中进行公开。

Alice 计算一个 shared secret: ![c = H(V^r)](https://latex.codecogs.com/gif.latex?c&space;=&space;H(V^r)), ![H](https://latex.codecogs.com/gif.latex?H) 是一个满足密码安全的哈希函数。 这里由于采用了 ECDH 原理，另一方 Bob 也可以计算 ![c = H(R^v)](https://latex.codecogs.com/gif.latex?c&space;=&space;H(R^v))。 Alice 计算本次交易中 Bob 的交易地址为：![Q = S\cdot g^c](https://latex.codecogs.com/gif.latex?Q&space;=&space;S\cdot&space;g^c)。

Bob 动态地检查链上交易，试图找到发送给他的 Note。他可以根据每个 Note 中的 ![R](https://latex.codecogs.com/gif.latex?R)，计算出相应的 shared secret，然后计算对应的 Note 接收地址 ![Q'](https://latex.codecogs.com/gif.latex?Q')，与每个 Note 的接收地址 ![Q](https://latex.codecogs.com/gif.latex?Q)进行比对，如果比对成功，则用 ![Q](https://latex.codecogs.com/gif.latex?Q)背后的私钥部分![c+s](https://latex.codecogs.com/gif.latex?c&plus;s) 进行花费（签名），这里 ![g^{c+s} = S \cdot g^c](https://latex.codecogs.com/gif.latex?g^{c&plus;s}&space;=&space;S&space;\cdot&space;g^c)。

#### Transfer 交易流程

假设 Alice 需要转账给 Bob 7 XATP，且 Alice 总共拥有票据包括 ![N_1](https://latex.codecogs.com/gif.latex?N_1):5 XATP, ![N_2](https://latex.codecogs.com/gif.latex?N_2):3 XATP。在一个明文的 JoinSplit 交易里，![N_1](https://latex.codecogs.com/gif.latex?N_1),![N_2](https://latex.codecogs.com/gif.latex?N_2) 作为 input notes, Alice 会创建 ![N_3](https://latex.codecogs.com/gif.latex?N_3):7 XATP, ![N_4](https://latex.codecogs.com/gif.latex?N_4): 1 XATP, 且指定 ![N_3](https://latex.codecogs.com/gif.latex?N_3)、![N_4](https://latex.codecogs.com/gif.latex?N_4) 属主信息分别为 Bob 和 Alice。

**一：** payer Alice 创建一个交易临时密钥对，JoinSplit key-pair：{![j^A_{sk}](https://latex.codecogs.com/gif.latex?j^A_{sk}), ![j^A_{pk}](https://latex.codecogs.com/gif.latex?j^A_{pk})}。

**二：** Alice 计算 input note commitments 如下：

- ![cm_1 = Commitment (value_{N_1}, nk^{N1}_{pk})](https://latex.codecogs.com/gif.latex?cm_1&space;=&space;Commitment&space;(value_{N_1},&space;nk^{N1}_{pk})),  ![cm_2= Commitment (value_{N_2}, nk^{N2}_{pk})](https://latex.codecogs.com/gif.latex?cm_2=&space;Commitment&space;(value_{N_2},&space;nk^{N2}_{pk})), 其中 ![nk^{N1}_{pk}](https://latex.codecogs.com/gif.latex?nk^{N1}_{pk}) 是指票据 ![N_1](https://latex.codecogs.com/gif.latex?N_1) 的 note spending key 的公钥部分。

- Alice 计算每个 input note 的签名，以表示确实有权利花费。![OwnerSig_1 = Sign_{sk^{N1}_{pk}}(cm1,j^A_{pk})](https://latex.codecogs.com/gif.latex?OwnerSig_1&space;=&space;Sign_{sk^{N1}_{pk}}(cm1,j^A_{pk})), ![OwnerSig_2 = Sign_{sk^{N2}_{pk}}(cm2,j^A_{pk})](https://latex.codecogs.com/gif.latex?OwnerSig_2&space;=&space;Sign_{sk^{N2}_{pk}}(cm2,j^A_{pk}))。 其中 ![sk^{N1}_{pk}](https://latex.codecogs.com/gif.latex?sk^{N1}_{pk}) 是票据 ![N_1](https://latex.codecogs.com/gif.latex?N_1) 的 note spending key 的私钥部分。 // 这里把 ![j^A_{pk}](https://latex.codecogs.com/gif.latex?j^A_{pk}) 也扔到单个票据的签名里，表示每个票据的属主都认可当前的 JoinSplit key-pair 的拥有者。这样，不会造成攻击者伪造一个新的 JoinSplit key-pair， 在不改变交易数据的情况下，重新签名交易进行重放攻击。

**三：** Alice 计算 output note commitments 如下：

- ![cm_3 = Commitment (value_{N_3}, nk^{N3}_{pk})](https://latex.codecogs.com/gif.latex?cm_3&space;=&space;Commitment&space;(value_{N_3},&space;nk^{N3}_{pk}))， ![cm_4 = Commitment (value_{N_4}, nk^{N4}_{pk})](https://latex.codecogs.com/gif.latex?cm_4&space;=&space;Commitment&space;(value_{N_4},&space;nk^{N4}_{pk}))，其中 ![nk^{N3}_{pk}](https://latex.codecogs.com/gif.latex?nk^{N3}_{pk}) 和 ![nk^{N4}_{pk}](https://latex.codecogs.com/gif.latex?nk^{N4}_{pk}) 是 Alice 通过 DKSAP 协议以及 Bob 的公钥生成的 note spending key 的公钥部分。

- Alice 会将 ![N_3](https://latex.codecogs.com/gif.latex?N_3) 和 ![N_4](https://latex.codecogs.com/gif.latex?N_4) 的临时密钥的公钥部分也公开，方便 payee 从链上找到属于自己的票据。即公开 ![e^{N_3}_{pk}](https://latex.codecogs.com/gif.latex?e^{N_3}_{pk}), ![e^{N_4}_{pk}](https://latex.codecogs.com/gif.latex?e^{N_4}_{pk}).

**四：** Alice 计算 public value ![publicValue](https://latex.codecogs.com/gif.latex?publicValue)。该变量是一个公开的数值，表示与外部账户系统 (ARC20 资产）的转入转出关系，即该值为正数时，表示有 ![publicValue](https://latex.codecogs.com/gif.latex?publicValue) 数量的代币转出到外部账户 (sender's address)，如果该值为负数时，表示有 ![publicValue](https://latex.codecogs.com/gif.latex?publicValue) 数量的代币从外部账户 (sender's address) 转入到隐私代币系统。例如一个典型的充值交易中的金额配平关系可能是形如：inputNotes = [], outputNotes = [1 XATP,2 XATP], publicValue = -3 ATP ，表示 sender 的 ATP 账户中会冻结 3 个代币，同时会创建 2 个 output Notes，其金额总和为 3 （假设 ATP : XATP = 1: 1)。

**五：** Alice 对上述数据进行签名，计算 ![TXSig = Sign_{j^A_{sk}}(Hash(m))](https://latex.codecogs.com/gif.latex?TXSig&space;=&space;Sign_{j^A_{sk}}(Hash(m))). 其中 ![m](https://latex.codecogs.com/gif.latex?m) 为交易的完整数据，即 ![m=(cm_1, cm_2, OwnerSig_1, OwnerSig_2,cm_3, cm_4, e^{N_3}_{pk}, e^{N_4}_{pk}, nk^{N1}_{pk}, nk^{N2}_{pk}, nk^{N3}_{pk}, nk^{N4}_{pk}, publicValue)](https://latex.codecogs.com/gif.latex?m=(cm_1,&space;cm_2,&space;OwnerSig_1,&space;OwnerSig_2,cm_3,&space;cm_4,&space;e^{N_3}_{pk},&space;e^{N_4}_{pk},&space;nk^{N1}_{pk},&space;nk^{N2}_{pk},&space;nk^{N3}_{pk},&space;nk^{N4}_{pk},&space;publicValue))。 // 注意，本例中的 ![publicValue = 0](https://latex.codecogs.com/gif.latex?publicValue&space;=&space;0)，表示是一个隐私代币系统内部的纯粹转账。

**六：** Alice 创建一个零知识证明 ![proof](https://latex.codecogs.com/gif.latex?proof)， 需要证明以下逻辑：

- ![cm_1](https://latex.codecogs.com/gif.latex?cm_1) 和 ![cm_2](https://latex.codecogs.com/gif.latex?cm_2) 里隐藏的金额 之和 =  ![cm_3](https://latex.codecogs.com/gif.latex?cm_3)和 ![cm_4](https://latex.codecogs.com/gif.latex?cm_4) 里隐藏的金额 之和 + ![publicValue](https://latex.codecogs.com/gif.latex?publicValue);

- 所有票据承诺的隐藏金额都是在一个合理的正数区间内； // 防止越界攻击

- ![cm_3](https://latex.codecogs.com/gif.latex?cm_3)和 ![cm_4](https://latex.codecogs.com/gif.latex?cm_4) 是正确的承诺代数结构。// 证明逻辑取决于具体的承诺方案。 这里不用检查 ![cm_1](https://latex.codecogs.com/gif.latex?cm_1) 和 ![cm_2](https://latex.codecogs.com/gif.latex?cm_2)，是因为一定会有一笔前续的交易会检查，否则 ![N_1](https://latex.codecogs.com/gif.latex?N_1),![N_2](https://latex.codecogs.com/gif.latex?N_2) 不会被写入 Note registry。

**七：** Alice 将 (![m, TXSig, j^A_{pk}](https://latex.codecogs.com/gif.latex?m,&space;TXSig,&space;j^A_{pk}) ,![proof](https://latex.codecogs.com/gif.latex?proof) ) 一起发送给合约。

**八：** 合约开始验证交易，逻辑如下（可根据实际需要调整验证顺序），如果有任一项校验失败，则拒绝执行交易：

- 验签 ![TXSig](https://latex.codecogs.com/gif.latex?TXSig)；

- 验签 ![OwnerSig_1](https://latex.codecogs.com/gif.latex?OwnerSig_1), ![OwnerSig_2](https://latex.codecogs.com/gif.latex?OwnerSig_2)；

- 检查 ![cm_1](https://latex.codecogs.com/gif.latex?cm_1), ![cm_2](https://latex.codecogs.com/gif.latex?cm_2) 是否存在 Note registry 上；

- 检查 ![cm_3](https://latex.codecogs.com/gif.latex?cm_3),![cm_4](https://latex.codecogs.com/gif.latex?cm_4) 是否不存在 Note registry 上；

- 验证 ![proof](https://latex.codecogs.com/gif.latex?proof)，如果验证失败，则拒绝执行交易；// 这里我们省略了 ZK proof 相关的 public inputs， 取决于具体的算法细节；

**九：** 如果上述验证均通过，则合约更新 Note registry 状态，即将 ![N_1, N_2](https://latex.codecogs.com/gif.latex?N_1,&space;N_2) 销毁，并创建 ![N_3, N_4](https://latex.codecogs.com/gif.latex?N_3,&space;N_4)。每个票据要包括：票据承诺 ![cm](https://latex.codecogs.com/gif.latex?cm)，该票据的 note spending key 的公钥部分 ![nk_{pk}](https://latex.codecogs.com/gif.latex?nk_{pk}), 以及该票据的临时密钥的公钥部分 ![e_{pk}](https://latex.codecogs.com/gif.latex?e_{pk})。

**十：**  如果上述验证均通过，还需要处理 ![publicValue](https://latex.codecogs.com/gif.latex?publicValue) 对应数量的代币情况。如果 ![publicValue](https://latex.codecogs.com/gif.latex?publicValue) 为正数，则合约将向 sender 的外部地址中解冻 ![publicValue](https://latex.codecogs.com/gif.latex?publicValue) 数量的 ATP 代币；否则合约将从 sender 的外部地址冻结 ![publicValue](https://latex.codecogs.com/gif.latex?publicValue) 数量的 ATP 代币。

## 模型定义

在 utxo 模型的基础上， 隐私代币支持 5 种主要的操作，铸币，销毁， 转账，充值，提币。

**铸币：** 由代币的发行方发起的增发交易（一种没有 input 的特殊转账交易）。

![mint.png](./images/mint.png)

**销毁：** 由代币发行方发起的销毁一定数量的代币的交易（一种没有 output 的特殊转账交易）。

![burn.png](./images/burn.png)

**转账：** 由普通用户发起的 input 总和 output 总和相等的交易。

![transfer.png](./images/transfer.png)

**充值：** 充值，由普通用户发起的 input 总和小于 output 总和的特殊转账交易。差值经代币缩放因子处理后为实际从 ARC20 转入到隐私账户的代币数量，充值交易内部会从交易指定公开账户转账 ARC20 token 到 TokenManager 合约账户。

![deposit.png](./images/deposit.png)

**提款：** 由普通用户发起的 input 总和大于 output 总和的特殊转账交易。差值经代币缩放因子处理后为实际从隐私账户 转出到 ARC20 代币数量，提款交易内部会从 TokenManager 合约账户转账 ARC20 token 到交易指定的公开账户。

![withdraw.png](./images/withdraw.png)

## 合约交易

### 交易结构

交易分为 Proof, ExtraData, Signature 三部分，Proof 中保护有对 UTXO 证明与本次授权交易地址，ExtraData 为明文数据，Signature 为授权地址私钥进行签名，保证交易信息的完整性。

![transaction_struct.png](./images/transaction_struct.png)

### 合约交易证明构造过程

**一：** 构造证明数据，证明数据交给零知识证明处理。数据结构如下：

![raw_transaction.png](./images/raw_transaction.png)

根据证明入参，生成如下证明结果作为交易证明入参：

![transaction_proof_output.png](./images/transaction_proof_output.png)

**二：** 不同类型的交易对应不同的附加数据，增加相应的附加数据，附加数据经过 RLP 编码后得到附加数据字节流。

**TransferExtra** 对应转账、充值、提款三种类型交易。着重说下 depositSignature ，其是防止交易发送者不拥有 publicOwner 私钥，就将其 ARC20 代币转走。

![extra_transaction.png](./images/extra_transaction.png)

**三：** 构造完整的机密交易信息，RLP 编码，授权地址对 RLP 编码后数据签名，进而得到完整的证明。

![confidential_data.png](./images/confidential_data.png)

### 合约执行流程

![tx_sequence.png](./images/tx_sequence.png)

用户发送上述几种类型交易

1. ConfidentialToken 合约从注册表中找到 ACL 的地址

2. ConfidentialToken 向 ACL 发送交易信息

3. ACL 根据 ConfidentialToken 注册的信息找到验证合约进行证明验证

4. Validator 进行 ZK 验证

5. Validator 校验授权签名

6. 如果是 Deposit 交易，Validator 检查 deposit signature

7. Validator 根据具体的算法产生 CreateNoteDetailEvent 事件

8. ACL 根据注册的存储合约进行更新数据

9. Storage 更新 input, 将 input note 进行删除

10. Storage 更新 output, 创建 output note

11. 如果是 Deposit/Withdraw 交易，调用 TokenManager 进行存取操作

12. TokenManager 调用 ARC20 进行转账操作

13. ConfidentialToken 对 output note 创建 CreateNoteEvent 事件

14. ConfidentialToken 对 input note 创建 DestroyNoteEvent 事件

15. 如果是 Mint 交易，创建 MintEvent 事件

16. 如果是 Burn 交易，创建 BurnEvent 事件

### 合约事件

 上一次 mint 数据的 hash； 上一次 burn 数据的 hash； 完整的 note 信息； note 的产生； note 的销毁； 更改 note 备注；这些信息都需要通过事件获取。

#### MintEvent

| 属性 | 类型 | 索引 | 描述 |
|:---|:---|:---|:---|
| mintHash | h256 | 否 |铸币交易的 hash |
| value | u128 | 否 | 铸币金额 |

描述： 发行方需要记录每次铸币的 hash，下一次发行方铸币时需要前一次铸币的 hash。 第一次铸币时上一次铸币的 hash 为空。

#### BurnEvent

| 属性 | 类型 | 索引 | 描述 |
|:---|:---|:---|:---|
| burnHash | h256 | 否 | 销毁交易的 hash |
| value | u128 | 否 | 铸币金额 |

描述：发行方需要记录每次销毁的 hash，下一次发行方销毁时需要前一次销毁的 hash。 第一次销毁时上一次销毁的 hash 为空。

#### CreateNoteDetailEvent

| 属性 | 类型 | 索引 | 描述 |
|:---|:---|:---| :---|
| noteHash | h256 | 是 | note hash 值 |
| noteOwner | bytes | 否 | note 属主  |
| noteCipher | bytes | 否 | note 的金额和绑定数据用 viewing pk 加密之后的数据 |
| noteMeta| bytes | 否 | note 的备注信息 |

描述： 属主信息是 ephemeralPk 和 signPk 组成结构体的 RLP 值，用户用私有的 viewingSk 和 spendingSk 判断自己是否为属主。 判断成功之后，用私有的 viewingSk 从 noteCipher 中解密出 note 的 blinding 和 quantity。

#### CreateNoteEvent

| 属性 | 类型 | 索引 | 描述 |
|:---|:---|:---|:---|
| noteOwner | bytes | 是 | note 属主的 hash |
| noteHash | h256 | 是 |  note 的 hash 值 |
| owner | bytes | 否 | note 属主 |

描述： 和 CreateNoteDetailEvent 是一一对应产生的。

#### DestroyNoteEvent

| 属性 | 类型 | 索引 | 描述 |
|:---|:---|:---|:---|
| noteOwner | bytes | 是 | note 属主的 hash |
| noteHash | h256 | 是 |  note 的 hash 值 |
| owner | bytes | 否 | note 属主 |

描述： 每花费一个 note 就会触发一个 DestroyNoteEvent，用户需要监听此事件删除已经花费的 note。

#### MetaDataEvent

| 属性 | 类型 | 索引 | 描述 |
|:---|:---|:---|:---|
| noteHash | h256 | 是 | note 的 hash 值|
| noteMeta| bytes | 否 | note 的备注信息 |

描述： 产生新的 note 备注和 更改 note 备注时会触发此事件。

## 部署升级

### 合约概念和定义

**委员会：** 有权批准多签交易的地址，在多签交易规定的时间内，只有收集到不少于阈值的委员会签名，多签交易才算被批准，才能被发送到区块链网络。

**提案交易：** 需要委员会批准的多签交易，规定时间内，委员会批准通过，发送到区块链网络执行交易，未批准通过，交易超时被删除。

**模板合约：** 由于部署交易内容包括合约代码，代码量较大造成交易过大，所以采用模板合约，区块链底层直接复制模板合约代码。

**Clone 创建合约：** clone 创建时复制模板合约代码，用新的初始化参数初始化合约，创建成功之后获取新创建的合约的地址。

**合约升级：** 复制模板合约代码，产生新的合约地址，旧合约的数据迁到新合约地址，旧合约销毁。

### 官方合约部署

**一：** 部署 Registry 注册表合约，用来管理 ACL 地址，每次 ACL 升级的同时向 Registry 注册新地址。

注册表合约采用无私钥地址部署，保证后续没有人可以更改此合约。 注册表合约不支持合约升级。

![register_deploy.png](./images/register_deploy.png)

**二：** 部署 MultiSign 多签合约，此合约用来管理 ACL 合约，后续升级都将通过多签合约进行。

   确认多签委员会名单和提案生效人数阈值，部署合约初始化时传入确定好的值。

**三：** 部署 ACL 控制管理合约，部署过程中会 clone 出 TokenManager 合约。TokenManager 合约和 ARC20 合约交互，转入转出 token 到 TokenManager 合约

![acl_deploy.png](./images/acl_deploy.png)

**四：** 部署 Validator 验证合约或者 Storage 存储合约，这两个合约的部署流程是一样的，部署后都需要在 ACL 进行版本注册。

![validator_storage_deploy.png](./images/validator_storage_deploy.png)

### 官方合约升级

#### ACL 合约升级

![acl_update_struct.png](./images/acl_update_struct.png)

委员会通过 MultiSign 合约进行升级的部署，部署通过先部署模板合约以 clone 方式进行合约的升级，升级的 ACL 合约数据也一并迁移过去。升级后 ACL 会更新在 Registry 的注册信息，升级的过程是一笔交易，所以升级过程不会影响交易到调用方的使用。

![acl_update.png](./images/acl_update.png)

#### Validator / Storage 合约升级

ACL 合约对 Validator 和 Storage 合约进行版本控制，针对新特性、漏洞升级都会向 ACL 注册新版本，使用方可以根据自行需要，进行升级。一个新版本注册过程如图：

![acl_validator_storage_update_struct.png](./images/acl_validator_storage_update_struct.png)

委员会确定新版本，通过 MultiSign 对 Validator/Storage 合约进行注册，注册信息存储 ACL，供使用方查找。后面章节会讲用户如何升级。

**注册版本信息**

注册信息包括 Verion, Address, Description 三部分

* Verion 由 3 个字段表示 类型 + 主版本 + 子版本组成

* Address 模板合约地址

* Description 版本信息描述

### 隐私代币合约部署

隐私代币合约不属于在合约初期由官方进行部署的，这是由用户或项目发行方来发起部署的。

![token_deploy.png](./images/token_deploy.png)

1. 发布者向注册合约请求获取 ACL 最新地址

2. 发布者从 ACL 获取验证合约与存储合约版本，选择相应版本

3. 发布者将验证合约与存储合约版本及其它信息作为初始化信息部署隐私代币合约

4. 隐私代币合约向 ACL 合约进行注册

5. ACL 根据隐私代币合约指定的版本号进行验证合约部署

6. ACL 根据隐私代币合约指定的版本号进行存储合约部署

### 隐私代币合约升级

![token_upgrade.png](./images/token_upgrade.png)

1. 升级方向注册合约请求获取 ACL 最新地址

2. 升级方向 ACL 获取升级合约版本

3. 升级方调用隐私代币合约的升级接口

4. 隐私代币合约会调用 ACL 的升级接口

5. ACL 找到隐私代币合约对应的验证合约，调用验证合约的迁移接口

6. 验证合约根据升级模板合约进行合约升级

7. ACL 将升级后的验证合约地址更新注册信息
