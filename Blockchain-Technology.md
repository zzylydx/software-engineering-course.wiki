## 摘要

## Abstract

## 区块链的发展历史

### 比特币

### 诞生
2008 年 11 月 1 日，中本聪发表论文《比特币：一种点对点的电子现金系统》 <sup>[4]</sup>,标志着世界上第一个点对点加密货币——比特币的诞生。比特币是第一个也是至今最为流行的加密货币。相对于其他货币，它最大的优势在于能够在没有中央管理机制并且参与者不可信的环
境下进行可信交易<sup>[5]</sup>。中本聪提出了一种完全通过点对点技术实现的电子现金系统，它使得在线支付能够直接由一方发起并支付给另外一方，中间不需要通过任何的金融机构。

### 交易
在比特币网络中，货币就是一串数字签名。它的基本交易方式分为交易输入和交易输出。交易输出是比特币不可分割的基本组合，记录在区块链上，并被整个网络认可有效。 比特币全节点跟踪所有可找到的和可使用的输出，称为 “未花费的交易输出”（unspent transaction outputs），即UTXO<sup>[6]</sup>。
![transaction](https://github.com/zzylydx/software-engineering-course/blob/master/%E5%8C%BA%E5%9D%97%E9%93%BE%E6%8A%80%E6%9C%AF/transaction.png)
也就是说用户不会收到具体的交易金额存储到自己的账户中，而是会以UTXO的形式散列在比特币网络中，这些UTXO可以用钱包所控制的其中一个密钥消费，从而产生交易输出。而UTXO的拥有者需要对这个交易输出进行签名，并且需要将之前的一个完整交易哈希，得到其哈希值用于计算签名。这样的话整个交易串就连接了起来，如果之前的交易有被篡改，那么之后的计算将不被满足。
![transaction](https://github.com/zzylydx/software-engineering-course/blob/master/%E5%8C%BA%E5%9D%97%E9%93%BE%E6%8A%80%E6%9C%AF/transaction2.png)


### 工作量证明


## 参考文献
[1]程书芝, 师文轩, & 刘俪婷. (2016). 区块链技术综述.  
[2]何蒲,于戈,张岩峰,鲍玉斌.区块链技术与应用前瞻综述[J].计算机科学,2017,44(04):1-7+15.    
[3]王硕.区块链技术在金融领域的研究现状及创新趋势分析[J].上海金融,2016(02):26-29.  
[4]Nakamoto, S., & Bitcoin, A. (2008). A peer-to-peer electronic cash system. Bitcoin.–URL: https://bitcoin. org/bitcoin. pdf.    
[5]Fujimura S, Watanabe H, Nakadaira A, et al. BRIGHT: A concept for a decentralized rights management
system based on blockchain[C]// IEEE, International Conference on Consumer Electronics - Berlin. 2015.  
[6]https://github.com/bitcoinbook/bitcoinbook/blob/develop/book.asciidoc
