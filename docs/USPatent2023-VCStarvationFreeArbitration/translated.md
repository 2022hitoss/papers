(19) United States (12) Patent Application Publication Mugu et al. (10) Pub. No.: US 2023/0070690 A1

> 
(19) 美国 (United States) (12) 专利申请公开 (Patent Application Publication) Mugu 等人 (Mugu et al.) (10) 公开号 (Pub. No.)：US 2023/0070690 A1




(43) Pub. Date: Mar. 9, 2023

> 
(43) 公布日期：2023年3月9日




(54) VIRTUAL CHANNEL STARVATION-FREE ARBITRATION FOR SWITCHES

> 
(54) 面向交换机的虚拟通道 (virtual channel) 无饥饿 (starvation-free) 仲裁 (arbitration)




(71) Applicant: NVIDIA Corporation, Santa Clara, CA (US)

> 
(71) 申请人：NVIDIA Corporation，加利福尼亚州圣克拉拉（美国）




(72) Inventors: Anil Mugu, Kerala (IN); Srijith Haridas, Karnataka (IN)

> 
(72) 发明人：Anil Mugu，喀拉拉邦 (IN)；Srijith Haridas，卡纳塔克邦 (IN)




(21) Appl. No.: 17/508,356

> 
(21) 申请号 (Appl. No.)：17/508,356




(22) Filed: Oct. 22, 2021

> 
(22) 申请日：2021年10月22日




(30) Foreign Application Priority Data

> 
(30) 外国申请优先权数据 (Foreign Application Priority Data)




Sep. 8, 2021 (IN) 202111040728

> 
2021年9月8日 (IN) 202111040728




Publication Classification

> 
公布分类 (Publication Classification)




(51) Int. Cl.

> 
(51) 国际专利分类 (Int. Cl.)




H04L 12/863 (2006.01)

> 
H04L 12/863 (2006.01)




H04L 12/933 (2006.01)

> 
H04L 12/933 (2006.01)




H04L 12/721 (2006.01)

> 
H04L 12/721 (2006.01)




H04L 12/801 (2006.01)

> 
H04L 12/801 (2006.01)




(52) U.S. Cl.

> 
(52) 美国分类号 (U.S. Cl.)




CPC ........ H04L 47/6225 (2013.01); H04L 49/109 (2013.01); H04L 45/44 (2013.01); H04L 47/39 (2013.01)

> 
CPC ........ H04L 47/6225 (2013.01); H04L 49/109 (2013.01); H04L 45/44 (2013.01); H04L 47/39 (2013.01)




(57)

> 
没有可翻译的内容——你的消息只包含“(57)”，未附带任何 Markdown 段落。请粘贴你想让我翻译成简体中文的文本。




## ABSTRACT

A switching system having input ports and output ports and comprising an input queued switch with virtual channels. Typically only one of these can, at a given time, access a given output port from among the output ports. Typically the input queued switch includes arbiter apparatus which controls the input ports and output ports to ensure that at least one input port, from among the input ports, transmits at most one cell at a time, and/or that at least one output port, from among the output ports, which receives a cell, receives that cell over only 1 virtual channel (VC) from among the virtual channels. The arbiter apparatus may function as a dispatch unit in which typically, at least one output port, from among the output ports, receives at most one cell at a time.

> 
一种具有输入端口 (input ports) 和输出端口 (output ports) 的交换系统 (switching system)，包括带有虚拟通道 (virtual channels) 的输入排队交换机 (input queued switch)。通常，在给定时刻，这些输入端口 (input ports) 中只有一个能够访问输出端口 (output ports) 中的给定输出端口。通常，输入排队交换机包括仲裁器装置 (arbiter apparatus)，该仲裁器装置控制输入端口和输出端口，以确保输入端口中的至少一个输入端口一次至多发送一个信元 (cell)，和/或输出端口中的至少一个接收信元的输出端口仅通过虚拟通道中的 1 个虚拟通道 (VC) 接收该信元。该仲裁器装置可以用作调度单元 (dispatch unit)，其中通常输出端口中的至少一个输出端口一次至多接收一个信元。




![0_213_1264_1350_705_0.jpg](images/fig01.jpg)

![1_304_306_961_1837_-1.jpg](images/fig02.jpg)

![2_256_275_1163_1902_-1.jpg](images/fig03.jpg)

Fig. 2

> 
图 2




![3_217_155_1332_1998_0.jpg](images/fig04.jpg)

![4_236_580_1296_968_0.jpg](images/fig05.jpg)

Fig. 4

> 
图 4




![5_220_343_1281_1710_-1.jpg](images/fig06.jpg)

![6_230_569_1317_1305_0.jpg](images/fig07.jpg)

![7_225_263_1315_1787_0.jpg](images/fig08.jpg)

Fig. 8

> 
图 8




![8_228_317_1329_1694_0.jpg](images/fig09.jpg)

Fig. 9

> 
图 9




![9_347_462_890_1518_0.jpg](images/fig10.jpg)

ปี!

> 
The source paragraph appears to be missing — the message contains only "年！" (Thai: *pī*, "year!") and no Markdown text to translate. Please provide the paragraph you'd like translated into Simplified Chinese, and I'll return the translation with terminology formatted as requested (e.g., 虚拟通道 (virtual channel)).




![10_238_254_1203_1913_0.jpg](images/fig11.jpg)

![11_387_872_1002_702_0.jpg](images/fig12.jpg)

![12_239_246_1288_1931_0.jpg](images/fig13.jpg)

![13_458_478_849_571_0.jpg](images/fig14.jpg)

Simple LRU VC select Grant vector:

> 
简单最近最少使用 (LRU) 虚拟通道 (VC) 选择授权向量 (Grant vector)：




![13_726_1205_337_541_0.jpg](images/fig15.jpg)

Fig. 14

> 
图 14




![14_386_465_989_591_0.jpg](images/fig16.jpg)

Wrap based LRU VC select Grant vector:

> 
基于回绕 (Wrap) 的最近最少使用 (LRU) 虚拟通道 (VC) 选择授权向量 (Grant vector)：




![14_764_1207_329_536_0.jpg](images/fig17.jpg)

Fig. 15

> 
图 15




![15_237_258_1299_1941_0.jpg](images/fig18.jpg)

![16_207_285_1359_1869_0.jpg](images/fig19.jpg)

![17_356_249_1071_1935_0.jpg](images/fig20.jpg)

![18_231_289_1186_1868_-1.jpg](images/fig21.jpg)

Fig. 18A

> 
图 18A




IV 0690/00/2702 SN 27 Jo 81 133H 3207 64.HBN

> 
IV 0690/00/2702 SN 27 Jo 81 133H 3207 64.HBN




![19_365_254_1045_1931_0.jpg](images/fig22.jpg)

![20_221_248_1291_1947_0.jpg](images/fig23.jpg)

![21_347_245_952_1942_0.jpg](images/fig24.jpg)

Эды бы

> 
要是有吃的就好了




ARB Efficiency: RR vs LRU

> 
仲裁 (ARB) 效率：轮询 (RR) 与最近最少使用 (LRU) 对比




ARB Efficiency

> 
仲裁效率 (ARB Efficiency)




![22_390_337_841_1682_-1.jpg](images/fig25.jpg)

解 perf ratio_rr 立 perf ratio_lru

> 
解 perf ratio_rr 立 perf ratio_lru




Mar. 9, 2023 Sheet 22 of 23 US 2023/0070690 A1

> 
2023年3月9日 第22页（共23页） US 2023/0070690 A1




![22_1368_1110_86_226_-1.jpg](images/fig26.jpg)

<table><tr><td>Crediting scheme</td><td>RTT</td><td>MTU</td><td>Ready queue depth</td><td>Extra credit</td><td>Total credit /VC/Destination</td><td>Total credit or Buffer Size</td></tr><tr><td>Pre creditor</td><td>10</td><td>5</td><td>1</td><td>25</td><td>41</td><td>492</td></tr><tr><td>Credit at dispatch</td><td>10</td><td>5</td><td>0</td><td>0</td><td>15</td><td>180</td></tr></table>

Fig. 21

> 
图 21




## VIRTUAL CHANNEL STARVATION-FREE ARBITRATION FOR SWITCHES

## CROSS REFERENCE TO RELATED APPLICATION

[0001] This application claims the benefit of India Patent Application No. 202111040728 filed Sep. 8, 2021, the disclosure of which is incorporated herein by reference in its entirety.

> 
[0001] 本申请要求享有于2021年9月8日提交的印度专利申请第202111040728号的权益，该申请的全部公开内容通过引用并入本文。




## FIELD OF THE DISCLOSURE

[0002] This invention relates generally to switches, and more specifically to graphics processing unit (GPU) switching systems.

> 
[0002] 本发明总体上涉及交换机，更具体地涉及图形处理单元 (GPU) 交换系统。




## BACKGROUND

[0003] Wang, Wen-Fong & Li, Jhih-Sian & Lu, Ching-Sung. (2011). Design of a Crosspoint Queued router for a micro-network in SoCs. 10.1109/ICACC.2011.6016470, whose abstract is available online, describes that "Due to the advancement of manufacturing process for integrated circuits, more functional units can be integrated into a System on Chip (SoC). It causes the challenge of communication aspect in a SoC. Therefore, the design of Network on Chip (NoC) was proposed. Most research of NoC employs a kind of Input-Queued (IQ) switch architecture with VOQ (Virtual Output Queue) scheme."

> 
[0003] Wang, Wen-Fong & Li, Jhih-Sian & Lu, Ching-Sung. (2011). 用于 SoC 中微网络 (micro-network) 的交叉点排队 (Crosspoint Queued) 路由器设计. 10.1109/ICACC.2011.6016470，其摘要可在线获取，其中描述道：“由于集成电路 (integrated circuits) 制造工艺 (manufacturing process) 的进步，可以将更多功能单元 (functional units) 集成到片上系统 (System on Chip, SoC) 中。这给 SoC 中的通信方面 (communication aspect) 带来了挑战。因此，提出了片上网络 (Network on Chip, NoC) 的设计。大多数 NoC 研究采用一种带有虚拟输出队列 (Virtual Output Queue, VOQ) 方案的输入排队 (Input-Queued, IQ) 交换机架构。”




[0004] A virtual channel router is described in Kavaldjiev, N. & Smit, G. J. M. & Jansen, P. G. (2004). A virtual channel router for on-chip networks. 289-293. 10.1109/SOCC.2004. 1362438, whose abstract is available online.

> 
[0004] Kavaldjiev, N. & Smit, G. J. M. & Jansen, P. G. (2004). A virtual channel router for on-chip networks. 289-293. 10.1109/SOCC.2004. 1362438 中描述了一种虚拟通道路由器 (virtual channel router)，其摘要可在网上获取。




[0005] Example methods for virtual channel flow control are described in W. Dally, Virtual Channel Flow Control, IEEE Trans. Parallel Distributed Syst., vol. 3, no. 2, pp. 194-205, March 1992.

> 
[0005] 虚拟通道流控 (virtual channel flow control) 的示例方法描述于 W. Dally, Virtual Channel Flow Control, IEEE Trans. Parallel Distributed Syst., vol. 3, no. 2, pp. 194-205, March 1992。




[0006] Crossbar switches are described at the following https online location: en.wikipedia.org/wiki/Crossbar switch.

> 
[0006] 交叉开关 (crossbar switch) 在以下 https 在线地址中进行了描述：en.wikipedia.org/wiki/Crossbar switch。




[0007] A iSLIP Scheduling Algorithm is described in N. McKeown, The ISLIP Scheduling Algorithm for Input-Queued Switches, IEEE Transactions on Networking, Vol 7, pp. 188-201, April 1999.

> 
[0007] 一种 iSLIP 调度算法 (iSLIP Scheduling Algorithm) 描述于 N. McKeown 的《The ISLIP Scheduling Algorithm for Input-Queued Switches》，IEEE Transactions on Networking，第 7 卷，第 188-201 页，1999 年 4 月。




[0008] This list of Changes and New Feature History of Nvidia products: https://docs.mellanox.com/m/view-rendered-page.action?abstractPageId=43718262 refers to support for configuring Virtual Output Queuing (VoQ).

> 
[0008] 这份 Nvidia 产品的变更与新功能历史列表：https://docs.mellanox.com/m/view-rendered-page.action?abstractPageId=43718262 提及了对配置虚拟输出队列 (Virtual Output Queuing, VoQ) 的支持。




[0009] This research paper, available at the following https online location:

> 
[0009] 本研究论文可在以下 https 在线位置获取：




[0010] research.nvidia.com/sites/default/files/pubs/2018- 11_Exploiting-Idle-Resources/Stashing_SC18.pdf describes 5x5 tile crossbars which use a virtual-output-queued (VOQ) architecture, with four packets worth of storage per virtual channel.

> 
[0010] research.nvidia.com/sites/default/files/pubs/2018- 11_Exploiting-Idle-Resources/Stashing_SC18.pdf 描述了采用虚拟输出排队 (virtual-output-queued, VOQ) 架构的 5x5 瓦片式交叉开关 (tile crossbar)，每个虚拟通道 (virtual channel, VC) 具有四个分组 (packet) 容量的存储。




[0011] The research paper by Wladek Olesinski jointly with Hans Eberle of NVIDIA, available at the following https www location: researchgate.net/publication/ 221171914_Scalable_Alternatives_to_Virtual_Output_

> 
[0011] 由 Wladek Olesinski 与 NVIDIA 的 Hans Eberle 共同撰写的研究论文 (research paper)，可在以下 https www 位置获取：researchgate.net/publication/ 221171914_Scalable_Alternatives_to_Virtual_Output_




Queuing describes that virtual output queues (VOQs) are commonly used to avoid head of line blocking in switches. Similarly, Wikipedia's entry on "Virtual output queueing" describes that "Virtual output queueing (VOQ) is a technique used in certain network switch architectures where, rather than keeping all traffic in a single queue, separate queues are maintained for each possible output location. It addresses a common problem known as head-of-line blocking. In VOQ, the physical buffer of each input port maintains a separate virtual queue for each output port. Therefore congestion on an egress port will block only the virtual queue for this particular egress port. Other packets in the same physical buffer destined to different (non-congested) output ports are in separate virtual queues and can therefore still be processed. In a traditional setup, the blocked packet for the congested egress port would have blocked the whole physical buffer, resulting in head-of-line blocking . . . . VOQ can achieve 100% throughput performance with an effective scheduling algorithm. This scheduling algorithm should be able to provide a high speed mapping of packets from inputs to outputs on a cycle-to-cycle basis. The VOQ mechanism provides throughput at a much higher rate than the crossbar switches without it".

> 
排队 (Queuing) 描述了虚拟输出队列 (virtual output queue, VOQ) 常被用于避免交换机中的队头阻塞 (head-of-line blocking)。类似地，维基百科的“Virtual output queueing”条目描述道：“虚拟输出排队 (virtual output queueing, VOQ) 是一种用于某些网络交换机架构 (network switch architecture) 的技术；在此类架构中，不是将所有流量保存在单个队列中，而是为每个可能的输出位置维护单独的队列。它解决了被称为队头阻塞 (head-of-line blocking) 的常见问题。在 VOQ 中，每个输入端口 (input port) 的物理缓冲区 (physical buffer) 为每个输出端口 (output port) 维护一个单独的虚拟队列。因此，出端口 (egress port) 上的拥塞 (congestion) 只会阻塞该特定出端口的虚拟队列。同一物理缓冲区中发往不同（非拥塞）输出端口的其他分组 (packet) 位于不同的虚拟队列中，因此仍可被处理。在传统设置中，发往拥塞出端口的被阻塞分组会阻塞整个物理缓冲区，导致队头阻塞……VOQ 借助有效的调度算法 (scheduling algorithm) 可以实现 100% 的吞吐量 (throughput) 性能。该调度算法应能够在逐周期 (cycle-to-cycle) 的基础上提供分组从输入到输出的高速映射。VOQ 机制提供的吞吐量远高于不采用该机制的交叉开关 (crossbar switch)。”




[0012] Virtual channels are described e.g. in this online https reference: ieeexplore.ieee.org/stamp/stamp. jsp?tp=&arnumber=134508.

> 
[0012] 虚拟通道 (virtual channels) 例如在以下在线 https 参考资料中有所描述：ieeexplore.ieee.org/stamp/stamp. jsp?tp=&arnumber=134508。




[0013] The reference at the following http online location: cva.stanford.edu/classes/ee382c/ee482b/research/jhsu.pdf

> 
[0013] 参考文献位于以下 http 在线位置：cva.stanford.edu/classes/ee382c/ee482b/research/jhsu.pdf




[0014] describes scheduling in which "each input is routed to every output that is requested in the buffer. The randomness in choosing the grant in step 2 ensures that . . . no input-output flow is starved."

> 
[0014] 描述了一种调度方式，其中“每个输入（input）都被路由到缓冲区（buffer）中所请求的每个输出（output）。步骤2中选择授权（grant）的随机性确保……没有任何输入-输出流（input-output flow）被饿死（starved）。”




[0015] Data buffers are described generally in Wikipedia's entry on "Data buffer". The terms fabric and matrix are used in the art (e.g. in the following https www location: sdx-central.com/networking/virtualization/definitions/what-is-networking-switch-fabric/) to refer to the topology of a

> 
[0015] 数据缓冲区 (Data buffer) 在维基百科的“数据缓冲区”条目中进行了概括性描述。本领域中使用术语交换结构 (fabric) 和矩阵 (matrix)（例如在以下网址：sdx-central.com/networking/virtualization/definitions/what-is-networking-switch-fabric/ 中）来指代一种……的拓扑结构。




switch (e.g. the IQ switch described herein) which determines which source is routed to which destination.

> 
交换机（switch，例如本文所述的 IQ 交换机（IQ switch）），其确定哪个源（source）被路由到哪个目的端（destination）。




## SUMMARY OF THE DISCLOSURE

[0016] Scheduling algorithms are useful e.g. in crossbar switches.

> 
[0016] 调度算法 (scheduling algorithms) 例如在交叉开关 (crossbar switches) 中是有用的。




[0017] Certain embodiments seek to provide practical high-performance systems, by providing a scheduling algorithm with all or any appropriate subset of the following properties.

> 
[0017] 某些实施例旨在通过提供一种调度算法 (scheduling algorithm) 来提供实用的高性能系统 (practical high-performance systems)，该调度算法具有以下特性 (properties) 的全部或任何适当子集。




[0018] High Throughput: An algorithm that keeps the backlog low in the Virtual Output Queues aka VOQ's; ideally, the algorithm will sustain an offered load up to 100% on each input and output; and/or

> 
[0018] 高吞吐量 (High Throughput)：一种使虚拟输出队列 (Virtual Output Queues，即 VOQ) 中的积压 (backlog) 保持较低的算法；理想情况下，该算法将在每个输入 (input) 和输出 (output) 上维持高达 100% 的提供负载 (offered load)；和/或




[0019] Starvation Free: The algorithm typically does not allow a non-empty Virtual Output Queue aka VOQ to remain unserved indefinitely; and/or

> 
[0019] 无饥饿 (Starvation Free)：该算法通常不允许非空的虚拟输出队列 (Virtual Output Queue，即 VOQ) 无限期得不到服务；和/或




[0020] Fast: To achieve the highest bandwidth switch, it is desired that the scheduling algorithm does not become the performance bottleneck; the algorithm therefore typically finds a match as quickly as possible; and/or

> 
[0020] 快速：为了实现最高带宽的交换机 (switch)，期望调度算法 (scheduling algorithm) 不会成为性能瓶颈 (performance bottleneck)；因此，该算法通常尽可能快地找到匹配 (match)；和/或




[0021] Convenient to Implement: algorithm which is fast in practice, and may be implemented in special-purpose hardware, preferably within a single chip.

> 
[0021] 便于实现：该算法在实际中运行速度快，并且可在专用硬件 (special-purpose hardware) 中实现，优选地在单芯片 (single chip) 内实现。




[0022] Certain embodiments seek to provide virtual channel RR-LRU iSLIP arbitration, e.g. for "credit at dispatch" switches, which is starvation free. Arbiter apparatus uses an RR-LRU arbitration scheme to make connections, over which to transmit at least one packet through a switch, between input and output ports, and in that RR-LRU arbitration scheme, a first set of arbiters uses a Round Robin (RR) arbitration scheme and a second set of arbiters uses a Least Recently Used (LRU) scheme.

> 
[0022] 一些实施例旨在提供虚拟通道 (virtual channel) RR-LRU iSLIP 仲裁 (arbitration)，例如用于“派发时信用 (credit at dispatch)”交换机 (switch)，该仲裁是无饥饿 (starvation free) 的。仲裁器装置 (arbiter apparatus) 使用 RR-LRU 仲裁方案 (RR-LRU arbitration scheme) 在输入端口 (input ports) 与输出端口 (output ports) 之间建立连接 (connections)，以通过这些连接经由交换机 (switch) 传输至少一个分组 (packet)，并且在该 RR-LRU 仲裁方案中，第一组仲裁器 (first set of arbiters) 使用轮询 (Round Robin, RR) 仲裁方案，第二组仲裁器 (second set of arbiters) 使用最近最少使用 (Least Recently Used, LRU) 方案。




[0023] Certain embodiments seek to provide plural virtual channel specific round robin arbiters such that when credit of any virtual channel runs out, a credit-at-dispatch scheme may mask all requests to that virtual channel's specific round robin arbiter whose round robin pointer may be stuck (frozen) until credit is returned to that virtual channel, thereby to ensure that no VC requests remain unserved indefinitely, thanks to credit-at-dispatch request masking.

> 
[0023] 某些实施例旨在提供多个虚拟通道专用的轮询仲裁器 (virtual channel specific round robin arbiter)，使得当任一虚拟通道 (virtual channel, VC) 的信用 (credit) 耗尽时，按调度信用 (credit-at-dispatch) 方案可屏蔽发往该虚拟通道专用轮询仲裁器的所有请求，该仲裁器的轮询指针 (round robin pointer) 可保持卡住（冻结）状态，直到信用返回该虚拟通道，从而借助按调度信用的请求屏蔽 (credit-at-dispatch request masking) 确保没有 VC 请求会无限期得不到服务。




[0024] Certain embodiments seek to provide arbiter apparatus serving an input queued switch typically having plural input ports and/or plural output ports and/or plural virtual channels and/or credit-based flow control, which typically ensures that at least one, or typically every one of the plural input ports, transmits at most 1 cell at a time, and/or ensures that at least one, or typically every one of, the plural output ports, receives at most 1 cell at a time and/or ensures that at least one (typically each) output port, from among the plural output ports, receives a cell over only 1 virtual channel (VC) (from among the plural virtual channels) at a time, thereby to function as a dispatch unit.

> 
[0024] 某些实施例旨在提供用于输入排队交换机 (input queued switch) 的仲裁器装置 (arbiter apparatus)，该输入排队交换机通常具有多个输入端口 (input ports) 和/或多个输出端口 (output ports) 和/或多个虚拟通道 (virtual channels) 和/或基于信用的流控制 (credit-based flow control)，该仲裁器装置通常确保多个输入端口中的至少一个、或通常每一个一次至多传输1个信元 (cell)，和/或确保多个输出端口中的至少一个、或通常每一个一次至多接收1个信元，和/或确保多个输出端口中的至少一个（通常每个）输出端口一次仅经由1个虚拟通道 (VC)（来自多个虚拟通道中）接收信元，从而用作调度单元 (dispatch unit)。




[0025] At least the following embodiments are included in the scope of the present invention:

> 
[0025] 本发明的范围至少包括以下实施例：




[0026] Embodiment 1. A switching system having plural input ports and plural output ports and comprising: an input queued switch with plural virtual channels, only one of which can, at a given time, access a given output port from among the plural output ports, wherein the input queued switch includes arbiter apparatus which controls the plural input ports and plural output ports to ensure that at least one input port, from among the plural input ports, transmits at most one cell at a time, and also that at least one output port, from among the plural output ports, which receives a cell, receives that cell over only 1 virtual channel (VC) from among the plural virtual channels, and wherein the arbiter apparatus functions as a dispatch unit in which at least one output port, from among the plural output ports, receives at most one cell at a time.

> 
[0026] 实施例1。一种交换系统，具有多个输入端口和多个输出端口，并且包括：一种具有多个虚拟通道 (virtual channels) 的输入排队交换机 (input queued switch)，在给定时间，所述多个虚拟通道中只有一个能够从所述多个输出端口中访问给定输出端口，其中，所述输入排队交换机包括仲裁器装置 (arbiter apparatus)，所述仲裁器装置控制所述多个输入端口和所述多个输出端口，以确保来自所述多个输入端口中的至少一个输入端口一次至多发送一个信元 (cell)，并且还确保来自所述多个输出端口中接收信元的至少一个输出端口仅通过所述多个虚拟通道中的1个虚拟通道 (VC) 接收该信元，并且其中，所述仲裁器装置用作调度单元 (dispatch unit)，在所述调度单元中，来自所述多个输出端口中的至少一个输出端口一次至多接收一个信元。




[0027] Embodiment 2. A system according to any preceding embodiment wherein the arbiter apparatus comprises:

> 
[0027] 实施方案 2 (Embodiment 2)。根据任一前述实施方案 (preceding embodiment) 所述的系统，其中仲裁器装置 (arbiter apparatus) 包括：




[0028] a first set of arbiters which selects, for at least one output port O,

> 
[0028] 第一组仲裁器 (arbiter)，其针对至少一个输出端口 (output port) O 进行选择，




[0029] at least one input port from among the plural input ports; and

> 
[0029] 所述多个输入端口 (plural input ports) 中的至少一个输入端口 (input port)；以及




[0030] at least one virtual channel from among the plural virtual channels characterized in that the at least one input port has at least one queued cell, whose destination is output port \( \mathrm{O} \) , in each of the at least one virtual channel, and

> 
[0030] 多个虚拟信道 (virtual channels) 中的至少一个虚拟信道 (virtual channel)，其特征在于，所述至少一个输入端口 (input port) 在所述至少一个虚拟信道 (virtual channel) 的每一个中具有至少一个排队信元 (queued cell)，其目的地为输出端口 (output port) \( \mathrm{O} \)，并且




[0031] a second set of arbiters, which selects, for each input port I from among the plural input ports, at least one output port \( \mathrm{O} \) , from among the output ports, characterized in that the first set of arbiters selected input port I for output port \( \mathrm{O} \) .

> 
[0031] 第二组仲裁器 (second set of arbiters)，其针对多个输入端口 (input ports) 中的每个输入端口 I，从所述输出端口 (output ports) 中选择至少一个输出端口 \( \mathrm{O} \)，其特征在于，所述第一组仲裁器 (first set of arbiters) 为输出端口 \( \mathrm{O} \) 选择了输入端口 I。




[0032] Embodiment 3. A system according to any preceding embodiment wherein the first set includes, for each of plural output ports, a subset of arbiters to select, at least once, an input port I from among input ports which is requesting that output port as the input port I's destination and a virtual channel \( \mathrm{V} \) from among virtual channels which is requesting that output port as virtual channel V's destination, thereby to provide plural subsets of arbiters.

> 
[0032] 实施例 3。根据任一前述实施例的系统，其中，对于多个输出端口 (output port) 中的每个输出端口，所述第一集合包括仲裁器 (arbiter) 的一个子集，用于至少一次从正在请求将该输出端口作为输入端口 I 的目的地的输入端口 (input port) 中选择输入端口 I，并从正在请求将该输出端口作为虚拟通道 \( \mathrm{V} \) 的目的地的虚拟通道 (virtual channel) 中选择虚拟通道 \( \mathrm{V} \)，从而提供多个仲裁器子集。




[0033] Embodiment 4. A system according to any preceding embodiment wherein at least one subset of arbiters includes an arbiter per virtual channel, thereby to define a DV arbiter per virtual channel, thus providing plural DV arbiters.

> 
[0033] 实施例4。根据任一前述实施例所述的系统，其中至少一个仲裁器 (arbiter) 子集包括每个虚拟信道 (virtual channel) 一个仲裁器，从而针对每个虚拟信道定义一个DV仲裁器 (DV arbiter)，由此提供多个DV仲裁器。




[0034] Embodiment 5. A system according to any preceding embodiment wherein the at least one subset of arbiters also includes virtual channel select logic to select among the plural arbiters.

> 
[0034] 实施例5。根据任一前述实施例所述的系统，其中所述仲裁器的至少一个子集还包括虚拟通道选择逻辑 (virtual channel select logic)，以在所述多个仲裁器之间进行选择。




[0035] Embodiment 6. A system according to any preceding embodiment wherein plural input port requests all to a single virtual channel and whose destinations all comprise a single output port, are all connected to a single DV arbiter in a single subset of arbiters, whereas input port requests to different virtual channels, but whose destinations all comprise a single output port, are connected to different DV arbiters in a single subset of arbiters.

> 
[0035] 实施例6。根据任一前述实施例所述的系统，其中，全部指向单个虚拟通道 (virtual channel) 且其目的地均包括单个输出端口 (output port) 的多个输入端口请求 (input port requests)，均连接到单个仲裁器子集 (subset of arbiters) 中的单个 DV 仲裁器 (DV arbiter)；而指向不同虚拟通道、但其目的地均包括单个输出端口的输入端口请求，则连接到单个仲裁器子集中的不同 DV 仲裁器。




[0036] Embodiment 7. A system according to any preceding embodiment wherein at least one DV arbiter uses an arbitration scheme to select among input ports, and wherein the arbitration scheme used by the DV arbiter comprises a Round-robin scheme which uses circular priority to grant the requests.

> 
[0036] 实施例 7。根据任一前述实施例所述的系统，其中至少一个 DV 仲裁器 (DV arbiter) 使用仲裁方案 (arbitration scheme) 在多个输入端口 (input ports) 之间进行选择，并且其中该 DV 仲裁器所使用的仲裁方案包括轮询方案 (Round-robin scheme)，该轮询方案使用循环优先级 (circular priority) 来准许请求。




[0037] Embodiment 8. A system according to any preceding embodiment wherein the DV arbiter updates the circular priority only after receiving an accept, from the second set of arbiters, through the virtual channel select logic.

> 
[0037] 实施例8。一种根据任一前述实施例所述的系统，其中所述DV仲裁器 (DV arbiter) 仅在经由所述虚拟通道选择逻辑 (virtual channel select logic) 从所述第二组仲裁器 (second set of arbiters) 接收到接受 (accept) 之后，才更新所述循环优先级 (circular priority)。




[0038] Embodiment 9. A system according to any preceding embodiment wherein the virtual channel select logic uses an arbitration scheme to select a DV arbiter to pass a granted input port, from among the plural input ports, to the second set of arbiters, from among plural DV arbiters which each have a granted source.

> 
[0038] 实施例 9。根据任一前述实施例的系统 (system)，其中虚拟通道选择逻辑 (virtual channel select logic) 使用仲裁方案 (arbitration scheme)，从多个 DV 仲裁器 (DV arbiters) 中选择一个 DV 仲裁器 (DV arbiter)，以将多个输入端口 (input ports) 中的已获授权输入端口 (granted input port) 传递给第二组仲裁器 (second set of arbiters)，所述多个 DV 仲裁器 (DV arbiters) 每个都具有已获授权的源 (granted source)。




[0039] Embodiment 10. A system according to any preceding embodiment wherein the arbitration scheme used by the virtual channel select logic comprises a round robin arbitration scheme.

> 
[0039] 实施例10. 根据任一前述实施例所述的系统，其中虚拟通道选择逻辑 (virtual channel select logic) 所使用的仲裁方案 (arbitration scheme) 包括轮询仲裁方案 (round robin arbitration scheme)。




[0040] Embodiment 11. A system according to any preceding embodiment wherein the DV arbiter selected by the virtual channel select logic generates a WRAP signal when all active input ports in that DV arbiter are granted or before again granting an input port.

> 
[0040] 实施例11。根据任一前述实施例所述的系统，其中由虚拟通道选择逻辑 (virtual channel select logic) 所选择的DV仲裁器 (DV arbiter) 在该DV仲裁器中的所有活跃输入端口 (active input ports) 均被授权时，或在再次授权某一输入端口 (input port) 之前，生成WRAP信号 (WRAP signal)。




[0041] Embodiment 12. A system according to any preceding embodiment wherein once the VC select logic has selected a DV arbiter, thereby to define a currently selected DV arbiter, the VC select logic moves to a new DV arbiter only after receiving a WRAP signal from the currently selected DV arbiter.

> 
[0041] 实施例12. 一种根据任一前述实施例的系统，其中一旦虚拟信道选择逻辑（VC select logic）已选择DV仲裁器（DV arbiter），从而限定当前选中的DV仲裁器，则该VC选择逻辑（VC select logic）仅在从当前选中的DV仲裁器接收到WRAP信号（WRAP signal）之后，才转到新的DV仲裁器。




[0042] Embodiment 13. A system according to any preceding embodiment wherein the virtual channel select logic passes an accept to a selected DV arbiter, when and only when the second set of arbiters accepts a grant from the first set of arbiters.

> 
[0042] 实施例 13。根据任一前述实施例所述的系统，其中所述虚拟通道选择逻辑 (virtual channel select logic) 当且仅当所述第二组仲裁器 (second set of arbiters) 接受来自所述第一组仲裁器 (first set of arbiters) 的授权 (grant) 时，向选定的 DV 仲裁器 (DV arbiter) 传递接受 (accept)。




[0043] Embodiment 14. A system according to any preceding embodiment wherein at least one arbiter in the second set of arbiters uses a priority scheme in which a request, which has a given priority, receives a grant before other requests, which have priorities lower than the given priority, receive grants.

> 
[0043] 实施例 14. 根据任一前述实施例的系统，其中，第二组仲裁器 (arbiter) 中的至少一个仲裁器使用优先级方案 (priority scheme)，其中，具有给定优先级的请求 (request) 先于优先级低于该给定优先级的其他请求获得授权 (grant)。




[0044] Embodiment 15. A system according to any preceding embodiment wherein the switch uses credit-based flow control, whereby packets are transmitted to an output port, from among the output ports, only when buffer space is known to exist at the destination of the output port, to avoid packet drop in at least one switch.

> 
[0044] 实施例 15。根据任一前述实施例的系统，其中所述交换机 (switch) 使用基于信用的流控 (credit-based flow control)，由此，仅当已知所述输出端口 (output port) 的目的地处存在缓冲空间 (buffer space) 时，才将分组 (packet) 传输到所述多个输出端口中的一个输出端口，以避免至少一个交换机中的分组丢弃 (packet drop)。




[0045] Embodiment 16. A system according to any preceding embodiment wherein, to support the credit-based flow control, the switch maintains a counter for every destination per virtual channel, which keeps track of buffer space per destination by decrementing the counter for every packet sent to a given destination and incrementing the counter for every credit returned from the given destination, and wherein credits are returned from a destination D from among the output ports, whenever a destination buffer at destination D is freed up.

> 
[0045] 实施例 16. 根据任一前述实施例的系统，其中，为了支持基于信用的流控制 (credit-based flow control)，交换机 (switch) 针对每个虚拟通道 (virtual channel) 的每个目的地 (destination) 维护一个计数器 (counter)，该计数器通过以下方式跟踪每个目的地的缓冲空间 (buffer space)：对于发送到给定目的地的每个分组 (packet)，递减该计数器；并且对于从该给定目的地返回的每个信用 (credit)，递增该计数器；并且其中，每当目的地 D 处的目的地缓冲区 (destination buffer) 被释放时，信用就从输出端口 (output port) 中的目的地 D 返回。




[0046] Embodiment 17. A system according to any preceding embodiment wherein Virtual Output Queues store incoming packets, and wherein each destination's and virtual channel's credit counter generates a ready indication whenever a given destination and a given virtual channel have enough credit to accommodate a packet, and wherein, when the ready indication is asserted, requests to transmit packets through the switch in all input ports' Virtual Output Queue of the destination and virtual channel are exposed to the dispatch unit, else all requests to transmit packets through the switch are masked, thereby to provide a "credit at dispatch" scheme of credit-based flow control.

> 
[0046] 实施例 17。根据任一前述实施例所述的系统，其中虚拟输出队列 (Virtual Output Queues) 存储传入分组 (packets)，并且其中每个目的地和虚拟通道 (virtual channel) 的信用计数器 (credit counter) 在给定目的地和给定虚拟通道具有足够信用以容纳一个分组时生成就绪指示 (ready indication)，并且其中，当该就绪指示被断言 (asserted) 时，在所述目的地和虚拟通道的所有输入端口的虚拟输出队列中通过交换机传输分组的请求被暴露给调度单元 (dispatch unit)，否则所有通过交换机传输分组的请求被屏蔽 (masked)，从而提供基于信用 (credit-based) 流控的“调度时信用” (credit at dispatch) 方案。




[0047] Embodiment 18. A switching method comprising: [0048] providing an input queued switch with plural virtual channels, only one of which can, at a given time, access a given output port from among plural output ports; and

> 
[0047] 实施例 18。一种交换方法 (switching method)，包括：[0048] 提供具有多个虚拟通道 (virtual channels) 的输入排队交换机 (input queued switch)，在给定时间，所述多个虚拟通道中只有一个能够访问多个输出端口 (output ports) 中的给定输出端口 (output port)；以及




[0049] using an arbiter apparatus to control plural input ports and the plural output ports, to ensure that at least one input port, from among the plural input ports, transmits at most one cell at a time, and also that at least one output port, from among the plural output ports, which receives a cell, receives that cell over only one virtual channel (VC) from among the plural virtual channels,

> 
[0049] 使用仲裁器装置 (arbiter apparatus) 控制多个输入端口 (input ports) 和多个输出端口 (output ports)，以确保所述多个输入端口中的至少一个输入端口一次至多传输一个信元 (cell)，并且还确保所述多个输出端口中接收信元的至少一个输出端口仅经由所述多个虚拟通道 (virtual channels, VC) 中的一条虚拟通道 (VC) 接收该信元，




[0050] thereby to function as a dispatch unit in which at least one output port, from among the plural output ports, receives at most one cell at a time.

> 
[0050] 由此用作调度单元 (dispatch unit)，其中在多个输出端口 (output port) 中的至少一个输出端口每次至多接收一个信元 (cell)。




[0051] Embodiment 19. A system according to any preceding embodiment wherein the system has \( \mathrm{N} \) inputs, \( \mathrm{M} \) outputs, and K virtual channels and wherein the arbiter apparatus finds a set of up to min (M, N) cells to transmit over the switch.

> 
[0051] 实施例 19。根据任一前述实施例所述的系统，其中所述系统具有 \( \mathrm{N} \) 个输入 (input)、\( \mathrm{M} \) 个输出 (output) 和 K 个虚拟通道 (virtual channel)，并且其中仲裁器装置 (arbiter apparatus) 找出一组至多 min (M, N) 个要通过交换机 (switch) 传输的信元 (cell)。




[0052] Embodiment 20. A system according to any preceding embodiment and wherein the priority scheme comprises a round robin scheme.

> 
[0052] 实施例20。根据任一前述实施例所述的系统，并且其中所述优先级方案 (priority scheme) 包括轮询方案 (round robin scheme)。




[0053] Embodiment 21. A system according to any preceding embodiment and wherein the priority scheme comprises a Least Recently Used (LRU) scheme in which at least one request which got a grant less recently, has higher priority relative to requests which got grants more recently.

> 
[0053] 实施例21. 根据任一前述实施例的系统，其中所述优先级方案包括最近最少使用 (Least Recently Used, LRU) 方案，其中至少一个较不近期获得授权的请求相对于较近期获得授权的请求具有更高优先级。




[0054] Embodiment 22. A system according to any preceding embodiment wherein, to support the credit-based flow control, the switch maintains a counter for every destination per virtual channel, which keeps track of buffer space per destination by incrementing the counter for every packet sent to a given destination, and decrementing the counter for every credit returned from the given destination and wherein credits are returned from a destination D from among the output ports, whenever a destination buffer at destination D is freed up.

> 
[0054] 实施例 22。根据任一前述实施例的系统，其中，为了支持基于信用的流控 (credit-based flow control)，交换机 (switch) 为每个虚拟通道 (virtual channel) 的每个目的端 (destination) 维护一个计数器 (counter)，该计数器通过以下方式跟踪每个目的端的缓冲区空间：每当向给定目的端发送一个分组 (packet) 时使该计数器递增，并且每当从该给定目的端返回一个信用 (credit) 时使该计数器递减；并且其中，每当目的端 D 处的目的端缓冲区 (destination buffer) 被释放时，信用就从多个输出端口 (output port) 中的目的端 D 返回。




[0055] Embodiment 23. A system according to any preceding embodiment wherein the virtual channel select logic does not pass the given virtual channel's DV arbiter's grants when the ready indication is not high.

> 
实施例 23。一种根据任一前述实施例所述的系统，其中当就绪指示 (ready indication) 不为高时，虚拟通道选择逻辑 (virtual channel select logic) 不传递给定虚拟通道 (virtual channel) 的 DV 仲裁器 (DV arbiter) 的授权 (grants)。




[0056] Embodiment 24. A system according to any preceding embodiment wherein the DV arbiter does not grant inputs when the ready indication is not high.

> 
[0056] 实施例24. 根据任一前述实施例所述的系统，其中当就绪指示 (ready indication) 不为高时，DV仲裁器 (DV arbiter) 不授予输入。




[0057] Embodiment 25. A system according to any preceding embodiment wherein the counter is incremented each time a packet is sent to the given destination and is decremented each time a credit returns from the given destination.

> 
[0057] 实施例25。一种根据任一前述实施例的系统，其中每次将分组 (packet) 发送到给定目的地 (destination) 时，计数器 (counter) 递增；每次从该给定目的地返回信用 (credit) 时，计数器递减。




[0058] Embodiment 26. A system according to any preceding embodiment wherein at least one arbiter, corresponding to a source \( \mathrm{S} \) , in the second set of arbiters, uses a priority scheme to accept at least one grant, from among plural grants to source S.

> 
[0058] 实施例26。一种根据任一前述实施例的系统，其中，第二组仲裁器 (second set of arbiters) 中对应于源 (source) \(\mathrm{S}\) 的至少一个仲裁器 (arbiter) 使用优先级方案 (priority scheme)，从对源 S 的多个授权 (grant) 中接受至少一个授权 (grant)。




[0059] Embodiment 27. A system according to any preceding embodiment wherein at least one arbiter in the second set of arbiters uses a priority scheme to accept a grant from among the grants of DCS which have granted to this source.

> 
[0059] 实施例27. 一种根据任一前述实施例所述的系统，其中第二组仲裁器 (arbiter) 中的至少一个仲裁器使用优先级方案 (priority scheme)，从 DCS (Destination Choose Source) 已向该源 (source) 授予的授权 (grant) 中接受一个授权。




[0060] Embodiment 28. A system according to any preceding embodiment wherein the arbiter apparatus ensures that each input port, from among the plural input ports, transmits at most one cell at a time, and also that each output port, from among the plural output ports, which receives a cell, receives that cell over only 1 virtual channel (VC) from among the plural virtual channels, and wherein the arbiter apparatus functions as a dispatch unit in which each output port, from among the plural output ports, receives at most one cell at a time.

> 
[0060] 实施例 28. 根据任一前述实施例的系统，其中仲裁器装置 (arbiter apparatus) 确保多个输入端口 (input port) 中的每个输入端口一次至多发送一个信元 (cell)，并且还确保多个输出端口 (output port) 中接收信元的每个输出端口仅通过多个虚拟通道 (virtual channel, VC) 中的 1 个虚拟通道 (VC) 接收该信元，并且其中该仲裁器装置用作调度单元 (dispatch unit)，在该调度单元中，多个输出端口中的每个输出端口一次至多接收一个信元。




[0061] Embodiment 29. A switching method comprising, in an input queued switch with plural virtual channels, only one of which can, at a given time, access a given output port from among plural output ports:

> 
[0061] 实施例29。一种交换方法 (switching method)，包括：在具有多个虚拟通道 (virtual channels) 的输入排队交换机 (input queued switch) 中，所述多个虚拟通道中在给定时间只有一个能够访问多个输出端口 (output ports) 中的给定输出端口：




[0062] controlling plural input ports and the plural output ports, to ensure that at least one input port, from among the plural input ports, transmits at most one cell at a time, and also that at least one output port, from among the plural output ports, which receives a cell, receives that cell over only one virtual channel (VC) from among the plural virtual channels,

> 
[0062] 控制多个输入端口 (input ports) 和多个输出端口 (output ports)，以确保多个输入端口中的至少一个输入端口一次至多发送一个信元 (cell)，并且还确保多个输出端口中的至少一个接收信元的输出端口仅经由多个虚拟通道 (virtual channel, VC) 中的一个虚拟通道接收该信元，




[0063] whereby at least one output port, from among the plural output ports, receives at most one cell at a time.

> 
[0063] 由此，多个输出端口 (output ports) 中的至少一个输出端口 (output port) 一次至多接收一个信元 (cell)。




[0064] The following terms may be construed either in accordance with any appropriate definition thereof appearing in literature in the relevant field of technology or in accordance with the specification, or to include in their respective scopes, the following:

> 
[0064] 以下术语可以根据相关技术领域文献中出现的任何适当定义进行解释，或根据说明书进行解释，或者在其各自范围内包括以下内容：




[0065] Arbiters: include electronic devices that allocate access to shared resources. Arbiters mentioned herein may comprise synchronous arbiters. Typically, each arbiter herein is a 2D arbiter aka "2D ARB".

> 
[0065] 仲裁器 (arbiter)：包括分配对共享资源的访问权的电子设备 (electronic device)。本文提到的仲裁器 (arbiter) 可包括同步仲裁器 (synchronous arbiter)。通常，本文中的每个仲裁器 (arbiter) 是二维仲裁器 (2D arbiter)，又称“2D ARB”。




[0066] Arbitration scheme: intended to include any scheme which determines the efficiency of (say) a crossbar switch. Commonly used arbitration schemes are Round Robin (RR), Least Recently Used (LRU).

> 
[0066] 仲裁方案 (Arbitration scheme)：旨在包括任何确定（例如）交叉开关 (crossbar switch) 效率的方案。常用的仲裁方案有轮询 (Round Robin, RR)、最近最少使用 (Least Recently Used, LRU)。




[0067] Arbitration e.g. VOQ arbitration: intended to include scheduling of virtual output queues typically including resolving plural concurrent access wishes.

> 
[0067] 仲裁 (arbitration)，例如虚拟输出队列仲裁 (VOQ arbitration)：旨在包括对虚拟输出队列 (virtual output queues, VOQ) 的调度，通常包括解决多个并发访问请求。




[0068] Space: intended to include availability of a resource.

> 
[0068] 空间 (Space)：旨在包括资源的可用性。




[0069] Area: intended to include a Si (silicon) area where a given resource may be implemented in a given design.

> 
[0069] 面积 (Area)：旨在包括在给定设计中可实现给定资源的 Si（硅）面积。




[0070] Credit: An available resource at a given space. Flow controls are used to prevent any packet drop within switches. In creditor-based flow control, packets are dispatched to destination if destination is guaranteed to have space or credit to accommodate the packet. Thus, credit may be due to an interface protocol used to implement a given resource.

> 
[0070] 信用 (Credit)：给定空间中的可用资源。流控 (flow control) 用于防止交换机 (switch) 内发生任何丢包 (packet drop)。在基于信用方 (creditor-based) 的流控 (flow control) 中，如果保证目的地有空间或信用 (credit) 来容纳分组 (packet)，则将分组 (packet) 派发到目的地。因此，信用 (credit) 可能来自用于实现给定资源的接口协议 (interface protocol)。




[0071] DCS set or DCS: In arbiter apparatus, a first set of arbiters which selects at least one source and at least one virtual channel requesting at least one destination.

> 
[0071] DCS 集或 DCS (DCS set or DCS)：在仲裁器装置 (arbiter apparatus) 中，第一组仲裁器 (first set of arbiters) 选择请求至少一个目的地 (destination) 的至少一个源 (source) 和至少一个虚拟通道 (virtual channel)。




[0072] SCD set or SCD: a second set of arbiters which typically selects among destinations which have selected at least one source.

> 
[0072] SCD 集合 (SCD set) 或 SCD (SCD)：第二组仲裁器 (arbiter)，其通常在选择至少一个源 (source) 的目的地 (destination) 之间进行选择。




[0073] Destination DCS: in the first set, a subset of arbiters, for each of plural destinations, which may select, at least once, a source from among sources requesting that destination and a virtual channel from among virtual channels requesting that destination. Typically, there are plural subsets of arbiters, thus plural destination DCSs.

> 
[0073] 目的地 DCS (Destination DCS)：在第一组中，仲裁器 (arbiter) 的一个子集针对多个目的地 (destination) 中的每一个，可至少一次从请求该目的地的源 (source) 中选择一个源，并从请求该目的地的虚拟通道 (virtual channel) 中选择一个虚拟通道。通常，存在多个仲裁器子集，因而存在多个目的地 DCS。




[0074] DV arbiter: Typically at least one subset of arbiters includes an arbiter (aka DV arbiter) per virtual channel, which typically yields plural arbiters (aka plural DV arbiters).

> 
[0074] DV 仲裁器 (DV arbiter)：通常，至少一个仲裁器 (arbiter) 子集包括每个虚拟通道 (virtual channel) 一个仲裁器（也称为 DV 仲裁器 (DV arbiter)），这通常产生多个仲裁器（也称为多个 DV 仲裁器 (plural DV arbiters)）。




[0075] Credit counter: A switch typically uses credit-based flow control, in which packets are transmitted to a destination only when buffer space is known to exist at the destination. The switch typically maintains a counter (aka credit counter) to support the credit-based flow control, for every destination per virtual channel.

> 
[0075] 信用计数器 (credit counter)：交换机 (switch) 通常使用基于信用的流量控制 (credit-based flow control)，其中仅当已知目的地 (destination) 存在缓冲区空间 (buffer space) 时，才会将分组 (packet) 发送到该目的地。交换机通常为每个虚拟通道 (virtual channel) 的每个目的地维护一个计数器（也称为信用计数器 (credit counter)），以支持基于信用的流量控制。




[0076] iSLIP: referred to herein as one example of a round-robin matching algorithm or of an iterative round-robin scheduling algorithm.

> 
[0076] iSLIP：本文将其作为轮询匹配算法 (round-robin matching algorithm) 或迭代轮询调度算法 (iterative round-robin scheduling algorithm) 的一个示例。




[0077] iSLIP arbitration: According to the reference at the following online http location: cva.stanford.edu/classes/ ee382c/ee482b/research/jhsu.pdf:

> 
[0077] iSLIP 仲裁 (iSLIP arbitration)：根据以下在线 http 位置的参考文献：cva.stanford.edu/classes/ ee382c/ee482b/research/jhsu.pdf：




[0078] "ISLIP steps . . . are:

> 
[0078] “迭代轮询匹配（iSLIP）的步骤……为：




[0079] 1. Request. Each input sends a request to every output for which it has a queued cell.

> 
[0079] 1. 请求 (Request)。每个输入 (input) 向每个输出 (output) 发送请求 (request)，只要该输入有一个要发往该输出的排队信元 (queued cell)。




[0080] 2. Grant. If an output receives any requests, it chooses the one that appears next in a fixed, round-robin schedule starting from the highest priority element. The output notifies each input whether or not its request was granted. The pointer to the highest priority element of the round-robin schedule is incremented (modulo N) to one location beyond the granted input if and only if the grant is accepted in Step 3.

> 
[0080] 2. 授权 (Grant)。如果某个输出端口 (output port) 收到任何请求 (request)，则它从最高优先级元素 (highest priority element) 开始，在固定的轮询调度 (round-robin schedule) 中选择下一个出现的那个请求。该输出端口 (output port) 通知每个输入端口 (input port) 其请求 (request) 是否被授权 (granted)。当且仅当该授权 (grant) 在步骤 3 中被接受时，指向轮询调度 (round-robin schedule) 的最高优先级元素 (highest priority element) 的指针 (pointer) 才会递增（模 N (modulo N)）至被授权输入端口 (granted input) 之后的一个位置。




[0081] 3. Accept. If an input receives a grant, it accepts the one that appears next in a fixed, round-robin schedule starting from the highest priority element. The pointer to the highest priority element of the round robin schedule is incremented (modulo) \( \mathrm{N} \) to one location beyond the accepted output."

> 
[0081] 3. 接受 (Accept)。如果某个输入 (input) 收到授权 (grant)，则它接受从最高优先级元素 (highest priority element) 开始按固定轮询调度 (round-robin schedule) 出现的下一个授权。轮询调度中最高优先级元素的指针 (pointer) 按模 \( \mathrm{N} \) 递增到所接受输出 (accepted output) 之后的一个位置。




[0082] Thus typically, iSLIP uses round robin arbitration. [0083] The following online location: nms.lcs.mit.edu/ 6829-papers/islip-ton.pdf also describes an iSLIP algorithm.

> 
[0082] 因此，iSLIP 通常使用轮询仲裁 (round robin arbitration)。[0083] 以下在线位置：nms.lcs.mit.edu/ 6829-papers/islip-ton.pdf 也描述了一种 iSLIP 算法。




[0084] RR-LRU iSLIP arbitration: Least Recently Used (LRU) and Round Robin (RR) arbitration schemes are known. In conventional nomenclature for iSLIP arbitration schemes, the DCS arbitration scheme precedes the SCD arbitration scheme. For example, IRR-LRU iSLIP means the DCS has an RR aka round robin arbitration scheme whereas the SCD has an LRU scheme. It is appreciated that the LRU-LRU iSLIP arbitration scheme suffers from severe performance loss hence is from that point of view at least, undesirable compared to the RR-LRU iSLIP arbitration scheme on which embodiments herein are focused.

> 
[0084] RR-LRU iSLIP 仲裁：最近最少使用 (Least Recently Used, LRU) 和轮询 (Round Robin, RR) 仲裁方案是已知的。在 iSLIP 仲裁方案的传统命名法中，目的地选择源 (Destination Choose Source, DCS) 仲裁方案先于源选择目的地 (Source Choose Destination, SCD) 仲裁方案。例如，IRR-LRU iSLIP 表示 DCS 具有 RR（即轮询 (round robin)）仲裁方案，而 SCD 具有 LRU 方案。应当理解，LRU-LRU iSLIP 仲裁方案会遭受严重的性能损失，因此至少从该角度来看，与本文实施例所关注的 RR-LRU iSLIP 仲裁方案相比，其是不期望的。




[0085] A "request" (e.g. to transmit packets through a switch, or a virtual channel "requesting" a destination) occurs in iSLIP arbitration in which there is a "request" stage during which each input port sends a request to at least one (typically each) output port \( \mathrm{O} \) for which that input port has at least one queued cell whose destination is \( \mathrm{O} \) . According to certain embodiments, each virtual channel (VC) of each input port sends a request to at least one (typically each) output port \( \mathrm{O} \) for which that virtual channel (VC) of that input port has at least one queued cell whose destination is \( \mathrm{O} \) .

> 
[0085] 在 iSLIP 仲裁 (iSLIP arbitration) 中会出现“请求” (request)（例如，通过交换机 (switch) 传输分组 (packet)，或虚拟通道 (virtual channel) “请求”某个目的地），其中存在一个“请求”阶段 (request stage)，在该阶段中，每个输入端口 (input port) 向至少一个（通常为每一个）满足以下条件的输出端口 (output port) \( \mathrm{O} \) 发送请求：该输入端口具有至少一个目的地为 \( \mathrm{O} \) 的排队信元 (queued cell)。根据某些实施例，每个输入端口的每个虚拟通道 (virtual channel, VC) 向至少一个（通常为每一个）满足以下条件的输出端口 \( \mathrm{O} \) 发送请求：该输入端口的该虚拟通道 (VC) 具有至少一个目的地为 \( \mathrm{O} \) 的排队信元 (queued cell)。




[0086] A request is "active" when, for a given destination and a given virtual channel, the request is waiting to be served or dispatched (as opposed to a request which has already been dispatched which is no longer "active".

> 
[0086] 对于给定目的地 (destination) 和给定虚拟通道 (virtual channel)，当请求 (request) 正在等待被服务或派发 (dispatch) 时，该请求即为“活跃 (active)”（与之相对，已经派发的请求不再是“活跃 (active)”）。




[0087] Cell: plural portions of a packet; cells are the granularity at which a switching system works.

> 
[0087] 信元 (cell)：数据包 (packet) 的多个部分；信元 (cell) 是交换系统 (switching system) 工作所采用的粒度。




[0088] Circular priority: In round robin schemes, requests are typically granted in a circular priority, starting from the request adjacent or next to or coming after the most recently granted request.

> 
[0088] 循环优先级 (circular priority)：在轮询 (round robin) 方案中，请求通常按循环优先级 (circular priority) 被授权，从紧邻、紧接或位于最近一次被授权请求之后的请求开始。




[0089] "Pre-creditor" crediting scheme: typically, Virtual Output Queues aka VOQs store incoming requests. A credit counter generates "ready" whenever a destination corresponding to that credit counter has enough credit to accommodate a request. In a typical "pre-creditor" crediting scheme, aka "pre creditor scheme", credit-based flow control is supported by crediting incoming requests in Virtual Output Queues and placing the incoming requests in a ready queue by deducting credit from the credit counter. The dispatch unit dispatches the packets in the ready queue based on a suitable arbitration scheme e.g. as described herein. The LRU arbitration scheme may be used to credit requests. This typically increases buffer size(credit) needed at destination hence area significantly because:

> 
[0089] “预授信 (pre-creditor)”信用方案：通常，虚拟输出队列 (Virtual Output Queue, VOQ)（又称 VOQ）存储传入请求。每当与该信用计数器对应的目的地具有足够信用以容纳一个请求时，信用计数器就生成“就绪 (ready)”信号。在典型的“预授信 (pre-creditor)”信用方案（又称“预授信方案 (pre creditor scheme)”）中，基于信用的流控 (credit-based flow control) 通过以下方式支持：对虚拟输出队列中的传入请求进行信用记账，并通过从信用计数器扣除信用而将传入请求放入就绪队列 (ready queue)。调度单元 (dispatch unit) 基于合适的仲裁方案 (arbitration scheme)（例如如本文所述）来调度就绪队列中的分组 (packet)。最近最少使用 (Least Recently Used, LRU) 仲裁方案可用于为请求授予信用。这通常会增加目的地所需的缓冲区大小（信用），并因此显著增加面积，因为：




[0090] Credits are consumed before dispatching and/or

> 
[0090] 信用 (credit) 在派发 (dispatching) 之前被消耗，和/或




[0091] Ready queue increases the structural latency and/or

> 
[0091] 就绪队列 (ready queue) 会增加结构性延迟 (structural latency) 和/或




[0092] Destination typically needs extra credit (buffer space) in order to credit all Virtual Output Queue requests.

> 
[0092] 目的端 (Destination) 通常需要额外信用 (credit)（缓冲空间 (buffer space)），以便为所有虚拟输出队列 (Virtual Output Queue) 请求授予信用。




[0093] "Credit at dispatch": a scheme in which credit counter/s generates "ready" (a ready indication) whenever a given destination has enough credit to accommodate a request. only when "ready" is asserted, are requests from sources exposed to a dispatch unit. Credit counters may be per destination per virtual channel (VC) and may mask/ unmask requests in corresponding virtual channels (VC's) corresponding destination Virtual Output Queue.

> 
[0093] “派发时信用” (Credit at dispatch)：一种方案，其中信用计数器 (credit counter/s) 在给定目的地具有足够信用以容纳请求时生成“就绪” (ready)（即就绪指示 (ready indication)）。仅当“就绪” (ready) 被置位时，来自源 (source) 的请求才会被暴露给派发单元 (dispatch unit)。信用计数器 (credit counter/s) 可按目的地、按虚拟通道 (VC) 设置，并且可屏蔽/取消屏蔽相应虚拟通道 (VC) 的、对应目的地的虚拟输出队列 (Virtual Output Queue, VOQ) 中的请求。




[0094] Dispatcher: is intended to include a scheduler comprising a scheduling algorithm running on a hardware processor, or 2D ARB as described herein. The dispatcher may, in addition to the Scheduler, include a fabric (matrix) unit e.g. as shown in FIG. 1.

> 
[0094] 分派器 (Dispatcher)：旨在包括调度器 (Scheduler)，该调度器包括在硬件处理器上运行的调度算法，或本文所述的二维仲裁器 (2D ARB)。除调度器 (Scheduler) 之外，分派器 (Dispatcher) 还可包括交换结构（矩阵）单元 (fabric (matrix) unit)，例如如图 1 所示。




[0095] Fabric: A diagram of a fabric is available at the following https link: etherealmind.com/wp-content/uploads/ 2011/07/what-switch-fabric-pt2-6.jpg

> 
[0095] 交换结构 (fabric)：交换结构的示意图可在以下 https 链接获取：etherealmind.com/wp-content/uploads/ 2011/07/what-switch-fabric-pt2-6.jpg




[0096] GPU: graphics processing unit

> 
[0096] 图形处理器 (GPU)：图形处理单元 (graphics processing unit)




[0097] Si: silicon

> 
[0097] Si：硅 (silicon)




[0098] Performance: may include a rate at which packet transmission occurs in a given switching system.

> 
[0098] 性能 (performance)：可以包括在给定交换系统 (switching system) 中发生分组传输 (packet transmission) 的速率。




[0099] Wrap: Typically includes an Indication from arbiter that all active requests have been granted at least once since the beginning of a current arbitration window. The term "Arbitration window" as used herein may refer to a duration of time which elapses between wrap assertions or from reset to a first wrap assertion.

> 
[0099] 回绕 (Wrap)：通常包括来自仲裁器 (arbiter) 的指示 (Indication)，即自当前仲裁窗口 (arbitration window) 开始以来，所有活动请求 (active requests) 已至少被授予 (granted) 一次。本文使用的术语“仲裁窗口 (Arbitration window)”可以指在回绕断言 (wrap assertions) 之间经过的持续时间，或从复位 (reset) 到首次回绕断言 (first wrap assertion) 的持续时间。




[0100] The terms "scheduler", "dispatcher", "dispatch switch" "arbiter" (e.g. 2D arbiter) and "dispatcher unit" may be interchanged herein.

> 
[0100] 术语“调度器 (scheduler)”、“分派器 (dispatcher)”、“分派交换机 (dispatch switch)”、“仲裁器 (arbiter)”（例如二维仲裁器 (2D arbiter)）和“分派单元 (dispatcher unit)”在本文中可以互换使用。




[0101] The term "IQ switch" aka input queued switch typically, e.g. as shown in FIG. 9, includes an input queue and/or a dispatcher or dispatch unit which typically includes an arbiter and/or fabric/matrix, as shown in FIG. 1. A credit flow control block may be provided which may be needed only in a credit based flow control use-case.

> 
[0101] 术语“IQ交换机（IQ switch）”（又称输入排队交换机（input queued switch））通常（例如如图9所示）包括输入队列（input queue）和/或调度器（dispatcher）或调度单元（dispatch unit），其通常包括仲裁器（arbiter）和/或交换结构/矩阵（fabric/matrix），如图1所示。可提供信用流控块（credit flow control block），其可能仅在基于信用的流控用例（credit based flow control use-case）中需要。




[0102] The terms input, "input port" and source may be interchanged herein.

> 
[0102] 术语“输入 (input)”、“输入端口 (input port)”和“源 (source)”在本文中可以互换使用。




[0103] Also, the terms output, "output port", and destination may be interchanged herein.

> 
[0103] 此外，术语输出 (output)、“输出端口 (output port)”和目的地 (destination) 在本文中可以互换使用。




[0104] The terms space, area and credit may be interchanged herein.

> 
[0104] 术语空间 (space)、区域 (area) 和信用 (credit) 在本文中可以互换使用。




## BRIEF DESCRIPTION OF THE DRAWINGS

[0105] FIG. 1 is a simplified block diagram illustration of an input queued switch and associated input ports, output ports and destination buffer, all provided in accordance with certain embodiments. Typically, a given output port is connected to only one destination. This is typically the case for all of the output ports in the switch. Typically, destinations buffer space are not shared among output ports.

> 
[0105] 图1是根据某些实施例提供的输入排队交换机 (input queued switch) 以及相关输入端口 (input port)、输出端口 (output port) 和目的地缓冲区 (destination buffer) 的简化框图图示。通常，给定输出端口仅连接到一个目的地 (destination)。交换机中的所有输出端口通常均如此。通常，目的地缓冲区空间 (destination buffer space) 不在输出端口之间共享。




[0106] FIG. 2 is a simplified block diagram illustration of an input queued switch as a node interconnected with other nodes in a network, e.g. via physical channels which connect nodes, all provided in accordance with certain embodiments. Each node, e.g. computer/memory/network switches (switching system), typically generates and/or consumes and/or reroutes packets and/or cells and/or other information.

> 
[0106] 图 2 是输入排队交换机 (input queued switch) 的简化框图图示，该交换机作为节点 (node) 在网络中与其他节点互连，例如经由连接节点的物理通道 (physical channel) 互连，所有这些均根据某些实施例提供。每个节点，例如计算机/存储器/网络交换机（交换系统 (switching system)），通常生成和/或消耗和/或重新路由分组 (packet) 和/或信元 (cell) 和/或其它信息。




[0107] FIG. 3 is a simplified block diagram illustration of an input queued switch with multiple virtual channels and credit-based flow control ("credit at dispatch") provided in accordance with certain embodiments, which may be used standalone or in any context shown or described herein.

> 
[0107] 图3 (FIG. 3) 是根据某些实施例提供的、具有多个虚拟通道 (virtual channels) 和基于信用的流控制 (credit-based flow control)（“调度时信用 (credit at dispatch)”）的输入队列交换机 (input queued switch) 的简化框图说明，其可单独使用，或用于本文所示或所述的任何上下文中。




[0108] FIG. 4 is a simplified block diagram illustration of a Credit at Dispatch scheme for credit-based flow control, as provided in accordance with certain embodiments, which may be used standalone or in any context shown or described herein (e.g. to implement the "credit at dispatch" of the switch in FIG. 3).

> 
[0108] 图4是根据某些实施例提供的、用于基于信用的流控 (credit-based flow control) 的调度时信用 (Credit at Dispatch) 方案的简化框图 (block diagram) 说明，该方案可独立使用，也可用于本文所示或描述的任何上下文中（例如，用于实现图3中交换机 (switch) 的“调度时信用 (credit at dispatch)”）。




[0109] FIG. 5 is a simplified block diagram illustration of a Dispatch Unit (2-D arbiter) for \( \mathrm{N} \times \mathrm{M} \) switch with \( \mathrm{K} \) virtual channels (VC's), provided in accordance with certain embodiments, which may be used standalone or in any context shown or described herein.

> 
[0109] 图 5 是根据某些实施例提供的、用于具有 \( \mathrm{K} \) 个虚拟通道 (VC) 的 \( \mathrm{N} \times \mathrm{M} \) 交换机 (switch) 的调度单元 (Dispatch Unit)（二维仲裁器 (2-D arbiter)）的简化框图图示，其可单独使用，或用于本文所示或所述的任何上下文中。




[0110] FIG. 6 is a simplified block diagram illustration of a Destination Choose Source (DCS) arbiter, aka DCS arbiter, provided in accordance with certain embodiments, which may be used standalone or in any context shown or described herein.

> 
[0110] 图 6 是根据某些实施例提供的目的地选择源（Destination Choose Source，DCS）仲裁器（DCS arbiter，又称 DCS 仲裁器）的简化框图图示，该仲裁器可单独使用，也可用于本文所示或所述的任何上下文中。




[0111] FIG. 7 is a simplified block diagram illustration of a Source Choose Destination (SCD) arbiter, aka SCD arbiter provided in accordance with certain embodiments, which may be used standalone or in any context shown or described herein.

> 
[0111] 图 7 是根据某些实施例提供的源选择目的地（Source Choose Destination，SCD）仲裁器（也称为 SCD 仲裁器）的简化框图说明，其可单独使用或用于本文所示或所述的任何上下文中。




[0112] FIG. 8 is a simplified block diagram illustration of a pre-creditor scheme for credit-based flow control provided in certain embodiments.

> 
[0112] 图 8 是在某些实施例中提供的、用于基于信用的流控 (credit-based flow control) 的预授信 (pre-creditor) 方案的简化框图图示。




[0113] FIG. 9 is a simplified block diagram illustration of a \( 2 \times 3 \) switch with two virtual channels, all provided in accordance with certain embodiments.

> 
[0113] 图9是简化框图说明，展示了根据某些实施例提供的具有两个虚拟通道 (virtual channels) 的 \( 2 \times 3 \) 交换机 (switch)。




[0114] FIG. 10 is a simplified block diagram illustration of a existing 2D arb for \( 2 \times 3 \) switch with 2 virtual channels (VCs), all provided in accordance with certain embodiments.

> 
[0114] 图 10 是现有二维仲裁器 (2D arb) 的简化框图图示，该仲裁器用于具有 2 个虚拟通道 (virtual channels, VCs) 的 \( 2 \times 3 \) 交换机 (switch)，所有这些均根据某些实施例提供。




[0115] FIG. 11 is a simplified block diagram illustration of an example of Starvation for RR DCS for \( \mathrm{D}_0 \) destination with a "credit at dispatch" scheme, all provided in accordance with certain embodiments.

> 
[0115] 图 11 是简化框图说明，展示了在采用“调度时信用 (credit at dispatch)”方案的 \( \mathrm{D}_0 \) 目的地 (destination) 中，轮询 DCS (RR DCS) 发生饥饿 (starvation) 的一个示例，所有这些均根据某些实施例提供。




[0116] FIG. 12 is a simplified block diagram illustration of a Rolling RR DCS for Do destination, all provided in accordance with certain embodiments.

> 
[0116] 图 12 是根据某些实施例提供的用于 Do 目的地的滚动轮询 (Rolling RR) DCS 的简化框图图示。




[0117] FIG. 13 is a simplified block diagram illustration of a Starvation free Rolling RR DCS for \( \mathrm{D}_0 \) destination with a "credit at dispatch" scheme, all provided in accordance with certain embodiments.

> 
[0117] 图13是根据某些实施例提供的、用于 \( \mathrm{D}_0 \) 目的地且采用“调度时信用 (credit at dispatch)”方案的无饥饿滚动轮询 (Rolling RR) 目的地选择源 (DCS) 的简化框图说明。




[0118] FIG. 14 is a simplified block diagram illustration of an Example of Bandwidth unfairness with simple LRU virtual channel select logic, all provided in accordance with certain embodiments.

> 
[0118] 图 14 是使用简单 LRU (Least Recently Used) 虚拟通道选择逻辑 (virtual channel select logic) 的带宽不公平性 (bandwidth unfairness) 示例的简化框图 (block diagram) 图示，所有这些均根据某些实施例提供。




[0119] FIG. 15 is a simplified block diagram illustration of an Example of Bandwidth fairness with Wrap based LRU virtual channel select logic, all provided in accordance with certain embodiments.

> 
[0119] 图 15 是根据某些实施例提供的、采用基于回绕 (Wrap) 的 LRU 虚拟通道选择逻辑 (virtual channel select logic) 的带宽公平性 (Bandwidth fairness) 示例的简化框图说明。




[0120] FIG. 16 is a simplified block diagram illustration of Rolling RR-LRU 2D arb for \( 2 \times 3 \) switch with 2 virtual channels (VCs), all provided in accordance with certain embodiments.

> 
[0120] 图 16 是根据某些实施例提供的、用于具有 2 个虚拟通道 (virtual channels, VCs) 的 \(2 \times 3\) 交换机 (switch) 的滚动 RR-LRU 二维仲裁器 (Rolling RR-LRU 2D arb) 的简化框图说明。




[0121] FIGS. 17a-17b, taken together, form a simplified block diagram illustration of RR-LRU 2D arbiter with pre-creditor crediting scheme for \( 2 \times 3 \) switch with 2 virtual channels (VCs), which has area/power penalty, all provided in accordance with certain embodiments.

> 
[0121] 图 17a-17b 合在一起构成根据某些实施例提供的、用于具有 2 个虚拟通道 (virtual channels, VCs) 的 \( 2 \times 3 \) 交换机 (switch) 的、采用预授信器信用方案 (pre-creditor crediting scheme) 的 RR-LRU 二维仲裁器 (RR-LRU 2D arbiter) 的简化框图说明，该仲裁器具有面积/功耗代价 (area/power penalty)。




[0122] FIGS. 18a-18b, taken together, form a simplified block diagram illustration of an RR-LRU 2D arbiter provided in accordance with certain embodiments which uses a "credit at dispatch" crediting scheme for a \( 2 \times 3 \) switch with 2 virtual channels (VCs) which has a virtual channel (VC) starvation issue.

> 
[0122] 图 18a-18b 合在一起，构成根据某些实施例提供的轮询-最近最少使用二维仲裁器 (RR-LRU 2D arbiter) 的简化框图说明，该仲裁器针对具有 2 个虚拟通道 (VC) 且存在虚拟通道 (VC) 饥饿问题的 \( 2 \times 3 \) 交换机，使用“调度时信用 (credit at dispatch)”信用机制。




[0123] FIGS. 19a-19b, taken together, form a simplified block diagram illustration of starvation free Rolling RR-LRU 2D arbiter with a "credit at dispatch" crediting scheme for a \( 2 \times 3 \) switch with 2 virtual channels (VCs), all provided in accordance with certain embodiments.

> 
[0123] 图 19a-19b 合在一起构成简化框图示意，示出用于具有 2 个虚拟通道 (virtual channels, VCs) 的 \( 2 \times 3 \) 交换机 (switch) 的无饥饿滚动 RR-LRU 二维仲裁器 (starvation free Rolling RR-LRU 2D arbiter)，该仲裁器采用“派遣时信用” (credit at dispatch) 信用方案，所有这些均根据某些实施例提供。




[0124] FIG. 20 is a simplified block diagram illustration of an ARB efficiency RR+LRU vs LRU+LRU 2D ARB, all provided in accordance with certain embodiments.

> 
[0124] 图 20 是 ARB 效率（ARB efficiency）RR+LRU 与 LRU+LRU 二维 ARB（2D ARB）的简化框图说明，所有这些均根据某些实施例提供。




[0125] FIG. 21 is a table comparing total credit between pre creditor scheme vs. "credit at dispatch" schemes, which is useful in understanding certain embodiments.

> 
[0125] 图21是一张比较预授信方案 (pre creditor scheme) 与“派发时授信”方案 (“credit at dispatch” scheme) 之间总信用 (total credit) 的表，这有助于理解某些实施例 (embodiments)。




## DETAILED DESCRIPTION OF CERTAIN EMBODIMENTS

[0126] A switching system is now described, e.g. as shown in FIG. 9. The switching system may have plural input ports and plural output ports and may include an input queued (IQ) switch with plural virtual channels, only one of which can, at a given time, access a given output port from among the plural output ports; this is typically the case for any given output port from among the plural output ports.

> 
[0126] 现在描述一种交换系统 (switching system)，例如如图 9 所示。该交换系统 (switching system) 可以具有多个输入端口 (input ports) 和多个输出端口 (output ports)，并且可以包括具有多个虚拟通道 (virtual channels) 的输入排队 (input queued, IQ) 交换机 (switch)，在给定时刻，其中只有一个虚拟通道能够访问多个输出端口中的给定输出端口；对于多个输出端口中的任一给定输出端口，通常都是这种情况。




[0127] Typically, the input queued switch includes arbiter apparatus which controls the input ports and output ports to ensure that each input port transmits at most one cell at a time, and also that each output port which receives a cell, receives that cell over only one of the switch's virtual channels (VCs). The arbiter apparatus aka arbiter typically functions as a dispatch unit in which each output port, from among the plural output ports, receives at most one cell at a time.

> 
[0127] 通常，输入排队交换机 (input queued switch) 包括仲裁器装置 (arbiter apparatus)，该仲裁器装置控制输入端口 (input ports) 和输出端口 (output ports)，以确保每个输入端口一次最多发送一个信元 (cell)，并且还确保每个接收信元的输出端口仅通过交换机的虚拟通道 (virtual channels, VCs) 之一接收该信元。该仲裁器装置 (arbiter apparatus)，又称仲裁器 (arbiter)，通常用作调度单元 (dispatch unit)，其中多个输出端口中的每个输出端口一次最多接收一个信元。




[0128] Re FIG. 9's fabric (matrix) unit, typically, each input is uniquely connected to each output through a dedicated crosspoint or junction. The resulting set of crosspoints or junctions, for all inputs and outputs, may be referred to using the term Fabric or "Switch fabric" or Matrix. Packets may be transferred between a given input and a given output by selecting the cross point which uniquely connects that input to that output. This crosspoint selection is typically carried out by the Arbiter.

> 
[0128] 关于图 9 的交换结构（fabric）（矩阵）单元，通常，每个输入 (input) 通过专用交叉点 (crosspoint) 或连接点 (junction) 唯一连接到每个输出 (output)。由此得到的、用于所有输入和输出的交叉点或连接点集合，可以用术语交换结构 (Fabric) 或“交换结构 (Switch fabric)”或矩阵 (Matrix) 来指代。分组 (packet) 可以通过选择唯一地将该输入连接到该输出的交叉点 (crosspoint)，在给定输入和给定输出之间传输。这种交叉点选择通常由仲裁器 (Arbiter) 执行。




[0129] The Credit flow control block of FIG. 9, may be implemented in hardware and may run a "credit at dispatch" or "pre creditor" scheme, or any other appropriate scheme having logic for assigning credits to virtual channels and for incrementing or decrementing those credits under certain conditions. The Credit flow control block's exercise of flow control typically comprises allowing a packet for arbitration only if the packet's destination is guaranteed to have space or credit to accommodate the packet.

> 
[0129] 图9中的信用流控制块 (Credit flow control block) 可在硬件中实现，并可运行“调度时信用” (“credit at dispatch”) 或“预信用” (“pre creditor”) 方案，或任何其他合适的、具有用于向虚拟通道 (virtual channels) 分配信用并在某些条件下增加或减少这些信用的逻辑的方案。信用流控制块对流控制 (flow control) 的执行通常包括：仅当保证分组 (packet) 的目的地 (destination) 有空间或信用来容纳该分组时，才允许该分组参与仲裁 (arbitration)。




[0130] The Input Queued (IQ) switch architecture, e.g. as shown in FIG. 1 is commonly used in high-speed switches. FIG. 1 is a simplified block diagram illustration of an input queued switch along with input ports, output ports and destination buffer.

> 
[0130] 输入排队 (Input Queued, IQ) 交换机架构（例如图 1 所示）通常用于高速交换机 (high-speed switch)。图 1 是输入排队交换机连同输入端口 (input port)、输出端口 (output port) 和目的地缓冲区 (destination buffer) 的简化框图说明。




[0131] It is appreciated that the input queued switch e.g. of

> 
[0131] 应当理解的是，输入排队交换机 (input queued switch)，例如……的




FIG. 1 is typically itself a node e.g. as shown in FIG. 2. [0132] In Input Queued architecture, buffers are deployed at the input of the switches. When a single queue is used at the input, IQ switches suffer from a problem, termed Head of Line (HOL) blocking, in which a request to a free destination is blocked by request to a destination that is busy. HOL blocking is eliminated by using Virtual Output Queuing (VOQ), where requests to each destination are stored in a separate queue. To improve network throughput and avoid deadlock, virtual channels (VCs) may be introduced. A virtual channel transports the independent packet or cell between nodes by (optionally increasing and then) dividing the resource (buffer storage) associated with each physical channel into several groups, where dividing may be done by the designer of the switch. Each virtual channel (VC) has its own set of VOQs for each output at each input. Virtual channels (VCs) may compete against one another to get access to physical channels.

> 
FIG. 1 通常本身就是一个节点，例如如图 2 所示。[0132] 在输入排队 (Input Queued, IQ) 架构中，缓冲区部署在交换机的输入端。当输入端使用单队列时，IQ 交换机 (IQ switches) 会遭遇称为队头 (Head of Line, HOL) 阻塞的问题：其中，发往空闲目的地的请求会被发往忙碌目的地的请求阻塞。通过使用虚拟输出队列 (Virtual Output Queuing, VOQ) 可消除 HOL 阻塞，其中发往每个目的地的请求存储在单独的队列中。为提高网络吞吐量并避免死锁，可引入虚拟通道 (virtual channels, VCs)。虚拟通道通过（可选地先增加然后）将与每个物理通道 (physical channel) 相关联的资源（缓冲存储）划分为若干组，从而在节点之间传输独立的分组 (packet) 或信元 (cell)，其中划分可由交换机设计者完成。每个虚拟通道 (VC) 在每个输入端的每个输出处都有自己的一组 VOQ。虚拟通道 (VCs) 可相互竞争以获取对物理通道的访问权。




[0133] Typically, a switching system is responsible for distributing resources. When distributing, typically, virtual channel resources must not be oversubscribed and/or conflict over a physical channel must be avoided.

> 
[0133] 通常，交换系统 (switching system) 负责分配资源。在进行分配时，通常不得超额订阅 (oversubscribed) 虚拟通道资源 (virtual channel resources)，和/或必须避免物理通道 (physical channel) 上的冲突 (conflict)。




[0134] Each input can receive up to one packet at a time which contain tag with destination details and virtual channel (VC) details. Based on virtual channel (VC) and destination detail, an arriving packet is moved to corresponding virtual channels (VCs) destination Virtual Output Queue. FIG. 3 shows N \( \times \) M input queued switch with multiple (K) virtual channels, Virtual Output Queue and credit-based flow control.

> 
[0134] 每个输入一次最多可接收一个分组 (packet)，该分组包含一个标签 (tag)，其中带有目的地详情和虚拟通道 (virtual channel, VC) 详情。基于虚拟通道 (VC) 和目的地详情，到达的分组被移至对应虚拟通道 (VC) 的目的虚拟输出队列 (Virtual Output Queue, VOQ)。图 3 展示了具有多个 (K) 虚拟通道 (VC)、虚拟输出队列 (VOQ) 和基于信用的流控 (credit-based flow control) 的 N \( \times \) M 输入排队交换机 (input queued switch)。




[0135] Flow control may be used to avoid any packet drop in switches. Specifically, Credit-based flow control may be used to avoid any packet drops in switches. In credit-based flow control, packets are transmitted when (typically only when) buffer space is known to exist at the destination. To support credit-based flow control, a switch typically maintains counters for every destination per virtual channel (VC). This keeps track of buffer space at each destination D e.g. by decrementing the counter for every packet sent to destination, and incrementing the counter for every credit returned from destination D. Credits are returned from a destination whenever a destination buffer frees up. For a multi-VC switch, e.g. as shown in FIG. 1, each virtual channel (VC) has its own buffer at destination, credit counters at switch, and independent flow control.

> 
[0135] 流控 (flow control) 可用于避免交换机 (switch) 中的任何丢包 (packet drop)。具体地，基于信用的流控 (credit-based flow control) 可用于避免交换机中的任何丢包。在基于信用的流控中，当（通常仅当）已知目的地 (destination) 存在缓冲区空间 (buffer space) 时，分组 (packet) 才会被传输。为支持基于信用的流控，交换机通常针对每个虚拟通道 (VC) 的每个目的地维护计数器 (counter)。这跟踪每个目的地D处的缓冲区空间，例如，通过为发送到目的地的每个分组递减计数器，并为从目的地D返回的每个信用 (credit) 递增计数器。每当目的地缓冲区腾出空间时，信用会从目的地返回。对于多虚拟通道交换机 (multi-VC switch)，例如如图1所示，每个虚拟通道 (VC) 在目的地处具有自己的缓冲区、在交换机处具有信用计数器 (credit counter)，并具有独立的流控 (independent flow control)。




[0136] Virtual Output Queues aka VOQ's typically store the incoming requests. A credit counter typically generates "ready" (a ready indication) whenever the destination has enough credit to accommodate a request. When "ready" is asserted, requests in all sources' Virtual Output Queue/s aka VOQ are typically exposed to the dispatch unit, else all requests are, typically, masked. Credit counters are per destination per virtual channel (VC) and are responsible for masking/unmasking of requests in corresponding virtual channels' (VCs') corresponding destination Virtual Output Queue. This scheme is referred to as a "credit at dispatch" scheme. FIG. 4 shows the "credit at dispatch" scheme for credit-based flow control.

> 
[0136] 虚拟输出队列（Virtual Output Queue，VOQ），又称 VOQ，通常存储传入的请求。信用计数器（credit counter）通常在目的地具有足够信用以容纳请求时生成“就绪”指示（ready indication）。当“就绪”被断言时，所有源的虚拟输出队列（VOQ）中的请求通常被暴露给调度单元（dispatch unit）；否则，所有请求通常被屏蔽。信用计数器是按目的地且按虚拟通道（virtual channel，VC）设置的，并负责屏蔽/取消屏蔽对应虚拟通道（VC）的对应目的地虚拟输出队列中的请求。该方案称为“派发时信用”方案（credit at dispatch scheme）。图 4 展示了用于基于信用的流控制（credit-based flow control）的“派发时信用”方案。




[0137] In input queued switches, each input port can transmit at most 1 cell at a time. Each output port can receive at most 1 cell at a time and each output port can receive cells over only 1 virtual channel (VC) at a time. A dispatch unit may ensure that above constraints are met. In an N input, M output, and K VC switch, a dispatch unit may find a set of up to min (N, M) cells to transmit over the switch.

> 
[0137] 在输入排队交换机 (input queued switches) 中，每个输入端口 (input port) 一次最多可以发送 1 个信元 (cell)。每个输出端口 (output port) 一次最多可以接收 1 个信元，并且每个输出端口一次只能通过 1 个虚拟通道 (virtual channel, VC) 接收信元。调度单元 (dispatch unit) 可以确保满足上述约束。在具有 N 个输入、M 个输出和 K 个 VC 的交换机 (switch) 中，调度单元可以找到最多 min(N, M) 个信元的集合以通过该交换机传输。




[0138] FIG. 5 is a simplified block diagram illustration of a Dispatch Unit ("2-D arbiter") for an N×M switch with K Virtual Channels (VCs) according to an embodiment of the invention. The Dispatch unit is referred to as a 2-D arbiter since the dispatch unit includes two sets of arbiters. The first set of arbiters, termed a "destination choose source" or "DCS" or "DCS set", selects sources and virtual channels (VCs) requesting that destination. (e.g. selects a source and a virtual channel (VC) per destination) The first set of arbiters is typically followed by a second set of arbiters, termed a "source choose destination (SCD)" which selects among destinations which have selected this source (e.g. selects a destination, from among plural destinations which have selected a given source).

> 
[0138] 图 5 是根据本发明一个实施例的、用于具有 K 个虚拟通道 (Virtual Channels, VCs) 的 N×M 交换机 (switch) 的调度单元 (Dispatch Unit)（“二维仲裁器 (2-D arbiter)”）的简化框图示意。该调度单元被称为二维仲裁器，因为该调度单元包括两组仲裁器。第一组仲裁器称为“目的端选择源端” (destination choose source) 或“DCS”或“DCS 集合” (DCS set)，其选择请求该目的端的源端和虚拟通道 (VC)（例如，为每个目的端选择一个源端和一个虚拟通道 (VC)）。第一组仲裁器之后通常跟着第二组仲裁器，称为“源端选择目的端” (source choose destination, SCD)，其在已选择该源端的各目的端中进行选择（例如，在已选择给定源端的多个目的端中选择一个目的端）。




[0139] The Destination Choose Source (DCS), or first set of arbiters in the 2-D arbiter, typically provides each destination with a DCS, or DCS arbiter (aka "destination DCS") to select among the sources requesting that destination. A Destination Choose Source (DCS) or "destination DCS" also typically includes VC select logic to arbitrate among the virtual channels (VCs) to that destination. Typically, the DCS arbiters of every destination are, functionally, exactly the same. For simplicity of explanation a single destination's DCS is now described, an example of which is illustrated in FIG. 6.

> 
[0139] 目的地选择源 (Destination Choose Source, DCS)，或称二维仲裁器 (2-D arbiter) 中的第一组仲裁器，通常为每个目的地提供一个 DCS，即 DCS 仲裁器 (DCS arbiter)（又名“目的地 DCS” (destination DCS)），以在该目的地请求的源之间进行选择。目的地选择源 (Destination Choose Source, DCS) 或“目的地 DCS” (destination DCS) 通常还包括虚拟通道选择逻辑 (VC select logic)，以在该目的地的虚拟通道 (virtual channels, VCs) 之间进行仲裁。通常，每个目的地的 DCS 仲裁器在功能上完全相同。为简化说明，现描述单个目的地的 DCS，其示例在图 6 中示出。




[0140] FIG. 6 is a simplified block diagram illustration of a DCS arbiter of a destination DM or D_M. The DCS arbiter of FIG. 6 typically includes arbiters for every virtual channel (VC) e.g. one arbiter per virtual channel. Each of these arbiters may be referred to as a "destination VC" arbiter or as a DV arbiter. The DCS arbiter of FIG. 6 also typically includes VC select logic to select among the DV arbiters. Typically, source requests to the same destination and the same virtual channel (VC) are connected to the same DV arbiter of the same DCS, whereas source requests to the same destination, but different virtual channels (VCs), are connected to different DV arbiters of the same DCS, as shown in FIG. 6. Each DV arbiter typically uses a suitable arbitration scheme e.g. a round-robin arbitration scheme to select among the sources. The round robin scheme typically uses a pointer which points to the highest priority request and is incremented (modulo \( \mathrm{N} \) ) to one location beyond the granted request. The arbiter e.g. DV arbiter typically selects the requesting input at or after the pointer in the round-robin schedule. All DV arbiters typically run in parallel and typically grant one of the sources. Typically, a DV arbiter updates its pointer only after receiving a Source Choose Destination (SCD) accept through the VC select logic.

> 
[0140] 图 6 是目的地 DM 或 D_M 的 DCS 仲裁器 (DCS arbiter) 的简化框图图示。图 6 的 DCS 仲裁器通常包括针对每个虚拟通道 (VC) 的仲裁器 (arbiter)，例如每个虚拟通道一个仲裁器。这些仲裁器中的每一个可称为“目的地 VC (destination VC)”仲裁器或 DV 仲裁器 (DV arbiter)。图 6 的 DCS 仲裁器通常还包括 VC 选择逻辑 (VC select logic)，以在 DV 仲裁器之间进行选择。通常，指向同一目的地和同一虚拟通道 (VC) 的源请求 (source request) 连接到同一 DCS 的同一 DV 仲裁器，而指向同一目的地但不同虚拟通道 (VCs) 的源请求连接到同一 DCS 的不同 DV 仲裁器，如图 6 所示。每个 DV 仲裁器通常使用合适的仲裁方案 (arbitration scheme)，例如轮询仲裁方案 (round-robin arbitration scheme)，以在源 (source) 之间进行选择。轮询方案 (round robin scheme) 通常使用指针 (pointer)，该指针指向最高优先级的请求，并以（模 \( \mathrm{N} \)）递增到已授权请求 (granted request) 之后的一个位置。仲裁器 (arbiter)，例如 DV 仲裁器，通常在轮询调度 (round-robin schedule) 中选择位于指针处或指针之后的发出请求的输入 (requesting input)。所有 DV 仲裁器通常并行运行，并且通常授权其中一个源 (source)。通常，DV 仲裁器只有在通过 VC 选择逻辑接收到源选择目的地 (Source Choose Destination, SCD) 接受 (accept) 之后才更新其指针。




[0141] The VC select logic (e.g. of FIG. 6) typically selects a DV arbiter from among all the DV arbiters which have a granted source. The selected DV arbiter grant (DCS grant) is passed to the SCD (e.g. of FIG. 3). The VC select logic uses a suitable arbitration scheme, e.g. a round robin arbitration scheme or least recently used scheme, to select among DV arbiters. The DV arbiter so selected generates a WRAP signal when all active sources in that DV arbiter are granted. Typically, the VC select logic is allowed to move to a new DV arbiter only after receiving a WRAP signal from currently selected DV arbiter. If the SCD (e.g. of FIG. 5) accept the grants from this DCS, then the VC select logic passes the accept to the selected DV arbiter.

> 
[0141] VC选择逻辑 (VC select logic)（例如图6中的）通常从所有具有已授权源 (granted source) 的DV仲裁器 (DV arbiter) 中选择一个DV仲裁器。所选的DV仲裁器授权（即DCS授权 (DCS grant)）被传递至SCD（例如图3中的）。VC选择逻辑使用合适的仲裁方案 (arbitration scheme)，例如轮询仲裁方案 (round robin arbitration scheme) 或最近最少使用方案 (least recently used scheme)，以在DV仲裁器之间进行选择。如此选择的DV仲裁器在该DV仲裁器中的所有活跃源 (active source) 均被授权时生成WRAP信号 (WRAP signal)。通常，只有在从当前所选的DV仲裁器接收到WRAP信号之后，才允许VC选择逻辑移动到新的DV仲裁器。如果SCD（例如图5中的）接受来自该DCS的授权，则VC选择逻辑将该接受 (accept) 传递给所选的DV仲裁器。




[0142] A DCS with DV arbiter in a round robin arbitration scheme and VC select logic either in a round robin arbitration scheme or least recently used scheme, is referred as a "Rolling-RR arbiter" (e.g. the "Rolling RR DCS" of FIG. 6).

> 
[0142] 在轮询 (round robin) 仲裁方案中带有 DV 仲裁器 (DV arbiter)，且其虚拟通道选择逻辑 (VC select logic) 采用轮询 (round robin) 仲裁方案或最近最少使用 (least recently used) 方案的目标选择源 (DCS)，被称为“滚动轮询仲裁器 (Rolling-RR arbiter)”（例如，图 6 中的“滚动轮询 DCS (Rolling RR DCS)”）。




[0143] Referring again to FIG. 5, the Source Choose Destination (SCD), or "SCD set" is the second set of arbiters in the 2-D arbiter of FIG. 5. According to certain embodiments, every source has an SCD (aka "source SCD") which selects among destination DCSs which have selected this source. Typically then, an SCD set includes plural source SCDs, one for each source. An SCD (typically each of the source SCDs) uses a suitable scheme e.g. a Least Recently Used (LRU) scheme or round robin scheme, to accept DCS grants. In an LRU scheme, at least one request (typically any request) which got a grant least recently, has highest priority relative to requests which got grants more recently, and is thus the first request in line to get the grant. Functionally the SCD arbiter of every source is exactly same (typically all source SCDs are functionally exactly the same).

> 
[0143] 再次参考图5，源选择目的地（Source Choose Destination，SCD），或称“SCD集合”，是图5的二维（2-D）仲裁器中的第二组仲裁器。根据某些实施例，每个源都有一个SCD（又称“源SCD”），其在已选择该源的目的地DCS（Destination Choose Source，DCS）之间进行选择。因此，通常一个SCD集合包含多个源SCD，每个源对应一个。一个SCD（通常为每个源SCD）使用合适的方案，例如最近最少使用（Least Recently Used，LRU）方案或轮询（round robin）方案，来接受DCS授权（DCS grants）。在LRU方案中，至少一个最近最少获得授权的请求（通常为任意请求）相对于更近获得授权的请求具有最高优先级，因此是排队等待获得该授权的第一个请求。每个源的SCD仲裁器（SCD arbiter）在功能上完全相同（通常所有源SCD在功能上完全相同）。




[0144] FIG. 7 is a simplified block diagram illustration of a Source Choose Destination arbiter for a source SN or S_N.

> 
[0144] 图 7 是用于源 (source) SN 或 S_N 的源选择目的地 (Source Choose Destination) 仲裁器 (arbiter) 的简化框图 (simplified block diagram) 示意图。




[0145] Typically, the dispatch unit of FIG. 5 makes a connection between input and output nodes by performing all or any subset of the following operations 1-4, in any suitable order e.g. as shown:

> 
[0145] 通常，图5 (FIG. 5) 的调度单元 (dispatch unit) 通过以任何合适的顺序（例如如图所示）执行以下操作1-4中的全部或任意子集，在输入节点 (input node) 与输出节点 (output node) 之间建立连接：




[0146] Operation 1: Each input sends a request to at least one (typically each) output, to every virtual channel (VC) for which the input has at least one queued cell.

> 
[0146] 操作1：每个输入 (input) 向至少一个（通常为每个）输出 (output) 发送请求，针对该输入有至少一个排队信元 (cell) 的每个虚拟通道 (VC)。




[0147] Operation 2: for each destination, each DV arbiter selects one source, from among the sources which have a request to this destination and virtual channel (VC). Typically, this results in one selected source per virtual channel (VC) per destination.

> 
[0147] 操作 2：对于每个目的端 (destination)，每个 DV 仲裁器 (DV arbiter) 从对该目的端和虚拟通道 (virtual channel, VC) 有请求的源端 (source) 中选择一个源端。通常，这会使得每个目的端上的每个虚拟通道 (VC) 产生一个被选中的源端。




[0148] Operation 3: Each destination's VC select logic selects one of the DV arbiters' grants, from among the DV arbiters of this destination which have grants. Typically, this results in one selected virtual channel (VC) per destination.

> 
[0148] 操作 3：每个目的地的 VC 选择逻辑 (VC select logic) 从该目的地中具有授权 (grant) 的 DV 仲裁器 (DV arbiter) 里，选择其中一个 DV 仲裁器的授权 (grant)。通常，这会使得每个目的地选择一个虚拟通道 (virtual channel, VC)。




[0149] Operation 4: Each source then arbitrates among those destination DCSs which have selected this source. Typically, this results in one selected destination per source.

> 
[0149] 操作 4 (Operation 4)：随后，每个源端 (source) 在那些已选择该源端的目的端 DCS (Destination Choose Source) 之间进行仲裁。通常，这会为每个源端 (source) 产生一个被选择的目的端 (destination)。




[0150] It is appreciated that input queued switches may use any suitable crediting scheme to support credit-based flow control, such as but not limited to the following:

> 
[0150] 应当理解，输入排队交换机 (input queued switches) 可采用任何合适的信用方案 (crediting scheme) 来支持基于信用的流控 (credit-based flow control)，例如但不限于以下方式：




[0151] "Pre-creditor" scheme: in this scheme incoming requests are pre credited by deducting the destination credit and Dispatcher unit dispatches the pre credited requests e.g. as shown in FIG. 8.

> 
[0151]“预授信”方案 (Pre-creditor scheme)：在此方案中，传入请求通过扣除目的地信用 (destination credit) 而被预授信 (pre-credited)，并且调度器单元 (Dispatcher unit) 调度这些预授信请求，例如如图 8 所示。




[0152] "Credit at dispatch": Credits are deducted only for dispatched request. Requests are placed to dispatch unit when destination has enough credit to support at least one request e.g. as shown in FIG. 4.

> 
[0152] “派发时信用 (Credit at dispatch)”：仅对已派发的请求 (dispatched request) 扣减信用 (credit)。当目的端 (destination) 具有足够信用以支持至少一个请求时，请求被放入派发单元 (dispatch unit)，例如如图4 (FIG. 4) 所示。




[0153] The existing Dispatch unit (e.g. FIG. 5 which is for a \( 2 \times 3 \) switch with 2 virtual channels aka VCs may use any suitable arbitration scheme to make connections between input and output ports, such as but not limited to the following:

> 
[0153] 现有的调度单元 (Dispatch unit)（例如图5，其用于具有2个虚拟通道 (virtual channel, VC)（又称VC）的 \( 2 \times 3 \) 交换机 (switch)）可采用任何合适的仲裁方案 (arbitration scheme) 来在输入端口 (input port) 与输出端口 (output port) 之间建立连接，例如包括但不限于以下方案：




[0154] RR-LRU arbitration scheme: DCS arbiter uses Round Robin (RR) arbitration scheme and SCD arbiter uses Least Recently Used (LRU) scheme.

> 
[0154] RR-LRU 仲裁方案：DCS 仲裁器使用轮询 (Round Robin, RR) 仲裁方案，SCD 仲裁器使用最近最少使用 (Least Recently Used, LRU) 方案。




[0155] LRU-LRU arbitration scheme: DCS arbiter uses Least Recently Used (LRU) arbitration scheme and SCD arbiter uses Least Recently Used (LRU) scheme.

> 
[0155] LRU-LRU 仲裁方案 (LRU-LRU arbitration scheme)：DCS 仲裁器 (DCS arbiter) 采用最近最少使用 (Least Recently Used, LRU) 仲裁方案 (arbitration scheme)，SCD 仲裁器 (SCD arbiter) 采用最近最少使用 (Least Recently Used, LRU) 方案 (scheme)。




[0156] It is appreciated that existing switches may use the following combinations of crediting scheme and dispatch unit arbitration scheme:

> 
[0156] 应当理解的是，现有交换机可以使用信用方案 (crediting scheme) 与调度单元仲裁方案 (dispatch unit arbitration scheme) 的以下组合：




[0157] "Pre-creditor" with RR-LRU algorithm - which may have a area/power penalty; or

> 
[0157] 采用轮询-最近最少使用 (RR-LRU) 算法的“预授信 (Pre-creditor)”——这可能会带来面积/功耗代价；或




[0158] "Credit at dispatch" with LRU-LRU algorithm-which may have a performance penalty.

> 
[0158] 采用 LRU-LRU 算法的“调度时信用 (Credit at dispatch)”——这可能会带来性能损失。




[0159] Conventionally, a "Credit at dispatch" scheme, with an RR-LRU arbitration scheme, has performance, power and area benefit but may have a virtual channel (VC) starvation issue i.e. there may be VC request/s which remain unserved indefinitely. The dispatch unit described herein, e.g. the Rolling RR DCS-SCD illustrated in FIG. 5) solves the virtual channel (VC) starvation issue and also makes switches performance, power and area efficient.

> 
[0159] 传统上，“调度时信用 (Credit at dispatch)”方案与轮询-最近最少使用 (RR-LRU) 仲裁方案 (arbitration scheme) 一起使用时，具有性能、功耗和面积优势，但可能存在虚拟通道 (virtual channel, VC) 饥饿 (starvation) 问题，即可能存在一个或多个 VC 请求无限期得不到服务。本文所述的调度单元 (dispatch unit)（例如图 5 所示的滚动轮询 (Rolling RR) DCS-SCD）解决了虚拟通道 (VC) 饥饿问题，并且使交换机 (switch) 在性能、功耗和面积方面高效。




[0160] An example of starvation may be appreciated by considering by way of example the \( 2 \times 3 \) switch with 2 virtual channels (VCs) shown in FIG. 9. An existing RR-LRU dispatch unit for the \( 2 \times 3 \) switch in FIG. 9, as shown in FIG. 10, has a DCS set, with a round robin arbiter per destination which selects a source and a virtual channel per destination, and a Source Choose Destination (SCD) set, with an LRU arbiter per source. An example of starvation is shown in FIG. 11, in which the DCS ARB \( \mathrm{D}_0 \) arbiter has 4 requests, \( \mathrm{S}_0\mathrm{VC}_0 \) , \( \mathrm{S}_0\mathrm{VC}_1\mathrm{\;S}_1\mathrm{VC}_0 \) and \( \mathrm{S}_1\mathrm{VC}_1 \) .

> 
[0160] 通过示例考虑图9所示的具有2个虚拟通道 (virtual channels, VCs) 的 \( 2 \times 3 \) 交换机 (switch)，可以理解饥饿 (starvation) 的一个示例。如图10所示，用于图9中 \( 2 \times 3 \) 交换机的现有 RR-LRU 调度单元 (dispatch unit) 具有一个 DCS 集合 (DCS set)，其中每个目的地 (destination) 有一个轮询仲裁器 (round robin arbiter)，用于选择该目的地的源 (source) 和虚拟通道；还具有一个源选择目的地 (Source Choose Destination, SCD) 集合 (SCD set)，其中每个源有一个 LRU 仲裁器 (LRU arbiter)。图11示出了饥饿的一个示例，其中 DCS ARB \( \mathrm{D}_0 \) 仲裁器 (arbiter) 具有4个请求：\( \mathrm{S}_0\mathrm{VC}_0 \)、\( \mathrm{S}_0\mathrm{VC}_1 \)、\( \mathrm{S}_1\mathrm{VC}_0 \) 和 \( \mathrm{S}_1\mathrm{VC}_1 \)。




[0161] The example of starvation shown in FIG. 11 involves two sources \( \mathrm{S}_0,\mathrm{\;S}_1 \) , and two Virtual channels \( \mathrm{VC}_{\mathrm{O}},\mathrm{VC}_1 \) -going to a destination \( \mathrm{D}_{\mathrm{O}} \) .

> 
[0161] 图 11 所示的饥饿 (starvation) 示例涉及两个源 (source) \( \mathrm{S}_0,\mathrm{\;S}_1 \) ，以及两个通向目的地 (destination) \( \mathrm{D}_{\mathrm{O}} \) 的虚拟通道 (virtual channel) \( \mathrm{VC}_{\mathrm{O}},\mathrm{VC}_1 \) 。




[0162] \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_{\mathrm{O}} \) and \( \mathrm{S}_1\mathrm{VC}_{\mathrm{O}} \) , belong to the same virtual channel, say \( \mathrm{VC}_0 \) .

> 
[0162] \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_{\mathrm{O}} \) 和 \( \mathrm{S}_1\mathrm{VC}_{\mathrm{O}} \) 属于同一个虚拟通道 (virtual channel)，例如 \( \mathrm{VC}_0 \)。




[0163] \( \mathrm{S}_0\mathrm{VC}_1 \) and \( \mathrm{S}_1\mathrm{VC}_1 \) , belong to the same virtual channel, say \( \mathrm{VC}_1 \) .

> 
[0163] \( \mathrm{S}_0\mathrm{VC}_1 \) 和 \( \mathrm{S}_1\mathrm{VC}_1 \) 属于同一个虚拟通道 (virtual channel)，即 \( \mathrm{VC}_1 \)。




[0164] A round robin pointer moves in the S0VC0- >S0VC1->S1VC0->S1VC1->S0VC0 . . . direction. If VC0 credit is available only after 3 clock cycles have elapsed from the time the VC0 credit is consumed, and if VC1 credit is always available, then \( \mathrm{D}_0 \) ARB may grant the request in the following order; the clock cycles 1-6 below may be seen in the top left, top right, middle left, middle right, bottom left and bottom right portions, respectively, of FIG. 11:

> 
[0164] 轮询指针 (round robin pointer) 沿 S0VC0- >S0VC1->S1VC0->S1VC1->S0VC0 ... 方向移动。如果 VC0 信用 (credit) 仅在自 VC0 信用被消耗起经过 3 个时钟周期 (clock cycle) 后才可用，并且如果 VC1 信用始终可用，那么 \( \mathrm{D}_0 \) 仲裁器 (ARB) 可按以下顺序授予请求；下文中的时钟周期 1-6 可分别在图 11 的左上、右上、中左、中右、左下和右下部分看到：




[0165] Clock cycle 1: Both \( \mathrm{VC}_0 \) and \( \mathrm{VC}_1 \) credits are available, and all 4 requests are exposed to ARB. ARB pointer is at \( \mathrm{S}_0\mathrm{VC}_0 \) and the ARB grants request \( \mathrm{S}_0\mathrm{VC}_0 \) . ARB pointer is updated to favor the request which is just after the one granted, i.e. \( \mathrm{S}_0\mathrm{VC}_1 \) . Grant of (or responsive to) request \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_{\mathrm{O}} \) consumes \( \mathrm{VC}_{\mathrm{O}} \) credit.

> 
[0165] 时钟周期 1：\( \mathrm{VC}_0 \) 和 \( \mathrm{VC}_1 \) 的信用 (credit) 均可用，且全部 4 个请求均暴露给仲裁器 (ARB)。ARB 指针 (pointer) 位于 \( \mathrm{S}_0\mathrm{VC}_0 \)，并且 ARB 授权请求 \( \mathrm{S}_0\mathrm{VC}_0 \)。ARB 指针被更新为偏向紧随被授权请求之后的请求，即 \( \mathrm{S}_0\mathrm{VC}_1 \)。对请求 \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_{\mathrm{O}} \) 的授权（或响应于该请求）会消耗 \( \mathrm{VC}_{\mathrm{O}} \) 信用 (credit)。




[0166] Clock cycle 2: \( \mathrm{VC}_{\mathrm{O}} \) credit is not available and all \( \mathrm{VC}_{\mathrm{O}} \) requests are masked. ARB grants request \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_1 \) . ARB pointer is updated to point to next request \( \mathrm{S}_1\mathrm{VC}_{\mathrm{O}} \) . Grant of request \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_1 \) consumes \( \mathrm{VC}_1 \) credits.

> 
[0166] 时钟周期 (clock cycle) 2：\( \mathrm{VC}_{\mathrm{O}} \) 信用 (credit) 不可用，且所有 \( \mathrm{VC}_{\mathrm{O}} \) 请求被屏蔽 (masked)。ARB 授予 (grant) 请求 \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_1 \)。ARB 指针 (pointer) 被更新为指向下一请求 \( \mathrm{S}_1\mathrm{VC}_{\mathrm{O}} \)。授予请求 \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_1 \) 会消耗 \( \mathrm{VC}_1 \) 信用 (credit)。




[0167] Clock cycle 3: ARB sees request from only \( \mathrm{S}_0\mathrm{VC}_1 \) and \( \mathrm{S}_1\mathrm{VC}_1 \) . ARB pointer will skip \( \mathrm{S}_1\mathrm{VC}_0 \) since the request is masked by credit unavailability and, instead, ARB grants request \( \mathrm{S}_1\mathrm{VC}_1 \) . ARB pointer is updated to point to next request i.e. request \( \mathrm{S}_0\mathrm{VC}_0 \) .

> 
[0167] 时钟周期 (clock cycle) 3：仲裁器 (ARB) 仅看到来自 \( \mathrm{S}_0\mathrm{VC}_1 \) 和 \( \mathrm{S}_1\mathrm{VC}_1 \) 的请求。由于该请求因信用 (credit) 不可用而被屏蔽，ARB 指针将跳过 \( \mathrm{S}_1\mathrm{VC}_0 \)，而 ARB 则改为授予请求 \( \mathrm{S}_1\mathrm{VC}_1 \)。ARB 指针更新为指向下一个请求，即请求 \( \mathrm{S}_0\mathrm{VC}_0 \)。




[0168] Clock cycle 4: \( \mathrm{VC}_0 \) credit is returned, and ARB sees all 4 requests. Since ARB pointer is at request \( \mathrm{S}_0\mathrm{VC}_0 \) the ARB grants request \( \mathrm{S}_0\mathrm{VC}_0 \) . ARB pointer is updated to point to the next request which is \( \mathrm{S}_0\mathrm{VC}_1 \) . Grant of request \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_{\mathrm{O}} \) consumes \( \mathrm{VC}_{\mathrm{O}} \) credits.

> 
[0168] 时钟周期 4：\( \mathrm{VC}_0 \) 的信用 (credit) 被返还，ARB 看到全部 4 个请求。由于 ARB 指针 (pointer) 位于请求 \( \mathrm{S}_0\mathrm{VC}_0 \) 处，ARB 授予请求 \( \mathrm{S}_0\mathrm{VC}_0 \)。ARB 指针被更新为指向下一个请求，即 \( \mathrm{S}_0\mathrm{VC}_1 \)。对请求 \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_{\mathrm{O}} \) 的授予会消耗 \( \mathrm{VC}_{\mathrm{O}} \) 的信用 (credit)。




[0169] Clock cycle 5: \( \mathrm{VC}_{\mathrm{O}} \) credit not available due to grant to \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_{\mathrm{O}} \) in previous clock cycle, as occurred in clock cycle 2. The ARB grants request \( \mathrm{S}_0\mathrm{VC}_1 \) and ARB pointer is updated to favor the next request.

> 
[0169] 时钟周期 (clock cycle) 5：由于在前一时钟周期 (clock cycle) 向 \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_{\mathrm{O}} \) 进行了授权 (grant)，\( \mathrm{VC}_{\mathrm{O}} \) 的信用 (credit) 不可用，如时钟周期 (clock cycle) 2 中发生的情况。仲裁器 (ARB) 对请求 \( \mathrm{S}_0\mathrm{VC}_1 \) 进行授权 (grant)，并且 ARB 指针 (pointer) 被更新为偏向下一请求。




[0170] Clock cycle 6: \( \mathrm{VC}_{\mathrm{O}} \) credit is not available, and ARB sees requests from only \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_1 \) and \( \mathrm{S}_1\mathrm{VC}_1 \) as occurred in clock cycle 3. The ARB pointer will skip \( \mathrm{S}_1\mathrm{VC}_{\mathrm{O}} \) since the request is masked by credit unavailability, and, instead, the ARB grants request \( \mathrm{S}_1\mathrm{VC}_1 \) .

> 
[0170] 时钟周期 (clock cycle) 6：\( \mathrm{VC}_{\mathrm{O}} \) 的信用 (credit) 不可用，并且仲裁器 (ARB) 仅看到来自 \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_1 \) 和 \( \mathrm{S}_1\mathrm{VC}_1 \) 的请求 (request)，如同在时钟周期 3 中发生的那样。ARB 指针 (pointer) 将跳过 \( \mathrm{S}_1\mathrm{VC}_{\mathrm{O}} \)，因为该请求因信用不可用而被屏蔽 (masked)；相反，ARB 批准 (grant) 请求 \( \mathrm{S}_1\mathrm{VC}_1 \)。




[0171] Unfortunately, the above scenario can repeat ad infinitum causing request \( \mathrm{S}_1\mathrm{VC}_0 \) to be "starved" i.e. to remain unserved indefinitely.

> 
[0171] 不幸的是，上述场景可能无休止地重复，导致请求 \( \mathrm{S}_1\mathrm{VC}_0 \) 被“饿死”（starved），即无限期得不到服务。




[0172] However, according to certain embodiments, a "credit at dispatch" scheme is used by masking a request when credit not available to ensure no request is granted other than when credit is available. The masking feature of the "credit at dispatch" scheme, and the skipping that occurs in the round robin aka RR algorithm, yield virtual channel victimization. However, certain embodiments herein solve the virtual channel victimization problem by decoupling the masking feature of the credit at dispatch scheme from the skipping that occurs in round robin algorithms i.e. the embodiment may freeze a round robin pointer corresponding to virtual channel request/s which is/are (e.g. currently) masked by the "credit at dispatch" scheme. This may be achieved by splitting a single round robin arbiter into plural virtual channel specific round robin arbiters, or by replacing a single round robin arbiter with plural round robin arbiters, each of which is virtual channel-specific, in combination with virtual channel select logic to select one of the DV arbiter grant vectors, to avoid two grants to the same destination (Rolling RR DCS).

> 
[0172] 然而，根据某些实施例，通过当信用 (credit) 不可用时屏蔽请求 (request) 来使用“派发时信用” (credit at dispatch) 方案，以确保除非信用可用，否则不授予任何请求。 “派发时信用” (credit at dispatch) 方案的屏蔽 (masking) 特性以及轮询（round robin，简称 RR）算法中发生的跳过 (skipping) 会造成虚拟通道受害 (virtual channel victimization)。然而，本文中的某些实施例通过将“派发时信用” (credit at dispatch) 方案的屏蔽 (masking) 特性与轮询 (round robin) 算法中发生的跳过 (skipping) 解耦 (decoupling) 来解决虚拟通道受害 (virtual channel victimization) 问题，即该实施例可以冻结与（例如当前）被“派发时信用” (credit at dispatch) 方案屏蔽的虚拟通道请求 (virtual channel request/s) 相对应的轮询指针 (round robin pointer)。这可以通过将单个轮询仲裁器 (round robin arbiter) 拆分为多个虚拟通道专用轮询仲裁器 (virtual channel specific round robin arbiter)，或者通过用多个轮询仲裁器 (round robin arbiter)（其中每个都是虚拟通道专用的 (virtual channel-specific)）替换单个轮询仲裁器 (round robin arbiter)，并结合虚拟通道选择逻辑 (virtual channel select logic) 以选择 DV 仲裁器授权向量 (DV arbiter grant vectors) 之一来实现，从而避免向同一目的地 (destination) 进行两次授权 (grant)（滚动轮询 (Rolling RR) DCS）。




[0173] FIG. 12 shows a Rolling RR DCS for destination DO. When credit of any virtual channel runs out, the "credit at dispatch" scheme may mask all requests to that virtual channel's "exclusive" round robin arbiter and the round robin pointer may be stuck (frozen) until credit is returned to that virtual channel. As a result, i.e. due to this credit-at-dispatch request masking, no requests are skipped (e.g. no VC requests remain unserved indefinitely).

> 
[0173] 图 12 示出了用于目的地 DO 的滚动 RR DCS (Rolling RR DCS)。当任一虚拟通道 (virtual channel) 的信用 (credit) 耗尽时，“派发时信用” (credit at dispatch) 方案可屏蔽发往该虚拟通道的“独占”轮询仲裁器 (round robin arbiter) 的所有请求，并且轮询指针 (round robin pointer) 可保持卡住（冻结）状态，直到信用返回该虚拟通道。因此，即由于这种派发时信用的请求屏蔽，没有请求被跳过（例如，没有 VC 请求会无限期保持未被服务）。




[0174] Still referring to the above presented virtual channel victimization scenario with RR arbiter replaced by Rolling-RR DCS arbiter, assume for simplicity that the virtual channel select logic is simple LRU. The clock cycles 1-4 below may be seen in the top left, top right, bottom left and bottom right quadrants, respectively, of FIG. 13:

> 
[0174] 仍参考上文给出的虚拟通道 (virtual channel) 牺牲场景，其中 RR 仲裁器 (RR arbiter) 被 Rolling-RR DCS 仲裁器 (Rolling-RR DCS arbiter) 取代；为简单起见，假设虚拟通道选择逻辑 (virtual channel select logic) 为简单的最近最少使用 (LRU)。下述时钟周期 1-4 可分别在图 13 的左上、右上、左下和右下象限中看到：




[0175] Clock cycle 1: Both \( \mathrm{VC}_{\mathrm{O}} \) and \( \mathrm{VC}_1 \) credits are available, \( \mathrm{D}_0\mathrm{VC}_0\mathrm{ARB} \) sees request from \( \mathrm{S}_0\mathrm{VC}_0 \) and \( \mathrm{S}_1\mathrm{VC}_0 \) , \( \mathrm{D}_0\mathrm{VC}_1 \) arbiter sees requests from \( \mathrm{S}_0\mathrm{VC}_1 \) and \( \mathrm{S}_1\mathrm{VC}_1 \cdot \mathrm{D}_0\mathrm{VC}_0 \) ARB grants request \( \mathrm{S}_0\mathrm{VC}_0 \) and \( \mathrm{D}_0\mathrm{VC}_1 \) arb grants request \( \mathrm{S}_0\mathrm{VC}_1 \) . VC select logic selects or accepts grants from \( \mathrm{D}_0\mathrm{VC}_0 \) ARB. Virtual channel select logic pointer is updated to point to \( \mathrm{D}_0\mathrm{VC}_1 \) ARB. DV ARB pointer is updated if, and only if the grant is accepted by virtual channel select logic. In this case only \( \mathrm{VC}_0 \) ARB pointer is updated to point to next request i.e. request \( \mathrm{S}_1\mathrm{VC}_0 \) and \( \mathrm{D}_0\mathrm{VC}_1 \) ARB pointer are unchanged. Grant to request \( \mathrm{S}_0\mathrm{VC}_0 \) consumes \( \mathrm{VC}_0 \) credit.

> 
[0175] 时钟周期 (clock cycle) 1：\( \mathrm{VC}_{\mathrm{O}} \) 和 \( \mathrm{VC}_1 \) 的信用 (credit) 均可用，\( \mathrm{D}_0\mathrm{VC}_0\mathrm{ARB} \) 看到来自 \( \mathrm{S}_0\mathrm{VC}_0 \) 和 \( \mathrm{S}_1\mathrm{VC}_0 \) 的请求 (request)，\( \mathrm{D}_0\mathrm{VC}_1 \) 仲裁器 (arbiter) 看到来自 \( \mathrm{S}_0\mathrm{VC}_1 \) 和 \( \mathrm{S}_1\mathrm{VC}_1 \cdot \mathrm{D}_0\mathrm{VC}_0 \) 的请求；ARB 授予 (grant) 请求 \( \mathrm{S}_0\mathrm{VC}_0 \)，且 \( \mathrm{D}_0\mathrm{VC}_1 \) arb 授予请求 \( \mathrm{S}_0\mathrm{VC}_1 \)。虚拟通道选择逻辑 (VC select logic) 选择或接受来自 \( \mathrm{D}_0\mathrm{VC}_0 \) ARB 的授权 (grant)。虚拟通道选择逻辑 (virtual channel select logic) 指针 (pointer) 被更新为指向 \( \mathrm{D}_0\mathrm{VC}_1 \) ARB。当且仅当授权被虚拟通道选择逻辑接受时，DV ARB 指针才被更新。在此情况下，仅 \( \mathrm{VC}_0 \) ARB 指针被更新为指向下一请求 (request)，即请求 \( \mathrm{S}_1\mathrm{VC}_0 \)，而 \( \mathrm{D}_0\mathrm{VC}_1 \) ARB 指针保持不变。对请求 \( \mathrm{S}_0\mathrm{VC}_0 \) 的授权 (grant) 消耗 \( \mathrm{VC}_0 \) 信用。




[0176] Clock cycle 2: \( \mathrm{VC}_0 \) credit is not available due to grant to \( \mathrm{S}_0\mathrm{VC}_0 \) in previous clock cycle; all \( \mathrm{VC}_0 \) requests are masked. As a result, \( \mathrm{D}_0\mathrm{VC}_0 \) ARB sees no request. the pointer of \( \mathrm{D}_0\mathrm{VC}_1 \) ARB (which sees requests from \( \mathrm{S}_0\mathrm{VC}_1 \) and \( \mathrm{S}_1\mathrm{VC}_1 \) ) is at request \( \mathrm{S}_0\mathrm{VC}_1 \) so \( \mathrm{D}_0\mathrm{VC}_1 \) ARB grants request \( \mathrm{S}_0\mathrm{VC}_1 \) . The VC select logic pointer is at \( \mathrm{D}_0\mathrm{VC}_1 \) thus the \( \mathrm{D}_0\mathrm{VC}_1 \) grants are accepted. VC select logic pointer is updated to favor \( \mathrm{D}_0\mathrm{VC}_0\mathrm{ARB} \) . The \( \mathrm{D}_0\mathrm{VC}_1\mathrm{ARB} \) pointer is updated to favor request \( \mathrm{S}_1\mathrm{VC}_1 \) . The grant of request \( \mathrm{S}_0\mathrm{VC}_1 \) consumes \( \mathrm{VC}_1 \) credits.

> 
[0176] 时钟周期 (clock cycle) 2：由于上一时钟周期向 \( \mathrm{S}_0\mathrm{VC}_0 \) 进行了授权 (grant)，\( \mathrm{VC}_0 \) 的信用 (credit) 不可用；所有 \( \mathrm{VC}_0 \) 请求 (request) 均被屏蔽 (masked)。因此，\( \mathrm{D}_0\mathrm{VC}_0 \) 仲裁器 (ARB) 未看到任何请求。\( \mathrm{D}_0\mathrm{VC}_1 \) 仲裁器（其看到来自 \( \mathrm{S}_0\mathrm{VC}_1 \) 和 \( \mathrm{S}_1\mathrm{VC}_1 \) 的请求）的指针 (pointer) 位于请求 \( \mathrm{S}_0\mathrm{VC}_1 \) 处，因此 \( \mathrm{D}_0\mathrm{VC}_1 \) 仲裁器授权请求 \( \mathrm{S}_0\mathrm{VC}_1 \)。VC 选择逻辑 (VC select logic) 指针位于 \( \mathrm{D}_0\mathrm{VC}_1 \) 处，因此 \( \mathrm{D}_0\mathrm{VC}_1 \) 的授权被接受。VC 选择逻辑指针被更新为偏向 \( \mathrm{D}_0\mathrm{VC}_0\mathrm{ARB} \)。\( \mathrm{D}_0\mathrm{VC}_1\mathrm{ARB} \) 的指针被更新为偏向请求 \( \mathrm{S}_1\mathrm{VC}_1 \)。对请求 \( \mathrm{S}_0\mathrm{VC}_1 \) 的授权消耗 \( \mathrm{VC}_1 \) 信用。




[0177] Clock cycle 3: \( \mathrm{VC}_0 \) credit has not yet returned thus \( \mathrm{D}_0\mathrm{VC}_0 \) ARB sees no request. \( \mathrm{D}_0\mathrm{VC}_1 \) ARB sees requests from \( \mathrm{S}_0\mathrm{VC}_1 \) and \( \mathrm{S}_1\mathrm{VC}_1 \cdot \mathrm{D}_0\mathrm{VC}_1 \) ARB grants request \( \mathrm{S}_1\mathrm{VC}_1 \) . \( \mathrm{VC} \) select logic pointer is at \( \mathrm{D}_0\mathrm{VC}_0 \) but since there is no grant from \( \mathrm{D}_0\mathrm{VC}_0 \) , the VC select logic accepts grants from \( \mathrm{D}_0\mathrm{VC}_1 \) . The \( \mathrm{D}_0\mathrm{VC}_1\mathrm{ARB} \) pointer is updated to favor request \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_1 \) .

> 
[0177] 时钟周期 3：\( \mathrm{VC}_0 \) 的信用 (credit) 尚未返回，因此 \( \mathrm{D}_0\mathrm{VC}_0 \) 仲裁器 (ARB) 未看到任何请求。\( \mathrm{D}_0\mathrm{VC}_1 \) 仲裁器看到来自 \( \mathrm{S}_0\mathrm{VC}_1 \) 和 \( \mathrm{S}_1\mathrm{VC}_1 \) 的请求。\( \mathrm{D}_0\mathrm{VC}_1 \) 仲裁器批准 (grant) 请求 \( \mathrm{S}_1\mathrm{VC}_1 \)。\( \mathrm{VC} \) 选择逻辑 (VC select logic) 指针位于 \( \mathrm{D}_0\mathrm{VC}_0 \)，但由于 \( \mathrm{D}_0\mathrm{VC}_0 \) 没有授权，VC 选择逻辑接受来自 \( \mathrm{D}_0\mathrm{VC}_1 \) 的授权。\( \mathrm{D}_0\mathrm{VC}_1\mathrm{ARB} \) 指针被更新以优先处理请求 \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_1 \)。




[0178] Clock cycle 4: \( \mathrm{VC}_{\mathrm{O}} \) credit is returned. The \( \mathrm{D}_{\mathrm{O}}\mathrm{VC}_{\mathrm{O}} \) ARB sees requests \( \mathrm{S}_0\mathrm{VC}_0 \) and \( \mathrm{S}_1\mathrm{VC}_0 \) . The \( \mathrm{D}_0\mathrm{VC}_1 \) ARB sees requests \( \mathrm{S}_0\mathrm{VC}_1 \) and \( \mathrm{S}_1\mathrm{VC}_1 \) . The \( \mathrm{D}_0\mathrm{VC}_0 \) ARB grants request \( \mathrm{S}_1\mathrm{VC}_0 \) and \( \mathrm{D}_0\mathrm{VC}_1 \) ARB grants request \( \mathrm{S}_0\mathrm{VC}_1 \) . VC select logic pointer, which is at \( \mathrm{D}_0\mathrm{VC}_0 \) , accept grants from \( \mathrm{D}_0\mathrm{VC}_0 \) ARB. The VC select logic pointer is updated to favor \( \mathrm{D}_{\mathrm{O}}\mathrm{VC}_1 \) ARB grants. The \( \mathrm{D}_0\mathrm{VC}_0 \) ARB pointer is updated to favor request \( \mathrm{S}_0\mathrm{VC}_0 \) .

> 
[0178] 时钟周期 (clock cycle) 4：\( \mathrm{VC}_{\mathrm{O}} \) 的信用 (credit) 被返还。\( \mathrm{D}_{\mathrm{O}}\mathrm{VC}_{\mathrm{O}} \) 仲裁器 (ARB) 检测到请求 (request) \( \mathrm{S}_0\mathrm{VC}_0 \) 和 \( \mathrm{S}_1\mathrm{VC}_0 \)。\( \mathrm{D}_0\mathrm{VC}_1 \) 仲裁器 (ARB) 检测到请求 \( \mathrm{S}_0\mathrm{VC}_1 \) 和 \( \mathrm{S}_1\mathrm{VC}_1 \)。\( \mathrm{D}_0\mathrm{VC}_0 \) 仲裁器 (ARB) 授予 (grant) 请求 \( \mathrm{S}_1\mathrm{VC}_0 \)，并且 \( \mathrm{D}_0\mathrm{VC}_1 \) 仲裁器 (ARB) 授予请求 \( \mathrm{S}_0\mathrm{VC}_1 \)。位于 \( \mathrm{D}_0\mathrm{VC}_0 \) 的 VC 选择逻辑 (VC select logic) 指针 (pointer) 接受来自 \( \mathrm{D}_0\mathrm{VC}_0 \) 仲裁器 (ARB) 的授予 (grant)。VC 选择逻辑指针被更新为偏向 \( \mathrm{D}_{\mathrm{O}}\mathrm{VC}_1 \) 仲裁器 (ARB) 的授予。\( \mathrm{D}_0\mathrm{VC}_0 \) 仲裁器 (ARB) 指针被更新为偏向请求 \( \mathrm{S}_0\mathrm{VC}_0 \)。




[0179] Thus in the above example, all requests are granted in 4 cycles, and zero requests are skipped, thereby to eliminate starvation.

> 
[0179] 因此，在上述示例中，所有请求都在 4 个周期内被授予，且没有请求被跳过，从而消除了饥饿 (starvation)。




[0180] The virtual channel select logic typically decides which DV ARB grants need to be considered. Having conventional or simple LRU logic with a grant pointer updated for every grant from DV ARB will lead to unfairness between virtual channels, e.g. as shown in FIG. 5. In this example VC0 has requests from both S0 and S1 whereas VC1 has only a request from S0. With this kind of traffic pattern, S0VC1 gets 50% of the bandwidth, whereas remaining 50% bandwidth is split between S0VC0 and S1VC0. This bandwidth split is seen in the grant vector in FIG. 14. The reason for this unfairness is, typically, that the grant pointer of the virtual channel select logic is updated for every grant from DV ARB, irrespective of the number of requests presented to that DV ARB. However, this bandwidth aka BW unfairness may be remedied by updating the virtual channel select logic grant pointer only after all active requests in the selected DV ARB are serviced e.g. as shown in FIG. 15. Virtual channel select logic may have input (e.g. wrap input) from DV ARB's which indicates when all active requests have been serviced. After (or responsive to) receiving wrap input, the virtual channel select logic pointer may be updated to favor the next DV ARB. As is apparent from the grant vector of FIG. 15, all requests, irrespective of their virtual channels, may get equal bandwidth.

> 
[0180] 虚拟通道选择逻辑 (virtual channel select logic) 通常决定需要将哪些 DV ARB 授权 (DV ARB grants) 纳入考虑。若采用传统或简单的最近最少使用 (Least Recently Used, LRU) 逻辑，并针对来自 DV ARB 的每一次授权都更新授权指针 (grant pointer)，则会导致虚拟通道之间的不公平，例如如图 5 所示。在该示例中，VC0 具有来自 S0 和 S1 两者的请求，而 VC1 仅具有来自 S0 的请求。在这种流量模式 (traffic pattern) 下，S0VC1 获得 50% 的带宽，而剩余 50% 的带宽在 S0VC0 和 S1VC0 之间分配。这种带宽分配可在图 14 的授权向量 (grant vector) 中看到。造成这种不公平的原因通常在于，虚拟通道选择逻辑的授权指针会针对来自 DV ARB 的每一次授权进行更新，而与该 DV ARB 所呈现的请求数量无关。然而，这种带宽（即 BW）不公平可以通过仅在所选 DV ARB 中的所有活跃请求 (active requests) 均被服务完毕之后才更新虚拟通道选择逻辑授权指针来加以补救，例如如图 15 所示。虚拟通道选择逻辑可以具有来自 DV ARB 的输入（例如回绕输入 (wrap input)），该输入指示所有活跃请求何时均已被服务完毕。在接收到（或响应于接收到）回绕输入之后，虚拟通道选择逻辑指针可被更新以偏向下一 DV ARB。从图 15 的授权向量显而易见的是，所有请求，无论其虚拟通道如何，均可获得相等的带宽。




[0181] FIG. 16 shows a starvation free dispatch unit (Rolling RR-LRU) described herein for \( 2 \times 3 \) switch with 2 virtual channels (VCs) in FIG. 9.

> 
[0181] 图 16 示出了本文所述的用于图 9 中具有 2 个虚拟通道 (virtual channels, VCs) 的 \( 2 \times 3 \) 交换机 (switch) 的无饥饿调度单元 (starvation free dispatch unit)（Rolling RR-LRU）。




[0182] FIGS. 17a-17b, taken together, show a pre-creditor crediting scheme with an existing RR-LRU dispatch unit for a \( 2 \times 3 \) switch with 2 virtual channels (VCs), shown in FIG. 9, which has area and power penalty.

> 
[0182] 图 17a-17b 合在一起示出了一种用于图 9 所示、具有 2 个虚拟通道 (virtual channel, VC) 的 \( 2 \times 3 \) 交换机 (switch) 的预授信 (pre-creditor) 信用方案 (crediting scheme)，该方案采用现有 RR-LRU 调度单元 (dispatch unit)，并具有面积和功耗代价 (area and power penalty)。




[0183] Area: Pre-creditor vs Credit at dispatch: The table of FIG. 21 shows buffer depth for a \( 6 \times 6 \) switch with 2 virtual channels, assuming maximum transaction unit (MTU) 5, ready queue depth 1, and RTT (round trip latency excluding ready queue) 10. Extra credit indicates the credit which may be required to expose request/s from all sources to a destination per Virtual channel. From the table of FIG. 21, it is apparent that the pre-creditor scheme requires 2.7 times more credit compared to the "credit at dispatch" scheme. This factor increases with increase in switch size and in the number of virtual channels. A "credit at dispatch" scheme does not need a ready queue, thus the "credit at dispatch" crediting scheme is area efficient compared to the pre creditor scheme e.g. as shown in the table of FIG. 21.

> 
[0183] 面积：预授信 (Pre-creditor) 与调度时授信 (Credit at dispatch) 对比：图 21 的表格 (table) 示出了具有 2 个虚拟通道 (virtual channel) 的 \(6 \times 6\) 交换机 (switch) 的缓冲区深度 (buffer depth)，假设最大事务单元 (maximum transaction unit, MTU) 为 5、就绪队列深度 (ready queue depth) 为 1，以及 RTT（往返时延 (round trip latency)，不包括就绪队列）为 10。额外信用 (Extra credit) 表示每个虚拟通道 (Virtual channel) 上将来自所有源 (source) 的请求 (request/s) 暴露给一个目的端 (destination) 可能需要的信用 (credit)。从图 21 的表格可以明显看出，与“调度时授信 (credit at dispatch)”方案相比，预授信 (pre-creditor) 方案所需信用约为前者的 2.7 倍。该倍数 (factor) 随交换机规模 (switch size) 和虚拟通道 (virtual channel) 数量的增加而增大。“调度时授信 (credit at dispatch)”方案不需要就绪队列 (ready queue)，因此与预授信 (pre-creditor) 方案相比，“调度时授信 (credit at dispatch)”授信方案 (crediting scheme) 具有面积高效 (area efficient) 的优点，例如如图 21 的表格所示。




[0184] These equations may be used for computation of credit:

> 
[0184] 这些方程可用于信用 (credit) 的计算：




[0185] Credit at dispatch

> 
[0185] 调度时信用 (Credit at dispatch)




RTT+MTU

> 
往返时间 (RTT) + 最大传输单元 (MTU)




[0186] Pre creditor

> 
[0186] 预授信器 (Pre creditor)




RTT+MTU+ready queue depth+Extra credit (EC)

> 
往返时间 (RTT)+最大传输单元 (MTU)+就绪队列深度 (ready queue depth)+额外信用 (Extra credit, EC)




Where EC=(#src-1)*MTU

> 
其中 EC=(#src-1)*MTU




[0187] Performance: RR-LRU vs LRU-LRU: The graph of FIG. 20 shows ARB efficiency, comparing RR-LRU vs LRU-LRU arbitration schemes. From the graph it is apparent that in all test cases RR-LRU has more or higher or better performance compared to LRU-LRU, with a max performance gain of 30% and a min performance gain of 1%. These results are given for single beat only, for multi beat only, and for a mix of single beat and multi beat traffic, for a \( 6 \times 6 \) switch.

> 
[0187] 性能：轮询-最近最少使用 (RR-LRU) 与最近最少使用-最近最少使用 (LRU-LRU) 对比：FIG. 20 的图表展示了仲裁效率 (ARB efficiency)，比较了 RR-LRU 与 LRU-LRU 仲裁方案 (arbitration schemes)。从图中可以明显看出，在所有测试用例 (test cases) 中，与 LRU-LRU 相比，RR-LRU 具有更多、更高或更好的性能，最大性能增益 (performance gain) 为 30%，最小性能增益为 1%。这些结果仅针对单拍 (single beat)、仅针对多拍 (multi beat)，以及针对单拍与多拍混合流量 (traffic) 给出，适用于 \( 6 \times 6 \) 交换机 (switch)。




[0188] From the graph (ARB efficiency RR vs LRU) of FIG. 20, it is apparent that the RR-LRU arbitration scheme has performance gain over LRU-LRU arbitration and from the table of FIG. 21, it is apparent that creditor at dispatch has area, hence power benefit, over pre creditor. Creditor at dispatch with Rolling RR-LRU arbitration scheme has both area/power and performance benefits, and is starvation free. Thus, virtual channel starvation free Rolling RR-LRU iSLIP algorithm is a useful solution for switches generally.

> 
[0188] 从图20的图表（ARB 效率 RR 与 LRU 对比）可以明显看出，轮询-最近最少使用 (RR-LRU) 仲裁方案相比最近最少使用-最近最少使用 (LRU-LRU) 仲裁具有性能增益；而从图21的表格可以明显看出，调度时信用 (credit at dispatch) 相比预信用 (pre-creditor) 具有面积优势，并因此具有功耗优势。采用滚动轮询-最近最少使用 (Rolling RR-LRU) 仲裁方案的调度时信用 (credit at dispatch) 同时具有面积/功耗和性能优势，并且无饥饿 (starvation free)。因此，虚拟通道 (virtual channel) 无饥饿的滚动轮询-最近最少使用 (Rolling RR-LRU) iSLIP 算法是交换机 (switch) 的通用有用解决方案。




[0189] FIGS. 18a-18b, taken together, show the "credit at dispatch" crediting scheme with existing RR-LRU dispatch unit (for \( 2 \times 3 \) switch with 2 virtual channels aka VCs in FIG. 9) which has a virtual channel (VC) starvation issue.

> 
[0189] 图 18a-18b 合起来示出采用现有 RR-LRU 调度单元 (dispatch unit) 的“调度时信用 (credit at dispatch)”信用方案 (crediting scheme)（用于图 9 中具有 2 个虚拟通道 (virtual channel)（也称为 VC）的 \( 2 \times 3 \) 交换机 (switch)），该方案存在虚拟通道 (VC) 饥饿 (starvation) 问题。




[0190] FIGS. 19a-19b, taken together, show the "credit at dispatch" crediting scheme with starvation free Rolling RR-LRU dispatch unit described herein, for \( 2 \times 3 \) switch with 2 virtual channels aka VCs in FIG. 9. Thus FIGS. 19a-19b illustrate a "credit at dispatch" scheme with a Rolling RR-LRU dispatch unit which is a starvation free scheme.

> 
[0190] 图 19a-19b 结合起来展示了本文所述的无饥饿 (starvation free) 滚动 RR-LRU (Rolling RR-LRU) 调度单元 (dispatch unit) 的“调度时信用” (credit at dispatch) 信用方案，该方案用于图 9 中具有 2 个虚拟通道 (virtual channel, VC)（又称 VC）的 \( 2 \times 3 \) 交换机 (switch)。因此，图 19a-19b 示出了采用滚动 RR-LRU (Rolling RR-LRU) 调度单元 (dispatch unit) 的“调度时信用” (credit at dispatch) 方案，该方案是一种无饥饿 (starvation free) 方案。




[0191] The term "all" is used herein for simplicity, to describe example embodiments. It is appreciated however that alternatively, whatever is said herein to be true of or to characterize or to pertain to, "all" members of, or "each" member of, or "every" member of, a certain set can also, in other embodiments, be true of, or characterize or pertain to, most but not all members of that set, or all but a few members of that set, or at least one (but less than all) member/s of the set.

> 
[0191] 术语“全部” (all) 在本文中为简化起见而用于描述示例性实施例。然而应理解，替代地，本文中关于某一集合 (set) 的“全部” (all) 成员、“每个” (each) 成员或“每一” (every) 成员所述为真、所表征或所涉及的任何内容，在其他实施例中也可以针对该集合的大多数但非全部成员、该集合除少数成员之外的全部成员、或该集合的至少一个（但少于全部）成员为真、对其进行表征或与之相关。




[0192] For example, a scheme may mask "all" requests, as described herein. But alternatively, most but not all requests, or all but a few requests, or plural requests, but less than all, may be masked. To give another example, flow controls are used to prevent any packet drop within switches as described herein. But alternatively, flow controls may be used to prevent most but not all packet drop within switches, or all but a few packet drop within switches, or at least one (but less than all) packet drop/s within switches.

> 
[0192] 例如，一种方案可以如本文所述屏蔽 (mask)“全部”请求。但作为替代，可以屏蔽大多数但非全部请求，或除少数请求之外的全部请求，或多个但少于全部的请求。再举一例，如本文所述，使用流控 (flow controls) 来防止交换机 (switches) 内的任何丢包 (packet drop)。但作为替代，可以使用流控 (flow controls) 来防止交换机 (switches) 内大多数但非全部丢包 (packet drop)，或除少数丢包之外的全部丢包 (packet drop)，或交换机 (switches) 内至少一个（但少于全部）丢包 (packet drop/s)。




[0193] It is appreciated that software components of the present invention may, if desired, be implemented in ROM (read only memory) form. The software components may, generally, be implemented in firmware or hardware, if desired, using conventional techniques. It is further appreciated that the software components may be instantiated, for example as a computer program product, or on a tangible medium. In some cases, it may be possible to instantiate the software components as a signal interpretable by an appropriate computer, although such an instantiation may be excluded in certain embodiments of the present invention.

> 
[0193] 应当理解，本发明的软件组件 (software components) 如果需要，可以以只读存储器（ROM, read only memory）形式实现。如果需要，这些软件组件通常可以使用常规技术以固件 (firmware) 或硬件 (hardware) 实现。还应当理解，这些软件组件可以例如作为计算机程序产品 (computer program product) 或承载于有形介质 (tangible medium) 上而实例化 (instantiated)。在某些情况下，这些软件组件可能可以实例化为可由适当计算机 (computer) 解释的信号 (signal)，不过在本发明的某些实施例中可能排除这种实例化。




[0194] It is appreciated that various features of the invention which are, for clarity, described in the contexts of separate embodiments may also be provided in combination in a single embodiment. Conversely, various features of the invention which are, for brevity, described in the context of a single embodiment, may also be provided separately, or in any suitable sub-combination.

> 
[0194] 应当理解，为清楚起见，在分开的实施例的上下文中描述的本发明的各种特征，也可以组合地提供在单个实施例中。相反，为简洁起见，在单个实施例的上下文中描述的本发明的各种特征，也可以单独提供，或以任何合适的子组合提供。




[0195] It will be appreciated by persons skilled in the art that the present invention is not limited by what has been particularly shown and described hereinabove. Rather the scope of the invention includes, inter alia, the appended claims and equivalents thereof.

> 
[0195] 本领域技术人员将理解，本发明不受上文具体展示和描述的内容的限制。相反，本发明的范围尤其包括所附权利要求及其等同物。




1. A switching system having plural input ports and plural output ports and comprising:

> 
1. 一种具有多个输入端口 (input ports) 和多个输出端口 (output ports) 的交换系统 (switching system)，包括：




an input queued switch with plural virtual channels, only one of which can, at a given time, access a given output port from among said plural output ports,

> 
一种具有多个虚拟通道 (virtual channel) 的输入排队交换机 (input queued switch)，在任一给定时刻，其中只有一个虚拟通道能够访问所述多个输出端口 (output port) 中的给定输出端口，




wherein the input queued switch includes an arbiter apparatus that controls said plural input ports and plural output ports to ensure that at least one input port, from among said plural input ports, transmits at most one cell at a time, and also that at least one output port, from among said plural output ports, which receives a cell, receives that cell over only 1 virtual channel (VC) from among said plural virtual channels,

> 
其中，所述输入排队交换机 (input queued switch) 包括仲裁器装置 (arbiter apparatus)，该仲裁器装置控制所述多个输入端口 (input port) 和所述多个输出端口 (output port)，以确保所述多个输入端口中的至少一个输入端口一次至多发送一个信元 (cell)，并且还确保所述多个输出端口中接收信元的至少一个输出端口仅通过所述多个虚拟信道 (virtual channel, VC) 中的 1 个虚拟信道接收该信元。




wherein said arbiter apparatus functions as a dispatch unit in which at least one output port, from among said plural output ports, receives at most one cell at a time.

> 
其中，所述仲裁器装置 (arbiter apparatus) 用作调度单元 (dispatch unit)，在所述调度单元中，所述多个输出端口中的至少一个输出端口 (output port) 一次至多接收一个信元 (cell)。




2. A system according to claim 1 wherein the arbiter apparatus comprises:

> 
2. 根据权利要求1所述的系统，其中所述仲裁器装置 (arbiter apparatus) 包括：




a first set of arbiters which selects, for at least one output port O,

> 
第一组仲裁器 (first set of arbiters)，其针对至少一个输出端口 (output port) O 进行选择，




at least one input port from among said plural input ports; and

> 
所述多个输入端口 (input ports) 中的至少一个输入端口 (input port)；以及




at least one virtual channel from among said plural virtual channels characterized in that said at least one input port has at least one queued cell, whose destination is output port O, in each of said at least one virtual channel, and

> 
所述多个虚拟通道 (plural virtual channels) 中的至少一个虚拟通道 (virtual channel)，其特征在于，所述至少一个输入端口 (input port) 在所述至少一个虚拟通道 (virtual channel) 的每一个中具有至少一个排队信元 (queued cell)，所述至少一个排队信元的目的地为输出端口 (output port) O，并且




a second set of arbiters, which selects, for each input port I from among said plural input ports, at least one output port \( \mathrm{O} \) , from among said output ports, characterized in that said first set of arbiters selected input port I for output port \( \mathrm{O} \) .

> 
第二组仲裁器 (arbiters)，其针对所述多个输入端口 (input ports) 中的每个输入端口 I，从所述输出端口 (output ports) 中选出至少一个输出端口 \( \mathrm{O} \)，其特征在于，所述第一组仲裁器为输出端口 \( \mathrm{O} \) 选择了输入端口 I。




3. A system according to claim 2 wherein the first set includes, for each of plural output ports, a subset of arbiters to select, at least once, an input port I from among input ports which is requesting that output port as the input port I's destination and a virtual channel \( \mathrm{V} \) from among virtual channels which is requesting that output port as virtual channel V's destination, thereby to provide plural subsets of arbiters.

> 
3. 根据权利要求 2 所述的系统 (system)，其中所述第一集合 (first set) 包括：针对多个输出端口 (output ports) 中的每一个，一个仲裁器子集 (subset of arbiters)，用于至少一次地从请求将所述输出端口作为输入端口 I (input port I) 的目的地的输入端口 (input ports) 中，以及从请求将所述输出端口作为虚拟通道 \( \mathrm{V} \) (virtual channel \( \mathrm{V} \)) 的目的地的虚拟通道 (virtual channels) 中，选择输入端口 I 和虚拟通道 \( \mathrm{V} \)，从而提供多个仲裁器子集。




4. A system according to claim 3 wherein at least one subset of arbiters includes an arbiter per virtual channel, thereby to define a DV arbiter per virtual channel, thus providing plural DV arbiters.

> 
4. 一种根据权利要求3所述的系统，其中至少一个仲裁器子集 (subset of arbiters) 包括每虚拟信道 (virtual channel) 一个仲裁器 (arbiter)，从而为每个虚拟信道定义一个DV仲裁器 (DV arbiter)，由此提供多个DV仲裁器。




5. A system according to claim 4 wherein the at least one subset of arbiters also includes virtual channel select logic to select among said plural DV arbiters.

> 
5. 一种根据权利要求4所述的系统 (system)，其中仲裁器 (arbiter) 的所述至少一个子集还包括虚拟通道选择逻辑 (virtual channel select logic)，用于在所述多个DV仲裁器 (DV arbiter) 之间进行选择。




6. A system according to claim 3 wherein plural input port requests all to a single virtual channel and whose destinations all comprise a single output port, are all connected to a single DV arbiter in a single subset of arbiters, whereas input port requests to different virtual channels, but whose destinations all comprise a single output port, are connected to different DV arbiters in a single subset of arbiters.

> 
6. 一种根据权利要求3所述的系统，其中多个输入端口 (input port) 请求均指向单个虚拟信道 (virtual channel) 且其目的地均包括单个输出端口 (output port) 的，全部连接到单个仲裁器子集 (subset of arbiters) 中的单个 DV 仲裁器 (DV arbiter)，而指向不同虚拟信道、但其目的地均包括单个输出端口的输入端口请求，则连接到单个仲裁器子集中的不同 DV 仲裁器。




7. A system according to claim 4 wherein at least one DV arbiter uses an arbitration scheme to select among input ports, and wherein said arbitration scheme used by said DV arbiter comprises a Round-robin scheme which uses circular priority to grant the requests.

> 
7. 一种根据权利要求4所述的系统，其中至少一个DV仲裁器 (DV arbiter) 使用仲裁方案 (arbitration scheme) 在多个输入端口 (input ports) 之间进行选择，并且其中所述DV仲裁器 (DV arbiter) 所使用的所述仲裁方案 (arbitration scheme) 包括轮询方案 (Round-robin scheme)，该轮询方案 (Round-robin scheme) 使用循环优先级 (circular priority) 来授予请求。




8. A system according to claim 7 wherein the DV arbiter updates said circular priority only after receiving an accept, from the second set of arbiters, through the virtual channel select logic.

> 
8. 一种根据权利要求7所述的系统，其中所述DV仲裁器 (DV arbiter) 仅在通过所述虚拟通道选择逻辑 (virtual channel select logic) 从所述第二组仲裁器 (second set of arbiters) 接收到接受 (accept) 之后，才更新所述循环优先级 (circular priority)。




9. A system according to claim 5 wherein the virtual channel select logic uses an arbitration scheme to select a DV arbiter to pass a granted input port, from among said plural input ports, to the second set of arbiters, from among plural DV arbiters which each have a granted source.

> 
9. 根据权利要求5所述的系统，其中所述虚拟通道选择逻辑 (virtual channel select logic) 使用仲裁方案 (arbitration scheme)，从多个DV仲裁器 (DV arbiter) 中选择一个DV仲裁器，以将所述多个输入端口中的已获授权输入端口 (granted input port) 传递至第二组仲裁器 (second set of arbiters)，所述多个DV仲裁器中的每一个均具有已获授权源 (granted source)。




10. A system according to claim 9 wherein said arbitration scheme used by the virtual channel select logic comprises a round robin arbitration scheme.

> 
10. 根据权利要求9所述的系统，其中所述虚拟通道选择逻辑 (virtual channel select logic) 所使用的仲裁方案 (arbitration scheme) 包括轮询仲裁方案 (round robin arbitration scheme)。




11. A system according to claim 5 wherein the DV arbiter selected by the virtual channel select logic generates a WRAP signal when all active input ports in that DV arbiter are granted or before again granting an input port.

> 
11. 根据权利要求5所述的系统，其中由虚拟通道选择逻辑 (virtual channel select logic) 选择的DV仲裁器 (DV arbiter) 在该DV仲裁器中的所有活动输入端口 (active input ports) 均被授权 (granted) 时，或在再次授权一个输入端口之前，生成WRAP信号 (WRAP signal)。




12. A system according to claim 5 wherein once the VC select logic has selected a DV arbiter, thereby to define a currently selected DV arbiter, the VC select logic moves to a new DV arbiter only after receiving a WRAP signal from the currently selected DV arbiter.

> 
12. 一种根据权利要求 5 所述的系统，其中一旦虚拟通道选择逻辑 (VC select logic) 已选择 DV 仲裁器 (DV arbiter)，从而限定当前选定的 DV 仲裁器，则所述 VC 选择逻辑只有在从所述当前选定的 DV 仲裁器接收到 WRAP 信号 (WRAP signal) 之后，才移动到新的 DV 仲裁器。




13. A system according to claim 5 wherein the virtual channel select logic passes an accept to a selected DV arbiter, when and only when the second set of arbiters accepts a grant from the first set of arbiters.

> 
13. 根据权利要求5所述的系统，其中所述虚拟信道选择逻辑 (virtual channel select logic) 将接受信号 (accept) 传递给选定的DV仲裁器 (DV arbiter)，当且仅当所述第二组仲裁器 (second set of arbiters) 接受来自所述第一组仲裁器 (first set of arbiters) 的授权 (grant)。




14. A system according to claim 2 wherein at least one arbiter in the second set of arbiters uses a priority scheme in which a request, which has a given priority, receives a grant before other requests, which have priorities lower than the given priority, receive grants.

> 
14. 根据权利要求2所述的系统，其中所述第二组仲裁器 (arbiter) 中的至少一个仲裁器使用一种优先级方案 (priority scheme)，在该方案中，具有给定优先级的请求 (request) 在具有低于所述给定优先级的优先级的其他请求之前获得授权 (grant)。




15. A system according to claim 5 wherein said switch uses credit-based flow control, whereby packets are transmitted to an output port, from among said output ports, only when buffer space is known to exist at the destination of said output port, to avoid packet drop in at least one switch.

> 
15. 一种根据权利要求5所述的系统，其中所述交换机 (switch) 使用基于信用的流控 (credit-based flow control)，由此，仅当已知所述输出端口 (output port) 的目的地处存在缓冲空间 (buffer space) 时，才将分组 (packet) 传输至所述输出端口中的一个输出端口，以避免在至少一个交换机中发生丢包 (packet drop)。




16. A system according to claim 15 wherein, to support said credit-based flow control, the switch maintains a counter for every destination per virtual channel, which keeps track of buffer space per destination by decrementing the counter for every packet sent to a given destination and incrementing the counter for every credit returned from said given destination, and wherein credits are returned from a destination D from among said output ports, whenever a destination buffer at destination D is freed up.

> 
16. 一种根据权利要求15所述的系统，其中，为了支持所述基于信用的流控制 (credit-based flow control)，所述交换机针对每个虚拟通道 (virtual channel) 的每个目的地 (destination) 维护一个计数器 (counter)，所述计数器通过每向给定目的地发送一个分组 (packet) 就递减所述计数器、每从所述给定目的地返回一个信用 (credit) 就递增所述计数器，来跟踪每个目的地的缓冲空间 (buffer space)，并且其中，每当目的地D处的目的地缓冲区 (destination buffer) 被释放时，就从所述输出端口 (output port) 中的目的地D返回信用 (credit)。




17. A system according to claim 16 wherein Virtual Output Queues store incoming packets, and wherein each destination's and virtual channel's credit counter generates a ready indication whenever a given destination and a given virtual channel have enough credit to accommodate a packet, and wherein, when the ready indication is asserted, requests to transmit packets through said switch in all input ports' Virtual Output Queue of said destination and virtual channel are exposed to the dispatch unit, else all requests to transmit packets through said switch are masked, thereby to provide a "credit at dispatch" scheme of credit-based flow control.

> 
17. 根据权利要求16所述的系统，其中虚拟输出队列 (Virtual Output Queue) 存储传入分组 (incoming packet)，并且其中每个目的端和虚拟通道 (virtual channel) 的信用计数器 (credit counter) 每当给定目的端和给定虚拟通道具有足够信用以容纳一个分组时生成就绪指示 (ready indication)，并且其中，当所述就绪指示被断言 (asserted) 时，所述目的端和虚拟通道在所有输入端口 (input port) 的虚拟输出队列 (Virtual Output Queue) 中的、通过所述交换机 (switch) 传输分组的请求被暴露给调度单元 (dispatch unit)，否则通过所述交换机传输分组的所有请求被屏蔽 (masked)，从而提供基于信用 (credit-based) 的流控 (flow control) 的“调度时信用” (“credit at dispatch”) 方案。




18. A switching method comprising:

> 
18. 一种交换方法 (switching method)，包括：




providing an input queued switch with plural virtual channels, only one of which can, at a given time, access a given output port from among plural output ports; and

> 
提供一种输入排队交换机 (input queued switch)，其具有多个虚拟通道 (virtual channels)，在给定时间，这些虚拟通道中只有一个能够访问多个输出端口 (output ports) 中的给定输出端口 (output port)；以及




using an arbiter apparatus to control plural input ports and said plural output ports, to ensure that at least one input port, from among said plural input ports, transmits at most one cell at a time, and also that at least one output port, from among said plural output ports, which receives a cell, receives that cell over only one virtual channel (VC) from among said plural virtual channels,

> 
使用仲裁器装置 (arbiter apparatus) 控制多个输入端口 (input ports) 和所述多个输出端口 (output ports)，以确保所述多个输入端口中的至少一个输入端口每次至多传输一个信元 (cell)，并且还确保所述多个输出端口中接收信元的至少一个输出端口仅经由所述多个虚拟通道 (virtual channel, VC) 中的一个虚拟通道接收该信元，




thereby to function as a dispatch unit in which at least one output port, from among said plural output ports, receives at most one cell at a time.

> 
从而用作调度单元 (dispatch unit)，其中，在所述多个输出端口 (output port) 中的至少一个输出端口一次至多接收一个信元 (cell)。




19. A system according to claim 1 wherein the system has \( \mathrm{N} \) inputs, \( \mathrm{M} \) outputs, and \( \mathrm{K} \) virtual channels and wherein the arbiter apparatus finds a set of up to min (M, N) cells to transmit over the switch.

> 
19. 根据权利要求1所述的系统，其中所述系统具有 \( \mathrm{N} \) 个输入、\( \mathrm{M} \) 个输出和 \( \mathrm{K} \) 个虚拟通道 (virtual channels)，并且其中所述仲裁器装置 (arbiter apparatus) 找出最多 min (M, N) 个信元 (cells) 以通过交换机 (switch) 传输。




20. A system according to claim 14 and wherein said priority scheme comprises a round robin scheme.

> 
20. 一种根据权利要求14所述的系统 (system)，并且其中所述优先级方案 (priority scheme) 包括轮询方案 (round robin scheme)。




21. A system according to claim 14 and wherein said priority scheme comprises a Least Recently Used (LRU) scheme in which at least one request which got a grant less recently, has higher priority relative to requests which got grants more recently.

> 
21. 一种根据权利要求14所述的系统，其中所述优先级方案 (priority scheme) 包括最近最少使用 (Least Recently Used, LRU) 方案，在所述最近最少使用 (LRU) 方案中，至少一个较久之前获得授权 (grant) 的请求相对于较近获得授权的请求具有更高优先级。




22. A system according to claim 15 wherein, to support said credit-based flow control, the switch maintains a counter for every destination per virtual channel, which keeps track of buffer space per destination by incrementing the counter for every packet sent to a given destination, and decrementing the counter for every credit returned from said given destination and wherein credits are returned from a destination D from among said output ports, whenever a destination buffer at destination D is freed up.

> 
22. 根据权利要求15所述的系统，其中，为支持所述基于信用的流控（credit-based flow control），所述交换机为每个虚拟通道（virtual channel）的每个目的地（destination）维护一个计数器（counter），该计数器通过每向给定目的地发送一个分组（packet）就递增该计数器、并且每从所述给定目的地返回一个信用（credit）就递减该计数器，来跟踪每个目的地的缓冲空间（buffer space），并且其中，每当目的地D处的目的地缓冲器（destination buffer）被释放时，就从所述输出端口（output ports）中的目的地D返回信用。




US 2023/0070690 A1

> 
US 2023/0070690 A1




23. A system according to claim 17 wherein the virtual channel select logic does not pass said given virtual channel's DV arbiter's grants when said ready indication is not high.

> 
23. 一种根据权利要求17所述的系统，其中当所述就绪指示 (ready indication) 不为高时，所述虚拟通道选择逻辑 (virtual channel select logic) 不传递所述给定虚拟通道 (virtual channel) 的 DV 仲裁器 (DV arbiter) 的授权 (grants)。




24. A system according to claim 17 wherein the DV arbiter does not grant inputs when said ready indication is not high.

> 
24. 根据权利要求17所述的系统，其中当所述就绪指示（ready indication）不为高时，所述DV仲裁器（DV arbiter）不授予输入。




25. A system according to claim 16 wherein the counter is incremented each time a packet is sent to said given destination and is decremented each time a credit returns from said given destination.

> 
25. 一种根据权利要求16所述的系统，其中，每当向所述给定目的地发送分组 (packet) 时，计数器 (counter) 递增，并且每当从所述给定目的地返回信用 (credit) 时，所述计数器递减。




26. A system according to claim 2 wherein at least one arbiter, corresponding to a source S, in the second set of arbiters, uses a priority scheme to accept at least one grant, from among plural grants to source \( \mathrm{S} \) .

> 
根据权利要求2所述的系统，其中所述第二组仲裁器 (second set of arbiters) 中对应于源 \( \mathrm{S} \) 的至少一个仲裁器 (arbiter) 使用优先级方案 (priority scheme)，从向源 \( \mathrm{S} \) 的多个授权 (grant) 中接受至少一个授权 (grant)。




27. A system according to claim 2 wherein at least one arbiter in the second set of arbiters uses a priority scheme to accept a grant from among grants of DCS which have granted to this source.

> 
27. 一种根据权利要求2所述的系统，其中所述第二组仲裁器 (second set of arbiters) 中的至少一个仲裁器 (arbiter) 使用优先级方案 (priority scheme)，从DCS中已向该源 (source) 授权的各授权 (grant) 中接受一个授权。




28. A system according to claim 1 wherein said arbiter apparatus ensures that each input port, from among said plural input ports, transmits at most one cell at a time, and also that each output port, from among said plural output ports, which receives a cell, receives that cell over only 1 virtual channel (VC) from among said plural virtual channels,

> 
28. 一种根据权利要求1所述的系统 (system)，其中所述仲裁器装置 (arbiter apparatus) 确保：所述多个输入端口 (input port) 中的每个输入端口每次至多发送一个信元 (cell)，并且还确保：所述多个输出端口 (output port) 中接收信元的每个输出端口仅通过所述多个虚拟通道 (virtual channel, VC) 中的1个虚拟通道 (VC) 接收该信元，




and wherein said arbiter apparatus functions as a dispatch unit in which each output port, from among said plural output ports, receives at most one cell at a time.

> 
并且其中所述仲裁器装置 (arbiter apparatus) 用作调度单元 (dispatch unit)，在所述调度单元中，所述多个输出端口中的每个输出端口一次至多接收一个信元 (cell)。




29. A switching method comprising, in an input queued switch with plural virtual channels, only one of which can, at a given time, access a given output port from among plural output ports:

> 
29. 一种交换方法 (switching method)，包括：在具有多个虚拟通道 (virtual channels) 的输入排队交换机 (input queued switch) 中，在给定时刻，所述多个虚拟通道中只有一个能够访问多个输出端口 (output ports) 中的给定输出端口 (output port)：




controlling plural input ports and said plural output ports, to ensure that at least one input port, from among said plural input ports, transmits at most one cell at a time, and also that at least one output port, from among said plural output ports, which receives a cell, receives that cell over only one virtual channel (VC) from among said plural virtual channels,

> 
控制多个输入端口 (input ports) 和所述多个输出端口 (output ports)，以确保在所述多个输入端口中的至少一个输入端口每次至多发送一个信元 (cell)，并且还确保在所述多个输出端口中接收信元的至少一个输出端口仅通过所述多个虚拟通道 (virtual channels) 中的一个虚拟通道 (VC) 接收该信元，




whereby at least one output port, from among said plural output ports, receives at most one cell at a time.

> 
由此，所述多个输出端口 (output port) 中的至少一个输出端口一次至多接收一个信元 (cell)。
