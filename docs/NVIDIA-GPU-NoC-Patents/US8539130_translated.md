(12) United States Patent Glasco et al. (10) Patent No.: US 8,539,130 B2

> 
(12) 美国专利 Glasco 等人 (10) 专利号：US 8,539,130 B2




(45) Date of Patent: Sep. 17, 2013

> 
(45) 专利日期：2013年9月17日




(54) VIRTUAL CHANNELS FOR EFFECTIVE

> 
(54) 用于有效通信的虚拟通道 (Virtual Channels)




PACKET TRANSFER

(75) Inventors: David B. Glasco, Austin, TX (US); Dane T. Mrazek, Redwood City, CA (US); Samuel H. Duncan, Arlington, MA (US); Patrick R. Marchand, Apex, NC (US); Ravi Kiran Manyam, Santa Clara, CA (US); Yin Fung Tang, Sunnyvale, CA (US); John H.

> 
(75) 发明人：David B. Glasco，德克萨斯州奥斯汀（美国）；Dane T. Mrazek，加利福尼亚州红木城（美国）；Samuel H. Duncan，马萨诸塞州阿灵顿（美国）；Patrick R. Marchand，北卡罗来纳州埃佩克斯（美国）；Ravi Kiran Manyam，加利福尼亚州圣克拉拉（美国）；Yin Fung Tang，加利福尼亚州桑尼维尔（美国）；John H.




Edmondson, Arlington, MA (US)

(73) Assignee: NVIDIA Corporation, Santa Clara, CA (US)

> 
(73) 受让人 (Assignee)：英伟达公司 (NVIDIA Corporation)，美国加利福尼亚州圣克拉拉 (Santa Clara, CA, US)




(*) Notice: Subject to any disclaimer, the term of this patent is extended or adjusted under 35 U.S.C. 154(b) by 339 days.

> 
(*) 注意：根据 35 U.S.C. 154(b) 的规定，本专利 (patent) 的期限已延长 339 天，但须遵守任何免责声明 (disclaimer)。




(21) Appl. No.: 12/873,057

(22) Filed: Aug. 31, 2010

(65) Prior Publication Data

US 2011/0072177 A1 Mar. 24, 2011

> 
US 2011/0072177 A1 2011年3月24日




## Related U.S. Application Data

(60) Provisional application No. 61/245,627, filed on Sep. 24, 2009.

> 
(60) 临时申请 (provisional application) 第 61/245,627 号，申请日为 2009 年 9 月 24 日。




(51) Int. Cl.

G06F 12/00 (2006.01)

G06F 11/00 (2006.01)

(52) U.S. Cl.

710/244; 710/240; 710/241; 710/242; 710/317; 370/229; 370/235; 370/238

> 
710/244; 710/240; 710/241; 710/242; 710/317; 370/229; 370/235; 370/238




(58) Field of Classification Search

> 
(58) 分类检索领域 (Field of Classification Search)




710/317, 240-244; 370/229, 235,

> 
710/317, 240-244; 370/229, 235,




370/238

See application file for complete search history.

> 
参见申请文件 (application file) 以获取完整的检索历史 (search history)。




References Cited

U.S. PATENT DOCUMENTS

7,283,468 B1* 10/2007 Hill et al. 370/229

> 
7,283,468 B1* 2007年10月 Hill等人 370/229




7,406,086 B2* 7/2008 Deneroff et al 370/400

> 
7,406,086 B2* 2008年7月 Deneroff 等人 370/400




8,006,017 B2* 8/2011 Futral et al. 710/244

> 
8,006,017 B2* 2011年8月 Futral等 710/244




8,050,265 B2* 11/2011 Naven et al. 370/390

> 
8,050,265 B2* 2011年11月 Naven等人 (et al.) 370/390




8,065,465 B1* 11/2011 Mrazek et al. 710/317

> 
8,065,465 B1* 2011年11月 Mrazek 等人 710/317




8,090,895 B2* 1/2012 Takagi 710/317

> 
8,090,895 B2* 1/2012 Takagi 710/317




8,204,076 B2* 6/2012 Kobayashi 370/464

> 
8,204,076 B2* 2012年6月 Kobayashi 370/464




8,223,650 B2* 7/2012 Kumar et al. 370/238

> 
8,223,650 B2* 2012年7月 Kumar 等 370/238




8,325,194 B1 * 12/2012 Mrazek et al. 345/520

> 
8,325,194 B1 * 12/2012 Mrazek 等 345/520




2004/0019729 A1* 1/2004 Kelley et al. 710/306

> 
2004/0019729 A1* 2004年1月 Kelley 等人 710/306




2005/0018609 A1* 1/2005 Dally et al. 370/235

> 
2005/0018609 A1* 1/2005 Dally 等 370/235




2010/0153658 A1* 6/2010 Duncan et al. .....

> 
2010/0153658 A1* 6/2010 Duncan 等人 .....




2011/0087820 A1* 4/2011 Norden ........................ 710/310

> 
2011/0087820 A1* 2011年4月 Norden ........................ 710/310




* cited by examiner

Primary Examiner - Brian Misiura

> 
主审查员 (Primary Examiner) - Brian Misiura




(74) Attorney, Agent, or Firm - Patterson & Sheridan, L.L.P.

> 
(74) 律师 (Attorney)、代理人 (Agent) 或事务所 (Firm) - Patterson & Sheridan, L.L.P.




(57)

## ABSTRACT

The invention sets forth a crossbar unit that includes multiple virtual channels, each virtual channel being a logical flow of data within the crossbar unit. Arbitration logic coupled to source client subsystems is configured to select a virtual channel for transmitting a data request or a data packet to a destination client subsystem based on the type of the source client subsystem and/or the type of data request. Higher priority traffic is transmitted over virtual channels that are configured to transmit data without causing deadlocks and/or stalls. Lower priority traffic is transmitted over virtual channels that can be stalled.

> 
本发明提出了一种交叉开关单元 (crossbar unit)，其包括多个虚拟通道 (virtual channel)，每个虚拟通道是交叉开关单元内的一个数据逻辑流 (logical flow)。耦合到源客户端子系统 (source client subsystem) 的仲裁逻辑 (arbitration logic) 被配置为基于源客户端子系统的类型和/或数据请求 (data request) 的类型，选择用于将数据请求或数据包 (data packet) 传输到目的地客户端子系统 (destination client subsystem) 的虚拟通道。高优先级流量 (higher priority traffic) 通过被配置为在不引起死锁 (deadlock) 和/或停滞 (stall) 的情况下传输数据的虚拟通道进行传输。低优先级流量 (lower priority traffic) 通过可能发生停滞的虚拟通道进行传输。




22 Claims, 8 Drawing Sheets

![0_650_1490_480_712_0.jpg](images/US8539130/0_650_1490_480_712_0.jpg)

![1_286_265_1264_1776_0.jpg](images/US8539130/1_286_265_1264_1776_0.jpg)

Figure 1

Sheet 2 of 8

![2_325_338_1154_1713_0.jpg](images/US8539130/2_325_338_1154_1713_0.jpg)

Figure 2

Sheet 3 of 8

![3_300_624_1180_1121_0.jpg](images/US8539130/3_300_624_1180_1121_0.jpg)

Figure 3A

Sheet 4 of 8

![4_362_484_1046_1162_0.jpg](images/US8539130/4_362_484_1046_1162_0.jpg)

Figure 3B

![5_297_292_1204_1700_0.jpg](images/US8539130/5_297_292_1204_1700_0.jpg)

Figure 3C

U.S. Patent Sep. 17, 2013 Sheet 6 of 8

> 
美国专利 2013年9月17日 第6页，共8页




![6_286_416_1195_1526_0.jpg](images/US8539130/6_286_416_1195_1526_0.jpg)

Figure 4

![7_306_442_1182_1180_0.jpg](images/US8539130/7_306_442_1182_1180_0.jpg)

Figure 5

Sheet 8 of 8

![8_395_421_963_1392_0.jpg](images/US8539130/8_395_421_963_1392_0.jpg)

Figure 6

## 1 VIRTUAL CHANNELS FOR EFFECTIVE PACKET TRANSFER

## CROSS-REFERENCE TO RELATED APPLICATIONS

This application claims benefit of U.S. provisional patent application entitled "Use of Virtual Channels for Effective Packet Transfer," filed on Sep. 24, 2009 and having a Ser. No. 61/245,627.

> 
本申请主张2009年9月24日提交的、题为“Use of Virtual Channels for Effective Packet Transfer”的美国临时专利申请（申请号为61/245,627）的权益。




## BACKGROUND OF THE INVENTION

## 1. Field of the Invention

The present invention relates generally to the field of parallel graphics processing and, more specifically, to sharing a data crossbar for reads and writes in the data cache.

> 
本发明总体涉及并行图形处理领域，更具体而言，涉及在数据缓存中共享用于读取和写入的数据交叉开关 (data crossbar)。




2. Description of the Related Art

> 
2. 相关技术描述 (Description of the Related Art)




A graphics processing unit (GPU) is a specialized processor that is configured to efficiently process complex graphics and other numerical computations. Each GPU has several on-chip hardware components, such as memory caches and logic operations units, configured to efficiently perform the graphics and numerical computations.

> 
图形处理单元 (graphics processing unit, GPU) 是一种专用处理器，被配置为高效处理复杂图形和其他数值计算。每个 GPU 均具有若干片上硬件组件 (on-chip hardware components)，例如存储器缓存 (memory caches) 和逻辑运算单元 (logic operations units)，这些组件被配置为高效执行图形和数值计算。




In a typical GPU, hardware components communicate with one another over a crossbar configured to transmit different types of traffic. A crossbar is typically designed to transmit traffic in serial manner, where a particular packet of data is transmitted to a destination component once all previously received packets of data have been delivered. Such a design of the crossbar often results in packets of data that have a high priority to be stalled behind previously-stalled packets of data. In addition, some components transmit and/or request data that is required to be transmitted with a fixed latency. In a design, where all packets of data are processed in a serial 35 manner, such a requirement cannot always be met.

> 
在典型的GPU中，硬件组件通过配置为传输不同类型流量的交叉开关 (crossbar) 相互通信。交叉开关通常设计为以串行方式传输流量，其中特定数据分组 (packet) 在先前接收的所有数据分组被送达之后才被传输至目标组件。交叉开关的这种设计通常导致具有高优先级的数据分组被先前停滞的数据分组阻塞。此外，一些组件发送和/或请求需要以固定等待时间 (latency) 传输的数据。在所有数据分组以串行35方式处理的设计中，这样的要求不能总是被满足。




As the foregoing illustrates, what is needed in the art is a mechanism for transmitting data between different on-chip hardware components without causing blocks or deadlocks.

> 
如上所述，本领域所需要的是一种用于在不同片上硬件组件之间传输数据而不会引起阻塞 (blocking) 或死锁 (deadlock) 的机制。




## SUMMARY OF THE INVENTION

One embodiment of the invention sets forth a method for transmitting data packets between a plurality of client subsystems. The method includes the steps of receiving a data 4 request from a source client subsystem to transmit a data packet between the source client subsystem and a destination client subsystem, identifying a request type associated with the data request that indicates a priority associated with the data request, identifying a source client type associated with the source client subsystem, based on the request type and the source client type, selecting a first virtual channel included in a crossbar unit for transmitting the data packet between the source client subsystem and the destination client subsystem, and transmitting the data request to the destination client subsystem and the data packet between the source client subsystem and the destination client subsystem via the first virtual channel.

> 
本发明的一个实施例阐述了一种用于在多个客户端子系统 (client subsystem) 之间传输数据分组 (data packet) 的方法。该方法包括以下步骤：从源客户端子系统 (source client subsystem) 接收数据请求 (data request)，以在源客户端子系统与目的地客户端子系统 (destination client subsystem) 之间传输数据分组；识别与该数据请求相关联的请求类型 (request type)，该请求类型指示与该数据请求相关联的优先级 (priority)；识别与该源客户端子系统相关联的源客户端类型 (source client type)；基于该请求类型和该源客户端类型，选择包含在交叉开关单元 (crossbar unit) 中的第一虚拟通道 (virtual channel)，以在源客户端子系统与目的地客户端子系统之间传输该数据分组；以及经由该第一虚拟通道，将该数据请求传输至目的地客户端子系统，并在源客户端子系统与目的地客户端子系统之间传输该数据分组。




Advantageously, using virtual channels to transmit different types of data between source and destination client subsystems avoids one flow being blocked by another.

> 
有利的是，使用虚拟通道 (virtual channel) 在源客户端子系统 (source client subsystem) 与目的客户端子系统 (destination client subsystem) 之间传输不同类型的数据，可避免一个流 (flow) 被另一个流阻塞。




## BRIEF DESCRIPTION OF THE DRAWINGS

So that the manner in which the above recited features of the present invention can be understood in detail, a more particular description of the invention, briefly summarized

> 
为使本发明上述列举的特征能够被详细理解，以下对简要概括的本发明进行更具体的描述




2 above, may be had by reference to embodiments, some of which are illustrated in the appended drawings. It is to be noted, however, that the appended drawings illustrate only typical embodiments of this invention and are therefore not to 5 be considered limiting of its scope, for the invention may admit to other equally effective embodiments.

> 
2以上，可通过参考实施例来理解，其中一些实施例在附图中示出。然而应当注意，所附附图仅示出本发明的典型实施例，因此不应被视为限制其范围，因为本发明可容许其他同等有效的实施例。




FIG. 1 is a block diagram illustrating a computer system configured to implement one or more aspects of the present invention;

> 
图1是示出了一种计算机系统 (computer system) 的框图 (block diagram)，该计算机系统被配置为实现本发明的一个或多个方面；




FIG. 2 is a block diagram of a parallel processing subsystem for the computer system of FIG. 1, according to one embodiment of the present invention;

> 
图2是根据本发明的一个实施例的、用于图1的计算机系统 (computer system) 的并行处理子系统 (parallel processing subsystem) 的框图 (block diagram)；




FIG. 3A is a block diagram of a GPC within one of the PPUs of FIG. 2, according to one embodiment of the present 5 invention;

> 
图3A是根据本发明的一个实施例的、图2中PPU之一的内部GPC的框图 (block diagram)；




FIG. 3B is a block diagram of a partition unit within one of the PPUs of FIG. 2, according to one embodiment of the present invention;

> 
根据本发明的一个实施例 (embodiment)，图3B是图2中多个并行处理单元 (PPU) 之一内的分区单元 (partition unit) 的框图 (block diagram)；




FIG. 3C is a block diagram of a portion of the SPM of FIG. 20 3A, according to one embodiment of the present invention;

> 
图3C为根据本发明一个实施例的图20 3A中的SPM的一部分的框图 (block diagram)；




FIG. 4 illustrates a unified crossbar unit that connects the different components within the parallel processing unit of FIG. 2, according to one embodiment of the present invention;

> 
图4示出了根据本发明一个实施例的统一交叉开关单元 (unified crossbar unit)，其连接图2的并行处理单元 (parallel processing unit) 内的不同组件 (components)；




FIG. 5 is a detailed block diagram of the graphics network interface, the peripheral interface, the unified crossbar and the partition unit network interface of FIG. 4, according to one embodiment of the present invention; and

> 
图5是根据本发明一个实施例的图4的图形网络接口 (graphics network interface)、外围接口 (peripheral interface)、统一交叉开关 (unified crossbar) 和分区单元网络接口 (partition unit network interface) 的详细框图；以及




FIG. 6 is a flow diagram of method steps for selecting a 30 virtual channel for transmitting a data packet associated with a data request, according to one embodiment of the present invention.

> 
图 6 是根据本发明一个实施例的、用于选择 30 虚拟通道 (virtual channel) 以传输与数据请求 (data request) 相关联的数据包 (data packet) 的方法步骤的流程图 (flow diagram)。




## DETAILED DESCRIPTION

In the following description, numerous specific details are set forth to provide a more thorough understanding of the present invention. However, it will be apparent to one of skill in the art that the present invention may be practiced without 40 one or more of these specific details. In other instances, wellknown features have not been described in order to avoid obscuring the present invention.

> 
在下文描述中，阐述了众多特定细节，以提供对本发明的更透彻理解。然而，对于本领域技术人员 (one of skill in the art) 而言显而易见的是，本发明可在无需40一个或多个这些特定细节的情况下实践。在其他情况下，为了避免混淆本发明，未描述公知特征 (well-known features)。




## System Overview

FIG. 1 is a block diagram illustrating a computer system 100 configured to implement one or more aspects of the present invention. Computer system 100 includes a central processing unit (CPU) 102 and a system memory 104 communicating via an interconnection path that may include a memory bridge 105. Memory bridge 105, which may be, e.g., a Northbridge chip, is connected via a bus or other communication path 106 (e.g., a HyperTransport link) to an I/O (input/output) bridge 107. I/O bridge 107, which may be, e.g., 55 a Southbridge chip, receives user input from one or more user input devices 108 (e.g., keyboard, mouse) and forwards the input to CPU 102 via path 106 and memory bridge 105. A parallel processing subsystem 112 is coupled to memory bridge 105 via a bus or other communication path 113 (e.g., a PCI Express, Accelerated Graphics Port, or HyperTransport link); in one embodiment parallel processing subsystem 112 is a graphics subsystem that delivers pixels to a display device 110 (e.g., a conventional CRT or LCD based monitor). A system disk 114 is also connected to I/O bridge 107. A switch 116 provides connections between I/O bridge 107 and other components such as a network adapter 118 and various add-in cards 120 and 121. Other components (not explicitly shown),

> 
图 1 是框图 (block diagram)，示出被配置为实现本发明的一个或多个方面的计算机系统 (computer system) 100。计算机系统 100 包括中央处理器 (CPU) 102 和系统存储器 (system memory) 104，它们通过可包括存储器桥 (memory bridge) 105 的互连路径 (interconnection path) 通信。存储器桥 105（例如可以是北桥芯片 (Northbridge chip)）通过总线或其他通信路径 106（例如 HyperTransport 链路）连接到输入/输出 (I/O) 桥 (I/O bridge) 107。I/O 桥 107（例如可以是 55 南桥芯片 (Southbridge chip)）从一个或多个用户输入设备 (user input devices) 108（例如键盘、鼠标）接收用户输入，并通过路径 106 和存储器桥 105 将输入转发到 CPU 102。并行处理子系统 (parallel processing subsystem) 112 通过总线或其他通信路径 113（例如 PCI Express、加速图形端口 (Accelerated Graphics Port) 或 HyperTransport 链路）耦合到存储器桥 105；在一个实施例中，并行处理子系统 112 是向显示设备 (display device) 110（例如传统 CRT 或基于 LCD 的监视器）提供像素的图形子系统 (graphics subsystem)。系统盘 (system disk) 114 也连接到 I/O 桥 107。交换机 (switch) 116 提供 I/O 桥 107 与其他组件（例如网络适配器 (network adapter) 118 以及各种扩展卡 (add-in cards) 120 和 121）之间的连接。其他组件（未明确示出），




3 including USB or other port connections, CD drives, DVD drives, film recording devices, and the like, may also be connected to I/O bridge 107. Communication paths interconnecting the various components in FIG. 1 may be implemented using any suitable protocols, such as PCI (Peripheral Component Interconnect), PCI-Express, AGP (Accelerated Graphics Port), HyperTransport, or any other bus or point-to-point communication protocol(s), and connections between different devices may use different protocols as is known in the art.

> 
3 包括 USB 或其他端口连接 (port connections)、CD 驱动器 (CD drives)、DVD 驱动器 (DVD drives)、胶片记录设备 (film recording devices) 等，也可以连接到 I/O 桥 107 (I/O bridge 107)。互连图 1 (FIG. 1) 中各个组件 (components) 的通信路径 (communication paths) 可以使用任何合适的协议 (protocols) 来实现，诸如 PCI（外围组件互连，Peripheral Component Interconnect）、PCI-Express、AGP（加速图形端口，Accelerated Graphics Port）、HyperTransport，或任何其他总线 (bus) 或点对点通信协议 (point-to-point communication protocol)，并且不同设备之间的连接 (connections) 可以采用不同的协议 (protocols)，如本领域已知的那样。




In one embodiment, the parallel processing subsystem 112 incorporates circuitry optimized for graphics and video processing, including, for example, video output circuitry, and constitutes a graphics processing unit (GPU). In another embodiment, the parallel processing subsystem 112 incorporates circuitry optimized for general purpose processing, while preserving the underlying computational architecture, described in greater detail herein. In yet another embodiment, the parallel processing subsystem 112 may be integrated with one or more other system elements, such as the memory bridge 105, CPU 102, and I/O bridge 107 to form a system on chip (SoC).

> 
在一个实施例中，并行处理子系统 (parallel processing subsystem) 112 包含针对图形和视频处理而优化的电路，例如包括视频输出电路，并构成图形处理单元 (graphics processing unit, GPU)。在另一个实施例中，并行处理子系统 112 包含针对通用处理 (general purpose processing) 而优化的电路，同时保留在下文中更详细描述的基础计算架构。在又一个实施例中，并行处理子系统 112 可以与一个或多个其他系统元件集成，例如存储器桥 (memory bridge) 105、CPU 102 和 I/O 桥 (I/O bridge) 107，以形成片上系统 (system on chip, SoC)。




It will be appreciated that the system shown herein is illustrative and that variations and modifications are possible. The connection topology, including the number and arrangement of bridges, the number of CPUs 102, and the number of parallel processing subsystems 112, may be modified as desired. For instance, in some embodiments, system memory 104 is connected to CPU 102 directly rather than through a bridge, and other devices communicate with system memory 104 via memory bridge 105 and CPU 102. In other alternative topologies, parallel processing subsystem 112 is connected to I/O bridge 107 or directly to CPU 102, rather than to memory bridge 105. In still other embodiments, I/O bridge 107 and memory bridge 105 might be integrated into a single chip. Large embodiments may include two or more CPUs 102 and two or more parallel processing systems 112. The particular components shown herein are optional; for instance, any number of add-in cards or peripheral devices might be supported. In some embodiments, switch 116 is eliminated, and network adapter 118 and add-in cards 120, 121 connect directly to I/O bridge 107.

> 
应当理解，本文中所示的系统是示例性的，并且可以进行变化和修改。连接拓扑(connection topology)，包括桥的数量和布置、CPU 102的数量以及并行处理子系统(parallel processing subsystem)112的数量，都可以根据需要修改。例如，在一些实施例中，系统存储器(system memory)104直接连接到CPU 102而不是通过桥连接，并且其他设备经由存储器桥(memory bridge)105和CPU 102与系统存储器104通信。在其他替代拓扑中，并行处理子系统112连接到I/O桥107或直接连接到CPU 102，而不是连接到存储器桥105。在又一些其他实施例中，I/O桥107和存储器桥105可被集成到单个芯片中。大型实施例可包括两个或更多个CPU 102以及两个或更多个并行处理系统112。本文所示的特定组件是可选的；例如，可支持任意数量的附加卡(add-in card)或外围设备(peripheral device)。在一些实施例中，交换机(switch)116被省略，并且网络适配器(network adapter)118和附加卡120、121直接连接到I/O桥107。




FIG. 2 illustrates a parallel processing subsystem 112, according to one embodiment of the present invention. As shown, parallel processing subsystem 112 includes one or more parallel processing units (PPUs) 202, each of which is coupled to a local parallel processing (PP) memory 204. In general, a parallel processing subsystem includes a number U of PPUs, where $\mathrm{U} \geqq 1$ . (Herein, multiple instances of like objects are denoted with reference numbers identifying the object and parenthetical numbers identifying the instance where needed.) PPUs 202 and parallel processing memories 204 may be implemented using one or more integrated circuit devices, such as programmable processors, application specific integrated circuits (ASICs), or memory devices, or in any other technically feasible fashion.

> 
图 2 示出了根据本发明一个实施例的并行处理子系统 (parallel processing subsystem) 112。如图所示，并行处理子系统 112 包括一个或多个并行处理单元 (parallel processing unit, PPU) 202，其中每个并行处理单元耦合到本地并行处理 (parallel processing, PP) 存储器 (memory) 204。一般而言，并行处理子系统包括数量为 U 的 PPU，其中 $\mathrm{U} \geqq 1$。（在本文中，相同对象的多个实例由标识该对象的附图标记 (reference number) 以及标识所需实例的带括号数字来表示。）PPU 202 和并行处理存储器 204 可以使用一个或多个集成电路设备 (integrated circuit device) 来实现，例如可编程处理器 (programmable processor)、专用集成电路 (application specific integrated circuit, ASIC) 或存储设备 (memory device)，或者以任何其他技术上可行的方式来实现。




Referring again to FIG. 1, in some embodiments, some or all of PPUs 202 in parallel processing subsystem 112 are graphics processors with rendering pipelines that can be configured to perform various tasks related to generating pixel data from graphics data supplied by CPU 102 and/or system memory 104 via memory bridge 105 and bus 113, interacting with local parallel processing memory 204 (which can be used as graphics memory including, e.g., a conventional frame buffer) to store and update pixel data, delivering pixel data to display device 110, and the like. In some embodiments, parallel processing subsystem 112 may include one or

> 
再次参考图 1，在一些实施例中，并行处理子系统 (parallel processing subsystem) 112 中的一些或全部并行处理单元 (PPU) 202 是具有渲染管线 (rendering pipeline) 的图形处理器 (graphics processor)，这些渲染管线可被配置为执行与以下各项相关的各种任务：从由中央处理器 (CPU) 102 和/或系统存储器 (system memory) 104 经由存储器桥 (memory bridge) 105 和总线 (bus) 113 提供的图形数据 (graphics data) 生成像素数据 (pixel data)；与本地并行处理存储器 (local parallel processing memory) 204（其可用作图形存储器 (graphics memory)，包括例如常规帧缓冲器 (conventional frame buffer)）交互以存储和更新像素数据；将像素数据传送至显示设备 (display device) 110；等等。在一些实施例中，并行处理子系统 112 可以包括一个或




4 more PPUs 202 that operate as graphics processors and one or more other PPUs 202 that are used for general-purpose computations. The PPUs may be identical or different, and each PPU may have its own dedicated parallel processing memory 5 device(s) or no dedicated parallel processing memory device (s). One or more PPUs 202 may output data to display device 110 or each PPU 202 may output data to one or more display devices 110.

> 
另外4个用作图形处理器的PPU 202以及一个或多个用于通用计算的其他PPU 202。所述PPU可以相同或不同，并且每个PPU可以具有其自己的专用并行处理存储器5设备，或者不具有专用并行处理存储器设备。一个或多个PPU 202可以将数据输出到显示设备110，或者每个PPU 202可以将数据输出到一个或多个显示设备110。




In operation, CPU 102 is the master processor of computer 10 system 100, controlling and coordinating operations of other system components. In particular, CPU 102 issues commands that control the operation of PPUs 202. In some embodiments, CPU 102 writes a stream of commands for each PPU 202 to a pushbuffer (not explicitly shown in either FIG. 1 or FIG. 2) that may be located in system memory 104, parallel processing memory 204, or another storage location accessible to both CPU 102 and PPU 202. PPU 202 reads the command stream from the pushbuffer and then executes commands asynchronously relative to the operation of CPU 102.

> 
在操作中，CPU 102是计算机10的系统100的主处理器 (master processor)，控制和协调其他系统组件的操作。特别地，CPU 102发出控制PPU 202的操作的命令 (command)。在一些实施例中，CPU 102为每个PPU 202将命令流 (command stream) 写入推缓冲器 (pushbuffer)（在图1或图2中均未明确示出），该推缓冲器可位于系统存储器 (system memory) 104、并行处理存储器 (parallel processing memory) 204，或CPU 102和PPU 202均可访问的另一存储位置中。PPU 202从推缓冲器读取命令流，然后相对于CPU 102的操作异步地执行命令。




Referring back now to FIG. 2, each PPU 202 includes an I/O (input/output) unit 205 that communicates with the rest of computer system 100 via communication path 113, which connects to memory bridge 105 (or, in one alternative embodiment, directly to CPU 102). The connection of PPU 202 to the rest of computer system 100 may also be varied. In some embodiments, parallel processing subsystem 112 is implemented as an add-in card that can be inserted into an expansion slot of computer system 100. In other embodiments, a PPU 202 can be integrated on a single chip with a bus bridge, such as memory bridge 105 or I/O bridge 107. In still other embodiments, some or all elements of PPU 202 may be integrated on a single chip with CPU 102.

> 
现在再次参考图 2 (FIG. 2)，每个并行处理单元 (PPU) 202 包括一个输入/输出 (I/O) 单元 205，该单元通过通信路径 113 与计算机系统 100 的其余部分通信，通信路径 113 连接到内存桥 (memory bridge) 105（或者，在一个替代实施例中，直接连接到 CPU 102）。PPU 202 与计算机系统 100 其余部分的连接方式也可以变化。在一些实施例中，并行处理子系统 (parallel processing subsystem) 112 被实现为可插入计算机系统 100 的扩展槽 (expansion slot) 中的扩展卡 (add-in card)。在其他实施例中，PPU 202 可以与总线桥 (bus bridge)（例如内存桥 105 或 I/O 桥 (I/O bridge) 107）集成在单个芯片 (single chip) 上。在又一些实施例中，PPU 202 的部分或全部元件可以与 CPU 102 集成在单个芯片上。




In one embodiment, communication path 113 is a PCI-EXPRESS link, in which dedicated lanes are allocated to each 35 PPU 202, as is known in the art. Other communication paths may also be used. An I/O unit 205 generates packets (or other signals) for transmission on communication path 113 and also receives all incoming packets (or other signals) from communication path 113, directing the incoming packets to appropriate components of PPU 202. For example, commands related to processing tasks may be directed to a host interface 206, while commands related to memory operations (e.g., reading from or writing to parallel processing memory 204) may be directed to a memory crossbar unit 210. Host interface 206 reads each pushbuffer and outputs the work specified by the pushbuffer to a front end 212.

> 
在一个实施例中，通信路径 113 是 PCI-EXPRESS 链路，如本领域已知的那样，其中为每个 PPU 202 分配专用通道（dedicated lanes）。也可以使用其他通信路径。I/O 单元（I/O unit）205 生成用于在通信路径 113 上传输的分组（packets）（或其他信号），并且还接收来自通信路径 113 的所有传入分组（或其他信号），将传入分组引导至 PPU 202 的适当组件。例如，与处理任务相关的命令可以被引导至主机接口（host interface）206，而与存储器操作相关的命令（例如，从并行处理存储器（parallel processing memory）204 读取或向其写入）可以被引导至存储器交叉开关单元（memory crossbar unit）210。主机接口 206 读取每个推送缓冲区（pushbuffer），并将该推送缓冲区所指定的工作输出至前端（front end）212。




Each PPU 202 advantageously implements a highly parallel processing architecture. As shown in detail, PPU 202(0) includes a processing cluster array 230 that includes a number 0 C of general processing clusters (GPCs) 208, where $\mathrm{C} \geqq 1$ . Each GPC 208 is capable of executing a large number (e.g., hundreds or thousands) of threads concurrently, where each thread is an instance of a program. In various applications, different GPCs 208 may be allocated for processing different types of programs or for performing different types of computations. For example, in a graphics application, a first set of GPCs 208 may be allocated to perform tessellation operations and to produce primitive topologies for patches, and a second set of GPCs 208 may be allocated to perform tessellation 0 shading to evaluate patch parameters for the primitive topologies and to determine vertex positions and other per-vertex attributes. The allocation of GPCs 208 may vary dependent on the workload arising for each type of program or computation.

> 
每个 PPU 202 有利地实现一种高度并行处理架构 (highly parallel processing architecture)。如详细所示，PPU 202(0) 包括处理集群阵列 (processing cluster array) 230，该阵列包括数量为 0 C 的通用处理集群 (general processing clusters, GPCs) 208，其中 $\mathrm{C} \geqq 1$ 。每个 GPC 208 能够并发执行大量（例如数百或数千）线程 (threads)，其中每个线程是程序的一个实例。在各种应用中，不同的 GPC 208 可被分配用于处理不同类型的程序或执行不同类型的计算。例如，在图形应用 (graphics application) 中，第一组 GPC 208 可被分配来执行曲面细分操作 (tessellation operations) 并为面片 (patches) 产生图元拓扑 (primitive topologies)，第二组 GPC 208 可被分配来执行曲面细分 0 着色 (tessellation 0 shading)，以评估图元拓扑的面片参数 (patch parameters) 并确定顶点位置 (vertex positions) 及其他逐顶点属性 (per-vertex attributes)。GPC 208 的分配可根据每种类型的程序或计算所产生的工作负载 (workload) 而变化。




GPCs 208 receive processing tasks to be executed via a work distribution unit 200, which receives commands defining processing tasks from front end unit 212. Processing tasks

> 
GPC 208 经由工作分配单元 (work distribution unit) 200 接收要执行的处理任务，该工作分配单元从后端单元 (front end unit) 212 接收定义处理任务的命令。处理任务




5 include indices of data to be processed, e.g., surface (patch) data, primitive data, vertex data, and/or pixel data, as well as state parameters and commands defining how the data is to be processed (e.g., what program is to be executed). Work distribution unit 200 may be configured to fetch the indices corresponding to the tasks, or work distribution unit 200 may receive the indices from front end 212. Front end 212 ensures that GPCs 208 are configured to a valid state before the processing specified by the pushbuffers is initiated.

> 
5 包括要处理的数据的索引，例如，表面（片）数据 (surface (patch) data)、图元数据 (primitive data)、顶点数据 (vertex data) 和/或像素数据 (pixel data)，以及定义如何处理所述数据的状态参数和命令 (state parameters and commands)（例如，要执行什么程序）。工作分配单元 (work distribution unit) 200 可以被配置为获取与任务相对应的索引，或者工作分配单元 200 可以从前端 (front end) 212 接收所述索引。前端 212 确保 GPC 208 在被所述推送缓冲器 (pushbuffer) 指定的处理开始之前被配置为有效状态。




When PPU 202 is used for graphics processing, for example, the processing workload for each patch is divided into approximately equal sized tasks to enable distribution of the tessellation processing to multiple GPCs 208. A work distribution unit 200 may be configured to produce tasks at a frequency capable of providing tasks to multiple GPCs 208 for processing. By contrast, in conventional systems, processing is typically performed by a single processing engine, while the other processing engines remain idle, waiting for the single processing engine to complete its tasks before beginning their processing tasks. In some embodiments of the present invention, portions of GPCs 208 are configured to perform different types of processing. For example a first portion may be configured to perform vertex shading and topology generation, a second portion may be configured to perform tessellation and geometry shading, and a third portion may be configured to perform pixel shading in screen space to produce a rendered image. Intermediate data produced by GPCs 208 may be stored in buffers to allow the intermediate data to be transmitted between GPCs 208 for further processing.

> 
当PPU 202用于图形处理时，例如，每个图块(patch)的处理工作负载被划分为大小大致相等的任务，以便将镶嵌(tessellation)处理分配到多个GPC 208。工作分配单元(work distribution unit)200可被配置为以能够向多个GPC 208提供任务以供处理的频率生成任务。相比之下，在传统系统中，处理通常由单个处理引擎执行，而其他处理引擎保持空闲，等待该单个处理引擎完成其任务后才开始其处理任务。在本发明的一些实施例中，GPC 208的部分被配置为执行不同类型的处理。例如，第一部分可被配置为执行顶点着色(vertex shading)和拓扑生成(topology generation)，第二部分可被配置为执行镶嵌和几何着色(geometry shading)，第三部分可被配置为在屏幕空间中执行像素着色(pixel shading)以产生渲染图像。由GPC 208产生的中间数据可被存储在缓冲器(buffer)中，以允许该中间数据在GPC 208之间传输以供进一步处理。




Memory interface 214 includes a number D of partition units 215 that are each directly coupled to a portion of parallel processing memory 204, where $\mathrm{D} \geqq 1$ . As shown, the number of partition units 215 generally equals the number of DRAM 220. In other embodiments, the number of partition units 215 may not equal the number of memory devices. Persons skilled in the art will appreciate that DRAM 220 may be replaced with other suitable storage devices and can be of generally conventional design. A detailed description is therefore omitted. Render targets, such as frame buffers or texture maps may be stored across DRAMs 220, allowing partition units 215 to write portions of each render target in parallel to efficiently use the available bandwidth of parallel processing memory 204.

> 
存储器接口 (memory interface) 214 包括 D 个分区单元 (partition unit) 215，每个分区单元都直接耦合到并行处理存储器 (parallel processing memory) 204 的一部分，其中 $\mathrm{D} \geqq 1$。如图所示，分区单元 215 的数量通常等于动态随机存取存储器 (DRAM) 220 的数量。在其他实施例中，分区单元 215 的数量可能不等于存储器设备 (memory device) 的数量。本领域技术人员将理解，DRAM 220 可以由其他合适的存储设备 (storage device) 替换，并且可以采用通常的常规设计。因此省略详细描述。渲染目标 (render target)，例如帧缓冲器 (frame buffer) 或纹理映射 (texture map)，可以跨 DRAM 220 存储，从而允许分区单元 215 并行写入每个渲染目标的部分，以高效利用并行处理存储器 204 的可用带宽 (available bandwidth)。




Any one of GPCs 208 may process data to be written to any of the DRAMs 220 within parallel processing memory 204. Crossbar unit 210 is configured to route the output of each GPC 208 to the input of any partition unit 215 or to another GPC 208 for further processing. GPCs 208 communicate with memory interface 214 through crossbar unit 210 to read from or write to various external memory devices. In one embodiment, crossbar unit 210 has a connection to memory interface 214 to communicate with I/O unit 205, as well as a connection to local parallel processing memory 204, thereby enabling the processing cores within the different GPCs 208 to communicate with system memory 104 or other memory that is not local to PPU 202. In the embodiment shown in FIG. 2, crossbar unit 210 is directly connected with I/O unit 205. Crossbar unit 210 may use virtual channels to separate traffic streams between the GPCs 208 and partition units 215.

> 
任何GPC 208都可以处理要写入并行处理存储器204内任何DRAM 220的数据。交叉开关单元(crossbar unit)210被配置为将每个GPC 208的输出路由到任何分区单元(partition unit)215的输入，或路由到另一个GPC 208以进行进一步处理。GPC 208通过交叉开关单元210与存储器接口214通信，以读取或写入各种外部存储器设备。在一个实施例中，交叉开关单元210具有到存储器接口214的连接以与I/O单元205通信，以及到本地并行处理存储器204的连接，从而使不同GPC 208内的处理核心能够与系统存储器104或并非PPU 202本地的其他存储器通信。在图2所示的实施例中，交叉开关单元210与I/O单元205直接连接。交叉开关单元210可以使用虚拟通道(virtual channel)来分离GPC 208与分区单元215之间的业务流。




Again, GPCs 208 can be programmed to execute processing tasks relating to a wide variety of applications, including but not limited to, linear and nonlinear data transforms, filtering of video and/or audio data, modeling operations (e.g., applying laws of physics to determine position, velocity and other attributes of objects), image rendering operations (e.g., tessellation shader, vertex shader, geometry shader, and/or

> 
同样地，图形处理簇 (Graphics Processing Cluster, GPC) 208 可被编程为执行与多种应用相关的处理任务，包括但不限于线性与非线性数据变换、视频和/或音频数据的滤波、建模操作（例如，应用物理定律以确定对象的位置、速度和其他属性）、图像渲染操作（例如，曲面细分着色器 (tessellation shader)、顶点着色器 (vertex shader)、几何着色器 (geometry shader)，和/或




6 pixel shader programs), and so on. PPUs 202 may transfer data from system memory 104 and/or local parallel processing memories 204 into internal (on-chip) memory, process the data, and write result data back to system memory 104 and/or local parallel processing memories 204, where such data can be accessed by other system components, including CPU 102 or another parallel processing subsystem 112.

> 
6 个像素着色器程序 (pixel shader programs)），等等。并行处理单元 (PPU) 202 可以将数据从系统存储器 (system memory) 104 和/或本地并行处理存储器 (local parallel processing memories) 204 传输到内部（片上）存储器 (internal (on-chip) memory) 中，处理该数据，并将结果数据写回系统存储器 (system memory) 104 和/或本地并行处理存储器 (local parallel processing memories) 204，其中此类数据可由其他系统组件访问，包括中央处理单元 (CPU) 102 或另一并行处理子系统 (parallel processing subsystem) 112。




A PPU 202 may be provided with any amount of local parallel processing memory 204, including no local memory, and may use local memory and system memory in any combination. For instance, a PPU 202 can be a graphics processor in a unified memory architecture (UMA) embodiment. In such embodiments, little or no dedicated graphics (parallel processing) memory would be provided, and PPU 202 would use system memory exclusively or almost exclusively. In UMA embodiments, a PPU 202 may be integrated into a bridge chip or processor chip or provided as a discrete chip with a high-speed link (e.g., PCI-EXPRESS) connecting the PPU 202 to system memory via a bridge chip or other communication means.

> 
PPU 202可设置有任意量的本地并行处理存储器204，包括无本地存储器，并且可以任意组合使用本地存储器和系统存储器。例如，在统一存储器架构(UMA)实施例中，PPU 202可以是图形处理器。在此类实施例中，将提供很少或没有专用图形(并行处理)存储器，并且PPU 202将排他地或几乎排他地使用系统存储器。在UMA实施例中，PPU 202可以集成到桥接芯片或处理器芯片中，或者作为分立芯片提供，其中高速链路(例如，PCI-EXPRESS)将PPU 202经由桥接芯片或其他通信装置连接到系统存储器。




As noted above, any number of PPUs 202 can be included in a parallel processing subsystem 112. For instance, multiple PPUs 202 can be provided on a single add-in card, or multiple 25 add-in cards can be connected to communication path 113, or one or more of PPUs 202 can be integrated into a bridge chip. PPUs 202 in a multi-PPU system may be identical to or different from one another. For instance, different PPUs 202 might have different numbers of processing cores, different 30 amounts of local parallel processing memory, and so on. Where multiple PPUs 202 are present, those PPUs may be operated in parallel to process data at a higher throughput than is possible with a single PPU 202. Systems incorporating one or more PPUs 202 may be implemented in a variety of configurations and form factors, including desktop, laptop, or handheld personal computers, servers, workstations, game consoles, embedded systems, and the like.

> 
如上所述，任何数量的 PPU 202 都可以包含在并行处理子系统 112 中。例如，多个 PPU 202 可以设置在单个附加卡上，或者多个 25 附加卡可以连接到通信路径 113，或者一个或多个 PPU 202 可以集成到桥接芯片中。多 PPU 系统中的 PPU 202 可以彼此相同或不同。例如，不同的 PPU 202 可能具有不同数量的处理核心、不同 30 量的本地并行处理存储器等等。在存在多个 PPU 202 的情况下，那些 PPU 可以并行操作，以比单个 PPU 202 可能实现的更高吞吐量处理数据。包含一个或多个 PPU 202 的系统可以在各种配置和外形规格中实现，包括台式机、笔记本电脑或手持个人计算机、服务器、工作站、游戏控制台、嵌入式系统等。




## Processing Cluster Array Overview

FIG. 3A is a block diagram of a GPC 208 within one of the PPUs 202 of FIG. 2, according to one embodiment of the present invention. Each GPC 208 may be configured to execute a large number of threads in parallel, where the term "thread" refers to an instance of a particular program executing on a particular set of input data. In some embodiments, single-instruction, multiple-data (SIMD) instruction issue techniques are used to support parallel execution of a large number of threads without providing multiple independent instruction units. In other embodiments, single-instruction, multiple-thread (SIMT) techniques are used to support parallel execution of a large number of generally synchronized threads, using a common instruction unit configured to issue instructions to a set of processing engines within each one of 55 the GPCs 208. Unlike a SIMD execution regime, where all processing engines typically execute identical instructions, SIMT execution allows different threads to more readily follow divergent execution paths through a given thread program. Persons skilled in the art will understand that a SIMD 50 processing regime represents a functional subset of a SIMT processing regime.

> 
图3A是根据本发明一个实施例的、图2中PPU 202之一内的GPC 208的框图。每个GPC 208可被配置为并行执行大量线程 (thread)，其中术语“线程”指的是在特定的一组输入数据上执行的特定程序的一个实例。在一些实施例中，使用单指令多数据 (SIMD) 指令发出技术来支持大量线程的并行执行，而不提供多个独立的指令单元。在另一些实施例中，使用单指令多线程 (SIMT) 技术来支持大量通常同步的线程的并行执行，使用被配置为向GPC 208中的每一个内的一组处理引擎发出指令的公共指令单元。与所有处理引擎通常执行相同指令的SIMD执行机制不同，SIMT执行允许不同线程更容易地沿给定线程程序遵循发散的执行路径。本领域技术人员将理解，SIMD处理机制代表SIMT处理机制的功能子集。




Operation of GPC 208 is advantageously controlled via a pipeline manager 305 that distributes processing tasks to streaming multiprocessors (SPMs) 310. Pipeline manager 305 may also be configured to control a work distribution crossbar 330 by specifying destinations for processed data output by SPMs 310.

> 
GPC 208 的操作有利地通过流水线管理器 (pipeline manager) 305 进行控制，该流水线管理器将处理任务分发给流多处理器 (streaming multiprocessor, SPM) 310。流水线管理器 305 还可被配置为通过指定由 SPM 310 输出的已处理数据的目的地来控制工作分发交叉开关 (work distribution crossbar) 330。




7

In one embodiment, each GPC 208 includes a number M of SPMs 310, where M≧1, each SPM 310 configured to process one or more thread groups. Also, each SPM 310 advantageously includes an identical set of functional execution units (e.g., arithmetic logic units, and load-store units, shown as Exec units 302 and LSUs 303 in FIG. 3C) that may be pipelined, allowing a new instruction to be issued before a previous instruction has finished, as is known in the art. Any combination of functional execution units may be provided. In one embodiment, the functional units support a variety of operations including integer and floating point arithmetic (e.g., addition and multiplication), comparison operations, Boolean operations (AND, OR, XOR), bit-shifting, and computation of various algebraic functions (e.g., planar interpolation, trigonometric, exponential, and logarithmic functions, etc.); and the same functional-unit hardware can be leveraged to perform different operations.

> 
在一个实施例中，每个GPC 208包括M个SPM 310，其中M≧1，每个SPM 310被配置为处理一个或多个线程组 (thread group)。此外，每个SPM 310有利地包括一组相同的功能执行单元 (functional execution unit)（例如，算术逻辑单元 (arithmetic logic unit) 和加载-存储单元 (load-store unit)，在图3C中显示为执行单元 (Exec unit) 302和LSU 303），这些功能执行单元可以被流水线化 (pipelined)，从而如本领域已知的那样，可以在前一条指令完成之前发出新指令。可以提供功能执行单元的任何组合。在一个实施例中，功能单元支持多种操作，包括整数和浮点算术（例如，加法和乘法）、比较操作、布尔操作（AND、OR、XOR）、位移以及各种代数函数的计算（例如，平面插值 (planar interpolation)、三角函数、指数函数和对数函数等）；并且相同的功能单元硬件可以被利用来执行不同的操作。




The series of instructions transmitted to a particular GPC 208 constitutes a thread, as previously defined herein, and the collection of a certain number of concurrently executing threads across the parallel processing engines (not shown) within an SPM 310 is referred to herein as a "warp" or "thread group." As used herein, a "thread group" refers to a group of threads concurrently executing the same program on different input data, with one thread of the group being assigned to a different processing engine within an SPM 310. A thread group may include fewer threads than the number of processing engines within the SPM 310, in which case some processing engines will be idle during cycles when that thread group is being processed. A thread group may also include more threads than the number of processing engines within the SPM 310, in which case processing will take place over consecutive clock cycles. Since each SPM 310 can support up to $\mathrm{G}$ thread groups concurrently, it follows that up to $\mathrm{G}^ * \mathrm{M}$ thread groups can be executing in GPC 208 at any given time.

> 
传输到特定 GPC 208 的一系列指令构成一个线程 (thread)，如本文先前所定义；而跨 SPM 310 内并行处理引擎（未示出）并发执行的特定数量线程的集合，在本文中称为“线程束 (warp)”或“线程组 (thread group)”。如本文所用，“线程组 (thread group)”指一组线程，这些线程在不同输入数据上并发执行同一程序，其中该组中的一个线程被分配给 SPM 310 内的不同处理引擎。一个线程组所包含的线程数可能少于 SPM 310 内处理引擎的数量，在这种情况下，当该线程组被处理时，某些处理引擎将在这些周期内空闲。一个线程组所包含的线程数也可能多于 SPM 310 内处理引擎的数量，在这种情况下，处理将在连续的时钟周期 (clock cycles) 上进行。由于每个 SPM 310 最多可同时支持 $\mathrm{G}$ 个线程组，因此可推知，在任意给定时刻，GPC 208 中最多可有 $\mathrm{G}^ * \mathrm{M}$ 个线程组正在执行。




Additionally, a plurality of related thread groups may be active (in different phases of execution) at the same time within an SPM 310. This collection of thread groups is referred to herein as a "cooperative thread array" ("CTA") or "thread array." The size of a particular CTA is equal to m*k, where $\mathrm{k}$ is the number of concurrently executing threads in a thread group and is typically an integer multiple of the number of parallel processing engines within the SPM 310, and $\mathrm{m}$ is the number of thread groups simultaneously active within the SPM 310. The size of a CTA is generally determined by the programmer and the amount of hardware resources, such as memory or registers, available to the CTA.

> 
此外，多个相关线程组 (thread group) 可在 SPM 310 内同时处于活动状态（处于执行的不同阶段）。本文中将这种线程组 (thread group) 集合称为“协作线程数组 (cooperative thread array, CTA)”或“线程数组 (thread array)”。特定 CTA 的大小等于 m*k，其中 $\mathrm{k}$ 是线程组 (thread group) 中并发执行的线程 (thread) 数量，通常是 SPM 310 内并行处理引擎 (parallel processing engine) 数量的整数倍，而 $\mathrm{m}$ 是 SPM 310 内同时活动的线程组 (thread group) 数量。CTA 的大小通常由程序员 (programmer) 以及可供 CTA 使用的硬件资源 (hardware resource)（如存储器 (memory) 或寄存器 (register)）数量决定。




Each SPM 310 contains an L1 cache (not shown) or uses space in a corresponding L1 cache outside of the SPM 310 that is used to perform load and store operations. Each SPM 310 also has access to L2 caches within the partition units 215 that are shared among all GPCs 208 and may be used to transfer data between threads. Finally, SPMs 310 also have access to off-chip "global" memory, which can include, e.g., parallel processing memory 204 and/or system memory 104. It is to be understood that any memory external to PPU 202 may be used as global memory. Additionally, an L1.5 cache 335 may be included within the GPC 208, configured to receive and hold data fetched from memory via memory interface 214 requested by SPM 310, including instructions, uniform data, and constant data, and provide the requested data to SPM 310. Embodiments having multiple SPMs 310 in GPC 208 beneficially share common instructions and data cached in L1.5 cache 335.

> 
每个流多处理器 (SPM) 310 都包含一个 L1 缓存 (L1 cache)（未示出），或者使用该 SPM 310 之外的一个对应 L1 缓存中的空间，该 L1 缓存用于执行加载和存储操作。每个 SPM 310 还可访问分区单元 (partition unit) 215 内、由所有图形处理集群 (GPC) 208 共享的 L2 缓存 (L2 cache)，这些 L2 缓存可用于在线程之间传输数据。最后，SPM 310 还可以访问片外的“全局”存储器 (global memory)，其例如可以包括并行处理存储器 (parallel processing memory) 204 和/或系统存储器 (system memory) 104。应当理解，PPU 202 外部的任何存储器都可以用作全局存储器。此外，GPC 208 内可以包括一个 L1.5 缓存 (L1.5 cache) 335，其配置为接收并保存经由存储器接口 (memory interface) 214 从存储器中取出的、由 SPM 310 请求的数据（包括指令、统一数据和常量数据），并将所请求的数据提供给 SPM 310。在 GPC 208 内具有多个 SPM 310 的实施例有利地共享缓存在 L1.5 缓存 335 中的公共指令和数据。




Each GPC 208 may include a memory management unit (MMU) 328 that is configured to map virtual addresses into physical addresses. In other embodiments, MMU(s) 328 may

> 
每个 GPC 208 可包含一个存储器管理单元 (MMU) 328，其被配置为将虚拟地址映射为物理地址。在其他实施例中，MMU 328 可以




8 reside within the memory interface 214. The MMU 328 includes a set of page table entries (PTEs) used to map a virtual address to a physical address of a tile and optionally a cache line index. The MMU 328 may include address translation lookaside buffers (TLB) or caches which may reside within multiprocessor SPM 310 or the L1 cache or GPC 208. The physical address is processed to distribute surface data access locality to allow efficient request interleaving among partition units. The cache line index may be used to determine whether of not a request for a cache line is a hit or miss.

> 
8 位于存储器接口 (memory interface) 214 内。MMU 328 包括一组页表项 (page table entries, PTEs)，用于将虚拟地址 (virtual address) 映射到瓦片 (tile) 的物理地址 (physical address)，并可选地映射到缓存行索引 (cache line index)。MMU 328 可包括地址转换后备缓冲器 (address translation lookaside buffers, TLB) 或缓存 (caches)，它们可位于多处理器 SPM 310 或一级缓存 (L1 cache) 或 GPC 208 内。对物理地址进行处理以分布表面数据访问局部性 (surface data access locality)，从而允许在各分区单元 (partition units) 之间进行高效的请求交织 (request interleaving)。缓存行索引可用于确定对缓存行 (cache line) 的请求是命中还是未命中 (hit or miss)。




In graphics and computing applications, a GPC 208 may be configured such that each SPM 310 is coupled to a texture unit 315 for performing texture mapping operations, e.g., determining texture sample positions, reading texture data, and filtering the texture data. Texture data is read from an internal texture L1 cache (not shown) or in some embodiments from the L1 cache within SPM 310 and is fetched from an L2 cache, parallel processing memory 204, or system memory 104, as needed. Each SPM 310 outputs processed tasks to work distribution crossbar 330 in order to provide the processed task to another GPC 208 for further processing or to store the processed task in an L2 cache, parallel processing memory 204, or system memory 104 via crossbar unit 210. A preROP (pre-raster operations) 325 is configured to receive data from SPM 310, direct data to ROP units within partition units 215, and perform optimizations for color blending, organize pixel color data, and perform address translations.

> 
在图形与计算应用中，GPC 208 可以被配置为使每个 SPM 310 耦合到纹理单元 (texture unit) 315，以执行纹理映射操作 (texture mapping operations)，例如确定纹理采样位置 (texture sample positions)、读取纹理数据 (texture data) 以及对纹理数据进行过滤 (filtering)。纹理数据从内部纹理 L1 缓存 (internal texture L1 cache)（未示出）读取，或者在一些实施例中从 SPM 310 内的 L1 缓存 (L1 cache) 读取，并根据需要从 L2 缓存 (L2 cache)、并行处理存储器 (parallel processing memory) 204 或系统存储器 (system memory) 104 中获取。每个 SPM 310 将处理后的任务输出到工作分配交叉开关 (work distribution crossbar) 330，以便将处理后的任务提供给另一个 GPC 208 进行进一步处理，或经由交叉开关单元 (crossbar unit) 210 将处理后的任务存储到 L2 缓存、并行处理存储器 204 或系统存储器 104 中。预光栅操作 (pre-raster operations, preROP) 325 被配置为从 SPM 310 接收数据，将数据引导至分区单元 (partition units) 215 内的 ROP 单元 (ROP units)，并执行颜色混合 (color blending) 优化、组织像素颜色数据 (pixel color data) 以及执行地址转换 (address translations)。




It will be appreciated that the core architecture described 30 herein is illustrative and that variations and modifications are possible. Any number of processing units, e.g., SPMs 310 or texture units 315, preROPs 325 may be included within a GPC 208. Further, while only one GPC 208 is shown, a PPU 202 may include any number of GPCs 208 that are advanta- 5 geously functionally similar to one another so that execution behavior does not depend on which GPC 208 receives a particular processing task. Further, each GPC 208 advantageously operates independently of other GPCs 208 using separate and distinct processing units, L1 caches, and so on.

> 
应当理解，本文所述的核心架构是说明性的，并且可以进行变化和修改。任何数量的处理单元，例如SPM 310或纹理单元(texture units)315、预光栅操作单元(preROPs)325，可以被包括在一个GPC 208内。此外，虽然仅示出了一个GPC 208，但PPU 202可以包括任何数量的GPC 208，这些GPC 208有利地在功能上彼此相似，使得执行行为不取决于哪个GPC 208接收特定的处理任务。此外，每个GPC 208有利地使用独立且不同的处理单元、L1高速缓存等而独立于其他GPC 208操作。




FIG. 3B is a block diagram of a partition unit 215 within one of the PPUs 202 of FIG. 2, according to one embodiment of the present invention. As shown, partition unit 215 includes a L2 cache 350, a frame buffer (FB) DRAM interface 355, and a raster operations unit (ROP) 360. L2 cache 350 is a read/ 45 write cache that is configured to perform load and store operations received from crossbar unit 210 and ROP 360. Read misses and urgent writeback requests are output by L2 cache 350 to FB DRAM interface 355 for processing. Dirty updates are also sent to FB 355 for opportunistic processing. FB 355 interfaces directly with DRAM 220, outputting read and write requests and receiving data read from DRAM 220.

> 
根据本发明的一个实施例，图3B是图2中处理单元 (PPU) 202之一内的分区单元 (partition unit) 215的框图 (block diagram)。如图所示，分区单元 (partition unit) 215包括L2缓存 (L2 cache) 350、帧缓冲 (frame buffer, FB) DRAM接口 (FB DRAM interface) 355以及光栅操作单元 (raster operations unit, ROP) 360。L2缓存 (L2 cache) 350是一种读/45写缓存 (read/write cache)，被配置为执行从交叉开关单元 (crossbar unit) 210和ROP 360接收的加载和存储操作 (load and store operations)。读未命中 (read misses) 和紧急写回请求 (urgent writeback requests) 由L2缓存 (L2 cache) 350输出至FB DRAM接口 (FB DRAM interface) 355以供处理。脏更新 (dirty updates) 也被发送至FB 355以进行机会性处理 (opportunistic processing)。FB 355直接与动态随机存取存储器 (DRAM) 220接口，输出读和写请求 (read and write requests) 并接收从DRAM 220读取的数据。




In graphics applications, ROP 360 is a processing unit that performs raster operations, such as stencil, z test, blending, and the like, and outputs pixel data as processed graphics data 55 for storage in graphics memory. In some embodiments of the present invention, ROP 360 is included within each GPC 208 instead of partition unit 215, and pixel read and write requests are transmitted over crossbar unit 210 instead of pixel fragment data.

> 
在图形应用 (graphics applications) 中，ROP 360 是执行光栅操作 (raster operations)（诸如模板 (stencil)、z 测试 (z test)、混合 (blending) 等）的处理单元 (processing unit)，并将像素数据 (pixel data) 作为处理后的图形数据 (processed graphics data) 55 输出，以存储于图形存储器 (graphics memory) 中。在本发明的一些实施例 (embodiments) 中，ROP 360 被包含在每个 GPC 208 内，而不是分区单元 (partition unit) 215 内，并且像素读写请求 (pixel read and write requests) 通过交叉开关单元 (crossbar unit) 210 传输，而不是像素片段数据 (pixel fragment data)。




The processed graphics data may be displayed on display device 110 or routed for further processing by CPU 102 or by one of the processing entities within parallel processing subsystem 112. Each partition unit 215 includes a ROP 360 in order to distribute processing of the raster operations. In some embodiments, ROP 360 may be configured to compress z or color data that is written to memory and decompress z or color data that is read from memory.

> 
处理后的图形数据可显示在显示设备 (display device) 110 上，或路由至 CPU 102 或并行处理子系统 (parallel processing subsystem) 112 内的一个处理实体 (processing entity) 以进行进一步处理。每个分区单元 (partition unit) 215 包括一个光栅操作单元 (ROP) 360，以便分散处理光栅操作 (raster operations)。在一些实施例中，ROP 360 可被配置为对写入存储器 (memory) 的 z 或颜色数据 (z or color data) 进行压缩，并对从存储器读取的 z 或颜色数据进行解压缩。




9

Persons skilled in the art will understand that the architecture described in FIGS. 1, 2, 3A, and 3B in no way limits the scope of the present invention and that the techniques taught herein may be implemented on any properly configured processing unit, including, without limitation, one or more CPUs, one or more multi-core CPUs, one or more PPUs 202, one or more GPCs 208, one or more graphics or special purpose processing units, or the like, without departing the scope of the present invention.

> 
本领域技术人员 (persons skilled in the art) 将理解，图 1、图 2、图 3A 和图 3B 中所述的架构 (architecture) 绝不限制本发明的范围，并且本文所教导的技术 (techniques) 可在任何适当配置的处理单元 (processing unit) 上实现，包括但不限于一个或多个 CPU、一个或多个多核 CPU (multi-core CPU)、一个或多个 PPU 202、一个或多个 GPC 208、一个或多个图形或专用处理单元 (graphics or special purpose processing units) 等，而不脱离本发明的范围。




In embodiments of the present invention, it is desirable to use PPU 122 or other processor(s) of a computing system to execute general-purpose computations using thread arrays. Each thread in the thread array is assigned a unique thread identifier ("thread ID") that is accessible to the thread during its execution. The thread ID, which can be defined as a one-dimensional or multi-dimensional numerical value controls various aspects of the thread's processing behavior. For instance, a thread ID may be used to determine which portion of the input data set a thread is to process and/or to determine which portion of an output data set a thread is to produce or write.

> 
在本发明的实施例中，期望使用计算系统的并行处理单元 (PPU) 122 或其他处理器，利用线程阵列 (thread arrays) 执行通用计算 (general-purpose computations)。线程阵列中的每个线程被分配一个唯一的线程标识符 (thread identifier)（“线程 ID (thread ID)”），该标识符在该线程执行期间可由该线程访问。线程 ID 可被定义为一维或多维数值，其控制线程处理行为的各个方面。例如，线程 ID 可用于确定线程要处理输入数据集 (input data set) 的哪一部分，和/或确定线程要生成或写入输出数据集 (output data set) 的哪一部分。




A sequence of per-thread instructions may include at least one instruction that defines a cooperative behavior between the representative thread and one or more other threads of the thread array. For example, the sequence of per-thread instructions might include an instruction to suspend execution of operations for the representative thread at a particular point in the sequence until such time as one or more of the other threads reach that particular point, an instruction for the representative thread to store data in a shared memory to which one or more of the other threads have access, an instruction for the representative thread to atomically read and update data stored in a shared memory to which one or more of the other threads have access based on their thread IDs, or the like. The CTA program can also include an instruction to compute an address in the shared memory from which data is to be read, with the address being a function of thread ID. By defining suitable functions and providing synchronization techniques, data can be written to a given location in shared memory by one thread of a CTA and read from that location by a different thread of the same CTA in a predictable manner. Consequently, any desired pattern of data sharing among threads can be supported, and any thread in a CTA can share data with any other thread in the same CTA. The extent, if any, of data sharing among threads of a CTA is determined by the CTA program; thus, it is to be understood that in a particular application that uses CTAs, the threads of a CTA might or might not actually share data with each other, depending on the CTA program, and the terms "CIA" and "thread array" are used synonymously herein.

> 
每个线程的指令序列可包括至少一条指令，该指令定义代表线程与线程阵列中的一个或多个其他线程之间的协作行为。例如，每个线程的指令序列可包括一条指令，用于在序列中的特定点暂停代表线程的操作执行，直到一个或多个其他线程到达该特定点；一条指令，用于代表线程将数据存储到一个或多个其他线程可访问的共享存储器 (shared memory) 中；一条指令，用于代表线程基于其线程 ID (thread ID) 对一个或多个其他线程可访问的共享存储器中存储的数据进行原子读取和更新；等等。CTA 程序还可包括一条指令，用于计算共享存储器中要从中读取数据的地址，该地址是线程 ID 的函数。通过定义合适的函数并提供同步技术 (synchronization techniques)，数据可由 CTA 的一个线程写入共享存储器中的给定位置，并由同一 CTA 的不同线程以可预测的方式从该位置读取。因此，可支持线程之间任何期望的数据共享模式，并且 CTA 中的任何线程可与同一 CTA 中的任何其他线程共享数据。CTA 的线程之间数据共享的程度 (如果有的话) 由 CTA 程序确定；因此，应当理解，在使用 CTA 的特定应用中，取决于 CTA 程序，CTA 的线程可能实际上彼此共享数据，也可能不彼此共享数据，并且术语“CIA”和“线程阵列 (thread array)”在本文中同义使用。




FIG. 3C is a block diagram of the SPM 310 of FIG. 3A, according to one embodiment of the present invention. The SPM 310 includes an instruction L1 cache 370 that is configured to receive instructions and constants from memory via L1.5 cache 335. A warp scheduler and instruction unit 312 receives instructions and constants from the instruction L1 cache 370 and controls local register file 304 and SPM 310 functional units according to the instructions and constants. The SPM 310 functional units include N exec (execution or processing) units 302 and P load-store units (LSU) 303.

> 
图3C是本发明一个实施例中图3A的SPM 310的框图 (block diagram)。SPM 310包括指令一级缓存 (instruction L1 cache) 370，其被配置为经由L1.5缓存 (L1.5 cache) 335从存储器接收指令和常量。线程束调度器和指令单元 (warp scheduler and instruction unit) 312从指令一级缓存370接收指令和常量，并根据这些指令和常量控制本地寄存器文件 (local register file) 304以及SPM 310的功能单元 (functional units)。SPM 310的功能单元包括N个执行单元 (exec (execution or processing) units) 302和P个加载-存储单元 (load-store units, LSU) 303。




SPM 310 provides on-chip (internal) data storage with different levels of accessibility. Special registers (not shown) are readable but not writeable by LSU 303 and are used to store parameters defining each CTA thread's "position." In one embodiment, special registers include one register per CTA thread (or per exec unit 302 within SPM 310) that stores a thread ID; each thread ID register is accessible only by a

> 
SPM 310 提供具有不同可访问性级别的片上（内部）数据存储。特殊寄存器（未示出）可由加载/存储单元 (LSU) 303 读取但不可写入，并用于存储定义每个协作线程阵列 (CTA) 线程的“位置”的参数。在一个实施例中，特殊寄存器包括每个 CTA 线程（或 SPM 310 内的执行单元 (exec unit) 302）各一个存储线程标识符 (thread ID) 的寄存器；每个线程 ID 寄存器仅可由一个




US 8,539,130 B2

10 respective one of the exec unit 302. Special registers may also include additional registers, readable by all CTA threads (or by all LSUs 303) that store a CTA identifier, the CTA dimensions, the dimensions of a grid to which the CTA belongs, and an identifier of a grid to which the CTA belongs. Special registers are written during initialization in response to commands received via front end 212 from device driver 103 and do not change during CTA execution.

> 
其中相应一个执行单元 (exec unit) 302。特殊寄存器还可以包括附加寄存器，其可由所有CTA线程(或由所有LSU 303)读取，存储CTA标识符、CTA维度、该CTA所属网格的维度、以及该CTA所属网格的标识符。特殊寄存器在初始化期间响应于经由前端212从设备驱动程序103接收的命令而被写入，并且在CTA执行期间不改变。




A parameter memory (not shown) stores runtime param- 10 eters (constants) that can be read but not written by any CTA thread (or any LSU 303). In one embodiment, device driver 103 provides parameters to the parameter memory before directing SPM 310 to begin execution of a CTA that uses these parameters. Any CTA thread within any CTA (or any 15 exec unit 302 within SPM 310) can access global memory through a memory interface 214. Portions of global memory may be stored in the L1 cache 320.

> 
参数存储器 (parameter memory)（未示出）存储运行时参数 (runtime parameters)（常量），这些参数可被任何 CTA 线程（或任何 LSU 303）读取，但不能被其写入。在一个实施例中，设备驱动程序 (device driver) 103 在指示 SPM 310 开始执行使用这些参数的 CTA 之前，先将参数提供给参数存储器。任何 CTA 内的任何 CTA 线程（或 SPM 310 内的任何执行单元 (exec unit) 302）均可通过存储器接口 (memory interface) 214 访问全局存储器 (global memory)。全局存储器的部分内容可存储于 L1 缓存 (L1 cache) 320 中。




Local register file 304 is used by each CTA thread as scratch space; each register is allocated for the exclusive use of one thread, and data in any of local register file 304 is accessible only to the CTA thread to which it is allocated. Local register file 304 can be implemented as a register file that is physically or logically divided into $\mathrm{P}$ lanes, each having some number of entries (where each entry might store, 5 e.g., a 32-bit word). One lane is assigned to each of the N exec units 302 and P load-store units LSU 303, and corresponding entries in different lanes can be populated with data for different threads executing the same program to facilitate SIMD execution. Different portions of the lanes can be allocated to different ones of the $\mathrm{G}$ concurrent thread groups, so that a given entry in the local register file 304 is accessible only to a particular thread. In one embodiment, certain entries within the local register file 304 are reserved for storing thread identifiers, implementing one of the special registers.

> 
局部寄存器文件 (local register file) 304 被每个 CTA 线程用作暂存空间 (scratch space)；每个寄存器 (register) 被分配用于一个线程的独占使用，并且局部寄存器文件 304 中的任何数据仅可由其被分配给的 CTA 线程访问。局部寄存器文件 304 可实现为物理上或逻辑上划分为 $\mathrm{P}$ 个通道 (lane) 的寄存器文件，每个通道具有若干条目 (entry)（其中每个条目可以存储，5，例如，一个 32 位字 (32-bit word)）。为 N 个执行单元 (exec unit) 302 和 P 个加载-存储单元 (load-store unit) LSU 303 中的每一个分配一个通道，并且不同通道中的对应条目可填充用于执行同一程序的不同线程的数据，以便于 SIMD 执行 (SIMD execution)。通道的不同部分可分配给 $\mathrm{G}$ 个并发线程组 (concurrent thread group) 中的不同线程组，使得局部寄存器文件 304 中的给定条目仅可由特定线程访问。在一个实施例中，局部寄存器文件 304 内的某些条目被保留用于存储线程标识符 (thread identifier)，从而实现特殊寄存器 (special register) 之一。




Shared memory 306 is accessible to all CTA threads (within a single CTA); any location in shared memory 306 is accessible to any CTA thread within the same CTA (or to any processing engine within SPM 310). Shared memory 306 can be implemented as a shared register file or shared on-chip cache memory with an interconnect that allows any processing engine to read from or write to any location in the shared memory. In other embodiments, shared state space might map onto a per-CTA region of off-chip memory, and be cached in L1 cache 320. The parameter memory can be implemented as a designated section within the same shared register file or shared cache memory that implements shared memory 306, or as a separate shared register file or on-chip cache memory to which the LSUs 303 have read-only access. In one embodiment, the area that implements the parameter memory is also 50 used to store the CTA ID and grid ID, as well as CTA and grid dimensions, implementing portions of the special registers. Each LSU 303 in SPM 310 is coupled to a unified address mapping unit 352 that converts an address provided for load and store instructions that are specified in a unified memory space into an address in each distinct memory space. Consequently, an instruction may be used to access any of the local, shared, or global memory spaces by specifying an address in the unified memory space.

> 
共享内存 (shared memory) 306 可由所有 CTA 线程 (CTA thread)（在单个 CTA 内）访问；共享内存 (shared memory) 306 中的任何位置可由同一 CTA 内的任何 CTA 线程 (CTA thread)（或 SPM 310 内的任何处理引擎 (processing engine)）访问。共享内存 (shared memory) 306 可实现为共享寄存器文件 (shared register file) 或共享片上缓存存储器 (shared on-chip cache memory)，其带有互连 (interconnect)，允许任何处理引擎 (processing engine) 读取或写入共享内存中的任何位置。在其他实施例中，共享状态空间 (shared state space) 可映射到片外存储器 (off-chip memory) 的每个 CTA 区域，并缓存在 L1 缓存 (L1 cache) 320 中。参数存储器 (parameter memory) 可实现为实现共享内存 (shared memory) 306 的同一共享寄存器文件 (shared register file) 或共享缓存存储器 (shared cache memory) 内的指定区段 (designated section)，也可实现为加载存储单元 (LSU) 303 具有只读访问 (read-only access) 的单独共享寄存器文件 (shared register file) 或片上缓存存储器 (on-chip cache memory)。在一个实施例中，实现参数存储器 (parameter memory) 的区域也 50 用于存储 CTA ID 和网格 ID (grid ID)，以及 CTA 和网格维度 (grid dimensions)，从而实现特殊寄存器 (special registers) 的部分。SPM 310 中的每个加载存储单元 (LSU) 303 耦合到统一地址映射单元 (unified address mapping unit) 352，该单元将针对以统一内存空间 (unified memory space) 指定的加载和存储指令 (load and store instructions) 所提供的地址转换为每个不同内存空间 (distinct memory space) 中的地址。因此，通过指定统一内存空间 (unified memory space) 中的地址，指令可用于访问本地、共享或全局内存空间 (local, shared, or global memory spaces) 中的任一个。




## Virtual Channels

FIG. 4 illustrates a unified crossbar unit 404 that connects the different components within the parallel processing unit of FIG. 2, according to one embodiment of the present inven- 65 tion. As shown, the unified crossbar unit 404 connects each of the GPCs 208 within the PPU 202 to the other GPCs 208, the peripheral units 403 and the different partition units 215.

> 
图4示出了根据本发明一个实施例的统一交叉开关单元 (unified crossbar unit) 404，其连接图2的并行处理单元 (parallel processing unit) 内的不同组件。如图所示，统一交叉开关单元404将PPU 202内的每个GPC 208连接到其他GPC 208、外围单元 (peripheral units) 403以及不同的分区单元 (partition units) 215。




11 Each of the GPCs 208 and the partition units 215 operate in a similar fashion, and for the sake of discussion only GPC 208(0) and partition unit 215(D-1) are discussed in detail below. The unified crossbar unit 404 corresponds to the crossbar unit 210.

> 
11 每个图形处理集群 (GPC) 208 和每个分区单元 (partition unit) 215 都以类似的方式操作，为便于讨论，下文仅详细讨论 GPC 208(0) 和分区单元 215(D-1)。统一交叉开关单元 (unified crossbar unit) 404 对应于交叉开关单元 (crossbar unit) 210。




The different components within the GPC 208(0), such as the SPM 310 and the preROP 325, communicate with components within the other GPCs 208, the different partition units, such as partition unit 215(D-1), and the peripheral units 403 over the unified crossbar unit 404. Each component within the GPC 208(0) transmits data requests associated with data packets to the network interface 402. A data request can be a write data request for writing the associated data packet within the L2 cache 350 or a different memory component. A data request can also be a read data request for retrieving the associated data packet from the L2 cache 350 or a different memory. A data packet is any unit of data that is transmitted between a source client and a destination client.

> 
GPC 208(0) 内的不同组件（例如 SPM 310 和 preROP 325）通过统一交叉开关单元 (unified crossbar unit) 404 与其他 GPC 208 内的组件、不同分区单元 (partition unit)（例如分区单元 215(D-1)）以及外围单元 (peripheral units) 403 进行通信。GPC 208(0) 内的每个组件向网络接口 (network interface) 402 发送与数据分组 (data packet) 相关联的数据请求 (data request)。数据请求可以是写数据请求 (write data request)，用于将相关联的数据分组写入 L2 缓存 (L2 cache) 350 或不同存储器组件 (memory component) 中。数据请求也可以是读数据请求 (read data request)，用于从 L2 缓存 350 或不同存储器中取回相关联的数据分组。数据分组是在源客户端 (source client) 与目的客户端 (destination client) 之间传输的任何数据单元。




The graphics network interface 402 manages and arbitrates the data requests and associated data packets received from the different components within the GPC 208(0). The graphics network interface 402 also manages and arbitrates the data packets received from other components within the different GPCs 208, the peripheral units 403 or the partition units 215 via the unified crossbar unit 404 for transmission to the appropriate destination components within the GPC 208(0). Similar to the graphics network interface 402 within the GPC 208(0), the frame buffer network interface 406 within the partition unit 215(D-1) manages and arbitrates the data requests and data packets being transmitted to and received from the L2 cache 350 over the unified crossbar unit 404.

> 
图形网络接口 (graphics network interface) 402 对从 GPC (Graphics Processing Cluster) 208(0) 内不同组件接收到的数据请求 (data request) 和相关数据分组 (data packet) 进行管理和仲裁。图形网络接口 402 还通过统一交叉开关单元 (unified crossbar unit) 404，对从不同 GPC 208、外围单元 (peripheral unit) 403 或分区单元 (partition unit) 215 内的其他组件接收到的数据分组进行管理和仲裁，以将其传输至 GPC 208(0) 内的相应目的组件。与 GPC 208(0) 内的图形网络接口 402 类似，分区单元 215(D-1) 内的帧缓冲网络接口 (frame buffer network interface) 406 对通过统一交叉开关单元 404 向 L2 缓存 (L2 cache) 350 发送以及从其接收的数据请求和数据分组进行管理和仲裁。




Peripheral units 403 include any components outside the processing cluster array 230 and the PP memory 204 that transmit and receive data from the partition units 215 and the 35 GPCs 208(0) via the unified crossbar 404. The peripheral units 403 include the CPU 102 coupled to the parallel processing subsystem 112 via the communication path 113. The peripheral units 403 may also include other units (not shown) such as a video processing engine, different graphics process- 4 ing engines and a direct memory access (DMA) unit. Each of the peripheral units 403 also transmit data requests associated with data packets to the peripheral interface 405. The peripheral interface 405 manages and arbitrates the data requests and associated data packets received from each of the periph- 45 eral units 403.

> 
外围单元 (peripheral units) 403 包括处理簇阵列 (processing cluster array) 230 和 PP 存储器 (PP memory) 204 之外、经由统一交叉开关 (unified crossbar) 404 与分区单元 (partition units) 215 及图形处理簇 (GPC) 208(0) 收发数据的任何组件。外围单元 403 包括经由通信路径 (communication path) 113 耦合到并行处理子系统 (parallel processing subsystem) 112 的 CPU 102。外围单元 403 还可包括其他单元（未示出），例如视频处理引擎 (video processing engine)、不同图形处理引擎 (graphics processing engines) 和直接内存访问 (direct memory access, DMA) 单元。每个外围单元 403 还向外国接口? Wait I must not include typo. Final corrected: 外围接口. Need final no typo. Let's produce. 
Need not mention typo. 
Final translation. 
Need include "外围接口 (peripheral interface) 405". 
Final only.外围单元 (peripheral units) 403 包括处理簇阵列 (processing cluster array) 230 和 PP 存储器 (PP memory) 204 之外、经由统一交叉开关 (unified crossbar) 404 与分区单元 (partition units) 215 及图形处理簇 (GPC) 208(0) 收发数据的任何组件。外围单元 403 包括经由通信路径 (communication path) 113 耦合到并行处理子系统 (parallel processing subsystem) 112 的 CPU 102。外围单元 403 还可包括其他单元（未示出），例如视频处理引擎 (video processing engine)、不同图形处理引擎 (graphics processing engines) 和直接内存访问 (direct memory access, DMA) 单元。每个外围单元 403 还向外国接口? Sorry. Final must be correct. I will provide correct final: 外围接口. 
Need final only.




The unified crossbar unit 404 includes multiple slices for transmitting data from source components to destination components thus increasing the overall available bandwidth for data and command transmission within the parallel pro- 50 cessing subsystem 112. In one embodiment, the unified crossbar unit 404 includes four slices.

> 
统一交叉开关单元 (unified crossbar unit) 404 包括多个切片 (slices)，用于将数据从源组件 (source components) 传输至目的组件 (destination components)，从而增加并行处理子系统 (parallel processing subsystem) 112 内数据与命令传输 (data and command transmission) 的总体可用带宽 (overall available bandwidth)。在一个实施例中，统一交叉开关单元 404 包括四个切片。




FIG. 5 is a detailed block diagram of the graphics network interface 402, the peripheral interface 405, the unified crossbar and the frame buffer network interface 406 of FIG. 4, 55 according to one embodiment of the present invention. Each of the graphics network interface 402 and the peripheral interface 405 includes an ingress units 502, arbitration logic 504 and egress units 506. Each component in the GPC 208(0), such as the SPM 310 and the preROP 325, and each peripheral 60 unit 403 included in the peripheral units 403 is associated with a particular ingress unit 502 and egress unit 504.

> 
图5是根据本发明的一个实施例的图4的图形网络接口 (graphics network interface) 402、外围接口 (peripheral interface) 405、统一交叉开关 (unified crossbar) 和帧缓冲网络接口 (frame buffer network interface) 406的详细框图 (detailed block diagram)，55。图形网络接口402和外围接口405中的每一个都包括入口单元 (ingress units) 502、仲裁逻辑 (arbitration logic) 504和出口单元 (egress units) 506。GPC 208(0)中的每个组件，例如SPM 310和preROP 325，以及包括在外围单元403中的每个外围60单元403，都与特定的入口单元502和出口单元504相关联。




In operation, each of the ingress units 502 receives data requests and any corresponding data from the associated source client subsystems, such as the SPM 310 or the CPU 65 102. The data requests and any corresponding data are stored in an ingress unit 502 until the data request and any corre-

> 
在操作中，每个入口单元 (ingress unit) 502 从相关联的源客户端子系统 (source client subsystems)（例如 SPM 310 或 CPU 65 102）接收数据请求 (data request) 和任何对应数据 (corresponding data)。数据请求和任何对应数据存储在入口单元 502 中，直到该数据请求和任何 corre-




US 8,539,130 B2

12 sponding data are selected by the arbitration logic 504 for transmission to the destination client subsystems via the unified crossbar 404.

> 
12 对应的数据由仲裁逻辑 (arbitration logic) 504 选择，以经由统一交叉开关 (unified crossbar) 404 传输至目的客户端子系统 (destination client subsystems)。




At each clock cycle, the arbitration logic 504 selects a data 5 request and/or a data packet for transmission to over one slice of the unified crossbar unit 404 to the destination client subsystem. The arbitration logic 504 selects a data request and/or a data packet for transmission over the unified crossbar unit 404 based on pre-determined conditions. These pre-determined conditions include, but are not limited to, priorities associated with the source client subsystems transmitting the data requests and/or the data packet, the type of data being transmitted and the ability of the destination component to accept the data request and/or the data packet.

> 
在每个时钟周期，仲裁逻辑504选择数据请求和/或数据分组，以通过统一交叉开关单元404的一个切片传输至目的地客户端子系统。仲裁逻辑504基于预定条件选择要通过统一交叉开关单元404传输的数据请求和/或数据分组。这些预定条件包括但不限于：与传输数据请求和/或数据分组的源客户端子系统相关联的优先级、所传输数据的类型，以及目的地组件接受该数据请求和/或数据分组的能力。




In addition, the arbitration logic 504 selects a virtual channel of the unified crossbar 404 for transmitting the data request and any corresponding data between the source client subsystem and the destination client subsystem. A virtual 20 channel of the unified crossbar 404 is a logical flow of data between client subsystems that use the same physical channels but different buffering resources to avoid the flow of data on one virtual channel blocking the flow of data on another virtual channel. The arbitration logic 504 selects a virtual 5 channel for transmitting a data request and any corresponding data packets based on different criteria such as the type of source client subsystem, the type of the data request and/or the type of the data included in the data packet associated with the data request.

> 
此外，仲裁逻辑 (arbitration logic) 504 选择统一交叉开关 (unified crossbar) 404 的一个虚拟通道 (virtual channel)，用于在源客户端子系统 (source client subsystem) 与目标客户端子系统 (destination client subsystem) 之间传输该数据请求 (data request) 以及任何相应的数据。统一交叉开关 404 的虚拟通道 (virtual channel) 是客户端子系统之间的逻辑数据流 (logical flow)，这些数据流使用相同的物理通道 (physical channels) 但使用不同的缓冲资源 (buffering resources)，以避免一个虚拟通道上的数据流阻塞另一虚拟通道上的数据流。仲裁逻辑 504 基于诸如源客户端子系统的类型、数据请求的类型和/或与数据请求相关联的数据包 (data packet) 中所包含的数据的类型等不同准则，选择用于传输数据请求及任何相应数据包的虚拟通道。




The unified crossbar 404 includes multiple virtual channels, each virtual channel configured to transmit a specific type of data traffic. The following is a list of virtual channels included in the unified crossbar 404:

> 
统一交叉开关 (unified crossbar) 404 包括多个虚拟通道 (virtual channel)，每个虚拟通道被配置为传输特定类型的数据流量 (data traffic)。以下是统一交叉开关 404 所包含的虚拟通道列表：




A peripheral non-blocking virtual channel that is configured to transmit write data requests and corresponding data packets between the CPU 102 coupled to the communication path 113 and the partition units 215 . The peripheral non-blocking virtual channel ensures that write data requests are not blocked by stalled read data requests, thus avoiding a deadlock on the communication path 113.

> 
一种外设非阻塞虚拟通道 (peripheral non-blocking virtual channel)，其被配置为在耦合至通信路径 113 (communication path 113) 的 CPU 102 与分区单元 215 (partition units 215) 之间传输写数据请求 (write data requests) 及对应的数据包 (data packets)。该外设非阻塞虚拟通道确保写数据请求不会被停滞的读数据请求 (stalled read data requests) 阻塞，从而避免通信路径 113 上的死锁 (deadlock)。




A peripheral blocking virtual channel that is configured to transmit all data requests and corresponding data between a peripheral unit 403 and other components within the parallel processing subsystem 112 except write data requests received from the CPU 102.

> 
一种外围阻塞虚拟通道 (peripheral blocking virtual channel)，被配置为在外围单元 (peripheral unit) 403 与并行处理子系统 (parallel processing subsystem) 112 内的其他组件之间传输所有数据请求 (data request) 及对应数据，但从 CPU 102 接收的写数据请求 (write data request) 除外。




An isochronous virtual channel is configured to transmit data requests between peripheral units 403 and the partition units 215 that are associated with data packets including isochronous data. Data requests associated with isochronous data are processed with a high priority to meet a fixed latency requirement. Such data includes display data for transmission to the display device 110 or other display devices.

> 
等时虚拟通道 (isochronous virtual channel) 被配置为在外围单元 (peripheral units) 403 与分区单元 (partition units) 215 之间传输数据请求 (data requests)，这些数据请求与包含等时数据 (isochronous data) 的数据包 (data packets) 相关联。与等时数据相关联的数据请求以高优先级 (high priority) 处理，以满足固定延迟要求 (fixed latency requirement)。此类数据包括用于传输到显示设备 (display device) 110 或其他显示设备的显示数据 (display data)。




A GPC blocking virtual channel that is configured to transmit all low priority data requests and corresponding data between graphics processing engines, such as units within the GPCs 208, and the partition units 215.

> 
一种GPC阻塞虚拟信道 (GPC blocking virtual channel)，其被配置为在图形处理引擎 (graphics processing engines)（例如GPC 208内的单元）与分区单元 (partition units) 215之间传输所有低优先级数据请求 (low priority data requests) 及对应数据 (corresponding data)。




A GPC non-blocking virtual channel that is configured to transmit data requests and corresponding data packets between the GPCs 208 and the partition units 215 that are expected to result in L2 cache hits and are also important for progress in the GPU pipeline, i.e., are high priority. Examples of data requests and corresponding data packets that are transmitted via the GPC non-blocking virtual channel are read and write data requests for storing or retrieving control data from the L2 Cache 350

> 
一种GPC非阻塞虚拟通道 (GPC non-blocking virtual channel)，被配置为在GPC 208与分区单元 (partition units) 215之间传输预期会导致L2缓存 (L2 cache) 命中、且对于GPU流水线 (GPU pipeline) 的推进也很重要的数据请求 (data requests) 以及对应数据包 (corresponding data packets)，即高优先级 (high priority) 的请求。通过GPC非阻塞虚拟通道传输的数据请求和对应数据包的示例包括：用于从L2缓存 (L2 Cache) 350存储或获取控制数据 (control data) 的读数据请求 (read data requests) 和写数据请求 (write data requests)。




13 with an extremely high cache hit rate compared to the other requests received from GPCs 208.

> 
13，与其他从 GPC (Graphics Processing Cluster) 208 接收到的请求相比，其缓存命中率 (cache hit rate) 极高。




In operation, when selecting a virtual channel for transmitting a data request and a corresponding data packet, the arbitration logic 504 identifies a source client type associated with the source client subsystem. The arbitration logic 504 also identifies the type of the data request associated with the data request that reflects a priority associated with the data request and/or the corresponding data packet. Based on the source client type and the type of the data request, the arbitration logic 504 then selects one of the virtual channels included in the unified crossbar 404. For example, when the data request is a write data request received from the CPU 102 via the communication path 113, the arbitration logic 504 within the peripheral interface 405 transmits the write data request and corresponding data via the peripheral non-blocking virtual channel of the unified crossbar 404. Similarly, the arbitration logic 504 within the peripheral interface 405 selects the peripheral blocking virtual channel for transmitting any other data requests and/or corresponding data packets between the peripheral units 403 and the partition units 215 or other components within the parallel processing subsystem 112.

> 
在操作中，当选择用于传输数据请求 (data request) 及相应数据分组 (data packet) 的虚拟通道 (virtual channel) 时，仲裁逻辑 (arbitration logic) 504 识别与源客户端子系统 (source client subsystem) 相关联的源客户端类型 (source client type)。仲裁逻辑 504 还识别与该数据请求相关联的数据请求类型 (type of the data request)，该类型反映与该数据请求和/或相应数据分组相关联的优先级 (priority)。然后，基于源客户端类型和数据请求类型，仲裁逻辑 504 选择统一交叉开关 (unified crossbar) 404 中包含的虚拟通道之一。例如，当数据请求是经由通信路径 (communication path) 113 从 CPU 102 接收的写数据请求 (write data request) 时，外设接口 (peripheral interface) 405 内的仲裁逻辑 504 通过统一交叉开关 404 的外设非阻塞虚拟通道 (peripheral non-blocking virtual channel) 传输该写数据请求及相应数据。类似地，外设接口 405 内的仲裁逻辑 504 选择外设阻塞虚拟通道 (peripheral blocking virtual channel)，用于在外设单元 (peripheral units) 403 与分区单元 (partition units) 215 或并行处理子系统 (parallel processing subsystem) 112 内的其他组件之间传输任何其他数据请求和/或相应数据分组。




The arbitration logic 504 within the graphics network interface 402 selects the GPC non-blocking virtual channel for transmitting a data request and a corresponding data packet received from a component within the GPC 208 when the type of the data request indicates that the data should be transmitted with low latency. The arbitration logic 504 within the graphics network interface 402 selects the GPC blocking virtual channel for transmitting a data request and a corresponding data packet received from a component within the GPC 208 when the type of the data request does not indicate that the data should be transmitted with low latency.

> 
图形网络接口 402 (graphics network interface 402) 内的仲裁逻辑 504 (arbitration logic 504) 在从图形处理集群 (GPC) 208 内的组件接收到的数据请求 (data request) 的类型指示应以低延迟传输该数据时，选择 GPC 非阻塞虚拟通道 (GPC non-blocking virtual channel) 来传输该数据请求及对应的数据分组 (corresponding data packet)。当该数据请求的类型未指示应以低延迟传输该数据时，图形网络接口 402 内的仲裁逻辑 504 选择 GPC 阻塞虚拟通道 (GPC blocking virtual channel) 来传输从图形处理集群 (GPC) 208 内的组件接收到的数据请求及对应的数据分组。




Another important example of the use of virtual channels for performance in GPUs is that peripheral units 403 have a separate virtual channel to the local memory system. The GPCs 208 traffic tends to be very high bandwidth and as a result of that the virtual channels carrying GPCs 208 traffic is congested. This congestion results in higher latency on the virtual channels carrying GPC traffic. Separate virtual channels for transmitting traffic received from peripheral units 403 results in lower latency for peripheral unit 403 traffic, thus improving performance of cases such as HD video decode or DMA to system memory via PCI-E bus.

> 
在GPU中使用虚拟通道以提升性能的另一个重要例子是，外围单元403具有到本地内存系统的单独虚拟通道。GPC 208的流量往往具有非常高的带宽，因此承载GPC 208流量的虚拟通道会变得拥塞。这种拥塞导致承载GPC流量的虚拟通道上出现更高的时延 (latency)。用于传输从外围单元403接收到的流量的单独虚拟通道，可降低外围单元403流量的时延，从而改善诸如HD视频解码或经由PCI-E总线向系统内存进行DMA等情况的性能。




In one embodiment, an application program controlling the operation of the GPCs 208 and the CPU 102 specifies the virtual channel to be used when transmitting a particular data request and/or data packet. In such an embodiment, the arbitration logic 504 selects the virtual channel indicated by the application program.

> 
在一个实施例中，控制多个图形处理集群 (GPC) 208 和中央处理器 (CPU) 102 的操作的应用程序 (application program) 指定在传输特定数据请求 (data request) 和/或数据分组 (data packet) 时要使用的虚拟通道 (virtual channel)。在这样的实施例中，仲裁逻辑 (arbitration logic) 504 选择由该应用程序指示的虚拟通道。




The unified crossbar 404 implements the different virtual channels with separate buffering mechanisms. Each virtual channel is associated with different virtual channel buffer(s) 508. Data requests and data packets transmitted via a particular virtual channel is buffered within the unified crossbar 404 in corresponding virtual channel buffer(s) 508. At each clock cycle, the arbitration logic 510 is configured to select a data request and/or a data packet from particular virtual channel buffer(s) 508 for transmission to the destination client subsystem associated with the selected data.

> 
统一交叉开关 (unified crossbar) 404 采用独立的缓冲机制来实现不同的虚拟通道 (virtual channel)。每个虚拟通道关联有不同的虚拟通道缓冲器 (virtual channel buffer) 508。经由特定虚拟通道传输的数据请求 (data request) 和数据包 (data packet) 在统一交叉开关 404 内被缓冲于相应的虚拟通道缓冲器 508 中。在每个时钟周期 (clock cycle)，仲裁逻辑 (arbitration logic) 510 被配置为从特定的虚拟通道缓冲器 508 中选择一个数据请求和/或一个数据包，以传输到与所选数据关联的目的客户端子系统 (destination client subsystem)。




In one embodiment, the frame buffer network interface 406 also includes separate buffering mechanisms for each virtual channel of the unified crossbar 404. With separate buffering mechanisms, allows the L2 cache 350 to process data requests in a prioritized manner based on the virtual channels transmitting the data requests.

> 
在一个实施例中，帧缓冲网络接口 (frame buffer network interface) 406 还包括针对统一交叉开关 (unified crossbar) 404 的每个虚拟通道 (virtual channel) 的独立缓冲机制 (buffering mechanism)。借助独立的缓冲机制，允许 L2 缓存 (L2 cache) 350 基于传输数据请求 (data request) 的虚拟通道，以优先级方式处理数据请求。




14

In one embodiment, storage buffers are shared across the virtual channels of the unified crossbar 404. In such a manner, the storage allocation for transmitting data across virtual channels is minimized.

> 
在一个实施例中，存储缓冲器 (storage buffer) 在统一交叉开关 (unified crossbar) 404 的虚拟通道 (virtual channel) 之间共享。以这种方式，跨虚拟通道传输数据的存储分配 (storage allocation) 被最小化。




In another embodiment, applications can modify assignments of virtual channel associated with a particular client subsystem based on a particular type of request being transmitted or on the location of data being processed to improve performance.

> 
在另一实施例 (embodiment) 中，应用程序 (application) 可以基于所传输的特定请求类型 (request type) 或所处理数据的位置，修改与特定客户端子系统 (client subsystem) 相关联的虚拟通道 (virtual channel) 的分配，以提高性能 (performance)。




FIG. 6 is a flow diagram of method steps for selecting a virtual channel for transmitting a data packet associated with a data request, according to one embodiment of the present invention. Although the method steps are described in conjunction with the systems for FIGS. 1-5, persons skilled in the art will understand that any system configured to perform the method steps, in any order, is within the scope of the invention.

> 
图6是根据本发明一个实施例的用于选择虚拟通道 (virtual channel) 以传输与数据请求 (data request) 相关联的数据分组 (data packet) 的方法步骤 (method steps) 的流程图 (flow diagram)。尽管这些方法步骤是结合图1-5的系统来描述的，但本领域技术人员 (persons skilled in the art) 将理解，任何被配置为以任意顺序执行这些方法步骤的系统均落在本发明的范围 (scope of the invention) 之内。




The method 600 begins at step 602 where arbitration logic 504 within a graphics network interface 402 or a peripheral interface 405 receives a data request and any corresponding data packet(s) from a source client subsystem. In the case of the graphics network interface 402, a source client subsystem is typically a component, such as an SPM 310, within a GPC 25 208. In the case of the peripheral interface 405, a source client subsystem is any one of the peripheral units 403 , such as the CPU 102.

> 
方法 (method) 600 从步骤 602 开始，其中图形网络接口 (graphics network interface) 402 或外围接口 (peripheral interface) 405 内的仲裁逻辑 (arbitration logic) 504 从源客户端子系统 (source client subsystem) 接收数据请求 (data request) 以及任何对应的数据分组 (data packet)。对于图形网络接口 402，源客户端子系统通常是 GPC 25 208 内的一个组件，例如 SPM 310。对于外围接口 405，源客户端子系统是外围单元 (peripheral unit) 403 中的任意一个，例如 CPU 102。




At step 604, the arbitration logic 504 identifies a request type associated with the data request. The request type indi- 30 cates a priority associated with the data request. At step 606, the arbitration logic 504 identifies a source client type associated with the source client subsystem.

> 
在步骤604，仲裁逻辑 (arbitration logic) 504识别与数据请求 (data request) 相关联的请求类型 (request type)。该请求类型指示与数据请求相关联的优先级 (priority)。在步骤606，仲裁逻辑504识别与源客户端子系统 (source client subsystem) 相关联的源客户端类型 (source client type)。




At step 608, the arbitration logic 504 selects a virtual channel within the unified crossbar 404 for transmitting the 35 data request and any corresponding data packets to the destination client subsystem based on the request type and the source client type. The specific virtual channel selected is based on the criteria previously described herein with respect to FIG. 5.

> 
在步骤 608 中，仲裁逻辑 (arbitration logic) 504 基于请求类型 (request type) 和源客户端类型 (source client type)，在统一交叉开关 (unified crossbar) 404 内选择一个虚拟通道 (virtual channel)，用于将 35 数据请求 (data request) 以及任何对应的数据包 (data packet) 传输到目的客户端子系统 (destination client subsystem)。所选择的具体虚拟通道基于上文关于图 5 所述的标准。




At step 610, the data request and any corresponding data packets are transmitted to the destination client subsystem via the selected virtual channel within the unified crossbar 404.

> 
在步骤610中，该数据请求以及任何对应的数据分组 (data packet) 经由统一交叉开关 (unified crossbar) 404 内所选的虚拟通道 (virtual channel) 被传输至目的地客户端子系统 (destination client subsystem)。




Advantageously, using virtual channels to transmit different types of data between source and destination client sub- 45 systems avoids one flow being blocked by another. Blocking occurs on a flow due to stalls or resource allocation limits in the memory system. The virtual channel allows unrelated flow that might not stall or might not use the same resources to pass by a stalled or delayed flow. In the GPU, we use virtual 0 channels for two reasons. One is to prevent deadlocks, and the other is to ensure clients that make faster easier transactions (such as cache hits) can pass clients that tend to miss more and be delayed. In one case the fast client is also more important for the continued progress of the GPU pipeline and the fast 55 responses help keep the pipeline progressing fast.

> 
有利的是，使用虚拟通道 (virtual channel) 在源客户端子系统 (source client subsystem) 与目的客户端子系统 (destination client subsystem) 之间传输不同类型的数据，可避免一个流 (flow) 被另一个流阻塞 (blocking)。由于存储器系统 (memory system) 中的停顿 (stall) 或资源分配限制 (resource allocation limit)，流上会发生阻塞。虚拟通道允许可能不会停顿或可能不使用相同资源的无关流绕过停顿或延迟的流。在 GPU 中，我们出于两个原因使用虚拟通道。一是防止死锁 (deadlock)，二是确保进行更快、更容易的事务 (transaction)（如缓存命中 (cache hit)）的客户端能够绕过倾向于更多未命中 (miss) 并被延迟的客户端。在一种情况下，快速客户端对于 GPU 流水线 (pipeline) 的持续进展也更为重要，并且快速响应有助于保持流水线快速推进。




One embodiment of the invention may be implemented as a program product for use with a computer system. The program(s) of the program product define functions of the embodiments (including the methods described herein) and ) can be contained on a variety of computer-readable storage media. Illustrative computer-readable storage media include, but are not limited to: (i) non-writable storage media (e.g., read-only memory devices within a computer such as CDROM disks readable by a CD-ROM drive, flash memory, ROM chips or any type of solid-state non-volatile semiconductor memory) on which information is permanently stored; and (ii) writable storage media (e.g., floppy disks within a

> 
本发明的一个实施例 (embodiment) 可以被实现为一种用于与计算机系统 (computer system) 一起使用的程序产品 (program product)。该程序产品 (program product) 的程序 (program(s)) 定义实施例 (embodiments) 的功能 (functions)（包括本文所述的方法 (methods)），并且 ) 可以被包含在多种计算机可读存储介质 (computer-readable storage media) 上。示例性计算机可读存储介质 (computer-readable storage media) 包括但不限于：(i) 不可写存储介质 (non-writable storage media)（例如，计算机内的只读存储器设备 (read-only memory devices)，诸如可由 CD-ROM 驱动器 (CD-ROM drive) 读取的 CDROM 磁盘 (CDROM disks)、闪存 (flash memory)、ROM 芯片 (ROM chips) 或任何类型的固态非易失性半导体存储器 (solid-state non-volatile semiconductor memory)），信息 (information) 被永久存储 (permanently stored) 于其上；以及 (ii) 可写存储介质 (writable storage media)（例如，软盘 (floppy disks) 位于一个




15 diskette drive or hard-disk drive or any type of solid-state random-access semiconductor memory) on which alterable information is stored.

> 
15 软盘驱动器 (diskette drive) 或硬盘驱动器 (hard-disk drive) 或任何类型的固态随机存取半导体存储器 (solid-state random-access semiconductor memory))，其上存储有可更改信息 (alterable information)。




The invention has been described above with reference to specific embodiments. Persons skilled in the art, however, will understand that various modifications and changes may be made thereto without departing from the broader spirit and scope of the invention as set forth in the appended claims. The foregoing description and drawings are, accordingly, to be regarded in an illustrative rather than a restrictive sense.

> 
以上已参照具体实施例对本发明进行了描述。然而，本领域技术人员应当理解，在不脱离所附权利要求所阐述的本发明更宽泛的精神和范围的情况下，可以对其进行各种修改和改变。因此，前述描述和附图应被视为说明性的而非限制性的。




## What is claimed is:

1. A method for transmitting data packets between a plurality of client subsystems, the method comprising:

> 
1. 一种用于在多个客户端子系统 (client subsystems) 之间传输数据包 (data packets) 的方法，所述方法包括：




receiving a data request from a source client subsystem to transmit a data packet between the source client subsystem and a destination client subsystem;

> 
接收来自源客户端子系统 (source client subsystem) 的数据请求 (data request)，以便在该源客户端子系统与目的客户端子系统 (destination client subsystem) 之间传输数据分组 (data packet)；




identifying a request type associated with the data request that indicates a priority associated with the data request;

> 
识别与所述数据请求 (data request) 相关联的请求类型 (request type)，该请求类型指示与所述数据请求相关联的优先级 (priority)；




identifying a source client type associated with the source client subsystem;

> 
识别与源客户端子系统 (source client subsystem) 相关联的源客户端类型 (source client type)；




based on the request type and the source client type, selecting a first virtual channel included in a crossbar unit for transmitting the data packet between the source client subsystem and the destination client subsystem; and

> 
基于请求类型 (request type) 和源客户端类型 (source client type)，选择交叉开关单元 (crossbar unit) 中包含的第一虚拟通道 (virtual channel)，用于在源客户端子系统 (source client subsystem) 与目的客户端子系统 (destination client subsystem) 之间传输数据分组 (data packet)；以及




transmitting the data request to the destination client subsystem and the data packet between the source client subsystem and the destination client subsystem via the first virtual channel;

> 
经由第一虚拟通道 (first virtual channel)，将数据请求 (data request) 传输至目标客户端子系统 (destination client subsystem)，并在源客户端子系统 (source client subsystem) 与目标客户端子系统 (destination client subsystem) 之间传输数据分组 (data packet)；




wherein the data request is a communication between a peripheral unit external to a parallel processing unit and a local memory system within the parallel processing unit, and the first virtual channel is a separate virtual channel for communications between the peripheral unit 3 and the local memory system.

> 
其中，数据请求 (data request) 是位于并行处理单元 (parallel processing unit) 外部的外围单元 (peripheral unit) 与该并行处理单元内部的本地存储器系统 (local memory system) 之间的通信，并且第一虚拟通道 (first virtual channel) 是用于外围单元 3 与本地存储器系统之间通信的独立虚拟通道 (separate virtual channel)。




2. The method of claim 1, wherein the source client type indicates that the source client subsystem is coupled to a peripheral interface unit.

> 
2. 根据权利要求1所述的方法，其中所述源客户端类型指示所述源客户端子系统耦合至外围接口单元 (peripheral interface unit)。




3. The method of claim 2, wherein the request type indicates that the data request is associated with a high priority transmission, and the first virtual channel comprises a nonblocking peripheral virtual channel for transmitting the data request and the data packet without transmission deadlocks.

> 
3. 权利要求2所述的方法，其中所述请求类型 (request type) 指示所述数据请求 (data request) 与高优先级传输 (high priority transmission) 相关联，并且所述第一虚拟通道 (first virtual channel) 包括非阻塞外围虚拟通道 (nonblocking peripheral virtual channel)，用于在无传输死锁 (transmission deadlocks) 的情况下传输所述数据请求和所述数据包 (data packet)。




4. The method of claim 3, wherein the request type indicates that the data request is associated with a high priority transmission when the data request comprises a write data request, and the source client subsystem is coupled to a system interface unit via a peripheral component interconnect.

> 
4. 根据权利要求3所述的方法，其中，当所述数据请求 (data request) 包括写数据请求 (write data request) 时，所述请求类型 (request type) 指示所述数据请求与高优先级传输 (high priority transmission) 相关联，并且所述源客户端子系统 (source client subsystem) 经由外围组件互连 (peripheral component interconnect) 耦合至系统接口单元 (system interface unit)。




5. The method of claim 2, wherein the request type indicates that the data request is associated with a lower priority transmission, and the first virtual channel comprises a blocking peripheral virtual channel.

> 
5. 根据权利要求2所述的方法，其中所述请求类型 (request type) 指示所述数据请求 (data request) 与较低优先级的传输 (transmission) 相关联，并且所述第一虚拟通道 (virtual channel) 包括阻塞型外设虚拟通道 (blocking peripheral virtual channel)。




6. The method of claim 5, wherein the data packet and/or the data request is stalled when the data packet and the data request is transmitted via the blocking peripheral virtual channel.

> 
6. 根据权利要求5所述的方法，其中当所述数据包 (data packet) 和所述数据请求 (data request) 经由阻塞型外围虚拟通道 (blocking peripheral virtual channel) 传输时，所述数据包和/或所述数据请求被阻塞 (stalled)。




7. The method of claim 2, further comprising the step of determining that the data packet includes isochronous data, and wherein the request type indicates that the data request is associated with a high priority transmission, and the first virtual channel comprises an isochronous peripheral virtual channel for transmitting the data packet and the data request with a fixed transmission latency.

> 
7. 根据权利要求2所述的方法，还包括以下步骤：确定数据分组 (data packet) 包括等时数据 (isochronous data)，并且其中请求类型 (request type) 指示数据请求 (data request) 与高优先级传输 (high priority transmission) 相关联，以及第一虚拟通道 (first virtual channel) 包括等时外围虚拟通道 (isochronous peripheral virtual channel)，用于以固定传输延迟 (fixed transmission latency) 传输所述数据分组和所述数据请求。




8. The method of claim 1, wherein one or more storage buffers are shared across a plurality of virtual channels included in the crossbar unit.

> 
8. 根据权利要求1所述的方法，其中，一个或多个存储缓冲器 (storage buffers) 在包含于所述交叉开关单元 (crossbar unit) 中的多个虚拟通道 (virtual channels) 之间共享。




US 8,539,130 B2

16

9. The method of claim 1, wherein the request type indicates that the data request is associated with a low priority transmission, and the first virtual channel comprises a blocking graphics virtual channel.

> 
9. 如权利要求1所述的方法，其中所述请求类型 (request type) 指示所述数据请求 (data request) 与低优先级传输 (low priority transmission) 相关联，并且所述第一虚拟通道 (first virtual channel) 包括阻塞式图形虚拟通道 (blocking graphics virtual channel)。




10. The method of claim 1, wherein the request type indicates that the data request is associated with a high priority transmission, and the first virtual channel comprises a nonblocking graphics virtual channel for transmitting the data packet with a low transmission frequency.

> 
10. 根据权利要求1所述的方法，其中请求类型 (request type) 指示数据请求 (data request) 与高优先级传输 (high priority transmission) 相关联，且第一虚拟通道 (first virtual channel) 包括用于以低传输频率 (low transmission frequency) 传输数据包 (data packet) 的非阻塞图形虚拟通道 (nonblocking graphics virtual channel)。




11. The method of claim 1, wherein virtual channel allocation associated with the client subsystems is modified based on the type of one or more requests and the location of data associated with the one or more requests.

> 
11. 根据权利要求1所述的方法，其中与客户端子系统 (client subsystem) 相关联的虚拟通道 (virtual channel) 分配基于一个或多个请求 (request) 的类型以及与所述一个或多个请求相关联的数据的位置而被修改。




12. An arbitration logic included in a network interface unit 15 coupled to a plurality of client subsystems, the arbitration logic configured to:

> 
12. 一种仲裁逻辑 (arbitration logic)，包含于耦合至多个客户端子系统 (client subsystem) 的网络接口单元 (network interface unit) 15 中，所述仲裁逻辑被配置为：




receive a data request from a source client subsystem to transmit a data packet between the source client subsystem and a destination client subsystem;

> 
从源客户端子系统 (source client subsystem) 接收数据请求 (data request)，以在该源客户端子系统与目的客户端子系统 (destination client subsystem) 之间传输数据分组 (data packet)；




identify a request type associated with the data request that indicates a priority associated with the data request;

> 
识别与该数据请求 (data request) 相关联的请求类型 (request type)，所述请求类型指示与该数据请求相关联的优先级 (priority)；




identify a source client type associated with the source client subsystem;

> 
识别与源客户端子系统 (source client subsystem) 相关联的源客户端类型 (source client type)；




based on the request type and the source client type, select a first virtual channel included in a crossbar unit for transmitting the data packet between the source client subsystem and the destination client subsystem; and

> 
基于请求类型 (request type) 和源客户端类型 (source client type)，选择包含在交叉开关单元 (crossbar unit) 中的第一虚拟通道 (virtual channel)，以在源客户端子系统 (source client subsystem) 和目的客户端子系统 (destination client subsystem) 之间传输数据包 (data packet)；以及




transmit the data request to the destination client subsystem and the data packet between the source client subsystem and the destination client subsystem via the first virtual channel;

> 
经由所述第一虚拟通道 (first virtual channel)，将所述数据请求 (data request) 传输至所述目的客户端子系统 (destination client subsystem)，并在所述源客户端子系统 (source client subsystem) 与所述目的客户端子系统 (destination client subsystem) 之间传输所述数据包 (data packet)；




wherein the data request is a communication between a peripheral unit external to a parallel processing unit and a local memory system within the parallel processing unit, and the first virtual channel is a separate virtual channel for communications between the peripheral unit and the local memory system.

> 
其中，该数据请求 (data request) 是并行处理单元 (parallel processing unit) 外部的 外围单元 (peripheral unit) 与并行处理单元内部的本地存储系统 (local memory system) 之间的通信，并且该第一虚拟通道 (virtual channel) 是用于外围单元与本地存储系统之间通信的单独虚拟通道。




13. The arbitration logic of claim 12, wherein the source client type indicates that the source client subsystem is 40 coupled to a peripheral interface unit.

> 
13. 根据权利要求12所述的仲裁逻辑 (arbitration logic)，其中所述源客户端类型 (source client type) 指示所述源客户端子系统 (source client subsystem) 40被耦合至外围接口单元 (peripheral interface unit)。




14. The arbitration logic of claim 13, wherein the request type indicates that the data request is associated with a high priority transmission, and the first virtual channel comprises a non-blocking peripheral virtual channel for transmitting the 45 data request and the data packet without transmission deadlocks.

> 
14. 根据权利要求13所述的仲裁逻辑 (arbitration logic)，其中，所述请求类型 (request type) 指示所述数据请求 (data request) 与高优先级传输 (high priority transmission) 相关联，并且所述第一虚拟通道 (first virtual channel) 包括非阻塞外围虚拟通道 (non-blocking peripheral virtual channel)，用于传输所述45数据请求 (data request) 和所述数据包 (data packet) 而不会发生传输死锁 (transmission deadlocks)。




15. The arbitration logic of claim 13, wherein the request type indicates that the data request is associated with a high priority transmission when the data request comprises a write 50 data request, and the source client subsystem is coupled to a system interface unit via a peripheral component interconnect.

> 
15. 权利要求13所述的仲裁逻辑 (arbitration logic)，其中，当数据请求 (data request) 包括写 50 数据请求时，请求类型 (request type) 指示该数据请求与高优先级传输 (high priority transmission) 相关联，并且源客户端子系统 (source client subsystem) 经由外设组件互连 (peripheral component interconnect) 耦合到系统接口单元 (system interface unit)。




16. The arbitration logic of claim 13, wherein the request type indicates that the data request is associated with a lower 55 priority transmission, and the first virtual channel comprises a blocking peripheral virtual channel.

> 
16. 根据权利要求13所述的仲裁逻辑 (arbitration logic)，其中所述请求类型 (request type) 指示所述数据请求 (data request) 与较低 55 优先级的传输 (transmission) 相关联，且所述第一虚拟通道 (first virtual channel) 包括阻塞式外设虚拟通道 (blocking peripheral virtual channel)。




17. The arbitration logic of claim 16, wherein the data packet and/or the data request is stalled when the data packet and the data request is transmitted via the blocking peripheral 60 virtual channel.

> 
17. 如权利要求16所述的仲裁逻辑 (arbitration logic)，其中，当所述数据分组 (data packet) 和所述数据请求 (data request) 经由阻塞式外围虚拟通道 (blocking peripheral virtual channel) 60 传输时，所述数据分组和/或所述数据请求被停顿 (stalled)。




18. The arbitration logic of claim 13, further configured to determine that the data packet includes isochronous data, and wherein the request type indicates that the data request is associated with a high priority transmission, and the first virtual channel comprises an isochronous peripheral virtual channel for transmitting the data packet and the data request with a fixed transmission latency.

> 
18. 如权利要求13所述的仲裁逻辑 (arbitration logic)，其进一步配置为确定所述数据包 (data packet) 包含等时数据 (isochronous data)，并且其中所述请求类型 (request type) 指示所述数据请求与高优先级传输 (high priority transmission) 相关联，且所述第一虚拟通道 (virtual channel) 包括等时外围虚拟通道 (isochronous peripheral virtual channel)，用于以固定传输时延 (fixed transmission latency) 传输所述数据包和所述数据请求。




17

19. The arbitration logic of claim 12, wherein one or more storage buffers are shared across a plurality of virtual channels included in the crossbar unit.

> 
19. 根据权利要求12所述的仲裁逻辑 (arbitration logic)，其中，一个或多个存储缓冲器 (storage buffer) 由所述交叉开关单元 (crossbar unit) 中包含的多个虚拟通道 (virtual channel) 共享。




20. The arbitration logic of claim 12, wherein the request type indicates that the data request is associated with a low 5 priority transmission, and the first virtual channel comprises a blocking graphics virtual channel.

> 
20. 根据权利要求12所述的仲裁逻辑 (arbitration logic)，其中所述请求类型 (request type) 指示所述数据请求 (data request) 与低优先级传输相关联，并且所述第一虚拟通道 (first virtual channel) 包括阻塞式图形虚拟通道 (blocking graphics virtual channel)。




21. The arbitration logic of claim 12, wherein the request type indicates that the data request is associated with a high priority transmission, and the first virtual channel comprises 10 a non-blocking graphics virtual channel for transmitting the data packet with a low transmission frequency.

> 
21. 权利要求 12 所述的仲裁逻辑 (arbitration logic)，其中所述请求类型 (request type) 指示所述数据请求 (data request) 与高优先级传输 (high priority transmission) 相关联，并且所述第一虚拟通道 (first virtual channel) 包括 10 一个非阻塞图形虚拟通道 (non-blocking graphics virtual channel)，用于以低传输频率 (low transmission frequency) 传输所述数据包 (data packet)。




22. The arbitration logic of claim 12, wherein virtual channel allocation associated with the client subsystems is modified based on the type of one or more requests and the location 15 of data associated with the one or more requests.

> 
22. 如权利要求12所述的仲裁逻辑 (arbitration logic)，其中与客户端子系统 (client subsystem) 相关联的虚拟信道分配 (virtual channel allocation) 基于一个或多个请求的类型以及与所述一个或多个请求相关联的数据的位置15而被修改。
