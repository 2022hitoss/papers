(12) United States Patent (10) Patent No.: US 10,915,445 B2

> 
(12) 美国专利 (10) 专利号：US 10,915,445 B2




Gandhi et al. (45) Date of Patent: Feb. 9, 2021

> 
Gandhi 等人 (45) 专利授权日 (Date of Patent)：2021年2月9日




(54) COHERENT CACHING OF DATA FOR HIGH BANDWIDTH SCALING

> 
(54) 用于高带宽扩展的数据一致性缓存




(71) Applicant: NVIDIA Corporation, Santa Clara, CA (US)

> 
(71) 申请人 (Applicant)：NVIDIA Corporation，加利福尼亚州圣克拉拉（美国）




(72) Inventors: Wishwesh Anil Gandhi, Sunnyvale, CA (US); Tanmoy Mandal, Saratoga, CA (US); Ravi Kiran Manyam, San Ramon, CA (US); Supriya Shrihari Rao, Sunnyvale, CA (US)

> 
(72) 发明人：Wishwesh Anil Gandhi，加利福尼亚州桑尼维尔（美国）；Tanmoy Mandal，加利福尼亚州萨拉托加（美国）；Ravi Kiran Manyam，加利福尼亚州圣拉蒙（美国）；Supriya Shrihari Rao，加利福尼亚州桑尼维尔（美国）




(73) Assignee: NVIDIA Corporation, Santa Clara, CA (US)

> 
(73) 受让人：NVIDIA Corporation，美国加利福尼亚州圣克拉拉 (US)




(*) Notice: Subject to any disclaimer, the term of this patent is extended or adjusted under 35 U.S.C. 154(b) by 0 days.

> 
(*) 注意：对于任何免责声明，本专利的期限根据35 U.S.C. 154(b)的规定延长或调整0天。




(21) Appl. No.: 16/134,379

(22) Filed: Sep. 18, 2018

(65) Prior Publication Data

US 2020/0089611 A1 Mar. 19, 2020

> 
US 2020/0089611 A1 2020年3月19日




(51) Int. Cl.

G06F 12/0815 (2016.01)

G06F 12/0808 (2016.01)

(Continued)

(52) U.S. Cl.

CPC ...... G06F 12/0815 (2013.01); G06F 12/0808 (2013.01); G06F 12/0813 (2013.01); (Continued)

> 
CPC（合作专利分类 (Cooperative Patent Classification)）...... G06F 12/0815 (2013.01)；G06F 12/0808 (2013.01)；G06F 12/0813 (2013.01)；（续 (Continued)）




(58) Field of Classification Search

> 
(58) 分类检索领域 (Field of Classification Search)




CPC .... G06F 12/08; G06F 12/084; G06F 12/0808;

> 
CPC .... G06F 12/08; G06F 12/084; G06F 12/0808;




G06F 12/0811; G06F 12/0813;

(Continued)

(56) References Cited

U.S. PATENT DOCUMENTS

6,374,332 B1 4/2002 Mackenthun et al.

> 
6,374,332 B1 4/2002 Mackenthun 等人




6,922,755 B1 7/2005 Safranek et al.

> 
6,922,755 B1 2005年7月 Safranek 等人




(Continued)

FOREIGN PATENT DOCUMENTS

EP 1839156 B1 7/2008

## OTHER PUBLICATIONS

Molka et al., "Cache Coherence Protocol and Memory Performance of the Intel Haswell-EP Architecture," Preprint from IEEE 2015 44th International Conference on Parallel Processing, retrieved from https://tu-dresden.de/zih/forschung/ressourcen/dateien/ abgeschlossene-projekte/benchit/2015_ICPP_authors_version.pdf? lang=en, 10 pages.

> 
Molka 等人，〈缓存一致性协议 (Cache Coherence Protocol) 与英特尔 Haswell-EP 架构的存储器性能 (Memory Performance)〉，IEEE 2015 年第 44 届国际并行处理会议 (International Conference on Parallel Processing) 预印本 (Preprint)，检索自 https://tu-dresden.de/zih/forschung/ressourcen/dateien/abgeschlossene-projekte/benchit/2015_ICPP_authors_version.pdf?lang=en，共 10 页。




(Continued)

Primary Examiner - Yaima Rigol

> 
主审查员 (Primary Examiner) - Yaima Rigol




Assistant Examiner - Kendrick Lam

> 
**注意：** 请求中未指定 `{target_language}`；我为术语表翻译假定了**中文（简体） (Chinese (Simplified))**。如果您需要不同的目标语言，请告诉我。

## 摘要

本美国专利（US 10,915,445 B2，NVIDIA，2018年提交，2021年2月授权）涉及处理器中的带宽扩展问题：处理器中的多个处理单元 (processing unit) 各自通过共享交叉开关网络 (crossbar network) 访问一片本地存储器 (local memory)。在传统分布式缓存 (distributed cache) 中，只有物理耦合到某存储器切片的缓存才能缓存该切片的数据，并且所有缓存间流量都穿过交叉开关；交叉开关上的拥塞以及缓存布局的布图规划约束限制了处理器可支持的处理单元数量。

本发明将缓存组织成“伙伴缓存组 (partner cache set)”。每个缓存耦合到一个存储器切片，并且除了共享交叉开关/HSHUB路径外，还通过专用点对点连接直接连接到伙伴缓存（包括其他处理器中的缓存）。每个缓存行 (cache line) 保存状态信息 (state information)，将其标记为一致性点 (point of coherence, POC)——针对给定存储器位置允许的唯一缓存行，始终与本地存储器保持一致——或标记为本地缓存节点 (locally cached node, LCN)，后者缓存远端数据并与对应的伙伴POC行保持一致。LCN行允许跨处理器提供数据，而无需穿过交叉开关和HSHUB。

定义了一致性协议 (coherence protocol)：对 LCN 行的写入通过专用连接转发到其 POC 行；对共享 POC 行的写入向共享该行的 LCN 行发送无效化 (invalidation)，可选地通过带有确认的计数进行跟踪；驱逐 (eviction) LCN 行时向 POC 发送驱逐命令 (eviction command)，而驱逐 POC 行不需要发送信令。存储器地址窗口 (memory aperture) 可禁用 LCN 分配，压缩的 POC 数据在存入 LCN 之前会被解压缩。

该方法降低了交叉开关拥塞，使每个子系统能够支持更多处理单元和处理器，并放宽了布图规划中的缓存布局约束。实施例在 GPU（PPU）的上下文中描述，其中使用 L2 缓存 (L2 cache) 作为伙伴缓存。

## 术语表

| 源术语 | 翻译（中文，简体） | 备注 |
|---|---|---|
| distributed cache | 分布式缓存 | |
| processing unit | 处理单元 | |
| local memory | 本地存储器 | |
| crossbar network | 交叉开关网络 | 处理单元与缓存之间的共享片上互连 |
| cache line | 缓存行 | |
| cache state | 缓存状态 | |
| partner cache set | 伙伴缓存组 | 通过专用连接链接的缓存组 |
| dedicated connection | 专用连接 | 伙伴缓存之间的点对点链路 |
| point of coherence (POC) | 一致性点 | 缩写 POC；作为某存储器位置一致性点的缓存行 |
| locally cached node (LCN) | 本地缓存节点 | 缩写 LCN；与伙伴 POC 行保持一致的缓存行 |
| shared connection | 共享连接 | 交叉开关网络加上处理器间 HSHUB 路径 |
| state information | 状态信息 | 分配、POC/LCN、共享/非共享状态 |
| cache interface | 缓存接口 | 将缓存耦合到专用连接和交叉开关 |
| home memory | 归属存储器 | 相对于发起请求的缓存所在处理器而言的本地存储器切片 |
| remote memory | 远端存储器 | 位于另一处理器本地的存储器切片 |
| memory aperture | 存储器地址窗口 | 被指定为某缓存归属存储器的地址范围 |
| invalidate command | 无效化命令 | 写入共享 POC 行时发送给 LCN 行 |
| eviction command | 驱逐命令 | LCN 行被驱逐时发送给其 POC 行 |
| FBHUB | FBHUB | 帧缓冲集线器 (Frame-buffer hub)；处理器存储器系统的 PCIe 端点连接 |
| HSHUB | HSHUB | 高速集线器 (High-speed hub)；处理器间/系统互连 (NVLink) |
| PPU | PPU | 并行处理单元 (Parallel Processing Unit)；所公开的 GPU |
| GPC | GPC | 图形/通用处理集群 (Graphics/General Processing Cluster) |
| SM | SM | 流式多处理器 (Streaming Multiprocessor) |
| L2 cache | L2缓存 | 二级缓存；伙伴缓存的一种实施例 |
| NVLink | NVLink | NVIDIA 高速互连 |

---

助理审查员 - Kendrick Lam




(74) Attorney, Agent, or Firm - Leydig, Voit & Mayer, Ltd.

> 
(74) 代理人、代理机构或律师事务所 (Attorney, Agent, or Firm) - Leydig, Voit & Mayer, Ltd.




## (57)ABSTRACT

A method, computer readable medium, and system are disclosed for a distributed cache that provides multiple processing units with fast access to a portion of data, which is stored in local memory. The distributed cache is composed of multiple smaller caches, and each of the smaller caches is associated with at least one processing unit. In addition to a shared crossbar network through which data is transferred between processing units and the smaller caches, a dedicated connection is provided between two or more smaller caches that form a partner cache set. Transferring data through the dedicated connections reduces congestion on the shared crossbar network. Reducing congestion on the shared crossbar network increases the available bandwidth and allows the number of processing units to increase. A coherence protocol is defined for accessing data stored in the distrib-

> 
公开了一种用于分布式缓存 (distributed cache) 的方法、计算机可读介质和系统，该分布式缓存为多个处理单元 (processing unit) 提供对存储在本地存储器 (local memory) 中的部分数据的快速访问。该分布式缓存由多个较小的缓存组成，并且每个较小的缓存与至少一个处理单元相关联。除了在多个处理单元与较小的缓存之间传输数据的共享交叉开关网络 (shared crossbar network) 之外，在构成伙伴缓存组 (partner cache set) 的两个或更多个较小的缓存之间还提供专用连接 (dedicated connection)。通过专用连接传输数据减少了共享交叉开关网络上的拥塞。减少共享交叉开关网络上的拥塞增加了可用带宽并允许处理单元的数量增加。还定义了一种一致性协议 (coherence protocol)，用于访问存储在分布式 (distrib-)……中的数据




(Continued)

![0_462_1670_852_546_0.jpg](images/US10915445/0_462_1670_852_546_0.jpg)

US 10,91

Pag uted cache and for transferring data between the smaller caches of a partner cache set.

> 
……分布式缓存 (distributed cache)，以及用于在伙伴缓存组 (partner cache set) 的较小缓存之间传输数据。




32 Claims, 11 Drawing Sheets

(51) Int. Cl.

G06F 13/16 (2006.01)

G06F 13/40 (2006.01)

G06F 12/0813 (2016.01)

(52) U.S. Cl.

CPC ...... G06F 13/1668 (2013.01); G06F 13/4027 (2013.01); G06F 2212/608 (2013.01)

> 
CPC ...... G06F 13/1668（2013.01）；G06F 13/4027（2013.01）；G06F 2212/608（2013.01）




(58) Field of Classification Search

> 
(58) 分类检索领域 (Field of Classification Search)




CPC ............ G06F 12/0815; G06F 12/0824; G06F 12/0828; G06F 12/0891; G06F 12/0893; G06F 2212/608; G06F 13/1668

> 
CPC（联合专利分类，Cooperative Patent Classification）............ G06F 12/0815; G06F 12/0824; G06F 12/0828; G06F 12/0891; G06F 12/0893; G06F 2212/608; G06F 13/1668




See application file for complete search history.

> 
参见申请文件以获取完整检索历史。




(56) References Cited

U.S. PATENT DOCUMENTS

7,120,755 B2 10/2006 Jamil et al.

> 
7,120,755 B2 2006年10月 Jamil 等




7,272,688 B1 9/2007 Glasco

7,581,068 B2 8/2009 Gilbert et al.

> 
7,581,068 B2 2009年8月 Gilbert 等人




7,702,875 B1* 4/2010 Ekman ................... G06F 12/08

> 
7,702,875 B1* 4/2010 Ekman ................... G06F 12/08




710/68

8,095,617 B2 1/2012 Johnsen et al.

> 
8,095,617 B2 2012年1月 Johnsen等




8,099,650 B1 1/2012 Glasco et al.

> 
8,099,650 B1 2012年1月 Glasco等人




8,984,228 B2 3/2015 Liu et al.

> 
8,984,228 B2 3/2015 Liu等人




9,170,946 B2 10/2015 Hum et al.

> 
9,170,946 B2 10/2015 Hum等人




9,367,473 B2 6/2016 Kuskin

9,619,396 B2 4/2017 Blankenship et al.

> 
9,619,396 B2 2017年4月 Blankenship 等人




2003/0084248 A1* 5/2003 Gaither ............... G06F 12/0804

> 
2003/0084248 A1* 2003年5月 Gaither ............... G06F 12/0804




711/133

2005/0144397 A1 6/2005 Rudd et al.

> 
2005/0144397 A1 6/2005 Rudd 等人




2007/0150664 A1 6/2007 Dombrowski et al.

> 
2007/0150664 A1 2007年6月 Dombrowski 等人




2011/0022801 A1* 1/2011 Flynn ........................ G06F 9/52

> 
2011/0022801 A1*　2011年1月　Flynn ........................ G06F 9/52




711/120

2014/0189239 A1 7/2014 Hum et al.

> 
2014/0189239 A1，2014年7月，Hum 等人




2014/0281270 A1 9/2014 Neefs et al.

> 
2014/0281270 A1（2014年9月）Neefs等人




2014/0297957 A1* 10/2014 Aoyagi ............... G06F 12/0804

> 
2014/0297957 A1* 10/2014 青柳 (Aoyagi) ............... G06F 12/0804




2015/0254182 A1 9/2015 Asher et al.

> 
2015/0254182 A1 2015年9月 Asher等人




2015/0331794 A1* 11/2015 Ren H04L 67/1095

> 
2015/0331794 A1* 11/2015 Ren H04L 67/1095




709/214

2018/0074958 A1* 3/2018 Jayasena ............. G06F 12/0811

> 
2018/0074958 A1* 3/2018 Jayasena ………… G06F 12/0811




## OTHER PUBLICATIONS

Dublish et al., "Cooperative Caching for GPUs," ACM Transactions on Architecture and Code Optimization, vol. 13, No. 4, Article 39, Dec. 2016, pp. 39:1-39:25.

> 
Dublish 等，《GPU 的协作缓存 (Cooperative Caching for GPUs)》，《ACM 体系结构与代码优化汇刊 (ACM Transactions on Architecture and Code Optimization)》，第 13 卷，第 4 期，第 39 篇文章，2016 年 12 月，第 39:1-39:25 页。




Iyer et al., "Switch Cache: A Framework for Improving the Remote Memory Access Latency of CC-NUMA Multiprocessors," Proceedings Fifth International Symposium on High-Performance Computer Architecture, retrieved from https://ieeexplore.ieee.org/document/744357/, Jan. 9-13, 1999, 9 pages.

> 
Iyer 等人，《交换缓存 (Switch Cache)：一种改善缓存一致性非均匀存储器访问 (CC-NUMA) 多处理器远端存储器访问延迟 (remote memory access latency) 的框架》，第五届国际高性能计算机体系结构研讨会 (International Symposium on High-Performance Computer Architecture) 论文集，检索自 https://ieeexplore.ieee.org/document/744357/，1999年1月9日至13日，9页。




* cited by examiner

U.S. Patent Feb. 9, 2021

Sheet 1 of 11

![2_209_347_1358_1667_0.jpg](images/US10915445/2_209_347_1358_1667_0.jpg)

Fig. 1A

US 10,915,445 B2

Sheet 2 of 11

![3_211_477_1349_1365_0.jpg](images/US10915445/3_211_477_1349_1365_0.jpg)

Fig. 1B

![4_373_237_983_1937_0.jpg](images/US10915445/4_373_237_983_1937_0.jpg)

Sheet 4 of 11

![5_317_244_1131_1846_0.jpg](images/US10915445/5_317_244_1131_1846_0.jpg)

Fig. 2A

![6_212_274_1354_1709_0.jpg](images/US10915445/6_212_274_1354_1709_0.jpg)

Fig. 2B

Sheet 6 of 11

![7_220_279_1331_1794_0.jpg](images/US10915445/7_220_279_1331_1794_0.jpg)

Fig. 3

Sheet 7 of 11

![8_221_338_1341_1612_0.jpg](images/US10915445/8_221_338_1341_1612_0.jpg)

Fig. 4A

Sheet 8 of 11

![9_217_283_1352_1613_0.jpg](images/US10915445/9_217_283_1352_1613_0.jpg)

Fig. 4B

![10_253_265_1296_1843_0.jpg](images/US10915445/10_253_265_1296_1843_0.jpg)

Fig. 5A

Feb. 9, 2021 Sheet 10 of 11

![11_218_356_1340_1531_0.jpg](images/US10915445/11_218_356_1340_1531_0.jpg)

Fig. 5B

U.S. Patent Feb. 9, 2021 Sheet 11 of 11

> 
美国专利 2021年2月9日 第11页（共11页）




![12_217_286_1344_1698_0.jpg](images/US10915445/12_217_286_1344_1698_0.jpg)

Fig. 5C

## 1 COHERENT CACHING OF DATA FOR HIGH BANDWIDTH SCALING

## FIELD OF THE INVENTION

The present invention relates to data caching and more specifically to coherent data caching.

> 
本发明涉及数据缓存 (data caching)，更具体地涉及一致性数据缓存 (coherent data caching)。




## BACKGROUND

When multiple processing units are included in a processor, each processing unit may include a cache that is directly coupled to a slice of local memory. In other words, each processing unit includes a slice of a distributed cache. Conventionally, only the cache that is directly coupled to the slice of local memory can cache data stored in the slice of local memory. Processing units within the processor access the cache (and slice of local memory) through a crossbar network within the processor. Congestion on the crossbar network limits the ability to increase the number of processing units in the processor, thereby limiting the ability to increase performance. Physical layout of the caches is constrained because the caches should be located close to the crossbar network to minimize the length of wires in the crossbar network for high speed operation and minimize the die area consumed by the crossbar network. There is a need for addressing these issues and/or other issues associated with the prior art.

> 
当处理器中包含多个处理单元 (processing unit) 时，每个处理单元可包括直接耦合到本地存储器 (local memory) 的一个切片 (slice) 的缓存 (cache)。换句话说，每个处理单元包括分布式缓存 (distributed cache) 的一个切片。常规上，仅直接耦合到本地存储器切片的缓存能够缓存存储在本地存储器切片中的数据。处理器内的处理单元通过处理器内的交叉开关网络 (crossbar network) 访问缓存（以及本地存储器切片）。交叉开关网络上的拥塞限制了增加处理器中处理单元数量的能力，从而限制了提高性能的能力。缓存的物理布局受到约束，因为缓存应位于靠近交叉开关网络的位置，以最小化交叉开关网络中导线的长度以实现高速操作，并最小化交叉开关网络所消耗的裸片面积。需要解决这些问题和/或与现有技术相关的其他问题。




## SUMMARY

A method, computer readable medium, and system are disclosed for a distributed cache storage, comprising a first cache storage coupled to a first slice of memory and a second cache storage coupled to a second slice of the memory. The first cache storage includes a first cache line that stores first data from a first location in the first slice of memory and is coherent with the first location, where the first cache storage is directly coupled to a second cache storage through a dedicated connection and indirectly coupled to the second cache storage through a shared connection. The second cache storage includes a second cache line that stores second data from a second location in the second slice of memory and is coherent with the second location, where the first cache line is written with the second data through the dedicated connection.

> 
公开了一种用于分布式缓存存储 (distributed cache storage) 的方法、计算机可读介质 (computer readable medium) 和系统，包括耦合到第一存储器切片 (first slice of memory) 的第一缓存存储 (first cache storage) 以及耦合到所述存储器的第二切片的第二缓存存储。第一缓存存储包括第一缓存行 (cache line)，该第一缓存行存储来自第一存储器切片中第一位置的第一数据，并与该第一位置保持一致 (coherent)，其中第一缓存存储通过专用连接 (dedicated connection) 直接耦合到第二缓存存储，并通过共享连接 (shared connection) 间接耦合到第二缓存存储。第二缓存存储包括第二缓存行，该第二缓存行存储来自第二存储器切片中第二位置的第二数据，并与该第二位置保持一致，其中通过专用连接将第二数据写入第一缓存行。




## BRIEF DESCRIPTION OF THE DRAWINGS

FIG. 1A illustrates a block diagram of a sub-system including two processors, each processor including multiple processing units and respective caches connected via a crossbar network, in accordance with an embodiment.

> 
图1A示出了根据一个实施例的子系统 (sub-system) 的框图，该子系统包括两个处理器 (processor)，每个处理器包括多个处理单元 (processing unit) 以及经由交叉开关网络 (crossbar network) 连接的相应缓存 (cache)。




FIG. 1B illustrates a block diagram of caches in a partner set directly coupled through a dedicated connection, in accordance with an embodiment.

> 
图1B示出了根据一个实施例的伙伴组 (partner set) 中通过专用连接 (dedicated connection) 直接耦合的缓存 (caches) 的框图。




FIG. 1C illustrates a flowchart of a method for coherent caching of data, in accordance with an embodiment.

> 
图1C示出了根据一个实施例的用于数据一致性缓存的方法的流程图。




FIG. 2A illustrates a flowchart of a method for evicting a cache line, in accordance with an embodiment.

> 
图2A示出了根据一个实施例的用于驱逐 (eviction) 缓存行的方法的流程图。




FIG. 2B illustrates flowchart of a method for point of coherence cache line access within a partner set for completing a read request, in accordance with an embodiment.

> 
图2B示出了根据一实施例的、用于在伙伴组 (partner set) 内进行一致性点 (point of coherence) 缓存行访问以完成读请求的方法的流程图。




FIG. 3 illustrates a parallel processing unit, in accordance with an embodiment.

> 
图3示出了根据一个实施例的并行处理单元 (PPU)。




2

FIG. 4A illustrates a general processing cluster within the parallel processing unit of FIG. 3, in accordance with an embodiment.

> 
图4A示出了根据一个实施例的、位于图3的并行处理单元 (parallel processing unit) 内的通用处理集群 (general processing cluster)。




FIG. 4B illustrates a memory partition unit of the parallel 5 processing unit of FIG. 3, in accordance with an embodiment.

> 
图4B示出了根据一个实施例的图3的并行5处理单元 (parallel processing unit) 的存储器分区单元 (memory partition unit)。




FIG. 5A illustrates the streaming multi-processor of FIG. 4A, in accordance with an embodiment.

> 
图5A示出了根据一个实施例的图4A的流式多处理器 (streaming multi-processor)。




FIG. 5B is a conceptual diagram of a processing system 10 implemented using the PPU of FIG. 3, in accordance with an embodiment.

> 
图5B是根据一个实施例的、使用图3的PPU实现的处理系统10的概念图。




FIG. 5C illustrates an exemplary system in which the various architecture and/or functionality of the various previous embodiments may be implemented.

> 
图5C示出了一种示例性系统，其中可以实现前述各实施例的各种架构和/或功能。




15

## DETAILED DESCRIPTION

A processor may include multiple processing units and caches that are each coupled to a slice of local memory. 20 However, in contrast with a conventional distributed cache where only the cache that is directly coupled to a slice of the local memory can cache data stored in the slice of the local memory, the caches are organized into partner sets. One or more caches within a partner set can cache data stored in the 5 slices of the local memory that are directly coupled to the one or more caches within the partner set. Rather than transferring the data through a crossbar network shared with other components such as processing units, the one or more caches within a partner set transfer data and commands 30 through a dedicated connection that is directly coupled to each of the one or more caches within the partner set. Each partner set has a separate dedicated connection or dedicated partner transfer network. In an embodiment, the dedicated connections are on-chip interconnections. In an embodi- 35 ment, each cache is only included in a single partner set.

> 
一个处理器可以包括多个处理单元和缓存，这些缓存各自耦合到本地存储器 (local memory) 的一个切片。20 然而，与常规的分布式缓存 (distributed cache) 不同——在常规分布式缓存中，只有直接耦合到本地存储器切片的缓存才能缓存存储于该本地存储器切片中的数据——这些缓存被组织成伙伴组 (partner set)。伙伴组内的一个或多个缓存能够缓存存储于本地存储器 5 的那些切片中的数据，而这些切片直接耦合到该伙伴组内的该一个或多个缓存。该伙伴组内的该一个或多个缓存不通过与其他组件（例如处理单元）共享的交叉开关网络 (crossbar network) 传输数据，而是通过直接耦合到该伙伴组内该一个或多个缓存中每一者的专用连接 (dedicated connection) 来传输数据和命令 30。每个伙伴组具有单独的专用连接或专用伙伴传输网络。在一个实施例中，专用连接是片上互连 (on-chip interconnection)。在一个实施例 35 中，每个缓存仅被包含在单个伙伴组中。




Congestion on the crossbar network is reduced and the number of processing units within each processor may be increased. Additionally, multiple processors may be included within a sub-system. The caches in a partner set can 40 communicate with each other without using the crossbar network, thereby improving flexibility of the physical floor-plan of the processor and/or sub-system.

> 
交叉开关网络 (crossbar network) 上的拥塞得以减少，并且每个处理器 (processor) 内的处理单元 (processing unit) 的数量可以增加。此外，可以在子系统 (sub-system) 内包含多个处理器。伙伴组 (partner set) 中的缓存 (cache) 能够 40 在不使用交叉开关网络的情况下彼此通信，从而提高处理器和/或子系统的物理布图规划 (physical floor-plan) 的灵活性。




FIG. 1A illustrates a block diagram of a sub-system 100 including two processors 105 (i.e., 105-1 and 105-2), each 45 processor 105 including multiple processing units 110 and caches 115 connected via a crossbar network 112 (i.e., 112-1 or 112-2), in accordance with an embodiment. Note that the number of caches 115 does not necessarily equal the number of processing units 110. The sub-system 100 includes a 50 FBHUB that couples the processors 105 to the system or host memory 122. A separate HSHUB couples the subsystem to other sub-systems in a system including multiple sub-systems and/or other processors, such as central processing units (CPU), and system memory. In an embodi- 55 ment, the HSHUB is NVLink. In an embodiment, the FBHUB is PCIe. The FBHUB connects the processor 105 memory system to a PCIe end point implementation. The FBHUB also provides a single point of connection to various IP blocks required in the GPU like video decode. In 60 an embodiment, connections to the FBHUB include clients which do not require high bandwidth for performance. In contrast, the crossbar network 112 allows various processing units 110 fabricated on a single die and/or within a single package to communicate with the distributed cache 115.

> 
图 1A 示出了根据一个实施例的子系统 (sub-system) 100 的框图，该子系统 100 包括两个处理器 (processor) 105（即 105-1 和 105-2），每个45处理器 105 包括多个处理单元 (processing unit) 110 以及经由交叉开关网络 (crossbar network) 112（即 112-1 或 112-2）连接的缓存 (cache) 115。注意，缓存 115 的数目不一定等于处理单元 110 的数目。子系统 100 包括一个50 FBHUB，该 FBHUB 将处理器 105 耦合到系统或主机存储器 (host memory) 122。单独的 HSHUB 将该子系统耦合到系统（该系统包括多个子系统和/或其他处理器，诸如中央处理单元 (CPU)）中的其他子系统以及系统存储器。在一个实55施例中，HSHUB 是 NVLink。在一个实施例中，FBHUB 是 PCIe。FBHUB 将处理器 105 的存储器系统连接到 PCIe 端点 (end point) 实现。FBHUB 还提供对各种 GPU 中所需的 IP 块（如视频解码 (video decode)）的单一连接点。在60一个实施例中，到 FBHUB 的连接包括对性能而言不需要高带宽的客户端 (client)。相比之下，交叉开关网络 112 允许制造在单个裸片 (die) 上和/或单个封装 (package) 内的各种处理单元 110 与分布式缓存 (distributed cache) 115 通信。




The caches 115 in the different processors are organized into partner sets, each partner set including a first cache 115 in the processor 105-1 and a second cache 115 in the

> 
不同处理器中的缓存 (cache) 115 被组织成伙伴组 (partner set)，每个伙伴组包括处理器 (processor) 105-1 中的第一缓存 115，以及……中的第二缓存 115




3 processor 105-2. The caches 115 in each partner set are directly coupled to each other through a dedicated connection. In an embodiment, the dedicated connection is a point-to-point connection. The caches 115 are also each coupled to a slice of the local memory 120 (not shown in FIG. 1A). Thus, slices of the local memory 120 is distributed between the processors 105 and the processing units 110.

> 
3 处理器 105-2。每个伙伴缓存组 (partner cache set) 中的缓存 115 通过专用连接 (dedicated connection) 直接相互耦合。在一个实施例中，该专用连接是点对点连接 (point-to-point connection)。缓存 115 还各自耦合到本地存储器 (local memory) 120 的一个切片（图 1A 中未示出）。因此，本地存储器 120 的切片分布在处理器 105 与处理单元 (processing unit) 110 之间。




Within each processor 105, the processing units 110 access a slice of the local memory 120 through the crossbar network 112 and the caches 115 within the processor 105. The slices of the local memory 120 coupled to a processor 105-1 are the processor 105-1's "home" memory. Slices of the local memory 120 that are coupled to the processor 105-2 are the processor 105-1's "remote" memory. Note, that the memory types of home and local are relative to origin and destination of a request. Each processing unit 110 can access data stored in remote memory through either a combination of crossbar network 112 and the HSHUB or through a combination of the crossbar network 112 and the dedicated connections. A processing unit 110 in the processor 105-1 can access any slice of the local memory 120 coupled to the processor 105-2 via the crossbar network 112-1, HSHUB, crossbar network 112-2 and the cache 115 in the processor 105-2 that is coupled to the slice of the local memory 120. Alternatively, processing unit 110 in the processor 105-1 can access any slice of the local memory 120 coupled to the processor 105-2 via the crossbar network 112-1 and a partner cache 115 coupled by a dedicated connection to the cache 115 in the processor 105-2 that is coupled to the slice of the local memory 120.

> 
在每个处理器 (processor) 105 内，处理单元 (processing unit) 110 通过交叉开关网络 (crossbar network) 112 和处理器 105 内的缓存 (cache) 115 访问本地存储器 (local memory) 120 的一个切片。耦合到处理器 105-1 的本地存储器 120 的切片是处理器 105-1 的“归属”存储器 (home memory)。耦合到处理器 105-2 的本地存储器 120 的切片是处理器 105-1 的“远端”存储器 (remote memory)。注意，归属和本地这两种存储器类型是相对于请求的源和目的地而言的。每个处理单元 110 可以通过交叉开关网络 112 与 HSHUB 的组合、或通过交叉开关网络 112 与专用连接 (dedicated connection) 的组合，访问存储在远端存储器中的数据。处理器 105-1 中的处理单元 110 可以经由交叉开关网络 112-1、HSHUB、交叉开关网络 112-2 以及处理器 105-2 中耦合到该本地存储器 120 切片的缓存 115，访问耦合到处理器 105-2 的本地存储器 120 的任一切片。替代地，处理器 105-1 中的处理单元 110 可以经由交叉开关网络 112-1 以及伙伴缓存 (partner cache) 115 访问耦合到处理器 105-2 的本地存储器 120 的任一切片，其中该伙伴缓存 115 通过专用连接耦合到处理器 105-2 中耦合到该本地存储器 120 切片的缓存 115。




FIG. 1B illustrates a block diagram of caches 115 in a partner set directly coupled through a dedicated connection 135, in accordance with an embodiment. Each cache 115 includes multiple cache lines in a cache line storage 118, cache state 125, and a cache interface 130 coupled to the dedicated connection 135 and the crossbar network 112. The cache 115-1 is within the processor 105-1 and the cache 115-2 is within the processor 1105-2 and the dedicated connection 135 is coupled between the processor 105-1 and the processor 105-2.

> 
图1B示出了根据一个实施例的伙伴组 (partner set) 中的缓存 (cache) 115的框图，这些缓存通过专用连接 (dedicated connection) 135直接耦合。每个缓存115包括缓存行存储 (cache line storage) 118中的多个缓存行 (cache line)、缓存状态 (cache state) 125，以及耦合到专用连接135和交叉开关网络 (crossbar network) 112的缓存接口 (cache interface) 130。缓存115-1位于处理器105-1内，缓存115-2位于处理器1105-2内，并且专用连接135耦合在处理器105-1与处理器105-2之间。




The cache state 125 stores state information for each cache line in the cache 115. Each cache line can be designated as a point of coherence (POC) or locally cached node (LCN). The state information stored for each cache line may indicate whether the cache line is allocated or available, POC or LCN, and shared or not shared (invalid). To be designated as a POC, the cache must be coupled to the slice of the local memory 120 that stores the data in the cache line. Any cache line within a cache 115 organized in a partner set and not directly coupled to the slice of the local memory 120 that stores the data in the cache line can be designated as an LCN. For example, a cache line in the cache line storage 118-1 caching data stored in the local memory slice 120-1 can be designated as a POC. A cache line in the cache line storage 118-2 caching data stored in the local memory slice 120-1 cannot be designated as a POC, but is instead designated as an LCN of the cache line in the cache line storage 118-1 that stores the data. LCN cache lines allow for data to be transferred from a cache 115 to another processor 105 within the sub-system 100 without passing through the HSHUB and crossbar network 112 within the processor 105 containing the POC cache line. The state information for a POC cache line is allocated, POC, and either shared or not shared. The state information for an LCN cache line is allocated, LCN, and shared. The state information for a non-POC and non-LCN cache line is unallocated.

> 
缓存状态 (cache state) 125 存储缓存 (cache) 115 中每个缓存行 (cache line) 的状态信息 (state information)。每个缓存行可被指定为一致性点 (point of coherence, POC) 或本地缓存节点 (locally cached node, LCN)。为每个缓存行存储的状态信息可指示该缓存行是已分配还是可用、是 POC 还是 LCN，以及是共享还是非共享（无效）。要被指定为 POC，缓存必须耦合到存储该缓存行数据的本地存储器 (local memory) 120 的分片。组织在伙伴缓存组 (partner cache set) 中且未直接耦合到存储该缓存行数据的本地存储器 120 分片的缓存 115 内的任何缓存行，可被指定为 LCN。例如，缓存行存储 (cache line storage) 118-1 中缓存本地存储器分片 120-1 所存数据的缓存行可被指定为 POC。缓存行存储 118-2 中缓存本地存储器分片 120-1 所存数据的缓存行不能被指定为 POC，而是被指定为缓存行存储 118-1 中存储该数据的缓存行的 LCN。LCN 缓存行允许数据从缓存 115 传输到子系统 (sub-system) 100 内的另一处理器 (processor) 105，而无需经过包含 POC 缓存行的处理器 105 内的 HSHUB 和交叉开关网络 (crossbar network) 112。POC 缓存行的状态信息为已分配、POC，以及共享或非共享。LCN 缓存行的状态信息为已分配、LCN，以及共享。非 POC 且非 LCN 的缓存行的状态信息为未分配。




4

Only a single POC cache line can be configured for each cache line-sized portion of the data stored in the slice of the local memory. A POC cache line in the cache 115-1 may be partnered with LCN cache lines in the cache 115-2 and other caches 115 (not shown) that are included in a partner set and coupled via the dedicated connection 135. When data is not available in a local cache 115 (in either a POC or LCN cache line), the data is transferred from the local memory 120 through the intra-processor crossbar network 112 or through 10 a combination of the intra-processor crossbar network 112 and the inter-processor network (HSHUB).

> 
对于本地存储器分片中存储的每个缓存行大小的数据部分，只能配置单个一致性点 (POC) 缓存行。缓存 115-1 中的一致性点 (POC) 缓存行可以与缓存 115-2 以及其他缓存 115（未示出）中的本地缓存节点 (LCN) 缓存行配对，这些缓存行包含在伙伴组中并通过专用连接 135 耦合。当数据在本地缓存 115 中不可用（无论是 POC 还是 LCN 缓存行）时，该数据从本地存储器 120 通过处理器内交叉开关网络 112 传输，或者通过处理器内交叉开关网络 112 与处理器间网络 (HSHUB) 的组合进行传输。




The cache state information stored in the cache state 125 indicates whether each cache line is designated as a POC or LCN. For cache lines designated as POCs, the cache state 15 information also indicates if the cache line is shared with a cache line designated as an LCN in a partner cache. When a cache line designated as a POC is not shared, the state information indicating whether the POC cache line is shared is invalid (not shared), meaning the POC cache line is 20 exclusive. Commands and data are transmitted between the caches 115 in a partner set to adhere to a coherence protocol, as described in conjunction with FIGS. 1C, 2A, and 2B. In the context of the following description, a POC cache line is always coherent with the local memory 120 and an LCN 25 cache line is coherent with a corresponding POC cache line. In an embodiment, the state information for an LCN cache line indicates the LCN cache line is coherent with a corresponding POC cache line in the partner cache set.

> 
存储于缓存状态125中的缓存状态信息 (cache state information) 指示每个缓存行 (cache line) 被指定为一致性点 (POC) 还是本地缓存节点 (LCN)。对于被指定为POC的缓存行，缓存状态15信息还指示该缓存行是否与伙伴缓存 (partner cache) 中被指定为LCN的缓存行共享。当被指定为POC的缓存行未被共享时，用于指示该POC缓存行是否共享的状态信息无效（未共享），意味着该POC缓存行是20独占 (exclusive) 的。命令和数据在伙伴集合 (partner set) 中的缓存115之间传输，以遵循一致性协议 (coherence protocol)，如结合图1C、2A和2B所述。在以下描述中，POC缓存行始终与本地存储器 (local memory) 120一致，而LCN 25缓存行与对应的POC缓存行一致。在一个实施例中，LCN缓存行的状态信息指示该LCN缓存行与伙伴缓存组 (partner cache set) 中对应的POC缓存行一致。




In an embodiment, any cache line in the cache line storage 0118-1 and 118-2 may be allocated as either a POC or LCN without a limit on the maximum number of cache lines allocated to either POC or LCN (up to the number of physical cache lines in the cache line storage 118). In another embodiment, the number of cache lines available for 35 allocation as POC in each cache line storage 118 may be limited by a programmable value. Similarly, the number of cache lines available for allocation as LCN in each cache line storage 118 may be limited by a programmable value.

> 
在一个实施例中，缓存行存储 0118-1 和 118-2 中的任何缓存行可被分配为一致性点 (POC) 或本地缓存节点 (LCN)，而不限制分配给 POC 或 LCN 的缓存行的最大数量（最多可达缓存行存储 118 中的物理缓存行数量）。在另一个实施例中，每个缓存行存储 118 中可用于 35 分配为 POC 的缓存行数量可由可编程值限制。类似地，每个缓存行存储 118 中可用于分配为 LCN 的缓存行数量也可由可编程值限制。




More illustrative information will now be set forth regard- 10 ing various optional architectures and features with which the foregoing framework may be implemented, per the desires of the user. It should be strongly noted that the following information is set forth for illustrative purposes and should not be construed as limiting in any manner. Any of the following features may be optionally incorporated with or without the exclusion of other features described.

> 
现将关于10前述框架的更多说明性信息阐述如下，该前述框架可依据用户期望以各种可选架构 (architecture) 和特征 (feature) 来实施。应当着重指出，以下信息出于说明目的而阐述，且不应以任何方式被解释为限制性的。以下任何特征均可选择性地并入，无论是否排除其他所描述的特征。




In an embodiment, other memory regions that are not directly coupled to the sub-system 100 are also cached in the caches 115. Each memory region may be defined by a 0 memory aperture (i.e., range of virtual or physical addresses) and each location within a memory aperture is designated as home memory for a single cache 115 within one of the processors 105. The location is designated as remote memory for caches 115 within other processors 105. There- 55 fore, a cache line storing data for a home memory is designated as a POC and other cache lines in caches 115 for which the location is remote and that also store the data are designated as LCN because the memory is remote. For example, a memory aperture may be defined as home 0 memory for the cache 115-2 and data for the memory aperture is stored in a first cache line in the cache line storage 118-2 designated as POC. A second cache line in the cache line storage 118-1 may also store the data and is designated as LCN for the first cache line.

> 
在一个实施例中，未直接耦合到子系统 (sub-system) 100 的其他存储器区域也被缓存在缓存 (cache) 115 中。每个存储器区域可由一个 0 存储器地址窗口 (memory aperture)（即虚拟地址或物理地址的范围）定义，并且存储器地址窗口内的每个位置被指定为处理器 (processor) 105 之一内的单个缓存 115 的归属存储器 (home memory)。该位置对于其他处理器 105 内的缓存 115 被指定为远端存储器 (remote memory)。因-55此，存储归属存储器数据的缓存行 (cache line) 被指定为一致性点 (POC)，而缓存 115 中、该位置为远端且也存储该数据的其他缓存行因存储器为远端而被指定为本地缓存节点 (LCN)。例如，存储器地址窗口可被定义为缓存 115-2 的归属 0 存储器，并且该存储器地址窗口的数据被存储在被指定为 POC 的缓存行存储 (cache line storage) 118-2 中的第一缓存行中。缓存行存储 118-1 中的第二缓存行也可存储该数据，并被指定为第一缓存行的 LCN。




In an embodiment, a memory aperture is specified for which data is not stored in cache lines designated as LCN and misses in a cache for which the memory is remote are

> 
在一个实施例中，指定了一个存储器地址窗口 (memory aperture)，对于该窗口，数据不存储在指定为本地缓存节点 (LCN) 的缓存行 (cache line) 中，并且对于存储器处于远端 (remote) 的缓存 (cache)，其中的未命中 (miss) 被




5 serviced by the cache associated with the home memory. For example, the initiating cache 115-1 in the processor 105-1 may forward a request accessing an address within an aperture of remote memory to the partner cache 115-2 in the processor 105-2 associated with the home memory over the dedicated connection 135. The partner cache 115-2 then returns the requested data to the initiating cache 115-1 over the dedicated connection 135. In an embodiment, according to the requirements for the memory aperture, the initiating cache 115-1 does not store the data in a cache line. Each memory aperture may be defined to either enable LCN cache lines to store data that is stored in the partner POC cache lines or disable LCN cache lines to store data.

> 
由与归属存储器 (home memory) 相关联的缓存进行服务。例如，处理器 105-1 中的发起缓存 115-1 可经由专用连接 (dedicated connection) 135，将访问远端存储器 (remote memory) 的地址窗口 (aperture) 内的地址的请求转发至与归属存储器相关联的、处理器 105-2 中的伙伴缓存 (partner cache) 115-2。伙伴缓存 115-2 随后经由专用连接 135 将所请求的数据返回给发起缓存 115-1。在一个实施例中，根据对存储器地址窗口 (memory aperture) 的要求，发起缓存 115-1 不将该数据存储在缓存行 (cache line) 中。每个存储器地址窗口可被定义为：要么使能 LCN 缓存行存储存储于伙伴 POC 缓存行中的数据，要么禁用 LCN 缓存行存储数据。




FIG. 1C illustrates a flowchart of a method for coherent caching of data, in accordance with an embodiment. Although method 150 is described in the context of a processing unit, the method 150 may also be performed by a program, custom circuitry, or by a combination of custom circuitry and a program. For example, the method 150 may be executed by a GPU (graphics processing unit), CPU (central processing unit), or any processor including caches coupled to slices of memory and organized into partner sets. Furthermore, persons of ordinary skill in the art will understand that any system that performs method 150 is within the scope and spirit of embodiments of the present invention.

> 
图1C示出了根据一个实施例的对数据进行一致性缓存的方法的流程图。尽管方法150是在处理单元 (processing unit) 的背景下描述的，但方法150也可以由程序、定制电路或者定制电路和程序的组合来执行。例如，方法150可以由GPU (图形处理单元)、CPU (中央处理单元) 或包括耦合到存储器切片并被组织成伙伴集合 (partner set) 的缓存的任何处理器执行。此外，本领域普通技术人员将理解，执行方法150的任何系统都落入本发明实施例的范围和精神内。




At step 155, first data from a first location in the first slice of the memory 120 is stored to a first cache line in the cache 115-1 that is coupled to the first slice of the memory 120. The first cache line is coherent with the first location and the first cache line is designated as a POC. At step 160, second data from a second location in the second slice of the memory 120 is stored to a second cache line in the cache 115-2 that is coupled to the second slice of the memory 120. The second cache line is coherent with the second location and the second cache line is designated as a POC.

> 
在步骤155，来自存储器120的第一分片中的第一位置的第一数据被存储到与存储器120的第一分片耦合的缓存115-1中的第一缓存行 (cache line)。该第一缓存行与第一位置保持一致，并且该第一缓存行被指定为一致性点 (POC)。在步骤160，来自存储器120的第二分片中的第二位置的第二数据被存储到与存储器120的第二分片耦合的缓存115-2中的第二缓存行。该第二缓存行与第二位置保持一致，并且该第二缓存行被指定为一致性点 (POC)。




The first cache 115-1 is directly coupled to the second cache 115-2 through the dedicated connection 135 and is indirectly coupled to the second cache 115-2 through a shared connection (crossbar networks 112 and the HSHUB). At step 165, the first cache line in the first cache 115-1 is written with the second data through the dedicated connection 135. At step 170, the cache state 125 in cache 115-1 for the first cache line is changed from POC to LCN. Specifically, the state information for the first cache line is modified to be invalid (not shared). Furthermore, state information for the first cache line is modified from indicating the first cache line is coherent with the first location to indicate the first cache line is coherent with the second cache line.

> 
第一缓存 (cache) 115-1 通过专用连接 (dedicated connection) 135 直接耦合到第二缓存 115-2，并通过共享连接 (shared connection)（交叉开关网络 (crossbar networks) 112 和 HSHUB）间接耦合到第二缓存 115-2。在步骤 165，第一缓存 115-1 中的第一缓存行 (cache line) 通过专用连接 135 被写入第二数据。在步骤 170，缓存 115-1 中针对第一缓存行的缓存状态 (cache state) 125 从一致性点 (POC) 变为本地缓存节点 (LCN)。具体地，第一缓存行的状态信息 (state information) 被修改为无效（非共享）。此外，第一缓存行的状态信息从指示第一缓存行与第一位置一致，修改为指示第一缓存行与第二缓存行一致。




At step 175, a write request for the second location is received at the first cache 115-1 and third data is written to the first cache line. According to the state information for the first cache line, the first cache line is an LCN cache line. Therefore, the third data will also be written to the second (POC) cache line. At step 180, the first cache 115-1 transmits a write command to the second cache 115-2 through the dedicated connection 135 and the third data is written to the second cache line. The second cache line is a POC cache line and therefore, maintains coherency with the local memory. The write command is executed in the LCN cache. Since the line is already tracked at the POC, there is no additional state tracking required for the LCN cache line.

> 
在步骤175中，在第一缓存115-1处接收到针对第二存储位置的写请求，并将第三数据写入第一缓存行。根据第一缓存行的状态信息 (state information)，第一缓存行是本地缓存节点 (locally cached node, LCN) 缓存行。因此，第三数据也将被写入第二（一致性点 (point of coherence, POC)）缓存行。在步骤180中，第一缓存115-1通过专用连接 (dedicated connection) 135向第二缓存115-2发送写命令，并将第三数据写入第二缓存行。第二缓存行是一致性点 (POC) 缓存行，因此与本地存储器 (local memory) 保持一致。该写命令在LCN缓存中执行。由于该行已在POC处被跟踪，因此LCN缓存行不需要额外的状态跟踪。




At step 185, a write request for the second location is received at the second cache 115-2 and fourth data is written to the second cache line through the dedicated connection 135. According to the state information for the second cache line, the second cache line is a POC cache line. Therefore, at step 190, because the second cache line is shared with at

> 
在步骤 185，针对第二位置的写请求 (write request) 在第二缓存 (cache) 115-2 处被接收，并且第四数据通过专用连接 (dedicated connection) 135 写入第二缓存行 (cache line)。根据第二缓存行的状态信息 (state information)，第二缓存行是一致性点 (point of coherence, POC) 缓存行。因此，在步骤 190，因为第二缓存行与位于




6 least the first cache line, the second cache 115-2 transmits an invalidate command through the dedicated connection 135. LCN cache lines in the partner set that are shared with the second cache line are invalidated and the state for the second cache line is updated to indicate the second cache line is not shared.

> 
第二缓存115-2通过专用连接 (dedicated connection) 135向至少第一缓存行 (first cache line) 发送无效化命令 (invalidate command)。伙伴组 (partner set) 中与第二缓存行共享的LCN缓存行 (LCN cache lines) 被无效化，并且第二缓存行的状态 (state) 被更新为指示该第二缓存行非共享 (not shared)。




In an embodiment, at step 190, the cache interface 130 transmits a invalidate command for the second location over the dedicated connection 135. The invalidate command is 10 received by the partner cache 115-1 and other partner caches 115 (not shown in FIG. 1B), and state information for any LCN cache lines shared with the second cache line is modified to not shared (invalid). When an LCN cache line is not shared, the LCN cache line is deallocated. When the 15 cache state 125 indicates that a POC cache line is not shared with any LCN cache lines in the partner set, then no additional state update is required when the POC cache line is written because the state information for the POC cache line indicates the POC cache line is not shared.

> 
在一个实施例中，在步骤190处，缓存接口 (cache interface) 130经由专用连接 (dedicated connection) 135发送针对第二位置的无效化命令 (invalidate command)。该无效化命令由伙伴缓存 (partner cache) 115-1以及其他伙伴缓存115（未在图1B中示出）接收，并且与第二缓存行共享的任何LCN缓存行的状态信息 (state information) 被修改为非共享（无效）。当LCN缓存行未被共享时，该LCN缓存行被解除分配。当缓存状态 (cache state) 125指示POC缓存行不与伙伴组 (partner set) 中的任何LCN缓存行共享时，则在写入该POC缓存行时不需要额外的状态更新，因为该POC缓存行的状态信息指示该POC缓存行未被共享。




In an embodiment, at step 190, the cache interface 130 in the cache 115-2 transmits a invalidate command for the second location over the dedicated connection 135. The state information for the second cache line may include a count indicating the number of LCN cache lines that are shared 5 with the second cache line. When the invalidate command is received by the partner caches 115 that have LCN cache lines shared with the second cache line, the LCN cache line is invalidated and an acknowledge command is transmitted to the cache 115-2 over the dedicated connection 135. Once a number of acknowledge commands are received by the cache 115-2 that equals the count of LCN cache lines, the state information for the second cache line is updated to not shared. Any LCN cache lines that are invalid may be deallocated in response to a cache miss and reallocated as 35 either a POC or LCN cache line to store data for a different memory location. An invalid cache line cannot be used to service requests.

> 
在一个实施例中，在步骤190，缓存115-2中的缓存接口 (cache interface) 130通过专用连接 (dedicated connection) 135发送针对第二位置的无效化命令 (invalidate command)。第二缓存行的状态信息 (state information) 可以包括一个计数，该计数指示与第二缓存行共享的LCN缓存行的数量。当与第二缓存行共享LCN缓存行的伙伴缓存 (partner cache) 115接收到该无效化命令时，该LCN缓存行被无效化，并且确认命令 (acknowledge command) 通过专用连接135被发送至缓存115-2。一旦缓存115-2接收到的确认命令的数量等于LCN缓存行的计数，第二缓存行的状态信息即被更新为未共享 (not shared)。任何无效的LCN缓存行都可以响应于缓存未命中 (cache miss) 而被解除分配，并被重新分配为POC或LCN缓存行，以存储不同存储器位置的数据。无效的缓存行不能用于服务请求。




In an embodiment, the cache state 125 includes an n-way associative buffer for tracking the shared LCN cache lines. In an embodiment, the storage capacity of the cache state 125 for tracking the shared cache lines is limited and cache lines designated as LCN may be invalidated to effectively evict the LCN cache lines when a predetermined threshold amount of the storage capacity is consumed. In an embodi- 45 ment, one or more least-recently-used (LRU) LCN cache lines are invalidated.

> 
在一个实施例中，缓存状态 (cache state) 125 包括用于跟踪共享的本地缓存节点 (locally cached node, LCN) 缓存行的 n 路组相联缓冲器 (n-way associative buffer)。在一个实施例中，缓存状态 125 用于跟踪共享缓存行的存储容量 (storage capacity) 是有限的，并且当消耗掉预定的阈值量的存储容量时，被指定为 LCN 的缓存行可被无效化 (invalidated)，以有效地驱逐 (evict) 这些 LCN 缓存行。在一个实施例中，一个或多个最近最少使用 (least-recently-used, LRU) 的 LCN 缓存行被无效化。




FIG. 2A illustrates a flowchart of a method for evicting a cache line, in accordance with an embodiment. Although method 200 is described in the context of a processing unit, 50 the method 200 may also be performed by a program, custom circuitry, or by a combination of custom circuitry and a program. For example, the method 200 may be executed by a GPU (graphics processing unit), CPU (central processing unit), or any processor including caches coupled 55 to slices of memory and organized into partner sets. Furthermore, persons of ordinary skill in the art will understand that any system that performs method 200 is within the scope and spirit of embodiments of the present invention.

> 
图2A示出了根据一个实施例的用于驱逐缓存行 (cache line) 的方法的流程图。尽管方法200是在处理单元 (processing unit) 的上下文中描述的，但方法200也可以由程序、定制电路或定制电路与程序的组合来执行。例如，方法200可以由GPU (图形处理单元)、CPU (中央处理单元) 或任何包括耦合到存储器切片并组织成伙伴集合 (partner sets) 的缓存 (cache) 的处理器来执行。此外，本领域普通技术人员将理解，执行方法200的任何系统都落入本发明实施例的范围和精神内。




At step 205, a cache line in a cache storage 118 is selected 0 for eviction. The cache lines in a cache 115 can be evicted due to a variety of reasons such as set /capacity conflicts, cache invalidations, etc. At step 210, the cache 115 determines if the state information stored for the selected cache line indicates that the selected cache line is designated as a POC. If so, then, at step 235, the cache 115 deallocates the selected cache line. The state information for the cache line is unchanged until the cache line is allocated again. Impor-

> 
在步骤205，缓存存储118中的缓存行被选择0以进行驱逐。缓存115中的缓存行可因各种原因而被驱逐，诸如组/容量冲突、缓存无效化等。在步骤210，缓存115确定针对所选缓存行存储的状态信息是否指示所选缓存行被指定为POC。若是，则在步骤235，缓存115解除分配所选缓存行。该缓存行的状态信息保持不变，直到该缓存行被再次分配。重要-




7 tantly, no commands are transmitted by the cache 115 through the dedicated connection 135 , even if the selected cache line is shared with one or more LCN cache lines in partner caches 115. Any LCN cache lines can continue to service read and write requests for the local processing unit.

> 
7可替代地，即使所选的缓存行与伙伴缓存115中的一个或多个LCN缓存行共享，缓存115也不通过专用连接135传输任何命令。任何LCN缓存行均可继续为本地处理单元服务读写请求。




If, at step 210, the cache 115 determines that the state information stored for the selected cache line indicates the selected cache line is not designated as a POC, then the selected cache line is designated as an LCN, and at step 215, the cache 115 transmitted an eviction command through the dedicated connection 135 to the POC cache line. In an embodiment, the eviction command is only transmitted if the dedicated connection 135 is idle (no other commands are being transmitted). At step 220, the state information for the POC cache line is updated from shared to not shared and an acknowledge is transmitted by the cache 115 including the POC cache line to the cache including the selected LCN cache line.

> 
如果，在步骤210，缓存115确定针对所选缓存行存储的状态信息 (state information) 指示该所选缓存行未被指定为一致性点 (POC)，则该所选缓存行被指定为本地缓存节点 (LCN)，并且在步骤215，缓存115通过专用连接 (dedicated connection) 135向POC缓存行发送驱逐命令 (eviction command)。在一个实施例中，仅当专用连接135空闲（没有其他命令正在传输）时才发送该驱逐命令。在步骤220，POC缓存行的状态信息从共享更新为未共享，并且包含该POC缓存行的缓存115向包含所选LCN缓存行的缓存发送确认 (acknowledge)。




At step 225, the cache 115 determines if other cache lines in the partner cache set are shared as LCN cache lines, and, if not, the cache 115 proceeds to step 235. Otherwise, at step 230, the cache 115 transmits an invalidate command through the dedicated connection 135 to the other caches 115 in the partner cache set to invalidate the other LCN cache lines.

> 
在步骤 225，缓存 (cache) 115 判断伙伴缓存组 (partner cache set) 中的其他缓存行 (cache line) 是否被共享为 LCN 缓存行 (LCN cache line)；若否，则缓存 115 进入步骤 235。否则，在步骤 230，缓存 115 通过专用连接 (dedicated connection) 135 向伙伴缓存组中的其他缓存 115 发送无效化命令 (invalidate command)，以使其他 LCN 缓存行无效。




FIG. 2B illustrates flowchart of a method 240 for POC cache line access within a partner cache set for completing a read request, in accordance with an embodiment. Although method 240 is described in the context of a processing unit, the method 240 may also be performed by a program, custom circuitry, or by a combination of custom circuitry and a program. For example, the method 240 may be executed by a GPU (graphics processing unit), CPU (central processing unit), or any processor including caches coupled to slices of memory and organized into partner sets. Furthermore, persons of ordinary skill in the art will understand that any system that performs method 240 is within the scope and spirit of embodiments of the present invention.

> 
图2B示出了根据一个实施例的用于在伙伴缓存组内进行一致性点（POC）缓存行访问以完成读取请求的方法240的流程图。尽管方法240是在处理单元的上下文中描述的，但方法240也可以由程序、定制电路或者定制电路和程序的组合来执行。例如，方法240可以由GPU（图形处理单元）、CPU（中央处理单元）或任何包括耦合到存储器切片并被组织成伙伴组的缓存的处理器来执行。此外，本领域普通技术人员将理解，执行方法240的任何系统都在本发明实施例的范围和精神内。




At step 245, a cache 115 in a partner cache set receives a read request for a location in a local memory slice 120 or within a memory aperture defined as being home memory for a particular cache 115 in the partner cache set. If, at step 250, the cache 115 determines a cache hit occurs, meaning the data stored in the location is also stored in the cache line storage 118 within the cache 115, then at step 290, the data is read from the cache line storage 118 and returned to the requestor. Otherwise, when a cache hit does not occur, there is neither a POC cache line nor an LCN cache line in the cache line storage 118. At step 260, the cache 115 determines if the cache 115 is coupled to the local memory slice 120 and can therefore store the data from the location in a cache line designated as a POC. For example, the cache 115-1 can store data from locations in the local memory slice 120-1 in a cache line designated as a POC and the cache 115-1 cannot store data from locations in the local memory slice 120-2 in a cache line designated as a POC. Instead, the cache 115-1 can store data from locations in the local memory slice 120-2 in a cache line designated as an LCN.

> 
在步骤245中，伙伴缓存组 (partner cache set) 中的缓存 (cache) 115接收针对本地存储器切片 (local memory slice) 120中的某个位置、或针对被定义为该伙伴缓存组中特定缓存115的归属存储器 (home memory) 的存储器地址窗口 (memory aperture) 内的某个位置的读请求。如果在步骤250中，缓存115确定发生缓存命中 (cache hit)，即存储在该位置的数据也存储在缓存115内的缓存行存储 (cache line storage) 118中，则在步骤290中，从缓存行存储118读取该数据并将其返回给请求方 (requestor)。否则，当未发生缓存命中时，缓存行存储118中既不存在POC缓存行，也不存在LCN缓存行。在步骤260中，缓存115确定缓存115是否耦合到本地存储器切片120，并因此能够将来自该位置的数据存储在指定为POC（point of coherence，一致性点）的缓存行中。例如，缓存115-1能够将来自本地存储器切片120-1中的位置的数据存储在指定为POC的缓存行中，而缓存115-1不能将来自本地存储器切片120-2中的位置的数据存储在指定为POC的缓存行中。相反，缓存115-1能够将来自本地存储器切片120-2中的位置的数据存储在指定为LCN（locally cached node，本地缓存节点）的缓存行中。




If the cache 115, can store the data in a cache line designated as a POC, then at step 265, the cache 115 loads the data from the location to a cache line in the cache line storage 118 within the cache 115. The cache 115 may evict a cache line if no cache line is available for allocation to store the data. At step 268, the cache state 125 within the cache 115 is updated to indicate that the cache line is designated as a POC for the location and, at step 290, the cache 115 returns the data to the requestor.

> 
如果缓存115能够将数据存储在被指定为一致性点 (POC) 的缓存行 (cache line) 中，则在步骤265，缓存115将来自该位置的数据加载到缓存115内的缓存行存储118中的一个缓存行中。如果没有可用的缓存行分配给存储该数据，缓存115可驱逐一个缓存行。在步骤268，缓存115内的缓存状态125被更新，以指示该缓存行被指定为该位置的一致性点 (POC)，并且在步骤290，缓存115将数据返回给请求者。




8

If, at step 260, the cache 115, cannot store the data in a cache line designated as a POC, then at step 270, the cache 115 reads data from another cache 115 in the partner cache set that stores the data for the location in a POC cache line. 5 For example, when the requested location storing the data is in the local memory slice 120-2, the cache 115-1 may read the data from the cache 115-2 through the dedicated connection 135. The cache 115-1 may transmit a read request to the cache 115-2 through the dedicated connection 135. If the 10 data is not stored in cache 115-2, a cache miss will occur, and the data can be loaded into a POC cache line by the cache 115-2.

> 
如果在步骤260，缓存115无法将数据存储到被指定为POC（一致性点，point of coherence）的缓存行中，则在步骤270，缓存115从伙伴缓存组（partner cache set）中的另一缓存115读取数据，该另一缓存将针对该位置的数据存储于POC缓存行中。5 例如，当存储所请求数据的位置位于本地存储器片（local memory slice）120-2中时，缓存115-1可经由专用连接（dedicated connection）135从缓存115-2读取数据。缓存115-1可经由专用连接135向缓存115-2发送读取请求。如果该数据未存储于缓存115-2中，则会发生缓存未命中（cache miss），并且该数据可由缓存115-2加载到POC缓存行中。




At step 275, the cache 115 determines if a cache line, designated as an LCN cache line, will be allocated to store 15 the data. In an embodiment, as previously described, a memory aperture may be defined for which data is not stored in cache lines designated as LCN and misses in a cache 115 are read from a POC cache line in another cache 115 in the partner cache set. In other words, memory aperture may be 20 defined for which allocating (LCN) cache lines that are coherent with cache lines in other caches 115 is disabled. For example, the initiating cache 115-1 that received the read request forwards a request accessing the location within the defined memory aperture to the partner cache 115-2 over the 25 dedicated connection 135. The partner cache 115-2 then returns the requested data to the initiating cache 115-1 over the dedicated connection 135. In an embodiment, according to the requirements for the memory aperture, the initiating cache 115-1 does not allocate a cache line designated as an 30 LCN cache line to store the data and proceeds to step 290.

> 
在步骤275，缓存115确定是否将分配指定为LCN缓存行的缓存行来存储数据。在一个实施例中，如前所述，可以定义存储器地址窗口（memory aperture），对于该窗口，数据不存储在被指定为LCN的缓存行中，并且缓存115中的未命中是从伙伴缓存组（partner cache set）中另一缓存115内的POC缓存行读取的。换言之，可以定义这样的存储器地址窗口，即禁止分配与其他缓存115中的缓存行保持一致性的（LCN）缓存行。例如，接收到读请求的发起缓存115-1经由专用连接（dedicated connection）135将访问所定义存储器地址窗口内位置的请求转发至伙伴缓存115-2。然后，伙伴缓存115-2经由专用连接135将所请求的数据返回给发起缓存115-1。在一个实施例中，根据对该存储器地址窗口的要求，发起缓存115-1不分配被指定为LCN缓存行的缓存行来存储数据，并进入步骤290。




If, at step 275, the cache 115 determines that a cache line, designated as an LCN cache line, will be allocated to store the data, then at the step 280 the data read from the POC cache line is stored in a cache line designated as an LCN. If 35 a cache line is not available for allocation as an LCN cache line, the cache 115 may select one or more cache lines for eviction. At step 285, the state information for the cache line is updated to indicate the cache line is designated as an LCN cache line and the cache proceeds to step 290.

> 
如果在步骤275处，缓存115确定将分配一个被指定为LCN缓存行的缓存行来存储数据，则在步骤280处，从POC缓存行读取的数据被存储在被指定为LCN的缓存行中。如果35没有缓存行可供分配为LCN缓存行，则缓存115可以选择一个或多个缓存行进行驱逐。在步骤285处，缓存行的状态信息被更新以指示该缓存行被指定为LCN缓存行，并且缓存前进到步骤290。




The method 240 may be modified for completing a write request, as follows. At step 265, data received with the write request is stored to the POC cache line. At step 270 data received with the write request is stored to the POC cache instead of being read from the POC cache. At step 280, data received with the write request is stored to the cache line and step 290 is omitted.

> 
方法240可被修改以完成写请求，如下所述。在步骤265中，随写请求接收的数据被存储到一致性点 (POC) 缓存行。在步骤270中，随写请求接收的数据被存储到一致性点 (POC) 缓存中，而不是从一致性点 (POC) 缓存中读取。在步骤280中，随写请求接收的数据被存储到缓存行，并且省略步骤290。




In an embodiment, data stored in memory is compressed and compression meta-data is needed before the data can be decompressed and operated on. The cache 115 may store at 50 least a portion of the compression meta-data for the slice of local memory. In an embodiment, the compression meta-data stored for each POC cache line is not shared with any LCN cache lines. Therefore, when a POC cache line stores compressed data, the compressed data is decompressed 55 using the compression meta-data before being stored in an LCN cache line that is shared with the POC cache line. In an embodiment, the compressed data is decompressed before being transmitted from a POC cache line to another cache 115 in a partner cache set. In an embodiment, LCN 60 cache lines store uncompressed data.

> 
在一个实施例中，存储器中存储的数据被压缩，并且在数据能够被解压缩和操作之前需要压缩元数据。缓存115可以存储用于本地存储器切片的压缩元数据的至少一部分。在一个实施例中，为每个POC缓存行存储的压缩元数据不与任何LCN缓存行共享。因此，当POC缓存行存储压缩数据时，压缩数据在被存储到与POC缓存行共享的LCN缓存行中之前，使用压缩元数据进行解压缩。在一个实施例中，压缩数据在从POC缓存行传输到伙伴缓存组中的另一个缓存115之前被解压缩。在一个实施例中，LCN缓存行存储未压缩数据。




Organizing the caches 115 into partner cache sets forms a distributed cache, where the caches 115 in each partner set are coupled to each other through the dedicated connection 135. Each cache line within a cache 115 may be configured 65 as a POC for a local memory slice 120 or as an LCN for a remote memory (a local memory slice 120 coupled to another cache 115 in the partner cache set). In an embodi-

> 
将缓存115组织成伙伴缓存组 (partner cache sets) 以形成分布式缓存 (distributed cache)，其中每个伙伴组中的缓存115通过专用连接 (dedicated connection) 135彼此耦合。缓存115内的每个缓存行 (cache line) 可被配置65为本地存储器切片120的一致性点 (POC)，或配置为针对远端存储器的本地缓存节点 (LCN)（远端存储器即耦合到伙伴缓存组中另一缓存115的本地存储器切片120）。在一个实施-




9 ment, each cache line within a cache 115 may be configured as a POC for a memory aperture. Transmitting data over the dedicated connections 135 reduces congestion on the crossbar network 112 allowing the number of processing units 110 in each processor 105 to be increased and allowing the number of processors 105 in the sub-system 100 to be increased, thereby increasing performance. The dedicated connections 135 also improves floorplan flexibility by allowing the caches 115 to be located further from the crossbar network 112 in cache processor 105.

> 
9 ment，缓存115内的每个缓存行可被配置为用于存储器地址窗口的一致性点 (POC)。通过专用连接135传输数据可减轻交叉开关网络112上的拥塞，允许增加每个处理器105中处理单元110的数量，并允许增加子系统100中处理器105的数量，从而提高性能。专用连接135还通过允许缓存115位于处理器105中距交叉开关网络112更远的位置，提高了布局规划灵活性。




## Parallel Processing Architecture

FIG. 3 illustrates a parallel processing unit (PPU) 300, in accordance with an embodiment. In an embodiment, the PPU 300 is a multi-threaded processor that is implemented on one or more integrated circuit devices. The PPU 300 is a latency hiding architecture designed to process many threads in parallel. A thread (i.e., a thread of execution) is an instantiation of a set of instructions configured to be executed by the PPU 300. In an embodiment, the PPU 300 is a graphics processing unit (GPU) configured to implement a graphics rendering pipeline for processing three-dimensional (3D) graphics data in order to generate two-dimensional (2D) image data for display on a display device such as a liquid crystal display (LCD) device. In other embodiments, the PPU 300 may be utilized for performing general-purpose computations. While one exemplary parallel processor is provided herein for illustrative purposes, it should be strongly noted that such processor is set forth for illustrative purposes only, and that any processor may be employed to supplement and/or substitute for the same.

> 
图3示出了根据一个实施例的并行处理单元(PPU)300。在一个实施例中，PPU 300是在一个或多个集成电路设备上实现的多线程处理器。PPU 300是一种延迟隐藏架构，设计用于并行处理许多线程。线程(即执行线程)是被配置为由PPU 300执行的一组指令的实例化。在一个实施例中，PPU 300是图形处理单元(GPU)，其被配置为实现图形渲染流水线，用于处理三维(3D)图形数据，以生成用于在诸如液晶显示器(LCD)设备的显示设备上显示的二维(2D)图像数据。在其他实施例中，PPU 300可用于执行通用计算。虽然本文中提供了一种示例性并行处理器用于说明目的，但应当强烈注意，这种处理器仅出于说明目的而给出，并且可以采用任何处理器来补充和/或替代该处理器。




One or more PPUs 300 may be configured to accelerate thousands of High Performance Computing (HPC), data center, and machine learning applications. The PPU 300 may be configured to accelerate numerous deep learning systems and applications including autonomous vehicle platforms, deep learning, high-accuracy speech, image, and text recognition systems, intelligent video analytics, molecular simulations, drug discovery, disease diagnosis, weather forecasting, big data analytics, astronomy, molecular dynamics simulation, financial modeling, robotics, factory automation, real-time language translation, online search optimizations, and personalized user recommendations, and the like.

> 
一个或多个PPU 300可被配置为加速数千种高性能计算 (HPC)、数据中心和机器学习应用。PPU 300可被配置为加速众多深度学习系统和应用，包括自动驾驶车辆平台、深度学习、高精度语音、图像和文本识别系统、智能视频分析、分子模拟、药物发现、疾病诊断、天气预报、大数据分析、天文学、分子动力学模拟、金融建模、机器人技术、工厂自动化、实时语言翻译、在线搜索优化和个性化用户推荐等。




As shown in FIG. 3, the PPU 300 includes an Input/ Output (I/O) unit 305, a front end unit 315, a scheduler unit 320, a work distribution unit 325, a hub 330, a crossbar (XBar) 370, one or more general processing clusters (GPCs) 350, and one or more partition units 380. The PPU 300 may be connected to a host processor or other PPUs 300 via one or more high-speed NVLink 310 interconnect. The PPU 300 may be connected to a host processor or other peripheral devices via an interconnect 302. The PPU 300 may also be connected to a local memory comprising a number of memory devices 304. In an embodiment, the local memory may comprise a number of dynamic random access memory (DRAM) devices. The DRAM devices may be configured as a high-bandwidth memory (HBM) subsystem, with multiple DRAM dies stacked within each device.

> 
如图3所示，PPU 300包括输入/输出 (I/O) 单元305、前端单元315、调度器单元320、工作分配单元325、集线器330、交叉开关 (XBar) 370、一个或多个通用处理集群 (GPC) 350，以及一个或多个分区单元380。PPU 300可经由一个或多个高速NVLink 310互连连接到主机处理器或其他PPU 300。PPU 300可经由互连302连接到主机处理器或其他外围设备。PPU 300还可连接到包括多个存储器件304的本地存储器。在一个实施例中，本地存储器可包括多个动态随机存取存储器 (DRAM) 器件。所述DRAM器件可配置为高带宽存储器 (HBM) 子系统，其中多个DRAM裸片堆叠在每个器件内。




The NVLink 310 interconnect enables systems to scale and include one or more PPUs 300 combined with one or more CPUs, supports cache coherence between the PPUs 300 and CPUs, and CPU mastering. Data and/or commands may be transmitted by the NVLink 310 through the hub 330 to/from other units of the PPU 300 such as one or more copy engines, a video encoder, a video decoder, a power man-

> 
NVLink 310互连 (NVLink 310 interconnect) 使系统能够扩展，并包括与一个或多个CPU组合的一个或多个PPU 300，支持PPU 300与CPU之间的缓存一致性 (cache coherence) 以及CPU主控 (CPU mastering)。数据和/或命令可由NVLink 310通过集线器330 (hub 330) 传输至PPU 300的其他单元/从PPU 300的其他单元传输，所述其他单元例如一个或多个复制引擎 (copy engines)、视频编码器 (video encoder)、视频解码器 (video decoder)、电源管-




10 agement unit, etc. (not explicitly shown). The NVLink 310 is described in more detail in conjunction with FIG. 5B.

> 
10 agement单元等（未明确示出）。NVLink 310结合图5B进行更详细描述。




The I/O unit 305 is configured to transmit and receive communications (i.e., commands, data, etc.) from a host processor (not shown) over the interconnect 302. The I/O unit 305 may communicate with the host processor directly via the interconnect 302 or through one or more intermediate devices such as a memory bridge. In an embodiment, the I/O unit 305 may communicate with one or more other proces- 10 sors, such as one or more the PPUs 300 via the interconnect 302. In an embodiment, the I/O unit 305 implements a Peripheral Component Interconnect Express (PCIe) interface for communications over a PCIe bus and the interconnect 302 is a PCIe bus. In alternative embodiments, the I/O 15 unit 305 may implement other types of well-known interfaces for communicating with external devices.

> 
I/O单元(305)被配置为通过互连(302)从主机处理器(未示出)发送和接收通信(即命令、数据等)。I/O单元(305)可以直接经由互连(302)与主机处理器通信，或者通过诸如存储器桥的一个或多个中间设备与主机处理器通信。在一个实施例中，I/O单元(305)可以经由互连(302)与一个或多个其他处理器(诸如一个或多个PPU(300))通信。在一个实施例中，I/O单元(305)实现用于经由PCIe总线进行通信的外围组件互连快速(PCIe)接口，并且互连(302)是PCIe总线。在替代实施例中，I/O单元(305)可以实现用于与外部设备通信的其他类型的众所周知接口。




The I/O unit 305 decodes packets received via the interconnect 302. In an embodiment, the packets represent commands configured to cause the PPU 300 to perform various 20 operations. The I/O unit 305 transmits the decoded commands to various other units of the PPU 300 as the commands may specify. For example, some commands may be transmitted to the front end unit 315. Other commands may be transmitted to the hub 330 or other units of the PPU 300 5 such as one or more copy engines, a video encoder, a video decoder, a power management unit, etc. (not explicitly shown). In other words, the I/O unit 305 is configured to route communications between and among the various logical units of the PPU 300.

> 
I/O单元305对经由互连302接收的分组 (packet) 进行解码。在一个实施例中，分组表示被配置为促使PPU 300执行各种操作的命令。I/O单元305根据命令可能指定的内容，将解码后的命令发送到PPU 300的各种其他单元。例如，一些命令可被发送至前端单元315。其他命令可被发送至中枢330或PPU 300的其他单元，诸如一个或多个复制引擎、视频编码器、视频解码器、电源管理单元等 (未明确示出)。换言之，I/O单元305被配置为在PPU 300的各个逻辑单元之间及之中路由通信。




In an embodiment, a program executed by the host processor encodes a command stream in a buffer that provides workloads to the PPU 300 for processing. A workload may comprise several instructions and data to be processed by those instructions. The buffer is a region in a memory that 35 is accessible (i.e., read/write) by both the host processor and the PPU 300. For example, the I/O unit 305 may be configured to access the buffer in a system memory connected to the interconnect 302 via memory requests transmitted over the interconnect 302. In an embodiment, the host processor writes the command stream to the buffer and then transmits a pointer to the start of the command stream to the PPU 300. The front end unit 315 receives pointers to one or more command streams. The front end unit 315 manages the one or more streams, reading commands from the streams 45 and forwarding commands to the various units of the PPU 300.

> 
在一个实施例中，由主机处理器 (host processor) 执行的程序在缓冲区 (buffer) 中编码命令流 (command stream)，该缓冲区向 PPU 300 提供要处理的工作负载 (workload)。一个工作负载可包括若干指令 (instruction) 以及由这些指令处理的数据。该缓冲区是存储器 (memory) 中的一个区域，该区域 35 可由主机处理器和 PPU 300 二者访问（即读/写）。例如，输入/输出单元 (I/O unit) 305 可被配置为经由在互连 (interconnect) 302 上传输的存储器请求 (memory requests) 访问连接到互连 302 的系统存储器 (system memory) 中的缓冲区。在一个实施例中，主机处理器将命令流写入缓冲区，然后向 PPU 300 传输指向命令流起始处的指针 (pointer)。前端单元 (front end unit) 315 接收指向一个或多个命令流的指针。前端单元 315 管理该一个或多个流 (stream)，从流 45 中读取命令并将命令转发至 PPU 300 的各个单元。




The front end unit 315 is coupled to a scheduler unit 320 that configures the various GPCs 350 to process tasks defined by the one or more streams. The scheduler unit 320 50 is configured to track state information related to the various tasks managed by the scheduler unit 320. The state may indicate which GPC 350 a task is assigned to, whether the task is active or inactive, a priority level associated with the task, and so forth. The scheduler unit 320 manages the 55 execution of a plurality of tasks on the one or more GPCs 350.

> 
前端单元 (front end unit) 315 耦合至调度器单元 (scheduler unit) 320，该调度器单元配置各个 GPC 350 以处理由一个或多个流 (stream) 定义的任务。调度器单元 320 50 被配置为跟踪与调度器单元 320 所管理的各种任务相关的状态信息 (state information)。该状态可指示任务被分配给哪个 GPC 350、任务是活动还是非活动、与任务相关联的优先级 (priority level) 等。调度器单元 320 管理着一个或多个 GPC 350 上多个任务的 55 执行。




The scheduler unit 320 is coupled to a work distribution unit 325 that is configured to dispatch tasks for execution on the GPCs 350. The work distribution unit 325 may track a 60 number of scheduled tasks received from the scheduler unit 320. In an embodiment, the work distribution unit 325 manages a pending task pool and an active task pool for each of the GPCs 350. The pending task pool may comprise a number of slots (e.g., 32 slots) that contain tasks assigned to 65 be processed by a particular GPC 350. The active task pool may comprise a number of slots (e.g., 4 slots) for tasks that are actively being processed by the GPCs 350. As a GPC 350

> 
调度器单元 (scheduler unit) 320耦合到工作分配单元 (work distribution unit) 325，后者配置为分派任务以在图形/通用处理集群 (GPC) 350上执行。工作分配单元325可跟踪从调度器单元320接收到的已调度任务的数量（60）。在一个实施例中，工作分配单元325为每个GPC 350管理待处理任务池 (pending task pool) 和活动任务池 (active task pool)。待处理任务池可包括多个槽位 (slot)（例如32个槽位），这些槽位包含被分配以由特定GPC 350处理的任务（65）。活动任务池可包括多个槽位（例如4个槽位），用于正由GPC 350积极处理的任务。当GPC 350




11 finishes the execution of a task, that task is evicted from the active task pool for the GPC 350 and one of the other tasks from the pending task pool is selected and scheduled for execution on the GPC 350. If an active task has been idle on the GPC 350, such as while waiting for a data dependency to be resolved, then the active task may be evicted from the GPC 350 and returned to the pending task pool while another task in the pending task pool is selected and scheduled for execution on the GPC 350.

> 
当11完成任务执行后，该任务被从GPC 350的活动任务池 (active task pool) 中驱逐 (evict)，同时从待处理任务池 (pending task pool) 中选择另一个任务并调度 (schedule) 到GPC 350上执行。如果某个活动任务在GPC 350上处于空闲状态，例如在等待数据依赖 (data dependency) 得到解决，则该活动任务可以从GPC 350中被驱逐并返回待处理任务池，而待处理任务池中的另一个任务则被选择并调度到GPC 350上执行。




The work distribution unit 325 communicates with the one or more GPCs 350 via XBar 370. The XBar 370 is an interconnect network that couples many of the units of the PPU 300 to other units of the PPU 300. For example, the XBar 370 may be configured to couple the work distribution unit 325 to a particular GPC 350. Although not shown explicitly, one or more other units of the PPU 300 may also be connected to the XBar 370 via the hub 330.

> 
工作分配单元 (work distribution unit) 325 经由 XBar 370 与一个或多个 GPC 350 通信。XBar 370 是一种互连网络 (interconnect network)，用于将 PPU 300 的许多单元耦合至 PPU 300 的其他单元。例如，XBar 370 可被配置为将工作分配单元 325 耦合至特定的 GPC 350。尽管未明确示出，PPU 300 的一个或多个其他单元也可经由集线器 (hub) 330 连接至 XBar 370。




The tasks are managed by the scheduler unit 320 and dispatched to a GPC 350 by the work distribution unit 325. The GPC 350 is configured to process the task and generate results. The results may be consumed by other tasks within the GPC 350, routed to a different GPC 350 via the XBar 370 , or stored in the memory 304 . The results can be written to the memory 304 via the partition units 380 , which implement a memory interface for reading and writing data to/from the memory 304. The results can be transmitted to another PPU 300 or CPU via the NVLink 310. In an embodiment, the PPU 300 includes a number U of partition units 380 that is equal to the number of separate and distinct memory devices 304 coupled to the PPU 300. A partition unit 380 will be described in more detail below in conjunction with FIG. 4B.

> 
任务由调度器单元 (scheduler unit) 320 管理，并由工作分配单元 (work distribution unit) 325 分派到 GPC 350。GPC 350 被配置为处理该任务并生成结果。结果可由 GPC 350 内的其他任务消费，经由交叉开关 (XBar) 370 路由到不同的 GPC 350，或存储在存储器 (memory) 304 中。结果可经由分区单元 (partition unit) 380 写入存储器 304，这些分区单元实现用于向存储器 304 读取和写入数据的存储器接口 (memory interface)。结果可经由 NVLink 310 传输到另一 PPU 300 或 CPU。在一个实施例中，PPU 300 包括 U 个分区单元 380，其等于耦合到 PPU 300 的独立且不同的存储器设备 (memory device) 304 的数量。分区单元 380 将结合图4B在下文更详细地描述。




In an embodiment, a host processor executes a driver kernel that implements an application programming interface (API) that enables one or more applications executing on the host processor to schedule operations for execution on the PPU 300. In an embodiment, multiple compute applications are simultaneously executed by the PPU 300 and the PPU 300 provides isolation, quality of service (QoS), and independent address spaces for the multiple compute applications. An application may generate instructions (i.e., API calls) that cause the driver kernel to generate one or more tasks for execution by the PPU 300. The driver kernel outputs tasks to one or more streams being processed by the PPU 300. Each task may comprise one or more groups of related threads, referred to herein as a warp. In an embodiment, a warp comprises 32 related threads that may be executed in parallel. Cooperating threads may refer to a plurality of threads including instructions to perform the task and that may exchange data through shared memory. Threads and cooperating threads are described in more detail in conjunction with FIG. 5A.

> 
在一个实施例中，宿主处理器 (host processor) 执行驱动程序内核 (driver kernel)，该驱动程序内核实现应用程序编程接口 (API)，使得在宿主处理器上执行的一个或多个应用能够调度操作以供 PPU 300 执行。在一个实施例中，多个计算应用 (compute application) 由 PPU 300 同时执行，并且 PPU 300 为多个计算应用提供隔离、服务质量 (QoS) 和独立地址空间 (independent address space)。应用可生成指令（即 API 调用），使驱动程序内核生成一个或多个任务以供 PPU 300 执行。驱动程序内核将任务输出到正由 PPU 300 处理的一个或多个流 (stream)。每个任务可包括一组或多组相关线程 (related thread)，本文称为线程束 (warp)。在一个实施例中，一个线程束包括 32 个可并行执行的相关线程。协作线程 (cooperating thread) 可指多个线程，其包括用于执行该任务的指令，并且可通过共享存储器 (shared memory) 交换数据。线程和协作线程结合图 5A 更详细地描述。




FIG. 4A illustrates a GPC 350 of the PPU 300 of FIG. 3, in accordance with an embodiment. As shown in FIG. 4A, each GPC 350 includes a number of hardware units for processing tasks. In an embodiment, each GPC 350 includes a pipeline manager 410, a pre-raster operations unit (PROP) 415, a raster engine 425, a work distribution crossbar (WDX) 480, a memory management unit (MMU) 490, and one or more Data Processing Clusters (DPCs) 420. It will be appreciated that the GPC 350 of FIG. 4A may include other hardware units in lieu of or in addition to the units shown in FIG. 4A.

> 
图4A示出了根据一个实施例的图3的PPU 300的GPC 350。如图4A所示，每个GPC 350包括多个用于处理任务的硬件单元。在一个实施例中，每个GPC 350包括管线管理器 (pipeline manager) 410、预光栅操作单元 (pre-raster operations unit, PROP) 415、光栅引擎 (raster engine) 425、工作分配交叉开关 (work distribution crossbar, WDX) 480、存储器管理单元 (memory management unit, MMU) 490，以及一个或多个数据处理簇 (Data Processing Clusters, DPC) 420。应当理解，图4A的GPC 350可以包括代替图4A所示单元或除其之外的其他硬件单元。




In an embodiment, the operation of the GPC 350 is controlled by the pipeline manager 410. The pipeline manager 410 manages the configuration of the one or more DPCs 420 for processing tasks allocated to the GPC 350. In an

> 
在一种实施例中，GPC 350的操作由流水线管理器 (pipeline manager) 410控制。流水线管理器 (pipeline manager) 410管理一个或多个DPC 420的配置，以处理分配给GPC 350的任务。在一种




12 embodiment, the pipeline manager 410 may configure at least one of the one or more DPCs 420 to implement at least a portion of a graphics rendering pipeline. For example, a DPC 420 may be configured to execute a vertex shader program on the programmable streaming multiprocessor (SM) 440. The pipeline manager 410 may also be configured to route packets received from the work distribution unit 325 to the appropriate logical units within the GPC 350. For example, some packets may be routed to fixed function 10 hardware units in the PROP 415 and/or raster engine 425 while other packets may be routed to the DPCs 420 for processing by the primitive engine 435 or the SM 440. In an embodiment, the pipeline manager 410 may configure at least one of the one or more DPCs 420 to implement a neural 15 network model and/or a computing pipeline.

> 
12 在实施例中，管线管理器 (pipeline manager) 410 可配置一个或多个 DPC 420 中的至少一个，以实现图形渲染管线 (graphics rendering pipeline) 的至少一部分。例如，DPC 420 可被配置为在可编程流式多处理器 (streaming multiprocessor, SM) 440 上执行顶点着色器程序 (vertex shader program)。管线管理器 410 还可被配置为将接收自工作分发单元 (work distribution unit) 325 的分组 (packet) 路由至 GPC 350 内适当的逻辑单元 (logical unit)。例如，一些分组可被路由至 PROP 415 和/或光栅引擎 (raster engine) 425 中的固定功能 10 硬件单元 (fixed function hardware unit)，而其他分组可被路由至 DPC 420，以由图元引擎 (primitive engine) 435 或 SM 440 处理。在实施例中，管线管理器 410 可配置一个或多个 DPC 420 中的至少一个，以实现神经 15 网络模型 (neural network model) 和/或计算管线 (computing pipeline)。




The PROP unit 415 is configured to route data generated by the raster engine 425 and the DPCs 420 to a Raster Operations (ROP) unit, described in more detail in conjunction with FIG. 4B. The PROP unit 415 may also be config- 20 ured to perform optimizations for color blending, organize pixel data, perform address translations, and the like.

> 
PROP单元 (PROP unit) 415被配置为将由光栅引擎 (raster engine) 425和DPC 420生成的数据路由至光栅操作 (Raster Operations, ROP) 单元，该单元将结合图4B进行更详细的描述。PROP单元 (PROP unit) 415还可被配置为执行颜色混合 (color blending) 优化、组织像素数据 (pixel data)、执行地址转换 (address translation) 等。




The raster engine 425 includes a number of fixed function hardware units configured to perform various raster operations. In an embodiment, the raster engine 425 includes a 25 setup engine, a coarse raster engine, a culling engine, a clipping engine, a fine raster engine, and a tile coalescing engine. The setup engine receives transformed vertices and generates plane equations associated with the geometric primitive defined by the vertices. The plane equations are 30 transmitted to the coarse raster engine to generate coverage information (e.g., an x, y coverage mask for a tile) for the primitive. The output of the coarse raster engine is transmitted to the culling engine where fragments associated with the primitive that fail a z-test are culled, and transmitted to 35 a clipping engine where fragments lying outside a viewing frustum are clipped. Those fragments that survive clipping and culling may be passed to the fine raster engine to generate attributes for the pixel fragments based on the plane equations generated by the setup engine. The output of the 0 raster engine 425 comprises fragments to be processed, for example, by a fragment shader implemented within a DPC 420.

> 
光栅引擎 (raster engine) 425 包括多个固定功能硬件单元，这些单元被配置为执行各种光栅操作 (raster operations)。在一个实施例中，光栅引擎 425 包括设置引擎 (setup engine) 25、粗光栅引擎 (coarse raster engine)、剔除引擎 (culling engine)、裁剪引擎 (clipping engine)、精细光栅引擎 (fine raster engine) 以及瓦片合并引擎 (tile coalescing engine)。设置引擎接收变换后的顶点 (transformed vertices)，并生成与由这些顶点定义的几何图元 (geometric primitive) 相关联的平面方程 (plane equations)。所述平面方程被传输至粗光栅引擎 30，以生成针对该图元的覆盖信息 (coverage information)（例如，针对一个瓦片 (tile) 的 x、y 覆盖掩码 (coverage mask)）。粗光栅引擎的输出被传输至剔除引擎，在其中与未通过 z 测试 (z-test) 的图元相关联的片元 (fragment) 被剔除；并且被传输至裁剪引擎 35，在其中位于视锥体 (viewing frustum) 之外的片元被裁剪。那些经过裁剪和剔除后存留的片元可被传递至精细光栅引擎，以基于由设置引擎生成的平面方程来生成像素片元 (pixel fragments) 的属性 (attributes)。光栅引擎 425 的输出 0 包括待处理的片元，例如由在 DPC 420 内实现的片元着色器 (fragment shader) 进行处理。




Each DPC 420 included in the GPC 350 includes an M-Pipe Controller (MPC) 430, a primitive engine 435, and one or more SMs 440. The MPC 430 controls the operation of the DPC 420, routing packets received from the pipeline manager 410 to the appropriate units in the DPC 420. For example, packets associated with a vertex may be routed to the primitive engine 435 , which is configured to fetch vertex 0 attributes associated with the vertex from the memory 304. In contrast, packets associated with a shader program may be transmitted to the SM 440.

> 
包含在GPC 350中的每个DPC 420包括M管线控制器(M-Pipe Controller, MPC) 430、图元引擎(primitive engine) 435以及一个或多个流式多处理器(SM) 440。MPC 430控制DPC 420的操作，将从流水线管理器(pipeline manager) 410接收的分组(packet)路由到DPC 420中相应的单元。例如，与顶点(vertex)相关联的分组可以被路由到图元引擎435，该图元引擎被配置为从存储器304获取与该顶点相关联的顶点属性(vertex attributes)。相比之下，与着色器程序(shader program)相关联的分组可以被传输到SM 440。




The SM 440 comprises a programmable streaming processor that is configured to process tasks represented by a 55 number of threads. Each SM 440 is multi-threaded and configured to execute a plurality of threads (e.g., 32 threads) from a particular group of threads concurrently. In an embodiment, the SM 440 implements a SIMD (Single-Instruction, Multiple-Data) architecture where each thread in a group of threads (i.e., a warp) is configured to process a different set of data based on the same set of instructions. All threads in the group of threads execute the same instructions. In another embodiment, the SM 440 implements a SIMT (Single-Instruction, Multiple Thread) architecture 5 where each thread in a group of threads is configured to process a different set of data based on the same set of instructions, but where individual threads in the group of

> 
SM 440 (流式多处理器) 包括可编程的流式处理器，该处理器被配置为处理由 55 个线程表示的任务。每个 SM 440 都是多线程的，并被配置为并发执行来自特定线程组中的多个线程（例如 32 个线程）。在一个实施例中，SM 440 实现 SIMD（单指令多数据）架构，其中线程组（即线程束 (warp)）中的每个线程被配置为基于同一组指令处理不同的数据集。该线程组中的所有线程执行相同的指令。在另一个实施例中，SM 440 实现 SIMT（单指令多线程）架构 5，其中线程组中的每个线程被配置为基于同一组指令处理不同的数据集，但该线程组中的各个线程……




13 threads are allowed to diverge during execution. In an embodiment, a program counter, call stack, and execution state is maintained for each warp, enabling concurrency between warps and serial execution within warps when threads within the warp diverge. In another embodiment, a program counter, call stack, and execution state is maintained for each individual thread, enabling equal concurrency between all threads, within and between warps. When execution state is maintained for each individual thread, threads executing the same instructions may be converged and executed in parallel for maximum efficiency. The SM 440 will be described in more detail below in conjunction with FIG. 5A.

> 
13个线程 (thread) 在执行期间允许发散 (diverge)。在一个实施例中，为每个线程束 (warp) 维护程序计数器 (program counter)、调用栈 (call stack) 和执行状态 (execution state)，使得线程束之间能够并发，并且当线程束内的线程发散时，线程束内能够串行执行。在另一个实施例中，为每个单独线程维护程序计数器、调用栈和执行状态，使得所有线程之间（包括线程束内和线程束之间）具有同等的并发性。当为每个单独线程维护执行状态时，执行相同指令的线程可以被汇聚 (converge) 并并行执行，以实现最大效率。SM 440将在下文结合图5A进行更详细的描述。




The MMU 490 provides an interface between the GPC 350 and the partition unit 380. The MMU 490 may provide translation of virtual addresses into physical addresses, memory protection, and arbitration of memory requests. In an embodiment, the MMU 490 provides one or more translation lookaside buffers (TLBs) for performing translation of virtual addresses into physical addresses in the memory 304.

> 
MMU 490在GPC 350与分区单元(partition unit)380之间提供接口。MMU 490可以提供虚拟地址到物理地址的转换、存储器保护以及存储器请求的仲裁。在一个实施例中，MMU 490提供一个或多个转换后备缓冲区(TLB)，用于执行存储器304中虚拟地址到物理地址的转换。




FIG. 4B illustrates a memory partition unit 380 of the PPU 300 of FIG. 3, in accordance with an embodiment. As shown in FIG. 4B, the memory partition unit 380 includes a Raster Operations (ROP) unit 450, a level two (L2) cache 460, and a memory interface 470. The memory interface 470 is coupled to the memory 304. Memory interface 470 may implement 32, 64, 128, 1024-bit data buses, or the like, for high-speed data transfer. In an embodiment, the PPU 300 incorporates U memory interfaces 470, one memory interface 470 per pair of partition units 380, where each pair of partition units 380 is connected to a corresponding memory device 304. For example, PPU 300 may be connected to up to Y memory devices 304, such as high bandwidth memory stacks or graphics double-data-rate, version 5, synchronous dynamic random access memory, or other types of persistent storage.

> 
图4B示出了根据一个实施例的图3的PPU 300的存储器分区单元 (memory partition unit) 380。如图4B所示，存储器分区单元380包括光栅操作 (Raster Operations, ROP) 单元450、二级 (L2) 缓存460和存储器接口 (memory interface) 470。存储器接口470耦合到存储器304。存储器接口470可以实现32位、64位、128位、1024位数据总线等，用于高速数据传输。在一个实施例中，PPU 300包含U个存储器接口470，每对分区单元380对应一个存储器接口470，其中每对分区单元380连接到对应的存储器设备304。例如，PPU 300可以连接到多达Y个存储器设备304，诸如高带宽存储器堆栈或图形双倍数据速率第5版同步动态随机存取存储器，或其他类型的持久性存储。




In an embodiment, the memory interface 470 implements an HBM2 memory interface and Y equals half U. In an embodiment, the HBM2 memory stacks are located on the same physical package as the PPU 300, providing substantial power and area savings compared with conventional GDDR5 SDRAM systems. In an embodiment, each HBM2 stack includes four memory dies and Y equals 4, with HBM2 stack including two 128-bit channels per die for a total of 8 channels and a data bus width of 1024 bits.

> 
在一个实施例中，存储器接口470实现HBM2存储器接口，且Y等于U的一半。在一个实施例中，HBM2存储器堆叠位于与PPU 300相同的物理封装上，与传统的GDDR5 SDRAM系统相比，提供了显著的功耗和面积节省。在一个实施例中，每个HBM2堆叠包括四个存储器裸片，且Y等于4，其中HBM2堆叠包括每个裸片两个128位通道，总共8个通道，数据总线宽度为1024位。




In an embodiment, the memory 304 supports Single-Error Correcting Double-Error Detecting (SECDED) Error Correction Code (ECC) to protect data. ECC provides higher reliability for compute applications that are sensitive to data corruption. Reliability is especially important in large-scale cluster computing environments where PPUs 300 process very large datasets and/or run applications for extended periods.

> 
在一个实施例中，存储器 304 支持单错纠正双错检测 (SECDED) 纠错码 (ECC) 以保护数据。ECC 为对数据损坏敏感的计算应用提供更高的可靠性。在大规模集群计算环境中，PPU 300 处理非常大的数据集和/或长时间运行应用程序，可靠性尤为重要。




In an embodiment, the PPU 300 implements a multi-level memory hierarchy. In an embodiment, the memory partition unit 380 supports a unified memory to provide a single unified virtual address space for CPU and PPU 300 memory, enabling data sharing between virtual memory systems. In an embodiment the frequency of accesses by a PPU 300 to memory located on other processors is traced to ensure that memory pages are moved to the physical memory of the PPU 300 that is accessing the pages more frequently. In an embodiment, the NVLink 310 supports address translation services allowing the PPU 300 to directly access a CPU's page tables and providing full access to CPU memory by the PPU 300.

> 
在一个实施例中，PPU 300实现多级存储器层级。在一个实施例中，存储器分区单元380支持统一存储器以提供用于CPU和PPU 300存储器的单个统一虚拟地址空间，从而支持虚拟存储器系统之间的数据共享。在一个实施例中，追踪PPU 300对位于其他处理器上的存储器的访问频率，以确保将存储器页面移动到更频繁地访问这些页面的PPU 300的物理存储器。在一个实施例中，NVLink 310支持地址转换服务，允许PPU 300直接访问CPU的页表并且由PPU 300提供对CPU存储器的完全访问。




14

In an embodiment, copy engines transfer data between multiple PPUs 300 or between PPUs 300 and CPUs. The copy engines can generate page faults for addresses that are not mapped into the page tables. The memory partition unit 380 can then service the page faults, mapping the addresses into the page table, after which the copy engine can perform the transfer. In a conventional system, memory is pinned (i.e., non-pageable) for multiple copy engine operations between multiple processors, substantially reducing the 10 available memory. With hardware page faulting, addresses can be passed to the copy engines without worrying if the memory pages are resident, and the copy process is transparent.

> 
在一个实施例中，复制引擎在多个PPU 300之间或PPU 300与CPU之间传输数据。复制引擎可以为未映射到页表中的地址生成页错误。然后，存储器分区单元380可以服务于这些页错误，将地址映射到页表中，之后复制引擎可以执行传输。在常规系统中，对于多个处理器之间的多次复制引擎操作，存储器是锁页的（即不可分页的），这大幅减少了可用存储器。借助硬件页错误处理，可以将地址传递给复制引擎，而无需担心存储器页面是否驻留，并且复制过程是透明的。




Data from the memory 304 or other system memory may 15 be fetched by the memory partition unit380and stored in the L2 cache 460, which is located on-chip and is shared between the various GPCs 350. As shown, each memory partition unit 380 includes a portion of the L2 cache 460 associated with a corresponding memory device 304. Lower 20 level caches may then be implemented in various units within the GPCs 350. For example, each of the SMs 440 may implement a level one (L1) cache. The L1 cache is private memory that is dedicated to a particular SM 440. Data from the L2 cache 460 may be fetched and stored in 5 each of the L1 caches for processing in the functional units of the SMs 440. The L2 cache 460 is coupled to the memory interface 470 and the XBar 370. In an embodiment, the L2 cache 460 is a cache 115 and a dedicated connection 135 couples one or more of the L2 caches 460 together forming a partner cache set. Transmitting data through the dedicated connection 135 within a partner cache set reduces the data traffic on the XBar 370 (crossbar network 112) that is shared by the L2 caches 460 within a PPU 300 (processor 105).

> 
来自存储器 304 或其他系统存储器的数据可以 15 由存储器分区单元 (memory partition unit) 380 获取，并存储在位于片上且在多个 GPC 350 之间共享的 L2 缓存 (L2 cache) 460 中。如图所示，每个存储器分区单元 380 包括与相应存储器件 304 相关联的 L2 缓存 460 的一部分。随后，低 20 级缓存可以在 GPC 350 内的各个单元中实现。例如，每个 SM 440 可以实现一级 (level one, L1) 缓存。L1 缓存是专用于特定 SM 440 的私有存储器。来自 L2 缓存 460 的数据可以被获取并存储在 5 每个 L1 缓存中，以供 SM 440 的功能单元进行处理。L2 缓存 460 耦合到存储器接口 (memory interface) 470 和 XBar 370。在一个实施例中，L2 缓存 460 是缓存 (cache) 115，并且专用连接 (dedicated connection) 135 将一个或多个 L2 缓存 460 耦合在一起，形成伙伴缓存组 (partner cache set)。通过伙伴缓存组内的专用连接 135 传输数据，减少了由 PPU 300（处理器 (processor) 105）内的 L2 缓存 460 共享的 XBar 370（交叉开关网络 (crossbar network) 112）上的数据流量。




The ROP unit 450 performs graphics raster operations 35 related to pixel color, such as color compression, pixel blending, and the like. The ROP unit 450 also implements depth testing in conjunction with the raster engine 425, receiving a depth for a sample location associated with a pixel fragment from the culling engine of the raster engine 425. The depth is tested against a corresponding depth in a depth buffer for a sample location associated with the fragment. If the fragment passes the depth test for the sample location, then the ROP unit 450 updates the depth buffer and transmits a result of the depth test to the raster engine 425. It will be appreciated that the number of partition units 380 may be different than the number of GPCs 350 and, therefore, each ROP unit 450 may be coupled to each of the GPCs 350. The ROP unit 450 tracks packets received from the different GPCs 350 and determines which GPC 350 that a 50 result generated by the ROP unit 450 is routed to through the XBar 370. Although the ROP unit 450 is included within the memory partition unit 380 in FIG. 4B, in other embodiment, the ROP unit 450 may be outside of the memory partition unit 380. For example, the ROP unit 450 may reside in the 55 GPC 350 or another unit.

> 
ROP单元 (ROP unit) 450执行与像素颜色相关的图形光栅操作 (graphics raster operations) 35，例如颜色压缩 (color compression)、像素混合 (pixel blending) 等。ROP单元450还结合光栅引擎 (raster engine) 425实现深度测试 (depth testing)，从光栅引擎425的剔除引擎 (culling engine) 接收与像素片段 (pixel fragment) 相关联的采样位置 (sample location) 的深度值。将该深度值与深度缓冲区 (depth buffer) 中与该片段相关联的采样位置的对应深度值进行测试。如果该片段通过该采样位置的深度测试，则ROP单元450更新深度缓冲区，并将深度测试的结果传输至光栅引擎425。应当理解，分区单元 (partition units) 380的数量可以不同于图形处理簇 (GPC) 350的数量，因此每个ROP单元450可以耦合到每个GPC 350。ROP单元450跟踪从不同GPC 350接收的包 (packets)，并确定由ROP单元450生成的50结果通过交叉开关 (XBar) 370路由到哪个GPC 350。尽管在图4B中ROP单元450被包括在存储器分区单元 (memory partition unit) 380内，但在其他实施例中，ROP单元450可以位于存储器分区单元380之外。例如，ROP单元450可以驻留在55 GPC 350或其他单元中。




FIG. 5A illustrates the streaming multi-processor 440 of FIG. 4A, in accordance with an embodiment. As shown in FIG. 5A, the SM 440 includes an instruction cache 505, one or more scheduler units 510, a register file 520, one or more 60 processing cores 550 , one or more special function units (SFUs) 552, one or more load/store units (LSUs) 554, an interconnect network 580, a shared memory/L1 cache 570.

> 
图5A图示了根据一个实施例的图4A的流多处理器 (streaming multi-processor) 440。如图5A所示，SM 440包括指令缓存 (instruction cache) 505、一个或多个调度器单元 (scheduler units) 510、寄存器堆 (register file) 520、一个或多个60个处理核心 (processing cores) 550、一个或多个特殊功能单元 (special function units, SFUs) 552、一个或多个加载/存储单元 (load/store units, LSUs) 554、互连网络 (interconnect network) 580、共享存储器/L1缓存 (shared memory/L1 cache) 570。




As described above, the work distribution unit 325 dispatches tasks for execution on the GPCs 350 of the PPU 300. 5 The tasks are allocated to a particular DPC 420 within a GPC 350 and, if the task is associated with a shader program, the task may be allocated to an SM 440. The

> 
如前所述，工作分配单元 (work distribution unit) 325 将任务分派到 PPU (Parallel Processing Unit) 300 的 GPC (Graphics/General Processing Cluster) 350 上执行。5 这些任务被分配到 GPC 350 内的特定 DPC 420，并且，如果任务与着色器程序 (shader program) 相关联，则该任务可被分配到 SM (Streaming Multiprocessor) 440。




15 scheduler unit 510 receives the tasks from the work distribution unit 325 and manages instruction scheduling for one or more thread blocks assigned to the SM 440. The scheduler unit 510 schedules thread blocks for execution as warps of parallel threads, where each thread block is allocated at least one warp. In an embodiment, each warp executes 32 threads. The scheduler unit 510 may manage a plurality of different thread blocks, allocating the warps to the different thread blocks and then dispatching instructions from the plurality of different cooperative groups to the various functional units (i.e., cores 550, SFUs 552, and LSUs 554) during each clock cycle.

> 
调度器单元 (scheduler unit) 510从工作分配单元 (work distribution unit) 325接收任务，并管理分配给SM 440的一个或多个线程块 (thread block) 的指令调度。调度器单元510将线程块调度为并行线程的线程束 (warp) 执行，其中每个线程块被分配至少一个线程束。在一个实施例中，每个线程束执行32个线程。调度器单元510可以管理多个不同的线程块，将线程束分配给不同的线程块，然后在每个时钟周期期间将来自多个不同协作组 (cooperative group) 的指令分派到各种功能单元 (functional unit)（即核心 (core) 550、SFU 552和LSU 554）。




Cooperative Groups is a programming model for organizing groups of communicating threads that allows developers to express the granularity at which threads are communicating, enabling the expression of richer, more efficient parallel decompositions. Cooperative launch APIs support synchronization amongst thread blocks for the execution of parallel algorithms. Conventional programming models provide a single, simple construct for synchronizing cooperating threads: a barrier across all threads of a thread block (i.e., the syncthreads( ) function). However, programmers would often like to define groups of threads at smaller than thread block granularities and synchronize within the defined groups to enable greater performance, design flexibility, and software reuse in the form of collective group-wide function interfaces.

> 
协作组 (Cooperative Groups) 是一种用于组织通信线程组的编程模型，它允许开发者表达线程进行通信的粒度，从而能够表达更丰富、更高效的并行分解。协作启动 API (Cooperative launch APIs) 支持线程块 (thread block) 之间的同步，以执行并行算法。传统的编程模型为同步协作线程提供了一种单一、简单的构造：跨越线程块所有线程的屏障 (barrier)（即 syncthreads( ) 函数）。然而，程序员通常希望以小于线程块粒度的规模定义线程组，并在所定义的组内进行同步，从而以集体组范围函数接口 (collective group-wide function interfaces) 的形式实现更高的性能、设计灵活性和软件复用性。




Cooperative Groups enables programmers to define groups of threads explicitly at sub-block (i.e., as small as a single thread) and multi-block granularities, and to perform collective operations such as synchronization on the threads in a cooperative group. The programming model supports clean composition across software boundaries, so that libraries and utility functions can synchronize safely within their local context without having to make assumptions about convergence. Cooperative Groups primitives enable new patterns of cooperative parallelism, including producer-consumer parallelism, opportunistic parallelism, and global synchronization across an entire grid of thread blocks.

> 
协作组 (Cooperative Groups) 使程序员能够显式地以子块（即小至单个线程）和多块粒度定义线程组，并对协作组中的线程执行同步等集合操作 (collective operations)。该编程模型支持跨软件边界的清晰组合，使库和实用函数能够在其局部上下文中安全同步，而无需对收敛 (convergence) 作出假设。协作组原语 (primitives) 支持新的协作并行 (cooperative parallelism) 模式，包括生产者-消费者并行 (producer-consumer parallelism)、机会并行 (opportunistic parallelism)，以及跨整个线程块网格 (grid of thread blocks) 的全局同步 (global synchronization)。




A dispatch unit 515 is configured to transmit instructions to one or more of the functional units. In the embodiment, the scheduler unit 510 includes two dispatch units 515 that enable two different instructions from the same warp to be dispatched during each clock cycle. In alternative embodiments, each scheduler unit 510 may include a single dispatch unit 515 or additional dispatch units 515.

> 
调度单元 (dispatch unit) 515被配置为向一个或多个功能单元发送指令。在该实施例中，调度器单元 (scheduler unit) 510包括两个调度单元 (dispatch unit) 515，使得来自同一线程束 (warp) 的两条不同指令能够在每个时钟周期内被分发。在替代实施例中，每个调度器单元 (scheduler unit) 510可包括单个调度单元 (dispatch unit) 515或附加的调度单元 (dispatch unit) 515。




Each SM 440 includes a register file 520 that provides a set of registers for the functional units of the SM 440. In an embodiment, the register file 520 is divided between each of the functional units such that each functional unit is allocated a dedicated portion of the register file 520. In another embodiment, the register file 520 is divided between the different warps being executed by the SM 440. The register file 520 provides temporary storage for operands connected to the data paths of the functional units.

> 
每个SM 440包括寄存器堆 (register file) 520，其为SM 440的功能单元 (functional unit) 提供一组寄存器。在一个实施例中，寄存器堆520在每个功能单元之间进行划分，使得每个功能单元被分配寄存器堆520的专用部分。在另一个实施例中，寄存器堆520在SM 440所执行的各个线程束 (warp) 之间进行划分。寄存器堆520为连接到功能单元的数据通路 (data path) 的操作数 (operand) 提供临时存储。




Each SM 440 comprises L processing cores 550. In an embodiment, the SM 440 includes a large number (e.g., 128, etc.) of distinct processing cores 550. Each core 550 may include a fully-pipelined, single-precision, double-precision, and/or mixed precision processing unit that includes a floating point arithmetic logic unit and an integer arithmetic logic unit. In an embodiment, the floating point arithmetic logic units implement the IEEE 754-2008 standard for floating point arithmetic. In an embodiment, the cores 550 include 64 single-precision (32-bit) floating point cores, 64 integer cores, 32 double-precision (64-bit) floating point cores, and 8 tensor cores.

> 
每个SM 440包括L个处理核心 (processing core) 550。在一个实施例中，SM 440包括大量（例如128个等）不同的处理核心550。每个核心550可包括一个全流水线化的、单精度、双精度和/或混合精度 (mixed precision) 处理单元，该处理单元包括浮点算术逻辑单元 (floating point arithmetic logic unit) 和整数算术逻辑单元 (integer arithmetic logic unit)。在一个实施例中，浮点算术逻辑单元实现IEEE 754-2008浮点算术标准。在一个实施例中，核心550包括64个单精度（32位）浮点核心、64个整数核心、32个双精度（64位）浮点核心以及8个张量核心 (tensor core)。




16

Tensor cores configured to perform matrix operations, and, in an embodiment, one or more tensor cores are included in the cores 550. In particular, the tensor cores are configured to perform deep learning matrix arithmetic, such as convolution operations for neural network training and inferencing. In an embodiment, each tensor core operates on a $4 \times 4$ matrix and performs a matrix multiply and accumulate operation $\mathrm{D} = \mathrm{A} \times \mathrm{B} + \mathrm{C}$ , where $\mathrm{A},\mathrm{B},\mathrm{C}$ , and $\mathrm{D}$ are $4 \times 4$ matrices.

> 
配置为执行矩阵运算的张量核 (tensor core)，并且在一个实施例中，一个或多个张量核包含在核心 550 中。具体而言，张量核配置为执行深度学习矩阵算术，例如用于神经网络训练和推理的卷积运算。在一个实施例中，每个张量核对一个 $4 \times 4$ 矩阵进行运算，并执行矩阵乘累加运算 $\mathrm{D} = \mathrm{A} \times \mathrm{B} + \mathrm{C}$，其中 $\mathrm{A},\mathrm{B},\mathrm{C}$ 和 $\mathrm{D}$ 是 $4 \times 4$ 矩阵。




In an embodiment, the matrix multiply inputs A and B are 16-bit floating point matrices, while the accumulation matrices $\mathrm{C}$ and $\mathrm{D}$ may be 16-bit floating point or 32-bit floating point matrices. Tensor Cores operate on 16-bit floating point input data with 32-bit floating point accumulation. The 15 16-bit floating point multiply requires 64 operations and results in a full precision product that is then accumulated using 32-bit floating point addition with the other intermediate products for a $4 \times 4 \times 4$ matrix multiply. In practice, Tensor Cores are used to perform much larger two-dimen- 20 sional or higher dimensional matrix operations, built up from these smaller elements. An API, such as CUDA 9 C++ API, exposes specialized matrix load, matrix multiply and accumulate, and matrix store operations to efficiently use Tensor Cores from a CUDA-C++ program. At the CUDA 25 level, the warp-level interface assumes $16 \times 16$ size matrices spanning all 32 threads of the warp.

> 
在一个实施例中，矩阵乘法输入 A 和 B 是16位浮点 (16-bit floating point) 矩阵，而累加矩阵 $\mathrm{C}$ 和 $\mathrm{D}$ 可以是16位浮点或32位浮点矩阵。张量核心 (Tensor Cores) 对16位浮点输入数据进行操作，并采用32位浮点进行累加。该 15 16位浮点乘法需要 64 次运算，并得到一个全精度乘积，随后该乘积在 $4 \times 4 \times 4$ 矩阵乘法中通过32位浮点加法与其他中间乘积进行累加。在实践中，张量核心 (Tensor Cores) 被用于执行大得多的二维或更高维 (20) 矩阵运算，这些运算由这些更小的元素构建而成。诸如 CUDA 9 C++ API 之类的 API (应用程序接口) 暴露专门的矩阵加载、矩阵乘法与累加以及矩阵存储操作，以便从 CUDA-C++ 程序中高效地使用张量核心 (Tensor Cores)。在 CUDA 层面 (25)，线程束 (warp) 级接口假定矩阵大小为 $16 \times 16$，跨越该线程束的全部 32 个线程。




Each SM 440 also comprises M SFUs 552 that perform special functions (e.g., attribute evaluation, reciprocal square root, and the like). In an embodiment, the SFUs 552 may include a tree traversal unit configured to traverse a hierarchical tree data structure. In an embodiment, the SFUs 552 may include texture unit configured to perform texture map filtering operations. In an embodiment, the texture units are configured to load texture maps (e.g., a 2D array of 35 texels) from the memory 304 and sample the texture maps to produce sampled texture values for use in shader programs executed by the SM 440. In an embodiment, the texture maps are stored in the shared memory/L1 cache 570. The texture units implement texture operations such as filtering operations using mip-maps (i.e., texture maps of varying levels of detail). In an embodiment, each SM 400 includes two texture units.

> 
每个SM 440还包括执行特殊功能（例如，属性评估、平方根倒数等）的M个SFU 552。在一个实施例中，SFU 552可以包括配置为遍历分层树数据结构的树遍历单元 (tree traversal unit)。在一个实施例中，SFU 552可以包括配置为执行纹理映射过滤操作的纹理单元 (texture unit)。在一个实施例中，纹理单元配置为从存储器304加载纹理映射（例如，35个纹素的二维阵列）并对纹理映射采样，以产生供SM 440执行的着色器程序使用的采样纹理值。在一个实施例中，纹理映射存储在共享存储器/L1缓存570中。纹理单元实现纹理操作，诸如使用MIP映射（即不同细节层次的纹理映射）的过滤操作。在一个实施例中，每个SM 400包括两个纹理单元。




Each SM 440 also comprises N LSUs 554 that implement load and store operations between the shared memory/L1 5 cache 570 and the register file 520. Each SM 440 includes an interconnect network 580 that connects each of the functional units to the register file 520 and the shared memory/L1 cache 570. In an embodiment, the interconnect network 580 is a crossbar that can be configured to connect 50 any of the functional units to any of the registers in the register file 520 and connect the LSUs 554 to the register file and memory locations in shared memory/L1 cache 570.

> 
每个SM 440还包括N个加载存储单元(LSU)554，其实现共享存储器/L1缓存570与寄存器堆520之间的加载和存储操作。每个SM 440包括互连网络580，其将每个功能单元连接到寄存器堆520和共享存储器/L1缓存570。在一个实施例中，互连网络580是交叉开关(crossbar)，其可被配置为将任何功能单元连接到寄存器堆520中的任何寄存器，并将LSU 554连接到寄存器堆以及共享存储器/L1缓存570中的存储器位置。




The shared memory/L1 cache 570 is an array of on-chip memory that allows for data storage and communication 55 between the SM 440 and the primitive engine 435 and between threads in the SM 440. In an embodiment, the shared memory/L1 cache 570 comprises $128\mathrm{\;KB}$ of storage capacity and is in the path from the SM 440 to the partition unit 380. The shared memory/L1 cache 570 can be used to 60 cache reads and writes. One or more of the shared memory/ L1 cache 570, L2 cache 460, and memory 304 are backing stores.

> 
共享存储器/L1缓存 (shared memory/L1 cache) 570是一种片上存储器阵列，允许在SM 440与图元引擎 (primitive engine) 435之间以及SM 440内的线程之间进行数据存储和通信55。在一个实施例中，共享存储器/L1缓存570包括$128\mathrm{\;KB}$的存储容量，并且位于从SM 440到分区单元 (partition unit) 380的路径中。共享存储器/L1缓存570可用于60缓存读取和写入。共享存储器/L1缓存570、L2缓存 (L2 cache) 460和存储器304中的一个或多个是后备存储 (backing store)。




Combining data cache and shared memory functionality into a single memory block provides the best overall per- 5 formance for both types of memory accesses. The capacity is usable as a cache by programs that do not use shared memory. For example, if shared memory is configured to use

> 
将数据缓存 (data cache) 和共享存储器 (shared memory) 的功能组合到单个存储器块 (memory block) 中，可为两类存储器访问 (memory accesses) 提供最佳的整体性能 (performance) 5。对于不使用共享存储器 (shared memory) 的程序，该容量 (capacity) 可用作缓存 (cache)。例如，如果共享存储器 (shared memory) 被配置 (configured) 为使用




17 half of the capacity, texture and load/store operations can use the remaining capacity. Integration within the shared memory/L1 cache 570 enables the shared memory/L1 cache 570 to function as a high-throughput conduit for streaming data while simultaneously providing high-bandwidth and low-latency access to frequently reused data.

> 
17 一半的容量，纹理 (texture) 和加载/存储操作 (load/store operations) 可以使用剩余容量。在共享内存/L1缓存 (shared memory/L1 cache) 570 内的集成使得该共享内存/L1缓存 570 能够充当用于流式数据 (streaming data) 的高吞吐量通道 (high-throughput conduit)，同时提供对频繁复用的数据 (frequently reused data) 的高带宽 (high-bandwidth) 和低延迟 (low-latency) 访问。




When configured for general purpose parallel computation, a simpler configuration can be used compared with graphics processing. Specifically, the fixed function graphics processing units shown in FIG. 3, are bypassed, creating a much simpler programming model. In the general purpose parallel computation configuration, the work distribution unit 325 assigns and distributes blocks of threads directly to the DPCs 420. The threads in a block execute the same program, using a unique thread ID in the calculation to ensure each thread generates unique results, using the SM 440 to execute the program and perform calculations, shared memory/L1 cache 570 to communicate between threads, and the LSU 554 to read and write global memory through the shared memory/L1 cache 570 and the memory partition unit 380. When configured for general purpose parallel computation, the SM 440 can also write commands that the scheduler unit 320 can use to launch new work on the DPCs 420.

> 
当配置用于通用并行计算时，与图形处理相比，可以采用更简单的配置。具体而言，图3所示的固定功能图形处理单元被绕过，从而创建出简单得多的编程模型。在通用并行计算配置中，工作分配单元 (work distribution unit) 325直接将线程块 (block) 分配和分发给DPC 420。线程块中的线程执行相同的程序，在计算中使用唯一的线程ID (thread ID) 以确保每个线程生成唯一的结果，使用SM 440来执行程序并执行计算，使用共享存储器/L1缓存 (shared memory/L1 cache) 570在线程之间进行通信，并使用LSU 554通过共享存储器/L1缓存570和存储器分区单元 (memory partition unit) 380来读写全局存储器 (global memory)。当配置用于通用并行计算时，SM 440还可以写入命令，调度器单元 (scheduler unit) 320可以使用这些命令在DPC 420上启动新的工作。




The PPU 300 may be included in a desktop computer, a laptop computer, a tablet computer, servers, supercomputers, a smart-phone (e.g., a wireless, hand-held device), personal digital assistant (PDA), a digital camera, a vehicle, a head mounted display, a hand-held electronic device, and the like. In an embodiment, the PPU 300 is embodied on a single semiconductor substrate. In another embodiment, the PPU 300 is included in a system-on-a-chip (SoC) along with one or more other devices such as additional PPUs 300, the memory 204, a reduced instruction set computer (RISC) CPU, a memory management unit (MMU), a digital-to-analog converter (DAC), and the like.

> 
PPU 300可以包含在台式计算机、膝上型计算机、平板计算机、服务器、超级计算机、智能电话（例如无线手持设备）、个人数字助理（PDA）、数字相机、载具、头戴式显示器、手持电子设备等中。在一个实施例中，PPU 300实现在单个半导体衬底上。在另一个实施例中，PPU 300与一个或多个其他设备（例如额外的PPU 300、存储器204、精简指令集计算机（RISC）CPU、存储器管理单元（MMU）、数模转换器（DAC）等）一起包含在片上系统（SoC）中。




In an embodiment, the PPU 300 may be included on a graphics card that includes one or more memory devices 304. The graphics card may be configured to interface with a PCIe slot on a motherboard of a desktop computer. In yet another embodiment, the PPU 300 may be an integrated graphics processing unit (iGPU) or parallel processor included in the chipset of the motherboard.

> 
在一个实施例中，PPU 300可被包括在包括一个或多个存储器件(memory device)304的图形卡(graphics card)上。该图形卡可被配置为与台式计算机的主板上的PCIe插槽(slot)接口。在又一个实施例中，PPU 300可以是包括在主板芯片组(chipset)中的集成图形处理单元(integrated graphics processing unit, iGPU)或并行处理器(parallel processor)。




## Exemplary Computing System

Systems with multiple GPUs and CPUs are used in a variety of industries as developers expose and leverage more parallelism in applications such as artificial intelligence computing. High-performance GPU-accelerated systems with tens to many thousands of compute nodes are deployed in data centers, research facilities, and supercomputers to solve ever larger problems. As the number of processing devices within the high-performance systems increases, the communication and data transfer mechanisms need to scale to support the increased bandwidth.

> 
随着开发者在人工智能计算等应用中挖掘并利用更多的并行性 (parallelism)，包含多个图形处理器 (GPU) 和中央处理器 (CPU) 的系统被广泛应用于各行各业。拥有数十到数万个计算节点 (compute node) 的高性能GPU加速系统被部署在数据中心 (data center)、研究机构和超级计算机中，以解决规模日益增大的问题。随着高性能系统内处理设备数量的增加，通信与数据传输机制需要相应扩展，以支持不断增长的带宽 (bandwidth)。




FIG. 5B is a conceptual diagram of a processing system 500 implemented using the PPU 300 of FIG. 3, in accordance with an embodiment. The exemplary system 565 may be configured to implement the method 150 shown in FIG. 1C, the method 200 shown in FIG. 2A, and/or the method 240 shown in FIG. 2B. The processing system 500 includes a CPU 530, switch 510, and multiple PPUs 300 each and respective memories 304. The NVLink 310 provides high-speed communication links between each of the PPUs 300. Although a particular number of NVLink 310 and interconnect 302 connections are illustrated in FIG. 5B, the number

> 
图5B是根据一个实施例使用图3的PPU 300实现的处理系统500的概念图。示例性系统565可被配置为实现图1C所示的方法150、图2A所示的方法200和/或图2B所示的方法240。处理系统500包括CPU 530、交换机510以及多个PPU 300和各自的存储器304。NVLink 310在每个PPU 300之间提供高速通信链路。尽管图5B中示出了特定数量的NVLink 310和互连302连接，但该数量




18 of connections to each PPU 300 and the CPU 530 may vary. The switch 510 interfaces between the interconnect 302 and the CPU 530. The PPUs 300, memories 304, and NVLinks 310 may be situated on a single semiconductor platform to form a parallel processing module 525. In an embodiment, the switch 510 supports two or more protocols to interface between various different connections and/or links.

> 
到每个 PPU 300 和 CPU 530 的 18 个连接可能有所不同。交换机 (switch) 510 在互连 (interconnect) 302 与 CPU 530 之间提供接口。PPU 300、存储器 (memories) 304 和 NVLink 310 可位于单个半导体平台 (semiconductor platform) 上，以形成并行处理模块 (parallel processing module) 525。在一个实施例中，交换机 (switch) 510 支持两种或更多种协议 (protocols)，以在各种不同的连接和/或链路 (connections and/or links) 之间提供接口。




In another embodiment (not shown), the NVLink 310 provides one or more high-speed communication links 10 between each of the PPUs 300 and the CPU 530 and the switch 510 interfaces between the interconnect 302 and each of the PPUs 300. The PPUs 300, memories 304, and interconnect 302 may be situated on a single semiconductor platform to form a parallel processing module 525. In yet 15 another embodiment (not shown), the interconnect 302 provides one or more communication links between each of the PPUs 300 and the CPU 530 and the switch 510 interfaces between each of the PPUs 300 using the NVLink 310 to provide one or more high-speed communication links 20 between the PPUs 300. In another embodiment (not shown), the NVLink 310 provides one or more high-speed communication links between the PPUs 300 and the CPU 530 through the switch 510. In yet another embodiment (not shown), the interconnect 302 provides one or more commu- 25 nication links between each of the PPUs 300 directly. One or more of the NVLink 310 high-speed communication links may be implemented as a physical NVLink interconnect or either an on-chip or on-die interconnect using the same protocol as the NVLink 310.

> 
在另一实施例（未示出）中，NVLink 310在PPU 300中的每一个与CPU 530之间提供一个或多个高速通信链路10，并且交换机 (switch) 510在互连 (interconnect) 302与PPU 300中的每一个之间进行接口连接。PPU 300、存储器304和互连302可以位于单个半导体平台上以形成并行处理模块 (parallel processing module) 525。在再另一实施例（未示出）中，互连302在PPU 300中的每一个与CPU 530之间提供一个或多个通信链路，并且交换机510使用NVLink 310在PPU 300中的每一个之间进行接口连接，以在PPU 300之间提供一个或多个高速通信链路20。在另一实施例（未示出）中，NVLink 310通过交换机510在PPU 300与CPU 530之间提供一个或多个高速通信链路。在又另一实施例（未示出）中，互连302直接在PPU 300中的每一个之间提供一个或多个通信链路。NVLink 310高速通信链路中的一个或多个可以实现为物理NVLink互连，或者实现为使用与NVLink 310相同协议的片上或裸片内互连。




In the context of the present description, a single semiconductor platform may refer to a sole unitary semiconductor-based integrated circuit fabricated on a die or chip. It should be noted that the term single semiconductor platform may also refer to multi-chip modules with increased connectivity which simulate on-chip operation and make substantial improvements over utilizing a conventional bus implementation. Of course, the various circuits or devices may also be situated separately or in various combinations of semiconductor platforms per the desires of the user. Alternately, the parallel processing module 525 may be implemented as a circuit board substrate and each of the PPUs 300 and/or memories 304 may be packaged devices. In an embodiment, the CPU 530, switch 510, and the parallel processing module 525 are situated on a single semiconduc- 45 tor platform.

> 
在本描述的上下文中，单一半导体平台 (single semiconductor platform) 可以指制造在裸片 (die) 或芯片 (chip) 上的唯一一体式基于半导体的集成电路 (integrated circuit)。应当注意，术语“单一半导体平台”还可以指具有增强连接性的多芯片模块 (multi-chip modules)，这些模块模拟片上操作，并且相较于采用传统总线实现 (bus implementation) 作出实质性改进。当然，各种电路或设备也可以根据用户的需求单独设置，或以半导体平台的各种组合来设置。替代地，并行处理模块 (parallel processing module) 525 可以实现为电路板基板 (circuit board substrate)，并且 PPU 300 和/或存储器 304 中的每一个可以是封装器件 (packaged devices)。在一个实施例中，CPU 530、交换器 (switch) 510 和并行处理模块 525 设置在单一半导体平台上。




In an embodiment, the signaling rate of each NVLink 310 is 20 to 25 Gigabits/second and each PPU 300 includes six NVLink 310 interfaces (as shown in FIG. 5B, five NVLink 310 interfaces are included for each PPU 300). Each 50 NVLink 310 provides a data transfer rate of 25 Gigabytes/ second in each direction, with six links providing 300 Gigabytes/second. The NVLinks 310 can be used exclusively for PPU-to-PPU communication as shown in FIG. 5B, or some combination of PPU-to-PPU and PPU-to-CPU, 55 when the CPU 530 also includes one or more NVLink 310 interfaces.

> 
在一个实施例中，每个NVLink 310的信令速率为20至25吉比特/秒，并且每个PPU 300包括六个NVLink 310接口（如图5B所示，每个PPU 300包括五个NVLink 310接口）。每个50 NVLink 310在每个方向上提供25吉字节/秒的数据传输速率，其中六个链路提供300吉字节/秒。如图5B所示，NVLink 310可以专门用于PPU到PPU通信，或者当CPU 530还包括一个或多个NVLink 310接口时，用于PPU到PPU和PPU到CPU的某种组合，55。




In an embodiment, the NVLink 310 allows direct load/ store/atomic access from the CPU 530 to each PPU's 300 memory 304. In an embodiment, the NVLink 310 supports ) coherency operations, allowing data read from the memories 304 to be stored in the cache hierarchy of the CPU 530, reducing cache access latency for the CPU 530. In an embodiment, the NVLink 310 includes support for Address Translation Services (ATS), allowing the PPU 300 to 55 directly access page tables within the CPU 530. One or more of the NVLinks 310 may also be configured to operate in a low-power mode.

> 
在一个实施例中，NVLink 310允许从CPU 530对每个PPU 300的存储器304进行直接的加载/存储/原子访问 (load/store/atomic access)。在一个实施例中，NVLink 310支持 ) 一致性操作 (coherency operations)，允许将从存储器304读取的数据存储到CPU 530的缓存层级 (cache hierarchy) 中，从而降低CPU 530的缓存访问延迟。在一个实施例中，NVLink 310包括对地址转换服务 (Address Translation Services, ATS) 的支持，允许PPU 300直接访问CPU 530内的页表。NVLink 310中的一个或多个还可被配置为以低功耗模式 (low-power mode) 运行。




19

FIG. 5C illustrates an exemplary system 565 in which the various architecture and/or functionality of the various previous embodiments may be implemented. The exemplary system 565 may be configured to implement the method 150 shown in FIG. 1C, the method 200 shown in FIG. 2A, and/or the method 240 shown in FIG. 2B.

> 
图5C示出了一种示例性系统 (exemplary system) 565，其中可实现前述各实施例的各种架构 (architecture) 和/或功能 (functionality)。该示例性系统 565 可被配置为实现图1C所示的方法 (method) 150、图2A所示的方法 200 和/或图2B所示的方法 240。




As shown, a system 565 is provided including at least one central processing unit 530 that is connected to a communication bus 575 . The communication bus 575 may be implemented using any suitable protocol, such as PCI (Peripheral Component Interconnect), PCI-Express, AGP (Accelerated Graphics Port), HyperTransport, or any other bus or point-to-point communication protocol(s). The system 565 also includes a main memory 540. Control logic (software) and data are stored in the main memory 540 which may take the form of random access memory (RAM).

> 
如图所示，提供了一种系统565，该系统包括连接到通信总线575的至少一个中央处理单元(central processing unit)530。通信总线575可以使用任何合适的协议来实现，诸如PCI(外围组件互连)、PCI-Express、AGP(加速图形端口)、HyperTransport或任何其他总线或点对点通信协议。系统565还包括主存储器(main memory)540。控制逻辑(软件)和数据存储在主存储器540中，主存储器540可以采取随机存取存储器(random access memory，RAM)的形式。




The system 565 also includes input devices 560 , the parallel processing system 525, and display devices 545, i.e. a conventional CRT (cathode ray tube), LCD (liquid crystal display), LED (light emitting diode), plasma display or the like. User input may be received from the input devices 560, e.g., keyboard, mouse, touchpad, microphone, and the like. Each of the foregoing modules and/or devices may even be situated on a single semiconductor platform to form the system 565. Alternately, the various modules may also be situated separately or in various combinations of semiconductor platforms per the desires of the user.

> 
系统565还包括输入设备(input devices)560、并行处理系统(parallel processing system)525和显示设备(display devices)545，即传统的CRT（阴极射线管）、LCD（液晶显示设备）、LED（发光二极管）、等离子显示设备或类似物。用户输入可以从输入设备560接收，例如键盘、鼠标、触摸板、麦克风等。上述模块和/或设备中的每一个甚至可以位于单个半导体平台(semiconductor platform)上以形成系统565。可替代地，根据用户的需求，各种模块也可以分别位于或按各种组合位于不同的半导体平台上。




Further, the system 565 may be coupled to a network (e.g., a telecommunications network, local area network (LAN), wireless network, wide area network (WAN) such as the Internet, peer-to-peer network, cable network, or the like) through a network interface 535 for communication purposes.

> 
此外，系统 565 可以出于通信目的通过网络接口 (network interface) 535 耦合到网络（例如电信网络 (telecommunications network)、局域网 (LAN)、无线网络 (wireless network)、诸如互联网的广域网 (WAN)、对等网络 (peer-to-peer network)、有线网络 (cable network) 等）。




The system 565 may also include a secondary storage (not shown). The secondary storage includes, for example, a hard disk drive and/or a removable storage drive, representing a floppy disk drive, a magnetic tape drive, a compact disk drive, digital versatile disk (DVD) drive, recording device, universal serial bus (USB) flash memory. The removable storage drive reads from and/or writes to a removable storage unit in a well-known manner.

> 
系统565还可以包括辅助存储器(未示出)。所述辅助存储器包括例如硬盘驱动器和/或可移动存储驱动器，代表软盘驱动器、磁带驱动器、紧凑盘驱动器、数字多功能盘(DVD)驱动器、记录设备、通用串行总线(USB)闪存。所述可移动存储驱动器以公知的方式从可移动存储单元读取和/或向可移动存储单元写入。




Computer programs, or computer control logic algorithms, may be stored in the main memory 540 and/or the secondary storage. Such computer programs, when executed, enable the system 565 to perform various functions. The memory 540, the storage, and/or any other storage are possible examples of computer-readable media.

> 
计算机程序或计算机控制逻辑算法可存储在主存储器 (main memory) 540 和/或辅助存储装置 (secondary storage) 中。此类计算机程序在被执行时使系统 565 能够执行各种功能。存储器 540、存储装置和/或任何其他存储装置都是计算机可读介质 (computer-readable media) 的可能示例。




The architecture and/or functionality of the various previous figures may be implemented in the context of a general computer system, a circuit board system, a game console system dedicated for entertainment purposes, an application-specific system, and/or any other desired system. For example, the system 565 may take the form of a desktop computer, a laptop computer, a tablet computer, servers, supercomputers, a smart-phone (e.g., a wireless, hand-held device), personal digital assistant (PDA), a digital camera, a vehicle, a head mounted display, a hand-held electronic device, a mobile phone device, a television, workstation, game consoles, embedded system, and/or any other type of logic.

> 
前述各图的结构和/或功能可在通用计算机系统 (general computer system)、电路板系统 (circuit board system)、专用于娱乐目的的游戏机系统 (game console system dedicated for entertainment purposes)、专用应用系统 (application-specific system) 和/或任何其他期望系统 (any other desired system) 的背景下实现。例如，系统 565 (system 565) 可采取台式计算机 (desktop computer)、笔记本电脑 (laptop computer)、平板计算机 (tablet computer)、服务器 (servers)、超级计算机 (supercomputers)、智能手机 (smart-phone)（例如无线手持设备 (wireless, hand-held device)）、个人数字助理 (personal digital assistant, PDA)、数码相机 (digital camera)、车辆 (vehicle)、头戴式显示器 (head mounted display)、手持电子设备 (hand-held electronic device)、移动电话设备 (mobile phone device)、电视 (television)、工作站 (workstation)、游戏机 (game consoles)、嵌入式系统 (embedded system) 和/或任何其他类型的逻辑 (any other type of logic) 的形式。




While various embodiments have been described above, it should be understood that they have been presented by way of example only, and not limitation. Thus, the breadth and scope of a preferred embodiment should not be limited by any of the above-described exemplary embodiments, but should be defined only in accordance with the following claims and their equivalents.

> 
尽管以上描述了各种实施例 (embodiments)，但应当理解，这些实施例仅以示例的方式呈现，而非作为限制。因此，优选实施例的广度和范围不应受上述任一示例性实施例的限制，而应仅根据所附权利要求 (claims) 及其等同物来限定。




20

Machine Learning

Deep neural networks (DNNs) developed on processors, such as the PPU 300 have been used for diverse use cases, from self-driving cars to faster drug development, from automatic image captioning in online image databases to smart real-time language translation in video chat applications. Deep learning is a technique that models the neural learning process of the human brain, continually learning, continually getting smarter, and delivering more accurate results more quickly over time. A child is initially taught by an adult to correctly identify and classify various shapes, eventually being able to identify shapes without any coaching. Similarly, a deep learning or neural learning system needs to be trained in object recognition and classification for it get smarter and more efficient at identifying basic objects, occluded objects, etc., while also assigning context to objects.

> 
在诸如PPU 300等处理器上开发的深度神经网络 (Deep neural networks, DNNs) 已被用于多种应用场景，从自动驾驶汽车到加速药物研发，从在线图像数据库中的自动图像描述到视频聊天应用中的智能实时语言翻译。深度学习是一种模拟人脑神经学习过程的技术，能够不断学习、不断变得更智能，并随着时间的推移更快地提供更准确的结果。孩子最初由大人教导来正确识别和分类各种形状，最终能够在没有任何指导的情况下识别形状。类似地，深度学习或神经学习系统需要在物体识别和分类方面进行训练，以便在识别基本物体、被遮挡物体等方面变得更智能、更高效，同时还能为物体赋予上下文。




At the simplest level, neurons in the human brain look at various inputs that are received, importance levels are assigned to each of these inputs, and output is passed on to other neurons to act upon. An artificial neuron or perceptron is the most basic model of a neural network. In one example, a perceptron may receive one or more inputs that represent various features of an object that the perceptron is being trained to recognize and classify, and each of these features is assigned a certain weight based on the importance of that feature in defining the shape of an object.

> 
在最简单的层面上，人类大脑中的神经元会观察接收到的各种输入，为每个输入分配重要性级别，并将输出传递给其他神经元以供其采取行动。人工神经元或感知器 (perceptron) 是神经网络的最基本模型。在一个示例中，感知器可以接收一个或多个输入，这些输入表示感知器正在训练以识别和分类的对象的各个特征 (feature)，并且根据该特征在定义对象形状中的重要性，为每个特征分配一定的权重 (weight)。




A deep neural network (DNN) model includes multiple layers of many connected perceptrons (e.g., nodes) that can be trained with enormous amounts of input data to quickly solve complex problems with high accuracy. In one example, a first layer of the DLL model breaks down an 35 input image of an automobile into various sections and looks for basic patterns such as lines and angles. The second layer assembles the lines to look for higher level patterns such as wheels, windshields, and mirrors. The next layer identifies the type of vehicle, and the final few layers generate a label for the input image, identifying the model of a specific automobile brand.

> 
深度神经网络 (deep neural network, DNN) 模型包含多个由众多相连感知器 (perceptron) （例如节点 (node) ）组成的层，这些层可以使用海量输入数据进行训练，从而快速、高精度地解决复杂问题。在一个示例中，DLL模型的第一层将一幅汽车的35输入图像分解为多个部分，并寻找线条和角度等基本模式。第二层将这些线条组合起来，以寻找车轮、挡风玻璃和后视镜等更高层级的模式。接下来的层识别车辆类型，最后几层则为输入图像生成标签，标识出特定汽车品牌的型号。




Once the DNN is trained, the DNN can be deployed and used to identify and classify objects or patterns in a process known as inference. Examples of inference (the process 45 through which a DNN extracts useful information from a given input) include identifying handwritten numbers on checks deposited into ATM machines, identifying images of friends in photos, delivering movie recommendations to over fifty million users, identifying and classifying different 50 types of automobiles, pedestrians, and road hazards in driverless cars, or translating human speech in real-time.

> 
一旦DNN训练完成，就可以部署DNN，并用于在称为推理 (inference) 的过程中识别和分类对象或模式。推理（即DNN从给定输入中提取有用信息的过程45）的示例包括：识别存入ATM机支票上的手写数字、识别照片中的朋友图像、向超过五千万用户提供电影推荐、识别和分类无人驾驶汽车中的50种不同类型汽车、行人和道路危险，或实时翻译人类语音。




During training, data flows through the DNN in a forward propagation phase until a prediction is produced that indicates a label corresponding to the input. If the neural 55 network does not correctly label the input, then errors between the correct label and the predicted label are analyzed, and the weights are adjusted for each feature during a backward propagation phase until the DNN correctly labels the input and other inputs in a training dataset. 50 Training complex neural networks requires massive amounts of parallel computing performance, including floating-point multiplications and additions that are supported by the PPU 300. Inferencing is less compute-intensive than training, being a latency-sensitive process where a trained 65 neural network is applied to new inputs it has not seen before to classify images, translate speech, and generally infer new information.

> 
在训练期间，数据以正向传播 (forward propagation) 阶段流经 DNN (深度神经网络)，直到产生一个预测，该预测指示与输入对应的标签。如果神经网络 55 未能正确标记输入，则在反向传播 (backward propagation) 阶段分析正确标签与预测标签之间的误差，并针对每个特征调整权重 (weight)，直到 DNN 正确标记训练数据集中的该输入和其他输入。50 训练复杂的神经网络需要大量的并行计算性能，包括由 PPU 300 支持的浮点乘法和加法。推理 (inferencing) 的计算密集度低于训练，它是一个延迟敏感的过程，其中训练好的 65 神经网络被应用于其以前未见过的输入，以对图像进行分类、翻译语音，并通常推断新信息。




21

Neural networks rely heavily on matrix math operations, and complex multi-layered networks require tremendous amounts of floating-point performance and bandwidth for both efficiency and speed. With thousands of processing cores, optimized for matrix math operations, and delivering tens to hundreds of TFLOPS of performance, the PPU 300 is a computing platform capable of delivering performance required for deep neural network-based artificial intelligence and machine learning applications.

> 
神经网络在很大程度上依赖于矩阵数学运算，而复杂的多层网络需要大量的浮点性能和带宽，以保证效率和速度。凭借数以千计针对矩阵数学运算进行优化的处理核心，以及提供数十至数百TFLOPS的性能，PPU 300是一个计算平台，能够提供基于深度神经网络的人工智能和机器学习应用所需的性能。




What is claimed is:

1. A distributed storage system, comprising:

> 
1. 一种分布式存储系统 (distributed storage system)，包括：




a first plurality of processing units which includes a first processing unit;

> 
第一多个处理单元 (processing units)，其包括第一处理单元 (processing unit)；




a first plurality of caches which includes a first cache, wherein the first cache is coherent with a first slice of a memory;

> 
第一多个缓存 (cache)，其包括第一缓存 (cache)，其中所述第一缓存 (cache) 与存储器 (memory) 的第一切片 (slice) 保持一致 (coherent)；




a second plurality of processing units which includes a second processing unit;

> 
第二多个处理单元 (processing units)，其中包括第二处理单元；




a second plurality of caches which includes a second cache;

> 
第二多个缓存 (cache)，其包括第二缓存 (cache)；




a first connection coupling each of the first plurality of processing units with each of the first plurality of caches;

> 
第一连接 (connection)，其将第一多个处理单元 (processing units) 中的每一个与第一多个缓存 (caches) 中的每一个耦合；




a second connection coupling each of the second plurality of processing units with each of the second plurality of caches; and

> 
第二连接，其将第二多个处理单元中的每一个与第二多个缓存中的每一个耦合；以及




a third connection coupling the first cache and the second cache;

> 
耦合第一缓存 (cache) 和第二缓存 (cache) 的第三连接 (connection)；




wherein the first processing unit stores first data to the first slice of the memory via the first connection and the first cache without accessing the second connection and without storing the first data to the second cache; and

> 
其中，所述第一处理单元经由所述第一连接和所述第一缓存将第一数据存储到所述存储器的所述第一切片，而不访问所述第二连接并且不将所述第一数据存储到所述第二缓存；以及




wherein the second processing unit stores second data to the first slice of the memory via the second connection, the second cache, the third connection, and the first cache without accessing the first connection.

> 
其中，第二处理单元 (processing unit) 经由第二连接 (connection)、第二缓存 (cache)、第三连接和第一缓存，将第二数据存储到存储器 (memory) 的第一切片 (slice)，而无需访问第一连接。




2. The distributed storage system of claim 1, wherein each of the first connection and the second connection is a crossbar.

> 
2. 根据权利要求1所述的分布式存储系统 (distributed storage system)，其中，所述第一连接和所述第二连接中的每一个均为交叉开关 (crossbar)。




3. The distributed storage system of claim 1, wherein the third connection is a point-to-point connection.

> 
3. 根据权利要求1所述的分布式存储系统，其中所述第三连接为点对点连接 (point-to-point connection)。




4. The distributed storage system of claim 1, wherein the memory is a dynamic random access memory (DRAM).

> 
4. 根据权利要求1所述的分布式存储系统，其中，所述存储器为动态随机存取存储器 (DRAM)。




5. The distributed storage system of claim 1, wherein, in response to a read request from the second processing unit, third data from a first cache line in the first cache is written to a second cache line in the second cache.

> 
5. 根据权利要求1所述的分布式存储系统 (distributed storage system)，其中，响应于来自第二处理单元 (processing unit) 的读取请求 (read request)，来自第一缓存 (cache) 中第一缓存行 (cache line) 的第三数据被写入第二缓存中的第二缓存行。




6. The distributed storage system of claim 5, wherein state 5 information for the first cache line is modified to indicate that the first cache line is shared with another cache.

> 
6. 根据权利要求5所述的分布式存储系统，其中所述第一缓存行的状态信息被修改以指示所述第一缓存行与另一缓存共享。




7. The distributed storage system of claim 5 , wherein state information for the second cache line is modified from indicating the second cache line is coherent with a second 55 slice of the memory to indicate the second cache line is coherent with the first cache line.

> 
7. 根据权利要求5所述的分布式存储系统 (distributed storage system)，其中，第二缓存行 (cache line) 的状态信息 (state information) 从指示该第二缓存行与存储器的第二切片55保持一致 (coherent)，被修改为指示该第二缓存行与第一缓存行保持一致。




8. The distributed storage system of claim 7, wherein, the first cache line is selected for eviction and, in response, the first cache deallocates the first cache line and the state information for the second cache line is unchanged.

> 
8. 如权利要求7所述的分布式存储系统 (distributed storage system)，其中，第一缓存行 (cache line) 被选择进行驱逐 (eviction)，并且响应于此，第一缓存解除分配 (deallocates) 所述第一缓存行，而第二缓存行的状态信息 (state information) 保持不变。




9. The distributed storage system of claim 5 , wherein, in response to receiving from the first processing unit a write request for the first slice of the memory, the first cache is configured to:

> 
9. 根据权利要求5所述的分布式存储系统，其中，响应于从第一处理单元接收到对所述存储器的第一分片的写请求，所述第一缓存被配置为：




transmit a command via the third connection to the second cache to invalidate the second cache line; and

> 
经由第三连接向第二缓存传输命令以无效化第二缓存行；以及




22 modify state information for the first cache line to indicate that the first cache line is not shared with another cache.

> 
22 修改第一缓存行的状态信息，以指示该第一缓存行不与另一缓存共享。




10. The distributed storage system of claim 5 , wherein, in response to receiving from the second processing unit a write request for the first slice of the memory, the second cache is configured to:

> 
10. 根据权利要求5所述的分布式存储系统 (distributed storage system)，其中，响应于从所述第二处理单元 (processing unit) 接收到针对所述存储器的所述第一切片 (slice) 的写请求 (write request)，所述第二缓存 (cache) 被配置为：




write fourth data to the second cache line; and

> 
将第四数据写入第二缓存行 (cache line)；以及




transmit a command to the first cache to write the fourth data to the first cache line.

> 
向第一缓存 (cache) 发送命令 (command)，以将第四数据写入第一缓存行 (cache line)。




11. The distributed storage system of claim 5 , wherein, the second cache line is selected for eviction and, in response, the second cache transmits an eviction command to the first cache via the third connection and deallocates the second cache line.

> 
权利要求5所述的分布式存储系统，其中，第二缓存行被选定进行驱逐，并且作为响应，第二缓存经由第三连接向第一缓存发送驱逐命令并解除分配第二缓存行。




12. The distributed storage system of claim 11, wherein, in response to receiving the eviction command, state information for the first cache line is modified to indicate the first cache line is not shared with another cache.

> 
12. 根据权利要求11所述的分布式存储系统(distributed storage system)，其中，响应于接收到所述驱逐命令(eviction command)，第一缓存行(cache line)的状态信息(state information)被修改以指示所述第一缓存行不与另一缓存共享。




13. The distributed storage system of claim 1 , wherein, in response to a read request from the second processing unit, third data from a first cache line in the first cache is provided to the second processing unit without allocating a second cache line in the second cache to store the third data in the second cache.

> 
13. 根据权利要求1所述的分布式存储系统 (distributed storage system)，其中，响应于来自第二处理单元 (processing unit) 的读请求，来自第一缓存 (cache) 中的第一缓存行 (cache line) 的第三数据被提供给所述第二处理单元，而无需在第二缓存中分配第二缓存行 (cache line) 以将所述第三数据存储在所述第二缓存中。




14. The distributed storage system of claim 1 , wherein, in response to a read request from the second processing unit for third data and wherein the third data is stored in a first cache line in the first cache in a compressed format, the first cache is configured to decompress the compressed third data and transmit the decompressed third data to the second cache via the third connection.

> 
14. 根据权利要求1所述的分布式存储系统 (distributed storage system)，其中，响应于来自所述第二处理单元 (processing unit) 对第三数据的读取请求，并且其中所述第三数据以压缩格式存储于所述第一缓存 (cache) 中的第一缓存行 (cache line) 中，所述第一缓存被配置为解压所述经压缩的第三数据，并经由所述第三连接 (third connection) 将解压后的第三数据传输至所述第二缓存。




15. The distributed storage system of claim 14, wherein the second cache is configured to store the decompressed third data in a second cache line in the second cache.

> 
15. 根据权利要求14所述的分布式存储系统 (distributed storage system)，其中第二缓存 (second cache) 被配置为将解压后的第三数据 (decompressed third data) 存储在所述第二缓存中的第二缓存行 (second cache line) 中。




16. The distributed storage system of claim 1, further comprising a fourth connection coupling each of the second plurality of processing units to each of the first plurality of caches.

> 
16. 权利要求1所述的分布式存储系统 (distributed storage system)，还包括第四连接 (fourth connection)，所述第四连接将多个第二处理单元 (processing units) 中的每一个与多个第一缓存 (caches) 中的每一个耦合。




17. A method for distributed data storage in a system that includes a first connection coupling each of a first plurality of processing units with each of a first plurality of caches, wherein the first plurality of processing units includes a first 45 processing unit and the first plurality of caches includes a first cache that is coherent with a first slice of a memory; a second connection coupling each of a second plurality of processing units with each of a second plurality of caches, wherein the second plurality of processing units includes a second processing unit and the second plurality of caches includes a second cache; and a third connection coupling the first cache and the second cache, comprising:

> 
17. 一种用于分布式数据存储 (distributed data storage) 的方法，所述系统包括：第一连接 (connection)，其将第一多个处理单元 (processing unit) 中的每一个与第一多个缓存 (cache) 中的每一个耦合，其中所述第一多个处理单元包括第一处理单元45，并且所述第一多个缓存包括与存储器 (memory) 的第一切片 (slice) 保持一致的第一缓存；第二连接，其将第二多个处理单元中的每一个与第二多个缓存中的每一个耦合，其中所述第二多个处理单元包括第二处理单元，并且所述第二多个缓存包括第二缓存；以及第三连接，其将所述第一缓存和所述第二缓存耦合，所述方法包括：




storing first data from the first processing unit to the first slice of the memory via the first connection and the first cache without accessing the second connection and without storing the first data to the second cache; and storing second data from the second processing unit to the first slice of the memory via the second connection, the second cache, the third connection, and the first cache without accessing the first connection.

> 
经由第一连接 (connection) 和第一缓存 (cache)，将来自第一处理单元 (processing unit) 的第一数据存储到存储器 (memory) 的第一分片 (slice)，而不访问第二连接，并且不将第一数据存储到第二缓存；以及经由第二连接、第二缓存、第三连接和第一缓存，将来自第二处理单元的第二数据存储到存储器的第一分片，而不访问第一连接。




18. The method of claim 17, wherein each of the first connection and the second connection is a crossbar.

> 
18. 根据权利要求17所述的方法，其中所述第一连接和所述第二连接中的每一个均为交叉开关（crossbar）。




19. The method of claim 17, wherein the third connection 65 is a point-to-point connection.

> 
19. 根据权利要求17所述的方法，其中所述第三连接65为点对点连接 (point-to-point connection)。




20. The method of claim 17, wherein the memory is a dynamic random access memory (DRAM).

> 
20. 根据权利要求17所述的方法，其中所述存储器为动态随机存取存储器 (DRAM)。




US 10,915,445 B2

23

21. The method of claim 17, further comprising:

> 
21. 根据权利要求17所述的方法，还包括：




in response to a read request from the second processing unit, writing third data from a first cache line in the first cache to a second cache line in the second cache.

> 
响应于来自第二处理单元 (second processing unit) 的读请求 (read request)，将第三数据从第一缓存 (first cache) 中的第一缓存行 (first cache line) 写入第二缓存 (second cache) 中的第二缓存行 (second cache line)。




22. The method of claim 21, further comprising:

> 
22. 根据权利要求21所述的方法，还包括：




modifying state information for the first cache line to indicate that the first cache line is shared with another cache.

> 
修改第一缓存行 (cache line) 的状态信息 (state information)，以指示该第一缓存行与另一缓存 (cache) 共享。




23. The method of claim 21, further comprising:

> 
23. 根据权利要求21所述的方法，还包括：




modifying state information for the second cache line from indicating the second cache line is coherent with a second slice of the memory to indicate the second cache line is coherent with the first cache line.

> 
修改第二缓存行 (cache line) 的状态信息 (state information)，使其从指示该第二缓存行与存储器的第二分片 (slice of the memory) 一致 (coherent)，变为指示该第二缓存行与第一缓存行一致。




24. The method of claim 23, further comprising: selecting the first cache line for eviction; and,

> 
24. 根据权利要求23所述的方法，还包括：选择所述第一缓存行 (cache line) 进行驱逐 (eviction)；以及，




deallocating the first cache line, wherein the state information for the second cache line is unchanged.

> 
解除分配第一缓存行 (cache line)，其中第二缓存行 (cache line) 的状态信息 (state information) 保持不变。




25. The method of claim 21, further comprising:

> 
25. 根据权利要求21所述的方法，还包括：




receiving from the first processing unit a write request for the first slice of the memory, transmitting by the first cache a command via the third connection to the second cache to invalidate the second cache line; and 20

> 
从第一处理单元 (first processing unit) 接收针对存储器 (memory) 的第一切片 (first slice) 的写请求 (write request)，由第一缓存 (first cache) 经由第三连接 (third connection) 向第二缓存 (second cache) 发送命令 (command)，以使第二缓存行 (second cache line) 无效化 (invalidate)；以及 20




modifying state information for the first cache line to indicate that the first cache line is not shared with another cache.

> 
修改第一缓存行的状态信息以指示该第一缓存行不与另一缓存共享。




26. The method of claim 21, further comprising:

> 
26. 权利要求21所述的方法，还包括：




receiving from the second processing unit a write request for the first slice of the memory,

> 
从所述第二处理单元 (processing unit) 接收针对所述存储器的第一切片 (memory slice) 的写请求 (write request)，




writing fourth data to the second cache line; and

> 
向第二缓存行 (cache line) 写入第四数据；以及




transmitting a command by the second cache to the first cache to write the fourth data to the first cache line.

> 
由第二缓存向第一缓存发送命令，以将第四数据写入第一缓存行。




24

27. The method of claim 21, further comprising: selecting the second cache line for eviction,

> 
27. 根据权利要求21所述的方法，还包括：选择所述第二缓存行进行驱逐，




transmitting by the second cache an eviction command to the first cache via the third connection, and;

> 
由第二缓存 (second cache) 经由第三连接 (third connection) 向第一缓存 (first cache) 发送驱逐命令 (eviction command)，以及；




5 deallocating the second cache line.

> 
5 解除分配第二个缓存行 (cache line)。




28. The method of claim 27, further comprising:

> 
28. 根据权利要求 (claim) 27所述的方法 (method)，还包括：




receiving the eviction command; and

> 
接收所述驱逐命令 (eviction command)；以及




modifying state information for the first cache line to indicate the first cache line is not shared with another cache.

> 
修改第一缓存行 (cache line) 的状态信息 (state information)，以指示该第一缓存行不与另一缓存共享 (shared)。




29. The method of claim 17, further comprising:

> 
29. 根据权利要求17 (claim 17) 所述的方法，还包括：




in response to a read request from the second processing unit, providing third data from a first cache line in the first cache to the second processing unit without allocating a second cache line in the second cache to store the third data in the second cache.

> 
响应于来自第二处理单元 (second processing unit) 的读请求 (read request)，将第三数据 (third data) 从第一缓存 (first cache) 中的第一缓存行 (first cache line) 提供给第二处理单元，而无需在第二缓存 (second cache) 中分配第二缓存行 (second cache line) 来将第三数据存储到第二缓存中。




30. The method of claim 17, further comprising:

> 
30. 根据权利要求17所述的方法，还包括：




in response to a read request from the second processing unit for third data and wherein the third data is stored in a first cache line in the first cache in a compressed format, decompressing, by the first cache, the compressed third data, and transmitting by the first cache the decompressed third data to the second cache via the third connection.

> 
响应于来自第二处理单元 (second processing unit) 的对第三数据 (third data) 的读请求 (read request)，并且其中第三数据 (third data) 以压缩格式 (compressed format) 存储在第一缓存 (first cache) 中的第一缓存行 (first cache line) 中，由第一缓存 (first cache) 对压缩的第三数据进行解压 (decompressing)，并且由第一缓存 (first cache) 经由第三连接 (third connection) 将解压后的第三数据发送至第二缓存 (second cache)。




31. The method of claim 30, further comprising: storing by the second cache the decompressed third data in a second cache line in the second cache.

> 
31. 根据权利要求30所述的方法，还包括：由第二缓存 (second cache) 将解压缩后的第三数据存储在第二缓存中的第二缓存行 (cache line) 中。




32. The method of claim 17, further comprising a fourth connection coupling each of the second plurality of process- 30 ing units to each of the first plurality of caches.

> 
32. 根据权利要求17所述的方法，还包括第四连接 (connection)，所述第四连接将第二多个处理单元 (processing unit) 中的每一个耦合至第一多个缓存 (cache) 中的每一个。
