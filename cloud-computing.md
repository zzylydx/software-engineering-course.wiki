# 云计算前沿报告
## 摘要：
   云计算是一种按使用量来付费的模式，这种模式提供可用的、便捷的、按需的网络访问， 进入可配置的计算资源共享池（资源包括网络，服务器，存储，应用软件，服务），这些资源能够被快速提供，只需投入很少的管理工作，或与服务供应商进行很少的交互。云计算它消除了维护昂贵的计算硬件、专用空间和软件的需要，是一种执行大规模和复杂计算的强大技术。本文回顾了云计算中大数据的兴起现如今，云计算已经渗透到我们生活的方方面面了。本次报告将聚焦于云计算与软件的交互融合，旨在了解云计算时代软件的发展，以及与云计算技术结合的软件将会为国家，企业，用户带来什么。需要大型计算基础设施来确保成功的数据处理和分析。
## Abstract:
  Cloud computing is a pay as you use model, which provides available, convenient, and on-demand network access and access to configurable computing resource sharing pool (resources include network, server, storage, application software, and services). These resources can be provided quickly, with little management work or interaction with service providers. Cloud computing, which eliminates the need to maintain expensive computing hardware, dedicated space and software, is a powerful technology to perform large-scale and complex computing. This paper reviews the rise of big data in cloud computing. Now, cloud computing has penetrated into all aspects of our lives. This report will focus on the interaction and integration of cloud computing and software, aiming to understand the development of software in the cloud computing era, and what software combined with cloud computing technology will bring to the country, enterprises and users. A large computing infrastructure is needed to ensure successful data processing and analysis
## 简介
   云计算和我们的关系非常的密切，在我们日常生活中都会运用到云计算，并且云计算已经丰富了我们的日常生活。在我们工作中，数据的统计，销售的分析，都逐步使用云计算方式进行，我们时常会听到使用的云盘，或者是我们手机上使用的云存储设备，都是通过云计算技术而来。云计算为我们的生活带来了很多方便，它既可以帮助我们存储工具，同时还能够帮我们了解更多的内容甚至可以帮助我们进行备份，这些都是云计算的功劳。本次报告将聚焦于云计算技术与软件的交互融合，报告简要的讲述了云计算技术的起源、发展、现状等基本情况，云计算的主要发展方向，大数据背景下软件技术在社会中的具体应用研究。此外我们还概述了云计算技术在中国的发展，以及具体举例了云计算技术在中的应用，最后我们概述了云计算技术的应用开发框架。

## 云计算概述
### 起源
   云计算的历史，可以追溯到1956年，ChristopherStrachey发表了一篇有关于虚拟化的论文，因为正式提出虚拟化。虚拟化则是今天云计算基础架构的核心，是云计算发展的基础。而后随着网络技术的发展，逐渐孕育了云计算的萌芽。
### 发展
  在2004年，Web2.0会议举行，Web2.0成为当时的热点，这也标志着互联网泡沫破灭，计算机网络发展进入了一个新的阶段。在这一阶段，让更多的用户方便快捷地使用网络服务成为会联网发展亟待解决的问题，与此同时，一些大型公司也开始致力于开发大型计算能力的技术，为用户提供了更加强大的计算处理服务。  
  在2006年8月9日，Google首席执行官埃里克·施密特（Eric Schmidt）在搜索引擎大会（SESSanJose2006）首次提出“云计算”（Cloud Computing）的概念。这是云计算发展史上第一次正式地提出这一概念，有着巨大的历史意义。 
2007年以来，“云计算”成为了计算机领域最令人关注的话题之一，同样也是大型企业、互联网建设着力研究的重要方向。因为云计算的提出，互联网技术和IT服务出现了新的模式，引发了一场变革。 
   在2008年，微软发布其公共云计算平台（Windows Azure Platform），由此拉开了微软的云计算大幕。同样，云计算在国内也掀起一场风波，许多大型网络公司纷纷加入云计算的阵列。 
### 成熟
   2009年1月，阿里软件在江苏南京建立首个“电子商务云计算中心”。同年11月，中国移动云计算平台“大云”计划启动。到现阶段，云计算已经发展到较为成熟的阶段。
   2010年7月，美国国家航空航天局和包括Rackspace、AMD、Intel、戴尔等支持厂商共同宣布“OpenStack”开放源码项目。 微软在2010年10月表示支持OpenStack与Windows Server 2008 R2的集成；而Ubuntu已把OpenStack加至11.04版本中。 2011年2月，思科系统正式加入OpenStack，重点研制OpenStack的网络服务。
### 现状
  较为简单的云计算技术已经普遍服务于现如今的互联网服务中，最为常见的就是网络搜索引擎和网络邮箱。 
![](https://github.com/zzylydx/software-engineering-course/blob/master/%E4%BA%91%E8%AE%A1%E7%AE%97/%E4%BA%91%E8%AE%A1%E7%AE%97.png)
  

  搜索引擎大家最为熟悉的莫过于谷歌和百度了，在任何时刻，只要用过移动终端就可以在搜索引擎上搜索任何自己想要的资源，通过云端共享了数据资源。而网络邮箱也是如此，在过去，寄写一封邮件是一件比较麻烦的事情，同时也是很慢的过程，而在云计算技术和网络技术的推动下，电子邮箱成为了社会生活中的一部分，只要在网络环境下，就可以实现实时的邮件的寄发。其实，云计算技术已经融入现今的社会生活。
## 云计算在工业界和学术界的先进代表
   2004年，Doug Cutting 和 RD Mike Cafarella, 在后来写了一个叫Nutch搜索项目。此时 Google公布了GFS和MapReduce两篇Paper。这两人一看，功夫都白费,于是就开始抄GFS和MapReduce, Google用的C++做, 他们用的Java做。到2004年的时候, 已经差不多能在40台左右的机器上运行了。  
   在2006年的时候，系统进入yahoo, 项目逐渐发展并成熟了起来。必须要称道的一点是, 在成熟化整个系统的过程当中, yahoo一直都将hadoop做成一个开源软件, 而不是自己的私有软件。
   在2008年的时候, 一位Google的工程师Christophe Bisciglia负责了Google跟IBM合作的一个自然科学项目, 想利用，但是发现是一件很困难的事情, 于是这哥们就拉了几个好基友, 一块成立了一个专门商业化hadoop的公司: Cloudera。于是hadoop就这样发展起来了。  
  而工业界主要代表目前以亚马逊AWS，微软Azure，谷歌云，阿里云为首，领跑全球云计算。
## 云计算推动软件工程
  云计算从各个方面推动软件工程的发展如：
   1 存储云，大家所熟知的谷歌、微软等大型网络公司均有云存储的服务，在国内，百度云和微云则是市场占有量最大的存储云。存储云向用户提供了存储容器服务、备份服务、归档服务和记录管理服务等等，大大方便了使用者对资源的管理。
   2医疗云，是指在云计算、移动技术、多媒体、4G通信、大数据、以及物联网等新技术基础上，结合医疗技术，使用“云计算”来创建医疗健康服务云平台，实现了医疗资源的共享和医疗范围的扩大。因为云计算技术的运用于结合，医疗云提高医疗机构的效率，方便居民就医。像现在医院的预约挂号、电子病历、医保等等都是云计算与医疗领域结合的产物，医疗云还具有数据安全、信息共享、动态扩展、布局全国的优势。
   3金融云，是指利用云计算的模型，将信息、金融和服务等功能分散到庞大分支机构构成的互联网“云”中，旨在为银行、保险和基金等金融机构提供互联网处理和运行服务，同时共享互联网资源，从而解决现有问题并且达到高效、低成本的目标。在2013年11月27日，阿里云整合阿里巴巴旗下资源并推出来阿里金融云服务。其实，这就是现在基本普及了的快捷支付，因为金融与云计算的结合，现在只需要在手机上简单操作，就可以完成银行存款、购买保险和基金买卖。现在，不仅仅阿里巴巴推出了金融云服务，像苏宁金融、腾讯等等企业均推出了自己的金融云服务。
   4教育云，实质上是指教育信息化的一中发展。具体的，教育云可以将所需要的任何教育硬件资源虚拟化，然后将其传入互联网中，以向教育机构和学生老师提供一个方便快捷的平台。现在流行的慕课就是教育云的一种应用。慕课MOOC，指的是大规模开放的在线课程。现阶段慕课的三大优秀平台为Coursera、edX以及Udacity，在国内，中国大学MOOC也是非常好的平台。在2013年10月10日，清华大学推出来MOOC平台——学堂在线，许多大学现已使用学堂在线开设了一些课程的MOOC。
## 云计算在中国的发展和成长
  阿里云是云计算技术在中国发展的大成者，其创立于2009年，是全球领先的云计算及人工智能科技公司，致力于以在线公共服务的方式，提供安全、可靠的计算和数据处理能力，让计算和人工智能成为普惠科技。
  阿里云服务着制造、金融、政务、交通、医疗、电信、能源等众多领域的领军企业，包括中国联通、12306、中石化、中石油、飞利浦、华大基因等大型企业客户，以及微博、知乎、锤子科技等明星互联网公司。在天猫双11全球狂欢节、12306春运购票等极富挑战的应用场景中，阿里云保持着良好的运行纪录 。阿里云在全球各地部署高效节能的绿色数据中心，利用清洁计算为万物互联的新世界提供源源不断的能源动力，目前开服的区域包括中国（华北、华东、华南、香港）、新加坡、美国（美东、美西）、欧洲、中东、澳大利亚、日本。
   2014年，阿里云曾帮助用户抵御全球互联网史上最大的DDoS攻击，峰值流量达到每秒453.8Gb [2]  。在Sort Benchmark 2016 排序竞赛 CloudSort项目中，阿里云以1.44$/TB的排序花费打破了AWS保持的4.51$/TB纪录。在Sort Benchmark 2015，阿里云利用自研的分布式计算平台ODPS，377秒完成100TB数据排序，刷新了Apache Spark 1406秒的世界纪录
  阿里云的研究成果：
### 杭州城市大脑
![](https://github.com/zzylydx/software-engineering-course/blob/master/%E4%BA%91%E8%AE%A1%E7%AE%97/%E6%9D%AD%E5%B7%9E%E6%95%B0%E5%AD%97%E4%B8%AD%E5%BF%83.png)
   杭州市政府联合阿里云公布“杭州城市数据大脑”计划2016年10月13日，在杭州·云栖大会上，杭州市政府联合阿里云公布了一项“疯狂”的计划：为这座拥有2200多年历史的城市，安装一个人工智能中枢——杭州城市数据大脑。
城市大脑的内核采用阿里云ET人工智能技术，可以对整个城市进行全局实时分析，自动调配公共资源，修正城市运行中的Bug，最终将进化成为能够治理城市的超级人工智能。
2016年9月，城市大脑交通模块在萧山区市心路投入使用。初步试验数据显示：通过智能调节红绿灯，道路车辆通行速度平均提升了3%至5%，在部分路段有11%的提升，真正开始了用大规模数据改善交通的探索。
###  12306网站
![](https://github.com/zzylydx/software-engineering-course/blob/master/%E4%BA%91%E8%AE%A1%E7%AE%97/12306.png)

  阿里云2014年1月16日确认，确实向12306火车票网站提供了技术协助，负责承接12306网站75%的余票查询流量。公开数据显示：2015年春运火车票售卖的最高峰日出现在2014年12月19日。12306网站访问量(PV值)达到破纪录的297亿次，平均每秒PV超过30万次。当天共发售火车票956.4万张，其中互联网发售563.9万张，占比59%，均创历年春运新高。 12306春节高峰的流量是平时的数十倍。如果采用传统IT方案，为了每年一次的春运，需要按照流量峰值采购大量硬件设备，之后这些设备会处于空闲状态，造成巨大资源浪费。此外，如果春运峰值流量超出预期，网站将面临瘫痪，因为大规模服务器的采购、上架、部署调试，至少需要耗费一两个月时间，根本来不及临时加服务器。利用弹性扩展的云计算，则可以解决这一难题。
### 中国石化
![](https://github.com/zzylydx/software-engineering-course/blob/master/%E4%BA%91%E8%AE%A1%E7%AE%97/%E6%98%93%E6%B4%BE%E5%AE%A2.jpg)
 
   2015年4月1日，阿里云协助中石化搭建的工业品电商网站“易派客”正式上线。
作为中石化首个互联网架构的电商平台，易派客从立项到上线仅用时3个月，依托阿里云企业级互联网架构，易派客的订单中心、用户中心、支付中心、物流中心、呼叫中心等几大模块都在短期内构建完毕。阿里云为中石化的电商场景量身定制了“去中心化”的分布式应用服务框架，在业务逻辑层面提供了足够的线性扩展能力，能够处理2000~3000亿次调用服务，2万亿条业务调用链，管理4000次线性扩容和缩容。上线120天，就有100余家单位在易派客电商平台上开展采购业务，涉及100多个物资小类，包括9000多种商品80多万种单品，订单总额达到3.8亿元。截止2015年11月底，交易总额已经突破50亿元。
## 云计算的软件产品及范例展示
  云计算技术已经普遍服务于现如今的互联网服务中，最为常见的就是网络搜索引擎和网络邮箱。云计算将在 IT 产业各个方面都有其用武之地，在这里，选择几个比较典型的应用场景来加以介绍。
### 企业云
![](https://github.com/zzylydx/software-engineering-course/blob/master/%E4%BA%91%E8%AE%A1%E7%AE%97/%E4%BC%81%E4%B8%9A%E4%BA%91%20(1).png)


   对任何大中型企业而言， 80%的IT资源都用于维护现有应用的，而不是让IT更好地为业务服务。使用专业的企业云解决方案来提升企业内部数据中心的自动化管理程度，将整个 IT 服务的思维从过去的软硬件思维转变为以提供服务为主，使得IT人员能分出精力来为业务创新，成为半个业务人员。企业云对于那些需要提升内部数据中心的运维水平和希望能使整个IT服务更围绕业务展开的大中型企业非常适合。相关的产品和解决方案有IBM的WebSphere CloudBurst Appliance、Cisco的UCS和VMware的vSphere等。企业自己使用的云也称为私有云，位于公司防火墙之内，由组织自己管理。它们是在企业内部创建和控制的云服务。私有云具有许多与公有云相同的优点，主要差异在于您的组织负责创建和维护云。公有云是供一般公众或大型行业组织使用的云，由销售云服务的组织拥有和供应。公有云被看作一般意义上的云；也就是说，离站的第三方提供商使用web应用程序通过Internet动态地供应资源，它们提供共享的资源并按使用量收费。
### 云存储系统
![](https://github.com/zzylydx/software-engineering-course/blob/master/%E4%BA%91%E8%AE%A1%E7%AE%97/%E4%BC%81%E4%B8%9A%E4%BA%91%20(4).png)

   由于数据是企业的非常重要的资产和财富，所以需要对数据进行有效的存储和管理，而且普通的个人用户也需要大量的存储空间用于保存大量的个人数据和资料，但由于本地存储在管理方面缺失，使得数据的丢失率非常高。而云存储系统能解决上面提到这些问题，它是通过整合网络中多种存储设备来对外提供云存储服务，并能管理数据的存储、备份、复制和存档，还有，良好的用户界面和强大的API支持也是不可或缺的。云存储系统非常适合那些需要管理和存储海量数据的企业，比如互联网企业，电信公司等，还有广大的网民。相关的产品有中国电信的E云、 Amazon的S3云存储服务、 Google的Picasa相册和微软的SkyDrive网络硬盘等。
### 虚拟桌面云
![](https://github.com/zzylydx/software-engineering-course/blob/master/%E4%BA%91%E8%AE%A1%E7%AE%97/%E8%99%9A%E6%8B%9F%E6%A1%8C%E9%9D%A2.jpg)

  对许多企业而言，桌面系统的安装、配置和维护都是其IT运营非常重要的一个方面，桌面系统的分散管理将给整个IT部门带来沉重的压力，而且相关的数据和信息安全不能受到有效地监控，同时企业更希望能将降低终端桌面系统的整体成本，并且使用起来更稳定和灵活。虚拟桌面云是这方面一个非常不错的解决方案，其是利用了现在成熟的桌面虚拟化技术。桌面虚拟化技术是将用户的桌面环境与其使用的终端进行解耦，在服务器端以虚拟镜像的形式统一存放和运行每个用户的桌面环境，而用户则可通过小型的终端设备来访问其桌面环境。另外，系统管理员可以统一地管理用户在服务器端的桌面环境， 比如安装、升级和配置相应地软件等。这个解决方案比较适合那些需要使用大量桌面系统的企业。相关的产品有Citrix的Xen Desktop和VMware的VMware view
### 大数据处理
![](https://github.com/zzylydx/software-engineering-course/blob/master/%E4%BA%91%E8%AE%A1%E7%AE%97/hadoop2.0.png)
  企业需要分析大量的数据来洞察业务发展的趋势，可能的商业机会和存在的问题，从而做出更好、更快和更全面的决策。还有，物联网会采集海量需要处理的数据。大规模数据处理云通过将数据处理软件和服务运行在云计算平台上，能利用云平台的计算能力和存储能力来对海量的数据进行大规模的处理，除了上面提到的物联网之外，还有许多企业和机构都会有这方面的需求。相关产品有Apache的Hadoop等。
### 云杀毒
![](https://github.com/zzylydx/software-engineering-course/blob/master/%E4%BA%91%E8%AE%A1%E7%AE%97/%E4%BA%91%E6%9D%80%E6%AF%92.jpg)

  新型病毒的不断涌现，使得杀毒软件的病毒特征库的大小与日俱增，如果在安装杀毒软件的时候，附带安装庞大的病毒特征库的话，将会影响用户的体验，而且杀毒软件本身的运行也会极大地消耗系统的资源。通过云杀毒技术，杀毒软件可以将有嫌疑的数据上传到云中，并通过云中庞大的特征库和强大的处理能力来分析这个数据是否含有病毒，这非常适合那些需要使用杀毒软件来捍卫其电脑安全的用户。现有的杀毒软件都支持一定的云杀毒这个特性，比如360杀毒和金山毒霸等。
## 云计算应用开发框架概述
hadoop
![](https://github.com/zzylydx/software-engineering-course/blob/master/%E4%BA%91%E8%AE%A1%E7%AE%97/hadoop%E7%B3%BB%E7%BB%9F%E6%A1%86%E6%9E%B6.png)
1. HDFS
一个提供高可用的获取应用数据的分布式文件系统。
2. MapReduce
一个并行处理大数据集的编程模型。
3. HBase
一个可扩展的分布式数据库，支持大表的结构化数据存储。是一个建立在 HDFS 之上的，面向列的 NoSQL 数据库，用于快速读/写大量数据。
4. Hive
一个建立在 Hadoop 上的数据仓库基础构架。它提供了一系列的工具；可以用来进行数据提取转化加载（ETL），这是一种可以存储、查询和分析存储在 Hadoop 中的大规模数据的机制。
Hive 定义了简单的类 SQL 查询语言，称为 HQL，它允许不熟悉 MapReduce 的开发人员也能编写数据查询语句，然后这些语句被翻译为 Hadoop 上面的 MapReduce 任务。
5. Mahout
可扩展的机器学习和数据挖掘库。它提供的 MapReduce 包含很多实现方法，包括聚类算法、回归测试、统计建模。
6. Pig
一个支持并行计算的高级的数据流语言和执行框架。它是 MapReduce 编程的复杂性的抽象。Pig 平台包括运行环境和用于分析 Hadoop 数据集的脚本语言（PigLatin）。其编译器将 PigLatin 翻译成 MapReduce 程序序列。
7. Zookeeper
—个应用于分布式应用的高性能的协调服务。它是一个为分布式应用提供一致性服务的软件，提供的功能包括配置维护、域名服务、分布式同步、组服务等。
8. Amban一个基于 Web 的工具，用来供应、管理和监测 Hadoop 集群，包括支持 HDFS、MapReduceAHive、HCatalog、HBase、ZooKeeperAOozie、Pig 和 Sqoop 。Ambari 也提供了一个可视的仪表盘来查看集群的健康状态，并且能够使用户可视化地查看 MapReduce、Pig 和 Hive 应用来诊断其性能特征。
9. Hadoop 的生态圈还包括以下几个框架，用来与其他企业融合。
Sqoop
一个连接工具，用于在关系数据库、数据仓库和 Hadoop 之间转移数据。Sqoop 利用数据库技术描述架构，进行数据的导入/导出；利用 MapReduce 实现并行化运行和容错技术。
Flume
提供了分布式、可靠、高效的服务，用于收集、汇总大数据，并将单台计算机的大量数据转移到 HDFS。它基于一个简单而灵活的架构，并提供了数据流的流。它利用简单的可扩展的数据模型，将企业中多台计算机上的数据转移到 Hadoop。
## 参考目录
[1] Fuzzy keyword search over en-crypted data in cloud computing. LI J,WANG Q,WANG C,et al.INFOCOM 10.2010.


[2] All-pairs:an abstraction for data-intensive computing on campus grids. MORETTI C,BUI H,HOLLINGSWORTH K,et al. IEEE Transactions on Parallel and Distributed Systems . 2010.


[3] Resource load based stochasticDAGs scheduling mechanism for grid environment. DONG F,,LUO J,SONG A,et al. HPCC 10 . 2010.


[4] NETOP:a non-cooperative game basedtopology optimization model towards improving search performance. ZHOU J,LUO J,SONG A. Journal of Internet Technology.

[5] Google investor relations. http://investor.google.com/financial . 2011.


[6] The cost of acloud:research problems in data center networks. GREENBERG A,HAMILTON J,MALTZ D A,et al. SIGCOMMComput Commun Rev .2008.


[7] BCube:a high performance,server-centricnetwork architecture for modular data centers. GUO C,LU G,LI D,et al. SIGCOMM’’09 . 2009


[8] About virtual machine templates. http://technet.micro-soft.com/en-us/library/bb740838.aspx . 2011


[9] SnowFlock:virtual machine cloning as a first-class cloud primitive. ANDR H,LAGAR-CAVILLA S,WHITNEY J A,et al. ACM TransComput Syst . 2011


[10] 分布式环境中数据存储技术的研究[J]. 王伟.  电脑知识与技术. 2014(03)


[11] 企业的数据存储[J]. 黄重讯.  乡镇企业研究. 2003(06)


[12] 云数据存储技术在气象数据存储中的应用[J]. 王磊,庞谦.  信息通信. 2019(04)


[13] 数据存储技术在电力系统中的应用[J]. 石新华,武彬.  河南科技. 2008(03)


[14] 政府公共部门大数据存储技术的探索与研究[J]. 苏雳钧,卢伟军.  数字通信世界. 2017(03)


[15] 数据存储技术在分布式数据库中的应用[J]. 王建行.  科技信息. 2010(26)


[16] 大数据时代数据存储技术的发展[J]. 杨俊生.  电子世界. 2014(05)


[17] 基于网格的数据存储技术在数字图书馆中的应用[J]. 张晓艳.  数字技术与应用. 2013(11)


[18] 本地存储技术在农业远程监控系统中的集成应用[J]. 张玉亮,杜克明,孙忠富,满庆奎,赵伟,李洪亮.农业网络信息. 2010


##  分工
云计算发展的起源、发展、成熟 ； 简介 ；陈梦轩

云计算的先进代表  舒港琪

云计算在软件工程的作用  李暮琪

云计算在中国的发展  张振永

云计算应用的软件产品  舒港琪、蒋文田  

云计算经典的开发框架 蒋文田  

ppt的制作 蒋文田

## 云计算技术ppt
[云计算与软件工程ppt](https://github.com/zzylydx/software-engineering-course/blob/master/%E4%BA%91%E8%AE%A1%E7%AE%97/%E4%BA%91%E8%AE%A1%E7%AE%97%E5%89%8D%E6%B2%BF%E6%8A%A5%E5%91%8A.pptx)