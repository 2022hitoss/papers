(12) United States Patent Bhattacharya et al. (10) Patent No.: US 12,645,596 B2

> 
(12) 美国专利 (United States Patent) Bhattacharya 等人 (10) 专利号 (Patent No.): US 12,645,596 B2




(45) Date of Patent: Jun. 2, 2026

> 
(45) 专利日期：2026年6月2日




(54) HARDWARE ASSISTED PAGE MIGRATION IN A MULTI-DIELET PROCESSING SYSTEM

> 
(54) 多芯粒处理系统（multi-dielet processing system）中的硬件辅助页迁移（hardware assisted page migration）




(71) Applicant: NVIDIA Corporation, Santa Clara, CA (US)

> 
(71) 申请人 (Applicant)：NVIDIA Corporation，美国加利福尼亚州圣克拉拉 (Santa Clara, CA (US))




(72) Inventors: Debajit Bhattacharya, San Jose, CA (US); Ashish Kumar Maurya, Santa Clara, CA (US); Anthony Sauvageau, King, NC (US); Timothy Ian Milne, New Hill, NC (US); Vaishali Kulkarni, Sunnyvale, CA (US); Yi Su, San Jose, CA (US)

> 
(72) 发明人：Debajit Bhattacharya，加利福尼亚州圣何塞（美国）；Ashish Kumar Maurya，加利福尼亚州圣克拉拉（美国）；Anthony Sauvageau，北卡罗来纳州金（美国）；Timothy Ian Milne，北卡罗来纳州新希尔（美国）；Vaishali Kulkarni，加利福尼亚州桑尼维尔（美国）；Yi Su，加利福尼亚州圣何塞（美国）




(73) Assignee: NVIDIA Corporation, Santa Clara, CA (US)

> 
(73) 受让人 (Assignee)：NVIDIA Corporation，美国加利福尼亚州圣克拉拉 (Santa Clara, CA, US)




(*) Notice: Subject to any disclaimer, the term of this patent is extended or adjusted under 35 U.S.C. 154(b) by 0 days.

> 
(*) 注意：本专利的期限可受任何放弃声明 (disclaimer) 约束，并依据《美国法典》第35编第154(b)条 (35 U.S.C. 154(b)) 延长或调整 0 天。




(21) Appl. No.: 18/607,525

(22) Filed: Mar. 17, 2024

(65) Prior Publication Data

US 2025/0291730 A1 Sep. 18, 2025

> 
US 2025/0291730 A1 2025年9月18日




(51) Int. Cl.

G06F 12/0831 (2016.01)

G06F 12/0882 (2016.01)

(52) U.S. Cl.

CPC ...... G06F 12/0833 (2013.01); G06F 12/0882

> 
CPC ...... G06F 12/0833 (2013.01)；G06F 12/0882




(2013.01)

(58) Field of Classification Search

> 
(58) 分类检索领域




CPC ........................ G06F 12/0833; G06F 12/0882 See application file for complete search history.

> 
合作专利分类（CPC）........................ G06F 12/0833；G06F 12/0882 参见申请文件以获取完整检索历史。




(56) References Cited

U.S. PATENT DOCUMENTS

11,132,326 B1 9/2021 Modukuri et al.

> 
11,132,326 B1 2021年9月 Modukuri 等人




11,182,309 B2 11/2021 Feehrer et al.

> 
11,182,309 B2 11/2021 Feehrer 等人




11,741,015 B2 8/2023 Duluk, Jr. et al.

> 
11,741,015 B2 2023年8月 Duluk, Jr. 等人




11,789,649 B2 10/2023 Chatterjee et al.

> 
11,789,649 B2 10/2023 Chatterjee 等人




2014/0089585 A1* 3/2014 Nakajima ............ G06F 3/0604

> 
2014/0089585 A1* 3/2014 Nakajima ............ G06F 3/0604




711/E12.017

2014/0123146 A1 5/2014 Barrow-Williams et al.

> 
2014/0123146 A1 2014年5月 Barrow-Williams 等人




2014/0281297 A1 9/2014 Duluk, Jr. et al.

> 
2014/0281297 A1 2014年9月 Duluk, Jr. 等




2014/0281299 A1 9/2014 Duluk, Jr. et al.

> 
2014/0281299 A1 2014年9月 Duluk, Jr. 等人




2014/0281323 A1 9/2014 Duluk, Jr.

> 
2014/0281323 A1 2014年9月 Duluk, Jr.




2014/0281324 A1 9/2014 Duluk, Jr. et al.

> 
2014/0281324 A1，2014年9月，小杜鲁克 (Duluk, Jr.) 等人




2014/0281358 A1 9/2014 Duluk, Jr. et al.

> 
2014/0281358 A1 2014年9月 Duluk, Jr. 等人




2015/0082001 A1 3/2015 Duncan et al.

> 
2015/0082001 A1 3/2015 Duncan 等




2015/0199126 A1 7/2015 Jayasena et al.

> 
2015/0199126 A1 7/2015 Jayasena 等人




2015/0206277 A1 7/2015 Rao et al.

> 
2015/0206277 A1 7/2015 Rao 等人




(Continued)

## OTHER PUBLICATIONS

https://docs.nvidia.com/cuda/cuda-runtime-api/group_CUDART_ MEMORY.html, Mar. 2024.

> 
https://docs.nvidia.com/cuda/cuda-runtime-api/group_CUDART_ MEMORY.html，2024年3月。




(Continued)

Primary Examiner - Aracelis Ruiz

> 
主审查员（Primary Examiner）- Aracelis Ruiz




(74) Attorney, Agent, or Firm - Nixon & Vanderhye P.C.

> 
(74) 代理人、代理机构或事务所 - Nixon & Vanderhye P.C.




(57) ABSTRACT

A hardware mechanism at each dielet of a multi-dielet processing system is aware of engine page-table binds at all the dielets, thereby providing accurate traffic notifications to software (e.g., a unified virtual memory driver) for on-demand page-migration between system memory and GPU memory. The mechanism broadcasts binding information to access counters on each dielet so the access counters are able to correlate engines requesting memory access with bound virtual memory pages and generate corresponding informative notifications. A flexible multi-dielet counter clear capability enables software to clear access counters.

> 
多芯粒处理系统中每个芯粒上的硬件机制能够感知所有芯粒上的引擎页表绑定，从而向软件（例如统一虚拟内存驱动程序）提供准确的流量通知，用于系统内存与 GPU 内存之间的按需页迁移。该机制将绑定信息广播至每个芯粒上的访问计数器，使访问计数器能够将请求内存访问的引擎与已绑定的虚拟内存页关联起来，并生成相应的具有信息量的通知。灵活的多芯粒计数器清除功能使软件能够清除访问计数器。




19 Claims, 14 Drawing Sheets

![0_678_1544_405_603_0.jpg](images/US12645596B2/0_678_1544_405_603_0.jpg)

2.5D Inter-dielet Routing

(56) References Cited

### U.S. PATENT DOCUMENTS

2021/0081325 A1* 3/2021 Bradshaw G06F 3/0649

> 
2021/0081325 A1* 3/2021 布拉德肖 (Bradshaw) G06F 3/0649




2021/0081326 A1* 3/2021 Curewitz G06F 12/0284

> 
2021/0081326 A1*，2021年3月，Curewitz，G06F 12/0284




## OTHER PUBLICATIONS

Appleyard, "Pascal and Cuda 8.0" NVIDIA (Jul. 2016).

> 
Appleyard，《Pascal and Cuda 8.0》，NVIDIA（2016年7月）。




T. Zheng et al, "Towards high performance paged memory for GPUs," 2016 IEEE International Symposium on High Performance Computer Architecture (HPCA), Barcelona, Spain, 2016, pp. 345- 357, doi: 10.1109/HPCA.2016.7446077.

> 
T. Zheng 等，《面向 GPU 的高性能分页内存 (Towards high performance paged memory for GPUs)》，2016 年 IEEE 国际高性能计算机体系结构研讨会 (HPCA)，西班牙巴塞罗那，2016 年，第 345–357 页，doi: 10.1109/HPCA.2016.7446077。




Li et al., "A Framework for Memory Oversubscription Management in Graphics Processing Units", ASPLOS'19, Apr. 13-17, 2019.

> 
Li 等，"一个图形处理器 (Graphics Processing Units) 中内存超额订阅 (Memory Oversubscription) 管理的框架 (Framework)"，ASPLOS'19，2019年4月13-17日。




Garg et al., developer.nvidia.com/blog/improving-gpu-memory-oversubscription-performance/, Oct. 5, 2021.

> 
Garg 等人，developer.nvidia.com/blog/improving-gpu-memory-oversubscription-performance/，2021年10月5日。




Arunkumar et al., MCM-GPU: Multi-Chip-Module GPUs for Continued Performance Scalability, International Symposium on Computer Architecture (ISCA) (ACM 2017), research.nvidia.com/ publication/2017-06_mcm-gpu-multi-chip-module-gpus-continued-performance-scalability, /doi.org/http://dx.doi.org/10.1145/3079856.3080231.

> 
Arunkumar 等，MCM-GPU：多芯片模块 GPU 的持续性能可扩展性 (Multi-Chip-Module GPUs for Continued Performance Scalability)，国际计算机体系结构研讨会 (International Symposium on Computer Architecture, ISCA) (ACM 2017)，research.nvidia.com/publication/2017-06_mcm-gpu-multi-chip-module-gpus-continued-performance-scalability，/doi.org/http://dx.doi.org/10.1145/3079856.3080231。




"TSMC's New Wafer-on-Wafer Process to Empower NVIDIA and AMD GPU Designs," engineeering.com (May 3, 2018), engineering. com/story/tsmcs-new-wafer-on-wafer-process-to-empower-nvidia-and-amd-gpu-designs.

> 
“台积电（TSMC）的新型晶圆对晶圆（Wafer-on-Wafer）工艺将为英伟达（NVIDIA）与超威（AMD）的 GPU 设计助力”，engineeering.com（2018年5月3日），engineering.com/story/tsmcs-new-wafer-on-wafer-process-to-empower-nvidia-and-amd-gpu-designs。




* cited by examiner

Jun. 2, 2026 Sheet 1 of 14 US 12,645,596 B2

> 
2026年6月2日 第1页，共14页 US 12,645,596 B2




![2_361_619_776_1223_-1.jpg](images/US12645596B2/2_361_619_776_1223_-1.jpg)

FIG. 1A (PRIOR ART)

U.S. Patent Jun. 2, 2026 Sheet 2 of 14 US 12,645,596 B2

> 
美国专利 2026年6月2日 第2页，共14页 US 12,645,596 B2




![3_337_565_1087_1307_0.jpg](images/US12645596B2/3_337_565_1087_1307_0.jpg)

![4_332_332_1114_1745_-1.jpg](images/US12645596B2/4_332_332_1114_1745_-1.jpg)

US 12,645,596 B2

![5_538_141_699_2075_0.jpg](images/US12645596B2/5_538_141_699_2075_0.jpg)

Sheet 5 of 14

![6_357_352_968_1730_0.jpg](images/US12645596B2/6_357_352_968_1730_0.jpg)

Fig. 3A (Prior Art)

![7_372_536_898_1374_-1.jpg](images/US12645596B2/7_372_536_898_1374_-1.jpg)

Fig. 3B (Prior Art)

![8_635_296_494_950_-1.jpg](images/US12645596B2/8_635_296_494_950_-1.jpg)

FIG. 4B: 3.5D Inter-dielet Routing

> 
图4B：3.5D芯粒间路由




![8_524_1543_649_433_-1.jpg](images/US12645596B2/8_524_1543_649_433_-1.jpg)

FIG. 4A: 2.5D Inter-dielet Routing

> 
图 4A：2.5D 芯粒间路由 (Inter-dielet Routing)




![9_336_361_1127_1688_-1.jpg](images/US12645596B2/9_336_361_1127_1688_-1.jpg)

US 12,645,596 B2

Sheet 9 of 14

![10_254_195_1257_1900_0.jpg](images/US12645596B2/10_254_195_1257_1900_0.jpg)

Jun. 2, 2026 Sheet 10 of 14

![11_383_401_1013_1637_0.jpg](images/US12645596B2/11_383_401_1013_1637_0.jpg)

Jun. 2, 2026 Sheet 11 of 14

![12_277_233_1237_1983_0.jpg](images/US12645596B2/12_277_233_1237_1983_0.jpg)

![13_237_484_1100_1475_-1.jpg](images/US12645596B2/13_237_484_1100_1475_-1.jpg)

FIG. 7 Access Counter Circuit

Sheet 13 of 14

![14_376_421_1086_1598_0.jpg](images/US12645596B2/14_376_421_1086_1598_0.jpg)

![15_284_404_1084_1542_0.jpg](images/US12645596B2/15_284_404_1084_1542_0.jpg)

## 1 HARDWARE ASSISTED PAGE MIGRATION IN A MULTI-DIELET PROCESSING SYSTEM

## CROSS-REFERENCE TO RELATED APPLICATIONS

This application is related commonly-assigned copending patent application No. 63/566,359 entitled "Synchronizing Memory Management Units in Multi-Dielet Processor Architectures" filed on date even herewith (23-SC- 01018US01/6610-169), which is incorporated herein by reference for all purposes as if expressly set forth. This copending application is referred to herein as "Synchronizing MMUs".

> 
本申请涉及共同拥有的共同待决专利申请第63/566,359号，标题为“多芯粒处理器架构中内存管理单元的同步”，其申请日与本申请同日（23-SC-01018US01/6610-169），该申请通过引用并入本文，用于所有目的，如同明确陈述一样。该共同待决申请在本文中称为“同步MMU”。




## FIELD

Embodiments relate to hardware-assisted migration of memory pages in a multi-dielet processing system such as a processing system including a multi-chip module (MCM) graphics processing unit (GPU).

> 
各实施例涉及在多芯粒处理系统 (multi-dielet processing system) 中硬件辅助的页迁移 (page migration)，所述处理系统例如为包括多芯片模块 (MCM) 图形处理单元 (GPU) 的处理系统。




## BACKGROUND

As FIG. 1 shows, multiprocessor systems typically include a processor such as a CPU 14 with a system memory 12 that stores data and instructions in memory pages 18. The processing system may further include one or more auxiliary processors 100 such as for example GPUs (graphics processing units). In the case of the auxiliary processor being a GPU 100, the applications the auxiliary processor performs can be graphics applications including for example a texture-based graphics pipelined process - and more recently, ray tracing and compute applications including but not limited to tensor operations and deep neural networks.

> 
如图 1 所示，多处理器系统通常包括诸如 CPU 14 之类的处理器，其具有在内存页 18 中存储数据和指令的系统内存 12。该处理系统还可包括一个或多个辅助处理器 100，例如 GPU（图形处理单元）。在辅助处理器为 GPU 100 的情况下，辅助处理器执行的应用程序可以是图形应用程序，包括例如基于纹理的图形流水线处理——以及更近期出现的光线追踪和计算应用，包括但不限于张量运算和深度神经网络。




In one scenario shown in FIG. 1A, the CPU 14 may generate or otherwise provide instructions and data directed to an auxiliary processor 100 and arrange for such data and instructions to be stored in a dual ported system memory 12. The CPU/SOC 14 may then direct the auxiliary processor 100 to execute the applications from the dual-ported system memory 12. The auxiliary processor 100 will retrieve the instructions and data from dual-ported system memory 12, perform the operations indicated by the instructions, and store resulting data back to system memory 12. The CPU 14 may then retrieve the resulting data from the system memory 12.

> 
在图1A所示的一个场景中，CPU 14可以生成或以其他方式提供指向辅助处理器 (auxiliary processor) 100的指令和数据，并安排将此类数据和指令存储在双端口系统内存 (dual ported system memory) 12中。然后，CPU/SOC 14可以指示辅助处理器100从双端口系统内存12执行应用。辅助处理器100将从双端口系统内存12中检索指令和数据，执行指令所指示的操作，并将得到的数据存回系统内存12。然后，CPU 14可以从系统内存12中检索得到的数据。




As FIG. 1A shows, a problem with this approach is that the pathways the auxiliary processor 100 uses to access the instructions and data in system memory 12 may be a bottleneck. Each access may take many cycles to complete, which slows down the auxiliary processor 100. Some of the high latency can be hidden using techniques such as local caching by the auxiliary processor 100 , but as auxiliary processors 100 have become faster with higher throughput, the high latency shown in FIG. 1A became unacceptable.

> 
如图 1A 所示，这种方法的一个问题在于，辅助处理器 (auxiliary processor) 100 用于访问系统内存 (system memory) 12 中的指令和数据的路径可能成为瓶颈。每次访问可能需要多个周期才能完成，这会拖慢辅助处理器 100 的速度。其中一些高延迟可以通过辅助处理器 100 的本地缓存 (local caching) 等技术来隐藏，但随着辅助处理器 100 变得更快、吞吐量 (throughput) 更高，图 1A 所示的高延迟变得无法接受。




FIG. 1B shows an improvement where the auxiliary processor 100 is now able to access instructions and data from a local memory 16 such as video memory. This is a little like your elementary school children being able to go to school at a new school built locally to your home instead of traveling to the school across town. Before the auxiliary processor 100 starts processing work, the CPU 14 copies the instructions and data for the work from system memory 12 to video memory 14 local to the auxiliary processor. The auxiliary processor 100 can now fetch instructions and retrieve data from relatively low latency local memory 16

> 
图1B示出了一种改进，其中辅助处理器 (auxiliary processor) 100 现在能够从本地存储器 (local memory) 16（例如视频存储器 (video memory)）访问指令和数据。这有点像你的上小学的孩子能够到家附近新建的学校上学，而不用跑到城镇另一头的学校去。在辅助处理器 100 开始处理工作之前，中央处理器 (CPU) 14 将该工作的指令和数据从系统存储器 (system memory) 12 复制到辅助处理器本地的视频存储器 14。辅助处理器 100 现在能够从相对低延迟的本地存储器 16 中获取指令并检索数据。




2 instead of from relatively high latency system memory 12. However, such copying takes time, so that execution of the instructions by the auxiliary processor 100 is typically delayed until at least some of the memory pages 18 that 5 included the needed instructions and data are copied from the system memory 12 to the local memory 16 of the auxiliary processor 100.

> 
2，而不是从相对高延迟的系统内存 (system memory) 12。然而，此类复制需要时间，因此辅助处理器 (auxiliary processor) 100 执行指令通常会被延迟，直到至少部分内存页 (memory page) 18（其中 5 包含所需指令和数据）从系统内存 12 被复制到辅助处理器 100 的本地内存 (local memory) 16 为止。




About a decade ago, NVIDIA addressed this problem by introducing Unified Memory ("UM") (see FIG. 1C) that 10 allows a single pointer for both CPU functions and GPU kernels. This allowed the auxiliary processor 100 and the CPU/SOC 14 to directly access each of system memory 12 and video memory 16 (i.e., all system memories were mapped into a common, unified address space). NVIDIA's 15 CUDA 8 and Pascal architecture further significantly improved Unified Memory functionality by adding on-demand page migration that freed developers from having to write applications that managed data movement between the CPU/SOC 14 and video memory 16. For example, the 20 CUDA "cudaMallocManaged" API call allocates memory the Unified Memory system will automatically manage. See e.g., docs.nvidia.com/cuda/cuda-runtime-api/group_CU-DART_MEMORY.html; US20150206277; U.S. Pat. Nos. 11,182,309; 11,132,326; Appleyard, "PASCALAND CUDA 25 8.0" NVIDIA (July 2016)-

> 
大约十年前，NVIDIA 通过引入统一内存（Unified Memory，“UM”）（见图 1C）解决了这一问题，该技术 10 允许为 CPU 功能和 GPU 内核（GPU kernels）使用单个指针。这使得辅助处理器 100 和 CPU/SOC 14 能够直接访问系统内存（system memory）12 和显存（video memory）16 中的每一者（即，所有系统内存都被映射到公共的统一地址空间（common, unified address space）中）。NVIDIA 的 15 CUDA 8 和 Pascal 架构（Pascal architecture）通过添加按需页迁移（on-demand page migration）进一步显著改进了统一内存功能，使开发者不必再编写在 CPU/SOC 14 和显存 16 之间管理数据移动的应用程序。例如，20 CUDA 的“cudaMallocManaged”API 调用会分配将由统一内存系统自动管理的内存。参见例如，docs.nvidia.com/cuda/cuda-runtime-api/group_CU-DART_MEMORY.html；US20150206277；U.S. Pat. Nos. 11,182,309；11,132,326；Appleyard，“PASCALAND CUDA 25 8.0”NVIDIA（2016 年 7 月）-




FIGS. 2A and 2B illustrate how the Unified Memory Architecture is able to automatically service page faults on an empty GPU and an oversubscribed GPU, respectively. At oversubscription, a memory page is first evicted from GPU memory to system memory, followed by transfer of requested memory from CPU to GPU. None of this needs to be managed by the application-hardware and driver software takes care of it automatically. For example, when a GPU 100 kernel working set exceeds the GPU physical 35 memory capacity, i.e., when the GPU memory becomes "oversubscribed", pages are automatically swapped in and out of GPU memory on demand. A Page Migration engine allows GPU threads to fault on non-resident memory accesses so the system can automatically migrate pages from anywhere in the system to the GPU's local memory on-demand for efficient processing. Whenever a particular GPU touched data managed by Unified Memory, this data could automatically be migrated to local memory of the GPU or the software driver could establish a direct access over the 45 available interconnect (e.g., PCIe or NVLINK).

> 
图 2A 和 2B 分别说明统一内存架构 (Unified Memory Architecture) 如何能够在空 GPU (empty GPU) 和超额订阅 GPU (oversubscribed GPU) 上自动处理页错误 (page faults)。在超额订阅 (oversubscription) 时，内存页 (memory page) 首先从 GPU 内存逐出 (evict) 到系统内存，随后将所请求的内存从 CPU 传输到 GPU。这些都不需要应用程序管理——硬件和驱动程序软件会自动处理。例如，当 GPU 100 内核 (kernel) 的工作集 (working set) 超过 GPU 物理内存容量时，即当 GPU 内存变得“超额订阅”时，页面会按需自动换入和换出 GPU 内存。页迁移引擎 (Page Migration engine) 允许 GPU 线程 (GPU threads) 对非驻留内存访问 (non-resident memory accesses) 触发页错误，从而使系统能够按需自动将页面从系统中的任何位置迁移到 GPU 的本地内存 (local memory) 以进行高效处理。每当特定 GPU 访问由统一内存 (Unified Memory) 管理的数据时，该数据可以自动迁移到该 GPU 的本地内存，或者软件驱动程序可以建立通过可用互连 (interconnect)（例如 PCIe 或 NVLINK）的直接访问 (direct access)。




Many applications have benefitted from such GPU memory oversubscription and page migration capabilities. Imagine for example a ray tracing engine that shoots a ray which can bounce off in any direction depending on material 0 surface. If the entire scene does not fit in GPU memory (which is often the case given the size of a typical ray tracing acceleration data structure), the ray may easily hit a surface that is not available and has to be fetched from system memory. In this case, computing what pages should be migrated to GPU memory at what time is almost impossible to determine since directions the ray may take are unpredictable. True GPU page fault capabilities of the Pascal architecture provide on-demand page migration from system memory into GPU local memory. Not only can the GPU's Unified Virtual Memory (UVM) driver migrate pages from SOC/CPU (system memory) to a GPU's video memory, it can also migrate pages from a peer GPU's video memory ("peermem") to the GPU's local video memory.

> 
许多应用程序已经从这类 GPU 显存超额订阅 (oversubscription) 和页迁移 (page migration) 功能中受益。例如，设想一个光线追踪引擎，它发射的光线可能根据材质 0 表面向任意方向反弹。如果整个场景无法容纳在 GPU 显存中（考虑到典型的光线追踪加速数据结构规模，这往往是常见情况），光线很容易击中不可用的表面，从而必须从系统内存中获取。在这种情况下，由于光线可能采取的方向无法预测，几乎不可能确定应在何时将哪些页迁移到 GPU 显存。Pascal 架构真正的 GPU 页错误 (page fault) 能力提供了按需将页从系统内存迁移到 GPU 本地内存的功能。GPU 的统一虚拟内存 (Unified Virtual Memory, UVM) 驱动程序不仅能将页从 SOC/CPU（系统内存）迁移到 GPU 的视频内存，还能将页从对等 GPU 的视频内存（"peermem"）迁移到该 GPU 的本地视频内存。




The UVM driver uses several heuristic based algorithms 65 to monitor and efficiently manage page-migrations. Within the page migration engine there is an access counter circuit - a module or circuit in the GPU hardware - that can

> 
UVM 驱动程序 (UVM driver) 使用若干基于启发式的算法 65 来监控并高效管理页迁移 (page migration)。在页迁移引擎 (page migration engine) 内有一个访问计数器电路 (access counter circuit)——GPU 硬件中的一个模块或电路——其能够




3 track and count the GPU processor core accesses to memory remote to the GPU (e.g., system memory, peer memory) on a granularity that is programmable by software. Usually, the granularity corresponds to the default page-size for the GPU's video memory. When the number of accesses of a remote page reaches a certain threshold (programmable by software) indicating the GPU has touched the page more than a certain number of times, the access counter module notifies (via a notification buffer) the UVM driver with binding information (aperture, Guest Virtual Address, Instance-Block-Pointer, etc.) to uniquely identify the surface. This is done via the hardware performing a write to the notification buffer in a driver-accessible pre-allocated memory range and at the same time sending an interrupt to the driver. It is then up to the UVM driver to decide based on performance improvement heuristics whether to migrate the page to the GPU's local memory so the GPU can continue to access the page but now at lower latency. The UVM driver takes conventional steps to validate and ensure coherency if/when it does migrate the page.

> 
3 以软件可编程的粒度跟踪并计数 GPU 处理器核心对 GPU 远程内存（例如系统内存、对等内存）的访问。通常，该粒度对应于 GPU 显存的默认页大小。当对某个远程页的访问次数达到某一阈值（可由软件编程）时，表明 GPU 已对该页的访问超过一定次数，访问计数器模块 (access counter module) 通过通知缓冲区 (notification buffer) 向 UVM 驱动程序通知绑定信息 (binding information)（地址窗口 (aperture)、客户机虚拟地址 (Guest Virtual Address)、实例块指针 (Instance-Block-Pointer) 等），以唯一标识该表面。这是由硬件在驱动程序可访问的预分配内存范围内对通知缓冲区执行写入，同时向驱动程序发送中断来完成的。随后由 UVM 驱动程序根据性能提升启发式规则决定是否将该页迁移到 GPU 本地内存，以便 GPU 可以继续访问该页，但此时延迟更低。UVM 驱动程序在确实迁移该页时采取常规步骤来验证并确保一致性。




For more information on the mechanics of page migration in such a system, see for example US20150082001; U.S. Pat. Nos. 11,741,015; 11,789,649; US20140281358; US20140281297; US 20140281299; US20140281323; US20140281324; T. Zheng et al, "Towards high performance paged memory for GPUs," 2016 IEEE International Symposium on High Performance Computer Architecture (HPCA), Barcelona, Spain, 2016, pp. 345-357, doi: 10.1109/ HPCA.2016.7446077. For additional background on GPU memory oversubscription, see e.g., Li et al, "A Framework for Memory Oversubscription Management in Graphics Processing Units", ASPLOS'19, Apr. 13-17, 2019; developer.nvidia.com/blog/improving-gpu-memory-oversubscription-performance/.

> 
关于此类系统中页迁移 (page migration) 机制的更多信息，例如可参见 US20150082001；美国专利号 11,741,015；11,789,649；US20140281358；US20140281297；US 20140281299；US20140281323；US20140281324；T. Zheng 等人，“Towards high performance paged memory for GPUs，”2016 IEEE 国际高性能计算机体系结构研讨会 (HPCA)，西班牙巴塞罗那，2016 年，第 345-357 页，doi: 10.1109/HPCA.2016.7446077。关于 GPU 显存超额订阅 (memory oversubscription) 的更多背景信息，例如可参见 Li 等人，“A Framework for Memory Oversubscription Management in Graphics Processing Units”，ASPLOS'19，2019 年 4 月 13-17 日；developer.nvidia.com/blog/improving-gpu-memory-oversubscription-performance/。




Until now, there has been a single access counter circuit 3 or module and associated "notify buffer" as described above for each GPU-with notifications generated from different I/Os sharing the same space in the notify buffer. But recently, some in the semiconductor industry have proposed to compose each GPU "chip" out of multiple chip modules ("MCM") -i.e., package-level integration of multiple dielet modules to build larger logical processing systems that can enable continuous performance scaling beyond Moore's law. For example, it has been proposed to partition GPUs into easily manufacturable more basic GPU Modules ("GPMs") each on its own dielet, and integrate multiple dielets on package using high bandwidth, power efficient signaling technologies. See for example Arunkumar et al, MCM-GPU: Multi-Chip-Module GPUs for Continued Performance Scalability, International Symposium on Computer Architecture (ISCA) (ACM 2017), research.nvidia- .com/publication/2017-06_mcm-gpu-multi-chip-module-gpus-continued-performance-scalability, /doi.org/http://dx.doi.org/10.1145/3079856.3080231; "TSMC's New Wafer-on-Wafer Process to Empower NVIDIA and AMD GPU Designs," engineeering.com (May 3, 2018), engineering.com/story/tsmcs-new-wafer-on-wafer-process-to-empower-nvidia-and-amd-gpu-designs.

> 
直到现在，对于每个 GPU，一直存在如上述的单个访问计数器电路 (access counter circuit) 3或模块及相关联的“通知缓冲区 (notify buffer)”——由不同 I/O 生成的通知共享该通知缓冲区中的同一空间。但最近，半导体行业中有些人已提出将每个 GPU“芯片 (chip)”由多个芯片模块（多芯片模块 (multi-chip module, MCM)）构成——即多个芯粒 (dielet) 模块的封装级集成，以构建更大的逻辑处理系统，从而实现超越摩尔定律 (Moore's law) 的持续性能扩展。例如，已提出将 GPU 划分为更易制造、更基础的 GPU 模块 (GPU Module, GPM)，每个均位于其自身的芯粒 (dielet) 上，并使用高带宽、高能效的信号传输技术将多个芯粒 (dielet) 集成在封装上。参见例如 Arunkumar et al, MCM-GPU: Multi-Chip-Module GPUs for Continued Performance Scalability, International Symposium on Computer Architecture (ISCA) (ACM 2017), research.nvidia- .com/publication/2017-06_mcm-gpu-multi-chip-module-gpus-continued-performance-scalability, /doi.org/http://dx.doi.org/10.1145/3079856.3080231；“TSMC's New Wafer-on-Wafer Process to Empower NVIDIA and AMD GPU Designs,” engineeering.com (May 3, 2018), engineering.com/story/tsmcs-new-wafer-on-wafer-process-to-empower-nvidia-and-amd-gpu-designs。




Such an approach such as shown in prior art FIGS. 3A & 3B for an example graphics processing unit ("GPU") implements the MCM-GPU as a collection of GPMs that share resources and are presented to software and programmers as a single monolithic (meaning single dielet), integrated unitary high performance processing system. The multi-chip modules may be either replicated (identical) or specialized depending on the demands of custom functionality, process technology, area, and/or power requirements. The multi-chip

> 
诸如现有技术图 3A 和 3B 所示的用于示例性图形处理单元（“GPU”）的方法，将 MCM-GPU 实现为 GPM 的集合，这些 GPM 共享资源，并对软件和程序员呈现为单个单片式（即单芯粒）、集成式单一高性能处理系统。多芯片模块可以是复制型（相同）或专用型，具体取决于定制功能、工艺技术、面积和/或功耗需求。该多芯片




US 12,645,596 B2

4 modules are connected together by wires in a common integrated circuit package (e.g., by stacking in one implementation see FIGS. 4A, 4B) to operate together as a unitary overall processing system. Such an approach can enable resource sharing of underutilized structures within a single processing system and eliminate hardware replication that would otherwise be needed if each dielet contained its own fully independent processing system.

> 
四个模块 (modules) 通过导线 (wires) 连接在共同的集成电路封装 (integrated circuit package) 内（例如，在一种实现中通过堆叠方式，参见图 4A、4B），以共同作为一个统一的整体处理系统 (unitary overall processing system) 运行。此类方式能够在单个处理系统内实现未充分利用结构的资源共享 (resource sharing)，并消除硬件复制 (hardware replication)——若每个芯粒 (dielet) 都包含其自身完全独立的处理系统，则原本需要这种硬件复制。




There are challenges to coordinating operations between different multi-chip modules to continue to provide hardware support for page migration in a multi-dielet GPU.

> 
在不同多芯片模块 (multi-chip module) 之间协调操作、以继续为多芯粒 (multi-dielet) GPU 中的页迁移 (page migration) 提供硬件支持 (hardware support)，仍存在诸多挑战。




## BRIEF DESCRIPTION OF THE DRAWINGS

FIGS. 1A, 1B, 1C show example prior art system architectures including a CPU and an auxiliary processor such as a GPU.

> 
图1A、1B和1C示出了示例性现有技术系统架构，包括CPU和诸如GPU之类的辅助处理器。




FIGS. 2A, 2B show prior art example migration of pages between system memory and GPU memory.

> 
图 2A、2B 示出在系统内存与 GPU 存储器之间进行页迁移 (page migration) 的现有技术示例。




20 FIG. 3A shows an example multi-chip module (MCM) GPU.

> 
20 图 3A 示出了多芯片模块 (multi-chip module, MCM) GPU 的一个示例。




FIG. 3B shows an example internal high level block diagram of a multi-chip module GPU.

> 
图3B示出了多芯片模块 (multi-chip module) GPU 的示例性内部高层级框图。




FIGS. 4A, 4B show example non-limiting MCM pack- 25 aging.

> 
图 4A、4B 展示了示例性非限制性的多芯片模块 (MCM) 封装 25。




FIG. 5 shows a high level diagram showing page migration within a computing system including a MCM multi-dielet GPU.

> 
图 5 示出了一幅高层示意图 (high level diagram)，展示了包括多芯片模块 (MCM) 多芯粒 (dielet) GPU 的计算系统内的页迁移 (page migration)。




FIG. 5A shows a high level diagram showing page 30 migration within a computing system including two or more MCM multi-dielet GPUs.

> 
图5A示出了一种高层级示意图，其示出了包括两个或更多个多芯片模块（MCM）多芯粒GPU的计算系统内的页30的迁移。




FIG. 6 shows a block diagram of a high level MCM multi-dielet GPU architecture including memory access request and data routing between dielets.

> 
图6示出了高层级多芯片模块（MCM）多芯粒（multi-dielet）GPU架构的框图，其中包含芯粒之间的内存访问请求与数据路由。




FIG. 6A shows a block diagram of a high-level MCM multi-dielet-GPU architecture with four dielets in the same package.

> 
图 6A 示出高层级 MCM 多芯粒 GPU 架构的框图，其中四个芯粒位于同一封装内。




FIG. 7 shows an example non-limiting memory access counter circuit.

> 
图7示出了一种示例性且非限制性的存储器访问计数器电路 (memory access counter circuit)。




FIG. 8 shows an example non-limiting bind flow diagram. FIG. 9 shows an example HOST clear operation.

> 
图8展示了一个示例性且非限制性的绑定流程 (bind flow) 图。图9展示了一个示例性 HOST 清除操作 (clear operation)。




## DETAILED DESCRIPTION OF NON-LIMITING EMBODIMENTS

Example embodiments make it possible to provide a unified view of page migration when a circuit such as an access counter circuit (used to track and count GPU processor core accesses to memory remote to the GPU) and 50 associated notify mechanism is instanced or has occurrences on or across multiple dielets.

> 
示例实施例使得当诸如访问计数器电路（用于跟踪和计数GPU处理器核心对GPU远程存储器的访问）及50关联通知机制之类的电路在多个芯粒上或跨多个芯粒实例化或出现时，能够提供页迁移的统一视图。




In particular, the access counter module described above is tightly coupled with the GPU's I/Os. In one example dual-dielet GPU configuration, the primary dielet has the 55 PCIe+NVLink ports and the secondary dielet has the C2C ports. Each dielet has an access counter module that can track the GPU processor core accesses going out of the I/Os of that dielet. In example embodiments, each access counter module is allocated its own notify buffer (memory space to 60 write the notifications).

> 
特别地，上文所述的访问计数器模块与GPU的I/O紧密耦合。在一个示例性双芯粒GPU配置中，主芯粒具有55个PCIe+NVLink端口，而次级芯粒具有C2C端口。每个芯粒都具有访问计数器模块，该模块能够跟踪从该芯粒的I/O发出的GPU处理器核心访问。在示例性实施例中，每个访问计数器模块被分配有其自己的通知缓冲区（用于写入通知的存储器空间）。




However, in a different dual-dielet configuration (with or without MIG mode enabled), the GPU processor engines/ cores from any dielet (MIG) are allowed to access I/Os in the same or different dielet. Unless each access counter module 65 is updated with information related to an I/O access by a GPU processor core (for example, Instance-Block-Pointer (IBP) of the graphics page-table bind corresponding to the

> 
然而，在不同的双芯粒配置中（无论是否启用 MIG 模式），来自任一芯粒（MIG）的 GPU 处理引擎/核心均被允许访问同一芯粒或不同芯粒中的 I/O。除非每个访问计数器模块 65 都更新有与 GPU 处理器核心的 I/O 访问相关的信息（例如，对应于




5 absolute Virtual Engine ID carried by the GPU processor core access), the access counter module is unable to correctly generate the notifications to software. Note: the acronym "MIG" should not be confused with "migration" but instead stands for something completely different, namely: "Multi-Instance GPU". See description and more detail near the end of this specification. Additionally, the term "engine" herein can include processing cores, clusters of processing cores, or any other unit or functional block that accesses memory in order to perform work.

> 
5 个由 GPU 处理器核心访问所携带的绝对虚拟引擎标识符（Virtual Engine ID）），访问计数器模块（access counter module）无法正确生成发往软件的通知。注意：缩写“MIG”不应与“迁移（migration）”混淆，而是代表一个完全不同的含义，即“多实例 GPU（Multi-Instance GPU）”。参见本说明书末尾附近的描述和更多细节。此外，本文中的术语“引擎（engine）”可以包括处理核心、处理核心集群，或任何其他为执行工作而访问内存的单元或功能块。




Example embodiments herein accordingly provide hardware implementations that allow for multi-dielet coherency of engine page-table bind status, virtual engine identifier (VEID) information, and other instance block and page table data to allow any dielet's access counter circuit to accumulate accesses and send accurate notifications to software to suggest and implement page migrations. Example nonlimiting embodiments also provide hardware mechanisms to orchestrate CLEAR operations of the counters (one or all) among multiple dielets.

> 
因此，本文中的示例性实施例提供了硬件实现，这些实现允许多芯粒 (multi-dielet) 在引擎页表 (page table) 绑定状态、虚拟引擎标识符 (VEID) 信息以及其他实例块 (instance block) 和页表数据方面保持一致，从而使任意芯粒 (dielet) 的访问计数器电路 (access counter circuit) 能够累积访问，并向软件发送准确通知，以建议并实施页迁移 (page migration)。示例性非限制性实施例还提供了硬件机制，用于在多个芯粒之间协调计数器（一个或全部）的清除 (CLEAR) 操作。




## Example Implementation

FIG. 5 shows an example block diagram of a computing system 50 including a multi-dielet GPU 100 including a first dielet 100(0) and a second dielet 100(1). FIG. 5A shows a further example embodiment of a computing system $\mathbf{50}^\prime$ with plural multi-dielet GPUs 100, 100', each dielet of which has an access counter circuit, to enable page migration e.g., between system memory and video memory and also between respective GPU video memories 16, 16'. In the examples shown, each of dielets 100(0), 100(1) has an access counter circuit that monitors and logs memory accesses. These access counter circuits are each responsible for generating the notifications described above. But in general, the access counter circuit on one dielet needs to know what the other dielet(s) is/are doing in terms of "memory bindings" (i.e., mappings between graphics or compute engines and shared memory address space) to generate such notifications.

> 
图 5 展示了计算系统 (computing system) 50 的示例框图，该计算系统包括多芯粒 GPU (multi-dielet GPU) 100，其包括第一芯粒 (dielet) 100(0) 和第二芯粒 100(1)。图 5A 展示了计算系统 $\mathbf{50}^\prime$ 的另一示例实施例，其具有多个多芯粒 GPU 100、100'，每个芯粒均具有访问计数器电路 (access counter circuit)，以实现页迁移 (page migration)，例如在系统内存 (system memory) 与显存 (video memory) 之间，以及在相应 GPU 显存 16、16' 之间进行页迁移。在所示示例中，芯粒 100(0)、100(1) 中的每一个均具有监视并记录内存访问的访问计数器电路。这些访问计数器电路各自负责生成上文所述的通知 (notifications)。但一般而言，一个芯粒上的访问计数器电路需要知道其他芯粒在“内存绑定 (memory bindings)”方面正在做什么（即图形或计算引擎 (graphics or compute engines) 与共享内存地址空间 (shared memory address space) 之间的映射），才能生成此类通知。




FIG. 6 shows a more detailed view. In the example shown, each dielet 100(0), 100(1) includes plural GPC 104 clusters each comprising a plurality of processing engines/cores 102 (e.g., streaming multiprocessors in one particular example). These GPCs 104 are what executes work—namely thread-blocks that are part of an GPU software application. The work can be graphics or compute and can do any number of tasks such as image generation, ray tracing, object collision testing, machine learning such as deep or other neural networks, matrix or tensor calculations, or any number of other applications.

> 
图6示出了更详细的视图。在所示示例中，每个芯粒 (dielet) 100(0)、100(1) 包括多个GPC 104集群，每个集群包括多个处理引擎/核心 102（例如，在一个特定示例中为流式多处理器）。这些GPC 104是执行工作的部件——即作为GPU软件应用程序一部分的线程块。该工作可以是图形或计算，并且可以执行任意数量的任务，诸如图像生成、光线追踪、对象碰撞测试、机器学习（如深度或其他神经网络）、矩阵或张量计算，或任何数量的其他应用。




GPCs 104 access memory external of the GPU 100 via memory crossbars (MXBARs) 106. The GPC 104 or constituent processor cores may be assigned an identifier such as a VEID (virtual engine identifier) for use in accessing memory. As FIG. 6 shows, MXBARs 106 communicate via hub crossbars (HXBARs) 108 with respective high speed hubs 120, 122. These high speed hubs 120, 122 in turn connect to external input/output ports. In this example, dielet 100(0) has active HSHUBNVL hubs 120(0), 120(J) that connect to respective NVLINK I/O ports, and dielet 100(1) has active HSHUBC2C hubs $\mathbf{122}(\mathbf{0}) ,\mathbf{122}(\mathrm{\;K})$ that connect to respective C2C (chip to chip) I/O ports. Through these I/O ports, the GPCs 104 can access memory such as system memory, "peer" memory such as video memory attached to the peer GPU, etc.

> 
图形处理集群（GPC）104 经由内存交叉开关（memory crossbars, MXBARs）106 访问 GPU 100 外部的内存。GPC 104 或其组成处理器核心可被分配诸如虚拟引擎标识符（virtual engine identifier, VEID）之类的标识符，以用于访问内存。如图 6 所示，MXBARs 106 经由集线器交叉开关（hub crossbars, HXBARs）108 与相应的高速集线器（high speed hubs）120、122 通信。这些高速集线器 120、122 进而连接到外部输入/输出（input/output, I/O）端口。在此示例中，芯粒（dielet）100(0) 具有活动的 HSHUBNVL 集线器（active HSHUBNVL hubs）120(0)、120(J)，它们连接到相应的 NVLINK 输入/输出（I/O）端口；芯粒（dielet）100(1) 具有活动的 HSHUBC2C 集线器（active HSHUBC2C hubs）$\mathbf{122}(\mathbf{0}) ,\mathbf{122}(\mathrm{\;K})$，它们连接到相应的 C2C（芯片间，chip to chip）输入/输出（I/O）端口。通过这些 I/O 端口，GPC 104 可以访问诸如系统内存（system memory）、“对等”内存（"peer" memory）（例如连接到对等 GPU 的显存（video memory））等内存。




US 12,645,596 B2

6

In one embodiment, the two dielets $\mathbf{100}(0) ,\mathbf{100}(1)$ are structured identically so they each have on-chip HSHUBC2C and HSHUBNVL hubs. FIG. 6 shows only a subset of these hubs because in one embodiments one or the other of these hubs may be inactive on a given dielet as shown. In the FIG. 6 configuration shown, by virtue of routing access requests between the dielets via the C2CHBI interconnect, GPCs 104 and engines on either (any) dielet can access memory via the NVL ports on dielet $\mathbf{100}(\mathbf{0})$ and 10 GPCs and engines on either (any) dielet can access memory via the C2C ports. In other words, in this embodiment, an engine on either dielet can access memory via an I/O port of either (any) dielet. See for example Synchronizing MMUs. FIG. 6A shows a further embodiment comprising four 15 dielets in the same package, with the four dielets not necessarily being identical (in this example, the top two dielets are the same, the bottom two dielets are the same, but the top and bottom dielets are not the same.

> 
在一个实施例中，两个芯粒（dielet）$\mathbf{100}(0) ,\mathbf{100}(1)$ 结构相同，因此它们各自具有片上 HSHUBC2C 和 HSHUBNVL 集线器（hub）。图 6 仅示出这些集线器的一个子集，因为在一些实施例中，如所示，这些集线器中的一个或另一个在给定芯粒上可能处于非活动状态。在图 6 所示的配置中，借助于通过 C2CHBI 互连（C2CHBI interconnect）在芯粒之间路由访问请求，任一（任何）芯粒上的 GPC（图形处理集群）104 和引擎（engine）可以经由芯粒 $\mathbf{100}(\mathbf{0})$ 上的 NVL 端口（NVL port）访问存储器，并且任一（任何）芯粒上的 10 个 GPC 和引擎可以经由 C2C 端口（C2C port）访问存储器。换言之，在该实施例中，任一芯粒上的引擎可以经由任一（任何）芯粒的 I/O 端口（I/O port）访问存储器。参见例如“同步 MMU（Synchronizing MMUs）”。图 6A 示出另一实施例，其包括同一封装中的四个 15 芯粒（dielet），这四个芯粒不一定相同（在该示例中，顶部两个芯粒相同，底部两个芯粒相同，但顶部和底部芯粒不相同）。




FIGS. 6 & 6A also shows access counter circuits or 20 modules 118 as described above. In this example, each dielet 100(0), 100(1) has an access counter circuit or module. Thus, there is an access counter circuit or module 118(0) disposed on dielet $\mathbf{100}(\mathbf{0})$ , and an access counter circuit or module $\mathbf{118}(\mathbf{1})$ disposed on dielet $\mathbf{100}(\mathbf{1})$ . In example 25 embodiments, each dielet has exactly one access counter circuit or module 118 that tracks external memory accesses via the I/O ports of the dielet the counter circuit is in/on.

> 
图6和图6A还示出如上所述的访问计数器电路或20个模块 (module) 118。在该示例中，每个芯粒 (dielet) 100(0)、100(1) 均具有访问计数器电路 (access counter circuit) 或模块。因此，在芯粒 \(\mathbf{100}(\mathbf{0})\) 上设置有访问计数器电路或模块 118(0)，并且在芯粒 \(\mathbf{100}(\mathbf{1})\) 上设置有访问计数器电路或模块 \(\mathbf{118}(\mathbf{1})\)。在示例25实施方式中，每个芯粒恰好具有一个访问计数器电路或模块 118，该访问计数器电路或模块经由该计数器电路位于其中/其上的芯粒的 I/O 端口 (I/O port) 跟踪外部存储器 (external memory) 访问。




In the two-dielet example shown in FIG. 6, the two access counter circuits or modules $\mathbf{118}(\mathbf{0}) ,\mathbf{118}(\mathbf{1})$ may be instances of the same access counter circuit or module. In example embodiments, as shown in FIG. 7, the access counter circuit 118 comprises a bank of any number of counters. Each time the hub on a dielet accesses remote memory via its hub, the respective access counter circuit 118 on that dielet incre- 35 ments one of its counters that corresponds to the (programmable-size) page/block of memory containing the memory address of the remote access. When a counter reaches a certain (programmable) threshold indicating that dielet has accessed that memory block/page a certain number of times, the access counter circuit 118 generates a notification. In example embodiments, the software driver does not need (or want) to be notified by the hardware every time the GPU accesses any page in remote memory, but is instead notified when the GPU accesses a particular memory page more than 45 a certain number (programmable) of times so the software driver can consider whether to migrate that page to GPU local memory. In this case, the software driver is making a heuristic determination that the GPU is likely to access the same page often in future that the GPU has accessed many 0 times in the past. This is a little like a customer receiving a discount award card from a coffee shop upon purchasing a certain number of cups of coffee, making it more efficient for that customer to get the same coffee from the same shop in future.

> 
在图6所示的双芯粒 (two-dielet) 示例中，两个访问计数器电路或模块 (access counter circuits or modules) $\mathbf{118}(\mathbf{0}) ,\mathbf{118}(\mathbf{1})$ 可以是同一访问计数器电路或模块的实例。在如图7所示的示例实施例 (example embodiments) 中，访问计数器电路 118 包括由任意数量计数器构成的计数器组 (bank of counters)。每当芯粒 (dielet) 上的集线器 (hub) 经由其集线器访问远程内存 (remote memory) 时，该芯粒上相应的访问计数器电路 118 便会将其一个计数器递增（incre- 35 ments），该计数器对应于包含该远程访问的内存地址的（可编程大小 (programmable-size)）内存页/块 (page/block of memory)。当某个计数器达到某个（可编程的）阈值 (threshold)，表明该芯粒已访问该内存块/页达到一定次数时，访问计数器电路 118 生成通知 (notification)。在示例实施例中，软件驱动程序 (software driver) 不需要（或不想）由硬件在 GPU 每次访问远程内存中的任何页时都进行通知，而是在 GPU 对特定内存页的访问超过 45 某个（可编程的）次数时才被通知，以便软件驱动程序可以考虑是否将该页迁移到 GPU 本地内存 (local memory)。在这种情况下，软件驱动程序正在进行启发式判断 (heuristic determination)，即 GPU 将来很可能频繁访问其过去已访问许多 0 次的同一页。这有点类似于顾客在购买了特定数量的咖啡后从咖啡店获得一张折扣奖励卡 (discount award card)，从而使该顾客将来更高效地从同一家店获得同样的咖啡。




In example embodiments, the access counter circuit 118 on each dielet operates independently of other access counter circuits on each other dielet. For example, in the embodiment shown, access counter circuit 118(0) on dielet 100(0) is informed about every memory binding and access via the 9 NVL ports through dielet $\mathbf{100}(\mathbf{0})$ but does not know details of memory bindings and accesses the other dielet makes via the other dielet's C2C ports. Similarly, access counter circuit 118(1) on dielet $\mathbf{100}(1)$ is informed about every binding and access via that dielet's C2C ports but does not know details 65 about accesses dielet 100(0) makes via the NVL ports on that other dielet. However, all accesses across both dielets 100(0), 100(1) are logged and counted by one or the other

> 
在示例实施例中，每个芯粒 (dielet) 上的访问计数器电路 (access counter circuit) 118 独立于每个其他芯粒上的其他访问计数器电路运行。例如，在所示实施例中，芯粒 100(0) 上的访问计数器电路 118(0) 获知经由芯粒 $\mathbf{100}(\mathbf{0})$ 的 9 个 NVL 端口进行的每一次内存绑定 (memory binding) 和访问 (access)，但不知道另一芯粒经由该另一芯粒的 C2C 端口进行的内存绑定和访问的细节。类似地，芯粒 $\mathbf{100}(1)$ 上的访问计数器电路 118(1) 获知经由该芯粒的 C2C 端口的每一次绑定和访问，但不知道关于芯粒 100(0) 经由该另一芯粒上的 NVL 端口进行的访问的细节 65。然而，跨越两个芯粒 100(0)、100(1) 的所有访问均由一者或另一者记录并计数。




US 12,645,596 B2

7 (i.e., the combination of) the two access counter circuits 118(0), 118(1) working independently but in tandem. In example embodiments, accesses tracked by access counter circuit $\mathbf{118}(\mathbf{0})$ are thus not being tracked by access counter circuit $\mathbf{118}(\mathbf{1})$ and vice versa.

> 
7（即）两个访问计数器电路 (access counter circuit) 118(0)、118(1) 独立但协同 (in tandem) 运行的组合。在示例性实施例中，由访问计数器电路 $\mathbf{118}(\mathbf{0})$ 跟踪的访问因而不会被访问计数器电路 $\mathbf{118}(\mathbf{1})$ 跟踪，反之亦然。




## Binding Information Passed to Access Counter Circuits

Thus, in example embodiments, every I/O link memory access a GPU dielet 100 initiates will cause a write of pertinent information into the access counter circuit 118 on that dielet. An internal on-dielet link on dielet $\mathbf{100}(\mathbf{0})$ between HSHUBNVL 120 and the access counter circuit 118(0) provides certain information to the access counter circuit 118 for each access over the NVL ports:

> 
因此，在示例实施例中，GPU芯粒100发起的每一次I/O链路内存访问都会使相关信息被写入该芯粒上的访问计数器电路118中。芯粒$\mathbf{100}(\mathbf{0})$上位于HSHUBNVL 120与访问计数器电路118(0)之间的内部芯粒内链路针对NVL端口上的每次访问向访问计数器电路118提供特定信息：




Virtual Address (VA).

a PA value used to index counters within the access counter circuit 118

> 
用于在访问计数器电路 (access counter circuit) 118 内对计数器进行索引的物理地址 (PA) 值




VEID (virtual engine identifier)

> 
虚拟引擎标识符 (virtual engine identifier)




GFID

etc.

Similarly, an internal on-dielet link between HSHUBC2C 122 and the access counter circuit $\mathbf{118}(\mathbf{1})$ on dielet $\mathbf{100}(\mathbf{1})$ provides the same type of information to the access counter circuit for each access over the $\mathrm{C}2\mathrm{C}$ ports.

> 
类似地，芯粒 (dielet) $\mathbf{100}(\mathbf{1})$ 上 HSHUBC2C 122 与访问计数器电路 (access counter circuit) $\mathbf{118}(\mathbf{1})$ 之间的芯粒内链路 (internal on-dielet link) 也向该访问计数器电路提供相同类型的信息，用于通过 $\mathrm{C}2\mathrm{C}$ 端口进行的每次访问。




## Memory Management Units and Bind Operations

Referring again to FIG. 6, a number of additional GPU components used to support virtual memory access and binding are also shown. First among these are memory management units (MMUs) 110. Each dielet has an MMU 110 which is used, among other things, to manage virtual memory in a way that hides memory latency. Also shown is a Front end context switch (FECS) 116 that configures MMU 110 to provide proper virtual address to physical address mapping. Generally, execution of a given GPU context waits until all page tables associated with the GPU context are configured by FECS 116. Once the FECS 116 generates a "done" signal to indicate that page table and related configuration steps are complete, a scheduler or work distributor (not shown) within the GPU may begin scheduling tasks associated with the page table. FECS 116 associates each page table with an address space identifier (ASID) via a bind command transmitted to MMU 110. Each thread block in turn is associated with an ASID, which is appended to each virtual memory request generated by the thread block during the course of execution. See e.g., US20140123146

> 
再次参考图6，还示出了用于支持虚拟内存访问和绑定的若干附加 GPU 组件。首先是内存管理单元（MMU）110。每个芯粒（dielet）都具有一个 MMU 110，其用途包括以隐藏内存延迟的方式管理虚拟内存。还示出了前端上下文切换（FECS）116，其配置 MMU 110 以提供正确的虚拟地址到物理地址映射。通常，给定 GPU 上下文（GPU context）的执行会等待直到与该 GPU 上下文相关联的所有页表（page table）均由 FECS 116 配置完成。一旦 FECS 116 生成“完成”信号以指示页表和相关配置步骤已完成，GPU 内的调度器或工作分配器（未示出）就可以开始调度与页表相关联的任务。FECS 116 通过传输到 MMU 110 的绑定命令（bind command），将每个页表与地址空间标识符（ASID）相关联。每个线程块（thread block）又进而与一个 ASID 相关联，该 ASID 被附加到该线程块在执行过程中生成的每个虚拟内存请求（virtual memory request）中。参见例如 US20140123146




An additional communications path called "FBHUB" (frame buffer hub) 114 is also available via an additional inter-dielet crossbar CXBAR 112 to communication message packets between dielets $\mathbf{100}(\mathbf{0}) ,\mathbf{100}(\mathbf{1})$ . For example, an access counter circuit 118 may write via FBHUB to a memory buffer at a software-specified memory address. As noted, a C2C HBI (chip to chip high bandwidth interface) between the dielets $\mathbf{100}(0) ,\mathbf{100}(1)$ passes data back and forth between the dielets.

> 
还存在一条称为“FBHUB”（帧缓冲区集线器 (frame buffer hub)）114 的附加通信路径，它经由附加的芯粒间交叉开关 (crossbar) CXBAR 112 提供，用于在芯粒 $\mathbf{100}(\mathbf{0}) ,\mathbf{100}(\mathbf{1})$ 之间传送消息包 (message packets)。例如，访问计数器电路 (access counter circuit) 118 可以经由 FBHUB 向位于软件指定的内存地址处的内存缓冲区 (memory buffer) 写入。如前所述，芯粒 $\mathbf{100}(0) ,\mathbf{100}(1)$ 之间的 C2C HBI（芯片间高带宽接口 (chip to chip high bandwidth interface)）在芯粒之间来回传递数据。




In example embodiments, the MMU 110(0) on one dielet 100(0) communicates with other MMU(s) 110(1) residing on other dielets in the multi-dielet GPU via this C2C HBI interface (see vertical "BIND" arrow in the righthand side of FIG. 6). Communication may include information with respect to memory requests, memory responses, bind 65 requests and responses, TLB invalidation requests and responses, and various acknowledgments, fault reporting,

> 
在示例性实施例中，一个芯粒 (dielet) 100(0) 上的内存管理单元 (MMU) 110(0) 通过该芯片间高带宽接口 (C2C HBI) 与多芯粒 GPU (multi-dielet GPU) 中其他芯粒上的其他内存管理单元 (MMU) 110(1) 通信（参见图 6 右侧的垂直“BIND”箭头）。通信可包括关于内存请求、内存响应、绑定 (bind) 65 请求和响应、转译后备缓冲区 (TLB) 无效化请求和响应以及各种确认、故障报告的信息，




8 ATS requests and responses, ATS descriptor (ATSD) invalidations, video memory access bits (VAB), dump requests, etc. In some embodiments, these communications may proceed to the other dielets via the FBHUB 114. More details concerning the bind process may be found in Synchronizing MMUs.

> 
8 个 ATS 请求和响应、ATS 描述符 (ATSD) 无效化、显存访问位 (VAB)、转储请求等。在一些实施例中，这些通信可经由帧缓冲区集线器 (FBHUB) 114 继续传递至其他芯粒 (dielet)。关于绑定 (bind) 过程的更多细节可参见“同步 MMU (Synchronizing MMUs)”。




In example embodiments herein, when MMU 100 returns the bind ack(nowledge), it provides the absolute VEID as well as the relative VEID from the original bind request. 0 This new acknowledge method allows each dielet's FBHUB to be symmetrical in its handling of the graphics binds. This symmetry provides additional benefit as we scale the MCM designs to contain more dielets than just two.

> 
在本文的示例实施例中，当内存管理单元（MMU）100 返回绑定确认（bind acknowledgement）时，它提供绝对虚拟引擎标识符（absolute VEID）以及来自原始绑定请求的相对虚拟引擎标识符（relative VEID）。0 这种新的确认方法使每个芯粒的帧缓冲区集线器（FBHUB）在处理图形绑定时具有对称性。这种对称性在我们扩展多芯片模块（MCM）设计以包含多于两个芯粒时提供了额外的好处。




In example embodiments, the bind table referenced above 15 is a data structure storing information about the association between virtual memory regions and physical memory frames allocated to different engines/processes running on the GPU. Each entry in the bind table may include: the range of virtual addresses used by a process, the starting address 20 of the physical memory frame allocated for the corresponding virtual address range, and access permissions (read, write, execute) associated with the memory region for protection.

> 
在示例实施例中，上文所引用的绑定表 15 是一种数据结构，存储关于虚拟内存区域与分配给 GPU 上运行的不同引擎/进程的物理内存帧之间关联的信息。绑定表中的每个条目可包括：进程所使用的虚拟地址范围、为对应虚拟地址范围所分配的物理内存帧的起始地址 20，以及与该内存区域相关联的访问权限（读取、写入、执行），用于保护。




A page table bind cache (PDB cache) is a hardware cache 25 located in the (each) MMU 110. It may store recently used translations between virtual and physical addresses, aiming to improve performance by reducing the need to access the main page tables stored in memory for every memory access. When a program tries to access data using a virtual address, the MMU 110 first checks the page table bind cache. If the translation (mapping between virtual and physical address) for that specific address is found in the cache, the MMU 110 can efficiently translate the address and grant access to the corresponding physical memory location. This avoids the need to access the main page tables (which are typically slower to access than the cache), reducing memory access latency and improving overall performance.

> 
页表绑定缓存（page table bind cache，PDB 缓存）是位于（每个）内存管理单元（MMU）110 中的硬件缓存（hardware cache）25。它可存储最近使用的虚拟地址与物理地址之间的地址转换（translation），旨在通过减少每次内存访问时访问存储在内存中的主页表（main page tables）的需要来提高性能。当程序尝试使用虚拟地址访问数据时，MMU 110 首先检查页表绑定缓存。如果在该缓存中找到该特定地址的转换（虚拟地址与物理地址之间的映射），则 MMU 110 可以高效地转换该地址，并授予对相应物理内存位置的访问权限。这避免了对主页表的访问需要（主页表的访问速度通常比缓存慢），从而降低内存访问延迟并提高整体性能。




The bind table and/or the PDB cache in the MMU 110 can be accessed by a hub translation lookaside buffer (TLB) or a process accessing the TLB and resulting in a TLB miss. The TLBs may have their TLB entries updated with entries provided by the MMU 110 as a result of looking up the bind table or PDB cache lookup, or a page table walk.

> 
MMU 110 中的绑定表 (bind table) 和/或 PDB 缓存可由集线器转换后备缓冲区 (TLB) 访问，或由访问该 TLB 并导致 TLB 未命中的进程访问。作为查找绑定表或 PDB 缓存查找或页表遍历 (page table walk) 的结果，TLB 可将其 TLB 条目更新为由 MMU 110 提供的条目。




As noted above, upon creating a new binding, an 45 Instance-Block-Pointer (IBP) establishes a correspondence with the absolute Virtual Engine ID carried by the GPU processor core that initiated the bind request. The IBP is stored in a graphics page-table to represent the graphics bind and thus corresponds to the GPC 104 (and in some embodi- 50 ments, the engine/processor core 102) that binds with a memory page being accessed for the duration of the binding. The MMU 110 has this knowledge (i.e., for all MIG partitions), but the access counter circuit 118 also needs to know which engine and corresponding IBP has binded with which memory page it is counting accesses for. This is because the access counter circuit 118 is what serves up and delivers this context information to the software driver in the form of a notification for purposes of on-demand page migration. In example embodiments, the access counter circuit 118 writes 0 to the notification buffer context (a) information from the bind process and (b) accesses by the processor core(s) 102.

> 
如上所述，在创建新绑定时，45 实例块指针 (Instance-Block-Pointer, IBP) 与发起绑定请求的 GPU 处理器核心所携带的绝对虚拟引擎 ID (Virtual Engine ID) 建立对应关系。该 IBP 被存储在图形页表中以表示图形绑定，因此在绑定持续期间对应于与被访问的内存页绑定的 GPC 104 (以及在一些实施例中，引擎/处理器核心 102)。MMU 110 拥有这一知识 (即针对所有 MIG 分区)，但访问计数器电路 118 同样需要知道哪个引擎及其对应的 IBP 已与其正在统计访问次数的哪个内存页绑定。这是因为访问计数器电路 118 正是以通知的形式向软件驱动程序提供并传递该上下文信息，以用于按需页迁移。在示例实施例中，访问计数器电路 118 向通知缓冲区上下文写入 (a) 来自绑定过程的信息以及 (b) 处理器核心 102 的访问。




## Each Access Counter Circuit is Made Aware of Each Bind Across Multiple Dielets

To provide the above, example non-limiting embodiments provide a hardware mechanism that makes the independent

> 
为实现上述目的，示例性非限制性实施例提供一种硬件机制，使独立的




9 access counter circuit 118 (at each dielet) aware of the engine page-table binds at all the dielets, thereby providing accurate notifications to software (UVM driver) for page-migration in a multi-dielet configuration. This is accomplished by each MMU 110 on each dielet broadcasting certain bind information to all other MMUs on all other dielets (or in the FIG. 6 two-dielet example, MMU's 110(0) broadcasts bind information to MMU 110(1) and vice versa). Once acknowledgements to the broadcasts have been received, the bind information now possessed by MMU 110 on each dielet is used to update the access counter circuit 118 on the local dielet. In this way, each access counter circuit 118 on each dielet is continually synchronized to each bind on any dielet as that bind occurs. Then, when any engine on any dielet initiates a further memory access, the access counter circuit 118 on the dielet through which the access is made will recognize the VEID associated with the engine's memory access request and can correlate it with other information (e.g., the IBP) from the bind table the access counter circuit stores in a lookup table (LUT).

> 
9 访问计数器电路 (access counter circuit) 118（位于每个芯粒 (dielet)）知晓所有芯粒处的引擎页表绑定 (engine page-table binds)，从而为多芯粒配置中的页迁移 (page-migration) 向软件（UVM 驱动程序）提供准确的通知。这通过每个芯粒上的每个内存管理单元 (MMU) 110 向所有其他芯粒上的所有其他 MMU 广播特定绑定信息 (bind information) 来实现（或者在图 6 的双芯粒示例中，MMU 110(0) 向 MMU 110(1) 广播绑定信息，反之亦然）。一旦接收到对这些广播的确认 (acknowledgements)，每个芯粒上的 MMU 110 此时拥有的绑定信息即用于更新本地芯粒上的访问计数器电路 118。这样，随着任一芯粒上每次绑定的发生，每个芯粒上的每个访问计数器电路 118 都持续同步到该绑定。随后，当任一芯粒上的任一引擎发起进一步的存储器访问 (memory access) 时，访问所经由的芯粒上的访问计数器电路 118 将识别与该引擎的存储器访问请求相关联的虚拟引擎标识符 (VEID)，并能够将其与来自访问计数器电路存储在查找表 (LUT) 中的绑定表的其他信息（例如实例块指针 (IBP)）相关联。




In legacy GPUs, since the software needs the IBP along with the GPU virtual address (GVA) for processing a notification, the access counter module or circuit 118 maintains a look up table (LUT) for VEID to IBP mapping. With MIG, the access counter circuit needs to report the MIG-relative VEID in the notification to software, although it still needs to maintain the LUT based on absolute VEID. For more information concerning MIG, please refer to information below.

> 
在传统 GPU 中，由于软件处理通知 (notification) 时需要 IBP 以及 GPU 虚拟地址 (GVA)，访问计数器模块或电路 118 维护着一张用于 VEID 到 IBP 映射的查找表 (LUT)。对于 MIG，访问计数器电路需要在通知中向软件报告 MIG 相对 VEID，尽管它仍需要基于绝对 VEID 来维护该 LUT。有关 MIG 的更多信息，请参阅下文。




In example embodiments, on a graphics bind, the access counter circuit 118 gets the required info from the MMU 110 to populate its LUT (see FIG. 7). In a multi-dielet configuration, since the graphics binds can happen from any dielet independently of the others, example non-limiting embodiments provide a mechanism to make the same VEID-IBP LUT information available to each of the access counter modules or circuits 118 on all dielets and keep them consistent.

> 
在示例性实施例中，在图形绑定 (graphics bind) 时，访问计数器电路 118 (access counter circuit 118) 从内存管理单元 110 (MMU 110) 获取所需信息以填充其查找表 (LUT)（参见图 7）。在多芯粒配置 (multi-dielet configuration) 中，由于图形绑定可以独立于其他芯粒而从任意芯粒发生，示例性非限制性实施例提供一种机制，使相同的 VEID-IBP 查找表信息可用于所有芯粒上的每个访问计数器模块或电路 118 (access counter modules or circuits 118)，并保持它们一致。




In particular, as shown in FIG. 8, when any graphics bind happens from Die X (e.g., dielet 100(0)), example embodiments ensure that the Die Y's (e.g., dielet 100(1)) access counter circuit (e.g., 118(1)) is updated with the bind info before updating the LUT in Die X (Y represents all the other dielets). In this mechanism, the MMU 110 broadcasts the bind information to all the dielets via the dedicated dielet2dielet interconnect(s) C2C HBI. The MMU 110 also ensures that Die Y's access counter circuit's LUT is updated prior to sending bind ack to Die X. In this example, Die Y receives a bind-ack(nowledge) for a bind that was not initiated by itself, and it need not forward the bind-ack (nowledge) to a client. A new identifier bit or other indicator in the bind-ack differentiates this special bind-ack from the regular bind-ack (when Die Y was the bind-initiator).

> 
具体地，如图8所示，当任何来自芯粒X（Die X）（例如芯粒 100(0)）的图形绑定（graphics bind）发生时，示例性实施例确保在更新芯粒X中的查找表（LUT）之前，芯粒Y（例如芯粒 100(1)）的访问计数器电路（例如 118(1)）先用绑定信息（bind info）完成更新（Y表示所有其他芯粒）。在该机制中，MMU 110 经由专用的芯粒间互连（dielet2dielet interconnect）C2C HBI 将绑定信息广播至所有芯粒。MMU 110 还确保在向芯粒X发送绑定确认（bind ack）之前，芯粒Y的访问计数器电路的查找表已完成更新。在此示例中，芯粒Y接收到的是针对并非由其自身发起的绑定而返回的绑定确认（bind-ack(nowledge)），并且无需将该绑定确认转发给客户端（client）。绑定确认中的一个新增标识位（identifier bit）或其他指示符（indicator）可将该特殊绑定确认与常规绑定确认（即芯粒Y为绑定发起方时）区分开来。




## Example: Bind Flow

In prior designs, FBHUB 114 used the following sequence to prepare bind related fields in the access counter circuit 118's notification message:

> 
在先前设计中，FBHUB 114使用以下序列来准备访问计数器电路118的通知消息中的绑定相关字段：




1. FECS send bind request to FBHUB with SMC (processor core) relative veid, IBP, aperture and subid1

> 
1. FECS（前端上下文切换）向 FBHUB（帧缓冲区集线器）发送绑定请求，请求中包含 SMC（处理器核心）的相对 VEID（虚拟引擎标识符）、IBP（实例块指针）、地址窗口 (aperture) 以及 subid1。




2. FBHUB forward FECS bind to MMU with subid2

> 
2. FBHUB 将 FECS 的绑定转发至 MMU，并携带 subid2




3. FBHUB cache bind info (veid+ibp+aperture) is stored in local CAM1. The key is subid2

> 
3. 帧缓冲区集线器（FBHUB）缓存绑定信息（veid+ibp+aperture）存储在本地内容可寻址存储器（CAM1）中。键为 subid2




4. MMU returns bind ack/nack with subid2 and absolute veid

> 
4. 内存管理单元 (MMU) 返回携带 subid2 与绝对虚拟引擎标识符 (VEID) 的绑定确认/否认应答 (bind ack/nack)




10

5. FBHUB checks bind ack and lookups local CAM1 with subid2, moves the bind info to CAM2. The key is absolute veid

> 
5. FBHUB（帧缓冲区集线器）检查绑定确认（bind ack），并使用 `subid2` 查询本地 CAM1（内容可寻址存储器），随后将绑定信息（bind info）移至 CAM2。关键在于绝对 veid（虚拟引擎标识符）。




6. FBHUB returns bind ack to FECS with subid1

> 
6. 帧缓冲区集线器（FBHUB）向前端上下文切换（FECS）返回绑定确认（bind ack），其中包含 subid1




7. ACTRS/ACTRSCTC receives updates with absolute veid

> 
7. 访问计数器电路/访问计数器电路控制 (ACTRS/ACTRSCTC) 接收带有绝对虚拟引擎标识符 (absolute veid) 的更新。




8. ACTRS generates GVA notification to FBHUB with absolute veid

> 
8. ACTRS 生成带有绝对 VEID 的 GVA 通知，发送至 FBHUB




9. FBHUB looks up local CAM2 with absolute veid and fills engine id, aperture and instance block pointer in final notification message.

> 
9. FBHUB 使用绝对虚拟引擎标识符 (absolute VEID) 查找本地 CAM2，并在最终通知消息中填入引擎标识符 (engine ID)、孔径 (aperture) 和实例块指针 (Instance-Block-Pointer, IBP)。




In example embodiments herein, FECS 116 can send the bind to the local dielet, but remote access can be forwarded to a remote dielet. In that case, the ACTRS module in the 15 remote dielet generates a notification to the remote FBHUB 114. The remote FBHUB 114 doesn't have the corresponding bind info.

> 
在本文的示例实施例中，前端上下文切换 (FECS) 116 可以将该绑定 (bind) 发送至本地芯粒 (dielet)，但远程访问可被转发至远程芯粒。在这种情况下，15 远程芯粒中的访问计数器 (ACTRS) 模块会向远程帧缓冲区集线器 (FBHUB) 114 生成一条通知 (notification)。该远程 FBHUB 114 不具备相应的绑定信息 (bind info)。




Example embodiments can use an existing interface (mmuhubtlb2hub) to pass bind info from MMU 110 to FBHUB 114 in the remote dielet. Other embodiments could use new or different paths to carry this information from MMU 100 to FBHUB 114. In example embodiments, MMU 110 reformats existing bind ack packets to return the bind info (remote dielet) or bind ack (local dielet) with the 25 following fields:

> 
示例实施例可以使用现有接口 (mmuhubtlb2hub) 将绑定信息从 MMU 110 传递到远程芯粒中的 FBHUB 114。其他实施例可以使用新的或不同的路径来将该信息从 MMU 100 传送到 FBHUB 114。在示例实施例中，MMU 110 重新格式化现有的绑定确认 (bind ack) 分组，以返回带有以下 25 个字段的绑定信息（远程芯粒）或绑定确认（本地芯粒）：




subid/not used in remote bind info case

> 
子标识符 (subid)/远程绑定信息情形下不使用




absolute engine id (same as the existing VEID engine id in bind ack) resp (bind ack/nack)

> 
绝对引擎标识符（与绑定确认中现有的 VEID 引擎标识符相同）resp（绑定确认/否认）




relative engine id (new from local bind request)

> 
相对引擎标识符 (relative engine id)（来自本地绑定请求的新值）




IBP instance block pointer (new from local bind request)

> 
IBP 实例块指针（Instance-Block-Pointer，来自本地绑定请求的新增项）




aperture (new from local bind request)

> 
地址窗口 (aperture)（来自本地绑定请求的新值）




flag for remote bind info or local bind ack (new).

> 
用于远端绑定信息（remote bind info）或本地绑定确认（local bind ack）的标志位（flag）（新增）。




In example embodiments, FBHUB 114 monitors the new bind ack packet to update an internal bind table. The bind_ack packet is used to update the internal bind table to cache information based on the originating dielet's FECS bind request

> 
在示例实施例中，帧缓冲区集线器 (FBHUB) 114 监视新的绑定确认分组 (bind ack packet)，以更新内部绑定表。bind_ack 分组用于更新内部绑定表，以便基于发起该请求的芯粒 (dielet) 的前端上下文切换 (FECS) 绑定请求来缓存信息。




FIG. 8 shows an example multi-dielet bind flow in a case where dielet 0 is the primary dielet and dielet 1 is the secondary dielet. On each die, a client can send bind requests. For dielet 0 , the bind request will go through the dielet0MMU 110(0). This will cause the MMU 110(0) to broadcast the bind request ("D0 Bind Req.") to a remote die, in this case MMU 110(1) on dielet 1. The remote dielet 1 then forwards a Bind ACTR Bind Ack to the remote dielet's FBHUB 114(1). At the same time, the remote dielet's MMU 110(1) sends a D1 bind ack message to the originating ) dielet's MMU 110(0) which passes the ack back to the D0 FBHUB 114(0) as usual. The part that is new is dual dielet interaction including passing the D0 Bind Request to $\mathbf{100}(\mathbf{1})$ and generating the Bind ACTR Bind Ack on $\mathbf{100}(\mathbf{1})$ for the remote dielet to apply to its FBHUB 114(1). in example 55 embodiments, the flow is symmetrical for a client bind request coming into dielet $\mathbf{100}(\mathbf{1})$ , resulting in the generation of a Bind ACTR Bind Ack on the other dielet D0's FBHUB 114(0).

> 
图 8 示出了一种示例性多芯粒绑定流程，其中芯粒 0 为主芯粒，芯粒 1 为从芯粒。在每个裸片上，客户端都可以发送绑定请求。对于芯粒 0，绑定请求将经由 dielet0MMU 110(0)。这将使得 MMU 110(0) 向远程裸片广播该绑定请求（即“D0 Bind Req.”），在此情形下，该远程裸片即芯粒 1 上的 MMU 110(1)。随后，远程芯粒 1 将绑定访问计数器绑定确认（Bind ACTR Bind Ack）转发至该远程芯粒的帧缓冲区集线器（FBHUB）114(1)。同时，远程芯粒的 MMU 110(1) 向发起方芯粒的 MMU 110(0) 发送一条 D1 绑定确认消息，后者则像往常一样将该确认回传给 D0 FBHUB 114(0)。新增的部分在于双芯粒交互，包括将 D0 绑定请求传递至 $\mathbf{100}(\mathbf{1})$，以及在 $\mathbf{100}(\mathbf{1})$ 上生成 Bind ACTR Bind Ack，以供远程芯粒将其应用于其 FBHUB 114(1)。在示例实施例中，对于进入芯粒 $\mathbf{100}(\mathbf{1})$ 的客户端绑定请求，该流程是对称的，其结果是在另一芯粒 D0 的 FBHUB 114(0) 上生成 Bind ACTR Bind Ack。




For example, suppose a client is using the primary dielet 60 $\mathbf{100}(\mathbf{0})$ for a bind request. The client’s bind request goes to the primary dielet's MMU 110(0). The primary dielet's MMU 110(0) forwards the request to the remote dielet's MMU 110(1) via the inter-dielet chip-to-chip interconnect. The remote dielet's MMU 110(1) forwards the bind infor- 65 mation to the remote dielet's FBHUB 114(1) which communicates the bind information to the remote dielet's access counter circuit $\mathbf{118}(\mathbf{1})$ . Once the access counter circuit

> 
例如，假设客户端正在使用主芯粒 60 $\mathbf{100}(\mathbf{0})$ 发起绑定请求。该客户端的绑定请求被发送至主芯粒的内存管理单元 (MMU) 110(0)。主芯粒的 MMU 110(0) 经由芯粒间芯片到芯片互连将该请求转发至远端芯粒的 MMU 110(1)。远端芯粒的 MMU 110(1) 将绑定信- 65 息转发至远端芯粒的帧缓冲区集线器 (FBHUB) 114(1)，后者将该绑定信息传送给远端芯粒的访问计数器电路 $\mathbf{118}(\mathbf{1})$。一旦该访问计数器电路




11 118(1) has received the update (to avoid a race), the remote dielet's MMU 110(1) provides an acknowledgement to the primary dielet's MMU 110(0). The primary dielet MMU 110(0) will then send a bind acknowledgement to the primary dielet's FBHUB 114(0). The primary dielet's access counter circuit $\mathbf{118}(\mathbf{0})$ will receive the same bind information through the bind acknowledgement the primary dielet's MMU 110(0) sent to the primary dielet's FBHUB 114(0). In this way, the access counter circuits 118(0), 118(1) on each dielet receive the bind information. While this example illustrates a system where there is a single primary dielet and single secondary dielet, it can be extended to any number of secondary dielets to support scalable MCM designs.

> 
11 118(1) 已接收到更新（以避免竞争（race）），远程芯粒（dielet）的内存管理单元（MMU）110(1) 向主芯粒（primary dielet）的 MMU 110(0) 提供确认（acknowledgement）。随后，主芯粒的 MMU 110(0) 将向主芯粒的帧缓冲区集线器（FBHUB）114(0) 发送绑定确认（bind acknowledgement）。主芯粒的访问计数器电路（access counter circuit）$\mathbf{118}(\mathbf{0})$ 将通过主芯粒的 MMU 110(0) 发送给主芯粒的 FBHUB 114(0) 的绑定确认，接收相同的绑定信息（bind information）。这样，每个芯粒上的访问计数器电路 118(0)、118(1) 均接收到该绑定信息。尽管此示例示出了具有单个主芯粒和单个次级芯粒（secondary dielet）的系统，但其可扩展至任意数量的次级芯粒，以支持可扩展的多芯片模块（MCM）设计。




In this example, wherever an MMU 110 sends bind information back to the access counter circuits 118 , the access will store the bind information in an internal RAM. The access counter circuit 118 checks the VEID and based on that knows this is bind information including engine id, IBP, and aperture.

> 
在该示例中，凡是内存管理单元（MMU）110 将绑定信息发送回访问计数器电路 118 的地方，访问计数器都会将绑定信息存储在内部 RAM 中。访问计数器电路 118 检查虚拟引擎标识符（VEID），并据此得知这是包含引擎 ID、IBP 和孔径的绑定信息。




After binding is complete, when the access counter circuit 118 later receives a remote memory update with the same VEID based on the engine with that VEID generating a memory access request, the access counter can look up the corresponding bind information and use it to trigger a notification. If the corresponding counter has been incremented enough times to exceed a threshold, this indicates there is sufficient traffic for this absolute engine ID VEID to notify the software driver that the virtual memory page associated with the corresponding IBP is a candidate for page migration. The access counter circuit 118 will send the relative engine ID, the IBP, and the aperture to the software driver. The software driver can then migrate the corresponding page from the remote memory to the local memory.

> 
在绑定 (binding) 完成后，当访问计数器电路 (access counter circuit) 118 随后接收到由具有该 VEID 的引擎生成内存访问请求 (memory access request) 所导致的、带有相同 VEID 的远程内存更新 (remote memory update) 时，访问计数器可以查找对应的绑定信息 (bind information) 并使用其触发通知 (notification)。如果对应计数器已被递增足够多次以超过阈值 (threshold)，则表明该绝对引擎 ID (absolute engine ID) VEID 具有足够流量，可通知软件驱动程序 (software driver) 与对应 IBP 相关联的虚拟内存页 (virtual memory page) 是页迁移 (page migration) 的候选对象。访问计数器电路 118 将向软件驱动程序发送相对引擎 ID (relative engine ID)、IBP 和孔径 (aperture)。随后，软件驱动程序可以将对应页从远程内存迁移到本地内存 (local memory)。




## Clear Counters

In addition to the above, example non-limiting embodiments provide a hardware mechanism for software to efficiently manage the access counter circuits (e.g., CLEAR one or all counters from any remote dielet). Example embodiments provide for software to clear the access counter circuits 118 (invalidate and reset the trackers) for several reasons (during boot time or after processing a notification/ successful page migration). In the multi-dielet configuration, the hardware offers multiple ways to clear the access counter circuit 118: In example embodiments, the clear can come in 3 flavors.

> 
除上述内容外，示例性非限定性实施例还提供了一种硬件机制，使软件能够高效地管理访问计数器电路 (access counter circuits)（例如，从任意远程芯粒 (dielet) 清除一个或所有计数器）。示例性实施例允许软件出于若干原因（在启动 (boot) 期间，或在处理通知/成功页迁移 (page migration) 之后）清除访问计数器电路 118（使跟踪器 (trackers) 无效并复位）。在多芯粒配置 (multi-dielet configuration) 中，硬件提供了多种清除访问计数器电路 118 的方式：在示例性实施例中，清除可以采取 3 种形式。




1. Clear that targets all tags in all ACTR modules. (This is broadcast)

> 
1. 清除操作，其目标为所有访问计数器（ACTR）模块中的所有标记（tag）。（该操作为广播。）




2. Clear that targets a specific tag (located on the local dielet. (This is not sent over dielet2dielet)

> 
2. 针对特定标签 (tag) 的清除操作 (Clear)（该标签位于本地芯粒 (dielet) 上。（不会通过 dielet2dielet 接口发送）




3. Clear that targets a specific tag located on a remote dielet. (This is forwarded to the necessary dielet).

> 
3. 针对位于远程芯粒 (remote dielet) 上的特定标签 (tag) 执行的清除操作 (CLEAR)。（该操作会被转发至相应的芯粒。）




More specifically, CLEARs can be triggered via a software writable register(s). Given the notify buffers are now independent for each dielet, they have their own control register and the dielet information is visible to the software via the notification (based on the notify buffer that generated the notification). Therefore, software can choose to clear all trackers/counters in a dielet by writing the dielet's respective trigger register. See FIG. 9.

> 
更具体地，清除操作 (CLEAR) 可通过软件可写寄存器触发。由于通知缓冲区 (notify buffer) 现在对每个芯粒 (dielet) 均是独立的，因此它们各自拥有自己的控制寄存器，并且芯粒信息可经由通知对软件可见（依据生成该通知的通知缓冲区）。因此，软件可通过写入某芯粒相应的触发寄存器，选择清除该芯粒中的所有跟踪器/计数器 (tracker/counter)。参见图 9 (FIG. 9)。




Software can use a HOST method (i.e., a method that consumes and produces host data on the SOC/CPU) to perform the CLEAR operation. HOST methods provide for 65 control over the scope of the CLEAR operation and allow for either targeting all counters in the GPU (including

> 
软件可以使用 HOST 方法（即一种在 SOC/CPU 上消费并产生主机数据的方法）来执行清除操作 (CLEAR operation)。HOST 方法提供对清除操作范围的 65 控制，并允许要么以 GPU 中的所有计数器为目标（包括




US 12,645,596 B2

12 counters located on all dielets), or targeting a specific counter regardless of which access counter module 118 it resides.

> 
12 个位于所有芯粒上的计数器），或针对特定计数器，无论其位于哪个访问计数器模块 118 中。




In example embodiments, the CLEAR could be issued though HOST methods to target all access counters in the system. For example, during GPU reset or prior to application teardown and context switch operations it may be desirable to clear all access counters to prevent unintended notifications. When an FBHUB 114 receives a method based 10 CLEAR targeting all counters, the CLEAR is sent to local access counter module 118 and all other dielets' access counter modules as well. The dielet2dielet interconnect (CTC HBI) is used to broadcast this information.

> 
在示例实施例中，CLEAR操作可通过HOST方法发出，以针对系统中的所有访问计数器。例如，在GPU重置期间或应用拆除与上下文切换操作之前，可能需要清除所有访问计数器以防止非预期通知。当FBHUB 114接收到针对所有计数器的基于方法的CLEAR操作时，该CLEAR操作被发送至本地访问计数器模块118以及所有其他芯粒的访问计数器模块。芯粒间互连（CTC HBI）用于广播该信息。




In example embodiments, the CLEAR can also target only a specific tracker/counter 118 based on a tag (received from a prior notification) and can be issued to a dielet that didn't generate the notification. To solve this in example embodiments, the access counter module or circuit118(at dielet $X$ that generated the notification) encodes the dielet_id in the 0 notify_tag field of the original notification. This allows the access counter module or circuit 118 (at dielet Y that received the CLEAR operation) to look up the dielet_id from the tag (received with the CLEAR operation) and forward the CLEAR to the correct dielet (X in this example) 5 via the dielet2dielet interconnect.

> 
在示例实施例中，清除操作 (CLEAR) 还可以基于标签（tag，接收自先前的通知 (notification)）仅针对特定的跟踪器/计数器 (tracker/counter) 118，并且可下发至未生成该通知的芯粒 (dielet)。在示例实施例中，为解决此问题，生成该通知的芯粒 $X$ 处的访问计数器模块或电路 (access counter module or circuit) 118 将 dielet_id 编码到原始通知的 0 notify_tag 字段中。这允许接收该清除操作的芯粒 $Y$ 处的访问计数器模块或电路 118 从标签（随该清除操作接收）中查找 dielet_id，并通过芯粒间互连 (dielet2dielet interconnect) 将 CLEAR 转发至正确的芯粒（本例中为 $X$）5。




## Multi-Instance GPU

With respect to the references above to "MIG", this 30 acronym stands for NVIDIA's Multi-Instance GPU ("MIG") feature that allows a GPU to be securely partitioned into a number of separate GPU virtual instances, providing each of multiple tenants with their own dedicated GPU resources. MIG enables multiple GPU Instances to run 35 in parallel on a single, physical GPU. See e.g., NVIDIA Multi-Instance GPU User Guide, docs.nvidia.com/datacen-ter/tesla/mig-user-guide/index.html (Nov. 17, 2022); US20230288471. To a GPU application, the instance it is running on "looks" like a complete GPU even though the instance is actually virtualized. This feature is particularly beneficial for workloads that do not fully saturate the GPU's compute capacity and therefore enable different tenants to run different workloads in parallel to maximize utilization of the GPU hardware. MIG ensures one tenant cannot impact the work or scheduling of other tenants, in addition to providing enhanced isolation for security purposes. Each instance's processors have separate and isolated paths through the entire memory system - the on-chip crossbar ports, L2 cache banks, memory controllers, and DRAM 50 address busses are all assigned uniquely to an individual instance. This ensures that one tenant's workload can run with predictable throughput and experience predicable latencies, with the same L2 cache allocation and DRAM bandwidth, while another tenant's tasks are thrashing their own caches or saturating their DRAM interfaces. MIG can partition available GPU compute resources (including "GPC" clusters of processing cores such as streaming multiprocessors or SMs and other GPU engines such as copy engines or decoders), to provide a defined quality of service 0 (QoS), with fault isolation for different applications such as virtual machines (VMs), containers or processes - so that one faulted process does not take down other processes.

> 
关于上文提到的“MIG”，该缩写代表 NVIDIA 的多实例 GPU（Multi-Instance GPU，“MIG”）功能，该功能允许将 GPU 安全地划分为多个独立的 GPU 虚拟实例，从而为多个租户中的每一个提供其专用的 GPU 资源。MIG 使多个 GPU 实例能够在单个物理 GPU 上并行运行。参见例如 NVIDIA Multi-Instance GPU User Guide，docs.nvidia.com/datacen-ter/tesla/mig-user-guide/index.html（2022 年 11 月 17 日）；US20230288471。对于 GPU 应用程序而言，其运行所在的实例“看起来”就像是一个完整的 GPU，尽管该实例实际上是虚拟化的。这一功能对于无法完全占满 GPU 计算能力的工作负载尤其有益，因此能够让不同租户并行运行不同的工作负载，从而最大限度地提高 GPU 硬件的利用率。MIG 确保一个租户不会影响其他租户的工作或调度，并且还能为安全目的提供增强的隔离。每个实例的处理器在整个内存系统中都具有独立且隔离的路径——片上交叉开关端口、L2 缓存体、内存控制器和 DRAM 地址总线均被唯一分配给单个实例。这确保了一个租户的工作负载能够以可预测的吞吐量运行并获得可预测的延迟，同时享有相同的 L2 缓存分配和 DRAM 带宽，而另一个租户的任务则可能正在反复冲刷其自身的缓存或占满其 DRAM 接口。MIG 可以对可用的 GPU 计算资源（包括由流式多处理器或 SM 等处理核心组成的“GPC”集群，以及复制引擎或解码器等其它 GPU 引擎）进行划分，以提供已定义的服务质量（QoS），并为虚拟机（VM）、容器或进程等不同应用提供故障隔离——从而使某个发生故障的进程不会导致其他进程崩溃。




## Example Use Cases

The techniques disclosed herein may be incorporated in any processor that may be used for processing a neural

> 
本文所公开的技术可并入任何可用于处理神经……（原文在此处截断）的处理器中。




US 12,645,596 B2

13 network such as, for example, a central processing unit (CPU), a graphics processing unit (GPU), an intelligence processing unit (IPU), neural processing unit (NPU), tensor processing unit (TPU), neural network processor (NNP), a data processing unit (DPU), a vision processing unit (VPU), an application specific integrated circuit (ASIC), a field-programmable gate array (FPGA), and the like. Such a processor may be incorporated in a personal computer (e.g., a laptop), at a data center, in an Internet of Things (IoT) device, a handheld device (e.g., smartphone), a vehicle, a robot, or any other device that performs inference, training or any other processing of a neural network. Such a processor may be employed in a virtualized system such that an operating system executing in a virtual machine on the system can utilize the processor.

> 
13 网络，例如中央处理单元 (CPU)、图形处理单元 (GPU)、智能处理单元 (IPU)、神经处理单元 (NPU)、张量处理单元 (TPU)、神经网络处理器 (NNP)、数据处理单元 (DPU)、视觉处理单元 (VPU)、专用集成电路 (ASIC)、现场可编程门阵列 (FPGA) 等。此类处理器可并入个人计算机（例如笔记本电脑）、数据中心、物联网 (IoT) 设备、手持设备（例如智能手机）、车辆、机器人，或任何其他执行神经网络的推理、训练或任何其他处理的设备中。此类处理器可用于虚拟化系统，使得在该系统上的虚拟机中执行的操作系统能够利用该处理器。




As an example, a processor incorporating the techniques disclosed herein can be employed to process one or more neural networks in a machine to identify, classify, manipulate, handle, operate, modify, or navigate around physical objects in the real world. For example, such a processor may be employed in an autonomous vehicle (e.g., an automobile, motorcycle, helicopter, drone, plane, boat, submarine, delivery robot, etc.) to move the vehicle through the real world. Additionally, such a processor may be employed in a robot at a factory to select components and assemble components into an assembly.

> 
作为示例，结合本文所公开技术的处理器 (processor) 可用于在机器 (machine) 中处理一个或多个神经网络 (neural networks)，以识别、分类、操纵、处理、操作、修改或绕过现实世界中的物理对象 (physical objects)。例如，此类处理器可用于自动驾驶车辆 (autonomous vehicle)（例如，汽车、摩托车、直升机、无人机 (drone)、飞机、船、潜艇、配送机器人 (delivery robot) 等），以使车辆在现实世界中移动。此外，此类处理器还可用于工厂中的机器人 (robot)，以选择组件 (components) 并将组件装配成装配体 (assembly)。




As an example, a processor incorporating the techniques disclosed herein can be employed to process one or more neural networks to identify one or more features in an image or to alter, generate, or compress an image. For example, such a processor may be employed to enhance an image that is rendered using raster, ray-tracing (e.g., using NVIDIA RTX), and/or other rendering techniques. In another example, such a processor may be employed to reduce the amount of image data that is transmitted over a network (e.g., the Internet, a mobile telecommunications network, a WIFI network, as well as any other wired or wireless networking system) from a rendering device to a display device. Such transmissions may be utilized to stream image data from a server or a data center in the cloud to a user device (e.g., a personal computer, video game console, smartphone, other mobile device, etc.) to enhance services that stream images such as NVIDIA GeForce Now (GFN), Google Stadia, and the like.

> 
作为示例，采用本文所公开技术的处理器 (processor) 可用于处理一个或多个神经网络 (neural network)，以识别图像中的一个或多个特征，或者更改、生成或压缩图像。例如，此类处理器可用于增强使用光栅化 (raster)、光线追踪 (ray-tracing)（例如使用 NVIDIA RTX）和/或其他渲染技术 (rendering techniques) 渲染的图像。在另一个示例中，此类处理器可用于减少从渲染设备 (rendering device) 传输到显示设备 (display device) 的图像数据量，这些数据经由网络（例如互联网 (Internet)、移动电信网络 (mobile telecommunications network)、WIFI 网络 (WIFI network) 以及任何其他有线或无线网络系统 (wired or wireless networking system)）传输。此类传输可用于将图像数据从服务器 (server) 或云端的数据中心 (data center) 流式传输 (stream) 到用户设备 (user device)（例如个人计算机 (personal computer)、视频游戏主机 (video game console)、智能手机 (smartphone)、其他移动设备 (mobile device) 等），从而增强提供图像流式传输的服务，例如 NVIDIA GeForce Now (GFN)、Google Stadia 等。




As an example, a processor incorporating the techniques disclosed herein can be employed to process one or more neural networks for any other types of applications that can take advantage of a neural network. For example, such 50 applications may involve translating from one spoken language to another, identifying and negating sounds in audio, detecting anomalies or defects during production of goods and services, surveillance of living and/or non-living things, medical diagnosis, decision making, and the like.

> 
例如，采用本文所公开技术的处理器可以被用来处理一个或多个神经网络，以用于任何其他能够利用神经网络的应用类型。例如，这类50应用可以涉及从一种口语到另一种口语的翻译、识别并消除音频中的声音、检测商品和服务生产过程中的异常或缺陷、对生物和/或非生物进行监控、医疗诊断、决策制定等。




As an example, a processor incorporating the techniques disclosed herein can be employed to implement neural networks such as large language models (LLMs) to generate content (e.g., images, video, text, essays, audio, and the like), respond to user queries, solve problems in mathematical and other domains, and the like.

> 
例如，结合本文所公开技术的处理器可用于实现诸如大语言模型 (LLM) 之类的神经网络，以生成内容（例如图像、视频、文本、文章、音频等）、响应用户查询、解决数学及其他领域的问题等。




All patents, patent applications and publications cited herein are incorporated by reference for all purposes as if expressly set forth except that statements in any such incorporated-by-reference items that might be interpreted as disclaimers of subject matter shall not apply as disclaimers with respect to the subject matter herein unless such dis-

> 
本文所引用的所有专利、专利申请和出版物均通过引用并入（incorporated by reference），用于所有目的，如同明确陈述一样，但任何此类通过引用并入的文件中可能被解释为对主题事项的免责声明（disclaimer）的陈述，不得作为对本文件主题事项的免责声明适用，除非此类免—




14 claimer is expressly stated and confirmed in this specification or in the written record of the prosecution history of this patent.

> 
14 主张者在本说明书中或在本专利审查历史的书面记录中得到明确陈述和确认。




While the invention has been described in connection with what is presently considered to be the most practical and preferred embodiment, it is to be understood that the invention is not to be limited to the disclosed embodiment, but on the contrary, is intended to cover various modifications and equivalent arrangements included within the spirit and scope of the appended claims.

> 
尽管已经结合目前被认为最实用且优选的实施例 (embodiment) 描述了本发明，但应当理解，本发明并不限于所公开的实施例，相反，本发明旨在涵盖落入所附权利要求 (claims) 的精神和范围内的各种修改和等同配置 (equivalent arrangements)。




The invention claimed is:

1. A method comprising:

communicating a memory binding to a first circuit on a first dielet and to a second circuit on at least one further dielet;

> 
将内存绑定 (memory binding) 通信至第一芯粒 (dielet) 上的第一电路以及至少一个其他芯粒上的第二电路；




then receiving a memory access request; and

> 
然后接收内存访问请求 (memory access request)；以及




conditionally generating a page migration notification on the first dielet or the at least one further dielet based on associating the received memory access request with the previously communicated memory binding, when the received memory access request causes the first circuit and/or the second circuit to indicate memory access traffic above a threshold to a page associated with the communicated memory binding.

> 
当所接收的内存访问请求 (memory access request) 使第一电路 (first circuit) 和/或第二电路 (second circuit) 指示对与所通信的内存绑定 (memory binding) 相关联的页 (page) 的内存访问流量 (memory access traffic) 超过阈值 (threshold) 时，基于将所接收的内存访问请求与先前通信的内存绑定相关联，在第一芯粒 (dielet) 或至少一个其他芯粒 (further dielet) 上有条件地生成页迁移通知 (page migration notification)。




2. The method of claim 1 wherein the generating is performed by only one of the first circuit and the second circuit.

> 
如权利要求1所述的方法，其中所述生成 (generating) 仅由第一电路和第二电路中的一个执行。




3. The method of claim 2 further including receiving a memory binding request and broadcasting a responsive memory binding acknowledgement to each of the first circuit on the first dielet and the second circuit on the at least one further dielet.

> 
3. 如权利要求2所述的方法，还包括：接收内存绑定请求 (memory binding request)，并将作为响应的内存绑定确认 (memory binding acknowledgement) 广播至第一芯粒 (dielet) 上的第一电路 (circuit) 以及所述至少一个其他芯粒上的第二电路中的每一者。




4. The method of claim 1 further comprising:

> 
4. 根据权利要求1所述的方法，还包括：




tracking memory accesses and selectively generating notifications for use in memory page migration;

> 
跟踪内存访问 (memory access) 并选择性地生成用于内存页迁移 (memory page migration) 的通知 (notification)；




wherein the first dielet and the at least one further dielet are disposed on a first multi-chip module, and the tracking tracks memory accesses originating from an engine disposed on another multi-chip module.

> 
其中，第一芯粒 (dielet) 和所述至少一个其他芯粒 (dielet) 布置在第一多芯片模块 (multi-chip module) 上，并且所述跟踪对源自布置在另一个多芯片模块 (multi-chip module) 上的引擎 (engine) 的存储器访问进行跟踪。




5. The method of claim 1 wherein generating generates the page migration notification to indicate there is sufficient traffic to migrate the page from a remote memory to a local memory.

> 
5. 根据权利要求1所述的方法，其中，生成步骤生成页迁移通知 (page migration notification)，以指示存在足够的流量 (traffic) 将页从远程内存 (remote memory) 迁移到本地内存 (local memory)。




6. The method of claim 1 further including:

> 
6. 根据权利要求1所述的方法，还包括：




receiving a remote memory update with same virtual engine identifier (VEID) based on an engine with that VEID generating the memory access request,

> 
接收具有相同虚拟引擎标识符（VEID）的远程内存更新 (remote memory update)，该更新基于具有该 VEID 的引擎 (engine) 生成所述内存访问请求 (memory access request)，




looking up the corresponding bind information, and

> 
查找对应的绑定信息 (bind information)，并




using the corresponding bind information to trigger the page migration notification that a virtual memory page associated with a corresponding Instance-Block-Pointer (IBP) is a candidate for page migration.

> 
使用对应的绑定信息 (bind information) 触发页迁移通知 (page migration notification)，即与对应的实例块指针 (Instance-Block-Pointer, IBP) 相关联的虚拟内存页 (virtual memory page) 是页迁移 (page migration) 的候选对象。




7. The method of claim 6 wherein generating triggers the page migration notification upon an access counter being incremented enough times.

> 
7. 根据权利要求6所述的方法，其中生成页迁移通知 (page migration notification) 在访问计数器 (access counter) 被递增足够多次后触发。




8. The method of claim 1 wherein the first circuit and the 60 second circuit each monitor and log memory accesses.

> 
8. 根据权利要求1所述的方法，其中所述第一电路 (first circuit) 和所述第二电路 (second circuit) 各自监测并记录存储器访问 (memory accesses)。




9. The method of claim 1 wherein the first dielet and the at least one further dielet are part of a multi-chip module (MCM).

> 
如权利要求1所述的方法，其中所述第一芯粒和所述至少一个其他芯粒是多芯片模块 (MCM) 的一部分。




10. The method of claim 1 further including presenting 65 the first dielet and the at least one further dielet as a single monolithic integrated unitary high performance processing system.

> 
10. 根据权利要求1所述的方法，还包括将所述第一芯粒 (dielet) 和所述至少一个其他芯粒 (dielet) 呈现 65 为单一单片集成一体式高性能处理系统 (high performance processing system)。




15

11. Apparatus comprising:

a first circuit disposed on a first dielet and configured to communicate a memory binding to the first dielet and to a further circuit disposed on a at least one further dielet;

> 
一种设置在第一芯粒 (first dielet) 上的第一电路 (first circuit)，其被配置为将内存绑定 (memory binding) 传送至第一芯粒，并传送至设置在至少一个另外芯粒 (at least one further dielet) 上的另外电路 (further circuit)。




a second circuit configured to receive a memory access request; and

> 
第二电路 (circuit)，其被配置为接收内存访问请求 (memory access request)；以及




a third circuit configured to generate a page migration notification on the first dielet or the at least one further dielet based on associating the received memory access request with a previously communicated memory binding;

> 
第三电路 (third circuit)，其被配置为：基于将所接收的内存访问请求 (memory access request) 与先前通信的内存绑定 (memory binding) 进行关联，在第一芯粒 (first dielet) 或至少一个另外的芯粒 (at least one further dielet) 上生成页迁移通知 (page migration notification)；




the third circuit further configured to conditionally generate the page migration notification when the received memory access request causes one of the first circuit and the further circuit to indicate memory access traffic above a threshold to a page associated with the communicated memory binding.

> 
所述第三电路进一步被配置为：当所接收的内存访问请求 (memory access request) 使所述第一电路和所述另外的电路中的一者指示出针对与所传送的内存绑定 (memory binding) 相关联的页 (page) 的内存访问流量 (memory access traffic) 超过阈值时，有条件地生成所述页迁移通知 (page migration notification)。




12. The apparatus of claim 11 wherein:

> 
12. 根据权利要求11所述的装置，其中：




the third circuit generates the page migration notification on only one of the first dielet and the further dielet.

> 
第三电路仅在第一芯粒与另一芯粒 (dielet) 中的一者上生成页迁移通知 (page migration notification)。




13. The apparatus of claim 12 wherein the first circuit is further configured to broadcast a memory binding acknowledgement responsive to a memory binding request, to each of the first circuit on the first dielet and the further circuit on the at least one further dielet.

> 
13. 根据权利要求12所述的装置 (apparatus)，其中所述第一电路 (first circuit) 还被配置为响应于内存绑定请求 (memory binding request)，向第一芯粒 (dielet) 上的所述第一电路以及至少一个其他芯粒 (further dielet) 上的其他电路 (further circuit) 中的每一者广播内存绑定确认 (memory binding acknowledgement)。




US 12,645,596 B2

16

14. The apparatus of claim 11 wherein the third circuit generates the page migration notification to indicate there is sufficient traffic to migrate the page from a remote memory to a local memory.

> 
14. 权利要求11所述的装置 (apparatus)，其中第三电路 (third circuit) 生成页迁移通知 (page migration notification)，以指示存在足够的流量 (traffic) 将页 (page) 从远程存储器 (remote memory) 迁移 (migrate) 到本地存储器 (local memory)。




15. The apparatus of claim 11 wherein the third circuit comprises an access counter circuit configured to:

> 
15. 如权利要求11所述的装置，其中所述第三电路包括访问计数器电路 (access counter circuit)，所述访问计数器电路被配置为：




receive a remote memory update with a same virtual engine identifier (VEID) based on an engine with that VEID generating the memory access request,

> 
接收基于生成所述内存访问请求的具有该虚拟引擎标识符 (VEID) 的引擎、带有相同虚拟引擎标识符 (VEID) 的远程内存更新，




look up the corresponding bind information, and

> 
查找对应的绑定信息 (bind information)，并




use the corresponding bind information to trigger the page migration notification that a virtual memory page associated with a corresponding Instance-Block-Pointer (IBP) is a candidate for page migration.

> 
使用对应的绑定信息来触发页迁移通知，该通知指示与对应实例块指针 (Instance-Block-Pointer, IBP) 相关联的虚拟内存页是页迁移的候选对象。




15

16. The apparatus of claim 15 wherein the access counter circuit triggers the page migration notification when it has been incremented enough times.

> 
16. 根据权利要求15所述的装置，其中所述访问计数器电路 (access counter circuit) 在被递增足够多次时触发所述页迁移通知 (page migration notification)。




17. The apparatus of claim 11 wherein the second circuit is configured to monitor and log memory accesses.

> 
17. 根据权利要求11所述的装置 (apparatus)，其中所述第二电路 (second circuit) 被配置为监视 (monitor) 并记录 (log) 存储器访问 (memory accesses)。




18. The apparatus of claim 11 wherein the first dielet and the at least one further dielet are part of a multi-chip module (MCM).

> 
18. 根据权利要求11所述的装置，其中，所述第一芯粒 (dielet) 和所述至少一个其他芯粒是多芯片模块 (MCM) 的一部分。




19. The apparatus of claim 11 wherein the first dielet and the at least one further dielet are presented as a single monolithic integrated unitary high performance processing system.

> 
19. 权利要求11所述的设备，其中所述第一芯粒 (dielet) 和所述至少一个其他芯粒 (dielet) 被呈现为单一单片集成式统一高性能处理系统 (single monolithic integrated unitary high performance processing system)。
