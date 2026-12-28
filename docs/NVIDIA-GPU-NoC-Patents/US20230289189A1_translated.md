## (19) United States (12) Patent Application Publication BANGALORE PRABHAKAR et al.

(10) Pub. No.: US 2023/0289189 A1 (43) Pub. Date: Sep. 14, 2023

> 
(10) 公布号 (Pub. No.): US 2023/0289189 A1 (43) 公布日期 (Pub. Date): 2023年9月14日




(54) DISTRIBUTED SHARED MEMORY

> 
(54) 分布式共享内存 (Distributed Shared Memory)




(71) Applicant: NVIDIA Corporation, Santa Clara, CA (US)

> 
(71) 申请人：NVIDIA 公司，加利福尼亚州圣克拉拉 (US)




(72) Inventors: Prakash BANGALORE

> 
(72) 发明人 (Inventors)：Prakash BANGALORE




PRABHAKAR, San Jose, CA (US); Gentaro HIROTA, San Jose, CA (US); Ronny KRASHINSKY, Portola Valley,

> 
PRABHAKAR，加利福尼亚州圣何塞（美国）；Gentaro HIROTA，加利福尼亚州圣何塞（美国）；Ronny KRASHINSKY，波托拉谷，




CA (US); Ze LONG, San Jose, CA

> 
加利福尼亚州（美国）；Ze LONG，加利福尼亚州圣何塞




(US); Brian PHARRIS, Cary, NC

(US); Rajballav DASH, San Jose, CA

> 
（美国）；Rajballav DASH，加利福尼亚州圣何塞




(US); Jeff TUCKEY, Saratoga, CA

> 
（美国）；Jeff TUCKEY，加利福尼亚州萨拉托加




(US); Jerome F. DULUK, JR., Palo Alto, CA (US); Lacky SHAH, Los Altos Hills, CA (US); Luke DURANT, San Jose, CA (US); Jack

> 
(US)；Jerome F. DULUK, JR.，帕洛阿尔托，加利福尼亚州(US)；Lacky SHAH，洛斯阿尔托斯山，加利福尼亚州(US)；Luke DURANT，圣何塞，加利福尼亚州(US)；Jack




CHOQUETTE, Palo Alto, CA (US); Eric WERNESS, San Jose, CA (US); Naman GOVIL, Sunnyvale, CA (US); Manan PATEL, San Jose, CA (US); Shayani DEB, Seattle, WA (US); Sandeep NAVADA, San Jose, CA (US); John EDMONDSON, Arlington, MA (US); Greg PALMER, Cedar Park, TX (US); Wish GANDHI, Sunnyvale, CA (US); Ravi MANYAM, San Ramon, CA (US); Apoorv PARLE, San Jose, CA (US); Olivier GIROUX, Santa Clara, CA (US); Shirish GADRE, Fremont, CA (US); Steve HEINRICH, Madison, AL (US)

> 
CHOQUETTE，美国加利福尼亚州帕洛阿尔托 (Palo Alto, CA)；Eric WERNESS，美国加利福尼亚州圣何塞 (San Jose, CA)；Naman GOVIL，美国加利福尼亚州森尼韦尔 (Sunnyvale, CA)；Manan PATEL，美国加利福尼亚州圣何塞 (San Jose, CA)；Shayani DEB，美国华盛顿州西雅图 (Seattle, WA)；Sandeep NAVADA，美国加利福尼亚州圣何塞 (San Jose, CA)；John EDMONDSON，美国马萨诸塞州阿灵顿 (Arlington, MA)；Greg PALMER，美国得克萨斯州锡达帕克 (Cedar Park, TX)；Wish GANDHI，美国加利福尼亚州森尼韦尔 (Sunnyvale, CA)；Ravi MANYAM，美国加利福尼亚州圣拉蒙 (San Ramon, CA)；Apoorv PARLE，美国加利福尼亚州圣何塞 (San Jose, CA)；Olivier GIROUX，美国加利福尼亚州圣克拉拉 (Santa Clara, CA)；Shirish GADRE，美国加利福尼亚州弗里蒙特 (Fremont, CA)；Steve HEINRICH，美国阿拉巴马州麦迪逊 (Madison, AL)




(21) Appl. No.: 17/691,690

(22) Filed: Mar. 10, 2022

Publication Classification

(51) Int. Cl.

G06F 3/06 (2006.01)

(52) U.S. Cl.

CPC ............ G06F 3/064 (2013.01); G06F 3/0604 (2013.01); G06F 3/0679 (2013.01)

> 
CPC（合作专利分类 (Cooperative Patent Classification)）............ G06F 3/064 (2013.01); G06F 3/0604 (2013.01); G06F 3/0679 (2013.01)




(57)

## ABSTRACT

Distributed shared memory (DSMEM) comprises blocks of memory that are distributed or scattered across a processor (such as a GPU). Threads executing on a processing core local to one memory block are able to access a memory block local to a different processing core. In one embodiment, shared access to these DSMEM allocations distributed across a collection of processing cores is implemented by communications between the processing cores. Such distributed shared memory provides very low latency memory access for processing cores located in proximity to the memory blocks, and also provides a way for more distant processing cores to also access the memory blocks in a manner and using interconnects that do not interfere with the processing cores' access to main or global memory such as hacked by an L2 cache. Such distributed shared memory supports cooperative parallelism and strong scaling across multiple processing cores by permitting data sharing and communications previously possible only within the same processing core.

> 
分布式共享内存 (DSMEM) 包括分布或分散在处理器（例如图形处理器 (GPU)）各处的内存块。在与一个内存块同处本地的处理核心 (processing core) 上执行的线程能够访问位于不同处理核心本地的内存块。在一个实施例中，对这些分布在一组处理核心上的 DSMEM 分配的共享访问通过处理核心之间的通信来实现。此类分布式共享内存为位于内存块附近的处理核心提供极低延迟的内存访问，并且还为更远的处理核心提供一种访问这些内存块的方式，该方式所使用的互连 (interconnects) 不会干扰处理核心对主内存或全局内存 (global memory)（例如由二级缓存 (L2 cache) 作为后备）的访问。此类分布式共享内存通过允许此前仅能在同一处理核心内实现的数据共享和通信，支持跨多个处理核心的协作并行 (cooperative parallelism) 和强扩展 (strong scaling)。




![0_297_1306_1186_907_0.jpg](images/US20230289189A1/0_297_1306_1186_907_0.jpg)

![1_228_423_1222_1609_-1.jpg](images/US20230289189A1/1_228_423_1222_1609_-1.jpg)

FIG. 1A

US 2023/0289189 A1

![2_281_1288_1197_762_-1.jpg](images/US20230289189A1/2_281_1288_1197_762_-1.jpg)

Strong scaling

![2_409_365_747_742_-1.jpg](images/US20230289189A1/2_409_365_747_742_-1.jpg)

Sep. 14, 2023 Sheet 2 of 37 US 2023/02

> 
2023年9月14日 第2页，共37页 US 2023/02




US 2023/0289189 A1

![3_243_497_1179_1450_-1.jpg](images/US20230289189A1/3_243_497_1179_1450_-1.jpg)

PE = Polymorph Engine

FIG. 2A

______________________________________________________________________________________________________________________________________________

![4_328_246_1025_1946_0.jpg](images/US20230289189A1/4_328_246_1025_1946_0.jpg)

FIG. 2B

MC = Memory Controller

![5_248_288_1277_1783_0.jpg](images/US20230289189A1/5_248_288_1277_1783_0.jpg)

FIG. 2C

![6_333_313_985_1804_-1.jpg](images/US20230289189A1/6_333_313_985_1804_-1.jpg)

FIG. 3

Prior Art GPU Hardware Partitions

> 
现有技术GPU硬件分区




![7_302_283_1179_1903_0.jpg](images/US20230289189A1/7_302_283_1179_1903_0.jpg)

FIG. 5 Prior Art uGPU Partitions

> 
图5 现有技术 (Prior Art) uGPU 分区 (Partitions)




![8_290_678_1107_1489_0.jpg](images/US20230289189A1/8_290_678_1107_1489_0.jpg)

![9_313_234_1164_1959_0.jpg](images/US20230289189A1/9_313_234_1164_1959_0.jpg)

![10_357_189_1101_2028_0.jpg](images/US20230289189A1/10_357_189_1101_2028_0.jpg)

![11_287_708_1138_1032_-1.jpg](images/US20230289189A1/11_287_708_1138_1032_-1.jpg)

Strong Scaling

FIG. 8

![12_253_726_1165_977_-1.jpg](images/US20230289189A1/12_253_726_1165_977_-1.jpg)

Example Prior Art CTA Hierarchy

> 
示例现有技术协作线程阵列 (CTA) 层级结构




All CTAs in a grid run on same GPU but may run on different SMs

> 
一个网格 (grid) 内的所有协作线程阵列 (CTA) 都在同一个图形处理器 (GPU) 上运行，但可能运行在不同的流式多处理器 (SM) 上




![13_403_300_1027_1848_-1.jpg](images/US20230289189A1/13_403_300_1027_1848_-1.jpg)

Mapping Onto GPU Hardware Partitions

> 
映射到 GPU 硬件分区




![14_282_588_1201_1269_0.jpg](images/US20230289189A1/14_282_588_1201_1269_0.jpg)

![15_251_374_478_1698_-1.jpg](images/US20230289189A1/15_251_374_478_1698_-1.jpg)

FIG. 11A

(Prior Art)

![15_874_375_575_1700_-1.jpg](images/US20230289189A1/15_874_375_575_1700_-1.jpg)

FIG. 11B

![16_284_810_1116_1279_-1.jpg](images/US20230289189A1/16_284_810_1116_1279_-1.jpg)

12(3). GPU_CGAs

12(4). GPU_CGAs of GPC_CGAs

FIG. 12

IV 6816870/E707 SN New Grid Types

> 
IV 6816870/E707 SN 新网格类型 (New Grid Types)




![17_399_802_700_847_-1.jpg](images/US20230289189A1/17_399_802_700_847_-1.jpg)

FIG. 12A

Example: CTA C $(X, Y, Z) = (7,3,0)$ CgaCtald = 4

> 
示例：协作线程阵列 (CTA) C $(X, Y, Z) = (7,3,0)$ CgaCtald = 4




![18_263_450_1228_1537_-1.jpg](images/US20230289189A1/18_263_450_1228_1537_-1.jpg)

![19_260_273_1153_1843_-1.jpg](images/US20230289189A1/19_260_273_1153_1843_-1.jpg)

FIG. 14B

Patent Application Publication

> 
专利申请公开 (Patent Application Publication)




![20_220_367_1340_1605_0.jpg](images/US20230289189A1/20_220_367_1340_1605_0.jpg)

FIG. 15A

![21_311_207_1160_2012_0.jpg](images/US20230289189A1/21_311_207_1160_2012_0.jpg)

![22_425_370_913_1467_0.jpg](images/US20230289189A1/22_425_370_913_1467_0.jpg)

Fig 15C-1

![23_247_895_1271_867_-1.jpg](images/US20230289189A1/23_247_895_1271_867_-1.jpg)

FIG. 15C-2

US 2023/0289189 A1

![24_412_402_939_1616_0.jpg](images/US20230289189A1/24_412_402_939_1616_0.jpg)

شك\{ أو لي

speə.ru] speə.ru] SPEQUI speə.ru] speә.ru] speə.ru] speə.ru] speə.ru]

> 
speə.ru] speə.ru] SPEQUI speə.ru] speә.ru] speə.ru] speə.ru] speə.ru]




VLD VLD V10 VLD VLD VLD VLD VLD

> 
VLD VLD V10 VLD VLD VLD VLD VLD




1 集

WIWSA VIX WJWSO VLO WIWSA VIS WIWSA VIS WJWSO VLO WJWSO VLO WJWSO VLO WJWSO VLO

> 
WIWSA VIX WJWSO VLO WIWSA VIS WIWSA VIS WJWSO VLO WJWSO VLO WJWSO VLO WJWSO VLO




VIS VIS

WISA I A UND AND AND AND

![26_339_561_974_1325_-1.jpg](images/US20230289189A1/26_339_561_974_1325_-1.jpg)

FIG. 17C

![27_449_357_736_1734_-1.jpg](images/US20230289189A1/27_449_357_736_1734_-1.jpg)

FIG. 18

![28_288_740_1097_962_-1.jpg](images/US20230289189A1/28_288_740_1097_962_-1.jpg)

FIG. 19

Launch/allocate DSMEM

DSMEM/Exit

![29_553_1578_37_35_-1.jpg](images/US20230289189A1/29_553_1578_37_35_-1.jpg)

CTAO CTAO

CTA1 CTA1

- -

-

-

CTAN CTAN

Barrier holds up Barrier holds up

> 
屏障 (barrier) 阻塞 屏障 (barrier) 阻塞




any CTA from any CTA from

accessing DSMEM exiting until all

> 
访问分布式共享内存 (DSMEM) 退出直到所有




until all CTA CTAs are finished

> 
直到所有 CTA CTAs 均完成




DSMEM segments accessing DSMEM

> 
访问 DSMEM 的 DSMEM 段 (DSMEM segments)




are allocated

segments of other CTAs (or finished executing)

> 
其他 CTA 的分段（或已完成执行）




FIG. 20

![30_225_250_1317_1964_0.jpg](images/US20230289189A1/30_225_250_1317_1964_0.jpg)

![31_283_420_1094_1592_-1.jpg](images/US20230289189A1/31_283_420_1094_1592_-1.jpg)

FIG. 21A-1

![32_244_189_1290_2012_0.jpg](images/US20230289189A1/32_244_189_1290_2012_0.jpg)

FIG. 21C

![33_230_519_1259_1196_-1.jpg](images/US20230289189A1/33_230_519_1259_1196_-1.jpg)

![34_227_421_1231_1325_-1.jpg](images/US20230289189A1/34_227_421_1231_1325_-1.jpg)

FIG. 21D

![35_313_231_1033_1967_0.jpg](images/US20230289189A1/35_313_231_1033_1967_0.jpg)

![36_523_291_950_1738_0.jpg](images/US20230289189A1/36_523_291_950_1738_0.jpg)

FIG. 23A

![37_426_491_992_1173_0.jpg](images/US20230289189A1/37_426_491_992_1173_0.jpg)

FIG. 23B

1

## DISTRIBUTED SHARED MEMORY

## CROSS-REFERENCES TO RELATED APPLICATIONS

[0001] This application is related to the following commonly-assigned copending US patent applications, the entire contents of each of which is incorporated herein by reference for all purposes:

> 
[0001] 本申请与以下共同受让且共同待决的美国专利申请相关，其全部内容通过引用整体并入本文，用于所有目的：




[0002] U.S. application Ser. No. 17/691,621 (Atty. Dkt. No. 6610-92//20-AU-0519US01) filed Mar. 10, 2022, titled "Cooperative Group Arrays";

> 
[0002] 2022年3月10日提交的题为“协作组阵列 (Cooperative Group Arrays)”的美国申请第17/691,621号（代理人案卷号 6610-92//20-AU-0519US01）；




[0003] U.S. application Ser. No. 17/691,276 (Atty. Dkt. No. 6610-91//20-SC-0403US01) filed Mar. 10, 2022, titled "Method And Apparatus For Efficient Access To Multidimensional Data Structures And/Or Other Large Data Blocks";

> 
[0003] 美国申请序列号 17/691,276（代理人案卷号 (Atty. Dkt. No.) 6610-91//20-SC-0403US01），于2022年3月10日提交，题为“用于高效访问多维数据结构和/或其他大型数据块的方法和装置”；




[0004] U.S. application Ser. No. 17/691,759 (Atty. Dkt. No. 6610-94//20-SC-0549US01) filed Mar. 10, 2022, titled "Virtualizing Hardware Processing Resources in a Processor";

> 
[0004] 2022年3月10日提交的美国申请第17/691,759号（代理人案卷号：6610-94//20-SC-0549US01），标题为“处理器中硬件处理资源的虚拟化 (Virtualizing Hardware Processing Resources in a Processor)”；




[0005] U.S. application Ser. No. 17/691,288 (Atty. Dkt. No. 6610-97//20-SC-0612US01) filed Mar. 10, 2022, titled "Programmatically Controlled Data Multicasting Across Multiple Compute Engines";

> 
[0005] 美国申请第 17/691,288 号（代理人案卷号 (Attorney Docket No.)：6610-97//20-SC-0612US01），于 2022 年 3 月 10 日提交，名称为“跨多个计算引擎 (compute engine) 的程序化控制数据多播 (data multicasting)（Programmatically Controlled Data Multicasting Across Multiple Compute Engines）”；




[0006] U.S. application Ser. No. 17/691,296 (Atty. Dkt. No. 6610-98//20-SH-0601US01) filed Mar. 10, 2022, titled "Hardware Accelerated Synchronization With Asynchronous Transaction Support";

> 
[0006] 美国申请序列号 17/691,296（代理人案卷号 6610-98//20-SH-0601US01），于2022年3月10日提交，题为“具有异步事务支持的硬件加速同步 (Hardware Accelerated Synchronization With Asynchronous Transaction Support)”；




[0007] U.S. application Ser. No. 17/691,303 (Atty. Dkt. No. 6610-99//20-WE-0607US01) filed Mar. 10, 2022, titled "Fast Data Synchronization In Processors And Memory";

> 
[0007] 2022年3月10日提交的美国申请第17/691,303号（代理人案卷号6610-99//20-WE-0607US01），题为“处理器和存储器中的快速数据同步 (Fast Data Synchronization In Processors And Memory)”；




[0008] U.S. application Ser. No. 17/691,406 (Atty. Dkt. No. 6610-102//21-DU-0028US01) filed Mar. 10, 2022, titled "Efficient Matrix Multiply and Add with a Group of Warps";

> 
[0008] 美国申请序列号 17/691,406（代理人案卷号 6610-102//21-DU-0028US01），于2022年3月10日提交，标题为“利用一组线程束 (warp) 的高效矩阵乘加”；




[0009] U.S. application Ser. No. 17/691,872 (Atty. Dkt. No. 6610-104//21-SC-0064US01) filed Mar. 10, 2022, titled "Techniques for Scalable Load Balancing of Thread Groups in a Processor";

> 
[0009] 于2022年3月10日提交的、标题为“处理器中线程组的可扩展负载均衡技术 (Techniques for Scalable Load Balancing of Thread Groups in a Processor)”的美国申请序列号第17/691,872号（代理人案卷号 6610-104//21-SC-0064US01）；




[0010] U.S. application Ser. No. 17/691,808 (Atty. Dkt. No. 6610-106//21-SC-1493US01) filed Mar. 10, 2022, titled "Flexible Migration of Executing Software Between Processing Components Without Need For Hardware Reset"; and

> 
[0010] 美国申请序列号第17/691,808号（代理人案卷号6610-106//21-SC-1493US01），于2022年3月10日提交，标题为“无需硬件重置即可在处理组件之间灵活迁移正在执行的软件”；以及




[0011] U.S. application Ser. No. 17/691,422 (Atty. Dkt. No. 6610-115//20-SC-0403US02) filed Mar. 10, 2022, titled "Method And Apparatus For Efficient Access To Multidimensional Data Structures And/Or Other Large Data Blocks".

> 
[0011] 美国申请序列号 17/691,422（律师案卷号 6610-115//20-SC-0403US02），于2022年3月10日提交，标题为“用于高效访问多维数据结构和/或其他大型数据块的方法和装置”。




## STATEMENT REGARDING FEDERALLY SPONSORED RESEARCH OR DEVELOPMENT

[0012] None.

## BACKGROUND & SUMMARY

[0013] Users want deep learning and high performance computing (HPC) compute programs to continue to scale as graphics processing unit (GPU) technology improves and the number of processing core units increases per chip with each generation. What is desired is a faster time to solution for a single application, not scaling only by running $\mathrm{N}$ independent applications.

> 
[0013] 用户希望，随着图形处理器 (graphics processing unit, GPU) 技术的改进以及每代芯片上处理核心单元 (processing core units) 数量的增加，深度学习 (deep learning) 和高性能计算 (high performance computing, HPC) 计算程序能够继续扩展 (scale)。人们期望的是单个应用 (single application) 更快的求解时间 (time to solution)，而不是仅通过运行 $\mathrm{N}$ 个独立应用 (independent applications) 来实现扩展。




[0014] FIG. 1A shows example deep learning (DL) networks comprising long chains of sequentially-dependent compute-intensive layers. Each layer is calculated using operations such as e.g., multiplying input activations against a matrix of weights to produce output activations. The layers are typically parallelized across a GPU or cluster of GPUs by dividing the work into output activation tiles each representing the work one processing core will process.

> 
[0014] 图1A展示了示例性的深度学习 (DL) 网络，其包含由顺序依赖的计算密集型层组成的长链。每一层通过诸如将输入激活值与权重矩阵相乘来生成输出激活值等操作进行计算。这些层通常通过将工作划分为输出激活值瓦片 (tile) 的方式在GPU或GPU集群上并行化，每个瓦片代表一个处理核心将处理的工作。




[0015] Due to the potentially massive number of computations deep learning requires, faster is usually the goal. And it makes intuitive sense that performing many computations in parallel will speed up processing as compared to performing all those computations serially. In fact, the amount of performance benefit an application will realize by running on a given GPU implementation typically depends entirely on the extent to which it can be parallelized. But there are different approaches to parallelism.

> 
[0015] 由于深度学习所需的计算量可能极为庞大，因此通常以更快为目标。相比串行执行所有计算，并行执行大量计算能够加速处理，这在直觉上是合理的。事实上，应用程序在给定GPU实现上运行所获得的性能收益大小，通常完全取决于其可并行化的程度。但并行化存在不同的方法。




[0016] Conceptually, to speed up a process, one might have each parallel processor perform more work or one might instead keep the amount of work on each parallel processor constant and add more processors. Consider an effort to repave a highway several miles long. You as the project manager want the repaving job done in the shortest amount of time in order to minimize traffic disruption. It is obvious that the road repaving project will complete more quickly if you have several crews working in parallel on different parts of the road. But which approach will get the job done more quickly - asking each road crew to do more work, or adding more crews each doing the same amount of work? It turns out that the answer depends on the nature of the work and the resources used to support the work.

> 
[0016] 从概念上讲，为了加速一个进程 (process)，一种做法可能是让每个并行处理器 (parallel processor) 承担更多工作，或者也可以保持每个并行处理器上的工作量不变，并增加更多处理器。设想一项为长达数英里的公路重新铺设路面的工程。作为项目经理，你希望以最短时间完成重新铺设工作，以尽量减少交通中断。显然，如果有多个道路施工队在道路的不同部分并行作业，道路重新铺设工程将更快完成。但哪种方法能更快完成工作——要求每个道路施工队做更多工作，还是增加更多施工队，且每个施工队做相同量的工作？事实证明，答案取决于工作的性质以及用于支持该工作的资源。




[0017] Computer scientists refer to the first approach as "weak scaling" and the second approach as "strong scaling." The weak scaling example of FIG. 1B shows the activation tile each processing core runs growing in size, signifying that each processing core does more work. The strong scaling example of FIG. 1C meanwhile keeps the amount of work each processing core performs constant (a fixed size network is indicated by a fixed tile size) and increases the number of processing cores operating in parallel (as indicated by the ellipsis). An application that exhibits linear strong scaling has a speedup equal to the number of processors used. See https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html; https://hpc-wiki.info/hpc/Scaling_tests.For some applications such as DL training, the problem size will generally remain constant and hence only strong scaling is applicable.

> 
[0017] 计算机科学家将第一种方法称为“弱扩展 (weak scaling)”，将第二种方法称为“强扩展 (strong scaling)”。图1B的弱扩展示例显示每个处理核心 (processing core) 运行的激活瓦片 (activation tile) 大小在增长，表明每个处理核心做更多的工作。与此同时，图1C的强扩展示例保持每个处理核心执行的工作量不变（固定大小的网络由固定瓦片大小表示），并增加并行运行的处理核心数量（如省略号所示）。表现出线性强扩展的应用程序具有与所用处理器数量相等的加速比 (speedup)。参见 https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html；https://hpc-wiki.info/hpc/Scaling_tests。对于某些应用，例如深度学习 (DL) 训练，问题规模通常保持不变，因此仅适用强扩展。




[0018] Users of such applications thus typically want strong scaling, which means a single application can achieve higher performance without having to change its workload-for instance, by increasing its batch size to create more inherent parallelism. Users also expect increased speed performance when running existing (e.g., recompiled) applications on new, more capable GPU platforms offering more parallel processors. As detailed below, GPU development has met or even exceeded the expectations of the marketplace in terms of more parallel processors and more coordination/cooperation between increased numbers of parallel execution threads running on those parallel processors - but further performance improvements to achieve strong scaling are still needed.

> 
[0018] 因此，此类应用的用户通常希望实现强扩展 (strong scaling)，这意味着单个应用无需更改其工作负载 (workload) 即可获得更高的性能——例如，通过增加其批大小 (batch size) 来创造更多固有并行性。当在提供更多并行处理器 (parallel processors) 的、能力更强的新 GPU 平台上运行现有（例如重新编译的）应用时，用户也期望获得更高的运行速度。如下文详述，在更多并行处理器以及在这些并行处理器上运行的、数量增加的并行执行线程 (parallel execution threads) 之间实现更多协调/协作 (coordination/cooperation) 方面，GPU 的发展已经达到甚至超过了市场预期——但实现强扩展仍需进一步的性能提升。




[0019] Increased GPU Computation Parallelism and Complexity

> 
[0019] 提高GPU计算并行性与复杂性




[0020] Over the years, GPU hardware has become increasingly more complex and capable to achieve increased parallelism. For example, FIG. 2A shows an older GPU architecture providing a streaming execution model with 16 streaming multiprocessors ("SMs") in clusters (GPCs) of four SMs each, with each SM representing a substantial portion of the GPU real estate. In contrast, the FIG. 2B illustration of the semiconductor substrate layout of a more recent GPU shows a dramatic increase in parallel computation ability including a very large number of (e.g., 128 or more) SMs each representing only a small portion of the GPU semiconductor substrate real estate - with both math computation hardware and number of parallel processing cores within each SM also growing over time.

> 
[0020] 多年来，GPU硬件变得日益复杂和强大，以实现更高的并行性。例如，图2A展示了一种较旧的GPU架构，提供流式执行模型，其中16个流式多处理器（“SM”）分布在四个SM为一组的集群（GPC）中，每个SM占据GPU晶片面积的很大一部分。相比之下，图2B所示的一种更近期GPU的半导体基板布局图示显示了并行计算能力的显著提升，包括非常大量的（例如128个或更多）SM，每个仅占GPU半导体基板面积的一小部分——并且每个SM内部的数学计算硬件和并行处理核心数量也随时间不断增长。




[0021] FIG. 2C shows an example architectural diagram of a modern SM including advanced compute hardware capabilities comprising many parallel math cores including multiple tensor cores in addition to texture processing units. For example, as of this writing, the 2017 NVIDIA Volta GV100 SM is partitioned into four processing blocks, each with 16 FP32 Cores, 8 FP64 Cores, 16 INT32 Cores, two mixed-precision Tensor Cores for deep learning matrix arithmetic, an L0 instruction cache, one warp scheduler, one dispatch unit, and a 64 KB Register File and future GPU designs are likely to continue this trend. Such increased compute parallelism enables dramatic decreases in compute processing time.

> 
[0021] 图 2C 展示了一种现代流式多处理器 (SM) 的示例架构图，其包括先进的计算硬件能力，这些能力包含许多并行数学核心 (math core)，除纹理处理单元 (texture processing unit) 外，还包括多个张量核心 (Tensor Core)。例如，截至本文撰写时，2017 年的 NVIDIA Volta GV100 流式多处理器 (SM) 被划分为四个处理块，每个处理块包含 16 个 FP32 核心、8 个 FP64 核心、16 个 INT32 核心、两个用于深度学习矩阵算术的混合精度张量核心、一个 L0 指令缓存、一个线程束调度器 (warp scheduler)、一个分派单元 (dispatch unit) 以及一个 64 KB 寄存器文件 (Register File)，而未来的 GPU 设计很可能延续这一趋势。这种增强的计算并行性能够显著缩短计算处理时间。




[0022] Meanwhile, FIGS. 3 and 4 illustrate that modern GPUs may provide a variety of different hardware partitions and hierarchies. In these examples, SMs within a GPU may themselves be grouped into larger functional units. For example, Graphics Processing Clusters (GPCs) of a GPU may comprise plural Texture Processing Clusters (TPCs) and an additional array of Streaming Multiprocessors (SMs) (e.g., for compute capabilities) along with other supporting hardware such as ray tracing units for real time ray tracing acceleration. Each SM in turn may be partitioned into plural independent processing blocks, each with one or several different kinds of cores (e.g., FP32, INT32, Tensor, etc.), a warp scheduler, a dispatch unit, and a local register file as reflected in FIG. 2C.

> 
[0022] 同时，图3和图4说明，现代GPU可提供多种不同的硬件分区和层级结构。在这些示例中，GPU内的SM本身可被分组为更大的功能单元。例如，GPU的图形处理集群 (Graphics Processing Clusters, GPC) 可包括多个纹理处理集群 (Texture Processing Clusters, TPC) 以及额外的流式多处理器 (Streaming Multiprocessors, SM) 阵列（例如用于计算能力），连同其他支持硬件，如用于实时光线追踪加速的光线追踪单元。每个SM又可被划分为多个独立的处理块，每个处理块具有一种或几种不同类型的核心（例如FP32、INT32、Tensor等）、一个线程束调度器、一个分派单元以及一个本地寄存器文件，如图2C所示。




[0023] FIGS. 5 and 5A show how some GPU implementations (e.g., NVIDIA Ampere) may enable plural partitions that operate as micro GPUs such as $\mu \mathrm{GPU}0$ and $\mu \mathrm{GPU}1$ , where each micro GPU includes a portion of the processing resources of the overall GPU. When the GPU is partitioned into two or more separate smaller μGPUs for access by different clients, resources - including the physical memory devices 165 such as local L2 cache memories-are also typically partitioned. For example, in one design, a first half of the physical memory devices 165 coupled to uGPU0 may correspond to a first set of memory partition locations and a second half of the physical memory devices 165 coupled to uGPU1 may correspond to a second set of memory partition locations. Performance resources within the GPU are also partitioned according to the two or more separate smaller processor partitions. The resources may include level two cache (L2) resources 170 and processing resources 160 . One embodiment of such a Multi-Instance GPU ("MIG") feature allows the GPU to be securely partitioned into many separate GPU Instances for CUDA ("Compute Unified Device Architecture") applications, providing multiple users with separate GPU resources to accelerate their respective applications.

> 
[0023] 图5和图5A示出了一些GPU（图形处理器 (Graphics Processing Unit)）实现（例如，NVIDIA Ampere）如何可以启用多个分区（partition），这些分区作为微型GPU（micro GPU）运行，例如 $\mu \mathrm{GPU}0$ 和 $\mu \mathrm{GPU}1$，其中每个微型GPU包括整体GPU的处理资源（processing resource）的一部分。当GPU被划分为两个或更多个独立的更小μGPU以供不同客户端（client）访问时，资源——包括物理存储设备（physical memory device）165，诸如本地L2缓存（L2 cache）存储器——通常也被分区。例如，在一种设计中，耦合到uGPU0的物理存储设备165的第一半可以对应于第一组存储器分区位置（memory partition location），并且耦合到uGPU1的物理存储设备165的第二半可以对应于第二组存储器分区位置。GPU内的性能资源（performance resource）也根据两个或更多个独立的更小处理器分区（processor partition）进行分区。所述资源可以包括二级缓存（L2 cache）资源170和处理资源160。这种多实例GPU（Multi-Instance GPU, “MIG”）特性的一种实施例允许将GPU安全地划分为许多独立的GPU实例（GPU Instance），以供CUDA（“统一计算设备架构” (Compute Unified Device Architecture)）应用使用，从而为多个用户提供独立的GPU资源以加速其各自的应用。




[0024] For more information on such prior GPU hardware and how it has advanced, see for example U.S. Pat. Nos. 8,112,614; 7,506,134; 7,836,118; 7,788,468; U.S. Ser. No. 10/909,033; US20140122809; Lindholm et al, "NVIDIA Tesla: A Unified Graphics and Computing Architecture," IEEE Micro (2008); https://docs.nvidia.com/cuda/parallel-thread-execution/index.html (retrieved 2021); Choquette et al, "Volta: Performance and Programmability", IEEE Micro (Volume: 38, Issue: 2, March/April 2018), DOI: 10.1109/ MM.2018.022071134.

> 
[0024] 关于此类现有 GPU 硬件及其发展情况的更多信息，参见例如美国专利号 8,112,614；7,506,134；7,836,118；7,788,468；美国申请号 10/909,033；US20140122809；Lindholm 等人，“NVIDIA Tesla：统一的图形与计算架构”，IEEE Micro (2008)；https://docs.nvidia.com/cuda/parallel-thread-execution/index.html（检索于 2021 年）；Choquette 等人，“Volta：性能与可编程性”，IEEE Micro（第 38 卷，第 2 期，2018 年 3 月/4 月），DOI：10.1109/MM.2018.022071134。




[0025] Cooperative Groups API Software Implementation [0026] To take advantage of increased parallelism offered by modern GPUs, NVIDIA in CUDA Version 9 introduced a software-based "Cooperative Groups" API for defining and synchronizing groups of threads in a CUDA program to allow kernels to dynamically organize groups of threads. See e.g., https://developer.nvidia.com/blog/cooperative-groups/ (retrieved 2021); https://developer.nvidia.com/blog/cuda-9- features-revealed/(retrieved 2021); Bob Crovella et al, "Cooperative Groups" (09/17/2020), https://vimeo.com/ 461821629; US2020/0043123.

> 
[0025] 协作组 (Cooperative Groups) API 软件实现 [0026] 为了利用现代图形处理器 (GPU) 所提供的增强并行性，NVIDIA 在 CUDA 版本 9 中引入了一种基于软件的“协作组 (Cooperative Groups)” API，用于在 CUDA 程序中定义和同步线程组，以便内核 (kernel) 动态组织线程组。参见例如，https://developer.nvidia.com/blog/cooperative-groups/（2021 年检索）；https://developer.nvidia.com/blog/cuda-9- features-revealed/（2021 年检索）；Bob Crovella 等人，“Cooperative Groups”（09/17/2020），https://vimeo.com/ 461821629；US2020/0043123。




[0027] Before Cooperative Groups API, both execution control (i.e., thread synchronization) and inter-thread communication were generally limited to the level of a thread block (also called a "cooperative thread array" or "CTA") executing on one SM. The Cooperative Groups API extended the CUDA programming model to describe synchronization patterns both within and across a grid (see FIG. 8 discussed below) or across multiple grids and thus potentially (depending on hardware platform) spanning across devices or multiple devices.

> 
[0027] 在协作组 (Cooperative Groups) API 之前，执行控制（即线程同步）和线程间通信通常都限于在一个流式多处理器 (SM) 上执行的线程块（也称为“协作线程阵列 (cooperative thread array)”或“CTA”）这一层级。协作组 API 将 CUDA 编程模型 (CUDA programming model) 扩展到能够描述网格 (grid) 内和跨网格（参见下文讨论的图 8）或跨多个网格的同步模式 (synchronization patterns)，并因此可能（取决于硬件平台）跨越设备或多个设备。




[0028] The Cooperative Groups API provides CUDA device code APIs for defining, partitioning, and synchronizing groups of threads - where "groups" are programmable and can extend across thread blocks. The Cooperative Groups API also provides host-side APIs to launch grids whose threads are all scheduled by software-based scheduling to be launched concurrently. These Cooperative Groups API primitives enable additional patterns of cooperative parallelism within CUDA, including producer-consumer parallelism and global synchronization across an entire thread grid or even across multiple GPUs, without requiring hardware changes to the underlying GPU platforms. For example, the Cooperative Groups API provides a grid-wide (and thus often device-wide) synchronization barrier ("grid.sync( )") that can be used to prevent threads within the grid group from proceeding beyond the barrier until all threads in the defined grid group have reached that barrier. Such device-wide synchronization is based on the concept of a grid group ("grid_group") defining a set of threads within the same grid, scheduled by software to be resident on the device and schedulable on that device in such a way that each thread in the grid group can make forward progress. Thread groups could range in size from a few threads (smaller than a warp) to a whole thread block, to all thread blocks in a grid launch, to grids spanning multiple GPUs. Newer GPU platforms such as NVIDIA Pascal and Volta GPUs enable grid-wide and multi-GPU synchronizing groups, and Volta's independent thread scheduling enables significantly more flexible selection and partitioning of thread groups at arbitrary cross-warp and sub-warp granularities.

> 
[0028] 协作组 API (Cooperative Groups API) 提供 CUDA 设备代码 API (CUDA device code APIs)，用于定义、划分和同步线程组——其中“组 (group)”是可编程的，并可跨越线程块 (thread block) 扩展。协作组 API 还提供主机侧 API (host-side APIs)，用于启动其线程均由基于软件的调度 (software-based scheduling) 安排为并发启动的网格 (grid)。这些协作组 API 原语 (Cooperative Groups API primitives) 可在 CUDA 中启用额外的协作并行 (cooperative parallelism) 模式，包括生产者-消费者并行 (producer-consumer parallelism) 以及跨整个线程网格 (thread grid) 甚至跨多个 GPU 的全局同步 (global synchronization)，而无需对底层 GPU 平台进行硬件更改。例如，协作组 API 提供网格范围 (grid-wide)（因而通常是设备范围 (device-wide)）的同步屏障 ("grid.sync( )")，可用于阻止网格组 (grid group) 内的线程越过该屏障，直到所定义网格组中的所有线程都到达该屏障。此类设备范围同步基于网格组 ("grid_group") 的概念，该网格组定义同一网格中的一组线程，由软件调度为驻留在设备上并可在该设备上调度，使得网格组中的每个线程都能取得前向推进 (forward progress)。线程组 (thread group) 的大小范围可从少量线程（小于一个线程束 (warp)）到整个线程块，到一个网格启动 (grid launch) 中的所有线程块，再到跨多个 GPU 的网格。较新的 GPU 平台（如 NVIDIA Pascal 和 Volta GPU）支持网格范围和跨 GPU 的同步组 (synchronizing groups)，而 Volta 的独立线程调度 (independent thread scheduling) 则支持在任意跨线程束和子线程束粒度 (cross-warp and sub-warp granularities) 上显著更灵活地选择和划分线程组。




[0029] The Cooperative Groups API thus provided for cooperative/collaborative threads across or even beyond a grid, but had certain limitations. For example, Cooperative Groups API used software rather than hardware to provide concurrent execution. Without concurrency guarantees on the hardware level, additional API calls were typically necessary to assess GPU occupancy in order to predict whether a grid group could launch - and determining SM occupancy was thus in many cases left up to the software application. Additionally, while certain hardware support for system-wide synchronization/memory barriers were provided on some platforms, high performance mechanisms for efficiently sharing data bandwidth across thread blocks running on different SMs and thus across a device or devices were lacking. As one significant example, the inability to leverage data reads efficiently across multiple SMs often would result in redundant data retrievals - creating performance bottlenecks in which data bandwidth could not keep up with computation bandwidth. Because the Cooperative Groups API was software based, it could not solve these challenges on the hardware level. See e.g., Zhang et al, A Study of Single and Multi-device Synchronization Methods in NVIDIA GPUs, (arXiv:2004.05371v1 [cs.DC] 11 Apr. 2020); Lustig et al, "A Formal Analysis of the NVIDIA PTX Memory Consistency Model", Proceedings of the Twenty-Fourth International Conference on Architectural Support for Programming Languages and Operating Systems, Pages 257-270 (April 2019) https://doi.org/10.1145/3297858.3304043; Weber et al, "Toward a Multi-GPU Implementation of the Modular Integer GCD Algorithm Extended Abstract" ICPP 2018, August 13-16, Eugene, Oreg. USA (ACM 2018); Jog et al, "OWL: Cooperative Thread Array Aware Scheduling Techniques for Improving GPGPU Performance" (ASPLOS'13, March 16-20, 2013, Houston, Tex., USA).

> 
[0029] 因此，协作组API为跨网格甚至超出网格的协作/协同线程提供了支持，但存在某些限制。例如，协作组API使用软件而非硬件来提供并发执行。在没有硬件级并发保证的情况下，通常需要额外的API调用来评估GPU占用率，以预测网格组是否可以启动——因此在许多情况下，确定SM占用率被留给了软件应用程序。此外，虽然某些平台提供了对系统级同步/内存屏障的某些硬件支持，但缺乏用于在不同SM上运行的线程块之间、从而跨一个或多个设备高效共享数据带宽的高性能机制。作为一个重要的例子，无法在多个SM之间高效利用数据读取通常会导致冗余的数据检索——造成性能瓶颈，其中数据带宽无法跟上计算带宽。由于协作组API是基于软件的，它无法在硬件层面解决这些挑战。参见例如，Zhang等人，A Study of Single and Multi-device Synchronization Methods in NVIDIA GPUs，（arXiv:2004.05371v1 [cs.DC] 2020年4月11日）；Lustig等人，“A Formal Analysis of the NVIDIA PTX Memory Consistency Model”，Proceedings of the Twenty-Fourth International Conference on Architectural Support for Programming Languages and Operating Systems，第257-270页（2019年4月）https://doi.org/10.1145/3297858.3304043；Weber等人，“Toward a Multi-GPU Implementation of the Modular Integer GCD Algorithm Extended Abstract” ICPP 2018，2018年8月13-16日，美国俄勒冈州尤金（ACM 2018）；Jog等人，“OWL: Cooperative Thread Array Aware Scheduling Techniques for Improving GPGPU Performance”（ASPLOS'13，2013年3月16-20日，美国德克萨斯州休斯顿）。




## [0030] Prior "Shared Memory"

[0031] In certain prior GPU architectures, each SM included a local, on-chip read/write memory that was private to and considered part of the SM and could be shared among the multiplicity of threads executing on the SM. For example, the SM's shared memory could contain a register file and/or a scratchpad memory and/or a memory that could be allocated as "shared memory" or L1 cache memory. Any Compute thread or warp executing on the SM could access this "shared memory" using instructions such as LDS (Load From shared memory), STS (Store to shared memory), or ATOMS (perform an atomic memory access to shared memory). See e.g., US20210124582.

> 
[0031] 在某些现有 GPU 架构中，每个流式多处理器 (SM) 包括一个本地片上读写存储器，该存储器为 SM 私有且被视为 SM 的一部分，并可在 SM 上执行的多个线程之间共享。例如，SM 的共享存储器 (shared memory) 可包含寄存器文件 (register file) 和/或暂存器存储器 (scratchpad memory) 和/或可被分配为“共享存储器”或 L1 缓存存储器 (L1 cache memory) 的存储器。在 SM 上执行的任何计算线程 (Compute thread) 或线程束 (warp) 可使用诸如 LDS（从共享存储器加载）、STS（存储到共享存储器）或 ATOMS（对共享存储器执行原子存储器访问）之类的指令来访问该“共享存储器”。参见例如 US20210124582。




[0032] Using these instructions, a compute thread executing on an SM could exchange data with another compute thread executing on the same or different processing core of the same SM. However, there was no mechanism for a compute thread executing on an SM to directly exchange data with another compute thread executing on a different SM. Rather, if a thread executing on one SM wanted to exchange data with a thread executing on a different SM, both threads needed to make use of global memory such as the L2 cache memory. For example, a thread executing on one SM could write data to main memory for a thread executing on another SM to read. Sharing data between CTAs running on different SMs was thus possible, but only through the next level of the memory hierarchy—namely the L2 cache memory-that is also used for accessing main off-chip memory. Such global memory accesses were expensive in terms of resources and also took up bandwidth that could otherwise be used to retrieve data from main (off-chip) memory. Nevertheless, since all cores and executing threads of an SM had access to a local memory private to the SM, this prior arrangement worked well so long as most of the data sharing was confined to threads of the same CTA-which definitionally all execute on the same SM. This scenario was sort of like permitting all members of the same household to share a library book amongst themselves but then requiring the book to be returned to the library in order to share the book with a neighbor.

> 
[0032] 使用这些指令，在某个SM上执行的计算线程可以与在同一个SM的相同或不同处理核心上执行的另一个计算线程交换数据。然而，当时不存在用于在某个SM上执行的计算线程与在不同SM上执行的另一个计算线程直接交换数据的机制。相反，如果在一个SM上执行的线程想要与在不同SM上执行的线程交换数据，则两个线程都需要利用诸如L2缓存存储器之类的全局内存。例如，在一个SM上执行的线程可以将数据写入主存储器，以供在不同SM上执行的线程读取。因此，在不同SM上运行的CTA之间共享数据是可能的，但只能通过存储器层次结构的下一级——即也用于访问主片外存储器的L2缓存存储器——来实现。此类全局存储器访问在资源方面代价高昂，并且还占用了原本可用于从主（片外）存储器取回数据的带宽。然而，由于SM的所有核心和执行线程都可以访问该SM私有的本地存储器，只要大部分数据共享限于同一CTA的线程（按定义，这些线程全部在同一SM上执行），这种先前的布置就运行良好。这种情况有点像是允许同一家庭的所有成员在他们之间共享一本图书馆的书，但随后要求把书归还给图书馆，以便与邻居共享这本书。




[0033] Data Bandwidth Has Not Kept Up with Processing Bandwidth

> 
[0033] 数据带宽 (Data Bandwidth) 未能跟上处理带宽 (Processing Bandwidth)




[0034] While it has been possible to increase the math throughput for each generation of new GPU hardware, it is becoming increasingly more difficult to feed the SMs or other collection or cluster of processing core(s) (e.g., tensor cores) in new GPU hardware with enough data to maintain strong scaling. FIG. 6 compares math bandwidth (number of multiply-add calculations per clock per SM) for different types of math calculations (e.g., tensor floating point 32-bit precision, floating point 16 precision, "brain" floating point 16-bit precision, integer 8-bit precision, integer 4-bit precision, and binary) for various different GPU generations and also for different data presentations (sparse and dense). The left-hand side of FIG. 6 shows how theoretical math compute bandwidth has increased exponentially as GPU computation hardware capability increased (e.g., by adding massively parallel SMs with tensor or other cores to the GPU). Meanwhile though, the right-hand side of FIG. 6 shows that a corresponding data bandwidth requirement to keep the GPU computation hardware supplied with data has not kept pace.

> 
[0034] 尽管已经能够提高每一代新 GPU 硬件 (GPU hardware) 的数学吞吐量 (math throughput)，但为新 GPU 硬件中的 SM 或其他处理核心集合或集群（例如张量核心 (tensor cores)）提供足够数据以维持强扩展 (strong scaling) 正变得越来越困难。图 6 (FIG. 6) 比较了不同 GPU 代际以及不同数据表示形式（稀疏 (sparse) 和稠密 (dense)）下，不同类型数学计算（例如张量浮点 32 位精度 (tensor floating point 32-bit precision)、浮点 16 精度 (floating point 16 precision)、“脑”浮点 16 位精度 ("brain" floating point 16-bit precision)、整数 8 位精度 (integer 8-bit precision)、整数 4 位精度 (integer 4-bit precision) 和二进制 (binary)）的数学带宽 (math bandwidth)（每 SM 每时钟的乘加计算次数 (number of multiply-add calculations per clock per SM)）。图 6 的左侧显示了随着 GPU 计算硬件能力的提升（例如通过向 GPU 添加带有张量或其他核心的大规模并行 SM (massively parallel SMs)），理论数学计算带宽 (theoretical math compute bandwidth) 如何呈指数级增长。然而，图 6 的右侧显示，为使 GPU 计算硬件持续获得数据供应而所需的相应数据带宽 (data bandwidth) 并未同步跟上。




[0035] Experience has shown that memory bandwidth and interconnect bandwidth (e.g., from the memory system into the SMs) do not scale as well as processing bandwidth. The FIG. 7 flowchart of basic data flows within a GPU system (i.e., from interconnects to system DRAM memory to L2 cache memory to shared memory in L1 cache to math compute processors within SMs) to support tensor core and other math calculations demonstrates that to achieve strong scaling, it is necessary to improve speeds & feeds and efficiency across all levels (end to end) of the compute and memory hierarchy.

> 
[0035] 经验表明，内存带宽和互连带宽（例如，从内存系统到SM的带宽）的扩展性不如处理带宽。图7的流程图展示了GPU系统内部的基本数据流（即从互连到系统DRAM内存，到L2缓存，到L1缓存中的共享内存，再到SM内的数学计算处理器），以支持张量核心 (tensor core) 和其他数学计算，这表明要实现强扩展 (strong scaling)，有必要提高计算和内存层次结构所有层级（端到端）的速度与供给 (speeds & feeds) 及效率。




[0036] Various techniques such as memory management improvements, caching improvements, etc. have been tried and implemented to increase data bandwidth. However, adding more data bandwidth via wires costs area and power. Adding more caches costs area and power. What is needed is a way to harness more parallelism inherent in the algorithm(s) while more efficiently using the processing cores and cache/interconnect hierarchies that are available today and in the future - without requiring radical overhauling and complicating of the memory access/management hierarchy. What is needed also is a new hardware model that exploits low latency local memory to enable memory sharing and direct communications between groups of processing cores or SMs.

> 
[0036] 已经尝试并实现了诸如存储器管理改进、缓存改进等各种技术来增加数据带宽。然而，通过导线增加更多数据带宽会耗费面积和功率。增加更多缓存也会耗费面积和功率。所需要的是一种利用算法中固有的更多并行性的方式，同时更高效地使用当今和未来可用的处理核心以及缓存/互连层级结构——而不需要对存储器访问/管理层级结构进行彻底改造和复杂化。所需要的还有一种新的硬件模型，该模型利用低延迟本地存储器来实现处理核心组或SM之间的存储器共享和直接通信。




## BRIEF DESCRIPTION OF THE DRAWINGS

[0037] FIG. 1A shows an example application running on a GPU.

> 
[0037] 图1A展示了在图形处理器 (GPU) 上运行的示例应用程序。




[0038] FIG. 1B shows a weak scaling deep learning scenario.

> 
[0038] 图 1B 展示了一个弱扩展 (weak scaling) 深度学习 (deep learning) 场景。




[0039] FIG. 1C shows a strong scaling deep learning scenario.

> 
[0039] 图 1C 展示了一个强扩展性 (strong scaling) 深度学习场景。




[0040] FIGS. 2A and 2B illustrate increased GPU hardware parallelism.

> 
[0040] 图 2A 和 2B 图示了 GPU (GPU) 硬件并行性的提升。




[0041] FIG. 2C is a block architectural diagram of a recent streaming multiprocessor within a GPU.

> 
[0041] 图 2C 是 GPU 内一种近期的流式多处理器 (streaming multiprocessor) 的架构框图。




[0042] FIG. 3 shows example prior art GPU hardware partitions.

> 
[0042] 图3展示了示例性现有技术GPU硬件分区 (hardware partitions)。




[0043] FIG. 4 shows an example prior art GPU hardware with graphics processing clusters.

> 
[0043] 图4展示了具有图形处理集群 (graphics processing cluster) 的示例性现有技术 GPU 硬件 (GPU hardware)。




[0044] FIG. 5 shows example prior art $\mu \mathrm{GPU}$ partitions.

> 
[0044] 图 5 示出示例性的现有技术 (prior art) $\mu \mathrm{GPU}$ 分区。




[0045] FIG. 5A is a block architectural diagram of a recent GPU architecture including streaming multiprocessors and associated interconnects partitioned in to different $\mu \mathrm{GPU}$ partitions.

> 
[0045] 图 5A 是近期 GPU 架构的框图 (block architectural diagram)，该架构包括流式多处理器 (streaming multiprocessor) 以及被划分到不同 $\mu \mathrm{GPU}$ 分区 (partition) 中的相关互连 (interconnect)。




[0046] FIG. 6 shows example increased math throughput and associated data bandwidths for different GPU generations.

> 
[0046] 图6示出了不同GPU代际的示例性提高的数学吞吐量及相关数据带宽。




[0047] FIG. 7 shows example need to improve speeds & feeds and efficiency across all levels of compute and memory hierarchy to achieve strong scaling.

> 
[0047] 图7示出了需要提升计算与内存层次结构各层级的速度与供给（speeds & feeds）及效率以实现强扩展（strong scaling）的示例。




[0048] FIG. 8 shows an example prior art grid of CTAs. [0049] FIG. 9 shows an example of how the prior art grids of CTAs maps onto GPU hardware partitions.

> 
[0048] 图8展示了现有技术中CTA网格的一个示例。[0049] 图9展示了现有技术中CTA网格如何映射到GPU硬件分区的一个示例。




[0050] FIG. 10A illustrates an example prior art grid of CTAs.

> 
[0050] 图10A示出了现有技术的CTA grid的示例。




[0051] FIG. 10B illustrates an example new CGA hierarchy.

> 
[0051] 图10B示出了一种示例性的新的协作群组阵列 (CGA) 层级结构。




[0052] FIG. 11A shows an example prior art grid of CTAs. [0053] FIG. 11B shows an example new CGA hierarchy that group CTAs into CGAs.

> 
[0052] 图11A展示了协同线程阵列 (CTA) 的现有技术网格 (grid) 示例。[0053] 图11B展示了一种新的协同组阵列 (CGA) 层次结构 (hierarchy)，其将协同线程阵列 (CTA) 分组为协同组阵列 (CGA)。




[0054] FIGS. 12, 12A show example CGA grid arrangements.

> 
[0054] 图12、12A示出了示例性的协作组阵列 (CGA) 网格 (grid) 布置。




[0055] FIG. 13 shows an example circuit arrangement for allocating and deallocating linear memory slots of a linear shared memory pool to/from CGAs.

> 
[0055] 图13示出了一种示例性电路装置 (circuit arrangement)，用于在协作群组阵列 (CGA) 与线性共享存储器池 (linear shared memory pool) 之间分配和解除分配线性存储器槽 (linear memory slot)。




[0056] FIG. 14A shows an example CGA shared linear memory pool with slots.

> 
[0056] 图14A示出了带有槽位 (slot) 的CGA线性共享内存池 (shared linear memory pool) 的一个示例。




[0057] FIG. 14B shows how software can divide up the linear shared memory pool for allocation to CGAs.

> 
[0057] 图14B展示了软件如何划分线性共享内存池 (linear shared memory pool) 以分配给协作组阵列 (CGA)。




[0058] FIG. 15A shows an example compute work distributor circuit block diagram.

> 
[0058] 图 15A 示出了一个示例计算工作分配器 (compute work distributor) 电路框图。




[0059] FIG. 15B shows hardware work distributors used to distribute CTAs to SMs within a specified hardware partition.

> 
[0059] 图15B展示了用于将协作线程数组 (CTA) 分发至指定硬件分区内流多处理器 (SM) 的硬件工作分配器。




[0060] FIG. 15C-1 shows an example non-limiting flowchart of operational steps performed by a CPU to generate a CGA launch command and send the launch command to the GPU.

> 
[0060] 图15C-1示出了CPU（中央处理器）执行操作步骤以生成CGA（协作组阵列）启动命令并将该启动命令发送至GPU（图形处理器）的示例性非限制性流程图。




[0061] FIG. 15C-2 shows an example non-limiting flowchart of GPU hardware-implemented operational steps including speculative launch of CGAs to provide hardware-based concurrency guarantees.

> 
[0061] 图 15C-2 展示了由图形处理器 (GPU) 硬件实现的操作步骤的示例性非限制性流程图，这些操作步骤包括对协作组阵列 (CGA) 进行推测性启动，以提供基于硬件的并发性保证。




[0062] FIG. 16A shows example distributed shared memory allocations.

> 
[0062] 图 16A 示出了示例性分布式共享存储器 (distributed shared memory) 分配。




[0063] FIG. 16B shows example distributed shared memory access.

> 
[0063] 图 16B 展示了分布式共享内存 (distributed shared memory) 访问的示例。




[0064] FIGS. 17A, 17B, 17C show example memory shared between CTAs of a CGA.

> 
[0064] 图 17A、17B、17C 示出了协作组阵列 (CGA) 的协作线程阵列 (CTA) 之间共享的示例性存储器。




[0065] FIG. 18 shows an example global memory map including distributed shared memory.

> 
[0065] 图18示出了包括分布式共享内存 (distributed shared memory) 的示例全局内存映射 (global memory map)。




[0066] FIG. 19 shows example distributed shared memory routing tables.

> 
[0066] 图19示出了示例性分布式共享存储器 (distributed shared memory) 路由表 (routing tables)。




[0067] FIG. 20 shows example non-limiting MEMBAR shared memory barriers.

> 
[0067] 图20展示了示例性的非限制性 MEMBAR 共享内存屏障 (MEMBAR shared memory barriers)。




[0068] FIG. 21A shows a block diagram of an overall example system including a distributed shared memory interconnect.

> 
[0068] 图21A示出了包括分布式共享内存 (distributed shared memory) 互连的整体示例系统的框图。




[0069] FIG. 21A-1 shows an example non-limiting streaming multiprocessor architecture within the context of the FIG. 21A block diagram.

> 
[0069] 图21A-1在图21A框图的情境下示出了一种示例性非限制性流式多处理器 (streaming multiprocessor) 架构。




[0070] FIG. 21B shows an example non-limiting additional view of the distributed shared memory interconnect.

> 
[0070] 图21B展示了分布式共享内存互连 (distributed shared memory interconnect) 的一个示例性非限制性附加视图。




[0071] FIG. 21C shows another view of SM processing of SM-to-SM communications.

> 
[0071] 图21C展示了流式多处理器 (SM) 处理SM到SM (SM-to-SM) 通信的另一种视图。




[0072] FIG. 21D shows a further view of SM-to-SM request and response processing.

> 
[0072] 图 21D 展示了 SM 到 SM 请求与响应处理的进一步视图。




[0073] FIG. 22 shows flow of shared memory requests and responses across an example GPU architecture.

> 
[0073] 图 22 示出了共享内存 (shared memory) 请求与响应在示例性 GPU 架构中的流动。




[0074] FIGS. 23A and 23B how example operations the FIG. 22 architecture performs.

> 
[0074] 图23A和23B示出了图22架构所执行的示例操作。




## DETAILED DESCRIPTION OF EXAMPLE NON-LIMITING EMBODIMENTS

[0075] A new programming and hardware execution model is desired that would allow tighter coordination and cooperation at levels larger than a single SM or other collection or cluster of processing core(s). New hardware-based mechanisms and hardware execution controls are needed to control the placement of data and execution resources, to guarantee execution concurrency and allow efficient data sharing and synchronization at a level greater than an SM-while avoiding the need to overhaul basic in-place memory interconnect and caching technology.

> 
[0075] 需要一种新的编程与硬件执行模型 (programming and hardware execution model)，以允许在大于单个流式多处理器 (SM) 或其他处理核心集合或集群 (collection or cluster of processing core(s)) 的层级上进行更紧密的协调与合作。需要新的基于硬件的机制 (hardware-based mechanisms) 和硬件执行控制 (hardware execution controls)，以控制数据与执行资源的放置，保证执行并发性 (execution concurrency)，并允许在大于 SM 的层级上实现高效的数据共享与同步 (data sharing and synchronization)，同时避免彻底改造基本原位内存互连与缓存技术 (basic in-place memory interconnect and caching technology)。




[0076] The technology herein provides a new programming/execution model and associated hardware support that enables distribution of concurrent applications across plural SMs with associated data sharing and synchronization in order to more flexibly and efficiently exploit data locality and data re-use across different hierarchical levels of GPU hardware organization and partitioning. No longer is concurrent cooperative execution and associated efficient data bandwidth support restricted to a confined set of hardware processors such as within a single SM - the new technology expands such concurrent cooperative execution across any desired hardware domain and supports such concurrent cooperative execution with hardware-based concurrency guarantees, data sharing, synchronization and other mechanisms.

> 
[0076] 本文所述技术提供了一种新的编程/执行模型及相关联的硬件支持，使得能够将并发应用分布到多个SM上，并具有相关联的数据共享和同步，以便更灵活且更高效地利用GPU硬件组织和分区的不同层级之间的数据局部性和数据重用。并发协作执行及相关联的高效数据带宽支持不再局限于受限的硬件处理器集合，例如单个SM内——该新技术将此类并发协作执行扩展到任何期望的硬件域，并以基于硬件的并发性保证、数据共享、同步和其他机制来支持此类并发协作执行。




[0077] Consistent with and supporting these goals, the present technology introduces a new type of shared memory: distributed shared memory (DSMEM). Such DSMEM comprises blocks of memory that are distributed across a multiplicity of SMs, and which enable threads executing on one SM to access a memory block within or associated with a different SM. See FIGS. 16A and 16B. In one embodiment, the DSMEM is implemented as memory allocations that are local to and operatively associated with the various SMs. Shared access to these DSMEM allocations distributed across a collection or cluster of SMs is implemented by communications between SMs. Such shared memory thus supports cooperative parallelism and strong scaling across multiple SMs by permitting data sharing and communications previously possible only across the same SM.

> 
[0077] 与这些目标相一致并为其提供支持的是，本技术引入了一种新型共享存储器：分布式共享存储器(DSMEM)。此类DSMEM包括分布在多个SM上的存储器块，并使在一个SM上执行的线程能够访问位于或关联于不同SM的存储器块。参见图16A和16B。在一个实施例中，DSMEM被实现为对于各个SM而言是本地且可操作地相关联的存储器分配。对分布在一组或一簇SM上的这些DSMEM分配的共享访问是通过SM之间的通信来实现的。因此，此类共享存储器通过允许先前仅在同一SM内才可能实现的数据共享和通信，支持跨多个SM的协作并行(cooperative parallelism)和强扩展(strong scaling)。




[0078] Such higher performance programming model as mentioned above allows the CTAs within an array of thread group such as a "Cooperative Group Array" (CGA) (see below) to directly access the shared memory that is allocated within each SM at CTA creation. This is called distributed shared memory (DSMEM) since a segment of the logical shared memory address space is located physically "within" each SM. DSMEM can be used for data sharing or synchro-

> 
[0078] 如上所述，这种更高性能的编程模型允许线程组阵列（例如“协作组阵列”（Cooperative Group Array，CGA），见下文）内的协作线程阵列 (CTA) 直接访问在创建 CTA 时分配在每个流式多处理器 (SM) 内的共享内存 (shared memory)。这被称为分布式共享内存 (distributed shared memory，DSMEM)，因为逻辑共享内存地址空间的一个段在物理上“位于”每个 SM 内部。DSMEM 可用于数据共享或同步-




US 2023/0289189 A1 nization between the threads in the entire CGA. Direct SM-to-SM communication is supported for reads, writes and atomics. The lower latency of SM-to-SM communication compared to global memory access to L2 cache or frame buffer (FB) memory allows an application to more easily strongly scale across the N SMs in the CGA.

> 
US 2023/0289189 A1 整个 CGA 中线程之间的同步。支持用于读取、写入和原子操作 (atomics) 的直接 SM 到 SM (SM-to-SM) 通信。与访问 L2 缓存或帧缓冲 (FB) 存储器的全局内存访问相比，SM 到 SM 通信具有更低的延迟，这使得应用程序能够更容易地在 CGA 中的 N 个 SM 之间实现强扩展 (strong scaling)。




[0079] As an example, DSMEM can be used to accelerate Split-K parallel reductions in deep learning applications. Without DSMEM, the split-K reduction must be performed in the L2 cache. With DSMEM, split-K reductions are much faster due to the ability of one SM to write directly into another SM's shared memory.

> 
[0079] 作为一个示例，DSMEM（分布式共享内存，Distributed Shared Memory）可用于加速深度学习应用中的 Split-K 并行归约 (Split-K parallel reductions)。在没有 DSMEM 的情况下，Split-K 归约必须在 L2 缓存 (L2 cache) 中执行。借助 DSMEM，由于一个 SM（流式多处理器，Streaming Multiprocessor）能够直接写入另一个 SM 的共享内存 (shared memory)，Split-K 归约的速度要快得多。




[0080] As a second example, the math throughput of the SM when doing the inner loop of GEMM kernels has become so high that synchronization is required every 64-256 clock cycles across all the CTAs in the CGA. The low latency SM2SM network built for DSMEM communication allows these synchronizations to no longer be the limiter for the computation.

> 
[0080] 作为第二个示例，当执行 GEMM 内核的内层循环时，SM 的数学吞吐量已经变得如此之高，以至于 CGA 中的所有 CTA 每 64-256 个时钟周期就需要进行一次同步。为 DSMEM 通信而构建的低延迟 SM2SM 网络使这些同步不再成为计算的限制因素。




[0081] The CGAs described herein guarantee all CTAs in the CGAs are co-resident on the machine. In one embodiment, hardware speculatively launches the CGA to ensure it will fit on available processing resources before actually launching the CGA. This hardware-based concurrency guarantee means it is possible to share resources that are within an SM, an example being distributed shared memory (DS-MEM). With the software-based Cooperative Groups API, only global memory is available for sharing. Hardware changes were required to expose DSMEM from every SM in the CGA and the CUDA programming model was extended to match. Sharing DSMEM allows for faster synchronization, multi-cast to reduce data traffic from global memory, and having some deep learning (DL) parameter data closer to the processing elements in each SM rather than having to refetch them from memory. DSMEM is exposed to the programmer, who can move data into this closer memory as required to optimize algorithm performance. Making DSMEM accessible from any SM that is part of the same CGA is a hardware improvement of CGAs that allows strong scaling.

> 
[0081] 本文描述的 CGA 保证 CGA 中的所有 CTA 都在机器上共同驻留。在一个实施例中，硬件在实际启动 CGA 之前投机性地启动 CGA，以确保其能够适配可用的处理资源。这种基于硬件的并发保证意味着可以共享 SM 内部的资源，一个例子是分布式共享内存 (DSMEM)。对于基于软件的协作组 API，只有全局内存可用于共享。需要硬件更改才能从 CGA 中的每个 SM 暴露 DSMEM，并且 CUDA 编程模型也被扩展以与之匹配。共享 DSMEM 允许更快的同步、通过多播减少来自全局内存的数据流量，并使一些深度学习 (DL) 参数数据更接近每个 SM 中的处理单元，而不必从内存中重新获取它们。DSMEM 对程序员暴露，程序员可以根据需要将数据移入这个更接近的内存以优化算法性能。使 DSMEM 可以从属于同一 CGA 的任何 SM 访问是 CGA 的硬件改进，允许强扩展。




[0082] Further improvements include several new hardware capabilities such as:

> 
[0082] 进一步的改进包括若干新的硬件能力，例如：




[0083] Direct SM to SM communication to all the CTA's shared memory that are part of the same CGA [0084] DSMEM supports read/write/atomic instructions

> 
[0083] 直接SM到SM通信，以访问属于同一CGA的所有CTA的共享内存 [0084] DSMEM支持读/写/原子指令




[0085] Segmented addressing based on CTA_id_ within_CGA

> 
[0085] 基于 CTA_id_ within_CGA 的分段寻址 (Segmented addressing)




[0086] CGA_id allocation and recycling protocols

> 
[0086] CGA_id 的分配与回收协议 (allocation and recycling protocols)




[0087] CAM structure to allow DSMEM addressing from remote SMs

> 
[0087] 用于允许从远程 SM 进行 DSMEM 寻址的 CAM 结构




[0088] A new low-latency SM2SM communication network in GPCARB

> 
[0088] GPCARB 中的一种新型低延迟 (low-latency) SM 到 SM (SM2SM) 通信网络




[0089] DSMEM coalesced write acks and optimized Membar handling

> 
[0089] DSMEM 合并写确认 (coalesced write acks) 与优化的 Membar 处理




[0090] Hardware barriers to synchronize DSMEM usage at CGA creation and during CGA context switching

> 
[0090] 硬件屏障 (hardware barrier)：用于在协同组阵列 (CGA) 创建时以及 CGA 上下文切换期间同步分布式共享内存 (DSMEM) 的使用




[0091] Using a hardware barrier to ensure DSMEM is available in all CTAs of a CGA before any CTA references it.

> 
[0091] 使用硬件屏障 (hardware barrier) 来确保 DSMEM 在 CGA 的所有 CTA 中可用，然后任何 CTA 都可以引用它。




[0092] Using a hardware barrier to ensure all CTAs in CGA have completed all DSMEM accesses before the SM state is saved for a context switch, and all DSMEM has been restored by a context restore before new DSMEM accesses are allowed.

> 
[0092] 使用硬件屏障 (hardware barrier) 确保协作组阵列 (CGA) 中的所有协作线程阵列 (CTA) 在保存流式多处理器 (SM) 状态以进行上下文切换 (context switch) 之前已完成所有分布式共享内存 (DSMEM) 访问，并且确保在允许新的 DSMEM 访问之前，上下文恢复 (context restore) 已恢复所有 DSMEM。




[0093] CGA/CTA exit and error handling protocols with DSMEM.

> 
[0093] 使用 DSMEM 的 CGA/CTA 退出与错误处理协议。




[0094] The ability to access DSMEM from any CTA in the GPC_CGA enables several other features such as:

> 
[0094] 能够从GPC_CGA中的任何CTA访问DSMEM，这一能力实现了若干其他特性，例如：




[0095] DSMEM supports programmatic multicast and the TMA unit.

> 
[0095] 分布式共享内存（DSMEM）支持编程式多播（programmatic multicast）和 TMA 单元（TMA unit）。




[0096] DSMEM supports fast data exchange between SMs.

> 
[0096] DSMEM 支持流式多处理器 (SM) 之间快速的数据交换。




[0097] Background: CUDA Cooperative Thread Array (CTA) Programming Model

> 
[0097] 背景：CUDA 协作线程阵列 (Cooperative Thread Array, CTA) 编程模型




[0098] Programmers in CUDA describe their computations as grids of parallel thread blocks called "cooperative thread arrays" or CTAs. In this context, a CTA is an array of threads that execute a kernel concurrently or in parallel. Prior CUDA programming models use the CTA as the fundamental building block of parallelism for GPU software (SW). In one such model, a CTA can have up to 1024 threads and all threads are guaranteed to launch and execute simultaneously on the same SM. In such model, because one SM runs all threads in the CTA, the threads can take advantage of the shared memory resources within and/or connected to the SM to share data, synchronize, communicate, etc. between threads assuring data locality and data re-use across the concurrently-executing threads.

> 
CUDA 程序员将其计算描述为由并行线程块 (thread block) 组成的网格 (grid)，这些线程块称为“协作线程数组 (cooperative thread array)”，或简称 CTA。在此上下文中，CTA 是并发或并行执行内核 (kernel) 的线程数组。先前的 CUDA 编程模型将 CTA 用作 GPU 软件 (software, SW) 并行化的基本构建块。在一种此类模型中，一个 CTA 最多可包含 1024 个线程，并且保证所有线程都在同一流式多处理器 (streaming multiprocessor, SM) 上同时启动和执行。在此类模型中，由于一个 SM 运行 CTA 中的所有线程，这些线程可以利用 SM 内部和/或连接到 SM 的共享内存 (shared memory) 资源，以在线程之间共享数据、同步、通信等，从而确保并发执行线程之间的数据局部性 (data locality) 和数据复用 (data reuse)。




[0099] Prior CTA Grid Hierarchy

> 
[0099] 现有 CTA 网格层级 (Prior CTA Grid Hierarchy)




[0100] Because many applications require more than 1024 threads (i.e., multiple CTAs), an original CUDA programming model for compute applications was based on a "grid" - an array of CTAs, where each CTA was generally launched onto the least loaded SM in the GPU. There was a maximum number of threads that a CTA could contain. However, CTAs that executed the same kernel could be batched together into a grid of CTAs, so that the total number of threads that could be launched in a single kernel invocation was very large. This came at the expense of reduced thread communication and synchronization, because threads in different CTAs could not communicate and synchronize with each other. Multiple CTAs might execute concurrently and in parallel, or they might execute sequentially, depending on the platform and platform loading.

> 
[0100] 由于许多应用需要超过 1024 个线程（即多个协作线程阵列 (CTA)），面向计算应用的原始 CUDA 编程模型基于“网格 (grid)”——一个 CTA 数组，其中每个 CTA 通常被启动到 GPU 中负载最轻的流式多处理器 (SM) 上。一个 CTA 可包含的线程数存在上限。然而，执行同一内核 (kernel) 的 CTA 可以成批组成一个 CTA 网格，因此单次内核调用 (kernel invocation) 可启动的线程总数非常大。这是以降低线程间通信与同步 (synchronization) 为代价的，因为不同 CTA 中的线程无法相互通信和同步。多个 CTA 可能并发且并行地执行，也可能顺序执行，具体取决于平台 (platform) 和平台负载情况。




[0101] Each CTA had a unique CTA identifier ("ctaid") within a grid of CTAs. Each grid of CTAs had a 1D, 2D, or 3D shape specified by a parameter called nctaid. Each grid also had a unique temporal grid identifier ("gridid"). Threads were able to read and use these values through predefined, read-only special registers such as "% tid", "% ntid", "% ctaid", "% nctaid", and "% gridid". See e.g., Parallel Thread Execution ISA: Application Guide (NVidia v5.0 June 2017).

> 
每个协作线程阵列（CTA）在 CTA 网格（grid）内具有唯一的 CTA 标识符（“ctaid”）。每个 CTA 网格都具有由名为 nctaid 的参数指定的 1D、2D 或 3D 形状。每个网格还具有唯一的时间网格标识符（“gridid”）。线程能够通过预定义的只读特殊寄存器（special registers）读取并使用这些值，例如“% tid”、“% ntid”、“% ctaid”、“% nctaid”和“% gridid”。参见例如，Parallel Thread Execution ISA: Application Guide (NVidia v5.0 June 2017)。




[0102] FIGS. 8 and 11A show an example hierarchy in which a grid comprises plural CTAs. In such model, each thread of the CTA was allocated its own resources such as private memory, and synchronization typically occurred on the thread level. Each SM scheduled concurrent execution of a number of (e.g., 32 or other programmable/platform-dependent value) threads grouped together as "warps" (using a textile analogy). A "warp" is a maximal subset of threads from a single CTA, such that the threads executed the same instructions on the same SM at the same time. Generally, a warp executed in a SIMD fashion on an SM, i.e., all threads in the warp shared the same instruction stream and execute together in lockstep (this is sometimes referred to as single-instruction multiple-threads, or SIMT). Meanwhile, as shown in FIG. 9, an SM's warp scheduler scheduled all warps in a CTA for concurrent launch on the SM to guarantee that all threads in a CTA executed concurrently. In modern GPUs, an SM has parallel compute execution capacity that meets or exceeds the maximum number of threads in a CTA—meaning that the entire CTA (or in some GPUs, plural CTAs) can always launch concurrently on the same SM.

> 
[0102] 图 8 和 11A 展示了一种示例层级结构 (hierarchy)，其中网格 (grid) 包括多个协作线程阵列 (CTA)。在这种模型中，CTA 的每个线程 (thread) 被分配其自己的资源，例如私有内存 (private memory)，并且同步 (synchronization) 通常在线程级别 (thread level) 发生。每个流式多处理器 (SM) 调度多个（例如 32 个或其他可编程/平台相关值）被分组为“线程束 (warp)”的线程的并发执行（使用纺织类比）。“线程束 (warp)”是来自单个 CTA 的线程的最大子集，使得这些线程在同一 SM 上同时执行相同的指令。通常，线程束在 SM 上以单指令多数据 (SIMD) 方式执行，即线程束中的所有线程共享相同的指令流 (instruction stream)，并以锁步 (lockstep) 方式一起执行（这有时被称为单指令多线程 (SIMT)）。同时，如图 9 所示，SM 的线程束调度器 (warp scheduler) 调度 CTA 中的所有线程束在 SM 上并发启动 (concurrent launch)，以保证 CTA 中的所有线程并发执行。在现代图形处理器 (GPU) 中，SM 具有并行计算执行能力 (parallel compute execution capacity)，该能力达到或超过一个 CTA 中的最大线程数——这意味着整个 CTA（或在某些 GPU 中，多个 CTA）始终可以在同一 SM 上并发启动。




[0103] In the context of FIG. 9 and/or FIG. 2C, an SM or "streaming multiprocessor" means a processor architected as described in U.S. Pat. No. 7,447,873 to Nordquist including improvements thereto and advancements thereof, and as implemented for example in many generations of NVIDIA GPUs. For example, an SM may comprise a plurality of processing engines or cores configured to concurrently execute a plurality of threads arranged in a plurality of single-instruction, multiple-data (SIMD) groups (e.g., warps) or single-instruction, multiple-thread (SIMT), wherein each of the threads in a same one of the SIMD or SIMT groups executes a same data processing program comprising a sequence of instructions on a different input object, and different threads in the same one of the SIMD or SIMT group are executed using different ones of the processing engines or cores. An SM may typically also provide (a) a local register file having plural lanes, wherein each processing engine or core is configured to access a different subset of the lanes; and instruction issue logic configured to select one of the SIMD or SIMT groups and to issue one of the instructions of the same data processing program to each of the plurality of processing engines in parallel, wherein each processing engine executes the same instruction in parallel with each other processing engine using the subset of the local register file lanes accessible thereto. An SM typically further includes core interface logic configured to initiate execution of one or more SIMD or SIMT groups. As shown in FIG. 2C, such SMs have been constructed to provide fast local shared memory enabling data sharing/ reuse and synchronization between all threads of a CTA executing on the SM.

> 
[0103] 在FIG. 9和/或FIG. 2C的上下文中，SM或“流式多处理器（streaming multiprocessor）”是指如Nordquist的美国专利第7,447,873号所述架构设计并包括对其改进和进步的处理器，例如在NVIDIA GPU的多代产品中实现。例如，SM可以包括多个处理引擎或核心（processing engines or cores），其配置为并发执行布置在多个单指令多数据（single-instruction, multiple-data，SIMD）组（例如，线程束（warps））或单指令多线程（single-instruction, multiple-thread，SIMT）组中的多个线程，其中同一SIMD或SIMT组中的每个线程在不同输入对象上执行包括指令序列的同一数据处理程序，并且同一SIMD或SIMT组中的不同线程使用不同的处理引擎或核心来执行。SM通常还可以提供：(a)具有多个通道（lanes）的本地寄存器文件（local register file），其中每个处理引擎或核心配置为访问该多个通道的不同子集；以及指令发射逻辑（instruction issue logic），配置为选择一个SIMD或SIMT组，并将同一数据处理程序的一条指令并行发射至多个处理引擎中的每一个，其中每个处理引擎使用其可访问的本地寄存器文件通道子集与其他每个处理引擎并行执行同一指令。SM通常还包括核心接口逻辑（core interface logic），配置为发起一个或多个SIMD或SIMT组的执行。如FIG. 2C所示，此类SM已被构造为提供快速本地共享存储器（local shared memory），从而使在SM上执行的协作线程阵列（CTA）的所有线程之间能够进行数据共享/复用和同步。




[0104] In such SM-based programming models, a CTA declares some amount of shared memory local to the SM on which the CTA runs. This shared memory exists for the lifetime of the CTA and is visible to all the threads in the CTA. Threads within a CTA can communicate with each other through this shared memory for both data sharing and synchronization. Shader instructions (e.g., "_syncthreads( )") exist to do barrier synchronization across all threads in a CTA. For example, to coordinate the execution of threads within the CTA, one can use barrier instructions to specify synchronization points where threads wait until all other threads in the CTA have arrived. See e.g., USP10977037; Parallel Thread Execution ISA (June 2017).

> 
[0104] 在此类基于流式多处理器 (SM) 的编程模型中，协作线程阵列 (CTA) 声明一定量的共享内存 (shared memory)，该共享内存位于运行该 CTA 的 SM 本地。该共享内存在 CTA 的整个生命周期内存在，并且对 CTA 中的所有线程 (thread) 可见。CTA 内的线程可以通过该共享内存相互通信，以进行数据共享和同步。存在着色器指令 (shader instruction)（例如，“_syncthreads( )”），用于在 CTA 中的所有线程之间执行屏障同步 (barrier synchronization)。例如，为了协调 CTA 内线程的执行，可以使用屏障指令 (barrier instruction) 来指定同步点 (synchronization point)，线程在这些同步点处等待，直到 CTA 中的所有其他线程均已到达。参见例如，USP10977037；并行线程执行 ISA (Parallel Thread Execution ISA)（2017 年 6 月）。




[0105] Inasmuch as a single CTA executing on a single SM is the fundamental unit of parallelism for software in the prior model, the GPU hardware did not guarantee any cooperation at a higher level (e.g., the Grid level) across CTAs. As FIG. 9 shows, all CTAs in a grid run on the same GPU, share the same kernel and can communicate via global memory. The CTAs of a Grid may execute all at the same time on the GPU hardware, or they may run sequentially-depending on the size of the GPU and the load caused by this Grid or other Grids. By executing these CTAs independently on different SMs potentially at different times, it was not possible to share operations (e.g., memory data retrieval, synchronization, etc.) efficiently between them. And even if they did execute concurrently (such as under the Cooperative Groups API), they may not have been able to efficiently share memory or data bandwidth to provide tight cooperative coupling across the group. For example, if a grid was launched in several groups of plural CTAs, it would be legal from a hardware standpoint for the machine to run those CTAs non-concurrently - causing deadlock if an algorithm needed both or all CTAs to run concurrently and pass information back and forth.

> 
[0105] 在先前模型中，单个流式多处理器 (SM) 上执行的单个协作线程阵列 (CTA) 是软件的基本并行单元，因此图形处理器 (GPU) 硬件未保证跨 CTA 在更高层级（例如，网格 (Grid) 层级）的任何协作。如图 9 所示，网格中的所有 CTA 均在同一 GPU 上运行，共享同一内核 (kernel)，并可通过全局内存 (global memory) 通信。网格 (Grid) 的 CTA 可以在 GPU 硬件上全部同时执行，也可以顺序运行——取决于 GPU 的规模以及该网格或其他网格造成的负载。通过在不同 SM 上独立且可能在不同时间执行这些 CTA，无法在它们之间高效共享操作（例如，内存数据获取、同步 (synchronization) 等）。并且即使它们确实并发执行（例如在协作组 (Cooperative Groups) API 下），它们也可能无法高效共享内存或数据带宽，以在整个组之间提供紧密的协作耦合。例如，如果一个网格以若干由多个 CTA 组成的组的形式启动，从硬件角度来看，机器非并发地运行这些 CTA 是合法的——如果算法需要两个或所有 CTA 并发运行并来回传递信息，则会导致死锁 (deadlock)。




[0106] Increased GPU Parallelism/Complexity Cries Out For a New Approach

> 
[0106] 图形处理器 (GPU) 并行性与复杂性的提升迫切需要新方法




[0107] The CTA programming model has served developers well, providing data locality and data re-use at the SM level, for many years and many generations of GPUs. However, as discussed above, over time GPUs have become much larger, for example containing over 100 SMs per GPU, and the interconnect to L2 cache and the memory system is no longer a flat crossbar but is hierarchical and reflective of hierarchical hardware domain levels (e.g., GPU, uGPU, GPC, etc.). In such more advanced GPUs, mechanisms defining the SM as the basic unit of data locality are often too small of a granularity. To maximize performance and scalability, what is needed is a new programming/execution model that allows software to control locality and concurrency at a unit much larger than a single SM (which is now <1% of the GPU) while still maintaining the ability to share data and synchronize across all threads like a CTA. An application should be able to control data locality and data re-use to minimize latency. This is especially true for Deep Learning and HPC applications that want to do strong scaling (see above) by creating a cooperating set of threads across large sections of GPU hardware.

> 
[0107] CTA 编程模型多年来以及许多代 GPU 一直很好地服务于开发者，在 SM 级别提供数据局部性和数据复用。然而，如上所述，随着时间的推移，GPU 已经变得大得多，例如每个 GPU 包含超过 100 个 SM，并且到 L2 缓存和存储器系统的互连不再是扁平交叉开关，而是分层的，并反映分层的硬件域级别（例如 GPU、uGPU、GPC 等）。在此类更先进的 GPU 中，将 SM 定义为数据局部性基本单元的机制往往粒度过小。为了最大化性能和可扩展性，所需要的是一种新的编程/执行模型，允许软件在远大于单个 SM（如今小于 GPU 的 1%）的单元上控制局部性和并发性，同时仍保持像 CTA 那样在所有线程之间共享数据和同步的能力。应用应当能够控制数据局部性和数据复用，以最小化延迟。对于希望通过在 GPU 硬件的大部分区域上创建协作线程集来进行强扩展（见上文）的深度学习 (Deep Learning) 和高性能计算 (HPC) 应用，尤其如此。




[0108] Cooperative Group Arrays

> 
[0108] 协作组阵列 (Cooperative Group Arrays)




[0109] The example non-limiting technology herein introduces a new level(s) of hierarchy—"Cooperative Group Arrays" (CGAs) and an associated new programming/ execution model and supporting hardware implementation. The present embodiments further provide a new programming model for Grids based on the new CGA hierarchy.

> 
[0109] 本文所介绍的非限制性示例技术在此引入了一个新的层级结构——“协作组阵列 (Cooperative Group Arrays, CGAs)”以及相关联的新编程/执行模型和配套的硬件实现。本实施例进一步基于新的 CGA 层级结构，为网格 (Grids) 提供了一种新的编程模型。




[0110] In one embodiment, a CGA is a collection of CTAs where hardware guarantees that all CTAs of the CGA are launched to the same hardware organization level the CGA specifies or is associated with. This spatial affinity between CGAs and hardware domains or partitions provides certain advantages, as discussed in detail below. The hardware is configured to make sure there are enough processing resources in the target hardware level to launch all CTAs of the CGA before launching any.

> 
[0110] 在一个实施例中，CGA（协作组阵列）是 CTA（协作线程阵列）的集合，其中硬件保证该 CGA 的所有 CTA 都被启动到该 CGA 所指定或关联的同一硬件组织层级 (hardware organization level)。CGA 与硬件域 (hardware domain) 或分区 (partition) 之间的这种空间亲和性 (spatial affinity) 提供了某些优势，如下文详细讨论。硬件被配置为确保在目标硬件层级中存在足够的处理资源 (processing resource) 以在启动任何 CTA 之前启动该 CGA 的所有 CTA。




[0111] As FIG. 11B shows, the construct of "grid" is expanded to be an array of CGAs. Each CGA is an array of CTAs (see FIG. 12, 12A discussion below). Such CGAs provide co-scheduling, e.g., control over where CTAs are placed/executed in the GPU, relative to the memory required by an application and relative to each other. The CTAs in a CGA are not required to run on the same SM, nor are they required to run on SMs that are neighbors of one another or that are physically next to or close to one another. But in one embodiment, the CTAs in a CGA can be launched concurrently on plural SMs that are in the same hardware domain and thus are connected to the processing system to be able to interact and/or communicate in certain ways (for example, connected to the same part of the system memory hierarchy, able to communicate with one another, coupled to one another in other ways, etc.). This enables applications to see more data locality, reduced latency, and better synchronization between all the threads in tightly cooperating CTAs.

> 
[0111] 如 FIG. 11B 所示，“网格 (grid)”这一构造被扩展为由协作组阵列 (CGA) 构成的阵列。每个 CGA 是由协作线程阵列 (CTA) 构成的阵列（见下文对 FIG. 12、12A 的讨论）。此类 CGA 提供协同调度 (co-scheduling)，例如，控制 CTA 在图形处理器 (GPU) 中相对于应用所需内存以及相对于彼此而言的放置/执行位置。CGA 中的 CTA 不要求运行在同一流式多处理器 (SM) 上，也不要求运行在彼此相邻、或物理上彼此紧邻或靠近的 SM 上。但在一个实施例中，CGA 中的 CTA 可以并发启动于同一硬件域 (hardware domain) 内的多个 SM 上，这些 SM 因而连接到处理系统，能够以某些方式交互和/或通信（例如，连接到系统内存层级 (system memory hierarchy) 的同一部分、能够彼此通信、以其他方式彼此耦合等）。这使应用能够看到更多的数据局部性 (data locality)、降低的延迟 (latency)，以及紧密协作的 CTA 中所有线程 (threads) 之间更好的同步 (synchronization)。




[0112] For example, in one embodiment, CGAs let an application take advantage of the hierarchical nature of the interconnect and caching subsystem in modern GPUs and make it easier to scale as chips grow in the future. By exploiting spatial locality, CGAs allow more efficient communication and lower latency data movement. GPU hardware improvements guarantee that threads of plural CTAs the new CGA hierarchical level(s) define will run concurrently for desired spatial localities, by allowing CGAs to control where on the machine the concurrent CTA threads will run relative to one another.

> 
[0112] 例如，在一个实施例中，协作组阵列 (CGA) 使应用程序能够利用现代 GPU 中互连和缓存子系统的层次化特性，并随着未来芯片规模的增长更轻松地进行扩展。通过利用空间局部性，CGA 可以实现更高效的通信和更低延迟的数据移动。GPU 硬件改进保证了新的 CGA 层次级别所定义的多个协作线程阵列 (CTA) 的线程将在所需的空间局部性下并发运行，其方式是允许 CGA 控制并发 CTA 线程在机器上相对于彼此运行的位置。




[0113] In one embodiment, each CGA is composed of CTAs that hardware guarantees will launch and execute simultaneously/concurrently. The CTAs in a CGA may-and in the general case will execute on different (and possibly many different) SMs within the GPU. Even though the CTAs execute on different SMs, the GPU hardware/ system nevertheless provides a cross-SM guarantee that the CTAs in a CGA will be scheduled to launch concurrently. The GPU hardware/system also provides efficient mechanisms by which the concurrently-launched CTAs can communicate with one another. This allows an application to explicitly share data between the CTAs in a CGA and also enables synchronization between the various threads of the CTAs in the CGA.

> 
[0113] 在一个实施例中，每个协作组阵列 (CGA) 由硬件保证将同时/并发地启动并执行的协作线程阵列 (CTA) 组成。CGA 中的 CTA 可以——并且在一般情况下将会——在图形处理器 (GPU) 内的不同（且可能是许多不同）的流式多处理器 (SM) 上执行。尽管这些 CTA 在不同的 SM 上执行，GPU 硬件/系统仍然提供跨 SM 保证 (cross-SM guarantee)，即 CGA 中的 CTA 将被调度为并发启动。GPU 硬件/系统还提供高效机制，通过该机制，并发启动的 CTA 可以彼此通信。这允许应用程序在 CGA 中的 CTA 之间显式共享数据，并且还使能 CGA 中 CTA 的各个线程之间的同步。




[0114] In example embodiments, the various threads within the CGA can read/write from common shared memory - enabling any thread in the CGA to share data with any other thread in the CGA. Sharing data between CTAs in the CGA saves interconnect and memory bandwidth which is often the performance limiter for an application. CGAs thus increase GPU performance. As explained above, in prior programming models it was generally not possible to directly share data between two CTAs because there was no guarantee that both CTAs would be running simultaneously in the same relevant hardware domain. Without CGAs, if two CTAs needed to share the same data, they generally would each have to fetch it from memory - using twice the bandwidth. This is like two parents each going to the store to buy milk. In contrast, effectively exploiting data locality is known to be important to GPU performance. See e.g., Lal et al, "A Quantitative Study of Locality in GPU Caches", in: Orailoglu et al (eds), Embedded Computer Systems: Architectures, Modeling, and Simulation, (SAMOS 2020), Lecture Notes in Computer Science, vol 12471. Springer, Cham. haps://doi.org/10.1007/978-3-030-60939-9_16

> 
[0114] 在示例性实施例中，协作组阵列 (CGA) 内的各个线程能够对公共共享内存 (common shared memory) 进行读取/写入，从而使 CGA 中的任一线程都能与 CGA 中的任何其他线程共享数据。在 CGA 内的协作线程阵列 (CTA) 之间共享数据可以节省互连 (interconnect) 和内存带宽 (memory bandwidth)，而这些资源通常是应用程序的性能限制因素。因此，CGA 提升了图形处理器 (GPU) 的性能。如上所述，在以往的编程模型 (programming model) 中，通常无法在两个 CTA 之间直接共享数据，因为无法保证这两个 CTA 会在同一相关硬件域 (hardware domain) 中同时运行。在没有 CGA 的情况下，如果两个 CTA 需要共享相同的数据，它们通常各自都必须从内存中获取该数据——这会使用两倍的带宽。这就像两位家长各自去商店买牛奶一样。相比之下，已知有效利用数据局部性 (data locality) 对 GPU 性能很重要。参见，例如，Lal et al, "A Quantitative Study of Locality in GPU Caches", in: Orailoglu et al (eds), Embedded Computer Systems: Architectures, Modeling, and Simulation, (SAMOS 2020), Lecture Notes in Computer Science, vol 12471. Springer, Cham. haps://doi.org/10.1007/978-3-030-60939-9_16




[0115] Now, using the concurrent execution and additional shared memory supported by hardware, it is possible to directly share data between threads of one CTA and threads of another CTA - enabling dependencies across CTAs that can bridge hardware (e.g., cross-SM) partitions.

> 
[0115] 现在，利用硬件支持的并发执行和额外共享内存，可以在一个 CTA 的线程与另一个 CTA 的线程之间直接共享数据——从而支持跨 CTA 的依赖关系，这些依赖关系能够桥接硬件（例如跨 SM）分区。




[0116] Because CGAs guarantee all their CTAs execute concurrently with a known spatial relationship, other hardware optimizations are possible such as:

> 
[0116] 由于协作组阵列 (CGA) 保证其所有协作线程阵列 (CTA) 以已知的空间关系并发执行，因此还可以进行其他硬件优化，例如：




[0117] Multicasting data returned from memory to multiple SMs (CTAs) to save interconnect bandwidth

> 
[0117] 将内存返回的数据多播至多个SM（CTA）以节省互连带宽




[0118] Direct SM-to-SM communication for lower latency data sharing and improved synchronization between producer and consumer threads in the CGA

> 
[0118] 在CGA中，通过直接的SM到SM (SM-to-SM) 通信实现更低延迟的数据共享，并改善生产者与消费者线程之间的同步




[0119] Hardware barriers for synchronizing execution across all (or any) threads in a CGA

> 
[0119] 用于同步协作组阵列 (CGA) 内所有（或任意）线程执行的硬件屏障 (hardware barriers)




[0120] and more (see copending commonly-assigned patent applications listed above).

> 
[0120] 以及更多内容（参见上文列出的共同未决且共同受让的专利申请）。




[0121] As discussed above, example embodiments offer distributed shared memory (DSMEM). DSMEM is enabled and provided by new hardware support that removes the constraint that only thread blocks executing on an SM can read, write, or otherwise access memory local to the SM. In one example embodiment, DSMEM is shared between CTAs that are executing on the same GPC - that is, they are part of the same GPC-CGA and are thus guaranteed by hardware to run concurrently on the same GPC.

> 
[0121] 如上所述，示例性实施例提供了分布式共享内存 (Distributed Shared Memory, DSMEM)。DSMEM 由新的硬件支持实现和提供，该硬件支持消除了仅在一个 SM 上执行的线程块才能读取、写入或以其他方式访问该 SM 本地内存的限制。在一个示例性实施例中，DSMEM 在同一个 GPC 上执行的 CTA 之间共享——也就是说，它们是同一个 GPC-CGA 的一部分，因此硬件保证它们在同一个 GPC 上并发运行。




[0122] These features provide higher performance by amplifying memory and interconnect bandwidth, reducing memory latency, and reducing the overhead of thread-to-thread communication and synchronization. Thus, all of these features ultimately lead to strong scaling of the application.

> 
[0122] 这些特性通过放大内存和互连带宽、降低内存延迟以及减少线程间通信和同步的开销来提供更高的性能。因此，所有这些特性最终都会实现应用程序的强扩展性 (strong scaling)。




[0123] New Levels of Hierarchy-CGAs

> 
[0123] 新的层级——协作组阵列 (Cooperative Group Array, CGA)




[0124] In example embodiments, a CGA is made up of plural CTAs - that is, plural collections or bundles of threads structured to execute cooperatively. Each such collection or bundle of threads provides all of the advantages and structure that have long been provided by prior CTAs - such as for example running on the same SM. However, the additional overlay the CGA provides defines where and when the CTAs will run, and in particular, guarantees that all CTAs of a CGA will run concurrently within a common hardware domain that provides dynamic sharing of data, messaging and synchronization between the CTAs.

> 
[0124] 在示例实施例中，协作组阵列 (CGA) 由多个协作线程阵列 (CTA) 组成——即由多个线程集合或线程束构成，这些集合或束被组织为协作执行。每个这样的线程集合或束都提供先前 CTA 长期以来提供的所有优势和结构——例如在同一流式多处理器 (SM) 上运行。然而，CGA 提供的附加叠加层定义了 CTA 将在何处以及何时运行，并且特别保证 CGA 的所有 CTA 将在公共硬件域内并发运行，该硬件域提供 CTA 之间的动态数据共享、消息传递和同步。




[0125] Example embodiments support different types/levels of CGAs directed to different GPU hardware domains, partitions or other organization levels. Specifically, a CGA can define or specify the hardware domain on which all CTAs in the CGA shall run. By way of analogy, just as local high school sports teams might compete in local divisions, regions, or statewide, a CGA could require the CTAs it references to all run on the same portion (GPC and/or $\mu \mathrm{GPU}$ ) of a GPU, on the same GPU, on the same cluster of GPUs, etc.

> 
[0125] 示例实施例支持指向不同 GPU 硬件域、分区或其他组织层级的协作组阵列 (cooperative group array, CGA) 的不同类型/级别。具体而言，CGA 可以定义或指定该 CGA 中所有协作线程阵列 (cooperative thread array, CTA) 应在其上运行的硬件域。以此类推，正如本地高中运动队可以在本地赛区、区域或全州范围内比赛一样，CGA 可以要求其所引用的 CTA 全部运行在 GPU 的同一部分（图形处理簇 (GPC) 和/或 $\mu \mathrm{GPU}$）上、同一 GPU 上、同一 GPU 集群上等。




[0126] In example embodiments, the hierarchies the CGAs define/specify, are tied to or otherwise reflect GPU hardware partitions reflective of memory access and/or communications capabilities, in order to provide desired resource and data re-use and data locality. For example, just as a GPU may comprise plural GPCs as FIGS. 3 and 4 show, a GPU_CGA may be made up of plural GPC_CGAs. FIG. 10B shows an example CGA hierarchy providing additional nested hierarchy levels reflective of different hardware domains:

> 
[0126] 在示例性实施例中，协作组阵列 (CGA) 所定义/指定的层级结构与图形处理器 (GPU) 硬件分区相关联，或以其他方式反映这些硬件分区；这些硬件分区反映内存访问和/或通信能力，以提供所需的资源和数据重用以及数据局部性 (data locality)。例如，正如 GPU 可包括多个图形处理集群 (GPC)（如图 3 和图 4 所示），GPU_CGA 可由多个 GPC_CGA 组成。图 10B 示出了一种示例性 CGA 层级结构，其提供反映不同硬件域 (hardware domain) 的额外嵌套层级：




[0127] GPU CGAs

[0128] μGPU-CGAs

[0129] GPC_CGAs.

[0130] In example non-limiting embodiments, hardware guarantees concurrent launch of all of the CTAs within a certain CGA onto SMs that are part of a hardware domain specified by a hardware domain specifier associated with that certain CGA, for example:

> 
[0130] 在示例性非限制性实施例中，硬件保证将特定 CGA 内的所有 CTA 并发启动 (concurrent launch) 到属于同一硬件域 (hardware domain) 的 SM 上，该硬件域由与该特定 CGA 关联的硬件域指定符 (hardware domain specifier) 指定，例如：




[0131] all the CTAs for a GPU_CGA are launched onto SMs that are part of the same GPU;

> 
[0131] GPU_CGA 的所有协作线程阵列 (CTA) 都被启动到属于同一 GPU 的流式多处理器 (SM) 上；




[0132] all the CTAs for a μGPU_CGA are launched onto SMs that are part of the same $\mu \mathrm{GPU}$ ;

> 
[0132] 某个 μGPU 协作组阵列 (μGPU_CGA) 的所有协作线程阵列 (CTA) 都会被启动到属于同一 $\mu \mathrm{GPU}$ 的流式多处理器 (SM) 上；




[0133] all the CTAs for a GPC_CGA are launched onto SMs that are part of the same GPC.

> 
[0133] GPC级协作组阵列 (GPC_CGA) 的所有线程块 (CTA) 均被启动到属于同一图形处理簇 (GPC) 的流多处理器 (SM) 上。




[0134] In more detail, some embodiments of CGAs also support $\mu \mathrm{GPU}$ partitions such as shown in FIGS. 5,5A and provide several new capabilities and hardware guarantees such as:

> 
[0134] 更详细地，CGA（协作组阵列）的某些实施例还支持如图 5、5A 所示的 $\mu \mathrm{GPU}$ 分区（partition），并提供若干新能力和硬件保证（hardware guarantee），例如：




[0135] CGAs provide new levels of hierarchy for threads between the Grid (kernel) level and CTA level

> 
[0135] 协作组阵列 (CGA) 在线程层级中引入了新的层次，介于网格 (Grid)（内核）层级与协作线程阵列 (CTA) 层级之间




[0136] GPC_CGAs place all CTAs within the same GPC

> 
[0136] GPC_CGAs 将所有协作线程阵列 (CTA) 放置在同一图形处理集群 (GPC) 内




[0137] $\mu \mathrm{GPU}$ _CGAs place all the CTAs within SMs of the same $\mu \mathrm{GPU}$ , which in some implementations matches the memory interconnect hierarchy within large GPUs

> 
[0137] $\mu \mathrm{GPU}$ 协作组阵列 (CGA) 将所有的协作线程阵列 (CTA) 放置在同一 $\mu \mathrm{GPU}$ 的流式多处理器 (SM) 内，在某些实现中，这与大型 GPU 内的内存互连层次结构相匹配。




[0138] GPU_CGAs place all CTAs within the same GPU

> 
[0138] GPU_CGA 将所有 CTA 置于同一个 GPU 内




[0139] ABC_CGAs place all CTAs within the ABC hardware domain where "ABC" is any GPU hardware domain, organization or hierarchy within or across the GPU architecture(s).

> 
[0139] ABC_CGA 将全部 CTA 置于 ABC 硬件域（hardware domain）内，其中“ABC”是 GPU 架构之内或跨 GPU 架构的任何 GPU 硬件域、组织（organization）或层级（hierarchy）。




[0140] These example levels (Grid, GPU_CGA, μGPU_ CGA, GPC_CGA, and CTA—see FIG. 10B)) can be nested to further control the placement of SM resources at each level. For example, a GPU_CGA can be made up of $\mu \mathrm{GPU}$ . CGAs, which is made of GPC_CGAs, which is made of CTAs. Such nesting can support conventional dynamic parallelism for each and all levels of the hierarchy. See e.g., https://developer.nvidia.com/blog/cuda-dynamic-parallelism-api-principles/

> 
[0140] 这些示例层级（网格 (Grid)、GPU_CGA、$\mu \mathrm{GPU}$_CGA、GPC_CGA 和 CTA——见图 10B）可以嵌套，以进一步控制每一层级上流式多处理器 (SM) 资源的放置。例如，一个 GPU_CGA 可以由 $\mu \mathrm{GPU}$_CGA 组成，后者由 GPC_CGA 组成，而 GPC_CGA 又由 CTA 组成。这种嵌套可以为该层级的每一层及所有层支持传统的动态并行性 (dynamic parallelism)。参见例如：https://developer.nvidia.com/blog/cuda-dynamic-parallelism-api-principles/




[0141] Hardware Guarantees Concurrent Execution of CTAs

> 
[0141] 硬件保证 CTA (Cooperative Thread Array) 的并发执行




[0142] In example embodiments, all CTAs in a CGA are co-scheduled. This means the GPU hardware will not permit any CTAs in a CGA to launch unless/until there is room on the GPU (or other hardware partition greater than an SM with which the CGA has hardware affinity) for all the CTAs in the CGA to launch. This hardware guarantee allows software to count on the fact that all the threads in the CGA will be executing simultaneously, so that things like barrier synchronization and data sharing across all the threads are possible. No single CTA in a CGA can be stuck indefinitely waiting to launch-in one embodiment, either the whole CGA is launched or none of it.

> 
[0142] 在示例实施例中，协作组数组 (CGA) 中的所有协作线程数组 (CTA) 均被协同调度 (co-scheduled)。这意味着，除非/直到图形处理器 (GPU) 上（或与 CGA 具有硬件亲和性 (hardware affinity) 的、大于流式多处理器 (SM) 的其他硬件分区 (hardware partition) 上）存在足以启动 CGA 中所有 CTA 的空间，否则 GPU 硬件将不允许 CGA 中的任何 CTA 启动。这一硬件保证使软件能够依赖如下事实：CGA 中的所有线程将同时执行，从而使跨所有线程的屏障同步 (barrier synchronization) 和数据共享 (data sharing) 等操作成为可能。CGA 中没有任何单个 CTA 可以无限期地卡在等待启动状态——在一个实施例中，要么整个 CGA 被启动，要么一个都不启动。




[0143] In example embodiments, each CGA has a (at least one) hardware barrier allocated to it, and all the CTAs in a CGA may reference that CGA hardware barrier(s). See above-identified US patent application Ser. No. 17/691,296 filed Mar. 10, 2022 entitled "Hardware Accelerated Synchronization Mechanism With Asynchronous Transaction Support (20-SH-0601US01; 6610-98).

> 
[0143] 在示例实施例中，每个协作组阵列 (CGA) 都分配有一个（至少一个）硬件屏障 (barrier)，并且一个 CGA 中的所有协作线程阵列 (CTA) 都可以引用该 CGA 的硬件屏障。参见上文所标识的、于 2022 年 3 月 10 日提交的美国专利申请第 17/691,296 号，其标题为“Hardware Accelerated Synchronization Mechanism With Asynchronous Transaction Support (20-SH-0601US01; 6610-98)”。




[0144] In one example arrangement, hardware maintains a count of the number of running CTAs in the CGA (i.e. CTAs that have not exited), and software may perform barrier synchronization across all threads in all running CTAs in the CGA. This hardware barrier is useful for example to bootstrap all the CTAs and confirm they have all been launched.

> 
[0144] 在一个示例性布置中，硬件维护协作组阵列 (CGA) 中正在运行的 CTA（即尚未退出的 CTA）的数量计数，并且软件可以对 CGA 中所有正在运行的 CTA 内的所有线程执行屏障同步 (barrier synchronization)。该硬件屏障例如可用于引导所有 CTA 并确认它们均已启动。




## Example Cooperative Group Array Grids

[0145] With the addition of CGAs, there are now many more possible Grid types examples of which are shown in FIGS. 12, 12A, with each grid type specifying or otherwise being associated with a particular hardware domain or affinity:

> 
[0145] 随着协作组阵列 (CGA) 的引入，现在存在更多可能的网格 (Grid) 类型，其示例在图12、图12A中示出，其中每种网格类型指定或以其他方式与特定的硬件域或亲和性相关联：




[0146] FIG. 12(1): Grid of CTAs ("GRID_CTA")—This is a legacy grid. In an embodiment, this grid represents a three-dimensional grid $(\mathrm{X} \times \mathrm{Y} \times \mathrm{Z})$ of CTAs. An example dimension for the grid could for example be $18 \times 12 \times 1$ CTAs. [0147] FIG. 12(2): GPC_CGA Grid of CTAs ("GRID_ GPC_CGA") - a three-dimensional grid of CTAs for each GPC_CGA are launched together and always placed on the same GPC. Thus, the hardware domain this type of grid specifies is "GPC". The commonly-patterned adjacent squares in the grid constitute CGA that will be scheduled to run at the same time. Thus, the six CTAs marked "G P C C G A" will all be launched together on the same GPC, and none will launch until they can all be launched together. An example grid dimension is $6 \times 6 \times 1$ GPC CGAs, with each GPC CGA having dimensions of $3 \times 2 \times 1$ CTAs. In one example, a GPC_CGA supports SM-to-SM communication, CGA linear memory in global memory, and a hardware-based CGA barrier.

> 
[0146] 图 12(1)：协作线程阵列 (CTA) 网格（“GRID_CTA”）——这是一个传统网格 (legacy grid)。在一个实施例中，该网格表示由协作线程阵列 (CTA) 构成的三维网格 $(\mathrm{X} \times \mathrm{Y} \times \mathrm{Z})$。例如，该网格的一个示例维度可以是 $18 \times 12 \times 1$ 个协作线程阵列 (CTA)。[0147] 图 12(2)：GPC_CGA 的协作线程阵列 (CTA) 网格（“GRID_ GPC_CGA”）——每个 GPC_CGA 的协作线程阵列 (CTA) 三维网格一起启动，并且始终放置在同一图形处理集群 (GPC) 上。因此，这类网格所指定的硬件域为“GPC”。网格中具有共同模式的相邻方格构成将被调度为同时运行的协作组阵列 (CGA)。因此，标记为“G P C C G A”的六个协作线程阵列 (CTA) 将全部在同一图形处理集群 (GPC) 上一起启动，并且在它们能够全部一起启动之前，任何一个都不会启动。一个示例网格维度为 $6 \times 6 \times 1$ 个 GPC 协作组阵列 (CGA)，其中每个 GPC 协作组阵列 (CGA) 的维度为 $3 \times 2 \times 1$ 个协作线程阵列 (CTA)。在一个示例中，GPC_CGA 支持流式多处理器间通信 (SM-to-SM communication)、全局内存中的协作组阵列线性内存 (CGA linear memory)，以及基于硬件的协作组阵列屏障 (hardware-based CGA barrier)。




[0148] FIG. 12(3): Grid of GPU_CGAs of CTAs ("GRID_ GPU_CGA")-This is a grid where the CTAs for each GPU_CGA are launched together and always placed on the same GPU. Thus, the hardware domain specified by this type of grid is "GPU." In some environments, plural GPUs can be configured as clusters of GPUs; in such case, the FIG. 12(3) grid forces all CTAs of a GPU_CGA to run on a common GPU. This grid is meant as a replacement for CUDA's Cooperative Group API feature, but with coscheduling now guaranteed by hardware. Example grid dimensions are $2 \times 2 \times 1$ GPU CGAs, each GPU CGA sub-grid comprising $9 \times 6 \times 1$ CTAs.

> 
[0148] 图 12(3)：由 CTA 构成的 GPU_CGA 的网格（“GRID_ GPU_CGA”）——这是一种网格，其中每个 GPU_CGA (GPU Cooperative Group Array) 的 CTA 一起启动，并且始终放置在同一 GPU 上。因此，这类网格指定的硬件域 (hardware domain) 是“GPU”。在某些环境中，多个 GPU 可以配置为 GPU 集群 (clusters of GPUs)；在这种情况下，图 12(3) 的网格强制一个 GPU_CGA 的所有 CTA 在同一个 GPU 上运行。该网格旨在替代 CUDA 的协作组 API (Cooperative Group API) 特性，但协同调度 (coscheduling) 现在由硬件保证。示例网格维度为 $2 \times 2 \times 1$ 个 GPU CGA，每个 GPU CGA 子网格 (sub-grid) 包含 $9 \times 6 \times 1$ 个 CTA。




[0149] FIG. 12(4): Grid of GPU_CGAs of GPC_CGAs of CTAs ("GRID_GPU_GPC_CGA")—This is a grid with two levels of CGA hierarchy. The GPU_CGAs have the capabilities described in FIG. 12(3) and the GPC_CGAs have the capabilities described in FIG. 12(2). Thus, this type of grid specifies two nested hardware levels: GPU and GPC. This example for example allows a developer to schedule a GPU CGA to run on a single GPU, and each GPC CGA within that GPU CGA to run on the same GPC within that GPU. Example grid size is $2 \times 2 \times 1$ GPU CGAs, each GPU CGA sub-grid comprising $3 \times 3 \times 1$ GPC CGAs, each GPC CGA sub-sub-grid comprising $3 \times 2 \times 1$ CTAs.

> 
[0149] 图 12(4)：由协作线程阵列 (CTA) 的 GPC_CGA 的 GPU_CGA 构成的网格 (Grid of GPU_CGAs of GPC_CGAs of CTAs)（“GRID_GPU_GPC_CGA”）——这是一种具有两级协作组阵列 (CGA) 层级的网格。GPU_CGA 具有图 12(3) 所述的能力，GPC_CGA 具有图 12(2) 所述的能力。因此，此类网格指定两个嵌套的硬件层级：图形处理器 (GPU) 和图形处理集群 (GPC)。例如，该示例允许开发者调度一个 GPU CGA 在单个 GPU 上运行，并使该 GPU CGA 内的每个 GPC CGA 在该 GPU 内的同一 GPC 上运行。示例网格大小为 $2 \times 2 \times 1$ 个 GPU CGA，每个 GPU CGA 子网格包含 $3 \times 3 \times 1$ 个 GPC CGA，每个 GPC CGA 子子网格包含 $3 \times 2 \times 1$ 个 CTA。




[0150] CTA Allocation and Tracking

> 
[0150] CTA 分配与跟踪 (CTA Allocation and Tracking)




[0151] Example hardware implementations provide a new S2R register in each SM that helps to track CTAs within a CGA (i.e., to allow a CTA to determine which CTA within a CGA it is). For example, a new S2R is used to specify the 1-dimensional CGA_CTA_id within the GPC_CGA (the X, Y, Z coordinates of a CTA may still be numbered in terms of the overall grid, ignoring any CGAs). In one embodiment, the SM implements S2R (Special Register to Register) operations to return a linear CTA ID within CGA. In particular, an additional hardware-based multi-bit identifier called gpc_local_cga_id (the number of bits used may depend on the number of simultaneously active CGAs that are supported) is used to identify the CGA within the namespace of the GPC and to track the number of active CTAs for that CGA. As will be explained below, this same value gpc_local_cga_id is used to index distributed shared local memory. Gpc_local_cga_id may also be used to reference barriers and other inter-CTA communications mechanisms (see below).

> 
[0151] 示例性硬件实现在每个 SM 中提供一个新的 S2R 寄存器，其有助于跟踪 CGA 内的 CTA（即允许 CTA 确定其在 CGA 内是哪个 CTA）。例如，使用一个新的 S2R 来指定 GPC_CGA 内的一维 CGA_CTA_id（CTA 的 X、Y、Z 坐标仍可按整个网格 (grid) 编号，忽略任何 CGA）。在一个实施例中，SM 实现 S2R（特殊寄存器到寄存器，Special Register to Register）操作以返回 CGA 内的线性 CTA ID。具体而言，使用称为 gpc_local_cga_id 的额外基于硬件的多位标识符（所使用的位数可取决于所支持的并发活动 CGA 的数量）来在 GPC 的命名空间内标识 CGA，并跟踪该 CGA 的活动 CTA 数量。如下文将解释的，这同一个值 gpc_local_cga_id 用于索引分布式共享本地存储器 (distributed shared local memory)。Gpc_local_cga_id 还可用于引用屏障 (barrier) 和其他 CTA 间通信机制（见下文）。




[0152] The S2R register described above enables the shader software to read the gpc_local_cga_id for this thread. The Gpc_local_cga_id is allocated on every GPC_CGA launch to local GPC, and is broadcast across the relevant hardware domain upon CGA launch. It is tracked during the lifetime of the CGA and will be freed when the last thread group in the CGA completes. In one embodiment, hardware allocates a unique gpc_local_cga_id whenever it sees the first packet of a GPC CGA launch (see below), and then tracks all active GPC CGAs within its local GPC. The hardware recycles the gpc_local_cga_id whenever it receives shared memory flush indications for all the CTAs in the GPC CGA. The hardware maintains a free list or free vector of available gpc_local_cga_id's, and stalls CGA launches if it runs out of gpc_local_cga_id's.

> 
[0152] 上述 S2R 寄存器 (S2R register) 使着色器软件 (shader software) 能够读取此线程的 gpc_local_cga_id。Gpc_local_cga_id 在每次针对本地图形处理集群 (GPC) 的 GPC_CGA 启动时分配，并在 CGA 启动 (CGA launch) 时广播到相关硬件域 (hardware domain)。它在 CGA 的生命周期内被跟踪，并将在 CGA 中最后一个线程组 (thread group) 完成时被释放。在一个实施例中，硬件在每次看到 GPC CGA 启动的第一个分组 (packet) 时分配唯一的 gpc_local_cga_id（见下文），然后跟踪其本地 GPC 内的所有活动 GPC CGA。每当硬件收到 GPC CGA 中所有协作线程阵列 (CTA) 的共享内存 (shared memory) 刷新指示时，就回收该 gpc_local_cga_id。硬件维护可用 gpc_local_cga_id 的空闲列表 (free list) 或空闲向量 (free vector)，如果 gpc_local_cga_id 用完，则暂停 CGA 启动。




[0153] In the example shown in FIG. 12A, the CTA labeled "C" needs to be able to tell (learn) which CTA it is within the six-CTA CGA once assigned by hardware (i.e., each cooperative thread array is now part of an ordered cooperative group array). Knowing the dimensions of the whole grid and the dimensions of the various locality grid hierarchies discussed above, it is possible to convert the coordinates of the CTA within the whole grid to the coordinates of that CTA within its CGA. In example embodiments, each Grid or CGA is defined in term of the next level in the hierarchy using 3 dimensional coordinates. Each CTA exposes its CTA id (X, Y, Z) to software in the shader via hardware registers as discussed above. For GPC_CGAs, the new S2R hardware register may be used to determine or discover the 1-dimensional CGA_CTA_id within the GPC_ CGA that is preset by the launch procedures. In one embodiment, this CGA_CTA_id may be used directly for a shared memory index (this is useful when addressing shared memory, since each segment of shared memory may be referenced using its corresponding CGA_CTA_id).

> 
[0153] 在所示图 12A 的示例中，标记为“C”的协作线程阵列 (CTA) 一旦由硬件分配，就需要能够获知（得知）其在包含六个 CTA 的协作组阵列 (CGA) 中是哪一个 CTA（即，每个协作线程阵列现在都是一个有序协作组阵列的一部分）。已知整个网格 (grid) 的维度以及上文讨论的各个局部性网格层级的维度，可以将该 CTA 在整个网格中的坐标转换为该 CTA 在其 CGA 中的坐标。在示例实施例中，每个网格 (Grid) 或 CGA 均使用三维坐标按照层级中的下一级来定义。每个 CTA 通过如上所述的硬件寄存器 (hardware registers) 在着色器 (shader) 中向软件暴露其 CTA 标识符 (CTA id) (X, Y, Z)。对于 GPC_CGAs，新的 S2R 硬件寄存器可用于确定或发现 GPC_ CGA 内由启动过程预置的一维 (1-dimensional) CGA_CTA_id。在一个实施例中，该 CGA_CTA_id 可直接用作共享内存 (shared memory) 索引 (shared memory index)（这在寻址共享内存时很有用，因为共享内存的每个段均可使用其对应的 CGA_CTA_id 来引用）。




[0154] The FIG. 12A example is for CTA #C within a grid containing GPC_CGAs, with the coordinate for the CTA within the whole grid being $(7,3,0)$ but the CGA_CTA_id within the GPC_CGA being the one-dimensional coordinate CgaCtald=4. The programming model based on a 3D coordinate within the whole grid is thus maintained, while providing an additional coordinate for the CTA within its CGA.

> 
[0154] 图12A的示例针对网格中GPC_CGA内的CTA #C，该CTA在整个网格中的坐标为$(7,3,0)$，但在GPC_CGA内的CGA_CTA_id为一维坐标CgaCtaId=4。因此，基于整个网格内三维坐标的编程模型得以保持，同时为CTA在其CGA内的位置提供了额外坐标。




[0155] Hardware-Based CGA Launch Guarantee

> 
[0155] 基于硬件的CGA启动保证




[0156] In an embodiment(s) shown in FIGS. 15A, 15B, 15C-1 & 15C-2, a main compute work distributor ("CWD") 20200043123 and in particular FIG. 7 and associated description for more information on an example GPU CWD and MPC for scheduling work. In an embodiment herein, the CWD 420 comprises registers, combinatorial logic and a hardware statement machine. Its functionality is expanded/ enhanced to provide a speculative CGA launch capability to confirm that resources are available to launch all CTAs in a CGA. If all CTAs of a CGA cannot be launched at the same time, then the CWD 420 does not launch any of the CTAs of the CGA, but instead waits until sufficient resources of the relevant GPU hardware domain become available so that all CTAs of the CGA can be launched so they run concurrently. In example embodiments, the CWD 420 supports nesting of multiple levels of CGAs (e.g., multiple GPC-CGAs within a GPU-CGA) using a multi-level work distribution architecture to provide CGA launch on associated hardware affinity/domain.

> 
在 FIGS. 15A、15B、15C-1 和 15C-2 所示的一个/多个实施例中，主计算工作分配器（main compute work distributor, CWD）20200043123，并且特别是 FIG. 7 及相关描述，用于获得关于用于调度工作的示例性图形处理单元（graphics processing unit, GPU）CWD 和 M 管道控制器（M-Pipe Controller, MPC）的更多信息。在本文的一个实施例中，CWD 420 包括寄存器、组合逻辑和硬件状态机（hardware statement machine）。其功能被扩展/增强，以提供推测性协作组阵列（cooperative group array, CGA）启动能力，确认有可用资源来启动一个 CGA 中的所有协作线程阵列（cooperative thread array, CTA）。如果一个 CGA 的所有 CTA 不能同时启动，则 CWD 420 不启动该 CGA 的任何 CTA，而是等待相关 GPU 硬件域（hardware domain）的足够资源变得可用，使得该 CGA 的所有 CTA 能够被启动从而并发运行。在示例实施例中，CWD 420 使用多级工作分配架构（multi-level work distribution architecture）来支持多级 CGA 的嵌套（例如，一个 GPU-CGA 内的多个 GPC-CGA，即图形处理簇（Graphics Processing Cluster, GPC）级 CGA），以在相关联的硬件亲和性/域（hardware affinity/domain）上提供 CGA 启动。




[0157] In more detail, CWD 420 shown in FIG. 15A launches the CTAs in a CGA after determining, using a speculative execution technique, that all CTAs of the CGA can fit on the hardware resources available in the specified hardware domain. In this way, CWD 420 in one example mode makes sure there are enough resources across all GPCs or other relevant hardware domain for all CTAs of the CGA before launching any. In one embodiment, the algorithm to launch CTAs of a CGA can borrow some techniques from legacy (non CGA) grid launch while first confirming that all CTAs of a CGA can be launched in a way that ensures they will run simultaneously.

> 
[0157] 更详细地，图15A所示的CWD 420在通过推测执行技术确定CGA的所有CTA均能适配于指定硬件域中的可用硬件资源之后，启动该CGA中的CTA。以此方式，CWD 420在一种示例模式中确保在启动任何CTA之前，所有GPC或其他相关硬件域中具有足够的资源用于该CGA的所有CTA。在一个实施例中，启动CGA的CTA的算法可以借用传统（非CGA）网格启动的一些技术，同时首先确认CGA的所有CTA能够以如下方式启动：确保它们将同时运行。




[0158] FIG. 15A shows the basic architecture of CWD 420, which includes a load balancer 422, resource trackers (TRTs) 425(0), 425(1), . . . 425(N-1), a TPC enable table 430, a local memory (LMEM) block index table 432, credit counters 434, a task table 436, and a priority-sorted task table 438. Each of the TRTs 425(0), 425(1), . . . 425(N-1) communicates with a corresponding TPC 340(0), 340(1), . . . 340(N-1). For more detail concerning legacy operation of these structures, see e.g., U.S. Pat. No. 10,817,338; US20200043123; US20150178879; and U.S. Pat. No. 10,217,183. In example embodiments, functionality of these and other structures is enhanced in example embodiments along the following lines: hardware circuit 420 is used to launch CGAs on the GPU while providing a hardware-based guarantee that all CTAs of a CGA can be launched at the same time. See for example [0159] In one embodiment, CWD 420 receives tasks from a CPU 212 that is cooperating with the GPU for various processes executing on the CPU 212. In example embodiments, each compute task to be performed by the GPU may correspond to a CGA (although non-CGA tasks may also be accommodated). Each process or application executing on the CPU 212 can issues such tasks. For example, the CPU 212 can execute one or more programs stored in non-transitory memory such as global memory to generate CGA launch commands that command the GPU to launch CGA grids.

> 
[0158] 图15A展示了CWD 420的基本架构，其中包括负载均衡器422、资源跟踪器(TRT) 425(0)、425(1)、...、425(N-1)、TPC使能表430、本地内存(LMEM)块索引表432、信用计数器434、任务表436以及按优先级排序的任务表438。每个TRT 425(0)、425(1)、...、425(N-1)均与对应的TPC 340(0)、340(1)、...、340(N-1)通信。关于这些结构的传统操作的更多细节，可参见例如美国专利第10,817,338号；US20200043123；US20150178879；以及美国专利第10,217,183号。在示例性实施例中，这些结构及其他结构的功能在示例性实施例中沿着以下方面得到增强：硬件电路420用于在GPU上启动CGA，同时提供基于硬件的保证，即CGA的所有CTA能够同时启动。参见例如[0159]在一个实施例中，CWD 420从CPU 212接收任务，该CPU与GPU协作执行CPU 212上运行的各类进程。在示例性实施例中，由GPU执行的每个计算任务可对应于一个CGA（尽管非CGA任务也可被容纳）。在CPU 212上执行的每个进程或应用均可发出此类任务。例如，CPU 212可执行存储于非暂时性存储器（如全局内存）中的一个或多个程序，以生成CGA启动命令，命令GPU启动CGA网格。




<table><tr><td>Function/Operation</td><td>Units Enhanced</td></tr><tr><td>Distributed CTA rasterization</td><td>M-Pipe Controllers (MPCs) instead of CWD</td></tr><tr><td>New launch packets for legacy</td><td>Compute Work Distributor (CWD), GPM, MPC,</td></tr><tr><td>grids/queues and CGAs</td><td>SM</td></tr><tr><td>Wider Bundles in compute pipe & new QMD format</td><td>Compute Pipe, CWD, GPM, MPC, SM</td></tr><tr><td>Parallel load balancer for CGAs</td><td>CWD</td></tr><tr><td>CTA complete bandwidth <br> improvements</td><td>GPM, SMCARB</td></tr><tr><td>CGA tracking and barriers</td><td>CWD, GPM, MPC, SM</td></tr><tr><td>CGA completions and DSMEM flush</td><td>GPM, MPC, SM</td></tr><tr><td>New S2R registers</td><td>SM</td></tr><tr><td>Error handling for SM2SM traffic</td><td>SM</td></tr><tr><td>New GPC/TPC numbering</td><td>CWD, GPM, MPC, SM, CTXSW</td></tr><tr><td>Compute Instruction Level Preemption <br> changes</td><td>MPC, SM, Trap handler</td></tr></table>

[0160] In operation, CPU 212 executes a driver program (see FIG. 15C-2) that generates "grid launch" (and other) commands for the GPU. The grid launch command has associated state parameters that define a grid of CGAs to be executed by the GPU. In one embodiment, the state parameters include size parameters that specify the number of CGAs in the grid, the number of CTAs in each CGA, and the number of threads in each CTA (see FIG. 15C-2, block 552, 554).

> 
[0160] 在操作中，中央处理器 (CPU) 212 执行驱动程序 (driver program)（参见图 15C-2），该程序生成针对图形处理器 (GPU) 的“网格启动” (grid launch)（以及其他）命令。该网格启动 (grid launch) 命令具有相关联的状态参数 (state parameters)，这些参数定义一个待由图形处理器 (GPU) 执行的协作组阵列 (CGA) 网格 (grid)。在一个实施例中，状态参数 (state parameters) 包括指定网格 (grid) 中协作组阵列 (CGA) 的数量、每个协作组阵列 (CGA) 中协作线程阵列 (CTA) 的数量以及每个协作线程阵列 (CTA) 中线程 (thread) 的数量的尺寸参数 (size parameters)（参见图 15C-2，方框 552、554）。




[0161] If the thread identifiers are multidimensional (e.g., 2-D, or 3-D), the size of the CTA in each dimension is specified; thus, the size might be specified as n0 for a CTA with 1-D thread IDs or as n0=d0*d1*d2 for a CTA with 3-D thread IDs. Similarly, if the CTA or CGA identifiers are multidimensional, the size of the grid in each dimension is specified. The state parameters also identify the CTA program to be executed by each thread, a source location (e.g., an array) in global memory (see FIG. 15) for input data for the grid and a destination location (e.g., an array) in global memory for output data produced by the grid. See for example U.S. Pat. Nos. 7,937,567; 9,513,975; and 9,928,109 for background on how the CPU can launch grids using for example a thread-oriented programming environment such as the CUDA™ programming environment from NVIDIA™. The CPU 212 also arranges for the threads to be executed by the SMs to be stored e.g., in global memory such that direct memory access hardware of the GPU can retrieve the threads through the system's memory management unit (MMU) for the SMs to execute (see FIG. 15)

> 
[0161] 如果线程标识符 (thread identifiers) 是多维的（例如 2-D 或 3-D），则指定协作线程数组 (CTA) 在每个维度上的大小；因此，对于具有 1-D 线程 ID 的 CTA，大小可指定为 n0，或者对于具有 3-D 线程 ID 的 CTA，大小可指定为 n0=d0*d1*d2。类似地，如果 CTA 或协作组数组 (CGA) 标识符是多维的，则指定网格 (grid) 在每个维度上的大小。状态参数还标识每个线程要执行的 CTA 程序、全局内存 (global memory) 中用于该网格输入数据的源位置（例如数组）（参见图 15），以及全局内存中用于该网格所产生的输出数据的目标位置（例如数组）。关于中央处理器 (CPU) 如何例如使用线程导向编程环境 (thread-oriented programming environment)（如 NVIDIA™ 的 CUDA™ 编程环境）启动网格的背景，参见例如美国专利第 7,937,567 号、第 9,513,975 号和第 9,928,109 号。CPU 212 还安排将待由流式多处理器 (SM) 执行的线程例如存储到全局内存中，使得图形处理器 (GPU) 的直接内存访问 (direct memory access) 硬件能够通过系统的内存管理单元 (MMU) 取回这些线程，以供 SM 执行（参见图 15）。




## Example CGA Launch Command

[0162] In example embodiments, a launch command from the CPU 212 to CWD 420 may specify a CGA grid, which includes an enumeration of the various dimensions of the composite thread blocks and CGAs. As one example, a CGA grid launch command could specify to run 10240 CGAs, where each CGA is 8 CTAs, where each CTA has 256 threads, where each thread has (needs) 64 registers, and where each CTA allocates $128\mathrm{\;KB}$ of shared memory, etc. These numbers are encoded into a launch command like $\{ 10240,8,256,64,128\}$ , and that is the information which the hardware work distributor CWD 420 processes when launching threads or CTAs on SMs. The CPU 212 sends such launch commands to a scheduler 410 within the GPU (FIG. 15C-2, block 558). In another embodiment, the SMs can issue these commands to CWD 420, i.e., tasks described as being performed by CPU 212 can also be done by the SMs.

> 
[0162] 在示例性实施例中，从CPU 212发往CWD 420的启动命令可以指定一个CGA网格，该网格包括对复合线程块和CGA的各个维度的枚举。作为一个示例，CGA网格启动命令可以指定运行10240个CGA，其中每个CGA为8个CTA，每个CTA有256个线程，每个线程有（需要）64个寄存器，并且每个CTA分配$128\mathrm{\;KB}$的共享内存（shared memory）等。这些数字被编码进诸如$\{ 10240,8,256,64,128\}$之类的启动命令中，而这正是硬件工作分发器CWD 420在SM上启动线程或CTA时所处理的信息。CPU 212将此类启动命令发送到GPU内的调度器410（FIG. 15C-2，块558）。在另一实施例中，SM可以将这些命令发往CWD 420，即，被描述为由CPU 212执行的任务也可以由SM来执行。




[0163] Using the above technique, the application program can launch many small CGAs in a GPC or other hardware partition but the number diminishes as the size of the CGA grows. At a certain point (depending on the hardware platform), no CGA can fit in the GPC or other hardware partition anymore, which may compromise code portability. If one assumes that every platform has at least one GPC with 4 TPCs, the maximum CGA size that guarantees compatibility across future architectures is 8 CTAs. A given application program could dynamically adjust CGA size based on querying the platform to determine the number of CGAs that can run concurrently in the GPU as a function of 1) CTA resource requirements and 2) number of CTAs per CGA.

> 
[0163] 使用上述技术，应用程序可以在图形处理集群 (GPC) 或其他硬件分区中启动许多小型协作组阵列 (CGA)，但随着 CGA 大小的增长，该数量会减少。在某个时刻（取决于硬件平台），GPC 或其他硬件分区中不再能容纳任何 CGA，这可能会损害代码可移植性。如果假设每个平台至少有一个包含 4 个纹理处理集群 (TPC) 的 GPC，则保证跨未来架构兼容性的最大 CGA 大小为 8 个协作线程阵列 (CTA)。给定应用程序可以基于查询平台来动态调整 CGA 大小，以确定图形处理器 (GPU) 中可并发运行的 CGA 数量，该数量是以下两者的函数：1) CTA 资源需求，以及 2) 每个 CGA 的 CTA 数量。




## [0164] GPU CGA Scheduling & Launch

[0165] In example embodiments, a scheduler 410 within the GPU receives tasks from the CPU 212 and sends them to the CWD 420 (FIG. 15C-1, blocks 502, 504). The CWD 420 queries and launches CTAs from multiple CGAs. In one embodiment, it works on one CGA at a time. For each CGA, CWD 420 speculatively launches all of the CTAs in the CGA, incrementing the "launch" registers to store the speculative launch. If all free slots in SMs or other processors in the hardware domain are exhausted before all CTAs of the CGA are speculatively launched, the CWD 420 terminates the launch and may try again later. If, in contrast, there are sufficient free slots for all CTAs in the CGA, the CWD 420 generates sm_masks from the "launch" registers accumulated in the speculative launch process (this sm_masks data structure stores reservation information for the number of CTAs to be run on each SM in the relevant hardware domain for the CGA launch), and moves on to a next CGA. The hardware allocates a CGA sequential number and attaches it to each sm_mask. It also attaches an end_of CGA bit to the last one to prevent interleaving of sm_masks from different CGAs.

> 
[0165] 在示例实施例中，图形处理器 (GPU) 内的调度器 410 接收来自中央处理器 (CPU) 212 的任务，并将其发送至计算工作分配器 (CWD) 420（图 15C-1，方框 502、504）。CWD 420 查询并启动来自多个协作组阵列 (CGA) 的协作线程数组 (CTA)。在一个实施例中，它一次处理一个 CGA。对于每个 CGA，CWD 420 推测性地启动该 CGA 中的所有 CTA，并递增“launch”寄存器以记录该推测性启动。如果在推测性启动该 CGA 的所有 CTA 之前，硬件域中的流式多处理器 (SM) 或其他处理器内的所有空闲槽位均已耗尽，则 CWD 420 终止此次启动，并可在之后重试。相反，如果存在足以容纳该 CGA 中所有 CTA 的空闲槽位，则 CWD 420 根据推测性启动过程中累积的“launch”寄存器生成 sm_masks（该 sm_masks 数据结构存储用于该 CGA 启动的、相关硬件域中每个 SM 上要运行的 CTA 数量的预留信息），然后继续处理下一个 CGA。硬件分配一个 CGA 顺序编号，并将其附加到每个 sm_mask 上。它还为最后一个 sm_mask 附加一个 end_of CGA 位，以防止来自不同 CGA 的 sm_masks 相互交错。




## Example CGA Launch Packet

[0166] Based on a successful speculative launch, CWD 420 sends launch packets such as the following to the GPCs (SMs). Such launch packets may for example include the following fields:

> 
[0166] 基于成功的推测性启动 (speculative launch)，CWD 420 向多个 GPC（SM）发送诸如下列的启动分组 (launch packet)。此类启动分组例如可以包括以下字段：




<table><tr><td>cwd2pdb_grid_cga_launch_sm_mask <br> task_id <br> vgpc_id</td><td>// launch GPC CGA CTAs // task identifier <br> // virtual GPC ID, which may be based on the number of non-floorswept TPCs that exist per GPC</td></tr><tr><td>sm_mask</td><td>// bitmask of SMs; each bit signifies a CTA launch to a corresponding SM; also includes a GPU CGA sequential number as discussed above</td></tr><tr><td>sm_mask1, <br> sm_mask2. . . .</td><td>CGA is assigned to run on the same SM // further SM bitmask(s) if more than one CTA of the specified</td></tr></table>

US 2023/0289189 A1

-continued

<table><tr><td>num_ctas <br> last_gpu_cga</td><td>sm_mask corresponds to last CTA of GPC CGA // # of 1 's in sm_mask i.e. CTAs first least significant bit with " 1 " in sm_mask corresponds to first CTA of GPC CGA and most significant bit with " 1 " in <br> // last packet of GPU CGA</td></tr></table>

[0167] CWD 420 may provide multiple iterative waves of sm_masks to map all CTAs in the CGA to SMs such that the CGA can launch. Once the SM masks are ready, the above launch packet is used to broadcast them (with the associated CGA ID) to all SM work schedulers of the GPU. In one embodiment, the CPU 212 attaches a GPU CGA sequential number to the launch command it sends to the GPU. This sequential number is prepended to the sm_masks generated for each GPC CGA and is used to map an sm_mask of every GPC CGA to the GPU CGA (it may also be used by any reorder unit before sending masks to the M-Pipe Controllers (MPCs) within individual SMs).

> 
[0167] 计算工作分发器 (CWD) 420 可提供多轮迭代波次的 sm_masks，以将协作组阵列 (CGA) 中的所有协作线程阵列 (CTA) 映射到流式多处理器 (SM)，从而使该 CGA 能够启动。一旦 SM 掩码 (SM masks) 准备就绪，就使用上述启动数据包 (launch packet) 将其（连同关联的 CGA ID）广播到图形处理器 (GPU) 的所有 SM 工作调度器 (work scheduler)。在一个实施例中，中央处理器 (CPU) 212 将 GPU CGA 序列号 (sequential number) 附加到其发送给 GPU 的启动命令。该序列号被前置到为每个图形处理集群 (GPC) CGA 生成的 sm_masks 中，并用于将每个 GPC CGA 的 sm_mask 映射到 GPU CGA（在将掩码发送到各个 SM 内的 M-Pipe 控制器 (MPC) 之前，任何重排序单元 (reorder unit) 也可以使用它）。




[0168] Broadcasting the launch packets to all SMs allows all MPCs within SMs to observe the entire sequence of CGA/CTA launches. By observing the stream of CGAs and CTAs, every SM's MPC (to which the grid is currently assigned) is able to carry out rasterization redundantly and independently. Also broadcast are lmem_blk_idx packets which carry lmem_blk_idx (see LMEM block index table 432 of FIG. 15A) from CWD 420 to the SMs.

> 
[0168] 将启动分组 (packet) 广播至所有 SM 使得 SM 内的所有 MPC 能够观察到 CGA/CTA 启动的整个序列。通过观察 CGA 和 CTA 的流，每个 SM 的 MPC（当前网格被分配到的）能够冗余且独立地执行光栅化。同样被广播的还有携带 lmem_blk_idx 的 lmem_blk_idx 分组（参见图 15A 的 LMEM 块索引表 432），其从 CWD 420 发送至各 SM。




[0169] Multi-Level Unified Work Distributor

> 
[0169] 多级统一工作分发器 (Multi-Level Unified Work Distributor)




[0170] FIG. 15B shows that in one embodiment, the CWD 420 comprises several levels of work distributors (WDs) to distribute CGA work. For example in the case of GPU CGAs made up of GPC CGAs, CWD 420 may implement two levels of work distributors:

> 
[0170] 图 15B 示出，在一个实施例中，计算工作分配器 (CWD) 420 包括若干级工作分配器 (work distributors, WDs)，用于分配协作组阵列 (CGA) 工作。例如，在 GPU 的 CGA 由 GPC 的 CGA 构成的情况下，CWD 420 可以实现两级工作分配器 (work distributors)：




[0171] a GPU2GPC work distributor 420a

> 
[0171] 一种 GPU2GPC 工作分配器 (GPU2GPC work distributor) 420a




[0172] a plurality of GPC2SM work distributors 420b $(\mathbf{0}) ,\mathbf{420}b(\mathbf{1}) ,\mathbf{420}b(\mathbf{2}) ,\ldots$

> 
[0172] 多个 GPC2SM 工作分配器 (work distributors) 420b $(\mathbf{0}) ,\mathbf{420}b(\mathbf{1}) ,\mathbf{420}b(\mathbf{2}) ,\ldots$




[0173] The first level 420a distributes GPC CGAs across GPCs. The second level (GPC-to-SM work distributors $\mathbf{420b}$ ) distributes CTAs to SMs within the GPCs.

> 
[0173] 第一级 (first level) 420a 将 GPC 协作组阵列 (GPC CGA) 分配至各 GPC。第二级（GPC 到 SM 工作分配器 (GPC-to-SM work distributor) $\mathbf{420b}$）将 CTA 分配至各 GPC 内的 SM。




[0174] Another level that precedes or is higher than the GPU-to-GPC level may be used to distribute $\mu \mathrm{GPU}$ CGAs to $\mu \mathrm{GPUs}$ (in one embodiment when there is $\mu \mathrm{GPU}$ , a GPU is made up of $\mu \mathrm{GPUs},\mu \mathrm{GPUs}$ are made up of $\mathrm{GPCs}$ , and GPCs are made up of TPCs or SMs). In particular, the GPU2GPC WD 420a distributes the potentially numerous (1 or more) constituent GPC CGAs of a GPU CGA to corresponding GPC2SM work distributors (FIG. 15C-2, block 506). The GPC2SM work distributors $\mathbf{420}b$ each distribute the CTAs of a GPC CGAs to SMs within the GPC (using for example a load balance mode or multi-cast mode, as described below). The unified work distributor (UWD) $\mathbf{420a}/\mathbf{420b}$ of FIG. 15B guarantees that all GPC CGAs in a GPU CGA can be launched together and that all CTAs in each GPC CGAs can be launched together.

> 
另一个先于GPU到GPC层级或高于GPU到GPC层级的层级可用于将$\mu \mathrm{GPU}$ CGA（协作组阵列，Cooperative Group Array）分发到$\mu \mathrm{GPUs}$（在一个实施例中，当存在$\mu \mathrm{GPU}$时，一个GPU由$\mu \mathrm{GPUs}$组成，$\mu \mathrm{GPUs}$由GPC（图形处理簇，Graphics Processing Cluster）组成，而GPC由TPC（纹理处理簇，Texture Processing Cluster）或SM（流式多处理器，Streaming Multiprocessor）组成）。具体而言，GPU2GPC WD（工作分发器，work distributor）420a将GPU CGA的各个组成GPC CGA（可能为1个或更多个）分发到对应的GPC2SM工作分发器（图15C-2，框506）。GPC2SM工作分发器$\mathbf{420}b$各自将GPC CGA的CTA（协作线程阵列，Cooperative Thread Array）分发到该GPC内的SM（例如使用如下所述的负载均衡模式或多播模式）。图15B的统一工作分发器（UWD，unified work distributor）$\mathbf{420a}/\mathbf{420b}$保证GPU CGA中的所有GPC CGA可以一起启动，并且每个GPC CGA中的所有CTA可以一起启动。




[0175] In other embodiments supporting deeper nesting of CGAs, this UWD can be expanded to any number of levels needed. In more detail, the CWD 420 in one embodiment may include or activate a hierarchical three-level unified work distributor (UWD) for CGA grids that require such functionality:

> 
[0175] 在支持 CGA（合作组阵列，Cooperative Group Array）更深嵌套 (deeper nesting of CGAs) 的其他实施例中，此统一工作分配器 (unified work distributor, UWD) 可扩展至所需的任意层级数。更详细地，在一个实施例中，CWD 420 可包括或激活一个用于需要此类功能的 CGA 网格 (CGA grids) 的分层三级统一工作分配器 (hierarchical three-level unified work distributor, UWD)：




[0176] The GPU2SM Work Distributor (GPU2SM WD) handles CTAs and GPU CGAs made up of CTAs.

> 
[0176] GPU2SM工作分发器 (GPU2SM Work Distributor, GPU2SM WD) 负责处理协作线程阵列 (CTA) 以及由 CTA 组成的 GPU 协作组阵列 (CGA)。




[0177] The GPU2GPC Work Distributor (GPU2GPC WD) orchestrates the load balancing of GPC CGAs and GPU CGAs made up of GPC CGAs. It talks to the lowest level of work distributor-GPC2SM WD

> 
[0177] GPU到GPC工作组调度器(GPU2GPC WD)负责协调GPC CGA和由GPC CGA组成的GPU CGA的负载均衡。它与最底层的工作组调度器——GPC到SM工作组调度器(GPC2SM WD)进行通信。




[0178] The GPC2SM Work Distributor (GPC2SM WD) handles the actual load balancing for GPC CGAs. There are N GPC2SM WDs in the UWD, one for each virtual GPC in the GPU.

> 
[0178] GPC2SM 工作分配器 (GPC2SM Work Distributor, GPC2SM WD) 负责 GPC CGA 的实际负载均衡 (load balancing)。UWD 中有 N 个 GPC2SM WD，GPU 中的每个虚拟 GPC (virtual GPC) 对应一个。




[0179] The UWD in one embodiment is thus aware of the GPC/TPC hierarchy in order to facilitate the spatial affinity of CGAs (e.g. all CTAs from a GPC CGA are to be launched on the same GPC). However in one embodiment, the UWD does not perform rasterization of CTA grid coordinates; rather, this function (which in previous implementations of some GPUs was performed by CWD) is moved to the SMs (and in particular, to the MPCs within the SM) as synchronized by a state synchronization operation.

> 
[0179] 因此，在一个实施例中，UWD了解GPC/TPC层级结构，以促进CGA的空间亲和性（例如，来自GPC CGA的所有CTA将在同一GPC上启动）。然而，在一个实施例中，UWD不执行CTA网格坐标的光栅化；相反，该功能（在某些GPU的先前实现中由CWD执行）被移至SM（特别是移至SM内的MPC），并由状态同步操作进行同步。




## Example CWD 420 Speculative Launch Process

[0180] In an embodiment, the UWD 420a, 420b performs the following processes in response to receipt of a CGA launch command from CPU 212:

> 
[0180] 在一个实施例中，UWD 420a、420b响应于从CPU 212接收到CGA启动命令而执行以下过程：




[0181] I. Speculative Launch of a CGA (FIG. 15C-2, block 508)

> 
[0181] 一、协作组阵列 (CGA) 的推测性启动（图 15C-2，块 508）




[0182] Phase 1:

[0183] The first step is a state snapshot: read the remaining number of GPU CGAs from task table 436 (FIG. 15A), and clamp it based on remaining_GPU_CGAs. A load balance session can be limited to one GPU_GPC_CGA at a time.

> 
[0183] 第一步是状态快照 (state snapshot)：从任务表 (task table) 436（图 15A）中读取剩余的 GPU 协作组阵列 (CGA) 数量，并根据 remaining_GPU_CGAs 对其进行钳制 (clamp)。一个负载均衡会话 (load balance session) 可以限制为一次仅处理一个 GPU_GPC_CGA。




[0184] Phase 2:

[0185] For a GPC CGA, the CWD 420 performs a query+ launch process until there are no more remaining GPC CGAs, where "query" constitutes a speculative launch and "launch" constitutes the actual launch. In one embodiment, the "query" is completed for all CTAs in the CGA structure before any CTAs are launched. For example, in the case of a GPU CGA with multiple GPC CGAs, the CWD 420 will launch the GPU CGA only if all of its constituent GPC CGAs are guaranteed to receive free slots across the GPU. In order to ascertain that, each constituent GPC CGA (of the GPU CGA) is speculatively launched and checked (but not actually launched to SMs) before any CTA is launched.

> 
[0185] 对于图形处理集群 (GPC) 协作组数组 (CGA)，计算工作分配器 (CWD) 420 执行“查询+启动”流程，直到没有剩余的 GPC CGA 为止，其中“查询”构成推测性启动，而“启动”构成实际启动。在一个实施例中，在启动任何 CTA 之前，对 CGA 结构中的所有 CTA 完成“查询”。例如，在具有多个 GPC CGA 的 GPU CGA 的情况下，只有当 GPU CGA 的所有组成部分 GPC CGA 都保证在整个 GPU 中获得空闲槽位时，CWD 420 才会启动该 GPU CGA。为了确认这一点，在启动任何 CTA 之前，对 GPU CGA 的每个组成部分 GPC CGA 进行推测性启动和检查（但并未实际启动到 SM）。




[0186] In one embodiment, each GPU CGA may be processed in two passes: speculative launch and actual launch.

> 
[0186] 在一个实施例中，每个GPU协作群组阵列(CGA)可通过两阶段处理：投机性启动与实际启动。




[0187] Speculative CGA Launch

[0188] Pass I: Speculative Launch to "Check if all constituent GPC CGAs will find a home"

> 
[0188] 阶段 I (Pass I)：推测性启动 (Speculative Launch) 以“检查所有构成 GPC (Graphics Processing Cluster) 的 CGA (Cooperative Group Array) 是否都能找到归属”




[0189] Say the number of GPC CGAs in a GPU CGA is "N". To ascertain the above, the CWD 420 speculatively launches N GPC CGAs.

> 
[0189] 假设GPU CGA中的GPC CGA数量为“N”。为了确认上述内容，CWD 420推测性地启动N个GPC CGA。




[0190] Referring to FIG. 15B, GPU2GPC WD 420a sends query commands to all GPC2SM WDs 420b. Each individual GPC2SM performs speculative scheduling for all CTAs of a GPC CGA assigned to it and generates a speedy and valid response for the query. In an example embodiment, since the speculative launch test will be repeated for each GPC CGA within a GPU CGA, each GPC2SM includes a free slot register and a launch slot register per SM to store its prior responses. In implementations that have a single free slot and launch slot register per SM, the free slot value per SM used in an iteration after the first speculative scheduling of a GPC CGA may be "free slot value"-"current launch slot value" to account for already speculatively scheduled CGAs.

> 
[0190] 参考图 15B，GPU 到 GPC 的工作分发器 (GPU2GPC WD) 420a 向所有 GPC 到 SM 的工作分发器 (GPC2SM WD) 420b 发送查询命令。每个单独的 GPC2SM 为分配给它的一个 GPC 协同组阵列 (GPC CGA) 的所有 CTA 执行推测性调度 (speculative scheduling)，并针对该查询生成快速且有效的响应。在一个示例实施例中，由于推测性启动测试 (speculative launch test) 将针对 GPU 协同组阵列 (GPU CGA) 内的每个 GPC CGA 重复进行，每个 GPC2SM 为每个 SM 包含一个空闲槽寄存器 (free slot register) 和一个启动槽寄存器 (launch slot register)，以存储其先前的响应。在每 SM 具有单个空闲槽寄存器和启动槽寄存器的实现方式中，在首次对一个 GPC CGA 进行推测性调度之后的迭代中所使用的每 SM 空闲槽值可以为“空闲槽值”-“当前启动槽值”，以计入已经过推测性调度的 CGA。




[0191] GPU2GPC WD collects the responses from the GPC2SM WDs, counts the number of "valids" and accumulates to a counter. This completes a first query iteration. The GPU2GPC WD continues to query all GPC2SM WDs again until the counter reaches the number of GPC CGAs per GPU CGA. If the GPU2GPC WD fails to collect enough "valids", the GPU2GPC WD will terminate the session because there are not enough free slots to guarantee all CTAs in all GPC CGAs in the GPU CGA can be launched together (FIG. 15C-2, "no" exit to decision block 510).

> 
[0191] GPU2GPC工作分发器 (GPU2GPC WD) 收集来自GPC2SM工作分发器 (GPC2SM WD) 的响应，统计“有效项 (valids)”的数量并累加到计数器 (counter) 中。由此完成第一次查询迭代。GPU2GPC工作分发器 (GPU2GPC WD) 继续再次查询所有GPC2SM工作分发器 (GPC2SM WD)，直到计数器达到每个GPU级协作组阵列 (GPU CGA) 所包含的GPC级协作组阵列 (GPC CGA) 的数量。如果GPU2GPC工作分发器未能收集到足够的“有效项 (valids)”，则终止会话 (session)，因为没有足够的空闲槽位 (free slots) 来保证GPU级协作组阵列 (GPU CGA) 中所有GPC级协作组阵列 (GPC CGA) 内的所有协作线程阵列 (CTA) 能够一起启动（图 15C-2，判定框 510 的“否”出口）。




[0192] In some embodiments, different GPCs can have different numbers of SMs. In one embodiment, CWD 420 may also implement a counter per GPC to track the number of GPC CGAs that can simultaneously execute on a given GPC. Each counter is initialized based on the number of SMs in a corresponding GPC (e.g., for a given chip number). CWD 420 decrements the appropriate GPC counter whenever a new GPC CGA is launched, and increments the appropriate counter whenever a cga_complete packet arrives from a given GPC.

> 
[0192] 在一些实施例中，不同的GPC可以具有不同数量的SM。在一个实施例中，CWD 420还可以实现每个GPC的计数器，以跟踪能够在给定GPC上同时执行的GPC CGA的数量。每个计数器基于对应GPC中的SM数量进行初始化（例如，针对给定的芯片编号）。每当启动新的GPC CGA时，CWD 420就递减相应的GPC计数器，并且每当从给定GPC接收到cga_complete分组 (packet)时，就递增相应的计数器。




## Example CGA Load Balancing

[0193] In example embodiments, CWD 420 may distribute CTAs in a GPC_CGA to SMs/cores within GPCs using different hardware-based modes such as:

> 
[0193] 在示例性实施例中，计算工作分发器 (CWD) 420 可以使用不同的基于硬件的模式 (hardware-based modes)，将 GPC_CGA 中的协作线程数组 (CTA) 分发至 GPC 内的流多处理器/核心 (SM/core)，所述模式例如：




[0194] LOAD_BALANCING-CTAs are sent to the least loaded SMs/cores within a GPC or other hardware domain. This mode allows the CWD 420 to place the CTAs anywhere within the GPC or other relevant hardware domain. For example, this may result in more than one CTA (or even all CTAs for small CTAs) from the same CGA running on the same SM.

> 
[0194] 负载均衡 CTA (LOAD_BALANCING-CTAs) 被发送到 GPC 或其他硬件域内负载最轻的 SM/核心。该模式允许 CWD 420 将 CTA 放置在 GPC 或其他相关硬件域内的任意位置。例如，这可能导致来自同一 CGA 的多个 CTA（甚至对于小型 CTA 而言全部 CTA）在同一 SM 上运行。




[0195] MULTI_CAST-the hardware-based scheduler distributes CTAs across SMs/cores within a GPC or other relevant hardware domain with at most one CTA per SM from the same CGA. This mode guarantees that each CTA will run on a different SM-meaning that all the interconnections and resources provided by those plural SMs can be brought to bear on executing the CGA. CTAs are scheduled first onto partitions where both (all) SMs/cores can take a CTA, then onto partitions with only one (less than all) SM(s) available.

> 
[0195] 多播 (MULTI_CAST) - 基于硬件的调度器将 CTA 分布到 GPC 或其他相关硬件域内的 SM/核心上，同一 CGA 的每个 SM 上最多分配一个 CTA。此模式保证每个 CTA 将在不同的 SM 上运行——这意味着那些多个 SM 所提供的所有互连和资源均可用于执行该 CGA。首先将 CTA 调度到所有（全部）SM/核心均可接纳 CTA 的分区上，然后调度到仅有一个（少于全部）SM 可用的分区上。




[0196] MULTI_CAST mode guarantees CTAs are well distributed across SMs/cores (rather than allowing multiple CTAs on the same SM) which provides the maximum interconnect resources for the CGA. MULTI_CAST mode may be used on GPC_CGAs that want to take advantage of the new multicast hardware in the SM and generic network interface controller (GNIC), for example the Tensor Memory Access Unit (TMA) as described in above-identified U.S. patent application Ser. No. 17/691,276 filed Mar. 10, 2022 entitled "Method And Apparatus For Efficient Access To Multidimensional Data Structures And/Or Other Large Data Blocks" (20-SC-0403US01; 6610-91).

> 
[0196] 多播 (MULTI_CAST) 模式保证协作线程阵列 (CTA) 在流式多处理器/核心 (SM/core) 之间良好分布（而不是允许同一 SM 上存在多个 CTA），从而为协作组阵列 (CGA) 提供最大互连资源。多播 (MULTI_CAST) 模式可用于希望利用 SM 和通用网络接口控制器 (GNIC) 中新的多播硬件的 GPC_CGA，例如上述已标识的美国专利申请第 17/691,276 号（2022 年 3 月 10 日提交，标题为“Method And Apparatus For Efficient Access To Multidimensional Data Structures And/Or Other Large Data Blocks”）（20-SC-0403US01; 6610-91）中描述的张量内存访问单元 (TMA)。




[0197] More information about these LOAD_BALANCING and MULTI_CAST approaches may be found in above-identified U.S. patent application Ser. No. 17/691,288 filed Mar. 10, 2022 entitled "Programmatically Controlled Data Multicasting Across Multiple Compute Engines" (20-SC- 0612US01; 6610-97); and above-identified U.S. patent application Ser. No. 17/691,872 filed Mar. 10, 2022 entitled "Techniques for Scalable Load Balancing of Thread Groups in a Processor" (21-SC-0064; 6610-104).

> 
[0197] 关于这些负载均衡 (LOAD_BALANCING) 和多播 (MULTI_CAST) 方法的更多信息，可参见上文指出的美国专利申请第 17/691,288 号（2022 年 3 月 10 日提交，发明名称为“跨多个计算引擎的程序控制数据多播”）（20-SC-0612US01；6610-97）；以及上文指出的美国专利申请第 17/691,872 号（2022 年 3 月 10 日提交，发明名称为“处理器中线程组的可扩展负载均衡技术”）（21-SC-0064；6610-104）。




[0198] Actual CGA Launch

[0199] Pass II: "Reset. Then, Query+Launch"-Actual Launch of the CGA (FIG. 15C-2, block 512)

> 
[0199] 第二阶段 (Pass II)：“重置 (Reset)。然后，查询+启动 (Query+Launch”——CGA的实际启动（图15C-2，方块512）




[0200] If Pass 1 (speculative launch) succeeds, guaranteeing enough free resources for the entire GPU CGA, the CWD 420 begins Pass 2=> which is the actual launch. This involves:

> 
[0200] 若第一遍 (Pass 1)（推测性启动 (speculative launch)）成功，保证为整个 GPU CGA 提供足够的空闲资源，则 CWD 420 开始第二遍 (Pass 2)=>，即实际启动。这涉及：




[0201] resetting all GPC2SM WDs' launch slot registers;

> 
[0201] 重置所有GPC2SM WD的启动槽寄存器；




[0202] allocating a GPU CGA sequential number (for reordering);

> 
[0202] 分配 GPU 协作组阵列 (CGA) 顺序编号（用于重新排序）；




[0203] launching the constituent GPC CGAs (of the GPU CGA) one by one; and

> 
[0203] 逐一启动构成 GPU 协作组阵列 (CGA) 的各个 GPC 协作组阵列 (CGA)；以及




[0204] repeat "query" and "launch" for each of the GPC2SM WDs to launch the CTAs in each GPC CGA on the SMs.

> 
[0204] 针对每个 GPC2SM 工作分发器 (work distributor, WD) 重复“query”（查询）和“launch”（启动）操作，从而把每个 GPC CGA（协作组阵列 (CGA)）中的 CTA（协作线程阵列 (CTA)）启动到各 SM（流式多处理器 (SM)）上。




[0205] Allocating CGA Memory Slots in Linear Memory [0206] In example embodiments, the CWD 420 is also responsible for allocating CGA memory slots in a linear memory pool (see below) and flushing and recycling slots. Assuming CWD determines there are enough resources and phase 2 above is completed or is proceeding, CWD 420 passes information to GPM function circuit blocks which reside within the GPCs. Each GPM allocates a barrier slot, and also allocates the CGA_id and tracks when all CTAs in a GPC CGA complete. The MPC (M-Pipe Controller) circuit within each SM meanwhile tracks slots per CTA, and participates in launching the CTA onto its associated SM to actually do the work. When the work is done, the SM reports CTA complete status to GPM. When the GPM circuit receives status information that all the CTAs in the CGA have completed (FIG. 15C-2, block 514) and all memory allocations to the CGA have been flushed (FIG. 15C-2, block 516), the GPM circuit can signal the CWD 420 to free the CGA memory slot in the pool so it can be allocated to another CGA (FIG. 15C-2, block 518).

> 
[0205] 在线性存储器中分配 CGA（Cooperative Group Array，协作组阵列）存储器槽

[0206] 在示例性实施例中，CWD 420 还负责在线性存储器池（linear memory pool，见下文）中分配 CGA 存储器槽，以及刷新和回收这些槽。假设 CWD 确定资源充足，并且上述阶段 2 已经完成或正在继续，则 CWD 420 将信息传递给驻留在各个 GPC（Graphics Processing Cluster，图形处理集群）内的 GPM 功能电路块。每个 GPM 分配一个屏障槽（barrier slot），并分配 CGA_id，同时跟踪 GPC 中 CGA 的所有 CTA（Cooperative Thread Array，协作线程阵列）何时完成。与此同时，每个 SM（Streaming Multiprocessor，流式多处理器）内的 MPC（M-Pipe Controller）电路跟踪每个 CTA 的槽，并参与将 CTA 启动到其关联的 SM 上，以实际执行工作。工作完成后，SM 向 GPM 报告 CTA 完成状态。当 GPM 电路接收到状态信息，表明 CGA 中的所有 CTA 均已完成（图 15C-2，块 514），并且对 CGA 的所有存储器分配均已刷新（图 15C-2，块 516）时，GPM 电路可向 CWD 420 发送信号，以释放池中的 CGA 存储器槽，使其可分配给另一个 CGA（图 15C-2，块 518）。




[0207] CGA Shared Memory

[0208] In example embodiments, new support and provisions are made to enable sharing of memory allocations between CTAs of a CGA. Now that CTAs of a CGA can run on different SMs, example embodiments provide hardware support for sharing memory across SMs - and thus across CGAs.

> 
[0208] 在示例实施例中，提供了新的支持和规定，以实现协作组阵列（CGA）的协作线程阵列（CTA）之间的内存分配共享。既然CGA的CTA可以在不同的流式多处理器（SM）上运行，示例实施例提供了用于跨SM——并因此跨CGA——共享内存的硬件支持。




[0209] Embodiments provide different types of such shared memory such as:

> 
[0209] 实施例提供了此类共享存储器 (shared memory) 的不同类型，诸如：




[0210] Distributed shared memory (DSMEM)

> 
[0210] 分布式共享内存 (DSMEM)




[0211] Linear shared global memory.

> 
[0211] 线性共享全局内存 (Linear shared global memory)。




[0212] Such shared memory is in addition to and/or improves upon memory within and/or local to an SM that is shared between the threads of a CTA running on the SM.

> 
[0212] 此类共享内存 (shared memory) 是对流式多处理器 (SM) 内部和/或本地的内存的补充和/或改进，该内存由运行在该 SM 上的协作线程阵列 (CTA) 的线程之间共享。




[0213] For example, in example embodiments, each CTA in a GPC_CGA may reference shared memory (e.g., in L1 cache) for all other CTAs that are part of its CGA-even those executing on different SMs. The hardware also supports direct SM-to-SM communication for loads/stores/ atomics within the shared memory of the entire GPC_CGA.

> 
[0213] 例如，在示例性实施例中，GPC_CGA 中的每个 CTA 可以引用属于其 CGA 的所有其他 CTA 的共享存储器（例如，位于 L1 缓存中）——即使那些 CTA 正在不同的 SM 上执行。硬件还支持对整个 GPC_CGA 的共享存储器内的加载/存储/原子操作进行直接的 SM 间通信。




[0214] As described in detail below and as shown in FIGS. 16A & 16B, distributed shared memory DSMEM is made up of at least a portion of memory local to/within each SM, and hardware interconnections and other functionality that allow SMs to access each others' local memory. This DSMEM enables each CTA to expose its part of memory as a contiguous segment with holes in the address space between the segments for each CTA. Such shared memory provides increased ability to exploit data localization and data re-use. To reduce data exchange latency, example technology herein also provides faster data exchanges via the CGA shared memory. Such data exchanges are many times faster than data exchange via global memory, based on improved hardware based synchronization. See e.g., above-identified U.S. patent application Ser. No. 17/691,296 filed Mar. 10, 2022 entitled "Hardware Accelerated Synchronization With Asynchronous Transaction Support" (20-SH-0601US01; 6610- 98).

> 
[0214] 如下文详细描述并如图16A和16B所示，分布式共享内存 (distributed shared memory, DSMEM) 至少由每个流式多处理器 (streaming multiprocessor, SM) 本地/内部的存储器的一部分，以及允许各SM访问彼此本地存储器的硬件互连 (hardware interconnections) 和其他功能组成。该DSMEM使每个协作线程阵列 (cooperative thread array, CTA) 能够将其那部分存储器暴露为连续段 (contiguous segment)，其中在每个CTA的段之间的地址空间 (address space) 中存在空洞 (holes)。这种共享存储器 (shared memory) 提供了更强的能力来利用数据局部性 (data localization) 和数据复用 (data re-use)。为降低数据交换延迟 (data exchange latency)，本文的示例技术还通过协作组阵列 (cooperative group array, CGA) 共享存储器提供更快的数据交换。基于改进的基于硬件的同步 (hardware based synchronization)，此类数据交换比经由全局内存 (global memory) 的数据交换快许多倍。参见例如上述指明的美国专利申请序列号 17/691,296，其于2022年3月10日提交，题为“具有异步事务支持的硬件加速同步 (Hardware Accelerated Synchronization With Asynchronous Transaction Support)”(20-SH-0601US01; 6610- 98)。




[0215] CTAs within a CGA may also exchange through global memory based on conventional protocols (e.g., the producer stores the data to global memory then executes a MEMBAR.GPU command to make the memory location visible across the GPU or other hardware partition, and sets a write flag; the consumer polls on the flag, invalidates its own L1 cache values and loads the data from global memory). In example embodiments, hardware improvements support a linear shared global memory that all CTAs within a CGA may also share.

> 
[0215] 计算组阵列 (CGA) 内的协作线程阵列 (CTA) 也可以基于常规协议通过全局内存 (global memory) 进行交换（例如，生产者将数据存储到全局内存，然后执行一条 MEMBAR.GPU 命令以使该内存位置在整个图形处理器 (GPU) 或其他硬件分区内可见，并设置一个写标志；消费者轮询该标志，使其自身的 L1 缓存的值无效，并从全局内存加载数据）。在示例性实施例中，硬件改进支持一种线性共享全局内存 (linear shared global memory)，CGA 内的所有 CTA 也可以共享该线性共享全局内存。




[0216] FIGS. 17A and 17B illustrate example CGA scenarios in which a CGA executes on any number of (in this case four or more) SMs. In example embodiments, all CTA threads within a CGA may reference two different types of commonly-accessible shared memory: distributed shared memory (DSMEM) and CGA linear shared memory. For DSMEM, hardware support in the GPU allows the different CTAs in a CGA to read and write each other's shared memory. Thus, load, store and atomic memory accesses by a first CTA can target shared memory of a second CTA, where the first and second CTAs are within the same CGA.

> 
[0216] 图 17A 和 17B 展示了示例性协作组阵列 (Cooperative Group Array, CGA) 场景，其中 CGA 在任意数量（此处为四个或更多）的流式多处理器 (Streaming Multiprocessor, SM) 上执行。在示例性实施例中，CGA 内的所有协作线程阵列 (Cooperative Thread Array, CTA) 的线程可以引用两种不同类型的可共同访问的共享内存 (shared memory)：分布式共享内存 (Distributed Shared Memory, DSMEM) 和 CGA 线性共享内存 (CGA linear shared memory)。对于 DSMEM，图形处理器 (Graphics Processing Unit, GPU) 中的硬件支持允许 CGA 中的不同 CTA 读取和写入彼此的共享内存。因此，由第一 CTA 执行的加载 (load)、存储 (store) 和原子内存访问 (atomic memory access) 可以以第二 CTA 的共享内存为目标，其中第一 CTA 和第二 CTA 位于同一 CGA 内。




## [0217] CTA Linear Shared Memory

[0218] In example embodiments, the CTAs in a GPC_ CGA may also or alternatively allocate memory from a common data pool in global memory. In some embodiments, this data pool is completely under software control with certain strategic hardware support (e.g., memory slot allocation with throttling). The pool can be sized so that memory requested by all the executing GPC_CGAs always fits in near memory such as an L2 cache for decreased latency, or it can be sized to provide much larger shared memory structure than could ever fit in an L1 or L2 cache. As shown in FIG. 17B, such a common "CGA linear shared memory" data pool may be used for data that has no additional hierarchy or does not fit in other types of CGA shared memory. Such CGA linear shared memory is allocated to a CGA and is equally accessible by all threads of the CTAs in the CGA to provide uniform access shared memory, thereby simplifying the programming model.

> 
[0218] 在示例性实施例中，GPC_CGA 中的协作线程阵列 (CTA) 还可以或替代地从全局内存 (global memory) 中的公共数据池 (common data pool) 分配内存。在一些实施例中，该数据池完全由软件控制，并具有某些策略性硬件支持（例如，带节流的内存槽分配 (memory slot allocation with throttling)）。该池的大小可以被设定为：所有正在执行的 GPC_CGA 所请求的内存始终能容纳在诸如 L2 缓存 (L2 cache) 的近端内存 (near memory) 中，以降低延迟；或者其大小可以被设定为提供远大于任何 L1 或 L2 缓存所能容纳的共享内存 (shared memory) 结构。如图 17B 所示，这种公共的“CGA 线性共享内存 (CGA linear shared memory)”数据池可用于没有额外层级或无法容纳在其他类型 CGA 共享内存 (CGA shared memory) 中的数据。这种 CGA 线性共享内存被分配给一个 CGA，并且可由该 CGA 中各 CTA 的所有线程同等访问，以提供统一访问共享内存 (uniform access shared memory)，从而简化编程模型。




[0219] In one embodiment, this CGA linear shared memory is linearly addressed. Because the CGA linear shared memory is in global memory, it may be based on (cached) DRAM in a particular hardware domain the CGA specifies, with hardware assisting in allocating a "CGA memory slot" of such linear shared global memory to each CGA provided at CGA launch. The CGA linear shared memory offers ease of programming by providing across-CGA memory that is similar in context to CTA shared memory accessible by all threads within a CTA offered by previous GPU generations. The memory pool may be allocated for a context (different contexts may use different pools) and software may control such parameters as organization, total size, size per CGA, sharing across CGAs, etc.

> 
[0219] 在一个实施例中，该CGA线性共享内存 (CGA linear shared memory) 采用线性寻址。由于CGA线性共享内存位于全局内存 (global memory) 中，它可能基于CGA所指定的特定硬件域中的（缓存）DRAM，并由硬件协助在CGA启动时为每个CGA分配此类线性共享全局内存 (linear shared global memory) 的“CGA内存槽 (CGA memory slot)”。CGA线性共享内存通过提供跨CGA的内存，在上下文上与先前GPU代际所提供的、可由CTA内所有线程访问的CTA共享内存 (CTA shared memory) 类似，从而提供了编程的便利性。该内存池可以为上下文 (context) 分配（不同上下文可使用不同池），软件可控制组织方式、总大小、每个CGA的大小、跨CGA共享等参数。




[0220] FIG. 17C illustrates example new GPC_CGA capabilities providing linear shared global memory that is partitioned based on hardware domain specified by CGA and also provides CTA DSMEM that is shared across a CGA. In this case, each of the two GPC_CGAs shown is made up CTAs executing on two SMs. Thus, a first GPC_CGA(0) executes on a GPC comprising SM0, SM1; and a second GPC_CGA(1) executes on a further GPC comprising SM2, SM3. Within each GPC, all CTA threads may also reference the CGA linear shared global memory and the DSMEM. However, the first GPC_CGA cannot see the second GPC_ CGA's CGA linear shared global memory or DSMEM and vice versa. Those resources are visible to only one GPC CGA at a time. This example thus illustrates that in some non-limiting examples, the hardware resources can provide CGA linear shared global memory and DSMEM across the particular hardware domain the CGA specifies, but does not permit sharing outside of that particular hardware domain. Thus, the hardware supports shared memory that shares data across all thread groups of a CGA but does not share data to additional thread groups that are not part of the CGA. Such sharing arrangements and associated limitations can be useful for example in multi-user contexts where different users or different applications run on different GPU hardware partitions.

> 
[0220] 图 17C 示出了示例性的新 GPC_CGA 能力，这些能力提供线性共享全局内存 (linear shared global memory)，其根据由协作组阵列 (CGA) 指定的硬件域 (hardware domain) 进行分区，并且还提供在 CGA 内共享的 CTA 分布式共享内存 (DSMEM)。在此情况下，所示的两个 GPC_CGA 中的每一个都由在两个流式多处理器 (SM) 上执行的协作线程阵列 (CTA) 构成。因此，第一 GPC_CGA(0) 在包括 SM0、SM1 的图形处理集群 (GPC) 上执行；第二 GPC_CGA(1) 在包括 SM2、SM3 的另一 GPC 上执行。在每个 GPC 内，所有 CTA 线程还可以引用 CGA 线性共享全局内存和 DSMEM。然而，第一 GPC_CGA 无法看到第二 GPC_CGA 的 CGA 线性共享全局内存或 DSMEM，反之亦然。这些资源一次仅对一个 GPC CGA 可见。因此，该示例说明：在一些非限制性示例中，硬件资源可以在 CGA 指定的特定硬件域内提供 CGA 线性共享全局内存和 DSMEM，但不允许在该特定硬件域之外共享。因而，硬件支持如下共享内存：其在 CGA 的所有线程组 (thread groups) 之间共享数据，但不向不属于该 CGA 的额外线程组共享数据。此类共享安排及相关限制可以是有用的，例如在多用户上下文 (multi-user contexts) 中，其中不同用户或不同应用运行在不同的 GPU 硬件分区 (GPU hardware partitions) 上。




[0221] Linear Shared Global Memory Allocation and Control

> 
[0221] 线性共享全局内存 (linear shared global memory) 分配 (allocation) 与控制 (control)




[0222] An example linear shared global memory implementation is based on having a global CGA_linear_memory_slot index which is allocated and recycled by hardware. See FIGS. 13 & 14A. Most of the memory management may then be done by software based on the unique CGA_linear_ memory_slot supplied to each running CGA that requires CGA linear shared global memory. The linear shared global memory may be regular global memory that can be cached in the L2 cache and backed by physical addresses in DRAM such that no special logic is required in the memory management unit (MMU) or the L2 cache.

> 
[0222] 一个示例性线性共享全局内存 (linear shared global memory) 实现基于具有一个全局 CGA_linear_memory_slot 索引，该索引由硬件 (hardware) 分配并回收。参见图 13 和 14A。于是，大部分内存管理可由软件 (software) 基于提供给每个需要 CGA 线性共享全局内存 (CGA linear shared global memory) 的运行中 CGA 的唯一 CGA_linear_ memory_slot 来完成。该线性共享全局内存可以是常规全局内存 (regular global memory)，其可缓存在 L2 缓存 (L2 cache) 中并由 DRAM 中的物理地址 (physical addresses) 支持，使得内存管理单元 (memory management unit, MMU) 或 L2 缓存中不需要特殊逻辑。




[0223] In one example embodiment, the hardware provides a unique global CGA linear memory slot index per GPC-sized CGA identifying which of the buffers in the pool the CGA is using, and uses this slot index to prevent CGA launch until a memory slot is available in the range the grid specifies. In such implementations, the hardware-provided CGA_linear_memory_slot index is unique across all running CGAs. This allows different grids from different virtual engines (which may compete for resources) to run on the hardware at the same time, as shown in FIG. 14B. CGAs specifying the same range as other CGAs can thus prevent those other CGA from launching due in one embodiment to the number of slot indices being limited.

> 
[0223] 在一个示例实施例中，硬件为每个图形处理集群 (GPC) 规模的协作组阵列 (CGA) 提供唯一的全局CGA线性内存槽 (memory slot) 索引，以标识该CGA正在使用池中的哪个缓冲区，并使用该槽索引阻止CGA启动，直到该网格 (grid) 指定的范围内有可用的内存槽。在此类实现中，硬件提供的 CGA_linear_memory_slot 索引在所有正在运行的CGA中唯一。这允许来自不同虚拟引擎 (virtual engines)（它们可能竞争资源）的不同网格同时在硬件上运行，如图14B所示。由此，在一个实施例中，由于槽索引 (slot index) 的数量有限，指定与其他CGA相同范围的CGA可以阻止那些其他CGA启动。




[0224] Furthermore, the API may be expanded to include the following related parameters:

> 
[0224] 此外，API 可以被扩展以包括以下相关参数：




[0225] CgaLinearSlotLowerLimit

> 
[0225] CgaLinearSlotLowerLimit




[0226] CgaLinearSlotUpperLimit

> 
[0226] CGA线性槽上限 (CgaLinearSlotUpperLimit)




[0227] CgaLinearSlotLimitEnable (flag).

> 
[0227] CgaLinearSlotLimitEnable（标志 (flag)）。




[0228] The CGA_linear_memory_slot index is in the range of CgaLinearMemorySlotLimitLower to CgaLin-earMemorySlotLimitUpper, where both values are configured by software at Grid launch. Hardware thus provides an allocator that guarantees the CGA_linear_memory_slot is in the range CgaLinearMemorySlotLimitLower to CgaLin-earMemorySlotLimitUpper. As mentioned above, hardware prevents the launch of GPC CGAs that cannot allocate a CGA_linear_memory_slot in the required range. Such runtime throttling prevents the CGA from launching if no slot is available in the required range. In example embodiments, such hardware throttling is used to minimize the total memory footprint.

> 
[0228] CGA_linear_memory_slot 索引处于 CgaLinearMemorySlotLimitLower 至 CgaLin-earMemorySlotLimitUpper 的范围内，这两个值均由软件在 Grid 启动时配置。因此，硬件提供一种分配器 (allocator)，保证 CGA_linear_memory_slot 位于 CgaLinearMemorySlotLimitLower 至 CgaLin-earMemorySlotLimitUpper 的范围内。如上所述，硬件阻止启动无法在所需范围内分配 CGA_linear_memory_slot 的 GPC CGA。此类运行时节流 (runtime throttling) 会在所需范围内没有可用槽位时阻止 CGA 启动。在示例实施例中，此类硬件节流用于最小化总内存占用 (total memory footprint)。




[0229] As discussed above, the hardware may expose the CGA slot via an S2R register to the shader code so that software can set up whatever slot partitioning the developer desires. In one embodiment, hardware tracks only the CGA memory slot number and leaves other allocation control to software, thus providing flexibility.

> 
[0229] 如上所述，硬件可以通过S2R寄存器向着色器代码暴露CGA槽位，以便软件设置开发者所需的任何槽位分区。在一个实施例中，硬件仅跟踪CGA内存槽位号，并将其他分配控制留给软件，从而提供灵活性。




[0230] The virtual address of the CGA linear shared memory buffer in one embodiment is called the CGA linear_mem_base. The buffer size in bytes (S) is called the CGA_linear_mem_size. These values are both used by the shader code to calculate the virtual address of its shared memory region when executing. These values may be passed to the shader using constants, or compiled directly into the shader code. Here is an example equation the shader code could implement: Linear_mem_base_for_this_ CGA=CGA_linear_mem_base+(CGA_linear_memory_ size*CGA_slot).

> 
[0230] 在一个实施例中，CGA 线性共享内存缓冲区 (CGA linear shared memory buffer) 的虚拟地址 (virtual address) 称为 CGA linear_mem_base。以字节为单位的缓冲区大小 (buffer size in bytes) (S) 称为 CGA_linear_mem_size。这两个值均由着色器代码 (shader code) 用于在执行时计算其共享内存区域 (shared memory region) 的虚拟地址。这些值可以使用常量 (constants) 传递给着色器，或者直接编译到着色器代码中。以下是着色器代码可以实现的一个示例方程：Linear_mem_base_for_this_ CGA=CGA_linear_mem_base+(CGA_linear_memory_ size*CGA_slot)。




[0231] Software is expected to allocate a buffer in video (global) memory per any arbitrary group of grids to serve as the CGA linear shared memory region for a given context. Conceptually this buffer is broken into $\mathrm{N}$ equal sized segments of S bytes as FIG. 14A shows. Each CGA that executes is given access to one of the $\mathrm{N}$ segments based on its CGA_Jinear_memory_slot. S may be set based on the size of the shared memory a GPC-sized CGA needs, and N may be set based on the number of GPC-sized CGAs that are allowed to concurrently execute on the hardware domain. The total buffer size would then be N*S bytes. As mentioned above, software can have multiple pools per context

> 
[0231] 软件预期会在视频（全局）存储器 (video (global) memory) 中为任意一组网格 (grid) 分配一个缓冲区 (buffer)，以作为给定上下文 (context) 的 CGA 线性共享内存区域 (CGA linear shared memory region)。从概念上讲，如图 14A 所示，该缓冲区被划分为 $\mathrm{N}$ 个大小为 S 字节的等长段 (segment)。每个执行的 CGA 根据其 CGA_Jinear_memory_slot 获得对 $\mathrm{N}$ 个段之一的访问权限。S 可以根据 GPC 规模的 CGA 所需的共享内存 (shared memory) 大小来设置，N 可以根据允许在硬件域 (hardware domain) 上并发执行的 GPC 规模 CGA 的数量来设置。因此，缓冲区总大小将为 N*S 字节。如上所述，软件可以为每个上下文设置多个池 (pool)




[0232] Assume that to run, each CGA in one example requires a 1-MB buffer in CGA linear memory. If the grid has 10,000 CGAs, then to run the entire grid would require 10,000 1-MB buffers. However, most platforms will not be able to run 10,000 CGAs all at the same time. Example embodiments take advantage of this to reduce memory footprint, by providing a pool of CGA linear shared memory, and having the CGAs declare how many can run at the same time. For example, if the CGAs in the grid declare that a maximum of N CGAs (N<10,000) can run on the platform at the same time, then a maximum of only N 1-MB buffers (not 10,000) need to be allocated. The hardware throttling tracks how many buffers have been allocated, and prevents the N+1 CGA from launching until a previously-launched CGA completes and frees its allocated buffer. In this way, software can limit the total number of CGAs that can execute concurrently and thereby limit the size of the overall shared memory buffer.

> 
[0232] 假设在一个示例中，每个协作组阵列 (CGA) 若要运行，需要在 CGA 线性存储器 (linear memory) 中占用一个 1-MB 缓冲区 (buffer)。如果网格 (grid) 有 10,000 个 CGA，那么运行整个网格将需要 10,000 个 1-MB 缓冲区。然而，大多数平台 (platform) 无法同时运行 10,000 个 CGA。示例实施例利用这一点来减少内存占用 (memory footprint)，其方式是提供 CGA 线性共享存储器 (CGA linear shared memory) 的池 (pool)，并让 CGA 声明可同时运行的数量。例如，如果网格中的 CGA 声明平台上最多可同时运行 N 个 CGA (N<10,000)，则最多只需分配 N 个 1-MB 缓冲区（而非 10,000 个）。硬件节流 (hardware throttling) 跟踪已分配缓冲区的数量，并阻止第 N+1 个 CGA 启动，直到先前已启动的一个 CGA 完成并释放其已分配的缓冲区。通过这种方式，软件可以限制可并发执行的 CGA 总数，从而限制整体共享存储器缓冲区的大小。




[0233] Distributed Shared Memory

> 
[0233] 分布式共享内存 (Distributed Shared Memory)




[0234] Aspects of the technology herein also relate to hardware-based support mechanisms that enable CTAs that are concurrently running on SMs to read from, write to, and do atomic accesses to memory allocated to other CTAs running on other SMs within the same relevant hardware domain - such as within the same GPC. Programmatic multicast techniques as described in above-identified U.S. patent application Ser. No. 17/691,288 filed Mar. 10, 2022 entitled Programmatically Controlled Data Multicasting Across Multiple Compute Engines (20-SC-0612US01; 6610-97) and improvements into communications between SMs as described in above-identified U.S. patent application Ser. No. 17/691,303 filed Mar. 10, 2022 entitled Fast Data Synchronization In Processors And Memory (20-WE- 0607US01; 6610-99) may be supported by the same or similar hardware-based support mechanisms, but the DSMEM capability is separate, distinct, and highly advantageous.

> 
本文技术的各方面还涉及基于硬件的支持机制 (hardware-based support mechanisms)，这些机制使并发运行在流式多处理器 (SM) 上的协作线程阵列 (CTA) 能够对分配给在同一相关硬件域 (hardware domain)——例如同一图形处理簇 (GPC)——内的其他 SM 上运行的其他 CTA 的存储器执行读取、写入和原子访问 (atomic accesses)。上文所标识的、于 2022 年 3 月 10 日提交的题为《跨多个计算引擎的程序化控制数据多播》的美国专利申请序列号 17/691,288 (20-SC-0612US01; 6610-97) 中所述的程序化多播 (programmatic multicast) 技术，以及上文所标识的、于 2022 年 3 月 10 日提交的题为《处理器和存储器中的快速数据同步》的美国专利申请序列号 17/691,303 (20-WE- 0607US01; 6610-99) 中所述的 SM 间通信改进，可由相同或类似的基于硬件的支持机制来支持，但分布式共享内存 (DSMEM) 能力是独立的、不同的，并且非常有利。




[0235] In addition, since it is not necessary that all CTAs launch on the same cycle, one embodiment of the present technology uses improved barrier techniques implemented by GPM (a component of GPC) as described for example in U.S. patent application Ser. No. 17/691,296 filed Mar. 10, 2022 entitled Hardware Accelerated Synchronization With Asynchronous Transaction Support (20-SH-0601US01; 6610-98). In particular, the CGA hierarchy and associated hardware support guarantees that all CTAs of a CGA will run concurrently but does not necessarily guarantee they will all launch at precisely the same instant or complete at precisely the same instant. A CGA BAR capability is used in some embodiments to ensure that all CTAs in a CGA are ready for inter-SM communication. Such a hardware barrier or other mechanism can be used by CTAs that need to interact with other CTAs to ensure those other CTAs are in fact all present and/or upon completion and/or upon preemption.

> 
[0235] 此外，由于并非所有协作线程阵列 (CTA) 都必须在同一周期启动，本技术的一个实施例使用由 GPM（图形处理集群 (GPC) 的一个组件）实现的改进屏障 (barrier) 技术，例如如 2022 年 3 月 10 日提交的美国专利申请第 17/691,296 号（标题为“Hardware Accelerated Synchronization With Asynchronous Transaction Support”，案卷号 20-SH-0601US01；6610-98）中所述。具体而言，协作组阵列 (CGA) 层级结构及相关硬件支持保证一个 CGA 的所有 CTA 将并发运行，但不一定保证它们都在完全相同的时间点启动或都在完全相同的时间点完成。在一些实施例中，CGA 屏障 (BAR) 能力用于确保一个 CGA 中的所有 CTA 均已准备好进行流式多处理器 (SM) 间通信。需要与其他 CTA 交互的 CTA 可以使用此类硬件屏障或其他机制，以确保那些其他 CTA 实际上全部存在，和/或在完成时和/或被抢占时仍全部存在。




[0236] Example embodiments further provide ISA improvements that permit threads running on one SM to access shared distributed memory within or associated with a different SM. Such ISA improvements may for example comprise load (LD), store (ST) and "atomics" (ATOM) that are designed to access generic memory and in one embodiment use improved hardware to access DSMEM shared memory addresses. Previous CUDA versions supported shared memory operations by using special shared memory instructions such as LDS, STS and ATOMS that allowed threads executing on an SM to access memory of that SM that was allocated to be shared between threads executing on the SM. In one embodiment, such prior instructions are still valid but remain limited to accessing SMEM and not DSMEM (although they could be augmented to access DSMEM if desired). Meanwhile, the load, store and atom memory access instructions (as well as other instructions such as the TMA instruction and the SYNC instruction) are in one embodiment used to access generic memory space into which is mapped memory local to each of plural SMs thus enabling distributed shared local memory wherein each of plural SMs can access the local memory of the other SM(s) on an atomic level (essentially as if the other SM's memory were local to the SM performing the shared memory access.

> 
[0236] 示例实施例还提供指令集架构 (ISA) 改进，允许在一个流式多处理器 (SM) 上运行的线程访问位于不同 SM 内或与之关联的共享分布式内存 (shared distributed memory)。此类 ISA 改进例如可包括加载 (LD)、存储 (ST) 和“原子操作” (ATOM)，它们被设计用于访问通用内存 (generic memory)，并且在一个实施例中使用改进的硬件来访问分布式共享内存 (DSMEM) 的共享内存地址。先前的 CUDA 版本通过使用诸如 LDS、STS 和 ATOMS 的专用共享内存指令来支持共享内存操作，这些指令允许在 SM 上执行的线程访问该 SM 的、被分配用于在该 SM 上执行的线程之间共享的内存。在一个实施例中，此类先前指令仍然有效，但仍限于访问共享内存 (SMEM) 而非 DSMEM（尽管如果需要，可对其扩展以访问 DSMEM）。同时，在一个实施例中，加载、存储和原子内存访问指令（以及其他指令，诸如 TMA 指令和 SYNC 指令）用于访问通用内存空间，多个 SM 各自的本地内存 (local memory) 被映射到该通用内存空间中，从而启用分布式共享本地内存 (distributed shared local memory)，其中多个 SM 中的每一个都能在原子级别 (atomic level) 访问其他 SM 的本地内存（本质上如同其他 SM 的内存对于执行该共享内存访问的 SM 而言是本地内存。




## Example Overall Memory Map of "Generic" Memory Including Private, Shared & Global Memory

[0237] FIG. 18 is a memory map of "generic" memory of one example embodiment. This memory map in one embodiment defines the memory address space of an SM and includes both virtual and physical addresses. In this example, the generic memory map thus defines a "generic" memory address space that includes global memory (including the CGA shared linear memory described above) and has a window into which local (DSMEM) memory is mapped. Some of this local memory is private to an SM or to a task running on an SM, but other local memory in embodiments herein is shared or shareable with other tasks running on other SMs - namely other CTAs within the same CGA.

> 
[0237] 图18是一个示例实施例的“通用 (generic)”存储器的存储器映射 (memory map)。在一个实施例中，该存储器映射定义了一个流式多处理器 (SM) 的存储器地址空间，并同时包括虚拟地址 (virtual address) 和物理地址 (physical address)。在此示例中，该通用存储器映射因此定义了一个“通用”存储器地址空间 (generic memory address space)，其包括全局存储器 (global memory)（包括上文所述的协作组阵列 (CGA) 共享线性存储器 (CGA shared linear memory)），并具有一个窗口 (window)，本地（DSMEM）存储器 (local (DSMEM) memory) 被映射到该窗口中。该本地存储器中的一部分是SM私有的，或是运行在SM上的任务 (task) 私有的，但本文实施例中的其他本地存储器可与其他SM上运行的其他任务——即同一协作组阵列 (CGA) 内的其他协作线程阵列 (CTA)——共享或可共享。




[0238] In one embodiment, most of generic address space that is not shared memory is mapped to global memory. Such generic address space is thus made up of global memory and DSMEM in one embodiment. Other embodiments may include other special regions for other memory spaces such as thread-private stack memory for example. In this example, global memory is DRAM that is backed by an L2 cache. This global memory is thus the "main memory" of the system that an SM can access through the GPU's main memory management unit (MMU) to read and write data. Global memory may include for example frame buffer memory used to display images; program storage; data storage; texture storage; ray tracing BVH storage; and many other kinds of data including CGA linear shared memory.

> 
[0238] 在一个实施例中，不属于共享存储器 (shared memory) 的通用地址空间 (generic address space) 的大部分被映射到全局存储器 (global memory)。因此，在一个实施例中，此类通用地址空间由全局存储器和分布式共享存储器 (DSMEM) 组成。其他实施例可包括用于其他存储器空间的其他特殊区域，例如线程私有栈存储器 (thread-private stack memory)。在此示例中，全局存储器是由 L2 缓存 (L2 cache) 支持的动态随机存取存储器 (DRAM)。因此，该全局存储器是系统的“主存储器 (main memory)”，流式多处理器 (SM) 可通过图形处理器 (GPU) 的主存储器管理单元 (MMU) 访问它以读写数据。全局存储器可包括例如用于显示图像的帧缓冲存储器 (frame buffer memory)；程序存储 (program storage)；数据存储 (data storage)；纹理存储 (texture storage)；光线追踪 BVH 存储 (ray tracing BVH storage)；以及包括协作组阵列线性共享存储器 (CGA linear shared memory) 在内的许多其他类型的数据。




[0239] The FIG. 18 memory map further shows a DSMEM address memory block which is broken out on the right-hand side to show discontinuous blocks of shared distributed memory. In prior architectures, this DSMEM memory block was much smaller (e.g., 16 MB) and was mapped to "shared memory" that was logically part of each SM and could be shared between all threads executing on the SM but could not be shared by other processes running on a different SM. In other words, this "shared memory" was private to an SM and enabled an SM to access its own local memory and was termed "shared memory" because different threads or thread groups executing on the SM were able to share the memory and use it to exchange data. No capability was provided to enable one SM to share or access the shared memory of another SM. Different SMs would each see the same e.g., 16 KB of "shared memory" but that mapping enabled the particular SM to access only its own local shared memory that was shared between thread groups or CTAs running on that particular SM.

> 
[0239] 图18的内存映射 (memory map) 还示出一个分布式共享内存 (DSMEM) 地址内存块 (DSMEM address memory block)，该内存块在右侧被展开，以显示不连续的共享分布式内存 (shared distributed memory) 块。在先前架构中，该DSMEM内存块要小得多（例如16 MB），并被映射到“共享内存 (shared memory)”，该共享内存在逻辑上是每个流式多处理器 (SM) 的一部分，可由在该SM上执行的所有线程 (thread) 共享，但不能由运行在不同SM上的其他进程共享。换言之，该“共享内存”为SM私有，使SM能够访问其自身的本地内存；之所以称为“共享内存”，是因为在该SM上执行的不同线程或线程组 (thread group) 能够共享该内存并用其交换数据。未提供使一个SM能够共享或访问另一个SM的共享内存的能力。不同SM各自会看到相同的例如16 KB的“共享内存”，但该映射仅使特定SM能够访问其自身的本地共享内存，该共享内存在该特定SM上运行的线程组或线程块 (CTA) 之间共享。




[0240] In example embodiments herein, this "shared memory" window has now been expanded to include a mapping for other (and in one embodiment, every) CTA in a GPC-CGA. In other words, the local memory window of "shared memory" has been expanded to allow access to portions of the local memories of all other SMs running (or in some embodiments, which could run) thread groups or CTAs within the CGA. In one non-limiting example shown in FIG. 18, 256 such mappings can be activated to accommodate up to 32, 64, 128, 256 or any other number of CTAs in a GPC-CTA. Of course, particular hardware platforms may support fewer, more, or different numbers of CTAs per GPC-CTA as needed or desired.

> 
[0240] 在本文的示例实施例中，这一“共享内存 (shared memory)”窗口现已被扩展为包括对图形处理集群 (GPC) 级协作组阵列 (CGA，GPC-CGA) 中其他（且在一个实施例中为每一个）协作线程阵列 (CTA) 的映射 (mapping)。换言之，“共享内存”的本地内存窗口 (local memory window) 已被扩展，以允许访问 CGA 内运行（或在一些实施例中可能运行）线程组 (thread group) 或 CTA 的所有其他流多处理器 (SM) 的本地内存的部分区域。在图 18 所示的一个非限制性示例中，可激活 256 个此类映射，以容纳 GPC 级 CTA (GPC-CTA) 中最多 32、64、128、256 或任意其他数量的 CTA。当然，特定硬件平台可根据需要或期望支持每个 GPC-CTA 更少、更多或不同数量的 CTA。




[0241] In one embodiment, the number of such regions the hardware allocates at any time is dependent on the actual number of CTAs in a CGA. Thus, if a CGA comprises 32 CTAs, then the hardware will allocate and enable 32 shared memory windows - one for each activated CTA in the CGA. Similarly, if a CGA includes only 23 CTAs, then the hardware will allocate and enable 23 such shared memory windows. The hardware could dynamically allocate/deallocate such shared memory windows as additional CTA launch/complete consistent with the concurrent execution guarantee discussed above.

> 
[0241] 在一个实施例中，硬件在任何时候分配的此类区域的数量取决于CGA中CTA的实际数量。因此，如果一个CGA包含32个CTA，那么硬件将分配并启用32个共享内存窗口——CGA中每个已激活的CTA对应一个。类似地，如果一个CGA仅包含23个CTA，那么硬件将分配并启用23个这样的共享内存窗口。硬件可以在额外的CTA启动/完成时动态分配/解除分配此类共享内存窗口，这与上文讨论的并发执行保证一致。




[0242] The load, store, and atomic instructions an SM executes can be indexed by the CTA as certain bits in the address to select the shared memory region, and additional (e.g., lower order) address bits that specific a particular location within that particular CTA's shared memory region. An example shared memory address could thus look like the following for LDS and STS instructions accessing shared memory:

> 
[0242] 流式多处理器 (SM) 执行的加载 (load)、存储 (store) 和原子 (atomic) 指令可由协作线程阵列 (CTA) 通过地址中的某些位进行索引，以选择共享内存区域 (shared memory region)，并由额外的（例如低阶）地址位 (address bits) 指定该特定 CTA 的共享内存区域内的特定位置。因此，对于访问共享内存的 LDS 和 STS 指令，示例共享内存地址 (shared memory address) 可以如下所示：




CTA ID within CGA SMEM Offset

[0243] Such an addressing arrangement can provide backwards compatibility to CGA-unaware code by setting the "CTA ID within CGA" to zero (the CTA can read an S-to-R hardware register to determine which CTA ID is assigned to it) to thereby allow a CTA running on an SM to address the CTA's own shared memory local to that particular SM. The legacy usage is thus supported and is expanded to permit CTAs to access distributed shared memory of other CTAs within the CGA they are all grouped within.

> 
[0243] 这种寻址安排 (addressing arrangement) 可通过将“协作组阵列 (CGA) 内的协作线程阵列 (CTA) ID (CTA ID within CGA)”设置为零来为不感知 CGA 的代码 (CGA-unaware code) 提供向后兼容性 (backwards compatibility)（CTA 可读取 S-to-R 硬件寄存器 (S-to-R hardware register) 以确定为其分配了哪个 CTA ID），从而允许在流式多处理器 (SM) 上运行的 CTA 寻址该 CTA 自身位于该特定 SM 本地的共享内存 (shared memory)。因此，传统用法 (legacy usage) 得到支持，并被扩展为允许 CTA 访问它们共同分组所在的 CGA 内其他 CTA 的分布式共享内存 (distributed shared memory)。




[0244] Meanwhile, the following format may be used to permit an SM to issue LD, ST, and atomic instructions to access shared memory:

> 
[0244] 同时，可采用以下格式来允许SM发出LD、ST及原子指令以访问共享存储器：




<table><tr><td>0</td><td>DSMEM/SMEM <br> Aperture</td><td>CTA ID within <br> CGA</td><td>SMEM Offset</td></tr></table>

[0245] The CTA can determine the Aperture value by reading a hardware register that specifies the aperture address of the shared memory window shown in FIG. 18. The above address format is used to access the shared memory window in generic memory that now spans an array of CTA shared memories, each of a certain size.

> 
[0245] CTA可通过读取指定图18所示共享内存窗口的孔径地址的硬件寄存器来确定孔径 (Aperture) 值。上述地址格式用于访问通用内存中的共享内存窗口，该窗口现在跨越一个由多个CTAs的共享内存组成的阵列，每个共享内存具有特定大小。




[0246] The size of the DSMEM distributed shared memory region to be allocated per CTA can in one embodiment be adjusted programmatically by software. For example, the allocation could be $8\mathrm{\;KB}$ per CTA, $16\mathrm{\;KB}$ per CTA, 32 KB per CTA, etc. up to a preset limit that may depend on the hardware platform and available resources. As mentioned above, in one embodiment, this accessible region of the generic memory address space shown in FIG. 18 is limited to the shared memory that is actually allocated. In other words, while new hardware support will in general permit any SM to access the local memory of any other SM via inter-SM communications, additional support is provided to check whether accesses are legal/permitted - with one example constraint being that the particular location(s) targeted for access are allocated to a CTA within the same CGA the accessing thread is grouped within.

> 
[0246] 在一个实施例中，每个 CTA（协作线程阵列，Cooperative Thread Array）待分配的 DSMEM 分布式共享内存 (distributed shared memory) 区域的大小可由软件以编程方式调整。例如，该分配可以是每个 CTA $8\mathrm{\;KB}$、每个 CTA $16\mathrm{\;KB}$、每个 CTA 32 KB 等，直至可能取决于硬件平台和可用资源的预设上限。如上所述，在一个实施例中，图 18 所示的通用内存地址空间 (generic memory address space) 中的该可访问区域被限制为实际分配的共享内存 (shared memory)。换言之，虽然新的硬件支持通常将允许任何 SM（流式多处理器，Streaming Multiprocessor）经由 SM 间通信 (inter-SM communications) 访问任何其他 SM 的本地内存，但还提供了附加支持来检查访问是否合法/被允许——一个示例约束是，被访问的目标特定位置被分配给某 CTA，而该 CTA 位于发起访问的线程所归属的同一 CGA（协作组阵列，Cooperative Group Array）内。




[0247] In one embodiment, some atomic operations supported by generic memory may or may not be supported by DSMEM. In particular, some of these atomic operations can instruct certain types of read-modify-write operations that require hardware support to perform certain calculations. In some embodiments, DSMEM support may provide a more limited hardware calculation support for some types of atomic instructions than are provided for example by global memory. In other embodiments, the same or greater hardware calculation support may be provided for atomic access to DSMEM. Thus, the set of atomic instructions able to access DSMEM may include more, less or different instructions than the set of atomic instructions able to access other parts of generic memory.

> 
[0247] 在一个实施例中，通用内存 (generic memory) 所支持的一些原子操作 (atomic operations) 可能由 DSMEM 支持，也可能不由 DSMEM 支持。特别地，其中一些原子操作可以指示某些类型的读-修改-写 (read-modify-write) 操作，这些操作需要硬件支持 (hardware support) 来执行某些计算。在一些实施例中，DSMEM 支持可针对某些类型的原子指令 (atomic instructions) 提供比例如全局内存 (global memory) 所提供的更有限的硬件计算支持 (hardware calculation support)。在其他实施例中，可针对 DSMEM 的原子访问提供相同或更大的硬件计算支持。因此，能够访问 DSMEM 的原子指令集合可能包括比能够访问通用内存其他部分的原子指令集合更多、更少或不同的指令。




[0248] SM2SM packets on the network

> 
[0248] 网络上的 SM2SM 分组 (packet)




[0249] In one embodiment, the packets exchanged between SMs in one embodiment comprise read/write/atomics/write ACKs/read data/write data, read responses (which contain the read data), write data packets (which contain the write data), and read errors. Packet encoding optimizations support different traffic types (e.g., small masked payload sizes and large unmasked payload sizes) to maximize performance and on-chip real estate. The table below shows example packets communicated between SMs to provide access to DSMEM:

> 
[0249] 在一个实施例中，一个实施例中SM之间交换的分组 (packet) 包括读/写/原子操作/写确认/读数据/写数据、读响应（包含读数据）、写数据分组（包含写数据）以及读错误。分组编码优化支持不同的业务类型（例如，小掩码有效载荷尺寸和大非掩码有效载荷尺寸），以最大化性能和片上面积。下表展示了SM之间通信的示例分组，用于提供对DSMEM的访问：




6

[0250] The following is an example packet encoding for the short write command in the table above:

> 
[0250] 以下是对上表中短写命令 (short write command) 的示例分组编码 (packet encoding)：




<table><tr><td>struct xx2shmem_byte_wr_cmd_pd \{</td></tr><tr><td>mem_datum_t wdat [4]; //payload</td></tr><tr><td>U016 we_ ; //write enable mask</td></tr><tr><td>U004 mask ; //specifies which part of the cache line is addressed</td></tr><tr><td>U001 upper_half ; //specifies which half of the masked part is <br> addressed</td></tr><tr><td>sm2sm_sm_gpc_id_fields dst_sm ; //used by network to route to</td></tr><tr><td>correct destination SM</td></tr><tr><td>sm2sm_sm_gpc_id_fields src_sm ; //used by destination SM to send</td></tr><tr><td>write ACKs back to the source SM</td></tr><tr><td>U008 gpc_local_cga_id ; // CAM lookup on target SM</td></tr><tr><td>U005 cta_id_in_cga ; // CAM lookup on target SM</td></tr><tr><td>U011 cgamem_offset ; //Address offset within the shared memory of</td></tr><tr><td>the destination SM that is allocated to a given CTA in this CGA</td></tr><tr><td>U001 phase_id ;</td></tr><tr><td>U015 barrier_addr ;</td></tr><tr><td>U001 barrier_addr_valid ;</td></tr><tr><td>\}</td></tr><tr><td>Gpc_local_cga_id</td></tr></table>

[0251] The packet format above includes a U008 field "gpc_local_cga_id". As discussed above, each GPC has its own pool of CGA IDs, and GPM allocates one of those numbers to a CGA upon launch of that CGA. This assigned number then serves as a pointer into the DSMEM distributed memory segments that are being used by the various CTAs Note that reduction operations and atomic operations in the table above are closely related. Atomics are reduction operations that also return a value to the requester. Reductions are "one-way" in that data is sent to memory and atomically combined with the current contents but no response other than an ack is sent back or at least required. Both atomics and reductions do a read-operate-modify/write that cannot be interrupted so the result in target memory is arrived at "atomically". Hardware in various embodiments can support all such direct SM-to-SM communication functionality or any desired subset. in the CGA. In one embodiment, the "gpc_local_cga_id" also serves as the id for tracking barrier state for each GPC_CGA.

> 
[0251] 上述分组格式 (packet format) 包括一个 U008 字段 (field)“gpc_local_cga_id”。如上所述，每个图形处理簇 (GPC) 都有其自己的协作组阵列 (CGA) 标识符 (CGA ID) 池，并且 GPC 级管理器 (GPM) 在该 CGA 启动时将这些编号中的一个分配给该 CGA。该分配编号随后用作指向各种协作线程阵列 (CTA) 在 CGA 中正在使用的分布式共享内存 (DSMEM) 分布式内存段 (distributed memory segments) 的指针 (pointer)。注意，上表中的归约操作 (reduction operations) 与原子操作 (atomic operations) 密切相关。原子操作 (atomics) 是还会向请求者返回值的归约操作。归约是“单向”的，因为数据被发送到内存并以原子方式与当前内容组合，但除确认 (ack) 外不发送回响应，或至少不需要响应。原子操作和归约都执行不可中断的读-操作-修改/写 (read-operate-modify/write)，因此目标内存中的结果是“以原子方式”得到的。各种实施例中的硬件可以支持所有此类直接 SM 到 SM (SM-to-SM) 通信功能或任何期望的子集。在一个实施例中，“gpc_local_cga_id”还用作跟踪每个 GPC_CGA 的屏障状态 (barrier state) 的 id。




<table><tr><td>SM2SM Operations tex2gnic interface</td><td>Packet Name</td><td>VC</td></tr><tr><td>Read Command</td><td>xx2shmem_rd_cmd_pd</td><td>REQUEST (aka BLOCKING VC)</td></tr><tr><td>Byte (Short) Write</td><td>xx2shmem_byte_wr_cmd_pd</td><td>REQUEST</td></tr><tr><td>Command</td><td></td><td></td></tr><tr><td>Full (Long) Write Command</td><td>xx2shmem_full_wr_cmd_pd xx2shmem_wr_data_pd</td><td>REQUEST (multiple packets)</td></tr><tr><td>Reduction (read-modify-write)</td><td>xx2shmem_red_cmd_pd <br> xx2shmem_wr_data_pd</td><td>REQUEST (multiple packets)</td></tr><tr><td>Concatenate (Short) Reduction (read-modify-write)</td><td>xxx2shmem_concat_red_cmd_pd</td><td>REQUEST</td></tr><tr><td>Atomic (Long)</td><td>xx2shmem_atom_cmd_pd xx2shmem_wr_data_pd</td><td>REQUEST (multiple packets)</td></tr><tr><td>Concatenate (Short) Atomic</td><td>xx2shmem_concat_atom_cmd_pd</td><td>REQUEST</td></tr><tr><td>Write ACK/ Read error</td><td>xx2shmem_ack_pd</td><td>RESPONSE (aka NON-BLOCKING on gnic2tex)</td></tr><tr><td>Read Response</td><td>xx2shmem_rd_data_pd</td><td>RESPONSE (one or multiple packets) (aka NON-BLOCKING on gnic2tex)</td></tr></table>

## [0252] CGA Tracking

[0253] In one embodiment as shown in FIG. 13, GPM tracks the total number of active CTAs in the CGA. For example, when the CGA launches, GPM sets a count to the total number of CTAs in the CGA that have launched. When MPC indicates that a CTA has exited, GPM decrements the count. When the count has decremented to zero (meaning that no more CTAs in the CGA are active), GPM determines the CGA has completed. But in example embodiments, GPM does not yet release the CGA ID to the pool for reuse. This is because even though all CTAs in the CGA have completed, it is still possible that some outstanding DSMEM access requests may exist. Accordingly, the example embodiments provide protocols to make sure the CTAs in a CGA have completed all their DSMEM memory accesses (and other accesses) prior to releasing a CGA ID associated with those CTAs. In one embodiment, the GPC does not release the CGA ID until every CTA in the CGA has exited and all of their memory instructions/accesses have completed.

> 
[0253] 在一个实施例中，如图13所示，图形处理簇 (GPC) 级管理器 (GPM) 跟踪协作组阵列 (CGA) 中活跃协作线程阵列 (CTA) 的总数。例如，当CGA启动时，GPM将一个计数设置为该CGA中已启动的CTA总数。当M管线控制器 (MPC) 指示某个CTA已退出时，GPM将该计数递减。当计数递减至零（意味着该CGA中不再有活跃的CTA）时，GPM确定该CGA已完成。但在示例实施例中，GPM尚未将CGA标识符 (CGA ID) 释放到池中以供重用。这是因为即使该CGA中的所有CTA均已完成，仍可能存在一些未完成的分布式共享内存 (DSMEM) 访问请求。因此，示例实施例提供协议，以确保CGA中的CTA在释放与这些CTA相关联的CGA ID之前，已完成其所有DSMEM存储器访问（以及其他访问）。在一个实施例中，GPC直到该CGA中的每个CTA均已退出且其所有存储器指令/访问均已完成之后，才释放该CGA ID。




[0254] This is done to prevent a new CGA from reading or writing (or receive a read or write from) a defunct CGA that previously used the same CGA ID. In one embodiment, the gpc_local_cga_id provides protection against this because there can be no DSMEM accesses in flight from a noncurrent user of the CGA ID when a new CGA launches.

> 
[0254] 这样做是为了防止新的CGA读取或写入（或接收来自）之前使用过相同CGA ID的已失效CGA。在一个实施例中，gpc_local_cga_id对此提供了保护，因为当新的CGA启动时，不可能存在来自该CGA ID非当前用户的在途DSMEM访问。




[0255] As discussed above, when a CGA finishes executing, the hardware based scheduler (GPM) releases the resources (e.g., shared memory, warp slots needed to run on an SM, etc.) formerly used by the CGA so they can be used for new tasks such as new CGAs. Similarly, when a CTA finishes executing, the hardware based scheduler (GPM) releases the resources (e.g., shared memory, warp slots needed to run on an SM, etc.) formerly used by the CTA. Once a CTA finishes, a protocol is used to fault any DSMEM memory accesses to that CTA's shared memory. In one embodiment, when the all of the CTAs in a CGA finish executing, the hardware based scheduler retains the CGA ID and sends a DSMEM memory flush (FIG. 15C-2, block 516) to each of the SMs that was running a CTA in that CGA and then waits for a response. Once all of the SMs that were running CTAs in the CGA confirm the memory flush of shared memory formerly allocated to the CGA, GPM finally can release the CGA ID to a reuse pool.

> 
[0255] 如上所述，当协作组阵列 (CGA) 完成执行时，硬件调度器 (GPM) 释放该 CGA 先前使用的资源（例如共享内存 (shared memory)、在流式多处理器 (SM) 上运行所需的线程束槽位 (warp slots) 等），以便这些资源可用于新任务（例如新的 CGA）。类似地，当协作线程阵列 (CTA) 完成执行时，硬件调度器 (GPM) 释放该 CTA 先前使用的资源（例如共享内存、在 SM 上运行所需的线程束槽位等）。一旦 CTA 完成，使用一种协议使针对该 CTA 共享内存的任何分布式共享内存 (DSMEM) 内存访问触发故障。在一个实施例中，当该 CGA 中的所有 CTA 都完成执行时，硬件调度器保留 CGA 标识符 (CGA ID)，并向正在该 CGA 中运行 CTA 的每个 SM 发送 DSMEM 内存刷新 (memory flush)（图 15C-2，方框 516），然后等待响应。一旦所有曾在该 CGA 中运行 CTA 的 SM 确认对先前分配给该 CGA 的共享内存完成内存刷新，GPM 最终可以将该 CGA ID 释放到重用池 (reuse pool)。




[0256] On the launch side, each CTA in a CGA needs to know where all the other CTAs in the CGA are executing so the CTA can send transactions to those other CTAs. This mapping information is programmed during launch.

> 
在启动侧，协作组阵列 (CGA) 中的每个协作线程阵列 (CTA) 需要知道该 CGA 中所有其他 CTA 的执行位置，以便该 CTA 能够向那些其他 CTA 发送事务 (transaction)。该映射信息在启动期间进行编程。




## [0257] DSMEM Mapping Tables

[0258] FIG. 19 shows an example DSMEM mapping table arrangement maintained by each SM. In one embodiment, the SM determines the target based on the segmented address and then choses the correct packet type to let the interconnect know this is a SM2SM transaction, and provides the physical SM id based on lookup in the routing table as shown in FIG. 19. In one embodiment, the SM maps the logical CTA ID within the GPC_CGA to the physical SM on which the CTA is running, and that CTA's physical shared memory on the SM. Each time a CTA launches, all of the SMs on the GPC may need to know about it because any one of those SMs might be executing a CTA that is part of the same CGA. In one embodiment, MPC informs (broadcasts a message to) all of the SMs each time a new CTA is launched. In response, each SM updates the mapping table it maintains. In one embodiment, a CAM structure is used for this mapping to allow DSMEM addressing from remote (other) SMs. As FIG. 19 shows, the CAM structure is stored in RAM as an SM-to-SM mapping table 5004 that is indexed by a SMCGAslot value. Mapping table 5004 identifies to the SM which other SMs the other CTAs in the CGA are executing on. Pseudocode defining the 5004 example table is shown below:

> 
[0258] 图19展示了每个SM维护的示例性DSMEM映射表布置。在一个实施例中，SM基于分段地址确定目标，然后选择正确的分组 (packet) 类型以让互连知道这是SM2SM事务，并基于如图19所示的路由表中的查找来提供物理SM id。在一个实施例中，SM将GPC_CGA内的逻辑CTA ID映射到该CTA正在其上运行的物理SM，以及该CTA在该SM上的物理共享存储器。每当CTA启动时，GPC上的所有SM可能都需要知道它，因为那些SM中的任何一个都可能正在执行属于同一CGA的CTA。在一个实施例中，MPC在每次启动新CTA时通知（广播消息到）所有SM。作为响应，每个SM更新其维护的映射表。在一个实施例中，使用CAM结构进行此映射，以允许来自远程（其他）SM的DSMEM寻址。如图19所示，CAM结构作为SM到SM映射表5004存储在RAM中，该表由SMCGAslot值索引。映射表5004向SM标识CGA中的其他CTA正在哪些其他SM上执行。定义5004示例表的伪代码如下所示：




```
      CTA_ID -> CGA_ID, SM_ID, and TPC_ID
// Directory to find SM ID in GPC from CTA ID in CGA
// Source SM looks up this directory to find destination SM
struct \{
    U008 gpc_local_cga_id; // GPC local CGA id
    struct \{
          U004 tpc_id;
          U001 sm_id_in_tpc;
         \} sm_id_of_cta_in_cga [j]; // at most j CTAs per CGA
  \} cga_cta2sm_dir [k];
```

[0259] In this example, gpc_local_cga_id is thus used as a local CGA ID that all of the SMs in the CGA can refer to. The table allows each SM to look up the tpc_id and the sm_id_in_tpc, which is effectively the address of another SM. The index to this structure is the (logical) CTA ID in the CGA (this ID is local to each CGA). Thus, given the slot ID indicating which CGA (of all the CGAs that might be running) and a logical CTA ID, the SM can look up the SM_id of that other SM that is running that CTA so it can communicate across the interconnect with that other SM for a transaction involving for example the DSMEM segment allocated to that CTA on that other SM.

> 
[0259] 在此示例中，gpc_local_cga_id 因此被用作本地协作组阵列 (CGA) 标识符 (local CGA ID)，该 CGA 中的所有流式多处理器 (SM) 均可引用该标识符。该表允许每个 SM 查找 tpc_id 和 sm_id_in_tpc，其中 sm_id_in_tpc 实际上是另一 SM 的地址。该结构的索引是 CGA 中的（逻辑）协作线程阵列 (CTA) 标识符 (CTA ID)（该标识符对每个 CGA 是局部的）。因此，给定指示（所有可能正在运行的 CGA 中）哪个 CGA 的槽位标识符 (slot ID) 以及逻辑 CTA 标识符 (logical CTA ID)，SM 可以查找正在运行该 CTA 的另一 SM 的 SM_id，从而能够跨互连 (interconnect) 与该另一 SM 通信，以执行例如涉及分配在该另一 SM 上给该 CTA 的分布式共享内存 (DSMEM) 段 (DSMEM segment) 的事务。




[0260] The table 5004 continues to be updated as additional CTAs are launched and complete, with each SM maintaining its own mapping table 5004 over time. Meanwhile, hardware (MPC and GPM in cooperation with the SMs) prevents a CGA synchronization barrier from being active until all CTAs in a CGA have launched and all SM's have received broadcast information to construct their mapping tables 5004 in order to prevent any CTAs in the CGA from being left out of the barrier synchronization regime.

> 
[0260] 随着更多协作线程阵列 (CTA) 被启动和完成，表 5004 持续得到更新，各流式多处理器 (SM) 随着时间的推移维护其自己的映射表 (mapping table) 5004。同时，硬件（M管线控制器 (MPC) 和 GPC 管理器 (GPM) 与各 SM 协作）阻止协作组阵列 (CGA) 同步屏障 (synchronization barrier) 处于活动状态，直到 CGA 中的所有 CTA 均已启动，并且所有 SM 均已接收到广播信息 (broadcast information) 以构建其映射表 5004，从而防止 CGA 中的任何 CTA 被排除在屏障同步机制 (barrier synchronization regime) 之外。




[0261] In one embodiment, a second table 5002 as shown in FIG. 19 is maintained by each SM to map warps to CGA slots. In particular, the SMs own internal warp scheduler schedules execution slots in terms of warps (for example some number such as 64 warps may be running on any given SM at the same time). The SM maintains mapping information to map the warp number to the CGA_slot information. Thus for example, a warp on one SM can issue an LD instruction that is mapped into DSMEM of another SM that is executing other warps (CTA(s)) of the same CGA. It first identifies a CGA_slot using table 5002, and then uses the table 5004 to determine which SM to pass the instruction to. In summary, in the source SM, when a CTA (SM's physical warp ID=X) accesses shared memory of another CTA (addressed by logical cta_id=A in the same CGA), the CTA first looks up bl_table to obtain sm_cga_slot, then looks up cga_cga2sm_dir to obtain gpc_local_cga_id and sm_id of the destination SM (a tuple of tpc_id and sm_id_in_tpc), per the following pseudocode: gpc_local_cga_id=cga_cta2sm_ dir[bl_table[X].sm_cga_slot].gpc_local_cga_id; destination_sm_id=cga_cta2sm_dir[bl_table[X].sm_cga_slot].sm_ id_of_cta_in_cga[A];

> 
[0261] 在一个实施例中，每个 SM 维护如图 19 所示的第二张表 (table) 5002，以将线程束 (warp) 映射到 CGA 槽位 (CGA slot)。具体而言，SM 自身的内部线程束调度器 (warp scheduler) 按线程束 (warp) 来调度执行槽位 (execution slot)（例如，任意给定 SM 上可能同时运行诸如 64 个线程束之类的某个数量）。SM 维护映射信息，以将线程束编号 (warp number) 映射到 CGA_slot 信息。因此，例如，一个 SM 上的线程束可以发出 LD 指令 (LD instruction)，该指令被映射到另一个 SM 的 DSMEM 中，而该另一个 SM 正在执行同一 CGA 的其他线程束（CTA(s)）。它首先使用表 5002 识别 CGA_slot，然后使用表 5004 确定要将该指令传递到哪个 SM。总而言之，在源 SM 中，当一个 CTA（SM 的物理线程束 ID (physical warp ID)=X）访问另一个 CTA（在同一 CGA 中由逻辑 cta_id (logical cta_id)=A 寻址）的共享内存 (shared memory) 时，该 CTA 首先查找 bl_table 以获得 sm_cga_slot，然后查找 cga_cga2sm_dir 以获得目标 SM (destination SM) 的 gpc_local_cga_id 和 sm_id（由 tpc_id 和 sm_id_in_tpc 组成的元组 (tuple)），如下伪代码 (pseudocode) 所示：gpc_local_cga_id=cga_cta2sm_ dir[bl_table[X].sm_cga_slot].gpc_local_cga_id; destination_sm_id=cga_cta2sm_dir[bl_table[X].sm_cga_slot].sm_ id_of_cta_in_cga[A];




[0262] The source SM then uses gpc_local_cga_id and sm_id per the instruction format above to direct an instruction across the interconnect 5008 to a location within the target SM's DSMEM.

> 
[0262] 源 SM 随后根据上述指令格式使用 gpc_local_cga_id 和 sm_id，将指令通过互连 5008 引导至目标 SM 的分布式共享内存 (DSMEM) 内的某个位置。




[0263] FIG. 19 also shows the request as received by the target SM across the interconnect 5008. When the target SM receives the request, it can perform a lookup using table 5010 as described in the pseudocode below to find the DSMEM base and size:

> 
[0263] 图19还展示了目标流式多处理器 (SM) 经由互连5008接收到的请求。当目标SM接收到该请求时，它可以使用表5010执行如下伪代码中所述的查找，以找到DSMEM基址和大小：




```
  - Incoming to SM, CAM match [gpc-local CGA_ID and
        CTA_ID in the CTA] to find shared memory base and size
//Table in remote (destination) SM
//CAM to look up shared memory base from gpc_local_ega_id
and cta_id_in_cga
struct \{
    struct \{
      U008 gpc_local_cga_id;
      U005 cta_id_in_cga;
  U001 is_valid;
    \} look_up_tag; // tag of CAM look up
U011 shared_memory_base;
U018 shared_memory_size;
\} shmem_base_CAM[k]; // at most k CGA enabled CTAs
                         per SM
```

[0264] The target SM matches on the gpc_local_cga_id and the cta_id_in_cga (note: the cta_id_in_cga is included because there can be more than one CTA of a CGA running on a given SM). If there is a match, a valid lookup tag is generated (if there is no match, this may mean the CTA is no longer running on the SM and the receiving SM accordingly generates an error notification which it sends to the originating SM). Assuming a valid lookup tag, the table is then used to look up the DSMEM base and size in the physical storage that holds shared memory (DSMEM allocations are relocatable and so could be anywhere in the physical store). As noted above, the table 5010 (which may be a content addressable memory or CAM in some embodiments) can be replicated in hardware to provide multiple concurrent lookups. The target SM will then check the offset that came with the instruction, ensure it is within range, and then perform the read, write, atomic operation or other requested action on the specified DSMEM memory offset. If the instruction specifies an offset that is out of range, the error is detected and the source SM is notified of the error.

> 
[0264] 目标流式多处理器 (SM) 根据 gpc_local_cga_id 和 cta_id_in_cga 进行匹配（注意：之所以包含 cta_id_in_cga，是因为一个协作组阵列 (CGA) 可能有多个协作线程阵列 (CTA) 运行在给定 SM 上）。如果匹配，则生成有效查找标签 (lookup tag)（如果不匹配，这可能意味着该 CTA 不再运行于该 SM 上，接收 SM 因此生成错误通知 (error notification) 并将其发送至发起 SM）。假设查找标签有效，则随后使用该表在保存共享存储器 (shared memory) 的物理存储 (physical storage) 中查找分布式共享存储器 (DSMEM) 基址和大小（DSMEM 分配是可重定位的，因此可以位于物理存储中的任何位置）。如上所述，表 5010（在某些实施例中可以是内容可寻址存储器 (content addressable memory) 或 CAM）可在硬件中复制，以提供多个并发查找。目标 SM 随后将检查随指令携带的偏移量 (offset)，确保其在范围内，然后对指定的 DSMEM 存储器偏移执行读取、写入、原子操作 (atomic operation) 或其他请求的操作。如果指令指定的偏移量超出范围，则检测到错误，并将该错误通知源 SM。




[0265] DSMEM coalesced write acknowledgements and optimized memory barrier handling

> 
[0265] 分布式共享内存 (DSMEM) 中的合并写确认 (coalesced write acknowledgements) 以及经过优化的内存屏障 (memory barrier) 处理




[0266] As discussed above, GPM continually tracks the number of CTAs in a CGA that continue to execute. In one embodiment, this count is also used to enable GPM to support barriers. Barriers are useful for example to synchronize all of the CTAs in a CGA for any reason. For example, CTAs can execute instructions indicating they wish to wait on results produced by one or more other CTAs. Such data dependency is common in concurrently-executing threads. However, example embodiments using DSMEM provide a special use case for barriers.

> 
[0266] 如上所述，GPM 持续跟踪协作组阵列 (CGA) 中继续执行的协作线程阵列 (CTA) 的数量。在一个实施例中，该计数还用于使 GPM 能够支持屏障 (barrier)。例如，屏障可用于出于任何原因同步 CGA 中的所有 CTA。例如，CTA 可以执行指令，指示它们希望等待由一个或多个其他 CTA 产生的结果。这种数据依赖在并发执行的线程中很常见。然而，使用分布式共享内存 (DSMEM) 的示例实施例为屏障提供了一种特殊用例。




[0267] Even though all CTAs of a CGA are guaranteed to execute concurrently, this does not mean that all CTAs will launch instantaneously at precisely the same time. Rather, it takes some amount of time for GPM to launch all of the CTAs. Just as undergraduates in a college take some time at the beginning of term to move into their respective dorm rooms and get ready to go to their first classes, the various CTAs take some time to get assigned to SMs and have DSMEM allocated to them. But unlike the dorm room situation where no classes begin until Monday morning at 8 am, the first-to-launch CTAs start trying to do their work as soon as they can, which may include accessing DSMEM segments of other CTAs that are not quite ready and don't have any DSMEM segment yet allocated to them. Therefore, during this launch time window, one embodiment requires every CTA to gate on the barrier before any CTA is allowed to access any DSMEM shared memory of any other CTA. See FIG. 20. This hardware barrier instance (illustrated as the left-hand railroad crossing gate of FIG. 20) indicates when all CTAs have successfully launched such that the DSMEM segment for each (every) CTA in the CGA is now available for access by any other CTA in the SGA.

> 
[0267] 尽管 CGA（Cooperative Group Array，协作组阵列）的所有 CTA（Cooperative Thread Array，协作线程阵列）都被保证并发执行，但这并不意味着所有 CTA 会在完全相同的时间瞬时启动。相反，GPM（GPC-level manager circuit，GPC 级管理器电路）启动所有 CTA 需要一定时间。正如大学生在学期初需要一些时间搬入各自宿舍并准备去上第一堂课，各个 CTA 也需要一些时间被分配到 SM（Streaming Multiprocessor，流式多处理器）并为其分配 DSMEM（Distributed Shared Memory，分布式共享内存）。但与宿舍情形中直到周一早上 8 点才开始上课不同，最先启动的 CTA 会尽快开始尝试执行其工作，这可能包括访问其他尚未完全就绪、且尚未分配任何 DSMEM 段的 CTA 的 DSMEM 段。因此，在这一启动时间窗口内，一个实施例要求每个 CTA 在任何 CTA 被允许访问任何其他 CTA 的任何 DSMEM 共享内存之前，先在屏障（barrier）处等待。参见图 20。该硬件屏障实例（在图 20 中示为左侧铁路道口栏杆）指示所有 CTA 已成功启动的时刻，使得 CGA 中每个（所有）CTA 的 DSMEM 段此时可供 SGA 中的任何其他 CTA 访问。




[0268] At the other end of the execution process, some of the CTAs might complete execution before others - but if they were allowed to exit completely, then the DSMEM segments allocated to them would be deallocated and would therefore no longer be available to other CTAs still doing work that may be dependent on data those DSMEM segments contain. This is like the undergraduate students at the end of the term who want to leave immediately after their last exam but still haven't turned in their contribution to a group assignment. In such cases, one embodiment makes another hardware barrier instance (illustrated as the righthand railroad crossing gate of FIG. 20) available to gate CTA exit so that no CTA is able to actually exit (so they remain alive to maintain their DSMEM segment allocation and service any additional requests to same) until all of the CTAs are ready to exit.

> 
[0268] 在执行过程的另一端，一些协作线程阵列 (CTA) 可能先于其他 CTA 完成执行——但如果允许它们完全退出，那么分配给它们的分布式共享内存 (DSMEM) 段将被解除分配，因此对于仍在执行、且可能依赖于这些 DSMEM 段所包含数据的其他 CTA 而言，这些段将不再可用。这就像学期末的本科生，他们在最后一门考试结束后就想立刻离开，却还没有提交自己在小组作业中的贡献。在这种情况下，一个实施例使得另一个硬件屏障 (hardware barrier) 实例（如图20右侧的铁路道口闸门所示）可用于门控 CTA 退出，使得任何 CTA 都无法真正退出（因此它们保持存活，以维持其 DSMEM 段分配并处理对同一段的任何额外请求），直到所有 CTA 都准备好退出。




[0269] One example embodiment provides an enhancement to the ISA providing two new barrier instructions that are similar to legacy sync thread instructions but which provide access to a new CGA barrier that can be used for gating access and release of DSMEM instructions as discussed above. These two new instructions are:

> 
[0269] 一个示例实施例提供对指令集架构 (ISA) 的增强，提供两个新的屏障指令 (barrier instructions)，它们类似于传统同步线程指令 (sync thread instructions)，但提供对新 CGA 屏障 (CGA barrier) 的访问，该屏障可用于对如上文所讨论的 DSMEM 指令 (DSMEM instructions) 的访问和释放进行门控 (gating)。这两个新指令是：




[0270] CGABAR.ARRIVE//signal reached the barrier, but don't block

> 
[0270] CGABAR.ARRIVE//信号已到达屏障 (barrier)，但不阻塞




[0271] CGABAR.WAIT//now block until barrier clears. [0272] In one embodiment, these instructions do not specify a particular barrier; the hardware assigns a hardware barrier to the CGA when the instructions execute.

> 
[0271] CGABAR.WAIT//now block until barrier clears. [0272] 在一个实施例中，这些指令不指定特定的屏障 (barrier)；当指令执行时，硬件会为该 CGA 分配一个硬件屏障 (barrier)。




[0273] Executing the arrive barrier instruction first synchronizes, using software, all the threads in the warp, then triggers a warp level arrive message to MPC. It also sets

> 
[0273] 执行到达屏障指令 (arrive barrier instruction) 首先使用软件同步线程束 (warp) 中的所有线程，然后向 MPC 触发线程束级到达消息 (warp level arrive message)。它还设置




[0274] Warp[WarpID].CgaBarWait=1.

> 
[0274] Warp[WarpID].CgaBarWait=1。




[0275] The arrive barrier instruction will be stalled from issuing if CgaBarWait is already=1.

> 
[0275] 如果 CgaBarWait 已经为 1，则到达屏障指令 (arrive barrier instruction) 的发出将被停顿。




[0276] Each CTA in the CGA to execute the arrive barrier instruction will perform the same steps described above.

> 
[0276] 协作组阵列 (CGA) 中要执行到达屏障指令 (arrive barrier instruction) 的每个协作线程阵列 (CTA) 都将执行上文描述的相同步骤。




[0277] Executing the wait on barrier instruction is where blocking actually occurs, and each CTA will block on the barrier until all of the CTAs arrive and MPC clears the barrier.

> 
[0277] 执行阻塞在屏障上的指令是实际发生阻塞的地方，每个 CTA 将在屏障上阻塞，直到所有 CTA 到达并且 MPC 清除屏障。




[0278] Thus, in example embodiments, memory barrier (MEMBAR) instructions are used to ensure that memory operations have completed. All reads and writes that precede the MEMBAR instruction have completed or at least have a result that is visible prior to execution of reads and writes after the MEMBAR instruction. See e.g., U.S. Pat. Nos. 9,223,578; 8,997,103; 9,324,175. For example, the memo-ryBarrierNV( ) OpenGL Shading Language (GLSL) operation -along with the "MEMBAR" assembly operation, provides explicit synchronization that ensures a proper ordering of read and write operations within a shader thread. Memory operations scheduled for execution prior to the memory barrier command are all guaranteed to have completed to a point of coherence when the memory barrier command completes in execution. In one embodiment, reads and writes can be executed out of order, and MEMBAR is used to put them in order when it matters-i.e., when subsequent read or write commands need to rely on the prior reads and writes all having completed. MEMBAR may also be used for Compute Preemption (CILP) to ensure all CTAs in CGA have completed all DSMEM accesses before the SM state is saved for a context switch, and all DSMEM has been restored by a context restore before new DSMEM accesses are allowed.

> 
[0278] 因此，在示例性实施例中，使用内存屏障(memory barrier，MEMBAR)指令来确保内存操作已经完成。MEMBAR指令之前的所有读取和写入已经完成，或至少其结果在MEMBAR指令之后的读取和写入执行之前是可见的。参见例如美国专利号9,223,578；8,997,103；9,324,175。例如，memoryBarrierNV() OpenGL着色语言(GLSL)操作——连同“MEMBAR”汇编操作——提供显式同步，确保着色器线程内读取和写入操作的适当排序。在内存屏障命令完成执行时，被调度在内存屏障命令之前执行的所有内存操作都保证已到达一致性点(completion to a point of coherence)。在一个实施例中，读取和写入可以乱序执行，而MEMBAR用于在需要时对它们进行排序——即当后续读取或写入命令需要依赖于先前读取和写入全部完成时。MEMBAR还可以用于计算抢占(CILP)，以确保CGA中的所有CTA在保存SM状态以进行上下文切换之前已完成所有DSMEM访问，并且在允许新的DSMEM访问之前，所有DSMEM已通过上下文恢复完成恢复。




[0279] In the past, MEMBAR was implemented by sending a message to every destination in memory and received an acknowledgement from each one of those destinations. This for example could impose on a memory domain such as an L2 cache a discipline that any operation that follows the MEMBAR acknowledge will occur after every operation that came before. However, in one embodiment, a different MEMBAR implementation is used for DSMEM.

> 
[0279] 过去，MEMBAR 是通过向内存中的每个目的地发送消息并接收来自每个目的地的确认来实现的。例如，这可能会对诸如 L2 缓存 (L2 cache) 之类的内存域施加一种规则，即任何在 MEMBAR 确认之后发生的操作都将发生在之前的所有操作之后。然而，在一个实施例中，DSMEM 使用了一种不同的 MEMBAR 实现方式。




[0280] In one embodiment, every outstanding request to DSMEM is tracked. When a source SM sends a request to a target SM, it keeps track that it is expecting a response from the target SM. If the request is a LD (load) command, the source SM is waiting for a certain number of read responses, i.e., the source SM is waiting for all of the data it is expecting from the target SM. If the source SM sent a ST (store) command, the target SM will send an acknowledgement specifically for allowing the source SM to keep track of the ST commands that were outstanding. In one embodiment, an SM will even internally acknowledge ST commands sent by one CTA to another CTA running on the same SM. Thus, loads are tracked until all response data is received and stores are tracked until an acknowledge is received.

> 
[0280] 在一个实施例中，对DSMEM的每个未完成（outstanding）请求进行跟踪。当源SM（source SM）向目标SM（target SM）发送请求时，它会记录自己正等待来自目标SM的响应（response）。如果该请求是LD（加载，load）命令，则源SM正在等待一定数量的读响应（read response），即源SM正在等待其期望从目标SM获得的所有数据。如果源SM发送了ST（存储，store）命令，则目标SM将专门发送一个确认（acknowledgement），以便源SM能够跟踪那些未完成的ST命令。在一个实施例中，SM甚至会在内部确认由一个协作线程阵列（CTA）发送给运行在同一SM上的另一个CTA的ST命令。因此，加载（load）操作会被跟踪直到收到所有响应数据，而存储（store）操作会被跟踪直到收到确认（acknowledge）。




[0281] To provide such tracking, each SM maintains outstanding transaction counters. In one embodiment, the outstanding transaction counters are consolidated, meaning that each source SM simply counts the total number of outstanding transactions for all other target SMs (e.g., instead of tracking the number of outstanding transactions for each target SM). But other implementations are possible.

> 
[0281] 为了提供这样的跟踪，每个 SM 维护未完成事务计数器。在一个实施例中，未完成事务计数器是整合的，这意味着每个源 SM 仅统计针对所有其他目标 SM 的未完成事务总数（例如，而不是跟踪针对每个目标 SM 的未完成事务数量）。但其他实现也是可能的。




[0282] When the source SM sends a request, it increments the count of its outstanding transaction counter. When the source SM receives an acknowledge (for ST command) or returned data (for LD commands), it decrements the count. Other implementations might use two different outstanding transaction counters, one for ST commands and one for LD commands.

> 
[0282] 当源 SM (source SM) 发送请求时，它会使未完成事务计数器 (outstanding transaction counter) 的计数递增。当源 SM 接收到确认 (acknowledge)（针对 ST 命令）或返回的数据（针对 LD 命令）时，它会使该计数递减。其他实现方式可能使用两个不同的未完成事务计数器，一个用于 ST 命令，一个用于 LD 命令。




[0283] To minimize bus bandwidth, acknowledges are coalesced instead of being sent individually across the communications bus. In one embodiment, each SM acting as a target for ST commands keeps track of the number of acknowledges it owes a source SM. In this case, the target SM may maintain a separate counter for each source SM sending it ST commands. The acknowledge commands can be sent in a consolidated fashion for example when the count reaches a certain value or when the bus is idle. When the acknowledge is sent, it includes a count of accumulated acknowledges to the particular source SM and the source SM upon receiving the accumulated count can decrement its outstanding transaction counter by the amount of the accumulated count received in the accumulated acknowledgement message.

> 
[0283] 为了最小化总线带宽 (bus bandwidth)，确认 (acknowledges) 被合并 (coalesced) 发送，而不是跨通信总线 (communications bus) 单独发送。在一个实施例中，作为 ST 命令 (ST commands) 目标的每个 SM 会跟踪其欠源 SM (source SM) 的确认数量。在这种情况下，目标 SM (target SM) 可以为每个向其发送 ST 命令的源 SM 维护单独的计数器 (counter)。确认命令 (acknowledge commands) 可以以合并 (consolidated) 方式发送，例如当计数达到某一值或总线 (bus) 空闲时。当发送确认时，其中包含发送给特定源 SM 的累计确认 (accumulated acknowledges) 计数；源 SM 在接收到该累计计数后，可按累计确认消息 (accumulated acknowledgement message) 中接收到的累计计数值，递减其未完成事务计数器 (outstanding transaction counter)。




[0284] In one embodiment, GPM maintains an expected cta_arrival_count that tracks how many CTAs should arrive at the barrier before GPM releases the barrier. GPM in one embodiment sets the expected_cta_arrival_count to the number of CTAs that are still running.

> 
[0284] 在一个实施例中，GPM维护一个预期的cta_arrival_count，该计数追踪在GPM释放屏障 (barrier) 之前应到达该屏障的CTA数量。在一个实施例中，GPM将expected_cta_arrival_count设置为仍在运行的CTA数量。




[0285] When a MEMBAR is encountered, the system must wait until all of the outstanding transaction counters of all of the SMs go to zero to ensure that all outstanding DSMEM access requests have completed. This involves stalling all new (after issuance of the MEMBAR command) DSMEM memory access commands for the CGA until the outstanding transaction counters indicate that all outstanding memory access requests have completed. However, in the general case, each SM may be executing CTAs from various different CGAs - not just CTAs for the CGA for which a MEMBAR command has issued. Instead of stalling all memory accesses (e.g., including memory accesses from CTAs in different CGAs) until the outstanding transaction counters go to zero, each SM maintains a set of two (plural) outstanding transaction counters-for example, a phase 0 counter and a phase 1 counter. Upon encountering a MEM-BAR, the SMs flip the phase to track outstanding requests using a different outstanding transaction counter (so they start using a phase 1 counter if they previously used a phase 0 counter, or they start using a phase 0 counter if they previously used a phase 1 counter). The SM hardware thus maintains two outstanding transaction count states - one from before the phase flip and another from after the phase flip. This also implies that every memory transaction that is sent and every corresponding acknowledgement or data response identifies a phase (phase 0 or phase 1) so corresponding acknowledgements can update the correct phase outstanding request counter. Thus, in one embodiment, all the outstanding request accounting is per phase.

> 
[0285] 当遇到内存屏障 (MEMBAR) 时，系统必须等待所有流多处理器 (SM) 的所有未完成事务计数器 (outstanding transaction counters) 归零，以确保所有未完成的分布式共享内存 (DSMEM) 访问请求均已完成。这涉及为该协作组阵列 (CGA) 暂停所有新的（在发出 MEMBAR 命令之后）DSMEM 存储器访问命令，直到未完成事务计数器指示所有未完成的存储器访问请求均已完成。然而，在一般情况下，每个 SM 可能正在执行来自各种不同 CGA 的协作线程阵列 (CTA)——而不仅是已发出 MEMBAR 命令的那个 CGA 的 CTA。每个 SM 不是暂停所有存储器访问（例如，包括来自不同 CGA 中 CTA 的存储器访问）直到未完成事务计数器归零，而是维护一组两个（多个）未完成事务计数器——例如，一个阶段 0 (phase 0) 计数器和一个阶段 1 (phase 1) 计数器。在遇到 MEM-BAR 时，SM 翻转阶段，以使用不同的未完成事务计数器来跟踪未完成请求（因此，如果它们之前使用阶段 0 计数器，则开始使用阶段 1 计数器；或者如果它们之前使用阶段 1 计数器，则开始使用阶段 0 计数器）。因此，SM 硬件维护两个未完成事务计数状态——一个来自阶段翻转之前，另一个来自阶段翻转之后。这也意味着，每个被发送的存储器事务以及每个对应的确认或数据响应都标识一个阶段（阶段 0 或阶段 1），以便对应的确认能够更新正确的阶段未完成请求计数器。因此，在一个实施例中，所有未完成请求的统计都是按阶段进行的。




[0286] When the outstanding request accounting for a particular phase finally goes to zero, all the ST commands that were issued before the MEMBAR have completed and all the LD commands that were issued before the MEMBAR have also completed. While waiting for the old phase count to go to zero, if one or more new MEMBARs come in in the meantime, the new MEMBAR request(s) are stalled and consolidated until the old phase counts go to zero. Once the old phase counts reach zero, the hardware flips the phase again to repeat the process for any stalled MEMBARs. This process can repeat indefinitely, with the phase flipping back and forth as new MEMBARs come in.

> 
[0286] 当某一阶段 (phase) 的未完成请求计数 (outstanding request accounting) 最终变为零时，在内存屏障 (MEMBAR) 之前发出的所有存储命令 (ST commands) 均已完成，并且在 MEMBAR 之前发出的所有加载命令 (LD commands) 也均已完成。在等待旧阶段计数变为零期间，如果在此期间有一个或多个新的 MEMBAR 到来，则新的 MEMBAR 请求会被暂挂并合并，直到旧阶段计数变为零。一旦旧阶段计数达到零，硬件会再次翻转阶段，以对任何被暂挂的 MEMBAR 重复该过程。该过程可以无限重复，随着新的 MEMBAR 到来，阶段会来回翻转。




[0287] In one embodiment, these outstanding transaction accounts are also used upon a CTA exiting, in order (e.g., for MPC) to determine when all outstanding DSMEM transactions associated with the CTA have completed.

> 
[0287] 在一个实施例中，这些未完成事务账户 (outstanding transaction accounts) 也在 CTA 退出时被使用，以便（例如针对 MPC）确定与该 CTA 相关联的所有未完成 DSMEM 事务何时完成。




[0288] The above processes are used to implemented SYNC type accesses. As described in above-identified U.S. patent application Ser. No. 17/691,296 filed Mar. 10, 2022 entitled Hardware Accelerated Synchronization With Asynchronous Transaction Support (20-SH-0601US01; 6610- 98), the above is replicated to provide additional functionality for ASYNC type accesses. Note that mechanisms other than hardware synchronization barriers could be used to ensure that CTAs do not begin accessing DSMEM that has not yet been allocated or do not continue to access DSMEM after it has been deallocated. For example, memory barriers or any other communication mechanism that provide inter-CTA communication could be used.

> 
[0288] 上述过程用于实现同步 (SYNC) 型访问。如上面标识的、于2022年3月10日提交的、标题为《具有异步事务支持的硬件加速同步》的美国专利申请第17/691,296号（20-SH-0601US01; 6610- 98）所述，上述内容被复制以提供用于异步 (ASYNC) 型访问的附加功能。注意，除硬件同步屏障 (hardware synchronization barriers) 之外的机制可用于确保协作线程阵列 (CTA) 不会开始访问尚未分配的分布式共享内存 (DSMEM)，或者不会在 DSMEM 被解除分配后继续访问 DSMEM。例如，可使用内存屏障 (memory barriers) 或任何其他提供 CTA 间通信的通信机制。




[0289] CGA/CTA Exit and Error Handling Protocols with DSMEM

> 
[0289] 采用 DSMEM 的 CGA/CTA 退出 (Exit) 与错误处理 (Error Handling) 协议 (Protocols)




[0290] In one embodiment, certain kinds of errors are not attributable to the program counter (PC). Normally, embodiments would retain a FIFO of past PCs and can associate any memory error with a given warp, thread and PC. The PC can fall off the end of the FIFO when it is determined that there are no errors attributable to that PC. However, with DSMEM transactions, some types of errors are detected or detectable at a target SM but are not detected or detectable by the source SM and thus cannot be associated with the PC of the source SM. Such errors for example may include "CGA/ CTA not found" at the target or in particular the target SM detecting gpc_local_cga_id and cta_id_in_cga is not in the shmem_base CAM (usually because the CTA has already exited), or the target SM detects out of bound addresses such as Address Offset>shmem_base+shmem_size (e.g., due to early release by the target SM of part of its DSMEM shared memory allocation to the CGA). To handle such errors, one embodiment does not report errors to the target or destination SM but instead makes the target SM responsible for reporting such errors to the source SM using error messaging similar to the acknowledgement messaging. Upon receipt of an error packet, the source SM posts the error and attributes it to the CGA but does not necessarily attribute it to a particular warp and/or PC because this information may no longer be available. At the source SM, a trap handler can read gpc_local_cga_id and cta_id_in cga of the bad warp using the SR registers. If the CGA has already exited (which is possible for stores and atomics), the error may be ignored/ dropped since it is now moot.

> 
[0290] 在一个实施例中，某些类型的错误不能归因于程序计数器 (program counter, PC)。通常，实施例会保留过去 PC 的先进先出队列 (FIFO)，并可将任何内存错误与给定线程束 (warp)、线程 (thread) 和 PC 关联。当确定不存在可归因于该 PC 的错误时，该 PC 可以从 FIFO 末端移出。然而，对于 DSMEM 事务 (DSMEM transaction)，某些类型的错误在目标 SM (target SM) 处被检测到或可被检测到，但源 SM (source SM) 未检测到或无法检测到，因此无法与源 SM 的 PC 关联。此类错误例如可包括目标处的“CGA/CTA 未找到 (CGA/CTA not found)”，或者特别是目标 SM 检测到 gpc_local_cga_id 和 cta_id_in_cga 不在 shmem_base 内容可寻址存储器 (content-addressable memory, CAM) 中（通常是因为 CTA 已经退出），或者目标 SM 检测到越界地址，例如 Address Offset>shmem_base+shmem_size（例如，由于目标 SM 提前释放了其分配给 CGA 的部分 DSMEM 共享内存 (shared memory) 分配）。为处理此类错误，一个实施例不向目标 SM 或目的 SM (destination SM) 报告错误，而是使目标 SM 负责使用与确认消息传递 (acknowledgement messaging) 类似的错误消息传递 (error messaging) 向源 SM 报告此类错误。在接收到错误分组 (packet) 后，源 SM 记录该错误并将其归因于 CGA，但不一定将其归因于特定 warp 和/或 PC，因为该信息可能不再可用。在源 SM 处，陷阱处理程序 (trap handler) 可使用 SR 寄存器 (SR registers) 读取出错 warp 的 gpc_local_cga_id 和 cta_id_in cga。如果 CGA 已经退出（对于存储 (store) 和原子操作 (atomic) 而言这是可能的），则该错误可被忽略/丢弃，因为此时已无实际意义。




[0291] Other types of errors detectable on the source SM side can provide a valid warpID and PC, for example:

> 
[0291] 在源流式多处理器 (SM) 侧可检测到的其他类型的错误可提供有效的线程束标识符 (warpID) 和程序计数器 (PC)，例如：




[0292] Cta_id_in_cga>max number of CTAs in a CGA

> 
[0292] Cta_id_in_cga>协作组阵列 (CGA) 中的 CTA 最大数量




[0293] Cta_id_in_cga has an invalid SM_id in the SM2SM table

> 
[0293] Cta_id_in_cga 在 SM2SM 表中具有无效的 SM_id




[0294] Address offset>maximum shared memory size possible

> 
[0294] 地址偏移 (address offset) > 可能的最大共享内存 (shared memory) 大小




[0295] CGA Exiting

[0296] In one embodiment, a CGA exiting is a multi-step process. First, the SM running a CTA detects that a warp has sent a Warp_exit command. This means the CTA wants to exit, but as discussed above, DSMEM SM-to-SM writes and CGA writes to L2 linear memory may still be inflight. Accordingly, the CTA does not actually exit but instead MPC is notified and the CTA waits for MPC to grant permission to exit. When all warps in a CTA complete, MPC sends an inval_cta_entry to the SM to invalidate the CGA shared memory sm_cga_cta_slot CAM entry shown in FIG. 19. MPC then sends a cta_complete to GPM and CWD and marks the CTA as needing a memory flush. When all CTAs in the CGA complete, MPC deallocates CGA resources including sm_cga_slot, and issues a DSMEM flush to the SM. After receiving an acknowledgement that the flush is complete, MPC sends a dsmem_flush_done. In response, GPM recycles gpc_local_cga_id after dsmem_flush_done is received from all CTAs in the CGA, and sends cga_complete to CWD.

> 
[0296] 在一个实施例中，CGA (协作组阵列) 的退出是一个多步骤过程。首先，运行 CTA (协作线程阵列) 的 SM (流多处理器) 检测到一个线程束 (warp) 已发送 Warp_exit 命令。这意味着该 CTA 希望退出，但如上所述，DSMEM (分布式共享内存) 的 SM 到 SM 写入 (SM-to-SM writes) 以及 CGA 对 L2 线性内存 (L2 linear memory) 的写入可能仍在途 (inflight)。因此，该 CTA 实际上并不退出，而是通知 MPC (M 管道控制器)，并且该 CTA 等待 MPC 授予退出许可。当一个 CTA 中的所有线程束完成时，MPC 向 SM 发送 inval_cta_entry，以使图 19 所示的 CGA 共享内存中的 sm_cga_cta_slot 内容可寻址存储器 (CAM) 条目 (CAM entry) 无效。MPC 随后向图形处理集群 (GPC) 级管理器 (GPM) 和计算工作分配器 (CWD) 发送 cta_complete，并将该 CTA 标记为需要内存刷新 (memory flush)。当 CGA 中的所有 CTA 完成时，MPC 释放包括 sm_cga_slot 在内的 CGA 资源，并向 SM 发出 DSMEM 刷新 (DSMEM flush)。在接收到刷新已完成的确认 (acknowledgement) 后，MPC 发送 dsmem_flush_done。作为响应，GPM 在从 CGA 中的所有 CTA 接收到 dsmem_flush_done 后回收 gpc_local_cga_id，并向 CWD 发送 cga_complete。




## Example Full Functional Pipeline

[0297] FIG. 21A shows an example full functional pipeline defining a GPC comprising multiple SMs. FIG. 21A shows plural CPCs (CPC0, CPC1, CPC2, . . . CPCN) each of which organize/include multiple SMs each of which provides an internal DSMEM memory segment that can be accessed by any other SM in the GPC. The SMs within the CPC are each connected to a respective bus ("tex2gnic") that connects the SM to a GPCMMU memory management unit. The GPCMMU translates virtual memory addresses on each SM bus into external memory hierarchy (e.g., L2 cache) physical memory addresses and sends the requests with physical address to GPCARB (in one embodiment, the buses into GPCARB remain separate and distinct for each SM. GPCARB arbitrates the requests from the various SMs to send over bus "L2 REQ" (black data paths) for accessing the L2 cache memory. Such requests are passed along through MXBAR to the L2 cache and the platform external memory hierarchy.

> 
[0297] 图 21A 示出定义包含多个流式多处理器 (SM) 的图形处理集群 (GPC) 的示例完整功能流水线 (full functional pipeline)。图 21A 示出多个 CPC（CPC0、CPC1、CPC2、……、CPCN），每个 CPC 组织/包含多个 SM，每个 SM 提供可由该 GPC 中任何其他 SM 访问的内部分布式共享存储器 (DSMEM) 存储器段。CPC 内的每个 SM 均连接到各自的总线（“tex2gnic”），该总线将 SM 连接到 GPCMMU 存储器管理单元 (memory management unit)。GPCMMU 将每条 SM 总线上的虚拟存储器地址转换为外部存储层次结构（例如 L2 cache）的物理存储器地址，并将带有物理地址的请求发送到 GPCARB（在一个实施例中，进入 GPCARB 的总线对于每个 SM 保持分离且不同）。GPCARB 仲裁来自各个 SM 的请求，以通过总线“L2 REQ”（黑色数据路径 (black data paths)）发送，用于访问 L2 cache 存储器。此类请求通过 MXBAR 传递到 L2 cache 和平台外部存储层次结构 (platform external memory hierarchy)。




[0298] In the example shown, a new hierarchical GXBAR network/switch internal to the GPC is dedicated to providing an alternative "SM2SM" output path (stippled data paths) that allows any SM in the GPC to communicate with any other SM in the GPC. The GXBAR switch thus enables a CTA running in one SM to cooperate with another CTA running in another SM by accessing shared memory in the other SM.

> 
[0298] 在所示的示例中，GPC 内部新的分层 GXBAR 网络/交换机专用于提供替代的“SM2SM”输出路径（点状数据路径），该路径允许 GPC 中的任意 SM 与 GPC 中的任何其他 SM 进行通信。因此，GXBAR 交换机使得在一个 SM 中运行的 CTA 能够通过访问另一个 SM 中的共享存储器，与在另一个 SM 中运行的另一个 CTA 进行协作。




[0299] Each CPC includes an GPCARB operator, which connects the SMs within the CPC to the GXBAR switch. In one embodiment, GPCARB blocks act as routers to route L2 memory access requests to MXBAR (black data paths) and route SM-to-SM requests to GXBAR (stippled data paths). Furthermore, in this example, all SMs within a CPC communicate with a common GPCARB, and all SMs within all CPCs within a GPC communicate with a common GXBAR switch. Thus, a CPC in this example is a collection of TPCs that share a common switch (GPCARB) and GPCMMU.

> 
[0299] 每个CPC包括一个GPCARB算子 (GPCARB operator)，该算子将CPC内的SM连接到GXBAR开关 (GXBAR switch)。在一个实施例中，GPCARB模块 (GPCARB blocks) 充当路由器 (routers)，将L2内存访问请求 (L2 memory access requests) 路由至MXBAR（黑色数据路径 (black data paths)），并将SM到SM请求 (SM-to-SM requests) 路由至GXBAR（点状数据路径 (stippled data paths)）。此外，在此示例中，CPC内的所有SM与一个公共GPCARB通信，而GPC内所有CPC中的所有SM与一个公共GXBAR开关通信。因此，此示例中的CPC是共享一个公共开关 (GPCARB) 和GPCMMU的TPC集合。




[0300] In one embodiment, SM-to-SM connectivity is localized to the GPC hierarchy. This localization achieves low latency which helps minimize sync overhead. In one embodiment, the bandwidth available for SMs to communicate with one another via GXBAR is different from the bandwidth available for an SM to communicate with the L2 cache via MXBAR. Furthermore, SM-to-SM traffic within a GPC does not, in this example arrangement, use any MXBAR bandwidth - which may need to be shared with other GPCs. The L2 cache is thus isolated from the SM-to-SM communications within a GPC, minimizing the potential of SM-to-SM communications interfering with L2 cache accesses or vice versa (e.g., one GPC may be conducting low latency SM-to-SM communications while another GPC may be saturating the L2 cache).

> 
[0300] 在一个实施例中，流式多处理器间 (SM-to-SM) 连接性被局部化到图形处理集群 (GPC) 层级结构内。这种局部化实现了低延迟，有助于最小化同步开销。在一个实施例中，经由 GXBAR 供 SM 相互通信的可用带宽不同于经由 MXBAR 供 SM 与 L2 缓存 (L2 cache) 通信的可用带宽。此外，在该示例布置中，GPC 内的 SM 间流量不使用任何 MXBAR 带宽——而该带宽可能需要与其他 GPC 共享。因此，L2 缓存与 GPC 内的 SM 间通信相隔离，从而最大限度地降低 SM 间通信干扰 L2 缓存访问或反之亦然的可能性（例如，一个 GPC 可能正在执行低延迟 SM 间通信，而另一个 GPC 可能正在使 L2 缓存饱和）。




[0301] As shown in FIG. 21A, the output of GXBAR ("SM2SM12") is distributed in this example to different input ports of the SMs in the GPC (in this embodiment, each of three "SM2SM4" paths respectively communicated to CPC groups of SMs . . . but any desired bus widths could be used) via GPCARB "EG" (egress) blocks (e.g., EG0, EG1; EG2, EG3; EG4, EG5). These SM2SM4 paths (stippled) are in one embodiment different from the "L2RESP" paths (shown in black) used to communicate responses from the L2 cache to these same CPC groups of SMs. In one embodiment, each SM has respective different ports for SM-to-SM communications and for L2RESP communications. Of course, in other implementations, the same SM ports could be used for mixed SM-to-SM and L2 traffic.

> 
[0301] 如图 21A 所示，在此示例中，GXBAR（“SM2SM12”）的输出经由 GPCARB 的“EG”（出口 (egress)）块（例如 EG0、EG1；EG2、EG3；EG4、EG5）分发到该 GPC 内各 SM 的不同输入端口（在本实施例中，三条“SM2SM4”路径分别与 SM 的各 CPC 组通信……但可使用任何期望的总线宽度）。在一个实施例中，这些 SM2SM4 路径（点状填充）与用于将来自 L2 缓存 (L2 cache) 的响应传送到这些相同 SM 的 CPC 组的“L2RESP”路径（以黑色显示）不同。在一个实施例中，每个 SM 具有各自不同的端口，分别用于 SM 间通信 (SM-to-SM communication) 和 L2RESP 通信。当然，在其他实现方式中，相同的 SM 端口可用于混合的 SM 间流量和 L2 流量。




[0302] This interconnect network can include one or more crossbars including read crossbar and/or write crossbar. The interconnect network may support multiple parallel read and write operations, and may support access to data stored in the shared data memory using direct addressing and access to data stored in the L1 data memory using tag lookup. The interconnect network can support a number of simultaneous reads and writes corresponding to the number of banks in the shared memory, L1 cache, and/or registers. In one example, the interconnect network can support a number of simultaneous read and writes that equals the number of memory banks in local shared memory. See e.g., US20210124582.

> 
[0302] 该互连网络 (interconnect network) 可以包括一个或多个交叉开关 (crossbar)，包括读交叉开关 (read crossbar) 和/或写交叉开关 (write crossbar)。该互连网络可以支持多个并行读写操作，并且可以支持使用直接寻址 (direct addressing) 访问存储在共享数据存储器 (shared data memory) 中的数据，以及使用标签查找 (tag lookup) 访问存储在L1数据存储器 (L1 data memory) 中的数据。该互连网络可以支持的同时读写数量与共享存储器 (shared memory)、L1缓存 (L1 cache) 和/或寄存器 (registers) 中的存储体 (bank) 数量相对应。在一个示例中，该互连网络可以支持的同时读写数量等于本地共享存储器 (local shared memory) 中的存储体数量。参见例如 US20210124582。




[0303] FIG. 21A-1 shows an example SM internal architecture within the context of the FIG. 21A system. In one embodiment, local shared memory of an SM is closely associated with and tied to the processing cores of the SM. For example, the SM may comprise a plurality of processing cores that are able to access a physically local or closely connected semiconductor memory via address and data buses. Typically a memory arbitration circuit that is part of the SM is used to arbitrate (and in some cases buffer or queue) local shared memory accesses. The local memory itself may be physically located on a portion of a semiconductor substrate that is in close proximity to the cores of the SM - that is, areas of the semiconductor substrate are designated "SM" and each include processing cores, a memory arbitration circuit and a block of semiconductor memory. The block of local semiconductor memory may in some examples comprise a plurality of memory banks, and the memory arbitration circuit may include a crossbar circuit to allow any processing core to access any location within any memory bank of the local memory. In example embodiments, the memory arbitration circuit is expanded to allow read, write, and read-modify-write (i.e., atomic) access to the local shared memory based on command, address and data information contained in packets that are supplied externally from the SM -i.e., by other SMs. But in other embodiments, the physical memory used to implement DSMEM could be located other than in the same location as the processing cores, with interconnects (wires) provided to reduce or minimize latency.

> 
[0303] 图21A-1示出在图21A系统背景下的一种示例性流式多处理器 (SM) 内部架构。在一个实施例中，SM 的本地共享内存 (shared memory) 与 SM 的处理核心 (processing cores) 紧密关联并绑定。例如，SM 可以包括多个处理核心，这些处理核心能够经由地址和数据总线 (address and data buses) 访问物理上本地或紧密连接的半导体存储器 (semiconductor memory)。通常，作为 SM 一部分的存储器仲裁电路 (memory arbitration circuit) 用于对本地共享内存访问进行仲裁（并在一些情况下进行缓冲或排队）。本地存储器本身可以在物理上位于半导体衬底 (semiconductor substrate) 的与 SM 的核心紧密邻近的一部分上——也就是说，半导体衬底的区域被指定为“SM”，并且每个区域包括处理核心、存储器仲裁电路和一块半导体存储器。在一些示例中，本地半导体存储器块可以包括多个存储体 (memory banks)，并且存储器仲裁电路可以包括交叉开关电路 (crossbar circuit)，以允许任何处理核心访问本地存储器的任何存储体内的任何位置。在示例性实施例中，存储器仲裁电路被扩展为允许基于从 SM 外部（即由其他 SM）提供的分组 (packet) 中所包含的命令、地址和数据信息，对本地共享内存进行读取、写入和读-修改-写（即原子 (atomic)）访问。但在其他实施例中，用于实现 DSMEM 的物理存储器可以位于与处理核心相同位置之外的其他位置，并提供互连 (interconnect)（导线）以减少或最小化延迟 (latency)。




[0304] FIG. 21B shows another view of GXBAR, which provides address based routing for inter-SM traffic. Note that in FIG. 21B, the SMs shown on the left as source ("SRC") SMs and the SMs shown on the right as destination ("DEST") SMs are the same SMs. FIG. 21B shows that GXBAR is implemented by plural $\mathrm{kxk}$ switches to avoid protocol deadlocks (e.g., where a first SM is waiting on a first response from a second SM, and the second SM is concurrently waiting on a second response from the first SM). In the example shown $\mathrm{k} = 6$ to provide a fully connected $12 \times 12$ switch but any desired dimensionality is possible.

> 
[0304] 图 21B 示出了 GXBAR 的另一视图，GXBAR 为 SM 间流量 (inter-SM traffic) 提供基于地址的路由 (address based routing)。注意，在图 21B 中，左侧示出为源 (“SRC”) SM 的 SM 与右侧示出为目的 (“DEST”) SM 的 SM 是相同的 SM。图 21B 示出，GXBAR 由多个 \(\mathrm{kxk}\) 开关 (switch) 实现，以避免协议死锁 (protocol deadlock)（例如，其中第一 SM 正在等待来自第二 SM 的第一响应，而第二 SM 同时正在等待来自第一 SM 的第二响应）。在所示示例中，\(\mathrm{k} = 6\) 以提供全连接 (fully connected) 的 \(12 \times 12\) 开关，但任何期望的维数 (dimensionality) 都是可能的。




[0305] In the example shown, the three ingress blocks "IG0", "IG1", "IG2" (IG stands for "ingress") correspond to the three "GPCARB IG" blocks for CPC0, CPC1, CPC2, respectively as shown in FIG. 21A. Similarly, egress blocks EG0, EG1, EG2, EG3, EG4, EG5 (as noted above, EG stands for "egress") in FIG. 21B correspond to GPCARB EG0, EG1; GPCARB EG2, EG3; and GPCARB EG4, EG5 shown in FIG. 21A. FIG. 21B thus shows that an SM-to-SM request originated by a source SM passes through a corresponding GPCARB IG block to the GXBAR switch, which then routes the request based on address through a corresponding EG block to a destination or target SM. In this address based routing, a given address determines a unique path through GXBAR from the source SM to the target SM. However, there are multiple paths from any source SM to any target SM. In one embodiment, the GPCMMU blocks of FIG. 21A implement uTLB (microtranslation-lookaside-buffer) hardware that implements an address hash instead of a virtual-to-physical address translation In order to spread the requests evenly across the multiple paths in the GXBAR network to maximize network utilization and avoid camping scenarios.

> 
[0305] 在所示示例中，三个入口块 (ingress block)“IG0”、“IG1”、“IG2”（IG代表“入口” (ingress)）分别对应于如图21A所示的用于CPC0、CPC1、CPC2的三个“GPCARB IG”块。类似地，图21B中的出口块 (egress block) EG0、EG1、EG2、EG3、EG4、EG5（如上所述，EG代表“出口” (egress)）对应于图21A所示的GPCARB EG0、EG1；GPCARB EG2、EG3；以及GPCARB EG4、EG5。因此，图21B示出了由源SM (source SM) 发起的SM到SM (SM-to-SM) 请求经过对应的GPCARB IG块传递到GXBAR交换机 (GXBAR switch)，该交换机随后基于地址 (address) 通过对应的EG块将请求路由到目的SM或目标SM (target SM)。在这种基于地址的路由 (address based routing) 中，给定地址确定从源SM到目标SM通过GXBAR的唯一路径。然而，从任何源SM到任何目标SM存在多条路径。在一个实施例中，图21A的GPCMMU块实现uTLB（微翻译后备缓冲器 (microtranslation-lookaside-buffer)）硬件，该硬件实现地址哈希 (address hash) 而不是虚拟到物理地址转换 (virtual-to-physical address translation)，以便将请求均匀分散在GXBAR网络中的多条路径上，以最大化网络利用率 (network utilization) 并避免驻留 (camping) 场景。




[0306] The FIG. 21B architecture provides robustness in that since wires may run a long distance (due to the number of interconnected SMs and the physical size of the GPC on silicon), bus encoding schemes are used to cap toggle rate for power integrity and programmable (e.g., by firmware) "knobs" use some portion less than all of the network bandwidth (e.g., half bandwidth by shutting down GX0 or GX1) if there are any silicon issues found on the network. Network bandwidth controls may also be provided to restrict maximum bandwidth per SM (e.g., the amount of data an SM can transfer over the network per clock) to a certain limit (e.g., to provide predictable performance) and/or to permit the SMs to opportunistically operate at peak available network bandwidths. This architecture also supports floor-sweeping of TPCs/CPCs by shutting off a defective TPC or CPC.

> 
[0306] 图21B的架构具有稳健性，原因在于：由于导线可能长距离延伸（鉴于互连SM的数量以及GPC在硅片上的物理尺寸），使用了总线编码方案来限制翻转率以保障电源完整性，并且可编程（例如由固件编程）的“旋钮 (knob)”在网络中发现任何硅片问题时使用小于全部网络带宽的一部分带宽（例如通过关闭GX0或GX1来使用一半带宽）。还可提供网络带宽控制，以将每个SM的最大带宽（例如SM每时钟周期可通过网络传输的数据量）限制到某个限度（例如以提供可预测的性能）和/或允许SM机会性地以峰值可用网络带宽运行。该架构还支持通过关闭有缺陷的TPC或CPC来对TPC/CPC进行楼层扫描 (floor-sweeping)。




[0307] FIG. 21C shows another view of the routing discussed above, detailing the path from a source SM to GXBAR and MXBAR. As can be seen, part of the DSMEM path is in one embodiment common to the path to the L2 cache (i.e., part of the path is shared between SM-to-SM transactions and transactions to global memory). The common path defines or comprises the following:

> 
[0307] 图21C展示了上述路由的另一视角，详细描绘了从源流式多处理器 (source SM) 到GXBAR和MXBAR的路径。如图所示，在一个实施例中，DSMEM路径的一部分与通往L2缓存 (L2 cache) 的路径相同（即，该路径的一部分在SM到SM的事务与发往全局内存 (global memory) 的事务之间是共享的）。该共享路径定义或包括以下内容：




## SM $\rightarrow$ TPCARB $\rightarrow$ GPCMMU uTLB $\rightarrow$ GPCARB-IG

[0308] The branch point for the two different kinds of traffic is GPCARB IG at the bottom of the figure, which routes global memory traffic to MXBAR and routes SM-to-SM communications to GXBAR. Use of a common path saves area and reuses wires/logic. However, other implementations that use completely distinct paths are also possible.

> 
[0308] 两类不同流量的分支点位于图底部的GPCARB IG（GPCArbiter IG），它将全局内存流量路由至MXBAR，并将SM到SM通信路由至GXBAR。采用共用路径可节省面积并复用连线/逻辑。然而，采用完全独立路径的其他实现方式也是可能的。




[0309] FIG. 21D shows yet another view of the example routing of SM-to-SM traffic. The left-hand side of the diagram shows the request coming in from the requesting SM. The request passes through a TPCARB which arbitrates across multiple SMs in the same TPC. As discussed above, the uTLB does not translate between virtual and physical addresses but is instead used to hash the address to increase network utilization and prevent camping. The GPCARB arbitrates between different SMs within the same GPC. The arbitrator then sends the request over to GXBAR which, as discussed above, provides an interconnect by which the source SM can communicate with any target SM running a CTA within the same CGA. As shown in the right-hand side of the Figure, GXBAR communicates the request to the correct GPCARB EG(ress). The GPCARB EG is shared in this embodiment between the SM-to-SM response network and the global memory (GNIC) response network. FIG. 21D further shows the response from the target SM to the source SM taking a path that is very similar to the path the source SM used communicate the original request to the target SM (the request and response can in one embodiment take different routing paths through GCBAR).

> 
[0309] 图 21D 展示了流式多处理器到流式多处理器 (SM-to-SM) 流量的示例路由的又一视图。图的左侧显示了来自发起请求的 SM 的请求。该请求经过 TPCARB，后者在同一纹理处理集群 (TPC) 内的多个 SM 之间进行仲裁。如上所述，微转换后备缓冲器 (uTLB) 不在虚拟地址与物理地址之间进行转换，而是用于对地址进行哈希，以提高网络利用率并防止驻留 (camping)。GPCARB 在同一图形处理集群 (GPC) 内的不同 SM 之间进行仲裁。随后，仲裁器将请求发送到 GXBAR；如上所述，GXBAR 提供一种互连，源 SM 可通过该互连与同一协作组阵列 (CGA) 内运行协作线程阵列 (CTA) 的任何目标 SM 通信。如图右侧所示，GXBAR 将请求传送到正确的 GPCARB EG(ress)。在该实施例中，GPCARB EG 在 SM 到 SM (SM-to-SM) 响应网络与全局内存 (global memory)（GNIC）响应网络之间共享。图 21D 还示出了从目标 SM 到源 SM 的响应所采用的路径，该路径与源 SM 用于向目标 SM 传送原始请求的路径非常相似（在一个实施例中，请求和响应可通过 GCBAR 采用不同的路由路径）。




[0310] FIG. 22 shows another view of shared memory request/response processing, and FIGS. 23A-23B is a flowchart of operations the FIG. 22 example architecture performs. As can be seen in these diagrams, a source SM core produces a DSMEM access request including an address/ memory slot (gpc_local_cga_id and sm_id) for the target SM's shared memory (determined using lookup tables as described above) and sends it to the interconnect (FIG. 23A, blocks 6002, 6004). The interconnect queues and transfers the request to the target SM (FIG. 23A, blocks 6006, 6008). The target SM receives, queues, arbitrates and checks the request to find the DSMEM base and size as described above (FIG. 23A, blocks 6010, 6012). The shared memory ("SHM") of the target SM processes (subject to barrier blocking as described above) the request (FIG. 23, block 6014). Upon completion of the shared memory operation at the target SM, the target SM hardware queues the shared memory output corresponding read data (if a read request) or the target SM hardware generates a acknowledge message (if e.g., a write request) (FIG. 23A, block 6016). The target SM hardware sends the read response or coalesced write acknowledge messages to interconnect via Tex2gnic (FIG. 23A, block 6018). The interconnect queues and transfers the read response or coalesced acks to the source SM (FIG. 23B, block 6020, 6022). The source SM receives and queues the message(s) (FIG. 23B, block 6024), and performs a credit check to match up the received response with the request using tracking and transaction counters as described above (FIG. 23B, block 6026). As explained above, a trap handler and other mechanisms handle error conditions that are not based on the program counter of the source SM. If applicable, the source SM hardware presents the data from the read response to the core in response to the core's read request (FIG. 23B, block 6028).

> 
[0310] FIG. 22 显示了共享内存 (shared memory) 请求/响应处理的另一视图，而 FIGS. 23A-23B 是 FIG. 22 示例架构所执行操作的流程图。如这些图所示，源流式多处理器 (SM) 核心生成分布式共享内存 (DSMEM) 访问请求，该请求包括目标 SM 的共享内存的地址/内存槽位 (address/memory slot)（gpc_local_cga_id 和 sm_id，如上所述使用查找表 (lookup tables) 确定），并将其发送至互连 (interconnect)（FIG. 23A，框 6002、6004）。互连将该请求排队并传输至目标 SM（FIG. 23A，框 6006、6008）。目标 SM 接收、排队、仲裁并检查该请求，以如上所述找到 DSMEM 基址和大小（FIG. 23A，框 6010、6012）。目标 SM 的共享内存（"SHM"）处理该请求（受如上所述的屏障 (barrier) 阻塞制约）（FIG. 23，框 6014）。在目标 SM 处完成共享内存操作后，目标 SM 硬件将共享内存输出——如果为读请求，则为对应读数据——排队，或者目标 SM 硬件生成确认消息 (acknowledge message)（例如，若为写请求）（FIG. 23A，框 6016）。目标 SM 硬件通过 Tex2gnic 将读响应或合并写确认消息 (coalesced write acknowledge messages) 发送至互连（FIG. 23A，框 6018）。互连将读响应或合并确认 (coalesced acks) 排队并传输至源 SM（FIG. 23B，框 6020、6022）。源 SM 接收并将该消息排队（FIG. 23B，框 6024），并执行信用检查 (credit check)，以使用如上所述的跟踪和事务计数器 (tracking and transaction counters) 将接收到的响应与请求匹配（FIG. 23B，框 6026）。如上所述，陷阱处理程序 (trap handler) 和其他机制处理不基于源 SM 的程序计数器 (program counter) 的错误条件 (error conditions)。在适用的情况下，源 SM 硬件响应于核心的读请求，将来自读响应的数据呈现给核心（FIG. 23B，框 6028）。




[0311] Thus, in one embodiment, SM-to-SM DSMEM shared memory access is supported/provided/enabled by many different parts of the GPU working together; for example, a source SM core/local memory/hardware, an interconnect, a target SM core/local memory/hardware. In one example, the interconnect, network or router/switch can route DSMEM access messages between SMs, but functionality within the SMs themselves can enable one SM to address another SM's shared memory over the interconnect, and other hardware or software mechanisms can provide additional support to enable proper or efficient SM-to-SM DSMEM access, error handling and the like. As an example, in one embodiment, a source SM determines the target SM and memory slot based on a segmented address and provides the physical SM id based on lookup in a (CAM) routing table the SM maintains, and then choses the correct packet type to let the interconnect know this is a SM-to-SM transaction. Meanwhile, the target SM may perform address boundary/validity checking, perform requested operations on its shared memory, and coalesce write acknowledgements to reduce traffic over the interconnect. Still additional hardware or software support within a CGA CPC may support CGA concurrent launch (to ensure DSMEM distributed across the SMs executing the CGA is available), CGA_id allocation and recycling protocols, orderly CGA breakdown and DSMEM flush, and other functionality. Different embodiments can distribute these distributed functions differently between the interconnect, the SMs or parts of the SM, other hardware support mechanisms, other software support mechanisms, other components of the system, etc.

> 
[0311] 因此，在一个实施例中，流多处理器 (SM) 间分布式共享内存 (DSMEM) 访问由 GPU 的许多不同部分协同工作来支持/提供/启用；例如，源 SM 核心/本地内存/硬件、互连、目标 SM 核心/本地内存/硬件。在一个示例中，互连、网络或路由器/交换机可以在 SM 之间路由 DSMEM 访问消息，但 SM 自身内部的功能可以使一个 SM 通过互连寻址另一个 SM 的共享内存 (shared memory)，并且其他硬件或软件机制可以提供额外支持，以实现适当或高效的 SM 间 DSMEM 访问、错误处理等。作为示例，在一个实施例中，源 SM 基于分段地址 (segmented address) 确定目标 SM 和内存槽，并基于该 SM 维护的内容可寻址存储器 (CAM) 路由表进行查找来提供物理 SM ID，然后选择正确的分组类型 (packet type) 以让互连知道这是 SM 间事务。同时，目标 SM 可以执行地址边界/有效性检查，对其共享内存执行所请求的操作，并合并写确认 (write acknowledgements) 以减少互连上的流量。此外，协作组阵列 (CGA) CPC 内的额外硬件或软件支持可以支持 CGA 并发启动 (CGA concurrent launch)（以确保分布在各 SM 上执行 CGA 的 DSMEM 可用）、CGA_id 分配与回收协议 (CGA_id allocation and recycling protocols)、有序的 CGA 结束和 DSMEM 刷新 (DSMEM flush)，以及其他功能。不同实施例可以在互连、SM 或 SM 的组成部分、其他硬件支持机制、其他软件支持机制、系统的其他组件等之间以不同方式分布这些分布式功能。




[0312] While the shared memory arrangements described herein are enabled by the concurrency guarantees provided by the CGA hierarchy and associated hardware support, they are not so limited. In particular, any other arrangement, protocol or hardware support could be used to guarantee execution concurrency of a group of execution threads or thread groups executing on a collection of processing cores of any type (not limited to "streaming multiprocessors") each of which has associated local memory, providing a distributed array of local memory allocations that can be shared among the group of execution threads or thread groups. See for example Breshears, The Art of Concurrency: A Thread Monkey's Guide to Writing Parallel Applications (O'Reilly 2009) and Rajwar et al, "Speculative lock elision: enabling highly concurrent multithreaded execution," Proceedings of the 34th ACM/IEEE International Symposium on Microarchitecture MICRO-34 (1-5 Dec. 2001) for different ways to provide concurrency guarantees. As the literature makes clear, such groups of processing cores within a processing arrangement such as a graphics processing unit can be referred to by various names such as execution units, compute units, Streaming Multiprocessors or other terminology. These groups of processing cores may be multi-threaded, i.e. support multiple concurrent threads or thread groups consisting e.g., of multiple kernels or shader instances. The processing cores in the group may have different technological capabilities based for example on the same or different ALU (arithmetic logic unit) hardware comprising the same or different calculation logic (e.g. some processing cores in the group may include ALU hardware to perform integer-based calculations, other processing cores in the group may include ALU hardware to perform floating point calculations, still other processing cores in the group may include ALU hardware to perform tensor or matrix calculations, etc.) with the same or different precision(s). The processing cores in the group may execute thread instructions based on a SIMT (single instruction multiple thread) execution model and/or a SIMD (single instruction, multiple data) execution model. The processing cores in the group may each have direct access to at least some of the same resources such as execution stream, directly-addressable local memory, cache memory, register sets, addresses, data flow paths, etc. They may together form a single unit or ensemble of concurrent processing sharing a common instruction cache and a common instruction decoder which retrieves and decodes instructions using a common program counter, while for example having the same or different stack pointers allowing the processing cores to execute/calculate using the same or different data.

> 
[0312] 虽然本文所述的共享内存方案 (shared memory arrangements) 由协作组阵列 (CGA) 层级及关联硬件支持所提供的并发保证来实现，但其并不受限于此。特别地，可使用任何其他布置、协议或硬件支持来保证在任意类型（不限于“流式多处理器 (streaming multiprocessor)”）的处理核心集合上执行的一组执行线程或线程组的执行并发性，其中每个处理核心具有相关联的本地内存，从而提供可在该组执行线程或线程组之间共享的本地内存分配的分布式阵列。关于提供并发保证的不同方式，参见例如 Breshears, The Art of Concurrency: A Thread Monkey's Guide to Writing Parallel Applications (O'Reilly 2009) 和 Rajwar et al, "Speculative lock elision: enabling highly concurrent multithreaded execution," Proceedings of the 34th ACM/IEEE International Symposium on Microarchitecture MICRO-34 (1-5 Dec. 2001)。如文献所明确的那样，诸如图形处理单元 (graphics processing unit) 之类的处理装置内的此类处理核心组可以用各种名称来指称，例如执行单元 (execution units)、计算单元 (compute units)、流式多处理器 (Streaming Multiprocessors) 或其他术语。这些处理核心组可以是多线程的，即支持多个并发线程或由例如多个内核 (kernel) 或着色器实例 (shader instance) 组成的线程组。该组中的处理核心可具有不同的技术能力，例如基于包含相同或不同计算逻辑的相同或不同算术逻辑单元 (ALU) 硬件（例如，该组中的一些处理核心可包括执行基于整数的计算的 ALU 硬件，该组中的其他处理核心可包括执行浮点计算的 ALU 硬件，该组中的又一些处理核心可包括执行张量或矩阵计算的 ALU 硬件等），并具有相同或不同的精度。该组中的处理核心可基于单指令多线程 (SIMT) 执行模型和/或单指令多数据 (SIMD) 执行模型来执行线程指令。该组中的处理核心可各自直接访问至少一些相同资源，例如执行流 (execution stream)、可直接寻址的本地内存 (directly-addressable local memory)、缓存内存 (cache memory)、寄存器组 (register sets)、地址、数据流路径等。它们可一起形成单个单元或并发处理集合体，共享公共指令缓存 (instruction cache) 和公共指令解码器 (instruction decoder)，该公共指令解码器使用公共程序计数器 (program counter) 来取指和解码指令，同时例如具有相同或不同的栈指针 (stack pointer)，从而允许处理核心使用相同或不同的数据进行执行/计算。




[0313] Thus, while the CGA construct is useful for guaranteeing concurrency across SMs, other techniques for guaranteeing concurrency could be used instead or in combination to support DSMEM. For example, some embodiments might use a software arrangement such as Cooperative Groups API to arrange for concurrency, or still other techniques could be used to provide or guarantee concurrency within the same relevant hardware domain or partition of the GPU hardware (e.g., all the threads that make use of the distributed shared memory are not just running concurrently, but can be launched and found on SMs all of which are within a particular hardware domain such as a sub-portion of a GPU referred to as a GPC (for example, as individual threads could test for by querying which GPC the threads have been launched on). While such other techniques are possible so that DSMEM is not limited to a CGA-specific implementation, the CGA hierarchy provides certain advantages in terms of efficiency and certainty that well support DSMEM. Furthermore, DSMEM can be used to support concurrent thread blocks no matter how concurrency is provided to allow concurrent thread blocks to access blocks of high speed semiconductor memory that may be distributed or scattered across a GPU to provide a unified logical memory shared between any number of different collections or groupings of processing cores. Such distributed shared memory provides very low latency memory access for processing cores located in proximity to the memory blocks, and also provides a way for more distant processing cores to also access the memory blocks in a manner and using interconnects that do not interfere with the processing cores' access to main or global memory such as backed by an L2 cache.

> 
[0313] 因此，尽管协作组阵列（Cooperative Group Array，CGA）构造有助于保证跨流式多处理器（Streaming Multiprocessor，SM）的并发性，但也可以替代地或组合地使用其他保证并发性的技术来支持分布式共享内存（Distributed Shared Memory，DSMEM）。例如，一些实施例可能使用诸如协作组应用程序编程接口（Cooperative Groups API）之类的软件安排来安排并发性，或者仍可使用其他技术来在图形处理单元（Graphics Processing Unit，GPU）硬件的同一相关硬件域或分区内提供或保证并发性（例如，所有使用分布式共享内存的线程不仅并发运行，而且可以被启动并发现于均位于特定硬件域内的 SM 上，该硬件域诸如 GPU 的被称为图形处理集群（Graphics Processing Cluster，GPC）的子部分（例如，各个线程可以通过查询这些线程已被启动到哪个 GPC 上来进行测试））。尽管此类其他技术是可能的，从而使 DSMEM 不限于特定于 CGA 的实现，但 CGA 层级在效率和确定性方面提供了某些优势，这些优势很好地支持 DSMEM。此外，无论并发性如何提供，DSMEM 都可以用于支持并发线程块（concurrent thread blocks），以使并发线程块能够访问可分布或分散在整个 GPU 上的高速半导体存储器（high speed semiconductor memory）块，从而提供在任意数量的不同处理核心（processing cores）集合或分组之间共享的统一逻辑内存（unified logical memory）。此类分布式共享内存为位于存储器块（memory blocks）附近的处理核心提供极低延迟的存储器访问，并且还为距离更远的处理核心提供一种方式，使其也能以不会干扰这些处理核心访问主存储器或全局存储器（global memory）（例如由二级缓存（L2 cache）支持的全局存储器）的方式、并使用互连（interconnects）来访问这些存储器块。




[0314] All patents, patent applications and publications cited herein are incorporated by reference for all purposes as if expressly set forth.

> 
[0314] 本文引用的所有专利 (patents)、专利申请 (patent applications) 和公开物 (publications) 均出于所有目的通过引用并入 (incorporated by reference)，如同明确阐述一样。




[0315] While the invention has been described in connection with what is presently considered to be the most practical and preferred embodiment, it is to be understood that the invention is not to be limited to the disclosed embodiment, but on the contrary, is intended to cover various modifications and equivalent arrangements included within the spirit and scope of the appended claims.

> 
[0315] 尽管已结合目前被认为是最具实用性和最优选的实施例对本发明进行了描述，但应当理解，本发明并不限于所公开的实施例，相反，其旨在涵盖落入所附权利要求书的精神和范围之内的各种修改和等同布置。




1. A processing system comprising:

> 
1. 一种处理系统 (processing system)，包括：




a first semiconductor memory block co-located with at least one associated first processing core executing a first cooperative thread array (CTA) of a cooperative group array (CGA);

> 
第一半导体存储器块 (semiconductor memory block) 与至少一个相关联的第一处理核心 (processing core) 共置 (co-located)，该第一处理核心执行协作组阵列 (cooperative group array, CGA) 的第一协作线程阵列 (cooperative thread array, CTA)；




a second semiconductor memory block co-located with at least one associated second processing core executing a second CTA of the CGA; and

> 
与执行所述CGA的第二CTA的至少一个相关联的第二处理核心共同设置的第二半导体存储器块 (semiconductor memory block)；以及




an interconnect operatively connecting the first processing core with the second processing core,

> 
一种可操作地连接所述第一处理核心 (processing core) 与所述第二处理核心 (processing core) 的互连 (interconnect)，




wherein the first CTA is enabled to access the second semiconductor memory block via the interconnect.

> 
其中，第一合作线程阵列 (CTA) 能够经由互连 (interconnect) 访问第二半导体存储器块 (semiconductor memory block)。




2. The processing system of claim 1 wherein the processing system conditions access of the second semiconductor memory block by the first CTA on allocation of the second semiconductor memory block to the second CTA.

> 
2. 如权利要求1所述的处理系统，其中所述处理系统基于将所述第二半导体存储器块分配给所述第二CTA来限定所述第一CTA对所述第二半导体存储器块的访问。




3. The processing system of claim 1 wherein the processing system is configured to guarantee that the first and second CTAs run concurrently.

> 
3. 权利要求1所述的处理系统，其中该处理系统被配置为保证第一和第二协作线程阵列 (CTA) 并发运行。




4. The processing, system of claim 1 wherein the processing cores comprise streaming multiprocessors.

> 
4. 根据权利要求1所述的处理系统，其中所述处理核心包括流式多处理器 (streaming multiprocessors)。




5. The processing system of claim 1 wherein the processing system is configured to enable the first CIA to issue read, write, and atomic commands to access the second semiconductor memory block.

> 
5. 根据权利要求1所述的处理系统，其中所述处理系统被配置为使得第一 CIA 能够发出读取 (read)、写入 (write) 和原子 (atomic) 命令以访问第二半导体存储器块。




6. The processing system of claim 1 wherein the interconnect comprises a switch or a network.

> 
6. 权利要求1所述的处理系统，其中所述互连 (interconnect) 包括交换机 (switch) 或网络 (network)。




7. The processing system of claim 1 wherein the interconnect enables direct communication between processing cores to all shared memory allocated to CTAs that are part of the same CGA.

> 
7. 根据权利要求1所述的处理系统，其中，所述互连 (interconnect) 使处理核心 (processing core) 之间能够直接通信，以访问分配给属于同一协作组阵列 (CGA) 的协作线程阵列 (CTA) 的全部共享内存 (shared memory)。




8. The processing system of claim 1 wherein the processing system is configured to provide segmented addressing based on a unique identifier per executing CGA.

> 
8. 根据权利要求1所述的处理系统，其中所述处理系统被配置为基于每个正在执行的CGA的唯一标识符来提供分段寻址。




9. The processing system of claim 1 wherein the processing system is configured to support hardware resident CGA identifier allocation and recycling protocols.

> 
9. 根据权利要求1所述的处理系统，其中所述处理系统被配置为支持硬件驻留的协作组阵列（CGA）标识符分配和回收协议。




10. The processing system of claim 1 wherein the processors each store an associating structure to enable DSMEM addressing from remote processors.

> 
10. 根据权利要求1所述的处理系统，其中所述处理器各自存储关联结构 (associating structure)，以使能来自远程处理器的DSMEM寻址。




11. The processing, system of claim 1 wherein the interconnect comprises a low-latency processor-to-processor communication network.

> 
11. 根据权利要求 1 所述的处理系统 (processing system)，其中所述互连 (interconnect) 包括低延迟处理器间通信网络 (low-latency processor-to-processor communication network)。




12. The processing system of claim 1 wherein the processing system coalesces write acknowledgements for communications across the interconnect.

> 
12. 权利要求1所述的处理系统，其中所述处理系统针对跨所述互连 (interconnect) 的通信合并 (coalesce) 写确认 (write acknowledgement)。




13. The processing system of claim 1 wherein the processing system includes hardware barriers to synchronize memory block usage at CGA creation and during CGA context switching.

> 
13. 如权利要求1所述的处理系统，其中所述处理系统包括硬件屏障 (hardware barrier)，用于在CGA创建时以及在CGA上下文切换期间同步内存块 (memory block) 的使用。




14. The processing system of claim 13 wherein the hardware barriers ensure the memory blocks are available in all CTAS of a CGA before any CTA references the memory blocks over the interconnect.

> 
14. 根据权利要求13所述的处理系统，其中所述硬件屏障 (hardware barrier) 确保所述存储块在CGA的所有CTA中的可用性，之后任何CTA才通过所述互连 (interconnect) 引用所述存储块。




15. The processing system of claim 13 wherein the hardware barriers ensure all CFAs in a CGA have completed all accesses before state save, and all DSMEM has been restored during state restore.

> 
15. 根据权利要求13所述的处理系统，其中所述硬件屏障 (hardware barriers) 确保协作组阵列 (CGA) 中的所有 CFA 在状态保存 (state save) 之前已完成所有访问，并且所有分布式共享内存 (DSMEM) 已在状态恢复 (state restore) 期间被恢复。




16. The processing system of claim 1 wherein the processing system is further configured to provide CGA/CTA exit and error handling protocols with DSMEM.

> 
16. 权利要求1所述的处理系统，其中所述处理系统进一步被配置为提供利用分布式共享内存 (DSMEM) 的协作组阵列/协作线程阵列 (CGA/CTA) 退出和错误处理协议。




17. A method of operating a processing system comprising:

> 
17. 一种操作处理系统 (processing system) 的方法，包括：




launching a first thread block on a first processing core; allocating to the first thread block a first semiconductor memory block local to the first processing core;

> 
在第一处理核心 (processing core) 上启动第一线程块 (thread block)；向该第一线程块分配该第一处理核心本地的第一半导体存储块 (semiconductor memory block)；




launching a second thread block on a second processing core;

> 
在第二处理核心 (processing core) 上启动第二线程块 (thread block)；




allocating to the second thread block a second semiconductor memory block local to the second processing core;

> 
向第二线程块 (thread block) 分配位于第二处理核心本地的第二半导体存储块 (semiconductor memory block)；




launching a third thread block on a third processing core; allocating to the third thread block a third semiconductor memory block local to the third processing core; and enabling each of the first, second and third thread blocks to have access to each of the allocated first, second and third semiconductor memory blocks.

> 
在第三个处理核心 (processing core) 上启动第三个线程块 (thread block)；向所述第三个线程块分配对于所述第三个处理核心而言为本地的第三半导体存储器块 (semiconductor memory block)；以及使所述第一、第二和第三线程块中的每一个能够访问所分配的第一、第二和第三半导体存储器块中的每一个。




18. The method of claim 17 wherein the processing system is disposed on a substrate, and the first, second and third memory blocks are disposed on different portions of the substrate and are separated from one another.

> 
18. 根据权利要求17所述的方法，其中所述处理系统设置于基板 (substrate) 上，并且所述第一、第二和第三存储块 (memory block) 设置于所述基板的不同部分上并且彼此分离。




19. The method of claim 17 further including using a hardware barrier to ensure that the first, second and third semiconductor memory blocks are allocated before permitting access by any of the first, second and third thread blocks.

> 
19. 权利要求17所述的方法，还包括使用硬件屏障 (hardware barrier) 来确保在允许第一、第二和第三线程块 (thread block) 中的任一个进行访问之前，第一、第二和第三半导体存储块 (semiconductor memory block) 已被分配。




20. The method of claim 17 wherein the enabling comprises providing communications between the first, second and third processing cores.

> 
20. 如权利要求17所述的方法，其中所述使能包括提供第一、第二和第三处理核心 (processing cores) 之间的通信。




21. A processing system comprising:

> 
21. 一种处理系统 (processing system)，包括：




a hardware work distributor circuit that launches a collection of thread groups concurrently on plural processors, and

> 
一种硬件工作分配器电路 (hardware work distributor circuit)，其在多个处理器上并发地启动一组线程组 (thread groups)，以及




a communications interface between the plural processors that enables each thread group to access memory allocated to any other thread group in the collection.

> 
一种位于多个处理器之间的通信接口 (communications interface)，使每个线程组 (thread group) 能够访问分配给该集合中任何其他线程组的内存。




22. The processing system of claim 21 wherein the communications interface comprises:

> 
22. 根据权利要求21所述的处理系统 (processing system)，其中所述通信接口 (communications interface) 包括：




communication links between the plural processors, and inter-processor messaging functions performed by, the processors.

> 
多个处理器 (plural processors) 之间的通信链路 (communication links)，以及由这些处理器执行的处理器间消息传递功能 (inter-processor messaging functions)。




23. The processing system of claim 21 wherein the communications interface prohibits thread groups not in the collection from accessing memory portions allocated to any other thread group in the collection.

> 
23. 权利要求21所述的处理系统，其中所述通信接口禁止不属于所述集合的线程组访问分配给所述集合中任何其他线程组的存储器部分。




24. The processing system of claim 21 wherein the plural processors comprise streaming multiprocessors.

> 
24. 根据权利要求21所述的处理系统，其中所述多个处理器包括流式多处理器 (streaming multiprocessors)。




25. The processing system of claim 21 wherein the plural processors each comprise a group of processing cores and memory local to and directly addressable by each of the processing cores in the group.

> 
25. 根据权利要求21所述的处理系统 (processing system)，其中所述多个处理器 (processors) 各自包括一组处理核心 (processing cores) 以及对于该组中的每个处理核心而言本地且可由其直接寻址的存储器 (memory)。




* * * * *
