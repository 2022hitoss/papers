(12) United States Patent (10) Patent No.: US 12,020,035 B2

> 
(12) 美国专利 (10) 专利号：US 12,020,035 B2




Parle et al. (45) Date of Patent: Jun. 25, 2024

> 
Parle 等人 (45) 专利日期：2024年6月25日




## (54) PROGRAMMATICALLY CONTROLLED DATA MULTICASTING ACROSS MULTIPLE COMPUTE ENGINES

(71) Applicant: NVIDIA Corporation, Santa Clara, CA (US)

> 
(71) 申请人 (Applicant)：英伟达公司 (NVIDIA Corporation)，加利福尼亚州圣克拉拉 (Santa Clara, CA)（美国 (US)）




(72) Inventors: Apoorv Parle, Santa Clara, CA (US);

> 
(72) 发明人：Apoorv Parle，加利福尼亚州圣克拉拉（美国）；




Ronny Krashinsky, Santa Clara, CA

> 
罗尼·克拉辛斯基，加利福尼亚州圣克拉拉




(US); John Edmondson, Santa Clara,

> 
(US)；约翰·埃德蒙森，圣克拉拉，




CA (US); Jack Choquette, Santa Clara,

> 
加利福尼亚州（美国）；杰克·乔奎特，圣克拉拉，




CA (US); Shirish Gadre, Santa Clara,

> 
加利福尼亚 (CA) (US)；希里什·加德雷 (Shirish Gadre)，圣克拉拉 (Santa Clara)，




CA (US); Steve Heinrich, Santa Clara,

> 
加利福尼亚州（美国）；Steve Heinrich，圣克拉拉，




CA (US); Manan Patel, Santa Clara,

> 
加利福尼亚州 (CA)（美国 (US)）；马南·帕特尔 (Manan Patel)，圣克拉拉 (Santa Clara)，




CA (US); Prakash Bangalore

Prabhakar, Jr., Santa Clara, CA (US); Ravi Manyam, Santa Clara, CA (US); Wish Gandhi, Santa Clara, CA (US); Lacky Shah, Santa Clara, CA (US); Alexander L. Minkin, Santa Clara, CA (US)

> 
Prabhakar, Jr.，美国加利福尼亚州圣克拉拉；Ravi Manyam，美国加利福尼亚州圣克拉拉；Wish Gandhi，美国加利福尼亚州圣克拉拉；Lacky Shah，美国加利福尼亚州圣克拉拉；Alexander L. Minkin，美国加利福尼亚州圣克拉拉




(73) Assignee: NVIDIA CORPORATION, Santa Clara, CA (US)

> 
(73) 受让人：NVIDIA CORPORATION，加利福尼亚州圣克拉拉（美国）




(*) Notice: Subject to any disclaimer, the term of this patent is extended or adjusted under 35 U.S.C. 154(b) by 85 days.

> 
(*) 注意：本专利的专利期限 (term) 已根据 35 U.S.C. 154(b) 延长或调整 (extended or adjusted) 85天，但受任何免责声明 (disclaimer) 约束。




(21) Appl. No.: 17/691,288

(22) Filed: Mar. 10, 2022

(65) Prior Publication Data

US 2023/0289190 A1 Sep. 14, 2023

> 
US 2023/0289190 A1 2023年9月14日




(51) Int. Cl.

G06F 5/06 (2006.01)

G06F 9/38 (2018.01)

G06F 9/48 (2006.01)

G06F 9/52 (2006.01)

G06F 13/16 (2006.01)

G06F 13/40 (2006.01)

(Continued)

(52) U.S. Cl.

CPC ............ G06F 9/3887 (2013.01); G06F 9/522 (2013.01); G06F 13/1689 (2013.01); G06F 13/4022 (2013.01); G06T 1/20 (2013.01); G06T 1/60 (2013.01); H04L 49/101 (2013.01)

> 
CPC ............ G06F 9/3887 (2013.01)；G06F 9/522 (2013.01)；G06F 13/1689 (2013.01)；G06F 13/4022 (2013.01)；G06T 1/20 (2013.01)；G06T 1/60 (2013.01)；H04L 49/101 (2013.01)




(58) Field of Classification Search None

> 
(58) 分类检索领域 无 (Field of Classification Search None)




See application file for complete search history.

> 
参见申请文件以获取完整检索历史。




(56) References Cited

U.S. PATENT DOCUMENTS

7,506,134 B1 3/2009 Juffa

7,788,468 B1 8/2010 Nickolls

(Continued)

## OTHER PUBLICATIONS

Lindholm et al, "NVIDIA Tesla: A Unified Graphics and Computing Architecture," IEEE Micro, (2008).

> 
Lindholm 等人，《NVIDIA Tesla：统一的图形与计算架构》，《IEEE Micro》，（2008）。




(Continued)

Primary Examiner - Hyun Nam

(74) Attorney, Agent, or Firm - Nixon & Vanderhye, PC

> 
(74) 律师、代理人或事务所 (Attorney, Agent, or Firm) - Nixon & Vanderhye, PC




(57) ABSTRACT

This specification describes a programmatic multicast technique enabling one thread (for example, in a cooperative group array (CGA) on a GPU) to request data on behalf of one or more other threads (for example, executing on respective processor cores of the GPU). The multicast is supported by tracking circuitry that interfaces between multicast requests received from processor cores and the available memory. The multicast is designed to reduce cache (for example, layer 2 cache) bandwidth utilization enabling strong scaling and smaller tile sizes.

> 
本说明书描述一种程序化多播（programmatic multicast）技术，使一个线程（例如，GPU上的协作组阵列（cooperative group array, CGA）中的线程）能够代表一个或多个其他线程（例如，在GPU的各处理器核（processor cores）上执行的线程）请求数据。该多播由跟踪电路（tracking circuitry）支持，该电路在从处理器核接收的多播请求与可用存储器（memory）之间提供接口。该多播旨在降低缓存（例如，二级缓存（layer 2 cache））带宽利用率，从而实现强扩展（strong scaling）和更小的分块大小（tile sizes）。




21 Claims, 20 Drawing Sheets

![0_293_1591_1192_620_0.jpg](images/US12020035/0_293_1591_1192_620_0.jpg)

US 12,02

Pag

(51) Int. Cl.

G06T 1/20 (2006.01)

G06T 1/60 (2006.01)

H04L 49/101 (2022.01)

References Cited

718/104

2017/0149890 A1* 5/2017 Shamis ............... H04L 67/1097

> 
2017/0149890 A1* 2017年5月 Shamis ............... H04L 67/1097




2019/0370131 A1* 12/2019 Mishra

> 
2019/0370131 A1* 12/2019 Mishra




2022/0030473 A1* 1/2022 Zhang

2022/0100664 A1* 3/2022 Ahmad ............... G06F 12/0862

> 
2022/0100664 A1* 3/2022 Ahmad ............... G06F 12/0862




2023/0216947 A1* 7/2023 Bernardi .......... H04M 1/72445

> 
2023/0216947 A1* 7/2023 Bernardi .......... H04M 1/72445




713/150

2023/0236878 A1* 7/2023 Choquette ............ G06F 9/4881

> 
2023/0236878 A1* 2023年7月 Choquette ............ G06F 9/4881




2023/0289242 A1 9/2023 Guo

2023/0289292 A1 9/2023 Minkin

2023/0289304 A1 9/2023 Minkin

2023/0289398 A1 9/2023 Choquette

> 
2023/0289398 A1 9/2023 Choquette




2023/0315655 A1 10/2023 Choquette

> 
2023/0315655 A1 10/2023 Choquette




## OTHER PUBLICATIONS

Choquette et al, "Volta: Performance and Programmability", IEEE Micro (vol. 38, Issue: 2, Mar./Apr. 2018), DOI: 10.1109/MM.2018. 022071134.

> 
Choquette 等人，《Volta：性能与可编程性》，IEEE Micro（第38卷，第2期，2018年3/4月），DOI: 10.1109/MM.2018. 022071134。




* cited by examiner

![2_220_86_1230_1948_-1.jpg](images/US12020035/2_220_86_1230_1948_-1.jpg)

FIG. 1A

![3_280_1286_1195_764_-1.jpg](images/US12020035/3_280_1286_1195_764_-1.jpg)

Strong scaling

![3_394_369_691_728_-1.jpg](images/US12020035/3_394_369_691_728_-1.jpg)

FIG. 1C

US 12,020,035 B2

![4_216_117_1310_2052_-1.jpg](images/US12020035/4_216_117_1310_2052_-1.jpg)

U.S. Patent Jun. 25, 2024 US 12,020,035 B2

> 
美国专利 2024年6月25日 US 12,020,035 B2




<table><tr><td>A1</td></tr><tr><td>A2</td></tr><tr><td>A3</td></tr><tr><td>A4</td></tr></table>

![5_580_855_416_629_-1.jpg](images/US12020035/5_580_855_416_629_-1.jpg)

FIG. 1E

![6_391_442_840_1575_-1.jpg](images/US12020035/6_391_442_840_1575_-1.jpg)

FIG. 2A

![7_481_694_642_1065_-1.jpg](images/US12020035/7_481_694_642_1065_-1.jpg)

FIG. 2B

![8_562_379_572_1694_-1.jpg](images/US12020035/8_562_379_572_1694_-1.jpg)

FIG. 3

U.S. Patent Jun. 25, 2024

![9_532_715_601_1010_-1.jpg](images/US12020035/9_532_715_601_1010_-1.jpg)

FIG. 4

![10_450_358_732_1732_-1.jpg](images/US12020035/10_450_358_732_1732_-1.jpg)

FIG. 5

Jun. 25, 2024 Sheet 10 of 20

![11_274_239_1223_1954_0.jpg](images/US12020035/11_274_239_1223_1954_0.jpg)

S. Patent Jun. 25, 2024 Sheet 11 of 20

> 
S. 专利，2024年6月25日，第11页（共20页）




![12_222_254_1315_1921_0.jpg](images/US12020035/12_222_254_1315_1921_0.jpg)

![13_470_599_684_1249_-1.jpg](images/US12020035/13_470_599_684_1249_-1.jpg)

FIG. 8

![14_313_514_1051_1409_-1.jpg](images/US12020035/14_313_514_1051_1409_-1.jpg)

FIG. 9A

![15_284_495_1106_1449_-1.jpg](images/US12020035/15_284_495_1106_1449_-1.jpg)

FIG. 9B

Sheet 15 of 20

![16_294_373_1169_1611_0.jpg](images/US12020035/16_294_373_1169_1611_0.jpg)

FIG. 10

Sheet 16 of 20

![17_273_320_1234_1714_0.jpg](images/US12020035/17_273_320_1234_1714_0.jpg)

Example General Processing Cluster

> 
示例通用处理集群 (General Processing Cluster)




![18_286_498_1189_1336_0.jpg](images/US12020035/18_286_498_1189_1336_0.jpg)

FIG. 11B

Sheet 18 of 20

![19_328_403_1130_1536_0.jpg](images/US12020035/19_328_403_1130_1536_0.jpg)

FIG. 12

Jun. 25, 2024 Sheet 19 of 20

![20_282_429_1200_1424_0.jpg](images/US12020035/20_282_429_1200_1424_0.jpg)

FIG. 13A

Sheet 20 of 20

![21_281_395_1201_1523_0.jpg](images/US12020035/21_281_395_1201_1523_0.jpg)

FIG. 13B

## 1 PROGRAMMATICALLY CONTROLLED DATA MULTICASTING ACROSS MULTIPLE COMPUTE ENGINES

## CROSS-REFERENCES TO RELATED APPLICATIONS

This application is related to the following commonly-assigned copending US patent applications, the entire contents of each of which are incorporated by reference:

> 
本申请与以下共同转让 (commonly-assigned) 的共同待审 (copending) 美国专利申请相关，每件申请的全部内容均通过引用并入本文：




U.S. application Ser. No. 17/691,276 filed Mar. 10, 2022, titled "Method And Apparatus For Efficient Access To Multidimensional Data Structures And/Or Other Large Data Blocks";

> 
于2022年3月10日提交的第17/691,276号美国申请，标题为“用于高效访问多维数据结构和/或其他大型数据块的方法和装置”；




U.S. application Ser. No. 17/691,621 filed Mar. 10, 2022, titled "Cooperative Group Arrays";

> 
美国专利申请第 17/691,621 号，于 2022 年 3 月 10 日提交，标题为“合作组阵列 (Cooperative Group Arrays)”；




U.S. application Ser. No. 17/691,690 filed Mar. 10, 2022, titled "Distributed Shared Memory";

> 
美国申请 (U.S. application) 序列号 (Ser. No.) 17/691,690，于2022年3月10日提交，标题为“分布式共享内存 (Distributed Shared Memory)”；




U.S. application Ser. No. 17/691,759 filed Mar. 10, 2022, titled "Virtualizing Hardware Processing Resources in a Processor";

> 
于2022年3月10日提交的第17/691,759号美国申请，题为“在处理器中虚拟化硬件处理资源”；




U.S. application Ser. No. 17/691,296 filed Mar. 10, 2022, titled "Hardware Accelerated Synchronization With Asynchronous Transaction Support";

> 
美国申请第17/691,296号，于2022年3月10日提交，发明名称为“具有异步事务 (asynchronous transaction) 支持的硬件加速同步 (synchronization)”




U.S. application Ser. No. 17/691,303 filed Mar. 10, 2022, titled "Fast Data Synchronization In Processors And Memory";

> 
2022年3月10日提交的美国申请第17/691,303号（序列号），发明名称为“处理器和存储器中的快速数据同步”；




U.S. application Ser. No. 17/691,406 filed Mar. 10, 2022, titled "Efficient Matrix Multiply and Add with a Group of Warps";

> 
2022年3月10日提交的美国申请第17/691,406号，标题为“利用一组线程束进行高效矩阵乘加”；




U.S. application Ser. No. 17/691,872 filed Mar. 10, 2022, titled "Techniques for Scalable Load Balancing of Thread Groups in a Processor";

> 
美国申请 (U.S. application) 第17/691,872号，于2022年3月10日提交，题为“处理器中线程组的可扩展负载均衡技术 (Techniques for Scalable Load Balancing of Thread Groups in a Processor)” ；




U.S. application Ser. No. 17/691,808 filed Mar. 10, 2022, titled "Flexible Migration of Executing Software Between Processing Components Without Need For Hardware Reset"; and

> 
于2022年3月10日提交的第17/691,808号美国申请，题为“无需硬件重置即可在处理组件之间灵活迁移执行中的软件”；以及




U.S. application Ser. No. 17/691,422 filed Mar. 10, 2022, titled "Method And Apparatus For Efficient Access To Multidimensional Data Structures And/Or Other Large Data Blocks".

> 
于2022年3月10日提交的美国申请第17/691,422号，标题为“用于高效访问多维数据结构和/或其他大型数据块的方法和装置”。




## FIELD

This technology generally relates to improving processing 45 efficiency of processors. More particularly, the technology herein relates to specialized circuitry for handling multicast.

> 
本技术总体涉及提高处理器的处理效率。更具体而言，本文所述技术涉及用于处理组播 (multicast) 的专用电路 (circuitry)。




## BACKGROUND

Users want deep learning and high performance computing (HPC) compute programs to continue to scale as graphics processing unit (GPU) technology improves and the number of processing core units increases per chip with each generation. What is desired is a faster time to solution for a single application, not scaling only by running $\mathrm{N}$ independent applications.

> 
用户希望深度学习 (deep learning) 和高性能计算 (HPC) 计算程序能够随着图形处理器 (GPU) 技术的进步以及每代芯片上处理核心单元数量的增加而持续扩展。人们真正期望的是单个应用程序能够更快地得到求解，而不仅仅是通过运行 $\mathrm{N}$ 个独立的应用程序来实现扩展。




FIG. 1A shows example deep learning (DL) networks comprising long chains of sequentially-dependent compute-intensive layers. Each layer is calculated using operations such as e.g., multiplying input activations against a matrix of weights to produce output activations. The layers are typically parallelized across a GPU or cluster of GPUs by dividing the work into output activation tiles each representing the work one processing core will process.

> 
图 1A 展示了示例深度学习 (deep learning, DL) 网络，其包含由顺序依赖的计算密集型层 (compute-intensive layers) 构成的长链。每一层使用诸如例如将输入激活 (input activations) 与权重矩阵 (matrix of weights) 相乘以产生输出激活 (output activations) 的操作来计算。这些层通常通过将工作划分为输出激活瓦片 (output activation tiles)，每个瓦片表示一个处理核心 (processing core) 将处理的工作，从而在 GPU 或 GPU 集群 (cluster of GPUs) 上进行并行化。




Due to the potentially massive number of computations deep learning requires, faster is usually the goal. And it

> 
由于深度学习 (deep learning) 所需的计算量可能非常庞大，通常目标是更快。而它




2 makes intuitive sense that performing many computations in parallel will speed up processing as compared to performing all those computations serially. In fact, the amount of performance benefit an application will realize by running on a given GPU implementation typically depends entirely on the extent to which it can be parallelized. But there are different approaches to parallelism.

> 
2 直观上显而易见的是，与串行 (serial) 执行所有这些计算相比，并行 (parallel) 执行大量计算将加快处理速度。事实上，应用程序在给定的 GPU 实现上运行所能获得的性能提升幅度，通常完全取决于它可以被并行化 (parallelize) 的程度。但实现并行 (parallelism) 存在不同的方式。




Conceptually, to speed up a process, one might have each parallel processor perform more work (see FIG. 1B) or one might instead keep the amount of work on each parallel processor constant and add more processors (see FIG. 1C). Consider an effort to repave a highway several miles long. You as the project manager want the repaving job done in the shortest amount of time in order to minimize traffic disruption. It is obvious that the road repaving project will complete more quickly if you have several crews working in parallel on different parts of the road. But which approach will get the job done more quickly—asking each road crew to do more work, or adding more crews each doing the same amount of work? It turns out that the answer depends on the nature of the work and the resources used to support the work.

> 
从概念上讲，为了加速一个过程，可以让每个并行处理器 (parallel processor) 执行更多工作（见图1B），或者也可以保持每个并行处理器的工作量不变并增加更多处理器（见图1C）。考虑一项重新铺设数英里长公路的工程。作为项目经理，你希望铺路工作能在最短时间内完成，以尽量减少交通中断。显然，如果有多个施工队 (crew) 在道路的不同路段并行作业，道路重新铺设项目会更快完成。但是，哪种方法能更快完成工作——让每个施工队做更多工作，还是增加更多施工队且每个施工队做相同量的工作？事实证明，答案取决于工作的性质以及用于支持该工作的资源。




Computer scientists refer to the first approach as "weak 25 scaling" and the second approach as "strong scaling."

> 
计算机科学家将第一种方法称为“弱25扩展 (weak 25 scaling)”，将第二种方法称为“强扩展 (strong scaling)”。




Users of such applications thus typically want strong scaling, which means a single application can achieve higher performance without having to change its workload-for instance, by increasing its batch size to create more inherent parallelism. Users also expect increased speed performance when running existing (e.g., recompiled) applications on new, more capable GPU platforms offering more parallel processors. GPU development has met or even exceeded the expectations of the marketplace in terms of more parallel processors and more coordination/cooperation between increased numbers of parallel execution threads running on those parallel processors-but further performance improvements to achieve strong scaling are still needed.

> 
因此，此类应用的用户通常希望实现强扩展性 (strong scaling)，这意味着单个应用无需改变其工作负载即可获得更高的性能——例如，通过增加其批处理大小 (batch size) 来创造更多固有的并行性。用户还期望在提供更多并行处理器的新型、更强大的 GPU 平台上运行现有（例如，重新编译的）应用时，能够获得速度性能的提升。GPU 开发在提供更多并行处理器以及在这些并行处理器上运行的更多并行执行线程 (parallel execution threads) 之间实现更多协调/协作方面，已经达到甚至超过了市场的期望——但为实现强扩展性 (strong scaling) 仍需进一步的性能改进。




## BRIEF DESCRIPTION OF THE DRAWINGS

FIG. 1A shows an example application running on a GPU.

> 
图1A示出在GPU上运行的一个示例应用。




FIG. 1B shows a weak scaling deep learning scenario.

> 
图 1B 展示了一个弱扩展 (weak scaling) 深度学习 (deep learning) 场景。




FIG. 1C shows a strong scaling deep learning scenario.

> 
图1C展示了一个强扩展 (strong scaling) 深度学习 (deep learning) 场景。




FIG. 1D shows that smaller tile sizes in strong scaling imposes high layer 2 cache bandwidth demands;

> 
FIG. 1D 表明，在强缩放 (strong scaling) 中，较小的分块尺寸 (tile size) 会带来较高的二级缓存 (layer 2 cache) 带宽需求；




FIG. 1E shows an example of redundant memory fetches.

> 
图1E展示了一个冗余内存读取 (redundant memory fetch) 的示例。




FIG. 2A shows example multicast message flow in programmatic multicast when one processor fetches data on 50 behalf of multiple processors according to some embodiments.

> 
图2A展示了在一些实施例中，当单个处理器代表多个处理器获取数据时，程序化多播 (programmatic multicast) 中的示例多播消息流 (multicast message flow)。




FIG. 2B shows a block diagram of an L2 Request Coalescer (LRC) that services a multicast message flow in accordance with some embodiments.

> 
图2B示出了根据一些实施例的服务多播（multicast）消息流的L2请求合并器（LRC）的框图。




FIG. 3 shows a conceptual view of the cooperative group array (CGA) of threads.

> 
图3示出了线程的协作组阵列 (cooperative group array, CGA) 的概念性视图。




FIG. 4 shows conceptual view of shared memory organization for a cooperative thread array (CTA).

> 
图4展示了协作线程阵列 (cooperative thread array, CTA) 的共享内存 (shared memory) 组织的概念视图。




FIG. 5 shows an example arrangement of the respective 60 shared memory of each CTA.

> 
图 5 展示了每个协作线程数组 (CTA) 各自 60 共享内存的示例布置。




FIG. 6 is a block architectural diagram of a GPU architecture including processors (e.g., streaming multiprocessors) and associated interconnects partitioned into different $\mu \mathrm{GPC}$ partitions and including an LRC such as that shown 65 in FIG. 2B.

> 
图 6 是 GPU 体系架构的框图，该 GPU 体系架构包括处理器（例如，流式多处理器 (streaming multiprocessor)）以及相关联的互连 (interconnect)，所述互连被划分为不同的 $\mu \mathrm{GPC}$ 分区，并且该 GPU 体系架构包括如图 2B 中所示 65 处的 L2 请求合并器 (L2 Request Coalescer, LRC)。




FIG. 7 shows example system elements, in particular a crossbar switch and general processing cluster (GPC) con-

> 
图7展示了示例系统元素，特别是交叉开关 (crossbar switch) 和通用处理集群 (general processing cluster, GPC) 的 con-




3 nected to LRC by the crossbar, participating in the multicast message flow according to some embodiments.

> 
3 通过交叉开关（crossbar）连接至 LRC，根据一些实施例，参与多播（multicast）消息流。




FIG. 8 shows example connectivity to the GPC in more detail in a system such as that in FIG. 7 according to some embodiments.

> 
图8根据一些实施例更详细地示出了诸如在图7中的系统中到GPC的示例性连接。




FIG. 9A shows an example multidrop switch between a crossbar and GPCs, according to some embodiments.

> 
根据一些实施例，图 9A 展示了交叉开关 (crossbar) 与通用处理集群 (GPC) 之间的示例多点 (multidrop) 交换机 (switch)。




FIG. 9B shows an example multidrop switch between a GPCARB and the SMs, according to some embodiments.

> 
图9B展示了根据一些实施例的、位于通用处理集群仲裁器 (GPCARB) 与流式多处理器 (SM) 之间的示例性多点开关 (multidrop switch)。




FIG. 10 illustrates an example parallel processing unit of a GPU, according to some embodiments.

> 
图10示出了根据一些实施例的GPU的示例性并行处理单元 (parallel processing unit)。




FIG. 11A illustrates an example general processing cluster (GPC) within the parallel processing unit of FIG. 10 with each streaming multiprocessor in the general processing cluster being coupled to a tensor memory access unit, according to some embodiments.

> 
图11A示出了根据一些实施例的、位于图10的并行处理单元内的示例性通用处理集群 (GPC)，其中该通用处理集群中的每个流式多处理器 (SM) 耦合到张量存储器访问单元 (TMA)。




FIG. 11B illustrates an example memory partition unit of the parallel processing unit of FIG. 10.

> 
图11B展示了图10的并行处理单元 (parallel processing unit) 的示例内存分区单元 (memory partition unit)。




FIG. 12 illustrates an example streaming multiprocessor of FIG. 11A.

> 
图12示出了图11A的示例性流式多处理器 (streaming multiprocessor)。




FIG. 13A is an example conceptual diagram of a processing system implemented using the parallel processing unit (PPU) of FIG. 10.

> 
图13A是使用图10的并行处理单元(parallel processing unit, PPU)实现的处理系统的示例性概念图。




FIG. 13B is a block diagram of an exemplary system in which the various architecture and/or functionality of the various previous embodiments may be implemented.

> 
图13B是示例性系统的框图，可在其中实现各种先前实施例的各种架构和/或功能。




## DETAILED DESCRIPTION OF EXAMPLE NON-LIMITING EMBODIMENTS

Embodiments of this disclosure are directed to support GPU performance improvements by "strong scaling", from L2 cache to SM bandwidth (referred to also as "L2 bandwidth") improvements, and by leveraging algorithmic redundancy of applications.

> 
本公开的实施例旨在通过“强扩展 (strong scaling)”从L2缓存到SM带宽（也称为“L2带宽”）的改进，以及利用应用的算法冗余性，来支持GPU性能的提升。




Strong scaling was described above in relation to FIG. 1A-1C, and refers to GPU design improvements such that the same amount of work (compared to a previous generation of GPU) can be performed at multiple times the speed on a faster processor. This effectively reduces the tile size allocated to each processor.

> 
上文已结合图1A-1C描述了强扩展 (strong scaling)，其指GPU设计改进，使得相同工作量（与上一代GPU相比）能够在更快的处理器上以数倍速度执行。这有效地减小了分配给每个处理器的分块大小 (tile size)。




To achieve strong scaling, GPU designers prefer to have tiles that are as small as possible. However, reduced tile sizes impose higher demands on the L2 cache streaming multiprocessor bandwidth. To achieve the higher bandwidth required by tiles of small sizes (e.g. $64 \times 64$ ), hardware aspects of the GPU such as, for example, one or more of the number of processors, the number of L2 cache slices (referred to as "L2 slices"), number of blocks transferred per clock cycle, and clock speed must be scaled up. However, for such hardware aspects to be scaled up, difficulties are encountered with respect to increased number of wires necessary, quadratic escalation of the crossbar costs due to the need to connect an increasing number of ports on the L2 cache and SM, the increasing of required additional random access memory (RAM) banks, and the like.

> 
为了达到强扩展 (strong scaling)，GPU 设计人员倾向于使用尽可能小的分块 (tile)。然而，减小分块尺寸会对 L2 缓存 (L2 cache) 到流式多处理器 (streaming multiprocessor, SM) 的带宽提出更高要求。为满足小尺寸分块（例如 $64 \times 64$）所需的更高带宽，必须扩展 GPU 的硬件方面，例如处理器数量、L2 缓存切片 (L2 cache slice) 数量、每时钟周期传输的块 (block) 数量以及时钟速度中的一个或多个。然而，要扩展这些硬件方面，会面临诸多困难，包括所需连线数量增加、由于需要连接 L2 缓存和 SM 上越来越多的端口而导致交叉开关 (crossbar) 成本呈二次方增长、所需额外随机存取存储器 (random access memory, RAM) 存储体 (bank) 数量增加等。




FIG. 1D illustrates the L2 bandwidth demand in three different GPUs, from left to right representing increasing numbers of processors (in this example, streaming multiprocessors (SM)) and L2 slices per GPU, as the tile size is made smaller. The pattern of sharp increase in the L2 bandwidth demand in larger more powerful GPUs as the tile size is made smaller is clear in FIG. 1D.

> 
图1D示出了三种不同GPU中的L2带宽需求，从左到右表示每个GPU中处理器（在此示例中为流式多处理器（SM））和L2切片数量递增，同时瓦片尺寸 (tile size) 变小。图1D清楚地显示了在更大、更强大的GPU中，随着瓦片尺寸变小，L2带宽需求急剧增加的模式。




Example embodiments of this disclosure leverage data fetch redundancy to reduce the bandwidth and power required to move the same amount of data and better scale. Example embodiments increase effective L2 bandwidth by

> 
本公开的示例实施例利用数据获取冗余来降低移动相同数据量所需的带宽和功耗，并更好地扩展。示例实施例通过以下方式提高有效L2带宽：




4 multicast of response data from one L2 read to multiple cooperative thread arrays (CTA) on multiple SMs. In some embodiments, the CTAs receiving the multicast response all belong to the same corporative group array (CGA). Example 5 applications that can benefit significantly from this disclosure include generic matrix multiply (GEMM) and GEMM-like kernels.

> 
4 将来自一次 L2 读取 (L2 read) 的响应数据多播 (multicast) 到多个流式多处理器 (streaming multiprocessor, SM) 上的多个协作线程数组 (cooperative thread arrays, CTA)。在一些实施例中，接收该多播响应 (multicast response) 的 CTA 均属于同一协作组阵列 (cooperative group array, CGA)。示例 5 中可显著受益于本公开的应用包括通用矩阵乘法 (generic matrix multiply, GEMM) 和类 GEMM 内核 (kernel)。




FIG. 1E shows an example Generic Matrix Multiplication (GEMM) scenario for which, conventional GPUs may lose ) performance due to data fetch redundancy. The illustrated GEMM results in a $4 \times 4$ result matrix representing the calculating of the multiplication of the $4 \times 1$ vector $A$ (having elements A1-A4) with the $1 \times 4$ vector B (having elements B1-B4). Also, although the discussion related to FIG. 1E is 15 in relation to GEMM, embodiments of this disclosure are not limited to improved performance in GEMM kernels and can yield improved performance for many other applications including applications such as, for example, convolution kernels.

> 
FIG. 1E 展示了一个通用矩阵乘法 (Generic Matrix Multiplication, GEMM) 示例场景，在该场景中，传统图形处理器 (conventional GPUs) 可能因数据获取冗余 (data fetch redundancy) 而损失 ) 性能。图示的 GEMM 会得到一个 $4 \times 4$ 结果矩阵 (result matrix)，表示计算 $4 \times 1$ 向量 (vector) $A$（具有元素 A1-A4）与 $1 \times 4$ 向量 B（具有元素 B1-B4）的乘积。此外，尽管与 FIG. 1E 相关的讨论是 15 与 GEMM 相关，本公开的实施例并不限于在 GEMM 内核 (GEMM kernels) 中改进性能，并且可以为许多其他应用带来改进的性能，包括诸如例如卷积内核 (convolution kernels) 等应用。




20 As can be seen in FIG. 1E, each cell (element) of the first row of the result matrix utilizes element A1 from the input matrix A, and each cell of the first column of the result matrix utilizes element B1 from the input matrix B. In general, each cell in the result matrix utilizes some input 25 data that is the same as in the input data of its adjacent cells. In previous NVidia GPUs, the A1 element was separately fetched from the memory (typically from the L2 cache) for calculating each element in the first row of the result matrix. Likewise, the B1 element was separately fetched for calcu- 30 lating each element in the first column of the result matrix. The fetching of the same element (e.g. A1, B1) several times from the L2 cache is an example data fetch redundancy that results in bandwidth (e.g. memory bandwidth, crossbar (Network on Chip-NOC) bandwidth) and power both 35 being wasted.

> 
20 如图 1E 所示，结果矩阵 (result matrix) 第一行的每个单元 (cell)（元素 (element)）使用输入矩阵 A (input matrix A) 中的元素 A1，而结果矩阵第一列的每个单元使用输入矩阵 B (input matrix B) 中的元素 B1。一般而言，结果矩阵中的每个单元使用与其相邻单元的输入数据相同的某些输入数据。25 在之前的 NVidia 图形处理器 (GPU) 中，为计算结果矩阵第一行中的每个元素，A1 元素都会从存储器 (memory)（通常为 L2 缓存 (L2 cache)）分别取回。同样，为计算结果矩阵第一列中的每个元素，B1 元素也会被分别取回。30 从 L2 缓存多次取回同一元素（例如 A1、B1）是数据取回冗余 (data fetch redundancy) 的一个示例，这会导致带宽 (bandwidth)（例如存储器带宽 (memory bandwidth)、交叉开关 (crossbar)（片上网络 (Network on Chip-NOC)）带宽）和功耗 (power) 35 均被浪费。




Example embodiments of this disclosure leverage this data fetch redundancy to reduce the bandwidth and power required to move the same amount of data and better scale. Overview of Programmatic Multicast

> 
本公开的示例实施例利用这种数据提取冗余来减少移动相同数据量所需的带宽和功率，并实现更好的扩展。程序化多播概述




Some example embodiments of this disclosure provide a new programming and hardware execution model to allow coordinated data fetching by a processor on behalf of multiple processors. In some embodiments, data read from the L2 cache in one read operation travels through at least part of the crossbar network-on-chip (referred to simply as "crossbar" or "crossbar switch") as a single packet before that data, or portions thereof, is distributed to plural processors.

> 
本公开的一些示例性实施例提供了一种新的编程和硬件执行模型，以允许一个处理器代表多个处理器进行协调的数据获取。在一些实施例中，在一次读取操作中从二级缓存 (L2 cache) 读取的数据作为单个数据包 (packet) 穿过交叉开关片上网络（简称为“交叉开关”或“交叉开关交换机”）的至少一部分，然后该数据或其部分被分发到多个处理器。




New packet formats and tracking structures in hardware 50 are formed to control the multicast operation.

> 
在硬件 50 中，形成了新的分组 (packet) 格式和跟踪 (tracking) 结构，以控制多播 (multicast) 操作。




The crossbar includes the capability to handle multicast packet formats with fields to target multiple destinations. The crossbar also includes the capability to send the same packet to multiple destinations at one or more points of 55 separation.

> 
交叉开关 (crossbar) 具备处理多播 (multicast) 数据包格式的能力，这些格式包含用于以多个目的地为目标的字段。该交叉开关还具备在一个或多个分离点将同一数据包发送到多个目的地的能力。




Additionally, some example embodiments include synchronization mechanisms to indicate transaction completion and/or error reporting.

> 
此外，一些示例性实施例包括同步 (synchronization) 机制，用于指示事务 (transaction) 完成和/或错误报告。




FIG. 2A illustrates an overview of a multicast packet 60 origination and corresponding packet flow in a GPU, according to some embodiments.

> 
图2A示出了根据一些实施例的GPU中多播分组 (multicast packet) 60的发起及对应分组流 (packet flow) 的概览。




The GPU 200 comprises one or more GPC 202, each having a plurality of processors (e.g. 204, 206 etc.), such as, for example, SMs. A kernel is launched as a cooperative 5 group array (CGA) of threads, with a respective cooperative thread array (CTA) of threads being run on each of the shown SMs, including on SMs 204 and 206. In this example,

> 
GPU 200包括一个或多个GPC 202，每个GPC具有多个处理器（例如204、206等），诸如例如SM。内核作为线程的协作组阵列（CGA）被启动，其中相应的线程协作线程阵列（CTA）在所示的每个SM上运行，包括在SM 204和206上运行。在此示例中，




5 SM 204 generates a multicast request packet 224. More specifically, a thread in the CTA executing on SM 204 generates the multicast request packet 224. The SM 204 may be referred to as the "multicast source SM" or "multicast requesting SM" because the thread that generates the multicast request packet is on SM 204.

> 
SM 204 生成组播请求包 (multicast request packet) 224。更具体地，在 SM 204 上执行的 CTA 中的一个线程生成该组播请求包 224。SM 204 可被称为“组播源 SM”(multicast source SM) 或“组播请求 SM”(multicast requesting SM)，因为生成该组播请求包的线程位于 SM 204 上。




The thread that generates the multicast request packet 224, may be referred to as the "leader thread" in a thread block that comprises the leader thread and in which all other threads are follower threads. The leader thread includes instructions to generate and transmit the multicast request packet 224 requesting data on behalf of threads on multiple SMs, such as, for example, SM 204 and SM 206. In some embodiments, the leader thread may make a multicast request packet 224 to request data on behalf of at least one thread executing on at least one SM other than the multicast source SM. All threads for whose benefit the leader thread requests data may be referred to as "follower threads" regardless of whether they are on the same SM as the leader thread.

> 
生成组播请求分组 (multicast request packet) 224 的线程，在包括该领导者线程 (leader thread) 且其中所有其他线程均为跟随线程 (follower threads) 的线程块 (thread block) 中，可被称为“领导者线程”。该领导者线程包括用于生成并发送组播请求分组 224 的指令，以代表多个流式多处理器 (SM) 上的线程请求数据，例如 SM 204 和 SM 206。在一些实施例中，领导者线程可发出组播请求分组 224，以代表在除组播源 SM 之外的至少一个 SM 上执行的至少一个线程请求数据。领导者线程为其请求数据的所有线程均可被称为“跟随线程”，无论它们是否与领导者线程位于同一 SM 上。




The formats and parameters of the multicast packet are described below. As described in more detail below, the multicast request packet 224 identifies the multiple receiver SMs or CTAs for the requested data. The requesting SM is not required to be one of the receiver SMs. That is, the requesting SM may request data entirely on behalf of other SMs.

> 
多播分组 (multicast packet) 的格式和参数如下所述。如下文更详细描述，多播请求分组 (multicast request packet) 224 标识所请求数据的多个接收方流式多处理器 (streaming multiprocessor, SM) 或协作线程阵列 (cooperative thread array, CTA)。发起请求的 SM 不必是接收方 SM 之一。也就是说，发起请求的 SM 可以完全代表其他 SM 请求数据。




The multicast request packet 224 is transmitted on the request crossbar 208 to the L2 Request Coalescer (LRC) 212.

> 
多播请求分组 (multicast request packet) 224 经由请求交叉开关 (request crossbar) 208 传输至 L2 请求合并器 (L2 Request Coalescer, LRC) 212。




At the LRC 212, multicast-specific information that was included in the multicast request packet 224 is saved in a tracking structure 222, and an L2 request packet 226 is generated. The L2 request packet 226 comprises the request for data to be sent to the L2 cache, but may not include the multiple multicast receiver identifiers that were in packet 224. The L2 request packet 226 may not include any multicast-specific information, and is handled by the L2 cache in a same or similar manner as handling a quest for data for one SM or CTA.

> 
在LRC 212处，包含在多播请求分组224中的多播特定信息被保存在跟踪结构222中，并生成L2请求分组226。L2请求分组226包括要发送到L2 cache的数据的请求，但可能不包括分组224中存在的多个多播接收方标识符。L2请求分组226可能不包括任何多播特定信息，并且由L2 cache以与处理针对一个SM或CTA的数据请求相同或相似的方式进行处理。




An L2 slice 220, of the L2 cache comprising a plurality of L2 slices, which includes the requested data receives the L2 request packet 226, and returns a L2 response packet 228 with the requested data. The response packet 228 may not include any multicast-specific information and may be considered a unicast packet.

> 
L2缓存包括多个L2切片，其中包含所请求数据的L2切片220接收L2请求分组226，并返回带有该请求数据的L2响应分组228。响应分组228可能不包含任何多播特定信息，并可被视为单播分组。




At LRC 212, the L2 response packet 228 is matched to the tracking structure 222 of saved tracking information. The matching may be performed based on one or more parameters that are included in both the L2 request packet 226 and the L2 response packet 228 and that can uniquely identify pending L2 requests. An LRC multicast response packet 230 that comprises the requested data received from the L2s slice 220 and information regarding the multiple receivers for the requested data is generated. The information regarding the multiple receivers is obtained from the saved tracking information in tracking structure 222. When the multicast request is issued by the leader thread to request data on behalf of at least one thread executing on at least one SM other than the multicast source SM, the LRC multicast response packet comprises the requested data and information regarding the receiver SM.

> 
在 LRC 212 处，L2 响应分组 (packet) 228 与所保存跟踪信息 (tracking information) 的跟踪结构 (tracking structure) 222 进行匹配。该匹配可基于包含在 L2 请求分组 (request packet) 226 和 L2 响应分组 (response packet) 228 两者中、且能够唯一标识待处理 L2 请求 (pending L2 requests) 的一个或多个参数来执行。生成 LRC 多播响应分组 (multicast response packet) 230，其包括从 L2s 切片 (slice) 220 接收的所请求数据以及关于该所请求数据的多个接收方的信息。关于多个接收方的信息从跟踪结构 222 中的所保存跟踪信息获得。当多播请求由领导者线程 (leader thread) 发出，以代表在除多播源 SM 之外的至少一个 SM 上执行的至少一个线程请求数据时，LRC 多播响应分组包括所请求数据以及关于接收方 SM 的信息。




The LRC multicast response packet 230 travels through the response crossbar 210 as a single packet through the crossbar path that is common to all receivers designated in the packet 230. The result data in the single packet 230 is duplicated into two or more packets as determined to be

> 
LRC 多播响应包 (multicast response packet) 230 作为单个包 (packet) 穿过响应交叉开关 (response crossbar) 210，经由对该包 230 中指定的所有接收方公共的交叉开关路径 (crossbar path)。单个包 230 中的结果数据被复制为两个或更多个包，具体根据确定为




US 12,020,035 B2

6 necessary based upon the list of receivers at one or more points of separation. In the illustrated example, the result data carried in packet 230 is duplicated to two packets 232 and 234 for receiving SMs 204 and 206 as identified in the list of receivers, respectively, at a separation point which is a point in the crossbar at which the common path from an input port to the receiver crossbar 210 separates to a first path to SM 204 and a second path to SM 206. The separation point could be earlier if the receiver SMs are not in the same 10 texture processing cluster (TPC).

> 
6 基于一个或多个分离点 (separation point) 处的接收方 (receiver) 列表，必要时。在所示示例中，分组 230 (packet 230) 中携带的结果数据被复制为两个分组 232 (packet 232) 和 234 (packet 234)，分别用于接收方列表中所标识的接收流式多处理器 (streaming multiprocessor, SM) 204 和 206；该复制在分离点 (separation point) 处进行，该分离点是交叉开关 (crossbar) 中的一个点，在该点处，从输入端口 (input port) 到接收方交叉开关 210 (receiver crossbar 210) 的公共路径 (common path) 分离为通往 SM 204 的第一路径 (first path) 和通往 SM 206 的第二路径 (second path)。如果接收 SM 不在同一 10 纹理处理集群 (texture processing cluster, TPC) 中，则分离点 (separation point) 可以更早。




Each of the one or more receivers of multicast result data sends an ack message to the requester of the multicast data. In the illustrated example, the multicast result data is received by SMs 204 and 206. SM 204 is also the requester 15 of the multicast data and therefore does not generate an acknowledgment for the received result data. SM 206, which is not the requester, generates an acknowledgment packet 236 to requester SM 204.

> 
多播结果数据 (multicast result data) 的一个或多个接收方 (receiver) 中的每一个向该多播数据 (multicast data) 的请求方 (requester) 发送确认消息 (ack message)。在所示示例中，多播结果数据由流式多处理器 (SM) 204 和 SM 206 接收。SM 204 也是多播数据的请求方 15，因此不会针对所接收的结果数据生成确认 (acknowledgment)。SM 206 不是请求方，生成发往请求方 SM 204 的确认分组 (acknowledgment packet) 236。




The acknowledgment packet 236 travels through the 20 request crossbar 208, interconnect crossbar 209 and response crossbar 210, and is received by SM 204. As described in more detail below, a synchronization technique may be utilized by the sender SM 204 and receiver SMs in order to detect completion of the transaction or an errored 25 transaction. In some embodiments, the acknowledgment packet is used to detection completion of the transaction of an errored transaction.

> 
确认包 (acknowledgment packet) 236 穿过请求交叉开关 (request crossbar) 208、互连交叉开关 (interconnect crossbar) 209 和响应交叉开关 (response crossbar) 210，并由流式多处理器 (SM) 204 接收。如下文更详细描述的那样，发送方 SM 204 与接收方 SM 可利用一种同步 (synchronization) 技术来检测事务的完成或出错的事务。在一些实施例中，该确认包用于检测事务或出错事务的完成。




FIG. 2B is a block diagram of components of LRC 212 that are primarily involved in the multicast packet process- 30 ing. The L2 request generator 238 is configured to receive the multicast request packet and, based on the received multicast packet for data, generate the L2 request packet for the data. The L2 request generator 228 additionally saves multicast-specific information included in the multicast 35 request packet, such as the multicast receivers, in tracking circuitry and metadata storage 222.

> 
图 2B 是 L2 请求合并器 (L2 Request Coalescer, LRC) 212 中主要涉及多播 (multicast) 分组 (packet) 处理 30 的组件的框图。L2 请求生成器 (L2 request generator) 238 被配置为接收多播请求分组 (multicast request packet)，并基于所接收的用于数据的多播分组 (multicast packet)，生成用于该数据的 L2 请求分组 (L2 request packet)。L2 请求生成器 228 还将多播请求分组 35 中所包含的多播特定信息 (multicast-specific information)，例如多播接收方 (multicast receivers)，保存到跟踪电路 (tracking circuitry) 和元数据存储 (metadata storage) 222 中。




The multicast response generator 240 receives the L2 response packet from the L2 slice with the requested data, and generates the LRC multicast response packet including 40 the requested data received from the L2 slice. The multicast response generator 240 matches the L2 response packet to the stored metadata in order to obtain the associated list of multicast receivers and includes that information in the multicast response packet.

> 
组播响应生成器 240 (multicast response generator) 从 L2 切片 (L2 slice) 接收带有所请求数据的 L2 响应分组 (L2 response packet)，并生成包含从 L2 切片接收到的 40 所请求数据的 LRC 组播响应分组 (multicast response packet)。组播响应生成器 240 将 L2 响应分组与所存储的元数据 (metadata) 进行匹配，以获得相关联的组播接收方 (multicast receivers) 列表，并将该信息包含在组播响应分组中。




45 Multicast In A Cooperative Group Array

> 
45 协作组阵列 (Cooperative Group Array) 中的多播 (Multicast)




FIG. 3 illustrates an arrangement of blocks of threads in a Cooperative Group Array (CGA), according to some embodiments. A CGA is a new programming/execution model and supporting hardware implementation and is 50 described in U.S. patent application Ser. No. 17/691,621, which is herein incorporated by reference in its entirety. In some embodiments, the multicast technology described in this disclosure is built on the CGA programming/execution model. The CGA programming/execution model enables 55 adjacent tiles to be launched into SMs on the same GPC.

> 
图3示出了根据一些实施例的合作群组阵列(CGA)中线程块的布置。CGA是一种新的编程/执行模型及配套硬件实现，并且在第50号美国专利申请序列号17/691,621中有所描述，该申请通过引用整体并入本文。在一些实施例中，本公开中描述的多播技术构建在CGA编程/执行模型之上。CGA编程/执行模型使得55个相邻的瓦片(tile)能够被启动到同一GPC上的SM中。




In one embodiment, a CGA is a collection of CTAs where hardware guarantees that all CTAs of the CGA are launched to the same hardware organization level the CGA specifies or is associated with. The hardware is configured to make 60 sure there are enough processing resources in the target hardware level to launch all CTAs of the CGA before launching any.

> 
在一个实施例中，协作组阵列 (cooperative group array, CGA) 是协作线程阵列 (cooperative thread array, CTA) 的集合，其中硬件保证该 CGA 的所有 CTA 都被启动到该 CGA 指定或关联的同一硬件组织层级 (hardware organization level)。该硬件被配置为 60 确保在启动任何 CTA 之前，目标硬件层级 (target hardware level) 中有足够的处理资源 (processing resources) 来启动该 CGA 的所有 CTA。




As FIG. 3 shows, a CGA is a grid of clusters of thread blocks or CTAs organized as an array. Such CGAs provide 65 co-scheduling, e.g., control over where clusters of CTAs are placed/executed in the GPU, relative to the memory required by an application and relative to each other. This enables

> 
如图 3 所示，协作组阵列 (cooperative group array, CGA) 是由线程块 (thread block) 或协作线程阵列 (cooperative thread array, CTA) 的簇 (cluster) 按阵列组织而成的网格。此类 CGA 提供 65 协同调度 (co-scheduling)，例如，控制 CTA 的簇相对于应用程序所需内存以及彼此之间在 GPU 中的放置/执行位置。这能够实现




7 applications to see more data locality, reduced latency, and better synchronization between all the threads in tightly cooperating clusters of CTAs.

> 
7 个应用，以看到更多的数据局部性、降低的延迟，以及紧密协作的 CTA 集群中所有线程之间更好的同步。




For example, CGAs let an application take advantage of the hierarchical nature of the interconnect and caching subsystem in modern GPUs and make it easier to scale as chips grow in the future. By exploiting spatial locality, CGAs allow more efficient communication and lower latency data movement. GPU hardware improvements guarantee that threads of plural CTAs in the new CGA hierarchical level(s) defined will run concurrently for desired spatial localities, by allowing CGAs to control where on the machine the concurrent CTA threads will run relative to one another.

> 
例如，协作组阵列 (cooperative group array, CGA) 使应用能够利用现代图形处理器 (GPU) 中互连 (interconnect) 和缓存子系统的层次化特性，并使未来芯片规模增长时更容易扩展。通过利用空间局部性 (spatial locality)，CGA 能够实现更高效的通信和更低延迟的数据移动。GPU 硬件改进保证：在新定义的一个或多个 CGA 层级中，多个协作线程阵列 (cooperative thread array, CTA) 的线程将为实现所需的空间局部性而并发运行；其方式是允许 CGA 控制并发 CTA 线程在机器上彼此之间的相对运行位置。




In one embodiment, CGAs are composed of clusters of CTAs that are guaranteed by hardware to launch and execute simultaneously/concurrently. The CTAs in a CGA cluster may - and in the general case will execute on different SMs within the GPU. Even though the CTAs execute on different SMs, the GPU hardware/system nevertheless provides a cross-SM guarantee that the CTAs in a CGA cluster will be scheduled to execute concurrently. The GPU hardware/system also provides efficient mechanisms by which the concurrently-executing CTAs can communicate with one another. This allows an application to explicitly share data between the CTAs in a CGA cluster and also enables synchronization between the various threads of the CTAs in the CGA cluster.

> 
在一个实施例中，协作组阵列 (cooperative group array, CGA) 由协作线程阵列 (cooperative thread array, CTA) 簇组成，硬件保证这些 CTA 簇同时/并发地启动和执行。CGA 簇中的 CTA 可能——且通常情况下将会——在 GPU 内的不同流式多处理器 (streaming multiprocessor, SM) 上执行。尽管这些 CTA 在不同的 SM 上执行，GPU 硬件/系统仍然提供跨 SM 保证，即 CGA 簇中的 CTA 将被调度为并发执行。GPU 硬件/系统还提供高效机制，使并发执行的 CTA 能够彼此通信。这允许应用程序在 CGA 簇中的 CTA 之间显式共享数据，并且还支持 CGA 簇中 CTA 的各线程之间的同步 (synchronization)。




In example embodiments, the various threads within the CGA cluster can read/write from common shared memory-enabling any thread in the CGA cluster to share data with any other thread in the cluster. Sharing data between CTAs in the CGA cluster saves interconnect and memory bandwidth which is often the performance limiter for an application.

> 
在示例实施例中，CGA集群 (CGA cluster) 内的各个线程可以读写公共共享内存 (common shared memory)，从而使CGA集群中的任何线程能够与该集群中的任何其他线程共享数据。在CGA集群中的协作线程阵列 (CTA) 之间共享数据可以节省互连 (interconnect) 和内存带宽 (memory bandwidth)，而这通常是应用程序的性能限制因素 (performance limiter)。




Now, using the concurrent execution and additional shared memory supported by hardware, it is possible to directly share data between threads of one CTA and threads of another CTA - enabling dependencies across CTAs that can bridge hardware (e.g., cross-SM) partitions.

> 
现在，利用硬件支持的并发执行和额外共享内存，可以直接在一个CTA的线程与另一个CTA的线程之间共享数据——从而支持跨CTA的依赖关系，这些依赖关系能够桥接硬件（例如跨SM）分区。




Because CGAs guarantee all their CTAs execute concurrently with a known spatial relationship, other hardware optimizations are possible such as: Multicasting data returned from memory to multiple SMs (CTAs) to save interconnect bandwidth as in embodiments of this disclosure; Direct SM-to-SM communication for lower latency data sharing and improved synchronization between producer and consumer threads in the CGA; Hardware barriers for synchronizing execution across all (or any) threads in a CGA; and more (see copending commonly-assigned patent applications listed above).

> 
由于协作组阵列 (CGA) 保证其所有协作线程阵列 (CTA) 以已知的空间关系并发执行，因此可以实现其他硬件优化，例如：如本公开的实施例中所述，将从存储器返回的数据多播到多个流式多处理器 (SM)（CTA）以节省互连带宽；直接的 SM 到 SM 通信，以实现更低延迟的数据共享并改善 CGA 中生产者线程与消费者线程之间的同步；用于同步 CGA 中所有（或任意）线程执行的硬件屏障；以及更多（参见上文列出的共同未决、共同转让的专利申请）。




The additional cluster overlay provided by the CGA defines where and when the CTAs will run, and in particular, guarantees that all CTAs of a CGA will run concurrently within a common hardware domain that provides dynamic sharing of data, messaging and synchronization between the CTAs.

> 
CGA提供的额外集群覆盖 (cluster overlay) 定义了CTA将在何处以及何时运行，并且特别保证CGA的所有CTA将在公共硬件域内并发运行，该硬件域提供CTA之间数据、消息传递和同步的动态共享。




Example embodiments support different types/levels of CGAs directed to different GPU hardware domains, partitions or other organization levels. Specifically, a CGA cluster can define or specify the hardware domain on which all CTAs in the cluster shall run. In example embodiments, the hierarchies or clustering the CGAs define/specify, are tied to or otherwise reflect GPU hardware partitions reflective of memory access and/or communications capabilities, in order to provide desired resource and data re-use and data locality.

> 
示例实施例支持面向不同 GPU 硬件域 (hardware domain)、分区 (partition) 或其他组织层级 (organization level) 的不同类型/层级的合作组数组 (cooperative group array, CGA)。具体而言，一个 CGA 簇 (CGA cluster) 可以定义或指定该簇中所有合作线程数组 (cooperative thread array, CTA) 应在其上运行的硬件域。在示例实施例中，CGA 所定义/指定的层级结构或聚类 (clustering) 与 GPU 硬件分区 (GPU hardware partition) 相关联，或以其他方式反映 GPU 硬件分区，这些分区反映存储器访问 (memory access) 和/或通信能力 (communications capability)，以提供所需的资源与数据复用 (resource and data reuse) 以及数据局部性 (data locality)。




8

FIG. 4 illustrates example CGA scenarios in which a CGA cluster executes on any number of (in this case four or more) SMs. In example embodiments, all CTA threads within a CGA may reference various types of commonly-accessible 5 shared memory. Hardware support in the GPU allows the different CTAs in a CGA cluster to read and write each other's shared memory. Thus, load, store and atomic memory accesses by a first CTA can target shared memory of a second CTA, where the first and second CTAs are within 10 the same CGA cluster.

> 
图4展示了示例性CGA场景，其中CGA集群在任意数量（此处为四个或更多）的SM上执行。在示例实施例中，CGA内的所有CTA线程可以引用各种类型的可共同访问的共享内存。GPU中的硬件支持允许CGA集群中的不同CTA读取和写入彼此的共享内存。因此，由第一CTA进行的加载、存储和原子内存访问可以针对第二CTA的共享内存，其中第一CTA和第二CTA位于同一CGA集群内。




In example embodiments, the CTAs in a GPC_CGA (i.e. all CTAs of the CGA are in the same GPC) may allocate memory from a common data pool in global memory. In some embodiments, this data pool is completely under 15 software control with certain strategic hardware support (e.g., memory slot allocation with throttling). The pool can be sized so that memory requested by all the executing GPC_CGAs always fits in near memory such as an L2 cache for decreased latency, or it can be sized to provide much 0 larger shared memory structure than could ever fit in an L1 or L2 cache. Such a common "CGA linear shared memory" data pool may be used for data that has no additional hierarchy or does not fit in other types of CGA shared memory. Such CGA linear shared memory is allocated to a 25 CGA and is equally accessible by all threads of the CTAs in the CGA's cluster to provide uniform access shared memory, thereby simplifying the programming model.

> 
在示例性实施例中，GPC_CGA（即该 CGA 的所有 CTA 均位于同一 GPC 中）中的 CTA 可从全局内存 (global memory) 中的公共数据池 (common data pool) 分配内存。在一些实施例中，该数据池完全处于 15 软件控制之下，并具有某些策略性硬件支持（例如，带节流 (throttling) 的内存槽分配）。该池的大小可被设定为使得所有正在执行的 GPC_CGA 所请求的内存始终能够容纳于诸如 L2 缓存之类的近内存 (near memory) 中以降低延迟，或者其大小可被设定为提供比任何能够容纳于 L1 或 L2 缓存中的结构都大得多的 0 共享内存结构。这种公共的“CGA 线性共享内存” (CGA linear shared memory) 数据池可用于不具有附加层级结构或无法容纳于其他类型 CGA 共享内存中的数据。这种 CGA 线性共享内存被分配至一个 25 CGA，并且可由该 CGA 集群中各 CTA 的所有线程平等访问，从而提供统一访问共享内存 (uniform access shared memory)，由此简化编程模型。




FIG. 5 shows an example circuit arrangement for allocating and deallocating linear memory slots of a linear shared 30 memory pool to/from CGAs. In a CGA, each SM can access each of the other SMs memory. In some embodiments, the source multicast SM writes to the receiver multicast SMs in their respective memories using the distributed memory mechanism described with respect to FIG. 5. Load, store, 35 atomic operations can target other CTA's shared memory. An example distributed memory that may be used in embodiments is described in U.S. application Ser. No. 17/691,690, which is incorporated herein by reference in its entirety. In some example embodiments, the distributed 40 shared memory of the respective SMs is mapped into generic address space.

> 
图 5 示出用于向协作组阵列 (CGA) 分配线性共享 30 存储器池的线性存储器槽以及从协作组阵列 (CGA) 解分配线性存储器槽的示例电路装置。在 CGA 中，每个流式多处理器 (SM) 都可以访问其他每个 SM 的存储器。在一些实施例中，源多播 (multicast) SM 使用关于图 5 所述的分布式存储器机制写入接收方多播 SM 的各自存储器中。加载、存储、35 原子操作可以针对其他协作线程阵列 (CTA) 的共享存储器。可在实施例中使用的一种示例分布式存储器在美国申请序列号第 17/691,690 号中描述，其全部内容通过引用并入本文。在一些示例实施例中，相应 SM 的分布式 40 共享存储器 (distributed shared memory) 被映射到通用地址空间。




An example linear shared global memory implementation is based on having a global CGA_linear_memory slot index which is allocated and recycled by hardware. See FIG. 5. 45 Most of the memory management may then be done by software based on the unique CGA_linear_memory slot supplied to each running CGA that requires CGA linear shared global memory. The linear shared global memory may be regular global memory that can be cached in the L2 50 cache and backed by physical addresses in DRAM such that no special logic is required in the memory management unit (MMU) or the L2 cache.

> 
一种示例线性共享全局内存 (linear shared global memory) 实现基于一个全局 CGA_linear_memory 槽索引 (slot index)，该索引由硬件 (hardware) 分配和回收。参见图 5. 45 随后，大部分内存管理 (memory management) 可由软件 (software) 基于提供给每个需要 CGA 线性共享全局内存 (CGA linear shared global memory) 的运行中 CGA 的唯一 CGA_linear_memory 槽 (slot) 来完成。该线性共享全局内存可以是常规全局内存 (regular global memory)，其可缓存在 L2 50 缓存 (L2 cache) 中，并由 DRAM 中的物理地址 (physical addresses) 提供后备，使得内存管理单元 (MMU) 或 L2 缓存 (L2 cache) 中不需要特殊逻辑 (special logic)。




In one example embodiment, the hardware provides a unique global CGA linear memory slot index per GPC-sized 55 CGA identifying which of the buffers in the pool the CGA is using, and uses this slot index to prevent CGA launch until a memory slot is available in the range the grid specifies. In such implementations, the hardware-provided CGA_linear_memory slot index is unique across all running CGAs. This allows different grids from different virtual engines (which may compete for resources) to run on the hardware at the same time.

> 
在一个示例实施例中，硬件为每个通用处理簇 (GPC) 大小的 55 协作组阵列 (CGA) 提供一个唯一的全局 CGA 线性内存槽索引 (CGA linear memory slot index)，以标识该 CGA 正在使用池中的哪个缓冲区，并使用该槽索引阻止 CGA 启动，直到网格 (grid) 所指定范围内有可用的内存槽。在此类实现中，硬件提供的 CGA_linear_memory 槽索引在所有正在运行的 CGA 之间是唯一的。这允许来自不同虚拟引擎 (virtual engine)（它们可能竞争资源）的不同网格同时在该硬件上运行。




FIG. 6 shows how some example GPU implementations may enable plural partitions that operate as micro GPUs 65 such as $\mu \mathrm{GPU}0$ and $\mu \mathrm{GPU}1$ , where each micro GPU includes a portion of the processing resources of the overall GPU. When the GPU is partitioned into two or more

> 
图 6 展示了一些示例 GPU 实现 (GPU implementation) 如何可以启用多个分区 (partition)，这些分区作为微 GPU (micro GPU) 65 运行，例如 $\mu \mathrm{GPU}0$ 和 $\mu \mathrm{GPU}1$，其中每个微 GPU 包括整体 GPU (overall GPU) 的一部分处理资源 (processing resource)。当 GPU 被划分为两个或更多




US 12,020,035 B2

10

9 separate smaller $\mu \mathrm{GPUs}$ for access by different clients, resources - including the physical memory devices such as local L2 cache memories - are also typically partitioned. For example, in one design, a first half of the physical memory devices coupled to $\mu \mathrm{GPU}0$ may correspond to a first set of memory partition locations and a second half of the physical memory devices coupled to $\mu \mathrm{GPU}1$ may correspond to a second set of memory partition locations. Performance resources within the GPU are also partitioned according to the two or more separate smaller processor partitions. The resources may include level two cache (L2) resources and processing resources. One embodiment of such a Multi-Instance GPU ("MIG") feature allows the GPU to be securely partitioned into many separate GPU Instances for CUDA ("Compute Unified Device Architecture") applications, providing multiple users with separate GPU resources to accelerate their respective applications. More particularly, each micro GPU includes a plurality of GPCs each with a plurality of SMs. Each GPC connects to the L2 cache via a crossbar and per L2 slice LRC.

> 
9个独立的较小 $\mu \mathrm{GPUs}$ 供不同客户端访问，资源——包括本地L2缓存存储器等物理存储设备——通常也被分区。例如，在一种设计中，耦接至 $\mu \mathrm{GPU}0$ 的物理存储设备的前半部分可对应于第一组存储器分区位置，而耦接至 $\mu \mathrm{GPU}1$ 的物理存储设备的后半部分可对应于第二组存储器分区位置。GPU内的性能资源也根据两个或更多独立的较小处理器分区进行分区。所述资源可包括二级缓存（L2）资源和处理资源。此类多实例GPU（Multi-Instance GPU，"MIG"）特性的一种实施例允许将该GPU安全地分区为许多独立的GPU实例，以供CUDA（"Compute Unified Device Architecture"）应用使用，从而为多个用户提供独立的GPU资源以加速其各自的应用。更具体地，每个微GPU包括多个通用处理集群（general processing cluster，GPC），每个通用处理集群具有多个流式多处理器（streaming multiprocessor，SM）。每个GPC经由交叉开关（crossbar）和每个L2切片的L2请求合并器（L2 Request Coalescer，LRC）连接到L2缓存。




For more information on prior GPU hardware and how it has advanced, see for example U.S. Pat. Nos. 8,112,614; 7,506,134; 7,836,118; 7,788,468; U.S. Ser. No. 10/909,033; US20140122809; Lindholm et al, "NVIDIA Tesla: A Unified Graphics and Computing Architecture," IEEE Micro (2008); https://docs.nvidia.com/cuda/parallel-thread-execution/index.html (retrieved 2021); Choquette et al, "Volta: Performance and Programmability", IEEE Micro (Volume: 38, Issue: 2, March/April 2018), DOI: 10.1109/30 MM.2018.022071134.

> 
关于先前的 GPU 硬件及其演进方式的更多信息，例如参见 U.S. Pat. Nos. 8,112,614；7,506,134；7,836,118；7,788,468；U.S. Ser. No. 10/909,033；US20140122809；Lindholm 等，“NVIDIA Tesla: A Unified Graphics and Computing Architecture，”IEEE Micro (2008)；https://docs.nvidia.com/cuda/parallel-thread-execution/index.html（检索于 2021 年）；Choquette 等，“Volta: Performance and Programmability”，IEEE Micro（Volume: 38, Issue: 2, March/April 2018），DOI: 10.1109/30 MM.2018.022071134。




## Programmatic Multicast Operations

Programmatic multicast is a new form of memory request. This request first reads global memory, and then it delivers the data that was read to multiple target CTAs (possibly including the same CTA that initiated/executed the request) as specified in the instruction. The data is read from L2 once, returned to the LRC, and then multicast to all the target CTAs simultaneously on the response crossbar. Although in preferred embodiments the multicast packets are generated in parallel, in some embodiments, at least some of the multicast packets may be generated serially.

> 
编程式多播 (programmatic multicast) 是一种新的内存请求形式。该请求首先读取全局内存 (global memory)，然后按照指令的规定，将读取到的数据传递给多个目标协作线程数组 (CTA)（可能包括发起/执行该请求的同一个 CTA）。数据从 L2 缓存 (L2 cache) 读取一次，返回至 L2 请求合并器 (LRC)，随后在响应交叉开关 (response crossbar) 上同时多播至所有目标 CTA。尽管在优选实施例中多播分组 (multicast packets) 是并行生成的，但在某些实施例中，至少部分多播分组可以串行生成。




In some embodiments, a new load operation is provided. Although in typical memory access requests where an SM requests data and itself receives the requested data, and can therefore itself keep any information it needs to preserve regarding the handling of that data when it is received, the multicast operation of this disclosure requires that the information, referred to herein as "metadata", necessary for handling the received data travels with the multicast request packet. Because the multicast requester and the multicast receiver may not be the same, the receivers need to also receive the metadata from the requester. The requester need not keep the metadata upon transmitting the request, and instead it travels with the multicast packet itself through the multicast path.

> 
在一些实施例中，提供了一种新的加载操作 (load operation)。尽管在典型的存储器访问请求 (memory access request) 中，SM 请求数据并自身接收所请求的数据，因此其自身可以保留其在接收该数据时所需保存的关于该数据处理方式的任何信息，但本公开的多播操作 (multicast operation) 要求处理所接收数据所需的信息（本文中称为“元数据 (metadata)”）随多播请求分组 (multicast request packet) 一起传输。由于多播请求方 (multicast requester) 和多播接收方 (multicast receiver) 可能不是同一方，接收方还需要从请求方接收元数据。请求方在发送请求后无需保留元数据，而是元数据随多播分组 (multicast packet) 本身沿多播路径 (multicast path) 传输。




Multicast Request Format

Key attributes of the new load operation include the global memory address to read from (e.g. source data address), destination (receiver) CTAs/SMs, destination shared memory address, and the synchronization entity. The destination CTAs/SMs can be specified as a bit vector or as another data structure such as a list. The destination shared memory address (e.g., destination data address) can be an offset that is symmetric across destination CTAs. That is, the offset may be the same for all destination CTAs. The synchronization entity may be represented by a barrier ID to indicate completion. The synchronization entity, which may be specified as an offset, can be symmetric across all CTAs of the CGA.

> 
新的加载操作的关键属性包括：要读取的全局内存地址（例如，源数据地址）、目的地（接收方）CTA/SM、目的地共享内存地址以及同步实体。目的地 CTA/SM 可以被指定为位向量或诸如列表之类的另一数据结构。目的地共享内存地址（例如，目的地数据地址）可以是在各目的地 CTA 之间对称的偏移。也就是说，该偏移对于所有目的地 CTA 可以是相同的。同步实体可以由用于指示完成的屏障 ID 来表示。所述同步实体可以被指定为偏移，其可以在 CGA 的所有 CTA 之间对称。




In some embodiments, the new load operation is built on top of CGA programming/execution module to leverage its launch, synchronization and distributed memory features. In some embodiments, the new load operation utilizes underlying memory access services provided by a tensor memory access unit (TMA). The TMA is described in U.S. application Ser. No. 17/691,276 and U.S. application Ser. No. 17/691,422, which are hereby incorporated by reference in their entirety. In some embodiments, the load operation may be extended to non-TMA instructions like the LDGSTS (Asynchronous Global to Shared Memcopy) instruction described in U.S. patent application Ser. No. 16/712,083.

> 
在一些实施例中，新的加载操作 (load operation) 构建在协作组阵列 (cooperative group array, CGA) 编程/执行模块之上，以利用其启动、同步和分布式内存特性。在一些实施例中，新的加载操作使用张量内存访问单元 (tensor memory access unit, TMA) 提供的底层内存访问服务。TMA 在美国申请序列号 17/691,276 和美国申请序列号 17/691,422 中描述，这些申请通过引用整体并入本文。在一些实施例中，该加载操作可扩展到非 TMA 指令，例如美国专利申请序列号 16/712,083 中描述的 LDGSTS（异步全局至共享内存复制 (Asynchronous Global to Shared Memcopy)）指令。




In an example embodiment, a multicast load instruction implemented on TMA may have a format such as the following:

> 
在一个示例实施例中，在 TMA 上实现的多播加载指令 (multicast load instruction) 可以具有如下格式：




UTMALDG.dim\{.IM2COL\}\{.MULTICAST\} [URb], [URa], URc . . . ; .dim: \{0.1D, 0.2D, 0.3D, 0.4D, 0.5D\}-Tensor dimensionality

> 
UTMALDG.dim\{.IM2COL\}\{.MULTICAST\} [URb], [URa], URc . . . ; .dim: \{0.1D, 0.2D, 0.3D, 0.4D, 0.5D\}-张量维度 (Tensor dimensionality)




.IM2COL: Enables image-to-column load mode. The image-to-column mode support of the TMA is described in the U.S. application Ser. No. 17/691,276 which was incorporated above.

> 
.IM2COL：启用图像转列 (image-to-column) 加载模式 (load mode)。TMA (tensor memory access unit) 的图像转列 (image-to-column) 模式支持描述于美国申请序列号 17/691,276，该申请已在上文并入。




URb: Source B uniform register. Packed destination address, shared memory barrier address and tensor coordinates.

> 
URb：源 B 统一寄存器 (source B uniform register)。打包的目标地址 (destination address)、共享内存屏障地址 (shared memory barrier address) 和张量坐标 (tensor coordinates)。




\{URb, URb+1\} specifies the destination data/barrier distributed shared memory address as follows:

> 
{URb, URb+1} 按如下方式指定目标数据/屏障分布式共享内存地址：




+--------------URb+1-------------+---------------URb-----------+

> 
+--------------URb+1-------------+---------------URb-----------+




635655323124230

+----------------+---------------+---------------+---------------+

> 
+----------------+---------------+---------------+---------------+




| CTA_ID - Barrier | BarrierOffset | CTA_ID - Data | DataOffset

> 
| CTA_ID - 屏障 (Barrier) | 屏障偏移 (BarrierOffset) | CTA_ID - 数据 (Data) | 数据偏移 (DataOffset) |




+------------------+---------------+---------------+-------------

> 
未提供待翻译段落。




URa: Source A uniform register. Specifies the global memory address of the tensor descriptor.

> 
URa：源 A 统一寄存器 (Source A uniform register)。指定张量描述符 (tensor descriptor) 的全局内存地址 (global memory address)。




.MULTICAST: Enables multicast mode.

> 
.MULTICAST：启用多播模式 (multicast mode)。




URc: Source C uniform register. Multicast CTA ids (or SM ids), and optionally also one or more (e.g., up to three) tensor coordinate offsets for .IM2COL.

> 
URc：源 C 统一寄存器 (uniform register)。多播 (multicast) CTA ID（或 SM ID），以及可选地还包括一个或多个（例如，最多三个）用于 .IM2COL 的张量坐标偏移 (tensor coordinate offsets)。




In some embodiments, the CTA ID mask may be encoded in the following format:

> 
在一些实施例中，协作线程数组 (CTA) ID掩码可以采用以下格式进行编码：




<table><tr><td>3116150 <br> | Multicast CTA_ID mask | im2col offsets|</td></tr></table>

In some embodiments, all CTAs in the CGA may be 5 multicast destinations. However, in some embodiments up to 16 destination CTA IDs are encoded in a 16-bit mask included in URc, where each bit corresponds to a CTA ID. In some embodiments, although a CGA may have up to 32 CTAs only the first 16 CTAs from [0:15] range may be able 60 participate in the multicast mode.

> 
在一些实施例中，CGA中的所有CTA可以是5个多播目的地。然而，在一些实施例中，最多16个目的地CTA ID被编码在包含于URc中的16位掩码中，其中每个位对应于一个CTA ID。在一些实施例中，尽管一个CGA可以具有最多32个CTA，但仅来自[0:15]范围的前16个CTA可以60参与多播模式。




Destination SMs may not have metadata that describe how the received data is to be processed (e.g., such as, received data should be written in image-to-column format, etc.), unlike source SMs. Therefore, all metadata necessary 65 to handle the responses must be sent with the packet. "Metadata" transported from source SM to destination SMs may include, for example:

> 
目的地流式多处理器 (SM) 可能不像源 SM 那样拥有描述如何处理所接收数据的元数据 (metadata)（例如，所接收数据应当以图像转列 (image-to-column) 格式写入等）。因此，处理响应所需的所有元数据 (metadata) 都必须随数据包 (packet) 一并发送。从源 SM 传输到目的地 SM 的“元数据 (metadata)”例如可以包括：




11

SM ID mask corresponding to the destination SMs (CTA IDs),

> 
与目标 SM（CTA ID）对应的 SM ID 掩码，




CGA ID,

Data SMEM (shared memory) Offset,

> 
数据共享内存 (Data SMEM) 偏移量 (Offset)，




Barrier address Offset,

Source SM ID for responses,

ACK phase ID (two possible phases, part of the MEM-BAR protocol), and

> 
ACK 阶段 ID（可能有两个阶段，是 MEM-BAR 协议的一部分），以及




implementation specific result data processing parameters.

> 
实现特定 (implementation-specific) 的结果数据处理参数。




The SM ID mask may be a bitmask that identified each of the destination (receiver) SMs. The source SM may generate the SM IDs from the corresponding CTA IDs included in an instruction by mapping from CTA ID to SM ID based on a mapping table. The CGA ID is used by the receiver to identify the CGA to which the requesting thread(s) belong. In implementations where one CGA has only one CTA in an SM, the CGA ID may be used to represent the CTA too. The shared memory offset represents the offset, from the shared memory base address for the SM, at which the result data should be written. The barrier address offset can be used by the receiver to identify the barrier.

> 
所述SM ID掩码可以是一种位掩码，其标识每个目的（接收方）SM。源SM可以基于映射表通过从CTA ID到SM ID的映射，从指令中包含的对应CTA ID生成所述SM ID。所述CGA ID由接收方用于标识请求线程所属的CGA。在实现中，当一个CGA在一个SM中只有一个CTA时，所述CGA ID也可以用于表示CTA。所述共享存储器偏移表示结果数据应当写入的偏移量，相对于该SM的共享存储器基地址而言。所述屏障地址偏移可以由接收方用于标识所述屏障。




The source SM ID is used by the receiving SM to send an acknowledgment of the received data. The Ack Phase ID field is used by the receiving SM to correctly indicate the phase of the MEMBAR synchronization protocol to which an ack corresponds.

> 
源SM ID由接收SM用于发送所接收数据的确认 (acknowledgment)。Ack Phase ID字段由接收SM用于正确指示确认所对应的MEMBAR同步 (synchronization)协议的阶段。




Other parameters such as various implementation-specific parameters may also be included in the metadata. For example, in some embodiments, in a TMA-based implementation, TMA-specific parameters for processing result data by swizzling (rearranging the result data upon writing in accordance with the source tensor attributes), z-filling (filling out-of-bounds memory locations with a predetermined value) etc. may be included in the metadata to travel with the request packet and to be included in the result packet that reaches the receiving SM.

> 
其他参数（例如各种特定于实现的参数）也可以包括在元数据中。例如，在一些实施例中，在基于TMA的实现中，用于处理结果数据的TMA特定参数——例如swizzling（在写入时根据源张量属性重新排列结果数据）、z-filling（用预定值填充越界内存位置）等——可以包括在元数据中，以便随请求包(packet)一起传输，并被包括在到达接收SM的结果包(packet)中。




Multicast Response

The response data (requested data) included in the multicast response packet is ultimately received at each of the receiving SMs. According to some embodiments, each SM maintains a table mapping \{CGA-ID, CTA-ID-in-CGA\} to \{SMEM Base Address\}. For each response received at an SM, the above mapping table is looked up to obtain the shared memory base address corresponding to the receiving CTA identified in the response packet. The requested data, or the corresponding portion thereof, is written to SMEM data RAM at \{SMEM Base Address, SMEM Offset\}. The offset information is included in the received response packet. It should be noted that certain implementation specific processing and/or organization (e.g., swizzle and z-fill operations discussed above) of the response data may be performed before or while the result data is written to shared memory.

> 
多播响应分组 (multicast response packet) 中包含的响应数据（请求数据）最终在每个接收流式多处理器 (SM) 处被接收。根据一些实施例，每个 SM 维护一个将 \{CGA-ID, CTA-ID-in-CGA\} 映射到 \{SMEM Base Address\} 的表。对于在 SM 处接收到的每个响应，查找上述映射表，以获得与响应分组中标识的接收协作线程阵列 (CTA) 对应的共享内存基地址 (shared memory base address)。请求数据或其对应部分被写入位于 \{SMEM Base Address, SMEM Offset\} 的共享内存数据 RAM (SMEM data RAM)。偏移信息包含在接收到的响应分组中。应当注意，响应数据的某些实现特定 (implementation-specific) 处理和/或组织（例如上文讨论的交织 (swizzle) 和 z 填充 (z-fill) 操作）可以在结果数据被写入共享内存之前或与此同时执行。




Additionally, according to some embodiments, the receiving process also increments an arrive count corresponding to the barrier address \{SMEM Base Address, Barrier ID Offset in Packet\}. The arrive count is incremented by the number of bytes received by the destination SM. After the arrive count is incremented, an Ack is generated by the destination SM and sent to the source SM ID (the source SM ID information may be included in the received response packet) to signal completion of the operation at the destination SM. The destination SM may not be required to wait for the ack to reach the source SM.

> 
此外，根据一些实施例，接收过程还会递增与屏障地址 {SMEM基地址, 包中的屏障ID偏移量} 相对应的到达计数。到达计数由目标SM接收的字节数递增。在到达计数递增之后，由目标SM生成确认 (Ack) 并发送至源SM ID（源SM ID信息可包含在接收到的响应包中），以指示操作在目标SM处完成。目标SM可能不需要等待确认到达源SM。




US 12,020,035 B2

12

Completion/Error Handling

The multicast sender SM keeps track of all outstanding transactions in counters. In example embodiments, there are 2 types (sync, async) of outstanding transactions and 2 5 phases per type that are tracked.

> 
组播 (multicast) 发送方 SM 通过计数器 (counter) 跟踪所有未完成事务 (outstanding transaction)。在示例性实施例中，跟踪 2 种类型（同步、异步）的未完成事务，每种类型跟踪 2 5 个阶段 (phase)。




Programmatic multicast loads described in this disclosure are "async" type of transactions, while direct distributed shared memory writes to other SMs (such as that described in U.S. application Ser. No. 17/691,690) are of the "sync" type. Each receiver SM is expected to send an ack count for each data packet.

> 
本公开中描述的程序化多播加载属于“异步”类型的事务，而向其他SM的直接分布式共享内存写入（例如美国申请序列号17/691,690中所述的内容）则属于“同步”类型。每个接收方SM预期针对每个数据分组发送一个确认计数。




Multiple acks can be combined as a count for better performance. For this purpose, each receiver SM tracks counts per source-SM and sends an ack only when the count is large enough and the bus is idle.

> 
多个确认 (ack) 可以合并为一个计数以获得更好的性能。为此，每个接收方 SM 按源 SM 跟踪计数，并仅在计数足够大且总线空闲时发送一个确认。




In case of errors, a NACK is sent instead. The errors may include out of range errors, CTA already exited, specified offset or barrier is out of range, etc.

> 
如果出现错误，则改为发送否定确认 (NACK)。错误可能包括越界错误、CTA 已退出、指定的偏移量或屏障超出范围等。




The ack/nack generation is useful to ensure no transactions are in-flight before context switching, CGA exiting or 20 trap handling.

> 
应答/否定应答 (ack/nack) 的生成有助于确保在上下文切换 (context switching)、协作组阵列 (CGA) 退出或 20 陷阱处理 (trap handling) 之前没有在途事务 (in-flight transactions)。




The sender SM keeps track of total outstanding requests, not per receiver SM. It has separate counters for sync, async and the two phases for each type. But the receiver SM does track total Acks owed to other SMs with a counter per other 25 SM. The sender SM does not keep counts per receiver SM, and only tracks the total number of bytes requested. Thus the sender keeps one counter each for the sync, async types and each of the two phases. In contrast, each receiver SM has a set of counters for each potential source SM.

> 
发送方 SM (sender SM) 跟踪的是未完成请求 (outstanding requests) 的总数，而不是按接收方 SM (receiver SM) 分别跟踪。它为同步 (sync)、异步 (async) 以及每种类型的两个阶段 (phase) 分别维护独立的计数器 (counter)。但接收方 SM 确实会跟踪应发送给其他 SM 的确认 (ACK) 总数，并为其余 25 个 SM 各维护一个计数器。发送方 SM 不按接收方 SM 维护计数，而只跟踪所请求的总字节数 (total number of bytes requested)。因此，发送方为同步类型、异步类型以及每种类型的两个阶段各维护一个计数器。相比之下，每个接收方 SM 都为每个潜在源 SM (potential source SM) 维护一组计数器。




30 Synchronization

Synchronization has two aspects in some embodiments: "data ready for use" and MEMBAR.

> 
在一些实施例中，同步 (synchronization) 有两个方面：“数据可供使用”和 MEMBAR。




In "data ready for use" synchronization in regular operation, one or more barriers in an arrangement such as the 35 SYNCS unit may be updated based on multicast response data being received by the respective receivers. The SYNC S unit is described in U.S. application Ser. No. 17/691,296, which is herein incorporated in its entirety by reference. Barrier use, such as in the SYNCS unit, may be the primary

> 
在常规操作中的“数据可供使用” (data ready for use) 同步 (synchronization) 中，诸如 35 SYNCS 单元 (SYNCS unit) 之类的布置中的一个或多个屏障 (barrier) 可以基于各接收器 (receivers) 接收到多播响应数据 (multicast response data) 而被更新。SYNC S 单元 (SYNC S unit) 描述于美国申请序列号 17/691,296 中，该申请的全部内容通过引用并入本文。屏障使用 (barrier use)，诸如在 SYNCS 单元 (SYNCS unit) 中，可能是主要的




40 means of synchronization for regular operation. In the programming model for the barriers, the source SM issues a load for a defined number of bytes, and the receiving SMs each wait on a barrier for that number of bytes to be received. The load instruction may specify the barrier 45 address (e.g. as a shared memory offset).

> 
40 用于常规操作的同步手段 (means of synchronization)。在用于屏障 (barrier) 的编程模型中，源流式多处理器 (source SM) 针对所定义的字节数发出加载，并且每个接收流式多处理器 (receiving SM) 都在屏障 (barrier) 上等待接收到该数量的字节。该加载指令可指定屏障地址 (barrier 45 address)（例如作为共享内存偏移）。




Each data response updates the transactions that have occurred. The transaction counts are in bytes of data. The expected transactions or bytes are programmed into the barrier as well. The expected transactions can be pro- 0 grammed by the sender or the receiver and that can be done before, during, or after the data is returned. The barrier clears when all the data has been received and all the barrier ARRIVEs needed to program expected transactions count (in bytes) into the barrier have been completed. Any thread 55 waiting on the barrier can start using the data when its arrive count is met.

> 
每个数据响应 (data response) 会更新已发生的事务 (transactions)。事务计数 (transaction count) 以数据的字节 (bytes) 为单位。预期事务 (expected transactions) 或字节 (bytes) 也会被编程写入屏障 (barrier)。预期事务可由发送方 (sender) 或接收方 (receiver) 进行编 0 程，并且可以在数据返回之前、期间或之后完成。当所有数据均已被接收，并且将预期事务计数（以字节 (bytes) 计）编程写入屏障 (barrier) 所需的所有屏障到达 (barrier ARRIVE) 均已完成时，屏障 (barrier) 清除。任何在屏障 (barrier) 上等待的线程 (thread) 55 在其到达计数 (arrive count) 满足时即可开始使用数据。




The MEMBAR operation is used to ensure that the operations preceding the MEMBAR have already completed or that they are visible to all operations that follow the 60 MEMBAR.

> 
MEMBAR 操作 (MEMBAR operation) 用于确保在 MEMBAR 之前执行的操作已经完成，或者这些操作对紧随 60 MEMBAR 之后的所有操作可见。




Programmatic multicast loads are "asynchronous" operations. The MEMBAR.CTA or MEMBAR.GPU do not wait for completion of these operations. MEMBAR.ASYNC can be used explicitly, to ensure visibility of all operations to all 65 CGA threads. When a MEMBAR.ASYNC is generated the current operating phase flips and the next phase begins. If the MEMBAR waits for all Acks corresponding to current

> 
编程式多播加载 (programmatic multicast loads) 是“异步” (asynchronous) 操作。MEMBAR.CTA 或 MEMBAR.GPU 不会等待这些操作完成。可以显式使用 MEMBAR.ASYNC，以确保所有操作对所有 65 个协作组阵列 (cooperative group array, CGA) 线程的可见性 (visibility)。生成 MEMBAR.ASYNC 时，当前操作阶段 (operating phase) 翻转，下一阶段开始。如果 MEMBAR 等待与当前对应的所有确认 (ACK)




13 phase to be received and the MEMBER will not clear until such condition, the next phase is used to handle subsequent multicast operations. ACK counters are used to track outstanding operations before MEMBAR.ASYNC is cleared.

> 
第13阶段待接收，且在满足该条件之前MEMBER不会清除，下一阶段用于处理后续的多播 (multicast) 操作。ACK计数器用于追踪MEMBAR.ASYNC被清除之前的未完成操作。




Phases are used to issue new multicast operations while waiting for previous operations to complete.

> 
阶段 (phase) 用于在等待先前操作完成的同时发起新的多播 (multicast) 操作。




Example Multicast Packet Transport Hardware

> 
示例组播 (multicast) 分组 (packet) 传输硬件




FIG. 7 illustrates the system components shown in FIG. 2A in more detail, according to an embodiment. According to some embodiments, the LRC 704 corresponds to LRC 212, crossbar 706 corresponds crossbar 208-210, and GPC 708 corresponds to GPC 202. The GPU 700 includes two micro-GPUs 702. Each micro-GPU 702 includes a plurality of LRCs 704. Each LRC 704 communicates with one L2 slice (not shown).

> 
图7更详细地展示了根据一个实施例的图2A所示的系统组件。根据一些实施例，请求合并器 (LRC) 704对应于LRC 212，纵横开关 (crossbar) 706对应于纵横开关208-210，图形处理集群 (GPC) 708对应于GPC 202。GPU 700包括两个微型GPU 702。每个微型GPU 702包括多个LRC 704。每个LRC 704与一个L2切片（未示出）通信。




Eight slices are connected to each crossbar switch 706, which is a switch network from LRC, or more specifically 6 frame buffer partitions (FBPs) where each FBP has 8 slices with 2 ports per slice, to SMs. Crossbar switch 706 comprises six primary switches and six secondary switches. Each switch may be constructed as two separate switching networks by, for example, having one switching network for packets with an odd-numbered CPC ID, and a second switching network for packets with an even-numbered CPC ID. The switching network on which a packet from the LRC is to be sent is selected based on the CPC ID of that packet. The outputs of each of these can be multidropped to each of the arbiters on each Compute Processing Cluster (CPC).

> 
八个切片 (slice) 连接到每个交叉开关 (crossbar switch) 706，该交叉开关是从 LRC——或更具体地说是从 6 个帧缓冲分区 (frame buffer partition, FBP)，其中每个 FBP 具有 8 个切片 (slice) 且每个切片有 2 个端口——到 SM 的交换网络 (switch network)。交叉开关 706 包括六个主开关 (primary switch) 和六个辅助开关 (secondary switch)。每个开关可以例如通过设置一个用于具有奇数编号 CPC ID 的分组 (packet) 的交换网络和一个用于具有偶数编号 CPC ID 的分组 (packet) 的第二交换网络，来构造为两个独立的交换网络 (switching network)。来自 LRC 的分组 (packet) 要发送到哪个交换网络 (switching network)，基于该分组的 CPC ID 选择。这些交换网络中的每一个的输出均可多点投递 (multidrop) 到每个计算处理集群 (Compute Processing Cluster, CPC) 上的每个仲裁器 (arbiter)。




GPU 700 includes multiple GPC 708, with each GPC having multiple CPC 710 and each CPC having multiple 3 SMs 712. A CPC is a set of TPCs in the GPC that are optimized together in the physical design of the GPC. The 6 primary and 6 secondary switches from the LRC 704, each with 8 L2 slices coming in, feed into GPC. Each CPC includes two arbiters, each having 4 ports to yield 24 ports 3 of input to each GPC. The memory requests are handled in L2's new coalescing unit. Once a read/load is forwarded to the L2 itself, and the LRC is responsible for holding the list (e.g. in the form of a bitmask) of multicast destinations and auxiliary data (such as, e.g., ZFILL, destination offsets) 4 during the time that the L2 does the read, and then attaching the saved auxiliary data to the response produced by L2.

> 
图形处理器 (GPU) 700 包括多个通用处理集群 (GPC) 708，每个 GPC 具有多个计算处理集群 (CPC) 710，且每个 CPC 具有多个 3 个流式多处理器 (SM) 712。CPC 是 GPC 中的一组纹理处理集群 (TPC)，它们在 GPC 的物理设计 (physical design) 中被一起优化。来自 L2 请求合并器 (LRC) 704 的 6 个主交换机 (primary switch) 和 6 个辅交换机 (secondary switch)，每个具有 8 个输入的 L2 切片 (L2 slice)，馈入通用处理集群 (GPC)。每个计算处理集群 (CPC) 包括两个仲裁器 (arbiter)，每个仲裁器具有 4 个端口 (port)，从而为每个通用处理集群 (GPC) 产生 24 个端口 3 的输入。存储器请求 (memory request) 在 L2 的新合并单元 (coalescing unit) 中处理。一旦读取/加载 (read/load) 被转发至 L2 本身，并且 L2 请求合并器 (LRC) 负责在 L2 执行读取期间保存多播 (multicast) 目的地列表（例如以位掩码 (bitmask) 的形式）和辅助数据 (auxiliary data)（诸如，例如 ZFILL、目标偏移 (destination offsets)）4，然后将保存的辅助数据附加到由 L2 产生的响应 (response) 上。




An example multidrop is more clearly seen in FIG. 8. Any packet multidropped on connection 802 by crossbar 706 will be received by all GXC_CPCs, and the embodiments may rely on each GXC_CPCs to check if its cpc_id bit is set in the cpc_id_bitmask of the incoming packet. If the cpc_id bit is set, the GXC will forward the packet to it respective GNIC/GPCARB (GPC arbiter) 714 or else it will drop that packet. Packets from any of the ports (in this example, 24 ports) of the crossbar 706 is put on the single wire 802, with each packet having the ID of each CPC on which a destination SM resides. Before a packet is received in the GNIC 808, it is received at all GXC_CPC 806 in the GXC 804 receive the packet and each GXC_CPC checks the CPC ID of the packet and processes the packet only of the CPC ID of the packet and that of the CPC match. Only the packets that match the ID of the corresponding CPC will be forwarded to the GPCARB-EG 714 via interface 808.

> 
一个多点投递 (multidrop) 的示例在图8中更清楚可见。由交叉开关 (crossbar) 706 在连接 802 上进行多点投递的任何分组 (packet) 都将被所有 GXC_CPC 接收，并且各实施例可以依赖于每个 GXC_CPC 检查其 cpc_id 位是否在传入分组的 cpc_id_bitmask 中被置位。如果 cpc_id 位被置位，则 GXC 会将分组转发至其相应的 GNIC/GPCARB（GPC 仲裁器 (GPC arbiter)）714，否则将丢弃该分组。来自交叉开关 (crossbar) 706 的任意端口（在此示例中为 24 个端口）的分组都会被放到单根线路 802 上，每个分组具有其目的地流多处理器 (SM) 所驻留的每个 CPC 的 ID。在分组于 GNIC 808 中被接收之前，它会被 GXC 804 中的所有 GXC_CPC 806 接收，并且每个 GXC_CPC 检查该分组的 CPC ID，仅当该分组的 CPC ID 与其自身的 CPC 的 ID 匹配时才处理该分组。只有与相应 CPC 的 ID 匹配的分组才会经由接口 808 被转发至 GPCARB-EG 714。




When a packet arrives at the GPC 708 and is filtered to a target CPC 710, it arrives at one of two GPC arbiters 714 hosted on the CPC 710. Each arbiter 714 is capable of sending to any SM 712 on that CPC. The arbiter may implement a scheme to control the flow of responses to each SM on the same CPC.

> 
当分组 (packet) 到达 GPC 708 并被筛选到目标 CPC 710 时，它会到达该 CPC 710 上承载的两个 GPC 仲裁器 (arbiter) 714 之一。每个仲裁器 714 能够向该 CPC 上的任意 SM 712 发送。该仲裁器可实现一种方案，以控制发往同一 CPC 上每个 SM 的响应流。




FIG. 9A illustrates an example crossbar multidrop switch 900, such as, for example, crossbar switch 706 shown in

> 
图9A示出了一种示例性交叉开关多分支交换机 (crossbar multidrop switch) 900，例如交叉开关 (crossbar switch) 706，示于




14 FIG. 7, that will select the Odd/Even multidrop sub-network based on a relevant round-robin pointer and schedule the entire corresponding transaction on that given selected subnetwork.

> 
14 图7，其将基于相关的轮询指针选择奇数/偶数多播子网络 (Odd/Even multidrop sub-network)，并在该给定选定子网络上调度整个对应事务。




The crossbar switch 900 will only consume credits for ports to CPCs that have the destination SMs. Moreover, a multidrop packet will only be credited as a whole, as in if all its destinations have credits available. Even if one of the destinations does not have credits, the given packet will get stalled.

> 
交叉开关 (crossbar switch) 900 仅会为通往包含目标 SM 的 CPC 的端口消耗信用 (credit)。此外，多播丢弃 (multidrop) 数据包将仅作为一个整体来计入信用，即只有当其所有目的地都有可用信用时才会被计入。即使其中一个目的地没有信用，该给定数据包也会被阻塞。




After the multidrop subnetwork is selected, incoming packets from the L2 slice are held in an input queue 910 and the credit acquiring for transmission of that packet is performed. For multicast packets, the creditor 904 is configured to obtain credits for each destination of the multicast packet. The creditor 904 for example determines the number of CPCs to which the packet is to be multicast and, together with vc credit logic 912, obtains credits for each CPC to 20 which the packet is directed.

> 
在选择多点子网 (multidrop subnetwork) 之后，来自 L2切片 (L2 slice) 的输入分组被保持在输入队列 (input queue) 910 中，并执行用于传输该分组的信用获取 (credit acquiring)。对于组播分组 (multicast packets)，信用获取器 (creditor) 904 被配置为针对该组播分组的每个目的地获取信用。例如，信用获取器 904 确定该分组将被组播到的 CPC 数量，并与 vc信用逻辑 (vc credit logic) 912 一起，为分组所指向的每个 CPC 获取信用（20）。




The dispatcher 906 performs front fill, back fill, and according to an algorithm, such as NSLIP or wavefront alignment algorithm (WFA), for packets for which the credits have been acquired, and signals a grant or no grant. If a signal of grant of requested credit is received, the packet is transmitted through switch fabric 908 to the selected destination CPCs.

> 
调度器 (dispatcher) 906 执行前填充 (front fill)、后填充 (back fill)，并依据某种算法（例如 NSLIP 或波前对齐算法 (wavefront alignment algorithm, WFA)）对已获取信用额度 (credits) 的分组 (packets) 进行处理，并发出授权 (grant) 或不予授权 (no grant) 的信号。如果接收到关于所请求信用额度的授权信号，则该分组通过交换结构 (switch fabric) 908 传输至选定的目标 CPC。




FIG. 9B illustrates an example GPCARB multicast switch 920 according to some embodiments. A switch 920 may be included in each GPC arbiter 714 described in relation to FIG. 7 to receive a multi-dropped packet from the crossbar and to multicast it to the destination SMs residing in that CPC.

> 
图 9B 展示了根据一些实施例的一个示例性 GPCARB 组播交换机 (multicast switch) 920。开关 920 可包含在结合图 7 所描述的每个 GPC 仲裁器 (GPC arbiter) 714 中，以从交叉开关 (crossbar) 接收多点投递分组 (multi-dropped packet)，并将其组播至驻留在该 CPC 中的目标流式多处理器 (destination SM)。




Packets from the crossbar 706 arrive at the input of the switch 920 and are held in an input queue 922, and the credit acquiring occurs in creditor 924. As shown, within creditor 924, the credits for unicast and multicast are implemented separately. A multicast creditor 934 operates first followed by the unicast creditors. Since the multicast creditor 934 cannot obtain a credit unless all receivers have available credits, giving priority to the multicast creditor 934 may result in improved multicast packet throughput. A credit manager 932 may be configured to prioritize the multicast 5 creditor 934 over the unicast creditors in allocating credits to unicast and multicast. The multicast creditor 934 obtains credits sources for each destination SM before the packet is sent.

> 
来自交叉开关 (crossbar) 706 的分组 (packet) 到达交换机 (switch) 920 的输入端，并被保存在输入队列 (input queue) 922 中，而信用 (credit) 获取在信用获取器 (creditor) 924 中进行。如图所示，在信用获取器 924 内，单播 (unicast) 和组播 (multicast) 的信用分别实现。组播信用获取器 (multicast creditor) 934 先工作，随后是单播信用获取器 (unicast creditors)。由于组播信用获取器 934 只有在所有接收方 (receiver) 均有可用信用时才能获取信用，因此给予组播信用获取器 934 优先权可提高组播分组 (multicast packet) 的吞吐量 (throughput)。信用管理器 (credit manager) 932 可被配置为在向单播和组播分配信用时，使组播信用获取器 934 优先于单播信用获取器。组播信用获取器 934 在发送分组之前为每个目的流式多处理器 (SM) 获取信用源 (credit sources)。




After the credits are obtained, the dispatcher 926 allocates 50 non-conflicting sources using a cascaded least recently used arbiter or another scheduling technique. In some embodiments, starvation avoidance mechanisms may be implemented to enforce bandwidth/transaction fairness.

> 
在获得信用之后，调度器926使用级联最近最少使用仲裁器或其他调度技术来分配50个互不冲突的源。在一些实施例中，可以实施饥饿避免机制以强制执行带宽/事务公平性。




The GPC arbiter switch may include separate threads for 55 multicast packets. For example, one thread may be included per source virtual channel. When crediting, a multicast packet would only get credited if all its destinations have credits available.

> 
GPC 仲裁器交换机 (GPC arbiter switch) 可包含用于 55 个多播分组 (multicast packet) 的独立线程 (thread)。例如，每个源虚拟通道 (source virtual channel) 可包含一个线程。在进行信用授予 (crediting) 时，仅当一个多播分组的所有目的端都有可用信用 (credit) 时，该多播分组才会获得信用。




Multicast arbitration may take place in the prefill stage. A 60 technique such as a least recently used (LRU) fixed priority multicast arbitration may be utilized. After multicast packets are included in a frame, the left-over holes may be filled with unicast requests in the frontfill and the backfill stages. These multicast packets would be sent until the conflict resolution 65 arbiter after the GPC arbiter de-multiplexer, at which point it would be converted into unicast packets before they are received by the destined SMs.

> 
多播仲裁 (multicast arbitration) 可在预填充阶段 (prefill stage) 进行。可采用一种60技术，诸如最近最少使用 (least recently used, LRU) 固定优先级多播仲裁 (fixed priority multicast arbitration)。在多播分组 (multicast packets) 被包含到帧 (frame) 中之后，遗留空洞 (holes) 可在前填充 (frontfill) 和后填充 (backfill) 阶段用单播请求 (unicast requests) 填充。这些多播分组将被发送，直到位于GPC仲裁器解复用器 (GPC arbiter de-multiplexer) 之后的冲突解决65仲裁器 (conflict resolution 65 arbiter)，此时它们会在被目标SM (streaming multiprocessor, SM) 接收之前被转换为单播分组 (unicast packets)。




15

## Example GPU Architecture

An example illustrative architecture in which the programmatic multicast disclosed in this application is incorporated will now be described. The following information is set forth for illustrative purposes and should not be construed as limiting in any manner. Any of the following features may be optionally incorporated with or without the exclusion of other features described.

> 
现在将描述一个示例性说明性架构，其中结合了本申请所公开的程序化多播 (programmatic multicast)。以下信息仅为说明目的而提供，不应以任何方式被解释为限制性的。以下任何特征均可可选地结合使用，无论是否排除所描述的其他特征。




FIG. 10 illustrates a parallel processing unit (PPU) 1000, in accordance with an embodiment. In an embodiment, the PPU 1000 is a multi-threaded processor that is implemented on one or more integrated circuit devices. The PPU 1000 is a latency hiding architecture designed to process many threads in parallel. A thread (e.g., a thread of execution) is an instantiation of a set of instructions configured to be executed by the PPU 1000. In an embodiment, the PPU 1000 is a graphics processing unit (GPU) configured to implement a graphics rendering pipeline for processing three-dimensional (3D) graphics data in order to generate two-dimensional (2D) image data for display on a display device such as a liquid crystal display (LCD) device. In other embodiments, the PPU 1000 may be utilized for performing general-purpose computations. In some other embodiments, PPU 100 configured to implement large neural networks in deep learning applications or other high performance computing applications.

> 
图 10 示出了根据一个实施例的并行处理单元 (parallel processing unit, PPU) 1000。在一个实施例中，PPU 1000 是在一个或多个集成电路器件 (integrated circuit device) 上实现的多线程处理器 (multi-threaded processor)。PPU 1000 是一种延迟隐藏架构 (latency hiding architecture)，被设计为并行处理大量线程 (thread)。线程（例如执行线程 (thread of execution)）是被配置为由 PPU 1000 执行的一组指令的实例化 (instantiation)。在一个实施例中，PPU 1000 是图形处理单元 (graphics processing unit, GPU)，被配置为实现图形渲染管线 (graphics rendering pipeline)，以处理三维 (3D) 图形数据，从而生成二维 (2D) 图像数据，用于在诸如液晶显示器 (LCD) 器件之类的显示设备上进行显示。在其他实施例中，PPU 1000 可用于执行通用计算 (general-purpose computation)。在另一些实施例中，PPU 100 被配置为实现深度学习 (deep learning) 应用或其他高性能计算 (high performance computing, HPC) 应用中的大型神经网络 (neural network)。




One or more PPUs 1000 may be configured to accelerate thousands of High Performance Computing (HPC), data center, and machine learning applications. The PPU 1000 may be configured to accelerate numerous deep learning systems and applications including autonomous vehicle platforms, deep learning, high-accuracy speech, image, and text recognition systems, intelligent video analytics, molecular simulations, drug discovery, disease diagnosis, weather forecasting, big data analytics, astronomy, molecular dynamics simulation, financial modeling, robotics, factory automation, real-time language translation, online search optimizations, and personalized user recommendations, and the like.

> 
一个或多个并行处理单元 (PPU) 1000可被配置为加速数千种高性能计算 (HPC)、数据中心和机器学习应用。PPU 1000可被配置为加速众多深度学习系统和应用，包括自动驾驶车辆平台、深度学习、高精度语音、图像和文本识别系统、智能视频分析、分子模拟、药物发现、疾病诊断、天气预报、大数据分析、天文学、分子动力学模拟、金融建模、机器人技术、工厂自动化、实时语言翻译、在线搜索优化和个性化用户推荐等等。




As shown in FIG. 10, the PPU 1000 includes an Input/ Output (I/O) unit 1005, a front end unit 1015, a scheduler unit 1020, a work distribution unit 1025, a hub 1030, a crossbar (Xbar) 1070, one or more general processing clusters (GPCs) 1050, and one or more partition units 1080. An LRC 1080, such as, for example, described above in relation to FIGS. 2 and 2A, may be located between crossbar 1070 and the MPU 1080, and may be configured to support the multicast described above. The PPU 1000 may be connected to a host processor or other PPUs 1000 via one or more high-speed NVLink 1010 interconnect. The PPU 1000 may be connected to a host processor or other peripheral devices via an interconnect 1002. The PPU 1000 may also be connected to a memory comprising a number of memory devices 1004. In an embodiment, the memory 1004 may comprise a number of dynamic random access memory (DRAM) devices. The DRAM devices may be configured as a high-bandwidth memory (HBM) subsystem, with multiple DRAM dies stacked within each device.

> 
如图10所示，PPU 1000包括输入/输出(I/O)单元1005、前端单元1015、调度器单元1020、工作分配单元1025、集线器1030、交叉开关(Xbar)1070、一个或多个通用处理集群(GPC)1050以及一个或多个分区单元1080。LRC 1080(例如上文结合图2和图2A所描述的那样)可以位于交叉开关1070与MPU 1080之间，并且可以被配置为支持上文所述的多播。PPU 1000可以经由一个或多个高速NVLink 1010互连连接到主机处理器或其他PPU 1000。PPU 1000可以经由互连1002连接到主机处理器或其他外围设备。PPU 1000还可以连接到包括多个存储器设备1004的存储器。在一个实施例中，存储器1004可以包括多个动态随机存取存储器(DRAM)设备。这些DRAM设备可以被配置为高带宽存储器(HBM)子系统，其中多个DRAM裸片堆叠在每个设备内。




The NVLink 1010 interconnect enables systems to scale and include one or more PPUs 1000 combined with one or more CPUs, supports cache coherence between the PPUs 1000 and CPUs, and CPU mastering. Data and/or commands may be transmitted by the NVLink 1010 through the hub 1030 to/from other units of the PPU 1000 such as one or more copy engines, a video encoder, a video decoder, a

> 
NVLink 1010 互连 (interconnect) 使系统能够扩展规模，并包括一个或多个与一个或多个中央处理器 (CPU) 结合的并行处理单元 (PPU) 1000，支持 PPU 1000 与 CPU 之间的缓存一致性 (cache coherence)，以及 CPU 主控 (CPU mastering)。数据和/或命令可由 NVLink 1010 通过集线器 (hub) 1030 向/从 PPU 1000 的其他单元传输，所述其他单元诸如一个或多个复制引擎 (copy engine)、一个视频编码器 (video encoder)、一个视频解码器 (video decoder)、一个




US 12,020,035 B2

16 power management unit, etc. (not explicitly shown). The NVLink 1010 is described in more detail in conjunction with FIG. 13A and FIG. 13B.

> 
16 电源管理单元 (power management unit) 等（未明确示出）。NVLink 1010 结合图13A和图13B进行更详细的描述。




The I/O unit 1005 is configured to transmit and receive 5 communications (e.g., commands, data, etc.) from a host processor (not shown) over the interconnect 1002. The I/O unit 1005 may communicate with the host processor directly via the interconnect 1002 or through one or more intermediate devices such as a memory bridge. In an embodiment, 10 the I/O unit 1005 may communicate with one or more other processors, such as one or more of the PPUs 1000 via the interconnect 1002. In an embodiment, the I/O unit 1005 implements a Peripheral Component Interconnect Express (PCIe) interface for communications over a PCIe bus and 15 the interconnect 1002 is a PCIe bus. In alternative embodiments, the I/O unit 1005 may implement other types of well-known interfaces for communicating with external devices.

> 
输入/输出单元 (I/O unit) 1005被配置为通过互连 (interconnect) 1002与主机处理器 (host processor)（未示出）发送和接收5条通信（例如命令、数据等）。输入/输出单元 1005可以经由互连 1002直接与主机处理器通信，或通过一个或多个中间设备（例如内存桥 (memory bridge)）通信。在一个实施例中，10 输入/输出单元 1005可以经由互连 1002与一个或多个其他处理器（例如一个或多个并行处理单元 (PPU) 1000）通信。在一个实施例中，输入/输出单元 1005实现用于通过PCIe总线进行通信的外围组件互连高速 (Peripheral Component Interconnect Express, PCIe) 接口，并且15互连 1002是PCIe总线。在替代实施例中，输入/输出单元 1005可以实现其他类型的公知接口以与外部设备通信。




The I/O unit 1005 decodes packets received via the 20 interconnect 1002. In an embodiment, the packets represent commands configured to cause the PPU 1000 to perform various operations. The I/O unit 1005 transmits the decoded commands to various other units of the PPU 1000 as the commands may specify. For example, some commands may 25 be transmitted to the front end unit 1015. Other commands may be transmitted to the hub 1030 or other units of the PPU 1000 such as one or more copy engines, a video encoder, a video decoder, a power management unit, etc. (not explicitly shown). In other words, the I/O unit 1005 is configured to route communications between and among the various logical units of the PPU 1000.

> 
输入/输出单元 (I/O unit) 1005 解码经由 20 互连 (interconnect) 1002 接收到的分组 (packet)。在一个实施例中，这些分组表示被配置为使 PPU 1000 执行各种操作的命令 (command)。输入/输出单元 1005 按照命令可能指定的方式，将解码后的命令传输到 PPU 1000 的各种其他单元。例如，一些命令可能 25 被传输到前端单元 (front end unit) 1015。其他命令可能被传输到枢纽 (hub) 1030 或 PPU 1000 的其他单元，例如一个或多个复制引擎 (copy engine)、视频编码器 (video encoder)、视频解码器 (video decoder)、电源管理单元 (power management unit) 等（未明确示出）。换言之，输入/输出单元 1005 被配置为在 PPU 1000 的各种逻辑单元 (logical unit) 之间及之中路由通信。




In an embodiment, a program executed by the host processor encodes a command stream in a buffer that provides workloads to the PPU 1000 for processing. A workload 35 may comprise several instructions and data to be processed by those instructions. The buffer is a region in a memory that is accessible (e.g., read/write) by both the host processor and the PPU 1000. For example, the I/O unit 1005 may be configured to access the buffer in a system memory con- ) nected to the interconnect 1002 via memory requests transmitted over the interconnect 1002. In an embodiment, the host processor writes the command stream to the buffer and then transmits a pointer to the start of the command stream to the PPU 1000. The front end unit 1015 receives pointers 45 to one or more command streams. The front end unit 1015 manages the one or more streams, reading commands from the streams and forwarding commands to the various units of the PPU 1000.

> 
在一个实施方式中，由主机处理器 (host processor) 执行的程序 (program) 将命令流 (command stream) 编码到缓冲区 (buffer) 中，该缓冲区向 PPU 1000 提供工作负载 (workload) 以供处理。工作负载 35 可包括若干指令 (instructions) 和数据 (data)，以供这些指令处理。该缓冲区是存储器 (memory) 中的一个区域，主机处理器和 PPU 1000 均可访问（例如读/写）该区域。例如，I/O 单元 (I/O unit) 1005 可被配置为通过经互连 (interconnect) 1002 传输的存储器请求 (memory requests)，访问连接到互连 1002 的系统存储器 (system memory) 中的缓冲区。在一个实施方式中，主机处理器将命令流写入缓冲区，然后将指向命令流起始处的指针 (pointer) 传输给 PPU 1000。前端单元 (front end unit) 1015 接收指向一个或多个命令流的指针 45。前端单元 1015 管理这一个或多个流，从流中读取命令 (commands)，并将命令转发给 PPU 1000 的各个单元 (units)。




The front end unit 1015 is coupled to a scheduler unit 50 1020 that configures the various GPCs 1050 to process tasks defined by the one or more streams. The scheduler unit 1020 is configured to track state information related to the various tasks managed by the scheduler unit 1020. The state may indicate which GPC 1050 a task is assigned to, whether the 55 task is active or inactive, a priority level associated with the task, and so forth. The scheduler unit 1020 manages the execution of a plurality of tasks on the one or more GPCs 1050.

> 
前端单元 (front end unit) 1015 耦合到调度器单元 (scheduler unit) 50 1020，该调度器单元配置各个 GPC 1050 以处理由一个或多个流 (stream) 定义的任务。调度器单元 1020 被配置为跟踪与调度器单元 1020 所管理的各种任务相关的状态信息。该状态可以指示任务被分配到哪个 GPC 1050、该 55 任务是活动的还是非活动的、与该任务相关联的优先级 (priority level)，等等。调度器单元 1020 管理一个或多个 GPC 1050 上多个任务的执行。




The scheduler unit 1020 is coupled to a work distribution 60 unit 1025 that is configured to dispatch tasks for execution on the GPCs 1050. The work distribution unit 1025 may track a number of scheduled tasks received from the scheduler unit 1020. In an embodiment, the work distribution unit 1025 manages a pending task pool and an active task pool 65 for each of the GPCs 1050. The pending task pool may comprise a number of slots (e.g., 32 slots) that contain tasks assigned to be processed by a particular GPC 1050. The

> 
调度器单元 (scheduler unit) 1020 耦合到工作分配 60 单元 (work distribution unit) 1025，该工作分配单元被配置为分派任务以在通用处理集群 (GPC) 1050 上执行。工作分配单元 1025 可跟踪从调度器单元 1020 接收的多个已调度任务。在一个实施例中，工作分配单元 1025 为每个通用处理集群 (GPC) 1050 管理待处理任务池 (pending task pool) 和活动任务池 (active task pool) 65。待处理任务池可包括多个槽位 (slots)（例如 32 个槽位），这些槽位包含被分配由特定通用处理集群 (GPC) 1050 处理的任务。该




17 active task pool may comprise a number of slots (e.g., 4 slots) for tasks that are actively being processed by the GPCs 1050. As a GPC 1050 finishes the execution of a task, that task is evicted from the active task pool for the GPC 1050 and one of the other tasks from the pending task pool is selected and scheduled for execution on the GPC 1050. If an active task has been idle on the GPC 1050, such as while waiting for a data dependency to be resolved, then the active task may be evicted from the GPC 1050 and returned to the pending task pool while another task in the pending task pool is selected and scheduled for execution on the GPC 1050.

> 
17 活动任务池 (active task pool) 可以包括若干槽位 (slots)（例如，4 个槽位），用于由通用处理集群 (GPC) 1050 正在处理的任务。当 GPC 1050 完成一个任务的执行时，该任务会从 GPC 1050 的活动任务池中被逐出，并且待处理任务池 (pending task pool) 中的其他任务之一被选择并调度到 GPC 1050 上执行。如果一个活动任务在 GPC 1050 上已处于空闲状态，例如在等待数据依赖 (data dependency) 得到解决时，那么该活动任务可以从 GPC 1050 中被逐出并返回到待处理任务池，同时待处理任务池中的另一个任务被选择并调度到 GPC 1050 上执行。




The work distribution unit 1025 communicates with the one or more GPCs 1050 via XBar 1070. The XBar 1070 is an interconnect network that couples many of the units of the PPU 1000 to other units of the PPU 1000. For example, the XBar 1070 may be configured to couple the work distribution unit 1025 to a particular GPC 1050. Although not shown explicitly, one or more other units of the PPU 1000 may also be connected to the XBar 1070 via the hub 1030.

> 
工作分配单元1025通过交叉开关1070与一个或多个GPC 1050进行通信。交叉开关1070是一种互连网络，其将PPU 1000的许多单元耦合至PPU 1000的其他单元。例如，交叉开关1070可被配置为将工作分配单元1025耦合至特定的GPC 1050。尽管未明确示出，但PPU 1000的一个或多个其他单元也可经由集线器1030连接至交叉开关1070。




The tasks are managed by the scheduler unit 1020 and dispatched to a GPC 1050 by the work distribution unit 1025. The GPC 1050 is configured to process the task and generate results. The results may be consumed by other tasks within the GPC 1050, routed to a different GPC 1050 via the XBar 1070, or stored in the memory 1004. The results can be written to the memory 1004 via the partition units 1080 , which implement a memory interface for reading and writing data to/from the memory 1004. The results can be transmitted to another PPU 1004 or CPU via the NVLink 1010. In an embodiment, the PPU 1000 includes a number U of partition units 1080 that is equal to the number of separate and distinct memory devices 1004 coupled to the PPU 1000. A partition unit 1080 will be described in more detail below in conjunction with FIG. 11B.

> 
这些任务由调度器单元 (scheduler unit) 1020 管理，并由工作分配单元 (work distribution unit) 1025 分发至 GPC 1050。GPC 1050 被配置为处理该任务并生成结果。这些结果可由 GPC 1050 内的其他任务消费，经由 XBar 1070 路由至不同的 GPC 1050，或存储于存储器 (memory) 1004 中。结果可通过分区单元 (partition unit) 1080 写入存储器 1004，这些分区单元实现了用于向存储器 1004 读写数据的存储器接口 (memory interface)。结果可经由 NVLink 1010 传输至另一 PPU 1004 或 CPU。在一个实施例中，PPU 1000 包含数量为 U 的分区单元 1080，该数量等于耦合至 PPU 1000 的独立且各异的存储器设备 1004 的数量。分区单元 1080 将在下文结合图 11B 进行更详细的描述。




In an embodiment, a host processor executes a driver kernel that implements an application programming interface (API) that enables one or more applications executing on the host processor to schedule operations for execution on the PPU 1000. In an embodiment, multiple compute applications are simultaneously executed by the PPU 1000 and the PPU 1000 provides isolation, quality of service (QoS), and independent address spaces for the multiple compute applications. An application may generate instructions (e.g., API calls) that cause the driver kernel to generate one or more tasks for execution by the PPU 1000. The driver kernel outputs tasks to one or more streams being processed by the PPU 1000. Each task may comprise one or more groups of related threads, referred to herein as a warp. In an embodiment, a warp comprises 32 related threads that may be executed in parallel. Cooperating threads may refer to a plurality of threads including instructions to perform the task and that may exchange data through shared memory. Threads, cooperating threads and a hierarchical grouping of threads such as cooperating thread arrays (CTA) and cooperating group arrays (CGA) according to some embodiments are described in more detail in U.S. application Ser. No. 17/691,621, the entire content of which is hereby incorporated by reference in its entirety.

> 
在一个实施例中，主机处理器 (host processor) 执行驱动程序内核 (driver kernel)，该内核实现应用程序编程接口 (application programming interface, API)，使得在主机处理器上执行的一个或多个应用程序能够调度操作以在 PPU 1000 上执行。在一个实施例中，多个计算应用程序 (compute application) 由 PPU 1000 同时执行，并且 PPU 1000 为多个计算应用程序提供隔离 (isolation)、服务质量 (quality of service, QoS) 和独立地址空间 (independent address space)。应用程序可生成指令 (instruction)（例如 API 调用 (API call)），促使驱动程序内核生成一个或多个任务 (task) 以供 PPU 1000 执行。驱动程序内核将任务输出到一个或多个由 PPU 1000 处理的流 (stream)。每个任务可包括一个或多个相关线程 (thread) 组，本文称为线程束 (warp)。在一个实施例中，线程束包括 32 个可并行执行的相关线程。协作线程 (cooperating thread) 可以指多个线程，这些线程包括用于执行任务的指令，并可通过共享内存 (shared memory) 交换数据。根据一些实施例的线程、协作线程以及线程的分层分组 (hierarchical grouping)（例如协作线程阵列 (cooperating thread array, CTA) 和协作组阵列 (cooperating group array, CGA)）在美国申请序列号 17/691,621 (U.S. application Ser. No. 17/691,621) 中有更详细的描述，其全部内容通过引用整体并入本文。




FIG. 11A illustrates a GPC 1050 of the PPU 1000 of FIG. 10, in accordance with an embodiment. As shown in FIG. 11A, each GPC 1050 includes a number of hardware units for processing tasks. In an embodiment, each GPC 1050 includes a pipeline manager 1110, a pre-raster operations unit (PROP) 1115, a raster engine 1125, a work distribution crossbar (WDX) 1180, a memory management unit (MMU) 1190, and one or more Data Processing Clusters (DPCs)

> 
图11A示出了根据一个实施例的图10的PPU 1000的GPC 1050。如图11A所示，每个GPC 1050包括多个用于处理任务的硬件单元。在一个实施例中，每个GPC 1050包括流水线管理器(pipeline manager)1110、预光栅操作单元(pre-raster operations unit，PROP)1115、光栅引擎(raster engine)1125、工作分配交叉开关(work distribution crossbar，WDX)1180、内存管理单元(memory management unit，MMU)1190，以及一个或多个数据处理集群(Data Processing Cluster，DPC)




US 12,020,035 B2

18 1120. It will be appreciated that the GPC 1050 of FIG. 11A may include other hardware units in lieu of or in addition to the units shown in FIG. 11A.

> 
18 1120。应当理解的是，图11A的通用处理集群 (GPC) 1050可以包括其他硬件单元以代替图11A中所示的单元，或者除图11A中所示的单元之外还包括其他硬件单元。




In an embodiment, the operation of the GPC 1050 is controlled by the pipeline manager 1110. The pipeline manager 1110 manages the configuration of the one or more DPCs 1120 for processing tasks allocated to the GPC 1050. In an embodiment, the pipeline manager 1110 may configure at least one of the one or more DPCs 1120 to implement at 10 least a portion of a graphics rendering pipeline, a neural network, and/or a compute pipeline. For example, with respect to a graphics rendering pipeline, a DPC 1120 may be configured to execute a vertex shader program on the programmable streaming multiprocessor (SM) 1140. The 15 pipeline manager 1110 may also be configured to route packets received from the work distribution unit 1025 to the appropriate logical units within the GPC 1050. For example, some packets may be routed to fixed function hardware units in the PROP 1115 and/or raster engine 1125 while other 20 packets may be routed to the DPCs 1120 for processing by the primitive engine 1135 or the SM 1140.

> 
在一个实施例中，通用处理集群 (GPC) 1050 的操作由流水线管理器 (pipeline manager) 1110 控制。流水线管理器 (pipeline manager) 1110 管理一个或多个数据处理集群 (DPC) 1120 的配置，以处理分配给通用处理集群 (GPC) 1050 的任务。在一个实施例中，流水线管理器 (pipeline manager) 1110 可以配置一个或多个数据处理集群 (DPC) 1120 中的至少一个，以实现至少 10 一部分图形渲染流水线 (graphics rendering pipeline)、神经网络 (neural network) 和/或计算流水线 (compute pipeline)。例如，关于图形渲染流水线 (graphics rendering pipeline)，数据处理集群 (DPC) 1120 可以被配置为在可编程流式多处理器 (streaming multiprocessor, SM) 1140 上执行顶点着色器程序 (vertex shader program)。该 15 流水线管理器 (pipeline manager) 1110 还可以被配置为将从工作分配单元 (work distribution unit) 1025 接收到的分组 (packet) 路由到通用处理集群 (GPC) 1050 内的适当逻辑单元 (logical units)。例如，一些分组 (packet) 可以被路由到 PROP 1115 和/或光栅引擎 (raster engine) 1125 中的固定功能硬件单元 (fixed function hardware units)，而其他 20 分组 (packet) 可以被路由到数据处理集群 (DPC) 1120，以由图元引擎 (primitive engine) 1135 或流式多处理器 (SM) 1140 处理。




The PROP unit 1115 is configured to route data generated by the raster engine 1125 and the DPCs 1120 to a Raster Operations (ROP) unit, described in more detail in conjunc- 25 tion with FIG. 11B. The PROP unit 1115 may also be configured to perform optimizations for color blending, organize pixel data, perform address translations, and the like.

> 
PROP单元1115被配置为将由光栅引擎1125和DPC 1120生成的数据路由至光栅操作(ROP)单元，该单元将结合图11B进行更详细的描述。PROP单元1115还可被配置为执行颜色混合优化、组织像素数据、执行地址转换等操作。




Each DPC 1120 included in the GPC 1050 includes an 30 M-Pipe Controller (MPC) 1130, a primitive engine 1135, and one or more SMs 1140. The MPC 1130 controls the operation of the DPC 1120, routing packets received from the pipeline manager 1110 to the appropriate units in the DPC 1120. For example, packets associated with a vertex 35 may be routed to the primitive engine 1135 , which is configured to fetch vertex attributes associated with the vertex from the memory 1004. In contrast, packets associated with a shader program may be transmitted to the SM 1140.

> 
包含在通用处理集群 (general processing cluster, GPC) 1050 中的每个 DPC 1120 包括一个 30 M-Pipe 控制器 (M-Pipe Controller, MPC) 1130、一个图元引擎 (primitive engine) 1135 以及一个或多个流式多处理器 (streaming multiprocessor, SM) 1140。MPC 1130 控制 DPC 1120 的操作，将从管线管理器 (pipeline manager) 1110 接收到的分组 (packet) 路由到 DPC 1120 中的适当单元。例如，与顶点 (vertex) 35 相关联的分组可以被路由到图元引擎 1135，该图元引擎被配置为从存储器 (memory) 1004 获取与该顶点相关联的顶点属性 (vertex attributes)。相反，与着色器程序 (shader program) 相关联的分组可以被传输到 SM 1140。




The SM 1140 comprises a programmable streaming processor that is configured to process tasks represented by a number of threads. Each SM 1140 is multi-threaded and configured to execute a plurality of threads (e.g., 32 threads) from a particular group of threads concurrently. In an embodiment, the SM 1140 implements a SIMD (Single-Instruction, Multiple-Data) architecture where each thread in a group of threads (e.g., a warp) is configured to process a different set of data based on the same set of instructions. All threads in the group of threads execute the same instruc- 50 tions. In another embodiment, the SM 1140 implements a SIMT (Single-Instruction, Multiple Thread) architecture where each thread in a group of threads is configured to process a different set of data based on the same set of instructions, but where individual threads in the group of 55 threads are allowed to diverge during execution. In an embodiment, a program counter, call stack, and execution state is maintained for each warp, enabling concurrency between warps and serial execution within warps when threads within the warp diverge. In another embodiment, a 50 program counter, call stack, and execution state is maintained for each individual thread, enabling equal concurrency between all threads, within and between warps. When execution state is maintained for each individual thread, threads executing the same instructions may be converged 65 and executed in parallel for maximum efficiency. The SM 1140 is described in more detail below in conjunction with FIG. 12A.

> 
SM 1140包括可编程流式处理器，该可编程流式处理器被配置为处理由多个线程表示的任务。每个SM 1140是多线程的，并被配置为并发执行来自特定线程组的多个线程(例如，32个线程)。在一个实施例中，SM 1140实现SIMD(单指令多数据)架构，其中线程组(例如，warp)中的每个线程被配置为基于同一组指令处理不同的数据集。线程组中的所有线程执行相同的指令。在另一个实施例中，SM 1140实现SIMT(单指令多线程)架构，其中线程组中的每个线程被配置为基于同一组指令处理不同的数据集，但是线程组中的各个线程在执行期间被允许发散。在一个实施例中，为每个warp维护程序计数器、调用栈和执行状态，从而当warp内的线程发散时，实现warp之间的并发和warp内的串行执行。在另一个实施例中，为每个单独的线程维护程序计数器、调用栈和执行状态，从而实现所有线程之间以及warp内部和warp之间的同等并发。当为每个单独的线程维护执行状态时，执行相同指令的线程可以被汇聚并并行执行以实现最大效率。下面结合图12A更详细地描述SM 1140。




19

The MMU 1190 provides an interface between the GPC 1050 and the partition unit 1080. The MMU 1190 may provide translation of virtual addresses into physical addresses, memory protection, and arbitration of memory requests. In an embodiment, the MMU 1190 provides one or more translation lookaside buffers (TLBs) for performing translation of virtual addresses into physical addresses in the memory 1004.

> 
MMU 1190 提供 GPC 1050 与分区单元 1080 之间的接口。MMU 1190 可以提供虚拟地址到物理地址的转换、内存保护以及内存请求的仲裁。在一个实施例中，MMU 1190 提供一个或多个转译后备缓冲区 (TLB)，用于执行存储器 1004 中虚拟地址到物理地址的转换。




FIG. 11B illustrates a memory partition unit 1080 of the PPU 1000 of FIG. 10 in accordance with an embodiment. As shown in FIG. 11B, the memory partition unit 1080 includes a Raster Operations (ROP) unit 1150, a level two (L2) cache 1160, and a memory interface 1170. The memory interface 1170 is coupled to the memory 1004. Memory interface 1170 may implement 32, 64, 128, 1024-bit data buses, or the like, for high-speed data transfer. In an embodiment, the PPU 1000 incorporates U memory interfaces 1170, one memory interface 1170 per pair of partition units 1080 , where each pair of partition units 1080 is connected to a corresponding memory device 1004. For example, PPU 1000 may be connected to up to Y memory devices 1004, such as high bandwidth memory stacks or graphics double-data-rate, version 5, synchronous dynamic random access memory, or other types of persistent storage.

> 
图11B示出了根据一个实施例的图10的PPU 1000的存储器分区单元 (memory partition unit) 1080。如图11B所示，存储器分区单元 1080包括光栅操作 (Raster Operations, ROP) 单元 1150、二级 (level two, L2) 缓存 (cache) 1160和存储器接口 (memory interface) 1170。存储器接口 1170耦合到存储器 (memory) 1004。存储器接口 1170可实现32、64、128、1024位数据总线 (data buses) 等，用于高速数据传输 (high-speed data transfer)。在一个实施例中，PPU 1000包含U个存储器接口 (memory interfaces) 1170，每对分区单元 (partition units) 1080对应一个存储器接口 1170，其中每对分区单元 1080连接到对应的存储器设备 (memory device) 1004。例如，PPU 1000可连接到最多Y个存储器设备 1004，诸如高带宽存储器堆栈 (high bandwidth memory stacks) 或图形双倍数据速率第5版同步动态随机存取存储器 (graphics double-data-rate, version 5, synchronous dynamic random access memory)，或其他类型的持久存储 (persistent storage)。




In an embodiment, the memory interface 1170 implements an HBM2 memory interface and Y equals half U. In an embodiment, the HBM2 memory stacks are located on the same physical package as the PPU 1000, providing substantial power and area savings compared with conventional GDDR5 SDRAM systems. In an embodiment, each HBM2 stack includes four memory dies and Y equals 4, with HBM2 stack including two 128-bit channels per die for a total of 8 channels and a data bus width of 1024 bits.

> 
在一个实施例中，存储器接口 (memory interface) 1170 实现 HBM2 存储器接口 (HBM2 memory interface)，并且 Y 等于 U 的一半。在一个实施例中，HBM2 存储器堆叠 (memory stacks) 位于与 PPU 1000 相同的物理封装 (physical package) 上，与传统 GDDR5 SDRAM 系统相比，显著节省了功耗和面积。在一个实施例中，每个 HBM2 堆叠包括四个存储器裸片 (memory dies)，并且 Y 等于 4，其中 HBM2 堆叠每个裸片包括两个 128 位通道 (channels)，总共 8 个通道，数据总线宽度 (data bus width) 为 1024 位。




In an embodiment, the memory 1004 supports Single-Error Correcting Double-Error Detecting (SECDED) Error Correction Code (ECC) to protect data. ECC provides higher reliability for compute applications that are sensitive to data corruption. Reliability is especially important in large-scale cluster computing environments where PPUs 1000 process very large datasets and/or run applications for extended periods.

> 
在一个实施例中，存储器1004支持单错纠正双错检测(SECDED)纠错码(ECC)以保护数据。ECC为对数据损坏敏感的计算应用提供更高的可靠性。在大规模集群计算环境中，可靠性尤为重要，其中PPU 1000处理非常大的数据集和/或长时间运行应用程序。




In an embodiment, the PPU 1000 implements a multilevel memory hierarchy. In an embodiment, the memory partition unit 1080 supports a unified memory to provide a single unified virtual address space for CPU and PPU 300 memory, enabling data sharing between virtual memory systems. In an embodiment the frequency of accesses by a PPU 1000 to memory located on other processors is traced to ensure that memory pages are moved to the physical memory of the PPU 1000 that is accessing the pages more frequently. In an embodiment, the NVLink 1010 supports address translation services allowing the PPU 1000 to directly access a CPU's page tables and providing full access to CPU memory by the PPU 1000.

> 
在一个实施例中，PPU 1000实现多级内存层次结构 (multilevel memory hierarchy)。在一个实施例中，内存分区单元 (memory partition unit) 1080支持统一内存 (unified memory)，为CPU和PPU 300的内存提供单一的统一虚拟地址空间 (virtual address space)，从而使虚拟内存系统 (virtual memory systems) 之间能够共享数据。在一个实施例中，PPU 1000访问位于其他处理器上的内存的频率被追踪，以确保将内存页移动到更频繁访问这些页的PPU 1000的物理内存 (physical memory) 中。在一个实施例中，NVLink 1010支持地址转换服务 (address translation services)，允许PPU 1000直接访问CPU的页表 (page tables)，并由PPU 1000提供对CPU内存的完全访问。




In an embodiment, copy engines transfer data between multiple PPUs 1000 or between PPUs 1000 and CPUs. The copy engines can generate page faults for addresses that are not mapped into the page tables. The memory partition unit 1080 can then service the page faults, mapping the addresses into the page table, after which the copy engine can perform the transfer. In a conventional system, memory is pinned (e.g., non-pageable) for multiple copy engine operations between multiple processors, substantially reducing the available memory. With hardware page faulting, addresses can be passed to the copy engines without worrying if the memory pages are resident, and the copy process is transparent.

> 
在一个实施例中，复制引擎 (copy engines) 在多个 PPU 1000 之间或 PPU 1000 与 CPU 之间传输数据。复制引擎可以为未映射到页表 (page tables) 中的地址生成缺页异常 (page faults)。内存分区单元 (memory partition unit) 1080 随后可以处理这些缺页异常，将地址映射到页表中，之后复制引擎便可以执行传输。在传统系统中，对于多个处理器之间的多次复制引擎操作，内存会被固定 (pinned)（例如不可分页 (non-pageable)），从而大幅减少可用内存。借助硬件缺页处理 (hardware page faulting)，可以将地址传递给复制引擎，而无需担心内存页是否驻留，并且复制过程是透明的 (transparent)。




US 12,020,035 B2

20

Data from the memory 1004 or other system memory may be fetched by the memory partition unit 1080 and stored in the L2 cache 1160, which is located on-chip and is shared between the various GPCs 1050. As shown, each memory partition unit 1080 includes a portion of the L2 cache 1160 associated with a corresponding memory device 1004. Lower level caches may then be implemented in various units within the GPCs 1050. For example, each of the SMs 1140 may implement a level one (L1) cache. The L1 cache 10 is private memory that is dedicated to a particular SM 1140. Data from the L2 cache 1160 may be fetched and stored in each of the L1 caches for processing in the functional units of the SMs 1140. The L2 cache 1160 is coupled to the memory interface 1170 and the XBar 1070.

> 
来自存储器 (memory) 1004 或其他系统存储器的数据可由存储器分区单元 (memory partition unit) 1080 获取，并存储在二级缓存 (L2 cache) 1160 中，该缓存位于片上，并在各个图形处理簇 (GPC) 1050 之间共享。如图所示，每个存储器分区单元 (memory partition unit) 1080 包含与对应存储设备 (memory device) 1004 相关联的二级缓存 (L2 cache) 1160 的一部分。随后可在图形处理簇 (GPC) 1050 内的各个单元中实现较低级别的缓存。例如，每个流式多处理器 (SM) 1140 可实现一级缓存 (level one (L1) cache)。一级缓存 (L1 cache) 10 是专用于特定流式多处理器 (SM) 1140 的私有存储器。来自二级缓存 (L2 cache) 1160 的数据可被获取并存储在每个一级缓存 (L1 cache) 中，以在流式多处理器 (SM) 1140 的功能单元 (functional units) 中进行处理。二级缓存 (L2 cache) 1160 耦合至存储器接口 (memory interface) 1170 和交叉开关 (XBar) 1070。




The ROP unit 1150 performs graphics raster operations related to pixel color, such as color compression, pixel blending, and the like. The ROP unit 450 also implements depth testing in conjunction with the raster engine 1125, receiving a depth for a sample location associated with a 20 pixel fragment from the culling engine of the raster engine 1125. The depth is tested against a corresponding depth in a depth buffer for a sample location associated with the fragment. If the fragment passes the depth test for the sample location, then the ROP unit 1150 updates the depth buffer 25 and transmits a result of the depth test to the raster engine 1125. It will be appreciated that the number of partition units 1080 may be different than the number of GPCs 1050 and, therefore, each ROP unit 1150 may be coupled to each of the GPCs 1050. The ROP unit 1150 tracks packets received 30 from the different GPCs 1050 and determines which GPC 1050 that a result generated by the ROP unit 1150 is routed to through the Xbar 1070. Although the ROP unit 1150 is included within the memory partition unit 1080 in FIG. 11B, in other embodiment, the ROP unit 1150 may be outside of 35 the memory partition unit 1080. For example, the ROP unit 1150 may reside in the GPC 1050 or another unit.

> 
ROP单元1150执行与像素颜色相关的图形光栅操作，诸如颜色压缩、像素混合及类似操作。ROP单元450还与光栅引擎1125结合实现深度测试，从光栅引擎1125的剔除引擎接收与20个像素片段相关联的采样位置的深度。将该深度与片段相关联的采样位置的深度缓冲器中的对应深度进行测试。如果该片段通过该采样位置的深度测试，则ROP单元1150更新深度缓冲器25，并将深度测试的结果传输到光栅引擎1125。应当理解，分区单元1080的数量可以不同于GPC 1050的数量，因此，每个ROP单元1150可以耦合到每个GPC 1050。ROP单元1150跟踪从不同GPC 1050接收到的30个分组，并确定ROP单元1150生成的结果通过Xbar 1070路由到哪个GPC 1050。尽管在图11B中ROP单元1150包括在存储器分区单元1080内，但在其他实施例中，ROP单元1150可以位于35存储器分区单元1080之外。例如，ROP单元1150可以驻留在GPC 1050或另一单元中。




FIG. 12 illustrates the streaming multiprocessor 1140 of FIG. 11A, in accordance with an embodiment. As shown in FIG. 12, the SM 1140 includes an instruction cache 1205, ) one or more scheduler units 1210, a register file 1220, one or more processing cores 1250, one or more special function units (SFUs) 1252, one or more load/store units (LSUs) 1254, an interconnect network 1280, a shared memory/L1 cache 1270.

> 
图 12 根据一个实施例示出了图 11A 的流式多处理器 (streaming multiprocessor) 1140。如图 12 所示，SM 1140 包括指令缓存 (instruction cache) 1205，) 一个或多个调度器单元 (scheduler units) 1210、寄存器文件 (register file) 1220、一个或多个处理核心 (processing cores) 1250、一个或多个特殊功能单元 (special function units, SFUs) 1252、一个或多个加载/存储单元 (load/store units, LSUs) 1254、互连网络 (interconnect network) 1280、共享内存/L1 缓存 (shared memory/L1 cache) 1270。




As described above, the work distribution unit 1025 dispatches tasks for execution on the GPCs 1050 of the PPU 1000. The tasks are allocated to a particular DPC 1120 within a GPC 1050 and, if the task is associated with a shader program, the task may be allocated to an SM 1140. 50 The scheduler unit 1210 receives the tasks from the work distribution unit 1025 and manages instruction scheduling for one or more thread blocks assigned to the SM 1140. The scheduler unit 1210 schedules thread blocks for execution as warps of parallel threads, where each thread block is allo- 55 cated at least one warp. In an embodiment, each warp executes 32 threads. The scheduler unit 1210 may manage a plurality of different thread blocks, allocating the warps to the different thread blocks and then dispatching instructions from the plurality of different cooperative groups to the various functional units (e.g., cores 1250, SFUs 1252, and LSUs 1254) during each clock cycle.

> 
如上所述，工作分配单元1025分派任务以在PPU 1000的GPC 1050上执行。任务被分配给GPC 1050内的特定DPC 1120，并且如果任务与着色器程序相关联，则该任务可被分配给SM 1140。50调度器单元1210从工作分配单元1025接收任务，并管理分配给SM 1140的一个或多个线程块的指令调度。调度器单元1210将线程块调度为并行线程的 warp 执行，其中每个线程块被分配至少一个 warp。在一个实施例中，每个 warp 执行32个线程。调度器单元1210可管理多个不同的线程块，将 warp 分配给不同的线程块，然后在每个时钟周期期间将来自多个不同协作组的指令分派给各种功能单元（例如，核心1250、SFU 1252和LSU 1254）。




Cooperative Groups is a programming model for organizing groups of communicating threads that allows developers to express the granularity at which threads are com- 5 municating, enabling the expression of richer, more efficient parallel decompositions. Cooperative launch APIs support synchronization amongst thread blocks for the execution of

> 
协作组 (Cooperative Groups) 是一种编程模型 (programming model)，用于组织相互通信的线程组，它允许开发者表达线程进行通- 5 信的粒度 (granularity)，从而能够表达更丰富、更高效的并行分解 (parallel decompositions)。协作启动 API (Cooperative launch APIs) 支持线程块 (thread blocks) 之间的同步 (synchronization)，以用于执行




21 parallel algorithms. Conventional programming models provide a single, simple construct for synchronizing cooperating threads: a barrier across all threads of a thread block (e.g., the syncthreads( ) function). However, programmers would often like to define groups of threads at smaller than thread block granularities and synchronize within the defined groups to enable greater performance, design flexibility, and software reuse in the form of collective group-wide function interfaces.

> 
21 并行算法。传统编程模型为同步协作线程提供了一种单一且简单的构造：跨线程块所有线程的屏障 (barrier)（例如 syncthreads( ) 函数）。然而，程序员通常希望以小于线程块粒度的方式定义线程组，并在所定义的组内进行同步，从而以集体组范围的函数接口形式实现更高的性能、设计灵活性和软件复用。




Cooperative Groups enables programmers to define groups of threads explicitly at sub-block (e.g., as small as a single thread) and multi-block granularities, and to perform collective operations such as synchronization on the threads in a cooperative group. The programming model supports clean composition across software boundaries, so that libraries and utility functions can synchronize safely within their local context without having to make assumptions about convergence. Cooperative Groups primitives enable new patterns of cooperative parallelism, including producer-consumer parallelism, opportunistic parallelism, and global synchronization across an entire grid of thread blocks. Hierarchical grouping of threads such as cooperating thread arrays (CTA) and cooperating group arrays (CGA) according to some embodiments are described in more detail in U.S. application Ser. No. 17/691,621, the entire content of which is hereby incorporated by reference in its entirety.

> 
协作组 (Cooperative Groups) 使程序员能够以子块（例如小至单个线程）和多块粒度显式定义线程组，并对协作组中的线程执行诸如同步之类的集合操作。该编程模型支持跨软件边界的清晰组合，使得库和实用函数能够在其本地上下文中安全地同步，而无需对收敛性做出假设。协作组原语支持新的协作并行模式，包括生产者-消费者并行、机会并行以及跨整个线程块网格的全局同步。根据一些实施例，线程的分层分组（例如协作线程阵列 (CTA) 和协作组阵列 (CGA)）在美国申请序列号 17/691,621 中有更详细的描述，其全部内容通过引用整体并入本文。




A dispatch unit 1215 is configured to transmit instructions to one or more of the functional units. In the embodiment, the scheduler unit 1210 includes two dispatch units 1215 that enable two different instructions from the same warp to be dispatched during each clock cycle. In alternative embodiments, each scheduler unit 1210 may include a single dispatch unit 1215 or additional dispatch units 1215.

> 
分派单元 (dispatch unit) 1215被配置为向一个或多个功能单元传输指令。在该实施例中，调度器单元 (scheduler unit) 1210包括两个分派单元 (dispatch unit) 1215，使得每个时钟周期内可以分派来自同一线程束 (warp) 的两条不同指令。在替代实施例中，每个调度器单元 (scheduler unit) 1210可以包括单个分派单元 (dispatch unit) 1215或额外的分派单元 (dispatch unit) 1215。




Each SM 1140 includes a register file 1220 that provides a set of registers for the functional units of the SM 1140. In an embodiment, the register file 1220 is divided between each of the functional units such that each functional unit is allocated a dedicated portion of the register file 1220. In another embodiment, the register file 1220 is divided between the different warps being executed by the SM 1140. The register file 1220 provides temporary storage for operands connected to the data paths of the functional units.

> 
每个流式多处理器 (SM) 1140 包括一个寄存器文件 (register file) 1220，该寄存器文件为 SM 1140 的功能单元 (functional unit) 提供一组寄存器。在一个实施例中，寄存器文件 1220 在每个功能单元之间进行划分，使得每个功能单元被分配寄存器文件 1220 的专用部分。在另一个实施例中，寄存器文件 1220 在由 SM 1140 执行的不同线程束 (warp) 之间进行划分。寄存器文件 1220 为连接到功能单元数据路径的操作数提供临时存储。




Each SM 1140 comprises multiple processing cores 1250. In an embodiment, the SM 1140 includes a large number (e.g., 128, etc.) of distinct processing cores 1250. Each core 1250 may include a fully-pipelined, single-precision, double-precision, and/or mixed precision processing unit that includes a floating point arithmetic logic unit and an integer arithmetic logic unit. In an embodiment, the floating point arithmetic logic units implement the IEEE 754-2008 standard for floating point arithmetic. In an embodiment, the cores 1250 include 64 single-precision (32-bit) floating point cores, 64 integer cores, 32 double-precision (64-bit) floating point cores, and 8 tensor cores.

> 
每个流式多处理器 (SM) 1140 包括多个处理核心 (processing core) 1250。在一个实施例中，SM 1140 包括大量（例如 128 个等）不同的处理核心 1250。每个核心 1250 可包括全流水线化的单精度、双精度和/或混合精度处理单元，该处理单元包括浮点算术逻辑单元和整数算术逻辑单元。在一个实施例中，浮点算术逻辑单元实现用于浮点算术的 IEEE 754-2008 标准。在一个实施例中，核心 1250 包括 64 个单精度（32 位）浮点核心、64 个整数核心、32 个双精度（64 位）浮点核心以及 8 个张量核心 (tensor core)。




Tensor cores are configured to perform matrix operations, and, in an embodiment, one or more tensor cores are included in the cores 1250. In particular, the tensor cores are configured to perform deep learning matrix arithmetic, such as convolution operations for neural network training and inferencing. In an embodiment, each tensor core operates on a $4 \times 4$ matrix and performs a matrix multiply and accumulate operation $\mathrm{D} = \mathrm{A} \times \mathrm{B} + \mathrm{C}$ , where $\mathrm{A},\mathrm{B},\mathrm{C}$ , and $\mathrm{D}$ are $4 \times 4$ matrices.

> 
张量核心 (tensor cores) 被配置为执行矩阵运算 (matrix operations)，并且在一个实施例中，一个或多个张量核心被包含在核心 1250 中。具体而言，张量核心被配置为执行深度学习 (deep learning) 矩阵算术 (matrix arithmetic)，诸如用于神经网络 (neural network) 训练和推理的卷积运算 (convolution operations)。在一个实施例中，每个张量核心对 $4 \times 4$ 矩阵进行操作，并执行矩阵乘累加运算 (matrix multiply and accumulate operation) $\mathrm{D} = \mathrm{A} \times \mathrm{B} + \mathrm{C}$ ，其中 $\mathrm{A},\mathrm{B},\mathrm{C}$ ，和 $\mathrm{D}$ 是 $4 \times 4$ 矩阵。




In an embodiment, the matrix multiply inputs A and B are 16-bit floating point matrices, while the accumulation matrices C and D may be 16-bit floating point or 32-bit floating point matrices. Tensor cores operate on 16-bit floating point

> 
在一个实施例中，矩阵乘法输入A和B是16位浮点矩阵，而累加矩阵C和D可以是16位浮点矩阵或32位浮点矩阵。张量核心 (Tensor Cores) 对16位浮点进行操作




US 12,020,035 B2

22 input data with 32-bit floating point accumulation. The 16-bit floating point multiply requires 64 operations and results in a full precision product that is then accumulated using 32-bit floating point addition with the other interme- ; diate products for a $4 \times 4 \times 4$ matrix multiply. In practice, Tensor cores are used to perform much larger two-dimensional or higher dimensional matrix operations, built up from these smaller elements. An API, such as CUDA C++ API, exposes specialized matrix load, matrix multiply and 10 accumulate, and matrix store operations to efficiently use Tensor cores from a CUDA-C++ program. At the CUDA level, the warp-level interface assumes $16 \times 16$ size matrices spanning all 32 threads of the warp.

> 
22 个输入数据采用 32 位浮点 (floating point) 累加。16 位浮点乘法需要 64 次操作，并产生全精度乘积 (full precision product)，随后在 $4 \times 4 \times 4$ 矩阵乘法中通过 32 位浮点加法与其他中间 (intermediate) 乘积进行累加。在实践中，张量核心 (Tensor cores) 用于执行由这些较小元素构建的更大得多的二维或更高维矩阵运算 (matrix operations)。诸如 CUDA C++ API 之类的应用程序接口 (API) 提供专门的矩阵加载、矩阵乘法与 10 累加，以及矩阵存储操作，以便从 CUDA-C++ 程序中高效使用张量核心 (Tensor cores)。在 CUDA 层面，线程束级接口 (warp-level interface) 假定 $16 \times 16$ 大小的矩阵跨越线程束 (warp) 的全部 32 个线程。




In some embodiments, transposition hardware is included 15 in the processing cores 1250 or another functional unit (e.g., SFUs 1252 or LSUs 1254) and is configured to generate matrix data stored by diagonals and/or generate the original matrix and/or transposed matrix from the matrix data stored by diagonals. The transposition hardware may be provided 20 inside of the shared memory 1270 to register file 1220 load path of the SM 1140.

> 
在一些实施例中，转置硬件 (transposition hardware) 被包含 15 在处理核心 (processing cores) 1250 或另一功能单元（例如，SFUs 1252 或 LSUs 1254）中，并被配置为生成按对角线存储的矩阵数据 (matrix data stored by diagonals) 和/或从按对角线存储的矩阵数据生成原始矩阵 (original matrix) 和/或转置矩阵 (transposed matrix)。转置硬件可以被提供 20 在 SM 1140 的共享内存 (shared memory) 1270 到寄存器文件 (register file) 1220 的加载路径 (load path) 内部。




In one example, the matrix data stored by diagonals may be fetched from DRAM and stored in the shared memory 1270. As the instruction to perform processing using the matrix data stored by diagonals is processed, transposition hardware disposed in the path of the shared memory 1270 and the register file 1220 may provide the original matrix, transposed matrix, compacted original matrix, and/or compacted transposed matrix. Up until the very last storage prior 30 to instruction, the single matrix data stored by diagonals may be maintained, and the matrix type designated by the instruction is generated as needed in the register file 1220.

> 
在一个示例中，通过对角线存储的矩阵数据可以从DRAM中获取并存储在共享内存(shared memory) 1270中。随着使用通过对角线存储的矩阵数据来执行处理的指令被处理，设置在共享内存1270和寄存器堆(register file) 1220的路径中的转置硬件(transposition hardware) 可以提供原始矩阵、转置矩阵、压缩的原始矩阵和/或压缩的转置矩阵。直到指令之前的最后一次存储为止，可以维持通过对角线存储的单一矩阵数据，并且根据需要在寄存器堆1220中生成由指令指定的矩阵类型。




Each SM 1140 also comprises multiple SFUs 1252 that perform special functions (e.g., attribute evaluation, recip- 35 rocal square root, and the like). In an embodiment, the SFUs 1252 may include a tree traversal unit (e.g., TTU 1143) configured to traverse a hierarchical tree data structure. In an embodiment, the SFUs 1252 may include texture unit (e.g., Texture Unit 1142) configured to perform texture map filtering operations. In an embodiment, the texture units are configured to load texture maps (e.g., a 2D array of texels) from the memory 1004 and sample the texture maps to produce sampled texture values for use in shader programs executed by the SM 1140. In an embodiment, the texture maps are stored in the shared memory/L1 cache 1170. The texture units implement texture operations such as filtering operations using mip-maps (e.g., texture maps of varying levels of detail). In an embodiment, each SM 1140 includes two texture units.

> 
每个流式多处理器 (SM) 1140 还包括多个特殊功能单元 (SFU) 1252，用于执行特殊功能（例如，属性评估 (attribute evaluation)、倒数平方根 (reciprocal square root) 35 等）。在一个实施例中，SFU 1252 可以包括树遍历单元 (tree traversal unit, TTU)（例如，TTU 1143），其被配置为遍历分层树数据结构 (hierarchical tree data structure)。在一个实施例中，SFU 1252 可以包括纹理单元 (texture unit)（例如，Texture Unit 1142），其被配置为执行纹理映射过滤操作 (texture map filtering operation)。在一个实施例中，纹理单元被配置为从存储器 1004 加载纹理映射 (texture map)（例如，纹素 (texel) 的二维数组），并对纹理映射进行采样，以产生供 SM 1140 执行的着色器程序 (shader program) 使用的采样纹理值 (sampled texture value)。在一个实施例中，纹理映射存储在共享内存/L1 缓存 (shared memory/L1 cache) 1170 中。纹理单元实现纹理操作，例如使用多级渐远纹理 (mip-map)（例如，不同细节层次的纹理映射）的过滤操作。在一个实施例中，每个 SM 1140 包括两个纹理单元。




Each SM 1140 also comprises multiple LSUs 1254 that implement load and store operations between the shared memory/L1 cache 1270 and the register file 1220. Each SM 1140 includes an interconnect network 1280 that connects each of the functional units to the register file 1220 and the 55 LSU 1254 to the register file 1220, shared memory/L1 cache 1270. In an embodiment, the interconnect network 1280 is a crossbar that can be configured to connect any of the functional units to any of the registers in the register file 1220 and connect the LSUs 1254 to the register file 1220 and 30 memory locations in shared memory/L1 cache 1270.

> 
每个流式多处理器 (streaming multiprocessor, SM) 1140 还包括多个加载/存储单元 (load/store unit, LSU) 1254，这些单元在共享内存/L1 缓存 (shared memory/L1 cache) 1270 与寄存器文件 (register file) 1220 之间执行加载和存储操作。每个 SM 1140 包括互连网络 (interconnect network) 1280，该互连网络将每个功能单元 (functional unit) 连接到寄存器文件 1220，并将 55 个 LSU 1254 连接到寄存器文件 1220 和共享内存/L1 缓存 1270。在一个实施例中，互连网络 1280 是交叉开关 (crossbar)，可被配置为将任一功能单元连接到寄存器文件 1220 中的任一寄存器，并将 LSU 1254 连接到寄存器文件 1220 以及共享内存/L1 缓存 1270 中的 30 个存储位置。




The shared memory/L1 cache 1270 is an array of on-chip memory that allows for data storage and communication between the SM 1140 and the primitive engine 1135 and between threads in the SM 1140. In an embodiment, the 65 shared memory/L1 cache 1270 comprises 128 KB of storage capacity and is in the path from the SM 1140 to the partition unit 1080. The shared memory/L1 cache 1270 can be used

> 
共享内存/L1 缓存 (shared memory/L1 cache) 1270 是片上存储器 (on-chip memory) 的阵列，其允许在流式多处理器 (SM) 1140 与图元引擎 (primitive engine) 1135 之间以及在 SM 1140 内的线程 (threads) 之间进行数据存储和通信。在一个实施例中，65 共享内存/L1 缓存 (shared memory/L1 cache) 1270 包括 128 KB 的存储容量，并且位于从 SM 1140 到分区单元 (partition unit) 1080 的路径中。共享内存/L1 缓存 1270 可用于




23 to cache reads and writes. One or more of the shared memory/L1 cache 1270, L2 cache 1160, and memory 1004 are backing stores.

> 
23 到缓存的读写。共享内存/L1 缓存 1270、L2 缓存 1160 和内存 1004 中的一个是或更多个是后备存储 (backing stores)。




Combining data cache and shared memory functionality into a single memory block provides the best overall performance for both types of memory accesses. The capacity is usable as a cache by programs that do not use shared memory. For example, if shared memory is configured to use half of the capacity, texture and load/store operations can use the remaining capacity. Integration within the shared memory/L1 cache 1270 enables the shared memory/L1 cache 1270 to function as a high-throughput conduit for streaming data while simultaneously providing high-bandwidth and low-latency access to frequently reused data.

> 
将数据缓存和共享内存功能组合到单个内存块中，可为两种类型的内存访问提供最佳的整体性能。对于不使用共享内存的程序，该容量可用作缓存。例如，如果共享内存被配置为使用一半容量，则纹理和加载/存储操作可以使用剩余容量。集成在共享内存/L1缓存1270内使得共享内存/L1缓存1270能够充当流数据的高吞吐量管道 (conduit)，同时为频繁复用的数据提供高带宽和低延迟访问。




In the context of this disclosure, an SM or "streaming multiprocessor" means a processor architected as described in U.S. Pat. No. 7,447,873 to Nordquist including improvements thereto and advancements thereof, and as implemented for example in many generations of NVIDIA GPUs. For example, an SM may comprise a plurality of processing engines or cores configured to concurrently execute a plurality of threads arranged in a plurality of single-instruction, multiple-data (SIMD) groups (e.g., warps), wherein each of the threads in a same one of the SIMD groups executes a same data processing program comprising a sequence of instructions on a different input object, and different threads in the same one of the SIMD group are executed using different ones of the processing engines or cores. An SM may typically also provide (a) a local register file having plural lanes, wherein each processing engine or core is configured to access a different subset of the lanes; and instruction issue logic configured to select one of the SIMD groups and to issue one of the instructions of the same data processing program to each of the plurality of processing engines in parallel, wherein each processing engine executes the same instruction in parallel with each other processing engine using the subset of the local register file lanes accessible thereto. An SM typically further includes core interface logic configured to initiate execution of one or more SIMD groups. As shown in the figures, such SMs have been constructed to provide fast local shared memory enabling data sharing/reuse and synchronization between all threads of a CTA executing on the SM.

> 
在本公开的语境中，SM或“流式多处理器 (streaming multiprocessor)”是指按照Nordquist的美国专利第7,447,873号所述架构设计的处理器，包括对其的改进和进步，并且例如在许多代NVIDIA GPU中实现。例如，SM可以包括多个处理引擎或核心，所述处理引擎或核心配置为并发执行布置在多个单指令多数据 (single-instruction, multiple-data, SIMD) 组（例如，线程束 (warp)）中的多个线程，其中同一SIMD组中的每个线程在不同的输入对象上执行包括指令序列的同一数据处理程序，并且同一SIMD组中的不同线程使用不同的处理引擎或核心来执行。SM通常还可以提供：(a) 具有多个通道 (lane) 的本地寄存器堆 (register file)，其中每个处理引擎或核心配置为访问不同的通道子集；以及指令发射逻辑，配置为选择SIMD组中的一个，并将同一数据处理程序中的一条指令并行发射到多个处理引擎中的每一个，其中每个处理引擎使用其可访问的本地寄存器堆通道子集，与其他每个处理引擎并行执行同一指令。SM通常还包括核心接口逻辑，配置为发起一个或多个SIMD组的执行。如图所示，此类SM已被构造为提供快速的本地共享存储器 (shared memory)，从而能够在SM上执行的CTA (cooperative thread array) 的所有线程之间实现数据共享/重用和同步 (synchronization)。




When configured for general purpose parallel computation, a simpler configuration can be used compared with graphics processing. Specifically, the fixed function graphics processing units shown in FIG. 11A, are bypassed, creating a much simpler programming model. In the general purpose parallel computation configuration, the work distribution unit 1025 assigns and distributes blocks of threads directly to the DPCs 1120. The threads in a block execute the same program, using a unique thread ID in the calculation to ensure each thread generates unique results, using the SM 1140 to execute the program and perform calculations, shared memory/L1 cache 1270 to communicate between threads, and the LSU 1254 to read and write global memory through the shared memory/L1 cache 1270 and the memory partition unit 1080. When configured for general purpose parallel computation, the SM 1140 can also write commands that the scheduler unit 1020 can use to launch new work on the DPCs 1120.

> 
当配置为通用并行计算 (general purpose parallel computation) 时，与图形处理 (graphics processing) 相比，可以使用更简单的配置。具体而言，如图11A所示的固定功能图形处理单元 (fixed function graphics processing units) 被绕过，从而创建更简单的编程模型 (programming model)。在通用并行计算配置中，工作分配单元 (work distribution unit) 1025将线程块 (blocks of threads) 直接分配并分发到DPCs 1120。块中的线程执行同一程序，在计算中使用唯一线程ID (thread ID) 以确保每个线程生成唯一结果，使用SM 1140执行程序并进行计算，使用共享内存/L1缓存 (shared memory/L1 cache) 1270在线程之间通信，并使用LSU 1254通过共享内存/L1缓存1270和内存分区单元 (memory partition unit) 1080读写全局内存 (global memory)。当配置为通用并行计算时，SM 1140还可以写入命令，调度器单元 (scheduler unit) 1020可使用这些命令在DPCs 1120上启动新工作。




The PPU 1000 may be included in a desktop computer, a laptop computer, a tablet computer, servers, supercomputers, a smart-phone (e.g., a wireless, hand-held device), personal digital assistant (PDA), a digital camera, a vehicle, a head mounted display, a hand-held electronic device, and the like. In an embodiment, the PPU 1000 is embodied on a single

> 
PPU 1000可包含在台式计算机、笔记本电脑、平板计算机、服务器、超级计算机、智能电话（例如无线手持设备）、个人数字助理 (PDA)、数码相机、车辆、头戴式显示器 (head mounted display)、手持电子设备等中。在一个实施例中，PPU 1000实施在单个




US 12,020,035 B2

24 semiconductor substrate. In another embodiment, the PPU 1000 is included in a system-on-a-chip (SoC) along with one or more other devices such as additional PPUs 1000, the memory 1004, a reduced instruction set computer (RISC) CPU, a memory management unit (MMU), a digital-to-analog converter (DAC), and the like.

> 
24 半导体衬底 (semiconductor substrate)。在另一个实施例中，PPU 1000 与一个或多个其他设备一起被包括在片上系统 (SoC) 中，所述其他设备例如是额外的 PPU 1000、存储器 (memory) 1004、精简指令集计算机 (RISC) CPU、存储器管理单元 (MMU)、数模转换器 (DAC) 等。




In an embodiment, the PPU 1000 may be included on a graphics card that includes one or more memory devices 1004. The graphics card may be configured to interface with 10 a PCIe slot on a motherboard of a desktop computer. In yet another embodiment, the PPU 1000 may be an integrated graphics processing unit (iGPU) or parallel processor included in the chipset of the motherboard. Exemplary Computing System

> 
在一个实施例中，PPU 1000可以包括在包括一个或多个存储器设备1004的图形卡上。该图形卡可以被配置为与台式计算机的主板上的10个PCIe插槽接口连接。在又一个实施例中，PPU 1000可以是包括在主板芯片组中的集成图形处理单元(iGPU)或并行处理器。示例性计算系统




Systems with multiple GPUs and CPUs are used in a variety of industries as developers expose and leverage more parallelism in applications such as artificial intelligence computing. High-performance GPU-accelerated systems with tens to many thousands of compute nodes are deployed in data centers, research facilities, and supercomputers to solve ever larger problems. As the number of processing devices within the high-performance systems increases, the communication and data transfer mechanisms need to scale to support the increased bandwidth.

> 
多图形处理器 (GPU) 与中央处理器 (CPU) 系统被用于多种行业，因为开发者在人工智能计算 (artificial intelligence computing) 等应用中暴露并利用更多并行性。具有数十至数万个计算节点 (compute node) 的高性能图形处理器 (GPU) 加速系统 (high-performance GPU-accelerated system) 被部署在数据中心 (data center)、研究设施 (research facility) 和超级计算机 (supercomputer) 中，以求解日益庞大的问题。随着高性能系统内处理设备 (processing device) 数量的增加，通信 (communication) 与数据传输机制 (data transfer mechanism) 需要扩展规模，以支持不断增加的带宽 (bandwidth)。




FIG. 13A is a conceptual diagram of a processing system 1300 implemented using the PPU 1000 of FIG. 10, in accordance with an embodiment. The exemplary system 1300 may be configured to implement the methods disclosed in this application (e.g., the TMAU in FIG. 1, 2, 6 or 11A). The processing system 1300 includes a CPU 1330, switch 1355, and multiple PPUs 1000 each and respective memories 1004. The NVLink 1010 provides high-speed communication links between each of the PPUs 1000. Although a particular number of NVLink 1010 and interconnect 1002 connections are illustrated in FIG. 13A, the number of connections to each PPU 1000 and the CPU 1330 may vary. The switch 1355 interfaces between the interconnect 1002 and the CPU 1330. The PPUs 1000, memories 1004, and NVLinks 1010 may be situated on a single semiconductor platform to form a parallel processing module 1325. In an embodiment, the switch 1355 supports two or more protocols to interface between various different connections and/ or links.

> 
图13A是根据一个实施例的使用图10的PPU 1000实现的处理系统1300的概念图。示例性系统1300可以被配置为实现本申请中公开的方法（例如，图1、2、6或11A中的TMAU）。处理系统1300包括CPU 1330、交换机1355以及多个PPU 1000和各自的存储器1004。NVLink 1010在每个PPU 1000之间提供高速通信链路。尽管图13A中示出了特定数量的NVLink 1010和互连1002连接，但连接到每个PPU 1000和CPU 1330的连接数量可以变化。交换机1355在互连1002与CPU 1330之间进行接口连接。PPU 1000、存储器1004和NVLink 1010可以位于单个半导体平台上以形成并行处理模块1325。在一个实施例中，交换机1355支持两种或更多种协议，以在各种不同的连接和/或链路之间进行接口连接。




In another embodiment (not shown), the NVLink 1010 45 provides one or more high-speed communication links between each of the PPUs 1000 and the CPU 1330 and the switch 1355 interfaces between the interconnect 1002 and each of the PPUs 1000. The PPUs 1000, memories 1004, and interconnect 1002 may be situated on a single semiconduc- 50 tor platform to form a parallel processing module 1325. In yet another embodiment (not shown), the interconnect 1002 provides one or more communication links between each of the PPUs 1000 and the CPU 1330 and the switch 1355 interfaces between each of the PPUs 1000 using the NVLink 55 1010 to provide one or more high-speed communication links between the PPUs 1000. In another embodiment (not shown), the NVLink 1010 provides one or more high-speed communication links between the PPUs 1000 and the CPU 1330 through the switch 1355. In yet another embodiment (not shown), the interconnect 1002 provides one or more communication links between each of the PPUs 1000 directly. One or more of the NVLink 1010 high-speed communication links may be implemented as a physical NVLink interconnect or either an on-chip or on-die inter- 65 connect using the same protocol as the NVLink 1010.

> 
在另一实施例（未示出）中，NVLink 1010 45 在每个 PPU 1000 与 CPU 1330 之间提供一个或多个高速通信链路 (high-speed communication link)，并且交换机 (switch) 1355 在互连 (interconnect) 1002 与每个 PPU 1000 之间进行接口连接。PPU 1000、存储器 (memory) 1004 和互连 1002 可位于单个半导体 (semiconductor) 平台 50 上，以形成并行处理模块 (parallel processing module) 1325。在又一实施例（未示出）中，互连 1002 在每个 PPU 1000 与 CPU 1330 之间提供一个或多个通信链路，并且交换机 1355 使用 NVLink 55 1010 在每个 PPU 1000 之间进行接口连接，以在 PPU 1000 之间提供一个或多个高速通信链路。在另一实施例（未示出）中，NVLink 1010 通过交换机 1355 在 PPU 1000 与 CPU 1330 之间提供一个或多个高速通信链路。在又一实施例（未示出）中，互连 1002 直接在每个 PPU 1000 之间提供一个或多个通信链路。NVLink 1010 高速通信链路中的一个或多个可实现为物理 NVLink 互连 (physical NVLink interconnect)，或实现为使用与 NVLink 1010 相同协议 (protocol) 的片上或裸片内互连 (on-chip or on-die interconnect) 65。




In the context of the present description, a single semiconductor platform may refer to a sole unitary semiconduc-

> 
在本描述的上下文中，单个半导体平台 (semiconductor platform) 可以指代一个唯一的整体半导体




25 tor-based integrated circuit fabricated on a die or chip. It should be noted that the term single semiconductor platform may also refer to multi-chip modules with increased connectivity which simulate on-chip operation and make substantial improvements over utilizing a conventional bus implementation. Of course, the various circuits or devices may also be situated separately or in various combinations of semiconductor platforms per the desires of the user. Alternately, the parallel processing module 1325 may be implemented as a circuit board substrate and each of the PPUs 1000 and/or memories 1004 may be packaged devices. In an embodiment, the CPU 1330, switch 1355, and the parallel processing module 1325 are situated on a single semiconductor platform.

> 
25 tor-based 集成电路 (integrated circuit) 制备在裸片 (die) 或芯片 (chip) 上。应当注意，术语“单一半导体平台 (single semiconductor platform)”还可以指具有增强连接性、可模拟片上 (on-chip) 操作的多芯片模块 (multi-chip module)，并且相较于采用传统总线实现 (conventional bus implementation) 具有显著改进。当然，根据用户需求，各种电路或器件 (circuit or device) 也可以分别设置，或以各种组合形式设置在不同半导体平台 (semiconductor platform) 上。替代地，并行处理模块 (parallel processing module) 1325 可以实现为电路板基板 (circuit board substrate)，并且每个并行处理单元 (PPU) 1000 和/或存储器 (memory) 1004 可以是封装器件 (packaged device)。在一个实施例 (embodiment) 中，CPU 1330、交换机 (switch) 1355 和并行处理模块 1325 位于单一半导体平台上。




In an embodiment, the signaling rate of each NVLink 1010 is 20 to 25 Gigabits/second and each PPU 1000 includes six NVLink 1010 interfaces (as shown in FIG. 13A, five NVLink 1010 interfaces are included for each PPU 1000). Each NVLink 1010 provides a data transfer rate of 25 Gigabytes/second in each direction, with six links providing 1000 Gigabytes/second. The NVLinks 1010 can be used exclusively for PPU-to-PPU communication as shown in FIG. 13A, or some combination of PPU-to-PPU and PPU-to-CPU, when the CPU 1330 also includes one or more NVLink 1010 interfaces.

> 
在一个实施例中，每个 NVLink 1010 的信令速率 (signaling rate) 为 20 至 25 千兆位/秒 (Gigabits/second)，并且每个 PPU 1000 包括六个 NVLink 1010 接口（如图 13A 所示，每个 PPU 1000 包括五个 NVLink 1010 接口）。每个 NVLink 1010 在每个方向上提供 25 千兆字节/秒 (Gigabytes/second) 的数据传输速率 (data transfer rate)，其中六条链路提供 1000 千兆字节/秒。如图 13A 所示，NVLink 1010 可以专门用于 PPU 到 PPU 的通信，或者当 CPU 1330 也包括一个或多个 NVLink 1010 接口时，用于 PPU 到 PPU 和 PPU 到 CPU 的某种组合。




In an embodiment, the NVLink 1010 allows direct load/ store/atomic access from the CPU 1330 to each PPU's 1000 memory 1004. In an embodiment, the NVLink 1010 supports coherency operations, allowing data read from the memories 1004 to be stored in the cache hierarchy of the CPU 1330, reducing cache access latency for the CPU 1330. In an embodiment, the NVLink 1010 includes support for Address Translation Services (ATS), allowing the PPU 1000 to directly access page tables within the CPU 1330. One or more of the NVLinks 1010 may also be configured to operate in a low-power mode.

> 
在一个实施例中，NVLink 1010允许从CPU 1330直接对每个PPU 1000的存储器1004进行加载/存储/原子访问。在一个实施例中，NVLink 1010支持一致性操作，允许将从存储器1004读取的数据存储在CPU 1330的高速缓存层级中，从而降低CPU 1330的高速缓存访问延迟。在一个实施例中，NVLink 1010包括对地址转换服务(Address Translation Services, ATS)的支持，允许PPU 1000直接访问CPU 1330内的页表。一个或多个NVLink 1010还可以被配置为以低功率模式操作。




FIG. 13B illustrates an exemplary system 1365 in which the various architecture and/or functionality of the various previous embodiments may be implemented. The exemplary system 1365 may be configured to implement the methods disclosed in this application (e.g., the TMAU in FIG. 1, 2, 6 or 11A).

> 
图13B图示了示例性系统1365，其中可实现前述各种实施例的各种架构和/或功能。示例性系统1365可被配置为实施本申请中公开的方法（例如，图1、2、6或11A中的TMAU）。




As shown, a system 1365 is provided including at least one central processing unit 1330 that is connected to a communication bus 1375. The communication bus 1375 may be implemented using any suitable protocol, such as PCI (Peripheral Component Interconnect), PCI-Express, AGP (Accelerated Graphics Port), HyperTransport, or any other bus or point-to-point communication protocol(s). The system 1365 also includes a main memory 1340. Control logic (software) and data are stored in the main memory 1340 which may take the form of random access memory (RAM).

> 
如图所示，提供了一种系统1365，其包括连接至通信总线1375的至少一个中央处理器（central processing unit）1330。通信总线1375可以使用任何合适的协议来实现，诸如PCI（外围组件互连，Peripheral Component Interconnect）、PCI-Express、AGP（加速图形端口，Accelerated Graphics Port）、HyperTransport或任何其他总线或点对点通信协议。系统1365还包括主存储器（main memory）1340。控制逻辑（软件）和数据存储在主存储器1340中，主存储器1340可以采用随机存取存储器（random access memory，RAM）的形式。




The system 1365 also includes input devices 1360, the parallel processing system 1325, and display devices 1345, e.g. a conventional CRT (cathode ray tube), LCD (liquid crystal display), LED (light emitting diode), plasma display or the like. User input may be received from the input devices 1360, e.g., keyboard, mouse, touchpad, microphone, and the like. Each of the foregoing modules and/or devices may even be situated on a single semiconductor platform to form the system 1365. Alternately, the various modules may also be situated separately or in various combinations of semiconductor platforms per the desires of the user.

> 
系统 1365 还包括输入设备 (input devices) 1360、并行处理系统 (parallel processing system) 1325 和显示设备 (display devices) 1345，例如常规的阴极射线管 (CRT, cathode ray tube)、液晶显示器 (LCD, liquid crystal display)、发光二极管 (LED, light emitting diode)、等离子显示器 (plasma display) 等。用户输入 (user input) 可从输入设备 1360 接收，例如键盘 (keyboard)、鼠标 (mouse)、触摸板 (touchpad)、麦克风 (microphone) 等。上述各模块和/或设备甚至可以位于单个半导体平台 (semiconductor platform) 上以形成系统 1365。替代地，各模块也可根据用户期望分别位于或按各种组合位于不同半导体平台上。




Further, the system 1365 may be coupled to a network (e.g., a telecommunications network, local area network (LAN), wireless network, wide area network (WAN) such as

> 
此外，系统1365可耦合到网络（例如，电信网络、局域网 (LAN)、无线网络、诸如……的广域网 (WAN)）




US 12,020,035 B2

26 the Internet, peer-to-peer network, cable network, or the like) through a network interface 1335 for communication purposes.

> 
26 互联网 (Internet)、对等网络 (peer-to-peer network)、电缆网络 (cable network) 等) 通过网络接口 (network interface) 1335 进行通信。




The system 1365 may also include a secondary storage (not shown). The secondary storage includes, for example, a hard disk drive and/or a removable storage drive, representing a floppy disk drive, a magnetic tape drive, a compact disk drive, digital versatile disk (DVD) drive, recording device, universal serial bus (USB) flash memory. The removable storage drive reads from and/or writes to a removable storage unit in a well-known manner.

> 
系统1365还可以包括辅助存储(未示出)。所述辅助存储包括例如硬盘驱动器和/或可移动存储驱动器，代表软盘驱动器、磁带驱动器、紧凑磁盘驱动器、数字多功能盘(DVD)驱动器、记录设备、通用串行总线(USB)闪存。所述可移动存储驱动器以众所周知的方式从可移动存储单元读取和/或向其写入。




Computer programs, or computer control logic algorithms, may be stored in the main memory 1340 and/or the secondary storage. Such computer programs, when executed, enable the system 1365 to perform various functions. The memory 1340, the storage, and/or any other storage are possible examples of computer-readable media.

> 
计算机程序或计算机控制逻辑算法可存储在主存储器 1340 和/或辅助存储中。此类计算机程序在被执行时使系统 1365 能够执行各种功能。存储器 1340、存储器和/或任何其他存储是计算机可读介质的可能示例。




The architecture and/or functionality of the various pre- 20 vious figures may be implemented in the context of a general computer system, a circuit board system, a game console system dedicated for entertainment purposes, an application-specific system, and/or any other desired system. For example, the system 1365 may take the form of a desktop 25 computer, a laptop computer, a tablet computer, servers, supercomputers, a smart-phone (e.g., a wireless, hand-held device), personal digital assistant (PDA), a digital camera, a vehicle, a head mounted display, a hand-held electronic device, a mobile phone device, a television, workstation, 30 game consoles, embedded system, and/or any other type of logic.

> 
先前的各个图的结构和/或功能可以在通用计算机系统、电路板系统、专用于娱乐目的的游戏控制台系统、专用系统和/或任何其他期望系统的背景下实现。例如，系统1365可以采取台式计算机、膝上型计算机、平板计算机、服务器、超级计算机、智能电话(例如，无线手持设备)、个人数字助理(PDA)、数字相机、车辆、头戴式显示器、手持电子设备、移动电话设备、电视机、工作站、游戏控制台、嵌入式系统和/或任何其他类型的逻辑的形式。




An application program may be implemented via an application executed by a host processor, such as a CPU. In an embodiment, a device driver may implement an application programming interface (API) that defines various functions that can be utilized by the application program in order to generate graphical data for display. The device driver is a software program that includes a plurality of instructions that control the operation of the PPU 1000. The API provides an abstraction for a programmer that lets a programmer utilize specialized graphics hardware, such as the PPU 1000, to generate the graphical data without requiring the programmer to utilize the specific instruction set for the PPU 1000. The application may include an API call that 45 is routed to the device driver for the PPU 1000. The device driver interprets the API call and performs various operations to respond to the API call. In some instances, the device driver may perform operations by executing instructions on the CPU. In other instances, the device driver may 0 perform operations, at least in part, by launching operations on the PPU 1000 utilizing an input/output interface between the CPU and the PPU 1000. In an embodiment, the device driver is configured to implement the graphics processing pipeline 1400 utilizing the hardware of the PPU 1000.

> 
应用程序可通过由主机处理器（例如 CPU）执行的应用程序来实现。在一个实施例中，设备驱动程序 (device driver) 可实现应用程序编程接口 (application programming interface, API)，该接口定义可供应用程序使用的各种函数，以生成用于显示的图形数据。设备驱动程序是包括多个指令的软件程序，这些指令控制 PPU 1000 的操作。API 为程序员提供抽象，使程序员能够利用专用图形硬件（例如 PPU 1000）生成图形数据，而无需程序员使用 PPU 1000 的特定指令集。应用程序可包括 API 调用，该 API 调用 45 被路由到 PPU 1000 的设备驱动程序。设备驱动程序解释该 API 调用并执行各种操作以响应该 API 调用。在一些情况下，设备驱动程序可通过在 CPU 上执行指令来执行操作。在其他情况下，设备驱动程序可 0 至少部分地通过利用 CPU 与 PPU 1000 之间的输入/输出接口 (input/output interface) 在 PPU 1000 上启动操作来执行操作。在一个实施例中，设备驱动程序被配置为利用 PPU 1000 的硬件来实现图形处理管线 (graphics processing pipeline) 1400。




Various programs may be executed within the PPU 1000 in order to implement the various stages of the processing for the application program. For example, the device driver may launch a kernel on the PPU 1000 to perform one stage of processing on one SM 1140 (or multiple SMs 1140). The device driver (or the initial kernel executed by the PPU 1000) may also launch other kernels on the PPU 1000 to perform other stages of the processing. If the application program processing includes a graphics processing pipeline, then some of the stages of the graphics processing pipeline 65 may be implemented on fixed unit hardware such as a rasterizer or a data assembler implemented within the PPU 1000. It will be appreciated that results from one kernel may

> 
可以在 PPU 1000 内执行各种程序，以实现应用程序处理的各个阶段。例如，设备驱动程序 (device driver) 可以在 PPU 1000 上启动一个内核 (kernel)，以在一个流式多处理器 (streaming multiprocessor, SM) 1140（或多个 SM 1140）上执行某一阶段的处理。设备驱动程序（或由 PPU 1000 执行的初始内核）还可以在 PPU 1000 上启动其他内核，以执行其他阶段的处理。如果应用程序处理包括图形处理管线 (graphics processing pipeline)，那么图形处理管线 65 的某些阶段可以在固定单元硬件 (fixed unit hardware) 上实现，例如在 PPU 1000 内实现的光栅化器 (rasterizer) 或数据装配器 (data assembler)。应当理解，来自一个内核的结果可能




US 12,020,035 B2

27 be processed by one or more intervening fixed function hardware units before being processed by a subsequent kernel on an SM 1140.

> 
27 在处理由 SM 1140 上的后续内核 (kernel) 处理之前，由一个或多个介于其间的固定功能硬件单元 (fixed function hardware units) 处理。




All patents, patent applications and publications cited herein are incorporated by reference for all purposes as if expressly set forth.

> 
本文引用的所有专利、专利申请和公开文献均通过引用并入本文，用于所有目的，如同明确陈述一样。




While the invention has been described in connection with what is presently considered to be the most practical and preferred embodiment, it is to be understood that the invention is not to be limited to the disclosed embodiment, but on the contrary, is intended to cover various modifications and equivalent arrangements included within the spirit and scope of the appended claims.

> 
尽管已结合目前认为最实用且优选的实施例对本发明进行了描述，但应当理解，本发明并不限于所公开的实施例，相反，其旨在涵盖落入所附权利要求的精神和范围内的各种修改和等同布置。




The invention claimed is:

1. A processing system comprising:

> 
1. 一种处理系统 (processing system)，包括：




a plurality of processors;

a distributed shared memory comprising a plurality of distributed shared memory areas, wherein each processor of the plurality of processors is locally connected to a respective one of the plurality of distributed shared memory areas,

> 
一种分布式共享内存 (distributed shared memory)，包括多个分布式共享内存区域，其中所述多个处理器中的每个处理器本地连接到所述多个分布式共享内存区域中相应的一个分布式共享内存区域，




wherein the plurality of processors are configured to simultaneously execute a plurality of threads, one of the threads executing on a first of the plurality of processors generating a memory access request for data for one or more other threads of the threads executing on one or more second ones of the plurality of processors; and

> 
其中，所述多个处理器被配置为同时执行多个线程，在所述多个处理器中的第一处理器上执行的所述线程中的一个线程为在所述多个处理器中的一个或多个第二处理器上执行的其他线程中的一个或多个线程生成针对数据的存储器访问请求；以及




packet distribution circuitry configured to route to each processor of the one or more second ones of the plurality of processors, for storage in the distributed shared memory locally connected to said each processor, a respective portion of response data received in response to the memory access request.

> 
分组分发电路（packet distribution circuitry），配置为将响应于存储器访问请求而接收的响应数据的相应部分路由至所述多个处理器中的一个或多个第二处理器中的每个处理器，以存储于与所述每个处理器本地连接的分布式共享存储器（distributed shared memory）中。




2. The processing system according to claim 1 further : comprising a memory interface circuitry, wherein the memory interface circuitry is configured to transmit the memory access request to a memory hierarchy including a cache memory.

> 
2. 根据权利要求1所述的处理系统，还包括：存储器接口电路 (memory interface circuitry)，其中所述存储器接口电路 (memory interface circuitry) 被配置为将所述存储器访问请求 (memory access request) 发送至包括缓存存储器 (cache memory) 的存储器层次结构 (memory hierarchy)。




3. The processing system according to claim 1, wherein 40 the packet distribution circuitry includes tracking circuitry and is further configured to, in response to receiving the memory access request, storing metadata from the memory access request in the tracking circuitry and generating a modified memory access request for the requested data, and, in response to receiving the response data, forming a multicast response packet including the metadata and transmitting the multicast response packet to at least the one or more second ones of said plurality of processors.

> 
3. 根据权利要求1所述的处理系统，其中，40所述分组分发电路包括跟踪电路，并且还被配置为：响应于接收到所述存储器访问请求，将来自所述存储器访问请求的元数据存储在所述跟踪电路中，并生成针对所请求数据的修改后的存储器访问请求；以及响应于接收到所述响应数据，形成包括所述元数据的多播响应分组，并将所述多播响应分组发送到所述多个处理器中的至少所述一个或多个第二处理器。




4. The processing system according to claim 3, wherein 50 the stored metadata includes identifying information of the one or more other threads, and the modified memory access request is devoid of the identifying information of the one or more other threads.

> 
4. 根据权利要求3所述的处理系统 (processing system)，其中50所存储的元数据 (metadata) 包括所述一个或多个其他线程 (thread) 的标识信息，并且经修改的内存访问请求 (memory access request) 不含所述一个或多个其他线程的标识信息。




5. The processing system according to claim 3, wherein 5 the packet distribution circuitry further includes packet generation circuitry that, in response to receiving the multicast response packet, generates a first response packet and a second response packet each routed to a respective one of the plurality of processors.

> 
5. 根据权利要求3所述的处理系统 (processing system)，其中5所述分组分发电路 (packet distribution circuitry) 还包括分组生成电路 (packet generation circuitry)，所述分组生成电路响应于接收到所述多播响应分组 (multicast response packet)，生成第一响应分组 (response packet) 和第二响应分组 (response packet)，每个响应分组被路由到所述多个处理器 (processors) 中的相应一个处理器。




6. The processing system according to claim 5 , wherein the packet distribution circuitry is configured to transport the multicast response packet in a portion of the packet distri-

> 
6. 根据权利要求 5 所述的处理系统 (processing system)，其中分组分发电路 (packet distribution circuitry) 被配置为在分组分发-的部分中传输多播响应分组 (multicast response packet)




28 bution circuitry before generating said first response packet and said second response packet.

> 
28 分发电路，在生成所述第一响应分组和所述第二响应分组之前。




7. The processing system according to claim 1, wherein the plurality of threads comprise a plurality of cooperative thread arrays (CTAs) launched as a cooperative group array (CGA), wherein a respective one of the CTAs is launched on each processor of the plurality of processors.

> 
7. 根据权利要求1所述的处理系统，其中所述多个线程包括作为协作组阵列（CGA）启动的多个协作线程数组（CTA），其中所述CTA中的相应一个在所述多个处理器中的每个处理器上启动。




8. The processing system according to claim 1, wherein the memory access request comprises requester information, receiver information for each of a plurality of receivers, and requested data information.

> 
8. 根据权利要求1所述的处理系统 (processing system)，其中，所述存储器访问请求 (memory access request) 包括请求方信息 (requester information)、多个接收方 (receiver) 中每个接收方的接收方信息 (receiver information)，以及所请求的数据信息 (requested data information)。




9. The processing system according to claim 8 , wherein the receiver information further includes, for each receiving cooperative thread arrays (CTA), a receiver identifier and an offset in the corresponding shared memory area.

> 
9. 根据权利要求8所述的处理系统，其中所述接收方信息还包括针对每个接收协作线程数组 (CTA) 的接收方标识符以及对应共享内存区域中的偏移量。




10. The processing system according to claim 9, wherein the offset for each of the receiving CTAs is identical.

> 
10. 根据权利要求9所述的处理系统，其中每个接收协作线程阵列(CTA)的偏移量相同。




11. The processing system according to claim 9, wherein all receiver identifiers are specified in a list.

> 
11. 根据权利要求9所述的处理系统，其中所有接收方标识符均在列表中指定。




12. The processing system according to claim 9, wherein all receiver identifiers are specified in a bitmask.

> 
12. 根据权利要求9所述的处理系统，其中所有接收者标识符 (receiver identifiers) 均在一个比特掩码 (bitmask) 中指定。




13. The processing system according to claim 8 , wherein the memory access request further comprises a synchronization barrier offset in the distributed shared memory.

> 
13. 根据权利要求8所述的处理系统 (processing system)，其中所述存储器访问请求 (memory access request) 还包括分布式共享存储器 (distributed shared memory) 中的同步屏障偏移 (synchronization barrier offset)。




14. The processing system according to claim 8 , wherein the memory access request further comprises one or more operation to be performed by a receiver prior to or during writing the response data to the distributed shared memory area of the receiver.

> 
14. 根据权利要求8所述的处理系统，其中所述存储器访问请求还包括由接收方在将响应数据写入所述接收方的分布式共享内存 (distributed shared memory) 区域之前或期间执行的一个或多个操作。




15. The processing system according to claim 1, wherein at least one of the respective processors is configured to, in response to receiving multicast data, transmit an acknowledgment to another one of the processors.

> 
15. 根据权利要求1所述的处理系统，其中所述相应处理器中的至少一个处理器被配置为：响应于接收到多播数据，向所述处理器中的另一个处理器发送确认。




16. The processing system according to claim 1, comprising a first set of counters and a second set of counters for each of the plurality of processors, the first set of counters at the first processor including a respective counter representing multicast data received from each of a plurality of other said processors, and the second set of counters at the first processor including a counter representing multicast data requested by the first processor on behalf of others of the plurality of processors.

> 
16. 根据权利要求1所述的处理系统 (processing system)，包括针对多个处理器 (processors) 中的每一个的第一组计数器 (first set of counters) 和第二组计数器 (second set of counters)，所述第一处理器 (first processor) 处的所述第一组计数器包括分别表示从多个其他所述处理器中的每一个接收到的组播数据 (multicast data) 的相应计数器 (counter)，并且所述第一处理器处的所述第二组计数器包括表示由所述第一处理器代表所述多个处理器中的其他处理器请求的组播数据的计数器。




17. The processing system according to claim 1, wherein the packet distribution circuitry comprises a plurality of crossbar switches, each crossbar switch connecting a cache portion to the plurality of processors.

> 
17. 根据权利要求1所述的处理系统，其中，所述分组分发电路包括多个交叉开关 (crossbar switch)，每个交叉开关将缓存部分连接到所述多个处理器。




18. The processing system according to claim 1, wherein the packet distribution circuitry is configured to select a crossbar switch for transporting a packet including the requested data based on a destination identifier of the packet.

> 
18. 根据权利要求1所述的处理系统 (processing system)，其中，分组分发电路 (packet distribution circuitry) 被配置为基于分组 (packet) 的目的地标识符 (destination identifier) 选择交叉开关 (crossbar switch)，以传送包括所请求数据 (requested data) 的分组 (packet)。




19. The processing system according to claim 1, wherein the packet distribution circuitry is configured to write respective portions of the response data to the distributed shared memory of at least the one or more second ones of the plurality of processors.

> 
19. 根据权利要求1所述的处理系统，其中，所述分组分发电路被配置为将所述响应数据的各个部分写入所述多个处理器中至少所述一个或多个第二处理器的分布式共享存储器中。




20. The processing system according to claim 1, wherein the processing system comprises a graphics processing unit (GPU).

> 
20. 根据权利要求1所述的处理系统，其中所述处理系统包括图形处理器 (GPU)。




21. A system comprising at least one central processing unit (CPU) and at least one processing system according to claim 1.

> 
21. 一种系统，包括至少一个中央处理单元 (CPU) 和至少一个根据权利要求1所述的处理系统。
