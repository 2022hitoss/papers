## (12) United States Patent Khodakovsky et al.

(10) Patent No.: US 10,430,915 B2 (45) Date of Patent: Oct. 1, 2019

> 
(10) 专利号：US 10,430,915 B2 (45) 专利日期：2019年10月1日




(54) MULTI-GPU FRAME RENDERING

> 
(54) 多GPU帧渲染




(71) Applicant: NVIDIA Corporation, Santa Clara, CA (US)

> 
(71) 申请人：NVIDIA Corporation，美国加利福尼亚州圣克拉拉




(72) Inventors: Andrei Khodakovsky, Belmont, CA

> 
(72) 发明人：Andrei Khodakovsky，加利福尼亚州贝尔蒙特




(US); Kirill A. Dmitriev, Santa Clara, CA (US); Rouslan L. Dimitrov, Santa Clara, CA (US); Tzyywei Hwang, San Jose, CA (US); Wishwesh Anil

> 
(美国); Kirill A. Dmitriev，加州圣克拉拉 (Santa Clara, CA) (美国); Rouslan L. Dimitrov，加州圣克拉拉 (Santa Clara, CA) (美国); Tzyywei Hwang，加州圣何塞 (San Jose, CA) (美国); Wishwesh Anil




Gandhi, Sunnyvale, CA (US); Lacky Vasant Shah, Los Altos Hills, CA (US)

> 
甘地 (Gandhi)，美国加利福尼亚州桑尼维尔 (Sunnyvale, CA, US)；拉基·瓦桑特·沙阿 (Lacky Vasant Shah)，美国加利福尼亚州洛斯阿尔托斯山 (Los Altos Hills, CA, US)




(73) Assignee: NVIDIA Corporation, Santa Clara, CA (US)

> 
(73) 受让人：NVIDIA Corporation，Santa Clara，CA (US)




(*) Notice: Subject to any disclaimer, the term of this patent is extended or adjusted under 35 U.S.C. 154(b) by 25 days.

> 
(*) 注意：受任何免责声明 (disclaimer) 约束，本专利 (patent) 的期限根据35 U.S.C. 154(b) 延长或调整了25天。




(21) Appl. No.: 15/879,377

(22) Filed: Jan. 24, 2018

(65) Prior Publication Data

US 2019/0206018 A1 Jul. 4, 2019

> 
US 2019/0206018 A1 2019年7月4日




Related U.S. Application Data

(63) Continuation-in-part of application No. 15/857,330, filed on Dec. 28, 2017.

> 
(63) 申请号15/857,330、于2017年12月28日提交的申请的部分继续申请。




(51) Int. Cl.

G06T 1/60 (2006.01)

G06T 1/20 (2006.01)

G06T 15/00 (2011.01)

(52) U.S. Cl.

CPC ................. G06T 1/20 (2013.01); G06T 1/60

> 
合作专利分类 (CPC) ................. G06T 1/20 (2013.01); G06T 1/60




(2013.01); G06T 15/005 (2013.01); G06T

> 
(2013.01)；G06T 15/005 (2013.01)；G06T




2200/24 (2013.01); G06T 2210/52 (2013.01)

> 
2200/24 (2013.01)；G06T 2210/52 (2013.01)




(58) Field of Classification Search

> 
(58) 分类检索领域




CPC .... G09G 5/363; G09G 5/393; G09G 2360/06;

> 
CPC .... G09G 5/363；G09G 5/393；G09G 2360/06；




G06F 3/14; G06F 13/1663; G06F 9/5016;

> 
G06F 3/14；G06F 13/1663；G06F 9/5016；




G06T 1/20

See application file for complete search history.

> 
参见申请文件 (application file) 以了解完整检索历史 (complete search history)。




(56) References Cited

U.S. PATENT DOCUMENTS

2011/0057939 A1* 3/2011 Glen G06F 3/14

> 
2011/0057939 A1* 3/2011 Glen G06F 3/14




345/522

2011/0210976 A1* 9/2011 Diard G06F 9/455

> 
2011/0210976 A1* 9/2011 Diard G06F 9/455




345/522

2014/0176586 A1* 6/2014 Gruber G06F 12/0607

> 
2014/0176586 A1* 6/2014 Gruber G06F 12/0607




345/533

2014/0344528 A1* 11/2014 Kini G06F 13/1663

> 
2014/0344528 A1* 11/2014 Kini G06F 13/1663




711/151

* cited by examiner

Primary Examiner - Hau H Nguyen

> 
主审查员 - Hau H Nguyen




(74) Attorney, Agent, or Firm - Leydig, Voit & Mayer, Ltd.

> 
(74) 代理人、代理机构或律师事务所 - Leydig, Voit & Mayer, Ltd.




(57) ABSTRACT

One or more copy commands are scheduled for locating one or more pages of data in a local memory of a graphics processing unit (GPU) for more efficient access to the pages of data during rendering. A first processing unit that is coupled to a first GPU receives a notification that an access request count has reached a specified threshold. The first processing unit schedules a copy command to copy the first page of data to a first memory circuit of the first GPU from a second memory circuit of the second GPU. The copy command is included within a GPU command stream.

> 
一个或多个复制命令（copy command）被调度，用于将一个或多个数据页面（page of data）定位到图形处理单元（GPU）的本地存储器（local memory）中，以便在渲染（rendering）期间更高效地访问这些数据页面。与第一GPU耦合的第一处理单元（processing unit）接收通知，该通知指示访问请求计数（access request count）已达到指定阈值（threshold）。第一处理单元调度一个复制命令，以将第一数据页面从第二GPU的第二存储电路（memory circuit）复制到第一GPU的第一存储电路。该复制命令被包含在GPU命令流（GPU command stream）内。




19 Claims, 16 Drawing Sheets

![0_568_1541_645_644_0.jpg](images/US10430915/0_568_1541_645_644_0.jpg)

U.S. Patent Oct. 1, 2019 Sheet 1 of 16

> 
美国专利 2019年10月1日 第1页，共16页




![1_335_626_904_1044_0.jpg](images/US10430915/1_335_626_904_1044_0.jpg)

Fig. 1A

U.S. Patent Oct. 1, 2019 Sheet 2 of 16 US 10,430,915 B2

> 
美国专利 (U.S. Patent) 2019年10月1日 第2页，共16页 US 10,430,915 B2




110

![2_340_742_885_813_0.jpg](images/US10430915/2_340_742_885_813_0.jpg)

Fig. 1B

U.S. Patent Oct. 1, 2019 Sheet 3 of 16 US 10,430,915 B2

> 
美国专利 2019 年 10 月 1 日 第 3 页（共 16 页） US 10,430,915 B2




120

![3_338_834_892_710_0.jpg](images/US10430915/3_338_834_892_710_0.jpg)

Fig. 1C

U.S. Patent Oct. 1, 2019 Sheet 4 of 16

> 
美国专利 2019年10月1日 第4页（共16页）




![4_282_420_1230_1503_0.jpg](images/US10430915/4_282_420_1230_1503_0.jpg)

Fig. 1D

U.S. Patent Oct. 1, 2019 Sheet 5 of 16 US 10,430,915 B2

> 
美国专利 2019年10月1日 第5页，共16页 US 10,430,915 B2




![5_281_696_1220_1034_0.jpg](images/US10430915/5_281_696_1220_1034_0.jpg)

Fig. 1E

U.S. Patent Oct. 1, 2019 Sheet 6 of 16

> 
美国专利 2019年10月1日 第6页，共16页




![6_269_387_1250_1551_0.jpg](images/US10430915/6_269_387_1250_1551_0.jpg)

Fig. 1F

U.S. Patent Oct. 1, 2019 Sheet 7 of 16 US 10,430,915 B2

> 
美国专利 2019年10月1日 第7页，共16页 US 10,430,915 B2




![7_244_620_1287_999_0.jpg](images/US10430915/7_244_620_1287_999_0.jpg)

Fig. 1G

U.S. Patent Oct. 1, 2019 Sheet 8 of 16

> 
美国专利 (U.S. Patent) 2019年10月1日 第8页（共16页）




![8_290_386_1211_1572_0.jpg](images/US10430915/8_290_386_1211_1572_0.jpg)

Fig. 2

U.S. Patent Oct. 1, 2019 Sheet 9 of 16

> 
美国专利 2019年10月1日 第9页，共16页




![9_284_411_1233_1458_0.jpg](images/US10430915/9_284_411_1233_1458_0.jpg)

Fig. 3A

Sheet 10 of 16

![10_285_403_1222_1447_0.jpg](images/US10430915/10_285_403_1222_1447_0.jpg)

Fig. 3B

Oct. 1, 2019 Sheet 11 of 16

![11_448_489_880_1286_0.jpg](images/US10430915/11_448_489_880_1286_0.jpg)

Fig. 4

Sheet 12 of 16

![12_327_260_796_1731_0.jpg](images/US10430915/12_327_260_796_1731_0.jpg)

500

Fig. 5

Sheet 13 of 16

![13_503_285_814_1770_0.jpg](images/US10430915/13_503_285_814_1770_0.jpg)

Fig. 6

Oct. 1, 2019 Sheet 14 of 16

![14_588_282_670_737_0.jpg](images/US10430915/14_588_282_670_737_0.jpg)

Fig. 7A

![14_351_1272_1092_788_0.jpg](images/US10430915/14_351_1272_1092_788_0.jpg)

Fig. 7B

U.S. Patent Oct. 1, 2019 Sheet 15 of 16

> 
美国专利 2019年10月1日 第15页，共16页




704

![15_375_928_937_669_0.jpg](images/US10430915/15_375_928_937_669_0.jpg)

Fig. 7C

U.S. Patent Oct. 1, 2019 Sheet 16 of 16

> 
美国专利 2019年10月1日 第16页（共16页）




![16_325_476_1131_1255_0.jpg](images/US10430915/16_325_476_1131_1255_0.jpg)

Fig. 8

1 MULTI-GPU FRAME RENDERING

CLAIM OF PRIORITY

This application is a continuation-in-part of U.S. NonProvisional application Ser. No. 15/857,330 titled "MULTI-GPU FRAME RENDERING," filed Dec. 28, 2017, the entire contents of which is incorporated herein by reference.

> 
本申请是美国非临时申请第15/857,330号（题为“多GPU (graphics processing unit) 帧渲染”）的部分继续申请，该申请于2017年12月28日提交，其全部内容通过引用并入本文。




## FIELD OF THE INVENTION

The present invention relates to image rendering, and more particularly to frame rendering with multiple graphics processing units.

> 
本发明涉及图像渲染，更具体地涉及使用多个图形处理器 (GPU) 进行帧渲染。




## BACKGROUND

Two key performance metrics in a graphics rendering system are frame rate and latency. In many applications, such as augmented reality, reducing latency is very important for a realistic user experience. Alternate frame rendering (AFR) can improve frame rate by assigning alternate frames to a corresponding alternate graphics processing unit (GPU). However, AFR does not typically improve latency and can cause performance degradation in applications with interframe data dependencies. Split-frame rendering (SFR) is another technique that can improve frame rate for certain applications. However, SFR is impractical with modern workloads. Furthermore, both AFR and SFR impose certain computational and run-time restrictions that limit applicability to many current graphics applications. Thus, there is a need for addressing these issues and/or other issues associated with the prior art.

> 
图形渲染系统中的两个关键性能指标是帧率 (frame rate) 和延迟 (latency)。在许多应用中，例如增强现实 (augmented reality)，降低延迟对于获得逼真的用户体验非常重要。交替帧渲染 (alternate frame rendering, AFR) 可以通过将交替的帧分配给相应的交替图形处理器 (graphics processing unit, GPU) 来提高帧率。然而，AFR 通常不能改善延迟，并且在具有帧间数据依赖 (interframe data dependencies) 的应用中可能导致性能下降。分帧渲染 (split-frame rendering, SFR) 是另一种可以为某些应用提高帧率的技术。然而，SFR 在现代工作负载中并不实用。此外，AFR 和 SFR 都施加了某些计算和运行时限制 (run-time restrictions)，从而限制了其对许多当前图形应用的适用性。因此，需要解决这些问题和/或与现有技术 (prior art) 相关的其他问题。




## SUMMARY

A method, computer readable medium, and system are disclosed for rendering graphics frames using multiple graphics processing units (GPUs). The method schedules one or more copy commands for locating one or more pages of data in local memory of a graphics processing unit (GPU) for more efficient access to the pages of data during rendering. The method comprises receiving, by a first processing unit coupled to a first GPU, a notification that an access request count has reached a specified threshold, scheduling, by the first processing unit, a copy command to copy the first page of data to a first memory circuit of the first GPU from a second memory circuit of the second GPU, and including, by the first processing unit, the copy command within a GPU command stream. In one embodiment, the access request count indicates a number of access requests generated by the first GPU targeting a first page of data residing at a second GPU. Furthermore, the first page of data is copied to the first memory circuit through a data link coupled to the first GPU and the second GPU.

> 
公开了一种使用多个图形处理器 (GPU) 渲染图形帧的方法、计算机可读介质和系统。该方法调度一个或多个复制命令 (copy command)，用于将一个或多个数据页 (page of data) 定位到图形处理器 (GPU) 的本地存储器 (local memory) 中，以便在渲染期间更高效地访问这些数据页。该方法包括：由与第一 GPU 耦合的第一处理单元 (processing unit) 接收访问请求计数 (access request count) 已达到指定阈值的通知；由第一处理单元调度复制命令，以将第一数据页从第二 GPU 的第二存储电路 (memory circuit) 复制到第一 GPU 的第一存储电路；以及由第一处理单元将该复制命令包括在 GPU 命令流 (GPU command stream) 内。在一个实施例中，访问请求计数指示由第一 GPU 生成的、指向驻留在第二 GPU 处的第一数据页的访问请求数量。此外，第一数据页通过耦合到第一 GPU 和第二 GPU 的数据链路 (data link) 被复制到第一存储电路。




The computer readable medium includes instructions that, when executed by a processing unit, perform the method. Furthermore, the system includes circuitry configured to perform the method.

> 
计算机可读介质 (computer readable medium) 包括指令，所述指令在由处理单元 (processing unit) 执行时执行所述方法。此外，所述系统包括配置为执行所述方法的电路 (circuitry)。




## BRIEF DESCRIPTION OF THE DRAWINGS

FIG. 1A illustrates a flowchart of a method for notifying a driver that a request count has reached a specified threshold, in accordance with one embodiment;

> 
图1A示出了根据一个实施例的用于通知驱动程序 (driver) 请求计数 (request count) 已达到指定阈值 (specified threshold) 的方法的流程图；




FIG. 1B illustrates a flowchart of a method for accessing a page of copied data, in accordance with one embodiment;

> 
图 1B 示出了根据一个实施例的用于访问复制数据页 (page) 的方法的流程图；




2

FIG. 1C illustrates a flowchart of a method for scheduling a copy command for a page of data, in accordance with one embodiment;

> 
图1C示出了根据一个实施例的用于调度针对一页数据的复制命令的方法的流程图；




FIG. 1D illustrates a technique for allocating rendering work based on a screen space checkerboard pattern, in accordance with one embodiment;

> 
图1D示出了根据一个实施例的、基于屏幕空间棋盘格图案 (screen space checkerboard pattern) 分配渲染工作的技术；




FIG. 1E illustrates a system for transmitting compressed data through a high-speed data link, in accordance with one embodiment;

> 
图 1E 示出了根据一个实施例的用于通过高速数据链路 (high-speed data link) 传输压缩数据的系统；




FIG. 1F illustrates a system comprising hardware counters for accumulating access request counts within a graphics processing unit, in accordance with one embodiment;

> 
图1F示出根据一个实施例的一种系统，该系统包括用于在图形处理单元 (graphics processing unit) 内累积访问请求计数的硬件计数器 (hardware counters)；




FIG. 1G illustrates an exemplary chronology for copying and accessing pages of data, in accordance with one embodi- 15 ment;

> 
图1G示出了根据一个实施例的用于复制和访问数据页 (pages of data) 的示例性时序 (chronology)；




FIG. 2 illustrates a parallel processing unit, in accordance with one embodiment;

> 
图2示出了根据一个实施例的并行处理单元 (parallel processing unit)；




FIG. 3A illustrates a general processing cluster of the parallel processing unit of FIG. 2, in accordance with one 20 embodiment;

> 
图3A示出了根据一个实施例的图2的并行处理单元 (parallel processing unit) 的通用处理集群 (general processing cluster)；




FIG. 3B illustrates a partition unit of the parallel processing unit of FIG. 2, in accordance with one embodiment;

> 
根据一个实施例，图3B示出了图2的并行处理单元 (parallel processing unit) 的分区单元 (partition unit)；




FIG. 4 illustrates the streaming multi-processor of FIG. 3A, in accordance with one embodiment;

> 
图4根据一个实施例示出了图3A的流式多处理器 (streaming multi-processor)；




FIG. 5 illustrates an exemplary system in which the various architecture and/or functionality of the various previous embodiments may be implemented;

> 
图 5 示出了可在其中实现前述各实施例的各种架构和/或功能的示例性系统；




FIG. 6 is a conceptual diagram of a graphics processing pipeline implemented by the parallel processing unit of FIG. 30 2, in accordance with one embodiment;

> 
图6是根据一个实施例的、由图30 2的并行处理单元(parallel processing unit, PPU)实施的图形处理管线(graphics processing pipeline)的概念图；




FIG. 7A is a conceptual diagram of a two processor configuration, in accordance with one embodiment;

> 
图7A是根据一个实施例的双处理器配置的概念图；




FIG. 7B is a conceptual diagram of a four processor configuration, in accordance with one embodiment;

> 
图7B是根据一个实施例的四处理器配置的概念图；




FIG. 7C is a conceptual diagram of a second four processor configuration, in accordance with one embodiment; and

> 
图7C是根据一个实施例的第二四处理器配置（four processor configuration）的概念图（conceptual diagram）；以及




FIG. 8 illustrates a flowchart of a method 800 for managing GPU operation, in accordance with one embodiment.

> 
图8示出了根据一个实施例的用于管理图形处理器 (GPU) 操作的方法800的流程图。




40

## DETAILED DESCRIPTION

As described further herein, distributing rendering on multiple GPUs reduces rendering latency and provides a 45 general and scalable GPU computation environment relative to conventional techniques. In particular, rendering on multiple GPUs provides a more general and scalable GPU computation environment than conventional split frame rendering (SFR) or alternate frame rendering (AFR) techniques.

> 
如本文进一步所述，相较于传统技术，在多个 GPU 上分布渲染可降低渲染延迟，并提供通用的、可扩展的 GPU 计算环境 45。具体而言，相较于传统的分割帧渲染（split frame rendering, SFR）或交替帧渲染（alternate frame rendering, AFR）技术，在多个 GPU 上进行渲染可提供更加通用且可扩展的 GPU 计算环境。




In one embodiment, two or more GPUs are configured to operate as peers, with one peer able to access data (e.g., surfaces) in local memory of another peer through a high-speed data link (e.g., NVLINK, high-speed data link 150 of FIG. 1E). For example, a first GPU of the two or more GPUs 55 may perform texture mapping operations using surface data residing remotely within a memory of a second GPU of the two or more GPUs. Based on remote memory access tracking data, the remote surface data may be copied to the local memory of the first GPU because bandwidth and/or latency 60 of the high-speed data link may be inferior to that of a local memory interface. In certain embodiments, a given frame to be rendered is partitioned into regions (e.g., rectangular regions) forming a checkerboard pattern, with non-overlapping adjacent regions sharing a common edge in the check- 65 erboard pattern generally assigned to different GPUs. In other embodiments, the frame is partitioned into regions that may overlap by one or more pixels (e.g., to trade off

> 
在一个实施例中，两个或更多个图形处理单元 (GPU, graphics processing unit) 被配置为以对等体 (peer) 方式操作，其中一个对等体能够通过高速数据链路 (例如 NVLINK、图 1E 的高速数据链路 150) 访问另一个对等体的本地存储器 (local memory) 中的数据 (例如表面 (surface))。例如，两个或更多个 GPU 55 中的第一 GPU 可以使用驻留在两个或更多个 GPU 中的第二 GPU 的存储器内远端的表面数据来执行纹理映射 (texture mapping) 操作。基于远程存储器访问跟踪数据 (remote memory access tracking data)，该远端表面数据可被复制到第一 GPU 的本地存储器，因为高速数据链路的带宽 (bandwidth) 和/或延迟 (latency) 60 可能劣于本地存储器接口 (local memory interface)。在某些实施例中，要渲染的给定帧 (frame) 被划分为形成棋盘格图案 (checkerboard pattern) 65 的区域 (例如矩形区域 (rectangular regions))，在棋盘格图案中，共享公共边的非重叠相邻区域通常被分配给不同的 GPU。在其他实施例中，帧被划分为可能重叠一个或多个像素 (pixel) 的区域 (例如以权衡




3 redundant computation for potentially reduced inter-processor communication). For large surfaces, the regions are aligned to memory page boundaries for render targets and distributed textures. In one embodiment, the number of regions is dynamically determined and updated for new frames to reduce remote transfers and provide overall load balancing among the two or more GPUs. The rectangles are rendered separately by the different GPUs for the frame and combined to form a complete frame in a frame buffer. In one embodiment, the frame buffer is located in local memory for one of the two or more GPUs.

> 
3 冗余计算，以潜在地减少处理器间通信（inter-processor communication）。

对于大型表面（surface），这些区域针对渲染目标（render target）和分布式纹理（distributed texture）与内存页边界（memory page boundary）对齐。在一个实施例中，区域的数量被动态确定并针对新帧进行更新，以减少远程传输（remote transfer）并在两个或更多GPU之间提供整体负载均衡（load balancing）。这些矩形由不同的GPU针对该帧分别渲染，并合并以在帧缓冲器（frame buffer）中形成完整帧。在一个实施例中，帧缓冲器位于两个或更多GPU之一的本地存储器（local memory）中。




In certain embodiments, primitives (e.g., represented by primitive commands) for rendering the frame are transmitted to the two or more GPUs, and hardware circuits therein provide clip windows used to select which of the primitives are included in a given checkerboard rectangle. Non-selected primitives are discarded early to reduce GPU resource utilization. In one embodiment, complete primitive discard is accelerated at a primitive engine, where a given triangle bounding box is tested for intersection with a currently active ownership region (e.g., a rectangle in the checkerboard pattern that is assigned to a given GPU). Such primitive discard can be performed by hardware logic circuits, which may be positioned in a rendering pipeline after a position transform pipeline stage. In one embodiment, the transformed attributes of a discarded triangle are not written into memory and the triangle is not rasterized, thereby saving both processing cycles and memory bandwidth. In one embodiment, pixel-exact discard is implemented in a rasterizer circuit or a rasterizer shader function.

> 
在某些实施例中，用于渲染帧的图元 (primitive)（例如，由图元命令表示）被传输至两个或更多GPU，并且其中的硬件电路提供裁剪窗口 (clip windows)，用于选择哪些图元被包含在给定的棋盘格矩形 (checkerboard rectangle) 中。未被选中的图元会被提前丢弃，以降低GPU资源利用率。在一个实施例中，完全图元丢弃 (complete primitive discard) 在图元引擎 (primitive engine) 处得到加速，其中对给定三角形的包围盒 (triangle bounding box) 与当前活动的归属区域 (ownership region)（例如，棋盘格图案 (checkerboard pattern) 中分配给给定GPU的一个矩形）进行相交测试。此类图元丢弃可由硬件逻辑电路执行，这些电路可位于渲染管线 (rendering pipeline) 中位置变换管线阶段 (position transform pipeline stage) 之后。在一个实施例中，被丢弃三角形的变换后属性 (transformed attributes) 不会写入内存，且该三角形不会进行光栅化 (rasterized)，从而节省处理周期和内存带宽 (memory bandwidth)。在一个实施例中，像素精确丢弃 (pixel-exact discard) 在光栅化器电路 (rasterizer circuit) 或光栅化器着色器函数 (rasterizer shader function) 中实现。




Each of the two or more GPUs render selected primitives within assigned regions. Rendering may include multiple rendering passes, and results from one rendering pass stored in one or more surfaces may be used by the two or more GPUs for one or more subsequent rendering passes. Rendering a given pass for an assigned region on a first GPU may require remote data from a second GPU. The remote data can be fetched on demand from the second (remote) GPU in response to a request by the first GPU, or the remote data can be copied asynchronously in advance of an anticipated request to potentially achieve a lower overall latency. In many common scenarios, sequentially rendered frames are self-similar and a memory access request pattern for one frame is substantially replicated in a subsequent frame, making each frame a good predictor of access patterns in a subsequent frame. For example, two sequential frames may include substantially the same command primitives, with each generating substantially the same memory access requests while being rendered. Consequently, an access pattern observed in connection with executing a first command stream to render a first frame may be used to anticipate which blocks of memory should be copied in advance of executing a second command stream to render a second frame. In certain embodiments, data within memory pages is stored in a compressed format and remote data is copied in the compressed format to reduce overall utilization of the high-speed data link.

> 
所述两个或更多个 GPU 中的每一个在分配的区域 (region) 内渲染选定的图元 (primitive)。渲染可以包括多个渲染通道 (rendering pass)，并且一个渲染通道存储在一个或多个表面 (surface) 中的结果可由所述两个或更多个 GPU 用于一个或多个后续渲染通道。在第一 GPU 上为分配的区域渲染给定通道可能需要来自第二 GPU 的远程数据 (remote data)。该远程数据可以响应于第一 GPU 的请求而从第二（远程）GPU 按需获取，或者该远程数据可以在预期请求之前被异步复制，以潜在地实现更低的总体延迟 (latency)。在许多常见场景中，顺序渲染的帧是自相似的，并且一帧的存储访问请求模式 (memory access request pattern) 在后续帧中被基本复制，使得每一帧成为后续帧中访问模式的良好预测器。例如，两个顺序帧可以包括基本相同的命令图元，每个命令图元在被渲染时生成基本相同的存储访问请求。因此，与执行第一命令流 (command stream) 以渲染第一帧相关地观察到的访问模式可用于预期在执行第二命令流以渲染第二帧之前应提前复制哪些存储块。在某些实施例中，存储页面 (memory page) 内的数据以压缩格式存储，并且远程数据以该压缩格式被复制，以减少对高速数据链路 (high-speed data link) 的总体使用。




FIG. 1A illustrates a flowchart of a method 100 for notifying a driver that a request count has reached a specified threshold, in accordance with one embodiment. Although the method 100 is described in conjunction with the systems of FIGS. 2-7, any processing system that implements method 100 is within the scope and spirit of embodiments of the present disclosure. In various embodiments, method 100 is implemented in the context of a graphics system, configured to render graphics frames from scene information comprising graphics primitives. One or more operations of

> 
图1A示出了根据一个实施例的用于通知驱动程序请求计数已达到指定阈值的方法100的流程图。尽管方法100是结合图2-7的系统进行描述的，但任何实现方法100的处理系统都处于本公开实施例的范围和精神之内。在各种实施例中，方法100在图形系统的上下文中实现，该图形系统被配置为根据包括图形图元 (graphics primitives) 的场景信息来渲染图形帧。以下一项或多项操作：




4 the method 100 may be performed by task-specific circuitry or by a combination of task-specific circuitry and general-purpose processing units. In one embodiment, method 100 is performed by a processing system, which may include a general purpose central processing unit (CPU), a parallel (PPU), such as PPU 200 of FIG. 2, or any combination thereof.

> 
4 方法 100 可由任务专用电路 (task-specific circuitry) 执行，或由任务专用电路与通用处理单元 (general-purpose processing units) 的组合执行。在一个实施例中，方法 100 由处理系统 (processing system) 执行，该处理系统可包括通用中央处理单元 (CPU)、并行处理单元 (PPU)（例如图 2 的 PPU 200），或其任意组合。




In one embodiment, the processing system includes a first GPU that is directly coupled to a first memory circuit, and 10 a second GPU that is directly coupled to a second memory circuit. Furthermore, the first GPU is coupled to the second GPU through the high-speed data link. In one embodiment, the high-speed data link provides atomic peer access operations, and transfers data at a rate of at least one gigabyte per 15 second. The first memory circuit is not directly coupled to the second GPU and the second memory circuit is not directly coupled to the first GPU.

> 
在一个实施例中，处理系统包括直接耦合到第一存储器电路的第一 GPU（图形处理器，graphics processing unit），以及 10 直接耦合到第二存储器电路的第二 GPU。此外，第一 GPU 通过高速数据链路（high-speed data link）耦合到第二 GPU。在一个实施例中，该高速数据链路提供原子对等访问（atomic peer access）操作，并且以每秒至少一吉字节的速率传输数据 15。第一存储器电路不直接耦合到第二 GPU，并且第二存储器电路不直接耦合到第一 GPU。




At step 102, the first GPU generates one or more first memory access requests in connection with rendering a first primitive (e.g., executing a first primitive command) of the first command stream, where at least one of the first memory access requests targets a first page of data that physically resides within the second memory circuit. In this context, the first primitive is associated with a first frame.

> 
在步骤102中，第一GPU结合渲染第一命令流（command stream）的第一图元（primitive）（例如，执行第一图元命令）生成一个或多个第一存储器访问请求（memory access request），其中至少一个第一存储器访问请求以物理上驻留于第二存储器电路（memory circuit）内的第一页数据（page of data）为目标。在此上下文中，第一图元与第一帧（frame）相关联。




At step 104, the first GPU requests the first page of data through the high-speed data link. The request may include, without limitation, a read access request. To anticipate which pages of data should be copied in advance from a remote memory to a first memory that is local to the first GPU, 30 remote memory accesses are tracked within each GPU. Specifically, hardware counters are configured to count access requests to different pages of data in memory and report high-traffic pages to a GPU driver. The hardware counters (registers) can be configured to selectively accu- 35 mulate (by incrementing) access requests to different remote pages while the frame (current frame) is being rendered. For example, the hardware counters can be configured to selectively accumulate access requests only for certain contexts or sub-contexts of a specified rendering pass. A given counter can be restricted to accumulating access requests for a specific rendering pass and may be reset at the start of the rendering pass. In one embodiment, the hardware counters each include a programmable address range for accumulating an access request count. Only an access request with an address within the programmable address range can cause any given hardware counter to increment.

> 
在步骤104，第一GPU（图形处理单元，graphics processing unit）通过高速数据链路（high-speed data link）请求第一数据页（page of data）。该请求可以包括但不限于读访问请求（read access request）。为了预期哪些数据页应提前从远程内存（remote memory）复制到第一GPU本地的第一存储器，在每个GPU内跟踪远程内存访问30。具体地，硬件计数器（hardware counters）被配置为对内存中不同数据页的访问请求进行计数，并向GPU驱动程序（GPU driver）报告高流量页（high-traffic pages）。硬件计数器（寄存器）可以被配置为在渲染帧（当前帧）时选择性地累加（通过递增）对远程页（remote pages）的访问请求35。例如，硬件计数器可以被配置为仅针对指定渲染通道（rendering pass）的某些上下文或子上下文（contexts or sub-contexts）选择性地累加访问请求。给定计数器可以被限制为累加特定渲染通道的访问请求，并且可以在该渲染通道开始时被重置。在一个实施例中，每个硬件计数器包括用于累加访问请求计数（access request count）的可编程地址范围（programmable address range）。只有地址位于可编程地址范围内的访问请求才能使得任何给定硬件计数器递增。




At step 106, a register circuit (e.g. hardware counter) accumulates an access request count for the first page of data. For example, each access to the first page of data may 50 cause the register circuit to increment an accumulated count by one. In one embodiment, the count is initialized at an integer value of $\mathrm{N}$ and the count decremented by one for each access. In another embodiment, the count is initialized (e.g., to zero) and incremented until reaching a programmed 55 threshold count.

> 
在步骤106，寄存器电路 (register circuit)（例如硬件计数器 (hardware counter)）为第一页数据 (first page of data)累计访问请求计数。例如，每次对第一页数据的访问可 50 使寄存器电路将累计计数增加一。在一个实施例中，计数被初始化为整数值 $\mathrm{N}$，并且每次访问使计数减一。在另一实施例中，计数被初始化（例如初始化为零），并递增直到达到编程的 55 阈值计数。




In one embodiment, when an access count for a particular remote page exceeds a certain threshold, the GPU driver is notified and an identifier for the page (e.g., address and rendering pass) is added to a collection of high-traffic pages. The GPU driver may be configured to schedule high-traffic pages to be copied (e.g., using a hardware copy engine) from the local memory of one GPU that writes the pages to a local memory of a second GPU that reads the high-traffic pages. With the high-traffic pages copied to the local memory of the 65 second GPU, remote traffic can be reduced. By separating access counts according to rendering pass, the GPU driver is better able to schedule when a particular page is copied in

> 
在一个实施例中，当针对某个特定远程页面 (remote page) 的访问计数超过某个阈值 (threshold) 时，GPU 驱动程序 (GPU driver) 被通知，并且该页面的标识符 (identifier)（例如地址 (address) 和渲染通道 (rendering pass)）被添加到高流量页面 (high-traffic pages) 的集合中。GPU 驱动程序可以被配置为调度高流量页面，使其（例如使用硬件复制引擎 (hardware copy engine)）从写入这些页面的一个 GPU 的本地内存 (local memory) 复制到读取这些高流量页面的第二 GPU（65）的本地内存中。在将高流量页面复制到第二 GPU（65）的本地内存后，远程流量 (remote traffic) 可以被减少。通过根据渲染通道分离访问计数，GPU 驱动程序能够更好地调度在何时复制某个特定页面。




5 the overall sequence of rendering for a given frame. Furthermore, by restricting which contexts are counted, the hardware counters can be allocated more efficiently.

> 
5 给定帧 (frame) 的整体渲染顺序。此外，通过限制所计数的上下文 (context)，可以更高效地分配硬件计数器 (hardware counter)。




At step 108, the first GPU notifies a driver that the access request count has reached a specified threshold (i.e., a threshold value). The driver may comprise a software driver configured to execute in any technically feasible position within a given system architecture. For example, the driver may execute within a central processing unit (CPU) responsible for managing the operation of the first GPU and the second GPU.

> 
在步骤108处，第一 GPU 通知驱动程序 (driver)：访问请求计数已达到指定阈值（即阈值）。该驱动程序可以包括配置为在给定系统架构内任何技术上可行的位置处执行的软件驱动程序 (software driver)。例如，该驱动程序可以在负责管理第一 GPU 和第二 GPU 的操作的中央处理单元 (CPU) 内执行。




In one embodiment, the first primitive is rendered by the first GPU according to a first primitive command included in a first command stream for a first frame and the second frame is rendered subsequent to the first frame. In one embodiment, the first command stream specifies a first rendering pass performed in connection with rendering the first frame, and a second command stream specifies the same rendering pass performed subsequently in connection with rendering the second frame, and the notifying occurs during the rendering of the first frame.

> 
在一个实施例中，第一图元 (primitive) 由第一 GPU 根据包含在用于第一帧 (frame) 的第一命令流 (command stream) 中的第一图元命令 (primitive command) 来渲染，并且第二帧在第一帧之后被渲染。在一个实施例中，第一命令流指定了与渲染第一帧相关联地执行的第一渲染通道 (rendering pass)，并且第二命令流指定了随后与渲染第二帧相关联地执行的相同渲染通道，并且所述通知 (notifying) 是在第一帧的渲染期间发生的。




More illustrative information will now be set forth regarding various optional architectures and features with which the foregoing framework may or may not be implemented, per the desires of the user. It should be strongly noted that the following information is set forth for illustrative purposes and should not be construed as limiting in any manner. Any of the following features may be optionally incorporated with or without the exclusion of other features described.

> 
现在将阐述有关各种可选架构和特征的更多说明性信息，前述框架可根据用户期望借助或不借助这些架构和特征来实现。应当强调指出，以下信息仅为说明目的而给出，不应以任何方式被解释为限制性的。以下任何特征均可选择性地并入，无论是否排除所描述的其他特征。




FIG. 1B illustrates a flowchart of a method 110 for accessing a page of copied data, in accordance with one embodiment. Although the method 110 is described in conjunction with the systems of FIGS. 2-7, any processing system that implements method 110 is within the scope and spirit of embodiments of the present disclosure. In various embodiments, method 110 is implemented in the context of a graphics system, configured to render graphics frames from scene information comprising graphics primitives. One or more operations of the method 110 may be performed by task-specific circuitry or by a combination of task-specific circuitry and general-purpose processing units. In one embodiment, method 110 is performed by a processing system, which may include a general purpose central processing unit (CPU), a parallel (PPU), such as PPU 200 of FIG. 2, or any combination thereof. In one embodiment, method 110 is performed in response to receiving a copy command from the driver. Furthermore, the driver schedules the copy command upon receiving a notification, as described in step 108 of method 100.

> 
图1B示出了根据一个实施例的用于访问已复制数据页 (page) 的方法110的流程图。尽管方法110是结合图2至图7的系统进行描述的，但任何实现方法110的处理系统 (processing system) 都落入本公开实施例的范围和精神之内。在各种实施例中，方法110在图形系统 (graphics system) 的上下文中实现，该图形系统配置为根据包括图形图元 (primitive) 的场景信息来渲染图形帧 (frame)。方法110的一个或多个操作可由任务专用电路 (task-specific circuitry) 或由任务专用电路与通用处理单元 (general-purpose processing unit) 的组合执行。在一个实施例中，方法110由处理系统执行，该处理系统可包括通用中央处理器 (CPU)、并行处理单元 (PPU)（例如图2的PPU 200）或其任何组合。在一个实施例中，方法110响应于从驱动程序 (driver) 接收到复制命令 (copy command) 而执行。此外，驱动程序在接收到通知 (notification) 时调度复制命令，如方法100的步骤108所述。




At step 112, the first GPU receives a first copy command to copy the first page of data from the second memory circuit through the high-speed data link to produce a copy of the first page of data within the first memory circuit. In one embodiment, the first copy command is executed before the first GPU accesses the first page of data in connection with rendering the first primitive. In one embodiment, the first primitive is rendered by the first GPU according to a first primitive command included in a first command stream for a first frame and the second frame is rendered subsequent to the first frame. Rendering the first primitive for the second frame may cause the first GPU to generate one or more second memory access requests for data residing within the copy of the first page of data residing within the first memory circuit.

> 
在步骤 112，第一图形处理器 (GPU) 接收第一复制命令 (copy command)，以通过高速数据链路 (high-speed data link) 从第二存储器电路 (memory circuit) 复制第一数据页 (page of data)，从而在第一存储器电路内产生第一数据页的副本。在一个实施例中，第一复制命令在第一 GPU 因渲染第一图元 (primitive) 而访问第一数据页之前被执行。在一个实施例中，第一图元由第一 GPU 根据包含在用于第一帧 (frame) 的第一命令流 (command stream) 中的第一图元命令来渲染，并且第二帧在第一帧之后渲染。渲染用于第二帧的第一图元可致使第一 GPU 生成一个或多个第二存储器访问请求 (memory access request)，以访问驻留在第一存储器电路内的第一数据页的副本中的数据。




At step 114, the first GPU executes the first copy command to copy the first page of data from the second memory

> 
在步骤114中，第一GPU执行第一复制命令，以将第一页数据从第二存储器复制。




6 circuit (local memory of the second GPU) to the first memory circuit (local memory of the first GPU). At step 116, the first GPU generates the one or more second memory access requests targeting the first page of data residing within the first memory circuit in connection with rendering the first primitive for a second frame.

> 
6 电路（第二图形处理器 (GPU) 的本地存储器 (local memory)）到第一存储器电路 (memory circuit)（第一 GPU 的本地存储器）。在步骤 116 处，第一 GPU 结合渲染第二帧 (frame) 的第一图元 (primitive)，生成针对驻留在第一存储器电路内的第一数据页 (page of data) 的一个或多个第二存储器访问请求 (memory access request)。




FIG. 1C illustrates a flowchart of a method 120 for scheduling a copy command for a page of data, in accordance with one embodiment. Although the method 120 is 0 described in conjunction with the systems of FIGS. 2-7, any processing system that implements method 120 is within the scope and spirit of embodiments of the present disclosure. In various embodiments, method 120 is implemented in the context of a graphics system, configured to render graphics 15 frames from scene information comprising graphics primitives. One or more operations of the method 120 may be performed by task-specific circuitry or by a combination of task-specific circuitry and general-purpose processing units. In one embodiment, method 120 is performed by a processing system, which may include a general purpose central processing unit (CPU), a parallel (PPU), such as PPU 200 of FIG. 2, or any combination thereof. In one embodiment, a driver executing within the CPU is configured to perform method 120.

> 
图 1C 示出了根据一个实施例的、用于为数据页 (page of data) 调度复制命令 (copy command) 的方法 120 的流程图 (flowchart)。尽管方法 120 是 0 结合图 2-7 的系统描述的，但任何实现方法 120 的处理系统 (processing system) 均落入本公开实施例的范围和精神内。在各种实施例中，方法 120 在图形系统 (graphics system) 的上下文中实现，该图形系统被配置为根据包含图形图元 (graphics primitives) 的场景信息 (scene information) 渲染图形帧 (graphics frames)。方法 120 的一个或多个操作可由任务专用电路 (task-specific circuitry) 或任务专用电路与通用处理单元 (general-purpose processing units) 的组合执行。在一个实施例中，方法 120 由处理系统执行，该处理系统可包括通用中央处理单元 (CPU)、并行处理单元 (PPU)（例如图 2 的 PPU 200），或其任意组合。在一个实施例中，在 CPU 内执行的驱动程序 (driver) 被配置为执行方法 120。




At step 122, the driver receives a notification that an access request count for the first page of data has reached a specified threshold. For example, in the course of rendering the first frame, the first GPU may access the first page of data, residing in the second memory circuit of the second 30 GPU, as described in step 104 of FIG. 1A. When the first GPU accesses the first page of data a number of times equal to the specified threshold, the first GPU notifies the driver, causing the driver to receive the notification, as described in step 108 of FIG. 1A. Alternatively, when the second GPU 35 services a threshold number of access requests to the first page of data from the first GPU, the second GPU may notify the driver, causing the driver to receive the notification.

> 
在步骤122中，驱动器 (driver) 接收到一则通知，该通知表明第一数据页 (page of data) 的访问请求计数已达到指定阈值 (threshold)。例如，在渲染第一帧 (frame) 的过程中，第一GPU (graphics processing unit) 可以访问驻留在第二GPU 30的第二存储电路中的第一数据页，如图1A的步骤104所描述。当第一GPU访问第一数据页的次数等于该指定阈值时，第一GPU通知驱动器，从而使驱动器接收到该通知，如图1A的步骤108所描述。或者，当第二GPU 35对来自第一GPU的针对第一数据页的访问请求 (access request) 服务了阈值数量时，第二GPU可以通知驱动器，从而使驱动器接收到该通知。




At step 124, the driver schedules a copy command to copy the first page of data from the second GPU to the first GPU. 0 In practice, the first page of data may reside within the second memory circuit of the second GPU, or within a cache circuit of the second GPU. The first page of data is transmitted to the first GPU and stored as a copy within the first memory circuit of the first GPU, or within a cache circuit of the first GPU. At step 126, the driver includes the copy command within a GPU command stream for rendering the second frame. In one embodiment, the driver inserts the copy command into the GPU command stream. In one embodiment, including the copy command within the GPU 50 stream comprises inserting the copy command into the GPU stream.

> 
在步骤124，驱动程序（driver）调度一条复制命令（copy command），以将第一页数据（page of data）从第二 GPU（图形处理器，graphics processing unit）复制到第一 GPU。0 在实践中，第一页数据可驻留在第二 GPU 的第二存储电路（memory circuit）内，或驻留在第二 GPU 的缓存电路（cache circuit）内。第一页数据被传输到第一 GPU，并作为副本存储在第一 GPU 的第一存储电路内，或存储在第一 GPU 的缓存电路内。在步骤126，驱动程序将复制命令包含在用于渲染第二帧（second frame）的 GPU 命令流（GPU command stream）中。在一个实施例中，驱动程序将复制命令插入 GPU 命令流中。在一个实施例中，将复制命令包含在 GPU 50 流中包括将复制命令插入 GPU 流中。




In one embodiment, the GPU command stream is the second command stream for the first GPU, and the copy command may cause the first GPU to perform a copy 55 operation specified by the copy command. In an alternative embodiment, the GPU command stream is a command stream for the second GPU, and the copy command may cause the second GPU to perform a copy operation specified by the copy command.

> 
在一个实施例中，GPU 命令流 (GPU command stream) 是用于第一 GPU 的第二命令流，并且该复制命令 (copy command) 可使第一 GPU 执行由该复制命令指定的复制 55 操作。在替代实施例中，GPU 命令流是用于第二 GPU 的命令流，并且该复制命令可使第二 GPU 执行由该复制命令指定的复制操作 (copy operation)。




In one embodiment, the copy command is included in a dedicated copy command stream for copy commands, while graphics primitives are included in a general command stream. In such an embodiment, a semaphore may be used to mediate and synchronize progress of the copy command 65 stream and the general command stream. For example, the semaphore mechanism may be configured to guarantee completion of the copy command prior to the start of a

> 
在一个实施例中，复制命令 (copy command) 被包含在用于复制命令的专用复制命令流 (dedicated copy command stream) 中，而图形图元 (graphics primitives) 则被包含在通用命令流 (general command stream) 中。在这样一个实施例中，可以使用信号量 (semaphore) 来调解并同步复制命令流 65 与通用命令流的进度。例如，该信号量机制可以被配置为保证复制命令在某个……开始之前完成。




7 specified rendering pass comprising commands from the general command stream that will access to the first page of data. In addition to a rendering pass serving as a synchronization barrier, individual graphics primitives and/or general commands may also serve in this way and execution of specific commands may be mediated by a semaphore.

> 
7 指定的渲染通道 (rendering pass)，包括来自通用命令流 (general command stream) 的、将访问第一页数据 (first page of data) 的命令。除了渲染通道充当同步屏障 (synchronization barrier) 之外，各个图形图元 (graphics primitive) 和/或通用命令 (general command) 也可以起到该作用，并且特定命令的执行可以由信号量 (semaphore) 进行中介。




In another embodiment, the copy command and graphics primitives are included in a unified command stream. A given copy command may execute asynchronously relative to other commands in the unified command stream, and any technically feasible technique (including a semaphore per copy command) may be implemented to provide a synchronization barrier between otherwise asynchronous copy completion and execution of commands that depend on copied data.

> 
在另一实施例中，复制命令与图形图元 (graphics primitives) 被包含在统一命令流 (unified command stream) 中。给定的复制命令可相对于该统一命令流中的其他命令异步执行，并且可实现任何技术上可行的技术（包括为每个复制命令设置一个信号量 (semaphore)），以在本应异步的复制完成与依赖于所复制数据的命令的执行之间提供同步屏障 (synchronization barrier)。




During normal operation, the driver may receive notifications from the first GPU, the second GPU, and, optionally, additional GPUs. In a typical usage mode, the first GPU writes data to a given page of data (e.g., during a first rendering pass) and the first GPU subsequently references the data many times for further processing (e.g., during a subsequent rendering pass). The notifications mark certain pages as high-traffic (hot) pages, which may benefit from being copied to a local memory where accesses occur locally rather than accessed repeatedly through the high-speed data link. With the notification information, the driver is able to schedule a copy command for a high-traffic page of data (e.g., the first page of data) determined during rendering of a first frame to occur prior to high-traffic access through the high-speed data link in connection with rendering a second frame. For example, the driver may schedule a copy command to copy the first page of data from the second memory circuit to the first memory circuit based on access intensity to the first page of data while one frame is rendered prior to the first GPU needing to access the first page of data to render a subsequent frame. In this way, the driver is able to adaptively manage where data resides for overall improved performance.

> 
在正常运行期间，驱动程序 (driver) 可以接收来自第一图形处理器 (GPU)、第二图形处理器 (GPU) 以及可选的其他图形处理器 (GPU) 的通知。在典型使用模式中，第一图形处理器将数据写入给定数据页 (page of data)（例如在第一渲染阶段 (rendering pass) 期间），且第一图形处理器随后为进一步处理而多次引用该数据（例如在后续渲染阶段期间）。这些通知将某些页标记为高流量（热）页 (high-traffic (hot) pages)，这些页若被复制到访问可在本地发生的本地存储器 (local memory)，而非通过高速数据链路 (high-speed data link) 反复访问，可能获益。借助通知信息，驱动程序能够调度复制命令 (copy command)，用于在渲染第一帧 (frame) 期间确定的高流量数据页（例如第一数据页），使该复制在结合渲染第二帧进行通过高速数据链路的高流量访问之前发生。例如，基于在渲染一帧期间对第一数据页的访问强度 (access intensity)，驱动程序可以调度复制命令，以在第一图形处理器需要访问第一数据页来渲染后续帧之前，将第一数据页从第二存储器电路 (second memory circuit) 复制到第一存储器电路 (first memory circuit)。通过这种方式，驱动程序能够自适应地管理数据驻留位置，以整体提升性能。




Allocation of rendering work between the first GPU and the second GPU may be accomplished using any technically feasible technique. One such technique is illustrated in FIG. 1D. More generally, rendering work may be allocated between two or more GPUs using any technically feasible technique without departing the scope and spirit of various embodiments.

> 
第一图形处理器 (GPU) 与第二 GPU 之间的渲染工作 (rendering work) 分配可以通过任何技术上可行的方法来实现。图 1D 示出了其中一种此类方法。更一般地，可以在不脱离各种实施例的范围和精神的情况下，使用任何技术上可行的方法在两个或更多 GPU 之间分配渲染工作。




FIG. 1D illustrates a technique for allocating rendering work based on a screen space checkerboard pattern, in accordance with one embodiment. As shown, a screen space scene 130 is divided into rectangular regions 132. Different rectangular regions 132 may be allocated to different GPUs to be rendered. In one embodiment, the rectangular regions 132 are each allocated to one of two different GPUs, according to a checkerboard pattern covering the screen space scene 130. For example, rectangular regions 132(1), 132(3), 132(5), and 132(7) may be assigned to a GPU 139(0) (e.g., the first GPU) and rectangular regions 132(0), 132(2), 132(4), 132(6), and 132(8) may be assigned to a GPU 139(1) (e.g., the second GPU). The screen space scene 130 may include primitives (e.g., geometric primitives) such as triangles 134, each of which may be located completely within a rectangular region 132, or straddle one or more rectangular regions 132. For example, triangle 134(0) is located fully within rectangular region $\mathbf{132}(\mathbf{0})$ , while triangle $\mathbf{134}(\mathbf{2})$ straddles rectangular region $\mathbf{132}(\mathbf{3})$ and rectangular region 132(4). In alternative embodiments, the rectangular regions 132 may be allocated to three or more different GPUs, according to a different pattern.

> 
图1D示出了根据一个实施例的、基于屏幕空间 (screen space) 棋盘格模式 (checkerboard pattern) 分配渲染工作的技术。如图所示，屏幕空间场景130被划分为矩形区域132。不同的矩形区域132可被分配给不同的GPU以进行渲染。在一个实施例中，矩形区域132各自根据覆盖屏幕空间场景130的棋盘格模式被分配给两个不同GPU中的一个。例如，矩形区域132(1)、132(3)、132(5)和132(7)可被分配给GPU 139(0)（例如第一GPU），而矩形区域132(0)、132(2)、132(4)、132(6)和132(8)可被分配给GPU 139(1)（例如第二GPU）。屏幕空间场景130可包括图元 (primitive)（例如几何图元 (geometric primitive)），诸如三角形134，每个图元可完全位于一个矩形区域132内，或者跨越一个或多个矩形区域132。例如，三角形134(0)完全位于矩形区域$\mathbf{132}(\mathbf{0})$内，而三角形$\mathbf{134}(\mathbf{2})$跨越矩形区域$\mathbf{132}(\mathbf{3})$和矩形区域132(4)。在替代实施例中，矩形区域132可根据不同模式被分配给三个或更多个不同GPU。




8

In one embodiment, GPU 139(0) includes a clip map 131(0), which specifies which rectangular regions 132 are to be processed by GPU 139(0). Similarly, GPU 139(1) includes a clip map 131(1), which specifies which regions 132 are to be processed by GPU 139(1). Regions to be processed by GPU 139(0) are shown as shaded in clip map 131(0), while regions to be processed by GPU 139(1) are shown as shaded in clip map 131(1). In this example, the union of both clip map 131(0) and clip map 131(1) com- 10 pletely covers screen space scene 130. In another embodiment, a clip map 131(0) is stored identically in GPU 139(0) and GPU 139(1), but GPU 139(1) has an invert bit set that causes GPU 139(1) to use an inverted representation of clip map 131(0). In yet another embodiment, clip maps 131 are 15 programmatically determined by GPUs 139. For example, which rectangular regions 132 a given GPU is assigned to render (i.e., the GPU "owns") may be derived using a formula that operates on a tile coordinate space and/or scales the tile coordinate space.

> 
在一个实施例中，图形处理器 (GPU) 139(0) 包括裁剪映射 (clip map) 131(0)，其指定哪些矩形区域 132 要由 GPU 139(0) 处理。类似地，GPU 139(1) 包括裁剪映射 131(1)，其指定哪些区域 132 要由 GPU 139(1) 处理。要由 GPU 139(0) 处理的区域在裁剪映射 131(0) 中显示为阴影，而要由 GPU 139(1) 处理的区域在裁剪映射 131(1) 中显示为阴影。在该示例中，裁剪映射 131(0) 和裁剪映射 131(1) 二者的并集完全覆盖屏幕空间场景 130。在另一实施例中，裁剪映射 131(0) 以相同方式存储在 GPU 139(0) 和 GPU 139(1) 中，但 GPU 139(1) 设置了反转位 (invert bit)，使得 GPU 139(1) 使用裁剪映射 131(0) 的反转表示。在又一实施例中，裁剪映射 131 由 GPU 139 以编程方式确定。例如，给定 GPU 被分配渲染（即该 GPU“拥有”）哪些矩形区域 132，可以使用对瓦片坐标空间 (tile coordinate space) 进行运算和/或缩放该瓦片坐标空间的公式来推导。




Geometric primitives, such as triangles 134, may be transmitted to both GPU 139(0) and GPU 139(1), with a respective clipping circuit 138 configured to either keep or discard any given geometric primitive based on whether the geometric primitive intersects a rectangular region 132 allocated to be processed in a corresponding GPU. In one embodiment, a clipping circuit 138(0) in GPU 139(0) may be configured to discard geometric primitives that do not cover or intersect a rectangular region to be processed by GPU 139(0). Similarly, a clipping circuit 138(1) in GPU 30 139(1) may be configured to discard geometric primitives that do not cover or intersect a rectangular region to be processed by GPU 139(1). The clipping circuit 138 may perform any necessary transformation operations (e.g., on primitive vertices) to map geometric primitives from an arbitrary space (e.g., a world space) to screen space prior to performing clipping operations in screen space.

> 
几何图元（geometric primitives），例如三角形 134，可被传输至 GPU 139(0) 和 GPU 139(1) 两者，其中相应的裁剪电路（clipping circuit）138 被配置为根据任一给定几何图元是否与分配至对应 GPU 处理的矩形区域（rectangular region）132 相交，来保留或丢弃该几何图元。在一个实施例中，GPU 139(0) 中的裁剪电路 138(0) 可被配置为丢弃不覆盖或不与将由 GPU 139(0) 处理的矩形区域相交的几何图元。类似地，GPU 30 139(1) 中的裁剪电路 138(1) 可被配置为丢弃不覆盖或不与将由 GPU 139(1) 处理的矩形区域相交的几何图元。裁剪电路 138 可在屏幕空间（screen space）中执行裁剪操作之前，执行任何必要的变换操作（transformation operations）（例如，对图元顶点（primitive vertices）执行），以将几何图元从任意空间（arbitrary space）（例如，世界空间（world space））映射到屏幕空间。




By discarding whole geometric primitives early, memory and computational resources are advantageously spared and each GPU 139 may operate more efficiently. Detailed pixel or sub-pixel coverage of geometric primitives may be determined during a rasterization operation on a given geometric primitive later in a rendering pipeline for the primitive.

> 
通过尽早丢弃整个几何图元 (geometric primitive)，可有利地节省内存与计算资源，并且每个 GPU 139 可以更高效地运行。几何图元的详细像素或亚像素覆盖 (pixel or sub-pixel coverage) 可在该图元的渲染管线 (rendering pipeline) 中稍后阶段对给定几何图元执行的光栅化 (rasterization) 操作期间确定。




In certain embodiments, general computation activity ("compute traffic") is distributed such that cooperative 45 thread arrays ("CTAs" or "blocks" in Microsoft™ DirectX terminology) are split in half, with one half of the threads executed on the GPU 139(0) and a different half of the threads executed on the GPU 139(1). The splitting of CTAs can be accomplished by prepending shader code to cause an 50 early discard of half of the CTAs at each GPU 139. In one embodiment, the clipping circuit 138 is configured to discard CTAs.

> 
在某些实施例中，通用计算活动（“计算流量” (compute traffic)）的分布方式使得协作线程数组 (cooperative thread arrays)（“CTA”，在 Microsoft™ DirectX 术语中称为“块” (blocks)）被分成两半，其中一半线程在 GPU 139(0) 上执行，另一半线程在 GPU 139(1) 上执行。CTA 的拆分可以通过在前面添加着色器代码 (shader code) 来实现，以使每个 GPU 139 提前丢弃 (early discard) 一半的 CTA。在一个实施例中，裁剪电路 (clipping circuit) 138 被配置为丢弃 CTA。




In one embodiment, a shader compiler is configured to include instructions in a CTA that perform a test on an 5 important access to a surface towards the beginning of a CTA shader program and, using HW support, the instructions can determine whether the requested data associated with the access belongs to the local GPU. If most of the threads in the CTA return false, the CTA is killed. Note that 0 the remote GPU performs the equivalent test on an equivalent CTA, and thus the CTA survives on the remote GPU. In light of the present disclosure, persons of ordinary skill in the art will understand that with this technique, CTA partitioning is optimal for memory locality for the chosen 65 memory access instruction(s).

> 
在一个实施例中，着色器编译器 (shader compiler) 被配置为在 CTA 中包括如下指令：该指令在 CTA 着色器程序的开头附近对表面的重要访问执行测试，并且使用硬件支持 (HW support)，这些指令可以确定与该访问相关联的请求数据是否属于本地 GPU。如果 CTA 中的大多数线程返回假，则该 CTA 被终止。注意，远程 GPU 对等效 CTA 执行等效测试，因此该 CTA 在远程 GPU 上存活。根据本公开内容，本领域普通技术人员将理解，利用该技术，CTA 分区对于所选择的一个或多个内存访问指令而言在内存局部性方面是最优的。




A workload 136(0) includes rectangular regions 132 allocated to GPU 139(0). Geometric primitives within rectan-

> 
工作负载 (workload) 136(0) 包括分配给 GPU 139(0) 的矩形区域 (rectangular regions) 132。在矩形（rectan-）内的几何图元 (geometric primitives)




9 gular regions of workload 136(0) are selected by clipping circuit $\mathbf{138}(\mathbf{0})$ to be included in the workload $\mathbf{136}(\mathbf{0})$ . Clipping circuit $\mathbf{138}(\mathbf{0})$ discards geometric primitives not included in a rectangular region 132 allocated to GPU 139(0). Similarly, a workload 136(1) includes rectangular regions 132 allocated to GPU 139(1). Geometric primitives to be processed by a given GPU are stored within memory for the GPU, while other geometric primitives (e.g., to be processed by a different GPU) are discarded by the GPU, thereby saving memory bandwidth and storage space. The geometric primitives discarded by one GPU are saved and processed by a different GPU. In cases where a geometric primitive covers two or more rectangular regions allocated to two or more GPUs, the geometric primitive is instantiated in each covered rectangular region and different portions of the geometric primitive may be rendered by an appropriate GPU. For example, triangle 134(1) within rectangular region 132(1) may be rendered by GPU 139(0), triangle 134(0) within rectangular region 132(0) may be rendered by GPU 139(1), and at least a first portion of triangle 134(2) is rendered by GPU 139(0), while at least a second portion of triangle 134(2) is rendered by GPU 139(1).

> 
由裁剪电路 $\mathbf{138}(\mathbf{0})$ 选择工作负载 136(0) 的矩形区域，以将其包含在工作负载 $\mathbf{136}(\mathbf{0})$ 中。裁剪电路 $\mathbf{138}(\mathbf{0})$ 丢弃未包含在分配给 GPU 139(0) 的矩形区域 132 内的几何图元 (geometric primitive)。类似地，工作负载 136(1) 包括分配给 GPU 139(1) 的矩形区域 132。将由给定 GPU 处理的几何图元存储在该 GPU 的存储器内，而其他几何图元（例如，将由不同 GPU 处理的几何图元）则由该 GPU 丢弃，从而节省存储器带宽和存储空间。被一个 GPU 丢弃的几何图元由不同 GPU 保存并处理。在几何图元覆盖分配给两个或更多个 GPU 的两个或更多个矩形区域的情况下，该几何图元在每个被覆盖的矩形区域中被实例化，并且该几何图元的不同部分可由适当的 GPU 渲染。例如，矩形区域 132(1) 内的三角形 134(1) 可由 GPU 139(0) 渲染，矩形区域 132(0) 内的三角形 134(0) 可由 GPU 139(1) 渲染，并且三角形 134(2) 的至少第一部分由 GPU 139(0) 渲染，而三角形 134(2) 的至少第二部分由 GPU 139(1) 渲染。




In one embodiment, rendering results of rectangular regions 132 are composited together within a single GPU to generate a final rendered frame. In various configurations, any number of GPUs may operate together to generate a final rendered frame. In certain embodiments, two or more final rendered frames are generated. For example, left and right frames may be generated for presentation to a user's respective left eye and right eye by a virtual-reality headset. In another example, multiple monitors are configured to display different rendered frames, such as from different camera positions (e.g., to generate a panoramic view of a scene).

> 
在一个实施例中，矩形区域 132 的渲染结果在单个图形处理器 (GPU) 内合成在一起，以生成最终渲染帧。在各种配置中，任意数量的 GPU 可以协同工作以生成最终渲染帧。在某些实施例中，生成两个或更多个最终渲染帧。例如，可以生成左帧和右帧，以分别呈现给虚拟现实头戴式设备 (virtual-reality headset) 用户的左眼和右眼。在另一示例中，多个监视器被配置为显示不同的渲染帧，例如来自不同相机位置（例如，以生成场景的全景视图）。




FIG. 1E illustrates a system 140 for transmitting compressed data through a high-speed data link 150, in accordance with one embodiment. The system 140 includes GPU 139(0), GPU 139(1), and the high-speed data link 150. The system 140 may also include other subsystems, which are not shown here. The high-speed data link 150 is configured to transmit data between a client 148 within GPU 139(0) and a client 148 within GPU 139(1). For example, client circuit 148(A) within GPU 139(0) may transmit compressed data through an internal interconnect 152, to crossbar (XBAR) 146(0) and high-speed hub (HSHUB) 142(0). The compressed data may be transmitted over the high-speed interconnect 150 in a compressed format to a decompress circuit 144 within HSBUB 142(1) of GPU 139(1). Decompress circuit 144 is configured to decompress data transmitted in the compressed format to generate decompressed data. The decompressed data may be transmitted through internal interconnect 153 to crossbar 146(1), which may route the decompressed data to internal interconnect 154, and finally to a client circuit 148(D). In one embodiment, high-speed data link 150 comprises a commercial high-speed interconnect known in the art as an NVLink. In certain embodiments, the high-speed data link 150 is configured to transmit compressed data, thereby reducing transmission time and overall utilization of the high-speed data link 150. Client circuits 148 may include any technically feasible sub-systems within a GPU 139. For example, a client circuit 148 may include a memory interface to local memory, a cache, and so forth. In one embodiment, a compressor block (not shown) may be disposed along internal interconnect 154 and configured to compress and/or decompress traversing data. The compressor block may provide appropriately structured

> 
图1E示出了根据一个实施例的用于通过高速数据链路 (high-speed data link) 150 传输压缩数据的系统 140。系统 140 包括 GPU 139(0)、GPU 139(1) 和高速数据链路 150。系统 140 还可以包括其他子系统，此处未示出。高速数据链路 150 被配置为在 GPU 139(0) 内的客户端 (client) 148 与 GPU 139(1) 内的客户端 148 之间传输数据。例如，GPU 139(0) 内的客户端电路 148(A) 可以通过内部互连 (internal interconnect) 152 将压缩数据传送至交叉开关 (crossbar, XBAR) 146(0) 和高速集线器 (high-speed hub, HSHUB) 142(0)。该压缩数据可以以压缩格式通过高速互连 150 被传输至 GPU 139(1) 的 HSBUB 142(1) 内的解压缩电路 (decompress circuit) 144。解压缩电路 144 被配置为对以压缩格式传输的数据进行解压缩，以生成解压缩数据。该解压缩数据可以通过内部互连 153 被传输至交叉开关 146(1)，交叉开关 146(1) 可以将该解压缩数据路由至内部互连 154，并最终路由至客户端电路 148(D)。在一个实施例中，高速数据链路 150 包括本领域已知的被称为 NVLink 的商用高速互连。在某些实施例中，高速数据链路 150 被配置为传输压缩数据，从而减少传输时间以及高速数据链路 150 的整体利用率。客户端电路 148 可以包括 GPU 139 内任何技术上可行的子系统。例如，客户端电路 148 可以包括到本地存储器 (local memory) 的存储器接口、高速缓存 (cache) 等等。在一个实施例中，压缩器块 (compressor block)（未示出）可以沿内部互连 154 设置，并被配置为对经过的数据进行压缩和/或解压缩。该压缩器块可以提供适当结构的




10 data for the XBAR 146 to map to different memory partitions (e.g., which may be different for the source/destination addresses).

> 
用于 XBAR 146 的 10 数据可映射到不同的内存分区（例如，源地址和目的地址的内存分区可能不同）。




FIG. 1F illustrates a system 160 comprising hardware counters 171, 172 for accumulating access request counts within a graphics processing unit (e.g. GPU 139), in accordance with one embodiment. As shown, the system 160 includes a GPU 139 and DRAMs 168, configured as local memory directly coupled to GPU 139. In one embodiment, the system 160 includes one or more CPUs/peer processing units 178, 179.

> 
图 1F 示出了根据一个实施例的系统 160，该系统包括硬件计数器 (hardware counters) 171、172，用于在图形处理单元 (graphics processing unit，例如 GPU 139) 内累积访问请求计数。如图所示，系统 160 包括 GPU 139 和 DRAM 168，所述 DRAM 被配置为直接耦合到 GPU 139 的本地存储器 (local memory)。在一个实施例中，系统 160 包括一个或多个 CPU/对等处理单元 (peer processing units) 178、179。




GPU 139 includes hub clients 162, a frame buffer hub (FBHUB) 163, an HSHUB 142, at least one crossbar (XBAR) 165, one or more general processing clusters (GPCs) 166, one or more level two (L2) caches 167, and an access counter subsystem 170 comprising a number $\mathrm{C}$ of the hardware counters 171, 172. Furthermore, GPU 139 may also include a circular buffer 174, configured to store a 0 number D buffer entries 175. In one embodiment, the L2 caches 167 are configured to maintain a cached copy of certain data stored within DRAMs 168 and/or stored within other memory circuits comprising the system 160.

> 
GPU 139 包括多个枢纽客户端 (hub clients) 162、一个帧缓冲枢纽 (frame buffer hub, FBHUB) 163、一个 HSHUB 142、至少一个交叉开关 (crossbar, XBAR) 165、一个或多个通用处理集群 (general processing clusters, GPC) 166、一个或多个二级 (level two, L2) 缓存 (cache) 167，以及一个访问计数器子系统 (access counter subsystem) 170，该子系统包括数量为 $\mathrm{C}$ 的硬件计数器 (hardware counters) 171、172。此外，GPU 139 还可以包括循环缓冲器 (circular buffer) 174，其配置用于存储数量为 D 的缓冲条目 (buffer entries) 175。在一个实施例中，L2 缓存 167 配置用于维护存储于 DRAM 168 内的和/或存储于包括系统 160 的其他存储电路内的某些数据的缓存副本 (cached copy)。




The DRAMs 168 are configured to provide read/write storage of local data, such as programming instructions, image data, texture data, and other general data. The hub clients 162 may include specialized processing units (e.g., a primitive distributor or "PD") and other circuitry configured to process the data stored within the DRAMs 168, L2 caches 167, and/or data stored within memory circuits coupled to FBHUB 163 and/or HSHUB 142. In one embodiment, FBHUB 163 and/or HSHUB 142 are configured to provide access-specific operations related to transmitting data between a system interface 161 (e.g., PCIe), the high-speed data link 150, and internal interconnects coupled to the access counter subsystem 170, hub clients 162, and the at least one crossbar 165. In one embodiment, the GPCs 166 comprise GPCs 250 of FIG. 2, and the at least one crossbar 165 comprises crossbar 270. Furthermore, L2 caches 167 may be implemented as L2 cache 360 of FIG. 3B. The at least one cross bar 165 may include a crossbar 146 of FIG. 1E.

> 
动态随机存取存储器 (DRAM) 168 被配置为提供本地数据的读/写存储，诸如编程指令、图像数据、纹理数据和其他通用数据。集线器客户端 (hub clients) 162 可包括专用处理单元（例如，图元分配器 (primitive distributor) 或“PD”）以及其他电路，这些电路被配置为处理存储在 DRAM 168、二级缓存 (L2 cache) 167 内的数据和/或存储在耦合至 FBHUB 163 和/或 HSHUB 142 的存储器电路内的数据。在一个实施例中，FBHUB 163 和/或 HSHUB 142 被配置为提供访问特定操作 (access-specific operations)，这些操作与在系统接口 (system interface) 161（例如 PCIe）、高速数据链路 (high-speed data link) 150 以及耦合至访问计数器子系统 (access counter subsystem) 170、集线器客户端 162 和至少一个交叉开关 (crossbar) 165 的内部互连 (internal interconnects) 之间传输数据相关。在一个实施例中，图形处理集群 (GPC) 166 包括图 2 的 GPC 250，并且该至少一个交叉开关 165 包括交叉开关 270。此外，二级缓存 (L2 cache) 167 可实现为图 3B 的二级缓存 360。该至少一个交叉开关 165 可包括图 1E 的交叉开关 146。




CPUs/Peer processing units 178, 179 may include one or 45 more GPUs and/or one or more CPUs. The GPUs may be configured to operate as peers. In one embodiment, peer processing units are configured to provide at least one other peer processing unit with access to locally attached memory (e.g. DRAMs 168). A given processing unit may configure 50 a memory space to include local memory in one region of the memory space and peer memory as an aperture within a different region of the memory space. When a memory request is posted within the processing unit, the memory request is either directed to local memory or a peer process- 55 ing unit depending on an address range or base address for the memory request.

> 
CPU/对等处理单元（CPUs/Peer processing units）178、179可以包括一个或45个以上图形处理器（GPUs）和/或一个或多个中央处理器（CPUs）。所述GPU可以被配置为以对等（peers）方式运行。在一个实施例中，对等处理单元被配置为向至少一个其他对等处理单元提供对本地附加存储器（locally attached memory）的访问（例如动态随机存取存储器（DRAMs）168）。给定处理单元可以配置（50）存储器空间（memory space），使其在一个区域中包括本地存储器（local memory），并在该存储器空间的另一不同区域中包括作为孔径（aperture）的对等存储器（peer memory）。当在所述处理单元内发起存储器请求（memory request）时，该存储器请求根据其地址范围（address range）或基地址（base address）被定向到本地存储器或对等处理（55）单元。




Access to memory from executing shaders can be provided using a generic memory routing mechanism, where a memory management unit (not shown) determines whether 60 a requested page is remote (peer) or local. An access request to the requested page is routed accordingly as a local or remote access. In one embodiment, a peer aperture defines a memory region that is mapped to a peer GPU. Data stored within the peer aperture can be cached in a local cache and 65 peer atomic operations can be performed through the high-speed data link 150 into peer aperture memory space. This feature is in contrast with industry standard interconnection

> 
来自执行着色器的存储器访问可以使用通用存储器路由机制来提供，其中存储器管理单元(未示出)确定所请求的页面是远程(对等)还是本地。对所求页面的访问请求相应地被路由为本地访问或远程访问。在一个实施例中，对等孔径定义了映射到对等GPU的存储器区域。存储在对等孔径内的数据可以被缓存在本地高速缓存中，并且可以通过高速数据链路150对对等孔径存储空间执行对等原子操作。该特征与行业标准互连形成对比




11 technologies, such as PCI express (PCIe), which generally do not support the combination of aperture and peer atomic operations.

> 
11 项技术，例如 PCI express（PCIe），通常不支持孔径 (aperture) 与对等原子操作 (peer atomic operations) 的组合。




In one embodiment, the access counter subsystem 170 includes the hardware counters 171, 172 and a control circuit 173. Each hardware counter 171, 172 may include state information. The state information may include, without limitation, a current request count, a threshold count, a processing pass, a channel mask, a context, and an address range. Furthermore, the hardware counters 171, 172 may be configured to operate on virtual addresses or physical addresses. The access counter subsystem 170 is configured to have visibility into all access requests traversing at least HSHUB 142 and FBHUB 163. The visibility may include, without limitation, an address, a rendering pass identifier, a context identifier, and sub-context identifier. In one embodiment, each access request may be either to a physical address for a virtual address, and the visibility includes a physical or virtual request mode setting.

> 
在一个实施例中，访问计数器子系统 (access counter subsystem) 170 包括硬件计数器 (hardware counters) 171、172 和控制电路 (control circuit) 173。每个硬件计数器 171、172 可以包括状态信息 (state information)。该状态信息可以包括但不限于当前请求计数 (current request count)、阈值计数 (threshold count)、处理遍 (processing pass)、通道掩码 (channel mask)、上下文 (context) 和地址范围 (address range)。此外，硬件计数器 171、172 可以被配置为对虚拟地址 (virtual addresses) 或物理地址 (physical addresses) 进行操作。访问计数器子系统 170 被配置为对至少穿过 HSHUB 142 和 FBHUB 163 的所有访问请求具有可见性 (visibility)。该可见性可以包括但不限于地址、渲染遍标识符 (rendering pass identifier)、上下文标识符 (context identifier) 和子上下文标识符 (sub-context identifier)。在一个实施例中，每个访问请求可以针对物理地址或虚拟地址，并且该可见性包括物理或虚拟请求模式设置 (physical or virtual request mode setting)。




When a request address falls within a specified address range specified for a given hardware counter 171, 172, and other conditions are satisfied for the hardware counter, a current request count for the hardware counter is incremented. The other conditions may include, without limitation, a current processing pass matches a processing pass specified in the state information, a current context matches a processing context specified in the state information, and a current sub-context matches at least one true state bit in the channel mask.

> 
当请求地址落入为给定硬件计数器171、172指定的地址范围内，并且该硬件计数器的其他条件得到满足时，该硬件计数器的当前请求计数递增。所述其他条件可以包括但不限于：当前处理遍 (processing pass) 与状态信息中指定的处理遍匹配、当前上下文 (context) 与状态信息中指定的处理上下文匹配，以及当前子上下文 (sub-context) 与通道掩码 (channel mask) 中的至少一个为真的状态位匹配。




A sub-context may be specified and associated with a given instance of a thread executing within the GPU 139. The channel mask may include an arbitrary number of bits (e.g., 64 bits), which may be set or cleared to either include or exclude specific threads from being counted by a given hardware counter 171, 172.

> 
可以指定一个子上下文 (sub-context)，并将其与在 GPU 139 内执行的线程的给定实例相关联。通道掩码 (channel mask) 可包含任意数量的位（例如 64 位），这些位可被置位或清零，以将特定线程包含在给定硬件计数器 (hardware counter) 171、172 的计数范围内，或将其排除在外。




In one embodiment, a given hardware counter 171 is matched with a companion hardware counter 172. In normal operation, hardware counter 171 and hardware counter 172 may increment when necessary and identical conditions are satisfied, including a matching pass ID and a matching address range. However, when a different (new) pass ID is received, hardware counter 171 may reset the current request count. However, the current request count is not reset upon receiving a new pass ID in the companion hardware counter 172. In this way, data relevant to a specific pass may be identified for preloading prior to a specific pass, while "hot" address pages may be separately and continuously monitored and identified as potential candidates to be moved from one GPU to a peer GPU.

> 
在一个实施例中，给定的硬件计数器 (hardware counter) 171 与配套硬件计数器 (companion hardware counter) 172 配对。在正常操作中，当必要且相同的条件满足时，硬件计数器 171 和硬件计数器 172 可以递增，所述条件包括匹配的渲染通道 (rendering pass) ID 和匹配的地址范围。然而，当接收到不同的（新的）渲染通道 ID 时，硬件计数器 171 可以重置当前请求计数。然而，在配套硬件计数器 172 中，接收到新的渲染通道 ID 时不会重置当前请求计数。以此方式，可以在特定渲染通道之前识别与该特定渲染通道相关的数据以进行预加载 (preloading)，同时可以单独且持续地监测“热”地址页 (address page)，并将其识别为可从一 GPU 移动到对等 GPU (peer GPU) 的潜在候选。




When the current request count reaches the threshold count, the access counter subsystem 170 notifies a driver. The notification may include a counter identifier, or other identifying information, such as an address range, page number, or page number range. The threshold count may be fixed or programmable for each hardware counter 171 and/or 172.

> 
当当前请求计数达到阈值计数时，访问计数器子系统 (access counter subsystem) 170 会通知驱动程序 (driver)。该通知可包括计数器标识符 (counter identifier)，或其他标识信息，例如地址范围 (address range)、页号 (page number) 或页号范围 (page number range)。对于每个硬件计数器 (hardware counter) 171 和/或 172，阈值计数可以是固定的或可编程的。




In one embodiment, a hardware counter 171 is allocated from a pool of hardware counters (171(0) through 171(C)) when a new address range is encountered. A companion hardware counter 172 may also be allocated along with hardware counter 171. If no free hardware counters are available from the pool of hardware counters, then a currently allocated hardware counter 171 is freed according to a replacement policy. One exemplary replacement policy is a least recently used policy, where a hardware counter that was least recently accessed is cleared and allocated to count

> 
在一个实施例中，当遇到新的地址范围 (address range) 时，从硬件计数器池 (pool of hardware counters)（171(0) 至 171(C)）中分配硬件计数器 (hardware counter) 171。伴随硬件计数器 (companion hardware counter) 172 也可以与硬件计数器 171 一起分配。如果硬件计数器池中没有可用的空闲硬件计数器，则根据替换策略 (replacement policy) 释放当前已分配的硬件计数器 171。一种示例性替换策略是最近最少使用 (least recently used, LRU) 策略，其中将最近最少被访问的硬件计数器清除并分配用于计数




US 10,430,915 B2

12 the new address range. Other technically feasible replacement policies may also be implemented.

> 
12 新的地址范围。也可以实施其他技术上可行的替换策略 (replacement policies)。




A circular buffer 174 may be configured to receive notifications from hardware counters 171, 172 and queue the notifications as buffer entries 175 , to be transmitted to DRAMs 168, and/or further transmitted to the driver. In one embodiment, the driver is configured to execute on a CPU (e.g. of the CPUs/peer processing units 178, 179). The circular buffer 174 may include a control circuit 176, configured to manage receiving notifications, generating buffer entries 175 from the notifications, and transmitting the notifications to DRAM 168 and/or the driver.

> 
环形缓冲区 (circular buffer) 174 可被配置为接收来自硬件计数器 (hardware counters) 171、172 的通知 (notifications)，并将这些通知作为缓冲条目 (buffer entries) 175 排队，以传输至 DRAM 168 和/或进一步传输至驱动程序 (driver)。在一个实施例中，驱动程序 (driver) 被配置为在 CPU（例如 CPUs/对等处理单元 (peer processing units) 178、179 中的 CPU）上执行。环形缓冲区 (circular buffer) 174 可包括控制电路 (control circuit) 176，其被配置为管理接收通知 (notifications)、根据通知生成缓冲条目 (buffer entries) 175，以及将通知 (notifications) 传输至 DRAM 168 和/或驱动程序 (driver)。




FIG. 1G illustrates an exemplary chronology 180 for copying and accessing pages of data, in accordance with one embodiment. The chronology 180 depicts rendering a sequence of frames $\mathbf{182}(\mathbf{0}) ,\mathbf{182}(\mathbf{1})$ , and so forth along a time line 181. Rendering each frame 182 includes a rendering pass 184 comprising a sequence of commands (e.g., primi- 20 tive commands) in a command stream. As shown, during the course of rendering pass $\mathbf{184}(\mathbf{0})$ in frame $\mathbf{182}(\mathbf{0})$ , a threshold number of access requests are generated from a first GPU 139 to the same page of data in a memory of a second GPU 139, thereby causing a notification 186 to be generated. The access requests are counted by a hardware counter 171. The access requests may be required to match certain criteria in addition to matching a specified address range. For example, the access requests may need to occur during a specified rendering pass (e.g., rendering pass 184) of a given frame. Additionally, the access requests may need to occur during execution of a specified context. Furthermore, the access requests may need to be generated by threads with a sub-context selected by a channel mask for the hardware counter 171. Such requirements may be used by the driver to schedule when a copy operation 187 should be executed.

> 
**图 1G (FIG. 1G)** 示出了根据一个实施例的用于拷贝和访问数据页的示例性时间顺序 180。该时间顺序 180 描绘了沿时间线 181 渲染一系列帧 $\mathbf{182}(\mathbf{0})$、$\mathbf{182}(\mathbf{1})$ 等的过程。渲染每个帧 182 包括渲染通道 184 (rendering pass)，该渲染通道包括命令流中的一系列命令（例如，图元命令 (primitive commands)）。如图所示，在帧 $\mathbf{182}(\mathbf{0})$ 中的渲染通道 $\mathbf{184}(\mathbf{0})$ 的过程中，从第一 GPU 139 生成针对第二 GPU 139 的存储器中的同一数据页的阈值数量的访问请求 (access requests)，从而使通知 186 被生成。这些访问请求由硬件计数器 171 (hardware counter) 计数。除了匹配指定地址范围之外，访问请求可能还需要匹配某些标准。例如，访问请求可能需要发生在给定帧的指定渲染通道（例如，渲染通道 184）期间。此外，访问请求可能需要发生在指定上下文 (context) 的执行期间。此外，访问请求可能需要由具有由硬件计数器 171 的通道掩码 (channel mask) 所选择的子上下文 (sub-context) 的线程生成。此类要求可由驱动程序 (driver) 用来调度拷贝操作 187 (copy operation) 应在何时执行。




The notification 186 indicates that an access count to an identified page (or pages) of peer memory data has hit the threshold number of accesses, and that the page (or pages) of data should be copied prior to execution of rendering pass 184 in a subsequent frame 182. For example, notification 186 is generated during execution of rendering pass 184(0) of frame 182(0). Therefore, the driver schedules a copy operation 187 to occur prior to rendering pass 184(1) of frame 182(1). A semaphore may be implemented to force ordering between completion of the copy operation 187 and the start of rendering pass 184(1). Alternatively, the semaphore may force ordering between completion of the copy operation 187 and execution of the first command of rendering pass 184(1) that accesses the identified page of data. Once the copy operation 187 completes, access to the page of data by the first GPU 139 may be obtained from a local copy, advantageously reducing latency and reducing utilization of the high-speed link 150.

> 
通知 (notification) 186 指示对等内存数据 (peer memory data) 的一个或多个已标识页 (page) 的访问计数 (access count) 已达到阈值访问次数 (threshold number of accesses)，并且该页（或多页）数据应在后续帧 (frame) 182 中的渲染通道 (rendering pass) 184 执行之前被复制。例如，通知 186 在帧 182(0) 的渲染通道 184(0) 执行期间生成。因此，驱动程序 (driver) 调度复制操作 (copy operation) 187 在帧 182(1) 的渲染通道 184(1) 之前发生。可实现信号量 (semaphore) 以强制复制操作 187 的完成与渲染通道 184(1) 的开始之间的顺序 (ordering)。或者，信号量可强制复制操作 187 的完成与渲染通道 184(1) 中访问该已标识数据页的第一条命令 (command) 的执行之间的顺序。一旦复制操作 187 完成，第一图形处理器 (GPU) 139 对该数据页的访问可从本地副本 (local copy) 获得，从而有利地降低延迟 (latency) 并减少高速链路 (high-speed link) 150 的利用率。




In one embodiment, the threshold is calculated to be substantially equivalent to an amount of data associated with copying a page (or pages). The threshold can be calculated according to a specific number of bytes, whole pages, or a utilization factor for utilizing the high-speed link 150. In one embodiment, the threshold is calculated by the driver. In another embodiment, the threshold is calculated according to a given system design.

> 
在一个实施例中，阈值 (threshold) 被计算为与复制一个页（或多个页）相关联的数据量基本等效。该阈值可根据特定字节数、整页数或用于利用高速链路 (high-speed link) 150 的利用率因子来计算。在一个实施例中，该阈值由驱动程序 (driver) 计算。在另一个实施例中，该阈值根据给定的系统设计计算。




In an exemplary implementation, the first GPU 139 65 receives and executes a copy command to perform copy operation 187 on the identified page of data from the memory of the second GPU 139 prior to the first GPU 139

> 
在一个示例性实现中，第一GPU 139 65接收并执行复制命令 (copy command)，以在第一GPU 139之前对来自第二GPU 139的存储器的所识别数据页 (page of data) 执行复制操作187。




13 accessing the identified page of data in connection with rendering pass 184(1) of frame 182(1).

> 
13 结合帧182(1)的渲染通道184(1)访问所识别的数据页。




## Parallel Processing Architecture

FIG. 2 illustrates a parallel processing unit (PPU) 200, in accordance with one embodiment. In one embodiment, the PPU 200 is a multi-threaded processor that is implemented on one or more integrated circuit devices. The PPU 200 is a latency hiding architecture designed to process a large number of threads in parallel. A thread (i.e., a thread of execution) is an instantiation of a set of instructions configured to be executed by the PPU 200. In one embodiment, the PPU 200 is a graphics processing unit (GPU) configured to implement a graphics rendering pipeline for processing three-dimensional (3D) graphics data in order to generate two-dimensional (2D) image data for display on a display device such as a liquid crystal display (LCD) device. In other embodiments, the PPU 200 may be utilized for performing general-purpose computations. While one exemplary parallel processor is provided herein for illustrative purposes, it should be strongly noted that such processor is set forth for illustrative purposes only, and that any processor may be employed to supplement and/or substitute for the same.

> 
图 2 示出了根据一个实施例的并行处理单元 (parallel processing unit, PPU) 200。在一个实施例中，PPU 200 是实现于一个或多个集成电路器件 (integrated circuit devices) 上的多线程处理器 (multi-threaded processor)。PPU 200 是一种延迟隐藏架构 (latency hiding architecture)，旨在并行处理大量线程。线程（即执行线程 (thread of execution)）是一组指令的实例化 (instantiation)，这些指令被配置为由 PPU 200 执行。在一个实施例中，PPU 200 是图形处理单元 (graphics processing unit, GPU)，其被配置为实现图形渲染管线 (graphics rendering pipeline)，以处理三维 (three-dimensional, 3D) 图形数据，从而生成用于在诸如液晶显示 (liquid crystal display, LCD) 设备之类的显示设备上显示的二维 (two-dimensional, 2D) 图像数据。在其他实施例中，PPU 200 可用于执行通用计算 (general-purpose computations)。虽然本文提供了一种示例性并行处理器 (parallel processor) 用于说明目的，但应强烈指出，这种处理器仅出于说明目的而给出，并且可以采用任何处理器来补充和/或替代该处理器。




As shown in FIG. 2, the PPU 200 includes an Input/ Output (I/O) unit 205, a host interface unit 210, a front end unit 215, a compute scheduler unit (CSU) 220, a compute work distribution unit (CWDU) 225, a graphics primitive distribution unit (GPDU) 230, a hub 235, a crossbar (Xbar) 270, one or more general processing clusters (GPCs) 250, and one or more memory partition units 280. The PPU 200 may be connected to a host processor or other peripheral devices via a system bus 202. The PPU 200 may also be connected to a local memory comprising a number of memory devices 204. In one embodiment, the local memory may comprise a number of dynamic random access memory (DRAM) devices.

> 
如图 2 所示，并行处理单元 (PPU) 200 包括输入/输出 (I/O) 单元 205、主机接口单元 (host interface unit) 210、前端单元 (front end unit) 215、计算调度器单元 (compute scheduler unit, CSU) 220、计算工作分配单元 (compute work distribution unit, CWDU) 225、图形图元分配单元 (graphics primitive distribution unit, GPDU) 230、集线器 (hub) 235、交叉开关 (crossbar, Xbar) 270、一个或多个通用处理集群 (general processing clusters, GPCs) 250，以及一个或多个存储器分区单元 (memory partition units) 280。PPU 200 可经由系统总线 (system bus) 202 连接到主机处理器或其他外围设备。PPU 200 还可连接到包括多个存储器设备 (memory devices) 204 的本地存储器 (local memory)。在一个实施例中，本地存储器可包括多个动态随机存取存储器 (dynamic random access memory, DRAM) 设备。




The I/O unit 205 is configured to transmit and receive communications (i.e., commands, data, etc.) from a host processor (not shown) over the system bus 202. The I/O unit 205 may communicate with the host processor directly via the system bus 202 or through one or more intermediate devices such as a memory bridge. In one embodiment, the I/O unit 205 implements a Peripheral Component Interconnect Express (PCIe) interface for communications over a PCIe bus. In alternative embodiments, the I/O unit 205 may implement other types of well-known interfaces for communicating with external devices.

> 
I/O 单元 (I/O unit) 205 被配置为经由系统总线 (system bus) 202 发送和接收来自主机处理器 (host processor)（未示出）的通信（即命令、数据等）。I/O 单元 205 可以经由系统总线 202 直接与主机处理器通信，或者通过诸如存储桥 (memory bridge) 之类的一个或多个中间设备通信。在一个实施例中，I/O 单元 205 实现快速外围组件互连 (Peripheral Component Interconnect Express, PCIe) 接口以用于在 PCIe 总线上通信。在替代实施例中，I/O 单元 205 可以实现用于与外部设备通信的其他类型的公知接口。




The I/O unit 205 is coupled to a host interface unit 210 that decodes packets received via the system bus 202. In one embodiment, the packets represent commands configured to cause the PPU 200 to perform various operations. The host interface unit 210 transmits the decoded commands to various other units of the PPU 200 as the commands may specify. For example, some commands may be transmitted to the front end unit 215. Other commands may be transmitted to the hub 235 or other units of the PPU 200 such as one or more copy engines, a video encoder, a video decoder, a power management unit, etc. (not explicitly shown). In other words, the host interface unit 210 is configured to route communications between and among the various logical units of the PPU 200.

> 
I/O单元 (I/O unit) 205 耦合到主机接口单元 (host interface unit) 210，该主机接口单元对经由系统总线 (system bus) 202 接收的分组 (packet) 进行解码。在一个实施例中，所述分组表示被配置为使并行处理单元 (PPU) 200 执行各种操作的命令 (command)。主机接口单元 210 将解码后的命令传输到 PPU 200 的各种其他单元，如命令所指定的那样。例如，一些命令可以被传输到前端单元 (front end unit) 215。其他命令可以被传输到集线器 (hub) 235 或 PPU 200 的其他单元，诸如一个或多个复制引擎 (copy engine)、视频编码器 (video encoder)、视频解码器 (video decoder)、电源管理单元 (power management unit) 等（未明确示出）。换句话说，主机接口单元 210 被配置为在 PPU 200 的各个逻辑单元 (logical unit) 之间及之中路由通信 (communication)。




In one embodiment, a program executed by the host processor encodes a command stream in a buffer that provides workloads to the PPU 200 for processing. A workload may comprise a number of instructions and pointers to data

> 
在一个实施例中，由主机处理器执行的程序在缓冲区中编码命令流，该缓冲区向PPU 200提供工作负载以供处理。工作负载可以包括多个指令和指向数据的指针。




14 to be processed by those instructions. The buffer is a region in a memory that is accessible (i.e., read/write) by both the host processor and the PPU 200. For example, the host interface unit 210 may be configured to access the buffer in 5 a system memory connected to the system bus 202 via memory requests transmitted over the system bus 202 by the I/O unit 205. In one embodiment, the host processor writes the command stream to the buffer and then transmits a pointer to the start of the command stream to the PPU 200. 10 The host interface unit 210 manages the scheduling of instructions from one or more command streams written by the host processor (i.e., channels) on the various sub-units of the PPU 200.

> 
14以由那些指令处理。该缓冲区是可由主机处理器和PPU 200两者访问（即读/写）的存储器中的区域。例如，主机接口单元210可以被配置为通过I/O单元205在系统总线202上传输的存储器请求来访问连接至系统总线202的系统存储器中的缓冲区。在一个实施例中，主机处理器将命令流写入缓冲区，然后将指向命令流起点的指针传输至PPU 200。10主机接口单元210管理来自主机处理器所写入的一个或多个命令流（即，通道）在PPU 200的各个子单元上的指令调度。




The front end unit 215 receives instructions from the host 15 interface unit 210 from one or more command streams and forwards those instructions to the correct sub-unit of the PPU 200. Instructions associated with a compute pipeline may be received by the front end unit 215. These compute instructions are then forwarded to a compute scheduler unit 20 220. The compute scheduler unit 220 is configured to track state information related to the various tasks managed by the compute scheduler unit 220. The state may indicate which GPC 250 a task is assigned to, whether the task is active or inactive, a priority level associated with the task, and so 25 forth. The compute scheduler unit 220 manages the execution of a plurality of tasks on the one or more GPCs 250.

> 
前端单元 (front end unit) 215 从一个或多个命令流 (command stream) 中接收来自主机 (host) 15 的接口单元 (interface unit) 210 的指令，并将这些指令转发至 PPU 200 的正确子单元 (sub-unit)。与计算管线 (compute pipeline) 相关联的指令可由前端单元 215 接收。随后，这些计算指令被转发至计算调度器单元 (compute scheduler unit) 20 220。计算调度器单元 220 被配置为跟踪与计算调度器单元 220 所管理的各种任务 (task) 相关的状态信息 (state information)。该状态可指示任务被分配给哪个 GPC 250、该任务是活动 (active) 还是非活动 (inactive)、与该任务相关联的优先级 (priority level)，等等 25。计算调度器单元 220 管理一个或多个 GPC 250 上多个任务的执行。




The compute scheduler unit 220 is coupled to a compute work distribution unit 225 that is configured to dispatch tasks for execution on the GPCs 250. The compute work distribution unit 225 may track a number of scheduled tasks received from the compute scheduler unit 220. In one embodiment, the compute work distribution unit 225 manages a pending task pool and an active task pool for each of the GPCs 250. The pending task pool may comprise a 35 number of slots (e.g., 16 slots) that contain tasks assigned to be processed by a particular GPC 250. The active task pool may comprise a number of slots (e.g., 4 slots) for tasks that are actively being processed by the GPCs 250. As a GPC 250 finishes the execution of a task, that task is evicted from the active task pool for the GPC 250 and one of the other tasks from the pending task pool is selected and scheduled for execution on the GPC 250. If an active task has been idle on the GPC 250, such as while waiting for a data dependency to be resolved, then the active task may be evicted from the GPC 250 and returned to the pending task pool while another task in the pending task pool is selected and scheduled for execution on the GPC 250.

> 
计算调度器单元 (compute scheduler unit) 220耦接到计算工作分配单元 (compute work distribution unit) 225，该计算工作分配单元被配置为分派任务以在多个图形处理集群 (GPC) 250上执行。计算工作分配单元225可以跟踪从计算调度器单元220接收的多个已调度任务 (scheduled tasks)。在一个实施例中，计算工作分配单元225为每个图形处理集群250管理待处理任务池 (pending task pool) 和活动任务池 (active task pool)。待处理任务池可以包括35个槽位 (slot)（例如16个槽位），这些槽位包含被分配为由特定图形处理集群250处理的任务。活动任务池可以包括多个槽位（例如4个槽位），用于正在由图形处理集群250主动处理的任务。当图形处理集群250完成一个任务的执行时，该任务被从该图形处理集群250的活动任务池中驱逐 (evict)，并且从待处理任务池中选择另一个任务并调度其在图形处理集群250上执行。如果一个活动任务在图形处理集群250上已处于空闲状态，例如在等待数据依赖 (data dependency) 被解决时，则该活动任务可以从图形处理集群250中被驱逐并返回到待处理任务池，同时从待处理任务池中选择另一个任务并调度其在图形处理集群250上执行。




Returning to the front end unit 215, instructions associated with a graphics pipeline may be received by the front 50 end unit 215. These graphics instructions are then forwarded to a graphics primitive distribution unit 230. The graphics primitive distribution unit 230 fetches vertex data from the memory 204 or the system memory via the system bus 202 for various graphics primitives. Graphics primitives may 55 include points, lines, triangles, quads, triangle strips, and the like. The graphics primitive distribution unit230groups the vertices into batches of primitives and dispatches tasks to the GPCs 250 for processing the batches of primitives. Processing may involve executing a shader (i.e., a Vertex Shader, Tesselation Shader, Geometry Shader, etc.) on a programmable processing unit as well as performing fixed function operations on the vertices such as clipping, culling, and viewport transformation using a fixed function unit.

> 
回到前端单元 (front end unit) 215，与图形管线 (graphics pipeline) 相关联的指令可由前端单元 215 接收。这些图形指令随后被转发至图形图元分发单元 (graphics primitive distribution unit) 230。图形图元分发单元 230 从存储器 (memory) 204 或经由系统总线 (system bus) 202 从系统存储器 (system memory) 获取各种图形图元 (graphics primitives) 的顶点数据 (vertex data)。图形图元 (graphics primitives) 可包括点 (points)、线 (lines)、三角形 (triangles)、四边形 (quads)、三角形条带 (triangle strips) 等。图形图元分发单元 230 将顶点分组为图元批次 (batches of primitives)，并向图形处理集群 (GPC) 250 分派任务以处理这些图元批次。处理可包括在可编程处理单元 (programmable processing unit) 上执行着色器 (shader)（即顶点着色器 (Vertex Shader)、曲面细分着色器 (Tesselation Shader)、几何着色器 (Geometry Shader) 等），以及使用固定功能单元 (fixed function unit) 对顶点执行固定功能操作 (fixed function operations)，诸如裁剪 (clipping)、剔除 (culling) 和视口变换 (viewport transformation)。




The compute work distribution unit 225 and the graphics 65 primitive distribution unit 230 communicate with the one or more GPCs 250 via a XBar 270. The XBar 270 is an interconnect network that couples many of the units of the

> 
计算工作分配单元 (compute work distribution unit) 225 和图形图元分配单元 (graphics primitive distribution unit) 230 经由 XBar 270 与一个或多个 GPC 250 通信。XBar 270 是一种互连网络，它将……的许多单元耦合在一起。




15 PPU 200 to other units of the PPU 200. For example, the XBar 270 may be configured to couple the compute work distribution unit 225 to a particular GPC 250. Although not shown explicitly, one or more other units of the PPU 200 are coupled to the host unit 210. The other units may also be connected to the XBar 270 via a hub 235.

> 
15 个 PPU 200 至 PPU 200 的其他单元。例如，交叉开关 (XBAR) 270 可被配置为将计算工作分配单元 (compute work distribution unit) 225 耦合至特定的 GPC 250。尽管未明确示出，PPU 200 的一个或多个其他单元耦合至主机单元 (host unit) 210。其他单元还可经由集线器 (hub) 235 连接至交叉开关 (XBAR) 270。




The tasks associated with the compute pipeline are managed by the compute scheduler unit 220 and dispatched to a GPC 250 by the compute work distribution unit 225. The tasks associated with the graphics pipeline are managed and distributed to a GPC 250 by the graphics primitive distribution unit 230. The GPC 250 is configured to process the tasks and generate results. The results may be consumed by other tasks within the GPC 250, routed to a different GPC 250 via the XBar 270, or stored in the memory 204. The results can be written to the memory 204 via the memory partition units 280, which implement a memory interface for reading and writing data to/from the memory 204. In one embodiment, the PPU 200 includes a number U of memory partition units 280 that is equal to the number of separate and distinct memory devices 204 coupled to the PPU 200. A memory partition unit 280 will be described in more detail below in conjunction with FIG. 3B.

> 
与计算管线 (compute pipeline) 相关联的任务由计算调度单元 (compute scheduler unit) 220 管理，并由计算工作分配单元 (compute work distribution unit) 225 分派至 GPC 250（图形处理簇，graphics processing cluster）。与图形管线 (graphics pipeline) 相关联的任务由图形图元分配单元 (graphics primitive distribution unit) 230 管理并分发至 GPC 250。GPC 250 被配置为处理这些任务并生成结果。所述结果可由 GPC 250 内的其他任务消费，经由 XBar 270（交叉开关，crossbar）路由至不同的 GPC 250，或者存储于存储器 (memory) 204 中。结果可经由存储器分区单元 (memory partition unit) 280 写入存储器 204，这些单元实现用于向存储器 204 写入数据和从存储器 204 读取数据的存储器接口。在一个实施例中，PPU 200（并行处理单元，parallel processing unit）包括数量为 U 的存储器分区单元 280，该数量等于耦合至 PPU 200 的独立且不同的存储器设备 204 的数量。存储器分区单元 280 将在下文结合图 3B 进行更详细的描述。




In one embodiment, a host processor executes a driver kernel that implements an application programming interface (API) that enables one or more applications executing on the host processor to schedule operations for execution on the PPU 200. An application may generate instructions (i.e., API calls) that cause the driver kernel to generate one or more tasks for execution by the PPU 200. The driver kernel outputs tasks to one or more streams being processed by the PPU 200. Each task may comprise one or more groups of related threads, referred to herein as a warp. A thread block may refer to a plurality of groups of threads including instructions to perform the task. Threads in the same group of threads may exchange data through shared memory. In one embodiment, a group of threads comprises 32 related threads.

> 
在一个实施例中，主机处理器执行驱动程序内核，该驱动程序内核实现应用程序编程接口 (API)，该接口使在主机处理器上执行的一个或多个应用能够调度操作以在 PPU 200 上执行。应用可生成指令（即 API 调用），使得驱动程序内核生成一个或多个任务以供 PPU 200 执行。驱动程序内核将任务输出到一个或多个正在由 PPU 200 处理的流。每个任务可包括一组或多组相关线程，在本文中称为线程束 (warp)。线程块可指包括用于执行任务的指令的多组线程。同一组线程中的线程可通过共享存储器 (shared memory) 交换数据。在一个实施例中，一组线程包括 32 个相关线程。




FIG. 3A illustrates a GPC 250 of the PPU 200 of FIG. 2, in accordance with one embodiment. As shown in FIG. 3A, each GPC 250 includes a number of hardware units for processing tasks. In one embodiment, each GPC 250 includes a pipeline manager 310, a pre-raster operations unit (PROP) 315, a raster engine 325, a work distribution crossbar (WDX) 380, a memory management unit (MMU) 390, and one or more Texture Processing Clusters (TPCs) 320. It will be appreciated that the GPC 250 of FIG. 3A may include other hardware units in lieu of or in addition to the units shown in FIG. 3A.

> 
图3A示出了根据一个实施例的图2的PPU 200的GPC 250。如图3A所示，每个GPC 250包括多个用于处理任务的硬件单元。在一个实施例中，每个GPC 250包括流水线管理器（pipeline manager）310、光栅化前操作单元（pre-raster operations unit，PROP）315、光栅引擎（raster engine）325、工作分配交叉开关（work distribution crossbar，WDX）380、内存管理单元（memory management unit，MMU）390以及一个或多个纹理处理簇（Texture Processing Cluster，TPC）320。应当理解，图3A的GPC 250可以包括除图3A所示单元之外的其他硬件单元，或者可以替代图3A所示单元而包括其他硬件单元。




In one embodiment, the operation of the GPC 250 is controlled by the pipeline manager 310. The pipeline manager 310 manages the configuration of the one or more TPCs 320 for processing tasks allocated to the GPC 250. In one embodiment, the pipeline manager 310 may configure at least one of the one or more TPCs 320 to implement at least a portion of a graphics rendering pipeline. For example, a TPC 320 may be configured to execute a vertex shader program on the programmable streaming multiprocessor (SM) 340. The pipeline manager 310 may also be configured to route packets received from the Xbar 270 to the appropriate logical units within the GPC 250. For example, some packets may be routed to fixed function hardware units in the PROP 315 and/or raster engine 325 while other packets may be routed to the TPCs 320 for processing by the primitive engine 335 or the SM 340.

> 
在一个实施例中，GPC 250的操作由管线管理器 (pipeline manager) 310控制。管线管理器310管理一个或多个TPC 320的配置，以处理分配给GPC 250的任务。在一个实施例中，管线管理器310可将一个或多个TPC 320中的至少一个配置为实现图形渲染管线 (graphics rendering pipeline) 的至少一部分。例如，TPC 320可被配置为在可编程流式多处理器 (streaming multiprocessor, SM) 340上执行顶点着色器程序 (vertex shader program)。管线管理器310还可被配置为将从Xbar 270接收的分组 (packet) 路由到GPC 250内的适当逻辑单元 (logical unit)。例如，一些分组可被路由到PROP 315中的固定功能硬件单元 (fixed function hardware unit) 和/或光栅引擎 (raster engine) 325，而其他分组可被路由到TPC 320，以由图元引擎 (primitive engine) 335或SM 340进行处理。




The PROP unit 315 is configured to route data generated by the raster engine 325 and the TPCs 320 to a Raster

> 
该 PROP 单元 315 被配置为将由光栅引擎 325 和 TPC 320 生成的数据路由到光栅操作 (raster operations, ROP) 单元




16 Operations (ROP) unit in the memory partition unit 280, described in more detail below. The PROP unit 315 may also be configured to perform optimizations for color blending, organize pixel data, perform address translations, and the 5 like.

> 
存储器分区单元 (memory partition unit) 280中的16个光栅操作 (ROP) 单元，下文将对此进行更详细的描述。PROP单元315还可被配置为执行颜色混合 (color blending) 优化、组织像素数据 (pixel data)、执行地址转换 (address translation) 以及类似操作。




The raster engine 325 includes a number of fixed function hardware units configured to perform various raster operations. In one embodiment, the raster engine 325 includes a setup engine, a course raster engine, a culling engine, a 10 clipping engine, a fine raster engine, and a tile coalescing engine. The setup engine receives transformed vertices and generates plane equations associated with the geometric primitive defined by the vertices. The plane equations are transmitted to the coarse raster engine to generate coverage 15 information (e.g., an x, y coverage mask for a tile) for the primitive. The output of the coarse raster engine may be transmitted to the culling engine where fragments associated with the primitive that fail a z-test are culled, and transmitted to a clipping engine where fragments lying outside a view- 20 ing frustum are clipped. Those fragments that survive clipping and culling may be passed to a fine raster engine to generate attributes for the pixel fragments based on the plane equations generated by the setup engine. The output of the raster engine 380 comprises fragments to be processed, for 25 example, by a fragment shader implemented within a TPC 320.

> 
光栅引擎325包括多个固定功能硬件单元，这些单元被配置为执行各种光栅操作。在一个实施例中，光栅引擎325包括设置引擎、粗光栅引擎、剔除引擎、裁剪引擎、精细光栅引擎和瓦片合并引擎。设置引擎接收变换后的顶点并生成与由这些顶点定义的几何图元相关联的平面方程。平面方程被传输到粗光栅引擎，以生成图元的覆盖信息（例如，瓦片的x、y覆盖掩码）。粗光栅引擎的输出可被传输到剔除引擎，在剔除引擎中，与未通过z测试的图元相关联的片段被剔除，并被传输到裁剪引擎，在裁剪引擎中，位于视锥体之外的片段被裁剪。那些经过裁剪和剔除后幸存的片段可被传递到精细光栅引擎，以基于由设置引擎生成的平面方程生成像素片段的属性。光栅引擎380的输出包括待处理的片段，例如由TPC 320内实现的片段着色器进行处理。




Each TPC 320 included in the GPC 250 includes an M-Pipe Controller (MPC) 330, a primitive engine 335, an SM 340, and one or more texture units 345. The MPC 330 controls the operation of the TPC 320, routing packets received from the pipeline manager 310 to the appropriate units in the TPC 320. For example, packets associated with a vertex may be routed to the primitive engine 335, which is configured to fetch vertex attributes associated with the 35 vertex from the memory 204. In contrast, packets associated with a shader program may be transmitted to the SM 340.

> 
包含在GPC 250中的每个TPC 320均包括M管线控制器（MPC）330、图元引擎（primitive engine）335、SM 340以及一个或多个纹理单元（texture unit）345。MPC 330控制TPC 320的操作，将从管线管理器（pipeline manager）310接收的分组（packet）路由至TPC 320中的适当单元。例如，与顶点（vertex）相关联的分组可被路由至图元引擎335，该图元引擎被配置为从存储器（memory）204中获取与该35顶点相关联的顶点属性（vertex attribute）。相比之下，与着色器程序（shader program）相关联的分组可被传输至SM 340。




In one embodiment, the texture units 345 are configured to load texture maps (e.g., a 2D array of texels) from the memory 204 and sample the texture maps to produce ) sampled texture values for use in shader programs executed by the SM 340. The texture units 345 implement texture operations such as filtering operations using mip-maps (i.e., texture maps of varying levels of detail). In one embodiment, each TPC 320 includes two (2) texture units 345.

> 
在一个实施例中，纹理单元345被配置为从存储器204加载纹理映射（例如，纹素的二维阵列），并对纹理映射进行采样以产生采样纹理值，用于由SM 340执行的着色器程序。纹理单元345实现诸如使用多级渐远纹理（即，具有不同细节层次的纹理映射）的滤波操作之类的纹理操作。在一个实施例中，每个TPC 320包括两个（2）纹理单元345。




The SM 340 comprises a programmable streaming processor that is configured to process tasks represented by a number of threads. Each SM 340 is multi-threaded and configured to execute a plurality of threads (e.g., 32 threads) from a particular group of threads concurrently. In one 50 embodiment, the SM 340 implements a SIMD (Single-Instruction, Multiple-Data) architecture where each thread in a group of threads (i.e., a warp) is configured to process a different set of data based on the same set of instructions. All threads in the group of threads execute the same instruc- 55 tions. In another embodiment, the SM 340 implements a SIMT (Single-Instruction, Multiple Thread) architecture where each thread in a group of threads is configured to process a different set of data based on the same set of instructions, but where individual threads in the group of threads are allowed to diverge during execution. In other words, when an instruction for the group of threads is dispatched for execution, some threads in the group of threads may be active, thereby executing the instruction, while other threads in the group of threads may be inactive, 65 thereby performing a no-operation (NOP) instead of executing the instruction. The SM 340 may be described in more detail below in conjunction with FIG. 4.

> 
SM 340（流式多处理器，streaming multiprocessor）包括可编程流式处理器（programmable streaming processor），其被配置为处理由多个线程（thread）表示的任务。每个 SM 340 都是多线程的（multi-threaded），并被配置为并发执行来自特定线程组（group of threads）的多个线程（例如 32 个线程）。在一个 50 实施例中，SM 340 实现 SIMD（单指令多数据，Single-Instruction, Multiple-Data）架构，其中线程组（即线程束，warp）中的每个线程被配置为基于同一组指令处理不同的数据集。该线程组中的所有线程执行相同指令 55。在另一实施例中，SM 340 实现 SIMT（单指令多线程，Single-Instruction, Multiple Thread）架构，其中线程组中的每个线程被配置为基于同一组指令处理不同的数据集，但允许该线程组中的各个线程在执行期间发散（diverge）。换言之，当为该线程组派发（dispatch）一条指令以执行时，该线程组中的一些线程可能处于活跃（active）状态，从而执行该指令，而该线程组中的其他线程可能处于非活跃（inactive）状态，65 从而执行无操作（no-operation，NOP）而非执行该指令。SM 340 可结合图 4 在下面更详细地描述。




17

The MMU 390 provides an interface between the GPC 250 and the memory partition unit 280. The MMU 390 may provide translation of virtual addresses into physical addresses, memory protection, and arbitration of memory requests. In one embodiment, the MMU 390 provides one or more translation lookaside buffers (TLBs) for improving translation of virtual addresses into physical addresses in the memory 204.

> 
内存管理单元 (MMU) 390 提供图形处理集群 (GPC) 250 与内存分区单元 (memory partition unit) 280 之间的接口。MMU 390 可以提供虚拟地址到物理地址的转换、内存保护以及内存请求的仲裁。在一个实施例中，MMU 390 提供一个或多个转译后备缓冲器 (translation lookaside buffer, TLB)，以改进内存 204 中虚拟地址到物理地址的转换。




FIG. 3B illustrates a memory partition unit 280 of the PPU 200 of FIG. 2, in accordance with one embodiment. As shown in FIG. 3B, the memory partition unit 280 includes a Raster Operations (ROP) unit 350, a level two (L2) cache 360, a memory interface 370, and an L2 crossbar (XBar) 365. The memory interface 370 is coupled to the memory 204. Memory interface 370 may implement 16, 32, 64, 128-bit data buses, or the like, for high-speed data transfer. In one embodiment, the PPU 200 comprises U memory interfaces 370, one memory interface 370 per memory partition unit 280, where each memory partition unit 280 is connected to a corresponding memory device 204. For example, PPU 200 may be connected to up to U memory devices 204, such as graphics double-data-rate, version 5, synchronous dynamic random access memory (GDDR5 SDRAM). In one embodiment, the memory interface 370 implements a DRAM interface and U is equal to 6.

> 
图 3B 示出了根据一个实施例的图 2 的 PPU 200 的存储器分区单元 (memory partition unit) 280。如图 3B 所示，存储器分区单元 280 包括光栅操作 (Raster Operations, ROP) 单元 350、二级 (level two, L2) 缓存 (cache) 360、存储器接口 (memory interface) 370 以及 L2 交叉开关 (crossbar, XBar) 365。存储器接口 370 耦合至存储器 (memory) 204。存储器接口 370 可以实现 16、32、64、128 位数据总线 (data bus) 等，用于高速数据传输 (high-speed data transfer)。在一个实施例中，PPU 200 包括 U 个存储器接口 370，每个存储器分区单元 280 对应一个存储器接口 370，其中每个存储器分区单元 280 连接到对应的存储器设备 (memory device) 204。例如，PPU 200 可以连接到最多 U 个存储器设备 204，诸如图形双倍数据速率第 5 版同步动态随机存取存储器 (graphics double-data-rate, version 5, synchronous dynamic random access memory, GDDR5 SDRAM)。在一个实施例中，存储器接口 370 实现 DRAM 接口，并且 U 等于 6。




In one embodiment, the PPU 200 implements a multilevel memory hierarchy. The memory 204 is located off-chip in SDRAM coupled to the PPU 200. Data from the memory 204 may be fetched and stored in the L2 cache 360, which is located on-chip and is shared between the various GPCs 250. As shown, each memory partition unit 280 includes a portion of the L2 cache 360 associated with a corresponding memory device 204. Lower level caches may then be implemented in various units within the GPCs 250. For example, each of the SMs 340 may implement a level one (L1) cache. The L1 cache is private memory that is dedicated to a particular SM 340. Data from the L2 cache 360 may be fetched and stored in each of the L1 caches for processing in the functional units of the SMs 340. The L2 cache 360 is coupled to the memory interface 370 and the XBar 270.

> 
在一个实施例中，PPU 200实现多级存储器层次结构。存储器204位于芯片外的SDRAM中，耦接至PPU 200。来自存储器204的数据可被取回并存储于L2缓存360中，该缓存位于片上且在各类GPC 250之间共享。如图所示，每个存储器分区单元280包括与对应存储设备204相关联的L2缓存360的一部分。随后可在GPC 250内的各个单元中实现更低级别的缓存。例如，每个SM 340可实现一级(L1)缓存。L1缓存是专用于特定SM 340的私有存储器。来自L2缓存360的数据可被取回并存储于每个L1缓存中，以供在SM 340的功能单元中进行处理。L2缓存360耦接至存储器接口370和XBar 270。




The ROP unit 350 includes a ROP Manager 355, a Color ROP (CROP) unit 352, and a Z ROP (ZROP) unit 354. The CROP unit 352 performs raster operations related to pixel color, such as color compression, pixel blending, and the like. The ZROP unit 354 implements depth testing in conjunction with the raster engine 325. The ZROP unit 354 receives a depth for a sample location associated with a pixel fragment from the culling engine of the raster engine 325. The ZROP unit 354 tests the depth against a corresponding depth in a depth buffer for a sample location associated with the fragment. If the fragment passes the depth test for the sample location, then the ZROP unit 354 updates the depth buffer and transmits a result of the depth test to the raster engine 325. The ROP Manager 355 controls the operation of the ROP unit 350. It will be appreciated that the number of memory partition units280may be different than the number of GPCs 250 and, therefore, each ROP unit 350 may be coupled to each of the GPCs 250. Therefore, the ROP Manager 355 tracks packets received from the different GPCs 250 and determines which GPC 250 that a result generated by the ROP unit 350 is routed to. The CROP unit 352 and the ZROP unit 354 are coupled to the L2 cache 360 via an L2 XBar 365.

> 
光栅操作 (raster operations, ROP) 单元 350 包括 ROP 管理器 (ROP Manager) 355、颜色 ROP (Color ROP, CROP) 单元 352 和 Z ROP (Z ROP, ZROP) 单元 354。CROP 单元 352 执行与像素颜色相关的光栅操作 (raster operations)，例如颜色压缩、像素混合等。ZROP 单元 354 与光栅引擎 (raster engine) 325 结合实施深度测试 (depth testing)。ZROP 单元 354 从光栅引擎 325 的剔除引擎 (culling engine) 接收与像素片段 (pixel fragment) 相关联的样本位置 (sample location) 的深度。ZROP 单元 354 将该深度与深度缓冲区 (depth buffer) 中与该片段相关联的样本位置的对应深度进行测试。如果该片段通过该样本位置的深度测试，则 ZROP 单元 354 更新深度缓冲区，并将深度测试结果发送至光栅引擎 325。ROP 管理器 355 控制 ROP 单元 350 的操作。应当理解，内存分区单元 (memory partition units) 280 的数量可以与 GPC 250 的数量不同，因此每个 ROP 单元 350 可以耦合到每个 GPC 250。因此，ROP 管理器 355 跟踪从不同 GPC 250 接收的分组 (packets)，并确定由 ROP 单元 350 生成的结果被路由到哪个 GPC 250。CROP 单元 352 和 ZROP 单元 354 通过 L2 XBar 365 耦合到 L2 缓存 (L2 cache) 360。




FIG. 4 illustrates the streaming multi-processor 340 of FIG. 3A, in accordance with one embodiment. As shown in FIG. 4, the SM 340 includes an instruction cache 405, one or more scheduler units 410, a register file 420, one or more

> 
图4示出了根据一个实施例的图3A的流式多处理器340。如图4所示，SM 340包括指令高速缓存405、一个或多个调度器单元410、寄存器堆420、一个或多个




18 processing cores 450, one or more special function units (SFUs) 452, one or more load/store units (LSUs) 454, an interconnect network 480, and a shared memory/L1 cache 470.

> 
18 个处理核心 450，一个或多个特殊功能单元 (SFU) 452，一个或多个加载/存储单元 (LSU) 454，一个互连网络 480，以及一个共享存储器/L1 缓存 470。




As described above, the compute work distribution unit 225 and the graphics primitive distribution unit 230 dispatch tasks for execution on the GPCs 250 of the PPU 200. The tasks are allocated to a particular TPC 320 within a GPC 250 and, if the task is associated with a shader program, the task 10 may be allocated to an SM 340. A scheduler unit 410 receives the tasks from the compute work distribution unit 225 and the graphics primitive distribution unit 230 and manages instruction scheduling for one or more groups of threads (i.e., warps) assigned to the SM 340. Each SM 340 15 may include K scheduler units 410 (i.e., 410(0) . . . 410(K- 1)). The scheduler unit 410 schedules threads for execution in groups of parallel threads, where each group is called a warp. In one embodiment, each warp includes 32 threads. The scheduler unit 410 may manage a plurality of different 20 warps, scheduling the warps for execution and then dispatching instructions from the plurality of different warps to the various functional units (i.e., cores 350, SFUs 352, and LSUs 354) during each clock cycle.

> 
如上所述，计算工作分配单元 (compute work distribution unit) 225 和图形图元分配单元 (graphics primitive distribution unit) 230 将任务分派到 PPU 200 的 GPC 250 上执行。这些任务被分配到 GPC 250 内的特定 TPC 320，并且如果任务与着色器程序 (shader program) 相关联，则任务 10 可被分配到 SM 340。调度器单元 (scheduler unit) 410 从计算工作分配单元 225 和图形图元分配单元 230 接收任务，并管理分配给 SM 340 的一个或多个线程组（即 warp（线程束））的指令调度。每个 SM 340 15 可包括 K 个调度器单元 410（即 410(0) … 410(K-1)）。调度器单元 410 以并行线程组的形式调度线程执行，其中每个组称为一个 warp（线程束）。在一个实施例中，每个 warp 包括 32 个线程。调度器单元 410 可管理多个不同的 20 个 warp，调度这些 warp 执行，然后在每个时钟周期内将来自多个不同 warp 的指令分派到各种功能单元（即核心 (cores) 350、SFU 352 和 LSU 354）。




In one embodiment, each scheduler unit 410 includes one 25 or more instruction dispatch units 415. Each dispatch unit 415 is configured to transmit instructions to one or more of the functional units. In the embodiment shown in FIG. 4, the scheduler unit 410 includes two dispatch units 415 that enable two different instructions from the same warp to be dispatched during each clock cycle. In alternative embodiments, each scheduler unit 410 may include a single dispatch unit 415 or additional dispatch units 415.

> 
在一个实施例中，每个调度器单元410包括一个或更多个指令分派单元415，例如25个或更多个指令分派单元415。每个分派单元415被配置为向一个或更多个功能单元传送指令。在图4所示的实施例中，调度器单元410包括两个分派单元415，这两个分派单元415使得来自同一线程束 (warp) 的两条不同指令能够在每个时钟周期期间被分派。在替代实施例中，每个调度器单元410可以包括单个分派单元415或附加的分派单元415。




Each SM 340 includes a register file 420 that provides a set of registers for the functional units of the SM 340. In one 5 embodiment, the register file 420 is divided between each of the functional units such that each functional unit is allocated a dedicated portion of the register file 420. In another embodiment, the register file 420 is divided between the different warps being executed by the SM 340. The register 0 file 420 provides temporary storage for operands connected to the data paths of the functional units.

> 
每个流式多处理器 (SM) 340 都包括一个寄存器文件 (register file) 420，该寄存器文件为 SM 340 的功能单元 (functional units) 提供一组寄存器。在一个 5 实施例中，寄存器文件 420 在各功能单元之间划分，使得每个功能单元被分配寄存器文件 420 的专用部分。在另一个实施例中，寄存器文件 420 在由 SM 340 执行的不同线程束 (warps) 之间划分。寄存器 0 文件 420 为连接到功能单元的数据路径 (data paths) 的操作数 (operands) 提供临时存储。




Each SM 340 comprises L processing cores 450 (i.e., 450(0) . . . 450(L-1)). In one embodiment, the SM 340 includes a large number (e.g., 192, etc.) of distinct process- 45 ing cores 450. Each core 450 may include a fully-pipelined, single-precision processing unit that includes a floating point arithmetic logic unit and an integer arithmetic logic unit. The core 450 may also include a double-precision processing unit including a floating point arithmetic logic unit. In one 0 embodiment, the floating point arithmetic logic units implement the IEEE 754-2008 standard for floating point arithmetic. Each SM 340 also comprises M SFUs 452 (i.e., 452(0) . . . 452(M-1)) that perform special functions (e.g., pixel blending operations, and the like), and N LSUs 454 55 (i.e., 454(0) . . . 454(N-1)) that implement load and store operations between the shared memory/L1 cache 470 and the register file 420. In one embodiment, the SM 340 includes 192 cores 450, 32 SFUs 452, and 32 LSUs 454.

> 
每个流式多处理器 (SM, streaming multiprocessor) 340 包括 L 个处理核心 (processing core) 450（即 450(0) . . . 450(L-1)）。在一个实施例中，SM 340 包括大量（例如 192 等）不同的处理核心 450。每个核心 450 可包括全流水线化 (fully-pipelined) 的单精度处理单元 (single-precision processing unit)，该单元包括浮点算术逻辑单元 (floating point arithmetic logic unit) 和整数算术逻辑单元 (integer arithmetic logic unit)。核心 450 还可包括双精度处理单元 (double-precision processing unit)，其包括浮点算术逻辑单元。在一个实施例中，浮点算术逻辑单元实现 IEEE 754-2008 浮点运算 (floating point arithmetic) 标准。每个 SM 340 还包括 M 个特殊功能单元 (SFU, special function unit) 452（即 452(0) . . . 452(M-1)），其执行特殊功能 (special functions)（例如像素混合操作 (pixel blending operations) 等），以及 N 个加载/存储单元 (LSU, load/store unit) 454（即 454(0) . . . 454(N-1)），其在共享内存/L1 缓存 (shared memory/L1 cache) 470 与寄存器堆 (register file) 420 之间实现加载和存储操作 (load and store operations)。在一个实施例中，SM 340 包括 192 个核心 450、32 个 SFU 452 和 32 个 LSU 454。




Each SM 340 includes an interconnect network 480 that 60 connects each of the functional units to the register file 420 and the shared memory/L1 cache 470. In one embodiment, the interconnect network 480 is a crossbar that can be configured to connect any of the functional units to any of the registers in the register file 420 or the memory locations 65 in shared memory/L1 cache 470.

> 
每个 SM 340 包括互连网络 (interconnect network) 480，该互连网络 480 将各功能单元连接到寄存器文件 (register file) 420 和共享内存/L1 缓存 (shared memory/L1 cache) 470。在一个实施例中，互连网络 480 是交叉开关 (crossbar)，其可被配置为将任一功能单元连接到寄存器文件 420 中的任一寄存器，或共享内存/L1 缓存 470 中的存储器位置 65。




The shared memory/L1 cache 470 is an array of on-chip memory that, in one embodiment, may be configured as

> 
共享内存/L1 缓存 (shared memory/L1 cache) 470 是一种片上存储器阵列，在一个实施例中，其可被配置为




19 either shared memory or an L1 cache, or a combination of both, as the application demands. For example, the shared memory/L1 cache 470 may comprise $64\mathrm{kB}$ of storage capacity. The shared memory/L1 cache 470 may be configured as $64\mathrm{kB}$ of either shared memory or L1 cache, or a combination of the two such as $16\mathrm{kB}$ of L1 cache and 48 $\mathrm{kB}$ of shared memory.

> 
19共享内存或L1缓存，或根据应用需求两者的组合。例如，共享内存/L1缓存470可包含$64\mathrm{kB}$的存储容量。共享内存/L1缓存470可配置为$64\mathrm{kB}$的共享内存或L1缓存，或两者的组合，例如$16\mathrm{kB}$的L1缓存和48 $\mathrm{kB}$的共享内存。




The PPU 200 described above may be configured to perform highly parallel computations much faster than conventional CPUs. Parallel computing has advantages in graphics processing, data compression, biometrics, stream processing algorithms, and the like.

> 
上述PPU 200可被配置为以远快于传统CPU的速度执行高度并行计算 (parallel computations)。并行计算在图形处理 (graphics processing)、数据压缩 (data compression)、生物特征识别 (biometrics)、流处理算法 (stream processing algorithms) 等方面具有优势。




In one embodiment, the PPU 200 comprises a graphics processing unit (GPU). The PPU 200 is configured to receive commands that specify shader programs for processing graphics data. Graphics data may be defined as a set of primitives such as points, lines, triangles, quads, triangle strips, and the like. Typically, a primitive includes data that specifies a number of vertices for the primitive (e.g., in a model-space coordinate system) as well as attributes associated with each vertex of the primitive. The PPU 200 can be configured to process the graphics primitives to generate a frame buffer (i.e., pixel data for each of the pixels of the display).

> 
在一个实施例中，PPU 200包括图形处理单元 (GPU)。PPU 200被配置为接收指定用于处理图形数据的着色器程序 (shader program) 的命令。图形数据可以被定义为一组图元 (primitive)，诸如点、线、三角形、四边形、三角形条带等。通常，图元包括指定该图元多个顶点 (vertex) 的数据（例如，在模型空间坐标系中）以及与图元每个顶点相关联的属性。PPU 200可以被配置为处理图形图元以生成帧缓冲 (frame buffer)（即，显示器每个像素的像素数据）。




An application writes model data for a scene (i.e., a collection of vertices and attributes) to a memory such as a system memory or memory 204. The model data defines each of the objects that may be visible on a display. The application then makes an API call to the driver kernel that requests the model data to be rendered and displayed. The driver kernel reads the model data and writes commands to the one or more streams to perform operations to process the model data. The commands may reference different shader programs to be implemented on the SMs 340 of the PPU 200 including one or more of a vertex shader, hull shader, domain shader, geometry shader, and a pixel shader. For example, one or more of the SMs 340 may be configured to execute a vertex shader program that processes a number of vertices defined by the model data. In one embodiment, the different SMs 340 may be configured to execute different shader programs concurrently. For example, a first subset of SMs 340 may be configured to execute a vertex shader program while a second subset of SMs 340 may be configured to execute a pixel shader program. The first subset of SMs 340 processes vertex data to produce processed vertex data and writes the processed vertex data to the L2 cache 360 and/or the memory 204. After the processed vertex data is rasterized (i.e., transformed from three-dimensional data into two-dimensional data in screen space) to produce fragment data, the second subset of SMs 340 executes a pixel shader to produce processed fragment data, which is then blended with other processed fragment data and written to the frame buffer in memory 204. The vertex shader program and pixel shader program may execute concurrently, processing different data from the same scene in a pipelined fashion until all of the model data for the scene has been rendered to the frame buffer. Then, the contents of the frame buffer are transmitted to a display controller for display on a display device.

> 
应用程序 (application) 将场景 (scene)（即，顶点和属性 (vertices and attributes) 的集合）的模型数据 (model data) 写入存储器 (memory)，例如系统存储器 (system memory) 或存储器 204。模型数据定义可在显示器 (display) 上可见的每个对象。然后，应用程序向驱动程序内核 (driver kernel) 发出 API 调用 (API call)，请求渲染并显示该模型数据。驱动程序内核读取模型数据并向一个或多个流 (streams) 写入命令 (commands)，以执行处理模型数据的操作。命令可引用要在 PPU 200 的 SM 340 上实现的不同着色器程序 (shader programs)，包括顶点着色器 (vertex shader)、外壳着色器 (hull shader)、域着色器 (domain shader)、几何着色器 (geometry shader) 和像素着色器 (pixel shader) 中的一个或多个。例如，一个或多个 SM 340 可被配置为执行顶点着色器程序，该程序处理由模型数据定义的多个顶点。在一个实施例中，不同 SM 340 可被配置为并发执行不同着色器程序。例如，SM 340 的第一子集可被配置为执行顶点着色器程序，而 SM 340 的第二子集可被配置为执行像素着色器程序。SM 340 的第一子集处理顶点数据以产生处理后的顶点数据，并将处理后的顶点数据写入 L2 缓存 (L2 cache) 360 和/或存储器 204。在处理后的顶点数据被光栅化 (rasterized)（即，从三维数据变换为屏幕空间中的二维数据）以产生片段数据 (fragment data) 之后，SM 340 的第二子集执行像素着色器以产生处理后的片段数据，该数据随后与其他处理后的片段数据混合，并写入存储器 204 中的帧缓冲器 (frame buffer)。顶点着色器程序和像素着色器程序可并发执行，以流水线方式处理来自同一场景的不同数据，直到该场景的所有模型数据均已被渲染到帧缓冲器。然后，帧缓冲器的内容被传输到显示控制器 (display controller)，以在显示设备 (display device) 上显示。




The PPU 200 may be included in a desktop computer, a laptop computer, a tablet computer, a smart-phone (e.g., a wireless, hand-held device), personal digital assistant (PDA), a digital camera, a hand-held electronic device, and the like. In one embodiment, the PPU 200 is embodied on a single semiconductor substrate. In another embodiment, the PPU 200 is included in a system-on-a-chip (SoC) along with one or more other logic units such as a reduced instruction

> 
并行处理单元 (PPU) 200 可包含在台式计算机、笔记本电脑、平板电脑、智能手机（例如无线手持设备）、个人数字助理 (PDA)、数码相机、手持电子设备等中。在一个实施例中，PPU 200 被实施在单个半导体衬底上。在另一个实施例中，PPU 200 与一个或多个其他逻辑单元（例如精简指令）一起被包含在片上系统 (SoC) 中。




20 set computer (RISC) CPU, a memory management unit (MMU), a digital-to-analog converter (DAC), and the like.

> 
20 套计算机 (computer) (RISC) CPU、内存管理单元 (memory management unit, MMU)、数模转换器 (digital-to-analog converter, DAC) 等。




In one embodiment, the PPU 200 may be included on a graphics card that includes one or more memory devices 204 such as GDDR5 SDRAM. The graphics card may be configured to interface with a PCIe slot on a motherboard of a desktop computer that includes, e.g., a northbridge chipset and a southbridge chipset. In yet another embodiment, the PPU 200 may be an integrated graphics processing unit (iGPU) included in the chipset (i.e., Northbridge) of the motherboard.

> 
在一个实施例中，PPU 200 可包含在显卡上，该显卡包括一个或多个存储器设备 204，例如 GDDR5 SDRAM。该显卡可被配置为与台式计算机主板上的 PCIe 插槽接口连接，该主板包括例如北桥芯片组 (northbridge chipset) 和南桥芯片组 (southbridge chipset)。在又一个实施例中，PPU 200 可以是包含在主板芯片组（即北桥 (Northbridge)）中的集成图形处理器 (integrated graphics processing unit, iGPU)。




FIG. 5 illustrates an exemplary system 500 in which the various architecture and/or functionality of the various previous embodiments may be implemented. As shown, a system 500 is provided including at least one central processor 501 that is connected to a communication bus 502. The communication bus 502 may be implemented using any suitable protocol, such as PCI (Peripheral Component Interconnect), PCI-Express, AGP (Accelerated Graphics Port), HyperTransport, or any other bus or point-to-point communication protocol(s). The system 500 also includes a main memory 504. Control logic (software) and data are stored in the main memory 504 which may take the form of random 25 access memory (RAM).

> 
图5示出了示例性系统500，其中可以实现各种先前实施例的各种架构和/或功能。如图所示，提供了一种系统500，其包括连接到通信总线502的至少一个中央处理器501。通信总线502可以使用任何合适的协议来实现，诸如PCI（外围组件互连）、PCI-Express、AGP（加速图形端口）、HyperTransport或任何其他总线或点对点通信协议。系统500还包括主存储器504。控制逻辑（软件）和数据存储在主存储器504中，该主存储器可以采用随机存取存储器（RAM）的形式。




The system 500 also includes input devices 512, a graphics processor 506, and a display 508, i.e. a conventional CRT (cathode ray tube), LCD (liquid crystal display), LED (light emitting diode), plasma display or the like. User input may be received from the input devices 512, e.g., keyboard, mouse, touchpad, microphone, and the like. In one embodiment, the graphics processor 506 may include a plurality of shader modules, a rasterization module, etc. Each of the foregoing modules may even be situated on a single semi- 35 conductor platform to form a graphics processing unit (GPU).

> 
系统 500 还包括输入设备 (input devices) 512、图形处理器 (graphics processor) 506 和显示器 (display) 508，即常规的 CRT（阴极射线管 (cathode ray tube)）、LCD（液晶显示器 (liquid crystal display)）、LED（发光二极管 (light emitting diode)）、等离子显示器 (plasma display) 等。用户输入可从输入设备 512 接收，例如键盘、鼠标、触摸板、麦克风等。在一个实施例中，图形处理器 506 可包括多个着色器模块 (shader modules)、光栅化模块 (rasterization module) 等。上述每个模块甚至可以位于单个半导体 (semiconductor) 平台上以形成图形处理单元 (graphics processing unit，GPU)。




In the present description, a single semiconductor platform may refer to a sole unitary semiconductor-based integrated circuit or chip. It should be noted that the term single semiconductor platform may also refer to multi-chip modules with increased connectivity which simulate on-chip operation, and make substantial improvements over utilizing a conventional central processing unit (CPU) and bus implementation. Of course, the various modules may also be 45 situated separately or in various combinations of semiconductor platforms per the desires of the user.

> 
在本说明书中，单一半导体平台可以指唯一的整体式基于半导体的集成电路或芯片。应当注意，术语单一半导体平台还可以指具有增强连接性的多芯片模块，这些模块模拟片上操作，并且相较于使用传统中央处理器 (CPU) 和总线实现方式而言，带来了实质性改进。当然，根据用户的需求，各个模块也可以单独设置或以各种组合的方式设置在半导体平台中。




The system 500 may also include a secondary storage 510. The secondary storage 510 includes, for example, a hard disk drive and/or a removable storage drive, represent- 0 ing a floppy disk drive, a magnetic tape drive, a compact disk drive, digital versatile disk (DVD) drive, recording device, universal serial bus (USB) flash memory. The removable storage drive reads from and/or writes to a removable storage unit in a well-known manner.

> 
系统 500 还可包括辅助存储器 510。辅助存储器 510 包括例如硬盘驱动器(hard disk drive)和/或可移动存储驱动器(removable storage drive)，所述可移动存储驱动器表示软盘驱动器(floppy disk drive)、磁带驱动器(magnetic tape drive)、光盘驱动器(compact disk drive)、数字多功能光盘(digital versatile disk，DVD)驱动器、记录设备、通用串行总线(universal serial bus，USB)闪存。可移动存储驱动器以众所周知的方式从可移动存储单元(removable storage unit)读取和/或向其写入。




Computer programs, or computer control logic algorithms, may be stored in the main memory 504 and/or the secondary storage 510. Such computer programs, when executed, enable the system 500 to perform various functions. The memory 504, the storage 510, and/or any other storage are possible examples of computer-readable media.

> 
计算机程序或计算机控制逻辑算法可存储于主存储器 (main memory) 504和/或辅助存储器 (secondary storage) 510中。此类计算机程序在被执行时使系统500能够执行各种功能。存储器504、存储设备510和/或任何其他存储设备是计算机可读介质 (computer-readable media) 的可能示例。




In one embodiment, the architecture and/or functionality of the various previous figures may be implemented in the context of the central processor 501, the graphics processor 506, an integrated circuit (not shown) that is capable of at least a portion of the capabilities of both the central processor 501 and the graphics processor 506, a chipset (i.e., a group of integrated circuits designed to work and sold as a

> 
在一个实施例中，各先前附图的架构和/或功能可以在中央处理器 (central processor) 501、图形处理器 (graphics processor) 506、能够实现中央处理器 501 和图形处理器 506 二者能力的至少一部分的集成电路 (integrated circuit，未示出)、芯片组 (chipset，即一组被设计为协同工作并作为……销售的集成电路




21 unit for performing related functions, etc.), and/or any other integrated circuit for that matter.

> 
21 单元，用于执行相关功能等)，和/或任何其他集成电路 (integrated circuit)。




Still yet, the architecture and/or functionality of the various previous figures may be implemented in the context of a general computer system, a circuit board system, a game console system dedicated for entertainment purposes, an application-specific system, and/or any other desired system. For example, the system 500 may take the form of a desktop computer, laptop computer, server, workstation, game consoles, embedded system, and/or any other type of logic. Still yet, the system 500 may take the form of various other devices including, but not limited to a personal digital assistant (PDA) device, a mobile phone device, a television, etc.

> 
此外，前述各图的架构和/或功能还可以在通用计算机系统 (general computer system)、电路板系统 (circuit board system)、专用于娱乐目的的游戏控制台系统 (game console system dedicated for entertainment purposes)、专用系统 (application-specific system) 和/或任何其他期望系统的环境中实现。例如，系统 500 可以采取台式计算机 (desktop computer)、笔记本电脑 (laptop computer)、服务器 (server)、工作站 (workstation)、游戏控制台 (game consoles)、嵌入式系统 (embedded system) 和/或任何其他类型逻辑 (logic) 的形式。另外，系统 500 还可以采取各种其他设备的形式，包括但不限于个人数字助理设备 (personal digital assistant (PDA) device)、移动电话设备 (mobile phone device)、电视 (television) 等。




Further, while not shown, the system 500 may be coupled to a network (e.g., a telecommunications network, local area network (LAN), wireless network, wide area network (WAN) such as the Internet, peer-to-peer network, cable network, or the like) for communication purposes.

> 
此外，虽然未示出，但系统 500 可以耦合到网络（例如，电信网络 (telecommunications network)、局域网 (LAN)、无线网络 (wireless network)、诸如因特网 (Internet) 的广域网 (WAN)、对等网络 (peer-to-peer network)、有线网络 (cable network) 等）以进行通信。




FIG. 6 is a conceptual diagram of a graphics processing pipeline 600 implemented by the PPU 200 of FIG. 2, in accordance with one embodiment. The graphics processing pipeline 600 is an abstract flow diagram of the processing steps implemented to generate 2D computer-generated images from 3D geometry data. As is well-known, pipeline architectures may perform long latency operations more efficiently by splitting up the operation into a plurality of stages, where the output of each stage is coupled to the input of the next successive stage. Thus, the graphics processing pipeline 600 receives input data 601 that is transmitted from one stage to the next stage of the graphics processing pipeline 600 to generate output data 602. In one embodiment, the graphics processing pipeline 600 may represent a graphics processing pipeline defined by the OpenGL® API. As an option, the graphics processing pipeline 600 may be implemented in the context of the functionality and architecture of the previous Figures and/or any subsequent Figure (s).

> 
根据一个实施例，图6是由图2的并行处理单元 (PPU) 200实现的图形处理管线 (graphics processing pipeline) 600的概念图。图形处理管线600是用于从三维几何数据 (3D geometry data) 生成二维计算机生成图像 (2D computer-generated images) 所实现处理步骤的抽象流程图。如众所周知，管线架构 (pipeline architectures) 可以通过将操作拆分为多个阶段来更高效地执行长延迟操作 (long latency operations)，其中每个阶段的输出耦合到下一个相继阶段的输入。因此，图形处理管线600接收输入数据601，该输入数据从一个阶段传输到图形处理管线600的下一阶段，以生成输出数据602。在一个实施例中，图形处理管线600可以表示由OpenGL® API定义的图形处理管线。作为选项，图形处理管线600可以在先前附图和/或任何后续附图的功能和架构的上下文中实现。




As shown in FIG. 6, the graphics processing pipeline 600 comprises a pipeline architecture that includes a number of stages. The stages include, but are not limited to, a data assembly stage 610, a vertex shading stage 620, a primitive assembly stage 630, a geometry shading stage 640, a viewport scale, cull, and clip (VSCC) stage 650, a rasterization stage 660, a fragment shading stage 670, and a raster operations stage 680. In one embodiment, the input data 601 comprises commands that configure the processing units to implement the stages of the graphics processing pipeline 600 and geometric primitives (e.g., points, lines, triangles, quads, triangle strips or fans, etc.) to be processed by the stages. The output data 602 may comprise pixel data (i.e., color data) that is copied into a frame buffer or other type of surface data structure in a memory.

> 
如图 6 所示，图形处理流水线 (graphics processing pipeline) 600 包括一种包含多个阶段的流水线架构。这些阶段包括但不限于数据组装阶段 (data assembly stage) 610、顶点着色阶段 (vertex shading stage) 620、图元组装阶段 (primitive assembly stage) 630、几何着色阶段 (geometry shading stage) 640、视口缩放、剔除与裁剪 (VSCC) 阶段 (viewport scale, cull, and clip (VSCC) stage) 650、光栅化阶段 (rasterization stage) 660、片段着色阶段 (fragment shading stage) 670 以及光栅操作阶段 (raster operations stage) 680。在一个实施例中，输入数据 601 包括以下命令：这些命令用于配置处理单元以实现图形处理流水线 600 的各个阶段；输入数据 601 还包括将由这些阶段处理的几何图元 (geometric primitives)（例如点、线、三角形、四边形、三角形条带或扇形等）。输出数据 602 可以包括像素数据（即颜色数据），这些像素数据被复制到存储器中的帧缓冲 (frame buffer) 或其他类型的表面数据结构 (surface data structure) 中。




The data assembly stage 610 receives the input data 601 that specifies vertex data for high-order surfaces, primitives, or the like. The data assembly stage 610 collects the vertex data in a temporary storage or queue, such as by receiving a command from the host processor that includes a pointer to a buffer in memory and reading the vertex data from the buffer. The vertex data is then transmitted to the vertex shading stage 620 for processing.

> 
数据装配阶段 (data assembly stage) 610 接收输入数据 601，该输入数据指定高阶曲面 (high-order surfaces)、图元 (primitives) 等对象的顶点数据 (vertex data)。数据装配阶段 610 将顶点数据收集到临时存储或队列 (temporary storage or queue) 中，例如，通过接收来自主机处理器 (host processor) 的命令（该命令包含指向内存中缓冲区 (buffer) 的指针）并从该缓冲区读取顶点数据。随后，顶点数据被传输至顶点着色阶段 (vertex shading stage) 620 进行处理。




The vertex shading stage 620 processes vertex data by performing a set of operations (i.e., a vertex shader or a program) once for each of the vertices. Vertices may be, e.g., specified as a 4-coordinate vector (i.e., <x, y, z, w>) associated with one or more vertex attributes (e.g., color, texture coordinates, surface normal, etc.). The vertex shading stage

> 
顶点着色阶段 (vertex shading stage) 620 通过针对每个顶点执行一次一组操作（即顶点着色器 (vertex shader) 或程序 (program)）来处理顶点数据 (vertex data)。顶点 (vertices) 可以例如指定为与一个或多个顶点属性 (vertex attributes)（例如颜色 (color)、纹理坐标 (texture coordinates)、表面法线 (surface normal) 等）相关联的四坐标向量 (4-coordinate vector)（即 <x, y, z, w>）。顶点着色阶段




22 620 may manipulate individual vertex attributes such as position, color, texture coordinates, and the like. In other words, the vertex shading stage 620 performs operations on the vertex coordinates or other vertex attributes associated with a vertex. Such operations commonly including lighting operations (i.e., modifying color attributes for a vertex) and transformation operations (i.e., modifying the coordinate space for a vertex). For example, vertices may be specified using coordinates in an object-coordinate space, which are 10 transformed by multiplying the coordinates by a matrix that translates the coordinates from the object-coordinate space into a world space or a normalized-device-coordinate (NCD) space. The vertex shading stage 620 generates transformed vertex data that is transmitted to the primitive assembly 15 stage 630.

> 
22 620 可操纵单独的顶点属性，例如位置、颜色、纹理坐标等。换言之，顶点着色阶段 (vertex shading stage) 620 对与顶点相关联的顶点坐标或其他顶点属性执行操作。此类操作通常包括光照操作（即修改顶点的颜色属性）和变换操作（即修改顶点的坐标空间）。例如，顶点可以使用对象坐标空间 (object-coordinate space) 中的坐标来指定，这些坐标通过乘以一个矩阵来变换 10，该矩阵将坐标从对象坐标空间转换到世界空间 (world space) 或归一化设备坐标 (normalized-device-coordinate, NCD) 空间。顶点着色阶段 620 生成经变换的顶点数据，该数据被传输到图元装配 15 阶段 630。




The primitive assembly stage 630 collects vertices output by the vertex shading stage 620 and groups the vertices into geometric primitives for processing by the geometry shading stage 640. For example, the primitive assembly stage 630 20 may be configured to group every three consecutive vertices as a geometric primitive (i.e., a triangle) for transmission to the geometry shading stage 640. In some embodiments, specific vertices may be reused for consecutive geometric primitives (e.g., two consecutive triangles in a triangle strip 25 may share two vertices). The primitive assembly stage 630 transmits geometric primitives (i.e., a collection of associated vertices) to the geometry shading stage 640.

> 
图元组装阶段 (primitive assembly stage) 630 收集顶点着色阶段 (vertex shading stage) 620 输出的顶点 (vertices)，并将这些顶点分组为几何图元 (geometric primitives)，以供几何着色阶段 (geometry shading stage) 640 处理。例如，图元组装阶段 630 20 可以被配置为将每三个连续顶点分组为一个几何图元（即，三角形 (triangle)），以传输至几何着色阶段 640。在一些实施例中，特定顶点可被重用于连续的几何图元（例如，三角形条带 (triangle strip) 25 中的两个连续三角形可共享两个顶点）。图元组装阶段 630 将几何图元（即，相关联顶点的集合）传输至几何着色阶段 640。




The geometry shading stage 640 processes geometric primitives by performing a set of operations (i.e., a geometry shader or program) on the geometric primitives. Tessellation operations may generate one or more geometric primitives from each geometric primitive. In other words, the geometry shading stage 640 may subdivide each geometric primitive into a finer mesh of two or more geometric primitives for 35 processing by the rest of the graphics processing pipeline 600. The geometry shading stage 640 transmits geometric primitives to the viewport SCC stage 650.

> 
几何着色阶段 (geometry shading stage) 640通过对几何图元 (geometric primitives) 执行一组操作（即几何着色器 (geometry shader) 或程序）来处理几何图元。镶嵌 (tessellation) 操作可从每个几何图元生成一个或多个几何图元。换言之，几何着色阶段 (geometry shading stage) 640可将每个几何图元细分为由两个或更多几何图元组成的更精细网格 (finer mesh)，以供图形处理管线 (graphics processing pipeline) 600的其余部分进行处理。几何着色阶段 (geometry shading stage) 640将几何图元传输至视口 (viewport) SCC阶段 (stage) 650。




In one embodiment, the graphics processing pipeline 600 may operate within a streaming multiprocessor and the vertex shading stage 620, the primitive assembly stage 630, the geometry shading stage 640, the fragment shading stage 670, and/or hardware/software associated therewith, may sequentially perform processing operations. Once the sequential processing operations are complete, in one 45 embodiment, the viewport SCC stage 650 may utilize the data. In one embodiment, primitive data processed by one or more of the stages in the graphics processing pipeline 600 may be written to a cache (e.g. L1 cache, a vertex cache, etc.). In this case, in one embodiment, the viewport SCC 0 stage 650 may access the data in the cache. In one embodiment, the viewport SCC stage 650 and the rasterization stage 660 are implemented as fixed function circuitry.

> 
在一个实施例中，图形处理管线 (graphics processing pipeline) 600 可在流式多处理器 (streaming multiprocessor) 内操作，并且顶点着色阶段 620、图元装配阶段 630、几何着色阶段 640、片段着色阶段 670 和/或与其相关联的硬件/软件可依次执行处理操作。在顺序处理操作完成后，在一个 45 实施例中，视口 SCC 阶段 650 可利用该数据。在一个实施例中，由图形处理管线 600 中的一个或多个阶段处理的图元数据 (primitive data) 可被写入高速缓存 (cache)（例如 L1 高速缓存、顶点高速缓存等）。在这种情况下，在一个实施例中，视口 SCC 0 阶段 650 可访问高速缓存中的数据。在一个实施例中，视口 SCC 阶段 650 和光栅化阶段 (rasterization stage) 660 被实现为固定功能电路 (fixed function circuitry)。




The viewport SCC stage 650 performs viewport scaling, culling, and clipping of the geometric primitives. Each 55 surface being rendered to is associated with an abstract camera position. The camera position represents a location of a viewer looking at the scene and defines a viewing frustum that encloses the objects of the scene. The viewing frustum may include a viewing plane, a rear plane, and four ) clipping planes. Any geometric primitive entirely outside of the viewing frustum may be culled (i.e., discarded) because the geometric primitive will not contribute to the final rendered scene. Any geometric primitive that is partially inside the viewing frustum and partially outside the viewing 55 frustum may be clipped (i.e., transformed into a new geometric primitive that is enclosed within the viewing frustum. Furthermore, geometric primitives may each be scaled based

> 
视口 SCC 阶段 (viewport SCC stage) 650 对几何图元 (geometric primitive) 执行视口缩放 (viewport scaling)、剔除 (culling) 和裁剪 (clipping)。每个正在渲染到的表面 (surface) 55 都关联着一个抽象的相机位置 (camera position)。该相机位置表示观看者观察场景时所处的位置，并定义一个包围场景中各物体的视锥体 (viewing frustum)。视锥体可包括一个视平面 (viewing plane)、一个后平面 (rear plane) 以及四个 ) 裁剪平面 (clipping plane)。任何完全位于视锥体之外的几何图元都可以被剔除 (cull)（即丢弃 (discard)），因为该几何图元不会对最终渲染出的场景有贡献。任何部分位于视锥体内部、部分位于视锥体 (viewing 55 frustum) 之外的几何图元都可以被裁剪 (clip)（即变换为一个被包围在视锥体内的新几何图元）。此外，各几何图元还可以各自基于缩放 (scaling)




23 on a depth of the viewing frustum. All potentially visible geometric primitives are then transmitted to the rasterization stage 660.

> 
23 涉及视锥体 (viewing frustum) 的深度。随后，所有可能可见的几何图元 (geometric primitives) 被传输至光栅化阶段 (rasterization stage) 660。




The rasterization stage 660 converts the 3D geometric primitives into 2D fragments (e.g. capable of being utilized for display, etc.). The rasterization stage 660 may be configured to utilize the vertices of the geometric primitives to setup a set of plane equations from which various attributes can be interpolated. The rasterization stage 660 may also compute a coverage mask for a plurality of pixels that indicates whether one or more sample locations for the pixel intercept the geometric primitive. In one embodiment, z-testing may also be performed to determine if the geometric primitive is occluded by other geometric primitives that have already been rasterized. The rasterization stage 660 generates fragment data (i.e., interpolated vertex attributes associated with a particular sample location for each covered pixel) that are transmitted to the fragment shading stage 670.

> 
光栅化阶段 (rasterization stage) 660 将三维几何图元 (geometric primitives) 转换为二维片段 (fragments)（例如可用于显示等）。光栅化阶段 660 可以被配置为利用几何图元的顶点来建立一组平面方程 (plane equations)，从中可以插值出各种属性 (attributes)。光栅化阶段 660 还可以计算多个像素的覆盖掩码 (coverage mask)，该覆盖掩码指示像素的一个或多个采样位置 (sample locations) 是否与几何图元相交。在一个实施例中，还可以执行 z 测试 (z-testing)，以确定几何图元是否被已经光栅化的其他几何图元遮挡 (occluded)。光栅化阶段 660 生成片段数据（即与每个被覆盖像素的特定采样位置相关联的插值顶点属性），这些片段数据被传输到片段着色阶段 (fragment shading stage) 670。




The fragment shading stage 670 processes fragment data by performing a set of operations (i.e., a fragment shader or a program) on each of the fragments. The fragment shading stage 670 may generate pixel data (i.e., color values) for the fragment such as by performing lighting operations or sampling texture maps using interpolated texture coordinates for the fragment. The fragment shading stage 670 generates pixel data that is transmitted to the raster operations stage 680.

> 
片段着色阶段 (fragment shading stage) 670 通过对每个片段 (fragment) 执行一组操作（即片段着色器 (fragment shader) 或程序）来处理片段数据。片段着色阶段 670 可为片段生成像素数据 (pixel data)（即颜色值 (color values)），例如通过执行光照操作 (lighting operations) 或使用片段的插值纹理坐标 (interpolated texture coordinates) 对纹理贴图 (texture maps) 进行采样来实现。片段着色阶段 670 生成的像素数据被传输至光栅化操作阶段 (raster operations stage) 680。




The raster operations stage 680 may perform various operations on the pixel data such as performing alpha tests, stencil tests, and blending the pixel data with other pixel data corresponding to other fragments associated with the pixel. When the raster operations stage 680 has finished processing the pixel data (i.e., the output data 602), the pixel data may be written to a render target such as a frame buffer, a color buffer, or the like.

> 
光栅操作阶段 (raster operations stage) 680 可对像素数据 (pixel data) 执行各种操作，例如执行 alpha 测试 (alpha tests)、模板测试 (stencil tests)，以及将像素数据与对应于与该像素相关联的其他片段 (fragments) 的其他像素数据进行混合 (blending)。当光栅操作阶段 (raster operations stage) 680 已完成对像素数据（即输出数据 602）的处理时，可将像素数据写入渲染目标 (render target)，例如帧缓冲 (frame buffer)、颜色缓冲 (color buffer) 等。




It will be appreciated that one or more additional stages may be included in the graphics processing pipeline 600 in addition to or in lieu of one or more of the stages described above. Various implementations of the abstract graphics processing pipeline may implement different stages. Furthermore, one or more of the stages described above may be excluded from the graphics processing pipeline in some embodiments (such as the geometry shading stage 640). Other types of graphics processing pipelines are contemplated as being within the scope of the present disclosure. Furthermore, any of the stages of the graphics processing pipeline 600 may be implemented by one or more dedicated hardware units within a graphics processor such as PPU 200. Other stages of the graphics processing pipeline 600 may be implemented by programmable hardware units such as the SM 340 of the PPU 200.

> 
应当理解，图形处理流水线 (graphics processing pipeline) 600 中还可以包括一个或多个附加阶段，以补充或替代上述一个或多个阶段。抽象图形处理流水线 (abstract graphics processing pipeline) 的各种实现可以实现不同的阶段。此外，在某些实施例中，图形处理流水线中可以不包括上述一个或多个阶段（例如几何着色阶段 (geometry shading stage) 640）。其他类型的图形处理流水线也被预期属于本公开的范围。此外，图形处理流水线 600 的任一阶段可以由图形处理器 (graphics processor)（例如 PPU 200）内的一个或多个专用硬件单元实现。图形处理流水线 600 的其他阶段可以由可编程硬件单元（例如 PPU 200 的 SM 340）实现。




The graphics processing pipeline 600 may be implemented via an application executed by a host processor, such as a CPU 501. In one embodiment, a device driver may implement an application programming interface (API) that defines various functions that can be utilized by an application in order to generate graphical data for display. The device driver is a software program that includes a plurality of instructions that control the operation of the PPU 200. The API provides an abstraction for a programmer that lets a programmer utilize specialized graphics hardware, such as the PPU 200, to generate the graphical data without requiring the programmer to utilize the specific instruction set for the PPU 200. The application may include an API call that is routed to the device driver for the PPU 200. The device driver interprets the API call and performs various operations to respond to the API call. In some instances, the

> 
图形处理管线 (graphics processing pipeline) 600 可以经由由主机处理器（例如 CPU 501）执行的应用程序来实现。在一个实施例中，设备驱动程序 (device driver) 可以实现应用程序编程接口 (application programming interface, API)，该接口定义了可由应用程序利用的各种功能，以便生成用于显示的图形数据。设备驱动程序是一种软件程序，其包括控制 PPU 200 的操作的多个指令。该 API 为程序员提供了一种抽象，使程序员能够利用专用图形硬件（例如 PPU 200）来生成图形数据，而无需程序员使用 PPU 200 的特定指令集。应用程序可以包括被路由到 PPU 200 的设备驱动程序的 API 调用。设备驱动程序解释该 API 调用并执行各种操作以响应该 API 调用。在一些情况下，该




24 device driver may perform operations by executing instructions on the CPU 501. In other instances, the device driver may perform operations, at least in part, by launching operations on the PPU 200 utilizing an input/output interface between the CPU 501 and the PPU 200. In one embodiment, the device driver is configured to implement the graphics processing pipeline 600 utilizing the hardware of the PPU 200.

> 
24 设备驱动程序 (device driver) 可通过在 CPU 501 上执行指令来执行操作。在其他情形中，设备驱动程序可至少部分地通过利用 CPU 501 与 PPU 200 之间的输入/输出接口 (input/output interface) 在 PPU 200 上启动操作来执行操作。在一个实施例中，设备驱动程序被配置为利用 PPU 200 的硬件来实现图形处理管线 (graphics processing pipeline) 600。




Various programs may be executed within the PPU 200 in 10 order to implement the various stages of the graphics processing pipeline 600. For example, the device driver may launch a kernel on the PPU 200 to perform the vertex shading stage 620 on one SM 340 (or multiple SMs 340). The device driver (or the initial kernel executed by the PPU 15 200) may also launch other kernels on the PPU 200 to perform other stages of the graphics processing pipeline 600, such as the geometry shading stage 640 and the fragment shading stage 670. In addition, some of the stages of the graphics processing pipeline600may be implemented 20 on fixed unit hardware such as a rasterizer or a data assembler implemented within the PPU 200. It will be appreciated that results from one kernel may be processed by one or more intervening fixed function hardware units before being processed by a subsequent kernel on an SM 25 340.

> 
可以在 PPU（并行处理单元，parallel processing unit）200 内执行各种程序，以 10 实现图形处理流水线 (graphics processing pipeline) 600 的各个阶段。例如，设备驱动程序 (device driver) 可以在一个 SM（流式多处理器，streaming multiprocessor）340（或多个 SM 340）上启动内核 (kernel)，以在 PPU 200 上执行顶点着色阶段 (vertex shading stage) 620。设备驱动程序（或由 PPU 15 200 执行的初始内核）还可以在 PPU 200 上启动其他内核，以执行图形处理流水线 600 的其他阶段，例如几何着色阶段 (geometry shading stage) 640 和片段着色阶段 (fragment shading stage) 670。此外，图形处理流水线 600 的一些阶段可 20 在固定单元硬件 (fixed unit hardware) 上实现，例如在 PPU 200 内实现的光栅化器 (rasterizer) 或数据装配器 (data assembler)。应当理解，来自一个内核的结果在由 SM 25 340 上的后续内核处理之前，可以由一个或多个中间固定功能硬件单元 (fixed function hardware unit) 处理。




FIG. 7A is a conceptual diagram of a two processor configuration 700, in accordance with one embodiment. As shown, a first GPU 139(0) and a second GPU 139(1) are configured to communicate through a high-speed link 150 and a system interface such as a PCIe interface 710. Communication through the high-speed link 150 includes, without limitation, transmitting, copying and/or moving pages of data from a source memory circuit at one GPU 139 to a target memory circuit at the other GPU 139. The data may 35 be represented in a compressed format or not compressed. In one embodiment, the PCIe interface 710 is coupled to a CPU (not shown), and the CPU is configured to execute at least one driver for the GPUs 139. The at least one driver is configured to perform various techniques described herein, 40 such as the method 120 of FIG. 1C. Furthermore, the GPUs 139 are configured to perform method 100 of FIG. 1A and/or method 110 of FIG. 1B.

> 
图7A是根据一个实施例的双处理器配置700的概念图。如图所示，第一GPU 139(0)和第二GPU 139(1)被配置为通过高速链路150和诸如PCIe接口710的系统接口进行通信。通过高速链路150的通信包括但不限于：从一个GPU 139处的源存储电路传输、复制和/或移动数据页到另一个GPU 139处的目标存储电路。所述数据可以以压缩格式表示，也可以不压缩。在一个实施例中，PCIe接口710耦合到CPU(未示出)，并且该CPU被配置为执行用于GPU 139的至少一个驱动程序。所述至少一个驱动程序被配置为执行本文描述的各种技术，诸如图1C的方法120。此外，GPU 139被配置为执行图1A的方法100和/或图1B的方法110。




In one embodiment, the first GPU and the second GPU are coupled together using a first high-speed link 150 (e.g., 45 NVLINK) and configured to render frames for a first display device (not shown). In another embodiment, illustrated in FIG. 7B, a third GPU and a fourth GPU are coupled together using a second high-speed link $\mathbf{150}(\mathbf{1})$ and configured to render frames for a second display device. The first GPU 0 through fourth GPU may be further coupled together using another type of high-speed interconnect, shown herein as a PCI express (PCIe) interface 710, to provide communication among the GPUs.

> 
在一个实施例中，第一 GPU（图形处理器，graphics processing unit）和第二 GPU 通过第一高速链路（high-speed link）150（例如 45 NVLINK）耦合在一起，并被配置用于为第一显示设备（display device）（未示出）渲染帧。在另一个实施例中，如图 7B 所示，第三 GPU 和第四 GPU 通过第二高速链路 $\mathbf{150}(\mathbf{1})$ 耦合在一起，并被配置用于为第二显示设备（display device）渲染帧。第一 GPU 0 至第四 GPU 还可通过另一种类型的高速互连（high-speed interconnect）——本文中示为 PCI express（PCIe）接口 710——耦合在一起，以提供各 GPU 之间的通信。




FIG. 7B is a conceptual diagram of a four processor 55 configuration 702, in accordance with one embodiment. As shown, a first GPU 139(0) and a second GPU 139(1) are configured to communicate through a first high-speed link 150(0) and a system interface such as a PCIe interface 710. Furthermore, a third GPU 139(2) and a fourth GPU 139(3) 50 are configured to communicate through a second high-speed link 150(1) and a system interface such as PCIe interface 710. Communication through the high-speed links 150(0), 150(1) includes, without limitation, transmitting, copying and/or moving pages of data from a source memory circuit 55 at one GPU 139 to a target memory circuit at a different GPU 139. In one embodiment, the PCIe interface 710 is coupled to a CPU (not shown), and the CPU is configured to execute

> 
图7B是根据一个实施例的四处理器55配置702的概念图。如图所示，第一图形处理器 (GPU) 139(0)和第二图形处理器 (GPU) 139(1)被配置为通过第一高速链路 (high-speed link) 150(0)和诸如PCIe接口 (PCIe interface) 710之类的系统接口 (system interface) 进行通信。此外，第三图形处理器 (GPU) 139(2)和第四图形处理器 (GPU) 139(3) 50被配置为通过第二高速链路 (high-speed link) 150(1)和诸如PCIe接口 (PCIe interface) 710之类的系统接口 (system interface) 进行通信。通过高速链路150(0)、150(1)进行的通信包括但不限于：将数据页 (pages of data) 从一个GPU 139处的源存储器电路 (memory circuit) 55传输、复制和/或移动到不同GPU 139处的目标存储器电路。在一个实施例中，PCIe接口710耦合到中央处理器 (CPU)（未示出），并且该CPU被配置为执行




25 at least one driver for the GPUs 139. The at least one driver is configured to perform various techniques described herein, such as the method 120 of FIG. 1C. Furthermore, the GPUs 139 are configured to perform method 100 of FIG. 1A and/or method 110 of FIG. 1B. While two GPUs 139 are shown coupled to each high-speed link 150, various embodiments may implement different high-speed link configurations that accommodate more than two GPUs 139.

> 
25 至少一个用于所述GPU 139的驱动程序 (driver)。所述至少一个驱动程序 (driver) 被配置为执行本文描述的各种技术，诸如FIG. 1C的方法120。此外，所述GPU 139被配置为执行FIG. 1A的方法100和/或FIG. 1B的方法110。尽管图中示出了两个GPU 139耦合到每个高速链路 (high-speed link) 150，但各种实施例可以实现容纳多于两个GPU 139的不同高速链路 (high-speed link) 配置。




FIG. 7C is a conceptual diagram of a second four processor configuration 704, in accordance with one embodiment. As shown, four GPUs 139(0), 139(1), 139(2), and 139(3) are configured to communicate through a high-speed link $\mathbf{150}(\mathbf{0})$ and a system interface such as a PCIe interface 710. Communication through the high-speed link 150 includes, without limitation, transmitting, copying and/or moving pages of data from a source memory circuit at one GPU 139 to a target memory circuit at a different GPU 139. In one embodiment, the PCIe interface 710 is coupled to a CPU (not shown), and the CPU is configured to execute at least one driver for the GPUs 139. The at least one driver is configured to perform various techniques described herein, such as the method 120 of FIG. 1C. Furthermore, the GPUs 139 are configured to perform method 100 of FIG. 1A and/or method 110 of FIG. 1B. While four GPUs 139 are shown coupled to high-speed link 150, various embodiments may implement different high-speed link configurations that accommodate, three GPUs 139, or more than four GPUs 139.

> 
图 7C 是根据一个实施例的第二四处理器配置 704 的概念图。如图所示，四个 GPU 139(0)、139(1)、139(2) 和 139(3) 被配置为通过高速链路 (high-speed link) $\mathbf{150}(\mathbf{0})$ 以及诸如 PCIe 接口 710 之类的系统接口 (system interface) 进行通信。通过高速链路 150 的通信包括但不限于：将数据页 (pages of data) 从一个 GPU 139 处的源存储器电路 (memory circuit) 传输、复制和/或移动到另一个不同 GPU 139 处的目标存储器电路。在一个实施例中，PCIe 接口 710 耦合到 CPU（未示出），并且该 CPU 被配置为执行用于 GPU 139 的至少一个驱动程序 (driver)。该至少一个驱动程序被配置为执行本文所述的各种技术，诸如 图 1C 的方法 120。此外，GPU 139 被配置为执行图 1A 的方法 100 和/或图 1B 的方法 110。尽管示出了四个 GPU 139 耦合到高速链路 150，但各种实施例可以实现不同的高速链路配置，以适应三个 GPU 139 或多于四个 GPU 139。




In one embodiment, GPU 139(0) and GPU 139(1) are 30 configured to render a first frame. In another embodiment, GPU 139(2) and GPU 139(3) are configured to render a second frame. In certain embodiments, the first fame is displayed on the left side of a virtual-reality display system and the second frame is displayed on the right side of the virtual-reality display system. In certain embodiments AFR is implemented with GPUs 139(0) through 139(3). For example, GPUs 139(0), 139(1) may work together using checkerboard work allocation to render even frames, and GPUs 139(2), 139(3) may work together using checkerboard work allocation to render odd frames. In another example, GPUs 139(0), 139(1) may work together using checkerboard work allocation to render left eye frames in a virtual reality system, and GPUs 139(2), 139(3) may work together using checkerboard work allocation to render right eye frames in the virtual reality system.

> 
在一个实施例中，GPU 139(0) 和 GPU 139(1) 被配置为渲染第一帧。在另一实施例中，GPU 139(2) 和 GPU 139(3) 被配置为渲染第二帧。在某些实施例中，第一帧显示在虚拟现实显示系统 (virtual-reality display system) 的左侧，第二帧显示在虚拟现实显示系统的右侧。在某些实施例中，AFR（交替帧渲染，alternate frame rendering）通过 GPU 139(0) 到 139(3) 实现。例如，GPU 139(0)、139(1) 可以协同工作，利用棋盘式工作分配 (checkerboard work allocation) 渲染偶数帧，而 GPU 139(2)、139(3) 可以协同工作，采用棋盘式工作分配渲染奇数帧。在另一个示例中，GPU 139(0)、139(1) 可以协同工作，利用棋盘式工作分配渲染虚拟现实系统中的左眼帧 (left eye frames)，而 GPU 139(2)、139(3) 可以协同工作，采用棋盘式工作分配渲染虚拟现实系统中的右眼帧。




Distributing rendering on multiple GPUs reduces rendering latency and provides a general and scalable GPU computation environment relative to conventional techniques. Access to data stored in a remote memory is provided through a high-speed data link coupled to the multiple GPUs. Hardware access counters in each GPU are configured to identify highly accessed pages of data retrieved from the remote memory while a frame is rendered, triggering a notification to be sent to an associated driver. In response to the notification, the driver schedules an operation to copy the identified page of data from the remote memory to the local memory of the GPU prior to rendering a subsequent frame. The hardware access counter may selectively count access requests to the same page of data, based on rendering pass, context, and additional conditions.

> 
将渲染分发到多个GPU (graphics processing unit) 上可降低渲染延迟，并相对于传统技术提供通用且可扩展的GPU计算环境。对存储在远程存储器 (remote memory) 中的数据的访问是通过耦合到该多个GPU的高速数据链路 (high-speed data link) 来提供的。每个GPU中的硬件访问计数器 (hardware access counter) 被配置为在渲染帧时识别从远程存储器获取的被高度访问的数据页 (page of data)，从而触发向关联驱动程序 (driver) 发送通知。响应于该通知，驱动程序调度一项操作，以在渲染后续帧之前将所识别的数据页从远程存储器复制到该GPU的本地存储器 (local memory)。硬件访问计数器可以基于渲染通道 (rendering pass)、上下文 (context) 以及附加条件，选择性地计数对同一数据页的访问请求。




In one embodiment, a local L2 cache is configured to coalesce requests before performing a write back operation to improve transfer efficiency. Similarly, the local L2 cache may coalesce adjoined requests, also to improve transfer efficiency by turning multiple small requests into a larger block transfer. In particular, this L2 cache behavior may be

> 
在一个实施例中，本地L2缓存被配置为在执行写回 (write back) 操作之前合并 (coalesce) 请求，以提高传输效率。类似地，本地L2缓存也可以合并相邻请求，同样通过将多个小请求转换为更大的块传输来提高传输效率。特别地，这种L2缓存行为可以




US 10,430,915 B2

26 implemented by configuring the L2 cache to use a write-back policy for a peer aperture.

> 
26 通过将二级缓存 (L2 cache) 配置为对对等孔径 (peer aperture) 采用回写策略 (write-back policy) 来实现。




In certain embodiments, the driver is configured to occasionally perform experiments by adjusting settings and recording which settings are beneficial for future use. For example, the driver can try using a surface in a particular pass using direct remote access and then using a preresolving copy. By measuring performance for both surface access configurations, the driver can select the faster con- 10 figuration for normal or extended operation. Another experiment the driver may perform is to broadcast all rendering to all GPUs as opposed to distributing the work. Broadcasting clearly gives no scaling, but also does no harm and is useful whenever a pass is low on processing requirements but 15 produces large amounts of data. Shadow map rendering is such an example. If the work is distributed, the complete shadow map is available in both GPUs for later use.

> 
在某些实施例中，驱动程序 (driver) 被配置为偶尔通过调整设置并记录哪些设置对将来使用有益来执行实验。例如，驱动程序可以尝试在特定渲染通道 (pass) 中通过直接远程访问 (direct remote access) 使用表面 (surface)，然后使用预解析拷贝 (preresolving copy)。通过测量两种表面访问配置的性能，驱动程序可以选择更快的配置 (con- 10 figuration) 用于正常或扩展操作。驱动程序可能执行的另一项实验是将所有渲染 (rendering) 广播 (broadcast) 到所有图形处理器 (GPU)，而不是分配工作。广播显然不提供扩展性，但也没有害处，并且当某个渲染通道 (pass) 的处理需求低但 15 会产生大量数据时很有用。阴影贴图渲染 (shadow map rendering) 就是这样一个例子。如果工作被分配，完整的阴影贴图 (shadow map) 在两个图形处理器 (GPU) 中都可用于后续使用。




The driver might decide that certain passes can be performed entirely on one GPU and other passes performed 0 entirely on another GPU. Shadow map rendering is an example where this approach can have benefits. In a scenario where there are $\mathrm{N}$ light sources on a scene requiring $\mathrm{N}$ shadow maps, one GPU might process the generation of $\mathrm{N}/2$ shadow maps, while another GPU can process the remaining 25 shadow maps. While the GPUs are rendering the next set of shadow maps, the completed shadow maps can be asynchronously copied over to the other GPU (e.g., using the copy engine (CE)).

> 
驱动程序可能决定，某些渲染通道 (rendering pass) 可以完全在一个 GPU 上执行，而其他通道则完全在另一个 GPU 上执行 0。阴影贴图渲染 (shadow map rendering) 就是这样一种可以从中获益的做法示例。在场景中存在 $\mathrm{N}$ 个光源、需要 $\mathrm{N}$ 个阴影贴图的场景中，一个 GPU 可能处理 $\mathrm{N}/2$ 个阴影贴图的生成，而另一个 GPU 可以处理剩余的 25 个阴影贴图。在这些 GPU 渲染下一组阴影贴图的同时，已完成的阴影贴图可以异步复制到另一个 GPU（例如，使用复制引擎 (copy engine, CE)）。




## Driver Methods

In various embodiments, the driver may implement certain methods and techniques for dynamically managing and optimizing GPU operation and data placement for multiple 35 GPUs. For example, the driver may run different experiments, each with different settings to determine which setting or combination of settings best optimize one or more execution metrics (e.g., frame rate, rendering latency, etc.). During and/or after each experiment, the driver measures execution metrics that indicate resulting performance for the experiment. Each experiment may be applied to one or more rendered frames. A given experiment or sequence of experiments may be run periodically, at an application start up, in response to changes or instructions from an application, at a specific point during execution of an application (e.g., at the start of a new game level), or in response to any other technically feasible trigger. A useful experiment can typically be run in one frame time (or potentially less). Consequently, ongoing, dynamic optimization may be performed 50 periodically and/or at various points in application execution without interfering with normal operation of the application.

> 
在各种实施例中，驱动程序 (driver) 可实现某些方法和技巧，用于动态管理和优化多个 35 GPU (graphics processing unit，图形处理器) 的 GPU 操作 (GPU operation) 和数据放置 (data placement)。例如，驱动程序可运行不同的实验 (experiment)，每个实验具有不同的设置，以确定哪种设置或设置组合能够最佳地优化一个或多个执行指标 (execution metric)（例如帧率 (frame rate)、渲染延迟 (rendering latency) 等）。在每个实验期间和/或之后，驱动程序测量用于指示该实验所得性能的执行指标。每个实验可应用于一个或多个已渲染的帧 (frame)。给定的实验或实验序列可周期性地运行、在应用 (application) 启动时运行、响应于来自应用的变化或指令而运行、在应用执行期间的特定时点运行（例如在新游戏关卡 (game level) 开始时），或响应于任何其他技术上可行的触发 (trigger) 而运行。有用的实验通常可在一个帧时间 (frame time) 内（或可能更短的时间内）运行完成。因此，可持续的、动态的优化可 50 周期性地和/或在应用执行中的各个时点执行，而不会干扰应用的正常运行。




The settings include, without limitation, whether to copy or not copy a given page or pages (e.g., intensely accessed pages), whether to broadcast rendering to all GPUs or 55 distribute rendering among the GPUs, and which GPUs are tasked to render which rendering passes. More generally, the settings may include any technically feasible variations in mapping computational tasks to multiple GPUs.

> 
所述设置包括但不限于：是否复制给定的一个或多个页（page）（例如被密集访问的页），是将渲染广播（broadcast）到所有GPU还是在GPU之间55分发（distribute）渲染，以及由哪些GPU负责渲染哪些渲染通道（rendering pass）。更一般地，所述设置可以包括将计算任务（computational task）映射（mapping）到多个GPU的任何技术上可行的变化形式。




In an exemplary experiment, the driver selects one or 60 more settings that render a first frame without scheduling copy commands (a copy setting of "no"), causing any access requests to remote data to require a remote access rather than having the data copied locally in advance (a copy setting of "yes"). While the first frame is rendered, the driver may 65 receive one or more notifications that identify certain pages of data as having met an access count threshold (candidates to be copied). In a subsequent second frame, the driver may

> 
在一个示例性实验中，驱动程序 (driver) 选择一个或 60 多个设置，这些设置在不调度复制命令 (copy command) 的情况下渲染第一帧 (frame)（复制设置 (copy setting) 为“否”），使得对远程数据的任何访问请求都需要进行远程访问 (remote access)，而不是预先将数据复制到本地（复制设置为“是”）。在渲染第一帧期间，驱动程序可 65 接收一个或多个通知，这些通知将某些数据页 (page) 标识为已达到访问计数阈值 (access count threshold)（即待复制的候选页）。在随后的第二帧中，驱动程序可




27 schedule copy commands to copy the identified pages of data to a consuming GPU prior to the pages of data being accessed by the consuming GPU. A first rendering time is measured for the first frame and a second rendering time is measured for the second frame. The driver may then proceed using whichever setting (copy "yes" or "no") provides a superior rendering time. Furthermore, the driver may periodically run this and/or additional experiments using a variety of different settings to dynamically optimize performance.

> 
27 调度复制命令 (copy command)，以在消费 GPU (consuming GPU) 访问所识别的数据页 (page of data) 之前，将这些数据页复制到该消费 GPU。测量第一帧 (frame) 的第一渲染时间 (rendering time)，并测量第二帧的第二渲染时间。随后，驱动程序 (driver) 可以采用能够提供更优渲染时间的任一设置（复制“是”或“否”）继续执行。此外，驱动程序可以周期性地使用多种不同设置来运行该实验和/或其他实验，以动态优化性能 (performance)。




In one embodiment, the driver examines a given workload to generate a data access locality estimate for the workload. In certain scenarios the workload may be associated with rendering one or more frames, while in other scenarios the workload may be associated with more general computational tasks. The driver determines a workload split that distributes the workload among the GPUs based on the data access locality estimate. In an exemplary experiment, the driver selects one or more settings to render a first frame according to a workload split that is based on the data access locality estimate for the frame. The driver may generate different data access locality estimates and determine different workload splits based on the different data access locality estimates. The driver may then render multiple frames according to the different workload splits and measure one or more execution metrics for the frames. The driver may then select a workload split that optimizes a particular execution metric, such as rendering time or task completion time. The driver may use an execution metric for one experimental run to refine a subsequent data access locality estimate. In certain embodiments, the driver performs one or more experiments (e.g., on a characteristic subset of the workload) to determine an optimal workload split among the GPUs prior to dispatching the actual work- 35 load on the GPUs.

> 
在一个实施例中，驱动程序 (driver) 检查给定的工作负载 (workload)，以生成该工作负载的数据访问局部性估计 (data access locality estimate)。在某些场景中，工作负载可以与渲染一个或多个帧 (frame) 相关联，而在其他场景中，工作负载可以与更一般的计算任务相关联。驱动程序基于该数据访问局部性估计确定工作负载划分 (workload split)，该划分将工作负载分配到各 GPU 之间。在一个示例性实验 (experiment) 中，驱动程序根据基于该帧的数据访问局部性估计的工作负载划分，选择一个或多个设置 (setting) 来渲染第一帧。驱动程序可以生成不同的数据访问局部性估计，并基于这些不同的数据访问局部性估计确定不同的工作负载划分。随后，驱动程序可以根据不同的工作负载划分渲染多个帧，并测量这些帧的一个或多个执行度量指标 (execution metric)。然后，驱动程序可以选择优化特定执行度量指标（例如渲染时间或任务完成时间）的工作负载划分。驱动程序可以使用一次实验运行的执行度量指标来改进后续的数据访问局部性估计。在某些实施例中，驱动程序在将实际工作负载 35 分派到 GPU 上之前，执行一个或多个实验（例如，针对工作负载的特征子集进行实验），以确定各 GPU 之间的最优工作负载划分。




FIG. 8 illustrates a flowchart of a method 800 for managing GPU operation, in accordance with one embodiment. Although the method 800 is described in conjunction with the systems of FIGS. 2-7, any processing system that implements method 800 is within the scope and spirit of embodiments of the present disclosure. In various embodiments, method 800 is implemented in the context of a graphics system, configured to render graphics frames from scene information comprising graphics primitives. One or more operations of the method 800 may be performed by task-specific circuitry or by a combination of task-specific circuitry and general-purpose processing units. In one embodiment, method 800 is performed by a processing system, which may include a general purpose central processing unit (CPU), a parallel (PPU), such as PPU 200 of FIG. 2, or any combination thereof. In one embodiment, a processing unit (e.g., a CPU) is configured to execute a driver to perform method 800.

> 
FIG. 8示出了根据一个实施例的用于管理GPU操作的方法800的流程图。尽管方法800是结合图2至图7的系统进行描述的，但任何实现方法800的处理系统都落入本公开实施例的范围和主旨之内。在各种实施例中，方法800在图形系统的情境中实现，该图形系统被配置为根据包括图形基元 (graphics primitives) 的场景信息来渲染图形帧。方法800的一个或多个操作可以由专用电路来执行，或者由专用电路与通用处理单元的组合来执行。在一个实施例中，方法800由处理系统执行，该处理系统可以包括通用中央处理单元 (CPU)、并行处理单元 (PPU)（例如图2的PPU 200），或者其任意组合。在一个实施例中，处理单元（例如CPU）被配置为执行驱动器 (driver) 以执行方法800。




At step 802, the processing unit selects an experiment. 5: The driver may select the experiment periodically, at an application start up, in response to changes or instructions from an application, at a specific point during execution of an application, or in response to any other technically feasible trigger. In one embodiment, the driver may select among a set of different predefined experiments. In another embodiment, the driver may select an experiment by traversing a tree of different available setting configurations. A given experiment specifies specific settings and variations of the settings. At step 804, the processing unit generates one or more GPU command streams according to the elected experiment.

> 
在步骤 802 中，处理单元选择一个实验。5：驱动程序 (driver) 可以周期性地、在应用程序启动时、响应来自应用程序的变化或指令、在应用程序执行过程中的特定时间点、或响应任何其他技术上可行的触发条件来选择该实验。在一个实施例中，驱动程序可以从一组不同的预定义实验中进行选择。在另一个实施例中，驱动程序可以通过遍历不同可用设置配置的树来选择实验。给定的实验指定具体的设置以及这些设置的变体。在步骤 804 中，处理单元根据所选择的实验生成一个或多个 GPU 命令流 (GPU command stream)。




US 10,430,915 B2

28

At step 806, the processing unit causes two or more GPUs to execute the one or more GPU command streams. In certain scenarios, each of the two or more GPUs is directed to execute a copy of a GPU command stream. In other scenarios, each of the two or more GPUs is directed to execute a distinct GPU command stream constructed for the GPU. At step 808, the processing unit measures one or more execution metrics. For example, the processing unit may measure a rendering time for different frames rendered 10 according to different settings specified by the selected experiment. If a given experiment includes $\mathrm{N}$ different combinations of settings, then $\mathrm{N}$ different measurements are taken, with each measurement corresponding to one of the $\mathrm{N}$ different combinations. At step 810, the processing unit 15 records the settings. In one embodiment, the processing unit identifies one set of settings that best optimizes one or more specific execution metrics. The processing unit may then generate additional GPU command streams for the two or more GPUs according to the identified settings.

> 
在步骤 806，处理单元 (processing unit) 使两个或更多 GPU（图形处理单元，graphics processing unit）执行所述一个或多个 GPU 命令流 (GPU command stream)。在某些场景中，所述两个或更多 GPU 中的每一个被指示执行 GPU 命令流的一份副本 (copy)。在其他场景中，所述两个或更多 GPU 中的每一个被指示执行为该 GPU 构建的不同的 GPU 命令流。在步骤 808，处理单元测量一个或多个执行指标 (execution metric)。例如，处理单元可测量不同帧的渲染时间 (rendering time)，所述不同帧根据所选实验 (experiment) 指定的不同设置 (setting) 被渲染 10。如果给定实验包括 $\mathrm{N}$ 个不同设置组合，则进行 $\mathrm{N}$ 次不同测量，其中每次测量对应于所述 $\mathrm{N}$ 个不同组合中的一个。在步骤 810，处理单元 15 记录所述设置。在一个实施例中，处理单元识别出最能优化一个或多个特定执行指标的一组设置。然后，处理单元可根据所识别的设置，为所述两个或更多 GPU 生成额外的 GPU 命令流。




20 While various embodiments have been described above, it should be understood that they have been presented by way of example only, and not limitation. Thus, the breadth and scope of the present application should not be limited by any of the above-described exemplary embodiments, but 5 should be defined only in accordance with the following and later-submitted claims and their equivalents.

> 
20 尽管上文已描述了各种实施例，但应当理解，这些实施例仅以示例方式给出，而非作为限制。因此，本申请的广度和范围不应受上述任何示例性实施例的限制，而5应仅根据以下以及后续提交的权利要求及其等同物来限定。




What is claimed is:

1. A computer-implemented method, comprising:

> 
1. 一种计算机实现的方法，包括：




receiving, by a first processing unit coupled to a first graphics processing unit (GPU), a notification generated by the first GPU that an access request count has reached a specified threshold, wherein the access request count indicates a number of access requests generated during rendering of a first frame by the first GPU targeting a first page of data residing at a second GPU;

> 
由耦合至第一图形处理器 (GPU) 的第一处理单元接收由所述第一GPU生成的通知，所述通知指示访问请求计数已达到指定阈值，其中所述访问请求计数指示在由所述第一GPU渲染第一帧期间生成的、指向驻留在第二GPU处的第一数据页的访问请求的数量；




scheduling, by the first processing unit, a copy command to copy the first page of data to a first memory circuit of the first GPU from a second memory circuit of the second GPU before the first GPU accesses the first page of data during rendering of a second frame; and

> 
由第一处理单元 (processing unit) 调度复制命令 (copy command)，以在第一 GPU 于渲染 (rendering) 第二帧 (frame) 期间访问该第一页数据之前，将该第一页数据从第二 GPU 的第二存储器电路 (memory circuit) 复制到第一 GPU 的第一存储器电路；以及




inserting, by the first processing unit, the copy command within a GPU command stream for rendering the second frame,

> 
由第一处理单元将所述复制命令插入到用于渲染所述第二帧的GPU命令流 (GPU command stream) 中，




wherein the first page of data is copied to the first memory circuit.

> 
其中，第一页数据 (page of data) 被复制到第一存储器电路 (memory circuit)。




2. The computer-implemented method of claim 1, wherein the GPU command stream is executed by the first 50 GPU.

> 
2. 根据权利要求1所述的计算机实现的方法，其中所述GPU命令流由第一GPU 50执行。




3. The computer-implemented method of claim 1, wherein the copy command is scheduled to execute after the first GPU accesses the first page of data during rendering of the first frame.

> 
3. 根据权利要求1所述的计算机实现的方法 (computer-implemented method)，其中，所述复制命令 (copy command) 被调度为在所述第一GPU (graphics processing unit) 于所述第一帧的渲染期间访问所述第一数据页 (first page of data) 之后执行。




4. The computer-implemented method of claim 1, wherein the GPU command stream comprises a semaphore configured to guarantee completion of the copy command prior to the start of rendering of the second frame.

> 
4. 如权利要求1所述的计算机实施的方法，其中所述GPU命令流包含信号量 (semaphore)，所述信号量被配置为在所述第二帧的渲染开始之前保证所述复制命令 (copy command) 的完成。




5. The computer-implemented method of claim 1, 30 wherein the notification includes at least one of a counter identifier, an address range, a page number, and a page number range.

> 
5. 根据权利要求1所述的计算机实现的方法，30 其中所述通知包括计数器标识符、地址范围、页号及页号范围中的至少一者。




6. The computer-implemented method of claim 1, wherein the access request count is accumulated by a 65 hardware counter within the first GPU.

> 
6. 根据权利要求1所述的计算机实现的方法，其中所述访问请求计数由第一GPU内的65硬件计数器 (hardware counter) 累加。




7. The computer-implemented method of claim 1, wherein the first page of data is stored in a compressed

> 
7. 根据权利要求1所述的计算机实现的方法 (computer-implemented method)，其中所述第一页数据 (page of data) 以压缩 (compressed)




29 format within the second memory circuit and the copy of the first page of data is stored in the compressed format within the first memory circuit.

> 
在第二存储器电路内以29格式存储，并且第一数据页的副本以压缩格式存储在第一存储器电路内。




8. The computer-implemented method of claim 7, wherein the first page of data is copied in the compressed format.

> 
8. 根据权利要求7所述的计算机实现的方法 (computer-implemented method)，其中第一数据页 (page of data) 以所述压缩格式 (compressed format) 被复制。




9. The computer-implemented method of claim 1, wherein the first page of data is stored in a compressed format within the second memory circuit and the copy of the first page of data is stored in the compressed format within the first memory circuit.

> 
9. 根据权利要求1所述的计算机实现的方法，其中，第一页数据 (page of data) 以压缩格式 (compressed format) 存储在所述第二存储器电路 (memory circuit) 中，并且所述第一页数据的副本以所述压缩格式存储在所述第一存储器电路中。




10. The computer-implemented method of claim 9, wherein the first page of data is copied in the compressed format.

> 
10. 权利要求9所述的计算机实施的方法，其中，所述第一数据页以所述压缩格式进行复制。




11. A computer-implemented method, comprising:

> 
11. 一种计算机实现的方法 (computer-implemented method)，包括：




selecting, by a first processing unit coupled to a first graphics processing unit (GPU), an experiment, wherein the first GPU is configured to generate a number of access requests targeting a first page of data residing at a second GPU; 20

> 
由耦合至第一图形处理单元 (GPU) 的第一处理单元选择一项实验，其中第一GPU被配置为生成多个访问请求，这些访问请求针对驻留在第二GPU的第一数据页；20




generating, by the first processing unit, one or more GPU command streams according to the selected experiment;

> 
由第一处理单元 (processing unit) 根据选定的实验生成一个或多个 GPU 命令流 (GPU command stream)；




causing, by the first processing unit, the first GPU to execute one of the one or more GPU command streams and the second GPU to execute one of the one or more GPU command streams; 25

> 
由第一处理单元 (processing unit) 促使第一图形处理器 (GPU) 执行一个或多个 GPU 命令流 (GPU command stream) 中的一个，并促使第二图形处理器 (GPU) 执行一个或多个 GPU 命令流 (GPU command stream) 中的一个；25




measuring, by the first processing unit, execution metrics associated with the one or more GPU command streams; 30

> 
由第一处理单元 (processing unit) 测量与所述一个或多个 GPU 命令流 (GPU command stream) 相关联的执行度量 (execution metric)；30




recording, by the first processing unit, the execution metrics associated with the one or more GPU command streams;

> 
由所述第一处理单元记录与所述一个或多个GPU命令流相关联的执行指标；




receiving, by the first processing unit, a notification that an access request count has reached a specified threshold, wherein the access request count indicates a number of access requests generated by the first GPU targeting a first page of data residing at a second GPU; and

> 
由第一处理单元 (processing unit) 接收通知，该通知指示访问请求计数 (access request count) 已达到指定阈值 (specified threshold)，其中该访问请求计数指示由第一GPU生成、针对驻留在第二GPU处的第一数据页 (page of data) 的访问请求的数量；以及




scheduling, by the first processing unit, a copy command to copy the first page of data to a first memory circuit of the first GPU from a second memory circuit of the second GPU for rendering a frame by the first GPU.

> 
由第一处理单元 (processing unit) 调度 (schedule) 复制命令 (copy command)，以将第一页数据 (page of data) 从第二 GPU (graphics processing unit) 的第二存储器电路 (memory circuit) 复制到第一 GPU 的第一存储器电路，用于由第一 GPU 渲染 (render) 一帧 (frame)。




12. The computer-implemented method of claim 11, wherein recording comprises identifying a set of settings that best optimizes one or more execution metrics.

> 
12. 如权利要求11所述的计算机实现的方法，其中，记录包括标识一组设置，该组设置最佳地优化一个或多个执行指标 (execution metrics)。




13. The computer-implemented method of claim 12, further comprising generating additional GPU command streams according to the identified set of settings.

> 
13. 根据权利要求12所述的计算机实现的方法，还包括根据所识别的一组设置生成额外的GPU命令流 (GPU command streams)。




14. A processing system, configured to: 50

> 
14. 一种处理系统 (processing system)，被配置为：50




receive, by a first processing unit coupled to a first graphics processing unit (GPU), a notification generated by the first GPU that an access request count has reached a specified threshold, wherein the access request count indicates a number of access requests generated during rendering of a first frame by the first GPU targeting a first page of data residing at a second GPU;

> 
由与第一图形处理器 (GPU) 耦合的第一处理单元接收由所述第一 GPU 生成的通知，所述通知指示访问请求计数已达到指定阈值，其中所述访问请求计数指示在由所述第一 GPU 渲染第一帧期间生成的、以驻留在第二 GPU 处的第一页数据 (page of data) 为目标的访问请求的数量；




schedule, by the first processing unit, a copy command to copy the first page of data to a first memory circuit of the first GPU from a second memory circuit of the second GPU before the first GPU accesses the first page of data during rendering of a second frame; and

> 
由第一处理单元（processing unit）调度一条复制命令（copy command），以在渲染第二帧（second frame）期间、第一 GPU 访问第一页数据（page of data）之前，将第一页数据从第二 GPU 的第二存储电路（memory circuit）复制到第一 GPU 的第一存储电路（memory circuit）；以及




30

insert, by the first processing unit, the copy command within a GPU command stream for rendering the second frame,

> 
由第一处理单元将复制命令插入用于渲染第二帧的GPU命令流中，




wherein the first page of data is copied to the first memory circuit.

> 
其中，所述第一页数据被复制到所述第一存储器电路 (memory circuit)。




15. The processing system of claim 14, wherein the notification includes at least one of a counter identifier, an address range, a page number, and a page number range.

> 
15. 根据权利要求14所述的处理系统 (processing system)，其中所述通知 (notification) 包括计数器标识符 (counter identifier)、地址范围 (address range)、页号 (page number)和页号范围 (page number range)中的至少一个。




16. The processing system of claim 14, wherein the access request count is accumulated by a hardware counter within the first GPU.

> 
16. 根据权利要求14所述的处理系统，其中，所述访问请求计数 (access request count) 由所述第一图形处理器 (GPU) 内的硬件计数器 (hardware counter) 累加。




17. A processing system configured to:

> 
17. 一种处理系统，被配置为：




select, by a first processing unit coupled to a first graphics processing unit (GPU), an experiment, wherein the first GPU is configured to generate a number of access requests targeting a first page of data residing at a second CPU;

> 
由耦合到第一图形处理器 (GPU) 的第一处理单元选择一项实验，其中所述第一 GPU 被配置为生成针对驻留在第二 CPU 处的第一数据页的多个访问请求；




generate, by the first processing unit, one or more CPU command streams according to the selected experiment;

> 
由第一处理单元 (first processing unit) 根据所选择的实验 (experiment) 生成一个或多个 CPU 命令流 (CPU command streams)；




cause, by the first processing unit, the first GPU to execute one of the one or more GPU command streams and the second GPU to execute one of the one or more CPU command streams;

> 
由第一处理单元 (processing unit) 促使第一 GPU 执行所述一个或多个 GPU 命令流 (GPU command stream) 中的一个，并促使第二 GPU 执行所述一个或多个 CPU 命令流 (CPU command stream) 中的一个；




measure, by the first processing unit, execution metrics associated with the one or more GPU command streams; record, by the first processing unit, the execution metrics associated with the one or more GPU command streams;

> 
由第一处理单元 (first processing unit) 测量与所述一个或多个 GPU 命令流 (GPU command stream) 相关联的执行指标 (execution metric)；由第一处理单元记录与所述一个或多个 GPU 命令流相关联的所述执行指标；




receive, by the first processing unit, a notification that an access request count has reached a specified threshold, wherein the access request count indicates a number of access requests generated by the first GPU targeting a first page of data residing at a second CPU; and

> 
由第一处理单元 (processing unit) 接收 (receive) 通知 (notification)，所述通知指示访问请求计数 (access request count) 已达到指定阈值 (threshold)，其中所述访问请求计数指示由第一 GPU 生成的、针对驻留在第二 CPU 处的第一数据页 (page of data) 的访问请求 (access request) 的数量；以及




schedule, by the first processing unit, a copy command to copy the first page of data to a first memory circuit of the first CPU from a second memory circuit of the second CPU for rendering a frame by the first GPU.

> 
由第一处理单元调度一条复制命令 (copy command)，以将第一页数据 (page of data) 从第二 CPU 的第二存储器电路复制到第一 CPU 的第一存储器电路，用于由第一 GPU 渲染一帧。




18. The processing system of claim 17, wherein recording comprises identifying a set of settings that best optimizes one or more execution metrics.

> 
18. 权利要求17所述的处理系统 (processing system)，其中记录 (recording) 包括识别一组设置 (settings)，所述一组设置最佳地优化一个或多个执行度量 (execution metrics)。




19. A non-transitory, computer-readable storage medium storing instructions that, when executed by a first processing unit coupled to a first graphics processing unit (GPU), cause the processor to:

> 
19. 一种非暂时性计算机可读存储介质 (non-transitory, computer-readable storage medium)，其存储指令 (instructions)，所述指令在由耦接至第一图形处理单元 (GPU) 的第一处理单元 (processing unit) 执行时，使所述处理器：




receive, by the first processing unit, a notification generated by the first GPU that an access request count has reached a specified threshold, wherein the access request count indicates a number of access requests generated during rendering of a first frame by the first GPU targeting a first page of data residing at a second GPU;

> 
由第一处理单元 (processing unit) 接收由第一 GPU (graphics processing unit) 生成的通知，该通知指示访问请求计数 (access request count) 已达到指定阈值 (specified threshold)，其中所述访问请求计数指示在由第一 GPU 渲染第一帧 (frame) 期间生成的、针对驻留于第二 GPU 的第一数据页 (page of data) 的访问请求的数量；




schedule, by the first processing unit, a copy command to copy the first page of data to a first memory circuit of the first GPU from a second memory circuit of the second GPU before the first GPU accesses the first page of data during rendering of a second frame; and

> 
由第一处理单元 (processing unit) 调度一条复制命令 (copy command)，以在第一 GPU 于第二帧的渲染 (rendering) 期间访问第一数据页 (page of data) 之前，将该第一数据页从第二 GPU 的第二存储电路 (memory circuit) 复制到第一 GPU 的第一存储电路；以及




insert, by the first processing unit, the copy command within a GPU command stream for rendering the second frame,

> 
由第一处理单元 (processing unit) 将复制命令 (copy command) 插入用于渲染第二帧的 GPU 命令流 (command stream) 中，




wherein the first page of data is copied to the first memory circuit.

> 
其中，该第一数据页 (first page of data) 被复制到该第一存储器电路 (first memory circuit)。
