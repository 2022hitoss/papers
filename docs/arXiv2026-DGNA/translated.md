# DGNA: Dissecting GPU NUMA Architecture through Microbenchmarking and Data Analysis

CHANGXI LIU, National University of Singapore, Singapore

> 
刘长锡，新加坡国立大学，新加坡




YUN CHEN, The Hong Kong University of Science and Technology (Guangzhou), China

> 
陈云 (YUN CHEN)，香港科技大学（广州），中国




TREVOR E. CARLSON, National University of Singapore, Singapore

> 
特雷弗·E·卡尔森（TREVOR E. CARLSON），新加坡国立大学（National University of Singapore），新加坡




Graphics Processing Units (GPUs), due to their immense parallel processing capabilities, have become essential across various fields, including gaming and artificial intelligence. With significant advancements in GPU cores, GPU memory efficiency has lagged, resulting in bottlenecks that can limit workload efficiency. To bridge this gap, a deep understanding of GPU memory architectures, particularly Non-Uniform Memory Access (NUMA) mechanisms within L2 and DRAM, is essential for optimizing applications, designing new architectures, and building accurate simulators. However, the latest GPU hardware from vendors like NVIDIA and AMD is still a black-box, making it challenging for researchers to understand the details of their design.

> 
图形处理器 (Graphics Processing Units, GPUs) 凭借其强大的并行处理能力，已成为游戏和人工智能等多个领域不可或缺的一部分。尽管 GPU 核心取得了显著进步，但 GPU 内存效率却相对滞后，由此产生的瓶颈可能限制工作负载效率。为弥合这一差距，深入理解 GPU 内存架构，特别是 L2 与 DRAM 中的非统一内存访问 (Non-Uniform Memory Access, NUMA) 机制，对于优化应用、设计新架构和构建精确模拟器至关重要。然而，来自 NVIDIA 和 AMD 等厂商的最新 GPU 硬件仍是一个黑盒 (black-box)，这使研究人员难以理解其设计细节。




In this paper, we introduce DGNA, a methodology designed to unveil the NUMA architecture of the GPU memory hierarchy through microbenchmarking and data analysis. Specifically, we propose an approach to measuring the latency of L2 caches and DRAM without relying on the intrinsic instructions of the architecture and apply a Gaussian mixture model to filter out outliers and accurately determine latency distributions. We apply DGNA on NVIDIA's A100 and H100 GPUs, revealing NUMA node architecture, SM-NUMA relationships, and NUMA-aware memory allocation strategies used to maintain cache coherence. To the best of our knowledge, this is the first paper to detail the NUMA architecture within the GPU memory subsystem.

> 
在本文中，我们介绍了DGNA，一种旨在通过微基准测试（microbenchmarking）和数据分析来揭示GPU内存层次结构（memory hierarchy）中NUMA架构的方法。具体而言，我们提出了一种不依赖于架构固有指令来测量L2缓存（L2 cache）和DRAM延迟的方法，并应用高斯混合模型（Gaussian mixture model）来过滤异常值并准确确定延迟分布。我们在NVIDIA的A100和H100 GPU上应用了DGNA，揭示了NUMA节点架构、SM与NUMA的关系，以及用于维护缓存一致性（cache coherence）的NUMA感知内存分配策略。据我们所知，这是第一篇详细描述GPU内存子系统内部NUMA架构的论文。




CCS Concepts: - Computer systems organization $\rightarrow$ Parallel architectures; Processors and memory architectures; - Computing methodologies $\rightarrow$ Model verification and validation; Graphics processors.

> 
CCS 概念：- 计算机系统组织 (Computer systems organization) $\rightarrow$ 并行架构 (Parallel architectures)；处理器与存储架构 (Processors and memory architectures)；- 计算方法 (Computing methodologies) $\rightarrow$ 模型验证与确认 (Model verification and validation)；图形处理器 (Graphics processors)。




Additional Key Words and Phrases: GPU Architecture, Benchmarking, Memory Hierarchy, NUMA Systems

> 
附加关键词和短语：GPU 架构 (GPU Architecture)、基准测试 (Benchmarking)、存储层次结构 (Memory Hierarchy)、NUMA 系统 (NUMA Systems)




## 1 Introduction

GPUs have become essential across a broad range of fields, including gaming [36, 38], graphics rendering [39], ray tracing [18], and artificial intelligence [1, 11, 37]. Rapid advancements in GPU core development have enabled these processors to achieve remarkable performance levels, reaching up to 33.5 peak FP-64 TFLOPS [33]. However, while computational power has surged, GPU memory has not kept pace, creating a gap that can limit GPU workload efficiency.

> 
GPU 已成为包括游戏 [36, 38]、图形渲染 [39]、光线追踪 [18] 和人工智能 [1, 11, 37] 在内的广泛领域中不可或缺的存在。GPU 核心开发的快速进步使这些处理器达到了显著的性能水平，峰值 FP-64 TFLOPS 最高可达 33.5 [33]。然而，在计算能力大幅提升的同时，GPU 显存并未同步跟上，由此形成的差距可能会限制 GPU 工作负载的效率。




Understanding GPU memory is essential for several reasons. First, it allows programmers to develop highly efficient code that maximizes the utilization of GPUs. Second, it aids researchers in understanding the latest GPU designs, enabling the design of more sophisticated and optimized architectures. Third, a deep understanding of GPU design is essential for developing accurate simulators.

> 
理解GPU存储器 (GPU memory) 至关重要，原因有以下几点。首先，它使程序员能够编写高效代码，最大限度地提高GPU的利用率。其次，它有助于研究人员理解最新的GPU设计，从而设计出更复杂、更优化的架构。第三，深入理解GPU设计对于开发准确的模拟器 (simulator) 至关重要。




However, a significant challenge lies in the closed-source nature of advanced GPUs from major vendors, including NVIDIA and AMD. While numerous prior works [19, 20, 28, 45] have proposed methods to reveal memory hierarchy details, including cache line size, hit latency and bandwidth, there is a lack of approaches aiming to reveal L2 and DRAM Non-Uniform Memory Access (NUMA) mechanisms on GPUs. In contrast, recent research works [2, 24, 26, 27, $29,40,49,50,52\rbrack$ have focused on improving GPU NUMA architecture to optimize memory access patterns, minimize contention, and enhance scalability. To illustrate the methodologies employed by industry and to establish a solid baseline for researchers, approaches that provide insight into the NUMA architecture of GPUs are required.

> 
然而，主要厂商（包括 NVIDIA 和 AMD）先进 GPU 的闭源性质带来了重大挑战。尽管许多先前工作 [19, 20, 28, 45] 已提出揭示内存层次结构细节的方法，包括缓存行大小 (cache line size)、命中延迟 (hit latency) 和带宽 (bandwidth)，但仍缺乏旨在揭示 GPU 上 L2 和 DRAM 非一致性内存访问 (Non-Uniform Memory Access, NUMA) 机制的方法。相比之下，近期研究工作 [2, 24, 26, 27, $29,40,49,50,52\rbrack$ 则聚焦于改进 GPU NUMA 架构，以优化内存访问模式 (memory access patterns)、最小化争用 (contention) 并增强可扩展性 (scalability)。为说明业界所采用的方法并为研究人员建立坚实基础，需要能够深入揭示 GPU NUMA 架构的方法。




---

New Paper, Not an Extension of a Conference Paper.

> 
新论文，并非会议论文的扩展版本。




Authors' Contact Information: Changxi Liu, changxi_liu@u.nus.edu, National University of Singapore, Singapore; Yun Chen, yunchen@hkust-gz.edu.cn, The Hong Kong University of Science and Technology (Guangzhou), Guangzhou, Guangdong, China; Trevor E. Carlson, National University of Singapore, Singapore, tcarlson@nus.edu.sg.

> 
作者联系信息：Changxi Liu，changxi_liu@u.nus.edu，新加坡国立大学 (National University of Singapore)，新加坡；Yun Chen，yunchen@hkust-gz.edu.cn，香港科技大学（广州） (The Hong Kong University of Science and Technology (Guangzhou))，中国广东广州；Trevor E. Carlson，新加坡国立大学 (National University of Singapore)，新加坡，tcarlson@nus.edu.sg。




Manuscript submitted to ACM

---

In this paper, we introduce DGNA, a methodology designed to reveal the NUMA architecture in GPU memory subsystems. DGNA measures L2 and DRAM latencies independently from vendor-provided intrinsic instructions, which we show can provide misleading results in specific instances. Then we develop a methodology to automatically filter out outliers, often triggered by factors such as DRAM refresh, and subsequently derive accurate and reliable memory latency values using a Gaussian mixture model [14, 44]. DGNA analyzes the distribution of memory accesses across different levels of the memory hierarchy and their NUMA nodes. Additionaly, by examining the NUMA architecture, DGNA illustrates the correspondence between Graphics Processing Clusters (GPCs), GPU streaming multiprocessors (SMs), and L2 and DRAM NUMA nodes. Furthermore, DGNA unveils mechanisms of read and write instructions on NUMA nodes, providing deeper insights into the memory accesses. To demonstrate the broad applicability of DGNA across various GPUs, we apply DGNA to the latest NVIDIA GPU architectures, including Ampere (A100) and Hopper (H100).

> 
在本文中，我们介绍 DGNA，一种旨在揭示 GPU 内存子系统 (memory subsystem) 中非一致性内存访问 (Non-Uniform Memory Access, NUMA) 架构的方法。DGNA 独立于厂商提供的内建指令 (intrinsic instructions) 测量 L2 缓存 (L2 cache) 和动态随机存取存储器 (Dynamic Random-Access Memory, DRAM) 延迟；我们表明，这些内建指令在特定情况下可能给出误导性结果。随后，我们开发了一种方法，可自动过滤通常由 DRAM 刷新 (refresh) 等因素触发的离群值 (outliers)，并继而使用高斯混合模型 (Gaussian mixture model) [14, 44] 推导准确且可靠的访存延迟 (memory latency) 值。DGNA 分析不同内存层次 (memory hierarchy) 层级及其 NUMA 节点上的内存访问 (memory access) 分布。此外，通过考察 NUMA 架构，DGNA 阐明了图形处理集群 (Graphics Processing Cluster, GPC)、GPU 流式多处理器 (streaming multiprocessor, SM) 与 L2 和 DRAM 的 NUMA 节点之间的对应关系。进一步地，DGNA 揭示了 NUMA 节点上读/写指令 (read and write instructions) 的机制，从而提供对内存访问更深入的洞察。为证明 DGNA 在各类 GPU 上的广泛适用性，我们将其应用于最新的 NVIDIA GPU 架构，包括 Ampere (A100) 和 Hopper (H100)。




First, our analysis reveals several key findings for the A100 and H100 GPUs based on the latency distribution. Using a Gaussian mixture model, we derive the latencies for reading data on local and remote DRAM NUMA nodes, which are 385 cycles and 546 cycles on the A100, and 554 cycles and 728 cycles on the H100, respectively. Additionally, reading data on local and remote L2 NUMA nodes results in latencies of 218 cycles and 379 cycles on the A100 and 295 cycles and 470 cycles on the H100, respectively.

> 
首先，我们基于延迟分布的分析揭示了A100和H100 GPU的若干关键发现。利用高斯混合模型 (Gaussian mixture model)，我们得出了在本地和远程DRAM NUMA节点上读取数据的延迟，A100上分别为385个周期和546个周期，H100上分别为554个周期和728个周期。此外，在本地和远程L2 NUMA节点上读取数据的延迟，A100上分别为218个周期和379个周期，H100上分别为295个周期和470个周期。




We observe that L2 NUMA nodes on both the H100 and A100 operate under a first-touch mechanism, where the latency for an SM accessing a data block is affected by previous SMs that accessed the same block. Furthermore, we also find that H100 incorporates sub-NUMA nodes [4] within all L2 NUMA nodes, introducing an access latency gap 32 cycles accessing sub-NUMA nodes. In contrast, the A100 lacks sub-NUMA nodes, which we attribute to the larger L2 cache size on the H100 (50 MB), compared to the A100 (40 MB).

> 
我们观察到，H100 和 A100 上的 L2 NUMA 节点 (L2 NUMA node) 均采用首次触碰机制 (first-touch mechanism)，即一个 SM 访问某个数据块的延迟会受到此前访问同一数据块的其他 SM 的影响。此外，我们还发现 H100 在所有 L2 NUMA 节点内都包含子 NUMA 节点 (sub-NUMA node) [4]，在访问子 NUMA 节点时引入了 32 个周期的访问延迟差距。相比之下，A100 缺少子 NUMA 节点，我们将其归因于 H100 的 L2 缓存大小更大（50 MB），而 A100 为 40 MB。




By analyzing latency gaps, we conclude that SMs access remote L2 and DRAM NUMA nodes through interconnections between L2 NUMA nodes as the observed NUMA latency gaps for accessing remote NUMA node of L2 and DRAM are similar. Specifically, on the A100, we observe a NUMA latency gap of 161 cycles for DRAM and 161 cycles for L2 caches, while on the H100, the NUMA latency gaps on DRAM and L2 are 174 cycles and 175 cycles, respectively.

> 
通过分析延迟差值 (latency gap)，我们得出结论：由于观察到的访问 L2 和 DRAM 远程 NUMA 节点的 NUMA 延迟差距相似，因此 SM 是通过 L2 NUMA 节点之间的互连来访问远程 L2 和 DRAM NUMA 节点的。具体而言，在 A100 上，我们观察到 DRAM 的 NUMA 延迟差距为 161 个周期，L2 缓存为 161 个周期；而在 H100 上，DRAM 和 L2 上的 NUMA 延迟差距分别为 174 个周期和 175 个周期。




Second, DGNA reveals the corresponding relationship between SMs, GPCs, L2 NUMA nodes, and DRAM NUMA nodes. We find that 2 GPCs, each containing a group of SMs, connect to a sub-NUMA node, while 4 GPCs connect to an L2 NUMA node on both the A100 and H100. The distribution of SMs on the A100 is imbalanced across different L2 NUMA nodes, while the H100 addresses this imbalance for L2 NUMA nodes. However, H100 still exhibits imbalances when it comes to the sub-NUMA nodes.

> 
其次，DGNA揭示了SM、GPC、L2 NUMA节点与DRAM NUMA节点之间的对应关系。我们发现，在A100和H100上，2个GPC（每个GPC包含一组SM）连接到一个子NUMA节点，而4个GPC连接到一个L2 NUMA节点。在A100上，SM在不同L2 NUMA节点之间的分布是不均衡的，而H100则解决了L2 NUMA节点上的这种不均衡问题。然而，H100在子NUMA节点方面仍然表现出不均衡。




Third, DGNA reveals the read and write mechanisms of NUMA nodes on A100 and H100 GPUs. The home node for a data block refers to the node that stores its values [15]. We define the DRAM home node as the node that contains the physical page of the data block. The L2 home node is the node directly connected to the DRAM home node, while the home SM refers to the SM node that is directly connected to the L2 home node. The terms DRAM remote node, L2 remote node, and remote SM refer to the reverse of the home nodes.

> 
第三，DGNA揭示了A100和H100 GPU上NUMA节点的读写机制。数据块的归属节点 (home node) 是指存储其值的节点 [15]。我们将DRAM归属节点定义为包含数据块物理页的节点。L2归属节点是直接连接到DRAM归属节点的节点，而归属于SM (home SM) 指的是直接连接到L2归属节点的SM节点。术语DRAM远程节点 (DRAM remote node)、L2远程节点 (L2 remote node) 和远程SM (remote SM) 指的是与归属节点相反的节点。




Our findings indicate that for read operations, home SMs directly read the data block into the L2 home node, while remote SMs buffer data into both L2 home and remote NUMA nodes. For write operations, home SMs write data blocks solely to the L2 home node. In contrast, remote SMs update both local and remote NUMA nodes if a cache hit occurs in the L2 home node. If the cache hit occurs only on the L2 remote node, remote SMs only update the L2 remote node. Manuscript submitted to ACM In summary, we make the following contributions:

> 
我们的发现表明，对于读操作 (read operations)，归属 SM (home SMs) 直接将数据块 (data block) 读入 L2 归属节点 (L2 home node)，而远程 SM (remote SMs) 则将数据缓冲到 L2 归属节点和远程 NUMA 节点 (remote NUMA nodes) 两者中。对于写操作 (write operations)，归属 SM 仅将数据块写入 L2 归属节点。相比之下，如果 L2 归属节点中发生缓存命中 (cache hit)，远程 SM 会同时更新本地和远程 NUMA 节点。如果缓存命中仅发生在 L2 远程节点上，则远程 SM 仅更新 L2 远程节点。稿件提交至 ACM。总之，我们做出以下贡献：




- We propose DGNA, a framework to reveal the NUMA architecture of the GPU memory hierarchy through mi-crobenchmarking and data analysis. We will open-source DGNA to support further research.

> 
- 我们提出DGNA，一个通过微基准测试 (microbenchmarking) 和数据分析来揭示GPU内存层次结构 (memory hierarchy) 的NUMA架构的框架。我们将开源DGNA以支持进一步的研究。




- We propose an independent latency measurement methodology. DGNA accurately captures L2 and DRAM latencies without relying on vendor-specific intrinsic instructions, which can introduce misleading values at certain data points. We employ a mathematical approach, the Gaussian mixture model, to automatically detect and remove outliers caused by various factors across different architectures. By preprocessing the dataset, we can derive a more accurate understanding of memory access behavior.

> 
- 我们提出了一种独立的延迟测量方法。DGNA 无需依赖厂商特定的内建指令即可准确捕获 L2 与 DRAM 延迟，而这类指令在某些数据点上可能引入误导性数值。我们采用一种数学方法——高斯混合模型 (Gaussian mixture model)，自动检测并剔除由不同架构下各类因素导致的离群值 (outliers)。通过对数据集进行预处理，我们能够更准确地理解内存访问行为。




- Our analysis reveals the corresponding relationship among SMs, L2 and DRAM NUMA nodes and the NUMA allocation mechanisms. We find that L2 NUMA nodes in both GPUs operate based on a first-touch mechanism, affecting latency depending on prior SM access. Furthermore, we identify that the H100 includes sub-NUMA nodes within its L2 NUMA nodes, likely due to its larger cache size, while A100 lacks this sub-structure.

> 
- 我们的分析揭示了SM、L2和DRAM NUMA节点之间的对应关系以及NUMA分配机制。我们发现，两款GPU中的L2 NUMA节点均基于首次访问机制 (first-touch mechanism) 运行，从而根据先前的SM访问情况影响延迟。此外，我们识别出H100在其L2 NUMA节点内包含子NUMA节点 (sub-NUMA nodes)，这很可能归因于其更大的缓存容量，而A100则缺乏这种子结构。




- We demonstrate the read and write mechanisms of L2 NUMA on the A100 and H100. We conclude that home SMs perform direct reads and writes to home L2 nodes, while remote SMs apply specific buffering and updating strategies across both local and remote NUMA nodes.

> 
- 我们展示了 A100 和 H100 上 L2 NUMA 的读写机制。我们得出结论：归属 SM (home SM) 对归属 L2 节点 (home L2 node) 执行直接读写，而远程 SM (remote SM) 则跨越本地与远程 NUMA 节点应用特定的缓冲与更新策略。




## 2 Background

GPU memory hierarchy. The GPU memory hierarchy is structured to optimize data access and computational efficiency, beginning with registers at the core level to the slowest levels of GPU memory. GPU registers are used to store temporary data for warps, providing the quickest access to frequently used values during computation. Next, each SM contains a shared memory, which is a fast, user-managed memory, allowing high-speed data exchange between warps within the same thread block. Each SM also has its own L1 cache, a small, local SRAM, to provide fast access to frequently used data. On advanced GPUs like the A100 and H100, shared memory is dynamically allocated from the L1 cache according to kernel execution requirements.

> 
GPU 内存层次结构。GPU 内存层次结构旨在优化数据访问和计算效率，从核心层的寄存器开始，到 GPU 内存中最慢的层级。GPU 寄存器用于存储线程束 (warp) 的临时数据，在计算过程中为频繁使用的值提供最快访问。接下来，每个 SM 包含一个共享内存 (shared memory)，这是一种快速、用户管理的存储器，允许同一线程块 (thread block) 内的线程束之间进行高速数据交换。每个 SM 还拥有自己私有的 L1 cache，这是一个小型本地 SRAM，用于快速访问常用数据。在 A100 和 H100 等先进 GPU 上，共享内存根据内核执行需求从 L1 cache 中动态分配。




The L2 cache is shared across all SMs and serves as a large, global cache, typically organized using NUMA architecture since L2 caches are significantly large on modern GPUs. The largest and slowest level of the memory hierarchy is global memory, typically organized using NUMA architecture and composed of high-bandwidth DRAM such as GDDR6, HBM2, or HBM3. However, vendors, including AMD and NVIDIA, do not provide detailed information about the L2 and DRAM NUMA architecture in their public documentation.

> 
L2 cache (二级缓存) 在所有 SM 之间共享，并充当大型全局缓存；由于现代 GPU 上的 L2 cache 容量非常大，它们通常采用 NUMA 架构进行组织。内存层次结构中最大且最慢的一层是全局内存 (global memory)，它通常采用 NUMA 架构组织，并由 GDDR6、HBM2 或 HBM3 等高带宽 DRAM 组成。然而，包括 AMD 和 NVIDIA 在内的厂商并未在其公开文档中提供有关 L2 和 DRAM 的 NUMA 架构的详细信息。




Dissecting GPU Architecture. Understanding GPU architecture is attracting more and more attention from researchers as dissecting the details of GPU design aids in fields, including improving GPU application performance and developing novel GPU architectures. Luo et al [28] introduce a benchmarking suite designed to unveil the tensor core performance and programming features of the Hopper architecture. Similar studies have been conducted on other GPU architectures, such as Turing [19], Volta [20], and Ampere [45] architectures. However, these works do not demonstrate the details of the NUMA architecture and cache coherence protocol of GPUs, which is crucial for a comprehensive analysis GPU performances.

> 
剖析 GPU 架构。理解 GPU 架构正吸引越来越多研究者的关注，因为剖析 GPU 设计的细节有助于多个领域，包括提升 GPU 应用性能和开发新型 GPU 架构。Luo 等人 [28] 介绍了一套基准测试套件 (benchmarking suite)，旨在揭示 Hopper 架构的张量核心 (tensor core) 性能与编程特性。类似研究也已在其他 GPU 架构上开展，例如 Turing [19]、Volta [20] 和 Ampere [45] 架构。然而，这些工作并未展示 GPU 的非统一内存访问 (Non-Uniform Memory Access, NUMA) 架构和缓存一致性协议 (cache coherence protocol) 的细节，而这些细节对于全面分析 GPU 性能至关重要。




In addition to these works, GPU security researchers have also contributed on dissecting GPU architectures. For example, Spy in the GPU-box [16] reveals that memory locations are cached only on the GPU where the memory is allocated, specifically in the Pascal and Volta GPU architectures. INVALIDATE+COMPARE [54] uses cache maintenance instructions to reverse engineer some properties of the cache hierarchy. However, these works primarily focus on attack methodologies, with the dissected aspects of the GPU memory hierarchy serving to support their approach. In contrast, DGNA presents a comprehensive methodology for revealing the full details of the GPU NUMA architecture.

> 
除了这些工作之外，GPU安全研究人员也在剖析GPU架构方面做出了贡献。例如，Spy in the GPU-box [16] 揭示了内存位置仅在分配该内存的GPU上进行缓存，具体是在 Pascal 和 Volta GPU 架构中。INVALIDATE+COMPARE [54] 利用缓存维护指令来逆向工程缓存层次结构的一些属性。然而，这些工作主要关注攻击方法，对GPU内存层次结构的剖析方面仅用于支持其方法。相比之下，DGNA 提出了一种全面的方法来揭示GPU NUMA架构的全部细节。




Table 1. The corresponding relationship among CUDA code, PTX and SASS instructions

> 
表 1. CUDA 代码、PTX 与 SASS 指令之间的对应关系




<table><tr><td>CUDA code</td><td>PTX</td><td>SASS (A100, H100)</td></tr><tr><td>ldcg(ptr)</td><td>ld.global.cg.u8</td><td>LDG.E.U8.STRONG.GPU</td></tr><tr><td>*ptr</td><td>ld.global.u8</td><td>LDG.E.U8</td></tr></table>

NUMA structure and relative GPU works. Non-Uniform Memory Access (NUMA) is commonly used in many-core systems where memory is divided into multiple nodes, each associated with one or more cores. In NUMA systems, processors can access their local memory more quickly than memory located on other nodes, leading to varying access times according to the distance of memory to the processor.

> 
NUMA结构与相关GPU工作。非一致性内存访问 (Non-Uniform Memory Access, NUMA) 常用于众核系统，其中内存被划分为多个节点，每个节点与一个或多个核心相关联。在NUMA系统中，处理器访问其本地内存的速度快于访问位于其他节点上的内存，因此根据内存与处理器之间距离的不同，访问时间会有所差异。




The NUMA architecture in GPU memory has gained attention from researchers seeking to improve GPU performance. Prior works have explored the methodology to maintain the cache coherence [5-7, 13, 23, 41] and improve the NUMA performance [2, 8, 24, 26, 27, 29, 40, 42, 49, 51-53] on GPUs. Zhao et al. [55] propose the Non-Uniform Bandwidth Architecture to improve the bandwidth of the last-level cache. Milic et al. [29] propose NUMA-aware multi-socket GPUs to minimize the impact of NUMA effects. Runtime methodologies [2, 49] reduce the NUMA overhead via optimizing the page placements. A deeper understanding of the NUMA architecture in commercial GPUs can help researchers contribute to optimizing GPU NUMA systems.

> 
GPU内存中的NUMA架构已引起旨在提升GPU性能的研究人员的关注。先前的工作探索了在GPU上维护缓存一致性 (cache coherence) [5-7, 13, 23, 41] 以及提升NUMA性能 [2, 8, 24, 26, 27, 29, 40, 42, 49, 51-53] 的方法。Zhao等人 [55] 提出了非均匀带宽架构 (Non-Uniform Bandwidth Architecture) 以提升末级缓存的带宽。Milic等人 [29] 提出了NUMA感知的多插槽GPU (NUMA-aware multi-socket GPUs)，以最小化NUMA效应的影响。运行时方法 (Runtime methodologies) [2, 49] 通过优化页面放置来降低NUMA开销。对商用GPU中NUMA架构的更深入理解有助于研究人员为优化GPU NUMA系统作出贡献。




## 3 Motivation and Challenges

Due to the high demands of GPU workloads, such as the training of large language model [34, 43, 48], GPU memory and caches are becoming larger and larger. Therefore, the introduction of NUMA architecture becomes inevitable due to factors, such as the physical limitations of a single node. However, NUMA introduces imbalanced access latencies between different NUMA nodes, and accessing remote NUMA nodes has a higher latency than that of the local NUMA node. Therefore, numerous works have been proposed to mitigate these NUMA overheads [2, 15, 24, 26, 27, 29, 40, 49, 50, 52]. However, due to the black-box nature of commercial GPUs, the gap between prior NUMA research and the commercial implementation of NUMA in GPUs is implicit, which limits the progress of the community in this area.

> 
由于 GPU (Graphics Processing Unit) 工作负载 (workloads) 的高需求，例如大语言模型 (large language model) 的训练 [34, 43, 48]，GPU 内存与缓存 (cache) 正变得越来越大。因此，受单节点 (single node) 的物理限制等因素影响，NUMA (Non-Uniform Memory Access) 架构的引入变得不可避免。然而，NUMA 会引入不同 NUMA 节点之间的访问延迟 (access latency) 不均衡，并且访问远程 NUMA 节点比访问本地 NUMA 节点具有更高的延迟。因此，已有大量工作被提出以缓解这些 NUMA 开销 [2, 15, 24, 26, 27, 29, 40, 49, 50, 52]。然而，由于商用 GPU 的黑盒 (black-box) 特性，先前的 NUMA 研究与商用 GPU 中 NUMA 的实际实现之间存在隐性的差距，这限制了该领域社区的发展。




A deep understanding of GPU NUMA architecture is essential across various fields. For example, researchers can leverage knowledge of GPU NUMA architecture to improve the performance of GPU workloads [42, 51, 53]. Furthermore, researchers focusing on GPU NUMA architecture [2, 24, 26, 27, 29, 40, 49, 50, 52] can advance their work based on insights into commercial GPUs. Additionally, GPU simulator [22, 46] can keep pace with the latest GPUs and provide an accurate foundation for researchers to build on. GPU security [16, 54] researchers also require hardware knowledge to design their attack and defense mechanisms.

> 
深入理解 GPU 的 NUMA 架构在各个领域都至关重要。例如，研究人员可以利用 GPU NUMA 架构的知识来提升 GPU 工作负载的性能 [42, 51, 53]。此外，专注于 GPU NUMA 架构的研究人员 [2, 24, 26, 27, 29, 40, 49, 50, 52] 可以基于对商用 GPU 的洞察来推进其工作。同时，GPU 模拟器 (GPU simulator) [22, 46] 能够与最新的 GPU 保持同步，并为研究人员提供准确的基础。GPU 安全 (GPU security) [16, 54] 领域的研究人员同样需要硬件知识来设计其攻击与防御机制。




However, dissecting GPU NUMA architecture poses significant challenges. Modern GPUs feature complex memory hierarchies and virtual memory subsystems, which complicate isolating and testing individual components. For example, to accurately measure L2 cache latency, it is necessary to account for and minimize the influence of memory address translation overhead. Moreover, the data required to be fetched from DRAM into L2 should bypass L1 caches to isolate the L2 cache's specific latency.

> 
然而，剖析GPU NUMA架构面临着重大挑战。现代GPU具有复杂的存储层次结构和虚拟内存子系统，这使得隔离和测试各个组件变得复杂。例如，为了准确测量L2 cache延迟，必须考虑并尽量减少内存地址转换开销的影响。此外，需要从DRAM取到L2的数据应绕过L1 cache，以隔离L2 cache的特定延迟。




Prior works, such as spy in the GPU-box [16] and uncovering real GPU NoC characteristics [21], rely on specialized load primitives, such as _ $ldcg()$ , to constrain data accesses to L2 cache and thereby measure L2 latency. However, Manuscript submitted to ACM these vendor-specific primitives may not be supported on other GPU architectures. Moreover, the PTX and SASS instructions generated by $\_ ldcg()$ differ from those of ordinary memory accesses, as shown in Table 1. Consequently, using the memory instructions generated by $\_ ldcg()$ to analyze the behavior of ordinary memory accesses has inherent limitations, raising questions about the exact feature being measured.

> 
先前工作，例如 GPU-box 中的 spy [16] 以及揭示真实 GPU 片上网络 (NoC) 特性的工作 [21]，依赖专用加载原语 (load primitives)，例如 _ $ldcg()$，将数据访问限制在 L2 缓存 (L2 cache) 中，从而测量 L2 延迟 (L2 latency)。然而，手稿已提交至 ACM，这些厂商特定原语 (vendor-specific primitives) 可能不受其他 GPU 架构 (GPU architectures) 支持。此外，如表 1 所示，由 $\_ ldcg()$ 生成的 PTX 和 SASS 指令与普通内存访问 (ordinary memory accesses) 的指令不同。因此，使用由 $\_ ldcg()$ 生成的内存指令来分析普通内存访问的行为具有固有局限性，从而引发了对所测量确切特征的疑问。




![Fig. 1. The L2 latencies measured by ___ldcg [16, 21] and DGNA on the A100 show clear gaps, suggesting that ___ldcg introduces additional operations for certain L2 memory accesses. For the H100, the similar results indicate that ___ldcg may directly fetch data from the L2 cache. These findings suggest that vendor-provided intrinsics contain undisclosed implementation details that can impact final results.](images/fig01.jpg)

Fig. 1. The L2 latencies measured by ___ldcg [16, 21] and DGNA on the A100 show clear gaps, suggesting that ___ldcg introduces additional operations for certain L2 memory accesses. For the H100, the similar results indicate that ___ldcg may directly fetch data from the L2 cache. These findings suggest that vendor-provided intrinsics contain undisclosed implementation details that can impact final results.

> 
图 1. 在 A100 上，通过 ___ldcg [16, 21] 和 DGNA 测得的 L2 延迟显示出明显差距，表明 ___ldcg 对某些 L2 内存访问引入了额外操作。对于 H100，类似的结果表明 ___ldcg 可能直接从 L2 缓存获取数据。这些发现表明，供应商提供的内联函数 (intrinsic) 包含可能影响最终结果的未公开实现细节。




The results, as shown in Figure 1, indicate that the latencies measured by DGNA and _ ldcg [16] differ on the A100 but are similar on the H100. The difference in latency measurements between _ ldcg and ordinary instructions lies in the instructions shown in Table 1, with all other is the same. The L2 latencies of DGNA are consistently around 200 cycles as these data blocks are fetched into the local L2 NUMA node by another SM on A100. However, with _ ldcg. some latencies are concentrated around 350 cycles and some others are around 500 cycles, indicating that these data blocks are either cached in a different L2 NUMA node or still reside in DRAM. We conclude that utilizing ordinary memory instructions offers more reliability.

> 
如图 1 所示，结果表明，DGNA 与 _ ldcg [16] 测得的延迟 (latency) 在 A100 上存在差异，但在 H100 上相似。_ ldcg 与普通指令 (ordinary instructions) 之间延迟测量的差异在于表 1 所示的指令，而其他所有方面均相同。DGNA 的 L2 延迟 (L2 latency) 始终约为 200 个周期 (cycles)，因为在 A100 上这些数据块 (data blocks) 由另一个 SM 取入本地 L2 NUMA 节点 (local L2 NUMA node)。然而，使用 _ ldcg 时，一些延迟集中在约 350 个周期，另一些则约为 500 个周期，表明这些数据块要么缓存在不同的 L2 NUMA 节点 (different L2 NUMA node) 中，要么仍驻留在 DRAM 中。我们得出结论：使用普通内存指令 (ordinary memory instructions) 具有更高的可靠性。




Moreover, the latency variance in GPU DRAM and L2 cache subsystems can further complicate analysis. For example, DRAM cells require periodic refreshing [30, 31] to maintain data integrity which can interfere with latency measurements and lead to inaccurate conclusions. The DRAM page policy of opening and closing pages also affects the results. Additionally, factors such as TLB misses, temperature fluctuations, and power states of GPUs also introduce noise, skewing latency measurements. To accurately analyze GPU NUMA architectures, a general methodology is required to filter out outliers and ensure reliable results.

> 
此外，GPU DRAM和L2缓存子系统中的延迟变化会进一步使分析复杂化。例如，DRAM单元需要定期刷新[30, 31]以保持数据完整性，这可能干扰延迟测量并导致不准确的结论。DRAM页面打开和关闭的页面策略也会影响结果。此外，TLB未命中、温度波动以及GPU的电源状态等因素也会引入噪声，使延迟测量产生偏差。为了准确分析GPU NUMA架构，需要一种通用方法来过滤异常值并确保结果的可靠性。




## 4 Methodology

In this section, we present the methodology used to uncover the complexity of GPU NUMA architecture. First, we describe how to measure L2 cache and DRAM latencies without relying on specific intrinsic instructions. Next, we introduce the approach to dissect the NUMA architecture topology. Finally, we explain the techniques used to reveal the read and write mechanisms on GPU NUMA architecture.

> 
在本节中，我们介绍用于揭示GPU NUMA架构复杂性的方法论。首先，我们描述如何在不依赖特定内建指令的情况下测量L2缓存和DRAM延迟。接下来，我们介绍剖析NUMA架构拓扑的方法。最后，我们解释用于揭示GPU NUMA架构上读写机制的技术。




DGNA assumes that GPUs do not employ hardware prefetching. We argue that future commercial GPUs are unlikely to include prefetchers for several reasons. First, a GPU can be viewed as an execution-driven prefetcher as massive thread-level parallelism allows it to issue memory requests for future accesses early enough to hide DRAM latency, thereby reducing the need for complex prefetching hardware, which is commonly used in CPUs. Second, adding prefetching hardware would increase complexity and reduce the number of cores that can fit on a given die size. Finally, modern GPUs are often bandwidth-limited, and prefetching can introduce unnecessary memory traffic, potentially degrading performance rather than improving it [10, 35]. Rather than using prefetchers, some GPUs employ the Tensor Memory Accelerator (TMA) [12], a specialized unit that asynchronously issues strided and tiled memory accesses, to improve bandwidth utilization.

> 
DGNA 假设 GPU 不采用硬件预取。我们认为，未来的商用 GPU 不太可能包含预取器，原因有几点。首先，GPU 可以被视为一种执行驱动的预取器 (execution-driven prefetcher)，因为大规模线程级并行 (thread-level parallelism) 使其能够足够早地为未来访问发出内存请求，从而隐藏 DRAM 延迟，进而减少对 CPU 中常用的复杂预取硬件的需求。其次，添加预取硬件会增加复杂性，并减少在给定裸片尺寸上可容纳的核心数量。最后，现代 GPU 往往受限于带宽，而预取可能引入不必要的内存流量，可能降低性能而非提升性能 [10, 35]。一些 GPU 不使用预取器，而是采用张量内存加速器 (Tensor Memory Accelerator, TMA) [12]——一种异步发出跨步和分块内存访问的专用单元——以提高带宽利用率。




```
 1#define LDCG_TEST_READ 1
 2#define TEST_READ 2
 3#define TEST_WRITE 3
 4 template <int MODE>
  _global_ void cuTestLat(int smid, int *smSet, int *d0, char * dMem) \{
      unsigned int cur_smid;
      __shared__ unsigned char shared[1];
      asm("mov.u32 %0, %smid;" : "=r"(cur_smid));
      //ensuring only executing on the SM ("smid")
      if (smid != cur_smid) return;
      //ensuring only one warp from a single thread block executing
      int old = atomicAdd(&smSet[smid], 1)
      if ( old != 0 ) return;
      if (threadIdx.x == 0) \{
          uint64_t start = clock();
          if (MODE == LDCG_TEST_LOAD) \{
              shared[0]+=__ldcg(dMem[0]);
          \} else if (MODE == TEST_LOAD) \{
              shared[0] += dMem[0];
          \} else if (MODE == TEST_WRITE) \{
              dMem[0] = 1;
              __threadfence();
          \}
          do[0] = clock() - start;
  \}\}
  int *dO, *dMem, *smSet;
  template<int MODE>
  int TestLatency(int smid, int idx) \{
      int lat;
      int * addr = &dMem[idx]
      cudaMemset(smSet, 0, NUM_of_SM*sizeof(int));
      cuTestLat<MODE><<1024, 32>> (smid, smSet, d0, addr);
      cudaMemcpy(&lat, d0, 4, cudaMemcpyDeviceToHost);
      return lat;

  stemplate<int MODE>
37void TestLatencies( vector<int> &l2latencies, vector<int> &dramlatencies, vector<int> sms) \{
      int step = max(DRAMtoL2TransSize,L1CacheLineSize);
      for (auto sm_1 : sms) \{
          for (auto sm_2 : sms) \{
              malloc(d0, dMem, smSet)
              for (int \( i = 0;i < \) Size ; \( i + = \) step ) \{
                  //measure DRAM latency and warmup L2.
                  int lat1 = TestLatency<MODE>(sm_1,i);
                  //measure L2 latency.
                  int lat2 = TestLatency<MODE>(sm_2,i);
                  dramlatencies.push_back(lat1);
                  12latencies.push_back(lat2);
              \}
              cudaDeviceReset();
  1 \}\}\}
```

Listing 1. The code that measures the latency of accessing one byte in L2 cache and DRAM. We use the malloc function to allocate GPU memory after resetting the device, ensuring that each measurement does not affect the others.

> 
清单 1. 测量访问 L2 缓存 (L2 cache) 和 DRAM 中一个字节延迟的代码。我们在重置设备后使用 malloc 函数 (malloc function) 分配 GPU 内存 (GPU memory)，确保每次测量不会影响其他测量。




Manuscript submitted to ACM

![Fig. 2. DGNA leverages the fact that L2 caches are shared among all SMs, while each SM has its own private L1 cache, to measure L2 latency. DGNA uses one SM to warm up the L2 cache and another SM to measure the L2 latency, as the L1 caches are not shared between these two SMs.](images/fig02.jpg)

Fig. 2. DGNA leverages the fact that L2 caches are shared among all SMs, while each SM has its own private L1 cache, to measure L2 latency. DGNA uses one SM to warm up the L2 cache and another SM to measure the L2 latency, as the L1 caches are not shared between these two SMs.

> 
图2. DGNA利用了L2缓存 (L2 cache) 在所有SM之间共享，而每个SM拥有自己私有的L1缓存 (L1 cache) 这一事实，来测量L2延迟 (latency)。DGNA使用一个SM预热L2缓存，并使用另一个SM测量L2延迟，因为这两个SM之间不共享L1缓存。




### 4.1 Measuring Latency

Measuring latencies for GPU NUMA architecture poses a significant challenge, as vendors do not provide specific instructions that allow programmers to control which NUMA nodes and memory levels are accessed by memory instructions. Although vendors, such as NVIDIA and AMD, provide intrinsics intended to access data at particular memory levels, the exact hardware implementations of these instructions remain undisclosed, leaving researchers uncertain about the mechanisms underlying them.

> 
测量 GPU NUMA 架构的延迟面临重大挑战，因为厂商并未提供特定指令，让程序员能够控制访存指令所访问的 NUMA 节点与存储层级。尽管 NVIDIA 与 AMD 等厂商提供了旨在访问特定存储层级数据的内置指令 (intrinsics)，这些指令的确切硬件实现仍未公开，使研究人员无法确定其底层机制。




Instead of relying on vendor-specific intrinsic instructions, DGNA introduces a new methodology to measure latencies for each level of the memory hierarchy independently of these specific instructions. Figure 2 illustrates how DGNA measures the latencies of L2 and DRAM when accessing the L2 cache and DRAM. First, DGNA employs one SM (SM (Warmup)) to fetch data from DRAM into both the L2 cache and its own L1 cache. Since the L2 cache is shared across all SMs, the data resides in L2. DGNA then uses a different SM (SM (Measuring Latency)) to issue memory requests and measure the latency of accessing the L2 cache, as each SM has its own private L1 cache.

> 
DGNA不依赖于厂商特定的内联指令，而是引入了一种新的方法来独立测量内存层次结构中每一级的延迟，而不受这些特定指令的影响。图2展示了DGNA在访问L2缓存和DRAM时如何测量L2和DRAM的延迟。首先，DGNA使用一个SM（SM（预热））从DRAM中获取数据，并将其存入L2缓存及其自身的L1缓存中。由于L2缓存是所有SM共享的，因此数据驻留在L2中。随后，DGNA使用另一个不同的SM（SM（测量延迟））来发出内存请求并测量访问L2缓存的延迟，因为每个SM都有自己私有的L1缓存。




List 1 presents the code used to analyze the L2 and DRAM latencies. Specifically, DGNA uses one SM to load a data block into the L2 cache and a different SM to subsequently fetch this data block from L2, as each SM maintains its own L1 cache, isolating the access paths and ensuring accurate measurement of latency between cache levels.

> 
列表1展示了用于分析L2和DRAM延迟的代码。具体而言，DGNA利用一个SM将数据块加载至L2缓存中，并利用另一个不同的SM随后从L2中获取该数据块，因为每个SM都维护有自己的L1缓存，从而隔离了访问路径并确保了缓存层级间延迟测量的准确性。




The function cuTestLat, running on GPUs, measures the memory access latency for the memory address d_mem on the particular SM (smid). Given that GPU schedulers cannot be directly controlled by programmers, DGNA launches a large number of thread blocks (2048 in our experiments), each containing a single warp. It then filters out thread blocks that are not scheduled on the target SM (Lines 6-10). Because multiple thread blocks may still be scheduled on the same SM, a counter (Lines 12-13) is used to restrict measurements to a single warp from a single thread block. Only thread 0 within the warp reads/writes data (Lines 16-23), which prevents memory requests from other threads from interfering with latency measurements. The fetched value is added to shared memory (shared) or _threadfence is used to ensure the memory access fully completes.

> 
在 GPU 上运行的函数 cuTestLat 用于测量特定 SM（smid）上内存地址 d_mem 的内存访问延迟 (memory access latency)。鉴于程序员无法直接控制 GPU 调度器 (GPU scheduler)，DGNA 会启动大量线程块 (thread block)（我们的实验中为 2048 个），每个线程块包含一个线程束 (warp)。随后，它过滤掉未调度到目标 SM 上的线程块（第 6–10 行）。由于同一 SM 上仍可能调度多个线程块，因此使用一个计数器 (counter)（第 12–13 行）将测量限制在来自单个线程块的单个线程束上。线程束内仅线程 0 读写数据（第 16–23 行），从而避免其他线程的内存请求 (memory request) 干扰延迟测量 (latency measurement)。读取到的值会被加到共享内存 (shared memory)（shared）中，或使用 _threadfence 来确保内存访问完全完成。




The function TestLatency, running on the CPU, resets the warp counter for each SM (Line 34) before launching cuTestLat to measure memory access latency. The MODE parameter specifies whether the measurement mode is for read, write, or read operations through vendor-specified intrinsics.

> 
运行在 CPU 上的函数 TestLatency 会在启动 cuTestLat 测量内存访问延迟之前，重置每个 SM 的 warp 计数器（第 34 行）。MODE 参数指定测量模式是针对读操作、写操作，还是通过厂商指定的内建指令（intrinsics）进行的读操作。




The function TestLatencies measures memory latency values across all pairwise combinations of SMs for a sequence of memory addresses as each factor influences latency results. The first call to TestLatency in TestLatencies (Line 45) measures the latency of fetching data from DRAM and warmup the L2 cache, while the second call (Line 47) specifically measures the L2 cache latencies. The function cudaDeviceReset is called when either sm_1 or sm_2 changes to prevent prior measurements from affecting current results. We do not reset the device for each new address to accelerate the measurement process as, based on our observations, the A100 and H100 GPUs lack prefetch mechanisms.

> 
TestLatencies 函数针对一系列内存地址（memory addresses），在所有流式多处理器（SM）的成对组合（pairwise combinations）下测量内存延迟（memory latency）值，因为每个因素都会影响延迟结果。TestLatencies 中对 TestLatency 的第一次调用（第 45 行）测量从 DRAM 获取数据的延迟并预热（warmup）L2 cache，而第二次调用（第 47 行）则专门测量 L2 cache 延迟。当 sm_1 或 sm_2 发生变化时，会调用 cudaDeviceReset 函数，以防止先前的测量影响当前结果。我们不会为每个新地址重置设备（device）以加速测量过程，因为根据我们的观察，A100 和 H100 GPU 缺乏预取机制（prefetch mechanisms）。




After collecting the dataset using DGNA, we preprocess the data to filter out outliers caused by factors, such as TLB misses, DRAM refreshing. Assume that latencies are only influenced by NUMA architecture, the latency distribution can be modeled as a Gaussian mixture, given by

> 
使用DGNA收集数据集后，我们对数据进行预处理，以过滤由TLB未命中 (TLB miss)、DRAM刷新 (DRAM refresh) 等因素引起的异常值。假设延迟仅受NUMA架构影响，则延迟分布可以建模为高斯混合 (Gaussian mixture)，表示为




$$
p(\text{ lat }) = \mathop{\sum}\limits_{i = 1}^K\pi_i\mathcal{N}\left( \text{ lat } \mid \mu_i,{\sum}_i\right)\tag{1}
$$

> 
$$
p(\text{ lat }) = \mathop{\sum}\limits_{i = 1}^K\pi_i\mathcal{N}\left( \text{ lat } \mid \mu_i,{\sum}_i\right)\tag{1}
$$




where lat represents the latencies, $p(\text{ lat })$ is the probability density function, $K$ is the number of Gaussian components in the mixture, $\pi_i$ denotes the proportion of latencies associated with each NUMA node’s data block access by SMs, $\mu_i$ is the mean latencies for each component, and ${\sum}_i$ is the variance for each Gaussian component.

> 
其中lat表示延迟，$p(\text{ lat })$是概率密度函数，$K$是混合模型中高斯分量的数量，$\pi_i$表示与每个NUMA节点的数据块被SM访问相关的延迟比例，$\mu_i$是每个分量的平均延迟，${\sum}_i$是每个高斯分量的方差。




Since we assume that NUMA architecture is the primary factor influencing latencies, the means $\mu_i$ represent the latencies of different SMs accessing various NUMA nodes, and these may differ. However, we expect the variances ${\sum}_i$ to be similar across different components, as NUMA architecture is assumed to be the main latency factor. During the analysis, we observe that ${\sum}_0$ (the variance for SMs accessing their local NUMA nodes) remains stable, while the variances ${\sum}_i$ for $i > 0$ (representing remote accesses) are more unstable. This is because other factors tend to increase latencies for memory accesses. Therefore, we use ${\sum}_0$ as an approximation for the $\sum$ in other Gaussian components.

> 
由于我们假设NUMA架构是影响延迟的主要因素，均值$\mu_i$表示不同SM访问各个NUMA节点的延迟，而这些延迟可能有所不同。然而，我们预期不同组件的方差${\sum}_i$是相似的，因为NUMA架构被假定为主要的延迟因素。在分析过程中，我们观察到${\sum}_0$（SM访问其本地NUMA节点的方差）保持稳定，而$i > 0$的方差${\sum}_i$（表示远程访问）则更加不稳定。这是因为其他因素往往会增加内存访问的延迟。因此，我们使用${\sum}_0$作为其他高斯分量中$\sum$的近似值。




Since the probability of a Gaussian distribution for values beyond $3 \times \sum$ is small, we remove the outliers by filtering latencies that are larger than $\mu_K + 3 \times \sum$ since outliers tend to be very large. After this filtering, we obtain the final latency dataset. This Gaussian mixture model (GMM) separates latencies from SMs accessing different NUMA nodes, providing a framework to filter out outliers without needing knowledge of varying factors, such as TBL misses, DRAM refreshing, that can differ across GPUs.

> 
由于高斯分布在超过 $3 \times \sum$ 的值上的概率很小，我们通过过滤大于 $\mu_K + 3 \times \sum$ 的 latency 来移除 outliers，因为 outliers 往往非常大。经过此过滤后，我们获得了最终的 latency 数据集。该高斯混合模型 (Gaussian mixture model, GMM) 将来自访问不同 NUMA 节点的 SM 的 latency 分开，提供了一个无需了解诸如 TBL 未命中、DRAM 刷新等在不同 GPU 间可能有所不同的可变因素即可过滤掉 outliers 的框架。




When scaling beyond two NUMA nodes, the latency distribution may become multimodal rather than bimodal, potentially with higher variance. A potential solution can overcome the higher variance through the following steps. First, remove outliers for each address to reduce measurement noise. Second, combine the filtered measurements into a latency vector, where each dimension corresponds to an address-specific latency. In the high-dimensional latency space, memory regions mapped to different NUMA nodes naturally form distinct clusters due to their structural latency differences. Finally, apply a random projection to map the latency vectors into a scalar space, allowing the GMM to remove the outliers further.

> 
当扩展到超过两个 NUMA 节点 (NUMA node) 时，延迟分布 (latency distribution) 可能变为多峰 (multimodal) 而非双峰 (bimodal)，并且可能具有更高的方差 (variance)。一种潜在的解决方案可以通过以下步骤克服较高的方差。首先，对每个地址移除离群值 (outlier)，以降低测量噪声 (measurement noise)。其次，将过滤后的测量值组合为延迟向量 (latency vector)，其中每个维度对应一个特定地址的延迟。在高维延迟空间 (high-dimensional latency space) 中，映射到不同 NUMA 节点的内存区域 (memory region) 由于其结构性延迟差异，会自然形成不同的聚类 (cluster)。最后，应用随机投影 (random projection) 将延迟向量映射到标量空间 (scalar space)，从而使高斯混合模型 (GMM) 能够进一步移除离群值。




### 4.2 NUMA Architecture Topology

DGNA first investigates the NUMA architecture hierarchy within the GPU by analyzing the statistical distribution of memory latency values. We derive the latencies of accessing home and remote NUMA nodes and the possibility of sub-NUMA nodes [4] within the DRAM and L2 NUMA node, based on the Gaussian mixture model. We observe that the mapping between allocated virtual pages and NUMA nodes remains stable after resetting the device (Line 50 in Listing 1). We leverage this stable mapping to remove the effects of virtual memory, thereby unveiling the details of the NUMA architecture. The details of this mapping are illustrated in Section 5.3.

> 
DGNA首先通过分析内存延迟值的统计分布，研究GPU内部的NUMA架构层次结构 (NUMA architecture hierarchy)。我们基于高斯混合模型 (Gaussian mixture model)，推导访问归属 (home) 和远程 (remote) NUMA节点的延迟，以及DRAM和L2 NUMA节点内存在子NUMA节点 (sub-NUMA node) [4] 的可能性。我们观察到，在重置设备后，已分配虚拟页 (virtual page) 与NUMA节点之间的映射保持稳定（清单1第50行）。我们利用这一稳定映射来消除虚拟内存 (virtual memory) 的影响，从而揭示NUMA架构的细节。该映射的细节在第5.3节中说明。




Next, we leverage the latency differences when accessing various DRAM, L2 NUMA and L2 sub-NUMA nodes to analyze the GPU memory topology. Figure 3 illustrates the workflow of DGNA for analyzing NUMA architecture topology. We first generate feature vectors, which consist of latency values for accessing a sequence of memory addresses with all SM pairs.

> 
接下来，我们利用访问不同 DRAM、L2 NUMA 和 L2 sub-NUMA 节点时的延迟差异来分析 GPU 内存拓扑。图 3 展示了 DGNA 分析 NUMA 架构拓扑的工作流程。我们首先生成特征向量，该向量由所有 SM 对访问一系列内存地址的延迟值组成。




![Fig. 3. The workflow for analyzing the NUMA architecture topology. The first step is to generate feature vectors for any pair of SMs accessing data blocks across a sequence of memory addresses at different NUMA levels: DRAM NUMA, L2 NUMA and L2 sub-NUMA. The feature vectors consist of latency values for accessing different memory addresses. The second step is to cluster the feature vectors obtained from DRAM NUMA to L2 sub-NUMA. It maps out the connections within the NUMA architecture, establishing which SMs are associated with specific DRAM, L2 and sub-L2 NUMA nodes.](images/fig03.jpg)

Fig. 3. The workflow for analyzing the NUMA architecture topology. The first step is to generate feature vectors for any pair of SMs accessing data blocks across a sequence of memory addresses at different NUMA levels: DRAM NUMA, L2 NUMA and L2 sub-NUMA. The feature vectors consist of latency values for accessing different memory addresses. The second step is to cluster the feature vectors obtained from DRAM NUMA to L2 sub-NUMA. It maps out the connections within the NUMA architecture, establishing which SMs are associated with specific DRAM, L2 and sub-L2 NUMA nodes.

> 
图3. 分析NUMA架构拓扑的工作流程。第一步是为任意一对SM生成特征向量 (feature vectors)，这对SM在不同NUMA层级（DRAM NUMA、L2 NUMA和L2 sub-NUMA）上沿一系列内存地址访问数据块。特征向量由访问不同内存地址的延迟值组成。第二步是对从DRAM NUMA到L2 sub-NUMA获得的特征向量进行聚类 (cluster)。它绘制出NUMA架构内部的连接关系，确定哪些SM与特定的DRAM、L2和sub-L2 NUMA节点相关联。




Then, DGNA first groups SMs based on the access latencies to DRAM NUMA nodes. This initial grouping is performed since DRAM latencies by each SM can be directly measured, while L2 NUMA nodes that buffer data depend on the SMs that initially access the data, complicating the relationship analysis between SMs and L2.

> 
随后，DGNA首先根据对DRAM NUMA节点的访问延迟对SM进行分组。之所以进行这一初始分组，是因为每个SM的DRAM延迟可以直接测量，而缓冲数据的L2 NUMA节点取决于最初访问数据的SM，这使得SM与L2之间的关系分析变得复杂。




Next, DGNA groups SMs with their corresponding L2 NUMA nodes, further dividing these SMs into smaller groups. This is feasible as SM pairs on the same local NUMA node exhibit different latency characteristics compared to SM pairs on different L2 NUMA nodes. Additionally, for GPUs with sub-NUMA architecture, DGNA further splits SMs into groups corresponding to L2 sub-NUMA nodes [4]. As observed, the L2 sub-NUMA on the H100 employs a memory interleaving scheme, in which data is mapped to different sub-NUMA nodes according to their addresses. By comparing L2 access latencies from different SMs, as measured using the methodology in Listing 1, we can reconstruct the topology of SMs relative to the L2 sub-NUMA nodes.

> 
接下来，DGNA 将流多处理器 (SM) 与其对应的 L2 NUMA 节点 (L2 NUMA node) 分组，并进一步将这些 SM 划分为更小的组。这是可行的，因为位于同一本地 NUMA 节点 (local NUMA node) 上的 SM 对与位于不同 L2 NUMA 节点上的 SM 对相比，表现出不同的延迟特征 (latency characteristics)。此外，对于采用 sub-NUMA 架构 (sub-NUMA architecture) 的 GPU，DGNA 会进一步将 SM 划分为与 L2 sub-NUMA 节点 (L2 sub-NUMA node) 相对应的组 [4]。如观察所示，H100 上的 L2 sub-NUMA 采用内存交错方案 (memory interleaving scheme)，其中数据根据其地址映射到不同的 sub-NUMA 节点 (sub-NUMA node)。通过比较来自不同 SM 的 L2 访问延迟 (L2 access latency)（使用 Listing 1 中的方法测得），我们可以重建 SM 相对于 L2 sub-NUMA 节点的拓扑结构 (topology)。




DGNA uses the K-Means algorithm [3] to automatically analyze and cluster these feature vectors. By incorporating feature vectors that consist of latency measurements across a sequence of memory addresses, DGNA helps mitigate the impact of this variance, enabling more accurate clustering.

> 
DGNA使用K-Means算法[3]自动分析和聚类这些特征向量。通过整合由一系列内存地址上的延迟测量结果构成的特征向量，DGNA有助于减轻这种方差的影响，从而实现更准确的聚类。




Although the current hardware exposes only two NUMA nodes, our methodology is generic and not restricted to this configuration. We agree that future GPUs may expose more than two NUMA nodes, driven by the increasing demand for memory capacity and cache buffering as GPU workloads continue to scale. For environments with multiple NUMA nodes, DGNA can be naturally extended by using latency vectors instead of scalar latency measurements. Specifically, we can first measure a vector of access latencies from different addresses, which are mapped to different NUMA nodes. Next, we could project the latency vectors into a scalar space using a random projection matrix. Utilizing this methodology, DGNA could be extended to scenarios with more than two NUMA nodes without fundamental changes.

> 
尽管当前硬件仅暴露两个 NUMA 节点 (NUMA nodes)，但我们的方法 (methodology) 具有通用性，并不局限于这一配置。我们同意，随着 GPU 工作负载 (GPU workloads) 持续扩展，对内存容量 (memory capacity) 和缓存缓冲 (cache buffering) 的需求不断增长，未来 GPU 可能会暴露两个以上 NUMA 节点。对于具有多个 NUMA 节点的环境，DGNA 可通过使用延迟向量 (latency vectors) 而非标量延迟测量 (scalar latency measurements) 来自然扩展。具体而言，我们可以首先测量来自不同地址的访问延迟 (access latency) 向量，这些地址映射到不同的 NUMA 节点。接下来，我们可以使用随机投影矩阵 (random projection matrix) 将延迟向量投影到标量空间 (scalar space)。利用这一方法 (methodology)，DGNA 可以扩展到具有两个以上 NUMA 节点的场景，而无需根本性改动。




```
 1#define WARMUP_HOME 1
 2#define WARMUP_REMOTE 2
 3#define WARMUP_BOTH 3
 4#define READ_HOME 1
 5#define READ_REMOTE 2
 6#define WRITE_HOME 1
 7#define WRITE_REMOTE 2
 8 template<int MODE>
 9 void WarmUP() \{
      if (MODE == WARMUP_HOME) \{
          TestLatency<TEST_READ>(sm_home, 0);
      \} else if (MODE == WARMUP_REMOTE) \{
          TestLatency<TEST_READ>(sm_remote, 0);
      \} else if (MODE == WARMUP_BOTH) \{
          TestLatency<TEST_READ>(sm_home, 0);
          TestLatency<TEST_READ>(sm_remote, 0);
  \}\}
 8 template<int MODE>
 9void TestWrite() \{
      if (MODE == WRITE_HOME) \{
          TestLatency<TEST_WRITE>(sm_home, 0);
      \} else if (MODE == WRITE_REMOTE) \{
          TestLatency<TEST_WRITE>(sm_remote, 0);
  \}\}
  template<int MODE>
  void ReadAfterWrite() \{
      if (MODE == READ_HOME) \{
          TestLatency<TEST_READ>(sm_home, 0);
      \} else if (MODE == READ_REMOTE) \{
          TestLatency<TEST_READ>(sm_remote, 0);
  \}\}
32 template<int WARMMODE, int WRITEMODE, int READMODE>
  3 void Test(int &lat_write, int &lat_raw) \{
      Warmup<WARMMODE>();
      lat_write = TestWrite<WRITEMODE>();
      lat_raw = ReadAfterWrite<READMODE>();
```

Listing 2. The code to dissect the write mechanisms within GPU's NUMA architecture.

> 
代码清单 2. 剖析 GPU 的 NUMA 架构内写入机制 (write mechanisms) 的代码。




### 4.3 Read and Write Mechanism on L2 NUMA

The read mechanism on GPUs can be divided into four cases, categorized by the types of SMs used to warm up and test latencies of L2 caches. For a given data block, we define two types of SMs, including (1) Home-SM, which is directly connected to the L2 NUMA node, which in turn is directly connected to the DRAM containing the physical page of the data block. (2). Remote-SM., which are not Home-SM for the specific data block. Therefore, we categorize these four types by leveraging Home-SM and Remote-SM for warm-up and measuring the L2 NUMA nodes.

> 
GPU 上的读机制 (read mechanism) 可分为四种情况，分类依据是用于预热 (warm up) 和测试 L2 缓存 (L2 cache) 延迟 (latency) 的 SM 类型。对于给定的数据块 (data block)，我们定义两类 SM，包括：(1) 归属 SM (Home-SM)，它直接连接到 L2 NUMA 节点 (L2 NUMA node)，而该节点又直接连接到包含该数据块物理页 (physical page) 的 DRAM；(2) 远程 SM (Remote-SM)，它们不是该特定数据块的 Home-SM。因此，我们通过利用 Home-SM 和 Remote-SM 进行预热 (warm-up) 并测量 L2 NUMA 节点，来对这四类情况进行分类。




Then we analyze the write mechanism on GPUs. As shown in Listing 2, DGNA tests 12 different cases to measure the write mechanisms. The process involves three steps. (1). L2 cache warmup. DGNA begins by warming up the L2 caches in 3 possible cases: home-SM, remote-SM, or both. (2). Write latency measurement. Once the L2 cache is warmed up, DGNA measures the latencies of writing data to the same memory location. The write operation is tested using two cases: home-SM write or remote-SM write. A longer write latency generally indicates that more NUMA nodes are being updated during the write operation compared to a shorter write latency. 3). Read latency measurement after write (RAW). After the write operation, DGNA tests the latencies of reading the data to analyze which NUMA nodes Manuscript submitted to ACM are updated during the write. Short read latencies indicate that the current NUMA node being accessed is already up to date. All these steps help dissect the impact of write operations on the NUMA architecture, revealing how and where data is updated within the GPU memory subsystem.

> 
接下来，我们分析 GPU 上的写机制 (write mechanism)。如清单 2 (Listing 2) 所示，DGNA 测试 12 种不同情况以测量写机制。该过程包括三个步骤。(1). L2 cache 预热 (L2 cache warmup)。DGNA 首先在 3 种可能情况下预热 L2 cache：归属 SM (home-SM)、远端 SM (remote-SM) 或两者。(2). 写延迟测量 (write latency measurement)。一旦 L2 cache 预热完成，DGNA 测量向同一内存位置写入数据的延迟。写操作通过两种情况测试：归属 SM 写入 (home-SM write) 或远端 SM 写入 (remote-SM write)。与较短的写延迟相比，较长的写延迟通常表明在写操作期间有更多 NUMA 节点 (NUMA nodes) 被更新。3). 写后读延迟测量 (read latency measurement after write, RAW)。写操作之后，DGNA 测试读取数据的延迟，以分析在写入期间哪些 NUMA 节点（Manuscript submitted to ACM）被更新。较短的读延迟表明当前正在访问的 NUMA 节点已经是最新的。所有这些步骤有助于剖析写操作对 NUMA 架构 (NUMA architecture) 的影响，揭示数据在 GPU 内存子系统 (GPU memory subsystem) 内如何以及在哪里被更新。




## 5 Evaluation

In this section, we describe the findings on the A100 and H100. using DGNA.

> 
在本节中，我们描述使用DGNA在A100和H100上的发现。




### 5.1 Experimental Setup

We evaluate DGNA on two modern GPU architectures, A100 [32] and H100 [33]. H100 is the most advanced GPU architecture that can be purchased at the time. The configuration details of A100 and H100 are shown in Table 2. Both GPUs are equipped with 5 HBM stacks, with each stack having 2 memory controllers. Furthermore, both A100 and H100 have 2 L2 NUMA nodes. The transaction size from L2 to L1 is 32B on both the A100 and H100. NVIDIA provides an API to configure the default transaction size from DRAM to L2, and for this evaluation, we set it to the default value of 64B on both A100 and H100 [47].

> 
我们在两种现代 GPU 架构 A100 [32] 和 H100 [33] 上评估 DGNA。H100 是目前可以购买到的最先进的 GPU 架构。A100 和 H100 的配置详情如表 2 所示。两款 GPU 均配备 5 个 HBM 栈，每个栈具有 2 个内存控制器。此外，A100 和 H100 均具有 2 个 L2 NUMA 节点。A100 和 H100 上从 L2 到 L1 的事务大小 (transaction size) 均为 32B。NVIDIA 提供了一个 API 来配置从 DRAM 到 L2 的默认事务大小 (transaction size)，在本次评估中，我们将 A100 和 H100 上的该值均设置为默认值 64B [47]。




Table 2. The architecture configurations for the GPUs evaluated, including A100 [32] and H100 with SXM5 [33].

> 
表2. 所评估GPU的架构配置，包括A100 [32]和搭载SXM5的H100 [33]。




<table><tr><td>GPUs</td><td>A100</td><td>H100 with SXM5</td></tr><tr><td>Architecture</td><td>Ampere</td><td>Hopper</td></tr><tr><td>GPC</td><td>7</td><td>7 or 8</td></tr><tr><td>SM × cores/SM</td><td>108×64</td><td>$132 \times 128$</td></tr><tr><td>L2</td><td>40MiB</td><td>50MiB</td></tr><tr><td>L2 NUMA nodes</td><td>2</td><td>2</td></tr><tr><td>Memory</td><td>40GiB HBM2</td><td>80GiB HBM3</td></tr><tr><td>HBM stack</td><td>5</td><td>5</td></tr><tr><td>Memory Controller</td><td>10 512-bit</td><td>10 512-bit</td></tr></table>

### 5.2 Results of Measuring Latencies

We measures latencies for accessing DRAM and L2 caches. We first demonstrate the distribution of raw data and data after removing outliers on DRAM latencies. Then we analyze the data distribution and give the the average latencies on DRAM, L2 NUMA nodes and L2 sub-NUMA nodes.

> 
我们测量访问 DRAM 和 L2 缓存 (L2 cache) 的延迟。我们首先展示 DRAM 延迟上原始数据与去除离群值 (outliers) 后数据的分布。然后，我们分析数据分布，并给出 DRAM、L2 NUMA 节点 (L2 NUMA node) 和 L2 子 NUMA 节点 (L2 sub-NUMA node) 的平均延迟。




Filtering out outliers. Figure 4a and Figure 4c illustrate the raw latency distributions for DRAM accesses on the A100 and H100, respectively. After filtering out outliers, the refined datasets are shown in Figure 4b and Figure 4d. The raw data on the H100, for example, exhibits some extreme values, leading to a distortion in the mean latencies. These outliers significantly shift the second mean to a higher value, 759 cycles. Although the percentage of outliers is small, their impact on the values is significant. By filtering out these outliers, we obtain more accurate measurements, revealing the true means of accessing each DRAM NUMA node.

> 
过滤异常值。图4a和图4c分别展示了A100和H100上DRAM访问的原始延迟分布。滤除异常值后，精炼数据集如图4b和图4d所示。例如，H100上的原始数据存在一些极端值，导致平均延迟发生畸变。这些异常值显著地将第二个均值推高至759个周期。尽管异常值的比例很小，但它们对数值的影响却很显著。通过滤除这些异常值，我们获得了更准确的测量结果，揭示了访问每个DRAM NUMA节点的真实均值。




DRAM latencies. The DRAM latencies on GPUs exhibit a mixed Gaussian distribution, with two distinct means observed for each architecture: 385 cycles and 546 cycles for the A100, and 554 cycles and 728 cycles for the H100. The mixed Gaussian distribution with two means occurs because, despite the architectural differences, both the Ampere and Hopper GPUs employ a structure with 2 L2 NUMA nodes. Accessing DRAM through a local L2 NUMA node results in lower latencies, while accessing it through a remote L2 NUMA node incurs higher latencies.

> 
DRAM延迟。GPU上的DRAM延迟呈现混合高斯分布，每种架构均观察到两个不同的均值：A100为385个周期和546个周期，H100为554个周期和728个周期。出现具有两个均值的混合高斯分布是因为，尽管存在架构差异，Ampere和Hopper GPU均采用了具有2个L2 NUMA节点的结构。通过本地L2 NUMA节点访问DRAM会导致较低的延迟，而通过远程L2 NUMA节点访问则会带来较高的延迟。




![Fig. 4. The distribution of access latencies for all SMs on GPUs accessing all DRAM NUMA nodes follows a mixed Gaussian distribution for both the A100 and H100 GPUs. These latencies are clusterred around two central values: $385\mathrm{cycles}(\mu_0)$ and $546\mathrm{cycles}(\mu_1)$ for the A100, and 554 cycles $(\mu_0)$ and 728 cycles $(\mu_1)$ for the H100 after removing outliers.](images/fig04.jpg)

Fig. 4. The distribution of access latencies for all SMs on GPUs accessing all DRAM NUMA nodes follows a mixed Gaussian distribution for both the A100 and H100 GPUs. These latencies are clusterred around two central values: $385\mathrm{cycles}(\mu_0)$ and $546\mathrm{cycles}(\mu_1)$ for the A100, and 554 cycles $(\mu_0)$ and 728 cycles $(\mu_1)$ for the H100 after removing outliers.

> 
图 4. 在 A100 和 H100 GPU 上，所有 SM (streaming multiprocessor) 访问所有 DRAM NUMA 节点 (DRAM NUMA node) 的访问延迟 (access latency) 分布均服从混合高斯分布 (mixed Gaussian distribution)。去除离群值 (outlier) 后，这些延迟聚集在两个中心值 (central value) 附近：A100 为 $385\mathrm{cycles}(\mu_0)$ 和 $546\mathrm{cycles}(\mu_1)$，H100 为 554 cycles $(\mu_0)$ 和 728 cycles $(\mu_1)$。




![Fig. 5. The latency distribution for all SMs accessing all L2 NUMA nodes, after removing outliers, follows a mixed Gaussian distribution on both the A100 and H100 GPUs. The access cycles cluster around two central values: 218 cycles $(\mu_0)$ and 379 cycles $(\mu_1)$ for the A100, and 295 cycles $(\mu_0)$ and 470 cycles $(\mu_1)$ for the H100. The distribution of latencies on the H100 demonstrates that there are sub-NUMA nodes within the local NUMA node.](images/fig05.jpg)

Fig. 5. The latency distribution for all SMs accessing all L2 NUMA nodes, after removing outliers, follows a mixed Gaussian distribution on both the A100 and H100 GPUs. The access cycles cluster around two central values: 218 cycles $(\mu_0)$ and 379 cycles $(\mu_1)$ for the A100, and 295 cycles $(\mu_0)$ and 470 cycles $(\mu_1)$ for the H100. The distribution of latencies on the H100 demonstrates that there are sub-NUMA nodes within the local NUMA node.

> 
图 5. 去除异常值后，所有 SM 访问所有 L2 NUMA 节点 (L2 NUMA node) 的延迟分布 (latency distribution) 在 A100 和 H100 GPU 上均服从混合高斯分布 (mixed Gaussian distribution)。访问周期集中在两个中心值附近：A100 为 218 个周期 \((\mu_0)\) 和 379 个周期 \((\mu_1)\)，H100 为 295 个周期 \((\mu_0)\) 和 470 个周期 \((\mu_1)\)。H100 上的延迟分布表明，本地 NUMA 节点 (local NUMA node) 内存在子 NUMA 节点 (sub-NUMA node)。




L2 latencies. In Figure 5a, we observe that the latency distribution, after removing outliers, for the A100 follows a mixed Gaussian distribution, whose latencies are around 218 cycles and 379 cycles. For the H100, however, the latency distribution diverges from that of the A100, suggesting the presence of sub-NUMA nodes within the L2 cache. The average latencies for accessing local and remote NUMA nodes of the L2 cache on the H100 are 295 cycles and 470 cycles, respectively.

> 
L2 延迟 (L2 latencies)。在图 5a 中，我们观察到，去除离群值后，A100 的延迟分布 (latency distribution) 服从混合高斯分布 (mixed Gaussian distribution)，其延迟约为 218 个周期和 379 个周期。然而，H100 的延迟分布与 A100 的不同，表明 L2 缓存 (L2 cache) 内存在子 NUMA 节点 (sub-NUMA nodes)。H100 上访问 L2 缓存的本地和远程 NUMA 节点 (local and remote NUMA nodes) 的平均延迟分别为 295 个周期和 470 个周期。




L2 sub-NUMA latencies On the H100, L2 latencies when accessing the local NUMA node show a mixed Gaussian distribution, while the A100 follows a single Gaussian distribution, as shown in Figure 7. For the H100, the memory latency values exhibit two mean values, 280 cycles and 312 cycles. We attribute this to the larger L2 cache size of the H100 (50 MiB) compared to the A100 (40 MiB), leading NVIDIA to implement a sub-NUMA microarchitecture within the local NUMA node on H100. Additionally, the latency overhead for accessing a remote sub-NUMA node is minimal, approximately 32 cycles.

> 
L2 子 NUMA 延迟 在 H100 上，访问本地 NUMA 节点时的 L2 延迟呈现混合高斯分布，而 A100 则遵循单一高斯分布，如图 7 所示。对于 H100，内存延迟值呈现出两个均值，分别为 280 个周期和 312 个周期。我们将此归因于 H100 的 L2 缓存大小（50 MiB）大于 A100（40 MiB），导致 NVIDIA 在 H100 的本地 NUMA 节点内实现了子 NUMA 微架构。此外，访问远程子 NUMA 节点的延迟开销极小，约为 32 个周期。




RTX 5090 We further apply DGNA to the RTX 5090, which is a desktop GPU based on the Blackwell architecture and released in January 2025. As shown in Figure 6, DGNA reveals that the RTX 5090 employs a single L2 cache partition, Manuscript submitted to ACM in contrast to the H100 and A100, which feature multiple L2 partitions. In addition, DGNA enables more accurate measurement of DRAM latencies by effectively filtering out outliers.

> 
RTX 5090 我们进一步将 DGNA 应用于 RTX 5090，这是一款基于 Blackwell 架构、于 2025 年 1 月发布的桌面级 GPU。如图 6 所示，DGNA 揭示 RTX 5090 采用单一 L2 缓存分区，Manuscript submitted to ACM，这与具有多个 L2 分区的 H100 和 A100 形成对比。此外，DGNA 通过有效滤除异常值，能够更准确地测量 DRAM 延迟。




![Fig. 6. The distribution of access latencies for all SMs on GPUs accessing all DRAM NUMA nodes follows a Gaussian distribution for RTX 5090. These latencies are clusterred around a single central value: 922 cycles for the RTX 5090 after removing outliers.](images/fig06.jpg)

Fig. 6. The distribution of access latencies for all SMs on GPUs accessing all DRAM NUMA nodes follows a Gaussian distribution for RTX 5090. These latencies are clusterred around a single central value: 922 cycles for the RTX 5090 after removing outliers.

> 
图 6. RTX 5090 上所有 SM 访问所有 DRAM NUMA 节点的访问延迟分布遵循高斯分布 (Gaussian distribution)。去除异常值后，这些延迟聚集在单一中心值附近：RTX 5090 为 922 个周期。




![Fig. 7. The latency distribution for all SMs accessing their local L2 NUMA nodes on the H100 follows a mixed Gaussian distribution, while on the A100 follows a Gaussian distribution. The mean latency values are 280 cycles $(\mu_0)$ and 312 cycles $(\mu_1)$ , respectively, representing the two main latency groups within the local L2 NUMA access pattern for L2 sub-NUMA nodes on the H100.](images/fig07.jpg)

Fig. 7. The latency distribution for all SMs accessing their local L2 NUMA nodes on the H100 follows a mixed Gaussian distribution, while on the A100 follows a Gaussian distribution. The mean latency values are 280 cycles $(\mu_0)$ and 312 cycles $(\mu_1)$ , respectively, representing the two main latency groups within the local L2 NUMA access pattern for L2 sub-NUMA nodes on the H100.

> 
图7. H100上所有SM访问其本地L2 NUMA节点的延迟分布遵循混合高斯分布，而A100上则遵循高斯分布。平均延迟值分别为280个周期 $(\mu_0)$ 和312个周期 $(\mu_1)$，分别代表H100上L2子NUMA节点本地L2 NUMA访问模式中的两个主要延迟组。




### 5.3 NUMA Architecture Topology

We next investigate the collected latency data to reveal the NUMA architecture and the correlations between DRAM and L2 NUMA nodes with the SMs on the A100 and H100.

> 
接下来，我们研究收集到的延迟数据，以揭示A100和H100上的NUMA架构，以及DRAM和L2 NUMA节点与SM之间的相关性。




DRAM NUMA Architecture. We derive the relationship between GPU cores (SMs) and DRAM NUMA nodes on both A100 and H100 GPUs. Our analysis demonstrates two different patterns in relation to DRAM NUMA nodes.

> 
DRAM NUMA 架构。我们推导了 A100 和 H100 GPU 上 GPU 核心 (SM) 与 DRAM NUMA 节点之间的关系。我们的分析展示了与 DRAM NUMA 节点相关的两种不同模式。




Figure 8 demonstrates the NUMA allocation mechanisms on the A100 and H100. Each SMs on GPUs that access data from their local DRAM NUMA node exhibit lower memory latency values compared to those accessing data from a remote NUMA node. On the A100, the allocation alternates every 8KB, where each 8KB portion corresponds to a specific NUMA node. On the H100, The NUMA memory is allocated based on a formula that determines the allocation pattern by address offset. The formula is $ID_{NUMA} = \left\lfloor \frac{x + 1 - H(x - 8)}{2}\right\rfloor {\;\operatorname{mod}\;2}$ where $x = \left\lfloor \frac{\text{ address }{\;\operatorname{mod}\;64KB}}{4KB}\right\rfloor$ and $\mathrm{H}(\mathrm{x} - 8)$ is the Heaviside step function $H(x - 8) = \left\{ \begin{array}{ll} 1, & x \geq 8 \\  0, & x < 8 \end{array}\right.$ .

> 
图 8 展示了 A100 和 H100 上的非一致性内存访问 (NUMA) 分配机制。GPU 上每个从其本地 DRAM NUMA 节点访问数据的流多处理器 (streaming multiprocessor, SM)，与从远程 NUMA 节点访问数据的 SM 相比，表现出更低的内存延迟值。在 A100 上，分配每 8KB 交替一次，其中每个 8KB 部分对应一个特定的 NUMA 节点。在 H100 上，NUMA 内存根据一个按地址偏移确定分配模式的公式进行分配。公式为 $ID_{NUMA} = \left\lfloor \frac{x + 1 - H(x - 8)}{2}\right\rfloor {\;\operatorname{mod}\;2}$，其中 $x = \left\lfloor \frac{\text{ address }{\;\operatorname{mod}\;64KB}}{4KB}\right\rfloor$，且 $\mathrm{H}(\mathrm{x} - 8)$ 是 Heaviside 阶跃函数 (Heaviside step function) $H(x - 8) = \left\{ \begin{array}{ll} 1, & x \geq 8 \\  0, & x < 8 \end{array}\right.$。




Furthermore, we group DRAM NUMA portions and the corresponding GPU cores using K-Means and the feature vectors. Table 3 demonstrates that on the A100, 46 SMs are assigned to DRAM NUMA node 0 and 62 SMs are assigned to DRAM NUMA node 1. On the H100, both DRAM NUMA nodes have 66 corresponding SMs.

> 
此外，我们使用K-Means和特征向量将DRAM NUMA部分与对应的GPU核心进行分组。表3表明，在A100上，46个SM被分配给DRAM NUMA节点0，62个SM被分配给DRAM NUMA节点1。在H100上，两个DRAM NUMA节点均有66个对应的SM。




This result demonstrates the differences between the A100 and H100 in handling die manufacturing errors. NVIDIA employs the floorsweeping technique [9] to salvage imperfect dies by disabling defective hardware blocks. According to NVIDIA's official documentation [32, 33], the GA100 full GPU consists of 128 SMs, whereas the GH100 full GPU

> 
这一结果展示了A100与H100在处理裸片制造误差 (die manufacturing errors) 方面的差异。英伟达采用floor sweeping技术 (floorsweeping technique) [9]，通过禁用有缺陷的硬件模块来挽救不完美的裸片。根据英伟达官方文档 [32, 33]，GA100完整GPU (full GPU) 由128个SM组成，而GH100完整GPU




Table 3. The corresponding relationship between GPU cores and NUMA memory partitions for A100 and H100. We utilize $ID_{SM}$ to represent the SM ID. On the A100, we summarize the distribution of SMs using $X = {ID}_{SM}$ mod 14. On the H100, we use $\mathrm{Y} = \mathrm{ID}_{\mathrm{SM}}$ mod 16 when $\mathrm{ID}_{\mathrm{SM}} < 62$ , and $\mathrm{Z} = (\mathrm{ID}_{\mathrm{SM}} - 62) {\;\operatorname{mod}\;14}$ when $62 \leq \mathrm{ID}_{\mathrm{SM}} < 120$ . The number of corresponding SMs for each NUMA node is 62 and 46 for the A100, which is imbalanced, whereas it is 66 and 66 for the H100, which is balanced. features 144 SMs. The A100 appears to combine two dies with different defective rates, while the H100 utilizes two dies with similar rates. This implies that NVIDIA improved the technique on the H100 to reduce the die defective rate compared to the A100.

> 
表 3. A100 和 H100 的图形处理器 (GPU) 核心 (GPU core) 与非一致内存访问 (NUMA) 内存分区 (memory partition) 之间的对应关系。我们使用 $ID_{SM}$ 表示流式多处理器 (SM) ID。在 A100 上，我们使用 $X = {ID}_{SM}$ mod 14 总结 SM 的分布。在 H100 上，当 $\mathrm{ID}_{\mathrm{SM}} < 62$ 时，我们使用 $\mathrm{Y} = \mathrm{ID}_{\mathrm{SM}}$ mod 16，而当 $62 \leq \mathrm{ID}_{\mathrm{SM}} < 120$ 时，使用 $\mathrm{Z} = (\mathrm{ID}_{\mathrm{SM}} - 62) {\;\operatorname{mod}\;14}$。A100 每个 NUMA 节点对应的 SM 数量分别为 62 和 46，这不均衡；而 H100 分别为 66 和 66，这均衡。具备 144 个 SM。A100 似乎组合了两个缺陷率 (defective rate) 不同的裸片 (die)，而 H100 使用两个缺陷率相似的裸片。这意味着，与 A100 相比，NVIDIA 改进了 H100 上的技术，以降低裸片缺陷率。




<table><tr><td>GPUs</td><td>DRAM NUMA Node 0</td><td>DRAM NUMA Node 1</td></tr><tr><td rowspan="2">A100</td><td>$0 \leq X < 2$</td><td>$2 \leq X < 6$</td></tr><tr><td>$6 \leq X < 12$</td><td>$12 \leq X < 14$</td></tr><tr><td rowspan="5">H100</td><td>$0 \leq Y < 2$</td><td>$2 \leq Y < 8$</td></tr><tr><td>$8 \leq Y < 14$</td><td>$14 \leq Y < 16$</td></tr><tr><td>$8 \leq Z < 14$</td><td>$0 \leq Z < 8$</td></tr><tr><td>$120 \leq ID_{SM} < 122$</td><td>$122 \leq ID_{SM} < 124$</td></tr><tr><td>$124 \leq ID_{SM} < 132$</td><td></td></tr></table>

![Fig. 8. We measure the latency feature vectors by accessing consecutive memory addresses through DRAM NUMA nodes. $SM_i$ indicates the SM whose ID is $i$ . The dots are marked as blue if they are close to the average latency of the local DRAM NUMA node, and as red if they are close to the average latency of the remote DRAM NUMA node.](images/fig08.jpg)

Fig. 8. We measure the latency feature vectors by accessing consecutive memory addresses through DRAM NUMA nodes. $SM_i$ indicates the SM whose ID is $i$ . The dots are marked as blue if they are close to the average latency of the local DRAM NUMA node, and as red if they are close to the average latency of the remote DRAM NUMA node.

> 
图 8. 我们通过访问连续的内存地址并经由 DRAM NUMA 节点 (DRAM NUMA node) 来测量延迟特征向量 (latency feature vectors)。$SM_i$ 表示 ID 为 $i$ 的流式多处理器 (SM)。若这些点接近本地 DRAM NUMA 节点 (DRAM NUMA node) 的平均延迟，则标记为蓝色；若接近远程 DRAM NUMA 节点 (DRAM NUMA node) 的平均延迟，则标记为红色。




L2 NUMA architecture. We then utilize the feature vectors of L2 NUMA nodes to further cluster groups. However, we find that the results are identical to those obtained from clustering based on DRAM NUMA nodes. We conclude that L2 and DRAM are directly connected, and the information transfer between them occurs through the connections between L2 NUMA nodes. As a result, L2 NUMA nodes cannot further split SMs into smaller groups.

> 
L2 NUMA 架构。随后，我们利用 L2 NUMA 节点的特征向量进一步对分组进行聚类。然而，我们发现其结果与基于 DRAM NUMA 节点聚类所得的结果完全相同。我们得出结论：L2 与 DRAM 直接相连，二者之间的信息传递通过 L2 NUMA 节点之间的连接进行。因此，L2 NUMA 节点无法进一步将 SM 划分为更小的组。




Another piece of evidence supporting this conclusion is the latency gap between fetching data from the local L2 NUMA node versus a remote NUMA node, which is 161 cycles and 174 cycles for the A100 and H100, respectively. Meanwhile, the overhead for SMs accessing remote L2 NUMA nodes is 161 cycles for the A100 and 175 cycles for the Manuscript submitted to ACM H100. This Network-on-Chip (NoC) overhead is similar to the L2 and DRAM latency for SMs accessing remote NUMA nodes, suggesting that the same wires are used for both.

> 
支持这一结论的另一项证据是，从本地L2 NUMA节点获取数据与从远程NUMA节点获取数据的延迟差距，对于A100和H100分别为161个周期和174个周期。同时，SM访问远程L2 NUMA节点的开销在A100上为161个周期，在H100上为175个周期（稿件已提交至ACM）。这种片上网络（NoC）开销与SM访问远程NUMA节点时的L2和DRAM延迟相近，表明两者使用的是相同的线路。




![Fig. 9. Accessing consecutive memory addresses to derive the L2 NUMA node information. For measuring L2 latency within the same NUMA node, $SM_0$ fetches data into the L2 cache and then $SM_1$ is used to measure L2 latencies. To assess latency across different NUMA nodes, $SM_0$ fetches the data, but $SM_2$ is used to measure L2 latencies. The dots are marked as blue if they are close to the local L2 NUMA latency, and as red if they are close to the remote L2 NUMA latency.](images/fig09.jpg)

Fig. 9. Accessing consecutive memory addresses to derive the L2 NUMA node information. For measuring L2 latency within the same NUMA node, $SM_0$ fetches data into the L2 cache and then $SM_1$ is used to measure L2 latencies. To assess latency across different NUMA nodes, $SM_0$ fetches the data, but $SM_2$ is used to measure L2 latencies. The dots are marked as blue if they are close to the local L2 NUMA latency, and as red if they are close to the remote L2 NUMA latency.

> 
图 9. 访问连续的内存地址 (memory addresses) 以推导 L2 NUMA 节点 (node) 信息。为了测量同一 NUMA 节点内的 L2 延迟 (latency)，$SM_0$ 将数据取入 L2 缓存 (cache)，然后使用 $SM_1$ 测量 L2 延迟。为了评估跨不同 NUMA 节点的延迟，由 $SM_0$ 取数据，但使用 $SM_2$ 测量 L2 延迟。若点接近本地 L2 NUMA 延迟，则标记为蓝色；若接近远程 L2 NUMA 延迟，则标记为红色。




![Fig. 10. The sub-NUMA information is obtained by accessing consecutive memory addresses using different SMs to warm up and measure L2 latencies. Our findings reveal that the H100 contains sub-NUMA L2 nodes within each L2 local NUMA node. We mark the dots as blue if they are close to the average latency of the local sub-NUMA node, and as red if they are close to the average latency of the remote sub-NUMA node. The results indicate that the first $2\mathrm{\;KB}$ of memory addresses exhibit high latency in (a) but low latency in (b), followed by alternating between these two patterns](images/fig10.jpg)

Fig. 10. The sub-NUMA information is obtained by accessing consecutive memory addresses using different SMs to warm up and measure L2 latencies. Our findings reveal that the H100 contains sub-NUMA L2 nodes within each L2 local NUMA node. We mark the dots as blue if they are close to the average latency of the local sub-NUMA node, and as red if they are close to the average latency of the remote sub-NUMA node. The results indicate that the first $2\mathrm{\;KB}$ of memory addresses exhibit high latency in (a) but low latency in (b), followed by alternating between these two patterns

> 
图 10. 子NUMA (sub-NUMA) 信息是通过让不同流式多处理器 (SM) 访问连续内存地址 (consecutive memory addresses) 来预热并测量 L2 延迟 (L2 latency) 而获得的。我们的发现表明，H100 在每个 L2 本地 NUMA 节点 (L2 local NUMA node) 内都包含子NUMA L2 节点 (sub-NUMA L2 node)。如果这些点接近本地子NUMA节点 (local sub-NUMA node) 的平均延迟 (average latency)，我们将其标记为蓝色；如果接近远程子NUMA节点 (remote sub-NUMA node) 的平均延迟，则标记为红色。结果表明，前 $2\mathrm{\;KB}$ 个内存地址在 (a) 中表现出高延迟 (high latency)，但在 (b) 中表现出低延迟 (low latency)，随后在这两种模式之间交替。




L2 sub-NUMA architecture. Figure 10 presents the results of using $SM_0$ to warm up the L2 cache, followed by measuring L2 access latency from both $SM_0$ and $SM_8$ . Since the L1 cache is flushed after kernel execution, all these measurements reflect L2 latency. Specifically, the latency to access the local sub-NUMA node is lower than that for accessing the remote sub-NUMA node, indicating that SM 0 and SM 8 are connected to different sub-NUMA nodes.

> 
L2子NUMA架构。图10展示了使用$SM_0$预热L2缓存，随后从$SM_0$和$SM_8$分别测量L2访问延迟的结果。由于内核执行后L1缓存被刷新，所有这些测量结果反映的都是L2延迟。具体而言，访问本地子NUMA节点的延迟低于访问远端子NUMA节点的延迟，这表明SM 0和SM 8连接到了不同的子NUMA节点。




We further cluster SMs into four groups based on their relationship with sub-NUMA nodes, as shown in Table 4. Next, we use the thread block cluster on the H100 to analyze the SM IDs. Our analysis reveals that SMs connected to the same sub-NUMA node always belong to two GPU processing clusters (GPCs), indicating that two GPCs are connected to each sub-NUMA node on the H100. Table 4 also illustrates that SMs within each L2 NUMA node are still imbalanced, 32 or 34 SMs per sub NUMA node. We conclude that this imbalance arises because GPCs are composed of texture processing clusters, each of which contains two SMs. As a result, no sub-NUMA node can be connected to exactly 33 SMs.

> 
我们根据 SM 与子 NUMA 节点 (sub-NUMA node) 的关系，进一步将 SM 聚类为四组，如表 4 所示。接下来，我们使用 H100 上的线程块簇 (thread block cluster) 来分析 SM ID。我们的分析表明，连接到同一子 NUMA 节点的 SM 总是属于两个 GPU 处理簇 (GPU processing clusters, GPCs)，这表明在 H100 上，每个子 NUMA 节点连接两个 GPC。表 4 还表明，每个 L2 NUMA 节点内的 SM 仍然不均衡，每个子 NUMA 节点有 32 或 34 个 SM。我们得出结论，这种不均衡是因为 GPC 由纹理处理簇 (texture processing clusters) 组成，而每个纹理处理簇包含两个 SM。因此，没有任何子 NUMA 节点能够恰好连接 33 个 SM。




![Fig. 11. The mechanism of GPUs to read data on L2 NUMA includes 3 cases: (a). The home-SM warms up the local NUMA node, and another home-SM accesses it. (b). The remote-SM warms up both the local and remote NUMA nodes, and the home-SM accesses it. Remote-SM with remote-SM is similar to this case. (c). The home-SM warms up only the local NUMA node, and the remote-SM accesses it.](images/fig11.jpg)

Fig. 11. The mechanism of GPUs to read data on L2 NUMA includes 3 cases: (a). The home-SM warms up the local NUMA node, and another home-SM accesses it. (b). The remote-SM warms up both the local and remote NUMA nodes, and the home-SM accesses it. Remote-SM with remote-SM is similar to this case. (c). The home-SM warms up only the local NUMA node, and the remote-SM accesses it.

> 
图11. GPU读取L2 NUMA上数据的机制包括3种情况：(a). 本地SM (home-SM) 预热本地NUMA节点 (local NUMA node)，另一个本地SM访问它。(b). 远程SM (remote-SM) 同时预热本地和远程NUMA节点 (remote NUMA node)，本地SM访问它。远程SM与远程SM的情况与此类似。(c). 本地SM仅预热本地NUMA节点，远程SM访问它。




Table 4. The corresponding relationship between SMs and NUMA/sub-NUMA nodes on the H100 reveals that SMs connected to a sub-NUMA node belong to one of the two GPCs. This indicates that GPCs are the fundamental units responsible for connecting to sub-NUMA nodes.

> 
表4. H100上SM与NUMA/子NUMA节点之间的对应关系揭示，连接至一个子NUMA节点的SM属于两个GPC之一。这表明GPC是负责连接至子NUMA节点的基本单元。




<table><tr><td>NUMA</td><td>sub-NUMA</td><td>#SM</td><td>GPC</td><td>SM ID</td></tr><tr><td rowspan="4">NUMA 0</td><td rowspan="2">sub-NUMA 0</td><td rowspan="2">32</td><td>$GPC_0$</td><td>2,3,18,19,34,35,50,51,64,65,78,79,92,93,106,107.</td></tr><tr><td>$GPC_1$</td><td>4, 5, 20, 21, 36, 37, 52, 53, 66, 67, 80, 81, 94, 95, 108, 109.</td></tr><tr><td rowspan="2">sub-NUMA 1</td><td rowspan="2">34</td><td>$GPC_2$</td><td>6, 7, 22, 23, 38, 39, 54, 55, 68, 69, 82, 83, 96, 97, 110, 111.</td></tr><tr><td>$GPC_3$</td><td>14, 15, 30, 31, 46, 47, 62, 63, 76, 77, 90, 91, 104, 105, 118, 119, 122, 123.</td></tr><tr><td rowspan="4">NUMA 1</td><td rowspan="2">sub-NUMA 2</td><td rowspan="2">34</td><td>$GPC_4$</td><td>0, 1, 16, 17, 32, 33, 48, 49, 124, 125, 126, 127, 128, 129, 130, 131.</td></tr><tr><td>$GPC_5$</td><td>12, 13, 28, 29, 44, 45, 60, 61, 74, 75, 88, 89, 102, 103, 116, 117, 120, 121.</td></tr><tr><td rowspan="2">sub-NUMA 3</td><td rowspan="2">32</td><td>$GPC_6$</td><td>8, 9, 24, 25, 40, 41, 56, 57, 70, 71, 84, 85, 98, 99, 112, 113.</td></tr><tr><td>$GPC_7$</td><td>10, 11, 26, 27, 42, 43, 58, 59, 72, 73, 86, 87, 100, 101, 114, 115.</td></tr></table>

### 5.4 Read and write mechanisms on the L2 NUMA

We then analyze the read and write mechanism on the L2 NUMA. Using the NUMA allocation results in ??, we can control the home, remote SM, L2 and DRAMs.

> 
随后，我们分析L2 NUMA上的读写机制。利用??中的NUMA分配结果，我们可以控制归属SM、远程SM、L2和DRAM。




Read operations. As shown in Figure 9, Since $SM_2$ resides on the same L2 NUMA node as $SM_1$ , their L2 access latencies are similar, both being close to 218 cycles for the A100 and 295 cycles for the H100.

> 
读操作 (read operations)。如图 9 所示，由于 $SM_2$ 与 $SM_1$ 位于同一个 L2 NUMA 节点 (L2 NUMA node) 上，它们的 L2 访问延迟 (L2 access latency) 相近，两者均接近 A100 的 218 个周期 (cycles) 和 H100 的 295 个周期 (cycles)。




Moreover, we observe that L2 access latency varies across addresses when accessed by $SM_2$ . Comparing these results with Figure 8, we find that the L2 access latency matches that of a local L2 NUMA node when the SM warms up the L2 cache using data from a remote DRAM NUMA node. In contrast, when the data originates from the local DRAM NUMA node, the observed L2 access latency is closer to that of a remote L2 NUMA node.

> 
此外，我们观察到，当由 $SM_2$ 访问时，L2 访问延迟 (L2 access latency) 会随地址而变化。将这些结果与图 8 进行比较，我们发现，当 SM 使用来自远程 DRAM NUMA 节点 (remote DRAM NUMA node) 的数据预热 L2 cache (warm up the L2 cache) 时，L2 访问延迟与本地 L2 NUMA 节点 (local L2 NUMA node) 的 L2 访问延迟相匹配。相反，当数据源自本地 DRAM NUMA 节点 (local DRAM NUMA node) 时，观察到的 L2 访问延迟更接近远程 L2 NUMA 节点 (remote L2 NUMA node) 的 L2 访问延迟。




We conclude that the read mechanism on L2 NUMA of both the A100 and H100 operate as shown in Figure 11. There are 3 cases for L2 NUMA nodes reading data. (1). As shown in Figure 11a, the home-SM warms up only the local L2 NUMA node, and another home-SM accesses it, resulting in L2 access latency similar to that of accessing Manuscript submitted to ACM the local NUMA node. (2). As shown in Figure 11b, the home-SM warms up only the local NUMA node, and the remote-SM accesses it, resulting in L2 access latency similar to that of accessing the remote NUMA node. (3). As shown in Figure 11c, the remote-SM warms up both the local and remote NUMA nodes, the latency of both remote-SM and home-SM accessing data block is similar to that of accessing the local NUMA node.

> 
我们得出结论：A100 和 H100 上 L2 NUMA 的读取机制 (read mechanism) 均如图 11 所示运行。L2 NUMA 节点 (L2 NUMA node) 读取数据存在 3 种情况。(1) 如图 11a 所示，主端 SM (home-SM) 仅预热本地 L2 NUMA 节点，另一个主端 SM 访问该节点，导致 L2 访问延迟 (L2 access latency) 与访问 Manuscript submitted to ACM 本地 NUMA 节点时相似。(2) 如图 11b 所示，主端 SM 仅预热本地 NUMA 节点，远端 SM (remote-SM) 访问该节点，导致 L2 访问延迟与访问远程 NUMA 节点时相似。(3) 如图 11c 所示，远端 SM 同时预热本地和远程 NUMA 节点，远端 SM 与主端 SM 访问数据块 (data block) 的延迟均与访问本地 NUMA 节点时相似。




We also notice that, on both the A100 or H100, the L1 cache is flushed after the kernel finishes executing, but the data inside the L2 NUMA node remains. When utilizing the same SM to warm up and measure data, the results are similar to those of accessing the local L2 NUMA node.

> 
我们还注意到，在A100和H100上，内核 (kernel) 执行完毕后L1缓存 (L1 cache) 会被刷新，但L2 NUMA节点 (L2 NUMA node) 内的数据仍然保留。当使用同一个SM对数据进行预热和测量时，结果与访问本地L2 NUMA节点相似。




Table 5. The results of Listing 2 measure the write mechanism of GPUs on L2 NUMA nodes. The warmup phase includes three different cases: warmup by home-SM, remote-SM, and both. We test writes by home-SM and remote-SM under after warmup. Subsequently, we measure the latency of read-after-write for both home-SM and remote-SM. The results reveal four patterns on both the A100 and H100, indicating that home-SM always writes to the local NUMA node if there is a cache hit. Remote-SM only updates the remote-NUMA if and only if the remote-NUMA cache hits, otherwise it updates all L2 NUMA nodes.

> 
表 5. 代码清单 2 (Listing 2) 的结果测量了 GPU 在 L2 NUMA 节点 (L2 NUMA node) 上的写机制 (write mechanism)。预热阶段 (warmup phase) 包括三种不同情况：由本地 SM (home-SM)、远程 SM (remote-SM) 以及两者共同预热。随后，我们测试预热后由本地 SM 和远程 SM 执行的写操作。接着，我们测量本地 SM 和远程 SM 的写后读 (read-after-write) 延迟 (latency)。结果表明，A100 和 H100 上均呈现四种模式，表明若发生缓存命中 (cache hit)，本地 SM 始终写入本地 NUMA 节点。远程 SM 当且仅当远程 NUMA (remote-NUMA) 缓存命中时，才更新该远程 NUMA；否则，它会更新所有 L2 NUMA 节点。




<table><tr><td rowspan="2">Warmup Write</td><td colspan="2">Home-SM</td><td colspan="2">Remote-SM</td><td colspan="2">Both</td></tr><tr><td>Home-SM</td><td>Remote-SM</td><td>Home SM</td><td>Remote-SM</td><td>Home-SM</td><td>Remote-SM</td></tr><tr><td>A100-Write</td><td>281</td><td>425</td><td>385</td><td>407</td><td>411</td><td>446</td></tr><tr><td>A100-RAW-Home-SM</td><td>223</td><td>209</td><td>223</td><td>365</td><td>205</td><td>208</td></tr><tr><td>A100-RAW-Remote-SM</td><td>388</td><td>205</td><td>384</td><td>206</td><td>366</td><td>205</td></tr><tr><td>H100-Write</td><td>426</td><td>595</td><td>502</td><td>591</td><td>556</td><td>594</td></tr><tr><td>H100-RAW-Home-SM</td><td>281</td><td>299</td><td>279</td><td>472</td><td>301</td><td>297</td></tr><tr><td>H100-RAW-Remote-SM</td><td>444</td><td>295</td><td>447</td><td>295</td><td>473</td><td>298</td></tr></table>

Write operations. The results, as shown in Table 5, present the write latency for different cases on the A100 and H100. These cases include: (a) whether the data is inside all L2 NUMA nodes or only in the local or remote L2 NUMA node, and (b) the location of the data inside DRAM, either in the SM's local DRAM NUMA node or in the remote DRAM NUMA node. Additionally, Table 5 presents the read latencies following a write, considering two different cases on the A100 and H100: (a) reading using the home SM, and (b) reading using the remote SM.

> 
写操作 (Write operations)。如表 5 所示，结果给出了 A100 和 H100 上不同情形下的写延迟 (write latency)。这些情形包括：(a) 数据是位于所有 L2 NUMA 节点 (L2 NUMA nodes) 中，还是仅位于本地或远程 L2 NUMA 节点中；(b) 数据在 DRAM 中的位置，即位于该流式多处理器 (SM) 的本地 DRAM NUMA 节点 (DRAM NUMA node) 中，还是位于远程 DRAM NUMA 节点中。此外，表 5 还给出了写操作之后的读延迟 (read latencies following a write)，并考虑 A100 和 H100 上的两种不同情形：(a) 使用归属 SM (home SM) 读取；(b) 使用远程 SM (remote SM) 读取。




In the case of Home-SM (Warmup)-Home-SM (Write), the home SM fetches data only into the local NUMA node, resulting in the lowest write latency, as it only needs to update the local NUMA node. When the home SM reloads the data from the local NUMA node, the latency remains low for Home-SM (RAW). However, for Remote-SM (RAW), the remote NUMA node does not buffer this cache block, leading to a high latency for the remote SM. For Home-SM (Warmup)-Remote-SM (Write), the remote SM updates all L2 NUMA nodes. Subsequently, when SMs reload the data from the L2 caches, the latency remains low for both Home-SM (RAW) and Remote-SM (RAW).

> 
在Home-SM (Warmup)-Home-SM (Write)的情况下，home SM仅将数据取回至本地NUMA节点，因此写入延迟最低，因为它只需更新本地NUMA节点。当home SM从本地NUMA节点重新加载数据时，Home-SM (RAW)的延迟保持较低。然而，对于Remote-SM (RAW)，远程NUMA节点并未缓存该缓存块，导致远程SM的延迟较高。在Home-SM (Warmup)-Remote-SM (Write)的情况下，远程SM会更新所有L2 NUMA节点。随后，当SM从L2缓存重新加载数据时，Home-SM (RAW)和Remote-SM (RAW)的延迟均保持较低。




In the Remote-SM (Warmup)-Home-SM (Write) case, the remote SM fetches data into both the remote and local NUMA nodes. The home SM updates only the local NUMA node, invalidating the remote NUMA node. Thus, Home-SM (RAW) latency remains low. For Remote-SM (RAW), its latency is high as the remote NUMA node does not buffer the latest cache block. For Remote-SM (Warmup)-Remote-SM (Write), the remote SM updates only the remote L2 NUMA nodes. When the home SM reloads the data, it requires access to the remote L2 NUMA, resulting in high latency for Home-SM (RAW). However, Remote-SM (RAW) latency is low, as the L2 cache buffers the most recent data block.

> 
在远程 SM（预热）-本地 SM（写入）的情况下，远程 SM 将数据取入远程和本地 NUMA 节点。本地 SM 仅更新本地 NUMA 节点，使远程 NUMA 节点失效。因此，本地 SM 的写后读 (RAW) 延迟保持较低。对于远程 SM 的写后读 (RAW)，其延迟较高，因为远程 NUMA 节点不缓冲最新的缓存块。在远程 SM（预热）-远程 SM（写入）的情况下，远程 SM 仅更新远程 L2 NUMA 节点。当本地 SM 重新加载数据时，需要访问远程 L2 NUMA，导致本地 SM 的写后读 (RAW) 延迟较高。然而，远程 SM 的写后读 (RAW) 延迟较低，因为 L2 cache 缓冲了最新的数据块。




For Both (Warmup)-Home-SM (Write), the write operation only updates home NUMA node. But for Both (Warmup)- Remote-SM (Write), both remote and home NUMA nodes are updated. The difference between Remote (Warmup)-Remote-SM (Write) and Both (Warmup)-Remote-SM (Write) is because when the remote SM first touches the data, the primary NUMA node for the data block is maintained in the remote SM's L2 node, despite also buffering data into the home L2 NUMA node [17, 25]. However, in Both (Warmup)-Home-SM (Write), the primary NUMA node is the home L2.

> 
对于 Both (Warmup)-Home-SM (Write)，写操作仅更新归属 NUMA 节点 (home NUMA node)。但对于 Both (Warmup)- Remote-SM (Write)，远程 NUMA 节点 (remote NUMA node) 和归属 NUMA 节点 (home NUMA node) 都会更新。Remote (Warmup)-Remote-SM (Write) 与 Both (Warmup)-Remote-SM (Write) 之间的差异在于：当远程 SM (remote SM) 首次接触数据时，该数据块的主 NUMA 节点 (primary NUMA node) 保留在远程 SM 的 L2 节点 (L2 node) 中，尽管同时也会将数据缓冲到归属 L2 NUMA 节点 (home L2 NUMA node) [17, 25]。然而，在 Both (Warmup)-Home-SM (Write) 中，主 NUMA 节点 (primary NUMA node) 是归属 L2 (home L2)。




## 6 Conclusion

In this work, we present DGNA, a framework to uncover the NUMA architecture within the GPU memory hierarchy through microbenchmarking and data analysis. DGNA independently measures L2 and DRAM latencies without relying on vendor-specific instructions, ensuring accurate metrics by using a Gaussian mixture model to filter outliers. Our findings identify the presence of sub-NUMA nodes on the H100. Additionally, we uncover the read and write mechanism on the L2 NUMA nodes, which employs different mechanisms across home and remote NUMA nodes for home and remote SMs. DGNA will be open-sourced to support continued research.

> 
在本研究中，我们提出了DGNA，一个通过微基准测试 (microbenchmarking) 和数据分析来揭示GPU内存层次结构中NUMA架构的框架。DGNA独立测量L2和DRAM延迟，不依赖厂商特定指令，并通过高斯混合模型 (Gaussian mixture model) 过滤异常值以确保指标准确。我们的发现确认了H100上存在子NUMA节点 (sub-NUMA node)。此外，我们揭示了L2 NUMA节点上的读写机制，该机制在本地和远程NUMA节点上对本地和远程SM采用不同的机制。DGNA将开源以支持持续研究。




## References

[1] Martín Abadi, Paul Barham, Jianmin Chen, Zhifeng Chen, Andy Davis, Jeffrey Dean, Matthieu Devin, Sanjay Ghemawat, Geoffrey Irving, Michael Isard, Manjunath Kudlur, Josh Levenberg, Rajat Monga, Sherry Moore, Derek Gordon Murray, Benoit Steiner, Paul A. Tucker, Vijay Vasudevan, Pete Warden, Martin Wicke, Yuan Yu, and Xiaoqiang Zheng. 2016. TensorFlow: A System for Large-Scale Machine Learning. In USENIX Symposium on Operating Systems Design and Implementation (OSDI). 265-283.

> 
[1] Martín Abadi, Paul Barham, Jianmin Chen, Zhifeng Chen, Andy Davis, Jeffrey Dean, Matthieu Devin, Sanjay Ghemawat, Geoffrey Irving, Michael Isard, Manjunath Kudlur, Josh Levenberg, Rajat Monga, Sherry Moore, Derek Gordon Murray, Benoit Steiner, Paul A. Tucker, Vijay Vasudevan, Pete Warden, Martin Wicke, Yuan Yu, and Xiaoqiang Zheng. 2016. TensorFlow: A System for Large-Scale Machine Learning. In USENIX Symposium on Operating Systems Design and Implementation (OSDI). 265-283.




[2] Neha Agarwal, David Nellans, Mike O'Connor, Stephen W Keckler, and Thomas F Wenisch. 2015. Unlocking bandwidth for GPUs in CC-NUMA systems. In International Symposium on High Performance Computer Architecture (HPCA).

> 
[2] Neha Agarwal, David Nellans, Mike O'Connor, Stephen W Keckler, and Thomas F Wenisch. 2015. 解锁 GPU 在 CC-NUMA 系统中的带宽。发表于 International Symposium on High Performance Computer Architecture (HPCA)。




[3] Mohiuddin Ahmed, Raihan Seraj, and Syed Mohammed Shamsul Islam. 2020. The k-means algorithm: A comprehensive survey and performance evaluation. Electronics (2020).

> 
[3] Mohiuddin Ahmed、Raihan Seraj 和 Syed Mohammed Shamsul Islam. 2020. K均值 (k-means) 算法：全面综述与性能评估. Electronics (2020).




[4] Christie L Alappat, Johannes Hofmann, Georg Hager, Holger Fehske, Alan R Bishop, and Gerhard Wellein. 2020. Understanding HPC benchmark performance on Intel Broadwell and Cascade Lake processors. In International Conference on High Performance Computing (ISC).

> 
[4] Christie L Alappat, Johannes Hofmann, Georg Hager, Holger Fehske, Alan R Bishop, and Gerhard Wellein. 2020. 理解 Intel Broadwell 和 Cascade Lake 处理器上的高性能计算 (HPC) 基准测试 (benchmark) 性能. 载于国际高性能计算会议 (International Conference on High Performance Computing, ISC).




[5] Mohammad Alshboul, James Tuck, and Yan Sollihin. 2018. Lazy persistency: A high-performing and write-efficient software persistency techniqu In International Symposium on Computer Architecture (ISCA). 439-451.

> 
[5] Mohammad Alshboul, James Tuck, and Yan Sollihin. 2018. 惰性持久化 (Lazy persistency)：一种高性能且写高效的软件持久化技术 (software persistency technique)。载于 国际计算机体系结构研讨会 (International Symposium on Computer Architecture, ISCA)。439-451。




[6] Johnathan Alsop, Marc S Orr, Bradford M Beckmann, and David A Wood. 2016. Lazy release consistency for GPUs. In International Symposium on Microarchitecture (MICRO). 1-14.

> 
[6] Johnathan Alsop, Marc S Orr, Bradford M Beckmann, and David A Wood. 2016. 面向 GPU 的惰性释放一致性 (Lazy release consistency). 载于国际微架构研讨会 (International Symposium on Microarchitecture, MICRO). 1-14.




[7] Johnathan Alsop, Matthew Sinclair, and Sarita Adve. 2018. Spandex: A flexible interface for efficient heterogeneous coherence. In International Symposium on Computer Architecture (ISCA).

> 
[7] Johnathan Alsop, Matthew Sinclair, and Sarita Adve. 2018. Spandex: 一个用于高效异构一致性 (heterogeneous coherence) 的灵活接口 (flexible interface)。载于 国际计算机体系结构研讨会 (International Symposium on Computer Architecture, ISCA)。




[8] Akhil Arunkumar, Evgeny Bolotin, Benjamin Cho, Ugljesa Milic, Eiman Ebrahimi, Oreste Villa, Aamer Jaleel, Carole-Jean Wu, and David Nellans. 2017. MCM-GPU: Multi-chip-module GPUs for continued performance scalability. In International Symposium on Computer Architecture (ISCA).

> 
[8] Akhil Arunkumar, Evgeny Bolotin, Benjamin Cho, Ugljesa Milic, Eiman Ebrahimi, Oreste Villa, Aamer Jaleel, Carole-Jean Wu, 和 David Nellans. 2017. MCM-GPU：面向持续性能可扩展性的多芯片模块 GPU。收录于国际计算机体系结构研讨会 (ISCA)。




[9] Joshua Bakita and James H Anderson. 2023. Hardware compute partitioning on NVIDIA GPUs. In Real-Time and Embedded Technology and Applications Symposium (RTAS).

> 
[9] Joshua Bakita 和 James H Anderson. 2023. NVIDIA GPU 上的硬件计算分区 (Hardware compute partitioning on NVIDIA GPUs). 载于 实时与嵌入式技术及应用研讨会 (Real-Time and Embedded Technology and Applications Symposium, RTAS).




[10] Rahul Bera, Konstantinos Kanellopoulos, Shankar Balachandran, David Novo, Ataberk Olgun, Mohammad Sadrosadat, and Onur Mutlu. 2022. Hermes: Accelerating long-latency load requests via perceptron-based off-chip load prediction. In International Symposium on Microarchitecture (MICRO). 1-18.

> 
[10] Rahul Bera, Konstantinos Kanellopoulos, Shankar Balachandran, David Novo, Ataberk Olgun, Mohammad Sadrosadat, 和 Onur Mutlu. 2022. Hermes：通过基于感知机 (perceptron) 的片外加载预测加速长延迟加载请求 (Hermes: Accelerating long-latency load requests via perceptron-based off-chip load prediction). 载于国际微体系结构研讨会 (International Symposium on Microarchitecture, MICRO). 1-18.




[11] Tianqi Chen, Thierry Moreau, Ziheng Jiang, Lianmin Zheng, Eddie Q. Yan, Haichen Shen, Meghan Cowan, Leyuan Wang, Yuwei Hu, Luis Ceze, Carlos Guestrin, and Arvind Krishnamurthy. 2018. TVM: An Automated End-to-End Optimizing Compiler for Deep Learning. In USENIX Symposium on Operating Systems Design and Implementation (OSDI). 578-594.

> 
[11] Tianqi Chen、Thierry Moreau、Ziheng Jiang、Lianmin Zheng、Eddie Q. Yan、Haichen Shen、Meghan Cowan、Leyuan Wang、Yuwei Hu、Luis Ceze、Carlos Guestrin 和 Arvind Krishnamurthy. 2018. TVM：一种面向深度学习 (deep learning) 的自动化端到端优化编译器 (TVM: An Automated End-to-End Optimizing Compiler for Deep Learning). 载于 USENIX 操作系统设计与实现研讨会 (USENIX Symposium on Operating Systems Design and Implementation, OSDI). 578-594.




[12] Jack Choquette. 2022. Nvidia hopper gpu: Scaling performance. In Hot Chips 34 Symposium (HCS).

> 
[12] Jack Choquette. 2022. Nvidia Hopper GPU：扩展性能 (Scaling performance)。收录于 Hot Chips 34 研讨会 (HCS)。




[13] Preyesh Dalmia, Rajesh Shashi Kumar, and Matthew D Sinclair. 2024. CPElide: Efficient Multi-Chiplet GPU Implicit Synchronization. In International Symposium on Microarchitecture (MICRO).

> 
[13] Preyesh Dalmia、Rajesh Shashi Kumar 和 Matthew D Sinclair。2024。CPElide：高效的多芯粒 (Multi-Chiplet) GPU 隐式同步 (Implicit Synchronization)。载于国际微架构研讨会 (International Symposium on Microarchitecture, MICRO)。




[14] AC Damianou, Carl Henrik Ek, MK Titsias, and ND Lawrence. 2012. Manifold relevance determination. In International Conference on Machine Learning (ICML).

> 
[14] AC Damianou, Carl Henrik Ek, MK Titsias, and ND Lawrence. 2012. 流形相关性判定 (Manifold relevance determination). 见 International Conference on Machine Learning (ICML).




[15] Mohammad Dashti, Alexandra Fedorova, Justin Funston, Fabien Gaud, Renaud Lachaize, Vivien Quema, and Mark Roth. 2013. Traffic Management: A Holistic Approach to Memory Placement on NUMA Systems. In International Conference on Architectural Support for Programming Languages and Operating Systems (ASPLOS).

> 
[15] Mohammad Dashti, Alexandra Fedorova, Justin Funston, Fabien Gaud, Renaud Lachaize, Vivien Quema, and Mark Roth. 2013. 流量管理 (Traffic Management)：NUMA系统上内存放置 (Memory Placement) 的整体方法 (A Holistic Approach)。发表于编程语言与操作系统架构支持国际会议 (ASPLOS)。




[16] Sankha Baran Dutta, Hoda Naghibijouybari, Arjun Gupta, Nael Abu-Ghazleh, Andres Marquez, and Kevin Barker. 2023. Spy in the GPU-box: Covert and side channel attacks on multi-GPU systems. In International Symposium on Computer Architecture (ISCA).

> 
[16] Sankha Baran Dutta, Hoda Naghibijouybari, Arjun Gupta, Nael Abu-Ghazleh, Andres Marquez, and Kevin Barker. 2023. GPU 盒中的间谍：多 GPU 系统上的隐蔽信道与侧信道攻击 (Spy in the GPU-box: Covert and side channel attacks on multi-GPU systems). 发表于国际计算机体系结构研讨会 (International Symposium on Computer Architecture, ISCA).




[17] Antonio Franques, Apostolos Kokolis, Sergi Abadal, Vimuth Fernando, Saas Misailovic, and Josep Torrellas. 2021. Widir: A wireless-enabled directory cache coherence protocol. In International Symposium on High-Performance Computer Architecture (HPCA).

> 
[17] Antonio Franques, Apostolos Kokolis, Sergi Abadal, Vimuth Fernando, Saas Misailovic, and Josep Torrellas. 2021. Widir：无线支持的目录缓存一致性协议 (A wireless-enabled directory cache coherence protocol)。载于国际高性能计算机体系结构研讨会 (International Symposium on High-Performance Computer Architecture, HPCA)。




Manuscript submitted to ACM

[18] Yicheng Gu, Yun Wang, Yunfan Sun, Yuxin Xiang, Xuyan Hu, Zhengwei Qi, and Haibing Guan. 2024. \{gVulkan\}: Scalable \{GPU\} Pooling for \{Pixel-Grained\} Rendering in Ray Tracing. In USENIX Annual Technical Conference (USENIX ATC).

> 
[18] Yicheng Gu, Yun Wang, Yunfan Sun, Yuxin Xiang, Xuyan Hu, Zhengwei Qi, and Haibing Guan. 2024. {gVulkan}：面向光线追踪 (ray tracing) 中{像素粒度} (Pixel-Grained) 渲染的可扩展 {GPU} 池化 (pooling)。发表于 USENIX 年度技术会议 (USENIX Annual Technical Conference, USENIX ATC)。




[19] Zhe Jia, Marco Maggioni, Jeffrey Smith, and Daniele Paolo Scarpazza. 2019. Dissecting the nvidia turing t4 gpu via microbenchmarking. arXiv preprint arXiv:1903.07486 (2019).

> 
[19] Zhe Jia, Marco Maggioni, Jeffrey Smith, 和 Daniele Paolo Scarpazza. 2019. 通过微基准测试 (microbenchmarking) 剖析 NVIDIA Turing T4 GPU. arXiv preprint arXiv:1903.07486 (2019).




[20] Zhe Jia, Marco Maggioni, Benjamin Staiger, and Daniele P Scarpazza. 2018. Dissecting the NVIDIA volta GPU architecture via microbenchmarking. arXiv preprint arXiv:1804.06826 (2018).

> 
[20] Zhe Jia, Marco Maggioni, Benjamin Staiger, 和 Daniele P Scarpazza. 2018. 通过微基准测试 (microbenchmarking) 剖析 NVIDIA Volta GPU 架构. arXiv 预印本 (preprint) arXiv:1804.06826 (2018).




[21] Zhixian Jin, Christopher Rocca, Jiho Kim, Hans Kasan, Minsoo Rhu, Ali Bakhoda, Tor M Aamodt, and John Kim. 2024. Uncovering Real GPU NoC Characteristics: Implications on Interconnect Architecture. In International Symposium on Microarchitecture (MICRO).

> 
[21] Zhixian Jin, Christopher Rocca, Jiho Kim, Hans Kasan, Minsoo Rhu, Ali Bakhoda, Tor M Aamodt, and John Kim. 2024. 揭示真实 GPU 片上网络 (Network-on-Chip, NoC) 特性：对互连架构的启示. 载于 International Symposium on Microarchitecture (MICRO).




[22] Mahmoud Khairy, Zhesheng Shen, Tor M Aamodt, and Timothy G Rogers. 2020. Accel-Sim: An extensible simulation framework for validated GPU modeling. In ACM/IEEE 47th Annual International Symposium on Computer Architecture (ISCA). 473-486.

> 
[22] Mahmoud Khairy, Zhesheng Shen, Tor M Aamodt, 和 Timothy G Rogers. 2020. Accel-Sim：一个用于经验证的 GPU 建模的可扩展仿真框架 (An extensible simulation framework for validated GPU modeling). 在 ACM/IEEE 第47届国际计算机体系结构研讨会 (ISCA). 473-486.




[23] Konstantinos Koukos, Alberto Ros, Erik Hagersten, and Stefanos Kaxiras. 2016. Building heterogeneous unified virtual memories (uvms) without the overhead. Transactions on Architecture and Code Optimization (TACO) (2016).

> 
[23] Konstantinos Koukos, Alberto Ros, Erik Hagersten, and Stefanos Kaxiras. 2016. 构建异构统一虚拟内存（heterogeneous unified virtual memories, UVMs）且无额外开销. 架构与代码优化汇刊（Transactions on Architecture and Code Optimization, TACO）(2016).




[24] Jiwon Lee, Ju Min Lee, Yunho Oh, William J Song, and Won Woo Ro. 2023. Snakebyte: A tlb design with adaptive and recursive page merging in gpus. In International Symposium on High-Performance Computer Architecture (HPCA).

> 
[24] Jiwon Lee, Ju Min Lee, Yunho Oh, William J Song, and Won Woo Ro. 2023. Snakebyte：一种在 GPU 中具有自适应和递归页面合并的 TLB 设计。载于高性能计算机体系结构国际研讨会 (HPCA)。




[25] Daniel Lenoski, James Laudon, Kourosh Gharachorloo, Anoop Gupta, and John Hennessy. 1990. The directory-based cache coherence protocol for the DASH multiprocessor. In International symposium on Computer Architecture (ISCA).

> 
[25] Daniel Lenoski, James Laudon, Kourosh Gharachorloo, Anoop Gupta, and John Hennessy. 1990. 用于 DASH 多处理器 (DASH multiprocessor) 的基于目录的缓存一致性协议 (directory-based cache coherence protocol). 载于国际计算机体系结构研讨会 (International Symposium on Computer Architecture, ISCA).




[26] Bingyao Li, Yueqi Wang, and Xulogn Tang. 2023. Orchestrated scheduling and partitioning for improved address translation in gpus. In Design Automation Conference (DAC). IEEE, 1-6.

> 
[26] Bingyao Li、Yueqi Wang 和 Xulogn Tang. 2023. 用于改进 GPU 中地址转换 (address translation) 的协同调度与分区 (Orchestrated scheduling and partitioning for improved address translation in GPUs). 载于设计自动化会议 (Design Automation Conference, DAC). IEEE, 1-6.




[27] Bingyao Li, Jieming Yin, Anup Holey, Youtao Zhang, Jun Yang, and Xulong Tang. 2023. Trans-fw: Short circuiting page table walk in multi-gpu systems via remote forwarding. In International Symposium on High-Performance Computer Architecture (HPCA).

> 
[27] Bingyao Li, Jieming Yin, Anup Holey, Youtao Zhang, Jun Yang, and Xulong Tang. 2023. Trans-fw: 在多 GPU 系统中通过远程转发短路页表遍历。In 国际高性能计算机体系结构研讨会 (HPCA)。




[28] Weile Luo, Ruibo Fan, Zeyu Li, Dayou Du, Qiang Wang, and Xiaowen Chu. 2024. Benchmarking and Dissecting the Nvidia Hopper GPU Architecture. In International Parallel and Distributed Processing Symposium (IPDPS).

> 
[28] Weile Luo, Ruibo Fan, Zeyu Li, Dayou Du, Qiang Wang, 和 Xiaowen Chu. 2024. 对 Nvidia Hopper GPU 架构的基准测试与剖析. 发表于 International Parallel and Distributed Processing Symposium (IPDPS).




[29] Ugljesa Milic, Oreste Villa, Evgeny Bolotin, Akhil Arunkumar, Eiman Ebrahimi, Aamer Jaleel, Alex Ramirez, and David Nellans. 2017. Beyond the socket: NUMA-aware GPUs. In International Symposium on Microarchitecture (MICRO).

> 
[29] Ugljesa Milic、Oreste Villa、Evgeny Bolotin、Akhil Arunkumar、Eiman Ebrahimi、Aamer Jaleel、Alex Ramirez 和 David Nellans. 2017. 超越插槽：NUMA 感知 GPU (Beyond the socket: NUMA-aware GPUs). 载于国际微架构研讨会 (MICRO).




[30] Janani Mukundan, Hillery Hunter, Kyu-Hyoun Kim, Jeffrey Stuecheli, and José F Martínez. 2013. Understanding and mitigating refresh overheads in high-density DDR4 DRAM systems. In International Symposium on Computer Architecture (ISCA).

> 
[30] Janani Mukundan, Hillery Hunter, Kyu-Hyoun Kim, Jeffrey Stuecheli, and José F Martínez. 2013. 理解并缓解高密度 DDR4 DRAM 系统中的刷新开销 (Understanding and mitigating refresh overheads in high-density DDR4 DRAM systems). In 国际计算机体系结构研讨会 (International Symposium on Computer Architecture, ISCA).




[31] Prashant Nair, Chia-Chen Chou, and Moinuddin K Qureshi. 2013. A case for refresh pausing in DRAM memory systems. In International Symposium on High Performance Computer Architecture (HPCA).

> 
[31] Prashant Nair, Chia-Chen Chou, 和 Moinuddin K Qureshi. 2013. 关于在 DRAM 内存系统中暂停刷新 (refresh pausing) 的理由. 见 高性能计算机体系结构国际研讨会 (HPCA).




[32] NVIDIA. 2020. NVIDIA A100 Tensor Core GPU Architecture. https://images.nvidia.com/aem-dam/en-zz/Solutions/data-center/nvidia-ampere-architecture-whitepaper.pdf.

> 
[32] NVIDIA. 2020. NVIDIA A100 张量核心 (Tensor Core) GPU 架构. https://images.nvidia.com/aem-dam/en-zz/Solutions/data-center/nvidia-ampere-architecture-whitepaper.pdf.




[33] NVIDIA. 2023. NVIDIA H100 Tensor Core GPU Architecture. https://resources.nvidia.com/en-us-tensor-core.

> 
[33] NVIDIA. 2023. NVIDIA H100 张量核心 (Tensor Core) GPU 架构 (Architecture). https://resources.nvidia.com/en-us-tensor-core.




[34] OpenAI. 2023. Gpt-4 technical report. arXiv preprint arXiv:2303.08774 (2023).

> 
[34] OpenAI. 2023. Gpt-4 技术报告. arXiv预印本 arXiv:2303.08774 (2023).




[35] Samuel Pakalapati and Biswabandan Panda. 2020. Bouquet of instruction pointers: Instruction pointer classifier-based spatial hardware prefetching. In International Symposium on Computer Architecture (ISCA).

> 
[35] Samuel Pakalapati 和 Biswabandan Panda。2020。指令指针集锦：基于指令指针分类器的空间硬件预取 (spatial hardware prefetching)。发表于计算机体系结构国际研讨会 (ISCA)。




[36] Seonghyun Park, Adil Ahmad, and Byoungyoung Lee. 2020. Blackmirror: Preventing wallhacks in 3d online fps games. In ACM Conference on Computer and Communications Security (CCS). 987-1000.

> 
[36] Seonghyun Park, Adil Ahmad, 和 Byoungyoung Lee. 2020. Blackmirror: 防止3D在线第一人称射击游戏 (FPS games) 中的透视作弊 (wallhacks). 载于 ACM计算机与通信安全会议 (CCS). 987-1000.




[37] Adam Paszke, Sam Gross, Francisco Massa, Adam Lerer, James Bradbury, Gregory Chanan, Trevor Killeen, Zeming Lin, Natalia Gimelshein, Luca Antiga, Alban Desmaison, Andreas Köpf, Edward Z. Yang, Zachary DeVito, Martin Raison, Alykhan Tejani, Sasank Chilamkurthy, Benoit Steiner, Lu Fang, Junjie Bai, and Soumith Chintala. 2019. PyTorch: An Imperative Style, High-Performance Deep Learning Library. In Conference on Neural Information Processing Systems (NeurIPS). 8024-8035.

> 
[37] Adam Paszke, Sam Gross, Francisco Massa, Adam Lerer, James Bradbury, Gregory Chanan, Trevor Killeen, Zeming Lin, Natalia Gimelshein, Luca Antiga, Alban Desmaison, Andreas Köpf, Edward Z. Yang, Zachary DeVito, Martin Raison, Alykhan Tejani, Sasank Chilamkurthy, Benoit Steiner, Lu Fang, Junjie Bai, and Soumith Chintala. 2019. PyTorch：一种命令式风格的高性能深度学习库 (PyTorch: An Imperative Style, High-Performance Deep Learning Library). 载于神经信息处理系统会议 (NeurIPS). 8024-8035.




[38] Alok Prakash, Hussam Amrouch, Muhammad Shafique, Tulika Mitra, and Jörg Henkel. 2016. Improving mobile gaming performance through cooperative CPU-GPU thermal management. In Proceedings of the annual design automation conference (DAC).

> 
[38] Alok Prakash、Hussam Amrouch、Muhammad Shafique、Tulika Mitra 和 Jörg Henkel。2016年。通过协同 CPU-GPU 热管理 (thermal management) 提升移动游戏性能 (mobile gaming performance)。载于年度设计自动化会议论文集 (DAC)。




[39] Xiaowei Ren and Mieszko Lis. 2021. Chopin: Scalable graphics rendering in multi-gpu systems via parallel image composition. In International Symposium on High-Performance Computer Architecture (HPCA).

> 
[39] Xiaowei Ren 和 Mieszko Lis。2021年。Chopin：通过并行图像合成 (parallel image composition) 实现多GPU系统中的可扩展图形渲染 (graphics rendering)。发表于国际高性能计算机体系结构研讨会 (International Symposium on High-Performance Computer Architecture, HPCA)。




[40] Xiaowei Ren, Daniel Lustig, Evgeny Bolotin, Aamer Jaleel, Oreste Villa, and David Nellans. 2020. Hmg: Extending cache coherence protocols across modern hierarchical multi-gpu systems. In International Symposium on High Performance Computer Architecture (HPCA).

> 
[40] Xiaowei Ren, Daniel Lustig, Evgeny Bolotin, Aamer Jaleel, Oreste Villa, and David Nellans. 2020. Hmg：将缓存一致性协议扩展至现代分层多 GPU 系统。发表于高性能计算机体系结构国际研讨会 (HPCA)。




[41] Xiaowei Ren, Daniel Lustig, Evgeny Bolotin, Aamer Jaleel, Oreste Villa, and David Nellans. 2020. Hmg: Extending cache coherence protocols across modern hierarchical multi-gpu systems. In International Symposium on High Performance Computer Architecture (HPCA).

> 
[41] Xiaowei Ren, Daniel Lustig, Evgeny Bolotin, Aamer Jaleel, Oreste Villa, and David Nellans. 2020. Hmg：将缓存一致性协议 (cache coherence protocols) 扩展到现代分层多 GPU 系统 (hierarchical multi-gpu systems). 载于高性能计算机体系结构国际研讨会 (HPCA).




[42] Probir Roy, Shuaiwen Leon Song, Sriram Krishnamoorthy, Abhinav Vishnu, Dipanjan Sengupta, and Xu Liu. 2018. Numa-caffe: Numa-aware deep learning neural networks. Transactions on Architecture and Code Optimization (TACO) (2018).

> 
[42] Probir Roy, Shuaiwen Leon Song, Sriram Krishnamoorthy, Abhinav Vishnu, Dipanjan Sengupta, 和 Xu Liu. 2018. Numa-caffe：NUMA感知 (NUMA-aware) 的深度学习 (deep learning) 神经网络 (neural networks). 架构与代码优化汇刊 (Transactions on Architecture and Code Optimization, TACO) (2018).




[43] Ying Sheng, Lianmin Zheng, Binhang Yuan, Zhuohan Li, Max Ryabinin, Beidi Chen, Percy Liang, Christopher Ré, Ion Stoica, and Ce Zhang. 2023. Flexgen: High-throughput generative inference of large language models with a single gpu. In International Conference on Machine Learning (ICML).

> 
[43] Ying Sheng, Lianmin Zheng, Binhang Yuan, Zhuohan Li, Max Ryabinin, Beidi Chen, Percy Liang, Christopher Ré, Ion Stoica, and Ce Zhang. 2023. Flexgen：使用单个 GPU 的高吞吐量生成式大语言模型推理. 见 International Conference on Machine Learning (ICML).




[44] Guoli Song, Shuhui Wang, Qingming Huang, and Qi Tian. 2017. Multimodal Gaussian process latent variable models with harmonization. In International Conference on Computer Vision (ICCV).

> 
[44] Guoli Song, Shuhui Wang, Qingming Huang, and Qi Tian. 2017. 具有协调的多模态高斯过程潜变量模型 (Multimodal Gaussian process latent variable models with harmonization). 收录于国际计算机视觉大会 (International Conference on Computer Vision, ICCV).




[45] Wei Sun, Ang Li, Tong Geng, Sander Stuijk, and Henk Corporaal. 2023. Dissecting Tensor Cores via Microbenchmarks: Latency, Throughput and Numeric Behaviors. Transactions on Parallel & Distributed Systems (TPDS) (2023).

> 
[45] Wei Sun、Ang Li、Tong Geng、Sander Stuijk 和 Henk Corporaal。2023 年。通过微基准测试 (Microbenchmarks) 剖析张量核心 (Tensor Cores)：延迟 (Latency)、吞吐量 (Throughput) 与数值行为 (Numeric Behaviors)。并行与分布式系统汇刊 (Transactions on Parallel & Distributed Systems, TPDS) (2023)。




[46] Yifan Sun, Trinayan Baruah, Saiful A. Mojumder, Shi Dong, Xiang Gong, Shane Treadway, Yuhui Bao, Spencer Hance, Carter McCardwell, Vincent Zhao, Harrison Barclay, Amir Kavyan Ziabari, Zhongliang Chen, Rafael Ubal, José L. Abellán, John Kim, Ajay Joshi, and David R. Kaeli. 2019. MGPUSim: enabling multi-GPU performance modeling and optimization. In Proceedings of the 46th International Symposium on Computer Architecture (ISCA). 197-209.

> 
[46] Yifan Sun、Trinayan Baruah、Saiful A. Mojumder、Shi Dong、Xiang Gong、Shane Treadway、Yuhui Bao、Spencer Hance、Carter McCardwell、Vincent Zhao、Harrison Barclay、Amir Kavyan Ziabari、Zhongliang Chen、Rafael Ubal、José L. Abellán、John Kim、Ajay Joshi 和 David R. Kaeli。2019。MGPUSim：实现多 GPU 性能建模与优化。载于第46届国际计算机体系结构研讨会 (International Symposium on Computer Architecture, ISCA) 论文集。197-209。




[47] G Thomas-Collignon and V Mehta. 2020. Optimizing cuda applications for nvidia a100 gpu. In NVIDIA GPU Technology Conference.

> 
[47] G Thomas-Collignon 和 V Mehta. 2020. 针对 NVIDIA A100 GPU 优化 CUDA 应用程序。收录于 NVIDIA GPU 技术大会 (NVIDIA GPU Technology Conference)。




[48] Hugo Touvron, Thibaut Lavril, Gautier Izacard, Xavier Martinet, Marie-Anne Lachaux, Timothée Lacroix, Baptiste Rozière, Naman Goyal, Eric Hambro, Faisal Azhar, Aurélien Rodriguez, Armand Joulin, Edouard Grave, and Guillaume Lample. 2023. LLaMA: Open and Efficient Foundation Language Models. CoRR (2023). arXiv:2302.13971

> 
[48] Hugo Touvron, Thibaut Lavril, Gautier Izacard, Xavier Martinet, Marie-Anne Lachaux, Timothée Lacroix, Baptiste Rozière, Naman Goyal, Eric Hambro, Faisal Azhar, Aurélien Rodriguez, Armand Joulin, Edouard Grave, and Guillaume Lample. 2023. LLaMA：开放 (Open) 且高效 (Efficient) 的基础语言模型 (Foundation Language Models). CoRR (2023). arXiv:2302.13971




[49] Yueqi Wang, Bingyao Li, Aamer Jaleel, Jun Yang, and Xulong Tang. 2024. GRIT: Enhancing Multi-GPU Performance with Fine-Grained Dynamic Page Placement. In International Symposium on High-Performance Computer Architecture (HPCA).

> 
[49] Yueqi Wang, Bingyao Li, Aamer Jaleel, Jun Yang, and Xulong Tang. 2024. GRIT：通过细粒度动态页面放置 (Fine-Grained Dynamic Page Placement) 增强多 GPU (Multi-GPU) 性能. In 高性能计算机体系结构国际研讨会 (International Symposium on High-Performance Computer Architecture, HPCA).




[50] Chenhao Xie, Xin Fu, Mingsong Chen, and Shuaiwen Leon Song. 2019. OO-VR: NUMA friendly object-oriented VR rendering framework for future NUMA-based multi-GPU systems. In International Symposium on Computer Architecture (ISCA).

> 
[50] Chenhao Xie, Xin Fu, Mingsong Chen, and Shuaiwen Leon Song. 2019. OO-VR：面向未来基于NUMA的多GPU系统的NUMA友好型面向对象VR渲染框架。发表于国际计算机体系结构研讨会 (ISCA)。




[51] Chenhao Xie, Fu Xin, Mingsong Chen, and Shuaiwen Leon Song. 2019. OO-VR: NUMA friendly object-oriented VR rendering framework for future NUMA-based multi-GPU systems. In International Symposium on Computer Architecture (ISCA).

> 
[51] Chenhao Xie, Fu Xin, Mingsong Chen, and Shuaiwen Leon Song. 2019. OO-VR：面向未来基于 NUMA 的多 GPU 系统的 NUMA 友好型面向对象 VR 渲染框架. 发表于国际计算机体系结构研讨会 (International Symposium on Computer Architecture, ISCA)。




[52] Vinson Young, Aamer Jaleel, Evgeny Bolotin, Eiman Ebrahimi, David Nellans, and Oreste Villa. 2018. Combining HW/SW mechanisms to improve NUMA performance of multi-GPU systems. In International Symposium on Microarchitecture (MICRO).

> 
[52] Vinson Young, Aamer Jaleel, Evgeny Bolotin, Eiman Ebrahimi, David Nellans, and Oreste Villa. 2018. 结合硬件/软件 (HW/SW) 机制以提高多 GPU (multi-GPU) 系统的非统一内存访问 (NUMA) 性能. 载于 国际微体系结构研讨会 (MICRO).




[53] Kaiyuan Zhang, Rong Chen, and Haibo Chen. 2015. NUMA-aware graph-structured analytics. In Symposium on principles and practice of parallel programming (PPoPP).

> 
[53] Kaiyuan Zhang、Rong Chen 和 Haibo Chen。2015。NUMA 感知的图结构分析 (NUMA-aware graph-structured analytics)。载于并行编程原理与实践研讨会 (Symposium on principles and practice of parallel programming, PPoPP)。




[54] Zhenkai Zhang, Kunbei Cai, Yanan Guo, Fan Yao, and Xing Gao. 2024. \{Invalidate+ Compare\}: A \{Timer-Free\}\{GPU\} Cache Attack Primitive. In USENIX Security Symposium (USENIX Security).

> 
[54] Zhenkai Zhang, Kunbei Cai, Yanan Guo, Fan Yao, and Xing Gao. 2024. {Invalidate+ Compare}：一种{无定时器}{GPU}缓存攻击原语 (Cache Attack Primitive)。载于 USENIX 安全研讨会 (USENIX Security)。




[55] Xia Zhao, Magnus Jahre, Yuhua Tang, Guangda Zhang, and Lieven Eeckhout. 2023. NUBA: Non-uniform bandwidth GPUs. In International Conference on Architectural Support for Programming Languages and Operating Systems (ASPLOS).

> 
[55] Xia Zhao, Magnus Jahre, Yuhua Tang, Guangda Zhang, and Lieven Eeckhout. 2023. NUBA：非均匀带宽图形处理器 (GPUs)。载于国际编程语言与操作系统体系结构支持会议 (ASPLOS)。
