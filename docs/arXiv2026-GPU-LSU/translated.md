# Dissecting the GPU Load/Store Unit and Exposing Its Security Risks

<blockquote>本译文基于 Doc2X 导出，保留架构、性能与安全结论，省略可用于复现攻击的代码、参数及步骤。</blockquote>

Wenbo Han

University of Luxembourg

Luxembourg

wenbo.han@uni.lu

Pierre Talbot

University of Luxembourg

Luxembourg

pierre.talbot@uni.lu

## Abstract

GPUs are the main platform for large-scale machine learning and power the largest supercomputers. Their load/store units (LSUs) often determine kernel performance and have been exploited in prior attacks. Yet what is known about the LSU is only a few isolated mechanisms and parameters, and even a single one has been enough for an attack. In particular, it is still unknown what a load costs, where loads contend, and even whether a warp can starve due to contention. Until each is measured, neither its security risk nor a defense is known. We reverse-engineer how the LSU serves load instructions on recent NVIDIA GPUs (V100, A100, H100) with microbenchmarks and analyze the security implications. We give a cycle-accurate latency formula for a global L1 hit or shared memory access from the addresses it touches, whose address-dependent terms are bank conflicts and the L1 tag lookup; we show that loads contend at both, and that when the LSU pipeline is full a warp can starve a warp of a later-launched block. We then show that the LSU's attack surface is far broader than prior attacks revealed: through channels never exploited before, it can leak information, communicate covertly, and degrade colocated workloads. Through either global bank conflicts or tag lookups alone, we recover a full AES-128 key under the threat model of prior GPU AES timing attacks. Under NVIDIA's Multi-Process Service (MPS), the bank access and the tag lookup each open a covert channel across processes, whose rate rises with each GPU generation. Also under MPS, this starvation lets one warp slow a colocated cuBLAS matrix multiplication by up to $750 \times$ on the A100 and $563 \times$ on the H100.

> 
GPU 是大规模机器学习的主要平台，并为最大的超级计算机提供算力。其加载/存储单元（load/store unit, LSU）往往决定内核（kernel）性能，并已在先前攻击中被利用。然而，关于 LSU 的已知信息仅是一些孤立的机制和参数，甚至其中单个机制就足以支撑一次攻击。特别是，目前仍不清楚一次加载的代价是什么、加载在何处发生争用，甚至不清楚一个线程束（warp）是否会因争用而饥饿（starvation）。在对每一项进行测量之前，其安全风险和防御方法都无从得知。我们使用微基准测试（microbenchmark）逆向分析了近期 NVIDIA GPU（V100、A100、H100）上的 LSU 如何服务加载指令（load instruction），并分析了其安全影响。我们给出了一个周期精确（cycle-accurate）的延迟公式，用于计算全局 L1 命中（global L1 hit）或共享内存（shared memory）访问的延迟，该公式基于访问所触及的地址；其中依赖地址的项是存储体冲突（bank conflict）和 L1 标签查找（tag lookup）；我们表明，加载会在这两者处发生争用；并且当 LSU 流水线（LSU pipeline）已满时，一个线程束（warp）可以使较晚启动的线程块（block）中的一个线程束饥饿（starve）。随后我们表明，LSU 的攻击面（attack surface）远比先前攻击所揭示的更广：通过此前从未被利用的信道，它可以泄漏信息、进行隐蔽通信，并降低共置工作负载（colocated workload）的性能。仅通过全局存储体冲突（global bank conflict）或标签查找（tag lookup）中的任意一种，我们便在先前 GPU AES 时序攻击（timing attack）的威胁模型（threat model）下恢复了完整的 AES-128 密钥（AES-128 key）。在 NVIDIA 的多进程服务（Multi-Process Service, MPS）下，存储体访问（bank access）和标签查找各自开启了一条跨进程的隐蔽信道（covert channel），其速率随每一代 GPU 而上升。同样在 MPS 下，这种饥饿（starvation）让一个线程束（warp）能够使共置的 cuBLAS 矩阵乘法（cuBLAS matrix multiplication）在 A100 上最多变慢 $750 \times$，在 H100 上最多变慢 $563 \times$。




## Keywords

GPU microarchitecture, L1 cache, load/store unit, bank conflict, microbenchmarking, SASS, latency modeling, timing side channel, covert channel, reverse engineering

> 
GPU 微架构 (GPU microarchitecture)，L1 缓存 (L1 cache)，加载/存储单元 (load/store unit)，存储体冲突 (bank conflict)，微基准测试 (microbenchmarking)，SASS，延迟建模 (latency modeling)，时序侧信道 (timing side channel)，隐蔽信道 (covert channel)，逆向工程 (reverse engineering)




## 1 Introduction

GPUs have become the main platform for large-scale machine learning and power the largest supercomputers: the training and inference of large language models run on clusters of thousands of GPUs [26], and eight of the ten fastest supercomputers are built around GPUs [44]. The high performance of GPUs comes from the high throughput of massive parallelism: NVIDIA GPUs, which this paper studies, consist of tens to over a hundred streaming multiprocessors (SMs), each of which keeps thousands of threads resident. This throughput depends on how fast these threads access memory: when memory returns data fast enough, the GPU can fully exploit its parallelism. Yet how long a single memory instruction takes is not well understood, and this timing also creates security risks $\lbrack2,17,18\rbrack$ .

> 
GPU 已成为大规模机器学习 (large-scale machine learning) 的主要平台，并驱动着最大的超级计算机 (supercomputers)：大语言模型 (large language models) 的训练 (training) 和推理 (inference) 运行在由数千块 GPU 组成的集群 (clusters) 上 [26]，而十台最快的超级计算机中有八台围绕 GPU 构建 [44]。GPU 的高性能来自大规模并行 (massive parallelism) 的高吞吐量 (throughput)：本文研究的 NVIDIA GPU 由数十个到一百多个流式多处理器 (streaming multiprocessors, SMs) 组成，每个 SM 可常驻数千个线程 (threads)。这一吞吐量取决于这些线程访问内存 (memory) 的速度：当内存足够快地返回数据时，GPU 就能充分利用其并行性 (parallelism)。然而，单条内存指令 (memory instruction) 需要多长时间仍未得到充分理解，并且这种时序 (timing) 也会带来安全风险 $\lbrack2,17,18\rbrack$。




Almost every load and store instruction a kernel issues passes through the load/store unit (LSU) of its SM, and the design of the LSU determines part of its latency. NVIDIA treats this unit as a central performance concern: the CUDA Best Practices Guide devotes a section to shared-memory bank conflicts [33], and several of Nsight Compute's stall metrics are attributed to it [35]. Many high-performance kernels are built around it. NVIDIA's CUTLASS general matrix multiplication (GEMM), for instance, stages its operands through shared-memory tiles [34], and FlashAttention streams the key and value matrices of attention through the same shared memory, reusing them to cut memory traffic $\lbrack7,8,41\rbrack$ . In current designs, the LSU makes kernels fast partly because one on-chip SRAM per SM, which holds shared memory and caches global data, lets warps reuse one another's loads [30-32]. For the same reason, almost every memory instruction on the SM competes for the LSU. And because the latency of each access depends on the addresses it touches, the unit can also serve as a side channel. Indeed, parts of its mechanisms and parameters have already been exploited: the linear relation between execution time and the number of cache lines a load touches and the hit/miss timing of the L1 cache leak AES keys [2, 17], and shared-memory bank conflicts leak them as well [18]. These timing channels are serious enough that defenses have been proposed $\lbrack19,20,46\rbrack$ .

> 
内核（kernel）发出的几乎每条加载和存储指令都要经过其流式多处理器（streaming multiprocessor, SM）的加载/存储单元（load/store unit, LSU），而 LSU 的设计决定了其部分延迟。NVIDIA 将该单元视为核心性能关注点：CUDA Best Practices Guide 用一节讨论共享内存存储体冲突（shared-memory bank conflicts）[33]，Nsight Compute 的若干停滞指标（stall metrics）也归因于它 [35]。许多高性能内核都围绕它构建。例如，NVIDIA 的 CUTLASS 通用矩阵乘法（general matrix multiplication, GEMM）通过共享内存分块（shared-memory tiles）暂存其操作数 [34]，而 FlashAttention 将注意力机制的键矩阵（key matrices）和值矩阵（value matrices）流经同一共享内存，并复用它们以减少内存流量 $\lbrack7,8,41\rbrack$。在当前设计中，LSU 之所以能让内核变快，部分原因在于每个 SM 上的一块片上 SRAM（on-chip SRAM）——它承载共享内存并缓存全局数据——使线程束（warp）能够复用彼此加载的数据 [30-32]。出于同样的原因，SM 上几乎每条内存指令都要竞争 LSU。而且，由于每次访问的延迟取决于其触及的地址，该单元也可充当侧信道（side channel）。事实上，其部分机制和参数已被利用：执行时间与一次加载所触及的缓存行（cache line）数量之间的线性关系，以及 L1 缓存（L1 cache）的命中/未命中时序（hit/miss timing），会泄露 AES 密钥 [2, 17]，共享内存存储体冲突也会泄露它们 [18]。这些时序信道（timing channels）足够严重，以至于已有防御措施（defenses）被提出 $\lbrack19,20,46\rbrack$。




Yet what is known about this unit is a set of isolated mechanisms and parameters. The latency of a single load has been measured, but without regard to the addresses it touches or to how they interact with the access width. The cost of a bank conflict is known only approximately, as about two extra cycles per additional way averaged over many shared loads [11, 15, 16, 18, 23, 42]. Huerta et al. measured when loads issue and how long a single load takes, without varying the addresses they touch [11]. As a result, given the addresses a load touches, prior work cannot tell how many cycles the LSU takes. In particular, the following questions remain open: (1) when a global load hits in the L1 cache, which of its cache lines cost extra cycles; (2) whether each additional way of bank conflict costs exactly two cycles for a shared load; (3) whether a global load pays the same for a bank conflict as a shared load; (4) whether, combining these factors, one can give the exact number of cycles a load takes; (5) how many loads the LSU serves at once; and (6) whether a warp can starve when it is full. Even a single mechanism or parameter has been enough for an attack [2, 17, 18]; thus, what remains undiscovered is likely to hide more.

> 
然而，关于该单元已知的内容只是一组孤立的机制和参数。单次加载的延迟已被测量，但没有考虑它访问的地址，也没有考虑这些地址如何与访问宽度 (access width) 相互作用。存储体冲突 (bank conflict) 的代价仅被近似地了解为：在许多共享内存加载 (shared load) 上平均而言，每增加一个路 (way) 约多出两个周期 [11, 15, 16, 18, 23, 42]。Huerta 等人测量了加载何时发射以及单次加载需要多长时间，但没有改变它们访问的地址 [11]。因此，给定一次加载所访问的地址，先前工作无法判断加载/存储单元 (LSU) 需要多少个周期。具体而言，以下问题仍未解决：(1) 当一次全局加载 (global load) 在 L1 缓存 (L1 cache) 中命中时，其中哪些缓存行 (cache line) 会产生额外周期；(2) 对于一次共享内存加载，存储体冲突每增加一个路 (way) 是否恰好耗费两个周期；(3) 全局加载因存储体冲突而付出的代价是否与共享内存加载相同；(4) 在结合这些因素后，能否给出一次加载所耗周期的精确数量；(5) LSU 一次能服务多少个加载；以及 (6) 当 LSU 满时，一个线程束 (warp) 是否可能发生饥饿 (starvation)。甚至单个机制或参数就足以支撑一次攻击 [2, 17, 18]；因此，尚未发现的部分很可能隐藏着更多东西。




In this paper, we answer these questions by reverse-engineering how the LSU serves loads and analyzing the security implications. The answers matter because the coverage of a defense can only be judged against the channels that are known; what the unit does beyond them is untested, not safe.

> 
在本文中，我们通过逆向工程分析加载/存储单元（load/store unit，LSU）如何服务加载（load）并分析其安全影响，来回答这些问题。这些答案很重要，因为防御（defense）的覆盖范围只能对照已知信道（channel）来评判；该单元在这些信道之外的行为未经测试，不能视为安全。




To answer them, we mainly design timing microbenchmarks in SASS, the assembly language of NVIDIA GPUs, that focus on the LSU. Timing a short SASS sequence with the SM's cycle counter is an established method $\lbrack16,40,48\rbrack$ , and it is how Huerta et al. measured the cycle at which each load issues [11]. However, prior work varied the instructions in the timed sequence, never the addresses that the lanes of a load touch. By assigning each lane of a load a chosen address and timing the load, we can infer what happens inside the LSU even though no instruction exposes it directly. We expose how many cycles each step takes, and thus where the cycles of a load go from its issue to its completion, together with the exact number of cycles a single load takes, for a shared load or a global load that hits in the L1 cache. If we also record when each load issues and completes, we obtain a timeline of a sequence of loads. From it we can read how many loads a unit serves at once.

> 
为了回答这些问题，我们主要在 SASS（NVIDIA GPU 的汇编语言）中设计聚焦于加载/存储单元（LSU）的时序微基准测试（timing microbenchmarks）。使用流式多处理器（SM）的周期计数器（cycle counter）对一段短 SASS 序列计时是一种已有方法 $\lbrack16,40,48\rbrack$，Huerta 等人正是用这种方法测量每个加载发射（issue）所处的周期 [11]。然而，先前工作改变的是计时序列中的指令，从未改变一个加载的各 lane 所访问的地址。通过为一个加载的每个 lane 分配选定地址并对该加载计时，我们可以推断 LSU 内部发生了什么，即使没有指令直接暴露这一点。我们揭示每个步骤需要多少周期，从而揭示一个加载从发射到完成期间周期花在哪里，并给出对于共享内存加载（shared load）或在 L1 缓存（L1 cache）中命中的全局加载（global load），单个加载所需的精确周期数。如果我们还记录每个加载何时发射和完成，就能得到一串加载的时间线。由此我们可以看出一个单元一次能服务多少个加载。




This work makes the following contributions:

> 
本工作做出了以下贡献：




- On the V100, A100, and H100, we reverse-engineer how the LSU serves loads. One key result is a cycle-accurate formula that predicts a load's latency from the addresses it touches, for shared loads on all three GPUs and for global loads that hit in the L1 cache on the A100 and H100: a base cost, plus a tag-lookup cost for global loads, plus a bank-access cost.

> 
在 V100、A100 和 H100 上，我们逆向分析了加载/存储单元 (LSU) 如何服务加载请求。一个关键结果是周期精确 (cycle-accurate) 公式：它根据加载请求所访问的地址预测其延迟 (latency)，适用于全部三种 GPU 上的共享内存加载 (shared load)，以及 A100 和 H100 上命中 L1 缓存 (L1 cache) 的全局加载 (global load)；该公式由基础开销 (base cost)、全局加载的标签查找 (tag lookup) 开销以及存储体访问 (bank access) 开销组成。




- We find that at most two instructions access the banks at the same time, whereas the four tag-lookup units serve only one instruction at a time for the whole SM.

> 
我们发现，同时最多有两条指令访问存储体（banks），而四个标签查找单元（tag-lookup units）在整个流式多处理器（SM）上一次仅服务一条指令。




- We find that within a sub-core, when the LSU pipeline is full, the loads of a warp of an earlier-launched block issue before those of a later one, so a warp that always keeps a load ready can starve a warp of a block launched after it.

> 
我们发现，在子核（sub-core）内，当加载/存储单元（LSU）流水线已满时，较早启动的线程块（block）中某个线程束（warp）的加载会先于较晚启动的线程块中线程束的加载发射；因此，一个始终保持加载就绪的线程束可能使在它之后启动的线程块中的线程束陷入饥饿（starvation）。




- Under NVIDIA's Multi-Process Service (MPS), which lets kernels of different processes run concurrently on the same GPU, we show one warp can use this starvation to degrade 11 NVIDIA library kernels (from cuBLAS, cuFFT, cuSPARSE, CUB, and Thrust) that share its SM, slowing a cuBLAS GEMM by up to $563 \times$ on the H100.

> 
- 在 NVIDIA 的多进程服务（Multi-Process Service, MPS）下——该服务允许不同进程的内核在同一 GPU 上并发运行——我们展示一个线程束（warp）可以利用这种饥饿（starvation）使共享其流式多处理器（SM）的 11 个 NVIDIA 库内核（kernel）（来自 cuBLAS、cuFFT、cuSPARSE、CUB 和 Thrust）性能下降，在 H100 上使一个 cuBLAS GEMM 最多变慢 $563 \times$。




- Also under MPS, we build a cross-process covert channel from contention for the bank-access channels and the tag-lookup units, with a rate that rises from $20.0\mathrm{Mb}/\mathrm{s}$ on the V100 to $44.0\mathrm{Mb}/\mathrm{s}$ on the $\mathrm{H}100$ .

> 
- 此外，在多进程服务（MPS）下，我们利用对存储体访问通道（bank-access channels）和标签查找单元（tag-lookup units）的争用构建了一个跨进程隐蔽信道（cross-process covert channel），其速率从 V100 上的 $20.0\mathrm{Mb}/\mathrm{s}$ 上升到 $\mathrm{H}100$ 上的 $44.0\mathrm{Mb}/\mathrm{s}$。




- We demonstrate the existence of two side channels in GPUs, timing the kernel directly as in prior work's main experiments $\lbrack2,17,18\rbrack$ , and recover a full AES-128 key from the cost of a tag lookup and of a global load's bank conflicts.

> 
- 我们证明了 GPU 中存在两种侧信道 (side channel)：像先前工作的主要实验 $\lbrack2,17,18\rbrack$ 那样直接对内核 (kernel) 计时，并从标签查找 (tag lookup) 的开销以及全局加载 (global load) 的存储体冲突 (bank conflict) 的开销中恢复完整的 AES-128 密钥。




## 2 Background

### 2.1 GPU Architecture

Fig. 1 shows the typical architecture of a modern NVIDIA GPU. The GPU consists of many streaming multiprocessors (SMs) that share an L2 cache. Each SM runs many threads at once and is divided into four sub-cores, each with its own warp scheduler, register file, and execution units [30]. Threads are grouped into warps of 32 under the single-instruction, multiple-thread (SIMT) model: the active threads of a warp execute the same instruction together, so one load instruction accesses up to 32 addresses, one per thread [30].

> 
图1展示了现代NVIDIA GPU的典型架构。GPU由许多共享L2缓存（L2 cache）的流式多处理器（streaming multiprocessors, SMs）组成。每个SM可同时运行许多线程，并分为四个子核（sub-cores），每个子核都有自己的线程束调度器（warp scheduler）、寄存器堆（register file）和执行单元（execution units）[30]。在单指令多线程（single-instruction, multiple-thread, SIMT）模型下，线程被分组为大小为32的线程束（warps）：一个线程束中的活跃线程（active threads）一起执行同一条指令，因此一条加载指令（load instruction）最多访问32个地址，每个线程对应一个地址[30]。




Memory instructions are executed by the load/store unit (LSU), which has two parts. The first is a local memory unit in each sub-core, in which, as Huerta et al. infer, the addresses are calculated [11]. The second, the shared memory unit in Fig. 1, is shared by the four sub-cores because it holds the SM's one on-chip SRAM. This SRAM holds both memory spaces a load can access: global memory is cached in the L1 data cache, and shared memory is used by the threads of a block to exchange data [30, 31]. In SASS, a load from global memory is the instruction LDG and a load from shared memory is LDS. The access itself therefore happens in this shared unit.

> 
内存指令由加载/存储单元（LSU）执行，该单元包含两部分。第一部分是每个子核（sub-core）中的本地内存单元（local memory unit）；正如 Huerta 等人所推断的，地址在该单元中计算 [11]。第二部分是图 1 中的共享内存单元（shared memory unit），它由四个子核共享，因为它容纳了流式多处理器（SM）唯一的片上 SRAM（on-chip SRAM）。这块 SRAM 容纳了一次加载（load）可访问的两个内存空间：全局内存（global memory）缓存在 L1 数据缓存（L1 data cache）中，而共享内存（shared memory）由线程块（block）中的线程（thread）用来交换数据 [30, 31]。在 SASS 中，从全局内存加载的指令是 LDG，从共享内存加载的指令是 LDS。因此，访问本身发生在这个共享单元中。




![Figure 1: Modern NVIDIA GPU architecture.](images/fig01.jpg)

Figure 1: Modern NVIDIA GPU architecture.

> 
图 1：现代 NVIDIA GPU 架构。




How the 32 addresses of a load spread over the banks of the SRAM decides how the load is served. The SRAM is divided into 32 banks, and consecutive 4-byte words fall into consecutive banks [33]. A bank conflict occurs when the threads of one load access different words in the same bank [1, 33]. The hardware then serializes these accesses, splitting the load into several passes [33], and the cost is set by the busiest bank [18]. We write $bf$ for the number of different words in the busiest bank; a load with $bf = n$ thus has an $n$ -way bank conflict. NVIDIA’s guides and prior work discuss bank conflicts only for shared memory [18, 33, 42], but global loads read the same SRAM, and Nsight Compute reports bank conflicts for them as well [35]. Before it reads the L1 cache, a global load must, in addition, determine whether its data are there: its addresses fall into up to 32 cache lines of 128 bytes, and it looks up the tag of each line to check whether the line is in the cache [36].

> 
一次加载的 32 个地址如何分布到 SRAM 的存储体 (bank) 上，决定了该加载如何被服务。SRAM 被划分为 32 个存储体，连续的 4 字节字落入连续的存储体 [33]。当一次加载的各线程访问同一存储体中的不同字时，就会发生存储体冲突 (bank conflict) [1, 33]。硬件随后将这些访问串行化，把该加载拆分为若干遍 [33]，其开销由最繁忙的存储体决定 [18]。我们用 $bf$ 表示最繁忙存储体中不同字的数量；因此，$bf = n$ 的一次加载具有 $n$ 路存储体冲突。NVIDIA 的指南和先前工作仅针对共享内存 (shared memory) 讨论存储体冲突 [18, 33, 42]，但全局加载 (global load) 读取同一 SRAM，Nsight Compute 也会报告它们的存储体冲突 [35]。在读取 L1 缓存 (L1 cache) 之前，全局加载还必须确定其数据是否在那里：其地址最多落入 32 个 128 字节的缓存行 (cache line)，并且它会查找每一行的标签 (tag)，以检查该行是否在缓存中 [36]。




### 2.2 Dependency Resolution with Control Bits

Each sub-core of a modern NVIDIA GPU can issue one instruction per cycle. In every cycle, its warp scheduler selects one eligible warp and issues that warp's next instruction in program order. One condition for a warp to be eligible is that the dependencies of its next instruction have been resolved, for example a read-after-write (RAW) dependency on a register that an earlier instruction writes

> 
现代 NVIDIA GPU 的每个子核 (sub-core) 每周期可发射一条指令。在每个周期，其线程束调度器 (warp scheduler) 选择一个符合条件的线程束 (warp)，并按程序顺序发射该线程束的下一条指令。一个线程束 (warp) 符合条件的一个条件是：其下一条指令的依赖关系已得到满足，例如对某条更早指令所写寄存器的写后读 (read-after-write, RAW) 依赖。




(Fig. 2), or a write-after-read (WAR) dependency on a register that an earlier instruction still has to read.

> 
（图 2），或对某个寄存器的写后读 (WAR) 依赖，而该寄存器仍需由更早的指令读取。




![Figure 2: Dependencies in two snippets. In both, the MOV instruction reads R1 (RAW), which (a) a fixed-latency FADD instruction or (b) a variable-latency LDG instruction writes.](images/fig02.jpg)

Figure 2: Dependencies in two snippets. In both, the MOV instruction reads R1 (RAW), which (a) a fixed-latency FADD instruction or (b) a variable-latency LDG instruction writes.

> 
图 2：两个代码片段 (snippets) 中的依赖 (dependencies)。在两者中，MOV 指令 (instruction) 读取 R1（RAW），而 R1 由 (a) 固定延迟 (fixed-latency) 的 FADD 指令或 (b) 可变延迟 (variable-latency) 的 LDG 指令写入。




Modern NVIDIA GPUs do not detect these dependencies with a hardware scoreboard that compares register names. Instead, the compiler analyzes the dependencies and encodes control bits into the binary encoding of each instruction $\lbrack5,11,15,16\rbrack$ . When an instruction is about to issue, and when it issues, the hardware does exactly what its control bits specify.

> 
现代 NVIDIA GPU 并不通过比较寄存器名称 (register names) 的硬件记分板 (hardware scoreboard) 来检测这些依赖关系 (dependencies)。相反，编译器 (compiler) 会分析依赖关系，并将控制位 (control bits) 编码到每条指令 (instruction) 的二进制编码 (binary encoding) 中 $\lbrack5,11,15,16\rbrack$。当一条指令即将发射 (issue)，以及当它发射时，硬件 (hardware) 完全执行其控制位所指定的操作。




If the earlier instruction has a fixed latency, like the FADD instruction in Fig. 2(a), the compiler encodes, in the binary encoding of this instruction, a value for the warp's stall counter (SC), long enough for the result to be ready. When the instruction issues, the SC is set to this value; it then decreases by one every cycle, and the warp becomes eligible again only when it reaches zero. An instruction that sets $\mathrm{SC} = 1$ thus allows the next instruction to issue in the next cycle.

> 
如果前一条指令具有固定延迟 (fixed latency)，如图 2(a) 中的 FADD 指令，则编译器会在该指令的二进制编码中为该线程束的停顿计数器 (stall counter, SC) 编码一个值，该值足够长，以使结果准备就绪。当该指令发射 (issue) 时，SC 被设置为该值；随后它每个周期减一，并且只有当它达到零时，该线程束才再次符合发射条件。因此，一条设置 $\mathrm{SC} = 1$ 的指令允许下一条指令在下一个周期发射。




If its latency varies, like that of the LDG instruction in Fig. 2(b), the compiler cannot know the latency at compile time, so no SC fits. The hardware therefore provides dependence counters (DCs), six per warp. An instruction $I$ can name one of them as its write DC and another as its read DC, when later instructions depend on its destination register or on its source registers, respectively. Either DC is incremented when $I$ issues and decremented, which we call released, when I has written its destination register (write DC) or has read its source registers (read DC). The compiler likewise encodes, in the control bits of each instruction that depends on $I$ , which DCs must be back to zero before it can issue. For example, the MOV instruction in Fig. 2(b) depends on the LDG instruction through R1 (RAW). The compiler therefore names a write DC for the LDG instruction, say DC1, and lets the MOV instruction wait on DC1, so it issues only after the loaded value is available.

> 
如果其延迟会变化，如图 2(b) 中 LDG 指令的延迟那样，编译器在编译时无法知道该延迟，因此没有 SC 适用。为此，硬件提供了依赖计数器 (dependence counter, DC)，每个线程束六个。一条指令 $I$ 可以将其中的一个命名为写依赖计数器 (write DC)，将另一个命名为读依赖计数器 (read DC)；当后续指令分别依赖于它的目标寄存器或源寄存器时使用。当 $I$ 发射时，任一 DC 都会递增；当 $I$ 已写入其目标寄存器（写 DC）或已读取其源寄存器（读 DC）时，DC 会递减，我们称之为释放。编译器同样会在依赖于 $I$ 的每条指令的控制位中编码：哪些 DC 必须回到零，该指令才能发射。例如，图 2(b) 中的 MOV 指令通过 R1（RAW）依赖于 LDG 指令。因此，编译器为 LDG 指令指定一个写 DC，比如 DC1，并让 MOV 指令等待 DC1，因此只有在加载值可用后它才会发射。




### 2.3 GPU Microarchitectural Security

As GPUs take on security-sensitive and multi-tenant workloads, their microarchitecture has become the target of a wide range of attacks. We review the three classes relevant to this work: performance degradation, covert channels, and side channels.

> 
随着 GPU 承担安全敏感和多租户工作负载，其微架构已成为各类攻击的目标。我们回顾与本文相关的三类攻击：性能退化（performance degradation）、隐蔽信道（covert channels）和侧信道（side channels）。




<!-- 此处省略可用于复现攻击的细节。 -->

<!-- 此处省略可用于复现攻击的细节。 -->

Side channels. A timing side channel arises when a program's running time depends on the secret it processes, so that an attacker who can obtain the timing, together with known or chosen inputs or the resulting ciphertext, can infer part or all of the secret. Such an attack normally needs three ingredients: (1) an implementation whose work depends on the secret; (2) a microarchitectural effect that turns that dependence into something observable; and (3) a method that measures the effect and analyzes it to recover the key.

> 
侧信道 (Side channels)。当程序的运行时间取决于其所处理的秘密时，就会出现时序侧信道 (timing side channel)，使得能够获取时序信息的攻击者，结合已知或选择输入或所得密文，可以推断出部分或全部秘密。此类攻击通常需要三个要素：(1) 其执行工作量取决于秘密的实现；(2) 将该依赖转化为可观测现象的微架构效应 (microarchitectural effect)；(3) 一种测量该效应并对其进行分析以恢复密钥的方法。




<!-- 此处省略可用于复现攻击的细节。 -->

## 3 Methodology

<!-- 此处省略可用于复现攻击的细节。 -->
![Figure 4: Latency of a single 4-byte load as its bank conflict grows on (a) the A100, (b) the V100, and (c) the H100.](images/fig03.jpg)

Figure 4: Latency of a single 4-byte load as its bank conflict grows on (a) the A100, (b) the V100, and (c) the H100.

> 
图 4：在 (a) A100、(b) V100 和 (c) H100 上，单次 4 字节加载 (single 4-byte load) 的延迟 (latency) 随其存储体冲突 (bank conflict) 增大而变化。




<!-- 此处省略可用于复现攻击的细节。 -->

## 4 How the LSU Serves Loads

In this section, we reverse-engineer how the LSUs of modern NVIDIA GPUs serve loads, using the methodology described in §3. We start with the cost of a bank conflict (§4.1), which is at the heart of every experiment presented next. We then show how the GPU looks up the tags of a load (§4.2) and what this lookup costs (§4.3). From these costs, we derive how many cycles a load instruction takes in total (§4.4). These are the costs of one load; we next measure how many loads the banks (§4.5) and the tag-lookup units (§4.6) serve at once. Finally, we fill the LSU pipeline and ask which load issues when it is full, which decides whether a warp can starve (§4.7).

> 
在本节中，我们使用 §3 所述的方法，逆向分析现代 NVIDIA GPU 的加载/存储单元（LSU）如何服务加载。我们首先讨论存储体冲突（bank conflict）的开销（§4.1），这是接下来每个实验的核心。然后，我们展示 GPU 如何查找一个加载的标签（tag）（§4.2），以及这种查找的开销是多少（§4.3）。根据这些开销，我们推导出一条加载指令总共需要多少个周期（§4.4）。这些是一次加载的开销；接下来我们测量存储体（bank）（§4.5）和标签查找单元（tag-lookup units）（§4.6）一次能同时服务多少个加载。最后，我们填满 LSU 流水线，并考察流水线满时哪条加载会发射，这决定了线程束（warp）是否可能发生饥饿（starvation）（§4.7）。




### 4.1 The Cost of Accessing the Banks

Almost every memory instruction of the SM accesses the banks (§2.1). Prior work estimated about two cycles per additional way of bank conflict for shared loads only, on GPUs up to the A100 [18, 42]; whether global loads pay it too has not been measured. We study how the LSU resolves a conflict, whether each additional way of bank conflict costs exactly two cycles for a shared load, whether global loads pay the same, and whether the cost is the same on the V100, the A100, and the H100.

> 
流式多处理器（SM）的几乎每条内存指令都会访问存储体（bank）（§2.1）。先前工作在最高到 A100 的 GPU 上仅针对共享内存加载（shared load）估计，每增加一路存储体冲突（bank conflict）约需两个周期 [18, 42]；全局加载（global load）是否也需付出这一代价尚未被测量。我们研究加载/存储单元（LSU）如何解决冲突、对于共享内存加载每增加一路存储体冲突是否恰好花费两个周期、全局加载是否付出相同代价，以及在 V100、A100 和 H100 上该代价是否相同。




We use the snippet of Fig. 3(a) once with an LDS instruction and once with an LDG instruction, raise $bf$ from 1 to 32, and run it on the three GPUs (Fig. 4). On the A100 and the H100, both latencies grow by exactly two cycles per additional way of bank conflict,

> 
我们分别使用一次 LDS 指令和一次 LDG 指令运行图 3(a) 的代码片段，将 $bf$ 从 1 提高到 32，并在三块 GPU 上运行（图 4）。在 A100 和 H100 上，每增加一路存储体冲突（bank conflict），两种延迟都恰好增加两个周期，




<!-- 此处省略可用于复现攻击的细节。 -->

with identical readings on the two GPUs. However, on the V100 the same LDG instruction grows only up to $bf = 4$ and then stays near 60 cycles, whereas the LDS instruction still pays two cycles per additional way of bank conflict.

> 
在两块 GPU 上具有相同的读数。然而，在 V100 上，同一条 LDG 指令仅增长到 $bf = 4$，随后保持在约 60 个周期附近，而 LDS 指令在每增加一路存储体冲突 (bank conflict) 时仍要付出两个周期的代价。




Finding 1. One bank access takes exactly two cycles, except for global loads on the V100. Since a bank conflict is resolved by serialization and its cost is set by the busiest bank, a conflict of $bf$ ways adds an extra $2(bf - 1)$ cycles.

> 
发现 1。一次存储体访问 (bank access) 恰好需要两个周期，但 V100 上的全局加载 (global load) 除外。由于存储体冲突 (bank conflict) 通过串行化解决，且其代价由最繁忙的存储体决定，因此 $bf$ 路冲突会增加额外的 $2(bf - 1)$ 个周期。




### 4.2 Four Tag-Lookup Units Selected by an Address Hash

Before a global load can read the banks, the L1 cache must look up the tag of every cache line the load touches to determine whether the data it wants is in the L1 cache. NVIDIA states that this tag stage resolves at most four distinct lines per cycle [36]. If any four lines could be looked up together, a load would cost one cycle per four distinct lines, and the cost would depend only on how many lines it touches. The statement does not say so, and NVIDIA's patents suggest otherwise. A 2019 patent describes an L1 cache that splits the tag lookup over several tag banks, four in its example, so that a request can look up in one cycle only lines that fall in different tag banks [21].

> 
在全局加载（global load）能够读取存储体（bank）之前，L1 缓存（L1 cache）必须查找该加载所触及的每个缓存行（cache line）的标签（tag），以确定其所需数据是否位于 L1 缓存中。NVIDIA 指出，该标签阶段（tag stage）每周期最多解析四个不同缓存行 [36]。如果可以一起查找任意四个缓存行，那么一次加载将花费每四个不同缓存行一个周期的代价，并且该代价将仅取决于它触及多少个缓存行。该陈述并未如此说明，而 NVIDIA 的专利暗示情况并非如此。一项 2019 年的专利描述了一种 L1 缓存，其将标签查找（tag lookup）拆分到多个标签存储体（tag bank）上（其示例中为四个），使得一个请求在一个周期内只能查找落在不同标签存储体中的缓存行 [21]。




An earlier patent, filed in 2012, the year of NVIDIA's Kepler GPUs, describes the tag unit of the texture pipeline, which on Kepler also served read-only global loads through a texture cache that sat beside the L1 cache and the shared memory [29]. However, since the V100, the L1 cache and the shared memory are one on-chip SRAM that also serves the texture pipeline [30]. That patent spreads cache lines over four tag memories and picks a memory from two bits: the XOR of all even-indexed address bits and the XOR of all odd-indexed address bits [10]. Whether the A100 assigns lines to tag-lookup units this way, and what a conflict costs, has not been measured.

> 
一项更早的专利于 2012 年提交，即 NVIDIA 的 Kepler GPU 推出之年，描述了纹理流水线 (texture pipeline) 的标签单元 (tag unit)；在 Kepler 上，该单元还通过位于 L1 缓存 (L1 cache) 和共享内存 (shared memory) 旁的纹理缓存 (texture cache) 服务于只读全局加载 (read-only global loads) [29]。然而，自 V100 起，L1 缓存 (L1 cache) 和共享内存 (shared memory) 是同一块片上 SRAM (on-chip SRAM)，它也服务于纹理流水线 (texture pipeline) [30]。该专利将缓存行 (cache lines) 分布到四个标签存储器 (tag memories) 上，并依据两位选择一个存储器：所有偶数索引地址位 (address bits) 的异或 (XOR)，以及所有奇数索引地址位 (address bits) 的异或 (XOR) [10]。A100 是否以这种方式将缓存行分配给标签查找单元 (tag-lookup units)，以及一次冲突 (conflict) 的代价如何，尚未得到测量。




<!-- 此处省略可用于复现攻击的细节。 -->

Our tests only show which lines share a tag-lookup unit, not which unit it is. They therefore cannot tell whether the hardware computes $t_0$ and $t_1$ , or replaces one of them with $t_0 \oplus t_1$ . Such a replacement only renames the four tag units: lines that share a unit before it still share one after it. Since the cost depends only on which lines share a unit, the choice changes no prediction.

> 
我们的测试只表明哪些缓存行共享一个标签查找单元 (tag-lookup unit)，而不表明它是哪一个单元。因此，这些测试无法判断硬件是计算 $t_0$ 和 $t_1$，还是用 $t_0 \oplus t_1$ 替换其中一个。这种替换只是重命名四个标签单元：替换前共享一个单元的缓存行，替换后仍然共享一个单元。由于代价只取决于哪些缓存行共享一个单元，这一选择不会改变任何预测。




Finding 2. When the L1 cache looks up the tags of a load, each distinct cache line goes to one of four tag-lookup units chosen by two XORs of its address bits.

> 
发现 2。当 L1 缓存 (L1 cache) 查找某个加载 (load) 的标签 (tag) 时，每条不同的缓存行 (cache line) 都会进入四个标签查找单元 (tag-lookup unit) 之一，具体单元由对该缓存行地址位进行两次异或 (XOR) 运算确定。




### 4.3 The Cost of the Tag Lookup

<!-- 此处省略可用于复现攻击的细节。 -->

Table 1: Base: the latency of a load whose 32 lanes read consecutive addresses, in cycles. Global loads on the V100 are not covered.

> 
表 1：基准 (Base)：32 个通道 (lane) 读取连续地址的加载 (load) 的延迟 (latency)，以周期计。V100 上的全局加载 (global loads) 未涵盖。




<table><tr><td></td><td colspan="3">global</td><td colspan="3">shared</td></tr><tr><td>GPU</td><td>4B</td><td>8B</td><td>16B</td><td>4B</td><td>8B</td><td>16B</td></tr><tr><td>A100</td><td>32</td><td>36</td><td>44</td><td>24</td><td>28</td><td>36</td></tr><tr><td>H100</td><td>32</td><td>35</td><td>41</td><td>24</td><td>27</td><td>33</td></tr><tr><td>V100</td><td>-</td><td>-</td><td>-</td><td>20</td><td>25</td><td>33</td></tr></table>

<!-- 此处省略可用于复现攻击的细节。 -->

Finding 3. Each tag-lookup unit resolves one line per cycle, so the tag-lookup cost of a load is the number of its lines that fall into the busiest unit.

> 
发现 3。每个标签查找单元 (tag-lookup unit) 每周期解析一条缓存行 (cache line)，因此一次加载 (load) 的标签查找 (tag-lookup) 开销是其落入最繁忙单元的缓存行数。




### 4.4 The Latency of a Load

The previous sections gave the two costs that depend on the addresses of a load. In this section, we therefore explore the full latency of a load instruction. Every experiment uses the snippet of Fig. 3(a) and varies one or more of the memory space, the access width, and the address layout.

> 
前面几节给出了取决于加载 (load) 地址的两项开销。因此，在本节中，我们探究加载指令 (load instruction) 的完整延迟 (latency)。每个实验都使用图 3(a) 中的代码片段，并改变内存空间 (memory space)、访问宽度 (access width) 和地址布局 (address layout) 中的一个或多个。




The experiments of $\text{ § }4.1$ show that on all three generations, the latency of a 4-byte shared load is latency $=$ base $+ 2(bf - 1)$ , where the base is the latency of the same load when its 32 lanes read consecutive addresses (Table 1), and the -1 accounts for the one bank access that the base already includes.

> 
$\text{ § }4.1$ 的实验表明，在三代产品上，4 字节共享内存加载 (shared load) 的延迟 (latency) 均为 latency $=$ base $+ 2(bf - 1)$，其中 base 是同一加载在其 32 个线程 (lane) 读取连续地址时的延迟（表 1），而减 1 对应 base 中已经包含的一次存储体访问 (bank access)。




<!-- 此处省略可用于复现攻击的细节。 -->

$$
\text{ latency } = \text{ base } + (T - 1) + 2(bf - 1)\tag{1}
$$

> 
$$
\text{ latency } = \text{ base } + (T - 1) + 2(bf - 1)\tag{1}
$$




<!-- 此处省略可用于复现攻击的细节。 -->

An NVIDIA engineer states that the hardware splits a 16-byte shared store into four groups of eight consecutive lanes and serves them one group at a time [37]. To check this for loads, we give an 8-byte load on the A100 a 16-way conflict among lanes 0-15 and another among lanes 16-31, in different banks. In this experiment, the two conflicts cost 60 extra cycles, the sum of their separate costs, whereas in a 4-byte load, the same two conflicts cost only 30 extra cycles in total. This means that the LSU splits an 8-byte load into two groups of lanes, lanes 0-15 and lanes 16-31, and serves them one after the other. When we vary the conflict of each group, separately and together, up to 16 ways per group for 8-byte loads and up to 8 ways per group for 16-byte loads, in both memory spaces, the cost is always the sum over the groups, $2\mathop{\sum}\limits_q\left( bf_q - 1\right)$ cycles. For global loads, we also put 1 to 32 distinct lines into one tag-lookup unit in each of these settings: the conflict cost stays the same sum, and the latency grows by one cycle per line, as for a 4-byte load (§4.3).

> 
一名 NVIDIA 工程师指出，硬件会将 16 字节共享内存存储 (shared store) 拆分为四组、每组八个连续线程道 (lane)，并一次服务一组 [37]。为了在加载 (load) 上验证这一点，我们让 A100 上的一个 8 字节加载在线程道 0-15 之间产生一个 16 路冲突 (16-way conflict)，并在线程道 16-31 之间产生另一个 16 路冲突，二者位于不同存储体 (bank)。在该实验中，这两个冲突产生 60 个额外周期 (cycle)，等于它们各自代价之和；而在 4 字节加载中，同样的两个冲突总共只产生 30 个额外周期。这意味着加载/存储单元（LSU）会将一个 8 字节加载拆分成两个线程道组，即线程道 0-15 和线程道 16-31，并依次服务它们。当我们分别及同时改变每组冲突时，对于 8 字节加载每组最多 16 路、对于 16 字节加载每组最多 8 路，在两种内存空间 (memory space) 中，代价始终为各组之和，即 $2\mathop{\sum}\limits_q\left( bf_q - 1\right)$ 个周期。对于全局加载 (global load)，我们还在上述每种设置中将 1 到 32 条不同缓存行 (cache line) 放入一个标签查找单元 (tag-lookup unit)：冲突代价保持为相同的总和，且延迟 (latency) 每行增加一个周期，与 4 字节加载相同（§4.3）。




![Figure 8: Release $(\bullet)$ and issue $(\circ)$ times of saturated sequences of 4-byte loads with 32-way bank conflicts on the H100. Each shaded or white band is one period of 64 cycles. (a) A single warp issues and releases one load per period with a pure global or pure shared sequence, and two with a mixed sequence. (b) With two to four warps on different sub-cores, the SM issues and releases two loads per period with every sequence.](images/fig04.jpg)

Figure 8: Release $(\bullet)$ and issue $(\circ)$ times of saturated sequences of 4-byte loads with 32-way bank conflicts on the H100. Each shaded or white band is one period of 64 cycles. (a) A single warp issues and releases one load per period with a pure global or pure shared sequence, and two with a mixed sequence. (b) With two to four warps on different sub-cores, the SM issues and releases two loads per period with every sequence.

> 
图 8：在 H100 上具有 32 路存储体冲突 (bank conflicts) 的 4 字节加载饱和序列的释放 $(\bullet)$ 和发射 $(\circ)$ 时刻。每个阴影或白色条带为一个 64 周期的时段。(a) 在纯全局加载序列或纯共享内存加载序列下，单个线程束 (warp) 每个周期发射并释放一次加载；在混合序列下则发射并释放两次。(b) 当两个到四个线程束 (warp) 位于不同子核 (sub-core) 上时，无论采用哪种序列，流式多处理器 (SM) 每个周期都发射并释放两次加载。




Finding 4. The latency of a global load that hits in the L1 cache is the sum of a base, its tag-lookup cost, and its bank-access cost. The latency of a shared load is the sum of a base and its bank-access cost. The base is the latency of the same load with consecutive addresses.

> 
发现 4。命中 L1 缓存 (L1 cache) 的全局加载 (global load) 的延迟 (latency) 是基础延迟 (base)、其标签查找开销 (tag-lookup cost) 与存储体访问开销 (bank-access cost) 之和。共享内存加载 (shared load) 的延迟是基础延迟与其存储体访问开销之和。基础延迟是同一加载在连续地址下的延迟。




### 4.5 Two Concurrent Access Channels

§4.1 showed that one bank access takes two cycles. This latency limits throughput most when the banks serve one load at a time. In that case, an SM could complete just one access every two cycles. We therefore study whether the banks can serve several loads at once, and if so, which ones.

> 
§4.1 表明，一次存储体访问 (bank access) 需要两个周期 (cycle)。当存储体 (bank) 一次只服务一个加载 (load) 时，这种延迟 (latency) 对吞吐量 (throughput) 的限制最大。在这种情况下，一个流式多处理器 (SM) 每两个周期只能完成一次访问 (access)。因此，我们研究存储体能否同时服务多个加载，以及如果可以，是哪些加载。




<!-- 此处省略可用于复现攻击的细节。 -->

In most cases, two loads issue and two release per period, and this count is the same in every period from the moment the buffer fills until the sequence of loads ends. The only exception is a single warp that sends all its loads to one memory space: it issues and releases only one load per period (Fig. 8(a), global and shared rows). No row shows more than two. A third or fourth warp changes nothing: the SM still releases two loads per period for $W = 2,3$ , and 4 (Fig. 8(b)).

> 
在大多数情况下，每个周期会发射两个加载 (load) 并释放两个加载，并且从缓冲区 (buffer) 填满的时刻起直到加载序列结束，该计数在每个周期都相同。唯一的例外是一个线程束 (warp) 将其所有加载都发送到同一个内存空间 (memory space)：它每个周期只发射并释放一个加载 (load)（图 8(a)，全局 (global) 和共享内存 (shared memory) 行）。没有任何一行显示超过两个。第三个或第四个线程束 (warp) 不会带来任何改变：对于 $W = 2,3$，以及 4，SM 仍然每个周期释放两个加载 (load)（图 8(b)）。




Since each load occupies the banks for a whole period, two releases per period mean two loads served at once. The SM thus serves at most two loads at a time, even though all of them use the same bank. Since one bank access takes two cycles (§4.1), each of the two services completes one access every two cycles, and the SM performs one bank access per cycle in total. We call these two services the concurrent access channels. Each channel can carry either global or shared loads. Two warps use both channels when all loads are global, and also when all loads are shared (Fig. 8(b)). For a single warp, however, the second channel is free, yet its loads to one memory space are served one at a time; the same warp fills both channels once it alternates global and shared loads (Fig. 8(a), mixed row).

> 
由于每个加载 (load) 在整个周期内都占用存储体 (bank)，因此每周期两次释放意味着可同时服务两个加载。于是，SM 一次最多服务两个加载，尽管它们都使用同一存储体。由于一次存储体访问需要两个周期（§4.1），这两个服务各自每两个周期完成一次访问，因此 SM 总共每周期执行一次存储体访问。我们将这两个服务称为并发访问通道 (concurrent access channels)。每个通道可承载全局加载 (global load) 或共享内存加载 (shared load)。当所有加载均为全局加载时，两个线程束 (warp) 使用两个通道；当所有加载均为共享内存加载时也是如此（图 8(b)）。然而，对于单个线程束，第二个通道空闲，但其发往同一内存空间的加载一次只服务一个；一旦同一线程束交替进行全局加载和共享内存加载，它就会占满两个通道（图 8(a) 混合行）。




Finding 5. An SM has two concurrent access channels, but two loads are served at the same time only if they come from different warps or access different memory spaces. The two loads need not use different banks. Each channel completes one bank access every two cycles, so the SM performs at most one bank access per cycle.

> 
发现 5。一个 SM 有两个并发访问通道 (concurrent access channel)，但仅当两个加载 (load) 来自不同线程束 (warp) 或访问不同内存空间 (memory space) 时，才会同时得到服务。这两个加载不必使用不同的存储体 (bank)。每个通道每两周期完成一次存储体访问 (bank access)，因此 SM 每周期至多执行一次存储体访问。




### 4.6 One Load at a Time in the Tag-Lookup Units

<!-- 此处省略可用于复现攻击的细节。 -->

Finding 6. The tag-lookup units serve one load at a time for the whole SM.

> 
发现 6. 标签查找 (tag lookup) 单元对整个流式多处理器（SM）一次只服务一个加载 (load)。




### 4.7 When a Warp Starves

<!-- 此处省略可用于复现攻击的细节。 -->

## 5 Implications

In this section, we explore how the LSU components studied above slow a colocated workload (§5.1); form a covert channel across processes (§5.2); and expose timing side channels from which we recover a full AES-128 key (§5.3).

> 
在本节中，我们探讨上文研究的加载/存储单元（LSU）各组件如何拖慢共置工作负载（colocated workload）（§5.1）、如何形成跨进程隐蔽信道（covert channel）（§5.2），以及如何暴露时序侧信道（timing side channel），并从中恢复完整的 AES-128 密钥（§5.3）。




### 5.1 Performance Degradation through Contention

<!-- 此处省略可用于复现攻击的细节。 -->

### 5.2 A Cross-Process Covert Channel

<!-- 此处省略可用于复现攻击的细节。 -->

Implication 2. Both the concurrent bank-access channels and the L1 tag lookup are exploitable cross-process covert channels, and the tag-lookup channel is the stronger.

> 
推论 2。并发存储体访问通道 (concurrent bank-access channels) 与 L1 标签查找 (L1 tag lookup) 都是可被利用的跨进程隐蔽信道 (cross-process covert channels)，且标签查找通道 (tag-lookup channel) 更强。




<!-- 此处省略可用于复现攻击的细节。 -->

Implication 3. The usable covert bandwidth of the load path grows with each GPU generation (H100 > A100 > V100), driven by both more co-located SMs (132, 108 and 80) and a smaller slot each SM can tolerate.

> 
推论 3. 加载路径的可用隐蔽带宽 (covert bandwidth) 随每一代 GPU 而增长（H100 > A100 > V100），其驱动因素既包括更多共置的流式多处理器（SM）（132、108 和 80），也包括每个 SM 所能容忍的更小槽位 (slot)。




### 5.3 Recovering an AES Key through Timing

<!-- 此处省略可用于复现攻击的细节。 -->

Implication 4. Bank-conflict leakage is not specific to shared memory; it is also present on the global-load path.

> 
启示 4：存储体冲突泄漏 (bank-conflict leakage) 并非共享内存 (shared memory) 所特有；它在全局加载路径 (global-load path) 上也存在。




Implication 5. The L1 tag-lookup units are an independent timing channel.

> 
启示 5：L1 标签查找单元 (tag-lookup unit) 构成一个独立的时序信道 (timing channel)。




## 6 Conclusion

In this paper, we reverse-engineered how the LSU serves loads across the V100, A100, and H100. We derived cycle-accurate latency formulas for shared loads and, on the A100 and H100, global L1 hits, separating address-dependent bank and tag costs. We also found that LSU saturation can nearly starve later-launched blocks. These findings enabled full AES-128 key recovery through two global-load timing channels and cross-process covert communication under MPS, while one warp slowed cuBLAS GEMM by up to $563 \times$ on the H100.

> 
在本文中，我们逆向分析了加载/存储单元（LSU）在 V100、A100 和 H100 上如何服务加载请求。我们推导了共享内存加载（shared loads）的周期精确（cycle-accurate）延迟公式，并在 A100 和 H100 上推导了全局 L1 命中（global L1 hits）的周期精确延迟公式，同时分离了与地址相关的存储体（bank）开销和标签（tag）开销。我们还发现，LSU 饱和会使后启动的线程块（block）几乎陷入饥饿（starvation）。这些发现使得通过两个全局加载时序信道实现完整的 AES-128 密钥恢复、在多进程服务（MPS）下实现跨进程隐蔽通信（covert communication）成为可能，同时单个线程束（warp）在 H100 上使 cuBLAS GEMM 最多减慢 $563 \times$。




## References

[1] Tor M. Aamodt, Wilson Wai Lun Fung, and Timothy G. Rogers. 2018. General-Purpose Graphics Processor Architectures. Morgan & Claypool.

> 
[1] Tor M. Aamodt、Wilson Wai Lun Fung 和 Timothy G. Rogers. 2018. 通用图形处理器体系结构 (General-Purpose Graphics Processor Architectures). Morgan & Claypool.




[2] Jaeguk Ahn, Cheolgyu Jin, Jiho Kim, Minsoo Rhu, Yunsi Fei, David Kaeli, and John Kim. 2021. Trident: A Hybrid Correlation-Collision GPU Cache Timing Attack for AES Key Recovery. In Proc. IEEE Int. Symp. High Performance Computer Architecture (HPCA).

> 
[2] Jaeguk Ahn, Cheolgyu Jin, Jiho Kim, Minsoo Rhu, Yunsi Fei, David Kaeli, 和 John Kim. 2021. Trident：一种用于 AES 密钥恢复的混合相关-碰撞 GPU 缓存时序攻击 (Trident: A Hybrid Correlation-Collision GPU Cache Timing Attack for AES Key Recovery). 见 IEEE 国际高性能计算机体系结构研讨会（HPCA）论文集.




[3] Jaeguk Ahn, Jiho Kim, Hans Kasan, Leila Delshadtehrani, Wonjun Song, Ajay Joshi, and John Kim. 2021. Network-on-Chip Microarchitecture-based Covert Channel in GPUs. In Proc. IEEE/ACM Int. Symp. Microarchitecture (MICRO).

> 
[3] Jaeguk Ahn、Jiho Kim、Hans Kasan、Leila Delshadtehrani、Wonjun Song、Ajay Joshi 和 John Kim。2021。GPU 中基于片上网络（Network-on-Chip）微架构的隐蔽信道（covert channel）。载于 IEEE/ACM 国际微架构研讨会（International Symposium on Microarchitecture, MICRO）论文集。




[4] Michael Bechtel and Heechul Yun. 2022. Denial-of-Service Attacks on Shared Resources in Intel's Integrated CPU-GPU Platforms. In Proc. IEEE Int. Symp. Real-Time Distributed Computing (ISORC). 1-10. doi:10.1109/ISORC52572.2022.9812711

> 
[4] Michael Bechtel 和 Heechul Yun. 2022. Intel 集成 CPU-GPU 平台 (Integrated CPU-GPU Platforms) 中共享资源 (Shared Resources) 的拒绝服务 (Denial-of-Service) 攻击. 载于 IEEE 实时分布式计算国际研讨会 (ISORC) 论文集. 1-10. doi:10.1109/ISORC52572.2022.9812711




[5] cloudcores. 2021. CuAssembler: An Unofficial CUDA Assembler. https://github.com/cloudcores/CuAssembler.

> 
[5] cloudcores. 2021. CuAssembler：非官方 CUDA 汇编器 (An Unofficial CUDA Assembler). https://github.com/cloudcores/CuAssembler.




[6] Ismet Dagli, James Crea, Soner Seckiner, Yuanchao Xu, Selçuk Köse, and Mehmet E. Belviranli. 2025. MC3: Memory Contention-based Covert Channel Communication on Shared DRAM System-on-Chips. In Proc. Design, Automation & Test in Europe (DATE).

> 
[6] Ismet Dagli, James Crea, Soner Seckiner, Yuanchao Xu, Selçuk Köse, and Mehmet E. Belviranli. 2025. MC3：共享 DRAM 片上系统上基于内存争用的隐蔽信道通信 (MC3: Memory Contention-based Covert Channel Communication on Shared DRAM System-on-Chips). In Proc. Design, Automation & Test in Europe (DATE).




[7] Tri Dao. 2024. FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning. In Proc. Int. Conf. Learning Representations (ICLR).

> 
[7] Tri Dao. 2024. FlashAttention-2：通过更好的并行性与工作划分实现更快的注意力 (FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning). 载于国际学习表征会议（ICLR）论文集 (Proc. Int. Conf. Learning Representations).




[8] Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, and Christopher Ré. 2022. FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness. In Advances in Neural Information Processing Systems (NeurIPS).

> 
[8] Tri Dao、Daniel Y. Fu、Stefano Ermon、Atri Rudra 和 Christopher Ré. 2022. FlashAttention：具有 IO 感知的快速且内存高效的精确注意力（FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness）。载于《神经信息处理系统进展》（Advances in Neural Information Processing Systems, NeurIPS）。




[9] Sankha Baran Dutta, Hoda Naghibijouybari, Arjun Gupta, Nael Abu-Ghazaleh, Andres Marquez, and Kevin Barker. 2023. Spy in the GPU-box: Covert and Side Channel Attacks on Multi-GPU Systems. In Proc. Int. Symp. Computer Architecture (ISCA).

> 
[9] Sankha Baran Dutta, Hoda Naghibijouybari, Arjun Gupta, Nael Abu-Ghazaleh, Andres Marquez, and Kevin Barker. 2023. GPU 盒中的间谍：多 GPU（Multi-GPU）系统上的隐蔽信道（covert channel）与侧信道（side channel）攻击. 载于国际计算机体系结构研讨会（ISCA）论文集.




[10] Brian Fahs, Eric T. Anderson, Nick Barrow-Williams, Shirish Gadre, Joel James McCormack, Bryon S. Nordquist, Nirmal Raj Saxena, and Lacky V. Shah. 2016. Technique for accessing content-addressable memory. U.S. Patent 9,348,762 B2, NVIDIA Corporation. Filed Dec. 19, 2012; granted May 24, 2016.

> 
[10] Brian Fahs, Eric T. Anderson, Nick Barrow-Williams, Shirish Gadre, Joel James McCormack, Bryon S. Nordquist, Nirmal Raj Saxena, 和 Lacky V. Shah. 2016. 用于访问内容可寻址存储器 (content-addressable memory) 的技术. 美国专利 9,348,762 B2, NVIDIA Corporation. 申请日期：2012年12月19日；授权日期：2016年5月24日.




[11] Rodrigo Huerta, Mojtaba Abaie Shoushtary, José-Lorenzo Cruz, and Antonio González. 2025. Dissecting and Modeling the Architecture of Modern GPU Cores. In Proceedings of the 58th IEEE/ACM International Symposium on Microarchitecture (MICRO).

> 
[11] Rodrigo Huerta、Mojtaba Abaie Shoushtary、José-Lorenzo Cruz 和 Antonio González。2025。剖析并建模现代 GPU 核心的架构。载于第 58 届 IEEE/ACM 国际微架构研讨会 (MICRO) 论文集。




[12] Gorka Irazoqui, Thomas Eisenbarth, and Berk Sunar. 2015. Systematic Reverse Engineering of Cache Slice Selection in Intel Processors. In Proceedings of the Euromicro Conference on Digital System Design (DSD).

> 
[12] Gorka Irazoqui、Thomas Eisenbarth 和 Berk Sunar。2015。英特尔处理器中缓存切片选择（cache slice selection）的系统性逆向工程（reverse engineering）。载于 Euromicro 数字系统设计会议（DSD）论文集。




[13] Keisuke Iwai, Takakazu Kurokawa, and Naoki Nishikawa. 2010. AES Encryption Implementation on CUDA GPU and Its Analysis. In Proc. Int. Conf. Networking and Computing (ICNC). 209-214. doi:10.1109/IC-NC.2010.49

> 
[13] Keisuke Iwai、Takakazu Kurokawa 和 Naoki Nishikawa。2010。基于 CUDA GPU 的 AES 加密实现及其分析 (AES Encryption Implementation on CUDA GPU and Its Analysis)。载于 Proc. Int. Conf. Networking and Computing (ICNC)。209-214。doi:10.1109/IC-NC.2010.49




[14] Saksham Jain, Iljoo Baek, Shige Wang, and Ragunathan Rajkumar. 2019. Fractional GPUs: Software-Based Compute and Memory Bandwidth Reservation for GPUs. In Proceedings of the IEEE Real-Time and Embedded Technology and Applications Symposium (RTAS).

> 
[14] Saksham Jain、Iljoo Baek、Shige Wang 和 Ragunathan Rajkumar。2019。分数 GPU（Fractional GPUs）：面向 GPU 的基于软件的计算与内存带宽预留（Software-Based Compute and Memory Bandwidth Reservation for GPUs）。载于 IEEE 实时与嵌入式技术与应用研讨会（RTAS）论文集。




[15] Zhe Jia, Marco Maggioni, Jeffrey Smith, and Daniele P. Scarpazza. 2019. Dissecting the NVidia Turing T4 GPU via Microbenchmarking. arXiv:1903.07486.

> 
[15] Zhe Jia、Marco Maggioni、Jeffrey Smith 和 Daniele P. Scarpazza. 2019. 通过微基准测试 (Microbenchmarking) 剖析 NVidia Turing T4 GPU。arXiv:1903.07486。




[16] Zhe Jia, Marco Maggioni, Benjamin Staiger, and Daniele P. Scarpazza. 2018. Dissecting the NVIDIA Volta GPU Architecture via Microbenchmarking. arXiv:1804.06826.

> 
[16] Zhe Jia、Marco Maggioni、Benjamin Staiger 和 Daniele P. Scarpazza。2018。通过微基准测试剖析 NVIDIA Volta GPU 架构。arXiv:1804.06826。




[17] Zhen Hang Jiang, Yunsi Fei, and David Kaeli. 2016. A Complete Key Recovery Timing Attack on a GPU. In Proc. IEEE Int. Symp. High Performance Computer Architecture (HPCA).

> 
[17] Zhen Hang Jiang、Yunsi Fei 和 David Kaeli。2016。一种针对 GPU 的完整密钥恢复时序攻击 (A Complete Key Recovery Timing Attack on a GPU)。载于 IEEE 高性能计算机体系结构国际研讨会 (HPCA) 论文集。




[18] Zhen Hang Jiang, Yunsi Fei, and David Kaeli. 2019. Exploiting Bank Conflict-based Side-channel Timing Leakage of GPUs. ACM Transactions on Architecture and Code Optimization 16, 4, Article 42 (2019).

> 
[18] Zhen Hang Jiang、Yunsi Fei 和 David Kaeli。2019。利用基于存储体冲突 (bank conflict) 的 GPU 侧信道 (side-channel) 时序泄漏 (timing leakage)。ACM Transactions on Architecture and Code Optimization 16, 4, 第 42 篇文章 (2019)。




[19] Gurunath Kadam, Danfeng Zhang, and Adwait Jog. 2018. RCoal: Mitigating GPU Timing Attack via Subwarp-based Randomized Coalescing Techniques. In Proc. IEEE Int. Symp. High Performance Computer Architecture (HPCA).

> 
[19] Gurunath Kadam、Danfeng Zhang 和 Adwait Jog. 2018. RCoal：通过基于子线程束 (subwarp) 的随机化合并 (coalescing) 技术缓解 GPU 时序攻击 (timing attack). 载于 IEEE 国际高性能计算机体系结构研讨会 (HPCA) 论文集.




[20] Gurunath Kadam, Danfeng Zhang, and Adwait Jog. 2020. BCoal: Bucketing-based Memory Coalescing for Efficient and Secure GPUs. In Proc. IEEE Int. Symp. High Performance Computer Architecture (HPCA).

> 
[20] Gurunath Kadam, Danfeng Zhang, and Adwait Jog. 2020. BCoal：面向高效且安全 GPU 的基于分桶的内存合并 (BCoal: Bucketing-based Memory Coalescing for Efficient and Secure GPUs). 载于 IEEE 国际高性能计算机体系结构研讨会（IEEE Int. Symp. High Performance Computer Architecture, HPCA）论文集.




[21] Andrew Kerr, Jack Choquette, Xiaogang Qiu, Omkar Paranjape, Poornachandra Rao, Shirish Gadre, Steven J. Heinrich, Manan Patel, Olivier Giroux, and Alan Kaatz. 2021. Techniques for efficiently transferring data to a processor. U.S. Patent 11,080,051 B2, NVIDIA Corporation. Priority Oct. 29, 2019; granted Aug. 3, 2021.

> 
[21] Andrew Kerr、Jack Choquette、Xiaogang Qiu、Omkar Paranjape、Poornachandra Rao、Shirish Gadre、Steven J. Heinrich、Manan Patel、Olivier Giroux 和 Alan Kaatz。2021。用于高效地向处理器传输数据的技术。美国专利 11,080,051 B2，NVIDIA Corporation。优先权日 2019 年 10 月 29 日；授权日 2021 年 8 月 3 日。




[22] Fangfei Liu, Yuval Yarom, Qian Ge, Gernot Heiser, and Ruby B. Lee. 2015. Last-Level Cache Side-Channel Attacks are Practical. In Proc. IEEE Symp. Security and Privacy (S&P).

> 
[22] Fangfei Liu、Yuval Yarom、Qian Ge、Gernot Heiser 和 Ruby B. Lee. 2015. 末级缓存（Last-Level Cache）侧信道攻击（Side-Channel Attacks）切实可行. 载于 IEEE 安全与隐私研讨会（IEEE Symp. Security and Privacy, S&P）会议论文集.




[23] Xinxin Mei and Xiaowen Chu. 2017. Dissecting GPU Memory Hierarchy Through Microbenchmarking. IEEE Transactions on Parallel and Distributed Systems 28, 1 (2017), 72-86.

> 
[23] Xinxin Mei 和 Xiaowen Chu。2017 年。通过微基准测试剖析 GPU 内存层次结构。IEEE Transactions on Parallel and Distributed Systems 28，1（2017），72-86。




[24] Yuanqing Miao, Yingtian Zhang, Dinghao Wu, Danfeng Zhang, Gang Tan, Rui Zhang, and Mahmut Taylan Kandemir. 2024. Veiled Pathways: Investigating Covert and Side Channels within GPU Uncore. In Proc. IEEE/ACM Int. Symp. Microarchitecture (MICRO).

> 
[24] Yuanqing Miao, Yingtian Zhang, Dinghao Wu, Danfeng Zhang, Gang Tan, Rui Zhang, and Mahmut Taylan Kandemir. 2024. 隐蔽路径：探究 GPU 非核心 (Uncore) 中的隐蔽信道 (covert channel) 与侧信道 (side channel). 载于 Proc. IEEE/ACM Int. Symp. Microarchitecture (MICRO).




[25] Hoda Naghibijouybari, Khaled N. Khasawneh, and Nael Abu-Ghazaleh. 2017. Constructing and Characterizing Covert Channels on GPGPUs. In Proc. IEEE/ACM Int. Symp. Microarchitecture (MICRO).

> 
[25] Hoda Naghibijouybari、Khaled N. Khasawneh 和 Nael Abu-Ghazaleh. 2017. 在通用图形处理器 (GPGPUs) 上构建并刻画隐蔽信道 (Constructing and Characterizing Covert Channels on GPGPUs). 载于 Proc. IEEE/ACM Int. Symp. Microarchitecture (MICRO).




[26] Deepak Narayanan, Mohammad Shoeybi, Jared Casper, Patrick LeGresley, Mostofa Patwary, Vijay Korthikanti, Dmitri Vainbrand, Prethvi Kashinkunti, Julie Bernauer, Bryan Catanzaro, Amar Phanishayee, and Matei Zaharia. 2021. Efficient Large-Scale Language Model Training on GPU Clusters Using Megatron-LM. In Proceedings of the International Conference for High Performance Computing, Networking, Storage and Analysis (SC). 1-15. doi:10.1145/3458817.3476209

> 
[26] Deepak Narayanan、Mohammad Shoeybi、Jared Casper、Patrick LeGresley、Mostofa Patwary、Vijay Korthikanti、Dmitri Vainbrand、Prethvi Kashinkunti、Julie Bernauer、Bryan Catanzaro、Amar Phanishayee 和 Matei Zaharia. 2021. Efficient Large-Scale Language Model Training on GPU Clusters Using Megatron-LM. 载于 International Conference for High Performance Computing, Networking, Storage and Analysis (SC) 会议论文集. 1-15. doi:10.1145/3458817.3476209




[27] Ajay Nayak, Pratheek B., Vinod Ganapathy, and Arkaprava Basu. 2021. (Mis)managed: A Novel TLB-based Covert Channel on GPUs. In Proc. ACM Asia Conf. Computer and Communications Security (ASIA CCS).

> 
[27] Ajay Nayak、Pratheek B.、Vinod Ganapathy 和 Arkaprava Basu. 2021. (Mis)managed：一种新型的基于 TLB 的 GPU 隐蔽信道 (covert channel)。载于 Proc. ACM Asia Conf. Computer and Communications Security (ASIA CCS)。




[28] Cedric Nugteren, Gert-Jan van den Braak, Henk Corporaal, and Henri Bal. 2014. A Detailed GPU Cache Model Based on Reuse Distance Theory. In Proceedings of the 20th IEEE International Symposium on High Performance Computer Architecture (HPCA). 37-48.

> 
[28] Cedric Nugteren、Gert-Jan van den Braak、Henk Corporaal 和 Henri Bal。2014 年。基于重用距离理论 (Reuse Distance Theory) 的详细 GPU 缓存模型 (A Detailed GPU Cache Model Based on Reuse Distance Theory)。载于第 20 届 IEEE 高性能计算机体系结构国际研讨会 (HPCA) 论文集。37-48。




[29] NVIDIA. 2014. NVIDIA's Next Generation CUDA Compute Architecture: Kepler GK110/210. Whitepaper, v1.1.

> 
[29] NVIDIA. 2014. NVIDIA 的下一代 CUDA 计算架构 (CUDA Compute Architecture)：Kepler GK110/210。白皮书 (Whitepaper)，v1.1。




[30] NVIDIA. 2017. NVIDIA Tesla V100 GPU Architecture. Whitepaper.

> 
[30] NVIDIA. 2017. NVIDIA Tesla V100 GPU 架构（GPU Architecture）。白皮书（Whitepaper）。




[31] NVIDIA. 2020. NVIDIA A100 Tensor Core GPU Architecture. Whitepaper.

> 
[31] NVIDIA。2020。NVIDIA A100 Tensor Core GPU 架构。白皮书。




[32] NVIDIA. 2022. NVIDIA H100 Tensor Core GPU Architecture. Whitepaper.

> 
[32] NVIDIA. 2022. NVIDIA H100 Tensor Core GPU 架构. 白皮书.




[33] NVIDIA. 2026. CUDA C++ Best Practices Guide. https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/. Section 10.2.3.1, Shared Memory and Memory Banks; accessed Oct. 2026.

> 
[33] NVIDIA. 2026. CUDA C++ 最佳实践指南 (CUDA C++ Best Practices Guide). https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/. 第 10.2.3.1 节，共享内存与存储体 (Shared Memory and Memory Banks)；访问于 2026 年 10 月。




[34] NVIDIA. 2026. CUTLASS: CUDA Templates for Linear Algebra Subroutines. https://github.com/NVIDIA/cutlass.media/docs/cpp/efficient_gemm.md; accessed Oct. 2026.

> 
[34] NVIDIA. 2026. CUTLASS：用于线性代数子程序的 CUDA 模板。https://github.com/NVIDIA/cutlass.media/docs/cpp/efficient_gemm.md；访问于 2026 年 10 月。




[35] NVIDIA. 2026. Nsight Compute Kernel Profiling Guide. https://docs.nvidia.com/nsight-compute/ProfilingGuide/. Version 2026.3.1, Section 2.4.7, Warp Stall Reasons; accessed Oct. 2026.

> 
[35] NVIDIA. 2026. Nsight Compute 内核性能分析指南 (Kernel Profiling Guide). https://docs.nvidia.com/nsight-compute/ProfilingGuide/. 版本 2026.3.1，第 2.4.7 节，线程束停顿原因 (Warp Stall Reasons)；访问于 2026 年 10 月。




[36] NVIDIA Developer Forums. 2025. Question about L1 tag stage resolution per cycle. https://forums.developer.nvidia.com/t/question-about-l1-tag-stage-resolution-per-cycle/354027.Reply by Greg, Dec. 9, 2025.

> 
[36] NVIDIA 开发者论坛 (NVIDIA Developer Forums). 2025. 关于 L1 标签阶段每周期解析能力的问题. https://forums.developer.nvidia.com/t/question-about-l1-tag-stage-resolution-per-cycle/354027。Greg 的回复，2025 年 12 月 9 日。




[37] NVIDIA Developer Forums. 2026. Nsight Compute seems to be giving the wrong number of bank conflicts. https://forums.developer.nvidia.com/t/nsight-compute-seems-to-be-giving-the-wrong-number-of-bank-conflicts/363034.Reply by Greg, Mar. 11, 2026.

> 
[37] NVIDIA 开发者论坛 (NVIDIA Developer Forums)。2026。Nsight Compute 似乎给出了错误的存储体冲突 (bank conflict) 数量。https://forums.developer.nvidia.com/t/nsight-compute-seems-to-be-giving-the-wrong-number-of-bank-conflicts/363034。Greg 回复，2026 年 3 月 11 日。




[38] Ignacio Sañudo Olmedo, Nicola Capodieci, Jorge Luis Martinez, Andrea Marongiu, and Marko Bertogna. 2020. Dissecting the CUDA Scheduling Hierarchy: A Performance and Predictability Perspective. In Proc. IEEE Real-Time and Embedded Technology and Applications Symp. (RTAS). 213-225. doi:10.1109/ RTAS48715.2020.000-5

> 
[38] Ignacio Sañudo Olmedo、Nicola Capodieci、Jorge Luis Martinez、Andrea Marongiu 和 Marko Bertogna。2020。剖析 CUDA 调度层级：性能与可预测性视角。载于 Proc. IEEE Real-Time and Embedded Technology and Applications Symp. (RTAS)。213-225。doi:10.1109/ RTAS48715.2020.000-5




[39] Antoine Plin, Lorenzo Casalino, Thomas Rokicki, and Ruben Salvador. 2026. Knock-Knock: Black-Box, Platform-Agnostic DRAM Address-Mapping Reverse Engineering. In Proceedings of the 2nd Microarchitecture Security Conference (uASC '26). arXiv:2509.19568.

> 
[39] Antoine Plin、Lorenzo Casalino、Thomas Rokicki 和 Ruben Salvador。2026 年。Knock-Knock：黑盒、平台无关的 DRAM 地址映射逆向工程（Black-Box, Platform-Agnostic DRAM Address-Mapping Reverse Engineering）。载于《第二届微架构安全会议（Microarchitecture Security Conference）论文集》（uASC '26）。arXiv:2509.19568。




[40] Md Aamir Raihan, Negar Goli, and Tor M. Aamodt. 2019. Modeling Deep Learning Accelerator Enabled GPUs. In Proceedings of the IEEE International Symposium on Performance Analysis of Systems and Software (ISPASS).

> 
[40] Md Aamir Raihan、Negar Goli 和 Tor M. Aamodt. 2019. 对支持深度学习加速器的 GPU 进行建模 (Modeling Deep Learning Accelerator Enabled GPUs). 载于 IEEE 系统与软件性能分析国际研讨会 (International Symposium on Performance Analysis of Systems and Software, ISPASS) 论文集.




[41] Jay Shah, Ganesh Bikshandi, Ying Zhang, Vijay Thakkar, Pradeep Ramani, and Tri Dao. 2024. FlashAttention-3: Fast and Accurate Attention with Asynchrony and Low-precision. In Advances in Neural Information Processing Systems (NeurIPS).

> 
[41] Jay Shah, Ganesh Bikshandi, Ying Zhang, Vijay Thakkar, Pradeep Ramani, and Tri Dao. 2024. FlashAttention-3：利用异步 (asynchrony) 与低精度 (low-precision) 的快速且准确注意力 (attention)。载于《神经信息处理系统进展》(Advances in Neural Information Processing Systems, NeurIPS)。




[42] Wei Sun, Ang Li, Tong Geng, Sander Stuijk, and Henk Corporaal. 2023. Dissecting Tensor Cores via Microbenchmarks: Latency, Throughput and Numeric Behaviors. IEEE Transactions on Parallel and Distributed Systems 34, 1 (2023), 246-261.

> 
[42] Wei Sun, Ang Li, Tong Geng, Sander Stuijk, and Henk Corporaal. 2023. 通过微基准测试剖析张量核心 (Tensor Cores)：延迟、吞吐量与数值行为. IEEE Transactions on Parallel and Distributed Systems 34, 1 (2023), 246-261.




[43] Cihangir Tezcan. 2021. Optimization of Advanced Encryption Standard on Graphics Processing Units. IEEE Access 9 (2021), 67315-67326. doi:10.1109/ ACCESS.2021.3077551

> 
[43] Cihangir Tezcan. 2021. 图形处理器 (Graphics Processing Units) 上高级加密标准 (Advanced Encryption Standard) 的优化. IEEE Access 9 (2021), 67315-67326. doi:10.1109/ ACCESS.2021.3077551




[44] TOP500. 2026. TOP500 List, June 2026. https://top500.org/lists/top500/2026/06/.67th edition; eight of the ten fastest systems use GPUs (AMD Instinct, Intel Data Center GPU Max, NVIDIA H100/GH200); accessed Nov. 2026.

> 
[44] TOP500。2026。TOP500 榜单 (TOP500 List)，2026 年 6 月。https://top500.org/lists/top500/2026/06/。第 67 版；十台最快系统中有八台使用 GPU（AMD Instinct、Intel Data Center GPU Max、NVIDIA H100/GH200）；访问于 2026 年 11 月。




[45] Qizhong Wang, Xiangyue Huang, Yanan Guo, and Yuanchao Xu. 2025. Security and Performance Implications of GPU Cache Eviction Priority Hints. In Proc. IEEE/ACM Int. Symp. Microarchitecture (MICRO).

> 
[45] Qizhong Wang、Xiangyue Huang、Yanan Guo 和 Yuanchao Xu. 2025. GPU 缓存驱逐优先级提示（Cache Eviction Priority Hints）的安全与性能影响. 载于 IEEE/ACM 国际微体系结构研讨会（MICRO）论文集.




[46] Qiumin Xu, Hoda Naghibijouybari, Shibo Wang, Nael Abu-Ghazaleh, and Murali Annavaram. 2019. GPUGuard: Mitigating Contention Based Side and Covert Channel Attacks on GPUs. In Proc. ACM Int. Conf. Supercomputing (ICS).

> 
[46] Qiumin Xu、Hoda Naghibijouybari、Shibo Wang、Nael Abu-Ghazaleh 和 Murali Annavaram。2019。GPUGuard：缓解 GPU 上基于竞争的侧信道 (side channel) 与隐蔽信道 (covert channel) 攻击。载于 ACM 国际超级计算会议（ICS）论文集。




[47] Tyler Yandrofski, Jingyuan Chen, Nathan Otterness, James H. Anderson, and F. Donelson Smith. 2022. Making Powerful Enemies on NVIDIA GPUs. In Proc. IEEE Real-Time Systems Symposium (RTSS). 383-395.

> 
[47] Tyler Yandrofski, Jingyuan Chen, Nathan Otterness, James H. Anderson, and F. Donelson Smith. 2022. 在 NVIDIA GPU 上制造强大的敌人 (Making Powerful Enemies on NVIDIA GPUs). 载于 IEEE 实时系统研讨会 (RTSS) 论文集. 383-395.




[48] Xiuxia Zhang, Guangming Tan, Shuangbai Xue, Jiajia Li, Keren Zhou, and Mingyu Chen. 2017. Understanding the GPU Microarchitecture to Achieve Bare-Metal Performance Tuning. In Proceedings of the 22nd ACM SIGPLAN Symposium on Principles and Practice of Parallel Programming (PPoPP).

> 
[48] Xiuxia Zhang、Guangming Tan、Shuangbai Xue、Jiajia Li、Keren Zhou 和 Mingyu Chen。2017。理解 GPU 微架构以实现裸机性能调优 (Understanding the GPU Microarchitecture to Achieve Bare-Metal Performance Tuning)。载于第22届 ACM SIGPLAN 并行编程原理与实践研讨会论文集 (PPoPP)。




[49] Zhenkai Zhang, Tyler Allen, Fan Yao, Xing Gao, and Rong Ge. 2023. TunneLs for Bootlegging: Fully Reverse-Engineering GPU TLBs for Challenging Isolation Guarantees of NVIDIA MIG. In Proc. ACM SIGSAC Conf. Computer and Communications Security (CCS).

> 
[49] Zhenkai Zhang、Tyler Allen、Fan Yao、Xing Gao 和 Rong Ge. 2023. TunneLs for Bootlegging：全面逆向工程 GPU 转译后备缓冲器（TLB），以挑战 NVIDIA 多实例 GPU（MIG）的隔离保证。载于 ACM SIGSAC 计算机与通信安全会议（CCS）论文集。
