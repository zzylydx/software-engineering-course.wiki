## 摘要

## Abstract

## 区块链技术概述

### 区块链1.0---比特币
比特币一是构成数字货币生态系统基础的概念和技术的总称，二是货币单位，用于在比特币网络中的参与者之间存储和传递价值。比特币用户主要通过在互联网上使用比特币协议进行通信，也可以使用其他传输网络。比特币协议栈是开源软件，可以在各种计算设备（包括笔记本电脑和智能手机）上运行，易于被人接受。
### 诞生
2008 年 11 月 1 日，中本聪发表论文《比特币：一种点对点的电子现金系统》 <sup>[4]</sup>,标志着世界上第一个点对点加密货币——比特币的诞生。比特币是第一个也是至今最为流行的加密货币。相对于其他货币，它最大的优势在于能够在没有中央管理机制并且参与者不可信的环
境下进行可信交易<sup>[5]</sup>。中本聪提出了一种完全通过点对点技术实现的电子现金系统，它使得在线支付能够直接由一方发起并支付给另外一方，中间不需要通过任何的金融机构。

### 交易
在比特币网络中，货币就是一串数字签名。它的基本交易方式分为交易输入和交易输出。交易输出是比特币不可分割的基本组合，记录在区块链上，并被整个网络认可有效。 比特币全节点跟踪所有可找到的和可使用的输出，称为 “未花费的交易输出”（unspent transaction outputs），即UTXO<sup>[6]</sup>。
![transaction](https://github.com/zzylydx/software-engineering-course/blob/master/%E5%8C%BA%E5%9D%97%E9%93%BE%E6%8A%80%E6%9C%AF/transaction.png)
也就是说用户不会收到具体的交易金额存储到自己的账户中，而是会以UTXO的形式散列在比特币网络中，这些UTXO可以用钱包所控制的其中一个密钥消费，从而产生交易输出。而UTXO的拥有者需要对这个交易输出进行签名，并且需要将之前的一个完整交易哈希，得到其哈希值用于计算签名。这样的话整个交易串就连接了起来，如果之前的交易有被篡改，那么之后的计算将不被满足。
![transaction](https://github.com/zzylydx/software-engineering-course/blob/master/%E5%8C%BA%E5%9D%97%E9%93%BE%E6%8A%80%E6%9C%AF/transaction2.png)

### 区块链2.0---以太坊
  
以太坊的概念首次在2013至2014年间由程序员维塔利克·布特林受比特币启发后提出，大意为“下一代加密货币与去中心化应用平台”，在2014年透过ICO众筹得以开始发展。以太坊是一个可编程的区块链，内置了一个完全成熟的图灵完备的程序语言，可以用这个语言来创建“合约”，使得用户可以创建属于他们自己的任意复杂的操作（比特币只能交易），以太坊作为一个平台为不同的区块链应用提供服务。    

以太坊的目的是基于脚本、竞争币和链上元协议（on-chain meta-protocol）概念进行整合和提高，使得开发者能够创建任意的基于共识的、可扩展的、标准化的、特性完备的、易于开发的和协同的应用。以太坊通过建立终极的抽象的基础层-内置有图灵完备编程语言的区块链-使得任何人都能够创建合约和去中心化应用并在其中设立他们自由定义的所有权规则、交易方式和状态转换函数。域名币的主体框架只需要两行代码就可以实现，诸如货币和信誉系统等其它协议只需要不到二十行代码就可以实现。智能合约-包含价值而且只有满足某些条件才能打开的加密箱子-也能在我们的平台上创建，并且因为图灵完备性、价值知晓（value-awareness）、区块链知晓（blockchain-awareness）和多状态所增加的力量而比比特币脚本所能提供的智能合约强大得多<sup>[7]</sup>。     

![ethereum](https://github.com/zzylydx/software-engineering-course/blob/master/%E5%8C%BA%E5%9D%97%E9%93%BE%E6%8A%80%E6%9C%AF/ethereum.jpg)

以太坊的目的是创建一种去中心化应用的协议，提供一套对大量的去中心化应用程序非常有用的新方案，特别强调快速开发，对小的和少数人使用的应用也非常安全（小而使用人少的应用容易被51%攻破），以及不同的应用程序之间能够有效的互动。以太坊可以说是区块链技术的进一步发展。

### 区块链3.0---EOS.IO

EOS.IO软件引入了一种新的区块链架构，旨在实现分散式应用程序的垂直和水平扩展。这是通过创建可在其上构建应用程序的类似于操作系统的构造来实现的。该软件在数百个CPU内核或群集中提供帐户，身份验证，数据库，异步通信和应用程序调度。由此产生的技术是一种区块链架构，每秒可扩展至数百万笔交易，消除了用户费用，并允许快速，轻松地部署去中心化应用程序<sup>[8]</sup>。

![EOS.IO](https://github.com/zzylydx/software-engineering-course/blob/master/%E5%8C%BA%E5%9D%97%E9%93%BE%E6%8A%80%E6%9C%AF/EOS.IO.jpg)

### 现状
从技术层面，区块链的数据可追踪性、数据不可篡改性这两个技术特点的应用最为普遍；行业中以私有链和联盟链的率先应用为主。硅谷洞察研究院发现，金融领域中，区块链技术已经应用于交易与支付、供应链金融、保险、贸易金融、投融资等分支领域。金融领域之外，区块链技术也已开始与制造、医疗、财会、政府服务等领域结合并落地<sup>[10]</sup>。   

但是，区块链技术与行业的结合，也面临种种挑战。例如，技术层面，区块链技术面临如何实现扩展性、保证安全性等挑战。扩展性方面的挑战主要在于如何提高基于区块链的交易的吞吐量，同时降低交易的确认延迟。无论是金融领域的高频支付，还是处理医疗行业的海量数据，都需要保证教育的吞吐量与效率，因此大规模的行业落地仍需要区块链技术在可扩展性方面的进一步成熟。

## 参考文献
[1]程书芝, 师文轩, & 刘俪婷. (2016). 区块链技术综述.  
[2]何蒲,于戈,张岩峰,鲍玉斌.区块链技术与应用前瞻综述[J].计算机科学,2017,44(04):1-7+15.    
[3]王硕.区块链技术在金融领域的研究现状及创新趋势分析[J].上海金融,2016(02):26-29.  
[4]Nakamoto, S., & Bitcoin, A. (2008). A peer-to-peer electronic cash system. Bitcoin.–URL: https://bitcoin.org/bitcoin.pdf.    
[5]Fujimura S, Watanabe H, Nakadaira A, et al. BRIGHT: A concept for a decentralized rights management
system based on blockchain[C]// IEEE, International Conference on Consumer Electronics - Berlin. 2015.  
[6]https://github.com/bitcoinbook/bitcoinbook/blob/develop/book.asciidoc
[7]https://blockchainlab.com/pdf/Ethereum_white_paper-a_next_generation_smart_contract_and_decentralized_application_platform-vitalik-buterin.pdf     
[8]EOS.IO Technical White Paper v2 https://github.com/EOSIO/Documentation/blob/master/TechnicalWhitePaper.md   
[9]侯周国,梁欢.区块链技术发展现状及特色应用研究[J].科技创新与应用,2019(30):18-20+23.   
[10]深度解读 2019 全球区块链产业现状，寻找 2020 年行业机会 https://www.chainnews.com/articles/371182454495.htm
