# 英伟达 GPU 片上网络（NoC）深度解析指南：从分布式共享内存（DSMEM）到可编程数据多播（Multicast）

> **基于英伟达核心架构专利原稿与附图的系统级导读**
> - **专利一（DSMEM 与 SM-to-SM 网络）**：`US 2023/0289189 A1` — *Distributed Shared Memory*（申请号 `17/691,690`，申请日 `2022-03-10`，公开日 `2023-09-14`）
> - **专利二（可编程多播与 L2-to-SM 响应网络）**：`US 12,020,035 B2` — *Programmatically Controlled Data Multicasting Across Multiple Compute Engines*（申请号 `17/691,288`，申请日 `2022-03-10`，授权日 `2024-06-25`）

---

## 第 1 章：导读与 NoC 基础速通

如果你熟悉计算机组成原理（比如知道 CPU/GPU 有计算核心、寄存器、缓存 Cache 和主存 DRAM），却从未系统学过 **片上网络（Network-on-Chip, 简称 NoC）**，那么这两份英伟达专利正是理解现代高性能 GPU 内部“交通大动脉”的最佳切入点。

在进入微架构细节之前，本章先帮你回答三个最根本的问题：**这两份专利是什么关系？为什么现代 GPU 必须精心设计片上网络？阅读专利前需要掌握哪些 NoC 基本词汇？**

---

### 1.1 两份关联专利的定位与内在关联

翻开两份专利的扉页与交叉引用章节（`CROSS-REFERENCES TO RELATED APPLICATIONS`），你会发现它们是由同一申请人（NVIDIA Corporation）在 **同一天（2022 年 3 月 10 日）** 提交、共享多位核心发明人（如 Ronny Krashinsky、Jack Choquette、Apoorv Parle、Prakash Bangalore Prabhakar 等）且彼此显式交叉引用的关联专利申请（`US12020035 col. 1 ll. 19-20` 引用 `17/691,690`；`US20230289189A1 [0005]` 引用 `17/691,288`，下文亦简称“两份姊妹篇专利”）。

它们共同构建在同一套全新的软硬件协同执行模型——**协作组阵列（Cooperative Group Array, CGA）** 之上，分别解决了 GPU 片上数据搬运的 **“横向协同”** 与 **“纵向分发”** 两大瓶颈：

1. **`US 2023/0289189 A1`（Distributed Shared Memory，简称 DSMEM 专利）——打通“横向”SM-to-SM 低延迟直连网络**：
   - 在传统 GPU 中，每个流式多处理器（SM）内部的共享内存（Shared Memory, `SMEM`）是严格私有的“孤岛”。不同 SM 上的线程块要想交换数据，必须绕道全局二级缓存（`L2 Cache`）。
   - 该专利在每个图形/通用处理簇（`GPC`）内部引入了专用的 **SM-to-SM 交叉开关网络（`GXBAR`）**，将同一 `GPC` 内一个或多个 SM 上的本地共享内存分配拼接为逻辑上可互相直访的 **分布式共享内存（`DSMEM`）**，支持跨 SM 的直接读（Read）、写（Write）、原子操作（Atomic）与归约（Reduction），且不占用访问 `L2 Cache` 的全局互连带宽（`US20230289189A1 Abstract, [0077]-[0080], [0298]-[0300]`）。
2. **`US 12,020,035 B2`（Programmatically Controlled Data Multicasting，简称 Multicast 专利）——重塑“纵向”L2-to-SM 高效多播网络**：
   - 在矩阵乘法（GEMM）或卷积等核心算子中，多个相邻 SM 往往需要从 `L2 Cache` 读取完全相同的一份输入权重或激活值。传统 GPU 让每个 SM 各自发起读取，导致同一份数据在 `L2` 和片上主交叉开关（`MXBAR`）上被重复搬运多次。
   - 该专利在示例实施例中基于 `CGA` 与 `DSMEM` 机制，允许由一个“领头线程（Leader Thread）”代表多个 SM 上的“跟随线程（Follower Threads）”发起可编程多播加载请求：每个公共数据块在对应 `L2 Slice` 处**仅读取一次**，经由新增的 **L2 请求合并器（`LRC`）** 封装多播元数据后，在返回方向的公共片上网络路径中以单份数据包传输，仅在路由路径分叉的 **“分离点（Points of Separation）”** 才按需复制并写入多个目标 SM 的 `DSMEM`（`US12020035 Abstract, col. 4 l. 38 – col. 6 l. 27`）。

> [!NOTE] 背景补充（非专利原文表述：与英伟达公开架构术语的对应及全文三类信息区分约定）
> 专利撰写通常采用微架构内部研发命名。如果你读过英伟达 2022 年发布的 **Hopper（H100 / GH100）** 架构白皮书，可以把两份专利中的核心概念做如下直观对应：
> - 专利中的 **CGA（Cooperative Group Array）** 对应 CUDA 编程模型公开的 **Thread Block Cluster（线程块簇）**；
> - 专利中的 **DSMEM（Distributed Shared Memory）** 与 **SM2SM Network（`GXBAR`）** 对应 Hopper 的 **Distributed Shared Memory** 与 **SM-to-SM Network**；
> - 专利中的 **`UTMALDG...MULTICAST` 指令** 与 **`TMAU`** 对应 Hopper 的 **Tensor Memory Accelerator (TMA) L2 Multicast（张量内存加速器多播加载）**。
>
> **全文严谨性阅读约定（三类信息严格区分）**：专利文献大量使用 *in one embodiment / may / for example* 描述可选实施例而非唯一量产形态。为兼顾学术严谨性与小白可读性，本文严格区分以下三类信息：
> 1. **专利明确披露的实施例机制与参数**：严格标注专利号、段落号/栏行号与图号，保留原文适用条件与边界，不将可选实施例绝对化为唯一硬件实现；
> 2. **基于专利原图或跨专利上下文的合理推导**：显式注明推导依据，凡专利原文未公开的底层编码公式、哈希函数或电路细节，一律据实标注“原文未披露”；
> 3. **通用背景知识与教学走查假设**：凡涉及通用 NoC/HPC 概念均以 `背景补充` 标明，第 6 章走查中为便于追踪而补足的参数均显式标为“教学场景假设”。

---

### 1.2 为什么现代 GPU 极度依赖片上网络（NoC）？

对于刚接触芯片互连的读者来说，最容易产生的疑问是：*“芯片内部不就是连几根金属线吗？为什么要大费周章在芯片里造一个‘网络（Network-on-Chip）’？”*

两份专利在 `BACKGROUND` 章节用非常详实的数据和图示给出了答案：核心矛盾在于 **“强扩展（Strong Scaling）”需求下的算力与带宽剪刀差**，以及 **片上全局连线的二次方成本墙**。

#### （1）弱扩展（Weak Scaling）vs. 强扩展（Strong Scaling）

在深度学习（DL）与高性能计算（HPC）中，神经网络由一长串存在先后依赖的计算层（Layers）组成。每一层通过将输入激活（Input Activations）与权重矩阵（Weights）相乘得到输出激活（Output Activations），而输出激活会被切分成一个个小块——称为 **Tile（瓦片/分块）**，每个 Tile 分配给 1 个 SM 并行计算（`US12020035 col. 1 ll. 53-62, FIG. 1A`；`US20230289189A1 [0014], FIG. 1A`）。

![US12020035 FIG. 1A: 深度学习计算层在 GPU 上的分块（Tile）并行映射](images/US12020035/2_220_86_1230_1948_-1.jpg)

*图解（`US12020035 FIG. 1A`）：上方为串行依赖的深度学习网络层（`DL`）；下方放大展示了单个计算层（`1 layer`）在 `GPU` 上的执行方式——`Input Activations` 与 `Weights` 运算生成 `Output Activations` 网格，其中粗黑框标出的单个网格单元即为一个 `Tile: work for 1 SM`（单个 SM 负责的工作分块）。*

当新一代 GPU 拥有更多 SM 时，并行扩展有两种经典思路（此处注意区分通用 HPC 标准定义与专利中的示例化表述）：
- **弱扩展（Weak Scaling，`FIG. 1B`）**：在通用 HPC 标准定义中，弱扩展是指随处理器数量增加，保持**每个处理器的工作量近似恒定**（总问题规模随处理器数量同步扩大）。而在两份专利的引言例示中（`US20230289189A1 [0016]-[0017]`；`US12020035 col. 2 ll. 14-26`），作者用更宽泛的工程类比将其描绘为“让每个并行处理器承担更多工作 / 增大每个核心运行的激活 Tile（例如通过增大 Batch Size 创造更多固有并行度）”。在许多现实场景（如固定问题规模的深度学习训练或低延迟推理）中，总问题规模无法靠盲目增大 Batch Size 来扩展。
- **强扩展（Strong Scaling，`FIG. 1C`）**：固定单个应用的总问题规模不变，通过投入更多并行处理器来缩短求解时间（`US20230289189A1 [0017]-[0018]`）。注意：在通用场景下，固定总规模并增加 SM 数量既可能表现为“每个 SM 分到的 Tile 个数减少”，也可能表现为“为了铺满更多 SM 而将单个 Tile 尺寸切得更小”；专利 `US12020035 col. 3 ll. 35-45` 重点聚焦的正是后一种严苛情形——**为了在拥有更多 SM 的新一代 GPU 上实现强扩展，设计者倾向于采用更小的 Tile 尺寸**。

![US12020035 FIG. 1C: 强扩展（Strong Scaling）保持总工作量不变、增加并行处理器数量](images/US12020035/3_394_369_691_728_-1.jpg)

*图解（`US12020035 FIG. 1C`，对应 `US20230289189A1 FIG. 1C`）：在强扩展模式下，`Output Activations` 的总规模固定不变，而并行参与计算的处理器数量增加（注：该表示增加处理器的右下角省略号可见于 `US20230289189A1 FIG. 1C` `images/US20230289189A1/2_409_365_747_742_-1.jpg`，在 `US12020035 FIG. 1C` 裁剪图中未完整显示）。当同一层计算被切分给越来越多 SM 时，为了维持高并行占用率，单个 Tile 的尺寸往往被迫缩小（`US12020035 col. 3 ll. 35-45`）。*

#### （2）算力指数级狂飙 vs. 小 Tile 引发的 L2 带宽爆炸

几代 GPU 演进下来，单芯片上的 SM 数量从早期的 16 个（每个 SM 占芯片很大面积）激增到 128 个甚至更多，单个 SM 面积已不足整颗 GPU 的 `1%`（`US20230289189A1 [0020], [0107], FIGS. 2A-2B`），同时 Tensor Core 让每个 SM 的数学计算吞吐量呈指数级飙升。

![US20230289189A1 FIG. 6: 三代 GPU 的单 SM 算力增长与所需输入数据带宽对比（注：专利原图为横向排版，顺时针旋转 90° 观看）](images/US20230289189A1/10_357_189_1101_2028_0.jpg)

*图解（`US20230289189A1 FIG. 6`，原图逆时针旋转 90° 排版）：左侧 `Math bandwidth (MACs/clock/SM)` 纵轴横跨 `64` 至 `32768`，展示了 `Gen. 1`、`Gen. 2`（含稠密 dense / 稀疏 sparse）到 `Gen. 3` 在不同数据类型（`TF32`、`FP16`、`BF16`、`INT8`、`INT4`、`BIN`）下的单 SM 每周期乘加吞吐（图中柱状范围从 `Gen. 1 FP16` / `Gen. 2 dense TF32` 的 `512` 直至 `Gen. 3 sparse BIN` 的 `32768`；若固定看同一精度如 **`FP16`**，则从 `Gen. 1` 的 `512` 增长至 `Gen. 2` 稠密 `1024` / 稀疏 `2048`，再到 `Gen. 3` 稠密 `2048` / 稀疏 `4096`）。右侧 `Required data bandwidth (A+B operands, B/clock/SM)` 展示了为支撑这些算力所需的每周期每 SM 输入带宽：在**稠密（dense）**模式下从 `Gen. 1` 的 `2 KB` 翻倍至 `Gen. 2` 的 `4 KB`（`2x`），再翻倍至 `Gen. 3` 的 `8 KB`（再次 `2x`）；在**稀疏（sparse）**模式下，`TF32/FP16/BF16/INT8/INT4` 更是从 `Gen. 2 sparse` 的 `6 KB` 跃升至 `Gen. 3 sparse` 的 **`12 KB`**（`BIN` 最高为 `8 KB`，无 `12 KB` 稀疏柱，`[0034]`）。*

更致命的是，在强扩展（Strong Scaling）下，当更多 SM 切分同一个矩阵时，每个 SM 算的 **Tile 尺寸被迫缩小**，导致数据复用率下降、对 `L2 Cache -> SM` 的带宽需求急剧膨胀（`US12020035 col. 3 ll. 40-67, FIG. 1D`）：

![US12020035 FIG. 1D: 强扩展下 Tile 尺寸缩小引发的 L2 到 SM 带宽需求激增](images/US12020035/4_216_117_1310_2052_-1.jpg)

*图解（`US12020035 FIG. 1D`）：从左到右三列代表单芯片上 `SM` 和 `L2 slices` 数量不断增加的三款 GPU；从上到下四行代表单个 SM 处理的 Tile 尺寸从 `256×128` 逐步缩小到 `128×128`、`128×64` 直至 `64×64`。可以看到，在右侧更大规模的 GPU 上，当 Tile 从 `256×128` 缩小到 `64×64` 时，每个 SM 每周期所需的 L2 带宽从 `48 B/clk/SM (100%)` 暴涨至 **`128 B/clk/SM (267%)`**！*

为什么传统架构下小 Tile 会浪费这么多带宽？专利 `US12020035 FIG. 1E` 给出了一个极其直观的矩阵乘法（GEMM）例子：

![US12020035 FIG. 1E: 矩阵乘法（GEMM）中的冗余数据读取示意](images/US12020035/5_580_855_416_629_-1.jpg)

*图解（`US12020035 FIG. 1E`，注：原图左侧列向量 `[A1, A2, A3, A4]^T` 在 PDF 分栏提取时位于图左文本表，上方行向量为 `[B1, B2, B3, B4]`）：计算 $4\times 1$ 向量 $A$ 与 $1\times 4$ 向量 $B$ 的外积生成 $4\times 4$ 结果矩阵时，第一行的 4 个输出单元（`A1*B1`、`A1*B2`、`A1*B3`、`A1*B4`）全都依赖同一个输入元素 `A1`；第一列的 4 个输出单元（`A1*B1`、`A2*B1`、`A3*B1`、`A4*B1`）全都依赖同一个输入元素 `B1`。在旧架构中，负责不同输出 Tile 的多个 SM 会各自独立去 `L2 Cache` 重复拉取 `A1` 和 `B1`，白白浪费了 L2 访存带宽、片上网络带宽和功耗（`US12020035 col. 4 ll. 9-36`）。*

#### （3）为什么不能简单地“多拉几根线、把全局交叉开关做宽”？

面对带宽渴求，最朴素的想法是把连接所有 SM 和所有 L2 分片（L2 Slices）的全局交叉开关（Crossbar）做宽。但两份专利明确指出了物理实现上的“硬墙”：
- **二次方膨胀的交叉开关成本（Quadratic Escalation）**：如果用扁平的全连接交叉开关（Flat Crossbar）把越来越多的 SM 端口与越来越多的 L2 Slice 端口直接相连，连线数量与开关矩阵面积会随端口数呈 **二次方（$O(N^2)$）恶化**，同时还需要成倍增加 RAM Bank 数量（`US12020035 col. 3 ll. 46-58`；`US20230289189A1 [0107]`）。
- **面积与功耗墙**：在先进工艺下，增加长距离跨芯片金属连线（Wires）和更大缓存会消耗高昂的芯片面积与翻转功耗（`US20230289189A1 [0036], [0306]`）。

因此，GPU 架构师必须像设计城市交通网一样设计 **片上网络（NoC）**：**用分层化、局部化的专用立交桥（`GXBAR`）分流邻里之间的高频通信（`DSMEM`），再用干道拼车与分级枢纽复制（`LRC` + Multidrop `MXBAR` + `GPCARB` Multicast）消除主干道上的重复货运！**

---

### 1.3 NoC 小白核心概念速通

> [!NOTE] 背景补充（通用 NoC 基础概念解释，帮助零基础读者无障碍阅读下文专利微架构）
> 片上网络（NoC）的本质是：**放弃在芯片内拉设杂乱的点对点直连长线，改用“数据包（Packet）+ 路由器/交换机（Router/Switch）+ 链路（Link）”的方式在片上模块间传输数据。** 阅读这两份英伟达专利，你只需要掌握以下 6 个核心概念：
>
> 1. **交叉开关（Crossbar / XBAR）**：
>    一种经典的交换矩阵。假设有 $N$ 个输入端口和 $M$ 个输出端口，只要不同输入请求的目标输出端口互不冲突，Crossbar 就能在同一周期内同时建立多条并行通路。但全连接 Crossbar 的内部交叉点复杂度为 $O(N \times M)$，因此大型芯片必须采用 **多级/分层（Hierarchical）** Crossbar。
> 2. **单播（Unicast）、广播（Broadcast）与多播（Multicast）**：
>    - **单播（1 对 1）**：1 个源发给 1 个目的节点。如果要给 $K$ 个节点发同样的数据，单播必须发 $K$ 份独立数据包，占用 $K$ 倍干道带宽。
>    - **广播（1 对全体）**：发给网络上的所有节点，无需区分谁需要。
>    - **多播（1 对指定子集 $K$）**：数据包在公共主干链路上只走 **1 份**，到达分叉路口（专利称为 *Point of Separation*）时才按需复制给目标集合中的节点。
> 3. **多点投递总线（Multidrop）**：
>    硬件实现多播的一种物理连线技巧：一根输出总线同时挂载多个接收站（类似一趟公交车沿途经过多个站点）。所有挂载站点都能看到线上的数据包，每个站点通过比对包头里的 **目标位掩码（Bitmask）** 决定“留下处理”还是“直接丢弃（Drop）”。
> 4. **虚拟通道（Virtual Channel, 简称 VC）与协议死锁（Protocol Deadlock）**：
>    同一根物理连线上，在输入/输出端划分出多个逻辑上独立的缓冲队列（例如 `VC0/VC_REQ` 专门走“请求 Request”，`VC1/VC_RESP` 专门走“响应 Response”）。
>    *为什么要分 VC？* 想象 SM A 给 SM B 发请求，同时 SM B 也给 SM A 发请求；如果请求和响应混用同一个队列，一旦两边队列都被新请求塞满，A 和 B 都在等对方回响应才能腾出位置，而响应又被堵在请求后面发不出来——就会发生典型的请求-响应 **协议死锁（Protocol Deadlock）**！把请求放到阻塞通道（`VC-BLOCKING`），把响应/确认放到缓冲独立的非阻塞响应通道（`VC-RESP / NON-BLOCKING`），使响应包不会被未决请求堵死，就能在配合终端消费前进性与无死锁交换拓扑的前提下，有效避免此类请求-响应循环依赖死锁。（注：“Non-blocking”指不被请求通道流量阻塞，响应包在发射前仍需正常参与物理链路仲裁并检查响应通道自身的缓冲信用。）
> 5. **信用流控（Credit-based Flow Control）**：
>    发送端怎么知道下游接收端的缓冲队列还有没有空位？在 NoC 中，下游队列每腾出缓冲空间，就给上游发回“信用（Credit）”；以**每包消耗 1 个 Credit 的教学简化模型**为例（实际硬件可按微片 Flit、数据包 Packet 或特定缓冲槽位粒度记账），上游维护一个信用计数器（Creditor），每发 1 个包扣减 1 个 Credit，当 Credit 为 0 时暂停发送（Stall）。这样既不会因为下游队列溢出而丢包，又无需每次发包前做慢速往返握手。
> 6. **仲裁与帧填充（Arbitration: Prefill / Frontfill / Backfill）**：
>    当多个输入端口同时想走同一个交换机时，由 **仲裁器（Arbiter / Dispatcher）** 决定本周期谁获得授权（Grant）。在同时存在多播包和单播包的交换机中，若采用“多播包必须等所有目标输出端口同时有 Credit 才能整体出发”的流控策略，仲裁器可在 **预填充阶段（Prefill）** 优先安排多播包占好相应输出端口，然后在 **前向/后向补空阶段（Frontfill / Backfill）** 用单播包把剩余空闲的输出端口填补利用起来，从而兼顾多播吞吐率与交换矩阵资源利用率。

---

### 1.4 专利核心术语与硬件缩写速查表

在后续章节阅读专利原图时，你会频繁遇到以下缩写。建议随时回查本表（注：凡专利原文给出了正式英文全称的均按原文列出；部分内部硬件模块缩写在两份原稿中未展开首字母，表中已明确标注“原文未展开，按功能释义”）：

| 类别 | 缩写 / 术语 | 英文原称或功能性释义 | 专利中的准确功能定位 | 出处标注 |
| :--- | :--- | :--- | :--- | :--- |
| **软件与线程层级** | **CTA** | Cooperative Thread Array | 协作线程阵列（即 CUDA 线程块 Thread Block），同一 CTA 的所有线程被共同分配在同一个 SM 上并发驻留执行（由 SM 内的 Warp 调度器交错调度各线程束）。 | `US20230289189A1 [0098], [0102]` |
| | **CGA** | Cooperative Group Array | 协作组阵列（新增层级，位于 Grid 与 CTA 之间），由一组 CTA 组成，硬件保证同一 CGA 的所有 CTA 在指定的同一硬件域（如同一 `GPC`）内并发驻留运行（保证共同取得前向进展，但不要求同周期瞬间启动或退出，详见 §3.5）。 | `US20230289189A1 [0110]-[0113], [0235]` |
| | **GPC_CGA** | GPC-level CGA | 硬件域指定为单个 `GPC` 的 CGA；其所有 CTA 并发驻留在同一 `GPC` 内的**一个或多个 SM** 上（`LOAD_BALANCING` 模式下可共驻同一 SM，`MULTI_CAST` 模式下每 SM 至多 1 个同 CGA 的 CTA），支持 `DSMEM` 与硬件屏障。 | `US20230289189A1 [0133], [0147], [0194]-[0195]` |
| **计算与分区层级** | **PPU / GPU** | Parallel Processing Unit / GPU | 并行处理单元 / 图形处理器芯片整体。 | `US12020035 col. 15 ll. 10-24` |
| | **μGPU (uGPU)** | Micro-GPU | 微 GPU 分区（如 `uGPU0`、`uGPU1`），将大型 GPU 的计算资源（GPCs）与存储资源（L2/FBPs）划分为子分区，支撑 MIG（多实例 GPU）及互连层级划分。 | `US20230289189A1 [0023], [0137]` |
| | **GPC** | Graphics / General Processing Cluster | 图形/通用处理簇（注：两份专利中对 GPC 全称混用 Graphics 与 General，指同一硬件层级），包含多个 `CPC`/`TPC`/`SM` 及内部 `GXBAR` 网络。 | `US20230289189A1 [0022]` / `US12020035 col. 15 l. 36` |
| | **CPC** | Compute Processing Cluster | 计算处理簇，是 `GPC` 物理设计中共同优化的一组 `TPC` 的集合（典型实施例中 1 个 GPC 含 3 个 CPC，每个 CPC 含 6 个 SM），共享 `GPCMMU` 与 `GPCARB`。 | `US12020035 col. 13 ll. 26-28` / `US20230289189A1 [0299]` |
| | **TPC** | Texture Processing Cluster | 纹理处理簇（典型实施例中每个 TPC 包含 2 个 SM 并共享 1 个 `TPCARB`）。 | `US20230289189A1 FIG. 3, FIG. 21C` |
| | **SM** | Streaming Multiprocessor | 流式多处理器，包含多种数学核心（INT32/FP32/FP64/Tensor Core）、寄存器堆、LSU、TMA 以及本地 `Shared Memory / L1 Cache`。 | `US20230289189A1 [0021], [0103]` |
| **存储与寻址单元** | **SMEM / SHM** | Shared Memory | SM 内部的低延迟片上高速共享内存（常与 L1 Data Cache 统一配置容量，如 128KB 或 192KB）。 | `US20230289189A1 FIG. 2C` / `US12020035 col. 22 l. 65` |
| | **DSMEM** | Distributed Shared Memory | 分布式共享内存，物理上分散在各 SM 的本地 `SMEM` 中，逻辑上映射到统一通用地址空间窗口（`SWin64`），允许同 CGA 跨 SM 直接读写与原子访问。 | `US20230289189A1 [0077]-[0078], FIG. 18` |
| | **FBP** | Frame Buffer Partition | 帧缓冲分区（内存分区），包含多个 `L2 Cache` 分片（Slices）与内存控制器（`FB / MC`），向下连接 `HBM` 堆栈。 | `US12020035 FIG. 6, col. 13 ll. 12-14` |
| | **TMA / TMAU** | Tensor Memory Access Unit | 张量内存访问单元，耦合于 SM，支持多维张量异步搬运、写入布局重排（Swizzling，按源张量属性重排数据）、越界填充（Z-filling，以预定值填充越界位置）及可编程多播加载指令（`UTMALDG`）。 | `US12020035 col. 10 ll. 7-25, col. 11 ll. 32-39, FIG. 11A` |
| | **GPCMMU / uTLB** | GPC Memory Management Unit / micro-TLB | 位于 CPC 内：对全局访存执行虚实地址转换；**对 SM-to-SM 流量则在实施例中复用 `uTLB` 执行地址哈希（Address Hash）** 以分散多路径流量、缓解驻留拥塞。 | `US20230289189A1 [0297], [0305]` |
| **NoC 交换与接口模块** | **MXBAR** | 主/内存交叉开关（原文未展开缩写；对应 `REQ XBAR` & `RESP XBAR` / `Crossbar 706`） | 连接各 `GPC` 与全局 `L2 Cache Slices`（经由 `LRC`）的交叉开关网络；响应方向具备奇偶多点投递（Multidrop）能力。 | `US20230289189A1 [0297], FIG. 21A` / `US12020035 FIGS. 2A, 7-9A` |
| | **GXBAR** | GPC 内部交叉开关（原文未展开缩写；含 `GX0`, `GX1`） | **仅位于单个 `GPC` 内部** 的分层交叉开关（实施例中由两个 $6 \times 6$ 开关构成逻辑 $12 \times 12$ 连通网络），专供同 GPC 内 SM 之间低延迟直连通信。 | `US20230289189A1 [0298], [0304], FIGS. 21A-21B` |
| | **LRC** | L2 Request Coalescer | **L2 请求合并器**，位于 `XBAR` 与每个 `L2 Slice` 之间：保存多播请求的元数据，向 L2 发不含多目标列表的读请求，待 L2 返回数据后匹配并重新拼装为多播响应包。 | `US12020035 col. 5 l. 28 – col. 6 l. 7, FIG. 2B` |
| | **TPCARB** | TPC Arbiter（TPC 仲裁器） | TPC 级仲裁器，汇聚并仲裁同一 `TPC` 内多个 SM 发出的请求/响应流。 | `US20230289189A1 [0309], FIG. 21C` |
| | **GPCARB-IG / EG** | GPC Arbiter Ingress / Egress | 位于每个 `CPC` 内的入口/出口交换仲裁器：`GPCARB-IG` 是将流量分流至 `GXBAR`（SM2SM）或 `MXBAR`（L2）的**核心分叉点**；`GPCARB-EG` 负责向目标 CPC 内的各 SM 分发响应或执行 1:M 多播复制。 | `US20230289189A1 [0299]-[0309], FIGS. 21A-21D` / `US12020035 FIG. 9B` |
| | **GXC / GXC_CPC** | GPC 侧多点投递过滤接口（原文未展开缩写） | `MXBAR` 多点投递总线进入 `GPC` 后的接口层：每个 `GXC_CPC` 检查多播包中的 `cpc_id_bitmask`，匹配则转发给对应 CPC 的 `GNIC/GPCARB-EG`，否则丢弃。 | `US12020035 col. 13 ll. 37-51, FIG. 8` |
| | **GNIC** | Generic Network Interface Controller | 通用网络接口控制器，连接 SM（`tex2gnic` / `gnic2tex`）、`GPCARB` 与 `GXC` 的网络接口层。 | `US20230289189A1 [0196], FIG. 22` / `US12020035 FIG. 8` |
| **调度与同步控制** | **CWD / GPM / MPC** | Compute Work Distributor / GPC 内管理电路块（`GPM`，原文未展开缩写） / M-Pipe Controller | 三级硬件任务调度与生命周期管理链：`CWD` 负责全局两遍投机启动与线性内存槽分配；`GPM` 驻留于 GPC 内管理 `gpc_local_cga_id`、活跃 CTA 计数与 CGA 级硬件屏障；`MPC` 驻留于 DPC/SM 侧管理 CTA 启动、退出与 `DSMEM` 冲刷（Flush）。 | `US20230289189A1 [0156], [0206], [0296], FIGS. 13, 15A-15B` |
| | **SYNCS / CGABAR / MEMBAR** | 同步单元（`SYNCS unit`） / CGA Barrier / Memory Barrier | 多层次同步机制：`CGABAR` 用于 CGA 启动与退出门控；`SYNCS` 在“期望字节全部到达 **且** 设定字节数的屏障 `ARRIVE` 全部完成”双条件满足时解除数据等待；双相位 `MEMBAR` / `MEMBAR.ASYNC` 在保证内存序的同时避免冻结整个 SM。 | `US20230289189A1 [0267]-[0288]` / `US12020035 col. 12 l. 30 – col. 13 l. 4` |

---

## 第 2 章：宏观视角——英伟达 GPU 的计算/存储层级与全局互连架构

对 NoC 初学者而言，阅读芯片架构专利最容易迷失的地方在于：**一张图画的是整颗芯片，下一张图突然跳到了某个角落里的一个小开关。** 本章我们先把镜头拉到最高空，严格依据两份专利的架构图，由外向内建立起完整的空间坐标系，彻底搞清楚 **“芯片里有哪些模块，谁包着谁，谁又连着谁”**。

---

### 2.1 从芯片封装到计算核心的硬件物理层级

结合 `US20230289189A1`（`FIGS. 2C, 3, 4, 5, 5A`）与 `US12020035`（`FIGS. 6, 7, 10, 11A, 11B, 12`），现代英伟达大型计算 GPU 呈现出清晰的 **“五级计算层级 + 两级片上缓存/主存层级”**。

#### （1）整芯片级（Packaged Part / DIE）与微 GPU 分区（`μGPU`）

我们先对比两份专利中最核心的两张全芯片顶层架构图：`US20230289189A1 FIG. 5A`（基准双 `μGPU` 架构）与 `US12020035 FIG. 6`（加入 `LRC` 多播支持的双 `μGPU` 架构）。

![US12020035 FIG. 6: 包含 uGPU0/uGPU1 分区、XBAR 与 LRC（L2 请求合并器）的 GPU 芯片顶层架构图（注：专利原图为横向排版，顺时针旋转 90° 观看）](images/US12020035/11_274_239_1223_1954_0.jpg)

*图解（`US12020035 FIG. 6`，对照 `US20230289189A1 FIG. 5A` `images/US20230289189A1/9_313_234_1164_1959_0.jpg`）：请将原图顺时针旋转 90° 阅读。整个封装器件（`Packaged Part`）由主芯片裸片（`DIE`）与外围的 6 组高带宽内存堆栈 **`HBM (High BW Mem stack)`** 组成。`DIE` 内部划分为三个顶层区域：*
1. **两个对称的微 GPU 分区（`uGPU0` 与 `uGPU1`，虚线框）**：
   - 每个 `uGPU` 上半部分包含 **`GPC (4) (Graphics Processing Cluster)`**（即 4 个叠放的 GPC）；每个 GPC 内示意展示了两组 **`SM (8) (Streaming Multiprocessor)`**（每个 SM 标注了 `CORE (64 FMA)(256KB RF)` 与 `(Load/Store/Texture)`，在 `US20230289189A1 FIG. 5A` 中还明确标出了 `(128KB)` 本地存储容量），所有 SM 向下连接到 GPC 内的 **`MMU (Mem Management Unit)`**。
   - 每个 `uGPU` 中间横亘着一条主交叉开关 **`XBAR (Crossbar)`**；注意 **`uGPU0` 的 `XBAR` 与 `uGPU1` 的 `XBAR` 之间有一条双向水平箭头相连**，既支持全芯片统一互联，又能在开启多实例 GPU（`MIG`）模式时将物理计算资源与 L2/HBM 分区做安全隔离（`US12020035 col. 8 l. 61 – col. 9 l. 22`；`US20230289189A1 [0023], FIG. 5`）。
   - 每个 `uGPU` 下半部分绘出了 3 组叠放的帧缓冲分区示意框 **`FBP (Frame Buffer Partition)`**，每组 `FBP` 内含 **`L2 CACHE`** 与内存控制器 **`FB (Mem Controller)`**，再通过多通道接口直连封装上的 3 组 **`HBM`** 堆栈图标（注：图中采用叠放框体表示多实例模块，具体交换网络实施例中的 FBP 与 L2 Slice 数量详见第 4.4 节对 `FIG. 7` 的独立说明）。
   - **两份专利顶层图的关键差异**：对比 `US20230289189A1 FIG. 5A`，`US12020035 FIG. 6` 在每个 `uGPU` 的 **`XBAR` 与每组叠放的 `FBP` 图标之间新增了标有 `LRC`（L2 Request Coalescer，L2 请求合并器）的叠放椭圆模块**（如 `col. 9 ll. 21-22` 所述按 L2 Slice 配属 `per L2 slice LRC`）——这正是可编程多播在主存缓存侧的核心硬件锚点！
2. **右侧位于 `uGPU` 虚线框外、`DIE` 边界内的高速 I/O 枢纽（`HUB`）**：
   - 包含 `NVL (12)-(NVLINK IO)`（12 路 NVLink 接口，用于多 GPU / CPU-GPU 高速互联，`US12020035 FIGS. 10, 13A`）、`NVIO (NVLINK Control Block)`、`CE (20) (Copy Engine)`（20 个异步拷贝引擎）、`DIO (Direct IO)` 以及 `HUB MMU (Mem Management Unit)`，其多路输出箭头直接汇入右侧 `XBAR` 横条。

为了便于直观阅读这张横向排版的芯片全景图，下面用正向 Mermaid 架构图还原 `FIG. 6` 的框图拓扑（注：图中 `FBP x3 组叠放示意` 与 `HUB` 边界均按 `FIG. 6` 图面绘制逻辑简化表达）：

```mermaid
flowchart TD
    subgraph Package["Packaged Part (GPU 封装整体 - US12020035 FIG. 6 简化拓扑)"]
        subgraph DIE["DIE (GPU 裸片)"]
            subgraph uGPU0["uGPU0 (微 GPU 分区 0 虚线框)"]
                GPC0["GPC (4) (叠放示意: 各含 SM (8) 与 MMU)"]
                XBAR0["XBAR (uGPU0 侧主交叉开关)"]
                LRC0["LRC (叠放椭圆示意: 按 L2 Slice 配属的请求合并器)"]
                FBP0["FBP x3 组叠放示意 (各含 L2 CACHE + FB 内存控制器)"]
                GPC0 <--> XBAR0
                XBAR0 <--> LRC0
                LRC0 <--> FBP0
            end

            subgraph uGPU1["uGPU1 (微 GPU 分区 1 虚线框)"]
                GPC1["GPC (4) (叠放示意: 各含 SM (8) 与 MMU)"]
                XBAR1["XBAR (uGPU1 侧主交叉开关)"]
                LRC1["LRC (叠放椭圆示意: 按 L2 Slice 配属的请求合并器)"]
                FBP1["FBP x3 组叠放示意 (各含 L2 CACHE + FB 内存控制器)"]
                GPC1 <--> XBAR1
                XBAR1 <--> LRC1
                LRC1 <--> FBP1
            end

            subgraph HUB["HUB (位于 uGPU 虚线框外的片外与引擎枢纽)"]
                NVL["NVL (12) NVLINK IO -> NVIO"]
                ENG["CE (20) Copy Engine / DIO Direct IO"]
                HMMU["HUB MMU"]
                NVL <--> ENG
                ENG <--> HMMU
            end

            XBAR0 <-->|"跨 uGPU XBAR 互联"| XBAR1
            HMMU <--> XBAR1
        end

        HBM0["HBM Stacks x3 组图示 (高带宽内存)"]
        HBM1["HBM Stacks x3 组图示 (高带宽内存)"]
        FBP0 <--> HBM0
        FBP1 <--> HBM1
    end
```

#### （2）从 GPC 到 CPC、TPC/DPC 再到 SM 的逐级拆解

当我们把镜头推进到单个 **`GPC`** 内部时，两份专利展示了清晰的层次嵌套关系：

![US20230289189A1 FIG. 3: GPU 内部从 GPC 到 TPC 再到 SM 与 Core 的层级划分](images/US20230289189A1/6_333_313_985_1804_-1.jpg)

*图解（`US20230289189A1 FIG. 3`）：整颗 `GPU` 包含多个 `GPC`（`GPC0`, `GPC1`, ...）；每个 `GPC` 内部包含多个 `TPC`（`TPC0`, `TPC1`, ...，此外也可包含独立的计算 `SM` 阵列，`[0022]`）；每个 `TPC` 包含多个 `SM`（图中为 `SM0`, `SM1` 两个 SM）；每个 `SM` 内部包含多个运算核心（`Core0`, `Core1`, ...）。*

在此基础上，两份专利的片上网络章节（`US20230289189A1 [0297]-[0299], FIG. 21A` 与 `US12020035 col. 13 ll. 24-36, FIG. 7`）专门揭示了一个介于 `GPC` 和 `TPC` 之间的 **物理设计与互连汇聚层级——`CPC`（Compute Processing Cluster，计算处理簇）**：
- **什么是 `CPC`？** 专利原文给出明确定义：*“A CPC is a set of TPCs in the GPC that are optimized together in the physical design of the GPC.”*（`US12020035 col. 13 ll. 26-28`），且同一 `CPC` 内的所有 `TPC`/`SM` **共享同一个 `GPCMMU` 和同一组 `GPCARB` 交换仲裁器**（`US20230289189A1 [0299]`）。
- **典型实施例中的精确数量配比**（`US20230289189A1 FIGS. 21A-21C` & `US12020035 FIGS. 2A, 7`）：
  - **1 个 `GPC`** = **3 个 `CPC`**（`CPC0`, `CPC1`, `CPC2`）；
  - **1 个 `CPC`** = **3 个 `TPC`** = **6 个 `SM`**（例如 `CPC0` 管辖 `SM0~SM5`，`CPC1` 管辖 `SM6~SM11`，`CPC2` 管辖 `SM12~SM17`，合计 **每个 GPC 18 个 SM**）；
  - **1 个 `TPC`** = **2 个 `SM`**（共享 1 个 `TPCARB`）。
  *(注：专利在不同示意图中也展示了其他规模实施例，如 `FIG. 6` 示意框画了 `SM (8)`，`US20230289189A1 FIG. 15B` 调度器框图画了最多 `GPC0~GPC7`、每 GPC 最多 `SM0~SM39` 个槽位；但所有涉及片上网络微架构的数据通路图 `FIG. 21A/21B` 与 `US12020035 FIG. 7` 均统一采用 **1 GPC = 3 CPC × 6 SM = 18 SM** 的物理拓扑。)*

再进一步深入到 `GPC` 与 `SM` 的功能模块（`US12020035 FIGS. 10, 11A, 11B, 12`）：

![US12020035 FIG. 11A: 通用处理簇（GPC 1050）内部控制流及耦合了张量内存访问单元（TMAU 112）的 SM](images/US12020035/17_273_320_1234_1714_0.jpg)

*图解（`US12020035 FIG. 11A`）：在通用并行处理单元（`PPU 1000`）视图下，`GPC 1050` 通过顶部的 `Pipeline Manager 1110`、左下角的 `WDX 1180`（工作分发交叉开关）以及底部的 `MMU 1190` 与片上主交叉开关 `XBar 1070` 相连。每个数据处理簇 `DPC 1120(V)` 内含 **M-Pipe 控制器 `MPC 1130`**（负责管理 SM 上的 CTA 启动、屏障与退出冲刷）、图形图元引擎 `Primitive Engine 1135` 以及核心计算单元 **`SM 1140`**。特别注意 `SM 1140` 下方挂载的三个专用访问/加速单元：**`TMAU 112`（张量内存访问单元，正是发起可编程多播加载指令的核心硬件！）**、`Texture 1142`（纹理单元）与 `TTU 1143`（树遍历单元）。（注：在通用并行计算 GPGPU 模式下，`PROP 1115` 与 `Raster Engine 1125` 等固定图形管线会被旁路，`col. 23 ll. 30-45`。）*

最后看单个 **`SM`** 的内部微架构（`US12020035 FIG. 12` 与 `US20230289189A1 FIG. 2C`）：

![US12020035 FIG. 12: 流式多处理器（SM 1140）内部组成与片内互连](images/US12020035/19_328_403_1130_1536_0.jpg)

*图解（`US12020035 FIG. 12`）：`SM 1140` 内部同样是一个微缩的计算+互连系统：`Instruction Cache 1205` 向 `Scheduler Unit 1210(K)` / `Dispatch 1215` 供指，驱动海量线程束（Warp，每 Warp 32 线程）访问 `Register File 1220`，并在运算核心 `Core 1250(L-1)`（含 FP32/INT32/FP64/Tensor Cores）、特殊函数单元 `SFU 1252(M-1)` 和加载/存储单元 `LSU 1254(N-1)` 上并行执行。**重点关注底部的两层**：SM 内部有一个本地交叉开关 **`Interconnect Network 1280`**，连接寄存器堆、`LSU` 与最底部的 **`Shared Memory/L1 Cache 1270`**（容量例如 128KB 或 `US20230289189A1 FIG. 2C` 中的 192KB），再向下进出 `MMU 1290` 与片上网络交互。两份专利所操作的 `DSMEM` 数据段，物理上就存放在每个 SM 的这块 **`Shared Memory/L1 Cache 1270`** 的 SRAM 存储体（Banks）之中！*

---

### 2.2 软件执行层级的同步演进：从 Grid-CTA 到 CGA

理解了芯片的物理层级（`GPU -> uGPU -> GPC -> CPC -> TPC -> SM`），我们就能立刻明白为什么软件编程模型必须随之升级。

在传统 CUDA 模型中，线程层级只有扁平的四层：`Grid -> CTA (Thread Block) -> Warp -> Thread`（`US20230289189A1 [0098]-[0105], FIGS. 8, 9, 10A`）。硬件只保证 **1 个 CTA 内的所有线程被分配到同 1 个 SM 上并发驻留运行**（注：此处“并发/同时运行”指所有线程束 Warp 均在 SM 上获得资源槽位并由 Warp 调度器交错推进，而非所有线程在完全相同的时钟周期发射指令）；而同一个 Grid 里的不同 CTA 可能被分配到芯片任意位置的 SM 上，甚至可能因为资源不足而一前一后 **串行执行**！这意味着：如果 CTA 0 想直接去读 CTA 1 在另一个 SM 上的共享内存，CTA 1 可能压根还没启动，或者跑在完全跨区的另一个 `uGPU` 上，甚至会因为互相等待而直接死锁（`[0105]`）。

为此，专利引入了与 GPU 物理硬件拓扑严格对齐的 **协作组阵列（CGA）新层级**（`US20230289189A1 [0109]-[0149], FIGS. 10A-10B, 12`）：

![US20230289189A1 FIGS. 10A & 10B: 传统四级线程层次与新增的 CGA（GPU-CGA / uGPU-CGA / GPC-CGA）层次对比（注：专利原图为横向排版，顺时针旋转 90° 观看）](images/US20230289189A1/14_282_588_1201_1269_0.jpg)

*图解（`US20230289189A1 FIGS. 10A & 10B`）：对比左侧 `FIG. 10A Prior Art Hierarchy`（`Grid -> CTA -> Warp -> Thread`），右侧 `FIG. 10B New Hierarchy` 在 `Grid` 与 `CTA` 之间插入了标有 `NEW` 的三级可嵌套硬件亲和层：**`GPU-CGA` -> `uGPU-CGA`（虚线框，可选）-> `GPC-CGA`**。每一种 CGA 都向硬件显式声明了空间亲和域（Spatial Affinity）：例如 `GPC_CGA` 要求其包含的所有 CTA **必须被共同调度（co-scheduled）到同一个 `GPC` 内的一个或多个 SM 上并发驻留运行**（`[0130]-[0141]`；注意“并发驻留”并不意味着所有 CTA 在同一时钟周期瞬间完成启动或同周期退出，故需配合第 3.5 节的 `CGABAR` 启动/退出硬件屏障使用，`[0235], [0267]`）！*

![US20230289189A1 FIG. 12: 四种网格组织类型（Legacy Grid、GPC_CGAs、GPU_CGAs 及两级嵌套的 GPU_CGAs of GPC_CGAs）](images/US20230289189A1/16_284_810_1116_1279_-1.jpg)

*图解（`US20230289189A1 FIG. 12`，注：原图下方两个子标题 `12(3). GPU_CGAs` 与 `12(4). GPU_CGAs of GPC_CGAs` 在排版中位于图外下方）：*
- `12(1). Legacy Grid`（`GRID_CTA`）：传统 $18 \times 12 \times 1$ 的独立 CTA 网格，无跨 CTA 并发或位置保证；
- `12(2). GPC_CGAs`（`GRID_GPC_CGA`）：相同纹理图案的相邻 $3 \times 2 \times 1 = 6$ 个小方格（标有 `G P C C G A`）组成一个 `GPC_CGA`，**硬件保证这 6 个 CTA 要么在同一个 `GPC` 内全部获得资源并发驻留启动，要么一个都不启动**，从而安全开启 SM-to-SM 通信、硬件 CGA 屏障与多播支持；
- `12(3). GPU_CGAs`（`GRID_GPU_CGA`）：粗黑线划分出 $2 \times 2 \times 1$ 个 `GPU_CGA`（每个含 $9 \times 6 \times 1$ 个 CTA），由硬件保证同一 `GPU_CGA` 的所有 CTA 同时驻留在同一颗 GPU 上（替代以往靠软件调度的 Cooperative Groups API）；
- `12(4). GPU_CGAs of GPC_CGAs`（`GRID_GPU_GPC_CGA`）：两级嵌套——粗黑框保证整个大组落在同一颗 GPU 上，内部相同花纹的 $3 \times 2$ 小组又保证各自落在同一个 `GPC` 内（`[0145]-[0149]`）。

为了兑现“**要么整个 CGA 共同获得足够资源并发启动，要么一个都不启动**”的硬件承诺，芯片前端的计算工作分发器 **`CWD 420`** 在实施例中升级为了感知硬件拓扑的多级统一工作分发器（`Unified Work Distributor, UWD`），包含顶层的 **`GPU2GPC WD 420a`** 与每个虚拟 GPC 专属的 **`GPC2SM WD 420b(0)..(7)`**（`US20230289189A1 [0169]-[0204], FIGS. 15A, 15B, 15C-2`）：

![US20230289189A1 FIG. 15B: 感知 GPC/SM 层级的多级工作分发器（GPU2GPC WD 与 GPC2SM WD）](images/US20230289189A1/21_311_207_1160_2012_0.jpg)

*图解（`US20230289189A1 FIG. 15B`）：右侧 `GPU2GPC WD 420a` 负责把 `GPC_CGA` 分发给各个 GPC（`GPC0~GPC7`）；左侧对应的 `GPC2SM WD 420b(0)~420b(7)` 负责在各自 GPC 内的 SM（`SM0~SM39`）上执行 **两遍（Two-Pass）投机启动（Speculative Launch，`[0186]-[0204]`）**：*
- **第一遍（Pass I: Speculative Query）**：假设一个 `GPU_CGA` 包含 $N$ 个 `GPC_CGA`，`GPU2GPC WD 420a` 向各 `GPC2SM WD 420b` 发送查询（Query）命令；每个 `GPC2SM WD` 利用每 SM 的空闲槽位寄存器（`free slot`）和投机启动寄存器（`launch slot`，多轮迭代中按 `free slot - current launch slot` 扣减已投机占用的资源）试探能否装下分配给它的 `GPC_CGA` 的全部 CTA，绝不真正下发任务。`GPU2GPC WD` 收集并累加各 GPC 返回的 `valid` 计数，并在多轮查询迭代中持续尝试直至累计够 $N$ 个 `valid`；若遍询后仍无法集齐足够的 `valid` 空闲槽位，则直接终止本次启动会话并稍后重试，防止部分启动引发死锁（`[0188]-[0191]`）。
- **第二遍（Pass II: Reset, Then Query+Launch）**：第一遍确认整组 CGA 都能装下后，`CWD` 先复位所有 `GPC2SM WD` 的 `launch slot` 寄存器并分配 `GPU CGA` 顺序号（用于保序重排），随后逐个对成员 `GPC_CGA` 重复执行 `query + launch` 实际启动，生成 `sm_mask` 启动掩码包广播给各 SM 的 `MPC`（`[0166]-[0168], [0199]-[0204]`）。这里硬件支持两种不同的 **CTA 放置模式**（`[0193]-[0196]`）：
  1. **`LOAD_BALANCING`（负载均衡模式）**：优先把 CTA 分给当前最空闲的 SM，因此**同一个 `GPC_CGA` 里的多个 CTA（甚至全部小 CTA）可能会被放到同一个物理 SM 上共驻运行**；
  2. **`MULTI_CAST`（多播模式）**：严格限制 **同一个 CGA 在每个物理 SM 上最多只放置 1 个 CTA**（优先选择所有 SM 都能接纳 CTA 的分区，再选部分 SM 可用的分区）。这保证了同一 CGA 的各个 CTA 必定分散在不同 SM 上，从而充分利用这批不同 SM 所提供的互连资源，并直接配合第 4 章的硬件多播机制（注：该模式仅限制同一 CGA 自身的共驻，并不禁止该物理 SM 同时驻留其他 CGA 或任务的 Warp）！

---

### 2.3 全局互连全景图：“谁连着谁”？

现在，让我们把物理层级与片上网络（NoC）彻底拼合起来，回答最核心的问题：**在整颗 GPU 和单个 GPC 内部，到底是“谁连着谁”？数据走哪条路？**

请先看 `US20230289189A1` 中信息量最大的一张全局/局部互连对比总图——**`FIG. 21A`**：

![US20230289189A1 FIG. 21A: GPC 内部三大 CPC 与两条核心片上网络（黑色 L2 全局流量 vs. 点状阴影 SM2SM 局部流量）的完整连接图（注：专利原图为横向排版，顺时针旋转 90° 观看）](images/US20230289189A1/30_225_250_1317_1964_0.jpg)

*图解（`US20230289189A1 FIG. 21A`，请顺时针旋转 90° 阅读，重点对照左上角图例：**纯黑箭头 = `L2 traffic` 全局缓存访存流量**；**点状浅灰箭头 = `SM2SM traffic` 跨 SM 分布式共享内存流量**）：*

这张图把英伟达 GPU 片上网络的精髓展现得淋漓尽致——**每个 `GPC` 内部同时连接着两张职责分明、流量互不干扰的交换网络（`MXBAR` 与 `GXBAR`），而在每个 `CPC` 内部又巧妙复用了前端接口链路！** 我们顺着图中的精确模块与端口数字逐级梳理“谁连着谁”：

1. **`CPC` 内部的计算起点（6 个带 `DSMEM` 的 `SM`）**：
   - `GPC` 内包含 `CPC0`、`CPC1`、`CPC2` 三个计算处理簇。
   - 每个 `CPC` 中间画了两组叠放的 3 个 `SM | DSMEM`（即每组 3 个 SM，每个 CPC 共 **6 个 SM**；整个 GPC 共 **18 个 SM**）。
2. **从 `SM` 出发的上行/出口共用前端（`SM -> TPCARB -> GPCMMU -> GPCARB IG`）**：
   - 每组 3 个 SM 向下发出 `3 tex2gnic`（两组共 `6` 条 `tex2gnic` 总线；在 `FIG. 21C` 中可看到每 2 个同 TPC 的 SM 先经由 `TPCARB` 仲裁）进入该 CPC 共享的 **`GPCMMU`**。
   - `GPCMMU` 处理后向下输出 `6 mmu2gpcarb` 进入该 CPC 的入口交换仲裁器 **`GPCARB IG`**（Ingress）。
3. **关键分叉路口：`GPCARB IG` 的双路分流**：
   - **黑线支路（去往全局 `L2`）**：每个 CPC 的 `GPCARB IG` 输出 `L2 REQ 6`（3 个 CPC 汇聚成 **`L2 REQ 18`**），穿出 `GPC` 边界进入全芯片/微 GPU 级主交叉开关 **`MXBAR`**，最终访问全局 **`L2`**（在 `US12020035` 中，进入 `L2` 前还会穿过 `LRC`）。
   - **点状灰线支路（留在 `GPC` 内部跨 SM 互访）**：每个 CPC 的 `GPCARB IG` 输出 `SM2SM 4`（3 个 CPC 共 $3 \times 4 = 12$ 路），直接进入 **仅驻留在当前 `GPC` 内部的专用交叉开关 `GXBAR`**！完全不踏入 `MXBAR` 半步！
4. **回到 `SM` 的下行/入口分发通路（`GXBAR / MXBAR -> GPCARB EG -> SM`）**：
   - **点状灰线返回路径（来自 `GXBAR`）**：`GXBAR` 输出总宽为 **`SM2SM 12`** 的点状总线，绕回 `GPC` 顶部后平均拆分为三路 **`SM2SM 4`**，分别送入 `CPC0` 的 **`GPCARB EG0, EG1`**、`CPC1` 的 **`GPCARB EG2, EG3`** 和 `CPC2` 的 **`GPCARB EG4, EG5`**（Egress）。
   - **黑线返回路径（来自 `L2 / MXBAR`）**：从 `L2` 经 `MXBAR` 返回的 **`L2 RESP 24`**（24 端口响应总线）进入 `GPC` 顶部，以 **多点投递（Multidrop，详见 `US12020035 FIG. 8` 中的 `GXC / GXC_CPC`）** 方式同时接入三个 CPC 的 `GPCARB EG` 模块。
   - **最后一步入核（`GPCARB EG -> SM`）**：每个 CPC 的 `GPCARB EG` 向下分出两束各 **`12 gnic2tex`** 的入核通道（对应两组各 3 个 SM，即 **每个 SM 拥有 4 个 `gnic2tex` 接收端口**，与 `FIG. 21A-1` 的 `GNIC2TEX x4` 及 `FIG. 21C` 的端口 `0, 1, 2, 3` 严丝合缝！），将数据或响应送达目标 SM 的 `DSMEM / Shared Memory`。

让我们用一张综合两份专利实施例的正向 Mermaid 拓扑图，把 **“谁连着谁”** 以及两份专利各自聚焦的硬件舞台一次性定格下来（注：图中将 `US20230289189A1 FIG. 21A` 的 GPC 内部双通路与 `US12020035 FIGS. 2A, 7, 8` 的 `LRC`、`GXC` 多播响应通路做了跨专利功能性拼接，便于建立全局视图；两份专利对请求/响应交叉开关边界的抽象层级差异详见第 4.1 节）：

```mermaid
flowchart TD
    subgraph GPC["单个 GPC 内部拓扑 (3 个 CPC x 6 个 SM = 18 个 SM)"]
        subgraph CPC0["CPC0 (SM0 ~ SM5, 其余 CPC1/CPC2 结构完全对称)"]
            EG01["GPCARB EG0, EG1 (出口仲裁 / 1:M 多播复制开关)"]
            SM_GRP["6 个 SM (Cores + TMA + 本地 DSMEM/SMEM; 每 SM 4 路 gnic2tex 入 / 1 路 tex2gnic 出)"]
            MMU0["GPCMMU / uTLB (L2 流量做虚实地址转换; SM2SM 流量做地址哈希)"]
            IG0["GPCARB IG (入口仲裁与流量分叉点)"]

            EG01 -->|"2 x 12 gnic2tex"| SM_GRP
            SM_GRP -->|"2 x 3 tex2gnic (经 TPCARB)"| MMU0
            MMU0 -->|"6 mmu2gpcarb"| IG0
        end

        GXBAR["GXBAR (GPC 内部专用 SM-to-SM 交叉开关: 双 6x6 平面 GX0/GX1) —— 专利一核心舞台"]
        GXC["GXC / GXC_CPC x3 (CPC 位掩码过滤层 - US12020035 FIG. 8)"]

        IG0 ==>|"SM2SM 4 (x3 CPC = 12)"| GXBAR
        GXBAR ==>|"SM2SM 12 -> 每 CPC 分发 SM2SM 4"| EG01
        GXC -->|"匹配 cpc_id 后经 GNIC 转发"| EG01
    end

    subgraph GlobalMemNoC["跨 GPC 全局访存网络与 L2 子系统 【专利二 US12020035 核心舞台】"]
        REQ_XBAR["MXBAR - REQ XBAR (全局请求交叉开关)"]
        RESP_XBAR["MXBAR - RESP XBAR (全局响应多点投递交叉开关)"]
        LRC["LRC (每 L2 Slice 配属的 L2 请求合并器 + 元数据追踪表)"]
        L2["L2 Cache Slices (FBP 内) <--> HBM / DRAM"]

        REQ_XBAR -->|"Mcast / Unicast Req"| LRC
        LRC -->|"普通单播 lrcreq"| L2
        L2 -->|"普通单播 L2resp"| LRC
        LRC -->|"封装多目标的 LRC Multicast Resp"| RESP_XBAR
    end

    IG0 -->|"L2 REQ 6 (x3 CPC = L2 REQ 18)"| REQ_XBAR
    RESP_XBAR -->|"L2 RESP 24 (总线 802 Multidrop)"| GXC
```

看懂了上面这张图，你就已经站在了整套英伟达 GPU 片上网络设计的制高点：
- **第 3 章**，我们将沿着粗线框出的 **GPC 内部闭环（`SM -> TPCARB -> uTLB -> GPCARB-IG -> GXBAR -> GPCARB-EG -> SM`）**，彻底拆解 `US20230289189A1` 的分布式共享内存（DSMEM）；
- **第 4 章**，我们将沿着通往下方全局网络的 **跨层多播环路（`SM -> REQ XBAR -> LRC -> L2 -> LRC -> RESP XBAR -> GXC -> GPCARB-EG -> 多个 SM`）**，彻底拆解 `US12020035` 的可编程数据多播（Multicast）！

---

## 第 3 章：深入 SM-to-SM 网络与分布式共享内存（DSMEM，基于 US20230289189A1）

本章聚焦第一份专利 **`US 2023/0289189 A1`（Distributed Shared Memory）**，从应用痛点出发，逐层剖析：多个 SM 上的本地内存如何拼成统一寻址的 `DSMEM`？指令发出的逻辑 CTA 编号如何一步步翻译成物理片上网络路由？`GXBAR` 内部那两块 $6 \times 6$ 交换芯片究竟是怎么连线的？跨 SM 并发读写时又如何避免死锁、减少确认包风暴并保证退出安全？

---

### 3.1 设计动机：打破“邻里借书必须先还回图书馆”的 SM 孤岛

在旧有 GPU 架构中，每个 SM 内部的共享内存（`SMEM`）仅允许运行在该 SM 本身上的线程通过 `LDS`（Load from Shared Memory）、`STS`（Store to Shared Memory）、`ATOMS`（Atomic on Shared Memory）指令访问（`US20230289189A1 [0031]`）。专利在 `[0032]` 段打了一个非常传神的比方：

> *“This scenario was sort of like permitting all members of the same household to share a library book amongst themselves but then requiring the book to be returned to the library in order to share the book with a neighbor.”*
> （这就好比允许同一户人家在家里传阅一本借来的书，但如果你想把这本书借给隔壁邻居看一眼，却必须先把书退回远处的市图书馆（`L2 Cache`），再让邻居自己跑去市图书馆借出来！）

这种“绕道 `L2 Cache`”的跨 SM 通信在强扩展场景下造成了两大不可接受的性能瓶颈（`[0079]-[0080]`）：
1. **Split-K 并行归约（Parallel Reductions）延迟高、抢带宽**：在深度学习小 Batch 或窄矩阵乘法中，常把累加维度 $K$ 切分给多个 SM 并行计算部分和（Split-K），最后需要把多个 SM 的部分和累加起来。没有 `DSMEM` 时，只能在 `L2 Cache` 里做归约，既慢又挤占宝贵的 L2 访存带宽；有了 `DSMEM`，一个 SM 可以直接把部分和写进另一个 SM 的共享内存甚至直接发跨 SM 归约包！
2. **超高算力下的高频同步墙（每 64~256 个时钟周期就要同步一次！）**：专利 `[0080]` 披露了一个惊人的工程量级——*“the math throughput of the SM when doing the inner loop of GEMM kernels has become so high that synchronization is required every 64-256 clock cycles across all the CTAs in the CGA.”*（现代 SM 执行 GEMM 内循环的数学吞吐实在太高了，以至于同一 `CGA` 内的所有 CTA **每隔 64 到 256 个时钟周期** 就必须跨 SM 同步一次！）如果走高延迟的 `L2 Cache`，计算核心绝大部分时间都会卡在等同步上；唯有依靠 `GPC` 内部的低延迟 `SM2SM` 专用网络，才能让跨 SM 同步不再成为算力瓶颈。

#### `CGA` 下的两类共享内存：`DSMEM` vs. `CGA Linear Shared Memory`

为此，专利为同一个 `GPC_CGA` 内的协作线程块提供了两类互补的共享存储机制（`[0207]-[0232], FIGS. 16A-16B, 17C`）：

![US20230289189A1 FIGS. 16A & 16B: 跨 SM 物理分布的 DSMEM 段经由专用互连构成的统一逻辑共享空间（注：专利原图为横向排版，顺时针旋转 90° 观看）](images/US20230289189A1/24_412_402_939_1616_0.jpg)

*图解（`US20230289189A1 FIGS. 16A & 16B`，请顺时针旋转 90° 阅读）：*
- 上半部分 `Fig. 16A` 展示了物理视图：`SM0`（运行 `CTA0`，本地 `Shared Mem` 中划出 `DSMEM0`）、`SM1`（运行 `CTA1`，含 `DSMEM1`）……直至 `SMN`（运行 `CTAN`，含 `DSMEMN`），通过底部的 **`Dedicated DSMEM Interconnect`（专用 DSMEM 互连网络）** 相连，直接支持跨 SM 的 **`Reads, Writes, Atomics`**。
- 下半部分 `Fig. 16B` 展示了程序员看到的逻辑视图：分散在各个 SM 里的 `DSMEM0`、`DSMEM1`……`DSMEMN` 共同组成了同一 `CGA` 内任意 CTA 均可直接寻址访问的分布式共享内存池（`Any CTA in CGA can access`）。

![US20230289189A1 FIG. 17C: 按硬件域（GPC_CGA）严格隔离的 CTA DSMEM 与 CGA Linear Shared Memory](images/US20230289189A1/26_339_561_974_1325_-1.jpg)

*图解（`US20230289189A1 FIG. 17C`）：图中同时展示了 `GPC_CGA 0`（包含运行在 `SM 0`、`SM 1` 上的两个 CTA）与 `GPC_CGA 1`（包含运行在 `SM 2`、`SM 3` 上的两个 CTA）。注意两点关键设计：*
1. **两级互补容量**：除了驻留在各 SM 片上 SRAM 内的低延迟 **`CTA DSMEM`**（通过水平双向箭头跨 SM 直访），每个 `GPC_CGA` 还可以访问一块位于全局内存（由 `L2 Cache` 缓存、底层为 DRAM）中的 **`CGA Linear Shared Memory`（CGA 线性共享内存）**。当共享数据量超大、塞不进各 SM 的片上 `SMEM` 时，可放入线性编址的 `CGA Linear Shared Memory`；硬件 `CWD` 通过分配唯一的 `CGA_linear_memory_slot` 槽号进行限流（Throttling），既无需改动 `MMU`/`L2` 硬件，又能控制总内存占用（`[0218]-[0232], FIGS. 13, 14A-14B`）。
2. **严格的硬件域安全隔离**：`GPC_CGA 0` 内的线程只能在 `SM 0` 和 `SM 1` 之间互访 `CTA DSMEM` 及专属的线性共享内存，**绝对无法越界看到或访问 `GPC_CGA 1`（`SM 2`、`SM 3`）的 `DSMEM`**，反之亦然（`[0220]`）。这种硬件隔离对多租户并发执行至关重要。

---

### 3.2 DSMEM 地址空间映射与三表接力路由机制

既然 `DSMEM` 物理上散落在同一个 `GPC` 内不同 SM 的本地 SRAM 里，甚至一个 CTA 在启动前根本不知道自己和同伴会被调度器分到哪几个物理 SM 上，那么 **线程里写的一条访存指令，是怎么精准找到同伴所在的物理 SM 和具体 SRAM 偏移地址的？**

专利通过 **“分段式通用地址空间窗口 + 源端与目的端三级硬件查表（含 CAM）”** 完美解决了虚拟化寻址问题（`[0236]-[0264], FIGS. 18, 19`）。

#### （1）通用地址空间中的 `4GB SWin64` 分段窗口与“地址空洞”

![US20230289189A1 FIG. 18: 包含 4GB DSMEM 窗口（SWin64）及 256 个 16MB CTA 分段槽位的通用地址映射图](images/US20230289189A1/27_449_357_736_1734_-1.jpg)

*图解（`US20230289189A1 FIG. 18`，与 `US12020035 FIG. 5` 同源）：*
- 左侧为 SM 看到的统一通用地址空间（**`Generic Address`**，其余大部分空间映射到由 L2/DRAM 支撑的 Global Memory）。其中专门开辟了一个大小为 **`4GB`（4 GiB）** 的共享窗口 **`SWin64`**，标记为 **`DSMEM address`**。
- 右侧将该 `4GB` 窗口放大展开（标注支持 `Shared Access: LDS/STS/SYNCS/TMA/etc`）：该示例的 `4 GiB` 窗口按固定的 **`16MB`（16 MiB）** 步长可容纳 $\frac{4\text{ GiB}}{16\text{ MiB}} = 256$ 个分段槽位，按零基（0-based）编号应对应 **`CTAID = 0` 至 `CTAID = 255`**（专利正文 `[0240]` 明确说明可激活 **256 个映射** 以容纳一个 GPC-CGA 内最多 32、64、128 或 256 个 CTA，实际激活的窗口数量取决于当前 CGA 真正包含的 CTA 个数，`[0241]`。**原图勘误提示**：`US20230289189A1 FIG. 18` 与 `US12020035 FIG. 5` 将最末一个槽位印作了 `CTAID = 256`——若按零基计算第 256 号槽位起始偏移已达 `0x1_0000_0000` 越出 4 GiB 窗口，属于原图配字相对窗口容量与 `[0240]` 映射数的一位偏差，本文按地址容量 `0~255` 解释）。
- **为什么每个槽位跨度 16MB，但里面只有顶部一小块标着 `shared`（高度 `SMemSz`）？** 因为每个 CTA 实际申请的本地共享内存大小 `SMemSz`（如 `8KB`、`16KB`、`32KB` 等，由软件配置，`[0246]`）远小于 `16MB` 槽位跨度！因此，不同 CTA 的有效共享内存段之间存在着未分配的 **“地址空洞（discontinuous blocks / holes in the address space）”**（`[0214], [0239]`）。任何落入空洞或超出当前 CGA 实际已分配 CTA 范围的越界访问，都会被硬件拦截报错！

基于这一地址布局，专利支持 **两种指令寻址格式**（`[0236], [0242]-[0245]`）：

1. **共享内存专用指令格式（如扩展后的 `LDS` / `STS`）**：
   ```text
   +----------------------+------------------+
   |  CTA ID within CGA   |   SMEM Offset    |
   +----------------------+------------------+
   ```
   *巧妙的向后兼容性*：线程可通过新增的特殊寄存器读取指令 `S2R` 获知自己在当前 CGA 中的一维编号 `CGA_CTA_id`（见 `FIG. 12A`，网格三维坐标 `(7,3,0)` 的 CTA 在其 $3 \times 2$ `GPC_CGA` 内的一维 `CgaCtaId = 4`，`[0151]-[0154]`）；对完全不知道 CGA 存在的旧代码，高位 `CTA ID within CGA` 为 `0`（或指向自身），即默认访问本 SM 自己的本地共享内存（`[0243]`）。

2. **通用地址空间指令格式（如通用 `LD` / `ST` / `ATOM` / `TMA` / `SYNCS` 指令）**：
   ```text
   +-----+-----------------------+----------------------+------------------+
   |  0  |  DSMEM/SMEM Aperture  |  CTA ID within CGA   |   SMEM Offset    |
   +-----+-----------------------+----------------------+------------------+
   ```
   其中 `DSMEM/SMEM Aperture`（窗口基址）保存在硬件寄存器中，标识该地址落在 `FIG. 18` 的 `DSMEM address` 窗口内；中间位域 `CTA ID within CGA` 指定要访问同一个 CGA 里的哪一个同伴 CTA；低位 `SMEM Offset` 指定该同伴 CTA 共享内存段内的字节偏移（`[0244]-[0245]`）。

#### （2）从逻辑 `CgaCtaId` 到物理 `SM_id` 与物理 SRAM 基址的三表接力（`FIG. 19`）

当源 SM（`Source SM`）上的某个线程束（物理编号 `WarpId = X`）执行上述指令、想要访问同一 CGA 内逻辑编号为 `CgaCtaId = A` 的同伴 CTA 时，硬件如何路由？请看专利 **`FIG. 19`** 揭示的三级硬件查表流水线：

![US20230289189A1 FIG. 19: 源 SM 与目的 SM 之间的 DSMEM 路由表与 CAM 基址查找硬件结构](images/US20230289189A1/28_288_740_1097_962_-1.jpg)

*图解（`US20230289189A1 FIG. 19` 及 `[0258]-[0264]` 伪代码结构体逐级拆解）：*

1. **第一步（源 SM 内，表 `5002` `SmCgaSlot (64 entry)`）——由物理 `WarpId` 查所属的本地 CGA 槽位**：
   - 一个 SM 上可能同时交错运行着多达 64 个物理 Warp，它们可能属于不同的 CGA。
   - 源 SM 先用当前发起访存的物理 `WarpId` 索引 64 项的 **`SmCgaSlot` 表（`5002`，正文中亦称 `bl_table`）**，查出该 Warp 归属于本 SM 上的哪一个活跃 CGA 槽位 `SmCgaSlot`（最多支持 8 个活跃槽位）。
2. **第二步（源 SM 内，表 `5004` `SM2SM Routing Table (8 entry)` + `5006` `32:1` 多路选择器）——查出 `gpc_local_cga_id` 与目标物理 `SM_id`**：
   - 每个 CTA 启动时，`MPC` 都会向 GPC 内所有 SM 广播启动映射信息，各 SM 实时维护自己的 8 项 **`SM2SM Routing Table`（`5004`，即结构体 `cga_cta2sm_dir[k]`）**。
   - 根据 `[0258]` 给出的精确硬件结构体定义，该表每一项存储：
     - `U008 gpc_local_cga_id`（8 比特 GPC 局域唯一 CGA 标识符，由 `GPM` 在 CGA 启动时分配）；
     - 数组 `sm_id_of_cta_in_cga[j]`，其中每个元素由 **`{U004 tpc_id, U001 sm_id_in_tpc}`**（4 比特 TPC 编号 + 1 比特 TPC 内 SM 编号 = 5 比特物理 SM 地址）组成！
   - 硬件用指令地址中提取出的逻辑目标编号 **`CgaCtaId`** 控制 **`32:1` 多路选择器（`5006`，表明单个 CGA 在该路由结构下可索引最多 32 个 CTA）**，选出目标 CTA 所在的物理 **`SM_id`**！
3. **第三步（穿越片上网络 `5008 Interconnect` -> 目的 SM 内，表 `5010` `ShMemBase CAM (8 entry)`）——在目标 SM 上关联匹配物理 SRAM 基址与边界**：
   - 源 SM 将目标物理 `SM_id` 交给片上网络（`5008`）做硬件路由，同时在数据包中携带 **`{GpcLocalCgaId (8-bit), CgaCtaId (5-bit)}`** 及经编码的段内偏移字段（如短写包 `[0250]` 中的 `U011 cgamem_offset` 及子行掩码字段，详见 §3.4 位宽分析）。
   - 数据包抵达目的 SM（`Target SM / Dest SM`）后，目的 SM 用 `{gpc_local_cga_id, cta_id_in_cga}` 作为查找标签（`look_up_tag`），在 8 项的 **内容可寻址存储器 `ShMemBase CAM (8 entry)`（`5010`，即 `shmem_base_CAM[k]`）** 中做并行关联匹配！
   - **细节追问：既然已经路由到了目标 SM，为什么 CAM 匹配标签里除了 `gpc_local_cga_id`，还必须带上 `cta_id_in_cga`？**
     专利 `[0264]` 专门点破了原因：因为在 `LOAD_BALANCING` 调度模式下，**同一个 CGA 里的多个不同 CTA 完全有可能被分配到同一个物理 SM 上运行**！只有同时匹配 `{gpc_local_cga_id, cta_id_in_cga}`，才能唯一确定该 CTA 在目标 SM 本地 SRAM 中可重定位分配的物理基址 **`U011 shared_memory_base`**（按特定存储块粒度编码的 11 比特基址，原文未披露具体对齐粒度）和容量上限 **`U018 shared_memory_size`**（18 比特大小，`[0263]`）！
   - 如果 CAM 未命中（说明目标 CTA 已退出或非法），或请求访问范围超出了 `shared_memory_size`，目标 SM 立即拦截访问并向源 SM 发回错误通知包（`[0264], [0290]`）。

---

### 3.3 GPC 内部 SM-to-SM 物理网络拓扑与多平面路由

搞懂了寻址查表，接下来进入 NoC 小白最关心的硬核环节：**`Source SM` 和 `Target SM` 中间那根画成直线的 `5008 Interconnect`，拆开来到底长什么样？18 个 SM 之间是怎么连线的？**

我们依次拆解专利中的 `FIG. 21A-1`、`FIG. 21B` 和 `FIG. 21C`。

#### （1）SM 与片上网络的物理交界口（`FIG. 21A-1`）

![US20230289189A1 FIG. 21A-1: SM 内部运算单元、内存仲裁交叉开关（Memory Arbitration/Crossbar）与外部网络的接口](images/US20230289189A1/31_283_420_1094_1592_-1.jpg)

*图解（`US20230289189A1 FIG. 21A-1`）：在单个 `SM` 内部，上方的各类执行单元（`INT32`、`FP32`、`FP64`、`TMA`、`TEX`、`RTX`、`Tensor`、`SFU`）并非各自直连外部网络，而是统一接入底部的 **`Memory Arbitration/Crossbar`（内存仲裁与片内交叉开关）**，该交叉开关向下直连多存储体结构的 **`Shared Memory Banks`**（支持等于 Bank 数量的并行读写，`[0302]-[0303]`）。注意左右两侧伸出 SM 虚线边界的外部 NoC 接口：*
- **右侧出核端口 `TEX2TGNIC`**（注：图中多印了一个字母 T，正文统一写作 **`tex2gnic`**）：SM 向外部片上网络发送请求（含 L2 请求、SM2SM 请求）以及发回 SM2SM 读响应/写确认的唯一出口通路；
- **左侧入核端口 `GNIC2TEX x4`**：SM 从外部片上网络接收数据的 **4 条并行输入通道**。在支持 `DSMEM` 后，`Memory Arbitration/Crossbar` 被扩展为允许直接根据外部其他 SM 从 `GNIC2TEX` 送入的报文（含命令、地址与数据）对本地 `Shared Memory Banks` 执行读、写与原子（Read-Modify-Write）操作（`[0303]`）！

#### （2）公用前端与 `GPCARB-IG` 流量分叉点（`FIG. 21C`）

当报文从 SM 的 `tex2gnic` 端口发出后，它是如何走到 `GXBAR` 或 `MXBAR` 的？请看 **`FIG. 21C`**：

![US20230289189A1 FIG. 21C: 同 TPC 双 SM 共用前端链路（TPCARB -> uTLB -> GPCARB-IG）及向 GXBAR 与 MXBAR 的分叉结构](images/US20230289189A1/33_230_519_1259_1196_-1.jpg)

*图解（`US20230289189A1 FIG. 21C` 及 `[0307]-[0308]`）：*
1. **顶部双 SM（同一 `TPC` 内）**：每个 `SM` 顶部都有 `0, 1, 2, 3` 共 4 个接收端口接入来自 `RESPONSE NETWORK` 的 `gnic2tex_data`（承载 `VC-BLOCKING` 与 `VC-RESP` 虚拟通道）；每个 `SM` 底部各输出 1 路 `tex2gnic_fold`（承载 `VC-BLOCKING` 与 `VC-RESP`）进入该 TPC 共享的 **`TPCARB`**。
2. **`TPCARB -> 双 uTLB`**：`TPCARB` 在同一 TPC 的两个 SM 之间完成仲裁后，向下通过两路并行通道送入两个 **`uTLB`**（微快表，隶属于 `GPCMMU`）。
   - **极其精妙的硬件复用（`[0305], [0309]`）**：对于发往全局内存（L2）的访存，`uTLB` 正常做虚实地址转换；但对于 **SM-to-SM（DSMEM）流量**，既然物理 `SM_id` 和 `gpc_local_cga_id` 已经在源 SM 查表得出，根本不需要页表转换，硬件便直接复用 **`uTLB` 对访存地址执行哈希运算（Address Hash）**！这个哈希值用来干什么？马上在 `FIG. 21B` 揭晓！
3. **`GPCARB-IG` 分叉点**：从 `uTLB` 出来的 `mmu2gpcarb_ltp_fold`（标有 `VC-BLOCKING`、`VC-RESP`、`VC-NB`）进入 CPC 级的入口交换器 **`GPCARB-IG`**。正如专利 `[0307]-[0308]` 强调，前面这段 `SM -> TPCARB -> GPCMMU uTLB -> GPCARB-IG` 是 **SM2SM 流量与全局 L2 流量的公用路径（Common Path）**，最大化节省了连线面积与逻辑；而在 `GPCARB-IG` 底部正式一分为二：
   - **左路 `gpcarb2gxbar_fold`（`VC-BLOCKING`, `VC-RESP`）**：进入 GPC 内部专用的 **`GXBAR`**，再由 `GXBAR` 经 `gxbar2gpcarb_fold` 送往左上方虚线所示的 GPC 内部请求/响应网络；
   - **右路 `gnic2xbar_fold`（`VC-BLOCKING`, `VC-NONBLOCKING`）**：穿出 GPC 进入全局 **`MXBAR`**。

#### （3）`GXBAR` 核心拓扑：双 $6 \times 6$ 交换平面构成的逻辑 $12 \times 12$ 连通网络（`FIG. 21B`）

现在让我们掀开 `GXBAR` 的顶盖，细看专利 **`FIG. 21B`** 展示的 18-SM 全互连拓扑！

![US20230289189A1 FIG. 21B: GPC 级 SM-to-SM 交换网络（GXBAR：双 6x6 开关 GX0 与 GX1 连接 3 个 CPC 共 18 个 SM）的完整端口连线图（注：专利原图为横向排版，顺时针旋转 90° 观看）](images/US20230289189A1/32_244_189_1290_2012_0.jpg)

*图解（`US20230289189A1 FIG. 21B`，请顺时针旋转 90° 阅读，使得 `SRC` 在左、`DEST` 在右、`Data Flow` 箭头从左向右）：*
- **注意左右两侧的 `SM0 ~ SM17` 是同一批物理 SM**：左侧 `SRC` 表示它们作为发送端时的入口连接，右侧 `DEST` 表示它们作为接收端时的出口连接（`[0304]`）。
- **左侧入口汇聚（`SRC -> IG0 / IG1 / IG2`）**：
  - `CPC0` 的 6 个 SM 按奇偶排列为 `{SM0, SM2, SM4}` 与 `{SM1, SM3, SM5}`，6 条输入线汇聚到 `CPC0` 的入口模块 **`IG0 (GPCARB IG)`**；
  - `CPC1` 的 `{SM6, SM8, SM10}` 与 `{SM7, SM9, SM11}` 汇聚到 **`IG1 (GPCARB IG)`**；
  - `CPC2` 的 `{SM12, SM14, SM16}` 与 `{SM13, SM15, SM17}` 汇聚到 **`IG2 (GPCARB IG)`**。
- **中间核心交换层（`GPC Level Network`：双 $6 \times 6$ 开关平面 `GX0` 与 `GX1`）**：
  - 专利在此实施例中采用了 **两个并行的 $6 \times 6$ 交叉开关 `GX0`（端口 `0~5`）和 `GX1`（端口 `0~5`）**，合计提供 12 个输入端口与 12 个输出端口的逻辑 $12 \times 12$ 跨簇全连通能力（与 `FIG. 21A` 中的 `SM2SM 4` × 3 = `SM2SM 12` 吻合；注：由两块独立 $6 \times 6$ 开关并联组成的逻辑 $12 \times 12$ 网络不等于任意 12 端口置换均无内部冲突的单体 $12 \times 12$ Crossbar，图中两侧虚线还标注了 `6 Ports In GPC Other` 的端口边界）。
  - 仔细追踪图中从 `IG0, IG1, IG2` 连向 `GX0` 和 `GX1` 左侧输入端口 `0~5` 的每一根斜线（**每个 `IG` 对每个交换平面各有 2 条输入连接**）：
    - **`IG0`（来自 `CPC0`）输出 4 根线**：2 根接入 `GX0`（端口 `0` 和端口 `3`），2 根接入 `GX1`（端口 `0` 和端口 `3`）；
    - **`IG1`（来自 `CPC1`）输出 4 根线**：2 根接入 `GX0`（端口 `1` 和端口 `4`），2 根接入 `GX1`（端口 `1` 和端口 `4`）；
    - **`IG2`（来自 `CPC2`）输出 4 根线**：2 根接入 `GX0`（端口 `2` 和端口 `5`），2 根接入 `GX1`（端口 `2` 和端口 `5`）。
- **右侧出口分发（`GX0 / GX1 -> EG0..EG5 -> DEST SM0..SM17`）**：
  - 每个 CPC 拥有 **两个出口仲裁块（`EG`）**，专门按 **偶数 SM / 奇数 SM** 分组管辖 3 个 SM（**每个 `EG` 从每个交换平面各接收 1 条输出连接**）！追踪图中右侧连线：
    - `GX0` 端口 `0` 与 `GX1` 端口 `0` $\rightarrow$ 汇入 `CPC0` 的 **`EG0`** $\rightarrow$ 分发给偶数号 **`SM0, SM2, SM4`**；
    - `GX0` 端口 `3` 与 `GX1` 端口 `3` $\rightarrow$ 汇入 `CPC0` 的 **`EG1`** $\rightarrow$ 分发给奇数号 **`SM1, SM3, SM5`**；
    - `GX0` 端口 `1` 与 `GX1` 端口 `1` $\rightarrow$ 汇入 `CPC1` 的 **`EG2`** $\rightarrow$ 分发给偶数号 **`SM6, SM8, SM10`**；
    - `GX0` 端口 `4` 与 `GX1` 端口 `4` $\rightarrow$ 汇入 `CPC1` 的 **`EG3`** $\rightarrow$ 分发给奇数号 **`SM7, SM9, SM11`**；
    - `GX0` 端口 `2` 与 `GX1` 端口 `2` $\rightarrow$ 汇入 `CPC2` 的 **`EG4`** $\rightarrow$ 分发给偶数号 **`SM12, SM14, SM16`**；
    - `GX0` 端口 `5` 与 `GX1` 端口 `5` $\rightarrow$ 汇入 `CPC2` 的 **`EG5`** $\rightarrow$ 分发给奇数号 **`SM13, SM15, SM17`**！

让我们用正向 Mermaid 图把 `FIG. 21B` 的奇偶交织双平面连接完整呈现出来：

```mermaid
flowchart LR
    subgraph SRC["源端 SM 群 (18 SMs)"]
        S_CPC0["CPC0: SM0,2,4 & SM1,3,5"]
        S_CPC1["CPC1: SM6,8,10 & SM7,9,11"]
        S_CPC2["CPC2: SM12,14,16 & SM13,15,17"]
    end

    subgraph IG["CPC 入口仲裁 (GPCARB IG)"]
        IG0["IG0 (CPC0)"]
        IG1["IG1 (CPC1)"]
        IG2["IG2 (CPC2)"]
    end

    subgraph GXBAR["GPC Level Network (GXBAR 逻辑 12x12)"]
        GX0["GX0 (6x6 Switch: In 0..5 -> Out 0..5)"]
        GX1["GX1 (6x6 Switch: In 0..5 -> Out 0..5)"]
    end

    subgraph EG["CPC 出口仲裁 (GPCARB EG)"]
        EG0["EG0 (CPC0 偶)"]
        EG1["EG1 (CPC0 奇)"]
        EG2["EG2 (CPC1 偶)"]
        EG3["EG3 (CPC1 奇)"]
        EG4["EG4 (CPC2 偶)"]
        EG5["EG5 (CPC2 奇)"]
    end

    subgraph DEST["目的端 SM 群 (同一批 18 SMs)"]
        D0_E["SM0, SM2, SM4"]
        D0_O["SM1, SM3, SM5"]
        D1_E["SM6, SM8, SM10"]
        D1_O["SM7, SM9, SM11"]
        D2_E["SM12, SM14, SM16"]
        D2_O["SM13, SM15, SM17"]
    end

    S_CPC0 --> IG0
    S_CPC1 --> IG1
    S_CPC2 --> IG2

    IG0 -->|"Port 0, 3"| GX0
    IG0 -->|"Port 0, 3"| GX1
    IG1 -->|"Port 1, 4"| GX0
    IG1 -->|"Port 1, 4"| GX1
    IG2 -->|"Port 2, 5"| GX0
    IG2 -->|"Port 2, 5"| GX1

    GX0 -->|"Out 0"| EG0
    GX1 -->|"Out 0"| EG0
    GX0 -->|"Out 3"| EG1
    GX1 -->|"Out 3"| EG1
    GX0 -->|"Out 1"| EG2
    GX1 -->|"Out 1"| EG2
    GX0 -->|"Out 4"| EG3
    GX1 -->|"Out 4"| EG3
    GX0 -->|"Out 2"| EG4
    GX1 -->|"Out 2"| EG4
    GX0 -->|"Out 5"| EG5
    GX1 -->|"Out 5"| EG5

    EG0 --> D0_E
    EG1 --> D0_O
    EG2 --> D1_E
    EG3 --> D1_O
    EG4 --> D2_E
    EG5 --> D2_O
```

**看懂这张连线图后，前面 `uTLB` 地址哈希的设计意图便十分清晰（`[0305]-[0306]`）**：
- 在任意源 SM 与任意目标 SM 之间存在 **`GX0` 与 `GX1` 两个可供选择的交换平面（且每个 `IG` 对每个平面有两条输入连接，构成多条可选路径，具体端口选择与哈希公式原文未披露）**；同时在基于地址的路由下，给定一个具体地址会确定一条唯一路径（`[0305]`）。
- 如果缺乏地址打散机制，当多个请求持续访问同一目标方向时，流量容易集中在单一路径上造成热点排队（专利称为 **“驻留拥塞 Camping scenarios”**）。通过让 `uTLB` 对访存地址执行 **地址哈希（Address Hash）**，硬件旨在将不同地址的请求分散到 `GXBAR` 的多条路径上，以提升网络整体利用率并缓解驻留拥塞！
- 此外，这种双平面 + 模块化架构提升了 **硅片鲁棒性与良率容错（Robustness & Floorsweeping，`[0306]`）**：因为跨整个 GPC 的走线较长，硬件一方面使用总线编码限制信号翻转率（Cap toggle rate）以保障电源完整性，另一方面提供固件可编程旋钮（Knobs）——万一硅片上发现网络缺陷，可限制只使用部分网络带宽（例如直接关停 `GX0` 或 `GX1` 其中一个平面，以 **半带宽 Half bandwidth 降级运行**），同时也支持屏蔽（Floorsweeping）有缺陷的单个 `TPC` 或 `CPC`！

---

### 3.4 网络报文格式、双虚拟通道（VC）与微架构流控通路

有了物理通路，数据包在上面长什么样？一去一回如何防止死锁？

#### （1）9 类 SM-to-SM 操作、10 种报文结构与短写包位域拆解

专利 `[0249]-[0251]` 的附表列出了在 `tex2gnic` / `gnic2tex` 与 `GXBAR` 上传输的 **9 类 SM-to-SM 操作及其涉及的 10 种不同报文结构**（其中写数据包 `xx2shmem_wr_data_pd` 被长写、长归约与长原子三类操作共用），并将它们严格绑定到两条虚拟通道（VC）上：

| 方向与虚拟通道（VC） | 操作类别（`SM2SM Operations`，共 9 类） | 专利报文结构名称（`Packet Name`，去重共 10 种） | 分包特征与语义说明 |
| :--- | :--- | :--- | :--- |
| **`REQUEST` 通道**<br>（亦称 `BLOCKING VC` / `VC_REQ` / `VC-B`） | **读命令** (`Read Command`) | `xx2shmem_rd_cmd_pd` | 单包读请求，期望目标 SM 返回读数据包。 |
| | **短写命令** (`Byte (Short) Write`) | `xx2shmem_byte_wr_cmd_pd` | 单包完成小粒度带掩码写入（命令头与写负载合一，节省开销）。 |
| | **长写命令** (`Full (Long) Write`) | `xx2shmem_full_wr_cmd_pd` + `xx2shmem_wr_data_pd` | 多包传输：首包为命令包，后续跟一个或多个无掩码大负载写数据包。 |
| | **长归约命令** (`Reduction`) | `xx2shmem_red_cmd_pd` + `xx2shmem_wr_data_pd` | 多包“读-改-写”：数据发往目标 DSMEM 做原子合并计算，**单向操作，不返回原值，仅需返回写确认 ACK**。 |
| | **拼接短归约** (`Concatenate Short Reduction`) | `xxx2shmem_concat_red_cmd_pd` | 单包短负载归约（注：专利原文表内前缀印有三个 `x`）。 |
| | **长原子命令** (`Atomic (Long)`) | `xx2shmem_atom_cmd_pd` + `xx2shmem_wr_data_pd` | 多包“读-改-写”：与归约类似在目标端原子更新，但**必须把结果/旧值作为读响应返回给请求端**。 |
| | **拼接短原子** (`Concatenate Short Atomic`) | `xx2shmem_concat_atom_cmd_pd` | 单包短负载原子操作。 |
| **`RESPONSE` 通道**<br>（在 `gnic2tex` 上为 `NON-BLOCKING` / `VC_RESP`） | **写确认 / 读错误** (`Write ACK / Read error`) | `xx2shmem_ack_pd` | 目标 SM 向源 SM 发回的（合并后）写操作确认包，或地址越界/CAM 未命中时的错误通知包。 |
| | **读响应数据** (`Read Response`) | `xx2shmem_rd_data_pd` | 目标 SM 向源 SM 返回的读出数据或原子操作返回值（单包或多包）。 |

我们再看专利 `[0250]` 给出的短写报文 **`struct xx2shmem_byte_wr_cmd_pd`** 的真实硬件字段编码——每一比特都有明确的微架构归宿：
- **数据与子行掩码**：`mem_datum_t wdat[4]`（内联携带写数据负载）、`U016 we_`（16 比特写使能掩码）、`U004 mask`（4 比特，指定寻址缓存行的哪一部分）、`U001 upper_half`（1 比特，指定被掩码部分的上下半区）；
- **NoC 物理路由字段**：`sm2sm_sm_gpc_id_fields dst_sm`（供 `GXBAR` 路由到目标 SM）、`sm2sm_sm_gpc_id_fields src_sm`（供目标 SM 把写确认 `Write ACK` 或错误包发回源 SM）；
- **目标端 CAM 寻址与段内偏移字段**：`U008 gpc_local_cga_id`（8 比特局域 CGA 号）+ `U005 cta_id_in_cga`（5 比特 CGA 内 CTA 号，二者共同在目标 SM 查 `ShMemBase CAM`）+ `U011 cgamem_offset`（11 比特段内地址偏移。**位宽细节提示**：由于单个 CTA 可分配 `8KB`、`16KB`、`32KB` 乃至更大共享内存、且 CAM 中的 `shared_memory_size` 为 18 比特，无缩放的 11 比特仅能索引 2048 个单元，因此 `U011 cgamem_offset` 实际上是按缓存行/数据块粒度编码的高位偏移，需与上面的 `mask`、`upper_half` 及 `we_` 组合定位到具体字节，专利原稿未披露完整的移位拼接公式）；
- **同步与屏障关联字段**：`U001 phase_id`（1 比特相位号，取 `0` 或 `1`，专用于 3.5 节避免整个 SM 停顿的双相位 `MEMBAR`！）+ `U015 barrier_addr`（15 比特屏障地址）+ `U001 barrier_addr_valid`（1 比特屏障有效标志，支持写数据的同时直接触发硬件同步屏障更新！）。

#### （2）请求走 `VC-B`、响应走 `VC-RESP` 的协议死锁避免闭环（`FIG. 21D` & `FIG. 22`）

为什么所有主动请求要走 `VC-B`（Blocking VC），而所有读返回和写确认要走 `VC-RESP`（Response / Non-Blocking VC）？这种分离旨在**避免“双方新发出的请求塞满缓冲区，从而堵死对方发回的响应包”这一典型请求-响应协议死锁模式**（`[0304]`）。请看 **`FIG. 21D`** 与 **`FIG. 22`**：

![US20230289189A1 FIG. 21D: 源 SM 与目标 SM 之间通过 VC-B（请求）与 VC-RESP（响应）构成的完整闭环路由](images/US20230289189A1/34_227_421_1231_1325_-1.jpg)

*图解（`US20230289189A1 FIG. 21D`）：*
- **左下至右上的实线去程（全部运行在阻塞请求通道 `VC-B`）**：`Source SM (SM-req)` 发出 `sm2sm_request` $\rightarrow$ `tex2gnic_fold (VC-B)` $\rightarrow$ `TPCARB` $\rightarrow$ `uTLB`（地址哈希）$\rightarrow$ `mmu2gpcarb_ltp_fold (VC-B)` $\rightarrow$ 源侧 `GPCARB-Ingress` $\rightarrow$ **`GXBAR`** $\rightarrow$ 目的侧 `GPCARB-Egress` $\rightarrow$ 4 路地址映射的 `gnic2tex_data (VC-B)` $\rightarrow$ 送达 `Target SM (SM-resp)`。
- **右上回绕至左上的返回程（全部切换到独立的响应通道 `VC-RESP`）**：`Target SM (SM-resp)` 生成 `sm2sm_response`（读数据或合并写确认）$\rightarrow$ 经自己的 `tex2gnic_fold (VC-RESP)` $\rightarrow$ `TPCARB` $\rightarrow$ `uTLB` $\rightarrow$ 目的侧 `GPCARB-Ingress` $\rightarrow$ 再次穿越 **`GXBAR`**（虚线箭头表示响应可走 `GXBAR` 内的不同路由分支回到源侧，`[0309]`）$\rightarrow$ 源侧 `GPCARB-Egress` $\rightarrow$ 4 路 `gnic2tex_data (VC-RESP)` $\rightarrow$ 回到 `Source SM (SM-req)`！

再把放大镜推到最深处——看看 **`FIG. 22`** 中两个对称的 SM（`SM_m` 与 `SM_n`）内部的缓冲队列、信用检查器（Credit Check）与写确认合并器是如何咬合工作的：

![US20230289189A1 FIG. 22: SM_m、片上互连（SM-to-SM XBAR）与 SM_n 之间的虚拟通道队列、信用检查与写确认合并微架构图（注：专利原图为横向排版，顺时针旋转 90° 观看）](images/US20230289189A1/35_313_231_1033_1967_0.jpg)

*图解（`US20230289189A1 FIG. 22`，请顺时针旋转 90° 阅读，使左侧为 `SM_m`、中间为 `Interconnect (TPCARB, uTLB, GPCARB, GNIC, emux)`、右侧为 `SM_n`）：*

由于原图横向排版且连线密集，我们一边对照原图模块，一边用严格对应原图连线的 Mermaid 微架构数据流图梳理其中的关键机制（注：原图中每个 SM 的 `VC1 Credit check` 均位于该 SM **向外发送** `RD Resp./WR Ack` 的出口路径上；而源 SM 收到返回响应后的“响应匹配与未决事务计数器核销”见于 `FIG. 23B` 步骤 `6026` 及正文 `[0282], [0310]`，在下方 Mermaid 图中以显式标注的功能抽象框区分，不与发送端 `VC1 Credit check` 混淆）：

```mermaid
flowchart LR
    subgraph SM_m["源端 SM_m (与 SM_n 完全对称的收发微架构)"]
        TMA_m["TMA -> Count check"]
        CORE_m["Core/L1Tag -> Count check"]
        VC0_m["VC0 Credit check (发送请求前检查 VC_REQ 信用)"]
        VC1_m["VC1 Credit check (本 SM 作为目标向外发响应时检查 VC_RESP 信用)"]
        SHM_ARB_m["SHM Arbitration + XBAR"]
        SHM_m["SHM (本地共享内存)"]
        Q_REQ_IN_m["Gnic2tex_sm: VC_REQ (Blocking) -> RD Credit check"]
        Q_RSP_IN_m["Gnic2tex_sm: VC_RESP (Non Blocking)"]
        Q_L2_IN_m["Gnic2tex_0..n (来自 L2 响应队列)"]
        RSP_MATCH_m["[功能抽象: FIG. 23B 6026 / 正文 0282] 读响应匹配 & 扣减对应相位未决事务计数"]

        TMA_m --> VC0_m
        CORE_m --> VC0_m
        Q_RSP_IN_m --> SHM_ARB_m
        Q_REQ_IN_m --> SHM_ARB_m
        Q_L2_IN_m --> SHM_ARB_m
        SHM_ARB_m --> SHM_m
        Q_RSP_IN_m -.-> RSP_MATCH_m
    end

    subgraph NoC["Interconnect (TPCARB, uTLB, GPCARB, GNIC, emux + SM-to-SM XBAR)"]
        NET_REQ_m["VC_REQ (Blocking) 队列 (可分流 To L2 或跨 XBAR)"]
        NET_RSP_m["VC_RESP (Non Blocking) 队列"]
        XBAR_CORE["SM-to-SM XBAR (GXBAR)"]
        NET_REQ_n["VC_REQ (Blocking) 队列"]
        NET_RSP_n["VC_RESP (Non Blocking) 队列"]
    end

    subgraph SM_n["目标端 SM_n (完全对称的微架构)"]
        Q_REQ_IN_n["Gnic2tex_sm: VC_REQ (Blocking) -> RD Credit check"]
        SHM_ARB_n["SHM Arbitration + XBAR"]
        SHM_n["SHM (目标共享内存)"]
        ACK_COAL_n["WR ACK Coalesce (写确认合并器)"]
        RD_Q_n["读出数据缓冲队列"]
        VC1_n["VC1 Credit check (发送响应前检查 VC_RESP 信用)"]

        Q_REQ_IN_n --> SHM_ARB_n
        SHM_ARB_n --> SHM_n
        SHM_n -->|"若是读请求: 输出读数据"| RD_Q_n
        SHM_n -->|"若是写请求: 累计欠源端 ACK"| ACK_COAL_n
        RD_Q_n --> VC1_n
        ACK_COAL_n --> VC1_n
    end

    VC0_m -->|"Tex2gnic (New L2/SM2SM req)"| NET_REQ_m
    NET_REQ_m --> XBAR_CORE
    XBAR_CORE --> Q_REQ_IN_n
    VC1_n -->|"Tex2gnic (RD Resp / WR Ack)"| NET_RSP_n
    NET_RSP_n --> XBAR_CORE
    XBAR_CORE --> Q_RSP_IN_m
```

细看 `FIG. 22` 中的硬件职责边界（请特别注意区分 **链路缓冲信用流控** 与 **源端未决事务计数跟踪** 这两套不同机制）：
1. **双源发起请求、`Count check` 与 `VC0 Credit check`**：在 `SM_m` 内，不仅普通计算核心（`Core/L1Tag`）能发 DSMEM 请求，**张量内存访问单元（`TMA`）** 也能直接发起跨 SM 的 DSMEM 传输！两者各自经过未决事务计数检查（`Count check`）后汇合，通过 **`VC0 Credit check`** 申请下游 `VC_REQ` 缓冲信用，经 `Tex2gnic (2 VCs)` 注入互连层的 `VC_REQ (Blocking)` 队列（若目标是全局内存则从虚线 `To L2` 分流至 `MXBAR`，若目标是远端 SM 则斜穿中心的 `SM-to-SM XBAR`）。
2. **目标端接收端口与 `RD Credit check`**：注意 `SM_n` 右下角的输入队列——除了接收全局 L2 返回数据的 `Gnic2tex_0 ... Gnic2tex_n` 队列外，画出了专门承接跨 SM 流量的 **`Gnic2tex_sm (2 VCs)`**（对应 `[0301]` 所述为 SM2SM 与 L2RESP 提供独立端口的实施例），内部拆分为 `VC_REQ (Blocking)` 和 `VC_RESP (Non Blocking)` 两个队列。其中远端发来的请求在进入 `SHM Arbitration + XBAR` 访问 `SHM` 前，要先过一道 **`RD Credit check`**（确保读出的数据稍后有返回缓冲空间可放，避免在 `SHM` 出口阻塞）。
3. **目标端读写响应发送（过 `VC1 Credit check`）与源端事务完成核销**：
   - 在**目标端 `SM_n`**，`SHM` 完成操作后：若是读操作，读出的数据进入缓冲队列；若是写操作，则进入 **`WR ACK Coalesce`（写确认合并器）**。无论读返回还是合并后的写确认，在经 `Tex2gnic` 注入互连层的 `VC_RESP (Non Blocking)` 队列前，都必须先通过 `SM_n` 出口处的 **`VC1 Credit check`** 检查响应虚拟通道的链路缓冲信用（这证明 `Non-blocking` 只是不被 `VC_REQ` 请求队列阻塞，而非无需检查响应链路自身的缓冲信用！）。
   - 在**源端 `SM_m`**，当 `VC_RESP` 返回包到达 `SM_m` 后，一方面各级缓冲队列按链路流控协议独立归还缓冲信用；另一方面，源 SM 执行响应与未决请求的匹配检查（即 `FIG. 23B` 步骤 `6026` 的 `Read credit check matches response with requests`），并扣减该请求所属相位的 **未决事务计数器（Outstanding transaction counter，`[0282], [0285]`）**，若为读请求则将数据交付给核心！

---

### 3.5 硬件同步、写确认合并、双相位 MEMBAR 与生命周期安全

在跨 SM 分布式共享内存中，**“数据能传过去”只是成功了一半，“什么时候能安全开始读、什么时候算全部写完、什么时候能安全退出销毁”才是分布式硬件设计的真正难点。** `US20230289189A1` 为此设计了四重硬件保障机制。

#### （1）启动与退出的两道“铁路道口栏杆”：`CGABAR.ARRIVE / WAIT`（`FIG. 20`）

虽然 `CWD` 保证了同一个 CGA 的所有 CTA 会并发驻留运行，但硬件把这批 CTA 逐个分配到 SM 上、分配好各自的 `DSMEM` 段并广播更新完所有 SM 的 `SM2SM Routing Table`，客观上并不会在同一时钟周期瞬间完成，而是存在一段启动与分配时间窗口（`[0235], [0260], [0267]`）。专利把这比作“大学新生开学搬进各自宿舍需要时间”：如果动作快的 `CTA0` 刚进宿舍就立刻发包去读 `CTA3` 的 `DSMEM`，`CTA3` 可能还没完成内存分配！同理，在快结束时，如果算得快的 `CTA0` 提前彻底退出了，它名下的 `DSMEM0` 就会被释放回收，导致还在运行的 `CTA3` 去读 `DSMEM0` 时直接踩空报错（`[0268]`）！

为此，专利在 `FIG. 20` 中设计了由 `GPM`/`MPC` 硬件管理的 **启动与退出双硬件屏障**，并在指令集中新增两条屏障指令（`[0269]-[0277]`）：
- **`CGABAR.ARRIVE`**：先在软件层同步当前 Warp 内的所有线程，随后向 `MPC` 触发一条 Warp 级到达消息，并将状态位设为 `Warp[WarpID].CgaBarWait = 1`。**注意其非阻塞特性与停顿例外**：`CGABAR.ARRIVE` 发出后不会阻塞等待本轮屏障清除；但如果该 Warp 的 `CgaBarWait` 已经为 `1`（即上一轮到达的屏障尚未完成等待清除），新的 `CGABAR.ARRIVE` 将被暂停发射（stalled from issuing，`[0273]-[0275]`）。
- **`CGABAR.WAIT`**：真正发生阻塞等待的指令，每个 CTA 在此阻塞，直到该 CGA 内所有活跃 CTA 均已到达并由 `MPC` 清除屏障（`[0277]`）。

*(注：专利 PDF 第 29 页 `FIG. 20` 的图面文字在文档提取时被识别为纯文本，位于 `US20230289189A1.md` 第 193~225 行，而 `images/US20230289189A1/29_553_1578_37_35_-1.jpg` 仅截出了 `37×35` 像素的道口栏杆转轴小图标；下面我们严格依据原稿第 193~225 行图面文字及正文 `[0267]~[0277]` 段还原 `FIG. 20` 的双栏杆门控时序图)*：

```mermaid
sequenceDiagram
    participant CTA0 as "CTA 0 (早启动 / 早算完)"
    participant CTA1 as "CTA 1"
    participant CTAN as "CTA N (晚启动 / 晚算完)"
    participant GPM as "MPC & GPM 硬件屏障 (CGABAR)"

    Note over CTA0,CTAN: 阶段一：Launch / Allocate DSMEM (启动与路由表广播期)
    CTA0->>GPM: 分配 DSMEM0 完成 -> CGABAR.ARRIVE & WAIT
    CTA1->>GPM: 分配 DSMEM1 完成 -> CGABAR.ARRIVE & WAIT
    Note right of CTA0: 第一道硬件屏障栏杆拦住所有 CTA，禁止在全员分配完前跨 SM 访问 DSMEM
    CTAN->>GPM: 分配 DSMEMN 完成 -> CGABAR.ARRIVE & WAIT
    GPM-->>CTA0: 全员就绪！抬起第一道栏杆 (Barrier Clears)
    GPM-->>CTA1: 抬起第一道栏杆
    GPM-->>CTAN: 抬起第一道栏杆

    Note over CTA0,CTAN: 安全执行期：任意 CTA 通过 GXBAR 自由读写/原子访问彼此的 DSMEM

    Note over CTA0,CTAN: 阶段二：DSMEM / Exit (防提前释放退出门控期)
    CTA0->>GPM: 计算率先完成 -> CGABAR.ARRIVE & WAIT (保持存活，不释放 DSMEM0)
    Note right of CTA0: 第二道硬件屏障栏杆拦住早算完的 CTA，确保其 DSMEM 继续响应同伴请求
    CTA1->>GPM: 访问完同伴 DSMEM -> CGABAR.ARRIVE & WAIT
    CTAN->>GPM: 最后完成所有 DSMEM 访问 -> CGABAR.ARRIVE & WAIT
    GPM-->>CTA0: 全员访问结束！抬起第二道栏杆，允许进入退出与 Flush 流程
    GPM-->>CTA1: 允许退出
    GPM-->>CTAN: 允许退出
```

#### （2）写确认合并（Write ACK Coalescing）与避免整个 SM 停顿的双相位 `MEMBAR`（`[0278]-[0288]`）

在允许乱序执行读写的片上网络上，当线程执行内存屏障指令 **`MEMBAR`** 时，硬件必须确保在此之前调度的所有读写均已完成（或至少其结果对 `MEMBAR` 之后的读写操作可见，`[0278]`）。
- **如何追踪“请求是否完成”？** 对 `LD`（读）而言，源 SM 等待收齐所有期望的读返回数据即算完成；对 `ST`（写）而言，目标 SM 在完成写入后会专门发回写确认（`Write ACK`；在一个实施例中，即便是同一 SM 上一个 CTA 写向共驻该 SM 的另一个 CTA，SM 内部也会对 `ST` 命令做确认，`[0280]`）。
- **如何避免 `ACK` 小包把网络堵死？——非对称计数 + 按相位归属的写确认合并（`[0281]-[0283], [0285]`）**：
  - **源 SM（发送端）**：只需要知道“在当前相位下，我总共还有多少笔飞在路上的请求没完成”，因此源 SM 在实施例中维护的是 **合并的总未决事务计数器（Consolidated outstanding transaction counter）**，无需为每个目标 SM 单独设一套计数器！每发出一笔请求计数器 `+1`，收到读数据或合并 ACK 包时按对应相位扣减相应数量。
  - **目标 SM（接收端）**：为了把多笔写操作的 ACK 打包成 **1 个合并确认包** 发回去，目标 SM 按源 SM 跟踪自己欠发多少个确认；同时由于源端的未决事务记账是**严格分相位（per phase，`Phase 0` 或 `Phase 1`）** 的（`[0285]`），**合并确认必须保留源 SM 与相位归属（逻辑上可理解为按 `{source_sm, phase_id}` 区分累计，绝不能把同一源 SM 的 `Phase 0` 与 `Phase 1` 确认混成一个只带单一相位号的总计数，具体物理计数器组织方式原文未限定唯一实现）**！在 **DSMEM 普通写操作** 下，当欠某个源 SM 的确认计数达到设定阈值 **或者（OR）** 返回通信总线空闲（`when the count reaches a certain value or when the bus is idle`，`[0283]`）时，目标 SM 发出一包携带累计确认数的 `xx2shmem_ack_pd`，显著压缩返回网络的控制流量！
- **如何在执行 `MEMBAR` 时不把整个 SM 上的无关任务一起冻住？——`Phase 0 / Phase 1` 双相位翻转机制（`[0285]-[0286]`）**：
  这里一定要准确理解 `MEMBAR` 的**内存序约束边界**（避免误以为发起屏障的 CGA 自身也能无视屏障乱序越过！）：
  1. **对受该屏障约束的当前 CGA 自身**：根据 `[0285]`，遇到 `MEMBAR` 时，**该 CGA 在 `MEMBAR` 之后新发起的 DSMEM 访存命令必须等待（Stall）**，直到未决事务计数器表明屏障前的所有未决请求均已完成，从而严格兑现内存屏障的保序与可见性语义。
  2. **对共驻同一物理 SM 上的其他无关 CGA（以及允许在新相位并发推进的独立流量）**：一般而言，同一个物理 SM 上可能同时交错运行着属于**多个不同 CGA** 的 CTA！如果只有一套计数器，一旦某个 CGA 执行 `MEMBAR`，为了等计数器归零就不得不把整个 SM 上所有其他无关 CGA 的新访存也一并冻住。为此，每个 SM 维护两套未决事务计数器——**`Phase 0` 计数器和 `Phase 1` 计数器**，并在每笔请求及对应的数据响应/ACK 中携带 1 比特 `phase_id`：一旦遇到 `MEMBAR`，SM 立即**翻转活跃相位（如 `Phase 0 -> Phase 1`）**！翻转后，同 SM 上不受该屏障阻塞的其他 CGA 访存（或后续章节中允许交叠推进的新相位异步操作）全部打上 `phase_id = 1` 记入 `Phase 1` 计数器继续正常发射，而当前 `MEMBAR` 只需等待旧的 **`Phase 0` 计数器归零** 即可完成！
  3. **连续 `MEMBAR` 的合并等待**：如果在旧相位计数归零之前又到达了一个或多个新的 `MEMBAR` 请求，这些新 `MEMBAR` 会被暂停并合并（Stalled and consolidated），待旧相位计数归零后硬件再次翻转相位（`Phase 1 -> Phase 0`）处理它们，如此循环往复（`[0286]`）。

#### （3）CGA 有序退出、`DSMEM Flush` 与异步错误归因（`FIG. 13, FIG. 15C-2`, `[0253]-[0255], [0289]-[0296]`）

当一个 CGA 的所有线程终于执行完毕准备谢幕时，硬件绝不能草率地立刻回收它的 `gpc_local_cga_id`！试想：万一网络上还飘着一包发往旧 CGA 的残余请求或延迟写操作，而 `GPM` 已经把同一个 `gpc_local_cga_id` 分配给了刚刚启动的新 CGA，新旧数据就会发生灾难性的串扰（`[0253]-[0254]`）！

![US20230289189A1 FIG. 13: CWD、GPM、MPC 与 SM 四级联动管理 CGA 槽位分配、完成追踪与 DSMEM 冲刷回收的硬件闭环](images/US20230289189A1/18_263_450_1228_1537_-1.jpg)

*图解（`US20230289189A1 FIG. 13`，配合 `FIG. 15C-2` `images/US20230289189A1/23_247_895_1271_867_-1.jpg` 的步骤 `514 -> 516 Flush DSMEM, Linear Memory -> 518 Release resources`）：专利 `[0296]` 规定了严谨的多步退出握手协议：*
1. 当某个 CTA 内所有 Warp 执行完 `Warp_exit` 后，它不能擅自退出，而是通知 `MPC`；`MPC` 先向该 SM 发送 **`inval_cta_entry`** 使 `ShMemBase CAM` 中的该项立即失效（此后若有其他 CTA 误发请求过来会立刻触发 CAM 未命中报错），随后向 `GPM` 和 `CWD` 报告 `cta_complete`，将该 CTA 标记为待冲刷；
2. `GPM` 内部的活跃 CTA 计数器不断递减；当 **整个 CGA 的所有 CTA 计数归零** 时，`GPM` **依然扣住 `gpc_local_cga_id` 不放**，`MPC` 向所有曾运行过该 CGA 旗下 CTA 的 SM 下发 **`DSMEM flush`（分布式共享内存冲刷）** 指令；
3. 直到每个相关 SM 都排空了在途访问并返回确认、`MPC` 向 `GPM` 上报 **`Dsmem_flush_done {w/ GPC_CGA_slot}`** 后，`GPM` 才正式将 `gpc_local_cga_id` 释放回空闲池，并向顶层 `CWD` 上报 **`CGA_complete {w/ CGA_mem_slot}`** 以回收全局线性共享内存槽位！

> [!IMPORTANT] 专利细节洞察：跨 SM 异步错误的非精确 PC 归因（`[0290]-[0294]`）
> 在传统单 SM 内部访存报错时，硬件可以通过保留历史程序计数器队列（FIFO of past PCs），把错误精确关联到具体的 Warp、线程和指令 `PC`。但在跨 SM 的 `DSMEM` 访问中，诸如“目标端 `ShMemBase CAM` 未命中（目标 CTA 已退出）”或“偏移超出目标端 `shmem_base + shmem_size`”这类错误，只有当数据包飞过 `GXBAR` 到达 **目标 SM** 时才能被检测出来——此时源 SM 上的特定 Warp 及指令 `PC` 信息可能已无法获取（*may no longer be available*，例如已滑出源端历史 PC FIFO，`[0290]`）！
> 因此专利规定：**不在目标 SM 本地报错，而是由目标 SM 生成错误包（类似确认消息的 `xx2shmem_ack_pd`）沿着返回网络发回源 SM；源 SM 收到后将错误归因于整个 `CGA` 级别，而不必强行归因于特定 Warp 或 `PC`**（源端 Trap Handler 可通过特殊寄存器读取出错的 `gpc_local_cga_id` 与 `cta_id_in_cga`；若此时该 CGA 整体已经退出——这在跨核写 `stores` 和原子操作 `atomics` 中可能发生——该过时错误可被忽略或丢弃 *may be ignored/dropped*，`[0290]`）。与此同时，凡在源 SM 本地即可检出的错误（如 `cta_id_in_cga` 超出最大 CTA 数、SM2SM 表中 `SM_id` 无效或偏移超出最大可能共享内存大小，`[0291]-[0294]`），仍可正常提供精确的 `warpID` 与 `PC`。


---

## 第 4 章：深入可编程数据多播（Programmatic Multicast，基于 US12020035）

如果说第 3 章的 `DSMEM` 与 `GXBAR` 解决了同一个 `GPC` 内部各 SM 之间的 **“横向点对点互访”**，那么第二份姊妹专利 **`US 12,020,035 B2`（Programmatically Controlled Data Multicasting Across Multiple Compute Engines）** 则站在 `CGA` 和 `DSMEM` 的肩膀上，彻底重塑了从全局 **`L2 Cache` 到多个 SM 之间的“纵向一对多数据分发”**。

---

### 4.1 设计动机与编程执行模型：Leader-Follower 协同取数

回顾第 1.2 节 `FIG. 1D` 与 `FIG. 1E` 揭示的痛点：在矩阵乘法（GEMM）或卷积核中，随着强扩展（Strong Scaling）把单个 SM 负责的输出分块（Tile）切得越来越小（如 $64 \times 64$），同一行或同一列的多个相邻 Tile 需要反复读取完全相同的输入矩阵切片。如果 4 个、8 个甚至 16 个 SM 各自向 `L2 Cache` 发单播读请求，同一份缓存行就会从 `L2 Slice` 被重复读出 $N$ 次、在主交叉开关 `MXBAR` 上重复传输 $N$ 次，造成严重的带宽与功耗浪费（`US12020035 col. 3 l. 40 – col. 4 l. 36`）。

有了 `CGA`（将协同工作的多个 CTA 共同调度到同一个 `GPC` 内，并在 `MULTI_CAST` 模式下分散放置到不同 SM 上，见下图 `FIG. 3` 与 `FIG. 4`）以及允许跨 SM 写入共享内存的 `DSMEM` 基础设施，硬件终于可以把对同一公共数据块的 $N$ 次重复拉取合并为 **由软件显式编排的硬件多播事务**！

![US12020035 FIG. 3: 由多个线程块簇（Clusters / CGAs）组成的网格视图](images/US12020035/8_562_379_572_1694_-1.jpg)

![US12020035 FIG. 4: 同一 CGA 内多个 CTA 共享各自 CTA SMEM（DSMEM）的概念视图](images/US12020035/9_532_715_601_1010_-1.jpg)

*图解（`US12020035 FIG. 3 & FIG. 4`）：计算网格被组织为多个 `Cluster`（即 `CGA`），每个 `CGA` 包含一组保证在同一硬件域并发驻留的 `Block / CTA`；一般而言 `GPC_CGA` 仅要求各 CTA 位于同一 `GPC`（可分布在一个或多个 SM 上），而在配合多播硬件的 `MULTI_CAST` 启动模式下，调度器进一步保证同一 `CGA` 在每个 SM 上最多放置 1 个 `CTA`，使各 `CTA` 分散运行在不同 SM 上，其本地共享内存（`CTA SMEM`）共同构成可跨 SM 写入的分布式共享内存池（`col. 6 l. 46 – col. 8 l. 42`；`US20230289189A1 [0195]`）。*

在此基础上，专利提出了全新的 **Leader-Follower（领头线程 - 跟随线程）可编程多播模型**，其端到端报文流转浓缩在专利扉页代表图 **`FIG. 2A`** 之中：

![US12020035 FIG. 2A: 可编程多播的数据包发起、LRC 单播转换、响应网络分叉复制及 ACK 回传全貌](images/US12020035/6_391_442_840_1575_-1.jpg)

*图解（`US12020035 FIG. 2A` 及 `col. 4 l. 60 – col. 6 l. 27` 核心标号逐一核对）：*
1. **发起者与受益者（Leader vs. Follower）**：
   - 左侧 `GPC 202` 内包含多个处理器核心（如 `SM 204`、`SM 206` 等，图中展示了 3 组各 6 个 SM 的 CPC 结构），同一 `CGA` 的各个 `CTA` 分别运行在这些 SM 上。
   - 运行在 **`SM 204`**（称为多播源 SM / `multicast source SM` 或请求 SM / `multicast requesting SM`）上的一个 **领头线程（`leader thread`）** 执行多播加载指令，代表多个 SM（如 `SM 204` 和 `SM 206`）上的 **跟随线程（`follower threads`）** 生成 **多播请求包 `224`**。
   - **极易被忽略的专利关键细节（`col. 5 ll. 23-27`）**：原文明确指出——*“The requesting SM is not required to be one of the receiver SMs. That is, the requesting SM may request data entirely on behalf of other SMs.”*（**发起多播请求的源 SM 并不要求必须是接收数据的目标 SM 之一**！也就是说，`SM 204` 完全可以纯粹替其他 SM“代购”数据，自己一份都不留！）
2. **请求上行与 `LRC` 单播化转换（`224 -> 208 -> 212 -> 226 -> 220`）**：
   - 多播请求包 `224` 穿过 **请求交叉开关 `REQ XBAR 208`** 到达 **L2 请求合并器 `LRC 212`**。
   - `LRC 212` 将包内的多播专属元数据（如多目标接收者标识等）保存进内部的 **追踪结构 `222`**，随后向对应的 **`L2Slice 220`** 发出一个 **可不含多播专属接收者信息的 L2 请求包 `lrcreq 226`**，使 `L2Slice 220` 能按与单目标普通请求相同或相似的方式处理该请求（`col. 5 ll. 31-40`；注：`FIG. 2A` 在 `LRC 212` 与 `L2Slice 220` 之间还绘出了 `probe`、`probe_resp` 及 `L2resp(2xRR)` 信号标签，专利正文未展开阐述这些接口标签的具体微架构协议细节）。
3. **单次 L2 读取与 `LRC` 多播重封装（`220 -> 228 -> 212 -> 230`）**：
   - `L2Slice 220` 对该笔请求**只读取一次缓存**，返回可视为单播包的 **L2 响应包 `228`**（图中标为 `L2resp(2xRR)`）。
   - `LRC 212` 基于请求与响应共有的唯一标识参数将 `228` 与追踪结构 `222` 中暂存的元数据重新匹配拼装，生成 **`LRC multicast resp` 多播响应包 `230`** 注入 **响应交叉开关 `RESP XBAR 210`**。
4. **公共路径单包传输与分离点按需复制（`230 -> 210 -> 232 & 234`）**：
   - 多播响应包 `230` 在 `RESP XBAR 210` 中所有目标接收者共享的公共路径上 **始终作为单个数据包传输**，直到抵达通往不同目标 SM 的路径分叉处——即 **分离点（Point of Separation）** 时，才复制拆分为发往 `SM 204` 的数据包 **`232`** 和发往 `SM 206` 的数据包 **`234`**（若目标 SM 分布在不同 `TPC`/`CPC`，分离点会更早出现，`col. 6 ll. 9-11`）。
5. **跨 SM 确认包回传（`236 -> 208 -> 209 -> 210 -> 204`）**：
   - 凡是**非请求发起者**的多播接收 SM（本例中的 `SM 206`；而 `SM 204` 自己就是发起者，无需给自己发外部 ACK，`col. 6 ll. 14-16`），在接收多播结果数据后会向源 `SM 204` 生成 **确认包 `236`（Acknowledgment packet）**。
   - **关于包 `236` 回传路径的原文标号与跨专利对应说明**：多播专利 `col. 6 ll. 19-21` 与 `FIG. 2A` 明确记载确认包 `236` 依次穿过请求交叉开关 `REQ XBAR 208`、互连交叉开关 **`209`（`FIG. 2A` 框内标为 `GXBAR`）** 和响应交叉开关 `RESP XBAR 210` 回到源 `SM 204`（该过程不访问 `L2Slice 220`；同时 `col. 13 ll. 7-8` 将更抽象的 `208-210` 整体对应到后续的交叉开关网络 `706`）。若将其与姊妹篇 DSMEM 专利 `US20230289189A1 FIG. 21D` 对照，可做**跨专利功能性对应理解**：同 GPC 内接收 SM 发出的确认包经本地请求上行链路转入 GPC 内部 `GXBAR`，再经响应下行链路送达源 SM，无需绕行全局 L2 缓存（注：两份专利各自的框图抽象粒度略有不同，并未提供逐模块的严格等同声明）。

---

### 4.2 多播指令编码与随包元数据（In-Flight Metadata）设计

程序员或编译器在软件层是如何触发上述硬件多播流程的？专利在 `col. 10 l. 1 – col. 11 l. 41` 披露了基于 **张量内存访问单元（TMA）** 的真实多播加载指令格式（同时也指出该机制可扩展至非 TMA 指令，如异步全局到共享内存拷贝指令 `LDGSTS`，`col. 10 ll. 11-15`）。

#### （1）`UTMALDG...MULTICAST` 指令与寄存器位域逐位拆解

专利给出的 TMA 多播加载指令语法如下（`col. 10 ll. 18-53`）：

```text
UTMALDG.dim{.IM2COL}{.MULTICAST} [URb], [URa], URc
```

其中各修饰符与三个统一寄存器（Uniform Registers：`URa`、`{URb, URb+1}`、`URc`）的精确编码如下：
- **`.dim`**：指定张量维度 `{.1D, .2D, .3D, .4D, .5D}`（支持一维至五维张量块搬运）；
- **`.IM2COL`**：可选修饰符，开启卷积计算常用的 Image-to-Column 图像展开加载模式；
- **`.MULTICAST`**：开启硬件可编程多播模式；
- **`URa`（源 A 统一寄存器）**：存放全局内存中 **张量描述符（Tensor Descriptor）** 的地址（指定从全局内存哪里读、张量形状与步幅等）；
- **`{URb, URb+1}`（源 B 64 比特统一寄存器对）**：紧凑打包了目标 `DSMEM` 数据写入地址与同步屏障地址（`col. 10 ll. 30-38`）：
  ```text
  63              56 55            32 31            24 23             0
  +-----------------+----------------+----------------+---------------+
  | CTA_ID - Barrier| BarrierOffset  | CTA_ID - Data  |  DataOffset   |
  +-----------------+----------------+----------------+---------------+
  |<------------ URb+1 ------------->|<------------- URb ------------>|
  ```
  *设计亮点——可选的对称偏移（Symmetric Offset，`col. 9 l. 62 – col. 10 l. 3, Claims 10 & 13`）*：专利指出，在一些实施例中，所有目标接收 CTA 写入本地共享内存的 **`DataOffset`（24 比特数据偏移）** 以及更新本地屏障的 **`BarrierOffset`（24 比特屏障偏移）** **可以配置为跨目标 CTA 对称（相同）**！在采用对称偏移时，单条指令只需给出一个数据偏移和一个屏障偏移，就能写入所有目标 CTA 各自 `DSMEM` 段的相同相对偏移处！
- **`URc`（源 C 32 比特统一寄存器）**：高 16 比特存放 **多播目标 CTA 位掩码（`Multicast CTA_ID mask`）**，低 16 比特存放可选的 `.IM2COL` 坐标偏移（`col. 10 ll. 48-61`）：
  ```text
  31                               16 15                              0
  +----------------------------------+--------------------------------+
  |      Multicast CTA_ID mask       |         im2col offsets         |
  +----------------------------------+--------------------------------+
  ```
  > [!NOTE] 专利位宽约束细节（`col. 10 ll. 54-61`）
  > 专利明确指出：虽然在一些实施例中 `CGA` 内的全部 CTA 都可作为多播目标，但在采用 `URc` 高 16 比特位掩码（`16-bit mask`）编码目标 CTA 的实施例中（每一位对应一个 `CTA ID`），尽管一个 `CGA` 最多可包含 32 个 CTA（对比第 3.2 节 `FIG. 19` 中的 `32:1` 选择器），**仅有编号落在 `[0:15]` 范围内的前 16 个 CTA 能够参与该多播模式接收**。

#### （2）为什么元数据需要“随包同行”（In-Flight Metadata）？

在传统的单播加载中，SM 自己发请求、自己收数据，因此源 SM 可以把“数据回来后写到哪、怎么重排格式”的信息留在源 SM 本地等着。

但在可编程多播中，**接收数据的远端目标 SM 压根没有执行过这条加载指令**！它们本地没有任何关于这笔请求的上下文记录；与此同时，源 SM 在发出多播请求后也**不需要在本地保留这些处理元数据**（`col. 9 ll. 48-61`）。因此，处理接收数据所需的 **元数据（Metadata）需要随多播请求包 `224` 一起发出，并在 `LRC` 暂存与重挂载后随响应包送达各目标 SM**！

专利 `col. 10 l. 62 – col. 11 l. 41` 以 *“may include, for example”* 列举了随包传输的 **7 类典型示例元数据**：
1. **`SM ID mask`（物理目标 SM 位掩码）**：源 SM 可通过查询本地 `CTA ID -> SM ID` 映射表，将指令中的逻辑目标 `CTA ID` 翻译为标识各接收 SM 的物理 `SM ID` 位掩码（注：后文 `FIG. 8` 多点投递过滤还使用了 `cpc_id_bitmask`，专利原文未强制规定该 CPC 掩码是在源 SM 直接生成随 `224` 携带，还是在 `LRC` / 交叉开关处由目标 `SM ID` 推导得出）；
2. **`CGA ID`**：供接收端识别请求线程所属的 `CGA`（专利 `col. 11 ll. 15-18` 指出：在单个 CGA 于每个 SM 上最多只有 1 个 CTA 的实现中，也可直接用 `CGA ID` 代表目标 CTA）；
3. **`Data SMEM Offset`**：数据写入目标 SM 共享内存的段内相对偏移；
4. **`Barrier address Offset`**：目标 SM 上用于标识同步屏障的段内相对偏移；
5. **`Source SM ID`**：源请求 SM 的物理编号，供接收 SM 发送数据接收确认（`ACK` / `NACK`）；
6. **`ACK phase ID`**：相位标识（两个可能相位之一），供接收 SM 正确标明该确认对应于 `MEMBAR` 同步协议的哪一个相位；
7. **特定实现的结果数据处理参数（如 TMA 转换参数）**：例如在基于 TMA 的实现中，指导接收端在写入共享内存前或写入期间执行 **Swizzling（依据源张量属性重排写入结果数据的布局，例如可用于减少后续特定访问模式下的 Bank 冲突）**、**Z-filling（`ZFILL`，使用预定值——例如零——填充越界内存位置）** 以及 `.IM2COL` 转换的参数（`col. 11 ll. 30-41`）！

---

### 4.3 L2 请求合并器（LRC）：降低 L2 Cache 多播感知需求的解耦枢纽

理解了随包元数据既多又复杂，一个严峻的工程问题立刻浮现：**一颗大型 GPU 上有众多 `L2 Cache Slices`（例如在 `col. 13 ll. 12-14` 的交换网络实施例中有 6 个 FBP × 8 个 Slice = 48 个 L2 Slices），难道为了支持多播，要让所有 L2 缓存分片都去解析多目标接收列表和 TMA 张量元数据吗？**

专利的工程解法是在 `XBAR` 与每个 `L2 Slice` 之间设置一个协议转换与状态暂存中间层——**`LRC`（L2 Request Coalescer，L2 请求合并器）**，使 `L2 Cache` 能够按与单目标普通请求相同或相似的方式（*in a same or similar manner*）处理多播读请求（`FIG. 2B, col. 5 l. 28 – col. 6 l. 7, col. 6 ll. 28-44, Claims 3-4`）。

![US12020035 FIG. 2B: L2 请求合并器（LRC 212）内部三大核心组件与单播/多播转换数据流](images/US12020035/7_481_694_642_1065_-1.jpg)

*图解（`US12020035 FIG. 2B`）：每个 `LRC 212` 与一个 `L2 Slice` 通信（`col. 13 l. 10`），内部包含三大模块：*
1. **`L2 Req Generator 238`（L2 请求生成器，注：正文 `col. 6 l. 34` 曾有一处笔误印作 `228`，以图 `238` 为准）**：接收来自请求交叉开关的多播请求包（`Mcast Req`），将其中包含的多播专属信息（如多播接收者掩码、`ZFILL`、目标偏移等辅助数据）保存进中间的 **`Tracking Circuitry and Metadata Storage 222`（追踪电路与元数据存储器）**，同时向右生成一个 **可不含多目标接收者标识的 L2 读请求（`L2 Req`）** 发给 `L2 Slice`。
2. **`Tracking Circuitry and Metadata Storage 222`**：在 `L2 Slice` 执行读取的延迟期间，保管多播目标列表与辅助元数据；当 `L2 Rsp` 返回时，基于同时包含在 `L2 Req 226` 与 `L2 Rsp 228` 中、能够唯一标识未决 L2 请求的一个或多个共有参数进行匹配（`col. 5 ll. 46-51, col. 13 ll. 37-42`；常见硬件实现如事务 Tag 或 SubID，专利原文未限定具体字段名称）。
3. **`Mcast Rsp Generator 240`（多播响应生成器）**：接收来自 `L2 Slice` 的数据响应（`L2 Rsp`），与 `222` 中存储的元数据匹配以取回关联的多播接收者列表及辅助信息，将其重新封装进多播响应包头（见下文 `FIG. 7` 中由 `mem2xx_data_pd` 封装为 `mem2xx_multicast_data_pd / mem2xx_prog_multicast_data_pd`），向左输出单包形式的 **`Mcast Rsp`** 进入响应交叉开关！

---

### 4.4 响应网络中的两级“分离点（Points of Separation）”复制与交换机微架构

现在，携带一份读取数据和多目标掩码的 `Mcast Rsp`（`230`）离开了 `LRC`，踏上了返回 `GPC` 内多个目标 SM 的征途。这是 `US12020035` 在片上网络（NoC）微架构上最精彩的部分（`col. 13 l. 5 – col. 14 l. 67, FIGS. 7, 8, 9A, 9B`）：**它如何在两级分层交换网中做到“能不复制就绝不提前复制，只在必经的分叉路口（分离点）精准一分多，且既不丢包又不饿死”？**

#### （1）多播传输硬件全局视图与端口配比（`FIG. 7` & `FIG. 8`）

![US12020035 FIG. 7: 从 LRC 经奇偶多点投递交叉开关（706）到 GPC 内各 CPC（GPCARB-EG0/EG1）的多播传输硬件详图（注：专利原图为横向排版，顺时针旋转 90° 观看）](images/US12020035/12_222_254_1315_1921_0.jpg)

![US12020035 FIG. 8: MXBAR（706）通过多点投递连线（802）向 GPC 内各 GXC_CPC（806）并发投递与过滤的结构图](images/US12020035/13_470_599_684_1249_-1.jpg)

*图解（`US12020035 FIG. 7 & FIG. 8` 及 `col. 13 ll. 5-55` 硬件规模与连线逐级核对）：*
- **L2 分片与交叉开关组织（`FIG. 7` 下/右侧 `704` -> 中间 `706`）**：
  - `GPU 700` 包含两个微 GPU（`uGPU 702`），每个 `uGPU 702` 内包含多个 **`LRC 704`**，每个 `LRC 704` 与 1 个 `L2 Slice` 通信。在 `col. 13 ll. 11-24` 描述的具体交换网络实施例中，交换网络 `706` 连接着 **6 个帧缓冲分区（FBPs）**，每个 FBP 含 **8 个 L2 Slices**（每个 Slice 有 2 个端口，合计 48 个 L2 Slices；注：原文未明确限定该 6 FBP 数字是对应单个 `uGPU` 还是对应 `FIG. 6` 整芯片 `3 + 3` 的 6 组 FBP，宜作为该交换网络实施例的独立参数理解）。
  - 在 `LRC 704` 框内，清晰画出了数据包头扩展过程：底层来自 L2 的单播包 `mem2xx_data_pd` 只有 1 组 `SM ID | SUB ID`；叠加上斜线阴影块（暂存的多播元数据）后，变成了携带多组目标 **`SM ID | SM ID | SM ID | SM ID | SUB ID | SUB ID | SUB ID | SUB ID`** 的多播响应包 `mem2xx_multicast_data_pd / mem2xx_prog_multicast_data_pd`！
  - 中间的响应交叉开关 **`Crossbar switch 706`（即 `MXBAR`）** 由 **6 个主开关（`Primary Response Arbiter`）和 6 个副开关（`Secondary Response Arbiter`）** 组成，每个开关连接 8 个 L2 Slices。
  - **奇偶子网拆分（Even / Odd Sub-networks）**：在 `706` 内部，每个开关进一步拆分为 **`Multidrop Even`（偶数号 CPC 子网）** 和 **`Multidrop Odd`（奇数号 CPC 子网）**（专利给出了两种选路实施例：可按目标 `CPC ID` 奇偶性选路 `col. 13 ll. 16-22`，也可由轮询指针 `round-robin pointer` 选择奇偶多点投递子网并把整笔事务调度到同一子网上 `col. 14 ll. 1-5`）。
- **第一级分离点：总线 `802` 物理多点投递（Multidrop）与 `GXC_CPC` 掩码过滤（`FIG. 8`）**：
  - 每个 `GPC 708` 包含 3 个 `CPC 710`；每个 `CPC` 底部设有 **2 个出口仲裁器（`GPCARB-EG0` `714` 与 `GPCARB-EG1`）**，每个仲裁器有 4 个输入端口——因此 **每个 GPC 总共接收 $3 \times 2 \times 4 = 24$ 个来自 `MXBAR 706` 的输入端口**（与第 2.3 节 `US20230289189A1 FIG. 21A` 中的 **`L2 RESP 24`** 完全吻合！）。
  - 如 `FIG. 8` 所示，从 `MXBAR 706` 出来的多点投递连线 **`802`** 在进入 `GPC 708` 的 **`GXC 804`** 接口层时，通过物理连线一分为三，**同时多点投递（Multidrop）给全部三个 `GXC_CPC 806` 模块**！
  - 每个 `GXC_CPC 806` 检查包头中的 **`cpc_id_bitmask`（目标 CPC 位掩码）**：如果自己对应的 `cpc_id` 比特为 `1`，就将该包向上通过 **`GNIC 808`** 转发给本 CPC 的 `GPCARB-EG 714`；如果为 `0`，**当场直接丢弃（Drop）**（`col. 13 ll. 37-51`）！
- **第二级分离点：`GPCARB-EG` 向 CPC 内目标 SM 复制分发（`FIG. 7` 上/左侧 `714 -> 712`）**：
  - 通过了 `GXC_CPC` 过滤的多播包进入目标 `CPC 710` 上的两个仲裁器之一（`GPCARB-EG0` 或 `GPCARB-EG1`）。注意 `col. 13 ll. 52-55` 与 `FIG. 7` 顶部的灰色横条连接：**该 CPC 上的每一个 `GPCARB-EG` 仲裁器都有能力向本 CPC 内的任意一个 `SM 712`（共 6 个 SM）发送数据**，并在出口处将多播包正式复制/拆分为发往各个目标 SM 的独立单播响应包！

用正向 Mermaid 流程图概括这两级“分离点”复制架构：

```mermaid
flowchart TD
    LRC["LRC 704: 拼装单包 mem2xx_prog_multicast_data_pd (含 cpc_id_bitmask 与 SM ID mask)"]
    MXBAR["MXBAR 706: 6 主 + 6 副开关 (Even/Odd Multidrop 子网, 共 24 端口入 GPC)"]
    WIRE["物理多点投递连线 802 (第一级分离点: 跨 CPC 分叉)"]

    subgraph GPC708["GPC 708 (含 GXC 804 -> GNIC 808 -> 3 个 CPC)"]
        GXC0["GXC_CPC 0: 检查 bit 0 == 1 ?"]
        GXC1["GXC_CPC 1: 检查 bit 1 == 1 ?"]
        GXC2["GXC_CPC 2: 检查 bit 2 == 1 ?"]

        ARB0["CPC0: GPCARB-EG0 / EG1 (第二级分离点: 1:M 多播交换机)"]
        ARB1["CPC1: GPCARB-EG0 / EG1 (第二级分离点: 1:M 多播交换机)"]
        DROP2["丢弃 (Drop, 不消耗后续带宽)"]

        SM_C0["按 SM ID mask 复制为单播包 -> 写入 CPC0 目标 SM 的 DSMEM"]
        SM_C1["按 SM ID mask 复制为单播包 -> 写入 CPC1 目标 SM 的 DSMEM"]
    end

    LRC -->|"仅 1 份数据包"| MXBAR
    MXBAR -->|"仅 1 份数据包上总线"| WIRE
    WIRE --> GXC0
    WIRE --> GXC1
    WIRE --> GXC2

    GXC0 -->|"匹配: 经 GNIC 转发"| ARB0
    GXC1 -->|"匹配: 经 GNIC 转发"| ARB1
    GXC2 -->|"未匹配 (如 bit 2 == 0)"| DROP2

    ARB0 --> SM_C0
    ARB1 --> SM_C1
```

#### （2）两级交换机内部流控与防饿死微架构深度对比（`FIG. 9A` vs. `FIG. 9B`）

对于 NoC 一分多交换机设计而言，核心挑战在于两个相互关联的流控难题：
1. **多目标部分就绪时的流控策略选择**：如果目标有 SM A 和 SM B，此时 SM A 队列有空位（有 Credit），但 SM B 队列满了（无 Credit），该怎么处理？虽然在通用 NoC 理论中可以通过额外维护“剩余未发送目标位掩码”实现分批部分发送，但那会显著增加输入队列状态跟踪与防重复杂度；因此**本专利实施例明确采用了硬件状态更简洁的“全有或全无（All-or-Nothing）”整体信用获取规则**——只要有哪怕 1 个目标缺少信用，整包就在输入队列中暂停等待（Stalled，`col. 14 ll. 6-11, 38-42`）；
2. **多播饥饿风险（Starvation）**：正因为采用了“必须所有目标同时有 Credit 才能发”的严苛规则，而单播包只要 **1 个目标有 Credit** 就能出发，在繁忙网络中若不加干预，单播包很容易持续抢占信用与通道，导致多播包迟迟凑不齐全部信用而吞吐骤降。

专利通过 **`FIG. 9A`（`MXBAR` 多点投递交换机 `900`）** 与 **`FIG. 9B`（`GPCARB` 多播交换机 `920`）** 给出了配套的硬件解答：

![US12020035 FIG. 9A: MXBAR 多点投递交换机（900）内部的信用获取器（Creditor 904）与调度器（Dispatcher 906）微架构](images/US12020035/14_313_514_1051_1409_-1.jpg)

*图解（`US12020035 FIG. 9A` 及 `col. 14 ll. 1-27`）：*
- 来自 L2/LRC 源端（`SRC0`, `SRC1`）的数据包先进入输入队列 **`910`**，同时向 **`CREDITOR 904`** 申请下游信用。
- **按需且“全有或全无（All-or-Nothing）”的信用扣减规则（`col. 14 ll. 6-11`）**：`CREDITOR 904`（含 `dst-vc creditor` 与 `vc credit 912`）首先只检查并消耗**确实包含目标 SM 的那些 `CPC` 端口**的信用（无关 CPC 不扣信用）；其次，**只有当该多播包涉及的所有目标 CPC 全都有可用信用时，该包才能作为一个整体获得信用授权**——只要有 1 个目标 CPC 没信用，该包就会在输入队列 `910` 中暂停等待（Stalled）！
- 拿齐信用后，请求进入右侧 **`DISPATCHER 906`**：利用 `nslip` 或波前对齐算法 **`wfa`（Wavefront Alignment Algorithm）** 执行 `unicast frontfill backfill` 仲裁及物理通道信用（`pc credit`）检查，向输入队列 `910` 发出 **`grant`** 授权信号，驱动数据包穿过底部的 **`2D FABRIC 908`** 发往目标输出端口（`DST0`, `DST1`）。

再对比第二级、也是任务最繁重的 **`GPCARB MULTI-CAST SWITCH 920`（`FIG. 9B`）**：

![US12020035 FIG. 9B: GPCARB 多播交换机（920）内部的独立多播信用优先器（934）、预填充+补空调度器（926）及破除饥饿机制](images/US12020035/15_284_495_1106_1449_-1.jpg)

*图解（`US12020035 FIG. 9B` 及 `col. 14 ll. 28-67`）：对比 `FIG. 9A`，`GPCARB` 交换机 `920` 为了在 CPC 内将多播包高效拆发给多个 SM，增加了三项微架构强化：*
1. **单播与多播信用分离 + 多播信用优先（`CREDITOR 924`）**：
   - 在 `CREDITOR 924` 内部，单播信用器（`dst-vc unicast creditor`）与多播信用器（**`vc multicast creditor 934`**）被分开实现，统一由底部的 **`vc credit manager 932`** 调配。
   - 正如 `col. 14 ll. 38-45` 所解释：因为 `vc multicast creditor 934` 同样遵循“所有目标接收者都有信用才能获得信用”的规则，`vc credit manager 932` 可配置为**优先将信用分配给多播信用器 `934`，随后再分配给单播信用器**，以改善多播包吞吐！
2. **先“多播预填充（Prefill）”再“单播补空（Frontfill / Backfill）”的两步调度（`DISPATCHER 926`）**：
   - 在 `DISPATCHER 926` 中，多播仲裁率先在 **预填充阶段（`multicast prefill 1:M FPLRU`）** 执行（如采用固定优先级最近最少使用算法 `FPLRU`），先把本调度帧（Frame）中获准发送的多播包排入输出端口；
   - 随后，该帧中多播包未占用的**剩余空闲空洞（Left-over holes）**，在 **`frontfill` 和 `backfill` 阶段** 用单播请求通过 `N:M NSLIP / WFA` 算法填补（`col. 14 ll. 59-64`），从而在优先服务多播的同时改善 `2D FABRIC 928` 交换矩阵的资源利用率！
3. **防饿死机制（`starvation breaking mechanism`）与尾端转单播**：
   - 为了防止享有优先权的多播流量反过来饿死单播（或出现特定端口长期饥饿），`DISPATCHER 926` 右侧集成了 **`starvation breaking mechanism`（饥饿避免/破除机制）**，以维护带宽与事务公平性（`col. 14 ll. 51-53`）！
   - 最后，获发 **`multicast grant 930`** 的数据包穿过 `2D FABRIC 928`，一直保持多播形式直到 `GPCARB` 解复用器之后的冲突解决仲裁器（Conflict resolution arbiter）处，在此被转换为独立的单播包送入各个目标 SM（`col. 14 ll. 64-67`）。

---

### 4.5 目的端写入、双层同步机制（`SYNCS` vs `MEMBAR.ASYNC`）与非对称计数器

当复制后的响应包（如 `FIG. 2A` 中的 `232` 和 `234`）最终进入每一个接收 SM 后，硬件自动完成一套“查表落盘 + 本地屏障字节记账 + 远端合并回执”流程（`col. 11 l. 42 – col. 13 l. 4`）：

1. **查表定位与带格式转换的 `SMEM` 写入**：
   - 根据 `col. 11 ll. 44-56`，每个 SM 维护一张将 `{CGA-ID, CTA-ID-in-CGA}` 映射为 `{SMEM Base Address}` 的查找表（功能上可复用第 3.2 节的 `ShMemBase CAM` 机制，但本专利原文未强制限定必须物理共用同一块 CAM；在每 SM 每 CGA 仅 1 个 CTA 的实现中也可直接由 `CGA ID` 标识目标 CTA）。
   - 接收端在写入前或写入期间按需执行特定实现的转换处理（如前文依据源张量属性重排布局的 **Swizzle** 或以预定值填充越界位置的 **Z-fill**），将请求数据（或其对应分片部分 *or the corresponding portion thereof*）写入本地共享内存 RAM 的 **`{SMEM Base Address + Data SMEM Offset}`** 处。
2. **第一层同步：“数据就绪即用（Data Ready for Use）”——双条件满足才放行的本地 `SYNCS` 屏障**：
   - 每收到一包多播响应数据，接收 SM 还会定位到本地共享内存 **`{SMEM Base Address + Barrier ID Offset}`** 处的同步屏障（如 `SYNCS` 单元），将该屏障的 **到达计数（Arrive count）累加本次实际收到的字节数（Number of bytes received）**（`col. 11 ll. 57-61, col. 12 ll. 34-56`）。
   - **极其关键的双重放行条件（`col. 12 ll. 46-56`）**：专利明确规定——*“The barrier clears when all the data has been received **and all the barrier ARRIVEs** needed to program expected transactions count (in bytes) into the barrier have been completed.”* 也就是说，由于软件既可以在数据返回之前、也可以在数据返回期间甚至**返回之后**才通过屏障 `ARRIVE` 操作向屏障写入期望接收的总字节数（Expected transactions count in bytes），**本地 `SYNCS` 屏障必须同时满足以下两个条件才会清除放行（Clear）**：
     1. **所有期望的数据均已收到**（接收端按包累加的数据字节数达到要求）；
     2. **所有用于向该屏障设定预期事务字节数的屏障 `ARRIVE` 操作均已完成**。
   - 一旦上述双条件同时满足，接收 SM 上等待该屏障的消费者线程即可解除阻塞进入后续计算（实际指令何时发射仍取决于 SM 的 Warp 调度器与执行资源），**而无需等待确认包（`ACK`）飞回源发起 SM**（`col. 11 ll. 65-67`）！
3. **第二层同步：事务全局完成与错误处理——非对称计数器、按相位合并的 ACK/NACK 与 `MEMBAR.ASYNC`**：
   - 在屏障到达计数递增之后，每个**非源发起者**的接收 SM 利用随包带来的 `Source SM ID` 和 `ACK phase ID` 生成确认计数（若遇到越界、目标 CTA 已退出、指定偏移或屏障越界等错误，则改发 **`NACK`**，`col. 12 ll. 14-17`）。
   - **非对称计数器与多播 ACK 合并的“与（AND）”条件（`col. 12 ll. 1-29, Claim 16`）**：
     - **发送端（Sender SM）**：不按接收 SM 分别计数，仅按 **`{sync（同步类型，如直接 DSMEM 跨核写）, async（异步类型，如可编程多播加载）} × {Phase 0, Phase 1}`** 维护 **4 个总未决请求/字节标量计数器**；
     - **接收端（Receiver SM）**：按源 SM 跟踪欠发的确认数，同时配合 `ACK phase ID` 正确标识该确认归属的 `MEMBAR` 相位（不能将不同相位的确认混为单一相位计数）。**特别注意与专利一 DSMEM 写确认的条件差异**：在 `US12020035 col. 12 ll. 10-13` 中，接收 SM 将多个数据包的 ACK 合并为一个计数值，并且描述为**仅当计数值足够大“且（AND）”总线空闲时才发送 ACK**（*“sends an ack only when the count is large enough and the bus is idle”*；注：专利原文未进一步展开说明在稀疏低流量或屏障排空时如何强制冲刷未达阈值的尾部多播 ACK）。
   - **专用的 `MEMBAR.ASYNC` 双相位屏障（`col. 12 l. 57 – col. 13 l. 4`）**：因为可编程多播加载属于 **`async`（异步）事务**，常规的 `MEMBAR.CTA` 或 `MEMBAR.GPU` **不会等待它们完成**！当需要确保此前发出的多播操作对所有 CGA 线程可见、或者在 **上下文切换（Context switching）、CGA 退出（CGA exiting）或陷阱异常处理（Trap handling）** 前确认网络中无在途（In-flight）事务时（`col. 12 ll. 18-20`），需显式使用 **`MEMBAR.ASYNC`**：执行 `MEMBAR.ASYNC` 时当前运行相位立即翻转（如 `Phase 0 -> Phase 1`），`MEMBAR.ASYNC` 本身会一直等待旧相位对应的所有 ACK 收齐后才清除放行（满足受该屏障约束的内存序），而在此等待期间新发起的后续多播操作可使用翻转后的新相位继续处理！

---

## 第 5 章：微观连接关系与系统级设计考量（Design Considerations）

读完两份专利的具体硬件实现，如果我们退后一步，站在芯片总架构师的视角审视整套系统，会发现其中各个模块与连线背后都有清晰的工程取舍。本章严格基于两份专利原文所揭示的技术矛盾与实现机制，提炼出英伟达在设计现代 GPU 片上网络时的 **七大核心系统级设计权衡（Design Trade-offs）**。

---

### 5.1 分层与域内局部化（Locality）vs. 扁平全连接：为什么 `GXBAR` 只做在 `GPC` 内部？

- **工程矛盾**：如果让全芯片所有 128+ 个 SM 都能跨芯片直接访问彼此的本地共享内存，就需要一张横跨整颗裸片（Die）的百端口级巨型 SM-to-SM 交叉开关——长距离跨芯片走线不仅会消耗高昂的芯片面积与翻转功耗（`US20230289189A1 [0036], [0107], [0306]`；`US12020035 col. 3 ll. 46-58`），从架构原理上推断也会显著抬高互连延迟，削弱其相对于 L2 访存的低延迟优势。
- **专利权衡解法**：
  1. **严格按物理层级收敛互连半径**：在实施例中将直接 SM-to-SM 互连（`GXBAR`）限制在单个 **`GPC`（典型 18 个 SM，分属 3 个 `CPC`）** 内部（`US20230289189A1 [0300]`），而在软件层配套定义 `GPC_CGA` 将需要紧密协作的线程块共同调度到同一 `GPC` 内。这种局部化缩短了物理走线距离，实现了足以支撑 **每 64~256 时钟周期跨 SM 同步一次** 的低延迟通信（`[0080], [0300]`）。
  2. **干道彻底隔离 + 支路前端复用**：在主干上，`GXBAR`（局部 SM2SM 流量）与 `MXBAR`（全局 L2 流量）相互独立，使得一个 GPC 内部的 DSMEM 通信**不占用任何需与其他 GPC 共享的 `MXBAR` 和 `L2` 带宽**，避免局部互访与全局 L2 饱和访存相互干扰（`[0300]`）；但在每个 CPC 内部，从 SM 出来的 `SM -> TPCARB -> uTLB -> GPCARB-IG` 前端链路又在一个实施例中被两类流量**共享复用**，直到 `GPCARB-IG` 才分叉，从而节省了芯片面积并复用了连线与逻辑（`[0307]-[0308], FIG. 21C`）。

### 5.2 延迟分叉复制（Late Bifurcation）与公共路径复用：在“分离点”之前绝不多走一份包

- **工程矛盾**：一份从 L2 读出的数据要发给多个（最多可达 16 个）目标 CTA，如果在 L2 出口处就立刻复制成多份单播包送入 `MXBAR`，那么 `L2 Slice` 读操作虽然减少了，但全局响应交叉开关 `MXBAR` 依然要承受成倍的重复数据包冲击！
- **专利权衡解法**：沿着层次化响应路径设置 **两级分离点（Points of Separation）**（`US12020035 col. 5 l. 63 – col. 6 l. 11, FIGS. 7-8`）：
  - 在 `LRC -> MXBAR` 的公共路径上，每个数据分片始终作为 **单个多播响应包** 传输；
  - **第一级分离点（跨 CPC）**：利用 **物理多点投递总线 `802`（Multidrop）** 让同一数据包同时到达 GPC 内的 3 个 `GXC_CPC`，由硬件位掩码过滤掉无关 CPC；
  - **第二级分离点（CPC 内跨 SM）**：直到进入目标 CPC 的 `GPCARB-EG` 交换机末端冲突解决仲裁器处，才最终转换为发往该 CPC 内各目标 SM 的独立单播包。注意：物理链路的线速带宽本身并未增加，但在 **$K$ 个目标确实需要同一份数据且共享公共传输路径的理想条件下，公共路径上每份数据的有效复用倍数最高可达 $K$ 倍**（实际系统级收益仍受全目标信用同步等待、分叉点之后的复制分发以及接收端写入带宽等因素制约）。

### 5.3 存储端点与网络复杂度的解耦：`LRC` 元数据卸载与 `uTLB` 职责重定义

- **工程矛盾**：新互连特性往往容易复杂化既有的存储与地址转换模块（如要求数十个 L2 Cache 分片解析多播目标列表与 TMA 张量参数，或在无需页表转换的 SM2SM 路径上闲置 `uTLB` 电路）。
- **专利权衡解法**：
  1. **`LRC` 状态代理模式（`US12020035 FIG. 2B`）**：把多播目标列表与辅助元数据的暂存及响应重封装逻辑集中到紧贴 L2 端口外侧的 `LRC` 中，使 `L2 Cache` 分片可按与普通单播请求相同或相似的方式处理读取，降低了 L2 缓存核心对多播协议的感知复杂度；同时源 SM 发出携带完整元数据的多播请求后本地无需继续保留该元数据（`col. 9 ll. 59-61`）。
  2. **`uTLB` 硬件复用做地址哈希（`US20230289189A1 [0305], [0309]`）**：在共用前端 `TPCARB -> uTLB -> GPCARB-IG` 上，针对无需虚实地址转换的 SM2SM 报文，复用 `uTLB` 硬件执行 **地址哈希（Address Hash）**，旨在将跨 SM 请求分散到 `GXBAR`（含 `GX0`、`GX1` 双 $6 \times 6$ 开关平面）的多条可选路径上，以提高网络利用率并缓解热点端口“驻留拥塞（Camping scenarios）”。

### 5.4 协议死锁避免与多播流控公平性：双 VC 分离、全有或全无信用与“预填充+破饥饿”

- **工程矛盾**：片上网络同时承载“请求-响应闭环”和“一对多锁定多个输出目标的多播”时，必须应对 **请求-响应协议死锁（Protocol Deadlock）** 与 **多播/单播信用竞争饥饿（Starvation）**。
- **专利权衡解法**：
  1. **请求与响应双虚拟通道（VC）分离**：在 `tex2gnic`、`GPCARB`、`GXBAR` 与 `gnic2tex` 上，将主动请求划分到阻塞请求通道（`VC_REQ / VC-BLOCKING`），将读返回与写确认/错误包划分到独立的响应通道（`VC_RESP / NON-BLOCKING`），配合目标端 `RD Credit check` 与多开关 `GXBAR` 结构，避免“新请求占满缓冲区导致所依赖的响应无法返回”这一典型协议死锁模式（`US20230289189A1 [0251], [0304], FIGS. 21D, 22`）。
  2. **“全有或全无”原子信用 + 混合帧调度（`US12020035 FIGS. 9A-9B`）**：在 `MXBAR 900` 与 `GPCARB 920` 中采用“所有目标接收方均有可用 Credit 才整体授予信用”的简洁原子流控；针对多播凑齐多目标信用更难的问题，在 `GPCARB 920` 中结合了 **“优先分配多播信用（`932 -> 934`） $\rightarrow$ 预填充阶段先调度多播（`Prefill 1:M FPLRU`） $\rightarrow$ 剩余空洞用单播填补（`Frontfill/Backfill N:M NSLIP/WFA`） $\rightarrow$ 破饥饿机制维护公平性（`Starvation breaking mechanism`）”** 的组合设计。

### 5.5 控制面流量与硬件状态的扩展性：确认合并（ACK Coalescing）与非对称计数器

- **工程矛盾**：在多核 GPC 中，若每次跨 SM 写操作或每个多播数据包都立即单独发回一个小 ACK 包，返回通路会产生大量控制包开销；若每个发送端 SM 都为其余所有目标 SM 分别维护未决计数器阵列，硬件状态又会随核心数扩张。
- **专利权衡解法（`US20230289189A1 [0281]-[0285]`；`US12020035 col. 12 ll. 1-29`）**：
  - **状态非对称放置**：发送端 SM 在实施例中仅按事务类型与相位维护 **4 个合并的总未决标量计数器**（`{sync, async} × {Phase 0, Phase 1}`），无需按接收 SM 拆分；而接收端 SM 则按源 SM 跟踪欠发的确认数，并在合并时保留相位归属（以便源端核销对应相位的计数器）。
  - **按需合并回传（注意两类事务的原文触发条件差异）**：对 **DSMEM 同步写确认**，接收端 `WR ACK Coalesce` 在累计计数达到设定值 **或（OR）** 总线空闲时发送合并 ACK（`US20230289189A1 [0283]`）；对 **异步多播接收确认**，多播专利实施例则表述为仅在计数值足够大 **且（AND）** 总线空闲时发送合并 ACK（`US12020035 col. 12 ll. 10-13`）。

### 5.6 “数据就绪”与“全局完成”解耦 + 避免整核停顿的双相位一致性

- **工程矛盾**：若要求消费者线程必须等所有远端接收者把 ACK 发回源 SM、再由源 SM 二次通知后才能使用多播数据，额外的跨网络确认往返延迟会显著削弱多播带来的性能收益；同时，在多个不同 CGA 共驻同一物理 SM 时，若某一个 CGA 执行 `MEMBAR` 就冻结整个 SM 的全部访存，会无谓阻塞无关 CGA 的执行。
- **专利权衡解法**：
  1. **快慢同步路径解耦**：**快路径（本地数据消费同步）** 下沉到每个接收 SM 本地的 `SYNCS` 屏障上——只要本地期望接收的数据字节全部落盘 **且** 设定预期字节数的屏障 `ARRIVE` 操作均已完成，本地等待线程即可解除阻塞进入后续计算，无需等待远端 ACK 回到源 SM；**慢路径（全局事务完成与异常跟踪）** 则通过后台合并 ACK/NACK 回传源 SM，供 `MEMBAR.ASYNC`、上下文切换、CGA 退出或异常处理确认无在途事务（`US12020035 col. 11 l. 57 – col. 13 l. 4`）。
  2. **避免整个 SM 全局停顿的双相位（Two-Phase）屏障**：遇到 `MEMBAR` 或 `MEMBAR.ASYNC` 时，在保证受该屏障约束的依赖操作满足内存序等待（且若旧相位未归零时新到达的 `MEMBAR` 会暂停并合并）的前提下，硬件通过翻转 1 比特 `phase_id`（`0 <-> 1`），允许同 SM 上其他无关 CGA 的访存或新相位中允许交叠推进的异步多播操作记入新相位计数器继续执行，从而避免因单个屏障冻住整颗 SM。

### 5.7 软硬件协同（HW/SW Co-Design）与全生命周期容错隔离

- **工程矛盾**：纯软件协作方案（如早期 CUDA Cooperative Groups API）缺乏硬件并发与物理位置保证，无法安全暴露片上 SRAM；而全芯片硬件自动缓存一致性协议在百核级 GPU 上面积与延迟代价过高。
- **专利权衡解法**：让软件通过 `CGA` 显式声明协作粒度与局部性（`GPC_CGA`、`MULTI_CAST` 每 SM 至多 1 个同 CGA 的 CTA、16-bit 多播掩码、可选对称偏移），同时由硬件兜底安全边界：
  - **启动前**：`CWD` 两遍投机启动避免部分启动死锁，`CGABAR` 第一道栏杆防止未分配先访问；
  - **运行中**：目标端 `ShMemBase CAM` 支持物理共享内存重定位与越界检测，严格的 `GPC_CGA` 作用域与 `uGPU` 分区保障多租户隔离，双平面 `GX0/GX1` 支持关停单平面的半带宽降级与故障 TPC/CPC 屏蔽（Floorsweeping）；
  - **退出时**：`CGABAR` 第二道栏杆防止同伴提前释放共享内存，`MPC/GPM` 强制执行 `inval_cta_entry` 与全员 `DSMEM flush` 后才回收 `gpc_local_cga_id`，形成严密的生命周期闭环。

---

## 第 6 章：端到端数据流走查（End-to-End Walkthrough）

为了让你对前面所有分散的硬件部件形成清晰的整体直觉，本章我们构造两个具体的教学运行实例，**逐跳（Hop-by-Hop）追踪请求、数据与确认信号穿过的硬件模块、查找表、总线与虚拟通道**（注：凡为教学演示补足的具体数值均显式标为“教学场景假设”）。

---

### 6.1 走查一：跨 SM 的 DSMEM 远程读/写事务全链路追踪（基于 US20230289189A1）

我们先对照专利 **`FIG. 23A`** 与 **`FIG. 23B`** 的官方标准流程图（步骤 `6002 ~ 6028`），走查一个具体的跨 CPC 远程访问场景：

![US20230289189A1 FIG. 23A: DSMEM 访问请求从源 SM 发出、穿越互连网络并在目标 SM 执行共享内存操作的官方流程图（步骤 6002~6018）](images/US20230289189A1/36_523_291_950_1738_0.jpg)

![US20230289189A1 FIG. 23B: DSMEM 读响应或合并写确认经互连网络返回源 SM 并完成核销的官方流程图（步骤 6020~6028）](images/US20230289189A1/37_426_491_992_1173_0.jpg)

#### 场景设定（教学场景假设）
假设某 `GPC`（含 `CPC0: SM0~5`、`CPC1: SM6~11`、`CPC2: SM12~17`）上已通过 `CWD` 两遍投机启动了一个包含 8 个 CTA（逻辑编号 `CgaCtaId = 0..7`，每个 CTA 分配 `ShMemSize = 8 KiB = 8192 B` 本地共享内存）的 `GPC_CGA`（由 `GPM` 分配 `gpc_local_cga_id = 5`），且所有 CTA 已通过第一道 `CGABAR` 启动屏障。当前活跃内存屏障相位为 `phase_id = 0`。
- **源端（Source SM）**：运行 `CTA 0` 的 **`SM0`**（位于 `CPC0` 的 `TPC0`，物理 Warp 编号 `WarpId = 12`）；
- **目标端（Target SM）**：假设启动时 `CTA 7` 被映射到 **`SM13`**（位于 `CPC2` 的奇数编号 SM 组）；
- **执行操作**：`SM0` 上的 `Warp 12` 执行一条 4 字节（`4B`）通用地址访存指令，访问 `CTA 7` 的 `DSMEM` 程序可见字节偏移 `0x200`（即十进制 `512`）处（我们同时追踪 **远程短写 `ST`** 与 **远程读 `LD`** 两条分支）。

#### 逐跳硬件走查（严格对应 `6002 ~ 6028` 及 `FIGS. 19, 21B-21D, 22`）

```mermaid
sequenceDiagram
    participant Core0 as "SM0 Core/LSU & 路由表 (CPC0)"
    participant Front0 as "CPC0 前端: tex2gnic -> TPCARB -> uTLB -> IG0"
    participant GX as "GXBAR (GX0 / GX1 双 6x6 开关)"
    participant Back2 as "CPC2 后端: EG5 -> gnic2tex (SM13 奇数核)"
    participant Target13 as "SM13 CAM + SHM + WR ACK Coalesce"
    participant Ret2 as "CPC2 前端: tex2gnic -> TPCARB -> uTLB -> IG2"
    participant Back0 as "CPC0 后端: EG0 -> gnic2tex (SM0 偶数核)"

    Note over Core0: [6002] 解析 SWin64 地址: CgaCtaId=7, 字节偏移=0x200 (4B 访问)
    Note over Core0: 查 SmCgaSlot[12] -> 查 SM2SM 表[Slot] -> 32:1 Mux[7] 得 dst_sm=SM13, cga_id=5
    Note over Core0: 源端 Phase 0 未决事务计数器 +1，过 Count check 与 VC0 Credit check
    Core0->>Front0: [6004] 封装命令包从 tex2gnic (VC_REQ / VC-B) 发出
    Note over Front0: TPCARB 仲裁 -> uTLB 对地址做 Hash (假设选中 GX1 平面) -> IG0 识别为 SM2SM 分流向 GXBAR
    Front0->>GX: [6006-6008] gpcarb2gxbar_fold (VC-B): IG0 端口 -> GX1 输入端口 0 或 3
    GX->>Back2: GX1 路由至输出端口 5 (对应 CPC2 奇数核出口 EG5)
    Back2->>Target13: [6010] EG5 经 gnic2tex_sm (VC_REQ / VC-B) 送入 SM13 接收队列
    Note over Target13: [6012] 过 RD Credit check -> ShMemBase CAM 匹配 {cga_id=5, cta_id=7}
    Note over Target13: 得 {ShMemBase, ShMemSize=8192B}，校验 0x200+4 <= 8192 未越界 -> 过 SHM Arbitration + XBAR
    Note over Target13: [6014-6016] 访问 SM13 本地 Shared Memory Banks (SHM) 对应物理地址
    alt 分支 A：如果是远程读 (LD)
        Note over Target13: 读出 4B 数据入队 -> 过 SM13 出口 VC1 Credit check 封装 xx2shmem_rd_data_pd (带 phase_id=0)
    else 分支 B：如果是远程短写 (ST)
        Note over Target13: 写入 SHM -> WR ACK Coalesce 按 {SM0, Phase 0} 累加欠发 ACK，达阈值或总线空闲时过 VC1 Credit check 封装 xx2shmem_ack_pd
    end
    Target13->>Ret2: [6018] 从 SM13 的 tex2gnic 切入响应虚拟通道 (VC_RESP / 非阻塞)
    Ret2->>GX: [6020-6022] TPCARB -> uTLB -> IG2 -> 注入 GXBAR (VC-RESP)
    GX->>Back0: GXBAR 路由至输出端口 0 (对应 CPC0 偶数核出口 EG0)
    Back0->>Core0: [6024-6028] EG0 经 gnic2tex_sm (VC_RESP) 送回 SM0 -> 响应匹配并扣减 Phase 0 未决事务计数 (读数据交还 Core0)
```

1. **源端 `SM0` 查表与发包（步骤 `6002 ~ 6004`）**：
   - `SM0` 的 LSU 识别出目标地址的高位匹配 `DSMEM/SMEM Aperture`（落在 `4GB SWin64` 窗口内），切出 `CgaCtaId = 7` 与程序可见字节偏移 `0x200`。
   - **三级查表**：用 `WarpId = 12` 查 64 项 `SmCgaSlot` 表（`5002`）定位本地 CGA 槽号 $\rightarrow$ 索引 8 项 `SM2SM Routing Table`（`5004`）取出 `gpc_local_cga_id = 5` $\rightarrow$ 用 `CgaCtaId = 7` 控制 `32:1` 选择器（`5006`）查出物理目标为 `CPC2` 内的 **`SM13`**（`{tpc_id, sm_id_in_tpc}`）。
   - **记账与流控**：`SM0` 将本地 `SYNC Phase 0` 未决事务计数器 `+1`，通过 `Count check` 与 `VC0 Credit check` 申请下游请求缓冲信用后，构造 `xx2shmem_rd_cmd_pd`（读）或 `xx2shmem_byte_wr_cmd_pd`（短写，内含 `dst_sm=SM13`, `src_sm=SM0`, `gpc_local_cga_id=5`, `cta_id_in_cga=7`, `phase_id=0`，以及**由程序字节偏移 `0x200` 和 `4B` 访问宽度编码得到的 `U011 cgamem_offset`、`mask`、`upper_half` 与 `we_` 掩码字段——具体偏移移位编码公式原文未披露**），经 **`tex2gnic`** 的 **`VC_REQ (VC-BLOCKING)`** 发出。
2. **`CPC0` 前端与 `GXBAR` 跨簇交换（步骤 `6006 ~ 6008`）**：
   - 报文穿过 `TPC0` 的 **`TPCARB`** 进入 **`GPCMMU uTLB`**；`uTLB` 识别出这是 SM2SM 事务，不做页表转换，而是对地址执行 **哈希（Address Hash）**，假设哈希结果选中了第二块 $6 \times 6$ 交换平面 **`GX1`**。
   - 报文抵达 `CPC0` 的 **`GPCARB-IG`（`IG0`）**；`IG0` 在分叉口将其导向左路 `gpcarb2gxbar_fold`（不进 `MXBAR`！），经 `IG0` 连向 `GX1` 的输入端口 `0` 或 `3`（具体内部端口选取规则原文未披露）进入 **`GX1`**。
   - 根据 `FIG. 21B` 的精确端口拓扑：目标 `SM13` 是 `CPC2` 中的**奇数号 SM**（归 **`EG5`** 管辖），因此 `GX1` 内部交叉矩阵将该包交换至 **`GX1` 的 `5` 号输出端口**，直达 `CPC2` 的 **`GPCARB-EG5`**！
3. **目标端 `SM13` CAM 校验与 `SHM` 读写（步骤 `6010 ~ 6018`）**：
   - `EG5` 通过 `gnic2tex`（`Gnic2tex_sm` 的 `VC_REQ` 队列）将报文送入 `SM13`。
   - `SM13` 先做 `RD Credit check`，随后用包内的 `{gpc_local_cga_id=5, cta_id_in_cga=7}` 并行匹配 8 项 **`ShMemBase CAM`（`5010`）**，命中得到编码后的物理 SRAM 基址 `ShMemBase` 与容量 `ShMemSize = 8192 B`，校验本次 `4B` 访问范围 `0x200 + 4 <= 8192` 未越界。
   - 请求穿过 `SM13` 内部的 **`SHM Arbitration + XBAR`**，在 **`Shared Memory Banks (SHM)`** 对应物理单元完成 `4B` 读取或写入！
   - **生成响应并切换虚拟通道（避免协议死锁的关键一跳）**：
     - 若是读操作，读出数据排入缓冲队列，通过 `SM13` 出口处的 `VC1 Credit check` 检查响应链路信用后，打包为携带 `phase_id=0` 的 `xx2shmem_rd_data_pd`；
     - 若是写操作，`WR ACK Coalesce` 按 `{src_sm=SM0, phase_id=0}` 累加欠发的确认计数，当累计计数达到设定阈值 **或（OR）** 返回总线空闲（`[0283]`）时，通过 `SM13` 出口处的 `VC1 Credit check` 打包为携带累计确认数与 `phase_id=0` 的 `xx2shmem_ack_pd`；
     - 响应包从 `SM13` 的 **`tex2gnic`** 发出，切入与请求缓冲独立的 **`VC_RESP`（响应虚拟通道）**！
4. **响应穿越 `GXBAR` 返回 `SM0` 核销（步骤 `6020 ~ 6028`）**：
   - 响应包在 `VC_RESP` 上依次经过 `CPC2` 的 `TPCARB -> uTLB -> GPCARB-IG (IG2)` 再次进入 **`GXBAR`**；
   - 因为源 `SM0` 是 `CPC0` 中的**偶数号 SM**（归 **`EG0`** 管辖），`GXBAR` 将响应包从 `0` 号输出端口送入 `CPC0` 的 **`GPCARB-EG0`**，再经 `gnic2tex` 的 `VC_RESP` 队列回到 `SM0`；
   - `SM0` 接收并缓存响应消息（步骤 `6024`），各级链路缓冲按流控协议独立归还缓冲信用；同时 `SM0` 执行响应匹配检查（步骤 `6026`），将本地 `SYNC Phase 0` 未决事务计数器按收到的读完成或累计 ACK 数扣减（若为读请求则在步骤 `6028` 将 `4B` 数据交还计算核心），全链路闭环完成！

---

### 6.2 走查二：TMA 可编程多播跨 CPC 分发全链路追踪（基于 US12020035）

接下来，我们走查一笔横跨“SM $\rightarrow$ 请求网 $\rightarrow$ LRC $\rightarrow$ L2 Slice $\rightarrow$ LRC $\rightarrow$ 奇偶多点投递响应网 $\rightarrow$ GXC 过滤 $\rightarrow$ 多播交换机复制 $\rightarrow$ 本地双条件屏障放行 + 远端合并 ACK 回传”的可编程多播之旅！

#### 场景设定（教学场景假设与物理分片建模）
同一 `GPC`（`CPC0: SM0~5`, `CPC1: SM6~11`, `CPC2: SM12~17`）以 **`MULTI_CAST` 模式** 启动了一个包含 8 个 CTA（`CTA 0..7` 一对一运行在 `SM0..SM7` 上，横跨 `CPC0` 和 `CPC1`，而 **`CPC2` 上没有任何属于该 CGA 的 CTA**）的 `GPC_CGA`（`CGA_ID = 3`，每个 CTA 已分配 `16 KiB = 16384 B` 本地共享内存并通过启动 `CGABAR`）。当前异步相位为 `ACK phase ID = 0`。
- **领头线程（Leader Thread）与指令参数**：运行在 **`SM0`**（`CPC0`, `CTA 0`）上的领头线程执行一条二维张量多播加载指令 `UTMALDG.2D.MULTICAST [URb], [URa], URc`，请求从全局内存加载一块总大小为 **`1024 B`** 的二维权重矩阵切片；
- **多播目标集合（Follower CTAs）**：`URc[31:16]` 的 16 比特 `Multicast CTA_ID mask` 置位了 `bit 0`、`bit 1` 和 `bit 6`（即 `mask = 0x0043`，未启用 `.IM2COL` 时可示例编码为 `URc = 0x00430000`），要求将这 `1024 B` 数据多播送达 3 个目标：
  1. `CPC0` 的 **`SM0`**（`CTA 0`，源 SM 自己也是接收者之一）；
  2. `CPC0` 的 **`SM1`**（`CTA 1`，同 CPC 内的远端同伴）；
  3. `CPC1` 的 **`SM6`**（`CTA 6`，跨 CPC 的远端同伴）；
  （注：`CPC2` 完全无关！假设最低比特对应 `CPC0`，则目标 CPC 掩码为 `cpc_id_bitmask = 0b011`。）
- **对称落盘与本地 `SYNCS` 屏障前提**：本例采用对称偏移配置，`{URb, URb+1}` 指定所有接收 CTA 均写入本地共享内存相对偏移 `DataOffset = 0x1000`（`0x1000 + 1024 <= 16384`，未越界），并关联本地相对偏移 `BarrierOffset = 0x0080` 处的 `SYNCS` 屏障。**显式同步前提假设**：3 个目标 CTA（`CTA 0, 1, 6`）均已完成必要的屏障 `ARRIVE` 操作，向各自本地 `0x0080` 处的 `SYNCS` 屏障写入了预期接收字节数 `1024 B`，消费者线程正在该屏障上等待。
- **逻辑传输尺寸与物理子事务分解建模**：注意区分**指令级逻辑传输大小（1024 B）**与**物理缓存/NoC 数据包粒度**！专利未规定任意二维 1024 B 张量块只落入单个 L2 Slice 或单个物理包（`col. 11 l. 51` 明确允许每次响应写入请求数据的对应分片 `portion thereof`，`col. 12 l. 9` 规定接收端对每个数据包计一次 ACK）。因此在下述走查中，我们假设 `TMAU` 将 `1024 B` 二维块分解为 **$P$ 个物理子请求/数据分片**（单包示意图等价于 $P=1$ 的极简特例，或追踪其中第 $i$ 个子请求分片）：对每个公共子分片，传统 3 目标单播共需 $3P$ 次 L2 读取，而多播仅需 **$P$ 次单播 L2 读取**，最终 3 个目标 SM 各自收齐 $P$ 个分片共 `1024 B`（三核合计落盘 `3072 B`）。

#### 逐跳硬件走查（严格对应 `US12020035 FIGS. 2A-2B, 7, 8, 9A-9B`）

```mermaid
sequenceDiagram
    participant SM0 as "SM0 (CPC0, Leader + 接收者 1)"
    participant SM1 as "SM1 (CPC0, 接收者 2)"
    participant SM6 as "SM6 (CPC1, 接收者 3)"
    participant REQ as "CPC0 前端 -> REQ XBAR (208)"
    participant LRC as "对应 LRC (212: 238 + 222 + 240)"
    participant L2 as "对应 L2 Slice (220)"
    participant MX as "RESP MXBAR (706/900) + 总线 802"
    participant GXC as "GXC_CPC 0, 1, 2 (806)"
    participant ARB as "CPC0 & CPC1 的 GPCARB-EG (920)"
    participant GX as "互连交叉开关 GXBAR (209)"

    Note over SM0: TMAU 译码 UTMALDG.2D.MULTICAST (URc=0x00430000)，查表将 CTA{0,1,6} 译为 SM{0,1,6}
    Note over SM0: 拆分为 P 个子请求分片 (总计 1024B)，更新 SM0 本地 Async Phase 0 未决计数，源端不驻留处理元数据
    SM0->>REQ: 对第 i 个分片 (i=1..P) 发出多播请求包 224 (携 SM_mask, CGA=3, DataOff, BarOff=0x0080, Src=SM0, Phase=0, Swizzle/ZFILL)
    REQ->>LRC: 经请求交叉开关 REQ XBAR (208) 路由至该分片地址所属的 LRC
    Note over LRC: L2 Req Generator (238) 保存多播元数据至 Tracking Storage (222)
    LRC->>L2: 发出不含多目标列表的 L2 读请求 lrcreq (226)
    Note over L2: L2 Slice 对该分片仅执行 1 次读取 (P 个分片共 P 次读取，而非 3P 次)
    L2-->>LRC: 返回单播形式数据响应 L2resp (228, mem2xx_data_pd)
    Note over LRC: Mcast Rsp Generator (240) 匹配 222，重挂多目标标识与元数据 -> mem2xx_prog_multicast_data_pd (230)
    LRC->>MX: 单包注入 MXBAR 900 (Creditor 904 仅按需原子获取 CPC0 与 CPC1 信用，不扣 CPC2 信用)
    MX->>GXC: 经 2D Fabric 上总线 802 物理多点投递 (第一级分离点: cpc_id_bitmask=0b011)
    Note over GXC: GXC_CPC0 (bit0=1) 放行，GXC_CPC1 (bit1=1) 放行，GXC_CPC2 (bit2=0) 当场丢弃
    GXC->>ARB: 经 GNIC 分别进入 CPC0 与 CPC1 的 GPCARB-EG 多播交换机 (920)
    Note over ARB: 第二级分离点: Multicast Creditor (934) 优先获信用 -> Prefill (1:M FPLRU) 调度 -> 末端转为单播包
    par CPC0 内 1 拆 2 并行写入各自分片
        ARB->>SM0: 单播包 -> 查本地映射表写 SMEM -> 本地 SYNCS[Base+0x0080] 累加该分片字节数
        ARB->>SM1: 单播包 -> 查本地映射表写 SMEM -> 本地 SYNCS[Base+0x0080] 累加该分片字节数
    and CPC1 内 1 拆 1 写入分片
        ARB->>SM6: 单播包 -> 查本地映射表写 SMEM -> 本地 SYNCS[Base+0x0080] 累加该分片字节数
    end
    Note over SM0,SM6: 当 P 个分片累计收满 1024B 且预期字节 ARRIVE 已完成，三个本地 SYNCS 屏障各自独立解除等待
    Note over SM0: SM0 自身是发起者，免发外部 ACK
    SM1-->>GX: 按 {Src=SM0, Phase=0} 累计每包欠发 ACK，满足计数够大且总线空闲时发合并 ACK 236 (208->209->210)
    SM6-->>GX: 按 {Src=SM0, Phase=0} 累计每包欠发 ACK，满足计数够大且总线空闲时发合并 ACK 236 (208->209->210)
    GX-->>SM0: 远端合并 ACK 回到 SM0 -> 更新 Async Phase 0 未决计数 (供后续 MEMBAR.ASYNC 相位翻转与旧相位排空检查)
```

把这趟旅程中的 **5 个关键节点** 串联起来看，可以清晰把握多播协议各层次的职责分工：
1. **源端 `SM0` 无元数据驻留发包**：`SM0` 耦合的 `TMAU`（`FIG. 11A` 中的 `112`）查本地路由表，把逻辑掩码 `CTA {0, 1, 6}`（`0x0043`）翻译成物理 `SM {0, 1, 6}`（本例同时假设推导得出目标 `cpc_id_bitmask = 0b011`），连同 `CGA_ID=3`、对称偏移、屏障偏移 `0x0080`、`Source SM = SM0`、`ACK phase ID = 0` 以及 `Swizzle/Z-fill` 参数随多播请求包 `224` 发出。`SM0` 本地仅在 `Async Phase 0` 总未决计数器中记录总请求量，无需在本地保留上述处理元数据。
2. **`LRC` 状态代理，每个公共分片在 L2 只读一次**：对 $P$ 个子分片中的每一笔请求，对应 `L2 Slice` 前的 `LRC 212` 把多播元数据保存在 `Tracking Circuitry 222` 中，向 `L2Slice 220` 发出不含多播目标列表的 `lrcreq 226`；待 `L2Slice` 返回 `L2resp 228` 后，`LRC` 利用共有请求标识匹配取回元数据并重封装为单包多播响应 `230`。**至此，整块数据原本在 3 目标独立单播下所需的 $3P$ 次 L2 读取被缩减为 $P$ 次！**
3. **第一级分离点（`MXBAR 900` + 总线 `802` + `GXC_CPC`）**：在 `MXBAR` 多点投递交换机 `900` 内，`CREDITOR 904` 看到 `cpc_id_bitmask = 0b011`，**只针对包含目标 SM 的 `CPC0` 和 `CPC1` 两个方向原子获取信用（不消耗 `CPC2` 信用）**，待二者同时具备可用信用后放行上多点投递总线 `802`。数据包同时抵达 `GXC_CPC 0/1/2`：`GXC_CPC2` 检测到 `bit 2 == 0` 当场丢弃；`GXC_CPC0` 与 `GXC_CPC1` 则经 `GNIC` 转发进入各自簇内的 `GPCARB-EG`。**在跨越公共 `MXBAR` 路径时，每个分片始终只传输 1 份数据包！**
4. **第二级分离点（`GPCARB-EG 920` 末端转单播）**：
   - 在 `CPC0` 的 `GPCARB-EG` 交换机 `920` 内，`vc multicast creditor 934` 优先获取 `SM0` 和 `SM1` 两个目标的接收信用，在 `DISPATCHER 926` 的 `Prefill` 阶段优先排入调度帧（帧内空余槽位由其他单播包在 `Frontfill/Backfill` 阶段填补），穿过 `2D FABRIC 928` 后在末端冲突解决仲裁器处拆分为分别送往 `SM0` 和 `SM1` 的单播包；
   - 同理，在 `CPC1` 的 `GPCARB-EG` 交换机内获取 `SM6` 的信用后转化为送往 `SM6` 的单播包。
5. **三个独立的本地 `SYNCS` 解除等待 vs. 两个远端接收者的后台 ACK 义务**：
   - **本地数据消费同步（三个接收核彼此独立）**：`SM0`、`SM1`、`SM6` 各自查本地 `{CGA-ID, CTA-ID} -> {SMEM Base}` 映射表定位基址，执行 `Swizzle` 转换并将各分片写入本地共享内存，同时累加 `Base + 0x0080` 处的本地 `SYNCS` 屏障字节计数。当 $P$ 个分片累计落盘满 **`1024 B`** **且** 本地设定预期 `1024 B` 的屏障 **`ARRIVE` 已完成** 时，三个 SM 上的本地 `SYNCS` 屏障各自独立清除放行，等待线程即可进入后续矩阵乘计算（受各 SM 本地 Warp 调度器调度），无需等待远端确认包往返！
   - **全局完成记账与 `MEMBAR.ASYNC`（两个远端核回传 ACK）**：`SM0` 自身是请求发起者，不向外部发 ACK（`col. 6 ll. 14-16`）；两个远端接收者 `SM1` 和 `SM6` 对收到的每个数据包按 `{Source=SM0, Phase=0}` 累计欠发的 ACK 计数，按实施例规则在计数值足够大 **且（AND）** 总线空闲时生成合并 ACK `236`，经 `REQ XBAR 208 -> GXBAR 209 -> RESP XBAR 210` 发回 `SM0` 以核销 `Async Phase 0` 未决计数（注：专利未披露源端总未决字节计数器如何具体折算本地自收部分与多个远端接收者的合并包计数，也未披露低流量下尾部 ACK 的强制排空细节）。当 `SM0` 稍后执行 `MEMBAR.ASYNC` 时，异步活跃相位翻转至 `Phase 1`，`MEMBAR.ASYNC` 等待旧相位 `Phase 0` 的所有未决确认归零后放行，确保此前多播操作全局完成！

---

## 第 7 章：两份专利核心对比与关键附图索引

### 7.1 两份姊妹篇关联专利全方位架构对比表

下表将 `US 2023/0289189 A1`（DSMEM）与 `US 12,020,035 B2`（Programmatic Multicast）在 **12 个核心架构维度** 上的异同与协同关系做了系统汇总：

| 对比维度 | 专利一：`US 2023/0289189 A1`<br>（分布式共享内存 DSMEM） | 专利二：`US 12,020,035 B2`<br>（可编程数据多播 Programmatic Multicast） | 两者的底层协同关系 |
| :--- | :--- | :--- | :--- |
| **1. 解决的首要痛点** | 跨 SM 线程块交换数据（如 Split-K 归约）与高频同步（每 64~256 周期）被迫绕道高延迟 `L2 Cache`。 | 强扩展下小 Tile（如 $64 \times 64$）导致多个 SM 从 `L2 Cache` 重复拉取同一份输入数据，推高 L2 与 XBAR 带宽需求（图示高达 `267%`）。 | 一个消除“横向绕道 L2 的跨核通信流量”，一个消除“纵向重复读 L2 的冗余取数流量”。 |
| **2. 数据流动方向** | **横向（Peer-to-Peer, 1 对 1）**：同一 `GPC` 内源 SM $\leftrightarrow$ 目标 SM。 | **纵向分发（1 对多，$1 \to K$）**：源 SM 发请求（源 SM 不必是接收者）$\to$ `L2 Slice` $\to$ 同一 `GPC` 内多个目标 SM 的 `DSMEM`。 | 多播落盘的目标存储空间正是各 CTA 的 `DSMEM`；多播的远端 ACK 回传亦经由互连交叉开关 `GXBAR 209` 不碰 L2。 |
| **3. 共同执行模型基石** | `CGA`（特别是 `GPC_CGA`），由 `CWD` 两遍投机启动保证所有 CTA 并发驻留同一 GPC 的一个或多个 SM（支持 `LOAD_BALANCING` 与 `MULTI_CAST` 模式）。 | 建立在 `GPC_CGA` 之上，配合 `MULTI_CAST` 调度模式（同一 CGA 在每个 SM 至多放 1 个 CTA）使各接收 CTA 分散于不同 SM。 | 共享 `CWD / GPM / MPC` 调度与生命周期管理链及 `gpc_local_cga_id` 命名空间。 |
| **4. 支持的操作与指令** | 跨 SM **读（`LD`/`LDS`）、写（`ST`/`STS`）、原子操作（`ATOM`）、单向归约（`Reduction`）**（共 9 类网络操作、10 种报文结构）及 `TMA`/`SYNCS` 访问。 | 基于 TMA 的多播加载 **`UTMALDG.dim{.IM2COL}{.MULTICAST}`**（`URc` 16-bit 掩码实施例中支持 `[0:15]` 前 16 个 CTA），可扩展至 `LDGSTS`。 | 多播本质上是“公共分片单次 L2 读取 + 公共路径单包传输 + 分离点复制写入多目标 `DSMEM` + 本地字节屏障记账”。 |
| **5. 核心片上网络舞台** | **`GXBAR`**（仅限单个 `GPC` 内部，实施例中由双 $6 \times 6$ 开关 `GX0`/`GX1` 构成逻辑 $12 \times 12$ 连通网，不占用 `MXBAR`）。 | **`REQ XBAR` $\to$ `LRC` $\to$ `RESP MXBAR`（奇偶多点投递子网 + 总线 `802`）$\to$ `GXC_CPC` $\to$ `GPCARB-EG` 多播交换机**。 | 在 CPC 内可共享 `SM -> TPCARB -> uTLB -> GPCARB-IG` 入口前端；理想条件下公共路径每份数据有效复用倍数最高达 $K$。 |
| **6. 寻址与路由机制** | `4 GiB SWin64` 分段窗口（`16 MiB`/槽位，容量对应零基 `CTAID 0..255`）；源端查 `SmCgaSlot(64)` + `SM2SM Routing Table(8)` + `32:1 Mux`，`uTLB` 做地址哈希；目的端查 `ShMemBase CAM(8)`。 | 指令提供张量描述符 `URa`、可选对称的 `DataOffset`/`BarrierOffset`（`{URb,URb+1}`）及 16-bit `CTA_ID mask`（`URc`）；示例元数据随包同行；目的端查 `{CGA-ID, CTA-ID} -> SMEM Base` 映射表。 | 目的端落盘在功能上可复用同一套 `{CGA_ID, CTA_ID} -> SMEM Base` 映射机制（每 SM 每 CGA 单 CTA 时亦可仅凭 `CGA ID` 识别）。 |
| **7. 关键协议解耦硬件** | **`GPCMMU uTLB`** 在 SM2SM 通路上复用为地址哈希器（分散路径以缓解驻留拥塞 Camping）；**`GPCARB-IG`** 作为 L2 与 SM2SM 流量分叉点。 | **`LRC`（L2 Request Coalescer）** 保存多播元数据，向 `L2 Slice` 发送可不含多目标列表的读请求，使 L2 按与普通单播相同或相似方式处理。 | 均体现了“在网络接口/中间层消化路由与多播状态，降低核心 SRAM/L2 存储阵列耦合复杂度”的设计思想。 |
| **8. 虚拟通道与信用流控** | `VC_REQ (Blocking)` 走请求，`VC_RESP (Non-Blocking)` 走读返回与写 ACK（发送前仍过 `VC1 Credit check`），配合目标端 `RD Credit check` 避免请求堵死响应的协议死锁。 | `MXBAR 900` 与 `GPCARB 920` 采用 **全有或全无（All-or-Nothing）多目标原子信用获取**；`GPCARB 920` 设优先的 `vc multicast creditor`、`Prefill (1:M FPLRU)` + `Frontfill/Backfill (N:M NSLIP/WFA)` 及破饥饿机制。 | 精细的信用流控与补空调度旨在兼顾多播吞吐、交换矩阵资源利用率与单播/多播公平性。 |
| **9. 事务分类与源端计数器** | 属 **`sync`（同步类型）** 事务；源 SM 在实施例中仅维护按相位划分的合并总未决事务计数器（无需按目标 SM 拆分）。 | 属 **`async`（异步类型）** 事务；源 SM 仅维护合并总未决字节/请求计数器，与 `sync` 共同构成 **`{sync, async} × {Phase 0, Phase 1}` 共 4 个标量计数器**。 | 两类事务在源端统一纳入同一套“2 类型 × 2 相位”四标量计数器框架跟踪。 |
| **10. 接收端 ACK 合并条件与按相位记账** | 目标 SM 按源 SM 累计欠发的写 ACK（`WR ACK Coalesce`），需保留相位归属；触发条件为 **计数达到设定值“或（OR）”总线空闲**（`D [0283]`）。 | 远端接收 SM 按源 SM 累计每个数据包的 ACK（源 SM 自收免发外部 ACK），通过 `ACK phase ID` 保留相位归属；实施例触发条件为 **计数足够大“且（AND）”总线空闲**（`M col. 12 ll. 10-13`）。 | 均采用非对称记账与合并回传压缩返回网控制流量，但两份专利原文对合并发送的 OR / AND 触发条件表述有别。 |
| **11. 同步与内存序原语** | 启动/退出双门控硬件屏障 **`CGABAR.ARRIVE / WAIT`**；双相位翻转 **`MEMBAR`**（阻塞当前 CGA 后续新访存直至旧相位归零，同时避免冻结同 SM 其他无关 CGA）。 | 双层同步：① 接收端本地 **`SYNCS`** 屏障在“收齐期望字节 **且** 设定预期字节数的屏障 `ARRIVE` 全部完成”双条件满足时放行；② 发送端使用专用 **`MEMBAR.ASYNC`**（`MEMBAR.CTA/GPU` 不等待异步多播）。 | `CGABAR` 保障目标 CTA 的 `DSMEM` 已安全分配且未提前释放，是多播跨核安全写入的前提。 |
| **12. 异常处理与容错** | 目标端 CAM 未命中或越界时发回 `xx2shmem_ack_pd` 错误包，源 SM 归因至 `CGA` 级（PC 可能已不可得；若 CGA 已退出可忽略）；支持关停 `GX0/GX1` 半带宽降级与 TPC/CPC 屏蔽；退出必做 `DSMEM flush`。 | 目标端越界或目标 CTA 已退出时向源 SM 发回 **`NACK`**；上下文切换、CGA 退出与陷阱处理前借助 ACK/NACK 与 `MEMBAR.ASYNC` 确保无在途事务。 | 共同支撑了分布式片上网络在计算抢占（CILP）、异常恢复与部分硅片缺陷下的可靠性。 |

---

### 7.2 关键附图完整索引与核对清单

为方便读者对照专利原稿进一步查阅，下表汇总了本文嵌入及解析的关键专利附图、经逐一核实的相对文件路径、原图排版方向提示及核心看点：

#### （A）`US 2023/0289189 A1`（Distributed Shared Memory）关键附图索引

| 专利图号 | 相对图片文件路径 | 原图版式 | 核心微架构内容与看点 |
| :--- | :--- | :--- | :--- |
| **FIG. 3** | `images/US20230289189A1/6_333_313_985_1804_-1.jpg` | 正向 | `GPU -> GPC -> TPC -> SM -> Core` 基础硬件分区层级。 |
| **FIG. 5A** | `images/US20230289189A1/9_313_234_1164_1959_0.jpg` | 逆时针 90° | 双微 GPU（`uGPU0`/`uGPU1`）、`GPC(4)`、`XBAR`、`FBP(L2+FB)`、`HBM` 与 `HUB` 基准芯片顶层图（无 `LRC`，可与 `US12020035 FIG. 6` 对比）。 |
| **FIG. 6** | `images/US20230289189A1/10_357_189_1101_2028_0.jpg` | 逆时针 90° | 三代 GPU 跨精度算力（`64~32768 MACs/clock/SM`）与所需操作数输入带宽（稠密 `2->4->8KB`，稀疏最高 `12KB/clk/SM`）对比。 |
| **FIGS. 10A & 10B** | `images/US20230289189A1/14_282_588_1201_1269_0.jpg` | 逆时针 90° | 传统四级线程层次 vs. 新增的 `GPU-CGA -> uGPU-CGA -> GPC-CGA` 硬件亲和层次。 |
| **FIG. 12** | `images/US20230289189A1/16_284_810_1116_1279_-1.jpg` | 正向 | 四类网格模式（`Legacy Grid`、`GPC_CGAs`、`GPU_CGAs`、`GPU_CGAs of GPC_CGAs`）。 |
| **FIG. 13** | `images/US20230289189A1/18_263_450_1228_1537_-1.jpg` | 正向 | `CWD <-> GPM <-> MPC <-> SM` 线性内存槽与 `GPC_CGA` 槽分配、完成计数及 `Dsmem_flush_done` 闭环。 |
| **FIG. 15B** | `images/US20230289189A1/21_311_207_1160_2012_0.jpg` | 正向 | 多级工作分发器（`GPU2GPC WD 420a` 与 `GPC2SM WD 420b`），支撑两遍投机启动。 |
| **FIG. 15C-2** | `images/US20230289189A1/23_247_895_1271_867_-1.jpg` | 正向 | 硬件投机启动（`508 Speculative Launch -> 510 Fit?`）、运行及 `516 Flush DSMEM` 完整流程图。 |
| **FIGS. 16A & 16B** | `images/US20230289189A1/24_412_402_939_1616_0.jpg` | 逆时针 90° | 各 SM 本地 `Shared Mem` 中的 `DSMEM0..N` 经专用互连拼接为统一可直访逻辑共享空间。 |
| **FIG. 17C** | `images/US20230289189A1/26_339_561_974_1325_-1.jpg` | 正向 | 不同 `GPC_CGA` 之间的 `CTA DSMEM` 与 `CGA Linear Shared Memory` 硬件域隔离。 |
| **FIG. 18** | `images/US20230289189A1/27_449_357_736_1734_-1.jpg` | 正向 | 通用地址空间中的 `4 GiB SWin64 DSMEM` 窗口与 `16 MiB` 步长分段槽位（256 槽位按零基容量对应 `CTAID 0..255`，原图末项印作 `CTAID = 256` 存在一位偏差）。 |
| **FIG. 19** | `images/US20230289189A1/28_288_740_1097_962_-1.jpg` | 正向 | 源端 `SmCgaSlot(64)` + `SM2SM Routing Table(8)` + `32:1 Mux` 与目的端 `ShMemBase CAM(8)` 查表流水线。 |
| **FIG. 20** | `images/US20230289189A1/29_553_1578_37_35_-1.jpg` | 提取残片（文字见原稿 193~225 行） | 启动分配期与退出释放期的两道 `CGABAR` 硬件屏障门控（注：图像文件仅含 37×35 像素转轴小图标，正文 §3.5 已依据原稿第 193~225 行图面文字及 `[0267]~[0277]` 完整重建时序图）。 |
| **FIG. 21A** | `images/US20230289189A1/30_225_250_1317_1964_0.jpg` | 逆时针 90° | **必看核心总图**：单个 `GPC`（3 `CPC` × 6 `SM`）内黑色全局 `L2/MXBAR` 通路与点状局部 `SM2SM/GXBAR` 通路的精确端口连接。 |
| **FIG. 21A-1** | `images/US20230289189A1/31_283_420_1094_1592_-1.jpg` | 正向 | SM 内部 `TMA`/计算核、`Memory Arbitration/Crossbar`、`Shared Memory Banks` 与 `GNIC2TEX x4` / `TEX2(T)GNIC` 接口。 |
| **FIG. 21B** | `images/US20230289189A1/32_244_189_1290_2012_0.jpg` | 逆时针 90° | **必看拓扑详图**：`GXBAR` 内部双 $6 \times 6$ 开关平面（`GX0`, `GX1`）连接 `IG0..2` 与奇偶出口 `EG0..5`（18 个 SM）的逐端口连线（注：原稿 Markdown 中曾被 OCR 误标为 21C，原图左下角实印 `FIG. 21B`）。 |
| **FIG. 21C** | `images/US20230289189A1/33_230_519_1259_1196_-1.jpg` | 正向 | 同 TPC 双 SM 共用前端 `SM -> TPCARB -> uTLB -> GPCARB-IG` 并在 `GPCARB-IG` 分叉至 `GXBAR` 与 `MXBAR`。 |
| **FIG. 21D** | `images/US20230289189A1/34_227_421_1231_1325_-1.jpg` | 正向 | 跨 SM 请求走 `VC-B`、响应走 `VC-RESP` 的协议死锁避免闭环路由。 |
| **FIG. 22** | `images/US20230289189A1/35_313_231_1033_1967_0.jpg` | 逆时针 90° | **必看微架构图**：`SM_m` 与 `SM_n` 内部的 `Count check`、`VC0/VC1/RD Credit check`、`SHM Arbitration + XBAR` 与 `WR ACK Coalesce` 全细节。 |
| **FIGS. 23A & 23B** | `images/US20230289189A1/36_523_291_950_1738_0.jpg`<br>`images/US20230289189A1/37_426_491_992_1173_0.jpg` | 正向 | DSMEM 跨核请求、执行与响应/合并 ACK 返回的 `6002 ~ 6028` 完整步骤流程图。 |

#### （B）`US 12,020,035 B2`（Programmatically Controlled Data Multicasting）关键附图索引

| 专利图号 | 相对图片文件路径 | 原图版式 | 核心微架构内容与看点 |
| :--- | :--- | :--- | :--- |
| **FIGS. 1A, 1C, 1D, 1E** | `images/US12020035/2_220_86_1230_1948_-1.jpg`<br>`images/US12020035/3_394_369_691_728_-1.jpg`<br>`images/US12020035/4_216_117_1310_2052_-1.jpg`<br>`images/US12020035/5_580_855_416_629_-1.jpg` | 正向 | 深度学习分块并行、强扩展例示、小 Tile 导致的 `267%`（`128 B/clk/SM`）L2 带宽增长以及 GEMM 矩阵乘冗余读取示意。 |
| **FIG. 2A** | `images/US12020035/6_391_442_840_1575_-1.jpg` | 正向 | **必看多播总览图**：`GPC 202`（`SM 204/206`）、`REQ XBAR 208`、`LRC 212`（含追踪表 `222`）、`L2Slice 220`、`RESP XBAR 210` 与 ACK 回传所经的 `GXBAR 209`。 |
| **FIG. 2B** | `images/US12020035/7_481_694_642_1065_-1.jpg` | 正向 | `LRC 212` 内部三模块（`L2 Req Generator 238`、`Tracking Circuitry and Metadata Storage 222`、`Mcast Rsp Generator 240`）。 |
| **FIGS. 3 & 4** | `images/US12020035/8_562_379_572_1694_-1.jpg`<br>`images/US12020035/9_532_715_601_1010_-1.jpg` | 正向 | 包含多个 `Cluster (CGA)` 的网格与同一 CGA 内各 `CTA SMEM` 互访概念图。 |
| **FIG. 5** | `images/US12020035/10_450_358_732_1732_-1.jpg` | 正向 | 印制内容与专利一 `FIG. 18` 相同，为 `SWin64 4 GiB` DSMEM 地址映射图（同样存在末项标为 `CTAID = 256` 而非零基 `255` 的一位偏差；注意该专利说明书第 8 栏文字描述的是线性内存槽分配电路，与出版图面存在错位）。 |
| **FIG. 6** | `images/US12020035/11_274_239_1223_1954_0.jpg` | 逆时针 90° | **必看全芯片图**：在双 `uGPU` 架构的 `XBAR` 与每组叠放 `FBP (L2 Cache)` 图标之间嵌入叠放 `LRC` 椭圆图标的顶层芯片图。 |
| **FIG. 7** | `images/US12020035/12_222_254_1315_1921_0.jpg` | 逆时针 90° | **必看多播通路详图**：展示 `LRC 704` 包头多目标扩展、主副响应开关 `706` 奇偶多点投递选择以及 `GPC 708` 内 3 个 `CPC 710` 的 `GPCARB-EG0/EG1` 连接。 |
| **FIG. 8** | `images/US12020035/13_470_599_684_1249_-1.jpg` | 正向 | `MXBAR 706` 经总线 `802` 物理多点投递至 3 个 `GXC_CPC 806` 做位掩码过滤再入 `GNIC 808`（第一级分离点）。 |
| **FIG. 9A** | `images/US12020035/14_313_514_1051_1409_-1.jpg` | 正向 | `MXBAR MULTI-DROP SWITCH 900` 内部全有或全无信用器（`904`）与 `nslip/wfa` 调度器（`906`）。 |
| **FIG. 9B** | `images/US12020035/15_284_495_1106_1449_-1.jpg` | 正向 | **必看交换机微架构图**：`GPCARB MULTI-CAST SWITCH 920` 内部优先多播信用器（`934`）、`Prefill (1:M FPLRU)` + `Frontfill/Backfill (N:M NSLIP WFA)` 调度器（`926`）与 `starvation breaking mechanism`（第二级分离点）。 |
| **FIGS. 10, 11A, 11B, 12** | `images/US12020035/16_294_373_1169_1611_0.jpg`<br>`images/US12020035/17_273_320_1234_1714_0.jpg`<br>`images/US12020035/18_286_498_1189_1336_0.jpg`<br>`images/US12020035/19_328_403_1130_1536_0.jpg` | 正向 | 通用 `PPU 1000`、`GPC 1050`（展示与 SM 耦合的 **`TMAU 112`**）、内存分区 `1080` 及 `SM 1140` 内部结构。 |
