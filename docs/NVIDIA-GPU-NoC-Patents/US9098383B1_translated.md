(12) United States Patent Treichler et al.

> 
(12) 美国专利 Treichler 等人




(10) Patent No.: (45) Date of Patent: Aug. 4, 2015

> 
(10) 专利号：(45) 专利授权日期：2015年8月4日




## US 9,098,383 B1 Aug. 4, 2015

(54) CONSOLIDATED CROSSBAR THAT SUPPORTS A MULTITUDE OF TRAFFIC TYPES

> 
（54）支持多种业务类型 (traffic types) 的统一交叉开关 (consolidated crossbar)




(75) Inventors: Sean J. Treichler, Sunnnyvale, CA (US); Dane T. Mrazek, Redwood City, CA (US); Yin Fung (David) Tang, Sunnyvale, CA (US); David B. Glasco, Austin, TX (US); Colyn Scott Case, Hyde Park, VT (US); Emmett M. Kilgariff, San Jose, CA (US)

> 
(75) 发明人：Sean J. Treichler，加利福尼亚州桑尼维尔（美国）；Dane T. Mrazek，加利福尼亚州雷德伍德城（美国）；Yin Fung (David) Tang，加利福尼亚州桑尼维尔（美国）；David B. Glasco，得克萨斯州奥斯汀（美国）；Colyn Scott Case，佛蒙特州海德帕克（美国）；Emmett M. Kilgariff，加利福尼亚州圣何塞（美国）




(73) Assignee: NVIDIA CORPORATION, Santa

> 
(73) 受让人 (Assignee)：NVIDIA CORPORATION，Santa




Clara, CA (US)

(*) Notice: Subject to any disclaimer, the term of this patent is extended or adjusted under 35 U.S.C. 154(b) by 371 days.

> 
(*) 注意：根据35 U.S.C. 154(b)，本专利的期限被延长或调整达371天，因此，任何免责声明均不影响本专利的期限。




(21) Appl. No.: 12/792,684

(22) Filed: Jun. 2, 2010

Related U.S. Application Data

(60) Provisional application No. 61/245,177, filed on Sep. 23, 2009.

> 
(60) 临时申请 (provisional application) 第 61/245,177 号，申请日为 2009 年 9 月 23 日。




(51) Int. Cl.

G06F 13/00 (2006.01)

H04J 3/14 (2006.01)

G06F 5/00 (2006.01)

H04L 12/26 (2006.01)

H04J 3/16 (2006.01)

H04J 3/22 (2006.01)

H04L 12/54 (2013.01)

(52) U.S. Cl.

CPC G06F 13/00 (2013.01); G06F 5/00 (2013.01); H04J 3/14 (2013.01); H04J 3/16 (2013.01); H04J 3/22 (2013.01); H04L 12/54 (2013.01)

> 
合作专利分类 (CPC) G06F 13/00 (2013.01)；G06F 5/00 (2013.01)；H04J 3/14 (2013.01)；H04J 3/16 (2013.01)；H04J 3/22 (2013.01)；H04L 12/54 (2013.01)




(58) Field of Classification Search

> 
(58) 分类检索领域




CPC .............. H04J 3/16; H04J 3/22; H04L 12/56; H04L 12/54; G06F 5/00; G06F 13/00

> 
CPC .............. H04J 3/16；H04J 3/22；H04L 12/56；H04L 12/54；G06F 5/00；G06F 13/00




USPC ......... 370/252, 412, 413, 414, 417, 419, 429, 370/465, 468, 543; 710/52, 58, 60, 317

> 
美国专利分类 (USPC) ......... 370/252, 412, 413, 414, 417, 419, 429, 370/465, 468, 543；710/52, 58, 60, 317




See application file for complete search history.

> 
参见申请文件以获取完整的检索历史。




(56) References Cited

U.S. PATENT DOCUMENTS

5,287,359 A * 2/1994 Engelse 370/503

> 
5,287,359 A * 2/1994 Engelse 370/503




5,799,305 A * 8/1998 Bortvedt et al. 1/1

> 
5,799,305 A * 1998年8月 Bortvedt 等人 1/1




6,067,301 A * 5/2000 Aatresh ...... 370/418

> 
6,067,301 A * 2000年5月 Aatresh ...... 370/418




6,104,700 A * 8/2000 Haddock et al 370/235

> 
6,104,700 A * 8/2000 Haddock 等人 370/235




6,122,711 A * 9/2000 Mackenthun et al. 711/135

> 
6,122,711 A * 2000年9月 Mackenthun 等人 711/135




6,570,876 B1 * 5/2003 Aimoto 370/389

> 
6,570,876 B1 * 2003年5月 艾莫托 (Aimoto) 370/389




6,728,258 B1* 4/2004 Okada et al. 370/463

> 
6,728,258 B1* 2004年4月 Okada等人 370/463




6,876,626 B1* 4/2005 Onoe et al. 370/229

> 
6,876,626 B1* 2005年4月 Onoe 等人 370/229




6,950,396 B2* 9/2005 Assa et al. 370/230.1

> 
6,950,396 B2* 9/2005 Assa 等人 370/230.1




7,127,484 B2* 10/2006 Kambara et al 709/201

> 
7,127,484 B2* 2006年10月 Kambara等人 709/201




7,200,699 B2 * 4/2007 Bose et al. 710/120

> 
7,200,699 B2 * 2007年4月 Bose 等人 710/120




7,212,525 B2 * 5/2007 Moriwaki et al.

> 
7,212,525 B2 * 2007年5月 莫里瓦基等人 (Moriwaki et al.)




(Continued)

Primary Examiner - Thomas J Cleary

> 
主审查员 (Primary Examiner) - Thomas J Cleary




Assistant Examiner - Christopher A Daley

> 
助理审查员 (Assistant Examiner) - Christopher A Daley




(74) Attorney, Agent, or Firm - Artegis Law Group, LLP

> 
(74) 代理人、代理机构或律师事务所 (Attorney, Agent, or Firm) - Artegis Law Group, LLP




## (57) ABSTRACT

One embodiment of the present invention sets forth a crossbar unit that is coupled to a plurality of client subsystems. The crossbar unit is configured to transmit data packets between the client subsystems and includes a high-bandwidth channel and a narrow-bandwidth channel. The high-bandwidth channel is used for transmitting large data packets, while the narrow-bandwidth is used for transmitting smaller data packets. The transmission of data packets may be prioritized based on the source and destination clients as well as the type of data being transmitted. Further, the crossbar unit includes a buffer mechanism for buffering data packets received from source clients until those data packets can be received by the destination clients.

> 
本发明的一个实施例阐述了一种耦合到多个客户端子系统 (client subsystem) 的交叉开关单元 (crossbar unit)。该交叉开关单元被配置为在客户端子系统之间传输数据包 (data packet)，并且包括高带宽通道 (high-bandwidth channel) 和窄带宽通道 (narrow-bandwidth channel)。高带宽通道用于传输大数据包，而窄带宽通道用于传输较小的数据包。数据包的传输可以基于源客户端和目的客户端以及所传输数据的类型来确定优先级。此外，该交叉开关单元包括缓冲机制 (buffer mechanism)，用于缓冲从源客户端接收的数据包，直到这些数据包能够被目的客户端接收。




18 Claims, 9 Drawing Sheets

![0_701_1624_385_580_0.jpg](images/US9098383B1/0_701_1624_385_580_0.jpg)

US 9,098,383 B1

Page 2

(56) References Cited

### U.S. PATENT DOCUMENTS

7,352,761 B2 * 4/2008 Lodha et al. 370/412

> 
7,352,761 B2 * 2008年4月 Lodha 等人 370/412




7,489,701 B2 * 2/2009 Lodha 370/412

> 
7,489,701 B2 * 2/2009 Lodha 370/412




7,602,783 B2 * 10/2009 Aimoto 370/392

> 
7,602,783 B2 * 2009年10月 Aimoto 370/392




7,603,137 B1 * 10/2009 Elliott 455/552.1

> 
7,603,137 B1 * 2009-10 Elliott 455/552.1




7,672,324 B2* 3/2010 Yazaki et al. 370/412

> 
7,672,324 B2* 2010年3月 Yazaki 等人 370/412




7,701,856 B2* 4/2010 Marcondes et al. 370/235

> 
7,701,856 B2* 4/2010 Marcondes 等人 370/235




7,783,798 B1* 8/2010 Misra et al. 710/60

> 
7,783,798 B1* 2010年8月 Misra 等人 710/60




7,822,888 B2* 10/2010 Saito et al. 710/38

> 
7,822,888 B2* 2010年10月 斋藤 (Saito) 等人 710/38




7,870,291 B1* 1/2011 Lacroute et al. 709/240

> 
7,870,291 B1*，2011年1月，Lacroute 等人，709/240




7,920,573 B2* 4/2011 Suetsugu et al. 370/395.42

> 
7,920,573 B2* 4/2011 Suetsugu 等人 370/395.42




8,065,465 B1* 11/2011 Mrazek et al. 710/317

> 
8,065,465 B1* 2011年11月 Mrazek 等人 710/317




2008/0301708 A1* 12/2008 Hamilton 719/314

> 
2008/0301708 A1* 12/2008 Hamilton 719/314




2009/0119481 A1* 5/2009 Vishkin 712/29

> 
2009/0119481 A1* 5/2009 Vishkin 712/29




* cited by examiner

![2_238_168_1310_1900_0.jpg](images/US9098383B1/2_238_168_1310_1900_0.jpg)

Figure 1

Aug. 4, 2015

![3_239_241_1290_1865_0.jpg](images/US9098383B1/3_239_241_1290_1865_0.jpg)

Figure 2

U.S. Patent Aug. 4, 2015 Sheet 3 of 9

> 
美国专利 2015年8月4日 图纸第3页（共9页）




![4_255_288_1290_1487_0.jpg](images/US9098383B1/4_255_288_1290_1487_0.jpg)

U.S. Patent

![5_368_141_1133_1605_0.jpg](images/US9098383B1/5_368_141_1133_1605_0.jpg)

![6_277_158_1247_1885_0.jpg](images/US9098383B1/6_277_158_1247_1885_0.jpg)

Figure 3C

![7_262_150_1277_1801_0.jpg](images/US9098383B1/7_262_150_1277_1801_0.jpg)

Figure 4

U.S. Patent Aug. 4, 2015 Sheet 7 of 9

> 
美国专利 2015年8月4日 第7页（共9页）




![8_272_508_1265_1212_0.jpg](images/US9098383B1/8_272_508_1265_1212_0.jpg)

![9_249_130_1272_1439_0.jpg](images/US9098383B1/9_249_130_1272_1439_0.jpg)

GPCs 208 and Partition Units 215

> 
通用处理集群 (GPC) 208 和分区单元 (Partition Unit) 215




Figure 6

![10_255_208_1289_1738_0.jpg](images/US9098383B1/10_255_208_1289_1738_0.jpg)

Figure 7

US 9,098,383 B1

## 1 CONSOLIDATED CROSSBAR THAT SUPPORTS A MULTITUDE OF TRAFFIC TYPES

## CROSS-REFERENCE TO RELATED APPLICATIONS

This application claims benefit of the United States provisional patent application titled, "Consolidated Crossbar that Supports a Multitude of Traffic Types," filed on Sep. 23, 2009 and having Ser. No. 61/245,177.

> 
本申请主张下述美国临时专利申请 (provisional patent application) 的权益：该申请题为《支持多种流量类型的整合交叉开关 (Consolidated Crossbar that Supports a Multitude of Traffic Types)》，于2009年9月23日提交，序列号 (Ser. No.) 为61/245,177。




## BACKGROUND OF THE INVENTION

1. Field of the Invention

The present invention relates generally to the field of data transmission and, more specifically, to a consolidated crossbar that supports a multitude of traffic types.

> 
本发明总体涉及数据传输领域，更具体而言，涉及一种支持多种流量类型 (traffic types) 的统一交叉开关 (consolidated crossbar)。




2. Description of the Related Art

> 
2. 相关技术描述




A graphics processing unit (GPU) is a specialized processor that is configured to efficiently process complex graphics and other numerical computations. Each GPU has several on-chip hardware components, such as memory caches and logic operations units, configured to efficiently perform the graphics and numerical computations.

> 
图形处理单元 (graphics processing unit, GPU) 是一种专用处理器，被配置为高效地处理复杂图形和其他数值计算。每个 GPU 具有若干片上硬件组件 (on-chip hardware component)，例如存储缓存 (memory cache) 和逻辑操作单元 (logic operations unit)，它们被配置为高效地执行图形和数值计算。




In a typical GPU, hardware components communicate with one another over dedicated channels. For example, the texture units within the GPU communicate with the memory controller via a dedicated channel, and raster operations units communicate with the memory controller via a different dedicated channel. Each of these dedicated channels is designed to service the peak bandwidth requirements of the particular hardware component.

> 
在典型的图形处理单元 (GPU) 中，硬件组件通过专用通道彼此通信。例如，GPU 内部的纹理单元 (texture units) 通过一条专用通道与内存控制器通信，而光栅操作单元 (ROP) 则通过另一条专用通道与内存控制器通信。这些专用通道中的每一条都被设计用于满足特定硬件组件的峰值带宽需求。




One drawback to a GPU architecture having dedicated channels between the different hardware components is that often times only one of the channels is active, while the others remain idle, thus wasting available bandwidth. Another drawback to such a GPU architecture is that a large area of die-space is needed to implement the dedicated channels, thus increasing production costs and reducing efficiency.

> 
在图形处理单元 (GPU) 架构中，不同硬件组件之间设有专用通道 (dedicated channel) 的一个缺点是，通常只有其中一条通道处于活动状态，而其他通道则保持空闲，从而浪费了可用带宽 (bandwidth)。此类 GPU 架构的另一个缺点是，实现这些专用通道需要占用大面积的管芯空间 (die-space)，从而增加了生产成本并降低了效率。




As the foregoing illustrates, what is needed in the art is a GPU architecture where different on-chip hardware components communicate over non-dedicated channels.

> 
如前述内容所示，本领域所需要的是这样一种 GPU（图形处理单元）架构，其中不同的片上硬件组件通过非专用通道（non-dedicated channel）进行通信。




## SUMMARY OF THE INVENTION

One embodiment of the present invention sets forth a method for transmitting data packets between a plurality of 5 client subsystems. The method comprises the steps of receiving a plurality of higher-bandwidth data packets and a plurality of lower-bandwidth data packets from the plurality of client subsystems, wherein each higher-bandwidth data packet and each lower-bandwidth data packet is associated 5 with a source client subsystem, one or more destination client subsystems and a data type, storing the plurality of higher-bandwidth data packets and the plurality of lower-bandwidth data packets in memory buffers, at each clock cycle, optionally selecting a first higher-bandwidth data packet for transmission to the one or more destination client subsystems associated with the first higher-bandwidth data packet based on one or more pre-determined conditions, and, at each clock cycle, optionally selecting a first lower-bandwidth data packet for transmission to the one or more destination client subsystems associated with the first lower-bandwidth based on the one or more pre-determined conditions.

> 
本发明的一个实施例阐述了一种用于在多个客户端子系统 (client subsystem) 之间传输数据包 (data packet) 的方法。该方法包括以下步骤：从所述多个客户端子系统接收多个高带宽数据包 (higher-bandwidth data packet) 和多个低带宽数据包 (lower-bandwidth data packet)，其中每个高带宽数据包和每个低带宽数据包均与源客户端子系统 (source client subsystem)、一个或多个目的客户端子系统 (destination client subsystem) 以及数据类型 (data type) 相关联；将所述多个高带宽数据包和所述多个低带宽数据包存储在存储器缓冲区 (memory buffer) 中；在每个时钟周期 (clock cycle)，基于一个或多个预定条件 (pre-determined condition)，可选地选择第一高带宽数据包以传输至与所述第一高带宽数据包相关联的所述一个或多个目的客户端子系统；以及在每个时钟周期，基于所述一个或多个预定条件，可选地选择第一低带宽数据包以传输至与所述第一低带宽数据包相关联的所述一个或多个目的客户端子系统。




2

One advantage of the techniques described herein is that the same crossbar is used to transmit data and commands associated with different components and the available bandwidth is used maximally.

> 
本文所述技术的一个优势在于，同一个交叉开关 (crossbar) 用于传输与不同组件相关联的数据和命令，并且可用带宽 (bandwidth) 得到最大化利用。




5

## BRIEF DESCRIPTION OF THE DRAWINGS

So that the manner in which the above recited features of the present invention can be understood in detail, a more particular description of the invention, briefly summarized above, may be had by reference to embodiments, some of which are illustrated in the appended drawings. It is to be noted, however, that the appended drawings illustrate only typical embodiments of this invention and are therefore not to be considered limiting of its scope, for the invention may admit to other equally effective embodiments.

> 
为了能够详细理解本发明的上述特征 (features)，可以通过参考实施例 (embodiments) 来获得对上文简要概述的本发明的更具体描述，其中一些实施例在附图 (appended drawings) 中示出。然而应当注意，附图仅示出本发明的典型实施例，因此不应视为限制本发明的范围，因为本发明可以允许其他同等有效的实施例。




FIG. 1 is a block diagram illustrating a computer system configured to implement one or more aspects of the present invention;

> 
图1是示出被配置为实现本发明的一个或多个方面的计算机系统 (computer system) 的框图 (block diagram)；




FIG. 2 is a block diagram of a parallel processing subsystem for the computer system of FIG. 1, according to one embodiment of the present invention;

> 
图2是本发明一个实施例的、用于图1所示计算机系统的并行处理子系统 (parallel processing subsystem) 的框图 (block diagram)；




FIG. 3A is a block diagram of a GPC within one of the PPUs of FIG. 2, according to one embodiment of the present invention;

> 
图3A是根据本发明一个实施例的图2中PPU之一的GPC的框图；




FIG. 3B is a block diagram of a partition unit within one of the PPUs of FIG. 2, according to one embodiment of the present invention;

> 
图3B是根据本发明的一个实施例的、图2中的PPU (并行处理单元)之一内的分区单元 (partition unit) 的框图；




FIG. 3C is a block diagram of a portion of the SPM of FIG. 30 3A, according to one embodiment of the present invention;

> 
图3C是根据本发明一个实施例的、图30 3A中流多处理器 (SPM) 的一部分的框图 (block diagram)；




FIG. 4 illustrates a unified crossbar unit that connects the different components within the parallel processing unit of FIG. 2, according to one embodiment of the present invention;

> 
图4示出了根据本发明的一个实施例的统一交叉开关单元 (unified crossbar unit)，其连接图2的并行处理单元 (parallel processing unit) 内的不同组件；




FIG. 5 is a detailed block diagram of the graphics network interface of FIG. 4, according to one embodiment of the present invention;

> 
图5是根据本发明一个实施例的图4的图形网络接口 (graphics network interface) 的详细框图；




FIG. 6 is a detailed block diagram of a unified crossbar unit slice within the unified crossbar unit of FIG. 4, according to one embodiment of the invention; and

> 
图6是根据本发明的一个实施例、图4的统一交叉开关单元 (unified crossbar unit) 内的统一交叉开关单元切片 (unified crossbar unit slice) 的详细框图；以及




FIG. 7 is a flow diagram of method steps for selecting a data packet from a data buffer and a command packet from a command buffer for transmission to a destination unit, according to one embodiment of the present invention.

> 
图7是根据本发明一个实施例的、用于从数据缓冲区中选择数据包以及从命令缓冲区中选择命令包以向目标单元传输的方法步骤流程图。




45

## DETAILED DESCRIPTION

In the following description, numerous specific details are set forth to provide a more thorough understanding of the present invention. However, it will be apparent to one of skill in the art that the present invention may be practiced without one or more of these specific details. In other instances, wellknown features have not been described in order to avoid obscuring the present invention.

> 
在本说明书中，阐述了大量具体细节，以提供对本发明的更透彻理解。然而，对于本领域技术人员而言显而易见的是，可以在不采用这些具体细节中的一个或多个的情况下实践本发明。在其他情况下，为避免使本发明变得模糊，未对众所周知的特征进行描述。




## System Overview

FIG. 1 is a block diagram illustrating a computer system 100 configured to implement one or more aspects of the 50 present invention. Computer system 100 includes a central processing unit (CPU) 102 and a system memory 104 communicating via an interconnection path that may include a memory bridge 105. Memory bridge 105, which may be, e.g., a Northbridge chip, is connected via a bus or other commu- 55 nication path 106 (e.g., a HyperTransport link) to an I/O (input/output) bridge 107. I/O bridge 107, which may be, e.g., a Southbridge chip, receives user input from one or more user

> 
图1是示出计算机系统100的框图，该计算机系统100被配置为实现本发明的一个或多个方面。计算机系统100包括中央处理单元（CPU）102和系统存储器 (system memory) 104，它们经由可包括内存桥 (memory bridge) 105的互连路径 (interconnection path) 进行通信。内存桥105（其例如可以是北桥芯片 (Northbridge chip)）经由总线 (bus) 或其他通信路径 (communication path) 106（例如HyperTransport链路 (HyperTransport link)）连接到I/O（输入/输出）桥107。I/O桥107（其例如可以是南桥芯片 (Southbridge chip)）从一个或多个用户接收用户输入 (user input)




US 9,098,383 B1

3 4 input devices 108 (e.g., keyboard, mouse) and forwards the input to CPU 102 via path 106 and memory bridge 105. A parallel processing subsystem 112 is coupled to memory bridge 105 via a bus or other communication path 113 (e.g., a PCI Express, Accelerated Graphics Port, or HyperTransport link); in one embodiment parallel processing subsystem 112 is a graphics subsystem that delivers pixels to a display device 110 (e.g., a conventional CRT or LCD based monitor). A system disk 114 is also connected to I/O bridge 107. A switch 116 provides connections between I/O bridge 107 and other components such as a network adapter 118 and various add-in cards 120 and 121. Other components (not explicitly shown), including USB or other port connections, CD drives, DVD drives, film recording devices, and the like, may also be connected to I/O bridge 107. Communication paths interconnecting the various components in FIG. 1 may be implemented using any suitable protocols, such as PCI (Peripheral Component Interconnect), PCI-Express, AGP (Accelerated Graphics Port), HyperTransport, or any other bus or point-to-point communication protocol(s), and connections between different devices may use different protocols as is known in the art.

> 
3 4 输入设备 (input devices) 108（例如键盘、鼠标）并经由路径 106 和内存桥 (memory bridge) 105 将输入转发至 CPU 102。并行处理子系统 (parallel processing subsystem) 112 经由总线或其他通信路径 113（例如 PCI Express、加速图形端口 (Accelerated Graphics Port) 或 HyperTransport 链路）耦合至内存桥 105；在一个实施例中，并行处理子系统 112 是向显示设备 (display device) 110（例如常规 CRT 或基于 LCD 的显示器）提供像素的图形子系统 (graphics subsystem)。系统盘 (system disk) 114 也连接至 I/O 桥 (I/O bridge) 107。交换机 (switch) 116 提供 I/O 桥 107 与其他组件（例如网络适配器 (network adapter) 118 以及各种扩展卡 (add-in cards) 120 和 121）之间的连接。其他组件（未明确示出），包括 USB 或其他端口连接、CD 驱动器、DVD 驱动器、胶片记录设备等，也可连接至 I/O 桥 107。图 1 中互连各个组件的通信路径可采用任何合适的协议实现，例如 PCI（外围组件互连 (Peripheral Component Interconnect)）、PCI-Express、AGP（加速图形端口 (Accelerated Graphics Port)）、HyperTransport 或任何其他总线或点对点通信协议，并且不同设备之间的连接可如本领域已知的那样使用不同的协议。




In one embodiment, the parallel processing subsystem 112 incorporates circuitry optimized for graphics and video processing, including, for example, video output circuitry, and constitutes a graphics processing unit (GPU). In another embodiment, the parallel processing subsystem 112 incorporates circuitry optimized for general purpose processing, while preserving the underlying computational architecture, described in greater detail herein. In yet another embodiment, the parallel processing subsystem 112 may be integrated with one or more other system elements, such as the memory bridge 105, CPU 102, and I/O bridge 107 to form a system on chip (SoC).

> 
在一个实施例中，并行处理子系统 (parallel processing subsystem) 112 包含针对图形和视频处理优化的电路，例如包括视频输出电路，并构成图形处理单元 (GPU)。在另一个实施例中，并行处理子系统 112 包含针对通用处理优化的电路，同时保留底层计算架构，该架构在本文中更详细地描述。在又一个实施例中，并行处理子系统 112 可以与其他一个或多个系统元件（例如存储器桥 (memory bridge) 105、CPU 102 以及 I/O 桥 (I/O bridge) 107）集成，以形成片上系统 (SoC)。




It will be appreciated that the system shown herein is illustrative and that variations and modifications are possible. The connection topology, including the number and arrangement of bridges, the number of CPUs 102, and the number of parallel processing subsystems 112, may be modified as desired. For instance, in some embodiments, system memory 104 is connected to CPU 102 directly rather than through a bridge, and other devices communicate with system memory 104 via memory bridge 105 and CPU 102. In other alternative topologies, parallel processing subsystem 112 is connected to I/O bridge 107 or directly to CPU 102, rather than to memory bridge 105. In still other embodiments, I/O bridge 107 and memory bridge 105 might be integrated into a single chip. Large embodiments may include two or more CPUs 102 and two or more parallel processing systems 112. The particular components shown herein are optional; for instance, any number of add-in cards or peripheral devices might be supported. In some embodiments, switch 116 is eliminated, and network adapter 118 and add-in cards 120, 121 connect directly to I/O bridge 107.

> 
应当理解，本文所示的系统是说明性的，并且可以进行变化和修改。连接拓扑，包括桥的数量和布置、CPU 102 的数量以及并行处理子系统 (parallel processing subsystem) 112 的数量，可以根据需要进行修改。例如，在一些实施例中，系统存储器 104 直接连接到 CPU 102，而不是通过桥连接，并且其他设备经由存储器桥 105 和 CPU 102 与系统存储器 104 通信。在其他替代拓扑中，并行处理子系统 112 连接到 I/O 桥 107 或直接连接到 CPU 102，而不是连接到存储器桥 105。在又一些实施例中，I/O 桥 107 和存储器桥 105 可以集成到单个芯片中。大型实施例可以包括两个或更多个 CPU 102 以及两个或更多个并行处理系统 112。本文所示的特定组件是可选的；例如，可以支持任意数量的附加卡 (add-in card) 或外围设备 (peripheral device)。在一些实施例中，省略交换机 116，并且网络适配器 118 和附加卡 120、121 直接连接到 I/O 桥 107。




FIG. 2 illustrates a parallel processing subsystem 112, according to one embodiment of the present invention. As shown, parallel processing subsystem 112 includes one or more parallel processing units (PPUs) 202, each of which is coupled to a local parallel processing (PP) memory 204. In general, a parallel processing subsystem includes a number U of PPUs, where $U \geq 1$ . (Herein, multiple instances of like objects are denoted with reference numbers identifying the object and parenthetical numbers identifying the instance where needed.) PPUs 202 and parallel processing memories 204 may be implemented using one or more integrated circuit devices, such as programmable processors, application specific integrated circuits (ASICs), or memory devices, or in any other technically feasible fashion.

> 
图2示出了根据本发明一个实施例的并行处理子系统 (parallel processing subsystem) 112。如图所示，并行处理子系统112包括一个或多个并行处理单元 (parallel processing unit, PPU) 202，其中每个并行处理单元耦合到本地并行处理存储器 (parallel processing memory, PP) 204。一般而言，并行处理子系统包括数量为U的PPU，其中 $U \geq 1$。（在本文中，相同对象的多个实例由标识该对象的附图标记以及视需要标识该实例的括号内数字来表示。）PPU 202和并行处理存储器204可以使用一个或多个集成电路设备来实现，诸如可编程处理器、专用集成电路 (application specific integrated circuit, ASIC) 或存储设备，或者以任何其他技术上可行的方式来实现。




Referring again to FIG. 1, in some embodiments, some or all of PPUs 202 in parallel processing subsystem 112 are graphics processors with rendering pipelines that can be configured to perform various tasks related to generating pixel data from graphics data supplied by CPU 102 and/or system memory 104 via memory bridge 105 and bus 113, interacting with local parallel processing memory 204 (which can be 0 used as graphics memory including, e.g., a conventional frame buffer) to store and update pixel data, delivering pixel data to display device 110, and the like. In some embodiments, parallel processing subsystem 112 may include one or more PPUs 202 that operate as graphics processors and one or 15 more other PPUs 202 that are used for general-purpose computations. The PPUs may be identical or different, and each PPU may have its own dedicated parallel processing memory device(s) or no dedicated parallel processing memory device (s). One or more PPUs 202 may output data to display device 20110 or each PPU 202 may output data to one or more display devices 110.

> 
再次参考图1 (FIG. 1)，在一些实施例中，并行处理子系统 (parallel processing subsystem) 112 中的部分或全部 PPU 202 是图形处理器 (graphics processor)，其具有渲染管线 (rendering pipeline)，该渲染管线可被配置为执行与以下各项相关的各种任务：根据由 CPU 102 和/或系统存储器 (system memory) 104 经由存储桥 (memory bridge) 105 和总线 (bus) 113 提供的图形数据生成像素数据，与本地并行处理存储器 (parallel processing memory) 204（其可被0用作图形存储器 (graphics memory)，例如包括传统帧缓冲器 (frame buffer)）交互以存储和更新像素数据，将像素数据递送至显示设备 (display device) 110，等等。在一些实施例中，并行处理子系统 112 可包括一个或多个作为图形处理器运行的 PPU 202，以及一个或15多个用于通用计算 (general-purpose computation) 的其他 PPU 202。这些 PPU 可以相同或不同，并且每个 PPU 可具有其自己的专用并行处理存储器件，或者不具有专用并行处理存储器件。一个或多个 PPU 202 可将数据输出至显示设备 20110，或者每个 PPU 202 可将数据输出至一个或多个显示设备 110。




In operation, CPU 102 is the master processor of computer system 100, controlling and coordinating operations of other system components. In particular, CPU 102 issues commands 25 that control the operation of PPUs 202. In some embodiments, CPU 102 writes a stream of commands for each PPU 202 to a pushbuffer (not explicitly shown in either FIG. 1 or FIG. 2) that may be located in system memory 104, parallel processing memory 204, or another storage location accessible to both CPU 102 and PPU 202. PPU 202 reads the command stream from the pushbuffer and then executes commands asynchronously relative to the operation of CPU 102.

> 
在操作中，CPU 102 是计算机系统 100 的主处理器 (master processor)，用于控制和协调其他系统组件的操作。具体而言，CPU 102 发出命令 25 以控制 PPU 202 的操作。在一些实施例中，CPU 102 将针对每个 PPU 202 的命令流写入推送缓冲区 (pushbuffer)（在图 1 和图 2 中均未明确示出），该推送缓冲区可位于系统内存 (system memory) 104、并行处理存储器 (parallel processing memory) 204，或 CPU 102 与 PPU 202 均可访问的其他存储位置中。PPU 202 从推送缓冲区读取命令流 (command stream)，然后相对于 CPU 102 的操作异步执行这些命令。




Referring back now to FIG. 2, each PPU 202 includes an I/O (input/output) unit 205 that communicates with the rest of 35 computer system 100 via communication path 113, which connects to memory bridge 105 (or, in one alternative embodiment, directly to CPU 102). The connection of PPU 202 to the rest of computer system 100 may also be varied. In some embodiments, parallel processing subsystem 112 is implemented as an add-in card that can be inserted into an expansion slot of computer system 100. In other embodiments, a PPU 202 can be integrated on a single chip with a bus bridge, such as memory bridge 105 or I/O bridge 107. In still other embodiments, some or all elements of PPU 202 may be 45 integrated on a single chip with CPU 102.

> 
现在返回参考图2，每个PPU 202包括一个I/O（输入/输出）单元205，该单元通过通信路径113与计算机系统100的其余部分进行通信，通信路径113连接到存储器桥105（或者，在另一个替代实施例中，直接连接到CPU 102）。PPU 202与计算机系统100其余部分的连接方式也可以有所变化。在一些实施例中，并行处理子系统112被实现为可以插入计算机系统100的扩展槽中的扩展卡。在其他实施例中，PPU 202可以与总线桥（例如存储器桥105或I/O桥107）集成在单个芯片上。在又一些实施例中，PPU 202的一些或所有元件可以与CPU 102集成在单个芯片上。




In one embodiment, communication path 113 is a PCI-EXPRESS link, in which dedicated lanes are allocated to each PPU 202, as is known in the art. Other communication paths may also be used. An I/O unit 205 generates packets (or other 50 signals) for transmission on communication path 113 and also receives all incoming packets (or other signals) from communication path 113, directing the incoming packets to appropriate components of PPU 202. For example, commands related to processing tasks may be directed to a host 55 interface 206, while commands related to memory operations (e.g., reading from or writing to parallel processing memory 204) may be directed to a memory crossbar unit 210. Host interface 206 reads each pushbuffer and outputs the work specified by the pushbuffer to a front end 212.

> 
在一个实施例中，通信路径 113 是 PCI-EXPRESS 链路，其中如本领域所公知的那样，为每个 PPU 202 分配专用通道。也可以使用其他通信路径。I/O 单元 205 生成用于在通信路径 113 上传输的分组 (packet)（或其他 50 信号），并且还接收来自通信路径 113 的所有传入分组 (packet)（或其他信号），将传入分组引导至 PPU 202 的适当组件。例如，与处理任务相关的命令可以被引导至主机 55 接口 206，而与存储器操作相关的命令（例如，从并行处理存储器 204 读取或向并行处理存储器 204 写入）可以被引导至存储器交叉开关单元 (memory crossbar unit) 210。主机接口 206 读取每个推送缓冲区 (pushbuffer)，并将该推送缓冲区所指定的工作输出至前端 (front end) 212。




Each PPU 202 advantageously implements a highly parallel processing architecture. As shown in detail, PPU 202(0) includes a processing cluster array 230 that includes a number $\mathrm{C}$ of general processing clusters (GPCs) 208, where $\mathrm{C} \geq 1$ . Each GPC 208 is capable of executing a large number (e.g., hundreds or thousands) of threads concurrently, where each thread is an instance of a program. In various applications, different GPCs 208 may be allocated for processing different

> 
每个并行处理单元 (parallel processing unit, PPU) 202 有利地实现了一种高度并行的处理架构。如图所示，PPU 202(0) 包括处理集群阵列 (processing cluster array) 230，该阵列包括数量为 $\mathrm{C}$ 的通用处理集群 (general processing cluster, GPC) 208，其中 $\mathrm{C} \geq 1$。每个 GPC 208 能够并发执行大量（例如数百或数千个）线程 (thread)，其中每个线程是一个程序的实例。在各种应用中，不同的 GPC 208 可被分配用于处理不同的




US 9,098,383 B1

5 6 types of programs or for performing different types of computations. For example, in a graphics application, a first set of GPCs 208 may be allocated to perform tessellation operations and to produce primitive topologies for patches, and a second set of GPCs 208 may be allocated to perform tessellation shading to evaluate patch parameters for the primitive topologies and to determine vertex positions and other per-vertex attributes. The allocation of GPCs 208 may vary dependent on the workload arising for each type of program or computation.

> 
5 6 种类型的程序或用于执行不同类型的计算。例如，在图形应用 (graphics application) 中，第一组通用处理集群 (GPC) 208 可被分配以执行曲面细分操作 (tessellation operations) 并为面片 (patches) 生成图元拓扑 (primitive topologies)，而第二组通用处理集群 (GPC) 208 可被分配以执行曲面细分着色 (tessellation shading)，以评估所述图元拓扑的面片参数 (patch parameters)，并确定顶点位置 (vertex positions) 和其他逐顶点属性 (per-vertex attributes)。通用处理集群 (GPC) 208 的分配可取决于每种程序或计算所产生的工作负载 (workload) 而变化。




GPCs 208 receive processing tasks to be executed via a work distribution unit 200, which receives commands defining processing tasks from front end unit 212. Processing tasks include indices of data to be processed, e.g., surface (patch) data, primitive data, vertex data, and/or pixel data, as well as state parameters and commands defining how the data is to be processed (e.g., what program is to be executed). Work distribution unit 200 may be configured to fetch the indices corresponding to the tasks, or work distribution unit 200 may receive the indices from front end 212. Front end 212 ensures that GPCs 208 are configured to a valid state before the processing specified by the pushbuffers is initiated.

> 
GPC 208 经由工作分配单元 (work distribution unit) 200 接收要执行的处理任务，该工作分配单元从前端单元 (front end unit) 212 接收定义处理任务的命令。处理任务包括要处理的数据的索引，例如表面（补丁）数据、图元数据、顶点数据和/或像素数据，以及定义如何处理该数据的状态参数和命令（例如要执行什么程序）。工作分配单元200可被配置为获取与任务对应的索引，或者工作分配单元200可从前端212接收所述索引。前端212确保GPC 208在由推送缓冲器 (pushbuffer) 指定的处理开始之前被配置到有效状态。




When PPU 202 is used for graphics processing, for example, the processing workload for each patch is divided into approximately equal sized tasks to enable distribution of the tessellation processing to multiple GPCs 208. A work distribution unit 200 may be configured to produce tasks at a frequency capable of providing tasks to multiple GPCs 208 for processing. By contrast, in conventional systems, processing is typically performed by a single processing engine, while the other processing engines remain idle, waiting for the single processing engine to complete its tasks before beginning their processing tasks. In some embodiments of the present invention, portions of GPCs 208 are configured to perform different types of processing. For example a first portion may be configured to perform vertex shading and topology generation, a second portion may be configured to perform tessellation and geometry shading, and a third portion may be configured to perform pixel shading in screen space to produce a rendered image. Intermediate data produced by GPCs 208 may be stored in buffers to allow the intermediate data to be transmitted between GPCs 208 for further processing.

> 
当PPU 202用于图形处理时，例如，每个补丁的处理工作被划分为大小大致相等的任务，以便将曲面细分处理分配到多个GPC 208。工作分配单元200可以被配置为以能够向多个GPC 208提供任务以供处理的频率产生任务。相比之下，在传统系统中，处理通常由单个处理引擎执行，而其他处理引擎保持空闲，等待单个处理引擎完成其任务后才开始其处理任务。在本发明的一些实施例中，GPC 208的部分被配置为执行不同类型的处理。例如，第一部分可以被配置为执行顶点着色和拓扑生成，第二部分可以被配置为执行曲面细分和几何着色，第三部分可以被配置为在屏幕空间中执行像素着色以产生渲染图像。由GPC 208产生的中间数据可以被存储在缓冲器中，以允许中间数据在GPC 208之间传输以进行进一步处理。




Memory interface 214 includes a number D of partition units 215 that are each directly coupled to a portion of parallel processing memory 204, where $\mathrm{D} \geq 1$ . As shown, the number of partition units 215 generally equals the number of DRAM 220. In other embodiments, the number of partition units 215 may not equal the number of memory devices. Persons skilled in the art will appreciate that DRAM 220 may be replaced with other suitable storage devices and can be of generally conventional design. A detailed description is therefore omitted. Render targets, such as frame buffers or texture maps may be stored across DRAMs 220, allowing partition units 215 to write portions of each render target in parallel to efficiently use the available bandwidth of parallel processing memory 204.

> 
内存接口 (memory interface) 214 包括 D 个分区单元 (partition unit) 215，每个分区单元直接耦合到并行处理存储器 (parallel processing memory) 204 的一部分，其中 $\mathrm{D} \geq 1$。如图所示，分区单元 215 的数量通常等于 DRAM 220 的数量。在其他实施例中，分区单元 215 的数量可以不等于存储器件的数量。本领域技术人员将理解，DRAM 220 可以用其他合适的存储设备替代，并且可以采用通常的常规设计。因此省略详细描述。渲染目标 (render target)，例如帧缓冲器 (frame buffer) 或纹理贴图 (texture map)，可以跨 DRAM 220 存储，从而允许分区单元 215 并行写入每个渲染目标的部分，以高效利用并行处理存储器 204 的可用带宽。




Any one of GPCs 208 may process data to be written to any of the DRAMs 220 within parallel processing memory 204. Crossbar unit 210 is configured to route the output of each GPC 208 to the input of any partition unit 215 or to another GPC 208 for further processing. GPCs 208 communicate with memory interface 214 through crossbar unit 210 to read from or write to various external memory devices. In one embodiment, crossbar unit 210 has a connection to memory interface 214 to communicate with I/O unit 205, as well as a connection to local parallel processing memory 204, thereby enabling the processing cores within the different GPCs 208 to communicate with system memory 104 or other memory that is not local to PPU 202. In the embodiment shown in FIG. 2, crossbar unit 210 is directly connected with I/O unit 205. Crossbar unit 210 may use virtual channels to separate traffic streams between the GPCs 208 and partition units 215.

> 
GPC 208 中的任何一个均可处理要被写入并行处理存储器 204 内的任何 DRAM 220 的数据。交叉开关单元 (crossbar unit) 210 被配置为将每个 GPC 208 的输出路由到任何分区单元 (partition unit) 215 的输入，或路由到另一个 GPC 208 以进行进一步处理。GPC 208 通过交叉开关单元 210 与存储器接口 214 通信，以从各种外部存储器设备读取或向其写入。在一个实施例中，交叉开关单元 210 具有与存储器接口 214 的连接以与 I/O 单元 205 通信，以及与本地的并行处理存储器 204 的连接，从而使不同 GPC 208 内的处理核心能够与系统存储器 104 或不是 PPU 202 本地的其他存储器通信。在图 2 所示的实施例中，交叉开关单元 210 与 I/O 单元 205 直接连接。交叉开关单元 210 可使用虚拟通道来分隔 GPC 208 与分区单元 215 之间的业务流。




Again, GPCs 208 can be programmed to execute processing tasks relating to a wide variety of applications, including but not limited to, linear and nonlinear data transforms, fil- 10 tering of video and/or audio data, modeling operations (e.g., applying laws of physics to determine position, velocity and other attributes of objects), image rendering operations (e.g., tessellation shader, vertex shader, geometry shader, and/or pixel shader programs), and so on. PPUs 202 may transfer 15 data from system memory 104 and/or local parallel processing memories 204 into internal (on-chip) memory, process the data, and write result data back to system memory 104 and/or local parallel processing memories 204, where such data can be accessed by other system components, including CPU 102 0 or another parallel processing subsystem 112.

> 
此外，GPC 208可被编程以执行与种类繁多的应用相关的处理任务，包括但不限于线性和非线性数据变换、视频和/或音频数据的滤- 10 波 (filtering)、建模操作（例如，应用物理定律以确定对象的位置、速度和其他属性）、图像渲染操作（例如，曲面细分着色器 (tessellation shader)、顶点着色器 (vertex shader)、几何着色器 (geometry shader) 和/或像素着色器 (pixel shader) 程序）等等。PPU 202可以将数据从系统内存 (system memory) 104和/或本地并行处理存储器 (local parallel processing memory) 204传送15到内部（片上）存储器 (internal (on-chip) memory)，处理该数据，并将结果数据写回系统内存104和/或本地并行处理存储器204，其中此类数据可被其他系统组件访问，包括CPU 102 0或另一个并行处理子系统 (parallel processing subsystem) 112。




A PPU 202 may be provided with any amount of local parallel processing memory 204, including no local memory, and may use local memory and system memory in any combination. For instance, a PPU 202 can be a graphics processor 25 in a unified memory architecture (UMA) embodiment. In such embodiments, little or no dedicated graphics (parallel processing) memory would be provided, and PPU 202 would use system memory exclusively or almost exclusively. In UMA embodiments, a PPU 202 may be integrated into a bridge chip or processor chip or provided as a discrete chip with a high-speed link (e.g., PCI-EXPRESS) connecting the PPU 202 to system memory via a bridge chip or other communication means.

> 
PPU 202 可被提供任意容量的本地并行处理存储器 (local parallel processing memory) 204，包括没有本地存储器的情况，并且可以任意组合使用本地存储器和系统存储器 (system memory)。例如，在统一内存架构 (unified memory architecture, UMA) 实施例中，PPU 202 可以是图形处理器 (graphics processor) 25。在此类实施例中，将提供很少或没有专用的图形（并行处理）存储器 (dedicated graphics (parallel processing) memory)，并且 PPU 202 将排他地或几乎排他地使用系统存储器。在 UMA 实施例中，PPU 202 可以被集成到桥接芯片 (bridge chip) 或处理器芯片中，或者被提供为分立芯片 (discrete chip)，其具有将 PPU 202 通过桥接芯片或其他通信手段连接到系统存储器的高速链路 (high-speed link)（例如，PCI-EXPRESS）。




As noted above, any number of PPUs 202 can be included in a parallel processing subsystem 112. For instance, multiple PPUs 202 can be provided on a single add-in card, or multiple add-in cards can be connected to communication path 113, or one or more of PPUs 202 can be integrated into a bridge chip. PPUs 202 in a multi-PPU system may be identical to or different from one another. For instance, different PPUs 202 might have different numbers of processing cores, different amounts of local parallel processing memory, and so on. Where multiple PPUs 202 are present, those PPUs may be operated in parallel to process data at a higher throughput than is possible with a single PPU 202. Systems incorporating one or more PPUs 202 may be implemented in a variety of configurations and form factors, including desktop, laptop, or handheld personal computers, servers, workstations, game consoles, embedded systems, and the like.

> 
如上所述，任何数量的PPU 202均可包含在并行处理子系统112中。例如，多个PPU 202可以设置在单个附加卡上，或者多个附加卡可以连接到通信路径113，或者PPU 202中的一个或多个可以集成到桥接芯片中。多PPU系统中的PPU 202可以彼此相同或不同。例如，不同的PPU 202可能具有不同数量的处理核心、不同量的本地并行处理存储器等。在存在多个PPU 202的情况下，那些PPU可以并行操作，以比单个PPU 202可能的更高吞吐量处理数据。包含一个或多个PPU 202的系统可以以各种配置和外形规格实现，包括台式机、笔记本电脑或手持个人计算机、服务器、工作站、游戏控制台、嵌入式系统等。




## Processing Cluster Array Overview

FIG. 3A is a block diagram of a GPC 208 within one of the PPUs 202 of FIG. 2, according to one embodiment of the present invention. Each GPC 208 may be configured to execute a large number of threads in parallel, where the term "thread" refers to an instance of a particular program executing on a particular set of input data. In some embodiments, single-instruction, multiple-data (SIMD) instruction issue techniques are used to support parallel execution of a large number of threads without providing multiple independent instruction units. In other embodiments, single-instruction, multiple-thread (SIMT) techniques are used to support parallel execution of a large number of generally synchronized ; threads, using a common instruction unit configured to issue instructions to a set of processing engines within each one of the GPCs 208. Unlike a SIMD execution regime, where all

> 
图3A是根据本发明一个实施例的、图2中PPU 202之一内的GPC 208的框图。每个GPC 208可以被配置为并行执行大量线程，其中术语“线程”(thread) 指的是在特定输入数据集上执行的特定程序的实例。在一些实施例中，使用单指令多数据 (SIMD) 指令发射技术来支持大量线程的并行执行，而无需提供多个独立的指令单元。在另一些实施例中，使用单指令多线程 (SIMT) 技术来支持大量通常同步的线程的并行执行，其使用公共指令单元，该公共指令单元被配置为向每个GPC 208内的一组处理引擎发射指令。与SIMD执行机制不同，在SIMD执行机制中所有




US 9,098,383 B1

8

7 processing engines typically execute identical instructions, SIMT execution allows different threads to more readily follow divergent execution paths through a given thread program. Persons skilled in the art will understand that a SIMD processing regime represents a functional subset of a SIMT processing regime.

> 
7 个处理引擎 (processing engines) 通常执行相同的指令，而单指令多线程 (SIMT) 执行允许不同线程更容易地沿着给定线程程序中的发散执行路径执行。本领域技术人员应理解，单指令多数据 (SIMD) 处理机制代表单指令多线程 (SIMT) 处理机制的功能子集。




Operation of GPC 208 is advantageously controlled via a pipeline manager 305 that distributes processing tasks to streaming multiprocessors (SPMs) 310. Pipeline manager 305 may also be configured to control a work distribution crossbar 330 by specifying destinations for processed data output by SPMs 310.

> 
GPC 208 的操作有利地通过管线管理器 (pipeline manager) 305 进行控制，该管线管理器将处理任务分配给流多处理器 (streaming multiprocessor，SPM) 310。管线管理器 (pipeline manager) 305 还可被配置为通过指定 SPM 310 所输出的已处理数据的目的地来控制工作分配交叉开关 (work distribution crossbar) 330。




In one embodiment, each GPC 208 includes a number M of SPMs 310, where $\mathrm{M} \geq 1$ , each SPM 310 configured to process one or more thread groups. Also, each SPM 310 advantageously includes an identical set of functional execution units (e.g., arithmetic logic units, and load-store units, shown as Exec units 302 and LSUs 303 in FIG. 3C) that may be pipelined, allowing a new instruction to be issued before a previous instruction has finished, as is known in the art. Any combination of functional execution units may be provided. In one embodiment, the functional units support a variety of operations including integer and floating point arithmetic (e.g., addition and multiplication), comparison operations, Boolean operations (AND, OR, XOR), bit-shifting, and computation of various algebraic functions (e.g., planar interpolation, trigonometric, exponential, and logarithmic functions, etc.); and the same functional-unit hardware can be leveraged to perform different operations.

> 
在一个实施例中，每个 GPC 208 包括数量为 M 的 SPM 310，其中 $\mathrm{M} \geq 1$，每个 SPM 310 被配置为处理一个或多个线程组 (thread group)。此外，每个 SPM 310 有利地包括一组相同的功能执行单元 (functional execution units)（例如，算术逻辑单元，以及加载-存储单元，在图 3C 中示为 Exec 单元 302 和 LSU 303），这些单元可以被流水线化 (pipelined)，从而允许在先前的指令完成之前发射新的指令，这是本领域已知的。可以提供功能执行单元的任何组合。在一个实施例中，所述功能单元支持多种操作，包括整数和浮点算术（例如，加法和乘法）、比较操作、布尔操作 (AND, OR, XOR)、位移位 (bit-shifting) 以及各种代数函数的计算（例如，平面插值、三角函数、指数函数和对数函数等）；并且相同的功能单元硬件可以被利用来执行不同的操作。




The series of instructions transmitted to a particular GPC 208 constitutes a thread, as previously defined herein, and the collection of a certain number of concurrently executing threads across the parallel processing engines (not shown) within an SPM 310 is referred to herein as a "warp" or "thread group." As used herein, a "thread group" refers to a group of threads concurrently executing the same program on different input data, with one thread of the group being assigned to a different processing engine within an SPM 310. A thread group may include fewer threads than the number of processing engines within the SPM 310, in which case some processing engines will be idle during cycles when that thread group is being processed. A thread group may also include more threads than the number of processing engines within the SPM 310, in which case processing will take place over consecutive clock cycles. Since each SPM 310 can support up to $\mathrm{G}$ thread groups concurrently, it follows that up to $\mathrm{G}^ * \mathrm{M}$ thread groups can be executing in GPC 208 at any given time.

> 
传输到特定GPC 208的一系列指令构成一个线程（thread），如本文先前所定义，而在SPM 310内的并行处理引擎（未示出）上并发执行的若干线程的集合在本文中称为“线程束”（warp）或“线程组”（thread group）。如本文所用，“线程组”（thread group）是指在不同输入数据上并发执行同一程序的一组线程，该组中的一个线程被分配给SPM 310内的不同处理引擎。线程组所包含的线程可能少于SPM 310内的处理引擎数量，在这种情况下，当该线程组被处理时，某些处理引擎将在此期间处于空闲状态。线程组所包含的线程也可能多于SPM 310内的处理引擎数量，在这种情况下，处理将在连续的时钟周期内进行。由于每个SPM 310最多可同时支持$\mathrm{G}$个线程组，因此，在任何给定时间，GPC 208中最多可有$\mathrm{G}^ * \mathrm{M}$个线程组正在执行。




Additionally, a plurality of related thread groups may be active (in different phases of execution) at the same time within an SPM 310. This collection of thread groups is referred to herein as a "cooperative thread array" ("CTA") or "thread array." The size of a particular CTA is equal to m*k, where $\mathrm{k}$ is the number of concurrently executing threads in a thread group and is typically an integer multiple of the number of parallel processing engines within the SPM 310, and $\mathrm{m}$ is the number of thread groups simultaneously active within the SPM 310. The size of a CTA is generally determined by the programmer and the amount of hardware resources, such as memory or registers, available to the CTA.

> 
此外，多个相关线程组 (thread group) 可在 SPM 310 内同时处于活动状态（处于不同的执行阶段）。本文中，这组线程组的集合被称为“协作线程数组”(cooperative thread array, CTA) 或“线程数组”(thread array)。特定 CTA 的大小等于 m*k，其中 $\mathrm{k}$ 是线程组中并发执行的线程数量，通常为 SPM 310 内并行处理引擎数量的整数倍，而 $\mathrm{m}$ 是 SPM 310 内同时处于活动状态的线程组数量。CTA 的大小通常由程序员以及可供该 CTA 使用的硬件资源（例如内存或寄存器）的数量决定。




Each SPM 310 contains an L1 cache (not shown) or uses space in a corresponding L1 cache outside of the SPM 310 that is used to perform load and store operations. Each SPM 310 also has access to L2 caches within the partition units 215 that are shared among all GPCs 208 and may be used to transfer data between threads. Finally, SPMs 310 also have access to off-chip "global" memory, which can include, e.g., parallel processing memory 204 and/or system memory 104. It is to be understood that any memory external to PPU 202 may be used as global memory. Additionally, an L1.5 cache 335 may be included within the GPC 208, configured to receive and hold data fetched from memory via memory interface 214 requested by SPM 310, including instructions, uniform data, and constant data, and provide the requested data to SPM 310. Embodiments having multiple SPMs 310 in GPC 208 beneficially share common instructions and data cached in L1.5 cache 335.

> 
每个流多处理器 (SPM) 310 包含一个 L1 高速缓存（未示出），或者使用位于该 SPM 310 外部的相应 L1 高速缓存中的空间来执行加载和存储操作。每个 SPM 310 还可以访问分区单元 (partition unit) 215 内的 L2 高速缓存，这些 L2 高速缓存由所有通用处理集群 (GPC) 208 共享，并且可用于在线程 (thread) 之间传输数据。最后，SPM 310 还可以访问片外的“全局”存储器，该存储器可以包括例如并行处理存储器 204 和/或系统存储器 104。应当理解，PPU 202 外部的任何存储器都可以用作全局存储器。此外，GPC 208 内可以包含一个 L1.5 高速缓存 335，其配置为接收并保存由 SPM 310 请求、经由存储器接口 214 从存储器取回的数据（包括指令、统一数据 (uniform data) 和常量数据 (constant data)），并将所请求的数据提供给 SPM 310。在 GPC 208 内具有多个 SPM 310 的实施例有利地共享缓存在 L1.5 高速缓存 335 中的公共指令和数据。




Each GPC 208 may include a memory management unit (MMU) 328 that is configured to map virtual addresses into physical addresses. In other embodiments, MMU(s) 328 may reside within the memory interface 214. The MMU 328 includes a set of page table entries (PTEs) used to map a 15 virtual address to a physical address of a tile and optionally a cache line index. The MMU 328 may include address translation lookaside buffers (TLB) or caches which may reside within multiprocessor SPM 310 or the L1 cache or GPC 208. The physical address is processed to distribute surface data access locality to allow efficient request interleaving among partition units. The cache line index may be used to determine whether of not a request for a cache line is a hit or miss.

> 
每个通用处理集群 (GPC) 208 可包括内存管理单元 (MMU) 328，其被配置为将虚拟地址映射为物理地址。在其他实施例中，MMU 328 可位于内存接口 214 内。MMU 328 包括一组页表项 (PTE)，用于将 15 虚拟地址映射到瓦片的物理地址，并可选地映射到缓存行索引。MMU 328 可包括地址转换旁路缓冲器 (TLB) 或缓存，其可位于多处理器 SPM 310、L1 缓存或 GPC 208 内。对物理地址进行处理以分布表面数据访问局部性，从而允许在分区单元之间进行高效的请求交织。缓存行索引可用于确定对缓存行的请求是命中还是未命中。




In graphics and computing applications, a GPC 208 may be configured such that each SPM 310 is coupled to a texture unit 5315 for performing texture mapping operations, e.g., determining texture sample positions, reading texture data, and filtering the texture data. Texture data is read from an internal texture L1 cache (not shown) or in some embodiments from the L1 cache within SPM 310 and is fetched from an L2 cache, parallel processing memory 204, or system memory 104, as needed. Each SPM 310 outputs processed tasks to work distribution crossbar 330 in order to provide the processed task to another GPC 208 for further processing or to store the processed task in an L2 cache, parallel processing 5 memory 204, or system memory 104 via crossbar unit 210. A preROP (pre-raster operations) 325 is configured to receive data from SPM 310, direct data to ROP units within partition units 215, and perform optimizations for color blending, organize pixel color data, and perform address translations.

> 
在图形和计算应用中，通用处理集群（GPC，general processing cluster）208 可以被配置为使得每个流多处理器（SPM，streaming multiprocessor）310 耦合到纹理单元 (texture unit) 5315，以执行纹理映射 (texture mapping) 操作，例如确定纹理采样位置、读取纹理数据以及对纹理数据进行滤波。纹理数据从内部纹理 L1 缓存（未示出）读取，或者在一些实施例中从 SPM 310 内的 L1 缓存读取，并根据需要从 L2 缓存、并行处理存储器 (parallel processing memory) 204 或系统存储器 (system memory) 104 中获取。每个 SPM 310 将处理后的任务输出到工作分配交叉开关 (work distribution crossbar) 330，以便将处理后的任务提供给另一 GPC 208 进行进一步处理，或者经由交叉开关单元 (crossbar unit) 210 将处理后的任务存储在 L2 缓存、并行处理 5 存储器 204 或系统存储器 104 中。preROP（光栅操作前处理，pre-raster operations）325 被配置为从 SPM 310 接收数据，将数据引导至分区单元 (partition unit) 215 内的光栅操作单元（ROP，raster operations unit），并执行用于颜色混合 (color blending) 的优化、组织像素颜色数据以及执行地址转换 (address translation)。




It will be appreciated that the core architecture described herein is illustrative and that variations and modifications are possible. Any number of processing units, e.g., SPMs 310 or texture units 315, preROPs 325 may be included within a GPC 208. Further, while only one GPC 208 is shown, a PPU 45 202 may include any number of GPCs 208 that are advantageously functionally similar to one another so that execution behavior does not depend on which GPC 208 receives a particular processing task. Further, each GPC 208 advantageously operates independently of other GPCs 208 using ) separate and distinct processing units, L1 caches, and so on.

> 
应当理解，本文描述的核心架构是示例性的，并且可以进行变型和修改。任意数量的处理单元，例如流多处理器 (SPM) 310 或纹理单元 315、preROP 325，可以被包含在通用处理集群 (GPC) 208 内。此外，虽然仅示出一个通用处理集群 (GPC) 208，但并行处理单元 (PPU) 45 202 可以包括任意数量的 GPC 208，这些 GPC 208 有利地在功能上彼此相似，使得执行行为不取决于哪个 GPC 208 接收特定的处理任务。此外，每个 GPC 208 有利地使用分离且不同的处理单元、L1 缓存等而独立于其他 GPC 208 操作。




FIG. 3B is a block diagram of a partition unit 215 within one of the PPUs 202 of FIG. 2, according to one embodiment of the present invention. As shown, partition unit 215 includes a L2 cache 350, a frame buffer (FB) DRAM interface 355, and a raster operations unit (ROP) 360. L2 cache 350 is a read/ write cache that is configured to perform load and store operations received from crossbar unit 210 and ROP 360. Read misses and urgent writeback requests are output by L2 cache 350 to FB DRAM interface 355 for processing. Dirty updates ) are also sent to FB 355 for opportunistic processing. FB 355 interfaces directly with DRAM 220, outputting read and write requests and receiving data read from DRAM 220.

> 
图3B是根据本发明的一个实施例的、位于图2的并行处理单元 (PPU) 202之一内的分区单元 (partition unit) 215的框图。如图所示，分区单元215包括L2缓存 (L2 cache) 350、帧缓冲器 (frame buffer, FB) DRAM接口 (DRAM interface) 355以及光栅操作单元 (raster operations unit, ROP) 360。L2缓存350是一种读/写缓存 (read/write cache)，其被配置为执行从交叉开关单元 (crossbar unit) 210和ROP 360接收的加载和存储操作 (load and store operations)。读未命中 (read misses) 和紧急回写请求 (urgent writeback requests) 由L2缓存350输出至FB DRAM接口355进行处理。脏更新 (dirty updates) ) 也被发送至FB 355以进行机会性处理 (opportunistic processing)。FB 355直接与DRAM 220接口，输出读请求和写请求，并接收从DRAM 220读取的数据。




In graphics applications, ROP 360 is a processing unit that performs raster operations, such as stencil, z test, blending, and the like, and outputs pixel data as processed graphics data for storage in graphics memory. In some embodiments of the present invention, ROP 360 is included within each GPC 208

> 
在图形应用中，ROP 360 是执行光栅操作 (raster operations)（例如模板测试 (stencil)、z测试 (z test)、混合 (blending) 等）的处理单元，并输出经处理的像素数据 (pixel data) 作为已处理的图形数据，以存储于图形存储器 (graphics memory) 中。在本发明的某些实施例中，ROP 360 包含在每个 GPC 208 内。




US 9,098,383 B1

9 instead of partition unit 215, and pixel read and write requests are transmitted over crossbar unit 210 instead of pixel fragment data.

> 
9，而不是分区单元 (partition unit) 215，并且像素读写请求通过交叉开关单元 (crossbar unit) 210传输，而不是像素片段数据。




The processed graphics data may be displayed on display device 110 or routed for further processing by CPU 102 or by one of the processing entities within parallel processing subsystem 112. Each partition unit 215 includes a ROP 360 in order to distribute processing of the raster operations. In some embodiments, ROP 360 may be configured to compress z or color data that is written to memory and decompress z or color data that is read from memory.

> 
处理后的图形数据可以在显示设备 (display device) 110 上显示，或者被路由至 CPU 102 或并行处理子系统 (parallel processing subsystem) 112 内的一个处理实体以进行进一步处理。每个分区单元 (partition unit) 215 包括一个 ROP 360，以便分散光栅操作 (raster operations) 的处理。在一些实施例中，ROP 360 可以被配置为压缩写入存储器的 z 数据或颜色数据，并解压缩从存储器读取的 z 数据或颜色数据。




Persons skilled in the art will understand that the architecture described in FIGS. 1, 2, 3A, and 3B in no way limits the scope of the present invention and that the techniques taught herein may be implemented on any properly configured processing unit, including, without limitation, one or more CPUs, one or more multi-core CPUs, one or more PPUs 202, one or more GPCs 208, one or more graphics or special purpose processing units, or the like, without departing the scope of the present invention.

> 
本领域技术人员将理解，图 1、2、3A 和 3B 中描述的架构绝不限制本发明的范围，并且本文所教导的技术可在任何适当配置的处理单元上实现，包括但不限于一个或多个 CPU、一个或多个多核 CPU、一个或多个 PPU 202、一个或多个 GPC 208、一个或多个图形或专用处理单元等，而不脱离本发明的范围。




In embodiments of the present invention, it is desirable to use PPU 122 or other processor(s) of a computing system to execute general-purpose computations using thread arrays. Each thread in the thread array is assigned a unique thread identifier ("thread ID") that is accessible to the thread during its execution. The thread ID, which can be defined as a one-dimensional or multi-dimensional numerical value controls various aspects of the thread's processing behavior. For instance, a thread ID may be used to determine which portion of the input data set a thread is to process and/or to determine which portion of an output data set a thread is to produce or write.

> 
在本发明的实施例中，期望使用计算系统的 PPU 122 或其他处理器，利用线程数组 (thread array) 执行通用计算 (general-purpose computation)。线程数组中的每个线程 (thread) 都被分配有一个唯一的线程标识符 (thread identifier)（“线程 ID”），该标识符可在该线程执行期间供其访问。线程 ID 可定义为一维或多维数值，其控制该线程处理行为的各个方面。例如，线程 ID 可用于确定线程将处理输入数据集的哪一部分，和/或确定线程将产生或写入输出数据集的哪一部分。




A sequence of per-thread instructions may include at least one instruction that defines a cooperative behavior between the representative thread and one or more other threads of the thread array. For example, the sequence of per-thread instructions might include an instruction to suspend execution of operations for the representative thread at a particular point in the sequence until such time as one or more of the other threads reach that particular point, an instruction for the representative thread to store data in a shared memory to which one or more of the other threads have access, an instruction for the representative thread to atomically read and update data stored in a shared memory to which one or more of the other threads have access based on their thread IDs, or the like. The CTA program can also include an instruction to compute an address in the shared memory from which data is to be read, with the address being a function of thread ID. By defining suitable functions and providing synchronization techniques, data can be written to a given location in shared memory by one thread of a CTA and read from that location by a different thread of the same CTA in a predictable manner. Consequently, any desired pattern of data sharing among threads can be supported, and any thread in a CTA can share data with any other thread in the same CTA. The extent, if any, of data sharing among threads of a CTA is determined by the CTA program; thus, it is to be understood that in a particular application that uses CTAs, the threads of a CTA might or might not actually share data with each other, depending on the CTA program, and the terms "CTA" and "thread array" are used synonymously herein.

> 
每线程指令的序列可以包括至少一条指令，该指令定义代表线程与线程阵列中的一个或多个其他线程之间的协作行为。例如，每线程指令的序列可以包括一条指令，用于在序列中的特定点处暂停代表线程的操作执行，直到其他线程中的一个或多个到达该特定点为止；一条指令，用于代表线程将数据存储在共享存储器中，该共享存储器可由其他线程中的一个或多个访问；一条指令，用于代表线程基于其他线程中的一个或多个的线程ID，原子地读取并更新存储在该共享存储器中的数据，等等。CTA程序还可以包括一条指令，用于计算共享存储器中要从中读取数据的地址，该地址是线程ID的函数。通过定义合适的函数并提供同步技术，数据可以由CTA的一个线程写入共享存储器中的给定位置，并由同一CTA的不同线程以可预测的方式从该位置读取。因此，可以支持线程之间任何期望的数据共享模式，并且CTA中的任何线程可以与同一CTA中的任何其他线程共享数据。CTA线程之间数据共享的程度（如果有的话）由CTA程序确定；因此，应当理解，在使用CTA的特定应用中，CTA的线程实际上可能相互共享数据，也可能不相互共享数据，这取决于CTA程序，并且本文中术语“CTA”和“线程阵列”同义使用。




FIG. 3C is a block diagram of the SPM 310 of FIG. 3A, according to one embodiment of the present invention. The SPM 310 includes an instruction L1 cache 370 that is configured to receive instructions and constants from memory via L1.5 cache 335. A warp scheduler and instruction unit 312 receives instructions and constants from the instruction L1

> 
图3C是根据本发明一个实施例的图3A的SPM 310的框图。SPM 310包括指令L1缓存370，其被配置为经由L1.5缓存335从存储器接收指令和常量。线程束调度器和指令单元312从指令L1接收指令和常量




10 cache 370 and controls local register file 304 and SPM 310 functional units according to the instructions and constants. The SPM 310 functional units include $\mathrm{N}$ exec (execution or processing) units 302 and P load-store units (LSU) 303.

> 
缓存 (cache) 370 根据指令和常量控制本地寄存器堆 (local register file) 304 和 SPM 310 功能单元 (functional unit)。SPM 310 功能单元包括 $\mathrm{N}$ 个执行 (execution) 或处理单元 302 和 P 个加载-存储单元 (load-store unit, LSU) 303。




SPM 310 provides on-chip (internal) data storage with different levels of accessibility. Special registers (not shown) are readable but not writeable by LSU 303 and are used to store parameters defining each CTA thread's "position." In one embodiment, special registers include one register per CTA thread (or per exec unit 302 within SPM 310) that stores a thread ID; each thread ID register is accessible only by a respective one of the exec unit 302. Special registers may also include additional registers, readable by all CTA threads (or by all LSUs 303) that store a CTA identifier, the CTA dimensions, the dimensions of a grid to which the CTA belongs, and an identifier of a grid to which the CTA belongs. Special registers are written during initialization in response to commands received via front end 212 from device driver 103 and 20 do not change during CTA execution.

> 
SPM 310 提供具有不同可访问性级别的片上（内部）数据存储 (on-chip (internal) data storage)。特殊寄存器 (special registers)（未示出）可由 LSU 303 读取但不可写入，并且用于存储定义每个 CTA 线程的“位置”的参数。在一个实施例中，特殊寄存器包括每个 CTA 线程（或 SPM 310 内的每个执行单元 (exec unit) 302）一个寄存器，该寄存器存储线程标识符 (thread ID)；每个线程 ID 寄存器仅可由相应的一个执行单元 302 访问。特殊寄存器还可包括附加寄存器，其可由所有 CTA 线程（或所有 LSU 303）读取，并存储 CTA 标识符、CTA 维度、该 CTA 所属网格 (grid) 的维度以及该 CTA 所属网格的标识符。特殊寄存器响应于经由前端 (front end) 212 从设备驱动程序 (device driver) 103 接收的命令而在初始化期间被写入，并且 20 在 CTA 执行期间不发生变化。




A parameter memory (not shown) stores runtime parameters (constants) that can be read but not written by any CTA thread (or any LSU 303). In one embodiment, device driver 103 provides parameters to the parameter memory before 25 directing SPM 310 to begin execution of a CTA that uses these parameters. Any CTA thread within any CTA (or any exec unit 302 within SPM 310) can access global memory through a memory interface 214. Portions of global memory may be stored in the L1 cache 320.

> 
参数存储器（未示出）存储运行时参数（常量），这些运行时参数可被任何 CTA 线程（或任何 LSU 303）读取，但不能被写入。在一个实施例中，设备驱动器 103 在指示 SPM 310 开始执行使用这些参数的 CTA 之前 25，向参数存储器提供参数。任何 CTA 内的任何 CTA 线程（或 SPM 310 内的任何执行单元 302）都可以通过内存接口 214 访问全局内存。全局内存的部分内容可以存储在 L1 缓存 320 中。




Local register file 304 is used by each CTA thread as scratch space; each register is allocated for the exclusive use of one thread, and data in any of local register file 304 is accessible only to the CTA thread to which it is allocated. Local register file 304 can be implemented as a register file 5 that is physically or logically divided into $\mathrm{P}$ lanes, each having some number of entries (where each entry might store, e.g., a 32-bit word). One lane is assigned to each of the $\mathrm{N}$ exec units 302 and $\mathrm{P}$ load-store units LSU 303, and corresponding entries in different lanes can be populated with data for different threads executing the same program to facilitate SIMD execution. Different portions of the lanes can be allocated to different ones of the G concurrent thread groups, so that a given entry in the local register file 304 is accessible only to a particular thread. In one embodiment, certain entries within 45 the local register file 304 are reserved for storing thread identifiers, implementing one of the special registers.

> 
本地寄存器文件 304 (local register file) 由每个 CTA 线程 (CTA thread) 用作暂存空间 (scratch space)；每个寄存器 (register) 被分配用于一个线程的独占使用，并且本地寄存器文件 304 中的任何数据仅可由分配有该数据的 CTA 线程访问。本地寄存器文件 304 可以实现为物理上或逻辑上划分为 $\mathrm{P}$ 个通道 (lane) 的寄存器文件 5，每个通道具有一定数量的条目 (entry)（其中每个条目可存储例如一个 32 位字）。为 $\mathrm{N}$ 个执行单元 (exec unit) 302 和 $\mathrm{P}$ 个加载-存储单元 (load-store unit, LSU) 303 中的每一个分配一个通道，并且不同通道中的对应条目可填充用于执行同一程序的不同线程的数据，以促进 SIMD 执行 (SIMD execution)。通道的不同部分可分配给 G 个并发线程组 (concurrent thread group) 中的不同线程组，使得本地寄存器文件 304 中的给定条目仅可由特定线程访问。在一个实施例中，本地寄存器文件 304 内（45）的某些条目被保留用于存储线程标识符 (thread identifier)，从而实现特殊寄存器 (special register) 之一。




Shared memory 306 is accessible to all CTA threads (within a single CTA); any location in shared memory 306 is accessible to any CTA thread within the same CTA (or to any ) processing engine within SPM 310). Shared memory 306 can be implemented as a shared register file or shared on-chip cache memory with an interconnect that allows any processing engine to read from or write to any location in the shared memory. In other embodiments, shared state space might map 55 onto a per-CTA region of off-chip memory, and be cached in L1 cache 320. The parameter memory can be implemented as a designated section within the same shared register file or shared cache memory that implements shared memory 306, or as a separate shared register file or on-chip cache memory to which the LSUs 303 have read-only access. In one embodiment, the area that implements the parameter memory is also used to store the CTA ID and grid ID, as well as CTA and grid dimensions, implementing portions of the special registers. Each LSU 303 in SPM 310 is coupled to a unified address mapping unit 352 that converts an address provided for load and store instructions that are specified in a unified memory space into an address in each distinct memory space. Conse-

> 
共享内存 (shared memory) 306 可由所有协作线程数组 (CTA) 的线程访问（在单个 CTA 内）；共享内存 306 中的任何位置都可被同一 CTA 内的任何 CTA 线程访问（也可被流多处理器 (SPM) 310 内的任何处理引擎 (processing engine) 访问）。共享内存 306 可实现为共享寄存器文件 (shared register file) 或片上高速缓存 (on-chip cache memory)，并具有允许任何处理引擎读取或写入共享内存中任何位置的互连 (interconnect)。在其他实施例中，共享状态空间 (shared state space) 可映射 55 到片外存储器 (off-chip memory) 的按 CTA 划分的区域，并缓存在 L1 高速缓存 (L1 cache) 320 中。参数存储器 (parameter memory) 可实现为实现共享内存 306 的同一共享寄存器文件或共享高速缓存 (shared cache memory) 内的指定区段，也可实现为加载/存储单元 (LSU) 303 具有只读访问权限的单独共享寄存器文件或片上高速缓存。在一个实施例中，实现参数存储器的区域还用于存储 CTA ID 和网格 ID (grid ID)，以及 CTA 和网格维度 (grid dimensions)，从而实现特殊寄存器 (special registers) 的部分功能。流多处理器 310 中的每个加载/存储单元 303 耦合到统一地址映射单元 (unified address mapping unit) 352，该单元将针对在统一内存空间 (unified memory space) 中指定的加载和存储指令 (load and store instructions) 提供的地址转换为每个不同内存空间 (distinct memory space) 中的地址。Conse-




US 9,098,383 B1

11 quently, an instruction may be used to access any of the local, shared, or global memory spaces by specifying an address in the unified memory space.

> 
11 因此，指令可用于通过指定统一存储空间 (unified memory space) 中的地址，来访问局部存储空间 (local memory space)、共享存储空间 (shared memory space) 或全局存储空间 (global memory space) 中的任意一个。




The L1 Cache 320 in each SPM 310 can be used to cache private per-thread local data and also per-application global data. In some embodiments, the per-CTA shared data may be cached in the L1 cache 320. The LSUs 303 are coupled to a uniform L1 cache 371, the shared memory 306, and the L1 cache 320 via a memory and cache interconnect 380. The uniform L1 cache 371 is configured to receive read-only data and constants from memory via the L1.5 Cache 335.

> 
每个流多处理器 (SPM) 310 中的一级缓存 (L1 Cache) 320 可用于缓存私有的每线程 (per-thread) 本地数据，以及每应用 (per-application) 的全局数据。在一些实施例中，每协作线程数组 (CTA) 的共享数据可缓存在一级缓存 320 中。加载/存储单元 (LSU) 303 经由内存与缓存互连 (memory and cache interconnect) 380 耦合到统一一级缓存 (uniform L1 cache) 371、共享内存 (shared memory) 306 以及一级缓存 320。统一一级缓存 371 被配置为经由 1.5 级缓存 (L1.5 Cache) 335 从内存接收只读数据和常量。




## Unified Crossbar Unit

FIG. 4 illustrates a unified crossbar unit 404 that connects the different components within the parallel processing unit of FIG. 2, according to one embodiment of the present invention. As shown, the unified crossbar unit 404 connects each of the GPCs 208 within the PPU 202 to the other GPCs 208 and the different partition units 215. Each of the GPCs 208 and the partition units 215 communicate via the unified crossbar unit 404 in a similar fashion. The unified crossbar unit 404 corresponds to the crossbar unit 210. For the purposes of discussion only, the GPC 208(0) and the partition unit 215(D-1) are discussed in greater detail.

> 
图4示出了根据本发明一个实施例的统一交叉开关单元 (unified crossbar unit) 404，其连接图2的并行处理单元 (parallel processing unit) 内的不同组件。如图所示，统一交叉开关单元404将PPU 202内的每个GPC 208连接至其他GPC 208以及不同的分区单元 (partition unit) 215。每个GPC 208和分区单元215以相似的方式经由统一交叉开关单元404进行通信。统一交叉开关单元404对应于交叉开关单元 (crossbar unit) 210。仅出于讨论的目的，下文对GPC 208(0)和分区单元215(D-1)进行更详细的讨论。




The different components within the GPC 208(0), such as the SPM 310 and the preROP 325, communicate with components within the other GPCs 208 and the different partition units, such as partition unit 215(D-1), over the unified crossbar unit 404. Each component within the GPC 208(0) is 3 associated with a data path for transmitting high bandwidth data packets (referred to herein as "data packets") over the unified crossbar unit 404 via the graphics network interface 402 within the GPC 208(0) and a command path for transmitting commands or low bandwidth data packets (referred to herein as "command packets") over the unified crossbar unit 404 via the graphics network interface 402. A data packet or a command packet is any unit of data for transmission between a source client and a destination client.

> 
GPC 208(0) 内的不同组件（例如 SPM 310 和 preROP 325）通过统一交叉开关单元 (unified crossbar unit) 404 与其它 GPC 208 内的组件以及不同分区单元 (partition unit)（例如分区单元 215(D-1)）进行通信。GPC 208(0) 内的每个组件 3 均关联有数据路径和命令路径，所述数据路径用于经由 GPC 208(0) 内的图形网络接口 (graphics network interface) 402、通过统一交叉开关单元 404 传输高带宽数据包（data packet，在本文中称为“数据包”），所述命令路径用于经由图形网络接口 402、通过统一交叉开关单元 404 传输命令或低带宽数据包（command packet，在本文中称为“命令包”）。数据包或命令包是用于在源客户端 (source client) 与目的客户端 (destination client) 之间传输的任何数据单元。




The graphics network interface 402 manages and arbitrates the data and commands received from the different components within the GPC 208(0). At each clock cycle, the graphics network interface 402 optionally selects a particular packet of high bandwidth data to be transmitted to the unified crossbar unit 404 via the data path 410 and a particular command or a packet of low bandwidth data to be transmitted to the unified crossbar unit 404 via the command path 408. The graphics network interface 402 also manages and arbitrates the data packets received from other components within the different GPCs 208 or the partition units 215 via the unified crossbar unit 404 for transmission to the appropriate destination components within the GPC 208(0). Similar to the graphics network interface 402 within the GPC 208(0), the frame buffer network interface 406 within the partition unit 215(D- 1) manages and arbitrates the data and commands being transmitted to and received from the L2 cache 350 over the unified crossbar unit 404.

> 
图形网络接口 (graphics network interface) 402 管理和仲裁从 GPC 208(0) 内不同组件接收的数据和命令。在每个时钟周期，图形网络接口 402 可选地选择经由数据路径 410 传输至统一交叉开关单元 (unified crossbar unit) 404 的特定高带宽数据包 (packet of high bandwidth data)，以及经由命令路径 408 传输至统一交叉开关单元 404 的特定命令或低带宽数据包 (packet of low bandwidth data)。图形网络接口 402 还管理和仲裁经由统一交叉开关单元 404 从不同 GPC 208 内的其他组件或分区单元 (partition unit) 215 接收的数据包，以传输至 GPC 208(0) 内的适当目标组件。与 GPC 208(0) 内的图形网络接口 402 类似，分区单元 215(D- 1) 内的帧缓冲网络接口 (frame buffer network interface) 406 管理和仲裁经由统一交叉开关单元 404 向 L2 缓存 (L2 cache) 350 传输及从其接收的数据和命令。




The unified crossbar unit 404 includes multiple slices for transmitting data from source components to destination components thus increasing the overall available bandwidth for data and command transmission within the parallel processing subsystem 112. In one embodiment, the unified crossbar unit 404 includes four slices. The unified crossbar unit 404 is typically provisioned with a bandwidth that is larger than the bandwidth requirement of any one component within the GPCs 208 or the partition units 215. Such extra provisioning allows the unified crossbar unit 404 to transmit data

> 
统一交叉开关单元 (unified crossbar unit) 404 包括多个切片 (slice)，用于将数据从源组件传输到目标组件，从而增加并行处理子系统 (parallel processing subsystem) 112 内可用于数据与命令传输的总带宽。在一个实施例中，统一交叉开关单元 404 包括四个切片。统一交叉开关单元 404 通常被设置为具有大于 GPC 208 或分区单元 (partition unit) 215 中任一组件带宽需求的带宽。这种超额配置允许统一交叉开关单元 404 传输数据




12 associated with a component having the highest bandwidth requirements efficiently and still have additional bandwidth available for transmitting data associated with other components.

> 
高效地12与具有最高带宽需求的组件相关联，并且仍然有额外的带宽可用于传输与其他组件相关联的数据




FIG. 5 is a detailed block diagram of the graphics network interface 402 of FIG. 4, according to one embodiment of the present invention. As shown, the graphics network interface 402 includes a memory management unit 328, ingress units 502, egress units 504, a command arbiter 508, a data arbiter 510, write pairing logic 512. Each component in the GPC 208(0), such as the SPM 310 and the preROP 325, is associated with a particular ingress unit 502 and egress unit 504.

> 
图5是根据本发明的一个实施例的图4中的图形网络接口 (graphics network interface) 402的详细框图。如图所示，该图形网络接口402包括内存管理单元 (memory management unit) 328、入口单元 (ingress unit) 502、出口单元 (egress unit) 504、命令仲裁器 (command arbiter) 508、数据仲裁器 (data arbiter) 510、写配对逻辑 (write pairing logic) 512。通用处理集群 (GPC) 208(0)中的每个组件（例如流多处理器 (SPM) 310和preROP 325）都与特定的入口单元502和出口单元504相关联。




In operation, the MMU 328 receives command and data packets from the different components within the GPC 208 5 (0). Each data packet and command packet includes a virtual memory address and the command or data payload. The MMU 328 translates virtual memory address in a command or data packet into physical memory addresses, from which destination information, such as the destination component 20 and destination port, is determined. For a particular command or data packet received from a specific component within the GPC 208(0), the MMU 328 transmits the translated physical memory address and the command or data payload of the particular command or data packet to the ingress unit 502 25 associated with the specific component. For example, if the MMU 328 receives a data packet from an SPM 310, and the SPM 310 is associated with ingress unit $\mathbf{502}(\mathbf{0})$ , then the data packet (including the translated physical memory address) is transmitted to the ingress unit $\mathbf{502}(\mathbf{0})$ for further processing.

> 
在操作中，内存管理单元 (MMU) 328 接收来自通用处理集群 (GPC) 208 5 (0) 内不同组件的命令包 (command packet) 和数据包 (data packet)。每个数据包和命令包都包含虚拟内存地址以及命令或数据有效载荷 (payload)。MMU 328 将命令包或数据包中的虚拟内存地址转换为物理内存地址，并由此确定目标信息，例如目标组件 (destination component) 20 和目标端口 (destination port)。对于从 GPC 208(0) 内特定组件接收的特定命令包或数据包，MMU 328 将该特定命令包或数据包转换后的物理内存地址以及命令或数据有效载荷传输到与该特定组件相关联的入口单元 (ingress unit) 502 25。例如，如果 MMU 328 接收到来自流多处理器 (SPM) 310 的数据包，并且 SPM 310 与入口单元 $\mathbf{502}(\mathbf{0})$ 相关联，则该数据包（包括转换后的物理内存地址）被传输到入口单元 $\mathbf{502}(\mathbf{0})$ 以进行进一步处理。




Each ingress unit502, such as the ingress unit $\mathbf{502}(\mathbf{0})$ , includes a command buffer 504 and a data buffer 506 for storing, respectively, the command packets and data packets received from the MMU 328. The command buffer 504 and the data buffer 506 store the command and data packets until those packets can be transmitted to the destination components over the unified crossbar unit 404. In one embodiment, the command buffer 504 and the data buffer 406 are multithreaded buffers.

> 
每个入口单元 (ingress unit) 502（例如入口单元 $\mathbf{502}(\mathbf{0})$）包括命令缓冲器 504 和数据缓冲器 506，分别用于存储从 MMU 328 接收的命令包 (command packet) 和数据包 (data packet)。命令缓冲器 504 和数据缓冲器 506 存储这些命令包和数据包，直到这些包能够经由统一交叉开关单元 (unified crossbar unit) 404 传输至目标组件。在一个实施例中，命令缓冲器 504 和数据缓冲器 406 是多线程缓冲器 (multithreaded buffer)。




At each clock cycle, the command arbiter 508 selects a command packet stored in the command buffer 504 of a particular ingress unit 502 associated with a specific component for transmission over one slice of the unified crossbar unit 404. Similarly, the data arbiter 510 selects a data packet stored in the data buffer 506 of a particular ingress unit 502 45 associated with a specific component for transmission to one slice of the unified crossbar unit 404. Importantly, the particular ingress unit 502 from which the data packet is selected by the data arbiter 510 need not match the particular ingress unit 502 from which the command packet is selected by the 50 command arbiter 508.

> 
在每个时钟周期，命令仲裁器 (command arbiter) 508 从与特定组件相关联的特定入口单元 (ingress unit) 502 的命令缓冲区 (command buffer) 504 中选择一个命令包 (command packet)，用于通过统一交叉开关单元 (unified crossbar unit) 404 的一个切片 (slice) 进行传输。类似地，数据仲裁器 (data arbiter) 510 从与特定组件相关联的特定入口单元 502 45 的数据缓冲区 (data buffer) 506 中选择一个数据包 (data packet)，用于传输至统一交叉开关单元 404 的一个切片。重要的是，由数据仲裁器 510 从中选择数据包的特定入口单元 502 无需与由 50 命令仲裁器 508 从中选择命令包的特定入口单元 502 相匹配。




The command arbiter 508 and data arbiter 510 select a command packet and data packet, respectively, for transmission over the unified crossbar unit 404 based on pre-determined conditions. These pre-determined conditions include, but are not limited to, priorities associated with the different components transmitting the data packets and/or command packets, the type of data being transmitted, write pairing conditions and the ability of the destination component to accept the data packet or the command packet. Specifically, the command arbiter 508 and the data arbiter 510 prioritize command and data packets received from components within the GPC $\mathbf{208}(\mathbf{0})$ that are of a higher priority than other components. Similarly, certain types of data traffic, such as isochronous data, have a higher transmission priority than other 65 types of data traffic. The type of data traffic is determined by the component from which the data was received and/or is included in the data packet.

> 
命令仲裁器 (command arbiter) 508 和数据仲裁器 (data arbiter) 510 基于预先确定的条件，分别选择命令包 (command packet) 和数据包 (data packet) 以通过统一交叉开关单元 (unified crossbar unit) 404 进行传输。这些预先确定的条件包括但不限于：与发送数据包和/或命令包的不同组件相关联的优先级、所传输的数据的类型、写配对 (write pairing) 条件，以及目标组件接受该数据包或命令包的能力。具体而言，命令仲裁器 508 和数据仲裁器 510 对从 GPC $\mathbf{208}(\mathbf{0})$ 内组件接收到的、优先级高于其他组件的命令包和数据包给予优先处理。类似地，某些类型的数据流量（例如等时 (isochronous) 数据）具有比其他 65 种类型的数据流量更高的传输优先级。数据流量的类型由接收数据的组件确定，和/或包含在数据包中。




US 9,098,383 B1

13

In addition to the prioritizing based on the different components and the types of data, the command arbiter 508 and the data arbiter 510 strive to transmit a write command packet and a corresponding data packet to a destination unit via the unified crossbar unit 404 within some pre-determined number of clock cycles of one another. The write pairing logic 512 maintains an association between a write command packet stored in a particular command buffer 504 and any corresponding data packets stored in a data buffer 506. The command arbiter 508 determines via the write paring logic 512 whether the data packets corresponding to a selected write command packet are available for transmission to the destination unit via the unified crossbar unit 404. If so, then the data packets and the write command packet are transmitted to the destination unit. If not, then the write command packet is stalled until the data packets are available. Similarly, the data arbiter 510 determines via the write paring logic 512 whether the write command packet corresponding to a selected data packet is available for transmission to the destination unit via the unified crossbar unit 404. If so, then the data packet and the write command packet are transmitted to the destination unit. If not, then the data packet is stalled until the write command packet is available. In such a fashion, the command arbiter 508 and data arbiter 510 transmit write command packets and corresponding data packets within some predetermined number of clock cycles of one another to the destination component.

> 
除基于不同组件和数据类型进行优先级排序之外，命令仲裁器 (command arbiter) 508 和数据仲裁器 (data arbiter) 510 还力求在彼此相距某个预定数量的时钟周期 (clock cycle) 内，通过统一交叉开关单元 (unified crossbar unit) 404 将写命令包 (write command packet) 和对应的数据包 (data packet) 传输至目标单元 (destination unit)。写配对逻辑 (write pairing logic) 512 维护存储在特定命令缓冲器 (command buffer) 504 中的写命令包与存储在数据缓冲器 (data buffer) 506 中的任何对应数据包之间的关联。命令仲裁器 508 通过写配对逻辑 512 确定与所选写命令包对应的数据包是否可用于通过统一交叉开关单元 404 传输至目标单元。若是，则将数据包和写命令包传输至目标单元。若否，则写命令包被停滞，直到数据包可用为止。类似地，数据仲裁器 510 通过写配对逻辑 512 确定与所选数据包对应的写命令包是否可用于通过统一交叉开关单元 404 传输至目标单元。若是，则将数据包和写命令包传输至目标单元。若否，则数据包被停滞，直到写命令包可用为止。以此方式，命令仲裁器 508 和数据仲裁器 510 在彼此相距某个预定数量的时钟周期内将写命令包和对应的数据包传输至目标组件 (destination component)。




The network interface 402 also receives command packets and data packets from different components within the other GPCs 208 or the partition units 215 via the unified crossbar unit404for distribution to destination components within the GPC 208(0). The egress units 504, each associated with a particular component within the GPC 208(0), manage the distribution of command and data packets received from the unified crossbar unit 404 to the different components within the GPC 208(0). In one embodiment, each egress unit 504 operates in a manner similar to the ingress unit 502 described above.

> 
网络接口 (network interface) 402 还经由统一交叉开关单元 (unified crossbar unit) 404 从其他 GPC 208 或分区单元 (partition unit) 215 内的不同组件接收命令包 (command packet) 和数据包 (data packet)，以分发至 GPC 208(0) 内的目的地组件。出口单元 (egress unit) 504 各自与 GPC 208(0) 内的特定组件相关联，管理将从统一交叉开关单元 404 接收的命令包和数据包分发到 GPC 208(0) 内的不同组件。在一个实施例中，每个出口单元 504 以与上文所述的入口单元 (ingress unit) 502 类似的方式操作。




FIG. 6 is a detailed block diagram of a slice 602 within the unified crossbar unit 404 of FIG. 4, according to one embodiment of the invention. As shown, the slice 602 includes crossbar command buffers 604, crossbar data buffers 606, a command arbiter 608, a data arbiter 610 and write pairing logic 612.

> 
图6是根据本发明的一个实施例的、图4的统一交叉开关单元 (unified crossbar unit) 404内的切片 (slice) 602的详细框图。如图所示，切片602包括交叉开关命令缓冲区 (crossbar command buffers) 604、交叉开关数据缓冲区 (crossbar data buffers) 606、命令仲裁器 (command arbiter) 608、数据仲裁器 (data arbiter) 610以及写配对逻辑 (write pairing logic) 612。




Each network interface within a GPC 208 or a partition unit 215 that transmits and/or receives data and command via the unified crossbar unit 404 is associated with a particular crossbar command buffer 604 and a crossbar data buffer 606 in each slice 602. For example, network interface 402 is associated with crossbar command buffer 604(0) and crossbar data buffer 606(0). Command packets transmitted by the network interface 402 to the slice 602 are stored in the crossbar command buffer 604(0) until the command packets can be transmitted to the associated one or more destination clients. Similarly data packets transmitted by the network interface to the slice 602 are stored in the crossbar data buffer 606(0) until the data packets can be transmitted to the associated one or more destination clients.

> 
GPC 208或分区单元 (partition unit) 215内经由统一交叉开关单元 (unified crossbar unit) 404发送和/或接收数据与命令的每个网络接口 (network interface)，在每个切片 (slice) 602中都与特定的交叉开关命令缓冲器 (crossbar command buffer) 604和交叉开关数据缓冲器 (crossbar data buffer) 606相关联。例如，网络接口 402与交叉开关命令缓冲器 604(0)和交叉开关数据缓冲器 606(0)相关联。由网络接口 402发送至切片 602的命令包 (command packet) 被存储在交叉开关命令缓冲器 604(0)中，直到这些命令包能够被传输至相关联的一个或多个目的客户端 (destination client)。类似地，由该网络接口发送至切片 602的数据包 (data packet) 被存储在交叉开关数据缓冲器 606(0)中，直到这些数据包能够被传输至相关联的一个或多个目的客户端。




The command arbiter 608 and the data arbiter 610 operate in a fashion similar to the command arbiter 508 and data arbiter 510 within the network interface 502. Specifically, at each clock cycle, the command arbiter 608 and data arbiter 610 may select a command packet and data packet, respectively, for transmission to a destination component. As previously described herein, the pre-determined conditions include, but are not limited to, priorities associated with the different components transmitting the data packets and/or

> 
命令仲裁器 (command arbiter) 608 和数据仲裁器 (data arbiter) 610 的操作方式类似于网络接口 (network interface) 502 内的命令仲裁器 508 和数据仲裁器 510。具体而言，在每个时钟周期，命令仲裁器 608 和数据仲裁器 610 可分别选择命令包 (command packet) 和数据包 (data packet) 以传输至目标组件。如本文先前所述，预定条件包括但不限于与传输数据包的不同组件相关联的优先级和/或




14 command packets, the type of data being transmitted, write pairing conditions and the ability of the destination component to accept the packet. In one embodiment, the command arbiter 608 and the data arbiter 610 include buffering logic such that non-blocking data and command traffic is given higher transmission priority while blocking data and command traffic is given lower transmission priority. In another embodiment, dedicated buffers are included in the slice 602 for storing data and command traffic that require a certain guaranteed transmission rate and are, therefore, arbitrated separately.

> 
14个命令包 (command packets)、正在传输的数据类型、写配对条件 (write pairing conditions)，以及目标组件 (destination component) 接收该数据包的能力。在一个实施例中，命令仲裁器 (command arbiter) 608 和数据仲裁器 (data arbiter) 610 包括缓冲逻辑 (buffering logic)，使得非阻塞数据流量和命令流量具有较高传输优先级，而阻塞数据流量和命令流量具有较低传输优先级。在另一个实施例中，切片 (slice) 602 中包括专用缓冲器 (dedicated buffers)，用于存储需要一定保证传输速率的数据流量和命令流量，并因此单独进行仲裁。




In one embodiment, a data buffer and/or a command buffer can be a first-in-first-out (FIFO) buffer.

> 
在一个实施例中，数据缓冲器 (data buffer) 和/或命令缓冲器 (command buffer) 可以是先进先出 (first-in-first-out, FIFO) 缓冲器。




FIG. 7 is a flow diagram of method steps for selecting a data packet from a data buffer and a command packet from a command buffer for transmission to a destination unit, according to one embodiment of the present invention. Although the method steps are described in conjunction with the systems for FIGS. 1-6, persons skilled in the art will understand that any system configured to perform the method steps, in any order, is within the scope of the invention.

> 
图7是根据本发明一个实施例的、用于从数据缓冲器中选择数据包以及从命令缓冲器中选择命令包以传输至目的单元的方法步骤的流程图。尽管结合图1至图6的系统描述了所述方法步骤，但本领域技术人员将理解，配置为以任何顺序执行所述方法步骤的任何系统均落入本发明的范围内。




The method 700 begins at step 702, where the slice 602 receives one or more command packets and one or more data packets from the network interfaces, such as the network interface 402 and the network interface 406. At step 704, each command packet is stored in a crossbar command buffer 604 associated with the source client subsystem of the command packet. Similarly, each data packet is stored in a crossbar data buffer 606604 associated with the source client subsystem of the data packet.

> 
方法 700 开始于步骤 702，其中切片 (slice) 602 从网络接口 (network interface)（诸如网络接口 402 和网络接口 406）接收一个或多个命令包 (command packet) 以及一个或多个数据包 (data packet)。在步骤 704，每个命令包被存储在与该命令包的源客户端子系统 (client subsystem) 相关联的交叉开关命令缓冲器 (crossbar command buffer) 604 中。类似地，每个数据包被存储在与该数据包的源客户端子系统相关联的交叉开关数据缓冲器 (crossbar data buffer) 606604 中。




At step 706, the command arbiter 608 selects a first command packet from a first crossbar command buffer 604 with the highest priority. At step 708, using the write-pairing logic 612, the command arbiter 608 determines whether the command packet has a corresponding data packet. If not, then the method 700 proceeds to step 716, where the command packet is transmitted to the destination client subsystem.

> 
在步骤706，命令仲裁器608从第一交叉开关命令缓冲区604中选择具有最高优先级的第一命令包。在步骤708，使用写配对逻辑612，命令仲裁器608确定该命令包是否具有对应的数据包。如果没有，则方法700进行到步骤716，其中该命令包被传输到目的地客户端子系统。




If, however, the command packet has a corresponding data packet, then the method 700 proceeds to step 710, where the data arbiter 610 determine whether the data packet corresponding to the selected command packet is available for transmission. If so, then the method proceeds to step 712, 5 where the selected command packet and the corresponding data packet are transmitted to the destination client subsystem. If, however, the data packet corresponding to the selected command packet is not available for transmission, then the command packet is stalled and a different command 50 packet may be selected for transmission.

> 
然而，如果该命令包 (command packet) 具有对应的数据包 (data packet)，则方法 700 进行到步骤 710，其中数据仲裁器 (data arbiter) 610 确定与该选定命令包相对应的数据包是否可用于传输。如果是，则该方法进行到步骤 712，5 其中将选定的命令包和对应的数据包传输到目标客户端子系统 (destination client subsystem)。然而，如果与该选定命令包对应的数据包不可用于传输，则该命令包被暂停，并且可以选择不同的命令 50 包进行传输。




Although the method steps are described in conjunction with the systems of FIGS. 1, 2, 3A, 3B, and 3C, persons skilled in the art will understand that any system configured to perform the method steps, in any order, is within the scope of 55 the inventions.

> 
尽管结合图1、2、3A、3B和3C的系统描述了方法步骤 (method steps)，但本领域技术人员 (persons skilled in the art) 将理解，被配置为以任意顺序执行所述方法步骤的任何系统均落入55本发明的范围 (scope) 内。




One embodiment of the invention may be implemented as a program product for use with a computer system. The program(s) of the program product define functions of the embodiments (including the methods described herein) and ) can be contained on a variety of computer-readable storage media. Illustrative computer-readable storage media include, but are not limited to: (i) non-writable storage media (e.g., read-only memory devices within a computer such as CDROM disks readable by a CD-ROM drive, flash memory, 65 ROM chips or any type of solid-state non-volatile semiconductor memory) on which information is permanently stored; and (ii) writable storage media (e.g., floppy disks within a

> 
本发明的一个实施例可以被实现为一种用于计算机系统的程序产品 (program product)。该程序产品中的程序定义了各实施例的功能（包括本文所述的方法），并且可以包含在多种计算机可读存储介质 (computer-readable storage media) 上。示例性的计算机可读存储介质包括但不限于：(i) 不可写存储介质（例如，计算机内的只读存储器件，诸如可由CD-ROM驱动器读取的CDROM盘、闪存、65 ROM芯片或任何类型的固态非易失性半导体存储器），信息被永久地存储于其上；以及(ii) 可写存储介质（例如，软盘内的




US 9,098,383 B1

15 diskette drive or hard-disk drive or any type of solid-state random-access semiconductor memory) on which alterable information is stored.

> 
15 软盘驱动器 (diskette drive)、硬盘驱动器 (hard-disk drive) 或任何类型的固态随机存取半导体存储器 (solid-state random-access semiconductor memory)）上存储有可变更的信息 (alterable information)。




The invention has been described above with reference to specific embodiments. Persons skilled in the art, however, will understand that various modifications and changes may be made thereto without departing from the broader spirit and scope of the invention as set forth in the appended claims. The foregoing description and drawings are, accordingly, to be regarded in an illustrative rather than a restrictive sense.

> 
以上已参照具体实施例 (embodiment) 对本发明进行了描述。然而，本领域技术人员 (persons skilled in the art) 应当理解，在不脱离所附权利要求 (claims) 所阐述的本发明更宽泛的精神和范围的情况下，可以对其作出各种修改和变更。因此，上述描述和附图应被视为说明性的而非限制性的。




What is claimed is:

1. A method for transmitting data packets between a plurality of client subsystems, the method comprising:

> 
1. 一种用于在多个客户端子系统 (client subsystem) 之间传输数据包 (data packet) 的方法，所述方法包括：




receiving a plurality of higher-bandwidth data packets and a plurality of lower-bandwidth data packets from the plurality of client subsystems, wherein each higher-bandwidth data packet and each lower-bandwidth data packet is associated with a source client subsystem, one or more destination client subsystems and a data type, and wherein each client subsystem is associated with a plurality of different higher-bandwidth memory buffers for storing higher-bandwidth data packets and a plurality of different lower-bandwidth memory buffers for storing lower-bandwidth data packets;

> 
从所述多个客户端子系统 (client subsystem) 接收多个高带宽数据包 (higher-bandwidth data packet) 和多个低带宽数据包 (lower-bandwidth data packet)，其中每个高带宽数据包和每个低带宽数据包均与源客户端子系统、一个或多个目的客户端子系统以及数据类型 (data type) 相关联，并且其中每个客户端子系统均与用于存储高带宽数据包的多个不同的高带宽存储器缓冲区 (memory buffer) 以及用于存储低带宽数据包的多个不同的低带宽存储器缓冲区相关联；




storing the plurality of higher-bandwidth data packets and the plurality of lower-bandwidth data packets in memory buffers by:

> 
通过以下方式将多个高带宽数据包 (higher-bandwidth data packet) 和多个低带宽数据包 (lower-bandwidth data packet) 存储在内存缓冲区 (memory buffer) 中：




storing each higher-bandwidth data packet in a higher-bandwidth memory buffer associated with the source client subsystem associated with the higher-bandwidth data packet; and

> 
将每个高带宽数据包 (higher-bandwidth data packet) 存储在与该高带宽数据包相关联的源客户端子系统 (source client subsystem) 关联的高带宽内存缓冲器 (higher-bandwidth memory buffer) 中；以及




storing each lower-bandwidth data packet in a lower-bandwidth memory buffer associated with the source client subsystem associated with the lower-band- 35 width data packet; and

> 
将每个低带宽数据包 (lower-bandwidth data packet) 存储在与该低带宽数据包相关联的源客户端子系统 (source client subsystem) 相关联的低带宽存储器缓冲区 (lower-bandwidth memory buffer) 中；以及




at a first clock cycle, selecting a first higher-bandwidth data packet for transmission to the one or more destination client subsystems associated with the first higher-bandwidth data packet based on one or more pre-determined 40 conditions; or

> 
在第一时钟周期，基于一个或多个预定条件，选择第一高带宽数据包 (higher-bandwidth data packet) 以传输到与该第一高带宽数据包相关联的一个或多个目的地客户端子系统 (destination client subsystems)；或者




at a first clock cycle, selecting a first lower-bandwidth data packet for transmission to the one or more destination client subsystems associated with the first lower-bandwidth based on the one or more pre-determined condi- 45 tions, and, after the first clock cycle, determining whether a second higher-bandwidth data packet corresponding to the first lower-bandwidth data packet is available in the buffer memories for transmission.

> 
在第一时钟周期，基于一个或多个预定条件，选择第一低带宽数据包 (lower-bandwidth data packet) 以传输至与所述第一低带宽数据包相关联的一个或多个目的客户端子系统 (destination client subsystems)，并且在所述第一时钟周期之后，确定对应于所述第一低带宽数据包的第二高带宽数据包 (higher-bandwidth data packet) 是否在缓冲存储器 (buffer memories) 中可用于传输。




2. The method of claim 1, wherein the step of selecting the 50 first higher-bandwidth data packet comprises determining that the source client subsystem associated with the first higher-bandwidth data packet has a higher priority than the source client subsystem associated with the other higher-bandwidth data packets stored in the memory buffers.

> 
2. 如权利要求1所述的方法，其中，选择50第一高带宽数据包 (first higher-bandwidth data packet) 的步骤包括：确定与所述第一高带宽数据包相关联的源客户端子系统 (source client subsystem) 的优先级 (priority) 高于与存储于所述存储器缓冲区 (memory buffers) 中的其他高带宽数据包 (other higher-bandwidth data packets) 相关联的源客户端子系统。




3. The method of claim 1, wherein the step of selecting the first lower-bandwidth data packet comprises determining that the source client subsystem associated with the first lower-bandwidth data packet has a higher priority than the source client subsystem associated with the other lower-bandwidth data packets stored in the memory buffers.

> 
3. 根据权利要求1所述的方法，其中，选择第一低带宽数据包 (lower-bandwidth data packet) 的步骤包括：确定与所述第一低带宽数据包相关联的源客户端子系统 (source client subsystem) 的优先级高于与存储在存储器缓冲区 (memory buffers) 中的其他低带宽数据包相关联的源客户端子系统。




4. The method of claim 1, wherein the step of selecting the first higher-bandwidth data comprises determining that the data type associated with the first higher-bandwidth data packet has a higher priority than the data types associated with the other higher-bandwidth data packets stored in the memory buffers.

> 
4. 权利要求1所述的方法，其中，选择第一高带宽数据 (higher-bandwidth data) 的步骤包括：确定与所述第一高带宽数据包 (higher-bandwidth data packet) 相关联的数据类型 (data type) 具有比与存储在存储器缓冲区 (memory buffer) 中的其他高带宽数据包相关联的数据类型更高的优先级 (priority)。




16

5. The method of claim 1, wherein the step of selecting the first lower-bandwidth data packet comprises determining that the first lower-bandwidth data packet corresponds to a write command.

> 
5. 根据权利要求1所述的方法，其中，选择第一低带宽数据包 (lower-bandwidth data packet) 的步骤包括确定所述第一低带宽数据包对应于写命令 (write command)。




6. The method of claim 1, wherein the second higher-bandwidth data packet is available in the buffer memories for transmission and the method further comprising the step of selecting the second higher-bandwidth data packet associated with the first lower-bandwidth data packet for transmission.

> 
6. 根据权利要求1所述的方法，其中第二高带宽数据包 (higher-bandwidth data packet) 在缓冲存储器中可供传输，并且所述方法还包括以下步骤：选择与第一低带宽数据包 (lower-bandwidth data packet) 相关联的所述第二高带宽数据包进行传输。




7. The method of claim 1, wherein the second higher-bandwidth data packet is not available in the buffer memories for transmission and the method further comprising the step of stalling the transmission of the first lower-bandwidth data packet.

> 
7. 根据权利要求1所述的方法，其中，第二高带宽数据包 (higher-bandwidth data packet) 在缓冲存储器 (buffer memory) 中不可用于传输，并且所述方法还包括以下步骤：暂停 (stalling) 第一低带宽数据包 (lower-bandwidth data packet) 的传输。




8. The method of claim 1, wherein higher-bandwidth data packets associated with a high priority data type are stored in a dedicated memory buffer.

> 
8. 根据权利要求1所述的方法，其中与高优先级数据类型相关联的高带宽数据包存储在专用存储器缓冲区中。




9. The method of claim 1, wherein the memory buffers comprise multi-threaded first-in-first-out memory buffers.

> 
9. 根据权利要求1所述的方法，其中所述存储器缓冲器 (memory buffers) 包括多线程 (multi-threaded) 先进先出 (first-in-first-out) 存储器缓冲器 (memory buffers)。




10. The method of claim 1, wherein the higher-bandwidth data packets include data, and wherein the lower-bandwidth data packets include commands.

> 
10. 根据权利要求1所述的方法，其中所述高带宽数据包 (higher-bandwidth data packets) 包括数据 (data)，并且其中所述低带宽数据包 (lower-bandwidth data packets) 包括命令 (commands)。




11. A unified crossbar coupled to a plurality of client unit, 25 wherein the unified crossbar is configured to:

> 
11. 一种统一交叉开关 (unified crossbar)，耦合到多个客户端单元 (client unit)，25 其中所述统一交叉开关被配置为：




receive a plurality of higher-bandwidth data packets and a plurality of lower-bandwidth data packets from the plurality of client subsystems, wherein each higher-bandwidth data packet and each lower-bandwidth data packet is associated with a source client subsystem, one or more destination client subsystems and a data type, and wherein each client subsystem is associated with a plurality of different higher-bandwidth memory buffers for storing higher-bandwidth data packets and a plurality of different lower-bandwidth memory buffers for storing lower-bandwidth data packets;

> 
从所述多个客户端子系统 (client subsystem) 接收多个高带宽数据包 (higher-bandwidth data packet) 和多个低带宽数据包 (lower-bandwidth data packet)，其中每个高带宽数据包和每个低带宽数据包均与源客户端子系统 (source client subsystem)、一个或多个目的客户端子系统 (destination client subsystem) 以及数据类型 (data type) 相关联，并且其中每个客户端子系统与多个不同的用于存储高带宽数据包的高带宽内存缓冲区 (higher-bandwidth memory buffer) 以及多个不同的用于存储低带宽数据包的低带宽内存缓冲区 (lower-bandwidth memory buffer) 相关联；




store the plurality of higher-bandwidth data packets and the plurality of lower-bandwidth data packets in memory buffers by:

> 
将多个高带宽数据包 (higher-bandwidth data packets) 和多个低带宽数据包 (lower-bandwidth data packets) 存储到内存缓冲区 (memory buffers) 中，通过：




storing each higher-bandwidth data packet in a higher-bandwidth memory buffer associated with the source client subsystem associated with the higher-bandwidth data packet; and

> 
将每个高带宽数据包 (higher-bandwidth data packet) 存储在与该高带宽数据包相关联的源客户端子系统 (source client subsystem) 相关联的高带宽存储缓冲器 (higher-bandwidth memory buffer) 中；以及




storing each lower-bandwidth data packet in a lower-bandwidth memory buffer associated with the source client subsystem associated with the lower-bandwidth data packet; and

> 
将每个低带宽数据包 (lower-bandwidth data packet) 存储在与该低带宽数据包相关联的源客户端子系统 (source client subsystem) 相关联的低带宽存储缓冲区 (lower-bandwidth memory buffer) 中；以及




at a first clock cycle, select a first higher-bandwidth data packet for transmission to the one or more destination client subsystems associated with the first higher-bandwidth data packet based on one or more pre-determined conditions; or

> 
在第一时钟周期 (first clock cycle)，基于一个或多个预定条件 (pre-determined conditions)，选择第一高带宽数据包 (first higher-bandwidth data packet) 以传输至与该第一高带宽数据包相关联的一个或多个目的地客户端子系统 (destination client subsystems)；或者




at the first clock cycle, select a first lower-bandwidth data packet for transmission to the one or more destination client subsystems associated with the first lower-bandwidth based on the one or more pre-determined conditions, and, after the first clock cycle, determine whether a second higher-bandwidth data packet corresponding to the first lower-bandwidth data packet is available in the buffer memories for transmission.

> 
在第一时钟周期，基于一个或多个预定条件 (pre-determined condition)，选择第一低带宽数据包 (lower-bandwidth data packet) 以传输至与所述第一低带宽数据包相关联的一个或多个目的客户端子系统 (destination client subsystem)，并且在所述第一时钟周期之后，确定与所述第一低带宽数据包相对应的第二高带宽数据包 (higher-bandwidth data packet) 是否在缓冲存储器 (buffer memory) 中可用于传输。




12. The unified crossbar of claim 11, wherein, to select the first higher-bandwidth data packet, the unified crossbar is further configured to determine that the source client subsystem associated with the first higher-bandwidth data packet has a higher priority than the source client subsystem associated with the other higher-bandwidth data packets stored in the memory buffers.

> 
12. 根据权利要求11所述统一交叉开关单元，其中，为了选择所述第一高带宽数据包，所述统一交叉开关单元进一步配置为确定与所述第一高带宽数据包相关联的源客户端子系统比与存储在所述存储器缓冲器中的其他高带宽数据包相关联的源客户端子系统具有更高的优先级。




17

13. The unified crossbar of claim 11, wherein, to select the first lower-bandwidth data packet, the unified crossbar is further configured to determine that the source client subsystem associated with the first lower-bandwidth data packet has a higher priority than the source client subsystem associated with the other lower-bandwidth data packets stored in the memory buffers.

> 
13. 如权利要求11所述统一交叉开关单元 (unified crossbar)，其中，为选择第一低带宽数据包 (lower-bandwidth data packet)，所述统一交叉开关单元还被配置为确定：与所述第一低带宽数据包相关联的源客户端子系统 (source client subsystem) 的优先级高于与存储于所述存储器缓冲器中的其他低带宽数据包相关联的源客户端子系统。




14. The unified crossbar of claim 11, wherein, to select the first higher-bandwidth data, the unified crossbar is further configured to determine that the data type associated with the 10 first higher-bandwidth data packet has a higher priority than the data types associated with the other higher-bandwidth data packets stored in the memory buffers.

> 
14. 如权利要求 11 所述统一交叉开关 (unified crossbar)，其中，为选择第一高带宽数据 (first higher-bandwidth data)，所述统一交叉开关 (unified crossbar) 还被配置为确定与所述 10 第一高带宽数据包 (first higher-bandwidth data packet) 相关联的数据类型 (data type) 的优先级 (priority) 高于与存储于所述存储器缓冲区 (memory buffers) 中的其他高带宽数据包 (other higher-bandwidth data packets) 相关联的数据类型的优先级。




15. The unified crossbar of claim 11, wherein, to select the first lower-bandwidth data packet, the unified crossbar is 15 further configured to determine that the first lower-bandwidth data packet corresponds to a write command.

> 
15. 根据权利要求11所述统一交叉开关 (unified crossbar)，其中，为选择第一低带宽数据包 (first lower-bandwidth data packet)，所述统一交叉开关进一步被配置为确定所述第一低带宽数据包对应于写命令 (write command)。




16. The unified crossbar of claim 11, wherein the second higher-bandwidth data packet is available in the buffer memories for transmission, and the unified crossbar is further 2 configured to select the second higher-bandwidth data packet associated with the first lower-bandwidth data packet for transmission.

> 
16. 根据权利要求11所述统一交叉开关单元 (unified crossbar)，其中第二高带宽数据包 (higher-bandwidth data packet) 在缓冲存储器 (buffer memories) 中可用于传输，并且所述统一交叉开关单元进一步被配置为选择与第一低带宽数据包 (lower-bandwidth data packet) 相关联的所述第二高带宽数据包进行传输。




17. The unified crossbar of claim 11, wherein the second higher-bandwidth data packet is not available in the buffer 2 memories for transmission, and the unified crossbar is further configured to stall the transmission of the first lower-bandwidth data packet.

> 
17. 如权利要求11所述的统一交叉开关单元 (unified crossbar)，其中，第二高带宽数据包 (higher-bandwidth data packet) 在缓冲器2存储器 (buffer 2 memories) 中不可用于传输，并且所述统一交叉开关单元进一步被配置为暂停 (stall) 第一低带宽数据包 (lower-bandwidth data packet) 的传输。




18. The unified crossbar of claim 11, wherein higher-bandwidth data packets associated with a high priority data type 30 are stored in a dedicated memory buffer.

> 
18. 根据权利要求11所述统一交叉开关 (unified crossbar)，其中与高优先级数据类型 (data type) 30相关联的高带宽数据包 (higher-bandwidth data packet) 存储于专用存储器缓冲区 (dedicated memory buffer) 中。
