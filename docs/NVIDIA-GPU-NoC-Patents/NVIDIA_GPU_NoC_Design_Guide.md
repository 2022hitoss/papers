# 英伟达 GPU 片上网络（NoC）演进深度解析指南：从统一交叉开关与虚拟通道（2009–2010）、HSHUB/FBHUB 与拆分双开关伙伴 L2 一致性（2018–2021）、分布式共享内存与可编程多播（2022–2024）到多 Dielet 三类交叉开关协同（2024–2026）

> **基于英伟达跨越十七年（2009–2026）的七份核心架构专利原稿与附图的系统级导读**
> - **早期奠基专利一（合并/统一交叉开关）**：`US 9,098,383 B1` — *Consolidated Crossbar That Supports a Multitude of Traffic Types*（临时申请号 `61/245,177`，提交日 `2009-09-23`；正式申请号 `12/792,684`，申请日 `2010-06-02`，授权日 `2015-08-04`）
> - **早期奠基专利二（虚拟通道与无死锁异构流控）**：`US 8,539,130 B2` — *Virtual Channels for Effective Packet Transfer*（临时申请号 `61/245,627`，提交日 `2009-09-24`；正式申请号 `12/873,057`，申请日 `2010-08-31`，授权日 `2013-09-17`）
> - **中生代演进专利三（`HSHUB / FBHUB` 双枢纽、跨卡高速压缩互连、双列访问计数与分区内 `L2 Xbar`）**：`US 10,430,915 B2` — *Multi-GPU Frame Rendering*（部分继续申请［CIP］母案号 `15/857,330`，提交日 `2017-12-28`；正式申请号 `15/879,377`，申请日 `2018-01-24`，公开号 `US 2019/0206018 A1` / 公开日 `2019-07-04`，授权日 `2019-10-01`）
> - **中生代演进专利四（拆分双交叉开关、伙伴 L2 缓存集与片上一致性直连）**：`US 10,915,445 B2` — *Coherent Caching of Data for High Bandwidth Scaling*（正式申请号 `16/134,379`，申请日 `2018-09-18`，公开号 `US 2020/0089611 A1` / 公开日 `2020-03-19`，授权日 `2021-02-09`）
> - **近期演进专利五（DSMEM 与 SM-to-SM 横向网络）**：`US 2023/0289189 A1` — *Distributed Shared Memory*（申请号 `17/691,690`，申请日 `2022-03-10`，公开日 `2023-09-14`）
> - **近期演进专利六（可编程多播与 L2-to-SM 纵向响应网络）**：`US 12,020,035 B2` — *Programmatically Controlled Data Multicasting Across Multiple Compute Engines*（申请号 `17/691,288`，申请日 `2022-03-10`，授权日 `2024-06-25`）
> - **最新一代演进专利七（多 Dielet GPU 封装、`MXBAR / HXBAR / CXBAR` 三类交叉开关协同与硬件辅助跨片页迁移）**：`US 12,645,596 B2` — *Hardware Assisted Page Migration in a Multi-Dielet Processing System*（正式申请号 `18/607,525`，申请日 `2024-03-17`，公开号 `US 2025/0291730 A1` / 公开日 `2025-09-18`，授权日 `2026-06-02`；说明书开篇 `col. 1 ll. 5-13` 关联同日共同未决临时申请 `63/566,359` *Synchronizing Memory Management Units in Multi-Dielet Processor Architectures*）

---

## 第 1 章：全景导读与 NoC 基础速通

如果你熟悉计算机组成原理（比如知道 CPU/GPU 有计算核心、寄存器、缓存 Cache 和主存 DRAM），却从未系统学过 **片上网络（Network-on-Chip, 简称 NoC）**，那么这七份跨越十七年（2009–2026）的英伟达核心架构专利，正是看懂 GPU 内部“交通大动脉”如何从无到有、从单体干道发展出高低速双枢纽与双区伙伴 L2 一致性互连、进化为单芯片百核纵横立体双网、最终迈向多裸片粒（Multi-Dielet）三类交叉开关协同的最佳一手教材。

在进入微架构细节之前，本章先帮你回答三个最根本的问题：**这七份专利按时间线构成了怎样的四代演进脉络？为什么 GPU 必须精心设计并持续重构片上网络？阅读专利前需要掌握哪些 NoC 基本词汇？**

---

### 1.1 七份核心专利的跨时代定位与四阶段时间演进路线图

把这七份专利按申请与授权年代排开，你会发现它们严丝合缝地串联起了英伟达 GPU 片上网络跨越十七年的 **“四代演进四部曲”**——从 **“第一阶段：早期统一干道与虚拟通道隔离（2009–2010）”**，经由承上启下的 **“第二阶段：中生代 `HSHUB/FBHUB` 高速互连枢纽与拆分双开关伙伴 L2 一致性直连（2018–2021）”**，迈入 **“第三阶段：近期双 uGPU 架构下的横向局域直连与纵向可编程多播（2022–2024）”**，直至面向超越摩尔定律持续性能扩展的 **“第四阶段：最新一代多 Dielet GPU 封装与 `MXBAR / HXBAR / CXBAR` 三类交叉开关协同（2024–2026）”**：

#### 第一阶段：早期奠基（2009–2010）——终结分散专用总线，确立统一交叉开关与虚拟通道

翻开前两份早期专利的扉页，它们的临时专利申请仅相隔 **1 天**（`2009-09-23` 与 `2009-09-24`），共享多位核心发明人（David B. Glasco、Dane T. Mrazek、Yin Fung (David) Tang），且完全基于同一套早期并行处理单元（`PPU 202`、`GPC 208`、`SPM 310`、`Partition Unit 215`、`Unified Crossbar 404`）基准架构（注：两份早期专利正文中未做申请号显式交叉引用，但在 `US9098383B1 col. 5 ll. 57-59` 与 `US8539130 col. 5 ll. 58-60` 中均已明确提及交叉开关单元可使用虚拟通道隔离流量流，可见二者属于**同期互补的姊妹篇设计**，而非先后串行补救）：

1. **`US 9,098,383 B1`（Consolidated Crossbar 专利）——把各走各路的“专用通道”合并为双通道多切片统一交叉开关**：
   - 在更早期的 GPU 中，纹理单元、光栅化单元等硬件模块各自通过独立的 **专用通道（Dedicated Channels）** 连接内存控制器；每条通道都必须按该模块的**峰值带宽**配置，一旦某模块空闲就会造成严重的带宽浪费与芯片面积膨胀（`US9098383B1 col. 1 ll. 15-40`）。
   - 该专利提出用一套多切片（如 4 Slices）的 **统一交叉开关（`Unified Crossbar 404`）** 集中承载各 `GPC 208` 与内存分区 `Partition Unit 215` 之间的多种流量，并将链路拆分为传输大负载的 **高带宽数据通路（Data Path）** 与传输控制命令/小负载的 **窄带宽命令通路（Command Path）**，辅以 **写配对逻辑（`Write-Pairing Logic 512 / 612`）** 力求使分离缓冲后的写命令与关联写数据在预设周期窗口内配对发送（`US9098383B1 Abstract, col. 11 l. 14 – col. 14 l. 51`）。
2. **`US 8,539,130 B2`（Virtual Channels 专利）——在共享物理交叉开关上划出“专用虚拟车道”，缓解队头阻塞与特定死锁依赖**：
   - 把高吞吐的 `GPC 208` 流量与对延迟敏感的外设流量（`Peripheral Units 403`：含经 PCIe 相连的 `CPU 102`、显示输出、高清视频解码、DMA 等）全部汇聚到同一套 `Unified Crossbar 404` 后，如果按传统单一串行队列传输，高优先级/固定延迟请求会被前面因 `L2` 缓存未命中或内存资源受限而停顿的慢包堵住（队头阻塞），甚至在外部通信路径 `113`（如 PCIe）上因 CPU 写请求被停顿的读请求阻塞而在特定循环依赖条件下引发**通信路径死锁**（`US8539130 col. 1 ll. 20-40, col. 12 ll. 35-41`）。
   - 该专利在统一交叉开关及其网络接口中引入 **多虚拟通道（Virtual Channels, VCs）** 缓冲与双级仲裁机制，按“源客户端类型 + 请求/数据类型”划分出 **外设非阻塞、外设阻塞、等时（Isochronous）、GPC 阻塞、GPC 非阻塞** 五类虚拟通道，既消除了 CPU 写请求被停顿读请求拖住的阻塞依赖，又让高 L2 命中率的关键流水线控制请求与低延迟外设流量能够“超车”绕过拥塞的批量访存流（`US8539130 Abstract, col. 12 l. 17 – col. 14 l. 56`）。

#### 第二阶段：中生代演进（2018–2021）——确立 `HSHUB / FBHUB` 双枢纽与跨卡压缩/访问计数，拆分双交叉开关与伙伴 L2 一致性直连

随着 GPU 迈入高速片间互连（`NVLink`）、高带宽堆叠显存（`HBM2`）与初代 `Tensor Core` 时代，架构师同时遭遇了**片间/主从低速 PCIe 互连墙**与**片内单体全局交叉开关拥塞/物理版图死结**。同在 2018 年提交、且共享核心发明人（Wishwesh Anil Gandhi）的两份中生代专利，分别从 **“片上高低速双枢纽（`HSHUB / FBHUB`）与跨卡互连微架构”** 和 **“片内拆分双交叉开关与伙伴 L2 一致性直连”** 两个维度完成了关键破局：

3. **`US 10,430,915 B2`（Multi-GPU Frame Rendering 专利）——把早期笼统的“外设接口”正式分化为 `FBHUB + HSHUB` 双枢纽，打通跨卡压缩直传、对等缓存合并与双列硬件访问计数**：
   - 该专利清晰展示了中生代片上互连枢纽的串联与分流拓扑：**`Hub Client(s) 162 ↔ FBHUB 163（对接 PCIe 系统接口 161）↔ HSHUB 142（对接 NVLink 高速数据链路 150）↔ 至少一张交叉开关 XBAR 165（FIG. 1F 示意为单框）↔ GPC(s) 166 / L2 Caches 167`**，并在内存分区 `Memory Partition 280` 内部展示了介于 `ROP 350`（`CROP 352 / ZROP 354`）与 `L2 360` 之间的分区内 **`L2 Xbar 365`**（`US10430915 FIGS. 1F, 3B, col. 10 ll. 10-44, col. 17 ll. 10-56`）。
   - 为压榨跨卡 `NVLink` 有效带宽并隐藏远端访存延迟，该专利一方面允许源 GPU 跳过本地解压、将显存压缩数据直接以压缩格式经 `HSHUB 142(0) -> High-Speed Data Link 150` 发往目标 GPU，由目标 **`HSHUB 142(1)` 内嵌的硬件解压单元 `Decompress 144`** 在芯片入口处在线解压后送入 `XBAR 146(1)`，同时支持远端 **`Peer Aperture`** 的本地 L2 缓存、回写合并（Write-back coalescing）与对等原子操作（Peer Atomics）；另一方面在 `FBHUB 163` 与 `HSHUB 142` 旁挂载对途经两枢纽的访存具备可见性的 **`Access Counter Subsystem 170`**，通过“可在遇到新 `Pass ID` 时复位的阶段计数器 **`171(0..C)`** + 不随新 `Pass ID` 复位、持续监测并识别跨卡迁移候选热页的伴随计数器 **`172(0..C)`**”双列配对，经环形缓冲区 **`Circular Buffer 174`** 排队并向 `DRAMs 168` 及/或驱动传送超阈值通知，辅助驱动调度异步预拷贝或评估页面搬迁（`FIGS. 1E-1G, col. 9 l. 36 – col. 12 l. 39`）。
4. **`US 10,915,445 B2`（Coherent Caching of Data for High Bandwidth Scaling 专利）——把单体互连拆分为双分区交叉开关，用跨区伙伴 L2 专用直连兼顾本地高带宽与伙伴缓存一致性**：
   - 该专利将子系统 `100` 划分为两个（或多个）各自拥有局部交叉开关（`Crossbar Network 112-1` 与 `112-2`）的处理器分区（`Processor 105-1` 与 `105-2`），顶层与底部分别配置高速互连枢纽 **`HSHUB`**（实施例中为 `NVLink`）和面向 `PCIe` 及视频解码等低带宽外设 IP 单点接入的 **`FBHUB`**（`US10915445 col. 2 l. 44 – col. 3 l. 6, FIG. 1A`）。
   - 更关键的是，它将不同分区内的分布式二级缓存（`Cache 115-1 / 115-2`，即内存分区单元 `380` 内的 `L2 Cache 460`）配对组织为 **伙伴缓存集（Partner Cache Set）**，在伙伴缓存之间架设不占用共享交叉开关的片上点对点 **专用连接（`Dedicated Connection 135`）**，并在 `Cache State 125` 中定义 **`POC`（Point of Coherence，一致性锚点）** 与 **`LCN`（Locally Cached Node，本地缓存节点）** 一致性协议：允许一侧分区将对侧远端内存（`Remote Memory`）的热点数据通过 `Dedicated Connection 135` 直接缓存进本区伙伴 L2 的 `LCN` 缓存行中，既让本区计算核心无需绕行 `HSHUB` 与对侧交叉开关即可低延迟读写全芯片内存，又维护了伙伴缓存集内同一内存位置的数据副本缓存一致性（注：专利聚焦单地址 `POC/LCN` 与归属内存的一致性，未在此定义跨多地址访存序的完整 GPU 内存一致性模型，`US10915445 Abstract, col. 3 l. 30 – col. 6 l. 47, FIGS. 1B-2B, 4B`）。

#### 第三阶段：近期演进（2022–2024）——在双 uGPU 分区骨架之上，开辟横向 DSMEM 与纵向可编程多播

到了 2022 年，单芯片计算核心数量从早期的 16 核量级增长至 128 核乃至更多（`US20230289189A1 [0020]`），新一代 Tensor Core 更让单核数学吞吐呈指数级跃升。此时，在与中生代“双分区主交叉开关（`uGPU0 / uGPU1` + `XBAR`）+ 顶层 `HUB` + 高分片 `L2/HBM`”宏观格局功能呼应的基础上，由同一申请人（NVIDIA Corporation）在 **同一天（2022 年 3 月 10 日）** 提交、共享多位核心发明人（Ronny Krashinsky、Jack Choquette、Apoorv Parle、Prakash Bangalore Prabhakar 等）且彼此显式交叉引用的两份现代姊妹篇专利（`US12020035 col. 1 ll. 19-20` 引用 `17/691,690`；`US20230289189A1 [0005]` 引用 `17/691,288`），共同构建在全新的软硬件协同执行模型——**协作组阵列（Cooperative Group Array, CGA）** 之上，在纵向主交叉开关（`MXBAR`）之外，进一步向计算簇内部与缓存响应链路纵深攻克了 **“横向协同”** 与 **“纵向分发”** 两大新瓶颈：

5. **`US 2023/0289189 A1`（Distributed Shared Memory，简称 DSMEM 专利）——打通“横向”SM-to-SM 低延迟直连网络**：
   - 在早期与中生代通用计算编程模型中，每个流式多处理器（早期专利称 `SPM 310`，中生代与近期专利称 `SM`）内部的共享内存（`SMEM`）始终是严格私有的“孤岛”（`US9098383B1 col. 10 ll. 46-49`；`US10915445 col. 14 ll. 22-24`；`US20230289189A1 [0031]-[0032]`）。运行在不同 SM 上的计算线程块（CTA）要想交换中间数据，必须通过全局内存层级（如共享 `L2 Cache`）中转。
   - 该专利在每个图形/通用处理簇（`GPC`）内部引入了专用的 **SM-to-SM 交叉开关网络（`GXBAR`）**，将同一 `GPC` 内一个或多个 SM 上的本地共享内存分配拼接为逻辑上可互相直访的 **分布式共享内存（`DSMEM`）**，支持跨 SM 的直接读（Read）、写（Write）、原子操作（Atomic）与归约（Reduction），且不占用访问 `L2 Cache` 的全局 `MXBAR` 主干带宽（`US20230289189A1 Abstract, [0077]-[0080], [0298]-[0300]`）。
6. **`US 12,020,035 B2`（Programmatically Controlled Data Multicasting，简称 Multicast 专利）——重塑“纵向”L2-to-SM 高效多播网络**：
   - 在矩阵乘法（GEMM）或卷积等核心算子中，多个相邻 SM 往往需要从 `L2 Cache` 读取完全相同的一份输入权重或激活值。在各 SM 独立发起单播读取的传统基线下，同一份数据会在 `L2` 和片上主交叉开关（`MXBAR`）上被重复搬运多次。
   - 该专利在示例实施例中基于 `CGA` 与 `DSMEM` 机制，允许由一个“领头线程（Leader Thread）”代表多个 SM 上的“跟随线程（Follower Threads）”发起可编程多播加载请求：每个公共数据分片在对应 `L2 Slice` 处**仅读取一次**，经由新增的 **L2 请求合并器（`LRC`）** 封装多播元数据后，在返回方向的公共片上网络路径中以单份数据包传输，仅在路由路径分叉的 **“分离点（Points of Separation）”** 才按需复制并写入多个目标 SM 的 `DSMEM`（`US12020035 Abstract, col. 4 l. 38 – col. 6 l. 27`）。

#### 第四阶段：最新一代演进（2024–2026）——迈向多 Dielet 先进封装，展示 `MXBAR ↔ HXBAR ↔ HSHUB` 数据面与 `CXBAR` 片间协同机制

在半导体行业采用多芯片模块（MCM）集成多个易制造的基础 GPU 模块（GPM / Dielets）以实现超越摩尔定律的持续性能扩展背景下（`US12645596B2 col. 3 ll. 39-57`；背景补充：行业工程上亦受单颗巨型裸片光刻掩膜面积极限 Reticle Limit 与良率成本驱动），2024 年 3 月提交、2026 年 6 月授权的最新专利在本组七篇文献中进一步展示了英伟达 **多裸片粒（Multi-Dielet）GPU** 的片上/片间三类交叉开关互连架构——同时也为理解第三阶段顶层图中“高速 `HUB` 如何与各区 `MXBAR` 衔接”提供了极具价值的跨代功能对照：

7. **`US 12,645,596 B2`（Hardware Assisted Page Migration in a Multi-Dielet Processing System 专利）——2.5D/3.5D 多 Dielet 统一 GPU、`MXBAR / HXBAR / CXBAR` 三类交叉开关协同与防竞态跨片硬件辅助迁页**：
   - **多 Dielet 物理分片与单一逻辑处理器封装**：通过 `2.5D` 或 `3.5D` 中介层（`Interposer`）与高带宽芯片间互连（`C2C HBI / CTCHBI`，以及 `FIG. 6A` 图面底部次级裸片间的 `CTC-X`），将多颗处理器裸片粒集成为**向软件应用程序呈现为单一单体的统一高性能处理系统（Single monolithic integrated unitary high performance processing system）**的 GPU——其中 **`FIG. 6` 双 Dielet 实施例**可采用两颗结构相同的裸片粒（`100(0)`、`100(1)`）并选择性停用某类 `HSHUB`；而 **`FIG. 6A` 四 Dielet 实施例**则明确说明四颗裸片粒不必完全相同（该例中上方两颗主裸片 `Primary 102a/102b [D0/D2]` 结构相同、下方两颗次裸片 `Secondary 102c/102d [D1/D3]` 结构相同，但上下两组结构不同，且 `D2` 顶部标有 `(floorswept)`）（`US12645596B2 FIGS. 3A-4B, 6, 6A, col. 3 l. 58 – col. 6 l. 18, Claim 10`）。
   - **跨 Dielet 数据访问路线 `MXBAR ↔ HXBAR ↔ HSHUB` 与片间 `CXBAR` 协同架构（`FIG. 6`）**：在外部访存功能路径上，每个 Dielet 的计算簇 `GPC 104` 经内存交叉开关 **`MXBAR 106`（`Memory Crossbar`）** 与枢纽交叉开关 **`HXBAR 108`（`Hub Crossbar`）** 通信，对接专职 NVLink 端口的 **`HSHUBNVL 120`** 与专职 C2C 端口的 **`HSHUBC2C 122`**，并通过跨 `C2C HBI` 的片间路由使任一 Dielet 上的任意引擎都能访问全封装任一 Dielet 的高速 I/O 端口；同时架构中还设置了额外的片间交叉开关 **`CXBAR 112`**，承载跨 `C2C HBI` 的 **`FBHUB 114`（如计数器清零 `CLEAR`）** 与 **`MMU 110`（如上下文绑定 `BIND`、访存请求/响应、TLB 失效、ATS 等）** 片间消息（`col. 5 l. 51 – col. 8 l. 4`）！
   - **面向多 Dielet 与 MIG 虚拟化的分布式 `Access Counter 118` 进化**：对比 2018 年 `US10430915` 的单芯片双列 `Access Counter Subsystem 170`，每颗 Dielet 各自在 `HSHUBNVL / HSHUBC2C` 下挂载独立的 **`Access Counter 118`**，内部维护以绝对 `VEID` 为索引的 **`LUT`（`VEID → IBP`）** 并在通知中报告 `MIG` 相对 `VEID`、`IBP` 与 `aperture`（`FIG. 8` 实施例中展示了主裸片 `Pri-Dielet 100(0)` 的 `D0-MMU` 执行 `Fetch PDB / Assign PDBID`），采用**先更新非发起侧远端 Dielet 的 `Access Counter LUT`、收到确认后再更新发起侧本地 `FBHUB / Access Counter LUT` 的防竞态 `Bind / Ack` 顺序**，并支持按写各片 `Trigger Register`（清除该片全部计数器）或三模式 `HOST method`（全局广播清零，或依据 `notify_tag` 所编码 `dielet_id` 定向本地/定向远端清零特定计数器）协同管理（`FIGS. 7-9, col. 8 l. 24 – col. 12 l. 26`）。

下面的时间线与主题演进路线图直观梳理了这 17 年间七份专利的四阶段技术脉络与功能承接关系：

```mermaid
flowchart TD
    subgraph Era0["2009 年以前：分散专用通道阶段 (Related Art)"]
        E0["纹理 / 光栅化等单元各建独立专用通道直连内存控制器 —— 按峰值带宽配置，空闲浪费大、走线面积开销高"]
    end

    subgraph Era1["第一阶段：早期奠基 (2009–2010) —— 物理通路合并 + 逻辑虚拟通道隔离"]
        P1["专利一 US 9,098,383 B1: 合并/统一交叉开关 (Unified Crossbar 404)<br/>多切片共享带宽 + 命令(窄)/数据(宽)双通路分离 + 写配对逻辑 (Write-Pairing)"]
        P2["专利二 US 8,539,130 B2: 虚拟通道流控 (Virtual Channels)<br/>5 类 VC (外设非阻塞/阻塞、等时、GPC 阻塞/非阻塞) 缓解队头阻塞、消除特定 PCIe 阻塞死锁依赖"]
        P1 <-->|"同期姊妹篇互补设计：物理带宽共享 + 缓冲队列逻辑分道"| P2
    end

    subgraph EraMid["第二阶段：中生代演进 (2018–2021) —— HSHUB/FBHUB 双枢纽 + 拆分双交叉开关与伙伴 L2 直连"]
        P2_1["专利三 US 10,430,915 B2: FBHUB 163 (PCIe) + HSHUB 142 (NVLink + 远端硬件解压 Decompress 144)<br/>Peer Aperture 回写合并 + 双列 Access Counter 170 (171/172 + 通知缓冲 174) + 分区内 L2 Xbar 365"]
        P2_5["专利四 US 10,915,445 B2: 双分区 Crossbar (112-1 / 112-2) + 伙伴 L2 (115-1 / 115-2)<br/>片上点对点 Dedicated Connection 135 + POC/LCN 动态角色切换一致性"]
        P2_1 -->|"同代互补 (共享发明人): 双枢纽/跨卡互连体系 + 片内双分区伙伴 L2 水平扩展"| P2_5
    end

    subgraph Bottleneck["迈向百核与高算力时代进一步凸显的三大深水区瓶颈 (16 -> 128+ SM)"]
        B1["瓶颈 1: 端口双向持续扩展下单级扁平全连接 Crossbar 交叉点呈 O(N*M) 二次方膨胀，需双 uGPU + CPC 多级分层"]
        B2["瓶颈 2: GEMM 每 64~256 周期高频跨核同步与 Split-K 归约，即使本区 L2 命中仍嫌绕道延迟高且抢主存缓存带宽"]
        B3["瓶颈 3: 强扩展小 Tile (如 64x64) 下多 SM 独立单播重复拉取相同权重/激活，L2->SM 带宽需求激增至 267%"]
    end

    subgraph Era3["第三阶段：近期演进 (2022–2024) —— 双 uGPU 之上软硬协同 CGA + 纵横双网分层架构"]
        CGA["共同基石：CGA (协作组阵列) 硬件域亲和调度 —— 全局访存主干由双 uGPU 分级 MXBAR 承担"]
        P3["专利五 US 2023/0289189 A1: 横向 GPC 局域网 GXBAR + 分布式共享内存 DSMEM<br/>双 6x6 平面跨 SM 直访读写/原子/归约，请求 VC-B 与响应 VC-RESP 协议解耦闭环"]
        P4["专利六 US 12,020,035 B2: 纵向可编程多播 (LRC + 两级分离点复制)<br/>LRC 状态卸载单次读 L2 + MXBAR 奇偶多点投递 + GPCARB-EG 预填充多播分发入各核 DSMEM"]
        CGA --> P3
        CGA --> P4
        P3 <-->|"DSMEM 提供跨核目标存储空间，GXBAR 承载远端多播 ACK 回传"| P4
    end

    subgraph Era4["第四阶段：最新一代演进 (2024–2026) —— 多 Dielet 先进封装与三类 XBAR 协同"]
        P5["专利七 US 12,645,596 B2: 2.5D/3.5D 多 Dielet (2/4-Dielet 单一逻辑 GPU, CTCHBI / CTC-X)<br/>外部访存功能面 MXBAR 106 <-> HXBAR 108 <-> HSHUBNVL 120 / HSHUBC2C 122<br/>片间协同路径 FBHUB 114 (CLEAR) & MMU 110 (BIND) <-> CXBAR 112 + MIG 感知 Access Counter 118"]
    end

    E0 --> P1
    P2 -->|"NVLink/HBM 带宽飙升突破 PCIe 与单体 Crossbar 双重瓶颈"| P2_1
    P2_5 -->|"双分区 XBAR + HUB 宏观格局功能呼应，单核 Tensor 吞吐继续狂飙"| B1
    P2_5 --> B2
    P2_5 --> B3
    B1 --> CGA
    B2 --> CGA
    B3 --> CGA
    P3 -->|"面向超越摩尔定律扩展，向跨 Dielet 统一逻辑处理器演进"| P5
    P4 -->|"进一步展示多 Dielet 下 HUB <-> HXBAR <-> MXBAR 与 CXBAR 协同"| P5
```

> [!NOTE] 背景补充（非专利原文表述：与英伟达公开架构代际的功能呼应及全文三类信息区分约定）
> 专利文献通常采用芯片研发微架构内部命名，且同一份专利往往兼容多代基准框图（例如 `US10430915` 的背景通用框图 `FIGS. 2-4` 沿用了 192 Cores/SM、`64 KB` Shared/L1 与 `GDDR5` 的早期基准图，同时在核心发明图 `FIGS. 1E-1G` 中披露了 `NVLink`、`HSHUB/FBHUB` 与 `Access Counter`；`US20230289189A1 [0021], [0023]` 则引用了 2017 年 Volta `GV100` 的 SM 结构与 Ampere 的 `MIG / μGPU` 分区），因此**不能将专利中的某一实施例框图与某款商业量产芯片的实际电路简单画等号**。结合提交年份与公开技术白皮书，读者可做如下**功能层面的坐标参照**：
> - **2009–2010 年提交的两份早期专利（`US9098383B1` & `US8539130`）** 处于英伟达迈向 **Fermi（GF100，2010 年发布）** 统一计算架构的时期——公开的 Fermi 架构白皮书同样强调了可读可写共享 `L2 Cache`、统一虚拟寻址空间以及连接多个 `GPC` 与内存分区的片上交叉开关互连；
> - **2018 年提交的两份中生代专利（`US10430915` & `US10915445`）** 处于 **Pascal/Volta（GV100，2017 年发布）向 Ampere（GA100，2020 年发布）演进的关键过渡期**——`US10430915` 所披露的 `HSHUB / FBHUB` 双枢纽、跨 `NVLink` 显存压缩直传与远端硬件解压（`Decompress 144`）、`Peer Aperture` 本地缓存及双列硬件访问计数器（`Access Counter Subsystem 170`），与 Volta 开始引入的硬件 UVM Access Counters 及 NVLink 对等缓存高度呼应；而 `US10915445` 进一步在正文实施例中描述 `HBM2`、6 链路双向 `300 GB/s` `NVLink 310`（注：`FIG. 5B` 图面每颗 PPU 绘出 5 个接口，`col. 18 ll. 47-53`）、初代 $4 \times 4 \times 4$ `Tensor Core` 与 `128 KB` 统一 `Shared Memory/L1`，其核心发明——**拆分左右双分区交叉开关并通过片上专用直连 `Dedicated Connection 135` 构建一致性伙伴 L2 缓存**——在功能架构上恰与公开的 **Ampere `GA100` 双分区 L2 Cache（Split L2 Partitions）直连架构** 及后续双 `uGPU` 顶层分区理念高度契合；
> - **2022 年提交的两份近期专利（`US20230289189A1` & `US12020035`）** 所披露的核心新机制，在功能概念上可与 2022 年发布的 **Hopper（H100 / GH100）** 架构白皮书做如下对照：
>   - 专利中的 **`GPC_CGA`（GPC 级协作组阵列，隶属广义 `CGA` 层级）** 在硬件域亲和与编程语义上最接近 CUDA 公开的 **Thread Block Cluster（线程块簇）**；
>   - 专利中的 **DSMEM（Distributed Shared Memory）** 与 **SM2SM Network（`GXBAR`）** 功能上对应 Hopper 的 **Distributed Shared Memory** 与 **SM-to-SM Network**；
>   - 专利中的 **`UTMALDG...MULTICAST` 指令** 与 **`TMAU`** 功能上对应 Hopper 的 **Tensor Memory Accelerator (TMA) L2 Multicast（张量内存加速器多播加载）**；
> - **2024 年提交、2026 年授权的最新专利（`US12645596B2`）** 则将视野推向了 **Blackwell（B200 / GB200，2024 年发布）及后续多裸片粒（Multi-Dielet / 2.5D-3.5D Interposer）先进封装时代**：通过高带宽芯片间接口（`C2C HBI`）将两颗乃至四颗裸片粒无缝桥接为对软件透明的单一统一逻辑 GPU，并在片上通过 **`MXBAR ↔ HXBAR ↔ HSHUBNVL / HSHUBC2C`** 与跨片控制网 **`CXBAR`** 实现跨 Dielet 的无感高速 I/O 共享、MMU 协同绑定与硬件辅助热页自动迁移。
>
> **全文严谨性阅读约定（三类信息严格区分）**：专利文献大量使用 *in one embodiment / may / for example* 描述可选实施例而非唯一量产形态。为兼顾学术严谨性与小白可读性，本文严格区分以下三类信息：
> 1. **专利明确披露的实施例机制与参数**：严格标注专利号、段落号/栏行号与图号，保留原文适用条件与边界，不将可选实施例绝对化为唯一硬件实现；
> 2. **基于专利原图或跨专利上下文的合理推导**：显式注明推导依据，凡专利原文未公开的底层编码公式、缓冲深度、哈希函数、电路细节或**原文未展开的内部缩写首字母（如 `CXBAR` 的 `C`、`GFID`、`CTC-X` 等）**，一律据实标注“原文未披露/未展开”，绝不臆测拼凑；
> 3. **通用背景知识与教学走查假设**：凡涉及通用 NoC/HPC 概念均以 `背景补充` 标明，第 11 章走查中为便于追踪而补足的参数均显式标为“教学场景假设”。

---

### 1.2 为什么 GPU 极度依赖片上网络（NoC）并持续重构？

对于刚接触芯片互连的读者来说，最容易产生的疑问是：*“芯片内部不就是连几根金属线吗？为什么要大费周章在芯片里造一个‘网络（Network-on-Chip）’，而且每隔几年就要大改一次架构？”*

把七份专利的 `BACKGROUND` 章节串联起来，我们能清晰看到前后四代架构师依次面对的物理硬约束：

#### （1）第一幕（2009–2010）：为什么要把分散直连线合并成“带虚拟通道的统一片上网络”？

在早期 GPU 中，片上包含纹理单元（Texture Units）、光栅操作单元（ROP）、流式多处理器以及外部主机/显示接口等众多异构模块。当时最直接的做法是在各模块与内存控制器之间拉设独立的 **专用通道（Dedicated Channels）**（`US9098383B1 col. 1 ll. 20-29`），但这很快撞上了两堵墙：
- **峰值配置导致的带宽闲置浪费与面积爆炸**：每条专用通道都必须按对应模块的**峰值带宽需求**设计；然而在实际运行中，往往只有某一条通道处于活跃状态，其余专用通道处于空闲状态，既白白浪费了可用带宽，又占用了庞大的裸片布线面积（Die-space），推高了制造成本（`US9098383B1 col. 1 ll. 30-37`）。
- **物理合并后新生的串行阻塞与死锁难题**：当架构师把所有模块合并到同一套共享交叉开关后，如果所有数据包都按先来后到的串行方式排队传输，一旦排在前面的某个数据包因内存资源受限或缓存未命中而停顿（Stall），后面高优先级的控制包或要求**固定延迟（Fixed latency）**的显示等时数据就会被一并卡死，甚至引发跨总线协议死锁（`US8539130 col. 1 ll. 22-40`）。

这正是第一阶段两份早期专利联手奠定的 GPU NoC 第一块基石：**用“多切片统一交叉开关”实现物理带宽池化共享，再用“多虚拟通道（VC）”在共享链路上重建逻辑隔离与无死锁优先级快车道。**

#### （2）第二幕（2018–2021）：当 NVLink 与 HBM 带宽成倍扩张，为什么要分化出 `HSHUB / FBHUB` 双枢纽、拆分双交叉开关并引入“伙伴 L2 一致性直连”？

随着 GPU 进入高速片间互连（`NVLink`）、高带宽堆叠显存（`HBM2`）与数十个 SM 时代，第一阶段“单一外设接口 + 全芯片共用一张单体交叉开关 + 每个 L2 切片只管自家直连显存分片”的模式在**片外与片内**同时撞墙（`US10430915 col. 1 ll. 24-39, col. 10 l. 15 – col. 11 l. 4`；`US10915445 col. 1 ll. 15-35`）：
- **片外互连分化与跨卡远端访存延迟墙**：专利将高速链路与传统 PCIe 等标准互连进行对比——后者带宽受限，且通常不同时支持对等内存窗口（Aperture）与对等原子操作（Peer Atomics）的组合能力（`US10430915 col. 10 l. 65 – col. 11 l. 3`），多 GPU 协同或 CPU-GPU 共享数据时极易遭遇带宽瓶颈与高昂的远端访问延迟；这促使片上互连枢纽分化出面向 `PCIe` 与低速 IP 的 **`FBHUB`** 和面向 `NVLink` 高速链路的 **`HSHUB`**，并在 `HSHUB` 内直接集成跨卡压缩数据硬件解压（`Decompress 144`）、对等窗口（`Peer Aperture`）本地 L2 缓存合并以及实时侦听跨芯片远端流量的硬件访问计数器（`Access Counter Subsystem 170`）。
- **片内传统分布式 L2 的“单分片缓存锁定”、全局开关拥塞与物理版图（Floorplan）死结**：在芯片内部，传统上只有直接耦合某块本地内存分片的那个缓存分片才有资格缓存该分片中的数据，全芯片所有计算单元访问该分片时都必须穿过单体共享交叉开关挤向该缓存分片，不仅拥塞直接锁死了计算单元扩展上限，而且为了缩短高频交叉开关走线长度，所有 L2 分片都被迫紧贴交叉开关集中排布，严重束缚了大型裸片与外围多堆栈 HBM 的物理版图自由度（`US10915445 col. 1 ll. 19-33`）。

这推动了第二阶段两份中生代专利的双重跃迁：**对外通过 `FBHUB + HSHUB` 双枢纽配合硬件解压与双列访问计数打通高速多卡/异构内存协同；对内把单芯片拆分为拥有独立局部交叉开关（`112-1 / 112-2`）的双处理器分区（`105-1 / 105-2`），用跨区伙伴 L2 间的片上点对点专用连接（`Dedicated Connection 135`）与轻量级 `POC/LCN` 一致性协议，既卸除了共享交叉开关与 `HSHUB` 的跨区拥塞，又彻底松绑了 L2 缓存的物理版图布局！**

#### （3）第三幕（2022–2024）：弱扩展（Weak Scaling）vs. 强扩展（Strong Scaling）

既然已经有了“双枢纽 + 双分区交叉开关 + 伙伴 L2 一致性缓存”，为什么短短数年后在百核时代又不够用了？第三阶段近期两份专利在 `BACKGROUND` 章节用详实的数据给出了答案：核心矛盾在于 **“强扩展（Strong Scaling）”需求下的算力与带宽剪刀差**，以及 **片上全局连线的二次方成本墙**。

在深度学习（DL）与高性能计算（HPC）中，神经网络由一长串存在先后依赖的计算层（Layers）组成。每一层通过将输入激活（Input Activations）与权重矩阵（Weights）相乘得到输出激活（Output Activations），而输出激活会被切分成一个个小块——称为 **Tile（瓦片/分块）**，每个 Tile 分配给 1 个 SM 并行计算（`US12020035 col. 1 ll. 53-62, FIG. 1A`；`US20230289189A1 [0014], FIG. 1A`）。

![US12020035 FIG. 1A: 深度学习计算层在 GPU 上的分块（Tile）并行映射](images/US12020035/2_220_86_1230_1948_-1.jpg)

*图解（`US12020035 FIG. 1A`）：上方为串行依赖的深度学习网络层（`DL`）；下方放大展示了单个计算层（`1 layer`）在 `GPU` 上的执行方式——`Input Activations` 与 `Weights` 运算生成 `Output Activations` 网格，其中粗黑框标出的单个网格单元即为一个 `Tile: work for 1 SM`（单个 SM 负责的工作分块）。*

当新一代 GPU 拥有更多 SM 时，并行扩展有两种经典思路（此处注意区分通用 HPC 标准定义与专利中的示例化表述）：
- **弱扩展（Weak Scaling，`FIG. 1B`）**：在通用 HPC 标准定义中，弱扩展是指随处理器数量增加，保持**每个处理器的工作量近似恒定**（总问题规模随处理器数量同步扩大）。而在两份近期专利的引言例示中（`US20230289189A1 [0016]-[0017]`；`US12020035 col. 2 ll. 14-26`），作者用更宽泛的工程类比将其描绘为“让每个并行处理器承担更多工作 / 增大每个核心运行的激活 Tile（例如通过增大 Batch Size 创造更多固有并行度）”。在许多现实场景（如固定问题规模的深度学习训练或低延迟推理）中，总问题规模无法靠盲目增大 Batch Size 来扩展。
- **强扩展（Strong Scaling，`FIG. 1C`）**：固定单个应用的总问题规模不变，通过投入更多并行处理器来缩短求解时间（`US20230289189A1 [0017]-[0018]`）。注意：在通用场景下，固定总规模并增加 SM 数量既可能表现为“每个 SM 分到的 Tile 个数减少”，也可能表现为“为了铺满更多 SM 而将单个 Tile 尺寸切得更小”；专利 `US12020035 col. 3 ll. 35-45` 重点聚焦的正是后一种严苛情形——**为了在拥有更多 SM 的新一代 GPU 上实现强扩展，设计者倾向于采用更小的 Tile 尺寸**。

![US12020035 FIG. 1C: 强扩展（Strong Scaling）保持总工作量不变、增加并行处理器数量](images/US12020035/3_394_369_691_728_-1.jpg)

*图解（`US12020035 FIG. 1C`，对应 `US20230289189A1 FIG. 1C`）：在强扩展模式下，`Output Activations` 的总规模固定不变，而并行参与计算的处理器数量增加（注：该表示增加处理器的右下角省略号可见于 `US20230289189A1 FIG. 1C` `images/US20230289189A1/2_409_365_747_742_-1.jpg`，在 `US12020035 FIG. 1C` 裁剪图中未完整显示）。当同一层计算被切分给越来越多 SM 时，为了维持高并行占用率，单个 Tile 的尺寸往往被迫缩小（`US12020035 col. 3 ll. 35-45`）。*

#### （4）算力指数级狂飙 vs. 小 Tile 引发的 L2 带宽爆炸

几代 GPU 演进下来，单芯片上的 SM 数量从早期的 16 个（每个 SM 占芯片很大面积）激增到 128 个甚至更多，单个 SM 面积已不足整颗 GPU 的 `1%`（`US20230289189A1 [0020], [0107], FIGS. 2A-2B`），同时 Tensor Core 让每个 SM 的数学计算吞吐量呈指数级飙升。

![US20230289189A1 FIG. 6: 三代 GPU 的单 SM 算力增长与所需输入数据带宽对比](images/US20230289189A1/10_357_189_1101_2028_0.jpg)

*图解（`US20230289189A1 FIG. 6`）：左侧 `Math bandwidth (MACs/clock/SM)` 纵轴刻度横跨 `64` 至 `32768`，展示了 `Gen. 1`、`Gen. 2`（含稠密 dense / 稀疏 sparse）到 `Gen. 3` 在不同数据类型（`TF32`、`FP16`、`BF16`、`INT8`、`INT4`、`BIN`）下的单 SM 每周期乘加吞吐（图中实际柱值范围从 `Gen. 1 FP16` / `Gen. 2 dense TF32` 的 `512` 直至 **`Gen. 3 dense BIN` 的 `32768`**；若固定看同一精度如 **`FP16`**，则从 `Gen. 1` 的 `512` 增长至 `Gen. 2` 稠密 `1024` / 稀疏 `2048`，再到 `Gen. 3` 稠密 `2048` / 稀疏 `4096`）。右侧 `Required data bandwidth (A+B operands, B/clock/SM)` 展示了为支撑这些算力所需的每周期每 SM 输入带宽：在**稠密（dense）**模式下从 `Gen. 1` 的 `2 KB` 翻倍至 `Gen. 2` 的 `4 KB`（`2x`），再翻倍至 `Gen. 3` 的 `8 KB`（再次 `2x`）；在**稀疏（sparse）**模式下，`TF32/FP16/BF16/INT8/INT4` 更是从 `Gen. 2 sparse` 的 `6 KB` 跃升至 `Gen. 3 sparse` 的 **`12 KB`**（`BIN` 仅绘出稠密柱，右侧最高为 `8 KB`，无 `12 KB` 稀疏柱，`[0034]`）。*

更致命的是，在强扩展（Strong Scaling）下，当更多 SM 切分同一个矩阵时，每个 SM 算的 **Tile 尺寸被迫缩小**，导致数据复用率下降、对 `L2 Cache -> SM` 的带宽需求急剧膨胀（`US12020035 col. 3 ll. 40-67, FIG. 1D`）：

![US12020035 FIG. 1D: 强扩展下 Tile 尺寸缩小引发的 L2 到 SM 带宽需求激增](images/US12020035/4_216_117_1310_2052_-1.jpg)

*图解（`US12020035 FIG. 1D`）：从左到右三列代表单芯片上 `SM` 和 `L2 slices` 数量不断增加的三款 GPU；从上到下四行代表单个 SM 处理的 Tile 尺寸从 `256×128` 逐步缩小到 `128×128`、`128×64` 直至 `64×64`。可以看到，在右侧更大规模的 GPU 上，当 Tile 从 `256×128` 缩小到 `64×64` 时，每个 SM 每周期所需的 L2 带宽从 `48 B/clk/SM (100%)` 暴涨至 **`128 B/clk/SM (267%)`**！*

为什么传统架构下小 Tile 会浪费这么多带宽？专利 `US12020035 FIG. 1E` 给出了一个极其直观的矩阵乘法（GEMM）例子：

![US12020035 FIG. 1E: 矩阵乘法（GEMM）中的冗余数据读取示意](images/US12020035/5_580_855_416_629_-1.jpg)

*图解（`US12020035 FIG. 1E`，注：原图左侧列向量 `[A1, A2, A3, A4]^T` 在 PDF 分栏提取时位于图左文本表，上方行向量为 `[B1, B2, B3, B4]`）：计算 $4\times 1$ 向量 $A$ 与 $1\times 4$ 向量 $B$ 的外积生成 $4\times 4$ 结果矩阵时，第一行的 4 个输出单元（`A1*B1`、`A1*B2`、`A1*B3`、`A1*B4`）全都依赖同一个输入元素 `A1`；第一列的 4 个输出单元（`A1*B1`、`A2*B1`、`A3*B1`、`A4*B1`）全都依赖同一个输入元素 `B1`。在旧架构中，负责不同输出 Tile 的多个 SM 会各自独立去 `L2 Cache` 重复拉取 `A1` 和 `B1`，白白浪费了 L2 访存带宽、片上网络带宽和功耗（`US12020035 col. 4 ll. 9-36`）。*

#### （5）为什么不能简单地“把早期统一交叉开关无限做宽”？

面对带宽渴求，最朴素的想法是把早期连接所有核心与所有 L2 分片的统一交叉开关（Crossbar）一路做宽。但近期两份专利明确指出了物理实现上的“硬墙”：
- **二次方膨胀的交叉开关成本（Quadratic Escalation）**：对具有 $N$ 个输入端口和 $M$ 个输出端口、允许任意全连接的单级扁平交叉开关（Flat Crossbar），内部交叉点规模为 $O(N \times M)$；当越来越多的 SM 端口与越来越多的 L2 Slice 端口按比例双向扩展时，交叉开关矩阵成本呈 **二次方（$O(N^2)$）恶化**，同时还需要成倍增加 RAM Bank 数量（`US12020035 col. 3 ll. 46-58`；`US20230289189A1 [0107]`；实际布线面积、时序与动态功耗还受端口聚合度、物理布局、总线位宽及信号翻转率共同影响）。
- **面积与功耗墙**：在先进工艺下，增加长距离跨芯片金属连线（Wires）和更大缓存会消耗高昂的芯片面积与翻转功耗（`US20230289189A1 [0036], [0306]`）。

#### （6）第四幕（2024–2026）：面向多芯片模块（MCM）持续扩展，多 Dielet 封装如何做到“物理分片、逻辑合一”？

即便在单芯片内做到了“双 `uGPU` + 横向 `GXBAR` + 纵向 `LRC` 多播”的深度优化，到了 2024 年前后，为了实现超越摩尔定律的持续性能扩展（`US12645596B2 col. 3 ll. 39-57`；背景补充：行业工程上亦为了突破单块巨型硅片的光刻掩膜曝光面积天花板 Reticle Limit 与大芯片良率瓶颈），把一颗超大 GPU 拆分为多个更易制造的基础 GPU 模块并封装在同一 `2.5D / 3.5D` 中介层上成为重要演进方向。这种由 2 颗或 4 颗 **裸片粒（Dielets）** 组成的架构立刻给片上/片间网络提出了两类核心挑战：
- **异构外部接口的全封装透明共享难题**：为了节省冗余硬件与引脚开销，多颗 Dielet 在封装内常采用非对称接口分工（例如 `FIG. 6` 双片实施例中两颗同构 Dielet 选择性停用部分枢纽，使一颗激活 `NVLink` 端口、另一颗激活连接主机 CPU 的 `C2C` 端口；又如 `FIG. 6A` 四片实施例中上方两颗同型主裸片与下方两颗同型次裸片结构不同，且 `D2` 顶部带有 `floorswept` 裁剪标注）。如果软件还像对待传统多卡系统那样手动区分哪颗 Dielet 连哪条外部链路，单一逻辑 GPU 编程模型就会碎片化！因此架构在 `MXBAR` 与外部 `HSHUB` 之间设置枢纽交叉开关 **`HXBAR`** 并经 `C2C HBI` 支持跨片路由，使任一 Dielet 的引擎都能访问全封装任一 Dielet 的激活高速端口（`col. 5 l. 51 – col. 6 l. 18`）。
- **分布式独立访问计数与跨片上下文绑定/清零的防竞态协同难题**：多颗 Dielet 要向软件呈现为单一统一处理器，各 Dielet 独立运行的 `Access Counter 118`、`MMU 110` 与 `FBHUB 114` 必须协同同步虚拟引擎页表绑定（`BIND`）与计数器清零（`CLEAR`）操作；为此架构引入额外的片间交叉开关 **`CXBAR 112`** 承载跨 `C2C HBI` 的 `MMU` 与 `FBHUB` 片间消息，并将跨片绑定设计为**先更新非发起侧远端 Dielet 的 `Access Counter LUT`、收到确认后再更新发起侧本地 `FBHUB / LUT` 的防竞态序列**，防止跨片远端流量在未同步映射下漏计或错计（`col. 7 l. 50 – col. 11 l. 14`）！

因此，GPU 架构师必须像规划从单座城市成长为跨江多核心超级都市圈的立体交通网一样，分四步持续演进 **片上网络（NoC）**：**第一阶段先把分散小路合并为带虚拟车道的多切片主干高速（`Unified Crossbar 404` + `VCs`）；第二阶段在出城方向分化出快慢双枢纽（`HSHUB + FBHUB`，配在线解压与热页流量探头 `Access Counter`），在城内将单体全局干道拆分为左右双区高速（`Crossbar 112-1 / 112-2`）并修建伙伴仓储一致性货运专线（`Dedicated Connection 135` + `POC/LCN`）；第三阶段在双 `uGPU` 纵向分级主干高速（`MXBAR`）旁新建社区内部专用低延迟立交桥（`GXBAR / DSMEM`），并在主干高速上引入拼车合并枢纽与分级出口复制（`LRC` + Multidrop `MXBAR` + `GPCARB` Multicast）；第四阶段突破单城地域极限，用跨江高带宽桥梁（`C2C HBI`）、外环枢纽立交（`HXBAR`）与跨城政务控制专网（`CXBAR`）将多座卫星城（Multi-Dielets）无缝缝合为一座对居民完全透明的超级大都会！**

---

### 1.3 NoC 小白核心概念速通

> [!NOTE] 背景补充（通用 NoC 基础概念解释，帮助零基础读者无障碍贯通阅读四代七篇专利微架构）
> 片上网络（NoC）的本质是：**放弃在芯片内拉设杂乱的点对点直连长线，改用“数据包（Packet）+ 缓冲队列（Buffer）+ 仲裁/交换机（Arbiter/Switch）+ 链路（Link）”的方式在片上模块间传输数据。** 阅读这七份英伟达专利，你只需要掌握以下 12 个核心概念：
>
> 1. **交叉开关（Crossbar / XBAR）与多切片（Multi-Slice）**：
>    一种经典的交换矩阵。假设有 $N$ 个输入端口和 $M$ 个输出端口，只要不同输入请求的目标输出端口互不冲突，Crossbar 就能在同一周期内同时建立多条并行通路。为了提高总带宽，工程上常把一个大交叉开关横向复制为多个并行工作的 **切片（Slices）**；但全连接 Crossbar 的内部交叉点复杂度为 $O(N \times M)$，因此百核级大型芯片必须进一步采用 **多级/分层（Hierarchical）** Crossbar。
> 2. **命令/数据分离（Command / Data Separation）与写配对（Write-Pairing）**：
>    在访存网络中，“读请求”或“控制通知”只需要传几个字节的地址与命令（窄报文），而“写数据”或“读返回数据”则需要传几十上百字节的数据负载（宽报文）。将链路拆分为**窄命令通路**和**宽数据通路**并独立仲裁，能大幅减少总线空置浪费；但对于一笔同时包含“写命令包”和“写数据包”的写操作，硬件可通过 **写配对逻辑** 力求使两者在相近的时钟周期窗口内配对发出，有助于避免先到的半截事务长时间占用目标端的重组缓冲槽位。
> 3. **队头阻塞（Head-of-Line Blocking, 简称 HOL 阻塞）与等时/服务质量流量（Isochronous / QoS Traffic）**：
>    在单一先进先出（FIFO）队列中，如果排在队头的第一个数据包因为下游资源忙而卡住，哪怕排在它后面的第二个数据包要去往完全空闲的目标端口或具有极高紧急度，也只能跟着一起干等——这就是 **队头阻塞**。在 GPU 中，像显示器扫描输出这类 **等时流量（Isochronous data）** 需要满足固定延迟上限，否则会直接导致显示扫描输出缓冲区欠载（Scanout FIFO underflow）并引发像素断流或黑屏闪烁等显示异常，因此不能被普通的批量计算访存流长期卡在队后。
> 4. **虚拟通道（Virtual Channel, 简称 VC）与死锁避免（Deadlock Avoidance）**：
>    同一根物理连线上，在输入/输出端划分出多个逻辑上独立的缓冲队列（例如在早期专利中按源客户端与请求优先级划分为 5 类流量分类 VC，在近期专利中针对跨核请求-响应协议解耦划分为 `VC0/VC_REQ` 请求通道与 `VC1/VC_RESP` 响应通道）。
>    *为什么要分 VC？* 一方面是为了缓解队头阻塞（让快包从独立缓冲“超车”慢包）；另一方面是为了消除特定循环等待导致的 **死锁**！例如：在外部通信链路（如 PCIe）上若主机写请求与可能长期停顿的读请求混用同一阻塞队列，写请求被读请求拖住后可能在特定跨总线依赖下引发通信路径死锁；而在对称跨 SM 互访中，若 SM A 给 SM B 发请求、SM B 同时给 SM A 发请求，一旦请求和响应混用同一队列且两边都被新请求塞满，双方都在等对方回响应才能腾出位置，就会发生典型的请求-响应 **协议死锁（Protocol Deadlock）**！把可能停顿的请求放到阻塞通道（`VC-BLOCKING`），把需要优先推进的写或响应/确认放到缓冲独立的非阻塞通道（`NON-BLOCKING / VC-RESP`），使关键包不会被未决请求堵死，就能在配合终端消费前进性与无死锁交换拓扑的前提下，有效消除该类循环依赖死锁。（注：“Non-blocking”指不被阻塞通道上的停顿流量卡住，报文发射前仍需正常参与物理链路仲裁并检查本虚拟通道自身的接收缓冲容量/信用及目的端接收能力。）
> 5. **单播（Unicast）、广播（Broadcast）与多播（Multicast）**：
>    - **单播（1 对 1）**：1 个源发给 1 个目的节点。如果要给 $K$ 个节点发同样的数据，单播必须发 $K$ 份独立数据包，占用 $K$ 倍干道带宽。
>    - **广播（1 对全体）**：发给网络上的所有节点，无需区分谁需要。
>    - **多播（1 对指定子集 $K$）**：数据包在公共主干链路上只走 **1 份**，到达分叉路口（近期专利称为 *Point of Separation*）时才按需复制给目标集合中的节点。
> 6. **多点投递总线（Multidrop）**：
>    硬件实现多播的一种物理连线技巧：一根输出总线同时挂载多个接收站（类似一趟公交车沿途经过多个站点）。所有挂载站点都能看到线上的数据包，每个站点通过比对包头里的 **目标位掩码（Bitmask）** 决定“留下处理”还是“直接丢弃（Drop）”。
> 7. **信用流控（Credit-based Flow Control）**：
>    发送端怎么知道下游接收端的虚拟通道缓冲队列还有没有空位？在 NoC 中，下游队列每腾出缓冲空间，就给上游发回“信用（Credit）”；以**每包消耗 1 个 Credit 的教学简化模型**为例（实际硬件可按微片 Flit、数据包 Packet 或特定缓冲槽位粒度记账），上游维护一个信用计数器（Creditor），每发 1 个包扣减 1 个 Credit，当 Credit 为 0 时暂停发送（Stall）。这样既不会因为下游队列溢出而丢包，又无需每次发包前做慢速往返握手。
> 8. **仲裁与帧填充（Arbitration: Prefill / Frontfill / Backfill）**：
>    当多个输入缓冲队列同时想走同一个交换机切片时，由 **仲裁器（Arbiter / Dispatcher）** 按优先级、流量类型与目标就绪度决定本周期谁获得授权（Grant）。在同时存在多播包和单播包的现代交换机中，若采用“多播包必须等所有目标输出端口同时有 Credit 才能整体出发”的流控策略，仲裁器可在 **预填充阶段（Prefill）** 优先安排多播包占好相应输出端口，然后在 **前向/后向补空阶段（Frontfill / Backfill）** 用单播包把剩余空闲的输出端口填补利用起来，从而兼顾多播吞吐率与交换矩阵资源利用率。
> 9. **高低速外设枢纽分离（`HSHUB / FBHUB`）、跨卡压缩直传与硬件访问计数器（Access Counter）**：
>    现代 GPU 对外既有中低带宽的 `PCIe` 主机总线与片内低速引擎，又有数百 GB/s 的 `NVLink` / `C2C` 超高速链路。工程上将低速外设与 `PCIe` 收口至 **`FBHUB`**，将超高速链路收口至 **`HSHUB`**；在跨卡传数据时，源卡可直接发送压缩格式的显存数据以节省链路带宽，由目标卡 `HSHUB` 内置的硬件解压器在线还原为未压缩数据；同时在 `HSHUB / FBHUB` 旁挂载 **硬件访问计数器（Access Counter）** 实时统计远端内存页被访问的频次，一旦达到阈值就通知驱动程序，辅助驱动调度后台异步预拷贝或结合启发式策略评估热页迁移（Page Migration）。
> 10. **拆分交叉开关与伙伴缓存专用直连（Split Crossbar & Partner Cache Dedicated Connection）**：
>     当计算核心与缓存分片数量继续增长，把所有端口挂在同一张单体交叉开关上面临拥塞与物理布局瓶颈。工程上可将芯片拆为两个各自拥有局部交叉开关的分区，并将左区的一个 L2 缓存分片与右区的一个 L2 缓存分片配对为“伙伴缓存集（Partner Cache Set）”，在两个伙伴缓存之间拉设不经过交叉开关的点对点 **专用直连通路（Dedicated Connection）**——这样左区核心想读右区内存的数据时，只需走左区交叉开关到左区伙伴 L2，由左区伙伴 L2 走专用直连向右侧伙伴 L2 拉取并在左区本地缓存下来，省去了横跨顶层互连和右区交叉开关的绕行拥塞。
> 11. **片上缓存一致性与一致性锚点（Cache Coherence: `POC` vs. `LCN`）**：
>     一旦同一份内存地址的数据允许在左右两个分区的伙伴 L2 缓存里同时存有副本，若某一边改写了数据而另一边仍读到旧数据就会出错——维护同一内存位置的多副本数据最新且一致的硬件规则就叫 **缓存一致性协议**。在中生代专利中，直接连着该数据所属物理内存分片的缓存行被指定为唯一的 **一致性锚点（`POC`, Point of Coherence）**，而远端伙伴缓存中镜像缓存的副本则被标记为 **本地缓存节点（`LCN`, Locally Cached Node）**：远端写 `LCN` 时通过专用直连同步写穿透到 `POC`，归属侧写 `POC` 时通过专用直连发失效命令作废远端 `LCN`，以精简的硬件状态维护伙伴缓存集内相同内存位置的数据副本一致性。
> 12. **多裸片粒（Multi-Dielet）封装与三类交叉开关协同（`MXBAR / HXBAR / CXBAR`）**：
>     利用 `2.5D / 3.5D` 中介层（Interposer）与高带宽裸片间互连（`C2C HBI`），可将多颗同构或主次分组的处理器裸片粒（Dielets）集成为对软件透明的“单一统一逻辑 GPU”。为让各裸片粒无缝协同，架构中配置了三类交叉开关协同分工：**`MXBAR`（内存交叉开关）** 负责本裸片计算簇的访存交换；**`HXBAR`（枢纽交叉开关）** 衔接 `MXBAR` 与高速 I/O 枢纽（`HSHUBNVL / HSHUBC2C`），支持跨 `C2C HBI` 共享全封装各裸片的高速外部端口；而额外的片间交叉开关 **`CXBAR`** 则跨 `C2C HBI` 承载各裸片 `MMU` 与 `FBHUB` 之间的上下文绑定（`BIND`）、计数器清零（`CLEAR`）及地址转换管理等片间通信。

---

### 1.4 七篇专利核心术语与硬件缩写速查表

由于七篇专利横跨十七年（2009–2026），部分同源硬件模块在不同时期专利中采用了演进命名（如流式多处理器早期写作 `SPM 310`、中生代以后写作 `SM`；内存分区早期写作 `Partition Unit 215`、中生代写作 `Memory Partition 280 / 380`、近期写作 `FBP`；访问计数器在中生代为单芯片 `Access Counter Subsystem 170`，在多 Dielet 时代演进为每片支持 MIG `VEID->IBP` 的 `Access Counter 118`）。建议阅读时随时回查本表（**严守缩写严谨性原则**：凡专利原文给出了正式英文全称的均按原文列出；凡内部硬件缩写在专利原稿中未展开首字母的，均据实标注“原文未展开”，绝不猜写全称）：

| 类别 | 缩写 / 术语 | 英文原称或功能性释义 | 专利中的准确功能定位与跨代功能对照 | 出处标注 |
| :--- | :--- | :--- | :--- | :--- |
| **早期奠基互连与模块**<br>*(2009–2010)* | **SPM (`310`)** | Streaming Multiprocessor | 早期专利对流式多处理器的缩写（即后世通称的 `SM`），内含执行单元 `302`、LSU `303`、统一地址映射单元 `352`、私有共享内存 `306` 与 L1 缓存 `320`。 | `US9098383B1 col. 7 ll. 5-27, FIG. 3C` |
| | **Partition Unit (`215`)** | Partition Unit（内存分区单元） | 耦合于外部 DRAM `220` 的内存接口子单元，内含共享 `L2 Cache 350`、`FB DRAM Interface 355` 与光栅操作单元 `ROP 360`（功能职责上可与近期专利中的 `FBP` 对照）。 | `US9098383B1 col. 5 ll. 30-44, FIG. 3B` |
| | **Peripheral Units (`403`)** | Peripheral Units（外设单元群） | 位于处理簇阵列 `230` 与本地显存 `204` 之外的客户端统称，既包括片外经通信路径 `113`（如 PCIe）相连的 `CPU 102`，也可包括显示、视频处理及 DMA 引擎（在中生代正式分化为 `FBHUB` 与 `HSHUB`）。 | `US8539130 col. 11 ll. 32-45, FIG. 4` |
| | **Unified Crossbar (`404` / `210`)** | Unified / Consolidated Crossbar Unit | 早期全芯片统一交叉开关，替代分散专用通道，连接所有 `GPC 208`、`Peripheral Units 403` 与 `Partition Units 215`（全局访存主干职责可与后世纵向 `MXBAR` 对照）。 | `US9098383B1 FIG. 4` / `US8539130 FIG. 4` |
| | **Crossbar Slice (`602`)** | Unified Crossbar Unit Slice | 统一交叉开关内部的并行交换切片（典型实施例中含 4 个 Slice），每切片包含独立的命令缓冲/仲裁器、数据缓冲/仲裁器与写配对逻辑。 | `US9098383B1 col. 11 ll. 56-60, FIG. 6` |
| | **Network Interface (`402` / `405` / `406`)** | Graphics NI (`402`) / Peripheral Interface (`405`) / Frame Buffer NI (`406`) | 接入统一交叉开关 `404` 的三类边界网络接口：分别负责 `GPC 208` 内部组件、`Peripheral Units 403` 以及 `Partition Unit 215`（`L2 Cache 350`）的报文缓冲、VC 选择与进出仲裁。 | `US9098383B1 col. 11 ll. 34-55` / `US8539130 col. 11 ll. 19-46` |
| | **Command Path / Data Path** | Narrow-bandwidth Command Path (`408`/`412`) / High-bandwidth Data Path (`410`/`414`) | `US9098383B1` 中的双物理/逻辑通路分离：虚线窄通道传命令包或低带宽小包，实线宽通道传高带宽大负载数据包，每周期独立仲裁。 | `US9098383B1 Abstract, col. 11 ll. 24-45, FIG. 4` |
| | **Write-Pairing Logic (`512` / `612`)** | Write-Pairing Logic（写配对逻辑） | 位于网络接口 `402` 与开关切片 `602` 内，维护写命令包与对应写数据包的关联，力求在二者均就绪后于该仲裁阶段的预设周期窗口内配对发送，否则暂停未配对的一方。 | `US9098383B1 col. 13 ll. 1-27, FIGS. 5-7` |
| | **5 Classes of VCs** | Peripheral NB/B, Isochronous, GPC B/NB Virtual Channels | `US8539130` 定义的 5 类流量分类虚拟通道：共享物理链路但使用隔离的缓冲资源 `508`，消除 CPU 写被停顿读阻塞的特定通信路径死锁依赖，并服务等时显示固定延迟与高 L2 命中率请求超车。 | `US8539130 col. 12 l. 20 – col. 13 l. 42, FIG. 5` |
| **中生代双枢纽、跨卡互连与伙伴 L2 一致性**<br>*(2018–2021)* | **HSHUB (`142`) & Decompress (`144`)** | High-Speed Hub（`US10430915` 明确展开为 `high-speed hub`）& Decompression Unit | 位于 `FBHUB 163` 与 `XBAR 165` 之间的高速互连枢纽，对接 `High-Speed Data Link 150`（`NVLink`）；目标卡 `HSHUB 142(1)` 内嵌硬件解压单元 `Decompress 144`，支持跨卡直接传输显存压缩块并在入口在线解压。 | `US10430915 col. 9 l. 36 – col. 10 l. 42, FIGS. 1E-1F` |
| | **FBHUB (`163`) & Hub Client(s) (`162`)** | Frame Buffer Hub（`US10430915` 明确展开为 `frame buffer hub`）& Hub Clients | 对接 `System Interface 161`（`PCIe`）及主机 `CPUs 178`，向上汇聚图元分发器（`PD`）、视频解码等无需高带宽的片内客户端 IP（`Hub Client(s) 162`），向下经 `HSHUB` 接入 `XBAR`。 | `US10430915 col. 10 ll. 15-55, FIG. 1F` / `US10915445 col. 2 ll. 56-62` |
| | **Peer Aperture** | Peer Memory Aperture（对等内存窗口） | 经 `High-Speed Data Link 150`（NVLink）暴露的对等 GPU 显存窗口：不同于通常不同时支持对等窗口与对等原子操作组合的传统 PCIe 配置，支持在本地 `L2 Caches 167` 中缓存远端窗口、在一实施例中启用回写策略（Write-back）将多个小请求合并为大块跨卡传输，并支持对等原子操作（Peer Atomics）。 | `US10430915 col. 10 l. 62 – col. 11 l. 3, col. 25 l. 61 – col. 26 l. 2` |
| | **Access Counter Subsystem (`170`)** | Access Counter Subsystem（配对计数器 `171(0..C)`/`172(0..C)`，配合 `Circular Buffer 174`） | 对途经至少 `FBHUB 163` 与 `HSHUB 142` 的访存具备可见性（支持 VA/PA、Pass ID、Context/Sub-Context 及任意位宽［如 64-bit］Channel Mask 过滤）：`171` 可在收到新 Pass ID 时复位以识别单 Pass 预加载页，`172` 不随新 Pass ID 复位以持续识别跨卡迁移候选热页；超阈值通知由 `Circular Buffer 174`（含条目 `175` 与控制电路 `176`）排队并传送至 `DRAMs 168` 及/或驱动。 | `US10430915 col. 10 ll. 15-20, col. 11 l. 4 – col. 12 l. 12, FIG. 1F` |
| | **L2 Xbar (`365`)** | L2 Crossbar（内存分区内二级缓存交叉开关） | 位于 `Memory Partition 280` 内部、串联在 `ROP 350`（含 `CROP 352` / `ZROP 354`）与 `L2 360` 之间的分区级局部交叉开关。 | `US10430915 col. 17 ll. 30-55, FIG. 3B` |
| | **Processor (`105-1` / `105-2`) & Crossbar (`112-1` / `112-2`)** | Split Processor Partitions & Intra-Processor Crossbar Networks | 子系统 `100`（单裸片或单封装内）拆分为两个处理器分区，各分区内 `Processing Units 110` 通过各自独立的局部 `Crossbar Network 112` 访问本区分布式 `Cache 115`（功能上开近期双 `uGPU` 分区 `XBAR` 先河）。 | `US10915445 col. 2 ll. 44-65, FIG. 1A` |
| | **Partner Cache Set (`115-1` / `115-2` / `L2 460`)** | Split / Partner L2 Cache Set（伙伴二级缓存集） | 将不同分区内的分布式缓存（在 GPU 实施例中即为 `Memory Partition Unit 380` 内的 `L2 Cache 460`）配对为伙伴集，内含 `Cache Line Storage 118`、`Cache State 125` 与 `Cache Interface 130`，打破“仅直连缓存可缓存对应内存分片”的传统限制。 | `US10915445 col. 2 ll. 20-36, col. 14 ll. 27-33, FIGS. 1B, 4B` |
| | **Dedicated Connection (`135`)** | Dedicated Connection / Dedicated Partner Transfer Network | 直接耦合伙伴缓存集中各 `Cache Interface 130`（`L2 Cache 460`）的片上专用连接（实施例中为点对点连接），在伙伴缓存间直接传输数据与一致性命令，分流 `Crossbar 112` 与 `HSHUB` 拥塞并松绑缓存物理版图约束。 | `US10915445 col. 2 ll. 28-43, col. 3 ll. 1-4, FIGS. 1B, 4B` |
| | **POC** | Point of Coherence（一致性锚点） | 缓存行角色之一：必须位于直接耦合至该数据所属 `Local Memory Slice 120`（或被指定为该 `Memory Aperture` 归属 `Home Memory`）的缓存中；每块内存数据至多 1 个 `POC`，始终与本地内存一致，状态为 `{allocated, POC, shared / not shared}`。 | `US10915445 col. 3 l. 39 – col. 4 l. 26` |
| | **LCN** | Locally Cached Node（本地缓存节点，原文写作 *locally cached node*） | 缓存行角色之一：位于伙伴缓存集中未直接耦合该数据所属内存分片（对该地址属 `Remote Memory`）的伙伴缓存内，与对应伙伴 `POC` 缓存行保持一致，状态为 `{allocated, LCN, shared}`，使本区核心无需跨 `HSHUB` 与对侧 `Crossbar` 即可本地命中。 | `US10915445 col. 3 l. 40 – col. 4 l. 28` |
| | **Cache State (`125`)** | Cache State Storage（缓存行状态存储） | 存储每条缓存行是否为 `allocated/unallocated`、`POC/LCN` 及 `shared/not shared (invalid)`（并可记录共享 `LCN` 计数；在一实施例中含追踪共享 `LCN` 的 $n$ 路组相联缓冲器，超阈值时按 `LRU` 失效 `LCN`）。 | `US10915445 col. 3 ll. 39-64, col. 6 ll. 23-46, FIG. 1B` |
| **软件与线程层级**<br>*(贯通四代)* | **CTA** | Cooperative Thread Array | 协作线程阵列（即 CUDA 线程块 Thread Block），同一 CTA 的所有线程被共同分配在同一个 `SPM/SM` 上并发驻留执行（由 Warp 调度器交错调度各线程束；中生代已引入软件级 Cooperative Groups API）。 | `US9098383B1 col. 7 ll. 45-55` / `US10915445 col. 15 ll. 12-40` / `US20230289189A1 [0098]` |
| | **CGA** | Cooperative Group Array | 近期新增硬件亲和层级（位于 Grid 与 CTA 之间），由一组 CTA 组成，硬件保证同一 CGA 的所有 CTA 在指定的同一硬件域（如同一 `GPC`）内并发驻留运行（保证共同取得前向进展，但不要求同周期瞬间启动或退出，详见 §7.5）。 | `US20230289189A1 [0110]-[0113], [0235]` |
| | **GPC_CGA** | GPC-level CGA | 硬件域指定为单个 `GPC` 的 CGA；其所有 CTA 并发驻留在同一 `GPC` 内的**一个或多个 SM** 上（`LOAD_BALANCING` 模式下可共驻同一 SM，`MULTI_CAST` 模式下每 SM 至多 1 个同 CGA 的 CTA），支持 `DSMEM` 与硬件屏障。 | `US20230289189A1 [0133], [0147], [0194]-[0195]` |
| **近期计算与分区层级**<br>*(2022–2024)* | **PPU / GPU** | Parallel Processing Unit / GPU | 并行处理单元 / 图形处理器芯片整体（四代专利通用的顶层处理器代称；在第四阶段多 Dielet 架构中，多颗物理裸片粒向软件呈现为单一逻辑 GPU）。 | `US9098383B1 FIG. 2` / `US12020035 col. 15 ll. 10-24` / `US12645596B2 Claim 10` |
| | **μGPU (uGPU)** | Micro-GPU | 微 GPU 分区（如 `uGPU0`、`uGPU1`），将现代大型 GPU 的计算资源（GPCs）与存储资源（L2/FBPs）划分为子分区，支撑 MIG（多实例 GPU）及互连层级划分（与中生代 `Processor 105-1/105-2` 双分区在顶层分区思路上功能呼应）。 | `US20230289189A1 [0023], [0137]` |
| | **GPC** | Graphics / General Processing Cluster | 图形/通用处理簇（七篇专利中对 GPC 全称混用 Graphics 与 General，指同一顶层计算簇层级）；近期架构中还包含 `CPC`/`TPC`/`SM` 及内部 `GXBAR` 网络。 | `US9098383B1 col. 4 l. 60` / `US10915445 FIG. 4A` / `US20230289189A1 [0022]` |
| | **CPC** | Compute Processing Cluster | 计算处理簇，是近期 `GPC` 物理设计中共同优化的一组 `TPC` 的集合（典型实施例中 1 个 GPC 含 3 个 CPC，每个 CPC 含 6 个 SM），共享 `GPCMMU` 与 `GPCARB`。 | `US12020035 col. 13 ll. 26-28` / `US20230289189A1 [0299]` |
| | **TPC** | Texture Processing Cluster | 纹理处理簇（近期典型实施例中每个 TPC 包含 2 个 SM 并共享 1 个 `TPCARB`）。 | `US20230289189A1 FIG. 3, FIG. 21C` |
| | **SM** | Streaming Multiprocessor | 流式多处理器，包含多种数学核心（INT32/FP32/FP64/Tensor Core）、寄存器堆、LSU、TMA 以及本地 `Shared Memory / L1 Cache`。 | `US20230289189A1 [0021], [0103]` |
| **近期存储与寻址单元**<br>*(2022–2024)* | **SMEM / SHM** | Shared Memory | SM 内部的低延迟片上高速共享内存（早期为单 CTA 私有 `Shared Memory 306`；近期常与 L1 Data Cache 统一配置容量，如 128KB 或 192KB）。 | `US9098383B1 FIG. 3C` / `US20230289189A1 FIG. 2C` |
| | **DSMEM** | Distributed Shared Memory | 分布式共享内存，物理上分散在同 GPC 各 SM 的本地 `SMEM` 中，逻辑上映射到统一通用地址空间窗口（`SWin64`），允许同 CGA 跨 SM 直接读写与原子访问。 | `US20230289189A1 [0077]-[0078], FIG. 18` |
| | **FBP** | Frame Buffer Partition | 帧缓冲分区（承担与早期 `Partition Unit 215` 相近的内存分区职责），包含多个 `L2 Cache` 分片（Slices）与内存控制器（`FB / MC`），向下连接 `HBM` 堆栈。 | `US12020035 FIG. 6, col. 13 ll. 12-14` |
| | **TMA / TMAU** | Tensor Memory Access Unit | 张量内存访问单元，耦合于 SM，支持多维张量异步搬运、写入布局重排（Swizzling，按源张量属性重排数据）、越界填充（Z-filling，以预定值填充越界位置）及可编程多播加载指令（`UTMALDG`）。 | `US12020035 col. 10 ll. 7-25, col. 11 ll. 32-39, FIG. 11A` |
| | **GPCMMU / uTLB** | GPC Memory Management Unit / micro-TLB | 位于 CPC 内（承担与早期 `GPC` 内 `MMU 328` 相近的地址管理职责）：对全局访存执行虚实地址转换；**对 SM-to-SM 流量则在实施例中复用 `uTLB` 执行地址哈希（Address Hash）** 以分散多路径流量、缓解驻留拥塞。 | `US20230289189A1 [0297], [0305]` |
| **近期 NoC 交换与接口模块**<br>*(2022–2024)* | **MXBAR** | Memory Crossbar（2022 专利未展开，2024 专利 `US12645596B2 col. 5 ll. 51-52` 明确展开为 `memory crossbars (MXBARs)`） | 承担与早期 `Unified Crossbar 404` 相近全局访存主干职责的纵向主/内存交叉开关，连接各 `GPC` 与全局 `L2 Cache Slices`（经由 `LRC`），并在多 Dielet 架构中对接 `HXBAR 108`；响应方向具备奇偶多点投递（Multidrop）能力。 | `US20230289189A1 [0297], FIG. 21A` / `US12020035 FIGS. 2A, 7-9A` / `US12645596B2 col. 5 ll. 51-56` |
| | **GXBAR** | GPC 内部交叉开关（原文未展开缩写；含 `GX0`, `GX1`） | **仅位于单个 `GPC` 内部** 的横向分层交叉开关（实施例中由两个 $6 \times 6$ 开关构成逻辑 $12 \times 12$ 连通网络），专供同 GPC 内 SM 之间低延迟直连通信。 | `US20230289189A1 [0298], [0304], FIGS. 21A-21B` |
| | **LRC** | L2 Request Coalescer | **L2 请求合并器**，位于 `XBAR` 与每个 `L2 Slice` 之间：保存多播请求的元数据，向 L2 发不含多目标列表的读请求，待 L2 返回数据后匹配并重新拼装为多播响应包。 | `US12020035 col. 5 l. 28 – col. 6 l. 7, FIG. 2B` |
| | **TPCARB** | TPC Arbiter（TPC 仲裁器） | TPC 级仲裁器，汇聚并仲裁同一 `TPC` 内多个 SM 发出的请求/响应流。 | `US20230289189A1 [0309], FIG. 21C` |
| | **GPCARB-IG / EG** | GPC Arbiter Ingress / Egress | 位于每个 `CPC` 内的入口/出口交换仲裁器：`GPCARB-IG` 是将流量分流至 `GXBAR`（SM2SM）或 `MXBAR`（L2）的**核心分叉点**；`GPCARB-EG` 负责向目标 CPC 内的各 SM 分发响应或执行 1:M 多播复制。 | `US20230289189A1 [0299]-[0309], FIGS. 21A-21D` / `US12020035 FIG. 9B` |
| | **GXC / GXC_CPC** | GPC 侧多点投递过滤接口（原文未展开缩写） | `MXBAR` 多点投递总线进入 `GPC` 后的接口层：每个 `GXC_CPC` 检查多播包中的 `cpc_id_bitmask`，匹配则转发给对应 CPC 的 `GNIC/GPCARB-EG`，否则丢弃。 | `US12020035 col. 13 ll. 37-51, FIG. 8` |
| | **GNIC** | Generic Network Interface Controller | 通用网络接口控制器（承担与早期 `Graphics Network Interface 402` 相近的边界接口职责），连接 SM（`tex2gnic` / `gnic2tex`）、`GPCARB` 与 `GXC` 的网络接口层。 | `US20230289189A1 [0196], FIG. 22` / `US12020035 FIG. 8` |
| **近期调度与同步控制**<br>*(2022–2024)* | **CWD / GPM / MPC** | Compute Work Distributor / GPC 内管理电路块（`GPM`，原文未展开缩写） / M-Pipe Controller | 三级硬件任务调度与生命周期管理链：`CWD`（在功能上对应早期 `Work Distribution Unit 200` 的多级升级）负责全局两遍投机启动与线性内存槽分配；`GPM` 驻留于 GPC 内管理 `gpc_local_cga_id`、活跃 CTA 计数与 CGA 级硬件屏障；`MPC` 驻留于 DPC/SM 侧管理 CTA 启动、退出与 `DSMEM` 冲刷（Flush）。 | `US20230289189A1 [0156], [0206], [0296], FIGS. 13, 15A-15B` |
| | **SYNCS / CGABAR / MEMBAR** | 同步单元（`SYNCS unit`） / CGA Barrier / Memory Barrier | 多层次同步机制：`CGABAR` 用于 CGA 启动与退出门控；`SYNCS` 在“期望字节全部到达 **且** 设定字节数的屏障 `ARRIVE` 全部完成”双条件满足时解除数据等待；双相位 `MEMBAR` / `MEMBAR.ASYNC` 在保证内存序的同时避免冻结整个 SM。 | `US20230289189A1 [0267]-[0288]` / `US12020035 col. 12 l. 30 – col. 13 l. 4` |
| **最新一代多 Dielet 封装与三类交叉开关**<br>*(2024–2026)* | **Dielet / Primary (`102a/b`) & Secondary (`102c/d`)** | Processor Dielet / GPU Module (`GPM 0..3`, `D0..D3`) | 经 `2.5D` 或 `3.5D` 中介层（`Interposer`）互连的多颗处理器裸片粒：`FIG. 6` 双片实施例可采用两颗相同结构的 Dielet 并选择性停用部分 `HSHUB`；`FIG. 6A` 四片实施例中上方两颗 `Primary 102a/b` 结构相同、下方两颗 `Secondary 102c/d` 结构相同但上下两组结构不同（`D2` 顶部带有 `(floorswept)` 标注），对外向软件呈现为单一统一处理器。 | `US12645596B2 col. 3 l. 58 – col. 6 l. 18, FIGS. 3A-4B, 6, 6A, Claim 10` |
| | **HXBAR (`108`)** | Hub Crossbar（枢纽交叉开关） | 位于每颗 Dielet 的 **`MXBAR 106` 与高速互连枢纽（`HSHUBNVL 120` / `HSHUBC2C 122`）之间**，配合 `C2C HBI` 片间路由，使任一 Dielet 上的任意引擎均可访问全封装任一 Dielet 激活的 `NVL` 与 `C2C` 端口。 | `US12645596B2 col. 5 l. 55 – col. 6 l. 13, FIG. 6` |
| | **HSHUBNVL (`120`) / HSHUBC2C (`122`)** | High-Speed Hub for NVLink ports / High-Speed Hub for Chip-to-Chip ports | `HSHUB` 在多 Dielet 时代的专业化分工：`HSHUBNVL 120(0..J)` 连接外部 `NVLINK` 端口，`HSHUBC2C 122(0..K)` 连接 `C2C` 端口（在 `FIG. 6` 双片同构实施例中，单颗 Dielet 可选择性停用其中一类枢纽）。 | `US12645596B2 col. 5 l. 56 – col. 6 l. 6, col. 7 ll. 8-22, FIG. 6` |
| | **CXBAR (`112`)** | Additional Inter-Dielet Crossbar（**注意：原文未展开首字母 `C`，严禁臆测全称**） | 额外的**片间交叉开关（`additional inter-dielet crossbar`）**：经 `C2C HBI` 在不同 Dielet 间传递报文，包括 `FBHUB 114(0) ↔ FBHUB 114(1)` 的计数器清除消息（`CLEAR`）以及 `MMU 110(0) ↔ MMU 110(1)` 的上下文绑定（`BIND`）、访存请求/响应、TLB 失效、ATS 与缺页报告等片间通信。 | `US12645596B2 col. 7 l. 50 – col. 8 l. 4, FIG. 6` |
| | **C2C HBI / CTCHBI & CTC-X** | Chip-to-Chip High Bandwidth Interface（`CTC-X` 仅见于 `FIG. 6A` 图面，正文未出现该词且未展开 `-X`） | 跨封装的高带宽裸片间互连接口：`C2C HBI / CTCHBI` 承载相邻主/次 Dielet 之间的外部访存跨片路由与 `CXBAR` 片间通信；`FIG. 6A` 4-Dielet 图面底部还在次级裸片 `D1` 与 `D3` 之间绘有横向虚线连接的 `CTC-X` 模块。 | `US12645596B2 col. 6 ll. 6-18, col. 7 ll. 54-65, FIGS. 6, 6A` |
| | **Access Counter (`118`) & LUT (`VEID → IBP`)** | Per-Dielet Access Counter Circuit & Lookup Table (`Virtual Engine ID` → `Instance Block Pointer`) | 多 Dielet 时代的分布式访问计数器：耦合于每颗 Dielet 的 `HSHUBNVL / HSHUBC2C`，接收 `{VA, PA, VEID, GFID}`（`GFID` 原文未展开；`PA` 用于索引计数器，`VA/GVA` 用于通知上下文），内部 RAM / `LUT` 按绝对 `VEID` 查表并在通知中上报 `MIG` 相对 `VEID`、`IBP` 与 `aperture`；`FIG. 8` 展示主片 `D0-MMU` 执行 `Fetch PDB / Assign PDBID`（正文定义 `MMU` 内 `page table bind cache [PDB cache]`）及“远端 `LUT` 先更新、本地后确认”防竞态绑定，配合 `Trigger Register` 整片清零与三模式 `HOST CLEAR`。 | `US12645596B2 col. 6 l. 19 – col. 12 l. 26, FIGS. 6-9` |

---

## 第 2 章：【早期奠基·上】合并与统一交叉开关（Consolidated / Unified Crossbar，基于 US 9,098,383 B1）

要理解现代百核级 GPU 复杂精妙的片上网络，最好的起点是回到 2009–2010 年的奠基时刻。当时英伟达正将 GPU 从“图形固定流水线与计算单元各建专用走线”的松散结构，整合为一套共享片上二级缓存（`L2 Cache`）的统一并行计算架构。

第一份早期专利 **`US 9,098,383 B1`（Consolidated Crossbar That Supports a Multitude of Traffic Types）** 回答了 GPU 片上网络的第一个立身之问：**如何把原本走不同专用总线的计算核、纹理单元、光栅化前端与内存分区的海量异构流量，高效合并到同一套交叉开关（`Unified Crossbar 404`）上，做到既省面积、又不让窄命令浪费宽总线、更不让拆开传输的写命令与写数据彼此失步？**

---

### 2.1 设计动机：告别低利用率的峰值专用通道（Dedicated Channels）

在 `US9098383B1` 之前的传统 GPU 中，片上不同功能部件与内存控制器之间普遍采用 **专人专道（Dedicated Channels）** 的点对点互连方式：例如纹理单元（Texture Units）通过一条专用通道连向内存控制器，而光栅操作单元（ROP）又通过另一条完全独立的专用通道连向内存控制器（`US9098383B1 col. 1 ll. 20-27`）。

为什么这种看似互不干扰的专用通道设计走到了尽头？专利一针见血地指出了它的两大结构性弊病（`col. 1 ll. 27-37`）：
1. **按单点峰值配置导致的严重带宽闲置**：每一条专用通道在物理设计时，都必须按它所服务的那个硬件部件的 **峰值带宽需求（Peak bandwidth requirement）** 铺设线宽。然而在实际图形渲染或通用计算阶段中，各部件的访存高峰往往错峰出现——经常只有其中一条专用通道繁忙，其余专用通道处于闲置（Idle）状态，但空闲通道的金属线却无法借给繁忙模块使用！
2. **裸片面积（Die-space）与制造成本高企**：随着片上计算簇（GPC）和内存分区数量增加，为每类客户端分别铺设跨芯片峰值专用总线的布线面积开销急剧膨胀，降低了硅片面积效率。

为此，`US9098383B1` 提出了 **“物理总线合并共享 + 命令/数据双宽分离 + 多切片超配”** 的统一交叉开关架构：
- 取消各功能模块直通内存控制器的独立专用通道，让所有客户端子系统通过统一的 **非专用交叉开关（`Unified Crossbar 404`）** 通信；
- 将统一交叉开关的总带宽通常配置为 **高于任意单一硬件部件的带宽需求**（*larger than the bandwidth requirement of any one component*，`col. 11 ll. 60-67`），以便在高效传输高带宽需求组件数据的同时，仍能保留额外共享带宽服务其他组件（实际瞬时吞吐仍受输出端口冲突与接收端就绪度约束）。**从工程架构优化视角补充理解**：由于异构组件的峰值需求往往不完全重叠，利用统计复用共享同一套统一交叉开关，有助于相比多条按各自峰值铺设的专用通道节省裸片布线面积并提升平均带宽利用率。

---

### 2.2 早期 PPU 硬件层级与统一交叉开关拓扑（GPC 208 ↔ Unified Crossbar 404 ↔ Partition Unit 215）

我们先沿着 `US9098383B1` 的 `FIG. 2`、`FIGS. 3A–3C` 与 `FIG. 4`，建立起 2009–2010 年代英伟达并行处理单元（`PPU 202`）的完整硬件空间坐标系（这套基准拓扑同样被下一章的 `US8539130` 完整沿用）。

#### （1）芯片顶层与三大核心子系统（`FIGS. 2, 3A, 3B, 3C`）

![US9098383B1 FIG. 2: 并行处理子系统（Parallel Processing Subsystem 112）与 PPU 202(0) 顶层架构图](images/US9098383B1/3_239_241_1290_1865_0.jpg)

*图解（`US9098383B1 FIG. 2`，`col. 3 l. 48 – col. 6 l. 43`）：并行处理子系统 `112` 包含一个或多个并行处理单元 `PPU 202(0)..202(U-1)`，通过通信路径 `113`（在实施例中为 PCI-Express 链路）接入主机侧 `Memory Bridge 105`。在 `PPU 202(0)` 内部，从上到下呈现出经典的三明治结构：*
1. **上方控制与计算层**：外部命令与数据经 **`I/O Unit 205`** 进入芯片——处理任务类命令送往 `Host Interface 206 -> Front End 212 -> Work Distribution Unit 200`，再分发给包含 $C$ 个通用处理簇（`GPC 208(0)..208(C-1)`，$C \ge 1$）的 **`Processing Cluster Array 230`**；而与内存操作相关的主机命令/数据则由 **`I/O Unit 205` 直接连入中间的 `Crossbar Unit 210`**（见图中左侧垂直向下的直连箭头，`col. 4 ll. 52-57, col. 5 ll. 55-57`）！
2. **中间全芯片互连枢纽（`Crossbar Unit 210`）**：向上连接所有 `GPC 208` 与 `I/O Unit 205`，向下连接所有内存分区单元 `Partition Unit 215`。它支持三类核心路径（`col. 5 ll. 45-59`）：① **访问本地显存**：将任意 `GPC 208` 的访存路由至任意 `Partition Unit 215`（经 `FB DRAM Interface 355` 读写本地 `DRAM 220`）；② **访问主机系统内存或非本地内存**：通过 `Crossbar Unit 210` 与 **`I/O Unit 205`** 的直接连接（或经内存接口 `214` 与 `I/O Unit 205` 交互的实施例）走通信路径 `113` 读写 `System Memory 104`；③ **跨 GPC 任务接力**：将一个 `GPC 208` 的中间处理结果路由给另一个 `GPC 208` 继续处理。
3. **下方内存分区与显存层（`Memory Interface 214` & `PP Memory 204(0)`）**：包含 $D$ 个 **`Partition Unit 215(0)..215(D-1)`**（$D \ge 1$），每个分区单元直接耦合本地显存中的对应 `DRAM 220(0)..220(D-1)`，使渲染目标或计算数据可跨多个 DRAM 并行交错读写（`col. 5 ll. 30-44`）。

再把镜头拉近，看清交叉开关上下两端挂载的 **`GPC 208`（`FIG. 3A`）**、**`Partition Unit 215`（`FIG. 3B`）** 以及流式多处理器 **`SPM 310`（`FIG. 3C`）** 内部都有哪些关键成员：

![US9098383B1 FIG. 3A: 早期通用处理簇（GPC 208）内部功能模块组成](images/US9098383B1/4_255_288_1290_1487_0.jpg)

![US9098383B1 FIG. 3B: 早期内存分区单元（Partition Unit 215）内部组成](images/US9098383B1/5_368_141_1133_1605_0.jpg)

*图解（`US9098383B1 FIG. 3A & FIG. 3B`，`col. 6 l. 45 – col. 9 l. 16`）：*
- 在 **`GPC 208`（`FIG. 3A`）** 内，`Pipeline Manager 305` 将任务分发给 $M$ 个叠放的流式多处理器 **`SPM 310`**（即后世通称的 `SM`）。注意 `GPC 208` 内有多个具有截然不同流量特征的访存/输出客户端：
  - **`SPM 310`**：执行通用计算或着色器线程组（Warp）与协作线程阵列（CTA），产生大量加载/存储（Load/Store）及中间任务输出；
  - **`Texture Unit 315`**：耦合于 `SPM 310`，负责高频纹理采样读取；
  - **`L1.5 Cache 335`**：暂存从内存接口取回的只读指令、统一数据（Uniform data）和常量数据，供同一 GPC 内多个 `SPM 310` 共享；
  - **`PreROP 325`**（预光栅操作单元）：接收 `SPM 310` 输出的像素颜色数据，优化颜色混合并导向各内存分区内的 `ROP 360`；
  - **`Work Distribution Crossbar 330`**（工作分发交叉开关）：将 `SPM 310` 处理完的任务经 `Crossbar Unit 210` 发往其他 `GPC 208` 或存入缓存/内存；
  - **`MMU 328`**（内存管理单元）：内部维护一组页表项（PTEs），利用 PTE 将虚拟地址映射为 Tile 的**物理地址以及可选的缓存行索引（Cache line index）**，并对物理地址做表面数据访问局部性打散以实现跨 `Partition Unit 215` 的高效请求交错（`col. 8 ll. 10-22`）。
- 在 **`Partition Unit 215`（`FIG. 3B`）** 内，核心是所有 `GPC 208` 共享的可读可写 **`L2 Cache 350`**！它向上承接来自 `Crossbar Unit 210` 的读写操作，右下与执行模板/深度测试/混合及压缩的 **`ROP 360`** 交互（注：`col. 8 l. 65 – col. 9 l. 3` 亦提及将 `ROP 360` 放入 `GPC 208` 的替代实施例），左下将读未命中（Read misses）、紧急写回（Urgent writebacks）和脏更新发往 **`FB DRAM Interface 355`** 读写外部 `DRAM 220`。

![US9098383B1 FIG. 3C: 早期流式多处理器（SPM 310）内部的存储层次与统一地址映射单元](images/US9098383B1/6_277_158_1247_1885_0.jpg)

*图解（`US9098383B1 FIG. 3C`，`col. 9 l. 58 – col. 11 l. 11`）：请特别留意早期 `SPM 310` 底部的两个历史性设计坐标，它们直接埋下了十余年后第三阶段（近期演进）的伏笔：*
1. **严格局限于单核单 CTA 的私有 `Shared Memory 306`**：`SPM 310` 内的 `LSU 303(0)..303(P-1)` 通过片内互连 `Memory and Cache Interconnect 380` 访问本地 `Shared Memory 306` 与 `L1 Cache 320`，同时配置有用于缓存来自 `L1.5 Cache 335` 只读数据与常量的 **`Uniform L1 Cache`（同值/统一常量数据 L1 缓存）**（**图文对照提示**：`FIG. 3C` 图面框内标号直接印为 `Uniform L1 Cache 375`，且连线绘于 `L1.5 Cache 335` 与 `380` 上方的 `LSU 303` 总线之间；而说明书提取文本 `col. 11 ll. 6-10` 将其标号记为 `371` 并表述为经 `380` 耦合至 `LSUs 303`）。专利明确规定：**`Shared Memory 306` 仅对运行在当前单个 `SPM 310` 内的同一个 `CTA` 线程可见**（`col. 10 ll. 46-49`）；虽然在图形/流水线任务层面一个 `GPC 208` 可经 `Work Distribution Crossbar 330` 与 `Crossbar Unit 210` 向另一 `GPC 208` 转发处理完的任务输出（`col. 8 ll. 32-36`），但在通用计算线程编程模型中，不同 `SPM 310` 上的计算线程无法直接寻址彼此的本地 `Shared Memory 306`，而需要借助 `Partition Units 215` 内所有 GPC 共享的 `L2 Cache 350`（或全局内存）来交换线程间数据（`US9098383B1 col. 7 ll. 59-62`；对比近期专利 `US20230289189A1 [0032]` 对传统跨 SM 线程数据交换限制的总结）！
2. **统一地址映射的早期基础（`Unified Address Mapping Unit 352`）**：耦合于 `LSU 303` 右侧的 **`Unified Address Mapping Unit 352`** 已经能够将同一统一内存空间（Unified memory space）中的虚拟地址翻译为本地（Local）、共享（Shared）或全局（Global）内存空间的对应地址（`col. 10 l. 63 – col. 11 l. 4`）——十余年后 `US20230289189A1` 的 `4 GiB SWin64 DSMEM` 通用地址窗口在理念上与这一统一寻址架构相呼应！

#### （2）统一交叉开关的双通路连接架构（`FIG. 4`）

看清了上下游客户端，现在请看 `US9098383B1` 最核心的全局互连拓扑图——**`FIG. 4`**：

![US9098383B1 FIG. 4: 通过虚线命令通路（Command Path）与实线数据通路（Data Path）连接各 GPC 与内存分区的统一交叉开关（Unified Crossbar 404）](images/US9098383B1/7_262_150_1277_1801_0.jpg)

*图解（`US9098383B1 FIG. 4`，`col. 11 ll. 14-67`，重点对照左上角图例：**实线 `Data Path` = 高带宽数据通路**；**虚线 `Command Path` = 窄带宽命令通路**）：*
- **`Unified Crossbar 404`**（即 `FIG. 2` 中的 `Crossbar Unit 210`）横亘在中央，上方连接 `GPC 208(0)`、`GPC 208(1)` …… `GPC 208(C-1)`，下方连接 `Partition Unit 215(0)`、`Partition Unit 215(1)` …… `Partition Unit 215(D-1)`。
- **边界网络接口（Network Interfaces）统一收口**：
  - 在 `GPC 208(0)` 内部，`SPM 310`、`PreROP 325` 和 `Texture Unit 315` 不再各自拉专线去内存，而是全部通过成对的双向虚线（命令通路）与双向实线（数据通路）汇入 GPC 底部的 **`Network Interface 402`（正文中称 `graphics network interface 402`，图形网络接口）**；
  - `Graphics Network Interface 402` 再通过双向虚线 **命令通路 `408`** 和双向实线 **数据通路 `410`** 接入 `Unified Crossbar 404`；
  - 对称地，在 `Partition Unit 215(D-1)` 顶部设有 **`Network Interface 406`（正文中称 `frame buffer network interface 406`，帧缓冲/内存网络接口）**，通过双向虚线 **命令通路 `412`** 和双向实线 **数据通路 `414`** 接入 `Unified Crossbar 404`，向下再以双通路连接 `L2 Cache 350`（进而连通 `355` 与 `360`）。
- **为什么要拆成“宽数据通路（Data Packets）”和“窄命令通路（Command Packets）”？**
  专利在 `Abstract` 与 `col. 11 ll. 24-45` 给出了清晰的报文带宽分级思想：如果把几十字节的缓存行读写负载（高带宽数据包，简称 `data packets`）与仅含目标地址和操作码的读请求/控制指令（命令包或低带宽小数据包，简称 `command packets`）混在同一条超宽物理总线上按拍发送，那么每发一个窄命令就会让高带宽总线的大半数据位空跑！将两者物理拆分为 **高带宽数据通道（`410`/`414`）** 与 **窄带宽命令通道（`408`/`412`）**，每个时钟周期都可以同时发出一包宽数据和一包窄命令，总线位宽利用率立竿见影！

---

### 2.3 图形网络接口（Graphics Network Interface 402）微架构：命令/数据分离缓冲与跨源异构仲裁

当 `SPM 310`、`PreROP 325` 和 `Texture Unit 315` 同时向 `Graphics Network Interface 402` 塞入命令包和数据包时，接口内部是如何分类排队、做地址翻译并送入交叉开关多切片的？请看 **`FIG. 5`**：

![US9098383B1 FIG. 5: 图形网络接口（Graphics Network Interface 402）内部的双缓冲入口单元、命令/数据独立仲裁器与写配对逻辑详图](images/US9098383B1/8_272_508_1265_1212_0.jpg)

*图解（`US9098383B1 FIG. 5`，`col. 12 l. 5 – col. 13 l. 40`）：*

我们顺着图中的左侧出站（Ingress，从 GPC 发往 `Unified Crossbar 404`）和右侧入站（Egress，从 `Unified Crossbar 404` 收回 GPC）两条路径逐级拆解：

1. **`MMU 328` 前置虚实转换确定路由目的地（`col. 12 ll. 13-29`）**：
   - 来自 GPC 内各客户端的命令包（虚线）与数据包（实线）携带虚拟内存地址与负载率先进入左上角的 **`MMU 328`**。
   - `MMU 328` 将虚拟内存地址翻译为物理内存地址，**并直接由物理地址解析出目标组件与目标端口等路由目的地信息**，随后将附带物理地址的报文送入与该源客户端关联的入口单元 **`Ingress Unit 502(0) .. 502(M-1)`**（例如在专利 `col. 12 ll. 25-29` 的示例中，假设某 `SPM 310` 关联 `Ingress Unit 502(0)`）。
2. **入口单元内的“命令/数据双缓冲分离”（`col. 12 ll. 30-37`）**：
   - 在每个 `Ingress Unit 502`（如图中展开的 `502(0)`）内部，严格分设两个独立缓冲器：接收虚线命令包的 **`COMMAND BUFFER 504`** 与接收实线数据包的 **`DATA BUFFER 506`**（注：说明书英文提取文本 `col. 12 l. 36` 有一处出现 `data buffer 406`，结合 `FIG. 5` 图面可见标号及同栏 `l. 32` 上下文应为 `506`；在一个实施例中，这两类缓冲器均为**多线程先进先出缓冲器 `multi-threaded FIFO buffers`**，`col. 12 ll. 36-37, Claim 9`）。
3. **跨客户端异构拼车：`COMMAND ARBITER 508` 与 `DATA ARBITER 510` 的解耦选包（`col. 12 ll. 38-67`）**：
   - 每个时钟周期，**`COMMAND ARBITER 508`** 可选地从某一个入口单元的 `Command Buffer 504` 中挑出一个命令包，通过下方 **4 条虚线输出通道** 之一发往 `Unified Crossbar 404` 的一个切片（Slice）；与此同时，**`DATA ARBITER 510`** 可选地从某一个入口单元的 `Data Buffer 506` 中挑出一个数据包，通过下方 **4 条实线输出通道** 之一发往 `Unified Crossbar 404` 的一个切片。
   - **极易被忽略的吞吐率优化细节（`col. 12 ll. 47-51`）**：专利特别强调——*“Importantly, the particular ingress unit 502 from which the data packet is selected by the data arbiter 510 need not match the particular ingress unit 502 from which the command packet is selected by the command arbiter 508.”*（**同一时钟周期内，数据仲裁器选包的源入口单元不必与命令仲裁器选包的源入口单元相同！**）
     *为什么这很有价值？* 举例来说，`Texture Unit 315` 发出的许多请求是**纯纹理读命令**（只占窄命令通路，无出站写数据包），而 `PreROP 325` 或 `SPM 310` 的数据缓冲中可能正好有已满足自身写配对发送条件的大块数据包（例如其关联写命令已在预设周期窗口内就绪/发出，或属于多包写传输的后续数据包）。允许两个仲裁器在各自满足仲裁与配对约束的前提下跨入口单元选包，就能在同一拍里让“纹理单元的读命令”走虚线命令通道、同时让“已满足自身配对条件的 SPM/PreROP 数据包”走实线数据通道（注意：读命令并不会解锁未配对的独立写数据，写数据仍须满足其自身关联写命令的配对条件）！
   - **四大仲裁依据**：两个仲裁器综合四项预设条件选包——① 源硬件组件的优先级；② 数据流量类型的优先级（如**等时数据 `isochronous data` 享有更高传输优先级**）；③ **写配对条件（Write pairing conditions）**；④ 目的端组件当前能否接收该报文（背压流控）。
4. **右侧入站分发通路（`EGRESS UNIT 504(0) .. 504(M-1)`，`col. 13 ll. 28-40`）**：
   - 来自其他 GPC 或各 `Partition Unit 215` 的返回数据包与命令包从 `Unified Crossbar 404` 的 4 个切片进入右侧与各 GPC 目标组件关联的出口单元 `EGRESS UNIT 504(0)..504(M-1)`，再向上经右侧 `MMU 328` 分发给 GPC 内的对应目标组件。
   - **原图图面核对提示**：① 在 `US9098383B1 FIG. 5` 原图上可直接确认，标号 **`504`** 同时出现在左侧入口单元内部的 `COMMAND BUFFER 504` 和右侧的 `EGRESS UNIT 504(0)..504(M-1)` 两个不同模块上；② `FIG. 5` 右下角 `EGRESS UNIT 504(0)` 与 `Unified Crossbar 404` 之间可直接看到 4 根实线箭头向上指入 `EGRESS UNIT`、而旁边的 4 根虚线箭头朝下指向 `404`——结合正文 `col. 13 ll. 28-38`（说明 `Egress Units 504` 负责管理从 `Unified Crossbar 404` **接收**到的命令包和数据包向 GPC 内部各组件的向上分发，且 `EGRESS UNIT` 上方画出了向上进入 `MMU 328` 的一虚一实双箭头），可合理推定右下角虚线箭头朝下为原图箭头方向绘制不一致。

---

### 2.4 写配对逻辑（Write-Pairing Logic 512 / 612）：为什么命令与数据分家后需要协同配对？

既然把命令通路和数据通路拆开、让 `Command Arbiter` 和 `Data Arbiter` 各自独立仲裁能提升通道利用率，为什么在 `FIG. 5`（网络接口 `402` 内，绘于 `508` 与 `510` 之间）和 `FIG. 6`（交叉开关切片 `602` 内，与 `608`、`610` 并列排布并耦合）两级硬件中，都专门配备了 **`WRITE-PAIRING LOGIC`（写配对逻辑 `512` 与 `612`）**？

#### （1）如果不做写配对，硬件会面临什么风险？

让我们区分两类不同的访存请求：
- **读请求（Read Request）**：源端只需要在虚线命令通道上发 **1 个读命令包**（带目标地址），实线数据通道上没有任何出站数据包，直接发走即可。
- **写请求（Write Request）**：在分离式命令/数据通道下，源端既要在虚线命令通道上发 **1 个写命令包**（告诉目的端 `L2 Cache 350` 写往哪个物理地址、写掩码是什么），又要在实线数据通道上发 **1 个或多个对应的写数据包**（真正要写入的数据负载）。

> [!IMPORTANT] 架构推导（基于专利双缓冲分离机制的合理微架构推导）
> 试想：由于命令包排在 `Command Buffer`、数据包排在 `Data Buffer` 并由两个仲裁器独立调度，如果没有协同约束，很可能会出现**“写命令包早就飞过交叉开关到了 `L2 Cache 350`，但对应的写数据包还堵在源端 `Data Buffer` 里发不出来”**（或者反过来，写数据包到了目的端却迟迟等不到写命令包指明写入地址）！
> 一旦命令与数据在时间上严重脱节，目的端（如 `L2 Cache 350` 或 `Frame Buffer Network Interface 406`）就不得不分配宝贵的写重组缓冲槽位（Write assembly buffers）较长时间等待另一半到来；若大量“只有半截”的写事务长期占用目的端缓冲，便可能引发后续正常读写的背压停顿乃至资源竞争阻塞！

#### （2）`Write-Pairing Logic 512 / 612` 的双向互锁配对机制（`col. 13 ll. 1-27`）

为了协调分离通路上的写事务，专利在网络接口层（`512`）和交叉开关切片层（`612`）两级均部署了 **写配对逻辑**，使命令仲裁器与数据仲裁器**力求（`strive to transmit`）在彼此相隔预设数量的时钟周期以内（`within some pre-determined number of clock cycles of one another`，该约束针对相应仲裁阶段的关联报文发送间隔，具体周期阈值参数专利原文未披露）** 将写命令包及对应写数据包发往目的端：
- **当 `Command Arbiter 508` 选中一个写命令包时**：先通过 `Write-Pairing Logic 512` 检查 `Data Buffer 506` 中与之关联的写数据包是否已就绪可供发送（Available for transmission）。**若已就绪**，则将写命令包与对应写数据包发往目的端；**若尚未就绪**，则**暂停（Stall）该写命令包**，直到对应数据包就绪为止（注：权利要求 `Claim 1 / Claim 11` 亦涵盖在首个时钟周期选定低带宽包后检查对应高带宽包是否就绪的流水时序）！
- **对称地，当 `Data Arbiter 510` 选中一个写数据包时**：同样通过 `Write-Pairing Logic 512` 检查 `Command Buffer 504` 中对应的写命令包是否已就绪可供发送。**若已就绪**，两者配对发送；**若尚未就绪**，则**暂停该写数据包**，直到对应写命令包就绪为止！

这种“未配对先暂停、就绪后力求在预设周期窗口内成对发出”的机制，在保留读命令与满足自身条件的异构数据包并行拼车能力的同时，有助于缩短目的端写重组缓冲等待关联报文的驻留时间。

---

### 2.5 多切片（Multi-Slice）带宽扩展与单切片选包流程（Crossbar Slice 602 & 流程 700）

现在我们进入统一交叉开关 `Unified Crossbar 404` 内部，拆解 **`FIG. 6`（单切片 `Crossbar Slice 602` 微架构）** 与 **`FIG. 7`（选包调度流程 `700`）**。

![US9098383B1 FIG. 6: 统一交叉开关切片（Crossbar Slice 602）内部的按源缓冲队列、仲裁器与写配对逻辑](images/US9098383B1/9_249_130_1272_1439_0.jpg)

*图解（`US9098383B1 FIG. 6`，`col. 11 ll. 56-60, col. 13 l. 41 – col. 14 l. 13`）：*
- **多切片横向扩展（4 Slices 示例）**：注意 `FIG. 6` 顶部从 `GPCs 208 and Partition Units 215` 进入 `404` 的 4 根虚线箭头与 4 根实线箭头中，最左侧的 1 根虚线与 1 根实线穿过外框直抵当前展示的 **`Crossbar Slice 602`**，其余 3 根停在外框 `404` 边界——直观对应了说明书 `col. 11 l. 60` 所述的 **“在一个实施例中，`Unified Crossbar 404` 包含 4 个切片（Four slices）”**！还要特别留意 `col. 13 ll. 52-55` 与 `Claims 1 & 11` 的一个重要细节：**每个命令包和数据包可关联一个源客户端子系统以及“一个或多个目的客户端子系统（`one or more destination client subsystems`）”**——说明早期统一交叉开关在报文目标语义上并未将自身限制死为仅能发往单一目的端！
- **按接入客户端划分的切片内缓冲阵列**：假设共有 $S$ 个接入交叉开关的网络接口客户端（包含各个 `GPC 208` 的 `Network Interface 402` 以及各个 `Partition Unit 215` 的 `Network Interface 406`），那么在每一个 `Crossbar Slice 602` 内部，都为这 $S$ 个客户端分别设有对应的 **`CROSSBAR COMMAND BUFFER 604(0) .. 604(S-1)`** 和 **`CROSSBAR DATA BUFFER 606(0) .. 606(S-1)`**（例如在专利 `col. 13 ll. 49-51` 的示例中，假设 `Network Interface 402` 对应 `604(0)` 和 `606(0)`；注：说明书英文提取文本 `col. 14 l. 26` 有一处出现 `606604`，结合上下文与 `FIG. 6` 图面应为 `606`）。底部从左至右依次排布 `COMMAND ARBITER 608`、`DATA ARBITER 610` 与 `WRITE-PAIRING LOGIC 612`（图面在 `610` 与 `612` 间绘出耦合连线，功能上与 `608`、`610` 协同完成切片级选包与配对检查）。
- **切片内两项可选的优先级与服务质量（QoS）缓冲增强实施例（`col. 14 ll. 3-11, Claims 8 & 18`）**：
  1. **非阻塞流量优先**：在一个实施例中，`Command Arbiter 608` 与 `Data Arbiter 610` 包含缓冲控制逻辑，赋予 **非阻塞（Non-blocking）数据与命令流量更高的传输优先级**，而赋予 **阻塞（Blocking）数据与命令流量较低的传输优先级**（这直接呼应了下一章 `US8539130` 的虚拟通道核心思想！）；
  2. **速率保证专用缓冲**：在另一个实施例中，`Crossbar Slice 602` 内专门辟出 **专用缓冲器（Dedicated buffers）** 用于存放需要特定 **保证传输速率（Guaranteed transmission rate）** 的高优先级流量，并对其进行独立仲裁。

最后对照 **`FIG. 7`（方法流程 `700`）**，看清切片内部是如何一步步完成选包与写配对重选的：

![US9098383B1 FIG. 7: 从命令缓冲与数据缓冲中选择并配对传输报文的官方方法流程图（流程 700）](images/US9098383B1/10_255_208_1289_1738_0.jpg)

*图解（`US9098383B1 FIG. 7`，`col. 14 ll. 14-51`）：*
- **步骤 `702` $\to$ `704`**：`Crossbar Slice 602` 接收来自各网络接口（如 `402`、`406`）的命令包与数据包，按源客户端分别存入对应的命令 FIFO `604` 与数据 FIFO `606`。
- **步骤 `706` $\to$ `708`**：`Command Arbiter 608` 从当前优先级最高的命令 FIFO 中选中第一个命令包，并通过 `Write-Pairing Logic 612` 判断 **“该命令包是否关联有对应的数据包？”**
  - **`No` 分支（无关联数据包，如普通读命令或无负载控制包）$\to$ 步骤 `716`**：无需等待数据通道，将该选中的命令包发往目的客户端组件！
  - **`Yes` 分支（有关联数据包，如写命令包）$\to$ 步骤 `710`**：由 `Data Arbiter 610` 配合检查 **“与该选中命令包对应的数据包当前是否已就绪可发送？”**
    - **`Yes` 分支 $\to$ 步骤 `712`**：将选中的写命令包与其对应的写数据包配对发往目的客户端组件！
    - **`No` 分支 $\to$ 步骤 `714`（防队头死等的可选改选分支）**：暂停（Stall）当前这个尚未凑齐数据的写命令包，**可从命令 FIFO 中改选另一个不同的候选命令包（`a different command packet may be selected`，图面框 `714` 标为 `SELECT A DIFFERENT COMMAND PACKET FROM A COMMAND FIFO`）**，并通过连接符 **`(A)`** 回跳至判定框 `708` 重新评估（注：专利原文未限定步骤 `714` 回跳重选是否在同一个时钟周期内完成，但该机制从控制流上避免了未就绪的写命令无限期堵死其他已就绪候选命令的选择机会）。

---

## 第 3 章：【早期奠基·下】虚拟通道与无死锁异构流控（Virtual Channels，基于 US 8,539,130 B2）

在前一章的临时专利提交仅仅 **1 天之后（2009 年 9 月 24 日）**，同一批核心架构师紧接着提交了姊妹篇 **`US 8,539,130 B2`（Virtual Channels for Effective Packet Transfer）**。

这两份早期专利之间存在着严密的递进逻辑：**`US9098383B1` 解决了“如何把分散专用总线物理合并到一座统一交叉开关大桥上”，而 `US8539130` 则解决了“当全芯片乃至外部 CPU、显示器、视频解码器的车流全都涌上同一座大桥后，如何防止慢车堵死救护车、甚至造成整座大桥锁死瘫痪”！**

---

### 3.1 设计动机：统一交叉开关背后的“队头阻塞、PCIe 死锁与异构拥塞”三大隐患

我们先看两份早期专利共用的计算机系统顶层图 **`FIG. 1`**，注意 GPU（`Parallel Processing Subsystem 112`）并不是一座与世隔绝的孤岛，它左手通过 **`Communication Path 113`（如 PCI-Express 总线）** 与主机 **`CPU 102`** 及 **`System Memory 104`** 交互，右手还要源源不断地向 **`Display Device 110`（显示器）** 实时输送像素帧：

![US8539130 FIG. 1: 包含主机 CPU 102、PCIe 通信路径 113、并行处理子系统 112 与显示设备 110 的计算机系统顶层图](images/US8539130/1_286_265_1264_1776_0.jpg)

当所有片内与片外交互的硬件模块都共享同一套交叉开关传输数据时，如果交叉开关仅按传统的**串行方式（Serial manner）**工作——即一个数据包必须等它前面先收到的所有数据包全部送达后才能发送（`US8539130 col. 1 ll. 22-27`）——系统会立即暴露出三大致命问题：

1. **队头阻塞（HOL Blocking）卡死关键流水线快请求（`col. 1 ll. 27-31, col. 14 ll. 45-56`）**：
   在 GPU 访存中，不同请求的“快慢难易”悬殊极大：有的批量图形/计算请求在 `L2 Cache 350` 中频繁发生**二级缓存未命中（L2 Cache Miss）**，需等待片外 DRAM 返回数据或受制于内存系统未决请求/资源分配上限而产生背压停顿（Stall）；而另一些访问 `L2 Cache 350` 中控制数据（Control data）的高优先级请求具有**极高的缓存命中率**，本可快速完成，且它们对整个 GPU 流水线能否继续向前推进至关重要。在串行队列中，这些“好办又紧急”的高优命中请求会被前面卡在 L2 未命中等待 DRAM 上的慢请求死死堵在队后！
2. **固定延迟（Fixed Latency）的等时显示流量受阻（`col. 1 ll. 31-36, col. 12 ll. 47-53`）**：
   发往 `Display Device 110` 的显示扫描数据属于典型的 **等时数据（Isochronous data）**，要求在固定的传输延迟上限内取回像素（否则易触发显示扫描输出缓冲区欠载），在单一串行队列中无法始终满足这一固定延迟要求。
3. **外部通信路径（如 PCIe `Communication Path 113`）上写请求被停顿读请求阻塞引发的死锁风险（`col. 12 ll. 33-41`）**：
   当外部 `CPU 102` 通过 `Communication Path 113`（如 PCIe）向 GPU 本地内存分区 `Partition Units 215` 发起读写时，如果 **CPU 写数据请求（Write data requests）** 与某些可能长期停顿的 **读数据请求（Stalled read data requests）** 共用同一阻塞通道，写请求可能被前面的停顿读请求形成队头阻塞拖住，并在特定系统级跨链路资源循环等待条件下导致 **`Communication Path 113` 发生死锁（Deadlock）**！

---

### 3.2 纳入外设子系统后的全局统一交叉开关拓扑（FIG. 4）

为了系统性解决上述三大隐患，`US8539130` 首先在 `FIG. 4` 中把早期 GPU 所有共享 `Unified Crossbar 404` 的异构流量源完整呈现了出来：

![US8539130 FIG. 4: 同时连接各 GPC 208、外设单元群（Peripheral Units 403 / Peripheral Interface 405）与各内存分区（Partition Units 215）的统一交叉开关架构](images/US8539130/6_286_416_1195_1526_0.jpg)

*图解（`US8539130 FIG. 4`，`col. 10 l. 63 – col. 11 l. 52`）：将这张图与第 2.2 节的 `US9098383B1 FIG. 4` 并排对比，你会立即发现右上角新增了一支至关重要的客户端大军——**`Peripheral Units 403`（外设单元群）与 `Peripheral Interface 405`（外设网络接口）**！*
- **什么是 `Peripheral Units 403`？** 专利 `col. 11 ll. 32-46` 给出明确定义：凡位于 `Processing Cluster Array 230`（GPC 阵列）和 `PP Memory 204`（本地显存）之外、但需要通过 `Unified Crossbar 404` 与各 `Partition Units 215` 及 `GPCs 208` 收发数据的组件均属此类，具体包括：
  1. 经通信路径 `113`（如 PCI-Express）耦合的 **主机 `CPU 102`**；
  2. 发起发往 `Display Device 110` 等时显示数据请求的外设模块（`col. 12 ll. 47-53`；教学中可对应于显示输出引擎）；
  3. **视频处理引擎**（如高清视频解码器 `HD video decode`，`col. 13 l. 41`）；
  4. 其他专用图形处理引擎以及通过 PCIe 向系统内存搬运数据的 **直接内存访问（DMA）单元**（`col. 11 ll. 40-42, col. 13 ll. 41-42`）。
- 至此，多切片（如 4 Slices）的 `Unified Crossbar 404` 成为了全芯片名副其实的“三方大枢纽”：左上接 **`GPCs 208`（经 `Graphics Network Interface 402`）**，右上接 **`Peripheral Units 403`（经 `Peripheral Interface 405`）**，下方接 **`Partition Units 215`（经 `Frame Buffer Network Interface 406` 访问 `L2 Cache 350`）**。

---

### 3.3 五大专用虚拟通道（5 Virtual Channels）精细划分与死锁/QoS 破局之道

那么，什么是 `Unified Crossbar 404` 上的 **虚拟通道（Virtual Channel, VC）**？专利 `col. 12 ll. 20-24` 给出了教科书般精准的硬件定义：

> *“A virtual channel of the unified crossbar 404 is a logical flow of data between client subsystems that use the same physical channels but different buffering resources to avoid the flow of data on one virtual channel blocking the flow of data on another virtual channel.”*
> （统一交叉开关 `404` 的虚拟通道是客户端子系统之间的一条逻辑数据流——它们**共用相同的物理通道，但使用不同的缓冲资源**，从而避免一条虚拟通道上的数据流阻塞另一条虚拟通道上的数据流。）

在 `col. 12 l. 31 – col. 13 l. 42` 中，专利明确披露了一套在 `Unified Crossbar 404` 内精细划分出的 **5 类专用虚拟通道实施例**，每一条 VC 都直指一个具体的死锁或性能痛点：

| 虚拟通道名称（专利原文命名） | 接入接口与服务对象 | 承载的具体请求与数据类型 | 阻塞属性与优先级 | 解决的核心硬件问题（防特定死锁依赖 / 保延迟 / 提吞吐） | 出处标注 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. `Peripheral Non-Blocking Virtual Channel`**<br>（外设非阻塞虚拟通道） | `Peripheral Interface 405`<br>（`CPU 102` $\leftrightarrow$ `Partition Units 215`） | 经通信路径 `113`（如 PCIe）耦合的 **`CPU 102` 发往 `Partition Units 215` 的写数据请求及对应数据包**。 | **非阻塞**<br>（高优先级，不被停顿读阻塞） | 确保这类 CPU 写请求不会被停顿的读数据请求堵住，**消除该类可能导致 `Communication Path 113`（如 PCIe）死锁的阻塞依赖**（注：写事务本身仍需满足本通道缓冲信用、仲裁与目的端接收条件）。 | `col. 12 ll. 33-41, Claims 3-4` |
| **2. `Peripheral Blocking Virtual Channel`**<br>（外设阻塞虚拟通道） | `Peripheral Interface 405`<br>（`Peripheral Units 403` $\leftrightarrow$ PPU 各模块） | 一般外设数据请求及数据（原文 `col. 12 ll. 42-46` 宽泛表述为除 `CPU 102` 写请求外的外设请求，而 `ll. 47-53` 另将等时流量单列专属规则；典型承载 CPU 读、高清视频解码、PCIe DMA 等，原文未披露全部边界重叠的完整分类真值表）。 | **可阻塞/停顿**<br>（较低优先级，**与 GPC 流量在缓冲与逻辑队列上隔离，底层物理通道仍共享**） | 由于 `GPC 208` 流量带宽极大、易处于拥塞高延迟状态，为外设单独开辟缓冲隔离的虚拟通道，**有助于降低高清视频解码（HD video decode）与 PCIe DMA 访存的延迟**！ | `col. 12 ll. 42-46, col. 13 ll. 29-42, Claims 5-6` |
| **3. `Isochronous Virtual Channel`**<br>（等时虚拟通道） | `Peripheral Interface 405`<br>（`Peripheral Units 403` $\leftrightarrow$ `Partition Units 215`） | 包含 **等时数据（Isochronous data）** 的数据请求及数据包（如用于输送至 `Display Device 110` 的显示数据）。 | **等时高优调度**<br>（**高优先级**，面向固定传输延迟目标） | 以高优先级处理以满足显示输出等流量的 **固定延迟（Fixed latency）** 需求（注：实际硬件能否严格兑现固定延迟上限，还共同取决于带宽配置、仲裁策略与流量准入约束）。 | `col. 12 ll. 47-53, Claim 7` |
| **4. `GPC Blocking Virtual Channel`**<br>（GPC 阻塞虚拟通道） | `Graphics Network Interface 402`<br>（`GPCs 208` $\leftrightarrow$ `Partition Units 215`） | `GPCs 208` 内图形/计算引擎（如 `SPM 310`、`Texture 315`、`PreROP 325`）与 `Partition Units 215` 之间的**所有低优先级常规批量数据请求及数据**。 | **可阻塞/停顿**<br>（低优先级，大带宽主力） | 承载带宽最高、最易发生 `L2 Cache 350` 未命中停顿与排队拥塞的常规计算/渲染洪流，允许被背压停顿而不拖累其他快通道。 | `col. 12 ll. 54-58, col. 13 ll. 24-28, Claim 9` |
| **5. `GPC Non-Blocking Virtual Channel`**<br>（GPC 非阻塞虚拟通道） | `Graphics Network Interface 402`<br>（`GPCs 208` $\leftrightarrow$ `Partition Units 215`） | **预期会在 `L2 Cache 350` 命中且对 GPU 流水线持续推进至关重要的高优先级/低延迟请求**（如读写 L2 中极高命中率的**控制数据 `control data`**，通常发送频率较低）。 | **非阻塞**<br>（**高优先级**，低延迟快车道） | 让“更快、更容易完成（如极高 L2 命中率）且关乎流水线全局前进”的关键事务**直接绕过（Pass by）** `GPC Blocking VC` 中因缓存未命中而延误的慢客户端，保持整条 GPU 流水线高速运转！ | `col. 12 l. 59 – col. 13 l. 2, col. 14 ll. 50-56, Claim 10` |

> [!TIP] 发明人点睛之笔：为什么 GPU 片上网络离不开虚拟通道？（`US8539130 col. 14 ll. 49-56`）
> 在说明书结尾，发明人用两句话高度凝练了 GPU 引入虚拟通道的根本哲学：
> *“In the GPU, we use virtual channels for two reasons. One is to prevent deadlocks, and the other is to ensure clients that make faster easier transactions (such as cache hits) can pass clients that tend to miss more and be delayed.”*
> （在 GPU 中，我们使用虚拟通道有两个原因：**第一是防止死锁**；**第二是确保那些发起更快、更容易完成事务［例如缓存命中］的客户端，能够超车绕过那些更容易发生缓存未命中而被延误的客户端**——尤其是当这些快速客户端关系到整条 GPU 流水线能否持续向前推进时！）

---

### 3.4 虚拟通道缓冲微架构、双级仲裁与选路流程（FIG. 5 & FIG. 6 流程 600）

这 5 条虚拟通道在硬件缓冲器与仲裁器上是如何落地的？软件能不能干预虚拟通道分配？请看 **`US8539130 FIG. 5`** 与 **`FIG. 6`**：

![US8539130 FIG. 5: 网络接口层（402 / 405）与统一交叉开关（404）内部的虚拟通道缓冲队列与双级仲裁逻辑](images/US8539130/7_306_442_1182_1180_0.jpg)

![US8539130 FIG. 6: 根据源客户端类型与请求类型选择虚拟通道传输报文的方法流程图（流程 600）](images/US8539130/8_395_421_963_1392_0.jpg)

*图解与原图核对（`US8539130 FIG. 5 & FIG. 6`，`col. 11 l. 53 – col. 14 l. 42`）：*

在深入电路工作流程前，我们先严格区分图面直接可见的事实与提取文本对照细节，指出 **`FIG. 5` 与 `FIG. 6` 中的 4 处原图/文本核对项**（以免读者对照标号时产生困惑）：
1. **图面可直接确认**：`FIG. 5` 顶部大框标题印作了 `Graphics Network Interface 402 or Peripheral Interface 404`——结合 `FIG. 4` 图面上的 `Peripheral Interface 405` 及正文 `col. 11 l. 54`，此处外设接口标号应为 **`405`**（`404` 是下方 `Unified Crossbar 404` 的标号）；
2. **图面可直接确认**：`FIG. 5` 下方 `Unified Crossbar 404` 内部从左数第二个虚拟通道缓冲框重复印作了 `Virtual Channel Buffer(s) 508(0)`——结合右侧省略号与末项 `508(Z-1)` 的序列惯例，**推测第二个框应为 `508(1)`**；
3. **图文覆盖范围与提取文本差异**：说明书 `col. 11 ll. 53-55` 称 `FIG. 5` 展示了 `402`、`405`、`404` 及帧缓冲网络接口 `406`，但实际图面仅画出了上方的源侧接口（`402 / 405`）与下方的 `Unified Crossbar 404` 两级框图，未单独画出 `Frame Buffer Network Interface 406`（另在英文提取文本 `col. 11 l. 62` 有一处出现 `egress unit 504`，结合 `FIG. 5` 图面可见的 `Egress Unit 506(0)..506(M-1)` 及同栏 `l. 58` 上下文应为 `506`）；
4. **图面可直接确认**：`FIG. 6` 流程图最下方步骤 `608` 与步骤 `610` 之间图面漏画了连接箭头，依据正文 `col. 14 ll. 33-42` 逻辑上由 `608` 顺序流向 `610`。

澄清标号后，我们用一张整合了正文核心机制与可选实施例的正向 Mermaid 示意架构图，串联起 **端到端虚拟通道流水线**（注：专利原文未将 `508(0)..508(Z-1)` 的具体下标与五类 VC 名称做固定硬件绑定，也未限定多切片内部缓冲的唯一物理排布方式，下图中各下标对应关系与二级策略标注均为便于理解的教学示意）：

```mermaid
flowchart TD
    subgraph SrcClients["异构源客户端子系统"]
        GPC_C["GPC 208 内部客户端: SPM 310 / Texture 315 / PreROP 325"]
        PER_C["Peripheral Units 403: CPU 102 (PCIe 113) / 显示数据外设 / HD Video / DMA"]
    end

    subgraph NI_Src["源端边界网络接口 (Graphics NI 402 / Peripheral Interface 405)"]
        ING["每客户端入口缓冲: Ingress Unit 502(0)..502(M-1)"]
        ARB_NI["第一级仲裁与 VC 选择器: Arbitration Logic 504<br/>按预设条件(优先级/数据类型/目的端接收能力)选包进切片，并按(源类型+请求类型)或应用程序指令选定 VC"]
        EG["每客户端出口单元: Egress Unit 506(0)..506(M-1) (接收返回包)"]
        ING --> ARB_NI
    end

    subgraph UXBAR["Unified Crossbar 404 (共享物理通道但隔离 VC 缓冲；多切片下可按切片组织)"]
        VC0["[教学映射示意] VC Buffer(s) 508(0): Peripheral Non-Blocking VC (CPU 写，消除停顿读阻塞依赖)"]
        VC1["[教学映射示意] VC Buffer(s) 508(1): Isochronous VC (显示等时流量，高优面向固定延迟)"]
        VC2["[教学映射示意] VC Buffer(s) 508(2): GPC Non-Blocking VC (高 L2 命中率控制流，快车超车)"]
        VC3["[教学映射示意] VC Buffer(s) 508(3): Peripheral Blocking VC (一般外设流: CPU 读 / 视频解码 / DMA)"]
        VC4["[教学映射示意] VC Buffer(s) 508(Z-1): GPC Blocking VC (常规大带宽 GPC 访存，可停顿)"]
        ARB_XB["第二级交叉开关仲裁器: Arbitration Logic 510<br/>每周期从特定 VC Buffer(s) 508 选出请求/数据包发往目的端 (可选多 VC 共享底层存储缓冲省面积)"]

        VC0 --> ARB_XB
        VC1 --> ARB_XB
        VC2 --> ARB_XB
        VC3 --> ARB_XB
        VC4 --> ARB_XB
    end

    subgraph DestMem["目的端内存分区 Partition Unit 215 (可选实施例: 目的端分 VC 缓冲)"]
        FBNI["Frame Buffer Network Interface 406 (在一可选实施例中同样为每条 VC 设独立缓冲机制)"]
        L2C["L2 Cache 350 (在该可选实施例下可按来包所属 VC 优先处理请求) <-> DRAM 220 / ROP 360"]
        FBNI --> L2C
    end

    GPC_C --> ING
    PER_C --> ING
    ARB_NI -->|"按选定 VC 注入物理链路"| VC0
    ARB_NI --> VC1
    ARB_NI --> VC2
    ARB_NI --> VC3
    ARB_NI --> VC4
    ARB_XB --> FBNI
```

顺着上图与流程 `600`（`602 -> 604 -> 606 -> 608 -> 610`），我们可以提炼出 `US8539130` 在微架构上的 **四项关键设计**：

1. **第一级接口仲裁与二维 VC 路由分类（`Arbitration Logic 504`，步骤 `602 ~ 608`）**：
   - 各源客户端发出的请求与数据包先暂存在关联的 `Ingress Unit 502` 中；
   - 每个时钟周期，`Arbitration Logic 504` 一方面依据源客户端优先级、传输数据类型以及**目的端组件接收能力**选出发往 `Unified Crossbar 404` 某一切片的请求/数据包（`col. 12 ll. 4-16`）；另一方面同时识别 **请求类型（`Request Type`，步骤 `604`，反映优先级、读写属性及是否要求低延迟/等时）** 与 **源客户端类型（`Source Client Type`，步骤 `606`，区分来自 GPC 组件还是外设/CPU）**，据此选定 `Unified Crossbar 404` 中的目标虚拟通道（步骤 `608 ~ 610`）。
2. **第二级交叉开关缓冲隔离与“共享存储缓冲”面积优化实施例（`508` & `510`，`col. 13 l. 49 – col. 14 l. 6`）**：
   - 在 `Unified Crossbar 404` 内，不同虚拟通道关联不同的 `Virtual Channel Buffer(s) 508`，每个时钟周期由 `Arbitration Logic 510` 从特定 `VC Buffer(s) 508` 中选出数据请求和/或数据包发往目的客户端（`col. 13 ll. 56-60`；注：原文未进展开 `510` 内部的具体优先级排序算法，工程实现上通常结合各 VC 优先级与下游接收就绪度调度）；
   - **面积优化实施例（`col. 14 ll. 3-6, Claim 8`）**：专利披露了一个优化实施例——**多条虚拟通道之间可以共享底层存储缓冲器（`storage buffers are shared across the virtual channels`）**，以最小化跨虚拟通道传输所需的总缓冲存储分配。（**背景补充/工程实现分析**：专利原文未披露共享缓冲的具体电路分配策略；在实际 NoC 工程实现中，若采用共享物理 SRAM 池，通常会为各 VC 配合保留最小保底配额或独立信用上限，以防某一条拥塞 VC 耗尽全部共享槽位而破坏非阻塞 VC 的前进性。）
3. **可选实施例：延伸至 `Frame Buffer Network Interface 406` 与 `L2 Cache 350` 的分 VC 优先级处理（`col. 13 l. 61 – col. 14 l. 2`）**：
   - 专利指出，**在一个可选实施例中（`In one embodiment`）**，内存分区侧的 **`Frame Buffer Network Interface 406` 同样为 `Unified Crossbar 404` 的每条虚拟通道配备独立的缓冲机制**，从而使 **`L2 Cache 350` 能够依据传输该请求的虚拟通道按优先级方式处理数据请求**，减少高优先级请求穿过交叉开关后在 L2 入口排队的风险。
4. **软件可编程 VC 指定与动态调整实施例（`col. 13 ll. 43-48, col. 14 ll. 7-11, Claim 11`）**：
   - 除了纯硬件按规则分类外，专利还披露了软件干预虚拟通道选择的实施例：控制 `GPC 208` 和 `CPU 102` 的 **应用程序可以显式指定（Specify）传输特定请求和/或数据包所使用的虚拟通道**（注意软件指定对象为虚拟通道 VC，而非物理切片 Slice），或根据请求类型与所处理数据的存放位置（Location of data）**动态修改客户端子系统的虚拟通道分配**以提升性能——这种软硬件协同管理片上互连资源的思路，在十余年后第三阶段（近期演进）专利的 `CGA` 与可编程多播指令中得到了更大规模的深化。

---

## 第 4 章：【中生代演进·上（2018–2019）】`HSHUB / FBHUB` 双枢纽、跨卡高速压缩互连、双列访问计数与分区内 `L2 Xbar`（基于 US 10,430,915 B2）

在 2009–2010 年第一阶段的两份早期专利（第 2、3 章）中，位于计算簇阵列与本地显存之外的各类主机及外设客户端在 `US8539130 FIG. 4` 中被统括为一个 **`Peripheral Units 403`（外设单元群：含经通信路径 `113` 相连的主机 `CPU 102`、显示输出、视频解码与 DMA 引擎）**，经由单一 **`Peripheral Interface 405`** 接入 `Unified Crossbar 404`；而在两份早期专利共用的内存分区框图（`US9098383B1 & US8539130 FIG. 3B` 的 `Partition Unit 215`）内部，`ROP 360` 也仅画作直接连在 `L2 Cache 350` 一侧的功能块。

当时间迈入 2018 年，随着 **`NVLink` 高速芯片间互连**、**统一虚拟内存（UVM）按需页迁移** 以及 **无损显存压缩** 的广泛应用，传统“所有片外流量不分快慢统一收口”的外设接入模式面临新的扩展压力。2018 年 1 月提交、2019 年 10 月授权的中生代首篇专利 **`US 10,430,915 B2`（Multi-GPU Frame Rendering，与下一章 `US 10,915,445 B2` 共享核心发明人 Wishwesh Anil Gandhi）**，虽然以多 GPU 协同帧渲染为应用背景，却在微架构层面系统展示了中生代英伟达 GPU 片上网络在 **`HSHUB / FBHUB` 高低速双枢纽分化、跨卡压缩数据直传与远端硬件在线解压（`Decompress 144`）、`Peer Aperture` 本地缓存回写合并、双列硬件访问计数子系统（`Access Counter Subsystem 170`）以及内存分区内 `L2 Xbar 365`** 上的关键设计——同时在功能架构上与 2024–2026 年多 Dielet 架构（第 9 章 `US12645596B2`）中的 `HSHUBNVL / HSHUBC2C` 及分布式 `Access Counter 118` 形成了跨越八年的清晰演进呼应！

---

### 4.1 设计动机：从笼统“外设接口”迈向 `FBHUB / HSHUB` 双枢纽分化与跨卡远端访存加速

在多 GPU 并行协作或 CPU-GPU 异构共享内存系统中，不同处理器往往需要频繁访问驻留在另一颗处理器本地内存（远端显存或主机内存）中的数据页（`US10430915 col. 1 ll. 15-39, col. 9 l. 36 – col. 11 l. 3`）。在此过程中，片上互连与存储子系统面临三重现实挑战：

1. **高低速片外互连协议的能力差异**：
   专利将高速数据链路与传统行业标准互连技术（如 `PCIe`）进行对比指出：后者不仅峰值带宽受限，而且**通常不同时支持对等内存窗口（Aperture）与对等原子操作（Peer Atomics）的组合能力**（*"generally do not support the combination of aperture and peer atomic operations"*，`col. 10 l. 65 – col. 11 l. 3`；背景补充：PCIe 标准虽定义有可选的 AtomicOp 扩展，但实际可用性受请求端、完成端及中间交换拓扑限制，且不具备缓存一致的对等显存窗口组合语义）；而专利实施例中的高速数据链路（在一实施例中提供对等原子访问操作并以 $\ge 1\text{ GB/s}$ 的速率传输数据，`col. 4 ll. 12-15`；商业高速互连实现可采用 `NVLink`，`col. 9 ll. 61-63`）则兼具高带宽以及对等窗口本地缓存与对等原子操作能力。将这两类片外协议连同片内低带宽专用客户端解耦分流，促成了高低速双枢纽层级。
2. **跨卡传输显存压缩数据时的“解压膨胀”带宽浪费**：
   现代 GPU 在本地显存与 L2 中广泛以无损压缩格式存储渲染表面或计算数据块。如果在跨 GPU 传输前先由源端解压成原始未压缩数据再送上芯片间链路，跨卡传输字节数会成倍膨胀，白白吞噬宝贵的 `NVLink` 链路带宽（`col. 9 ll. 36-56`）。
3. **软件盲目猜热页 vs. 缺乏全流量可见的硬件热度探针**：
   为了避免计算核心反复跨越片外链路远端读数，理想做法是把高频访问的远端页预先拷贝（Pre-copy）或迁移（Migrate）到本地显存中。然而在多任务/多渲染阶段（Multi-pass）工作负载中，有的内存页**只在某一个特定阶段（Pass）内高频密集访问**（适合在该 Pass 到来前做针对性异步预拷贝），有的内存页则是**跨多个阶段长期持续被访问的全局热页**（适合做持久化统一内存页迁移）。传统单一计数器或纯软件采样根本无法在不拖慢流水线的前提下同时精准区分这两类流量模式（`col. 11 l. 5 – col. 12 l. 39`）。

---

### 4.2 `FBHUB 163` 与 `HSHUB 142` 的片上 NoC 连接位置、跨卡压缩直传（`Decompress 144`）与 `Peer Aperture` 回写合并（结合 FIG. 1F, FIG. 1E）

#### （1）`Hub Client(s) 162 ↔ FBHUB 163 ↔ HSHUB 142 ↔ XBAR 165` 的精确串联拓扑（`FIG. 1F`）

先看本专利最核心的片上枢纽与访问计数架构总图——**`FIG. 1F`（系统 `160`）**：

![US10430915 FIG. 1F: 展示 Hub Client(s) 162、FBHUB 163、HSHUB 142、XBAR 165、GPC(s) 166、L2 Caches 167 及双列 Access Counter Subsystem 170 精确连接关系的系统 160 框图](images/US10430915/6_269_387_1250_1551_0.jpg)

*图解与原图逐项视觉核对（`US10430915 FIG. 1F`，`col. 10 l. 3 – col. 11 l. 38`）：*

1. **片上主干纵轴的四级串联链路（`162 ↔ 163 ↔ 142 ↔ 165`）**：
   - **`Hub Client(s) 162`（枢纽客户端）**：位于纵轴最顶端，汇聚专用处理单元及其他无需直挂计算簇的片内客户端电路（说明书 `col. 10 ll. 24-28` 明确举例包括图形管线中的 **图元分发器 `Primitive Distributor (PD)`**，与下一章 `US10915445 col. 2 ll. 58-62` 将视频解码等无需高带宽的客户端 IP 收口至 `FBHUB` 的设计思路相呼应），向下通过宽双向箭头直连 **`FBHUB 163`**；
   - **`FBHUB 163`（`frame buffer hub`，帧缓冲枢纽）**：位于纵轴第二级——**向左**通过宽双向箭头经 **`System Interface 161`（如 `PCIe` 总线）** 连接外部 **`CPUs / Peer Processing Units 178`**；**向下**通过宽双向箭头直连高速枢纽 **`HSHUB 142`**；**向右**通过一左一右两条反向宽单向箭头与 **`Access Counter Subsystem 170`** 交互；
   - **`HSHUB 142`（`high-speed hub`，高速互连枢纽）**：位于纵轴第三级、**介于 `FBHUB 163` 与至少一张交叉开关 `XBAR 165` 之间**——**向左**通过宽双向箭头经 **`High-Speed Data Link 150`（如 `NVLink`）** 连接外部 **`CPUs / Peer Processing Units 179`**；**向右**同样通过两条反向宽单向箭头连接 **`Access Counter Subsystem 170`**；**向下**接入 **`XBAR 165`**（注：说明书 `col. 10 l. 13` 严谨表述为 *"at least one crossbar (XBAR) 165"*，`FIG. 1F` 中示意为单个 `XBAR 165` 方框）。在 `FIG. 1F` 图示拓扑中，从上方 `Hub Client(s) 162`、`System Interface 161`（经 `FBHUB 163`）或 `High-Speed Data Link 150`（经 `HSHUB 142`）面向主交叉开关收发的相关流量，经由 `HSHUB 142 ↔ XBAR 165` 通路传输；
   - **`XBAR 165`（至少一张片上交叉开关）**：**向右**通过宽双向箭头连接计算核心簇 **`GPC(s) 166`**，**向下**通过宽双向箭头连接片上二级缓存 **`L2 Caches 167`**。
   - **原图底部 `Circular Buffer 174` 绘制与正文语义边界核对**：仔细观察 `FIG. 1F` 最下方——出版图面将 **`Circular Buffer 174`**（内含 `D` 个缓冲条目 `175(0)..175(D)` 与控制电路 `Control 176`）画在 **`GPU 139` 外框之内、`Access Counter Subsystem 170` 子框之外**，上方通过宽双向箭头连向 `L2 Caches 167`，左侧通过宽双向箭头连向位于 `GPU 139` 外框之外的直连本地显存 **`DRAMs 168`**（图面未单独另画一条绕开 `174` 的 `167 ↔ 168` 直连线，亦未直接画出从 `170` 到 `174` 的通知连线）。对照说明书 `col. 10 ll. 15-20` 与 `col. 12 ll. 3-12`，`GPU 139` 可包含 `Circular Buffer 174`，其配置为接收来自硬件计数器 `171, 172` 的超阈值通知并排队为缓冲条目 `175`，由控制电路 `176` 管理通知的接收、条目 `175` 的生成以及将通知传输至 `DRAMs 168` 及/或主机上的驱动程序（注：专利原文未进一步限定 `174` 的底层物理存储介质细节，也未披露水位线中断、轮询信号或具体读写指针电路；阅读 `FIG. 1F` 时亦不应将其底部连线误读为所有常规 `L2 ↔ DRAM` 访存数据都必须串行穿过 `174`）。

#### （2）跨卡显存压缩数据直传与目的端 `HSHUB` 在线硬件解压（`FIG. 1E` `Decompress 144` 与内部互连 `154`）

为了降低跨卡传输对高速链路的带宽占用，`US10430915` 在 **`HSHUB 142`** 内部展示了 **源端免解压直传压缩格式数据 + 目的端 `HSHUB` 入口硬件在线解压（`FIG. 1E`）** 的架构实施例：

![US10430915 FIG. 1E: 源 GPU 139(0) 直接经 High-Speed Data Link 150 传输压缩格式数据、由目的 GPU 139(1) 的 HSHUB 142(1) 内置 Decompress 144 在线解压的数据流图](images/US10430915/5_281_696_1220_1034_0.jpg)

*图解与原图核对（`US10430915 FIG. 1E`，`col. 9 l. 36 – col. 10 l. 8`）：*
1. **源端 `GPU 139(0)` 以压缩格式直发**：源端客户端电路 `Client 148(A)` / `148(B)`（可包括本地内存接口、缓存等子系统）经内部互连 `152` 向源端交叉开关 `XBAR 146(0)` 与 `HSHUB 142(0)` 发送压缩数据（Compressed data），**不在源端做解压**，直接以压缩格式（Compressed format）送上跨芯片 **`High-Speed Data Link 150`（如 `NVLink`）**，从而缩短传输时间并降低高速链路的整体带宽占用！
2. **目的端 `HSHUB 142(1)` 内嵌 `Decompress 144` 在线解压**：压缩格式数据抵达目的端 `GPU 139(1)` 的 **`HSHUB 142(1)`**（注：专利英文原稿 `col. 9 l. 51` 存在一处拼写笔误，误印作 `HSBUB 142(1)`，图面正确印为 `HSHUB 142(1)`），由内嵌在 `HSHUB 142(1)` 中的解压电路 **`Decompress 144`** 在线解压生成未压缩数据（Decompressed data），再经内部互连 `153` 送入目的端交叉开关 **`XBAR 146(1)`**！
3. **内部互连 `154` 与适配跨卡内存分区映射的可选未图示压缩器块（`col. 9 l. 55 – col. 10 l. 8`）**：观察 `FIG. 1E` 右下角——标号 **`154` 的引线指向连接 `XBAR 146(1)` 与目的端 `Client 148(D)` 之间的内部互连线（`internal interconnect 154`，原图中并未画出额外的压缩器方框）**。说明书 `col. 9 l. 67 – col. 10 l. 8` 对此补充了一个重要的可选实施例：**在一个实施例中，可在内部互连 `154` 上配置一个图中未示出的压缩器模块（*"a compressor block (not shown) may be disposed along internal interconnect 154"*）**，对途经数据执行压缩及/或解压缩，以便为 `XBAR 146` 映射到不同的内存分区（源地址与目的地址的内存分区映射在两颗 GPU 上可能不同）提供结构适配的数据！

#### （3）`Peer Aperture`（对等内存窗口）的本地 L2 缓存、回写合并与对等原子操作

除了硬件在线解压，专利还阐述了 `HSHUB 142 + High-Speed Data Link 150 (NVLink)` 相比传统 `PCIe` 互连配置在片上缓存与访存语义上的优势（`col. 10 l. 62 – col. 11 l. 3, col. 25 l. 61 – col. 26 l. 2`）：
- **远端 `Peer Aperture` 本地缓存与对等原子（Peer Atomics）**：不同于通常不同时支持对等窗口与对等原子操作组合的传统 PCIe 等标准互连配置，经 `High-Speed Data Link 150` 映射到对等 GPU 的内存区域（**`Peer Aperture`**）既允许将数据缓存在本卡本地缓存（如 **`L2 Caches 167`**）中，又支持通过高速数据链路 `150` 对 `Peer Aperture` 内存空间直接执行 **对等原子操作（Peer Atomic Operations）**！
- **本地 L2 回写策略合并小请求（Write-Back Coalescing）**：在一个实施例中，可将本地 `L2 Caches 167` 配置为对 **`Peer Aperture` 使用回写（`Write-Back`）策略**——在执行回写操作前先将多笔小请求或相邻请求在本地 L2 中合并（Coalesce），转化为更大块的高效跨卡传输（`col. 25 l. 61 – col. 26 l. 2`）！

```mermaid
flowchart LR
    subgraph OffChip["片外主机、对等处理器与本地显存"]
        PCI_DEV["CPUs / Peer Units 178"]
        NVL_DEV["CPUs / Peer GPUs 179<br/>(源端可直发压缩格式数据)"]
        DRAM["DRAMs 168 (直连本地显存)"]
    end

    subgraph OnChip["中生代 GPU 139 片上枢纽与计数架构示意 (综合 US10430915 FIGS. 1E-1F 与正文语义)"]
        HC["Hub Client(s) 162<br/>(如 Primitive Distributor 等专用单元)"]
        FBH["FBHUB 163 (帧缓冲枢纽)<br/>对接 System Interface 161 (PCIe)"]
        HSH["HSHUB 142 (高速互连枢纽)<br/>对接 High-Speed Data Link 150 (NVLink)<br/>目的端内嵌解压电路 Decompress 144"]
        ACS["Access Counter Subsystem 170<br/>对途经至少 142/163 的访存可见 (VA/PA, Pass, 如 64b Mask)<br/>171(0..C) (新 Pass 可复位) + 172(0..C) (新 Pass 不复位)"]
        XB["至少一张交叉开关 XBAR 165 / 146"]
        GPC["GPC(s) 166 / Clients 148"]
        L2["L2 Caches 167<br/>(支持 Peer Aperture 缓存与可选 Write-Back 合并)"]
        CB["Circular Buffer 174 (条目 175(0..D) + Control 176)<br/>排队通知并传送至 DRAMs 168 及/或驱动"]

        HC <--> FBH
        FBH <--> HSH
        FBH <-->|"双向耦合/可见"| ACS
        HSH <-->|"双向耦合/可见"| ACS
        HSH <-->|"解压后未压缩数据 & Peer Aperture 流量"| XB
        XB <--> GPC
        XB <-->|"内部互连 154 (可配未图示压缩/解压块适配分区映射)"| L2
        ACS -.->|"超阈值通知排队 (正文 col. 12 ll. 3-12 逻辑语义)"| CB
        L2 <-->|"FIG. 1F 图示耦合"| CB
    end

    PCI_DEV <-->|"PCIe 161"| FBH
    NVL_DEV <==>|"NVLink 150 (实施例 >=1 GB/s, 压缩直传 & Peer Atomics)"| HSH
    CB <-->|"FIG. 1F 图示耦合 / 通知传输"| DRAM
```

---

### 4.3 双枢纽可见硬件访问计数器（`Access Counter Subsystem 170`）：`171 / 172` 配对协同与异步预拷贝流水（结合 FIG. 1F, FIG. 1G）

为什么 `FIG. 1F` 将 **`Access Counter Subsystem 170`** 同时耦合在 `FBHUB 163` 和 `HSHUB 142` 右侧？说明书 `col. 11 ll. 11-13` 给出了明确的设计依据：`Access Counter Subsystem 170` 被配置为**对途经至少 `HSHUB 142` 与 `FBHUB 163` 的所有访问请求具备可见性（Visibility）**——这样既不会在片内 `GPC 166 ↔ XBAR 165 ↔ 本地 L2 167` 的纯本地访存闭环上串联额外关卡，又能完整观测经这两大枢纽进出的跨处理器远端访存流量。

#### （1）多维条件过滤与 `171(0..C)`（新 Pass 可复位）+ `172(0..C)`（跨 Pass 保留）配对计数器微架构

综合说明书 `col. 4 ll. 33-65`、`col. 11 l. 4 – col. 12 l. 12` 及 `col. 26 l. 3 – col. 27 l. 9`，`Access Counter Subsystem 170` 的硬件统计与驱动协同机制包含以下要点：
1. **虚实双模寻址与可编程地址范围/页面粒度**：硬件计数器 `171, 172` 可配置为在 **虚拟地址（Virtual addresses）** 或 **物理地址（Physical addresses）** 上工作，仅当请求地址落在为该计数器指定的可编程地址范围（或对应内存页，背景补充：工程常见页粒度如 `4 KB`、`64 KB` 或 `2 MB`）内且满足其他附加条件时才累加（或从初值递减）计数（`col. 4 ll. 42-56, col. 11 ll. 4-25`）。
2. **任意位宽通道掩码（如 `64-bit Channel Mask` 示例）与多维状态匹配**：除地址范围外，计数器状态信息还可包含当前请求计数、固定或可编程的阈值计数（`Threshold count`）、处理阶段（`Processing pass / Pass ID`）、上下文（`Context`）以及通道掩码（`Channel mask`）；其中子上下文（`Sub-context`）可关联特定执行线程实例，**通道掩码可包含任意数量的比特（`64 bits` 为原文给出的一个具体示例）**，用于按位包含或排除特定线程的访存计数（`col. 11 ll. 6-38, 49-51`）。
3. **配对计数器 `171(0..C)` vs. `172(0..C)` 的职责分工（`FIG. 1F` 右框，`col. 11 l. 39 – col. 12 l. 2`）**：
   - **主硬件计数器 `171(0)..171(C)`（识别特定 Pass 的预加载数据）**：与伴随计数器 `172` 在满足相同匹配条件（含匹配的 `Pass ID` 与地址范围）时递增；当收到不同的（新的）`Pass ID` 时，**`171` 可复位当前请求计数（*may reset the current request count*）**，从而精准识别与某一特定渲染/计算 Pass 相关、适合在该特定 Pass 开始前预先加载（Preloading / Pre-copy）的远端页！
   - **伴随硬件计数器 `172(0)..172(C)`（跨 Pass 持续监测迁移候选热页）**：**在收到新 `Pass ID` 时不复位当前请求计数（*is not reset upon receiving a new pass ID*）**，从而跨多个 Pass 持续监测高访问热度的地址页，将其识别为**从一颗 GPU 搬移至对等 GPU 的潜在候选页（*potential candidates to be moved*）**（注：专利并未将达阈值等同于无条件永久迁移；相反，说明书 `col. 26 l. 3 – col. 27 l. 9` 及 `FIG. 8` 专门披露驱动程序可周期性运行帧级对比实验，实测“预先拷贝”与“直接远端访问”的渲染耗时以动态择优）。
   - **计数器池替换与 `Circular Buffer 174` 通知传送（`Control 173` & `Control 176`，`col. 11 l. 46 – col. 12 l. 12`）**：当遇到新地址范围而计数器池 `171(0)..171(C)` 已无空闲项时，按替换策略（如最近最少使用 `LRU`）释放并重分配计数器；当计数达到固定或可编程阈值时，向驱动发出的通知可包含**计数器标识符（Counter ID）或其他标识信息（如地址范围、页号、页号范围，或 `col. 4 ll. 58-60` 示例的地址与渲染 Pass）**。`Circular Buffer 174` 接收来自 `171, 172` 的通知并排队为缓冲条目 `175(0..D)`，由控制电路 `Control 176` 管理条目生成并将通知传输至 `DRAMs 168` 及/或运行在 CPU 上的驱动程序。

#### （2）隐藏跨卡传输延迟的异步预拷贝时间线（`FIG. 1G`）

![US10430915 FIG. 1G: 基于访问计数器超阈值通知（Notification 186）在下一帧对应 Pass 之前调度异步预拷贝（Copy Operation 187）的流水线时序图](images/US10430915/7_244_620_1287_999_0.jpg)

*图解（`US10430915 FIG. 1G`，`col. 12 ll. 25-39`）：沿着横向时间轴 `Time 181` 观察时序 `180`——在第 0 帧 `Frame 182(0)` 执行 `Pass 184(0)` 期间，某远端页在主计数器 `171` 上的访问次数突破阈值，向 `Circular Buffer 174` 发出 **`Notification 186`**；驱动程序读取该通知后，无需打断当前帧执行，而是在第 1 帧 `Frame 182(1)` 的前端提前向后台拷贝引擎（Copy Engine）插入一笔异步 **`Copy Operation 187`**（配合信号量 Semaphore 同步），赶在第 1 帧对应的 **`Pass 184(1)`** 启动之前将该数据页静默搬入本地显存，让 `Pass 184(1)` 全程享受本地高带宽显存命中！*

---

### 4.4 内存分区内局部互连（`ROP 350 → L2 Xbar 365 → L2 360`）与多 GPU 混合互连拓扑（结合 FIG. 3B, FIG. 7B, FIG. 7C）

#### （1）`Memory Partition 280` 内部的 `L2 Xbar 365`（`FIG. 3B`）

将镜头推入内存分区内部，`US10430915` 的 **`FIG. 3B`** 揭示了一个在早期 `US9098383B1 FIG. 3B` 中未曾细画的分区级局部互连细节：

![US10430915 FIG. 3B: 内存分区（Memory Partition 280）内部微架构——明确展示介于 ROP 350（CROP 352 / ZROP 354）与 L2 360 之间的分区内 L2 Xbar 365](images/US10430915/10_285_403_1222_1447_0.jpg)

*图解与原图核对（`US10430915 FIG. 3B`，`col. 17 ll. 10-56`）：*
- **图示 ROP 通路与正文通用 L2 耦合关系**：在 `FIG. 3B` 图示的图形光栅化操作路径中，从 `From XBar 270` 进入 `ROP 350` 的流量由 **`ROP Manager 355`** 调度控制，分发给处理像素颜色压缩/混合的 **`CROP 352`** 与执行深度测试的 **`ZROP 354`**（原图右侧 `ZROP 354` 还单独引出了一条直通 `To XBar 270` 的返回箭头）。与此同时，说明书 `col. 17 ll. 30-31` 亦明确指出 **`L2 cache 360` 耦合至 `memory interface 370` 与 `XBar 270`**（*"The L2 cache 360 is coupled to the memory interface 370 and the XBar 270"*，因此不应将 `FIG. 3B` 仅重点描绘的 ROP 入口路径解读为所有普通计算/全局内存读写都必须先经过 `ROP 350` 处理）。
- **分区内 `L2 Xbar 365`**：在 `ROP 350`（`CROP 352` 与 `ZROP 354`）与片上二级缓存 **`L2 360`** 之间，硬件专门设置了一级分区内交叉开关 **`L2 Xbar 365`**（*"The CROP unit 352 and the ZROP unit 354 are coupled to the L2 cache 360 via an L2 XBar 365"*，`col. 17 ll. 54-56`），由 `L2 360` 向右返回 `To XBar 270` 或向下经 `Memory Interface 370` 访问外部显存 `To Memory 204`（注：该专利背景通用框图 `FIGS. 2-4` 沿用了 6 分区 GDDR5、`SM 340` 含 192 Cores 与 `64 KB` Shared/L1 的基准模板，同时明确展示了分区内 `L2 Xbar 365` 这一局部交换层）。

#### （2）`High-Speed Link 150` + `PCIE 710` 的多 GPU 混合互连拓扑（`FIGS. 7B, 7C`）

当多颗具备 `FBHUB 163` 与 `HSHUB 142` 的 GPU 组建多卡系统时，外部拓扑如何与片上双枢纽一一对应？专利 **`FIG. 7B`** 与 **`FIG. 7C`** 给出了两种典型的 4-GPU 混合互连构型：

![US10430915 FIG. 7B: 4-GPU 系统 702 混合拓扑——全员共享 PCIE 710 控制/主机网，同时由两条独立 High-Speed Link 150(0) 与 150(1) 构成两组双卡高速对等域](images/US10430915/14_351_1272_1092_788_0.jpg)

![US10430915 FIG. 7C: 4-GPU 系统 704 混合拓扑——全员共享 PCIE 710 的同时，4 颗 GPU 共同接入统一的 High-Speed Link 150 高速互连域](images/US10430915/15_375_928_937_669_0.jpg)

*图解与原图核对（`US10430915 FIGS. 7B & 7C`，对照未嵌入的双卡基础图 `FIG. 7A` `700`，`col. 24 l. 26 – col. 25 l. 29`）：*
- **控制/主机底网（`PCIE 710` $\leftrightarrow$ 各卡 `FBHUB 163`）**：无论是 `FIG. 7B` 还是 `FIG. 7C`，全部 4 颗 `GPU 139(0)..139(3)` 均挂载在共享的 `PCIE 710` 接口上；说明书 `col. 24 l. 63 – col. 25 l. 18` 指出，在一个实施例中 `PCIE 710` 还耦合至一颗**图中未画出的主机处理器 `CPU (not shown)`** 以运行 GPU 驱动程序、下发命令流及提供跨异构高速域时的通信路径。
- **高速数据专网（`High-Speed Link 150` $\leftrightarrow$ 各卡 `HSHUB 142`）**：在 `FIG. 7B`（系统 `702`）中，`GPU 139(0)` 与 `139(1)` 通过 `High-Speed Link 150(0)` 配对直连，`GPU 139(2)` 与 `139(3)` 通过 `High-Speed Link 150(1)` 配对直连（跨对之间走 `PCIE 710`）；而在 `FIG. 7C`（系统 `704`）中，全部 4 颗 `GPU 139(0..3)` 共同接入同一张高速互连网 **`High-Speed Link 150`**（注：原图框内印为 `High-Speed Link 150`，说明书 `col. 25 l. 11` 文字记作 `150(0)`），从而为在 4 颗对等 GPU 之间按系统与驱动配置部署前文 `4.2 ~ 4.3` 节所披露的压缩/未压缩跨卡传输、页面拷贝/搬移与访问计数通知方法（如方法 `100 / 110 / 120`）提供了统一的高速互连拓扑基础。

---

### 4.5 承上启下的双线演进坐标：对照第 5 章（双分区伙伴 L2）与第 9 章（多 Dielet 三类 XBAR）

把本章 `US 10,430,915 B2`（2018 年 1 月申请）放进整部十七年演进史中审视，它在功能架构上串联起了两条清晰的演进线索：
1. **对照紧随其后的第 5 章（`US 10,915,445 B2`，2018 年 9 月申请，同为 Wishwesh Anil Gandhi 参与发明）**：
   在本章 `FIG. 1F` 中，片上主交叉开关示意为单框 `XBAR 165`（正文留有“至少一张交叉开关”的弹性表述）。8 个月后提交的 `US 10,915,445 B2` 同样采用 `HSHUB + FBHUB` 的高低速双枢纽分工，并进一步将芯片内部显式建模为**拆分的左右两张局部交叉开关 `112-1 / 112-2`**，让分区内的 `L2 Cache 460` 向跨分区方向引出点对点 **`Dedicated Connection 135`**；而且两份专利在“避免跨互连域同步复杂的显存压缩元数据、通过远端入口硬件解压或源端 `POC` 解压传输未压缩数据”的设计取向上高度契合！
2. **对照第 9 章（`US 12,645,596 B2`，2024–2026 多 Dielet 架构）**：
   本章展示的 **`HSHUB + FBHUB + Access Counter`** 组合，在六年后的多 Dielet GPU 专利中展现出更精细的跨片分工形态——`HSHUB` 细分为面向 NVLink 的 **`HSHUBNVL 120`** 与面向 Chip-to-Chip 的 **`HSHUBC2C 122`**，经由 **`HXBAR 108`** 衔接各裸片粒的 `MXBAR 106`；`FBHUB` 与 `MMU` 通过额外的片间交叉开关 **`CXBAR 112`** 跨片通信；而单芯片双列 `Access Counter Subsystem 170` 则可对照多 Dielet 架构中每颗 Dielet 独立设置、支持 `MIG` 虚拟引擎查表（`VEID → IBP` `LUT`）与跨片防竞态 `Bind / Ack` 同步的 **`Access Counter 118`**！

---

## 第 5 章：【中生代演进·下（2018–2021）】拆分交叉开关、高带宽伙伴 L2 缓存与片上一致性互连（基于 US 10,915,445 B2）

在上一章 `US 10,430,915 B2` 展示了片上外设接口向 **`FBHUB + HSHUB` 高低速双枢纽** 的分化并打通跨卡高速压缩/计数链路之后，中生代架构师紧接着将重心投向了芯片内部——到 2018 年前后，单芯片已经全面步入高带宽堆叠显存（`HBM2`）、高速 `NVLink`（正文实施例为 6 链路双向 `300 GB/s`）以及初代张量核心（`Tensor Core`）蓬勃发展的时期。计算单元与显存切片数量成倍增加，单颗大芯片上的单体全局交叉开关（Monolithic Crossbar，如上一章 `FIG. 1F` 单框示意的 `XBAR 165`）开始面临严重的拥塞墙与物理版图布局束缚。

2018 年 9 月提交、2021 年 2 月授权的中生代关键过渡专利 **`US 10,915,445 B2`（Coherent Caching of Data for High Bandwidth Scaling）**，正是连接“早期单体全局交叉开关（2009–2010）”与“近期双 `uGPU` 纵横立体双网（2022–2024）”的核心拼图。它正面回答了一个决定现代大芯片分区走向的架构之问：**当我们不得不把单芯片的计算核心与交叉开关拆分为左右两个分区（`Processor 105-1 + Crossbar Network 112-1` 与 `Processor 105-2 + Crossbar Network 112-2`）时，如何在避免跨区流量挤爆顶层互连或放大全局交叉开关规模的前提下，同时兼顾“每个分区的本地高带宽低延迟缓存访问”与“全芯片对同一内存地址的硬件数据一致性（Coherency）”？**

---

### 5.1 设计动机：单体全局交叉开关的拥塞与版图死结，以及传统分布式 L2 的“单分片缓存锁定”

在 `US10915445` 的 `BACKGROUND` 与 `DETAILED DESCRIPTION` 开篇（`col. 1 ll. 15-35, col. 2 ll. 18-43`）中，发明人一针见血地剖析了传统分布式二级缓存在核心规模与带宽持续扩张时撞上的三堵物理硬墙：

1. **传统分布式缓存的“单分片归属锁定”（Home-Slice-Only Caching Limitation）**：
   在传统多处理单元处理器中，虽然分布式缓存由多个缓存分片组成、每个缓存分片直接耦合一个本地内存分片（Slice of local memory），但 **只有直接耦合该本地内存分片的那个缓存分片，才有资格缓存存储在该内存分片中的数据**（`col. 1 ll. 19-22`）。这意味着全芯片任何一个处理单元想读写该内存分片的数据，都必须横跨共享交叉开关去访问那个唯一的归属缓存分片。
2. **共享交叉开关拥塞锁死计算核心扩展上限（Crossbar Congestion Ceiling）**：
   所有处理单元都通过同一套共享交叉开关访问各分布式缓存分片与内存分片；随着处理单元与访存带宽需求增长，交叉开关上的流量拥塞直接限制了处理器内可继续增加的处理单元数量（`col. 1 ll. 23-28`）。（从跨代架构演进视角补充审视：若试图靠单纯扩大单级全连接交叉开关的输入端口 $N$ 与输出端口 $M$ 来缓解拥塞，交叉矩阵复杂度又会按 $O(N \times M)$ 急剧膨胀。）
3. **高频时序与面积约束下的物理版图（Physical Floorplan）死结**：
   为了在高速高频下工作（最小化交叉开关内部金属连线长度）并最小化交叉开关占用的裸片面积（Die area），传统架构要求所有缓存分片在物理版图上必须紧挨着交叉开关集中排布（`col. 1 ll. 28-33`），这在大尺寸裸片与外围多堆栈 HBM 布局下造成了极高的版图规划阻力。

为此，`US10915445` 提出了 **“双分区拆分交叉开关 + 跨区伙伴 L2 缓存集（Partner Cache Set）+ 片上点对点专用连接（`Dedicated Connection 135`）+ 非对称 `POC/LCN` 一致性协议”** 的四位一体解法（`Abstract, col. 2 ll. 20-43, col. 9 ll. 1-12`）：
- 将子系统拆分为各自拥有独立局部交叉开关（`112-1`、`112-2`）的左右处理器分区（`105-1`、`105-2`），控制单个交叉开关的端口规模；
- 将不同分区内的分布式缓存（在 GPU 实施例中即为 `L2 Cache 460`）配对组织为 **伙伴缓存集（Partner Sets）**，打破“只有直连缓存才能缓存对应内存分片”的铁律，允许远端分区的伙伴缓存也能合法缓存对侧内存分片的数据；
- 在伙伴缓存集内部拉设不经过共享交叉开关与 `HSHUB` 的片上 **专用连接（`Dedicated Connection 135`）** 直接传输数据与一致性命令——既分流了共享交叉开关拥塞以允许增加处理单元数量，又让伙伴缓存之间无需借道交叉开关通信，显著提升了芯片物理版图（Floorplan）的排布自由度！

---

### 5.2 双分区系统与 PPU 硬件连接拓扑（结合 FIG. 1A, FIG. 1B, FIG. 3, FIG. 4A, FIG. 4B, FIG. 5A）

我们沿着专利从抽象子系统（`FIGS. 1A-1B`）到具体并行处理单元 GPU 落地实现（`FIGS. 3, 4A, 4B, 5A`）的脉络，逐层拆解中生代架构的硬件拓扑。

#### （1）双处理器分区、`Crossbar 112-1/112-2`、`HSHUB / FBHUB` 与两类跨区访存路径（`FIG. 1A`）

![US10915445 FIG. 1A: 包含双处理器分区（105-1 / 105-2）、拆分交叉开关（112-1 / 112-2）、伙伴缓存直连与 HSHUB / FBHUB 的子系统 100 拓扑](images/US10915445/2_209_347_1358_1667_0.jpg)

*图解与原图视觉核对（`US10915445 FIG. 1A`，`col. 2 l. 44 – col. 3 l. 29`）：*

1. **左右对称的双处理器分区（`Processor 105-1` 与 `Processor 105-2`）**：
   - 子系统 `100` 包含两个虚线框标出的处理器分区 `Processor 105-1` 与 `Processor 105-2`（根据 `col. 2 ll. 62-64` 与 `col. 18 ll. 31-40`，这些单元可制造在 **同一块单裸片 `single die` 和/或单一封装 `single package` 平台** 之上）。
   - 每个处理器分区 `105` 内部拥有多个计算处理单元 **`Processing Unit 110`**（图中每侧示意画出 4 个）、一张分区内共享的交叉开关网络 **`Crossbar Network 112`（`112-1` 或 `112-2`）** 以及多个分布式缓存分片 **`Cache 115`**（图中每侧示意画出 6 个——直观印证了正文 `col. 2 ll. 48-50` 所述的 **“`Cache 115` 的数量不必等于 `Processing Unit 110` 的数量”**）。
   - **原图细节核对**：① 每个 `Cache 115` 还直接耦合一个本地内存分片 `Local Memory Slice 120`——正如正文 `col. 3 ll. 4-5` 显式注明（*"not shown in FIG. 1A"*），该本地内存分片在 `FIG. 1A` 中省略未画，留待 `FIG. 1B` 展开；② 注意 `Crossbar Network 112-1` 与 `112-2` 竖条底部的两条弯曲黑线是无箭头的**图号指示引线**，并非连入 `FBHUB` 的信号箭头。
2. **顶层 `HSHUB` 与底层 `FBHUB` 的高低速枢纽职责分离（`col. 2 ll. 50-65`）**：
   - **`HSHUB`（高速互连枢纽）**：通过顶部两条垂直双向箭头分别接入 `Crossbar Network 112-1` 与 `112-2`，负责将子系统 `100` 耦合至多子系统中的其他子系统、CPU 及系统内存，同时也充当跨分区共享互连通道（`inter-processor network`，`col. 4 l. 11`）。**在一个实施例中，`HSHUB` 为 `NVLink` 高速互连**（`col. 2 ll. 55-56`）。
   - **`FBHUB`（帧缓冲/主机与低带宽外设枢纽）**：在 `FIG. 1A` 图面最左侧通过一条粗黑双向折线与顶层 `HSHUB` 相连，向下通过垂直双向箭头耦合 **`System and/or Host Memory 122`（系统或主机内存）**。**在一个实施例中，`FBHUB` 为 `PCIe` 端点实现**，将处理器 `105` 的内存系统连接至 PCIe，同时还**为 GPU 内各种不需要高带宽即可满足性能要求的客户端 IP 模块（例如视频解码 `video decode`）提供单一连接接入点**（`col. 2 ll. 56-62`——把低速外设 IP 收口到 `FBHUB`，避免侵占核心计算交叉开关端口！）。
3. **`Home Memory` vs. `Remote Memory` 与跨分区访问的两条物理路径（`col. 3 ll. 7-29`）**：
   - 在双分区架构下，耦合于 `Processor 105-1` 各缓存的本地内存分片 `120-1` 是 `105-1` 的 **归属内存（`Home Memory`）**，而耦合于对侧 `Processor 105-2` 的内存分片 `120-2` 则是 `105-1` 的 **远端内存（`Remote Memory`）**（反之亦然；原文指出归属/本地属性相对于请求的源与目的端定义）。
   - 当 `Processor 105-1` 内的某个 `Processing Unit 110` 需要访问对侧 `Processor 105-2` 耦合的远端内存分片 `120-2` 时，专利对比了两条截然不同的通路：
     - **路径一（绕行共享互连 `Shared Connection`）**：`PU 110 (105-1) -> Crossbar Network 112-1 -> HSHUB -> Crossbar Network 112-2 -> Cache 115 (105-2) -> Local Memory Slice 120-2`——一笔跨区访存同时占用左右两张交叉开关与顶层 `HSHUB`；
     - **路径二（伙伴缓存集 + 专用直连 `Dedicated Connection`）**：注意 `FIG. 1A` 中央横跨左右处理器虚线边界的 **6 条水平双向直连箭头**！左右两侧的 `Cache 115` 被一对一（或多路）配对为 **伙伴缓存集（Partner Sets）**。`105-1` 中的 `PU 110` 只需经本区 **`Crossbar Network 112-1` 访问本区伙伴 `Cache 115-1`**，即可由 `115-1` 通过片上点对点专用连接直接向对侧伙伴 `Cache 115-2` 拉取或穿透写入数据，**完全不访问对侧 `Crossbar Network 112-2` 与顶层 `HSHUB`**（`col. 3 ll. 23-29, Claims 1 & 17`）！

```mermaid
flowchart LR
    subgraph P1["左分区 Processor 105-1"]
        PU1["Processing Unit 110"]
        XB1["Crossbar Network 112-1"]
        C1["Cache 115-1 (对 Slice 120-1 为 POC / 对 Slice 120-2 可建 LCN)"]
        M1["Local Memory Slice 120-1 (105-1 的 Home Memory)"]
        PU1 <--> XB1
        XB1 <--> C1
        C1 <--> M1
    end

    HSHUB["HSHUB (例如 NVLink: 跨分区/跨子系统共享通道)"]
    FBHUB["FBHUB (例如 PCIe + 视频解码等低带宽 IP 单点接入) <--> System/Host Memory 122"]

    subgraph P2["右分区 Processor 105-2"]
        C2["Cache 115-2 (对 Slice 120-2 为 POC / 对 Slice 120-1 可建 LCN)"]
        XB2["Crossbar Network 112-2"]
        PU2["Processing Unit 110"]
        M2["Local Memory Slice 120-2 (105-1 的 Remote Memory)"]
        C2 <--> XB2
        XB2 <--> PU2
        C2 <--> M2
    end

    XB1 <-.->|"路径一 (绕行共享连接): 112-1 -> HSHUB -> 112-2"| HSHUB
    HSHUB <-.-> XB2
    HSHUB <--> FBHUB
    C1 <==>|"路径二 (核心发明): 片上点对点 Dedicated Connection 135<br/>直接传输数据与一致性命令 (LCN 读命中零跨区传输，写命中仍经 135 更新归属 POC)"| C2
```

#### （2）伙伴缓存集（Partner Cache Set）内部结构与 `Dedicated Connection 135`（`FIG. 1B`）

把 `FIG. 1A` 中央任意一对跨区相连的伙伴缓存放大，就是专利 **`FIG. 1B`** 展示的微架构：

![US10915445 FIG. 1B: 通过专用连接（Dedicated Connection 135）直接耦合的伙伴缓存对（Cache 115-1 与 Cache 115-2）内部结构](images/US10915445/3_211_477_1349_1365_0.jpg)

*图解与原图核对（`US10915445 FIG. 1B`，`col. 3 ll. 30-65`）：*
- 左侧虚线框 **`Cache 115-1`** 位于 `Processor 105-1` 内，右侧虚线框 **`Cache 115-2`** 位于 `Processor 105-2` 内（注：专利英文原稿 `col. 3 l. 36` 将右侧处理器误印作 `processor 1105-2`，结合上下文即为 `processor 105-2`）。在一个实施例中，每个缓存仅归属于单一伙伴集（`col. 2 ll. 35-36`），每个伙伴集拥有独立的专用连接或专用伙伴传输网络（`dedicated partner transfer network`）。
- 每个伙伴缓存 `115` 内部均由三大核心硬件模块构成：
  1. **`Cache Line Storage 118`（`118-1` / `118-2`，缓存行存储器）**：存放多条物理缓存行数据，向下通过双向虚线箭头直接耦合各自归属的 **`Local Memory Slice 120-1` / `120-2`**；
  2. **`Cache State 125`（缓存状态存储器）**：记录 `Cache Line Storage 118` 中每一条缓存行的分配状态、一致性角色（`POC` 或 `LCN`）以及共享状态（`shared` 或 `not shared`）；**在一个实施例中，`Cache State 125` 包含一个用于追踪共享 `LCN` 缓存行的 $n$ 路组相联缓冲器（`n-way associative buffer`）**（`col. 6 ll. 39-41`）；
  3. **`Cache Interface 130`（缓存接口）**：双面收发枢纽——向外侧通过一进一出两条单向箭头接入本分区的 **`Crossbar Network 112-1` / `112-2`** 服务本区处理单元；向内侧通过虚线椭圆圈出的一左一右两条单向箭头——即片上点对点 **`Dedicated Connection 135`（专用连接）**——与伙伴缓存的 `Cache Interface 130` 直接收发数据与一致性控制命令！

#### （3）在中生代 GPU（`PPU 300`）微架构中的落地锚点（`FIGS. 3, 4A, 4B, 5A`）

那么，上面抽象的 `Processor 105`、`Crossbar Network 112`、`Cache 115` 与 `Dedicated Connection 135` 落到真实的英伟达 GPU 芯片里究竟对应哪些具体硬件？专利在 `col. 9 l. 14 – col. 17 l. 41` 及 **`FIGS. 3, 4A, 4B, 5A`** 中给出了明确无误的对应关系：

![US10915445 FIG. 3: 集成 NVLink 310、Hub 330、C 形 XBar 370 与 HBM2 内存分区单元 380 的中生代 PPU 300 顶层框图](images/US10915445/7_220_279_1331_1794_0.jpg)

![US10915445 FIG. 4B: 内存分区单元（Memory Partition Unit 380）内部结构——明确展示 L2 Cache 460 右侧引出的 Dedicated Connection 135](images/US10915445/9_217_283_1352_1613_0.jpg)

*图解（对照 `US10915445 FIGS. 3, 4B` 及下方的 `FIGS. 4A, 5A`）：*
1. **顶层枢纽与显存的跨代功能对照（对比早期第 2.2 节 `US9098383B1 FIG. 2`）**：
   - 在 **`PPU 300`（`FIG. 3`）** 中，除了连接主机 PCIe 总线 `302` 的 `I/O Unit 305` 以及 `Front End 315 -> Scheduler 320 -> Work Distribution Unit 325` 控制链外，左侧正式纳入了高速 **`NVLink 310`**（说明书 `col. 18 ll. 47-53` 描述了单链路双向各 `25 GB/s`、6 链路总计 `300 GB/s` 的实施例，同时显式注明 `FIG. 5B` 图面为每颗 `PPU 300` 绘出了 5 个 `NVLink 310` 接口；支持 CPU-PPU 缓存一致性与直接访问 CPU 页表的地址转换服务 `ATS`，且其协议既可用于片间物理 NVLink 亦可用于片上/裸片内互连，`col. 18 ll. 25-65`）以及接入 **`XBar 370`** 的片上 **`Hub 330`**！
   - 底部 `Memory Partition Unit 380(U)` 耦合的本地显存 `Memory 304(Y)` 在一实施例中配置为同封装集成的 **`HBM2` 高带宽堆叠显存**（例如每对分区单元 `380` 共享 1 个 1024-bit 位宽的 HBM2 接口，即 $Y = U/2$，示例 $Y=4$ 个 HBM2 堆栈，支持 `SECDED ECC`、`CPU-PPU` 统一虚拟内存页迁移以及拷贝引擎硬件缺页中断处理，`col. 13 l. 31 – col. 14 l. 13`）。
2. **`Cache 115` 的精确身份锁定——`Memory Partition Unit 380` 内的 `L2 Cache 460`（`FIG. 4B`）**：
   - 请聚焦 **`FIG. 4B`**！在 `Memory Partition Unit 380` 内部，包含处理像素混合与颜色压缩/深度测试的 `ROP 450`、片上共享二级缓存 **`L2 Cache 460`** 以及耦合 `Memory 304` 的 `Memory Interface 470`。
   - **注意 `FIG. 4B` 右侧穿出 `Memory Partition Unit 380` 外框的那一进一出两条水平单向箭头**——图面直接标注为 **`Dedicated Connection 135`**！说明书 `col. 14 ll. 27-33` 对此一锤定音：
     > *“In an embodiment, the L2 cache 460 is a cache 115 and a dedicated connection 135 couples one or more of the L2 caches 460 together forming a partner cache set. Transmitting data through the dedicated connection 135 within a partner cache set reduces the data traffic on the XBar 370 (crossbar network 112) that is shared by the L2 caches 460 within a PPU 300 (processor 105).”*
     > （在一个实施例中，**`L2 Cache 460` 即为缓存 `115`**，且 **`Dedicated Connection 135` 将一个或多个 `L2 Cache 460` 耦合在一起构成伙伴缓存集**。在伙伴缓存集内通过 `Dedicated Connection 135` 传输数据，减少了由 `PPU 300`［处理器 `105`］内各 `L2 Cache 460` 共享的 `XBar 370`［交叉开关网络 `112`］上的数据流量。）

![US10915445 FIG. 4A: 中生代 GPC 350 内部结构（已出现包含 MPC 430 与 SM 440 的 DPC 420 层级）](images/US10915445/8_221_338_1341_1612_0.jpg)

![US10915445 FIG. 5A: 中生代 SM 440 内部结构（含初代 Tensor Core 核心群 550 与 128KB 统一 Shared Memory/L1 Cache 570）](images/US10915445/10_253_265_1296_1843_0.jpg)

3. **计算簇 `GPC 350`（`FIG. 4A`）与 `SM 440`（`FIG. 5A`）的时代过渡坐标**：
   - 观察 **`FIG. 4A`**：对比 2009 年的 `GPC 208`（第 2.2 节 `FIG. 3A`），中生代 `GPC 350` 内部已经演化出了包含 **M-Pipe 控制器 `MPC 430`**、图元引擎 `435` 与多个 `SM 440` 的数据处理簇 **`DPC 420(V)`** 以及工作分发交叉开关 `WDX 480` 与 `MMU 490`；但对比 2022 年的 `GPC 1050`（第 6.2 节 `US12020035 FIG. 11A`），此时 `SM 440` 下方尚未挂载张量内存访问单元 `TMAU 112`，GPC 内部也尚未开辟跨 SM 直连的 `GXBAR`！
   - 观察 **`FIG. 5A`**：在 `SM 440` 内部，`Core 550(L-1)` 实施例中已正式配备 **8 个初代 `Tensor Cores`**（执行 $4 \times 4 \times 4$ FP16 输入 / FP32 累加矩阵乘加，配合 64 个 FP32、64 个 INT32 与 32 个 FP64 核心，`col. 15 l. 65 – col. 16 l. 26`），软件层已引入支持跨线程块屏障同步的 **Cooperative Groups** 编程模型（`col. 15 ll. 12-40`），底部的 L1 数据缓存与共享内存也已合并为 **`128 KB` 统一 `Shared Memory/L1 Cache 570`**（`col. 16 l. 53 – col. 17 l. 7`）。然而，说明书 `col. 14 ll. 22-24` 明确指出此时的本地 L1/共享内存仍是 **专属于单个特定 `SM 440` 的私有存储（`private memory that is dedicated to a particular SM 440`）**——这恰恰解释了为什么在中生代，跨核心/跨分区的数据共享主战场集中在 **L2 层面的伙伴缓存集与 `Dedicated Connection 135`**！

---

### 5.3 核心一致性机制：`POC`（一致性锚点）与 `LCN`（本地缓存节点）的角色法则与状态空间

既然允许左分区 `Cache 115-1` 直接把右分区 `Local Memory Slice 120-2` 的数据缓存下来，同一份内存地址在片上就可能同时存在两份（或多份）L2 缓存副本。`US10915445` 没有采用传统多核 CPU 昂贵笨重的全芯片广播侦听（Snooping）或复杂多态目录协议，而是围绕伙伴缓存集与 `Dedicated Connection 135` 量身定制了一套极简高效的 **`POC / LCN` 非对称一致性机制**（`col. 3 l. 39 – col. 5 l. 13, col. 8 ll. 48-67`）。

#### （1）精确理解“地址归属锁定”与“物理缓存行角色动态切换”的双重法则

阅读本专利时，最关键的是分清 **“针对特定内存地址的归属规则”** 与 **“针对物理缓存行槽位的动态角色切换”** 这两个互补维度：

1. **维度一（对给定内存地址：归属决定谁能当 `POC`、谁只能当 `LCN`）**：
   - **`POC`（Point of Coherence，一致性锚点）**：要被指定为某块数据的 `POC`，**该缓存必须直接耦合至存储该数据的那个本地内存分片 `Local Memory Slice 120`**（或者对于未直接耦合至子系统 `100` 的外部内存区域，按虚拟或物理地址范围划分 **内存窗口 `Memory Aperture`**，被指定为该窗口唯一 **归属内存 `Home Memory`** 的那个缓存，`col. 3 ll. 44-46, col. 4 ll. 48-64`）。对于本地内存分片中每一个缓存行大小的数据块，**全系统最多只能配置唯一一个 `POC` 缓存行**（`col. 4 ll. 1-2`），且 **`POC` 缓存行始终与本地内存 `120` 保持一致**（`col. 4 ll. 23-24`）。
   - **`LCN`（Locally Cached Node，本地缓存节点，原文 `col. 3 l. 41` 写作 *locally cached node*）**：伙伴缓存集中**未直接耦合**至该数据所属本地内存分片（即该地址对其而言属于 `Remote Memory`）的任何伙伴缓存，在缓存该远端数据时**绝不能被指定为 `POC`，而必须被指定为从属于对应 `POC` 缓存行的 `LCN`**（`col. 3 ll. 46-55`）。**`LCN` 缓存行始终与伙伴集内对应的 `POC` 缓存行保持一致**（`col. 4 ll. 24-28`）。有了 `LCN` 缓存行，本分区处理器**读命中时无需任何跨区传输**即可直接从本地伙伴 L2 返回远端内存数据，**写命中时则在更新本地 `LCN` 的同时经 `Dedicated Connection 135` 更新归属伙伴 `POC`**——无论读写均无需穿越顶层 `HSHUB` 和包含该 `POC` 的对侧处理器 `Crossbar Network 112`（`col. 3 ll. 55-59, Claims 1 & 10`）。
2. **维度二（对 `Cache Line Storage 118` 中的物理缓存行槽位：`POC` 与 `LCN` 动态自由切换）**：
   - 虽然给定内存地址的归属侧固定，但每个伙伴缓存 `Cache Line Storage 118-1 / 118-2` 内部的 **任意一个物理缓存行槽位（Physical cache line）都可以在 `unallocated`、`POC` 与 `LCN` 之间动态切换角色**（`col. 4 ll. 29-38, FIG. 1C step 170`）！
   - 当 `Cache 115-1` 的某个物理缓存行装载本区 `Slice 120-1` 的数据时，其 `Cache State 125` 设为 `POC`；当后续工作负载转向访问对侧分区热点数据、该物理缓存行经 `Dedicated Connection 135` 被写入来自 `Slice 120-2` 的远端数据时，该物理缓存行的 `Cache State 125` **当场由 `POC` 动态切换为 `LCN`**！
   - **容量配额弹性控制（`col. 4 ll. 29-38`）**：在一个实施例中，缓存内分配为 `POC` 或 `LCN` 的物理缓存行数量**没有任何上限限制**（最高可占满 `118` 的全部物理行数，完全随访存局部性自适应浮动）；在另一个实施例中，可通过 **可编程阈值（Programmable value）** 分别限制每个缓存中允许分配为 `POC` 和允许分配为 `LCN` 的最大行数，避免远端 `LCN` 镜像过度挤占本地 `POC` 缓存空间。

#### （2）`Cache State 125` 的四态编码与追踪结构

综合说明书 `col. 3 l. 39 – col. 4 l. 28` 与 `col. 6 ll. 14-46`，`Cache State 125` 为每条物理缓存行维护的状态空间可归纳为以下 4 种精确状态：

| 物理缓存行状态名称 | `Cache State 125` 三元组编码 | 缓存的数据归属与一致性锚定对象 | 伙伴缓存副本关系与读写/通信特征 | 出处标注 |
| :--- | :--- | :--- | :--- | :--- |
| **1. 未分配 / 已失效**<br>(`Unallocated / Invalid`) | `unallocated`（非 `POC` 且非 `LCN`；或 `LCN` 被置为 `not shared / invalid` 后待重分配） | 无有效缓存数据（失效行严禁用于服务任何读写请求）。 | 可在后续缓存未命中（Cache Miss）时被重新分配为本区地址的 `POC` 或远端地址的 `LCN`。 | `col. 3 ll. 63-64, col. 6 ll. 34-38` |
| **2. 独占一致性锚点**<br>(`POC - Not Shared / Exclusive`) | `{allocated, POC, not shared (sharing state invalid)}` | 缓存本区 `Home Memory`（直连 `Slice 120` 或归属 `Aperture`），与本地内存保持一致。 | **独占态（Exclusive）**：伙伴缓存中没有任何关联的 `LCN` 副本；本区处理器命中读写该行时，**`Dedicated Connection 135` 上零通信、且写操作无需更新状态**！ | `col. 3 ll. 60-61, col. 4 ll. 17-20, col. 6 ll. 15-19` |
| **3. 共享一致性锚点**<br>(`POC - Shared`) | `{allocated, POC, shared}`（在一可选实施例中可附带共享 `LCN` 数量计数 `count`，及可选 $n$ 路组相联追踪缓冲项） | 缓存本区 `Home Memory`，与本地内存保持一致。 | 伙伴集中至少有 1 个伙伴缓存持有与该行共享的 `LCN` 副本；若归属侧向该 `POC` 写入，经 `135` 发 `invalidate` 使共享 `LCN` 失效并将该 `POC` 更新为 `not shared`（在一可选实施例中，收齐等于 `count` 的 `ACK` 后更新为 `not shared`）。 | `col. 3 ll. 60-61, col. 6 ll. 3-46, Claim 6` |
| **4. 本地缓存节点副本**<br>(`LCN - Shared`) | `{allocated, LCN, shared}`（指示与伙伴集内对应 `POC` 缓存行保持一致） | 缓存对侧分区的 `Remote Memory`，锚定伙伴缓存中的对应 `POC` 缓存行。 | 本区读请求直接本地命中返回（零跨区流量）；**本区写请求在写入该 `LCN` 的同时经 `135` 向伙伴 `POC` 发送写命令穿透更新（保持 `LCN` 有效）**；收到 `POC` 失效命令则作废释放。 | `col. 3 ll. 62-63, col. 4 ll. 24-28, col. 5 ll. 49-60` |

#### （3）两项贴近 GPU 实战的可选架构实施例：按窗口开关 `LCN` 与压缩数据“POC 解压后传 LCN”

除了基础四态外，专利还针对 GPU 真实内存系统披露了两项可选架构实施例：
1. **按内存窗口（`Memory Aperture`）精细开关 `LCN` 分配（`col. 4 l. 65 – col. 5 l. 13, col. 8 ll. 13-31, Claim 13`）**：
   并非所有远端内存数据都值得在本地伙伴 L2 分配 `LCN` 缓存行（例如只读一次的流式数据若分配 `LCN` 反而会冲刷掉高复用热点数据）。因此在实施例中支持按 `Memory Aperture` 配置**启用或禁用 `LCN` 缓存**：对于禁用 `LCN` 的窗口，发起端缓存 `115-1` 未命中时依然走低延迟的 **`Dedicated Connection 135`** 向归属伙伴缓存 `115-2` 转发请求并取回数据交付给本区处理单元，但 **`115-1` 不在本地分配 `LCN` 缓存行存储该数据**！
2. **显存压缩数据的非对称处理实施例——压缩元数据留守 `POC`、`LCN` 存放解压后的未压缩数据（`col. 8 ll. 48-60, Claims 14-15`）**：
   现代 GPU（如第 4.4 节 `ROP 350` 与本章第 5.2 节 `ROP 450`）广泛采用无损显存压缩，存储在内存中的数据可能需要 **压缩元数据（Compression meta-data）** 才能解压并参与运算。如果让远端 `LCN` 也存压缩数据，就不得不跨分区同步压缩元数据。与第 4.2 节跨卡传输时在接收入口 `HSHUB` 在线解压的设计思路相呼应，本专利在一系列可选实施例中给出了简洁的片内处理方案（`col. 8 ll. 48-60` 连续以 *"In an embodiment"* 界定，并对应从属权利要求 `Claims 14-15`）：**在一个实施例中，为每个 `POC` 缓存行存储的压缩元数据不与任何 `LCN` 缓存行共享；当 `POC` 缓存行存储压缩数据时，先利用压缩元数据将其解压后再存入与之共享的 `LCN` 缓存行（在一实施例中于 `POC` 缓存行发送至伙伴缓存之前完成解压，使 `LCN` 缓存行存储未压缩数据 `uncompressed data`）！**（下文 `§11.2` 教学走查即组合选用该压缩解压与 `ACK` 计数实施例。）

---

### 5.4 一致性协议三大核心状态机与流程深度拆解（结合 FIG. 1C, FIG. 2A, FIG. 2B）

接下来我们逐一对照专利中的三张官方方法流程图——**`FIG. 1C`（角色切换与双侧写一致性流程 `150`）**、**`FIG. 2A`（非对称缓存行驱逐流程 `200`）** 与 **`FIG. 2B`（伙伴集读请求与未命中处理流程 `240`）**——看清每一拍控制命令与数据在 `Dedicated Connection 135` 上的真实流转。

#### （1）物理行 `POC → LCN` 切换与“写 LCN 穿透 vs. 写 POC 失效”双侧写协议（`FIG. 1C` 流程 `150`）

![US10915445 FIG. 1C: 跨伙伴缓存集的数据写入、物理行 POC→LCN 角色切换与双侧写一致性控制流程图（方法 150）](images/US10915445/4_373_237_983_1937_0.jpg)

*图解与原图/权利要求逐级核对（`US10915445 FIG. 1C`，右上角图号 `150` 在原稿页边裁切时仅露出 `15`，结合正文 `col. 5 l. 27` 即为 `method 150`，包含步骤 `155 ~ 190`）：*

1. **步骤 `155` $\to$ `160`（双侧各自建立初始 `POC` 缓存行）**：
   - 步骤 `155`：将第一内存分片 `120-1` 第一位置的第一数据存入直连的 `Cache 115-1` 的**第一缓存行**，与第一位置保持一致并指定为 **`POC`**；
   - 步骤 `160`：将第二内存分片 `120-2` 第二位置的第二数据存入直连的 `Cache 115-2` 的**第二缓存行**，与第二位置保持一致并指定为 **`POC`**。
2. **步骤 `165` $\to$ `170`（跨 `Dedicated Connection 135` 拉取远端数据，物理行角色由 `POC` 切换为 `LCN`）**：
   - 步骤 `165`：通过 **`Dedicated Connection 135`**（而非绕行 `Crossbar 112` 与 `HSHUB` 的共享连接）将来自 `115-2` 的第二数据写入 `Cache 115-1` 的第一缓存行；
   - 步骤 `170`：`Cache 115-1` 中第一缓存行的 `Cache State 125` **从 `POC` 动态切换为 `LCN`**——其一致性锚定关系由“与第一内存分片第一位置一致”修改为 **“与 `Cache 115-2` 中的第二缓存行（`POC`）一致”**（同时对照 `Claim 6`，`Cache 115-2` 中第二缓存行的状态信息被修改为指示该行正与伙伴缓存 `shared`）。
3. **步骤 `175` $\to$ `180`（情况 A：远端分区向 `LCN` 发起写入——“本地更新 + 经 `135` 向 `POC` 写穿透”）**：
   - 步骤 `175`：`Cache 115-1` 收到本区对第二位置（远端地址）的写请求，将**第三数据**写入第一缓存行；根据 `Cache State 125`，第一缓存行当前是 **`LCN`** 缓存行，因此第三数据还必须同步写入伙伴 `POC` 缓存行；
   - 步骤 `180`：`Cache 115-1` 通过 **`Dedicated Connection 135`** 向 `Cache 115-2` 发送写命令（Write command），将第三数据写入第二缓存行（`POC`），由作为 `POC` 的第二缓存行负责维护与本地内存 `120-2` 的一致性！**注意精妙之处**：由于该共享关系已经在 `POC` 处追踪记录，**此次远端写入无需对 `LCN` 缓存行做任何额外的状态变更，第一缓存行继续作为有效的 `LCN` 留在 `115-1` 中服务后续访存**（`col. 5 ll. 57-60, Claim 10`）！
4. **步骤 `185` $\to$ `190`（情况 B：归属分区向共享 `POC` 发起写入——“经 `135` 发送失效命令 + `ACK` 计数握手收回独占权”）**：
   - 步骤 `185`：`Cache 115-2` 收到对第二位置（本区归属地址）的写请求，将**第四数据**写入第二缓存行（`POC`）；
   - 步骤 `190`：因为第二缓存行是 `POC` 且当前状态为与至少第一缓存行 `shared`，`Cache 115-2` 的 `Cache Interface 130` 通过 **`Dedicated Connection 135`** 发送 **`invalidate command`（失效命令）**！伙伴集内所有与第二缓存行共享的 `LCN` 缓存行状态均被修改为 **`not shared`（`invalid`）** 并解除分配；在一个实施例中，持有该 `LCN` 的伙伴缓存在失效完成后经 `Dedicated Connection 135` 向 `115-2` 发回 **`acknowledge command`（确认命令）**，一旦 `115-2` 收到的确认命令数量等于第二缓存行状态中记录的共享 `LCN` 计数（`count`），第二缓存行（`POC`）的状态即正式更新为 **`not shared`（独占态）**（`col. 6 ll. 20-34, Claim 9`）！此后若归属侧继续向该 `POC` 写入，由于状态已是 `not shared`，无需再发任何跨区命令或更新状态（`col. 6 ll. 15-19`）。

> [!NOTE] 专利原文表述核对与教学建模说明（`col. 5` 两处字面张力与权利要求对照）
> 细读 `US10915445` 第 5 栏原文时，有两处说明书字面表述存在一定内部张力，阅读原稿时宜结合第 3、6 栏状态定义及 `Claims 5-10` 理解本指南所采取的自洽教学建模：
> 1. **关于步骤 `170` 的状态表述（`col. 5 ll. 42-48`）**：原稿先写 *"the cache state 125 in cache 115-1 for the first cache line is changed from POC to LCN"*，紧接着写 *"Specifically, the state information for the first cache line is modified to be invalid (not shared)."* 并指出其一致性改为指向第二缓存行。由于前文 `col. 3 ll. 62-63` 定义有效 `LCN` 状态为 `allocated, LCN, and shared`、`col. 6 ll. 14-15 & 37` 规定 `not shared / invalid` 的 `LCN` 会被解除分配且不得服务请求，且后续步骤 `175 & 190` 均将该第一缓存行作为有效共享 `LCN` 处理，原稿此处存在字面张力。为与有效 `LCN` 的状态定义及 `Claims 5-7` 保持自洽，本指南在教学模型中将该物理槽位切换后的有效角色状态记为 `{allocated, LCN, shared}`（同时解除其对原第一内存位置的旧 `POC` 关联）。
> 2. **关于步骤 `185` 的写通路表述（`col. 5 ll. 61-63`）**：原稿写作 *"a write request for the second location is received at the second cache 115-2 and fourth data is written to the second cache line through the dedicated connection 135"*，同样存在字面张力。对照 `Claims 5-10`（注意 `Claim 9` 中的“第一缓存/第二缓存”角色与 `FIG. 1C` 教学实例中的 `115-2 / 115-1` 呈左右对称映射：在 `Claim 9` 中，归属侧缓存收到来自本区归属处理单元的写请求后，经第三连接 `Dedicated Connection 135` 向对端伙伴缓存发送失效命令并改回 `not shared`），本指南据此将步骤 `185 ~ 190` 建模为“归属侧处理单元写共享 `POC` 并经 `135` 失效对端 `LCN`”的自洽路径；具体内部状态转换及写入通路仍以专利实施例条件为限。

#### （2）极具巧思的非对称缓存行驱逐协议（`FIG. 2A` 流程 `200`：为什么驱逐 `POC` 无需跨区失效 `LCN`？）

在传统多级包含式（Inclusive）或目录一致性缓存中，一旦主目录/锚点缓存行因为容量冲突被替换驱逐（Eviction），往往必须向远端发送反向失效（Back-invalidation）强行作废远端副本，既增加延迟又浪费互连带宽。请看 `US10915445` 的 **`FIG. 2A`（方法 `200`）** 是如何彻底颠覆这一传统开销的：

![US10915445 FIG. 2A: 区分 POC 静默驱逐与 LCN 空闲链路通知驱逐的非对称缓存行驱逐流程图（方法 200）](images/US10915445/5_317_244_1131_1846_0.jpg)

*图解（`US10915445 FIG. 2A`，`col. 6 l. 48 – col. 7 l. 26, Claims 8, 11-12`）：*

当步骤 `205` 因组相联冲突或容量限制选中某条缓存行准备驱逐时，步骤 `210` 检查该行的 `Cache State 125` 是否为 **`POC`**：
- **分支一：被驱逐的是 `POC` 缓存行（`210: Yes -> 235`）——静默释放数据行、零跨区报文、远端 `LCN` 照常服役！**
  - 缓存直接跳到步骤 `235` **解除分配（Deallocate）该选中的 `POC` 缓存行**，且保持该行的状态追踪信息不变直至下次重新分配（另据 `col. 6 ll. 39-46` 披露的可选实施例：`Cache State 125` 可包含一个追踪共享 `LCN` 缓存行的 $n$ 路组相联缓冲器；当用于追踪共享缓存行的存储容量有限且消耗达到预设阈值时，可将标记为 `LCN` 的缓存行［例如一个或多个最近最少使用 `LRU` 的 `LCN` 缓存行］置为失效以腾出追踪容量）。
  - 说明书 `col. 7 ll. 1-5` 特别用 *"Importantly"* 强调了这一关键设计：
    > *“Importantly, no commands are transmitted by the cache 115 through the dedicated connection 135, even if the selected cache line is shared with one or more LCN cache lines in partner caches 115. Any LCN cache lines can continue to service read and write requests for the local processing unit.”*
    > （**至关重要的是，即便被选中的 `POC` 缓存行正与伙伴缓存中的一个或多个 `LCN` 缓存行共享，缓存 `115` 也不会通过 `Dedicated Connection 135` 发送任何命令！远端伙伴缓存中的任何 `LCN` 缓存行都可以继续正常为远端本地处理单元服务读请求和写请求！**）
    *(注：专利前提规定 `POC` 缓存行始终与直连本地内存 `120` 保持一致，`FIG. 2A` 聚焦跨区一致性交互而未单独画出常规脏数据刷回本地内存的底层步骤；若 `POC` 数据槽位释放后远端 `LCN` 发起穿透写，归属侧缓存可结合保留的追踪状态与直连内存 `120` 正常承接处理。)*
- **分支二：被驱逐的是 `LCN` 缓存行（`210: No -> 215 -> 220 -> 225 -> [230] -> 235`）——趁专用连接空闲回告 `POC` 退回独占态**：
  - 步骤 `215`：持有该 `LCN` 的伙伴缓存通过 `Dedicated Connection 135` 向归属 `POC` 缓存发送 **`eviction command`（驱逐命令）**。**低干扰细节（`col. 7 ll. 11-13`）**：在一个实施例中，**仅当 `Dedicated Connection 135` 处于空闲状态（`idle`，无其他命令正在传输）时才发送该驱逐命令**，避免后台替换消息与前台读写争抢直连带宽！
  - 步骤 `220`：归属缓存将 `POC` 缓存行状态信息从 `shared` 更新回 **`not shared`（独占态）**，并通过 `Dedicated Connection 135` 向驱逐方发回 `acknowledge`（使归属侧后续写入无需再发失效广播！）。
  - 步骤 `225 -> 230 -> 235`：若该伙伴缓存集包含 2 个以上伙伴缓存且还存在其他共享 `LCN` 副本（`225: Yes`），则在步骤 `230` 通过 `Dedicated Connection 135` 发送失效命令将其他 `LCN` 一并失效（确保与步骤 `220` 切换的 `not shared` 状态严格一致）；若无其他 `LCN`（`225: No`，如典型的双分区一对一伙伴集），直接进入步骤 `235` 解除分配被选中的 `LCN` 缓存行。

#### （3）伙伴缓存集内读请求（及写未命中变体）完整决策树（`FIG. 2B` 流程 `240`）

最后看处理器发起日常读/写请求时，伙伴缓存是如何分情况在“本地直取”、“加载本地内存建 `POC`”、“走 `135` 读伙伴 `POC` 并建 `LCN`”与“走 `135` 读伙伴 `POC` 但不建 `LCN`”四条路径间精准切换的（**`FIG. 2B` 方法 `240`**）：

![US10915445 FIG. 2B: 伙伴缓存集内完成读请求的完整命中/未命中与 POC/LCN 分配决策流程图（方法 240）](images/US10915445/6_212_274_1354_1709_0.jpg)

*图解（`US10915445 FIG. 2B`，`col. 7 l. 27 – col. 8 l. 47`）：*
1. **路径 1——本地缓存命中（`245 -> 250: Yes -> 290`）**：
   伙伴集中的某个 `Cache 115` 收到对某本地内存分片 `120`（或某归属 `Memory Aperture`）地址的读请求（`245`）。只要本地 `Cache Line Storage 118` 命中（无论是作为本区数据的 **`POC`** 命中，还是作为此前已拉取缓存的远端数据 **`LCN`** 命中！），直接从 `118` 读出数据返回请求者（`290`），全程留在本分区内！
2. **路径 2——本地未命中 + 本缓存即为归属 `POC` 缓存（`250: No -> 260: Yes -> 265 -> 268 -> 290`）**：
   若本地既无 `POC` 也无 `LCN`（未命中），步骤 `260` 判断本缓存是否直接耦合目标地址所在的 `Local Memory Slice 120`（即能否作为该地址的 `POC`，例如 `Cache 115-1` 访问 `Slice 120-1`）。若是（`260: Yes`），在 `265` 从直连本地内存加载数据至 `118` 的缓存行（无空行则先执行驱逐），在 `268` 将 `Cache State 125` 更新为 **`POC`**，并在 `290` 返回数据。
3. **路径 3——本地未命中 + 目标属远端内存 + 允许分配 `LCN`（`250: No -> 260: No -> 270 -> 275: Yes -> 280 -> 285 -> 290`）**：
   若本缓存不能作为该地址的 `POC`（`260: No`，例如 `Cache 115-1` 访问远端 `Slice 120-2`），则在步骤 `270` 通过 **`Dedicated Connection 135`** 向伙伴集中管辖该地址的伙伴 `Cache 115-2` 发送读请求读取 `POC` 数据（若 `115-2` 此时也未命中，由 `115-2` 先从 `Slice 120-2` 加载进 `115-2` 的 `POC` 缓存行；若为压缩数据则在 `115-2` 先解压）。随后步骤 `275` 检查该 `Memory Aperture` 是否允许分配 `LCN`：若允许（`275: Yes`），在 `280` 将取回的数据存入 `115-1` 分配的缓存行（无空行则驱逐旧行），在 `285` 将状态更新为 **`LCN`**（伙伴 `POC` 同步标为 `shared`），并在 `290` 返回数据！
4. **路径 4——本地未命中 + 目标属远端内存 + 窗口禁用 `LCN`（`275: No -> 290`）**：
   若目标地址所在的 `Memory Aperture` 禁用了 `LCN` 缓存（`275: No`），`115-1` 将经 `Dedicated Connection 135` 从伙伴 `115-2` 读回的数据直接在 `290` 交付给请求者，不占用本地任何缓存行（`Claim 13`）！
- **方法 `240` 的写请求未命中变体（`col. 8 ll. 41-47`）**：专利专门指出，只需三处微调即可将 `FIG. 2B` 复用于处理**写未命中请求**：① 在步骤 `265` 将随写请求收到的数据直接存入新分配的本地 `POC` 缓存行；② 在步骤 `270` 将写数据经 `Dedicated Connection 135` 存入远端伙伴 `POC` 缓存（而非从 `POC` 读取）；③ 若 `275` 决定分配 `LCN`，则在步骤 `280` 将写数据一并存入本地新分配的 `LCN` 缓存行，并省去步骤 `290` 的读数据返回。

我们可以用一张物理缓存行在 `Cache State 125` 中的 **主要稳定状态及示例转换图**，直观汇总上述核心状态迁移关系：

```mermaid
flowchart TD
    UNALLOC["Unallocated / Invalid<br/>(未分配或已失效释放，不可服务命中)"]
    POC_EX["POC - Not Shared (独占一致性锚点)<br/>缓存本区 Home Memory，伙伴无活跃 LCN<br/>本区读/写均零跨区报文!"]
    POC_SH["POC - Shared (共享一致性锚点)<br/>缓存本区 Home Memory，存在活跃伙伴 LCN<br/>(可选维护 LCN 计数；可选先解压再经 135 发出)"]
    LCN_SH["LCN - Shared (本地缓存节点副本)<br/>缓存对侧 Remote Memory，锚定伙伴 POC<br/>本区读直接命中；本区写经 135 穿透写伙伴 POC"]

    UNALLOC -->|"本区访问 Home 地址未命中，且无现存活跃伙伴 LCN (260 Yes -> 265, 268)"| POC_EX
    UNALLOC -.->|"本区重装曾静默驱逐但仍有现存活跃伙伴 LCN 的 Home 地址<br/>(268 指定为 POC；一致性逻辑约束，共享状态重建细节原文未披露)"| POC_SH
    UNALLOC -->|"本区访问 Remote 地址未命中且 Aperture 允许 LCN<br/>经 Dedicated Connection 135 拉取伙伴 POC (270 -> 285)"| LCN_SH

    POC_EX -->|"伙伴缓存经 135 读拉取并分配 LCN (Claim 6)"| POC_SH
    POC_EX -->|"该物理槽位被跨区远端数据改写复用 (FIG. 1C 165->170)"| LCN_SH
    POC_EX -->|"POC 容量驱逐 (FIG. 2A 210 Yes -> 235: 零跨区报文)"| UNALLOC

    POC_SH -->|"归属侧本区写 POC (185->190):<br/>经 135 发 Invalidate (可选收齐等于 count 的 ACK)"| POC_EX
    POC_SH -->|"伙伴 LCN 驱逐: 收到 Eviction 命令并回 ACK (215->220, 可选趁 135 空闲发送)"| POC_EX
    POC_SH -->|"POC 容量驱逐 (210 Yes -> 235):<br/>释放数据槽位但保留追踪状态，零 135 报文，远端 LCN 继续服役!"| UNALLOC

    LCN_SH -->|"本区写 LCN (175->180):<br/>写本地 LCN + 经 135 向伙伴 POC 写穿透 (保持 LCN 有效)"| LCN_SH
    LCN_SH -->|"收到伙伴 POC 经 135 发来的 Invalidate 命令 (可选回 ACK, 190)"| UNALLOC
    LCN_SH -->|"LCN 容量驱逐 (210 No -> 215..235) 或可选追踪缓冲达阈值 LRU 失效"| UNALLOC
```

---

### 5.5 中生代架构承上启下的历史坐标：解决了什么，又为 2022–2024 留下了什么新命题？

站在十七年四代演进史的第二阶段回望，中生代双璧 `US 10,430,915 B2`（第 4 章）与 `US 10,915,445 B2`（本章）联手完成了三项决定性的历史使命：
1. **对外分化 `FBHUB / HSHUB` 双枢纽、对内打破 2009–2010 单体全局交叉开关的扩展天花板**：在 `US10430915` 确立 `Hub Client 162 -> FBHUB 163 (PCIe) -> HSHUB 142 (NVLink + Decompress 144) -> XBAR` 与双口 `Access Counter 170` 的基础上，`US10915445` 进一步将单芯片互连拆分为 `Processor 105-1 + Crossbar 112-1` 与 `Processor 105-2 + Crossbar 112-2` 两个对称分区，并用跨区伙伴 L2 之间的片上点对点 `Dedicated Connection 135` + `POC/LCN` 一致性缓存替代绕行 `HSHUB` 与对侧交叉开关，既压低了单张交叉开关的拥塞度、允许继续扩充计算单元规模，又彻底解放了 L2 缓存与交叉开关的物理版图排布约束（`col. 9 ll. 1-12`）。
2. **确立了现代大型计算 GPU 的“双分区 + 顶层高速枢纽 + 外围 HBM”宏观芯片骨架**：`Processor 105-1 / 105-2`、`Crossbar 112-1 / 112-2`、`HSHUB (NVLink) / Hub 330` 以及耦合 `HBM2` 的分片 `L2 Cache 460`，在宏观拓扑上已经勾勒出下一章（2022–2024 第三阶段专利）双微 GPU（`uGPU0 / uGPU1`、`XBAR0 / XBAR1`、`HUB + NVL`、`FBP + HBM`）的清晰轮廓！
3. **清晰暴露出迈向百核与更高算力时代的下一代微架构攻坚点**：在中生代 `US10915445`（`FIG. 5A`）中，每个 `SM 440` 内部的 `128 KB Shared Memory/L1 Cache 570` 依然是**严格私有的单核孤岛**（`col. 14 ll. 22-24`），线程块跨核协作也仍依赖软件层面的 `Cooperative Groups`（`col. 15 ll. 12-40`）。当随后几年单芯片扩展至 `128+ SM`、新一代 Tensor Core 让 GEMM 内循环每 `64~256` 周期就要跨核同步、且强扩展小 Tile 让多核重复拉取 L2 数据的带宽需求激增至 `267%` 时，仅靠“在 L2 层做跨分区伙伴缓存”已经不够快、也不够省带宽了——**片上网络必须继续向 `GPC` 内部下沉出横向 SM-to-SM 专用网络（`GXBAR / DSMEM`），并在纵向 `XBAR — L2` 之间长出可编程一对多多播（`LRC + Multidrop/Multicast`）！**

---

## 第 6 章：演进桥梁与近期宏观架构——从早期单开关、中生代双枢纽与双分区伙伴 L2 迈向“纵向 MXBAR + 横向 GXBAR”双网协同

读完第 2、3 章（2009–2010 早期奠基）与第 4、5 章（2018–2021 中生代演进），我们已经亲眼见证了英伟达 GPU 片上网络如何从 **“单体多切片统一交叉开关（`Unified Crossbar 404`）+ 命令/数据双通道写配对 + 5 类虚拟通道”**，迈出关键的高低速枢纽分化与片内水平拆分两步，演进为 **“`FBHUB 163 / HSHUB 142 (Decompress 144)` 双枢纽 + `Access Counter 170` + 双分区交叉开关（`Crossbar 112-1 / 112-2`）+ 跨区伙伴 L2 专用直连（`Dedicated Connection 135`）+ `POC/LCN` 一致性缓存”**。

当时间来到 2022–2024 年，翻开第三阶段近期姊妹篇专利 `US 2023/0289189 A1` 与 `US 12,020,035 B2` 的芯片顶层图，你会发现与中生代双分区主干思路相呼应的芯片格局在百核计算时代进一步演化为一套由 **双微 GPU（`uGPU0 / uGPU1`）分区主交叉开关 `MXBAR`、GPC 局域横向开关 `GXBAR`、L2 请求合并器 `LRC` 以及多点投递/多播交换机 `GXC` / `GPCARB`** 共同组成的纵横立体分层网络（并在第 9 章 2024–2026 第四阶段文献中进一步展示跨多颗 Dielet 的 `MXBAR / HXBAR / CXBAR` 三类交叉开关协同体系）！本章我们先在 `6.1` 节架起连接前三个阶段并展望第四阶段的 **跨代演进总桥梁**，随后在 `6.2 ~ 6.4` 节建立现代百核级单芯片 GPU 的完整空间坐标系。

---

### 6.1 跨代演进桥梁（2010 → 2018 → 2022 → 2024+）：从单体统一开关、双枢纽/双分区伙伴 L2 到纵横双网与多 Dielet 协同

> [!NOTE] 跨代分析方法声明（功能类比与专利证据边界）
> 以下将早期两份专利（`US9098383B1`、`US8539130`）、中生代两份专利（`US10430915`、`US10915445`）、近期两份专利（`US20230289189A1`、`US12020035`）及第 9 章最新多 Dielet 专利（`US12645596B2`）置于同一时间坐标下做跨代对照。需要明确：**各代专利跨越十七年且未在说明书中直接陈述模块间的历史改名或量产电路演进谱系（例如 `US10915445` 的 `Processor 105-1/105-2` 与近期专利的 `uGPU0/uGPU1` 分属不同专利申请的实施例建模），因此下文的模块对应关系属于架构层面的“功能类比与职责演进对照”，不应解读为特定商业量产芯片电路的直接等同证明。**

从系统架构职责审视，各阶段设计环环相扣：**中生代展示了“片外高低速互连如何在 `FBHUB/HSHUB` 分流加速”以及“全局单体交叉开关与 L2 缓存在双分区高带宽芯片上如何水平拆分并保持一致性”；第三阶段近期架构则在双分区宏观格局之上，针对单芯片百核扩展（`16 -> 128+ SM`）与 Tensor Core 算力狂飙带来的深水区瓶颈，完成了计算簇内部横向分流与纵向一对多多播重构（而面向多芯片模块持续扩展的跨 Dielet `MXBAR / HXBAR / CXBAR` 协同架构将在第 9 章解析）**：

#### （1）核心硬件职责的跨代演进谱系对照

我们先通过职责类比，彻底打通跨代核心硬件模块的坐标系：
- **全局访存交叉开关与顶层分区演进**：
  早期的全芯片单体 **`Unified Crossbar 404 / Crossbar Unit 210`** $\longrightarrow$ 中生代拆分为同一裸片/封装内双处理器分区 **`Processor 105-1 / 105-2`** 各自的局部 **`Crossbar Network 112-1 / 112-2`（`XBar 370`）**，通过伙伴缓存间的 **`Dedicated Connection 135`**（及顶层 `HSHUB`）实现跨区协同 $\longrightarrow$ 第三阶段大型裸片上的双微 GPU 分区 **`uGPU0 / uGPU1`** 纵向主交叉开关 **`MXBAR`（`XBAR0 / XBAR1`，含 `REQ XBAR` 与升级为奇偶 Multidrop 多点投递的 `RESP XBAR`，两区 `XBAR` 之间保留双向水平互联并支持 `MIG` 物理分区隔离，`US12020035 FIG. 6`）** $\longrightarrow$ 第四阶段多 Dielet 封装中每颗裸片粒的 **`MXBAR 106`（`Memory Crossbar`）向上对接跨 `C2C HBI` 互联的 `HXBAR 108`（`Hub Crossbar`，见第 9 章 `US12645596B2 FIG. 6`）**；
- **二级缓存（L2）与显存分区演进**：
  早期的 **`Partition Unit 215`（共享可读可写 `L2 Cache 350` + `FB 355` + 外部 `DRAM 220`）** $\longrightarrow$ 中生代的 **`Memory Partition 280`（内置 `ROP 350 -> L2 Xbar 365 -> L2 360`，`US10430915 FIG. 3B`）** 与 **`Memory Partition Unit 380`（配对组成伙伴缓存集的分布式 `L2 Cache 460`［支持 `Dedicated Connection 135` 与 `POC/LCN` 动态一致性状态 `125`］+ 同封装 `HBM2 304` 接口 `470`，`US10915445 FIG. 4B`）** $\longrightarrow$ 近期的帧缓冲分区 **`FBP`（高度分片化的多组 `L2 Cache Slices` + 按 Slice 紧贴配属的 **`LRC` 请求合并器** + `FB` 内存控制器 + 多组 `HBM` 堆栈）**；
- **片外高速互连、外设枢纽与硬件访问计数器演进**：
  早期的 **`I/O Unit 205` + `Peripheral Units 403 / Peripheral Interface 405`**（统括片外 PCIe `113` 上的 `CPU 102`、显示输出、高清视频解码与 DMA 引擎） $\longrightarrow$ 中生代正式分化为面向 `PCIe 161` 与低速客户端 IP（`Hub Client(s) 162` 如 `PD`/视频解码）的 **`FBHUB 163`**、面向 `NVLink 150/310`（含硬件在线解压 `Decompress 144` 与 `Peer Aperture`）的 **`HSHUB 142`** 以及双口侦听的双列 **`Access Counter Subsystem 170`（`171 / 172` + 环形缓冲 `174`）** $\longrightarrow$ 第三阶段芯片顶层右侧的高速 **`HUB` 枢纽（集成 `NVIO` 对接 12 路 `NVL`、`CE (20)` 异步拷贝引擎、`DIO` 直接 I/O 与 `HUB MMU`，向下汇入 `XBAR`）** $\longrightarrow$ 第四阶段多 Dielet 架构进一步细分为数据面 **`HXBAR 108 ↔ HSHUBNVL 120 / HSHUBC2C 122`**、跨片控制面 **`FBHUB 114 / MMU 110 ↔ CXBAR 112`** 以及每 Dielet 支持 `MIG`（`VEID → IBP` `LUT`）的 **`Access Counter 118`**（详见第 9 章）！
- **GPC 内部微架构与网络边界接口演进**：
  早期的 **`GPC 208`（`Pipeline Manager 305` -> `SPM 310` + `Graphics NI 402`［含 `MMU 328`、命令/数据双缓冲与 `Write-Pairing 512`］）** $\longrightarrow$ 中生代的 **`GPC 350`（新增包含 `MPC 430` 的 `DPC 420` 层级 -> 集成初代 Tensor Core 的 `SM 440` + `MMU 490`）** $\longrightarrow$ 近期围绕物理共同优化域新增 **`CPC`（计算处理簇，每 CPC 6 个 SM）** 层级，将簇内接口细分为 **`TPCARB`、`GPCMMU (uTLB)`、`GPCARB-IG / EG`、`GNIC` 与 `GXC_CPC`**，并在每个 SM 旁挂载 **`TMAU 112`**；
- **片上共享内存（SMEM）作用域、线程层级与虚拟通道演进**：
  早期的 **`SPM 310` 分立私有 `Shared Memory 306`（严格单 CTA 可见）+ `Unified Address Mapping Unit 352` + 5 类流量分类 VC** $\longrightarrow$ 中生代的 **`SM 440` 统一容量 `128 KB Shared Memory/L1 Cache 570`（仍为单 SM 私有孤岛）+ 软件层 `Cooperative Groups` API** $\longrightarrow$ 近期由硬件 `CWD` 两遍投机调度的 **`CGA`（`GPU_CGA / uGPU_CGA / GPC_CGA`）空间亲和层级** + 跨 SM 经 `GXBAR` 直接寻址互访的 **`4 GiB SWin64 DSMEM` 窗口** + 针对对称跨核互访利用 **`VC_REQ (Blocking)` 与 `VC_RESP (Non-Blocking)` 实现请求-响应协议死锁闭环解耦**！

#### （2）从第二阶段（中生代）迈向第三阶段（近期）的三大深水区瓶颈与破局之道

既然中生代 `US10430915` 与 `US10915445` 已经实现了 `FBHUB/HSHUB` 双枢纽与片内双分区伙伴 L2 一致性缓存，为什么到了 2022 年还需要再做一次大刀阔斧的片上网络立体化重构？根源在于第 1.2 节揭示的核心规模（`16 -> 128+ SM`）与 Tensor Core 算力指数级跃升所引爆的 **三大深水区瓶颈**：

1. **瓶颈一：单级扁平全连接交叉开关的 $O(N \times M)$ 扩展墙 vs. 双 `uGPU` 分区延续 + `CPC` 多级汇聚与局部流量分流**
   - *扩展约束*：对于具有 $N$ 个输入端口和 $M$ 个输出端口、允许任意全连接的单级扁平交叉开关，内部交叉点规模为 $O(N \times M)$；当单芯片计算核心规模增长至 **128 个甚至更多 SM**（`US20230289189A1 [0020]`）、同时 `L2` 细分为数十个 `L2 Slices`（如 `US12020035` 实施例中的 48 个 Slices）时，输入与输出端口双向同步扩张会使单级扁平交叉矩阵成本呈 **二次方（$O(N^2)$）恶化**，长距离跨芯片连线也会带来显著的面积与翻转功耗开销（`US12020035 col. 3 ll. 46-58`；`US20230289189A1 [0036], [0107], [0306]`）。
   - *现代破局*：一方面继承中生代将全芯片主互连拆分为左右双分区的思路，构建 **`uGPU -> GPC -> CPC (6 SM) -> TPC (2 SM) -> SM`** 的层次化分区与局部优化域；另一方面（注意：在 `US9098383B1` 中早期 GPC 内部已通过 `NI 402` 做客户端聚合，而在近期 `US20230289189A1 FIG. 21A` 实施例中每个 6-SM 的 CPC 仍配属 `L2 REQ 6` 端口），层次化的关键收益在于**按双 `uGPU` 分区组织主交叉开关，并在 `CPC` 级的 `GPCARB-IG` 处将高频局部跨核通信直接分流至 GPC 内部的 `GXBAR`，避免继续把所有局部与全局流量压在同一张横跨全芯片的单级巨型开关上**。

2. **瓶颈二：通用计算下私有 `Shared Memory` 孤岛绕道 L2 的高延迟 vs. 新增 GPC 内部横向 `GXBAR`（DSMEM）**
   - *早期与中生代局限*：无论是早期 `SPM 310` 的 `Shared Memory 306`（第 2.2 节 `US9098383B1 FIG. 3C`），还是中生代 `SM 440` 合并后的 `128 KB Shared Memory/L1 Cache 570`（第 5.2 节 `US10915445 FIG. 5A`, `col. 14 ll. 22-24`），在传统通用计算线程模型中始终私有于单个 SM/CTA；尽管早期支持图形任务跨 GPC 转发、中生代支持本地伙伴 L2 的 `LCN` 命中，但运行在不同 SM 上的计算线程块（CTA）仍然无法直接寻址彼此的本地 SRAM，**只能通过全局内存层级（即便是本分区的 `L2 Cache`）中转交换数据**（`US20230289189A1 [0032]`）。在新一代 Tensor Core 极高的数学吞吐下，GEMM 内循环**每 64~256 个时钟周期**就需要跨 SM 同步一次，Split-K 并行归约也高频交换部分和（`[0079]-[0080]`）——即便命中本区 L2，穿越主交叉开关往返 L2 的延迟与带宽争抢也已不可接受！
   - *现代破局（`US20230289189A1`）*：在纵向全局 `MXBAR` 旁边，**在每个 `GPC` 内部单独开辟一张低延迟横向专用交叉开关 `GXBAR`（SM-to-SM 网络）**！在 `CPC` 入口的 `GPCARB-IG` 处将流量分流：去全局 L2 的走 `MXBAR`，同一 `GPC_CGA` 内跨 SM 访问同伴共享内存（`DSMEM`）的直接走局部 `GXBAR`——既把跨核直访半径收敛在单个 GPC 内，又使局部 SM-to-SM 数据**不占用 `MXBAR` 主干带宽与 `L2` 数据带宽**（注：在共用 `TPCARB / uTLB / GPCARB` 前后端资源的实施例中，两类流量在局部共享入口与出口处仍可能存在仲裁竞争，`[0300], [0307]-[0308]`）。

3. **瓶颈三：本分区内多核独立单播重复读取 L2 的带宽膨胀 vs. 纵向 `LRC` + 两级分离点可编程多播**
   - *早期与中生代边界*：早期 `US9098383B1` 虽在权利要求 `Claims 1 & 11` 语义上允许报文关联一个或多个目的客户端，中生代 `US10915445` 虽能靠 `LCN` 避免跨分区重复跨 `HSHUB` 拉取同一缓存行，但**对于同一个分区/同一个 `GPC` 内的多个 SM 同时请求同一份权重分片**，两代前序专利**均未披露**由计算线程显式编排的 `TMA` 多播加载指令、目标 `CTA_ID` 位掩码、`LRC` 请求合并与元数据卸载以及响应网络两级分离点延迟复制机制。在多个 SM 分别向本区 `L2` 发起独立单播读取的传统基线下（`US12020035 col. 4 ll. 9-36`），当强扩展将单个 SM 负责的矩阵 Tile 缩小至 $64 \times 64$ 时，每 SM 所需 L2 带宽飙升至 **`267%`（`128 B/clk/SM`）**（`FIGS. 1D-1E`）。
   - *现代破局（`US12020035`）*：在纵向 `MXBAR` 与每个 `L2 Slice` 之间嵌入 **`LRC`（L2 请求合并器）** 卸载多播元数据，让每个公共数据分片在对应 `L2 Slice` **仅单次读取**；返回时在 `MXBAR` 奇偶多点投递子网与 `GPC` 内 `GXC_CPC` / `GPCARB-EG` 构成的 **两级分离点（Points of Separation）** 上延迟按需复制，直接写入多个目标 SM 的 `DSMEM`！

下面的拓扑功能演进对照图，直观串联了从“2010 单体统一交叉开关”到“2018 双枢纽 + 双分区伙伴 L2 一致性直连”、再到“2022 双 uGPU 纵横双网协同”（及向 2024+ 多 Dielet 三类 XBAR 协同延伸）的演进脉络（**注：与第 6.4 节相同，图中各阶段子图对同阶段两篇互补专利的代表性模块做了跨专利功能拼接——其中 `Meso` 子图综合了 `US10430915` 的 `FBHUB/HSHUB/Access Counter/L2 Xbar` 与 `US10915445` 的双分区 `Crossbar 112-1/112-2` 及伙伴 L2 `Dedicated Connection 135`，`Modern` 子图综合了 `US20230289189A1` 与 `US12020035`，旨在呈现跨代架构职责演进对照，并非单篇专利单一原图的直接复刻**）：

```mermaid
flowchart LR
    subgraph Early["第一阶段 (2009–2010 跨专利综合): 全局单体 Unified Crossbar 架构"]
        direction TB
        E_GPC["多个 GPC 208 (各含分立私有 SMEM 306 的 SPM 310)<br/>经 Graphics NI 402 (双缓冲 + Write-Pairing 512)"]
        E_PER["Peripheral Units 403 (CPU/PCIe + 显示/视频/DMA)<br/>经 Peripheral Interface 405 (US8539130 FIG. 4)"]
        E_UXB["单体全局 Unified Crossbar 404<br/>(多切片 602 + 5 类流量分类 VCs)"]
        E_MEM["Partition Units 215<br/>(Frame Buffer NI 406 -> 共享 L2 350 -> DRAM 220)"]

        E_GPC <-->|"命令+数据双通路"| E_UXB
        E_PER <-->|"多 VC 缓冲隔离"| E_UXB
        E_UXB <-->|"可选按 VC 优先服务"| E_MEM
    end

    subgraph Meso["第二阶段 (2018–2021 跨专利功能拼接): 双枢纽 + 双分区 Crossbar + 伙伴 L2 直连"]
        direction TB
        K_HUB["US10430915 / US10915445: FBHUB 163 (PCIe + 低速 IP) <-> HSHUB 142 (NVLink + Decompress 144)<br/>+ 双枢纽可见双列 Access Counter 170 (171/172 + 通知缓冲 174)"]
        K_P12["US10915445: 双处理器分区 Processor 105-1 & 105-2<br/>(GPC 350 / DPC 420 [MPC 430] / SM 440 [初代 Tensor Core + 私有 128KB SMEM/L1])"]
        K_XB["US10915445: 拆分双局部交叉开关 Crossbar 112-1 & 112-2<br/>(控制单开关规模，本区高带宽低延迟访问)"]
        K_L2["US10430915 分区内 L2 Xbar 365 + US10915445 跨区伙伴 L2 (Cache 115-1 <==> 115-2 / L2 460)<br/>片上点对点 Dedicated Connection 135 + POC/LCN 一致性 <-> HBM2 304"]

        K_HUB <--> K_XB
        K_P12 <--> K_XB
        K_XB <--> K_L2
    end

    subgraph Modern["第三阶段 (2022–2024 跨专利功能拼接): 双 uGPU + CGA + 横向 GXBAR / 纵向多播 MXBAR"]
        direction TB
        M_SM["单个 GPC 内 3 CPC x 6 SM = 18 SM (含 TMAU 112，本地 SRAM 组成跨核 DSMEM)<br/>共用 CPC 前端: SM -> TPCARB -> GPCMMU uTLB -> GPCARB-IG 分叉口"]
        M_GX["【新增横向局域网】GPC 内专用 GXBAR (双 6x6 平面)<br/>承载同 GPC_CGA 跨 SM 读写/原子/归约 & 多播远端 ACK (VC-B / VC-RESP 协议解耦)"]
        M_MX["【纵向全局访存主干】双 uGPU (uGPU0/uGPU1) 分区 MXBAR + 右侧 HUB (NVIO/CE/DIO)<br/>(第四阶段文献进一步展示多 Dielet 下 MXBAR<->HXBAR<->HSHUB 与片间 CXBAR 协同)<br/>响应网升级为奇偶 Multidrop + GXC_CPC 过滤 + GPCARB-EG 1:M 多播复制"]
        M_L2["【新增协议解耦层】每 L2 Slice 配属 LRC (暂存多播元数据，每公共分片单次读 L2)<br/>向下连接高分片 FBP (L2 Slices + FB) <-> HBM 堆栈"]

        M_SM <==>|"横向分流: 不占 MXBAR/L2 主干带宽"| M_GX
        M_SM <-->|"纵向分流: 单播或 Leader 多播请求 / 两级分离点入 DSMEM"| M_MX
        M_MX <-->|"公共路径每分片单包传输"| M_L2
    end

    Early ==>|"NVLink/HBM2 与核心扩展突破 PCIe 与单体开关限制<br/>双枢纽分化 + 水平拆分双分区与伙伴 L2 专用直连"| Meso
    Meso ==>|"16 -> 128+ SM / Tensor 算力狂飙 (64~256 周期同步 & 267% L2 需求)<br/>向 GPC 内下沉横向 GXBAR + 纵向嵌入 LRC 多播"| Modern
```

带着这幅跨代演进全景图，接下来我们在 `6.2 ~ 6.4` 节正式进入第三阶段（2022–2024）的现代英伟达 GPU 全局架构，由外向内搞清楚 **“现代百核单芯片里有哪些模块，谁包着谁，谁又连着谁”**。

---

### 6.2 从芯片封装到计算核心的硬件物理层级

结合 `US20230289189A1`（`FIGS. 2C, 3, 4, 5, 5A`）与 `US12020035`（`FIGS. 6, 7, 10, 11A, 11B, 12`），现代英伟达大型计算 GPU 呈现出清晰的 **“五级计算层级 + 两级片上缓存/主存层级”**。

#### （1）整芯片级（Packaged Part / DIE）与微 GPU 分区（`μGPU`）

我们先对比近期两份专利中最核心的两张全芯片顶层架构图：`US20230289189A1 FIG. 5A`（基准双 `μGPU` 架构）与 `US12020035 FIG. 6`（加入 `LRC` 多播支持的双 `μGPU` 架构）。

![US12020035 FIG. 6: 包含 uGPU0/uGPU1 分区、XBAR 与 LRC（L2 请求合并器）的 GPU 芯片顶层架构图](images/US12020035/11_274_239_1223_1954_0.jpg)

*图解（`US12020035 FIG. 6`，对照 `US20230289189A1 FIG. 5A` `images/US20230289189A1/9_313_234_1164_1959_0.jpg`）：整个封装器件（`Packaged Part`）由主芯片裸片（`DIE`）与底部外围的 6 组高带宽内存堆栈 **`HBM (High BW Mem stack)`** 组成。`DIE` 内部划分为三个顶层区域：*
1. **两个对称的微 GPU 分区（`uGPU0` 与 `uGPU1`，虚线框）**：
   - 每个 `uGPU` 上半部分包含 **`GPC (4) (Graphics Processing Cluster)`**（即 4 个叠放的 GPC）；每个 GPC 内示意展示了两组 **`SM (8) (Streaming Multiprocessor)`**（每个 SM 标注了 `CORE (64 FMA)(256KB RF)` 与 `(Load/Store/Texture)`，在 `US20230289189A1 FIG. 5A` 中还明确标出了 `(128KB)` 本地存储容量），所有 SM 向下连接到 GPC 内的 **`MMU (Mem Management Unit)`**。
   - 每个 `uGPU` 中间横亘着一条主交叉开关 **`XBAR (Crossbar)`**；注意 **`uGPU0` 的 `XBAR` 与 `uGPU1` 的 `XBAR` 之间有一条双向水平箭头相连**，既支持全芯片统一互联，又能在开启多实例 GPU（`MIG`）模式时将物理计算资源与 L2/HBM 分区做安全隔离（`US12020035 col. 8 l. 61 – col. 9 l. 22`；`US20230289189A1 [0023], FIG. 5`）。
   - 每个 `uGPU` 下半部分绘出了 3 组叠放的帧缓冲分区示意框 **`FBP (Frame Buffer Partition)`**，每组 `FBP` 内含 **`L2 CACHE`** 与内存控制器 **`FB (Mem Controller)`**，再通过多通道接口直连封装上的 3 组 **`HBM`** 堆栈图标（注：图中采用叠放框体表示多实例模块，具体交换网络实施例中的 FBP 与 L2 Slice 数量详见第 8.4 节对 `FIG. 7` 的独立说明）。
   - **近期两份专利顶层图的关键差异**：对比 `US20230289189A1 FIG. 5A`，`US12020035 FIG. 6` 在每个 `uGPU` 的 **`XBAR` 与每组叠放的 `FBP` 图标之间新增了标有 `LRC`（L2 Request Coalescer，L2 请求合并器）的叠放椭圆模块**（如 `col. 9 ll. 21-22` 所述按 L2 Slice 配属 `per L2 slice LRC`）——这正是可编程多播在主存缓存侧的核心硬件锚点！
2. **右侧位于 `uGPU` 虚线框外、`DIE` 边界内的高速互连与引擎区（`NVL` 接口及 `HUB` 框体）**：
   - 如 `FIG. 6` 与 `US20230289189A1 FIG. 5A` 原图所示，最右上方的 **`NVL (12)-(NVLINK IO)`**（12 路 NVLink I/O 接口，向上连接片外 `NVLINK IO`，用于多 GPU / CPU-GPU 高速互联，`US12020035 FIGS. 10, 13A`）位于 `HUB` 圆角框外部上方，向下接入 **`HUB`** 框内的 **`NVIO (NVLINK Control Block)`**；在 `HUB` 内部，`NVIO` 向下分出两支——左支经多路箭头连入 **`CE (20) (Copy Engine)`**（20 个异步拷贝引擎），右支连入 **`DIO (Direct IO)`**，两支再共同向下汇入 **`HUB MMU (Mem Management Unit)`**，最终由 `HUB MMU` 的多路双向箭头接入右侧 `uGPU1` 的 `XBAR` 横条。

为了便于进一步提炼模块连接骨架，下面用严格对齐原图框体边界的 Mermaid 架构图归纳 `FIG. 6` 的拓扑（注：图中 `FBP x3 组叠放示意` 与 `NVL / HUB` 内外边界均按 `FIG. 6` 图面绘制逻辑表达）：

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

            NVL["NVL (12)-(NVLINK IO) (位于 HUB 框外上方)"]

            subgraph HUB["HUB (片上互连控制与拷贝/直接 I/O 枢纽)"]
                NVIO["NVIO (NVLINK Control Block)"]
                CE["CE (20) (Copy Engine)"]
                DIO["DIO (Direct IO)"]
                HMMU["HUB MMU (Mem Management Unit)"]
                NVIO <--> CE
                NVIO <--> DIO
                CE <--> HMMU
                DIO <--> HMMU
            end

            NVL <--> NVIO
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

当我们把镜头推进到单个 **`GPC`** 内部时，近期两份专利展示了比早期 `GPC 208` 更深一层的嵌套关系：

![US20230289189A1 FIG. 3: GPU 内部从 GPC 到 TPC 再到 SM 与 Core 的层级划分](images/US20230289189A1/6_333_313_985_1804_-1.jpg)

*图解（`US20230289189A1 FIG. 3`）：整颗 `GPU` 包含多个 `GPC`（`GPC0`, `GPC1`, ...）；每个 `GPC` 内部包含多个 `TPC`（`TPC0`, `TPC1`, ...，此外也可包含独立的计算 `SM` 阵列，`[0022]`）；每个 `TPC` 包含多个 `SM`（图中为 `SM0`, `SM1` 两个 SM）；每个 `SM` 内部包含多个运算核心（`Core0`, `Core1`, ...）。*

在此基础上，近期两份专利的片上网络章节（`US20230289189A1 [0297]-[0299], FIG. 21A` 与 `US12020035 col. 13 ll. 24-36, FIG. 7`）专门揭示了一个介于 `GPC` 和 `TPC` 之间的 **物理设计与互连汇聚层级——`CPC`（Compute Processing Cluster，计算处理簇）**：
- **什么是 `CPC`？** 专利原文给出明确定义：*“A CPC is a set of TPCs in the GPC that are optimized together in the physical design of the GPC.”*（`US12020035 col. 13 ll. 26-28`），且同一 `CPC` 内的所有 `TPC`/`SM` **共享同一个 `GPCMMU` 和同一组 `GPCARB` 交换仲裁器**（`US20230289189A1 [0299]`）。
- **典型实施例中的精确数量配比**（`US20230289189A1 FIGS. 21A-21C` & `US12020035 FIGS. 2A, 7`）：
  - **1 个 `GPC`** = **3 个 `CPC`**（`CPC0`, `CPC1`, `CPC2`）；
  - **1 个 `CPC`** = **3 个 `TPC`** = **6 个 `SM`**（例如 `CPC0` 管辖 `SM0~SM5`，`CPC1` 管辖 `SM6~SM11`，`CPC2` 管辖 `SM12~SM17`，合计 **每个 GPC 18 个 SM**）；
  - **1 个 `TPC`** = **2 个 `SM`**（共享 1 个 `TPCARB`）。
  *(注：专利在不同示意图中也展示了其他规模实施例，如 `FIG. 6` 示意框画了 `SM (8)`，`US20230289189A1 FIG. 15B` 调度器框图画了最多 `GPC0~GPC7`、每 GPC 最多 `SM0~SM39` 个槽位；但所有涉及片上网络微架构的数据通路图 `FIG. 21A/21B` 与 `US12020035 FIG. 7` 均统一采用 **1 GPC = 3 CPC × 6 SM = 18 SM** 的物理拓扑。)*

再进一步深入到 `GPC` 与 `SM` 的功能模块（`US12020035 FIGS. 10, 11A, 11B, 12`）：

![US12020035 FIG. 11A: 通用处理簇（GPC 1050）内部控制流及耦合了张量内存访问单元（TMAU 112）的 SM](images/US12020035/17_273_320_1234_1714_0.jpg)

*图解（`US12020035 FIG. 11A`）：在通用并行处理单元（`PPU 1000`）视图下，`GPC 1050` 通过顶部的 `Pipeline Manager 1110`、左下角的 `WDX 1180`（工作分发交叉开关）以及底部的 `MMU 1190` 与片上主交叉开关 `XBar 1070` 相连。每个数据处理簇 `DPC 1120(V)` 内含 **M-Pipe 控制器 `MPC 1130`**（负责管理 SM 上的 CTA 启动、屏障与退出冲刷）、图形图元引擎 `Primitive Engine 1135` 以及核心计算单元 **`SM 1140`**。特别注意 `SM 1140` 下方挂载的三个专用访问/加速单元：**`TMAU 112`（张量内存访问单元，正是发起可编程多播加载指令的核心硬件！）**、`Texture 1142`（纹理单元）与 `TTU 1143`（树遍历单元）。（注：在通用并行计算 GPGPU 模式下，`PROP 1115` 与 `Raster Engine 1125` 等固定图形管线会被旁路，`col. 23 ll. 30-45`。）*

最后看单个现代 **`SM`** 的内部微架构（`US12020035 FIG. 12` 与 `US20230289189A1 FIG. 2C`，可与第 2.2 节早期 `SPM 310` 的 `FIG. 3C` 直观对照）：

![US12020035 FIG. 12: 流式多处理器（SM 1140）内部组成与片内互连](images/US12020035/19_328_403_1130_1536_0.jpg)

*图解（`US12020035 FIG. 12`）：`SM 1140` 内部同样是一个微缩的计算+互连系统：`Instruction Cache 1205` 向 `Scheduler Unit 1210(K)` / `Dispatch 1215` 供指，驱动海量线程束（Warp，每 Warp 32 线程）访问 `Register File 1220`，并在运算核心 `Core 1250(L-1)`（含 FP32/INT32/FP64/Tensor Cores）、特殊函数单元 `SFU 1252(M-1)` 和加载/存储单元 `LSU 1254(N-1)` 上并行执行。**重点关注底部的两层**：SM 内部有一个本地交叉开关 **`Interconnect Network 1280`**，连接寄存器堆、`LSU` 与最底部的 **`Shared Memory/L1 Cache 1270`**（容量例如 128KB 或 `US20230289189A1 FIG. 2C` 中的 192KB），再向下进出 `MMU 1290` 与片上网络交互。近期两份专利所操作的 `DSMEM` 数据段，物理上就存放在每个 SM 的这块 **`Shared Memory/L1 Cache 1270`** 的 SRAM 存储体（Banks）之中！*

---

### 6.3 软件执行层级的同步演进：从 Grid-CTA、软件 Cooperative Groups 到硬件亲和 CGA

理解了现代芯片的物理层级（`GPU -> uGPU -> GPC -> CPC -> TPC -> SM`），我们就能立刻明白为什么软件编程模型必须随之升级。

在早期及传统 CUDA 模型中（见第 2.2 节 `US9098383B1`；中生代第 5.2 节 `US10915445 col. 15 ll. 12-40` 虽已引入软件调度的 `Cooperative Groups` API 支持跨块同步，但仍无硬件域空间亲和调度与跨核 SRAM 暴露），线程硬件层级只有扁平的四层：`Grid -> CTA (Thread Block) -> Warp -> Thread`（`US20230289189A1 [0098]-[0105], FIGS. 8, 9, 10A`）。硬件只保证 **1 个 CTA 内的所有线程被分配到同 1 个 SM 上并发驻留运行**（注：此处“并发/同时运行”指所有线程束 Warp 均在 SM 上获得资源槽位并由 Warp 调度器交错推进，而非所有线程在完全相同的时钟周期发射指令）；而同一个 Grid 里的不同 CTA 可能被分配到芯片任意位置的 SM 上，甚至可能因为资源不足而一前一后 **串行执行**！这意味着：如果 CTA 0 想直接去读 CTA 1 在另一个 SM 上的共享内存，CTA 1 可能压根还没启动，或者跑在完全跨区的另一个 `uGPU` 上，甚至会因为互相等待而直接死锁（`[0105]`）。

为此，近期专利引入了与 GPU 物理硬件拓扑严格对齐的 **协作组阵列（CGA）新层级**（`US20230289189A1 [0109]-[0149], FIGS. 10A-10B, 12`）：

![US20230289189A1 FIGS. 10A & 10B: 传统四级线程层次与新增的 CGA（GPU-CGA / uGPU-CGA / GPC-CGA）层次对比](images/US20230289189A1/14_282_588_1201_1269_0.jpg)

*图解（`US20230289189A1 FIGS. 10A & 10B`）：对比左侧 `FIG. 10A Prior Art Hierarchy`（`Grid -> CTA -> Warp -> Thread`），右侧 `FIG. 10B New Hierarchy` 在 `Grid` 与 `CTA` 之间插入了标有 `NEW` 的三级可嵌套硬件亲和层：**`GPU-CGA` -> `uGPU-CGA`（虚线框，可选）-> `GPC-CGA`**。每一种 CGA 都向硬件显式声明了空间亲和域（Spatial Affinity）：例如 `GPC_CGA` 要求其包含的所有 CTA **必须被共同调度（co-scheduled）到同一个 `GPC` 内的一个或多个 SM 上并发驻留运行**（`[0130]-[0141]`；注意“并发驻留”并不意味着所有 CTA 在同一时钟周期瞬间完成启动或同周期退出，故需配合第 7.5 节的 `CGABAR` 启动/退出硬件屏障使用，`[0235], [0267]`）！*

![US20230289189A1 FIG. 12: 四种网格组织类型（Legacy Grid、GPC_CGAs、GPU_CGAs 及两级嵌套的 GPU_CGAs of GPC_CGAs）](images/US20230289189A1/16_284_810_1116_1279_-1.jpg)

*图解（`US20230289189A1 FIG. 12`，注：原图下方两个子标题 `12(3). GPU_CGAs` 与 `12(4). GPU_CGAs of GPC_CGAs` 在排版中位于图外下方）：*
- `12(1). Legacy Grid`（`GRID_CTA`）：传统 $18 \times 12 \times 1$ 的独立 CTA 网格，无跨 CTA 并发或位置保证；
- `12(2). GPC_CGAs`（`GRID_GPC_CGA`）：相同纹理图案的相邻 $3 \times 2 \times 1 = 6$ 个小方格（标有 `G P C C G A`）组成一个 `GPC_CGA`，**硬件保证这 6 个 CTA 要么在同一个 `GPC` 内全部获得资源并发驻留启动，要么一个都不启动**，从而安全开启 SM-to-SM 通信、硬件 CGA 屏障与多播支持；
- `12(3). GPU_CGAs`（`GRID_GPU_CGA`）：粗黑线划分出 $2 \times 2 \times 1$ 个 `GPU_CGA`（每个含 $9 \times 6 \times 1$ 个 CTA），由硬件保证同一 `GPU_CGA` 的所有 CTA 同时驻留在同一颗 GPU 上（替代以往靠软件调度的 Cooperative Groups API）；
- `12(4). GPU_CGAs of GPC_CGAs`（`GRID_GPU_GPC_CGA`）：两级嵌套——粗黑框保证整个大组落在同一颗 GPU 上，内部相同花纹的 $3 \times 2$ 小组又保证各自落在同一个 `GPC` 内（`[0145]-[0149]`）。

为了兑现“**要么整个 CGA 共同获得足够资源并发启动，要么一个都不启动**”的硬件承诺，芯片前端的计算工作分发器 **`CWD 420`**（承担与早期 `Work Distribution Unit 200` 相近的工作分发职责并做多级扩展）在实施例中升级为了感知硬件拓扑的多级统一工作分发器（`Unified Work Distributor, UWD`），包含顶层的 **`GPU2GPC WD 420a`** 与每个虚拟 GPC 专属的 **`GPC2SM WD 420b(0)..(7)`**（`US20230289189A1 [0169]-[0204], FIGS. 15A, 15B, 15C-2`）：

![US20230289189A1 FIG. 15B: 感知 GPC/SM 层级的多级工作分发器（GPU2GPC WD 与 GPC2SM WD）](images/US20230289189A1/21_311_207_1160_2012_0.jpg)

*图解（`US20230289189A1 FIG. 15B`）：右侧 `GPU2GPC WD 420a` 负责把 `GPC_CGA` 分发给各个 GPC（`GPC0~GPC7`）；左侧对应的 `GPC2SM WD 420b(0)~420b(7)` 负责在各自 GPC 内的 SM（`SM0~SM39`）上执行 **两遍（Two-Pass）投机启动（Speculative Launch，`[0186]-[0204]`）**：*
- **第一遍（Pass I: Speculative Query）**：假设一个 `GPU_CGA` 包含 $N$ 个 `GPC_CGA`，`GPU2GPC WD 420a` 向各 `GPC2SM WD 420b` 发送查询（Query）命令；每个 `GPC2SM WD` 利用每 SM 的空闲槽位寄存器（`free slot`）和投机启动寄存器（`launch slot`，多轮迭代中按 `free slot - current launch slot` 扣减已投机占用的资源）试探能否装下分配给它的 `GPC_CGA` 的全部 CTA，绝不真正下发任务。`GPU2GPC WD` 收集并累加各 GPC 返回的 `valid` 计数，并在多轮查询迭代中持续尝试直至累计够 $N$ 个 `valid`；若遍询后仍无法集齐足够的 `valid` 空闲槽位，则直接终止本次启动会话并稍后重试，防止部分启动引发死锁（`[0188]-[0191]`）。
- **第二遍（Pass II: Reset, Then Query+Launch）**：第一遍确认整组 CGA 都能装下后，`CWD` 先复位所有 `GPC2SM WD` 的 `launch slot` 寄存器并分配 `GPU CGA` 顺序号（用于保序重排），随后逐个对成员 `GPC_CGA` 重复执行 `query + launch` 实际启动，生成 `sm_mask` 启动掩码包广播给各 SM 的 `MPC`（`[0166]-[0168], [0199]-[0204]`）。这里硬件支持两种不同的 **CTA 放置模式**（`[0193]-[0196]`）：
  1. **`LOAD_BALANCING`（负载均衡模式）**：优先把 CTA 分给当前最空闲的 SM，因此**同一个 `GPC_CGA` 里的多个 CTA（甚至全部小 CTA）可能会被放到同一个物理 SM 上共驻运行**；
  2. **`MULTI_CAST`（多播模式）**：严格限制 **同一个 CGA 在每个物理 SM 上最多只放置 1 个 CTA**（优先选择所有 SM 都能接纳 CTA 的分区，再选部分 SM 可用的分区）。这保证了同一 CGA 的各个 CTA 必定分散在不同 SM 上，从而充分利用这批不同 SM 所提供的互连资源，并直接配合第 8 章的硬件多播机制（注：该模式仅限制同一 CGA 自身的共驻，并不禁止该物理 SM 同时驻留其他 CGA 或任务的 Warp）！

---

### 6.4 全局互连全景图：“谁连着谁”？

现在，让我们把现代物理层级与片上网络（NoC）彻底拼合起来，回答最核心的问题：**在整颗现代 GPU 和单个 GPC 内部，到底是“谁连着谁”？数据走哪条路？**

请先看 `US20230289189A1` 中信息量最大的一张全局/局部互连对比总图——**`FIG. 21A`**：

![US20230289189A1 FIG. 21A: GPC 内部三大 CPC 与两条核心片上网络（黑色 L2 全局流量 vs. 点状阴影 SM2SM 局部流量）的完整连接图](images/US20230289189A1/30_225_250_1317_1964_0.jpg)

*图解（`US20230289189A1 FIG. 21A`，重点对照左侧图例：**纯黑箭头 = `L2 traffic` 全局缓存访存流量**；**点状浅灰箭头 = `SM2SM traffic` 跨 SM 分布式共享内存流量**）：*

这张图把现代英伟达 GPU 片上网络的精髓清晰展现出来——**每个 `GPC` 内部同时连接着两张主干职责分明、局部 SM-to-SM 数据不占用全局 `MXBAR` 主干及 `L2` 数据带宽的交换网络（`MXBAR` 与 `GXBAR`），而在每个 `CPC` 内部又复用了共享前端接口链路（共享的前端与出口仲裁级仍可对两类流量做仲裁共享）！** 我们顺着图中的精确模块与端口数字逐级梳理“谁连着谁”：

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

让我们用一张综合近期两份专利实施例的正向 Mermaid 拓扑图，把 **“谁连着谁”** 以及近期两份专利各自聚焦的硬件舞台一次性定格下来（注：图中将 `US20230289189A1 FIG. 21A` 的 GPC 内部双通路与 `US12020035 FIGS. 2A, 7, 8` 的 `LRC`、`GXC` 多播响应通路做了跨专利功能性拼接，便于建立全局视图；两份近期专利对请求/响应交叉开关边界的抽象层级差异详见第 8.1 节）：

```mermaid
flowchart TD
    subgraph GPC["单个 GPC 内部拓扑 (3 个 CPC x 6 个 SM = 18 个 SM)"]
        subgraph CPC0["CPC0 (SM0 ~ SM5, 其余 CPC1/CPC2 结构完全对称)"]
            EG01["GPCARB EG0, EG1 (出口仲裁 / 1:M 多播复制开关)"]
            SM_GRP["6 个 SM (Cores + TMA + 本地 DSMEM/SMEM；每 SM 4 路 gnic2tex 入 / 1 路 tex2gnic 出)"]
            MMU0["GPCMMU / uTLB (L2 流量做虚实地址转换；SM2SM 流量做地址哈希)"]
            IG0["GPCARB IG (入口仲裁与流量分叉点)"]

            EG01 -->|"2 x 12 gnic2tex"| SM_GRP
            SM_GRP -->|"2 x 3 tex2gnic (经 TPCARB)"| MMU0
            MMU0 -->|"6 mmu2gpcarb"| IG0
        end

        GXBAR["GXBAR (GPC 内部专用 SM-to-SM 交叉开关: 双 6x6 平面 GX0/GX1) —— 专利五 US20230289189A1 核心舞台"]
        GXC["GXC / GXC_CPC x3 (CPC 位掩码过滤层 - US12020035 FIG. 8)"]

        IG0 ==>|"SM2SM 4 (x3 CPC = 12)"| GXBAR
        GXBAR ==>|"SM2SM 12 -> 每 CPC 分发 SM2SM 4"| EG01
        GXC -->|"匹配 cpc_id 后经 GNIC 转发"| EG01
    end

    subgraph GlobalMemNoC["跨 GPC 全局访存网络与 L2 子系统 【专利六 US12020035 核心舞台】"]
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

看懂了上面这张图，你就已经站在了现代英伟达 GPU 片上网络设计的制高点：
- **第 7 章**，我们将沿着粗线框出的 **GPC 内部闭环（`SM -> TPCARB -> uTLB -> GPCARB-IG -> GXBAR -> GPCARB-EG -> SM`）**，彻底拆解 `US20230289189A1` 的分布式共享内存（DSMEM）；
- **第 8 章**，我们将沿着通往下方全局网络的 **跨层多播环路（`SM -> REQ XBAR -> LRC -> L2 -> LRC -> RESP XBAR -> GXC -> GPCARB-EG -> 多个 SM`）**，彻底拆解 `US12020035` 的可编程数据多播（Multicast）；
- **第 9 章**，我们将把视角拉高到多裸片粒（Multi-Dielet）封装层面，沿着 `US12645596B2` 彻底拆解 **`MXBAR` 如何向上经 `HXBAR` 连接 `HSHUBNVL / HSHUBC2C`，以及 `FBHUB / MMU` 如何经 `CXBAR` 完成跨片硬件辅助页迁移协同**！

---

## 第 7 章：【近期演进·上】深入 SM-to-SM 网络与分布式共享内存（DSMEM，基于 US 2023/0289189 A1）

本章聚焦近期第一份姊妹专利 **`US 2023/0289189 A1`（Distributed Shared Memory）**，从应用痛点出发，逐层剖析：多个 SM 上的本地内存如何拼成统一寻址的 `DSMEM`？指令发出的逻辑 CTA 编号如何一步步翻译成物理片上网络路由？`GXBAR` 内部那两块 $6 \times 6$ 交换芯片究竟是怎么连线的？跨 SM 并发读写时又如何避免死锁、减少确认包风暴并保证退出安全？

---

### 7.1 设计动机：打破“邻里借书必须先还回图书馆”的 SM 孤岛

在早期（如第 2.2 节 `US9098383B1 FIG. 3C`）、中生代（如第 5.2 节 `US10915445 FIG. 5A`, `col. 14 ll. 22-24`）及传统 GPU 架构中，每个 SM 内部的共享内存（`SMEM`）仅允许运行在该 SM 本身上的线程通过 `LDS`（Load from Shared Memory）、`STS`（Store to Shared Memory）、`ATOMS`（Atomic on Shared Memory）指令访问（`US20230289189A1 [0031]`）。专利在 `[0032]` 段打了一个非常传神的比方：

> *“This scenario was sort of like permitting all members of the same household to share a library book amongst themselves but then requiring the book to be returned to the library in order to share the book with a neighbor.”*
> （这就好比允许同一户人家在家里传阅一本借来的书，但如果你想把这本书借给隔壁邻居看一眼，却必须先把书退回远处的市图书馆（`L2 Cache`），再让邻居自己跑去市图书馆借出来！）

这种“绕道 `L2 Cache`”的跨 SM 通信在强扩展场景下造成了两大不可接受的性能瓶颈（`[0079]-[0080]`）：
1. **Split-K 并行归约（Parallel Reductions）延迟高、抢带宽**：在深度学习小 Batch 或窄矩阵乘法中，常把累加维度 $K$ 切分给多个 SM 并行计算部分和（Split-K），最后需要把多个 SM 的部分和累加起来。没有 `DSMEM` 时，只能在 `L2 Cache` 里做归约，既慢又挤占宝贵的 L2 访存带宽；有了 `DSMEM`，一个 SM 可以直接把部分和写进另一个 SM 的共享内存甚至直接发跨 SM 归约包！
2. **超高算力下的高频同步墙（每 64~256 个时钟周期就要同步一次！）**：专利 `[0080]` 披露了一个惊人的工程量级——*“the math throughput of the SM when doing the inner loop of GEMM kernels has become so high that synchronization is required every 64-256 clock cycles across all the CTAs in the CGA.”*（现代 SM 执行 GEMM 内循环的数学吞吐实在太高了，以至于同一 `CGA` 内的所有 CTA **每隔 64 到 256 个时钟周期** 就必须跨 SM 同步一次！）如果走高延迟的 `L2 Cache`，计算核心绝大部分时间都会卡在等同步上；唯有依靠 `GPC` 内部的低延迟 `SM2SM` 专用网络，才能让跨 SM 同步不再成为算力瓶颈。

#### `CGA` 下的两类共享内存：`DSMEM` vs. `CGA Linear Shared Memory`

为此，专利为同一个 `GPC_CGA` 内的协作线程块提供了两类互补的共享存储机制（`[0207]-[0232], FIGS. 16A-16B, 17C`）：

![US20230289189A1 FIGS. 16A & 16B: 跨 SM 物理分布的 DSMEM 段经由专用互连构成的统一逻辑共享空间](images/US20230289189A1/24_412_402_939_1616_0.jpg)

*图解（`US20230289189A1 FIGS. 16A & 16B`）：*
- 上半部分 `Fig. 16A` 展示了物理视图：`SM0`（运行 `CTA0`，本地 `Shared Mem` 中划出 `DSMEM0`）、`SM1`（运行 `CTA1`，含 `DSMEM1`）……直至 `SMN`（运行 `CTAN`，含 `DSMEMN`），通过底部的 **`Dedicated DSMEM Interconnect`（专用 DSMEM 互连网络）** 相连，直接支持跨 SM 的 **`Reads, Writes, Atomics`**。
- 下半部分 `Fig. 16B` 展示了程序员看到的逻辑视图：分散在各个 SM 里的 `DSMEM0`、`DSMEM1`……`DSMEMN` 共同组成了同一 `CGA` 内任意 CTA 均可直接寻址访问的分布式共享内存池（`Any CTA in CGA can access`）。

![US20230289189A1 FIG. 17C: 按硬件域（GPC_CGA）严格隔离的 CTA DSMEM 与 CGA Linear Shared Memory](images/US20230289189A1/26_339_561_974_1325_-1.jpg)

*图解（`US20230289189A1 FIG. 17C`）：图中同时展示了 `GPC_CGA 0`（包含运行在 `SM 0`、`SM 1` 上的两个 CTA）与 `GPC_CGA 1`（包含运行在 `SM 2`、`SM 3` 上的两个 CTA）。注意两点关键设计：*
1. **两级互补容量**：除了驻留在各 SM 片上 SRAM 内的低延迟 **`CTA DSMEM`**（通过水平双向箭头跨 SM 直访），每个 `GPC_CGA` 还可以访问一块位于全局内存（由 `L2 Cache` 缓存、底层为 DRAM）中的 **`CGA Linear Shared Memory`（CGA 线性共享内存）**。当共享数据量超大、塞不进各 SM 的片上 `SMEM` 时，可放入线性编址的 `CGA Linear Shared Memory`；硬件 `CWD` 通过分配唯一的 `CGA_linear_memory_slot` 槽号进行限流（Throttling），既无需改动 `MMU`/`L2` 硬件，又能控制总内存占用（`[0218]-[0232], FIGS. 13, 14A-14B`）。
2. **严格的硬件域安全隔离**：`GPC_CGA 0` 内的线程只能在 `SM 0` 和 `SM 1` 之间互访 `CTA DSMEM` 及专属的线性共享内存，**绝对无法越界看到或访问 `GPC_CGA 1`（`SM 2`、`SM 3`）的 `DSMEM`**，反之亦然（`[0220]`）。这种硬件隔离对多租户并发执行至关重要。

---

### 7.2 DSMEM 地址空间映射与“源端两表+选择器、目的端 CAM”接力路由机制

既然 `DSMEM` 物理上散落在同一个 `GPC` 内不同 SM 的本地 SRAM 里，甚至一个 CTA 在启动前根本不知道自己和同伴会被调度器分到哪几个物理 SM 上，那么 **线程里写的一条访存指令，是怎么精准找到同伴所在的物理 SM 和具体 SRAM 偏移地址的？**

专利通过 **“分段式通用地址空间窗口 + 源端两级查表与 `32:1` 选择器 + 目的端 `ShMemBase CAM` 关联匹配”** 完美解决了虚拟化寻址问题（`[0236]-[0264], FIGS. 18, 19`）。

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

#### （2）从逻辑 `CgaCtaId` 到物理 `SM_id` 与物理 SRAM 基址的“源端两表+选择器 → 目的端 CAM”接力（`FIG. 19`）

当源 SM（`Source SM`）上的某个线程束（物理编号 `WarpId = X`）执行上述指令、想要访问同一 CGA 内逻辑编号为 `CgaCtaId = A` 的同伴 CTA 时，硬件如何路由？请看专利 **`FIG. 19`** 揭示的源端两表查询 + `32:1` 选择与目的端 CAM 匹配流水线：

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
   - 源 SM 将目标物理 `SM_id` 交给片上网络（`5008`）做硬件路由，同时在数据包中携带 **`{GpcLocalCgaId (8-bit), CgaCtaId (5-bit)}`** 及经编码的段内偏移字段（如短写包 `[0250]` 中的 `U011 cgamem_offset` 及子行掩码字段，详见 §7.4 位宽分析）。
   - 数据包抵达目的 SM（`Target SM / Dest SM`）后，目的 SM 用 `{gpc_local_cga_id, cta_id_in_cga}` 作为查找标签（`look_up_tag`），在 8 项的 **内容可寻址存储器 `ShMemBase CAM (8 entry)`（`5010`，即 `shmem_base_CAM[k]`）** 中做并行关联匹配！
   - **细节追问：既然已经路由到了目标 SM，为什么 CAM 匹配标签里除了 `gpc_local_cga_id`，还必须带上 `cta_id_in_cga`？**
     专利 `[0264]` 专门点破了原因：因为在 `LOAD_BALANCING` 调度模式下，**同一个 CGA 里的多个不同 CTA 完全有可能被分配到同一个物理 SM 上运行**！只有同时匹配 `{gpc_local_cga_id, cta_id_in_cga}`，才能唯一确定该 CTA 在目标 SM 本地 SRAM 中可重定位分配的物理基址 **`U011 shared_memory_base`**（按特定存储块粒度编码的 11 比特基址，原文未披露具体对齐粒度）和容量上限 **`U018 shared_memory_size`**（18 比特大小，`[0263]`）！
   - 如果 CAM 未命中（说明目标 CTA 已退出或非法），或请求访问范围超出了 `shared_memory_size`，目标 SM 立即拦截访问并向源 SM 发回错误通知包（`[0264], [0290]`）。

---

### 7.3 GPC 内部 SM-to-SM 物理网络拓扑与多平面路由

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

![US20230289189A1 FIG. 21B: GPC 级 SM-to-SM 交换网络（GXBAR：双 6x6 开关 GX0 与 GX1 连接 3 个 CPC 共 18 个 SM）的完整端口连线图](images/US20230289189A1/32_244_189_1290_2012_0.jpg)

*图解（`US20230289189A1 FIG. 21B`，图中 `SRC` 在左、`DEST` 在右、`Data Flow` 箭头从左向右）：*
- **注意左右两侧的 `SM0 ~ SM17` 是同一批物理 SM**：左侧 `SRC` 表示它们作为发送端时的入口连接，右侧 `DEST` 表示它们作为接收端时的出口连接（`[0304]`）。
- **左侧入口汇聚（`SRC -> IG0 / IG1 / IG2`）**：
  - `CPC0` 的 6 个 SM 按奇偶排列为 `{SM0, SM2, SM4}` 与 `{SM1, SM3, SM5}`，6 条输入线汇聚到 `CPC0` 的入口模块 **`IG0 (GPCARB IG)`**；
  - `CPC1` 的 `{SM6, SM8, SM10}` 与 `{SM7, SM9, SM11}` 汇聚到 **`IG1 (GPCARB IG)`**；
  - `CPC2` 的 `{SM12, SM14, SM16}` 与 `{SM13, SM15, SM17}` 汇聚到 **`IG2 (GPCARB IG)`**。
- **中间核心交换层（`GPC Level Network`：双 $6 \times 6$ 交换平面 `GX0` 与 `GX1`）**：
  - 专利在此实施例中采用了 **两个并行的 $6 \times 6$ 交叉开关 `GX0`（端口 `0~5`）和 `GX1`（端口 `0~5`）**，合计提供 12 个输入端口与 12 个输出端口的逻辑 $12 \times 12$ 跨簇全连通能力（与 `FIG. 21A` 中的 `SM2SM 4` × 3 = `SM2SM 12` 吻合；注：由两块独立 $6 \times 6$ 开关并联组成的逻辑 $12 \times 12$ 网络不等于任意 12 端口置换均无内部冲突的单体 $12 \times 12$ Crossbar，图中两侧虚线还标注了 `6 Ports In GPC Other` 的端口边界）。
  - 仔细追踪图中从 `IG0, IG1, IG2` 连向 `GX0` 和 `GX1` 左侧输入端口 `0~5` 的每一根斜线（**每个 `IG` 对每个交换平面各有 2 条输入连接**）：
    - **`IG0`（来自 `CPC0`）输出 4 根线**：2 根接入 `GX0`（端口 `0` 和端口 `3`），2 根接入 `GX1`（端口 `0` 和端口 `3`）；
    - **`IG1`（来自 `CPC1`）输出 4 根线**：2 根接入 `GX0`（端口 `1` 和端口 `4`），2 根接入 `GX1`（端口 `1` 和端口 `4`）；
    - **`IG2`（来自 `CPC2`）输出 4 根线**：2 根接入 `GX0`（端口 `2` 和端口 `5`），2 根接入 `GX1`（端口 `2` 和端口 `5`）。
- **右侧出口分发（`GX0 / GX1 -> EG0..EG5 -> DEST SM0..SM17`）**：
  - 每个 CPC 拥有 **两个出口仲裁块（`EG`）**，专门按 **偶数 SM /奇数 SM** 分组管辖 3 个 SM（**每个 `EG` 从每个交换平面各接收 1 条输出连接**）！追踪图中右侧连线：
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

### 7.4 网络报文格式、双虚拟通道（VC）与微架构流控通路

有了物理通路，数据包在上面长什么样？一去一回如何防止死锁？

#### （1）9 类 SM-to-SM 操作、10 种报文结构与短写包位域拆解

专利 `[0249]-[0251]` 的附表列出了在 `tex2gnic` / `gnic2tex` 与 `GXBAR` 上传输的 **9 类 SM-to-SM 操作及其涉及的 10 种不同报文结构**（其中写数据包 `xx2shmem_wr_data_pd` 被长写、长归约与长原子三类操作共用；对比早期 `US9098383B1` 重点披露的分离式写命令与关联写数据包双通道配对机制，此处小粒度短写、拼接短归约与拼接短原子均采用单包编码——其中短写示例结构体 `[0250]` 内联了 `wdat[4]` 写负载，而大负载长写/长原子/长归约则采用首包命令包 + 后续写数据包的多包分离传输），并将它们严格绑定到两条虚拟通道（VC）上：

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
- **同步与屏障关联字段**：`U001 phase_id`（1 比特相位号，取 `0` 或 `1`，专用于第 7.5 节避免整个 SM 停顿的双相位 `MEMBAR`！）+ `U015 barrier_addr`（15 比特屏障地址）+ `U001 barrier_addr_valid`（1 比特屏障有效标志，支持写数据的同时直接触发硬件同步屏障更新！）。

#### （2）请求走 `VC-B`、响应走 `VC-RESP` 的协议死锁避免闭环（`FIG. 21D` & `FIG. 22`）

为什么所有主动请求要走 `VC-B`（Blocking VC），而所有读返回和写确认要走 `VC-RESP`（Response / Non-Blocking VC）？这正是第 3 章 `US8539130` 虚拟通道防死锁思想在对称点对点网络上的深化——旨在**避免“双方新发出的请求塞满缓冲区，从而堵死对方发回的响应包”这一典型请求-响应协议死锁模式**（`[0304]`）。请看 **`FIG. 21D`** 与 **`FIG. 22`**：

![US20230289189A1 FIG. 21D: 源 SM 与目标 SM 之间通过 VC-B（请求）与 VC-RESP（响应）构成的完整闭环路由](images/US20230289189A1/34_227_421_1231_1325_-1.jpg)

*图解（`US20230289189A1 FIG. 21D`）：*
- **左下至右上的实线去程（全部运行在阻塞请求通道 `VC-B`）**：`Source SM (SM-req)` 发出 `sm2sm_request` $\rightarrow$ `tex2gnic_fold (VC-B)` $\rightarrow$ `TPCARB` $\rightarrow$ `uTLB`（地址哈希）$\rightarrow$ `mmu2gpcarb_ltp_fold (VC-B)` $\rightarrow$ 源侧 `GPCARB-Ingress` $\rightarrow$ **`GXBAR`** $\rightarrow$ 目的侧 `GPCARB-Egress` $\rightarrow$ 4 路地址映射的 `gnic2tex_data (VC-B)` $\rightarrow$ 送达 `Target SM (SM-resp)`。
- **右上回绕至左上的返回程（全部切换到独立的响应通道 `VC-RESP`）**：`Target SM (SM-resp)` 生成 `sm2sm_response`（读数据或合并写确认）$\rightarrow$ 经自己的 `tex2gnic_fold (VC-RESP)` $\rightarrow$ `TPCARB` $\rightarrow$ `uTLB` $\rightarrow$ 目的侧 `GPCARB-Ingress` $\rightarrow$ 再次穿越 **`GXBAR`**（虚线箭头表示响应可走 `GXBAR` 内的不同路由分支回到源侧，`[0309]`）$\rightarrow$ 源侧 `GPCARB-Egress` $\rightarrow$ 4 路 `gnic2tex_data (VC-RESP)` $\rightarrow$ 回到 `Source SM (SM-req)`！

再把放大镜推到最深处——看看 **`FIG. 22`** 中两个对称的 SM（`SM_m` 与 `SM_n`）内部的缓冲队列、信用检查器（Credit Check）与写确认合并器是如何咬合工作的：

![US20230289189A1 FIG. 22: SM_m、片上互连（SM-to-SM XBAR）与 SM_n 之间的虚拟通道队列、信用检查与写确认合并微架构图](images/US20230289189A1/35_313_231_1033_1967_0.jpg)

*图解（`US20230289189A1 FIG. 22`，图中左侧为 `SM_m`、中间为 `Interconnect (TPCARB, uTLB, GPCARB, GNIC, emux)`、右侧为 `SM_n`）：*

由于原图连线密集，我们一边对照原图模块，一边用严格对应原图连线的 Mermaid 微架构数据流图梳理其中的关键机制（注：原图中每个 SM 的 `VC1 Credit check` 均位于该 SM **向外发送** `RD Resp./WR Ack` 的出口路径上；而源 SM 收到返回响应后的“响应匹配与未决事务计数器核销”见于 `FIG. 23B` 步骤 `6026` 及正文 `[0282], [0310]`，在下方 Mermaid 图中以显式标注的功能抽象框区分，不与发送端 `VC1 Credit check` 混淆）：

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

### 7.5 硬件同步、写确认合并、双相位 MEMBAR 与生命周期安全

在跨 SM 分布式共享内存中，**“数据能传过去”只是成功了一半，“什么时候能安全开始读、什么时候算全部写完、什么时候能安全退出销毁”才是分布式硬件设计的真正难点。** `US20230289189A1` 为此设计了四重硬件保障机制。

#### （1）启动与退出的两道“铁路道口栏杆”：`CGABAR.ARRIVE / WAIT`（`FIG. 20`）

虽然 `CWD` 保证了同一个 CGA 的所有 CTA 会并发驻留运行，但硬件把这批 CTA 逐个分配到 SM 上、分配好各自的 `DSMEM` 段并广播更新完所有 SM 的 `SM2SM Routing Table`，客观上并不会在同一时钟周期瞬间完成，而是存在一段启动与分配时间窗口（`[0235], [0260], [0267]`）。专利把这比作“大学新生开学搬进各自宿舍需要时间”：如果动作快的 `CTA0` 刚进宿舍就立刻发包去读 `CTA3` 的 `DSMEM`，`CTA3` 可能还没完成内存分配！同理，在快结束时，如果算得快的 `CTA0` 提前彻底退出了，它名下的 `DSMEM0` 就会被释放回收，导致还在运行的 `CTA3` 去读 `DSMEM0` 时直接踩空报错（`[0268]`）！

为此，专利在 `FIG. 20` 中设计了由 `GPM`/`MPC` 硬件管理的 **启动与退出双硬件屏障**，并在指令集中新增两条屏障指令（`[0269]-[0277]`）：
- **`CGABAR.ARRIVE`**：先在软件层同步当前 Warp 内的所有线程，随后向 `MPC` 触发一条 Warp 级到达消息，并将状态位设为 `Warp[WarpID].CgaBarWait = 1`。**注意其非阻塞特性与停顿例外**：`CGABAR.ARRIVE` 发出后不会阻塞等待本轮屏障清除；但如果该 Warp 的 `CgaBarWait` 已经为 `1`（即上一轮到达的屏障尚未完成等待清除），新的 `CGABAR.ARRIVE` 将被暂停发射（stalled from issuing，`[0273]-[0275]`）。
- **`CGABAR.WAIT`**：真正发生阻塞等待的指令，每个 CTA 在此阻塞，直到该 CGA 内所有活跃 CTA 均已到达并由 `MPC` 清除屏障（`[0277]`）。

*(注：专利 PDF 第 29 页 `FIG. 20` 的图面文字在文档提取时被识别为纯文本，位于 `US20230289189A1.md` 第 193~225 行，而 `images/US20230289189A1/29_553_1578_37_35_-1.jpg` 仅截出了宽 35 × 高 37 像素（`35×37`）的道口栏杆转轴小图标；下面我们严格依据原稿第 193~225 行图面文字及正文 `[0267]~[0277]` 段还原 `FIG. 20` 的双栏杆门控时序图)*：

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
  2. **对共驻同一物理 SM 上的其他无关 CGA（以及允许在新相位并发推进的独立流量）**：一般而言，同一个物理 SM 上可能同时交错运行着属于**多个不同 CGA** 的 CTA！如果只有一套计数器，一旦某个 CGA 执行 `MEMBAR`，为了等计数器归零就不得不把整个 SM 上所有其他无关 CGA 的新访存也一并冻住。为此，每个 SM 维护两套未决事务计数器——**`Phase 0` 计数器和 `Phase 1` 计数器**，并在每笔请求及对应的数据响应/ACK 中携带 1 比特 `phase_id`！一旦遇到 `MEMBAR`，SM 立即**翻转活跃相位（如 `Phase 0 -> Phase 1`）**！翻转后，同 SM 上不受该屏障阻塞的其他 CGA 访存（或后续章节中允许交叠推进的新相位异步操作）全部打上 `phase_id = 1` 记入 `Phase 1` 计数器继续正常发射，而当前 `MEMBAR` 只需等待旧的 **`Phase 0` 计数器归零** 即可完成！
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

## 第 8 章：【近期演进·下】深入可编程数据多播（Programmatic Multicast，基于 US 12,020,035 B2）

如果说第 7 章的 `DSMEM` 与 `GXBAR` 解决了同一个 `GPC` 内部各 SM 之间的 **“横向点对点互访”**，那么近期第二份姊妹专利 **`US 12,020,035 B2`（Programmatically Controlled Data Multicasting Across Multiple Compute Engines）** 则站在 `CGA` 和 `DSMEM` 的肩膀上，彻底重塑了从全局 **`L2 Cache` 到多个 SM 之间的“纵向一对多数据分发”**。

---

### 8.1 设计动机与编程执行模型：Leader-Follower 协同取数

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

### 8.2 多播指令编码与随包元数据（In-Flight Metadata）设计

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
  > 专利明确指出：虽然在一些实施例中 `CGA` 内的全部 CTA 都可作为多播目标，但在采用 `URc` 高 16 比特位掩码（`16-bit mask`）编码目标 CTA 的实施例中（每一位对应一个 `CTA ID`），尽管一个 `CGA` 最多可包含 32 个 CTA（对比第 7.2 节 `FIG. 19` 中的 `32:1` 选择器），**仅有编号落在 `[0:15]` 范围内的前 16 个 CTA 能够参与该多播模式接收**。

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

### 8.3 L2 请求合并器（LRC）：降低 L2 Cache 多播感知需求的解耦枢纽

理解了随包元数据既多又复杂，一个严峻的工程问题立刻浮现：**一颗大型 GPU 上有众多 `L2 Cache Slices`（例如在 `col. 13 ll. 12-14` 的交换网络实施例中有 6 个 FBP × 8 个 Slice = 48 个 L2 Slices），难道为了支持多播，要让所有 L2 缓存分片都去解析多目标接收列表和 TMA 张量元数据吗？**

专利的工程解法是在 `XBAR` 与每个 `L2 Slice` 之间设置一个协议转换与状态暂存中间层——**`LRC`（L2 Request Coalescer，L2 请求合并器）**，使 `L2 Cache` 能够按与单目标普通请求相同或相似的方式（*in a same or similar manner*）处理多播读请求（`FIG. 2B, col. 5 l. 28 – col. 6 l. 7, col. 6 ll. 28-44, Claims 3-4`）。

![US12020035 FIG. 2B: L2 请求合并器（LRC 212）内部三大核心组件与单播/多播转换数据流](images/US12020035/7_481_694_642_1065_-1.jpg)

*图解（`US12020035 FIG. 2B`）：每个 `LRC 212` 与一个 `L2 Slice` 通信（`col. 13 l. 10`），内部包含三大模块：*
1. **`L2 Req Generator 238`（L2 请求生成器，注：正文 `col. 6 l. 34` 曾有一处笔误印作 `228`，以图 `238` 为准）**：接收来自请求交叉开关的多播请求包（`Mcast Req`），将其中包含的多播专属信息（如多播接收者掩码、`ZFILL`、目标偏移等辅助数据）保存进中间的 **`Tracking Circuitry and Metadata Storage 222`（追踪电路与元数据存储器）**，同时向右生成一个 **可不含多目标接收者标识的 L2 读请求（`L2 Req`）** 发给 `L2 Slice`。
2. **`Tracking Circuitry and Metadata Storage 222`**：在 `L2 Slice` 执行读取的延迟期间，保管多播目标列表与辅助元数据；当 `L2 Rsp` 返回时，基于同时包含在 `L2 Req 226` 与 `L2 Rsp 228` 中、能够唯一标识未决 L2 请求的一个或多个共有参数进行匹配（`col. 5 ll. 46-51, col. 13 ll. 37-42`；常见硬件实现如事务 Tag 或 SubID，专利原文未限定具体字段名称）。
3. **`Mcast Rsp Generator 240`（多播响应生成器）**：接收来自 `L2 Slice` 的数据响应（`L2 Rsp`），与 `222` 中存储的元数据匹配以取回关联的多播接收者列表及辅助信息，将其重新封装进多播响应包头（见下文 `FIG. 7` 中由 `mem2xx_data_pd` 封装为 `mem2xx_multicast_data_pd / mem2xx_prog_multicast_data_pd`），向左输出单包形式的 **`Mcast Rsp`** 进入响应交叉开关！

---

### 8.4 响应网络中的两级“分离点（Points of Separation）”复制与交换机微架构

现在，携带一份读取数据和多目标掩码的 `Mcast Rsp`（`230`）离开了 `LRC`，踏上了返回 `GPC` 内多个目标 SM 的征途。这是 `US12020035` 在片上网络（NoC）微架构上最精彩的部分（`col. 13 l. 5 – col. 14 l. 67, FIGS. 7, 8, 9A, 9B`）：**它如何在两级分层交换网中做到“能不复制就绝不提前复制，只在必经的分叉路口（分离点）精准一分多，且既不丢包又不饿死”？**

#### （1）多播传输硬件全局视图与端口配比（`FIG. 7` & `FIG. 8`）

![US12020035 FIG. 7: 从 LRC 经奇偶多点投递交叉开关（706）到 GPC 内各 CPC（GPCARB-EG0/EG1）的多播传输硬件详图](images/US12020035/12_222_254_1315_1921_0.jpg)

![US12020035 FIG. 8: MXBAR（706）通过多点投递连线（802）向 GPC 内各 GXC_CPC（806）并发投递与过滤的结构图](images/US12020035/13_470_599_684_1249_-1.jpg)

*图解（`US12020035 FIG. 7 & FIG. 8` 及 `col. 13 ll. 5-55` 硬件规模与连线逐级核对）：*
- **L2 分片与交叉开关组织（`FIG. 7` 下方 `704` -> 中间 `706`）**：
  - `GPU 700` 包含两个微 GPU（`uGPU 702`），每个 `uGPU 702` 内包含多个 **`LRC 704`**，每个 `LRC 704` 与 1 个 `L2 Slice` 通信。在 `col. 13 ll. 11-24` 描述的具体交换网络实施例中，交换网络 `706` 连接着 **6 个帧缓冲分区（FBPs）**，每个 FBP 含 **8 个 L2 Slices**（每个 Slice 有 2 个端口，合计 48 个 L2 Slices；注：原文未明确限定该 6 FBP 数字是对应单个 `uGPU` 还是对应 `FIG. 6` 整芯片 `3 + 3` 的 6 组 FBP，宜作为该交换网络实施例的独立参数理解）。
  - 在 `LRC 704` 框内，清晰画出了数据包头扩展过程：底层来自 L2 的单播包 `mem2xx_data_pd` 只有 1 组 `SM ID | SUB ID`；叠加上斜线阴影块（暂存的多播元数据）后，变成了携带多组目标 **`SM ID | SM ID | SM ID | SM ID | SUB ID | SUB ID | SUB ID | SUB ID`** 的多播响应包 `mem2xx_multicast_data_pd / mem2xx_prog_multicast_data_pd`！
  - 中间的响应交叉开关 **`Crossbar switch 706`（即 `MXBAR`）** 由 **6 个主开关（`Primary Response Arbiter`）和 6 个副开关（`Secondary Response Arbiter`）** 组成，每个开关连接 8 个 L2 Slices。
  - **奇偶子网拆分（Even / Odd Sub-networks）**：在 `706` 内部，每个开关进一步拆分为 **`Multidrop Even`（偶数号 CPC 子网）** 和 **`Multidrop Odd`（奇数号 CPC 子网）**（专利给出了两种选路实施例：可按目标 `CPC ID` 奇偶性选路 `col. 13 ll. 16-22`，也可由轮询指针 `round-robin pointer` 选择奇偶多点投递子网并把整笔事务调度到同一子网上 `col. 14 ll. 1-5`）。
- **第一级分离点：总线 `802` 物理多点投递（Multidrop）与 `GXC_CPC` 掩码过滤（`FIG. 8`）**：
  - 每个 `GPC 708` 包含 3 个 `CPC 710`；每个 `CPC` 底部设有 **2 个出口仲裁器（`GPCARB-EG0` `714` 与 `GPCARB-EG1`）**，每个仲裁器有 4 个输入端口——因此 **每个 GPC 总共接收 $3 \times 2 \times 4 = 24$ 个来自 `MXBAR 706` 的输入端口**（与第 6.4 节 `US20230289189A1 FIG. 21A` 中的 **`L2 RESP 24`** 完全吻合！）。
  - 如 `FIG. 8` 所示，从 `MXBAR 706` 出来的多点投递连线 **`802`** 在进入 `GPC 708` 的 **`GXC 804`** 接口层时，通过物理连线一分为三，**同时多点投递（Multidrop）给全部三个 `GXC_CPC 806` 模块**！
  - 每个 `GXC_CPC 806` 检查包头中的 **`cpc_id_bitmask`（目标 CPC 位掩码）**：如果自己对应的 `cpc_id` 比特为 `1`，就将该包向上通过 **`GNIC 808`** 转发给本 CPC 的 `GPCARB-EG 714`；如果为 `0`，**当场直接丢弃（Drop）**（`col. 13 ll. 37-51`）！
- **第二级分离点：`GPCARB-EG` 向 CPC 内目标 SM 复制分发（`FIG. 7` 上方 `714 -> 712`）**：
  - 通过了 `GXC_CPC` 过滤的多播包进入目标 `CPC 710` 上的两个仲裁器之一（`GPCARB-EG0` 或 `GPCARB-EG1`）。注意 `col. 13 ll. 52-55` 与 `FIG. 7` 上方的灰色横条连接：**该 CPC 上的每一个 `GPCARB-EG` 仲裁器都有能力向本 CPC 内的任意一个 `SM 712`（共 6 个 SM）发送数据**，并在出口处将多播包正式复制/拆分为发往各个目标 SM 的独立单播响应包！

用正向 Mermaid 流程图概括这两级“分离点”复制架构（图中以 **教学示例假设 `cpc_id_bitmask = 0b011`、且 `bit 0..2` 依次对应 `CPC0..CPC2`** 为例，即目标接收 SM 分布在 `CPC0` 与 `CPC1`、不含 `CPC2`）：

```mermaid
flowchart TD
    LRC["LRC 704: 拼装单包 mem2xx_prog_multicast_data_pd (示例假设 cpc_id_bitmask=0b011, bit0..2 对应 CPC0..2)"]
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

    GXC0 -->|"匹配 (bit 0 == 1): 经 GNIC 转发"| ARB0
    GXC1 -->|"匹配 (bit 1 == 1): 经 GNIC 转发"| ARB1
    GXC2 -->|"未匹配 (示例 bit 2 == 0)"| DROP2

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

### 8.5 目的端写入、双层同步机制（`SYNCS` vs `MEMBAR.ASYNC`）与非对称计数器

当复制后的响应包（如 `FIG. 2A` 中的 `232` 和 `234`）最终进入每一个接收 SM 后，硬件自动完成一套“查表写入本地 `SMEM` + 本地屏障字节记账 + 远端合并回执”流程（`col. 11 l. 42 – col. 13 l. 4`）：

1. **查表定位与带格式转换的 `SMEM` 写入**：
   - 根据 `col. 11 ll. 44-56`，每个 SM 维护一张将 `{CGA-ID, CTA-ID-in-CGA}` 映射为 `{SMEM Base Address}` 的查找表（功能上可复用第 7.2 节的 `ShMemBase CAM` 机制，但本专利原文未强制限定必须物理共用同一块 CAM；在每 SM 每 CGA 仅 1 个 CTA 的实现中也可直接由 `CGA ID` 标识目标 CTA）。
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
     - **接收端（Receiver SM）**：按源 SM 跟踪欠发的确认数，同时配合 `ACK phase ID` 正确标识该确认归属的 `MEMBAR` 相位（不能将不同相位的确认混为单一相位计数）。**特别注意与 DSMEM 专利写确认的条件差异**：在 `US12020035 col. 12 ll. 10-13` 中，接收 SM 将多个数据包的 ACK 合并为一个计数值，并且描述为**仅当计数值足够大“且（AND）”总线空闲时才发送 ACK**（*“sends an ack only when the count is large enough and the bus is idle”*；注：专利原文未进一步展开说明在稀疏低流量或屏障排空时如何强制冲刷未达阈值的尾部多播 ACK）。
   - **专用的 `MEMBAR.ASYNC` 双相位屏障（`col. 12 l. 57 – col. 13 l. 4`）**：因为可编程多播加载属于 **`async`（异步）事务**，常规的 `MEMBAR.CTA` 或 `MEMBAR.GPU` **不会等待它们完成**！当需要确保此前发出的多播操作对所有 CGA 线程可见、或者在 **上下文切换（Context switching）、CGA 退出（CGA exiting）或陷阱异常处理（Trap handling）** 前确认网络中无在途（In-flight）事务时（`col. 12 ll. 18-20`），需显式使用 **`MEMBAR.ASYNC`**：执行 `MEMBAR.ASYNC` 时当前运行相位立即翻转（如 `Phase 0 -> Phase 1`），`MEMBAR.ASYNC` 本身会一直等待旧相位对应的所有 ACK 收齐后才清除放行（满足受该屏障约束的内存序），而在此等待期间新发起的后续多播操作可使用翻转后的新相位继续处理！

---

## 第 9 章：【最新一代演进（2024–2026）】多 Dielet GPU 封装演进、`MXBAR / HXBAR / CXBAR` 三类交叉开关协同与硬件辅助跨片页迁移（基于 US 12,645,596 B2）

读完第 6、7、8 章（2022–2024 第三阶段百核单芯片演进），我们已经看清了单颗大型 GPU 裸片内部如何通过 **“双 `uGPU` 分区主交叉开关 `MXBAR` + GPC 局域横向开关 `GXBAR / DSMEM` + L2 请求合并器 `LRC` 可编程多播”** 将片上带宽效率推向高水平。然而，站在芯片规模持续扩展的演进路口（`US12645596B2 col. 3 ll. 39-57` 指出业界通过封装级集成多个更易制造的基础 GPU 模块裸片粒以实现超越摩尔定律的持续性能扩展；背景补充：半导体工程中亦受单芯片光刻掩膜面积极限 Reticle Limit 与大裸片良率成本驱动），同时对照第 6.2 节 `US12020035 FIG. 6`（或 `US20230289189A1 FIG. 5A`）芯片最右侧高度概括的 **`HUB` 圆角框**，两个关键的系统架构问题自然浮出水面：
1. **当一颗大规模 GPU 由封装在一起的多颗裸片粒（Multi-Dielets）组成时，如何让软件依然把它当成“单一单体的统一处理器（Single monolithic integrated unitary processor）”无缝编程，而不退化成碎片化的多卡集群？**
2. **在多 Dielet 架构下，高速 `NVLink` 与 `C2C`（Chip-to-Chip）枢纽（`HSHUB`）、`FBHUB` 与 `MMU` 是如何通过片上与片间交叉开关衔接各裸片粒的 `MXBAR` 的？跨裸片粒独立实例化的统一虚拟内存（UVM）硬件访问计数器又该如何无竞态协同？**

2024 年 3 月 17 日提交、2026 年 6 月 2 日正式授权的最新一代专利 **`US 12,645,596 B2`（Hardware Assisted Page Migration in a Multi-Dielet Processing System）**（说明书开篇 `col. 1 ll. 5-13` 显式关联并引入了同日提交的共同未决申请 `63/566,359` *Synchronizing Memory Management Units in Multi-Dielet Processor Architectures*，简称 *"Synchronizing MMUs"*），在本组七篇专利文献中进一步展示了多 Dielet GPU 的跨片互连拓扑与页迁移协同机制（同时为理解第三阶段顶层图中高速 `HUB` 如何与 `MXBAR` 衔接提供了清晰的功能对照）！

---

### 9.1 封装与系统演进：从背景架构单裸片（Monolithic GPU）与 4-GPM MCM 到 2.5D / 3.5D Interposer 多 Dielet 统一逻辑处理器（结合 FIG. 3A, FIG. 3B, FIG. 4A, FIG. 4B, FIG. 5A）

#### （1）多芯片模块（MCM）扩展背景与单一逻辑 GPU 抽象（`prior art FIGS. 3A, 3B`）

在 `US12645596B2` 的背景章节（`col. 1 l. 15 – col. 4 l. 14`）中，专利首先回顾了传统 CPU-GPU 系统通过低速通路访问系统内存（`SYSMEM 12`）的瓶颈，以及统一虚拟内存（UVM）页迁移引擎在显存空载与显存超额订阅（`Oversubscribed`）场景下的既有工作流（`prior art FIGS. 1A-2B`）；随后引用既有背景架构图 **`prior art FIGS. 3A & 3B`（`col. 3 l. 58`）** 介绍了从单裸片 GPU 向多裸片粒模块扩展的基本形态：

![US12645596B2 FIG. 3A: 背景架构对比（prior art）——左侧传统单裸片 GPU（Monolithic GPU + 4 组堆叠 DRAM）向右侧多芯片模块（MCM: 独立 SYS+I/O + 4 颗 GPU Module dielet + 8 组堆叠 DRAM）的封装扩展](images/US12645596B2/6_357_352_968_1730_0.jpg)

![US12645596B2 FIG. 3B: 背景架构（prior art）——四颗 GPU 模块裸片粒（D0/GPM 0、D1/GPM 1、左下 D2/GPM 3、右下 D3/GPM 2）构成的 2×2 片间互连与各自内部 XBAR 框图](images/US12645596B2/7_372_536_898_1374_-1.jpg)

*图解与原图核对（`US12645596B2 prior art FIGS. 3A & 3B`，`col. 3 l. 39 – col. 4 l. 11, Claim 10`）：*
- **从左侧 `Monolithic GPU` 到右侧 `MCM` 多 Dielet 扩展（`FIG. 3A` 左右并列排布）**：图面**左侧**传统 `Monolithic GPU` 在单一封装（`Package`）内由单块大裸片耦合左右两侧共 4 组堆叠 DRAM（`Stacked DRAM`）；图面**右侧**多芯片模块（`MCM`）则将计算核心拆分为 4 颗更易制造的基础 **GPU 模块裸片粒（`GPU Module (dielet)`）**（该背景图例顶部还绘有独立的 `SYS+I/O` 模块，左右两侧共耦合 8 组堆叠 DRAM `Stacked DRAM`）。说明书 `col. 3 l. 65 – col. 4 l. 1` 指出，多芯片模块既可以是复制的同构裸片（`replicated / identical`），也可以按定制功能、工艺、面积或功耗需求做专门化设计（`specialized`）。
- **$2 \times 2$ 片间互连与“物理分片、逻辑合一”原则（`FIG. 3B`）**：四颗裸片粒 `D0 (GPM 0)`、`D1 (GPM 1)`、左下 `D2 (GPM 3)` 与右下 `D3 (GPM 2)` 各自内含片上 `XBAR`，并通过相邻裸片粒之间的双向链路互连。**权利要求 `Claim 10` 与正文 `col. 3 ll. 58-63` 明确界定了其软件透明性**：各裸片粒共享资源，并**向软件与程序员呈现为单一单体的集成统一高性能处理系统（`presented to software and programmers as a single monolithic, integrated unitary high performance processing system`）**！

#### （2）`2.5D` 平面中介层布线 vs. `3.5D` 堆叠中介层布线（`FIGS. 4A, 4B`）

多颗 Dielet 在共同封装内可通过多种方式互连，专利 **`FIG. 4A`** 与 **`FIG. 4B`** 展示了两种非限制性的封装布线示例（`col. 4 ll. 1-4, 24-25`）：

![US12645596B2 FIG. 4A: 2.5D Inter-dielet Routing——四颗裸片粒（D0, D2, D1, D3）平面排布在中介层（Interposer）上，示意相邻（D0→D2）与斜向跨片（D2→D1）走线](images/US12645596B2/8_524_1543_649_433_-1.jpg)

![US12645596B2 FIG. 4B: 3.5D Inter-dielet Routing——上下两层裸片粒（上层 D0、D1 与下层 D2、D3）夹持水平中介层（Interposer）垂直堆叠，底部经焊盘（Pads）搭载于 PCB（右下绘有 DRAM）](images/US12645596B2/8_635_296_494_950_-1.jpg)

*图解与原图版式核对（`US12645596B2 FIGS. 4A & 4B`）：*
- **`2.5D Inter-dielet Routing`（`FIG. 4A`，亦为专利扉页代表图）**：`D0`、`D2`、`D1`、`D3` 在同一平面内排布于十字形中介层（`Interposer`）上，虚线箭头示意了经中介层的相邻裸片水平走线（`D0 -> D2`）与跨片斜向走线（`D2 -> D1`）；
- **`3.5D Inter-dielet Routing`（`FIG. 4B`）**：观察原图剖面结构——左柱上层 `D0` 与下层 `D2`、右柱上层 `D1` 与下层 `D3` 呈垂直堆叠，**横向贯穿的水平 `Interposer` 位于上层裸片粒（`D0`、`D1`）与下层裸片粒（`D2`、`D3`）之间**（左右两柱之间在上下层亦标有 `Interposer` 区域，虚线空心向下箭头穿过中间水平 `Interposer` 示意 `D0 -> D2` 与 `D1 -> D3` 垂直跨层互连；原图未标注微凸块或混合键合等具体键合工艺名称），下层 `D2` 与 `D3` 底部经焊盘（`Pads`）安装在 `PCB` 基板上（封装虚线框 `Package` 右下外侧的 `PCB` 上另绘有 `DRAM`）。

#### （3）双 Dielet 单一逻辑 GPU 的双域页迁移全景：主机 `SYSMEM 12` + 跨卡对等 `VIDMEM 16'`（`FIG. 5A`）

![US12645596B2 FIG. 5A: 右侧双 Dielet GPU 100 与左侧对等双 Dielet GPU 100'（每颗 Dielet 拥有独立 Access Counter）同时连接上方主机 CPU/SOC 14（内含 UVM Driver）与系统内存 SYSMEM 12 的页迁移系统 50'](images/US12645596B2/10_254_195_1257_1900_0.jpg)

*图解与原图方位/标号逐项核对（`US12645596B2 FIG. 5A`，在双 Dielet 基础图 `FIG. 5` 上扩展了对等 GPU `100'`，`col. 4 l. 52 – col. 5 l. 39`）：*
- **原图左右与上方组件标号**：图面**右侧**为多裸片粒 **`GPU 100`**（由 `GPU dielet (0) 100(0)` 与 `GPU dielet (1) 100(1)` 组成，下方耦合本地显存 `GPU Memory (VIDMEM) 16`［含 `Page 18'`］）；图面**左侧**为对等多裸片粒 **`GPU 100'`**（由 `GPU dielet (0) 100'(0)` 与 `GPU dielet (1) 100'(1)` 组成，下方耦合对等显存 `GPU Memory (VIDMEM) 16'`［含 `Page 18''`］）；图面**上方**为主机 **`CPU/SOC 14`**（内部绘有未单独编号的 **`UVM Driver`** 方框）及其耦合的系统内存 **`System Memory (SYSMEM) 12`**（含 `Page 18`）。**每一颗 Dielet 内部都实例化有自己独立的硬件 `Access Counter (0) / (1)`**（并各自配属独立的通知缓冲区 `notify buffer`，`col. 4 ll. 57-61`）！
- **双域页迁移与非对称 I/O 配置问题**：如图所示，系统 `50'` 既支持在上方 `SYSMEM 12 (Page 18)` 与本地 `VIDMEM 16 (Page 18')` 之间执行页迁移，也支持在对等 GPU 显存 `VIDMEM 16' (Page 18'', peermem)` 与 `VIDMEM 16 (Page 18')` 之间执行跨卡页迁移。注意在 `FIG. 5A` 高层示意图中，`CPU/SOC 14` 连接与跨卡 `NVLINK` 箭头均画在上方 `GPU dielet (0)` 一侧；而说明书 `col. 4 ll. 53-65` 与紧随其后的 **`FIG. 6` 详细实施例（`col. 5 l. 50 – col. 6 l. 13`）** 进一步阐述了非对称双 Dielet I/O 配置（例如主裸片配 `PCIe+NVLink` 或激活 `HSHUBNVL` 端口、次裸片配 `C2C` / 激活 `HSHUBC2C` 端口），同时允许任一 Dielet 上的计算核访问同片或异片上的 I/O 端口——这就引出了核心的片上/片间互连与协同问题：**不同 Dielet 上的引擎如何跨片使用对侧的高速 I/O 端口？当某颗 Dielet 上的引擎借道另一颗 Dielet 的 I/O 端口访问远端内存时，出片侧独立的 `Access Counter` 如何准确获知发起侧的页表绑定上下文？**

---

### 9.2 核心互连架构：`HUB` 如何衔接 `MXBAR`？——外部访存功能路径 `MXBAR ↔ HXBAR ↔ HSHUB` 与额外片间交叉开关 `CXBAR`（结合 FIG. 6）

请聚焦本专利展示双 Dielet 内部跨片访存与消息路由的核心微架构框图——**`US12645596B2 FIG. 6`**（注：转正后的标准正向图面为**上下排布**——上方为 `GPU 100(0) Dielet 0`，下方为 `GPU 100(1) Dielet 1`，中央水平粗虚线为片间接口 `C2C HBI`）：

![US12645596B2 FIG. 6: 上下双 Dielet GPU（上方 Dielet 0 / GPU 100(0) 与下方 Dielet 1 / GPU 100(1)）内部的 MXBAR 106、HXBAR 108、CXBAR 112、HSHUBNVL 120 / HSHUBC2C 122、FBHUB 114、MMU 110 与 Access Counter 118 连接架构图](images/US12645596B2/11_383_401_1013_1637_0.jpg)

*图解与原图/正文证据边界逐项核对（`US12645596B2 FIG. 6`，`col. 5 l. 40 – col. 8 l. 13`）：*

1. **外部访存功能路径（为“高速 `HUB` 如何衔接 `MXBAR`”提供清晰架构参照）：`GPC 104 ↔ MXBAR 106 ↔ HXBAR 108 ↔ HSHUBNVL 120 / HSHUBC2C 122`**：
   - **`MXBAR 106`（`Memory Crossbar`，内存交叉开关，`col. 5 ll. 51-52`）**：在上方 `Dielet 0 (100(0))` 与下方 `Dielet 1 (100(1))` 左侧，多个计算簇 `GPC 104(0)` / `104(1)`（内含处理核心/SM `SMn 102(n)`，可被分配虚拟引擎标识符 `VEID`）向右接入本裸片粒的 **`MXBAR 106(0)` / `106(1)`**（对照 `FIG. 6A` 可见 `MXBAR` 两侧耦合本片的 `L2 Cache`）。
   - **`HXBAR 108`（`Hub Crossbar`，枢纽交叉开关，`col. 5 ll. 55-56`）——衔接 `MXBAR` 与高速 I/O 枢纽的交换层**：`MXBARs 106` 通过枢纽交叉开关 **`HXBARs 108`（`108(0)` / `108(1)`）** 与各自的高速互连枢纽 `120`、`122` 通信（*"As FIG. 6 shows, MXBARs 106 communicate via hub crossbars (HXBARs) 108 with respective high speed hubs 120, 122"*）。
   - **专业化分工的 `HSHUBNVL 120` 与 `HSHUBC2C 122` 及双片同构选择性停用实施例（`col. 5 l. 56 – col. 6 l. 13`）**：
     - 在上方 `Dielet 0 (100(0))` 中，绘有连接外部 `NVL ports`（NVLink 端口）的活跃高速枢纽 **`HSHUBNVL 120(0) ... 120(J)`**；
     - 在下方 `Dielet 1 (100(1))` 中，绘有连接外部 `C2C ports`（Chip-to-Chip `GPU-CPU interconnect` 端口）的活跃高速枢纽 **`HSHUBC2C 122(0) ... 122(K)`**；
     - **双片同构复用与全封装端口共享（注意区分 `FIG. 6` 双片实施例与 `9.3` 节 `FIG. 6A` 四片实施例）**：说明书 `col. 6 ll. 1-13` 指出，**在一个双片实施例中，两颗裸片粒 `100(0)` 与 `100(1)` 采用相同结构设计（`structured identically`），各自片上均具备 `HSHUBC2C` 与 `HSHUBNVL`，只是在给定裸片粒上可将其中一类枢纽设为非活跃（`inactive`）状态**！观察 `FIG. 6` 中标有 `Memory Access Requests` 的四条弯曲箭头——从上方 `GPC 104(0) -> MXBAR 106(0)` 发出的访存请求，既可经 `HXBAR 108(0)` 向上走本片的 `HSHUBNVL 120(0)/(J)`，也可跨越中央 **`C2C HBI`** 虚线（图面箭头穿过下方 `HXBAR 108(1)` 区域）抵达下方 `Dielet 1` 的 **`HSHUBC2C 122(0)/(K)`**！凭借经 `C2C HBI` 的跨片路由，**任一 Dielet 上的 `GPCs 104` 与任意引擎都能通过任一 Dielet 上的 `NVL` 或 `C2C` I/O 端口访问外部系统内存或对等显存**（注：专利确认了 `GPC -> MXBAR -> HXBAR` 通往本片及跨 `C2C HBI` 通往对侧 `HSHUB` 的功能访问路径；下文 Mermaid 图中将跨片数据通路表征为 `HXBAR 108(0) <==> HXBAR 108(1)` 桥接属于便于理解图面跨片箭头的教学功能建模，专利原文未进一步规定 `C2C HBI` 内部的物理子通道划分、信用隔离、仲裁细节或是否强制逐跳经过两级 `HXBAR` 交换矩阵）。

2. **额外的片间交叉开关 `CXBAR 112`：`FBHUB 114`（如 `CLEAR`）与 `MMU 110`（如 `BIND` 等）的跨 Dielet 通信路径（`col. 7 l. 50 – col. 8 l. 4`）**：
   - 请看 `FIG. 6` 右侧！在每颗 Dielet 内，除了前端上下文切换单元 **`FECS 116(0/1)`**（`Front end context switch`）、帧缓冲枢纽 **`FBHUB 114(0/1)`** 与内存管理单元 **`MMU 110(0/1)`** 外，还在 `HXBAR 108` 右侧设置了额外的片间交叉开关 **`CXBAR 112(0)` / `CXBAR 112(1)`**！
   - > [!IMPORTANT] 缩写严谨性声明（严守专利原文边界）
     > 专利原文对 `MXBAR 106`（`memory crossbars`，`col. 5 ll. 51-52`）和 `HXBAR 108`（`hub crossbars`，`col. 5 ll. 55-56`）均给出了明确的英文全称，但对 **`CXBAR 112`** 仅在 `col. 7 ll. 50-54` 定义为 **“额外的片间交叉开关（`an additional inter-dielet crossbar CXBAR 112`）”**，**全文未展开首字母 `C` 的英文单词**（同样在原文中未展开全称的还有访存信息字段 `GFID`、`FIG. 6A` 图面底部的 `CTC-X` 末尾 `-X`，以及 `col. 10 ll. 7-16` 中指代访问计数相关模块的内部缩写 `ACTRS / ACTRSCTC / ACTR`）。遵循本指南铁律，此处严格保留专利原名，不做脱离原文的猜写。
   - **`CXBAR 112` 承载的跨 `C2C HBI` 片间通信内容**：观察 `FIG. 6` 右侧垂直穿过中央 `C2C HBI` 虚线的两条双向箭头，并结合正文 `col. 7 l. 50 – col. 8 l. 4`：
     1. **左侧垂直 `CLEAR` 箭头（`FBHUB 114` 跨片消息通路）**：`FBHUB 114(0)` 与 `FBHUB 114(1)` 可经 `CXBAR 112` 在裸片粒之间传递报文（例如跨片广播或转发计数器清零操作 `CLEAR`；同时 `Access Counter 118` 也可经 `FBHUB` 向软件指定的内存缓冲区地址执行写入）；
     2. **右侧垂直 `BIND` 箭头（`MMU 110` 跨片协同及广义地址管理通信）**：一侧 `MMU 110(0)` 经该 `C2C HBI` 接口（图示穿过 `CXBAR 112(0)` 与 `112(1)`，在一些实施例中亦可经 `FBHUB 114` 进行）与其他裸片粒上的 `MMU 110(1)` 通信——除页表/上下文绑定请求与响应（`bind requests and responses`）外，正文 `col. 7 l. 63 – col. 8 l. 2` 还列举该片间通信可包含访存请求与响应、TLB 失效请求与响应、各类确认（ACKs）、故障报告（fault reporting）、ATS 请求与响应、ATSD 失效、显存访问位（VAB）与转储请求（dump requests）等。从系统工程动机审视，在 `HXBAR 108` 旁设置额外的片间交叉开关 `CXBAR 112` 有助于为跨片 `MMU / FBHUB` 协同报文提供专门的片间交换路径，减轻与外部大带宽数据访存流量的交织干扰。

3. **紧耦合于各片高速 I/O 出口的独立 `Access Counter 118(0/1)`（`col. 6 l. 19 – col. 7 l. 22`）**：
   - 在 `FIG. 6` 中，每颗 Dielet 各自设有一个独立运作的 **`Access counter 118(0)` / `118(1)`**，分别通过片内链路连接本片激活的 **`HSHUBNVL 120`** 或 **`HSHUBC2C 122`**：每当本片高速枢纽经其外部 I/O 端口发起远端访存时，片内链路向本片 `Access Counter 118` 写入 **`{VA (虚拟地址), PA (用于索引 118 内计数器的物理地址值), VEID, GFID, etc.}`**——`118(0)` 仅统计经 `Dielet 0` `NVL` 端口进出的访存，`118(1)` 仅统计经 `Dielet 1` `C2C` 端口进出的访存，二者互不重复统计、独立并行运作却又共同覆盖全封装所有外部远端访存！

```mermaid
flowchart TB
    subgraph D0["上方主裸片粒 Dielet 0 / GPU 100(0) (FIG. 6 双片同构实施例：激活 NVLink 侧)"]
        FECS0["FECS 116(0) (前端上下文切换)"]
        FBH0["FBHUB 114(0)"]
        MMU0["MMU 110(0) (含 PDB cache；FIG. 8 展示 Fetch PDB / Assign PDBID)"]
        CX0["CXBAR 112(0) (额外片间交叉开关)"]
        GPC0["GPC 104(0): SMn 102(n)"]
        MX0["MXBAR 106(0) (Memory Crossbar)"]
        HX0["HXBAR 108(0) (Hub Crossbar)"]
        NVL0["HSHUBNVL 120(0..J) -> 外部 NVL Ports"]
        AC0["Access Counter 118(0) (含绝对 VEID->IBP LUT 与 PA 索引计数器组)"]

        FECS0 --> MMU0
        MMU0 <-->|"例: 复用 mmuhubtlb2hub (7 字段包)"| FBH0
        FBH0 <--> CX0
        MMU0 <--> CX0
        FBH0 -->|"同步绑定信息 / CLR"| AC0
        GPC0 <--> MX0
        MX0 <--> HX0
        HX0 <--> NVL0
        NVL0 -->|"片内链路上报 {VA, PA, VEID, GFID}"| AC0
    end

    subgraph D1["下方次裸片粒 Dielet 1 / GPU 100(1) (FIG. 6 双片同构实施例：激活 C2C 侧)"]
        FECS1["FECS 116(1)"]
        FBH1["FBHUB 114(1)"]
        MMU1["MMU 110(1) (含 PDB cache)"]
        CX1["CXBAR 112(1) (额外片间交叉开关)"]
        GPC1["GPC 104(1): SMn 102(n)"]
        MX1["MXBAR 106(1) (Memory Crossbar)"]
        HX1["HXBAR 108(1) (Hub Crossbar)"]
        C2C1["HSHUBC2C 122(0..K) -> 外部 C2C Ports (GPU-CPU interconnect)"]
        AC1["Access Counter 118(1) (含绝对 VEID->IBP LUT 与 PA 索引计数器组)"]

        FECS1 --> MMU1
        MMU1 <-->|"例: 复用 mmuhubtlb2hub (7 字段包)"| FBH1
        FBH1 <--> CX1
        MMU1 <--> CX1
        FBH1 -->|"同步绑定信息 / CLR"| AC1
        GPC1 <--> MX1
        MX1 <--> HX1
        HX1 <--> C2C1
        C2C1 -->|"片内链路上报 {VA, PA, VEID, GFID}"| AC1
    end

    CX0 <==>|"跨 C2C HBI 片间通道: CLEAR (FBHUB 间) & BIND / TLB / ATS 等 (MMU 间)"| CX1
    HX0 <==>|"跨 C2C HBI 外部访存功能路由 (教学建模示意；HBI 内部物理子通道原文未披露)"| HX1
```

---

### 9.3 四裸片粒（4-Dielet）封装拓扑：上二主同型 / 下二次同型分组、`(floorswept)` 标注与 `CTCHBI / CTC-X`（结合 FIG. 6A）

当同一封装内的裸片粒数量扩展到 **4 颗 Dielet** 时，架构如何组织？专利 **`FIG. 6A`** 进一步展示了一个四裸片粒 MCM-GPU 实施例：

![US12645596B2 FIG. 6A: 四裸片粒封装 GPU 100（上方同型 Primary 102a/D0 与 Primary 102b/D2［标有 floorswept］、下方同型 Secondary 102c/D1 与 Secondary 102d/D3）及主机 CPU 200 / Memory 300、CTCHBI 与底部 CTC-X 框图](images/US12645596B2/12_277_233_1237_1983_0.jpg)

*图解与原图/正文逐项核对（`US12645596B2 FIG. 6A`，`col. 6 ll. 14-27`）：*
1. **“上方两主片同型、下方两次片同型，但上下两组结构不同”的四片分组设计（严禁与双片四处全同构混为一谈！）**：
   - 说明书 `col. 6 ll. 14-18` 对 `FIG. 6A` 给出了极为明确的界定：**同一封装内的这四颗裸片粒不必完全相同——在该示例中，上方两颗裸片粒结构相同，下方两颗裸片粒结构相同，但上方与下方裸片粒并不相同**（*"with the four dielets not necessarily being identical (in this example, the top two dielets are the same, the bottom two dielets are the same, but the top and bottom dielets are not the same"*）！
   - **左上主裸片 `Primary 102a`（`D0`）与右上主裸片 `Primary 102b`（`D2`）**：两者属上方同型主裸片组，内部均绘有 `NVLINK`、`PCIE`、`CXL`、`HSHUBNVL 120(0)/(2)`、`FECS 116(0)/(2)`、`Access Counter 118(0)/(2)`、`MMU 110(0)/(2)`、`FBHUB 114(0)/(2)`、`HXBAR 108(0)/(2)`、`CXBAR 112(0)/(2)`、`MXBAR`、`GPC 104` 与 `L2 Cache`。其中左上 `Primary 102a (D0)` 的 `PCIE` 向上连接主机 **`CPU 200`**（主机侧耦合 **`Memory 300`**），而右上 `Primary 102b (D2)` 顶部的 `NVLINK` / `PCIE`（下接 `CXL`）上方标有 **`(floorswept)`** 字样（示意在上方两颗同型主裸片中对 `D2` 的相关上行主机接口做裁剪/停用；原图未为 `(floorswept)` 绘制精确的作用范围引线，更不能据此反推下方次裸片 `D1/D3` 也与 `D0/D2` 共用同一掩膜）。
   - **左下与右下次裸片 `Secondary 102c`（`D1`）与 `Secondary 102d`（`D3`）**：两者属下方同型次裸片组，图面中不包含 `PCIE / CXL` 模块，配置有 `GPC 104`、`L2 Cache`、`MXBAR 106(1)/(3)`、`HXBAR 108(1)/(3)`、`CXBAR 112(1)/(3)`、`MMU 110(1)/(3)`、`FBHUB 114(1)/(3)`、`FECS 116(1)/(3)` 与独立 `Access Counter 118(1)/(3)`。
2. **上下边界 `CTCHBI` 与图面底部 `CTC-X` 核对**：
   - 在左列上下裸片（`D0 ↔ D1`）与右列上下裸片（`D2 ↔ D3`）的交界处，左右两侧各绘有一对双向箭头对接的 **`CTCHBI`** 接口块（注：`FIG. 6A` 仅绘出模块级布局，未逐根画出内部各 `XBAR` 连入 `CTCHBI` 的细部信号线）；
   - 在底部两颗次级裸片 `D1` 与 `D3` 下方，各绘有一个 **`CTC-X`** 方框并通过一条水平点划线双向箭头相连（**证据边界提示**：`CTC-X` 仅出现在 `FIG. 6A` 图面底部，英文说明书正文及权利要求中均未出现 `CTC-X` 字符串，亦未说明其内部协议或是否承载 `CXBAR` 流量）。

> [!NOTE] 原图疑似标号不一致观察记录（`US12645596B2 FIG. 6A` 图面文字核对）
> 逐框核对 `FIG. 6A` 原图文字时，可观察到两处疑似标号不一致现象，阅读原图时建议保留图面原始文字并结合 `FIG. 6` 与正文 `col. 5–7` 对照理解（原稿未说明具体制图原因）：
> 1. **左上 `Primary 102a (D0)` 内的 `MXBAR` 标号**：图面印作 **`MXBAR 106(1)`**，与其正下方 `Secondary 102c (D1)` 内的 `MXBAR 106(1)` 出现重号；对照 `D0` 框内其他组件后缀 `HXBAR 108(0)`、`CXBAR 112(0)`、`MMU 110(0)`、`FBHUB 114(0)`、`116(0)`、`118(0)` 及右列 `106(2)` / `106(3)`，该框可能对应第 `0` 号内存交叉开关 `MXBAR 106(0)`。
> 2. **下方 `Secondary 102c (D1)` 与 `102d (D3)` 内的枢纽框文字**：图面印作 **`HSHUBNVL 122(1)`** 与 **`HSHUBNVL 122(3)`**——其中数字标号 **`122`** 在 `FIG. 6` 及正文 `col. 5 l. 60, col. 7 l. 19` 中用于标识 **`HSHUBC2C 122`**（而 `120` 标识 `HSHUBNVL 120`），文字前缀与编号之间存在疑似不一致。

---

### 9.4 多 Dielet 与 `MIG` 虚拟化时代的硬件访问计数器演进：`VEID → IBP` 查表、防竞态 `Bind / Ack` 与分作用域 `CLR`（结合 FIG. 7, FIG. 8, FIG. 9）

对比第 4.3 节 2018 年 `US10430915` 的单芯片 `Access Counter Subsystem 170`，在多 Dielet 架构下，每颗裸片粒独立运行的 **`Access Counter 118`** 需要解决两个核心协同问题（`col. 4 l. 52 – col. 5 l. 22, col. 8 l. 44 – col. 10 l. 17`）：
1. **旧版单芯片 `FBHUB` 本地缓存绑定信息在跨 Dielet 转发时失灵（及 `MIG` 相对/绝对 `VEID` 转换需求）**：
   说明书 `col. 9 l. 48 – col. 10 l. 17` 专门回顾了**既有旧设计（*In prior designs*）**：旧版 `FBHUB 114` 在收到本地 `FECS` 绑定请求时，先以 `subid2` 为键将 `{relative veid, IBP, aperture}` 暂存在 `FBHUB` 本地的 **`CAM1`** 中，收到 `MMU` 返回携带 `subid2` 与 `absolute veid` 的 `bind ack` 后再迁移至以 **`absolute veid`** 为键的 `FBHUB` 本地 **`CAM2`** 中；当访问计数模块（文中简称 `ACTRS / ACTRSCTC`）产生携带 `absolute veid` 的 `GVA` 通知给 `FBHUB` 时，由 `FBHUB` 查本地 `CAM2` 补齐 `engine id`、`aperture` 与 `IBP`。然而在多 Dielet 系统中，`FECS 116` 在本地 Dielet 发起绑定，而引擎随后的远端访存却可能被转发到**远端另一颗 Dielet** 出片并由远端计数模块向远端 `FBHUB 114` 发通知——**远端 `FBHUB 114` 里根本没有对应的绑定信息**！此外在开启 **`MIG`（Multi-Instance GPU）** 时，内部查找需基于**绝对 `VEID`**，而上报给软件驱动的通知则必须转换为 **`MIG` 相对 `VEID`（`MIG-relative VEID`）**（`col. 9 ll. 15-22`）。
2. **跨 Dielet 绑定广播与远端访存之间的竞态风险（Race Condition）**：
   图形/计算上下文绑定可由任意一颗 Dielet 独立发起；如果在远端 Dielet 的 `Access Counter 118` 尚未收到新绑定信息之前就完成了本地绑定确认并放行任务，率先跨片飞抵远端高速枢纽的访存请求就会因查不到最新 `VEID -> IBP` 绑定信息而无法生成正确通知！

专利通过 **`FIG. 7`、`FIG. 8` 与 `FIG. 9`** 展示了解决上述难题的三项核心机制：

#### （1）内置绝对 `VEID → IBP` 查找表（`LUT` / 内部 RAM）与 `PA` 索引计数器组的 `Access Counter Circuit 118`（`FIG. 7`）

![US12645596B2 FIG. 7: Access Counter Circuit 118 内部框图——利用由 MMU 经 FBHUB 更新的 LUT 建立 VEID→IBP 映射，结合 PA 索引计数器组（Counter bank）执行 INC/CLR 与 Threshold 比较通知（Notify）](images/US12645596B2/13_237_484_1100_1475_-1.jpg)

*图解与原图核对（`US12645596B2 FIG. 7`，`col. 6 l. 30 – col. 7 l. 22, col. 9 ll. 1-28, col. 11 ll. 15-36`）：*
- **输入访存元数据与 `PA` 索引、`VA` 上报职责分工**：每当本片 `HSHUBNVL 120` 或 `HSHUBC2C 122` 经外部端口访问远端内存时，片内链路向本片 `Access Counter 118` 传入 **`Virtual Address (VA)`、用于索引 `118` 内计数器的物理地址值 `PA`、`VEID` 与 `GFID` 等**（`col. 7 ll. 8-22`；`GFID` 原文未展开全称）。`Access Counter 118` 包含任意数量计数器组成的计数器组（`a bank of any number of counters`，**注意**：专利未规定该计数器组必须采用 CAM 或组相联结构，前文提及的 `CAM1 / CAM2` 仅属旧版 `FBHUB 114` 缓存绑定信息的历史对照结构），按远端访问对应的可编程大小内存页/块由 **`PA` 选择对应计数器执行递增（`INC`）**（或受控执行清零 `CLR`）。
- **以绝对 `VEID` 维护内部 RAM / `LUT`，并在超阈值通知中向驱动上报相对 `VEID`、`IBP`、`aperture` 与编码 `dielet_id` 的标签**：
  - 在上下文绑定阶段，每当 `MMU 110` 经 `FBHUB 114` 向 `Access Counter 118` 下发绑定信息，`118` 将绑定信息（含 `engine id`、`IBP` 与 `aperture`）保存在其**内部 RAM / 查找表 `LUT`（图面示出 `VEID0..VEIDN` $\rightarrow$ `IBP0..IBPN`，按绝对 `VEID` 维护）** 中（`col. 9 ll. 15-22, col. 11 ll. 15-19`）。
  - 当某计数器累加超过 `Control Register` 设定的可编程阈值 **`Threshold`** 时，表明该绝对 `VEID` 对该远端虚拟内存页产生了足够高的访问流量，`Access Counter 118` 查表关联绑定信息，向本片独立的通知缓冲区写入通知并触发中断——通知中向软件驱动传递 **`relative engine ID`（即 `MIG` 相对 `VEID`）、`IBP` 与 `aperture`（以及 `GVA` 等表面标识信息）**，同时在原始通知的 **`notify_tag` 字段中编码产生该通知的裸片粒编号 `dielet_id`**（`col. 3 ll. 7-16, col. 9 ll. 18-22, col. 11 ll. 20-36, col. 12 ll. 18-21`）。随后由 `UVM Driver` 基于**性能收益启发式策略（Heuristics）** 决定是否将该候选页迁移至 GPU 本地显存 `VIDMEM 16` 并执行常规一致性校验与映射更新（`col. 3 ll. 16-21, col. 6 ll. 45-54`）。

#### （2）重格式化 7 字段绑定报文与“远端 `LUT` 先更新、发起侧本地后确认”的防竞态 `Bind / Ack` 协议（`FIG. 8`）

图 `FIG. 7` 下方标明 `Update from MMU via FBHUB`。在多 Dielet 架构中，各片独立的 `Access Counter 118` 是如何同步全封装所有绑定且避免竞态的？请看 **`FIG. 8`** 的双片绑定流图（**注意原图版式方位**：上方灰底区域为主裸片粒 **`dielet 0 100(0)` [`Pri-Dielet`]**，下方灰底区域为次裸片粒 **`dielet 1 100(1)` [`Sec-Dielet`]**；而**左右两列流程**分别对应**主片 `D0` 客户端发起绑定［左列］** 与 **次片 `D1` 客户端发起绑定［右列］**）：

![US12645596B2 FIG. 8: 上方 Pri-Dielet 100(0) 与下方 Sec-Dielet 100(1) 之间的多 Dielet 绑定流图——左列为 D0 客户端发起、右列为 D1 客户端发起，均遵循远端 Access Counter 先更新、发起侧本地 FBHUB/LUT 后确认的防竞态顺序](images/US12645596B2/14_376_421_1086_1598_0.jpg)

*图解与协议细节逐条核实（`US12645596B2 FIG. 8`，`col. 8 l. 7 – col. 11 l. 19`）：*

1. **`MMU 110` 内的页表绑定缓存（`PDB cache`）与 `FIG. 8` 图示主片 `D0-MMU` 的 `Fetch PDB / Assign PDBID` 操作**：
   - 说明书 `col. 8 ll. 24-43` 定义每个 `MMU 110` 内包含硬件 **页表绑定缓存（`page table bind cache (PDB cache)`）**，用于缓存近期使用的虚实地址转换映射以加速 TLB 未命中服务（注：英文说明书正文仅将 `PDB cache` 定义为 `page table bind cache`，并未将 `PDB` 展开为 `Page Directory Base`，也未规定 `PDBID` 的具体比特位宽或 64 位地址压缩公式）。
   - 同时观察 `FIG. 8` 原图左右两列流程：在**该图示具体实施例中**，无论是左列由 `D0` 客户端发起 `Client-Bind-Req`，还是右列由 `D1` 客户端发起 `Client-Bind-Req`（先经 `D1-MMU 110(1)` 向 `D0-MMU 110(0)` 发送 `D1-Bind-Req`），图面均在上方主片 **`D0-MMU 110(0)`** 框内绘出了 **`Fetch PDB → Assign PDBID`** 步骤，并在下方次片 `D1-MMU 110(1)` 框内绘出了 **`Update PDB cache`** 步骤！
2. **从 `MMU 110` 到 `FBHUB 114` 的重格式化 7 字段绑定报文（`col. 10 ll. 18-39`，核心接口规范）**：
   - 为将绑定信息从 `MMU 110` 传递给远端或本地裸片粒的 `FBHUB 114`（进而更新内部绑定表与 `Access Counter 118`），示例实施例**可复用现有接口 `mmuhubtlb2hub`**（专利同时指出其他实施例也可采用新接口或不同路径，`col. 10 ll. 18-22`），由 `MMU 110` 对现有 `bind ack` 报文重格式化，包含以下 **专利原文明确列出的 7 个字段**（`col. 10 ll. 23-36`）：
     1. **`subid`**：在远端绑定信息（`remote bind info`）场景下不使用；
     2. **`absolute engine id`**：与现有 `bind ack` 中的绝对 `VEID` 引擎 ID 相同；
     3. **`resp`**：绑定确认或否认状态（`bind ack / nack`）；
     4. **`relative engine id`**：新增字段，来自原始本地绑定请求中的相对引擎 ID；
     5. **`IBP`（`instance block pointer`）**：新增字段，来自原始本地绑定请求中的实例块指针；
     6. **`aperture`**：新增字段，来自原始本地绑定请求中的内存窗口；
     7. **`flag for remote bind info or local bind ack`**：新增标志位，用于区分“发给非发起侧裸片粒的特殊远端绑定信息（收到后无需再向客户端转发 `bind-ack`）”与“发给绑定发起侧裸片粒的常规本地绑定确认”（呼应 `col. 8 ll. 7-13` 与 `col. 9 ll. 40-45` 的对称处理设计）。
3. **防竞态核心法则——“非发起侧远端 `Access Counter LUT` 先更新，发起侧本地 `FBHUB / LUT` 后更新确认”（`col. 9 ll. 29-45, col. 10 l. 59 – col. 11 l. 14`）**：
   - 说明书 `col. 9 ll. 29-40` 明确规定了跨片绑定的因果铁律：**当任意图形/计算绑定从发起侧 `Die X`（如 `100(0)`）发生时，硬件确保非发起侧 `Die Y`（如 `100(1)`，代表所有其他裸片粒）的访问计数器电路 `118(1)` 在更新发起侧 `Die X` 的 `LUT` 之前先行完成绑定信息更新，且在向 `Die X` 发送 `bind ack` 之前确保 `Die Y` 访问计数器的 `LUT` 已更新完毕**！
   - 对照 `FIG. 8` **左列（主片 `D0` 客户端发起绑定）** 与 `col. 10 l. 59 – col. 11 l. 10` 的逐步拆解（注：`FIG. 8` 的 `D0-MMU` 框内绘有 `Wait Local & Rem die bind TLB ack` 表示本地与远端 TLB 绑定操作的等待关系，且 `col. 10 l. 49` 概述段有一句较宽泛的 *"At the same time"*，但紧随其后的防竞态详细实例明确给出了访问计数器更新的严格先后顺序）：
     1. `D0` 客户端发起绑定请求送达 `D0-MMU 110(0)`（图面执行 `Fetch PDB -> Assign PDBID`），`D0-MMU 110(0)` 经片间互连（`C2C HBI / CXBAR`）向远端 `D1-MMU 110(1)` 转发 `D0-Bind-Req`；
     2. 远端 `D1-MMU 110(1)`（执行 `Update PDB cache / Bind TLB`）将绑定信息（图面标为 `Bind ACTR Bind Ack`）发往远端 `D1-FBHUB 114(1)`，由 `114(1)` 传达给远端 **`Access Counter 118(1)`**；
     3. **一旦远端 `Access Counter 118(1)` 已接收到该更新（以避免竞态，`to avoid a race`）**，远端 `D1-MMU 110(1)` 向主片 `D0-MMU 110(0)` 返回跨片确认 `D1-Bind-Ack`；
     4. 主片 `D0-MMU 110(0)` **随后（`will then send`）** 才向主片本地 `D0-FBHUB 114(0)` 发送绑定确认 `Bind-Ack` 以更新主片 **`Access Counter 118(0)`** 的绑定信息，并向发起客户端返回 `Bind-Ack`（待上下文页表与相关配置步骤完成、`FECS 116` 产生 `"done"` 信号后，调度器才开始调度关联任务，`col. 7 ll. 35-43`）！
   - 对照 `FIG. 8` **右列（次片 `D1` 客户端发起绑定）** 亦完全对称：`D1` 发起的请求先跨片上送 `D0-MMU 110(0)`，由 `D0-MMU` 先向非发起侧 `D0-FBHUB 114(0)` 发送 `Bind ACTR Bind Ack` 更新 `118(0)`，再跨片返回 `D0-Bind-Ack` 至 `D1-MMU 110(1)`，最后才由 `D1-MMU` 向发起侧 `D1-FBHUB 114(1)`（更新 `118(1)`）及 `D1` 客户端返回 `Bind-Ack`！这一机制可扩展至包含任意数量次裸片粒的 MCM 设计（`col. 11 ll. 10-14`）。

#### （3）严格区分两类清零接口的作用范围：`Trigger Register` 整片清零 vs. `HOST method` 三模式（含按标签定向清零）（`FIG. 9`）

当软件在启动初始化、处理完迁页通知或拆除上下文时需要清零（`CLEAR`：使追踪器失效并复位计数）访问计数器，专利在 **`FIG. 9`** 及说明书 `col. 11 l. 37 – col. 12 l. 26` 中披露了**作用范围截然不同的两类硬件清零触发机制**：

![US12645596B2 FIG. 9: 主机 CPU/SOC 14 上的 UVM Driver 向目标 Dielet（GPU dielet (0) 或 (1)）各自的 Trigger Register 写入 CLR 以清除该 Dielet 全部计数器的寄存器触发示意图](images/US12645596B2/15_284_404_1084_1542_0.jpg)

*图解与两类清零机制作用域核对（`US12645596B2 FIG. 9` 结合 `FIG. 6`，`col. 11 l. 37 – col. 12 l. 26`）：*
- **机制一：软件直写各 Dielet 专属触发寄存器（`Trigger Register`）——作用范围为“清除该颗 Dielet 的全部追踪器/计数器”（`FIG. 9` 图示路径，`col. 11 ll. 54-61`）**：
  - 注意 `FIG. 9` 原图仅描绘了这一寄存器触发路径：由于每颗 Dielet 的通知缓冲区相互独立并拥有各自的控制/触发寄存器，`CPU/SOC 14` 上的 `UVM Driver` 可根据产生通知的通知缓冲区获知所属 Dielet，进而向 `GPU dielet (0) 100(0)` 或 `GPU dielet (1) 100(1)` 各自的 **`Trigger Register`** 写入 `CLR`（`(Write Clear to Trigger Register)`）。
  - **关键作用域边界**：说明书 `col. 11 ll. 59-61` 明确规定，写某颗 Dielet 的 `Trigger Register` 会 **清除该颗 Dielet 中的全部追踪器/计数器（*"clear all trackers/counters in a dielet by writing the dielet's respective trigger register"*）**——它属于**整片级粗粒度清零**，并不提供只清单个页面表项的选择能力！
- **机制二：软件通过 `HOST method` 下发清零操作——支持全局或按特定 `notify_tag` 定向清零的 3 种模式（结合 `FIG. 6` 的 `FBHUB ↔ CXBAR` `CLEAR` 通路，`col. 11 l. 44 – col. 12 l. 26`）**：
  - 与写触发寄存器不同，`HOST method`（在 `SOC/CPU` 上消费和产生主机数据的方法）提供了对 `CLEAR` 作用域的精细控制，涵盖专利列举的 **3 种清零模式（3 Flavors）**：
    1. **全局清零（All tags in all ACTR modules / Broadcast）**：适用于 GPU 复位、应用拆除或上下文切换前防止残留误通知；当某颗 Dielet 的 `FBHUB 114` 收到面向全部计数器的方法级 `CLEAR` 时，一方面发往本地 `Access Counter 118`，另一方面经片间互连（`C2C HBI / CXBAR 112`）**广播至所有其他 Dielet 的 `Access Counter` 模块**，清除全系统所有计数器；
    2. **定向本地清零（Specific tag on local dielet）**：仅针对先前通知中特定标签（`tag`）对应的单个追踪器/计数器，且该计数器就位于接收该 `CLEAR` 命令的本地 Dielet 上——直接在本地清除该单个计数器，**不经片间互连发送跨片消息**；
    3. **定向远端清零（Specific tag on remote dielet，`Dielet Y → Dielet X` 转发）**：同样仅针对先前通知中**特定 `tag` 对应的单个追踪器/计数器**，但软件可以将该 `CLEAR` 下发给一颗并未产生该通知的 `Dielet Y`！由于当初产生该通知的 `Dielet X` 已在原始通知的 **`notify_tag` 字段中编码了 `dielet_id`**，接收清零操作的 `Dielet Y` 从随 `CLEAR` 传入的 `tag` 中查出目标 `dielet_id`，即可经片间互连将 `CLEAR` **精准转发给产生通知的 `Dielet X`**（`col. 12 ll. 15-26`——注意该转发机制适用于任意接收片 `Y` 向任意目标片 `X` 转发，而非仅限主片清次片），既清除了目标热页计数器，又完整保留了该 Dielet 及其他 Dielet 上其余页面的热度计数！

---

### 9.5 第四阶段演进回望：从单芯片“立交网”到多 Dielet“统一逻辑处理器”的十七年全景呼应

至此，站在 `US 12,645,596 B2`（2024–2026）的视角回望本指南解析的全部七篇专利，英伟达跨越十七年的 GPU 片上与片间网络演进脉络呈现出高度自洽的层次递进：
- **从片内交换与局部协同视角对照（Intra-Die / Intra-GPC）**：前三个阶段的六篇专利依次展示了“多切片统一交叉开关 + 5 类虚拟通道流控”（`US9098383B1` & `US8539130`）、“双分区局部交叉开关 + 伙伴 L2 `Dedicated Connection 135` 一致性直连”（`US10915445`）以及“双 `uGPU` 格局下的横向 `GXBAR / DSMEM` 与纵向 `LRC` 两级分离点多播”（`US20230289189A1` & `US12020035`）；
- **从跨芯片枢纽与多裸片粒封装视角对照（Inter-Dielet & Off-Package）**：第七篇专利（`US12645596B2`）则在第二阶段 `FBHUB + HSHUB + Access Counter` 体系（`US10430915`）的基础上，进一步展示了跨 `C2C HBI` 的 **外部访存功能路径 `MXBAR 106 ↔ HXBAR 108 ↔ HSHUBNVL 120 / HSHUBC2C 122`** 与 **额外片间交叉开关 `CXBAR 112`（承载 `FBHUB CLEAR` 与 `MMU BIND` 等片间消息）** 的三类交叉开关协同架构——即便处理器在物理封装上由 2 颗或 4 颗裸片粒组成，片上与片间互连依然将它们凝聚为向软件呈现的单一统一逻辑处理器，实现了跨片高速 I/O 端口共享与无竞态的硬件辅助页迁移协同！

---

## 第 10 章：跨越十七年的系统级设计考量（贯通 2009–2026 七篇专利）

读完跨越 17 年（2009–2026）的七份英伟达核心架构专利，如果我们退后一步，站在芯片总架构师的视角俯瞰整条演进长河，会发现从 2009 年的 `Unified Crossbar` 与 `Virtual Channels`，到 2018–2021 年的 `FBHUB / HSHUB (Decompress 144)`、`Access Counter 170`、双分区 `Crossbar 112` 与伙伴 L2 `Dedicated Connection 135`，再到 2022–2024 年的双 `uGPU`、`DSMEM` 与 `Programmatic Multicast`，直至 2024–2026 年多 Dielet 封装下的 `MXBAR / HXBAR / CXBAR` 三类交叉开关协同，每一个模块与每一根连线背后都贯穿着高度一致的工程哲学。本章严格基于七份专利原文所揭示的技术矛盾与实现机制，提炼出英伟达在设计 GPU 片上与片间网络时的 **十一大核心系统级设计权衡（Design Trade-offs）**。

---

### 10.1 物理带宽池化共享 vs. 精准专用分流与逻辑隔离：一以贯之的“省面积、防干扰”第一性原理

- **工程矛盾**：片上金属走线与缓冲 SRAM 是整个 GPU 最昂贵的物理资源之一。为每类硬件客户端铺设独立峰值专用线会造成严重的空闲带宽浪费与裸片面积爆炸（`US9098383B1 col. 1 ll. 20-37`）；但把多种脾气秉性截然不同的流量（大带宽计算流、低延迟控制流、等时显示流、跨卡/跨区缓存流、跨核同步流、跨 Dielet MMU 控制信令）全都强行塞进同一张单体全局交叉开关，又会引发队头阻塞、跨区拥塞、版图僵化甚至总线死锁（`US8539130 col. 1 ll. 22-40`；`US10915445 col. 1 ll. 23-33`）。
- **跨四代螺旋上升的权衡解法**：
  1. **第一阶段（2009–2010）——“物理合并为多切片统一开关 + 缓冲层划分 5 类虚拟通道”**：`US9098383B1` 先将各模块专用通道合并为总带宽通常高于任一单组件带宽需求的多切片 `Unified Crossbar 404`（工程上利用异构组件峰值需求不完全重叠进行统计复用以节省布线面积）；`US8539130` 同时在同一套共享物理链路上用独立缓冲队列（或共享底层存储缓冲，`col. 14 ll. 3-6`）划分出外设非阻塞/阻塞、等时、GPC 阻塞/非阻塞 5 条逻辑车道，并在**一可选实施例**中将分 VC 独立缓冲延伸进 `Frame Buffer Network Interface 406`，使 `L2 Cache 350` 也能按 VC 优先级服务请求。
  2. **第二阶段（2018–2021）——“出片高低速双枢纽分化 + 分区内共享交叉开关 + 跨分区伙伴 L2 专用点对点直连”**：对外，`US10430915` 将专用低速客户端（`Hub Client 162`）与 `PCIe 161` 收口至 `FBHUB 163`，将超高速 `NVLink 150` 收口至 `HSHUB 142`；对内，当单芯片扩展为双分区时，`US10915445` 并没有倒退回 2009 年以前“每个计算模块对内存拉峰值专线”的老路——在每个处理器分区内部，`Processing Units 110` 与本区各 `Cache 115` 之间**依然共享高利用率的局部 `Crossbar Network 112`**，并在跨分区的成对伙伴 L2 缓存（`L2 Cache 460`）之间架设点对点 **`Dedicated Connection 135`**：远端请求虽仍通过发起侧自身的局部 `Crossbar 112` 到达本地伙伴 L2，但随后的跨区拉取或写穿透直接走 `135`，**绕开了包含归属 `POC` 的对侧局部 `Crossbar 112` 与顶层 `HSHUB`**（且一旦建立本地 `LCN`，后续读命中连 `135` 跨区传输也一并省去，`col. 2 ll. 28-62, col. 3 ll. 55-59`）。
  3. **第三阶段（2022–2024）——“支路前端物理复用 + 主干局部/全局物理分网”**：当跨 SM 通信频率飙升至每 `64~256` 周期同步一次时，`US20230289189A1` 在**主干层**将 GPC 内部的局部 `GXBAR` 与全局双 `uGPU` `MXBAR` 物理分离（使局部 SM-to-SM 数据不占用 `MXBAR` 主干及 `L2` 数据带宽，显著降低主干层面的相互干扰），同时在每个 CPC **前端支路**（`SM -> TPCARB -> uTLB -> GPCARB-IG`）的实施例中让两类流量复用共享入口链路直到 `GPCARB-IG` 才分叉（`[0300], [0307]-[0308]`；共享的局部前端与出口仲裁资源仍由两类流量按流控仲裁共享），在面积开销与主干隔离度之间取得了精细平衡！
  4. **第四阶段（2024–2026）——“跨 Dielet 外部访存端口经 `HXBAR` 共享 + 额外片间交叉开关 `CXBAR` 分担协同消息”**：在多 Dielet 封装中，`US12645596B2` 通过衔接 `MXBAR 106` 与高速枢纽的 `HXBAR 108` 配合 `C2C HBI` 跨片路由，将分布在不同裸片粒上的 `NVL` 与 `C2C` 高速端口整合为全封装各引擎均可访问的共享资源，同时设置额外的片间交叉开关 `CXBAR 112` 承载 `MMU BIND`、`FBHUB CLEAR` 及地址转换管理等片间消息，体现了“大带宽外部端口跨片池化共享、片间管理消息配置额外交换通路”的工程思路！

### 10.2 命令与数据解耦、写配对与无死锁流控的演进脉络

- **工程矛盾**：控制命令（地址/操作码）短小精悍，而数据负载宽大笨重；写操作既有命令又有数据，而读请求/确认包只有窄报文。如何在不浪费宽总线位宽的前提下协调多包写事务，并消除跨链路/跨核的特定循环等待死锁？
- **跨代演进解法**：
  1. **从“物理窄命令/宽数据双通道 + 写配对”到“短操作单包编码 + 长操作多包分离”**：
     - 早期 `US9098383B1` 将物理链路拆为虚线窄命令通路与实线高带宽数据通路，允许命令仲裁器与数据仲裁器在同一周期跨不同源入口单元选包（如一侧发纹理读命令、另一侧发自身已满足配对条件的写数据包，`col. 12 ll. 47-51`），并用 **写配对逻辑（`Write-Pairing Logic 512 / 612`）** 双向检查可用性，力求在相应仲裁阶段的预设周期窗口内将关联的写命令与写数据包配对发出（若对应写数据未就绪则暂停该写命令，并可按步骤 `714` 改选其他候选命令）。
     - 近期 `US20230289189A1` 在横向 `GXBAR` 上进一步按操作粒度区分报文编码（`[0249]-[0251]`）：对小粒度的短写、拼接短归约与拼接短原子均提供**单包形式**（其中短写的示例结构体 `xx2shmem_byte_wr_cmd_pd` 内联了 4 项 `wdat[4]` 写负载，短原子与短归约具有各自独立的单包报文类型）；而对大负载长写/长原子/长归约，则采用**首包命令包 + 后续一个或多个写数据包**（`xx2shmem_full_wr_cmd_pd + xx2shmem_wr_data_pd`）的多包分离传输。
  2. **虚拟通道防死锁的深化——从“外设主机写与停顿读解耦”到“对称点对点请求-响应闭环解耦”**：
     - 早期 `US8539130` 面对主从访存拓扑（`CPU 102 / Peripheral 403 / GPC 208 -> Partition Unit 215`），利用 `Peripheral Non-Blocking VC` 将经通信路径 `113`（如 PCIe）发来的 CPU 写请求与可能长期停顿的读请求隔离，消除该类可能导致通信路径 `113` 死锁的阻塞依赖（`col. 12 ll. 35-41`），并用 `GPC Non-Blocking VC` 让高 L2 命中率控制流超车；
     - 近期 `US20230289189A1` 引入跨 SM 对等互访后，任意两个 SM 互为请求方与服务方，核心死锁威胁变为对称点对点网络经典的 **请求-响应协议死锁**——因此硬件严格规定去程主动请求全部走 `VC_REQ (VC-BLOCKING)`，回程读数据与合并写确认全部在目标 SM 出口经 `VC1 Credit check` 切入独立的 `VC_RESP (NON-BLOCKING)`（`[0304], FIGS. 21D, 22`），用虚拟通道缓冲隔离斩断了请求与响应之间的循环等待链！

### 10.3 跨卡/跨分区带宽效率与一致性权衡：`HSHUB` 在线解压、伙伴 L2 专用直连与非对称 `POC/LCN` 协议

- **工程矛盾**：无论是跨卡走 `NVLink` 还是片内拆分为双分区（`105-1/112-1` 与 `105-2/112-2`），远端访存都面临“直接传未压缩数据占用链路带宽高、传压缩格式数据又面临异构内存分区映射与压缩元数据同步负担”以及“多副本对称一致性协议硬件开销较重”的两难。
- **专利权衡解法（`US10430915` & `US10915445`）**：
  1. **跨卡“压缩格式传输 + 入口 `HSHUB` 硬件在线解压”与 `Peer Aperture` 回写合并（`US10430915`）**：跨 GPU 传输时源卡可免解压直发压缩格式数据以节省 `High-Speed Data Link 150` 带宽，在目的卡入口 `HSHUB 142(1)` 内嵌 `Decompress 144` 在线解压为未压缩数据（内部互连 `154` 上还可可选配置未图示的压缩/解压模块适配两卡内存分区映射差异，`FIGS. 1E-1F`），并允许本地 L2 对远端 `Peer Aperture` 采用回写（Write-back）策略合并零碎写请求，同时由配对 `Access Counter 170`（新 Pass 可复位的 `171` + 新 Pass 不复位识别迁移候选页的 `172`，配合驱动帧级对比实验）辅助调度异步预拷贝与页面搬移。
  2. **片内版图松绑与非对称 `POC/LCN` 协议（`US10915445`）**：通过伙伴 L2 间的点对点 `Dedicated Connection 135` 配合本地 `LCN` 缓存副本，不仅让远端重复读在本区直接命中、跨区写不访问对侧 `Crossbar 112-2`（`Claim 1`），还松绑了 L2 与交叉开关的物理版图距离（`col. 9 ll. 8-12`）；协议层多处压低控制开销——远端写 `LCN` 经 `135` 穿透写 `POC` 并保留 `LCN`，归属侧写共享 `POC` 发失效收回独占态（可选按 `LCN` 计数收齐 `ACK`）；**驱逐 `POC` 零 `135` 报文、`LCN` 照常服役**，驱逐 `LCN` 可选趁 `135` 空闲后台通知；而在可选压缩实施例中，压缩元数据留守 `POC`、先解压为未压缩数据后再传给 `LCN`（`col. 8 ll. 48-60, Claims 14-15`），免除了跨分区同步压缩元数据的硬件开销！

### 10.4 分层与域内局部化（Locality）vs. 扁平全连接：为什么 `GXBAR` 只做在 `GPC` 内部？

- **工程矛盾**：如果让全芯片所有 128+ 个 SM 都能跨芯片直接访问彼此的本地共享内存，且继续采用**单级全连接交叉开关方案**，就需要一张横跨整颗裸片（Die）的百端口级巨型 SM-to-SM 交叉开关——长距离跨芯片走线不仅会消耗高昂的芯片面积与翻转功耗（`US20230289189A1 [0036], [0107], [0306]`；`US12020035 col. 3 ll. 46-58`），从架构原理上推断也会显著抬高互连延迟，削弱其相对于 L2 访存的低延迟优势。
- **专利权衡解法**：
  1. **严格按物理层级收敛互连半径**：在实施例中将直接 SM-to-SM 互连（`GXBAR`）限制在单个 **`GPC`（典型 18 个 SM，分属 3 个 `CPC`）** 内部（`US20230289189A1 [0300]`），而在软件层配套定义 `GPC_CGA` 将需要紧密协作的线程块共同调度到同一 `GPC` 内。这种局部化缩短了物理走线距离，实现了足以支撑 **每 64~256 时钟周期跨 SM 同步一次** 的低延迟通信（`[0080], [0300]`）。
  2. **主干隔离 + 支路前端复用**：在主干上，`GXBAR`（局部 SM2SM 流量）与 `MXBAR`（全局 L2 流量）相互独立，使得一个 GPC 内部的 DSMEM 通信**不占用任何需与其他 GPC 共享的 `MXBAR` 主干和 `L2` 带宽**，减少局部互访与全局 L2 饱和访存在主干层面的相互干扰（`[0300]`）；而在每个 CPC 内部，从 SM 出来的 `SM -> TPCARB -> uTLB -> GPCARB-IG` 前端链路又在一个实施例中被两类流量**共享复用**，直到 `GPCARB-IG` 才分叉，从而节省了芯片面积并复用了连线与逻辑（`[0307]-[0308], FIG. 21C`）。

### 10.5 延迟分叉复制（Late Bifurcation）与公共路径复用：在“分离点”之前绝不多走一份包

- **工程矛盾**：一份从 L2 读出的数据要发给多个（最多可达 16 个）目标 CTA，如果在 L2 出口处就立刻复制成多份单播包送入 `MXBAR`，那么 `L2 Slice` 读操作虽然减少了，但全局响应交叉开关 `MXBAR` 依然要承受成倍的重复数据包冲击！
- **专利权衡解法**：沿着层次化响应路径设置 **两级分离点（Points of Separation）**（`US12020035 col. 5 l. 63 – col. 6 l. 11, FIGS. 7-8`）：
  - 在 `LRC -> MXBAR` 的公共路径上，每个数据分片始终作为 **单个多播响应包** 传输；
  - **第一级分离点（跨 CPC）**：利用 **物理多点投递总线 `802`（Multidrop）** 让同一数据包同时到达 GPC 内的 3 个 `GXC_CPC`，由硬件位掩码过滤掉无关 CPC；
  - **第二级分离点（CPC 内跨 SM）**：直到进入目标 CPC 的 `GPCARB-EG` 交换机末端冲突解决仲裁器处，才最终转换为发往该 CPC 内各目标 SM 的独立单播包。注意：物理链路的线速带宽本身并未增加，但在 **$K$ 个目标确实需要同一份数据且共享公共传输路径的理想条件下，公共路径上每份数据的有效复用倍数最高可达 $K$ 倍**（实际系统级收益仍受全目标信用同步等待、分叉点之后的复制分发以及接收端写入带宽等因素制约）。

### 10.6 存储端点与网络复杂度的解耦：`LRC` 元数据卸载与 `uTLB` 职责重定义

- **工程矛盾**：新互连特性往往容易复杂化既有的存储与地址转换模块（如要求数十个 L2 Cache 分片解析多播目标列表与 TMA 张量参数，或在无需页表转换的 SM2SM 路径上闲置 `uTLB` 电路）。
- **专利权衡解法**：
  1. **`LRC` 状态代理模式（`US12020035 FIG. 2B`）**：把多播目标列表与辅助元数据的暂存及响应重封装逻辑集中到紧贴 L2 端口外侧的 `LRC` 中，使 `L2 Cache` 分片可按与普通单播请求相同或相似的方式处理读取，降低了 L2 缓存核心对多播协议的感知复杂度；同时源 SM 发出携带完整元数据的多播请求后本地无需继续保留该元数据（`col. 9 ll. 59-61`）。
  2. **`uTLB` 硬件复用做地址哈希（`US20230289189A1 [0305], [0309]`）**：在共用前端 `TPCARB -> uTLB -> GPCARB-IG` 上，针对无需虚实地址转换的 SM2SM 报文，复用 `uTLB` 硬件执行 **地址哈希（Address Hash）**，旨在将跨 SM 请求分散到 `GXBAR`（含 `GX0`、`GX1` 双 $6 \times 6$ 开关平面）的多条可选路径上，以提高网络利用率并缓解热点端口“驻留拥塞（Camping scenarios）”。

### 10.7 协议死锁避免与多播流控公平性：双 VC 分离、全有或全无信用与“预填充+破饥饿”

- **工程矛盾**：现代片上网络同时承载“请求-响应闭环”和“一对多锁定多个输出目标的多播”时，必须应对 **请求-响应协议死锁（Protocol Deadlock）** 与 **多播/单播信用竞争饥饿（Starvation）**。
- **专利权衡解法**：
  1. **请求与响应双虚拟通道（VC）分离**：在 `tex2gnic`、`GPCARB`、`GXBAR` 与 `gnic2tex` 上，将主动请求划分到阻塞请求通道（`VC_REQ / VC-BLOCKING`），将读返回与写确认/错误包划分到独立的响应通道（`VC_RESP / NON-BLOCKING`），配合目标端 `RD Credit check` 与多开关 `GXBAR` 结构，避免“新请求占满缓冲区导致所依赖的响应无法返回”这一典型协议死锁模式（`US20230289189A1 [0251], [0304], FIGS. 21D, 22`）。
  2. **“全有或全无”原子信用 + 混合帧调度（`US12020035 FIGS. 9A-9B`）**：在 `MXBAR 900` 与 `GPCARB 920` 中采用“所有目标接收方均有可用 Credit 才整体授予信用”的简洁原子流控；针对多播凑齐多目标信用更难的问题，在 `GPCARB 920` 中结合了 **“优先分配多播信用（`932 -> 934`） $\rightarrow$ 预填充阶段先调度多播（`Prefill 1:M FPLRU`） $\rightarrow$ 剩余空洞用单播填补（`Frontfill/Backfill N:M NSLIP/WFA`） $\rightarrow$ 破饥饿机制维护公平性（`Starvation breaking mechanism`）”** 的组合设计。

### 10.8 控制面流量与硬件状态的扩展性：确认合并（ACK Coalescing）与非对称计数器

- **工程矛盾**：在多核 GPC 中，若每次跨 SM 写操作或每个多播数据包都立即单独发回一个小 ACK 包，返回通路会产生大量控制包开销；若每个发送端 SM 都为其余所有目标 SM 分别维护未决计数器阵列，硬件状态又会随核心数扩张。
- **专利权衡解法（`US20230289189A1 [0281]-[0285]`；`US12020035 col. 12 ll. 1-29`）**：
  - **状态非对称放置**：发送端 SM 在实施例中仅按事务类型与相位维护 **4 个合并的总未决标量计数器**（`{sync, async} × {Phase 0, Phase 1}`），无需按接收 SM 拆分；而接收端 SM 则按源 SM 跟踪欠发的确认数，并在合并时保留相位归属（以便源端核销对应相位的计数器）。
  - **按需合并回传（注意两类事务的原文触发条件差异）**：对 **DSMEM 同步写确认**，接收端 `WR ACK Coalesce` 在累计计数达到设定值 **或（OR）** 总线空闲时发送合并 ACK（`US20230289189A1 [0283]`）；对 **异步多播接收确认**，多播专利实施例则表述为仅在计数值足够大 **且（AND）** 总线空闲时发送合并 ACK（`US12020035 col. 12 ll. 10-13`）。

### 10.9 “数据就绪”与“全局完成”解耦 + 避免整核停顿的双相位一致性

- **工程矛盾**：若要求消费者线程必须等所有远端接收者把 ACK 发回源 SM、再由源 SM 二次通知后才能使用多播数据，额外的跨网络确认往返延迟会显著削弱多播带来的性能收益；同时，在多个不同 CGA 共驻同一物理 SM 时，若某一个 CGA 执行 `MEMBAR` 就冻结整个 SM 的全部访存，会无谓阻塞无关 CGA 的执行。
- **专利权衡解法**：
  1. **快慢同步路径解耦**：**快路径（本地数据消费同步）** 下沉到每个接收 SM 本地的 `SYNCS` 屏障上——只要本地期望接收的数据字节全部写入本地共享内存 **且** 设定预期字节数的屏障 `ARRIVE` 操作均已完成，本地等待线程即可解除阻塞进入后续计算，无需等待远端 ACK 回到源 SM；**慢路径（全局事务完成与异常跟踪）** 则通过后台合并 ACK/NACK 回传源 SM，供 `MEMBAR.ASYNC`、上下文切换、CGA 退出或异常处理确认无在途事务（`US12020035 col. 11 l. 57 – col. 13 l. 4`）。
  2. **避免整个 SM 全局停顿的双相位（Two-Phase）屏障**：遇到 `MEMBAR` 或 `MEMBAR.ASYNC` 时，在保证受该屏障约束的依赖操作满足内存序等待（且若旧相位未归零时新到达的 `MEMBAR` 会暂停并合并）的前提下，硬件通过翻转 1 比特 `phase_id`（`0 <-> 1`），允许同 SM 上其他无关 CGA 的访存或新相位中允许交叠推进的异步多播操作记入新相位计数器继续执行，从而避免因单个屏障冻住整颗 SM。

### 10.10 软硬件协同（HW/SW Co-Design）与全生命周期容错隔离

- **工程矛盾**：纯软件协作方案（如中生代 `US10915445 col. 15 ll. 12-40` 所记载的早期 CUDA `Cooperative Groups` API）缺乏硬件并发与物理空间位置保证，无法安全暴露片上私有 SRAM；而全芯片数百个 SM 之间的全自动硬件 L1 缓存一致性协议在百核级 GPU 上面积与延迟代价又过高。
- **专利权衡解法**：从早期 `US8539130` 披露允许应用程序指定或按请求类型/数据位置调整虚拟通道的思路（`col. 13 ll. 43-48, col. 14 ll. 7-11`），到中生代 `US10430915` / `US10915445` 提供双列访问计数器驱动预拷贝、可编程 `POC/LCN` 行数上限阈值与按 `Memory Aperture` 开关 `LCN` 缓存，再到近期专利让软件通过 `CGA` 显式声明协作粒度与局部性（`GPC_CGA`、`MULTI_CAST` 每 SM 至多 1 个同 CGA 的 CTA、16-bit 多播掩码、可选对称偏移），同时由硬件兜底安全边界：
  - **启动前**：`CWD` 两遍投机启动避免部分启动死锁，`CGABAR` 第一道栏杆防止未分配先访问；
  - **运行中**：目标端 `ShMemBase CAM` 支持物理共享内存重定位与越界检测，严格的 `GPC_CGA` 作用域与 `uGPU` 分区保障多租户隔离，双平面 `GX0/GX1` 支持关停单平面的半带宽降级与故障 TPC/CPC 屏蔽（Floorsweeping）；
  - **退出时**：`CGABAR` 第二道栏杆防止同伴提前释放共享内存，`MPC/GPM` 强制执行 `inval_cta_entry` 与全员 `DSMEM flush` 后才回收 `gpc_local_cga_id`，形成严密的生命周期闭环。

### 10.11 多 Dielet 统一逻辑处理器权衡：同构复用 vs. 主次分组专用化、分布式计数协同与跨片防竞态绑定

- **工程矛盾**：将大规模 GPU 构建为 2 颗或 4 颗 Dielet 的多芯片模块（MCM）时，既要在不同规模下平衡“硅片设计复用”与“主次 I/O/计算角色专门化”（`US12645596B2 col. 3 l. 65 – col. 4 l. 8`），又要应对各 Dielet 独立设置 `MMU 110`、`FBHUB 114` 与 `Access Counter 118` 带来的跨片上下文绑定竞态与清零粒度管理难题。
- **专利权衡解法（`US12645596B2`）**：
  1. **双片同构选择性停用 vs. 四片上主下次分组设计 + 跨片 `HXBAR` 端口共享**：专利针对不同封装规模展示了灵活的裸片粒组织策略——在 **`FIG. 6` 双片实施例**中，两颗 Dielet 可采用相同结构并在每片上选择性停用未使用的那类 `HSHUB`（一片激活 `HSHUBNVL`、另一片激活 `HSHUBC2C`）；而在 **`FIG. 6A` 四片实施例**中，则采用**上方两颗 `Primary` 同型（其中 `D2` 顶部带有 `floorswept` 裁剪标注）、下方两颗 `Secondary` 同型、上下两组结构不同**的分组专门化设计，再通过 `MXBAR -> HXBAR` 与跨 `C2C HBI` 路由向软件隐藏物理 I/O 端口分布的不对称性（`col. 5 l. 51 – col. 6 l. 18`）。
  2. **跨片绑定同步 + 出口处独立并行计数 + 粗细两级清零接口**：在 `FIG. 8` 具体实施例中展示了主片 `D0-MMU 110(0)` 执行 `Fetch PDB / Assign PDBID` 并跨片同步绑定信息，而运行期外部访存追踪则完全交由各片高速端口侧独立的 `Access Counter 118`（内部维护绝对 `VEID -> IBP` `LUT` 与 `PA` 索引计数器组，超阈值通知上报 `MIG` 相对 `VEID` 并在 `notify_tag` 中编码 `dielet_id`）无重叠并行完成；清零侧则同时提供**直写 `Trigger Register` 清除单颗 Dielet 全部计数器**的快捷接口与**三模式 `HOST method`（全局广播清零，或基于 `notify_tag` 中 `dielet_id` 的本地/跨片单标签精准清零）**（`col. 11 l. 37 – col. 12 l. 26`）。
  3. **“非发起侧远端 `Access Counter LUT` 先更新、发起侧本地 `FBHUB / LUT` 后确认”的防竞态顺序**：跨片 `Bind` 流程确保非发起侧远端 `Die Y` 的 `Access Counter` 先收到绑定更新并返回确认后，发起侧 `Die X` 的 `MMU` 才向本地 `FBHUB / Access Counter` 发送绑定确认及完成上下文配置（`col. 9 ll. 29-40, col. 10 l. 59 – col. 11 l. 10, FIG. 8`），以绑定阶段的有序同步避免了运行期跨片远端访存查不到映射的竞态隐患！

---

## 第 11 章：四代架构端到端数据流走查（End-to-End Walkthrough）

为了让你对跨越十七年（2009–2026）的四代片上与片间网络部件形成最直观的动态体感，本章我们按时间演进顺序构造 **五个具体的教学运行实例**——从 **第一阶段（2009–2010）** 多源异构读写穿过虚拟通道、写配对与统一交叉开关切片，到 **第二阶段（2018–2021）** 双分区处理器跨 `Dedicated Connection 135` 拉取伙伴 L2 数据与 `POC → LCN` 动态切换，再到 **第三阶段（2022–2024）** 横向 `DSMEM` 直访与纵向 `TMA` 可编程多播，最后迈入 **第四阶段（2024–2026）** 多 Dielet 跨 `CXBAR` 防竞态 `Bind`、跨 `HXBAR / C2C HBI` 远端访存触发 `Access Counter 118` 迁页与定向 `CLEAR`，**逐跳（Hop-by-Hop）追踪请求、数据与控制信号穿过的硬件模块、查找表、总线与虚拟通道**（注：凡为教学演示补足的具体数值均显式标为“教学场景假设”）。

---

### 11.1 走查一（早期架构 2009–2010）：异构读写请求在两级写配对、虚拟通道与单切片时隙中的流水追踪（综合 US 9,098,383 B1 & US 8,539,130 B2）

在第一场走查中，我们将共享同一套 `PPU 202 / GPC 208 / Network Interface 402 & 405 & 406 / Unified Crossbar 404` 基准拓扑的两份早期姊妹篇专利机制置于同一综合教学模型中观察。**为避免两份专利各自复用的局部标号混淆，本节统一使用前缀 `A:` 指代 `US9098383B1` 模块（如源端 `A:Command/Data Buffer 504/506`、`A:Command/Data Arbiter 508/510`、`A:Write-Pairing Logic 512`、`A:Egress 504`；切片内 `A:Buffer 604/606`、`A:Arbiter 608/610`、`A:Write-Pairing Logic 612`），使用前缀 `B:` 指代 `US8539130` 模块（如源端 `B:Arbitration Logic 504`、`B:Egress 506`；交叉开关内 `B:VC Buffer(s) 508`、`B:Arbitration Logic 510`）。**

#### 场景设定与两级硬件流水边界（教学场景假设）
假设 `PPU 202(0)` 包含 4 个切片的 `Unified Crossbar 404`，本例聚焦观察发往 **`Partition Unit 215(D-1)`（`L2 Cache 350`）** 且映射到同一个切片 **`Crossbar Slice 602`** 的流量（注：依据 `US9098383B1 col. 13 l. 63 – col. 14 l. 2`，**单个 `Crossbar Slice 602` 在每个时钟周期最多由 `A:Command Arbiter 608` 选出 1 个命令包、由 `A:Data Arbiter 610` 选出 1 个数据包**，因此同一切片出口不能在同一周期并发转发两个命令包；若不同请求被分配到 4 个切片中的不同切片且目的端端口支持并行接收，则可跨切片并行转发）。同时假设目的端 `Frame Buffer Network Interface 406` 启用了 `US8539130 col. 13 l. 61 – col. 14 l. 2` 所述的**分 VC 独立缓冲可选实施例**。

我们严格区分 **源端网络接口到达时刻（$T_0, T_1$）** 与下游 **切片出口逻辑调度时隙（$S_0, S_1, S_2$，两级之间允许存在若干流水传输周期）**，追踪四股教学流量：
1. **流 A（演示源端 `A:512` 写配对停顿）**：`GPC 208(0)` 内的 `SPM 310`（示例关联 `Ingress Unit 502(0)`）发起低优批量写（归入 **`GPC Blocking VC`**）——窄写命令 `W_CMD_A` 在源端时刻 $T_0$ 已进入 `A:Command Buffer 504`，但关联的高带宽写数据 `W_DATA_A` 直到源端时刻 $T_1$ 才进入 `A:Data Buffer 506`；
2. **流 B（演示高优控制读 + 源端跨入口拼车 + 读返回闭环）**：`GPC 208(0)` 内另一客户端（示例关联 `Ingress Unit 502(1)`）在 $T_0$ 发出高 L2 命中率的流水线控制数据读命令 `R_CMD_B`（无关联出站写数据包，归入 **`GPC Non-Blocking VC`**）；同时假设 `Ingress Unit 502(2)`（如 `PreROP 325`）的 `A:Data Buffer 506` 中有一包**其自身关联写命令已满足配对发送条件**的数据包 `W_DATA_P`；
3. **流 D（演示切片级 `A:612` 流程 `700` 的 `710 No -> 714 -> (A) -> 708` 重选）**：假设切片 `Crossbar Slice 602` 内的命令缓冲 `A:604(k)` 中此前已驻留另一客户端发来的一笔高优先级写命令 `W_CMD_D`，但其关联写数据在切片数据缓冲 `A:606(k)` 中于时隙 $S_0$ 尚不可发送；
4. **流 C（演示外设非阻塞 VC 与停顿读流隔离）**：主机 `CPU 102`（隶属 `Peripheral Units 403`）经 PCIe `113` 向 `Peripheral Interface 405` 发来主机写命令 `CPU_WR_CMD_C` 与写数据 `CPU_WR_DATA_C`（此时 `Peripheral Blocking VC` 中恰好有一笔旧外设读请求因 **`L2 Cache 350` 未命中等待片外 DRAM 返回、下游资源受限产生背压** 而处于停顿状态）。

#### 逐跳硬件走查（严格区分源端接口级 `402/405` 与切片级 `602` 流水时序）

```mermaid
sequenceDiagram
    participant GPC0 as "GPC 208(0): SPM 310 & 控制读/PreROP"
    participant GNI as "Graphics NI 402 (MMU 328 + 502 + A:508/510/512 + B:504/506)"
    participant PNI as "Peripheral Interface 405 (CPU 102 / PCIe 113 + B:504)"
    participant SLICE as "Crossbar Slice 602 (A:604/606/608/610/612 + B:508/510)"
    participant FBNI as "Frame Buffer NI 406 [可选分 VC 缓冲] -> L2 Cache 350"

    Note over GPC0,GNI: 源端阶段 T0：MMU 328 利用 PTE 译出物理地址与目标 Partition Unit 215(D-1)
    GPC0->>GNI: 流 A: W_CMD_A 入 502(0) 的 A:504 (W_DATA_A 尚未到达 A:506，源端 A:512 暂停 W_CMD_A!)
    GPC0->>GNI: 流 B: 控制读 R_CMD_B 入 502(1) 的 A:504；502(2) 另有已满足自身配对条件的数据包 W_DATA_P
    Note over GNI: [流程 600: 602-608] B:504 分类: 流 A -> GPC Blocking VC，流 B -> GPC Non-Blocking VC
    GNI->>SLICE: 源端异构拼车: A:508 经 408 发 R_CMD_B 入切片，同拍 A:510 经 410 发 W_DATA_P (各自满足条件)
    Note over PNI: 流 C: CPU 102 经 PCIe 113 发来写请求+数据（此时 Peripheral Blocking VC 有旧读因 L2 Miss 背压停顿）
    PNI->>SLICE: B:504 将流 C 划入 Peripheral Non-Blocking VC 注入切片对应 B:VC Buffer 508

    Note over GPC0,GNI: 源端阶段 T1：流 A 的 W_DATA_A 到达 502(0) 的 A:506，源端 A:512 解除停顿
    GNI->>SLICE: 源端仲裁获准后，A:508 与 A:510 在预设周期窗口内经 408/410 将 W_CMD_A + W_DATA_A 送入切片

    Note over SLICE,FBNI: 切片出口逻辑时隙 S0（单切片每周期最多选 1 命令 + 1 数据）
    Note over SLICE: [流程 700] A:608 先查已驻留 A:604(k) 的 W_CMD_D -> 708 Yes -> 710 No (数据未就绪) -> 714 改选 R_CMD_B -> (A) -> 708 No -> 716
    SLICE->>FBNI: 时隙 S0: 命令通路 412 发出 R_CMD_B (数据通路 414 可发切片内其他就绪数据) -> 入 NI 406 高优 VC 缓冲

    Note over SLICE,FBNI: 切片出口逻辑时隙 S1（教学假设流 C 在 B:510 / A:608&610 仲裁获胜且信用/目的端就绪）
    SLICE->>FBNI: 时隙 S1: 经 412 + 414 配对发出 CPU_WR_CMD_C + CPU_WR_DATA_C -> 入 NI 406 外设非阻塞 VC 缓冲

    Note over SLICE,FBNI: 切片出口逻辑时隙 S2（流 A 已达 A:604(0)/606(0)，708 Yes -> 710 Yes -> 712）
    SLICE->>FBNI: 时隙 S2: A:608 与 A:610 经 412 + 414 配对发出 W_CMD_A + W_DATA_A -> 写入 L2 Cache 350

    Note over GNI,FBNI: 读响应返回闭环（假设流 B 在 L2 Cache 350 按高优 VC 优先处理并命中）
    FBNI-->>SLICE: L2 读返回数据包经 NI 406 注入 Unified Crossbar 404
    SLICE-->>GNI: 经切片返回通路送达 Graphics NI 402 的出口单元 (A:Egress 504 / B:Egress 506)
    GNI-->>GPC0: 分发读回的控制数据至 GPC 208(0) 源请求客户端
```

1. **源端接口级（`Graphics NI 402` & `Peripheral Interface 405`）：地址翻译、VC 分类、源端写配对 `A:512` 与异构拼车**：
   - **源端时刻 $T_0$**：`MMU 328` 利用 PTE 将流 A、流 B 的虚拟地址转换为指向 `Partition Unit 215(D-1)` 的物理地址并送入各自关联的 `Ingress Unit 502(0)`、`502(1)`。`B:Arbitration Logic 504` 按“源类型 + 请求类型”将流 A 划入 `GPC Blocking VC`、将流 B 划入 `GPC Non-Blocking VC`。**注意硬件级边界**：此时流 A 的 `W_DATA_A` 尚未进入源端 `A:Data Buffer 506`，因此**由源端接口内的 `A:Write-Pairing Logic 512` 直接在源端暂停 `W_CMD_A`（此时 `W_CMD_A` 尚未进入切片 `602`）**！源端 `A:Command Arbiter 508` 选中无写数据包的 `R_CMD_B` 走窄命令通路 `408` 发往切片，而同一周期源端 `A:Data Arbiter 510` 可从 `502(2)` 选出**其关联写命令已满足配对条件**的 `W_DATA_P` 走宽数据通路 `410` 并行发往切片。
   - **外设侧隔离**：在 `Peripheral Interface 405` 中，尽管 `Peripheral Blocking VC` 内有旧读请求因 `L2` 未命中等待片外 DRAM 返回及下游资源限制产生背压而停顿，`CPU 102` 发来的写事务流 C 被 `B:Arbitration Logic 504` 划入缓冲独立的 **`Peripheral Non-Blocking VC`**，在满足自身缓冲信用与仲裁条件后注入切片 `B:VC Buffer 508`，消除了“CPU 写被同链路停顿读形成队头阻塞”这一特定死锁依赖。
   - **源端时刻 $T_1$**：`W_DATA_A` 到达源端 `A:Data Buffer 506`，`A:Write-Pairing Logic 512` 确认配对条件满足，流 A 获得源端配对发送资格并在赢得源端仲裁后于预设周期窗口内成对进入切片 `602` 的 `A:604(0)` 与 `A:606(0)`。
2. **切片级（`Crossbar Slice 602`）：流程 `700`（`A:612`）与单切片分时隙（$S_0 \to S_1 \to S_2$）调度**：
   - **切片时隙 $S_0$（演示 `FIG. 7` 步骤 `714` 重选）**：针对已驻留在切片命令缓冲 `A:604(k)` 中的高优写命令 `W_CMD_D`，`A:Command Arbiter 608` 执行 `706 -> 708 Yes -> 710`；因 `A:Write-Pairing Logic 612` 配合 `A:Data Arbiter 610` 发现 `A:606(k)` 中对应数据包尚不可发送（`710 No`），`W_CMD_D` 在切片内被暂停，硬件按 **步骤 `714`** 改选已进入切片缓冲的流 B 读命令 `R_CMD_B`，经 `(A)` 回跳 `708 No -> 716`，在时隙 $S_0$ 经命令通路 `412` 将 `R_CMD_B` 送入 `Frame Buffer NI 406`。
   - **切片时隙 $S_1$ 与 $S_2$（依序配对转发写事务）**：受单切片每周期 1 命令 + 1 数据选择容量约束，两个写事务依序在不同切片时隙穿过同一切片——在教学假设仲裁获胜与目的端就绪下，时隙 $S_1$ 由 `B:510` / `A:608 & 610` 经 `412 + 414` 配对转发流 C（`CPU_WR_CMD_C + CPU_WR_DATA_C`）进入 `NI 406` 的外设非阻塞 VC 缓冲；时隙 $S_2$ 对流 A 执行 `708 Yes -> 710 Yes -> 712`，经 `412 + 414` 在预设周期窗口内配对转发 `W_CMD_A + W_DATA_A` 进入 `NI 406` 的 GPC 阻塞 VC 缓冲。
3. **目的端 `L2 Cache 350` 按 VC 优先服务与读返回闭环**：
   - 在 `NI 406` 启用分 VC 独立缓冲的可选实施例下，`L2 Cache 350` 可依据请求所属 VC 优先服务高优的 `R_CMD_B` 与 `CPU_WR_CMD_C`，并将配对到达的写数据写入缓存；流 B 命中读出的数据随后作为数据包沿 **`L2 Cache 350 -> Frame Buffer NI 406 -> Unified Crossbar 404 -> Graphics NI 402 Egress (A:504 / B:506) -> GPC 208(0) 源客户端`** 完成返回闭环。整套机制有效缩短了目的端等待关联写数据的时间、缓解了跨虚拟通道队头阻塞，并消除了 CPU 写被停顿读拖住的特定阻塞依赖。

> [!NOTE] 跨代走查对照看点：贯通“早期走查一”、“中生代走查二”、“近期走查三、四”与“最新多 Dielet 走查五”
> 看完上面 2009–2010 年的早期走查，再依次对照下文 2018–2021 年中生代走查、2022–2024 年近期两次走查以及 2024–2026 年多 Dielet 走查，可以清晰把握四代架构在 **跨分区缓存一致性扩展**、**通用计算线程跨核通信**、**可编程多目标数据分发** 与 **跨 Dielet 三类 XBAR 协同迁页** 上的演进阶梯：
> 1. **跨分区 L2 访存扩展与一致性（早期单开关 $\to$ 下文 `11.2 走查二` 中生代伙伴 L2 直连）**：在早期架构中，全芯片所有 `GPC 208` 都通过同一张单体 `Unified Crossbar 404` 访问各内存分区的 `L2 Cache 350`；当芯片扩展为左右双处理器分区后，下文 **`11.2 走查二`** 展示了左区计算核无需跨 `HSHUB` 和右区交叉开关，仅经左区交叉开关与伙伴 L2 间的点对点 **`Dedicated Connection 135`** 即可拉取右区数据并在左区建立 `LCN` 一致性副本，实现本区低延迟命中与非对称双侧写一致性。
> 2. **横向跨核计算数据交换（早期/中生代绕道 L2 $\to$ 下文 `11.3 走查三` 横向 `GXBAR`）**：在早期与中生代通用计算线程模型中（`US10915445 col. 14 ll. 22-24`；`US20230289189A1 [0032]`），由于各 `SPM / SM` 的本地共享内存严格私有于单个核心/CTA（不同于早期图形流水线任务输出跨 GPC 转发），运行在两个不同核心上的计算线程若要交换 4 字节中间结果，即便在中生代同一分区内也必须由源核先经交叉开关写入共享 `L2 Cache`、同步后再由目标核经交叉开关从 `L2 Cache` 读出；而在下文 **`11.3 走查三`** 中，这笔访问在 `GPCARB-IG` 分叉口直接进入 GPC 内部的横向 **`GXBAR`** 读写同伴本地 SRAM，**不占用任何全局 `MXBAR` 主干与 `L2` 数据带宽**！
> 3. **纵向多核公共权重/激活加载（独立单播拉取 $\to$ 下文 `11.4 走查四` 纵向可编程多播）**：虽然早期 `US9098383B1` 在权利要求层面已允许报文关联一个或多个目的客户端，中生代 `US10915445` 亦可通过 `LCN` 减少跨分区重复拉取，但二者均未披露计算线程可编程的 CTA 多播加载指令、`LRC` 元数据卸载或响应网两级延迟复制机制。假设一块 **`1024 B` 逻辑权重块被切分为 $P$ 个物理响应分片**，且同一 GPC 内 3 个目标 SM 需要完全相同的数据：在 **各 SM 分别发起独立单播读取的传统基线** 中，每个公共分片需分别向 3 个目标交付，合计涉及 **$3P$ 份逻辑响应负载**；而在下文 **`11.4 走查四`** 的可编程多播中，每个公共分片经 **`LRC`** 仅需从对应 `L2 Slice` 获取 **1 份数据**，并在共享返回路径上以单包传输，直到两级分离点才按目标复制写入各核 `DSMEM`（合计 **$P$ 份公共获取与共享干道传输**；注：整笔 `1024 B` 逻辑事务仍可能跨越多个 `L2 Slices`、多个物理请求与多个响应数据包，且 `$3P \to P$` 用于衡量无额外缓存侧请求合并时的理想化逻辑传输负载，并非物理 L2 存储阵列底层读操作次数的普适精确公式）。
> 4. **多 Dielet 统一逻辑处理器的跨片协同（单芯片 `HUB` $\to$ 下文 `11.5 走查五` 多 Dielet `MXBAR / HXBAR / CXBAR` 协同）**：当下文 **`11.5 走查五`** 将处理器扩展为多颗裸片粒时，你会看到上下文绑定先经片间 **`CXBAR 112`** 完成“远端 `Access Counter LUT` 先更新、发起侧本地 `FBHUB / LUT` 后确认”的防竞态同步，随后主片 SM 的主机访存沿 **`MXBAR 106(0) -> HXBAR 108(0) -> [跨 C2C HBI] -> HSHUBC2C 122`** 触发次片 `Access Counter 118(1)` 热页迁移与按 `notify_tag (dielet_id)` 转发的定向跨片 `CLEAR`！

---

### 11.2 走查二（中生代架构 2018–2021）：双分区跨 `Dedicated Connection 135` 伙伴 L2 缓存拉取、物理行 `POC → LCN` 切换、双侧写一致性与非对称驱逐追踪（基于 US 10,915,445 B2）

在第二场走查中，我们进入中生代双处理器分区子系统 `100`，串联起专利 **`FIG. 1C`（方法 `150`）**、**`FIG. 2A`（方法 `200`）** 与 **`FIG. 2B`（方法 `240`）** 的核心状态转换路径。

#### 场景设定（组合选用可选实施例的教学场景假设）
假设单芯片/封装子系统 `100`（`FIGS. 1A, 1B, 4B`）拆分为左右两个对称分区（本走查组合选用专利披露的双伙伴一对一配对、`POC` 侧先解压传输未压缩数据［`col. 8 ll. 48-60, Claims 14-15`］、按 `LCN` 计数收齐 `ACK` 切换独占态［`col. 6 ll. 20-34`］以及趁 `135` 空闲发送 `LCN` 驱逐命令［`col. 7 ll. 11-13`］等可选实施例）：
- **左分区 `Processor 105-1`**：包含处理单元 `PU 110-1`、局部交叉开关 `Crossbar Network 112-1`、伙伴二级缓存 **`Cache 115-1`（即 `Memory Partition Unit 380` 内的 `L2 Cache 460`）** 以及直连的归属本地显存分片 `Local Memory Slice 120-1`（如 `HBM2` 分片）；
- **右分区 `Processor 105-2`**：包含处理单元 `PU 110-2`、局部交叉开关 `Crossbar Network 112-2`、伙伴二级缓存 **`Cache 115-2`** 以及直连的归属本地显存分片 `Local Memory Slice 120-2`；
- **跨区伙伴直连**：`Cache 115-1` 与 `Cache 115-2` 内部的 `Cache Interface 130` 通过片上点对点 **`Dedicated Connection 135`** 直接耦合；
- **初始状态（对应 `FIG. 1C` 步骤 `155 & 160`）**：
  1. `Cache 115-1` 的 `Cache Line Storage 118-1` 中有一条物理缓存行槽位 **`Line_1`**，当前缓存着左区归属显存 `Slice 120-1` 地址 `Addr_Home1` 的第一数据 `D1`，其 `Cache State 125` 为 **`{allocated, POC, not shared}`**；
  2. `Cache 115-2` 的 `Cache Line Storage 118-2` 中有一条物理缓存行槽位 **`Line_2`**，当前缓存着右区归属显存 `Slice 120-2` 地址 `Addr_Rem2` 的第二数据 `D2`（教学假设 `D2` 在 `Line_2` 中以显存压缩格式存储，关联压缩元数据存放在 `115-2` 本地；且 `Addr_Rem2` 所属 `Memory Aperture` 配置为**启用 `LCN` 缓存分配**），其 `Cache State 125` 为 **`{allocated, POC, not shared}`**。

#### 逐跳硬件走查（严格对应 `FIGS. 1B, 1C [150], 2A [200], 2B [240]`）

```mermaid
sequenceDiagram
    participant PU1 as "左区 PU 110-1 -> Crossbar 112-1"
    participant C1 as "左区伙伴 Cache 115-1 (Line_1 + State 125 + IF 130)"
    participant DED as "片上点对点 Dedicated Connection 135"
    participant C2 as "右区伙伴 Cache 115-2 (Line_2 [Addr_Rem2 POC] + State 125 + IF 130)"
    participant PU2 as "右区 Crossbar 112-2 <- PU 110-2"

    Note over C1,C2: 初始态 [155, 160]: C1 的 Line_1 为 Addr_Home1 的 POC(not shared)，C2 的 Line_2 为 Addr_Rem2 的 POC(not shared, 存压缩格式 D2)

    Note over PU1,C2: 阶段一：跨区远端读未命中 + POC 侧解压传输 + Line_1 物理行角色由 POC 动态切换为 LCN (FIG. 2B & FIG. 1C 165-170)
    PU1->>C1: [245] 读远端地址 Addr_Rem2 -> [250 No] 未命中 -> [260 No] C1 非 Addr_Rem2 归属 POC
    C1->>DED: [270] IF 130 绕开 HSHUB 与 112-2，经 Dedicated Connection 135 发读请求至伙伴 C2
    DED->>C2: 送达读请求 Addr_Rem2 (全程零占用右区 Crossbar 112-2!)
    Note over C2: Line_2 (POC) 命中 -> 用本地压缩元数据将 D2 解压为未压缩数据 -> State 125 改为 POC(shared, LCN_cnt=1)
    C2-->>DED: 经 Dedicated Connection 135 返回解压后的未压缩数据 D2
    DED-->>C1: 接收 D2 -> [275 Yes] Aperture 允许分配 LCN，选中替换 Line_1 (旧 POC 静默释放 [210 Yes->235])
    Note over C1: [165, 280] 将未压缩数据 D2 写入 Line_1 -> [170, 285] Line_1 状态由旧 POC 动态切换为 {allocated, LCN, shared}
    C1-->>PU1: [290] 返回 D2 (注：紧接着 PU1 若再次读 Addr_Rem2，走 [250 Yes->290] 在 C1:Line_1 本地直接命中，零跨区流量!)

    Note over PU1,C2: 阶段二：左区远端处理器向 LCN 写入新数据 D3 —— 本地更新 + 经 135 向 POC 写穿透 (FIG. 1C 175-180, Claim 1 & 10)
    PU1->>C1: 向 Addr_Rem2 发起写请求 (第三数据 D3)
    Note over C1: [175] 查 State 125 确认 Line_1 为 LCN -> 将 D3 写入本地 Line_1 (保持 Line_1 为有效 LCN!)
    C1->>DED: [180] 经 Dedicated Connection 135 发送写命令 + D3 至伙伴 C2 (完全不访问右区 Crossbar 112-2!)
    DED->>C2: 将 D3 同步写入 Line_2 (POC)，由 POC 维护与 Slice 120-2 一致性，无需额外状态追踪变更

    Note over PU1,PU2: 阶段三：右区归属处理器向共享 POC 写入新数据 D4 —— 跨 135 失效 LCN + ACK 计数握手收回独占权 (FIG. 1C 185-190, Claim 9)
    PU2->>C2: [185] 右区 PU 110-2 经 Crossbar 112-2 向归属地址 Addr_Rem2 写入第四数据 D4
    Note over C2: D4 写入 Line_2 (POC)，查 State 125 见 shared (LCN_cnt=1) -> 触发跨区失效
    C2->>DED: [190] IF 130 经 Dedicated Connection 135 发送 Invalidate Command (Addr_Rem2)
    DED->>C1: C1 收到失效命令 -> 将 Line_1 (LCN) 状态改为 not shared (invalid) 并解除分配
    C1-->>DED: 经 Dedicated Connection 135 发回 Acknowledge Command
    DED-->>C2: C2 收齐 1 个 ACK (等于 LCN_cnt=1) -> 将 Line_2 状态更新回 {allocated, POC, not shared} (恢复独占态!)

    Note over C1,C2: 阶段四 (从阶段二结束时刻分叉的替代情景：此时尚未执行阶段三，Line_2 与 Line_1 仍处于 shared 态，FIG. 2A 205-235)
    Note over C1,C2: 替代分支 A [210 Yes->235]: 若 C2 先因容量替换驱逐共享 POC (Line_2) -> 静默释放数据槽位，135 上发 0 条命令，C1 的 LCN 继续服务 PU1!
    Note over C1,C2: 替代分支 B [210 No->215..235]: 若 C1 先驱逐 LCN (Line_1) -> 趁 135 空闲发 Eviction 命令至 C2，C2 改回 not shared 并回 ACK，C1 释放 Line_1
```

把上述主序列（阶段一至三）及从阶段二末尾分叉的替代驱逐情景（阶段四）拆开来看，中生代架构的设计精髓一目了然：
1. **阶段一（跨区读未命中拉取、POC 解压与物理槽位 `POC → LCN` 变身）**：
   - 左区 `PU 110-1` 经本区 `Crossbar 112-1` 请求右区显存地址 `Addr_Rem2`。`Cache 115-1` 未命中且识别出自身不直连 `Slice 120-2`（`260 No`），直接由 `Cache Interface 130` 走片上点对点 **`Dedicated Connection 135`** 向右区伙伴 `Cache 115-2` 取数——**既不绕行顶层 `HSHUB`，也不占用右区 `Crossbar 112-2` 一丝一毫带宽**！
   - 右区 `Cache 115-2` 在 `Line_2`（`POC`）命中后，按所选压缩解压实施例（压缩元数据不与 `LCN` 共享，`col. 8 ll. 48-60, Claims 14-15`），先在 `115-2` 本地将 `D2` 解压为未压缩数据，将 `Line_2` 状态标为 `shared`（`LCN_cnt = 1`），再经 `135` 传回 `115-1`。
   - 左区 `Cache 115-1` 选中物理槽位 `Line_1` 存放未压缩数据 `D2`（假设原先存放 `Addr_Home1` 的 `POC` 被替换，按 `FIG. 2A 210 Yes -> 235` 静默解除分配，无需发跨区命令），将 `Line_1` 的 `Cache State 125` **从原先的 `POC` 动态改写为锚定 `115-2:Line_2` 的 `{allocated, LCN, shared}`**（`165 -> 170`）。此后左区所有核心再次读取 `Addr_Rem2` 均在 `115-1:Line_1` 直接命中（`250 Yes -> 290`）！
2. **阶段二（远端侧写 `LCN` 穿透至 `POC`）**：
   - 左区 `PU 110-1` 改写 `Addr_Rem2` 为 `D3` 时，`Cache 115-1` 更新本地 `Line_1`（`LCN`）并经 `Dedicated Connection 135` 发写命令同步更新右区 `115-2:Line_2`（`POC`）（`175 -> 180`），全程不经过右区 `Crossbar 112-2`（`Claim 1`），且左区 `Line_1` 继续保持有效 `LCN` 身份无需改状态！
3. **阶段三（归属侧写 `POC` 失效远端 `LCN` 收回独占权）**：
   - 右区 `PU 110-2` 经 `Crossbar 112-2` 改写自家归属地址 `Addr_Rem2` 为 `D4` 时，`Cache 115-2` 更新 `Line_2`（`POC`），并因 `Line_2` 处于 `shared` 态而经 `Dedicated Connection 135` 向左区发 `invalidate command`（`185 -> 190`）；在所选计数确认实施例中，左区作废并释放 `Line_1`（`LCN`）后回传 `ACK`，右区收齐 `ACK` 将 `Line_2` 切回 `POC - Not Shared` 独占态——此后右区持续写 `Addr_Rem2` 在 `135` 上零通信开销！
4. **阶段四（从阶段二结束时分叉的替代容量驱逐对照）**：
   - 假设不发生阶段三的归属侧写失效，而是**从阶段二结束时刻（`Line_2` 与 `Line_1` 仍保持 `shared` 共享态）分叉进入容量替换情景**：倘若右区 `115-2` 先因容量冲突驱逐 `Line_2`（`POC`），硬件走 `210 Yes -> 235` 静默释放数据槽位，不在 `135` 上发任何失效命令，左区 `Line_1`（`LCN`）丝毫不受影响继续服务 `PU 110-1`；反之若左区 `115-1` 先驱逐 `Line_1`（`LCN`），则按可选实施例趁 `135` 空闲发 `eviction command` 助右区 `Line_2` 提前恢复 `not shared` 独占态！

---

### 11.3 走查三（近期架构·横向）：跨 SM 的 DSMEM 远程读/写事务全链路追踪（基于 US 2023/0289189 A1）

接下来对照专利 **`FIG. 23A`** 与 **`FIG. 23B`** 的官方标准流程图（步骤 `6002 ~ 6028`），走查一个具体的跨 CPC 远程访问场景：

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
   - **源端两表查询与 `32:1` 选择**：用 `WarpId = 12` 查 64 项 `SmCgaSlot` 表（`5002`）定位本地 CGA 槽号 $\rightarrow$ 索引 8 项 `SM2SM Routing Table`（`5004`）取出 `gpc_local_cga_id = 5` $\rightarrow$ 用 `CgaCtaId = 7` 控制 `32:1` 选择器（`5006`）查出物理目标为 `CPC2` 内的 **`SM13`**（`{tpc_id, sm_id_in_tpc}`）。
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

### 11.4 走查四（近期架构·纵向）：TMA 可编程多播跨 CPC 分发全链路追踪（基于 US 12,020,035 B2）

接下来，我们走查一笔横跨“SM $\rightarrow$ 请求网 $\rightarrow$ LRC $\rightarrow$ L2 Slice $\rightarrow$ LRC $\rightarrow$ 奇偶多点投递响应网 $\rightarrow$ GXC 过滤 $\rightarrow$ 多播交换机复制 $\rightarrow$ 本地双条件屏障放行 + 远端合并 ACK 回传”的可编程多播之旅！

#### 场景设定（教学场景假设与物理分片建模）
同一 `GPC`（`CPC0: SM0~5`, `CPC1: SM6~11`, `CPC2: SM12~17`）以 **`MULTI_CAST` 模式** 启动了一个包含 8 个 CTA（`CTA 0..7` 一对一运行在 `SM0..SM7` 上，横跨 `CPC0` 和 `CPC1`，而 **`CPC2` 上没有任何属于该 CGA 的 CTA**）的 `GPC_CGA`（`CGA_ID = 3`，每个 CTA 已分配 `16 KiB = 16384 B` 本地共享内存并通过启动 `CGABAR`）。当前异步相位为 `ACK phase ID = 0`。
- **领头线程（Leader Thread）与指令参数**：运行在 **`SM0`**（`CPC0`, `CTA 0`）上的领头线程执行一条二维张量多播加载指令 `UTMALDG.2D.MULTICAST [URb], [URa], URc`，请求从全局内存加载一块总大小为 **`1024 B`** 的二维权重矩阵切片；
- **多播目标集合（Follower CTAs）**：`URc[31:16]` 的 16 比特 `Multicast CTA_ID mask` 置位了 `bit 0`、`bit 1` 和 `bit 6`（即 `mask = 0x0043`，未启用 `.IM2COL` 时可示例编码为 `URc = 0x00430000`），要求将这 `1024 B` 数据多播送达 3 个目标：
  1. `CPC0` 的 **`SM0`**（`CTA 0`，源 SM 自己也是接收者之一）；
  2. `CPC0` 的 **`SM1`**（`CTA 1`，同 CPC 内的远端同伴）；
  3. `CPC1` 的 **`SM6`**（`CTA 6`，跨 CPC 的远端同伴）；
  （注：`CPC2` 完全无关！假设最低比特对应 `CPC0`，则目标 CPC 掩码为 `cpc_id_bitmask = 0b011`。）
- **对称写入偏移与本地 `SYNCS` 屏障前提**：本例采用对称偏移配置，`{URb, URb+1}` 指定所有接收 CTA 均写入本地共享内存相对偏移 `DataOffset = 0x1000`（`0x1000 + 1024 <= 16384`，未越界），并关联本地相对偏移 `BarrierOffset = 0x0080` 处的 `SYNCS` 屏障。**显式同步前提假设**：3 个目标 CTA（`CTA 0, 1, 6`）均已完成必要的屏障 `ARRIVE` 操作，向各自本地 `0x0080` 处的 `SYNCS` 屏障写入了预期接收字节数 `1024 B`，消费者线程正在该屏障上等待。
- **逻辑传输尺寸与物理子事务分解建模**：注意区分**指令级逻辑传输大小（1024 B）**与**物理缓存/NoC 数据包粒度**！专利未规定任意二维 1024 B 张量块只落入单个 L2 Slice 或单个物理包（`col. 11 l. 51` 明确允许每次响应写入请求数据的对应分片 `portion thereof`，`col. 12 l. 9` 规定接收端对每个数据包计一次 ACK）。因此在下述走查中，我们假设 `TMAU` 将 `1024 B` 二维块分解为 **$P$ 个物理子请求/数据分片**（单包示意图等价于 $P=1$ 的极简特例，或追踪其中第 $i$ 个子请求分片）：在不考虑额外缓存级请求合并的理想化对比基线下，对每个公共子分片，传统 3 目标独立单播共涉及 $3P$ 份逻辑读取/响应负载，而可编程多播仅需 **$P$ 次公共分片获取与共享干道单包传输**，最终 3 个目标 SM 各自收齐 $P$ 个分片共 `1024 B`（三核合计写入本地 `SMEM` 共 `3072 B`）。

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
    Note over L2: L2 Slice 对该分片仅执行 1 次读取 (理想化基线下 P 个分片共 P 份公共获取，而非 3P 份独立单播负载)
    L2-->>LRC: 返回单播形式数据响应 L2resp (228, mem2xx_data_pd)
    Note over LRC: Mcast Rsp Generator (240) 匹配 222，重挂多目标标识与元数据 -> mem2xx_prog_multicast_data_pd (230)
    LRC->>MX: 单包注入 MXBAR 900 (Creditor 904 仅按需原子获取 CPC0 与 CPC1 信用，不扣 CPC2 信用)
    MX->>GXC: 经 2D Fabric 上总线 802 物理多点投递 (第一级分离点: 示例假设 cpc_id_bitmask=0b011)
    Note over GXC: GXC_CPC0 (bit0=1) 放行，GXC_CPC1 (bit1=1) 放行，GXC_CPC2 (bit2=0) 当场丢弃
    GXC->>ARB: 经 GNIC 分别进入 CPC0 与 CPC1 的 GPCARB-EG 多播交换机 (920)
    Note over ARB: 第二级分离点: Multicast Creditor (934) 优先获信用 -> Prefill (1:M FPLRU) 调度 -> 末端转为单播包
    par CPC0 内 1 拆 2 并行写入各自分片并逐包记账
        ARB->>SM0: 单播包 -> 查本地映射表写 SMEM -> 本地 SYNCS[Base+0x0080] 累加该分片字节数 (SM0 系源端免发外部 ACK)
        ARB->>SM1: 单播包 -> 查本地映射表写 SMEM -> 本地 SYNCS[Base+0x0080] 累加字节数，随后即递增欠 SM0 的逐包 ACK 计数
    and CPC1 内 1 拆 1 写入分片并逐包记账
        ARB->>SM6: 单播包 -> 查本地映射表写 SMEM -> 本地 SYNCS[Base+0x0080] 累加字节数，随后即递增欠 SM0 的逐包 ACK 计数
    end
    par 快路径：本地 SYNCS 数据消费同步 (与远端 ACK 合并回传彼此独立推进!)
        Note over SM0,SM6: 一旦各核 P 个分片累计写满 1024B 且预期字节 ARRIVE 已完成，三个本地 SYNCS 各自独立解除等待
    and 慢路径：远端接收核按包累计并在满足条件时后台回传合并 ACK
        SM1-->>GX: 按 {Src=SM0, Phase=0} 逐包累计欠发 ACK，满足计数足够大且总线空闲时发合并 ACK 236 (208->209->210)
        SM6-->>GX: 按 {Src=SM0, Phase=0} 逐包累计欠发 ACK，满足计数足够大且总线空闲时发合并 ACK 236 (208->209->210)
        GX-->>SM0: 远端合并 ACK 回到 SM0 -> 更新 Async Phase 0 未决计数 (供后续 MEMBAR.ASYNC 相位翻转与旧相位排空检查)
    end
```

把这趟旅程中的 **5 个关键节点** 串联起来看，可以清晰把握多播协议各层次的职责分工：
1. **源端 `SM0` 无元数据驻留发包**：`SM0` 耦合的 `TMAU`（`FIG. 11A` 中的 `112`）查本地路由表，把逻辑掩码 `CTA {0, 1, 6}`（`0x0043`）翻译成物理 `SM {0, 1, 6}`（本例同时假设推导得出目标 `cpc_id_bitmask = 0b011`），连同 `CGA_ID=3`、对称偏移、屏障偏移 `0x0080`、`Source SM = SM0`、`ACK phase ID = 0` 以及 `Swizzle/Z-fill` 参数随多播请求包 `224` 发出。`SM0` 本地仅在 `Async Phase 0` 总未决计数器中记录总请求量，无需在本地保留上述处理元数据。
2. **`LRC` 状态代理，每个公共分片在对应 L2 Slice 只读取一次**：对 $P$ 个子分片中的每一笔请求，对应 `L2 Slice` 前的 `LRC 212` 把多播元数据保存在 `Tracking Circuitry 222` 中，向 `L2Slice 220` 发出不含多播目标列表的 `lrcreq 226`；待 `L2Slice` 返回 `L2resp 228` 后，`LRC` 利用共有请求标识匹配取回元数据并重封装为单包多播响应 `230`。**在无额外缓存级请求合并的理想化对比基线下，3 目标独立单播所需的 $3P$ 份逻辑获取负载被缩减为 $P$ 份公共分片获取！**
3. **第一级分离点（`MXBAR 900` + 总线 `802` + `GXC_CPC`）**：在 `MXBAR` 多点投递交换机 `900` 内，`CREDITOR 904` 看到 `cpc_id_bitmask = 0b011`，**只针对包含目标 SM 的 `CPC0` 和 `CPC1` 两个方向原子获取信用（不消耗 `CPC2` 信用）**，待二者同时具备可用信用后放行上多点投递总线 `802`。数据包同时抵达 `GXC_CPC 0/1/2`：`GXC_CPC2` 检测到 `bit 2 == 0` 当场丢弃；`GXC_CPC0` 与 `GXC_CPC1` 则经 `GNIC` 转发进入各自簇内的 `GPCARB-EG`。**在跨越公共 `MXBAR` 路径时，每个分片始终只传输 1 份数据包！**
4. **第二级分离点（`GPCARB-EG 920` 末端转单播）**：
   - 在 `CPC0` 的 `GPCARB-EG` 交换机 `920` 内，`vc multicast creditor 934` 优先获取 `SM0` 和 `SM1` 两个目标的接收信用，在 `DISPATCHER 926` 的 `Prefill` 阶段优先排入调度帧（帧内空余槽位由其他单播包在 `Frontfill/Backfill` 阶段填补），穿过 `2D FABRIC 928` 后在末端冲突解决仲裁器处拆分为分别送往 `SM0` 和 `SM1` 的单播包；
   - 同理，在 `CPC1` 的 `GPCARB-EG` 交换机内获取 `SM6` 的信用后转化为送往 `SM6` 的单播包。
5. **三个独立的本地 `SYNCS` 解除等待 vs. 两个远端接收者的逐包累计后台 ACK（快慢两路并行推进）**：
   - **本地数据消费同步（三个接收核彼此独立）**：`SM0`、`SM1`、`SM6` 各自查本地 `{CGA-ID, CTA-ID} -> {SMEM Base}` 映射表定位基址，执行 `Swizzle` 转换并将各分片写入本地共享内存，同时累加 `Base + 0x0080` 处的本地 `SYNCS` 屏障字节计数。当 $P$ 个分片累计写满 **`1024 B`** **且** 本地设定预期 `1024 B` 的屏障 **`ARRIVE` 已完成** 时，三个 SM 上的本地 `SYNCS` 屏障各自独立清除放行，等待线程即可进入后续矩阵乘计算（受各 SM 本地 Warp 调度器调度），无需等待远端确认包往返！
   - **全局完成记账与 `MEMBAR.ASYNC`（两个远端核逐包累计并后台回传 ACK）**：`SM0` 自身是请求发起者，不向外部发 ACK（`col. 6 ll. 14-16`）；两个远端接收者 `SM1` 和 `SM6` 在每收到一个分片包并递增屏障计数后，即按 `{Source=SM0, Phase=0}` 递增欠发的逐包 ACK 计数（**无需等全部 `1024 B` 收齐才开始计 ACK**），并按实施例规则在计数值足够大 **且（AND）** 总线空闲时生成合并 ACK `236`，经 `REQ XBAR 208 -> GXBAR 209 -> RESP XBAR 210` 发回 `SM0` 以核销 `Async Phase 0` 未决计数（注：专利未披露源端总未决字节计数器如何具体折算本地自收部分与多个远端接收者的合并包计数，也未披露低流量下尾部 ACK 的强制排空细节）。当 `SM0` 稍后执行 `MEMBAR.ASYNC` 时，异步活跃相位翻转至 `Phase 1`，`MEMBAR.ASYNC` 等待旧相位 `Phase 0` 的所有未决确认归零后放行，确保此前多播操作全局完成！

---

### 11.5 走查五（最新一代多 Dielet 架构 2024–2026）：跨 `CXBAR` 防竞态顺序 `Bind`、跨 `HXBAR / C2C HBI` 远端访存触发 `Access Counter 118` 迁页与分作用域 `CLEAR` 全链路追踪（基于 US 12,645,596 B2）

在最后一场压轴走查中，我们进入第四阶段（2024–2026）的多 Dielet 统一逻辑 GPU（综合 `US12645596B2 FIGS. 5A, 6, 7, 8, 9` 与 `col. 5–12` 实施例），完整追踪额外的片间交叉开关 **`CXBAR 112`** 与外部访存通路 **`MXBAR 106 ↔ HXBAR 108`** 如何在两颗非对称 I/O 分工的裸片粒之间协同完成防竞态上下文绑定、跨片远端访存计数与精准清零！

#### 场景设定（教学场景假设与实施例边界说明）
假设封装器件 `GPU 100` 采用 **`FIG. 6` 双片同构选择性停用实施例**，包含通过 **`C2C HBI`** 互联的两颗结构相同的裸片粒（向软件呈现为单一逻辑处理器，并开启 `MIG` 多实例模式；主机侧标号对齐 `FIGS. 5A, 9`）：
- **上方主裸片粒 `Pri-Dielet 100(0)`（简称 `D0`）**：激活外部 `NVLink` 高速枢纽 **`HSHUBNVL 120`**（停用 C2C 侧），内含 `D0-FECS 116(0)`、`D0-MMU 110(0)`（含 `PDB cache`）、`D0-FBHUB 114(0)`、片间 **`CXBAR 112(0)`**、计算簇 `GPC 104(0)`（含 `SM0`）、**`MXBAR 106(0)`**、**`HXBAR 108(0)`** 与 `Access Counter 118(0)`；
- **下方次裸片粒 `Sec-Dielet 100(1)`（简称 `D1`）**：激活通过 `C2C`（`GPU-CPU interconnect`）连接主机 **`CPU/SOC 14`**（运行 **`UVM Driver`**，耦合系统内存 **`SYSMEM 12`**）的高速枢纽 **`HSHUBC2C 122`**（停用 NVLink 侧），内含 `D1-FECS 116(1)`、`D1-MMU 110(1)`、`D1-FBHUB 114(1)`、片间 **`CXBAR 112(1)`**、**`MXBAR 106(1)`**、**`HXBAR 108(1)`** 与 **`Access Counter 118(1)`**（可编程阈值假设设为 `Threshold = 256`）；
- **执行任务与四项教学边界说明**：
  1. **相对与绝对 `VEID` 设定**：假设在主片 `D0` 的某个 MIG 实例中发起一次页表上下文绑定，原始本地绑定请求携带 `MIG` 相对引擎号 **`relative_engine_id = 2`**、实例块指针 **`IBP = 0x7F00`** 与窗口 **`aperture = SYSMEM`**，教学假设 `MMU` 将其对应至绝对虚拟引擎号 **`absolute_engine_id (VEID) = 10`**（注：相对与绝对 `VEID` 的底层映射算法原文未披露；访存同时携带未展开缩写的 `GFID = 1`）。
  2. **防竞态顺序采用 `col. 9 l. 29` & `col. 10 l. 59 – col. 11 l. 10` 严格因果序列**：非发起侧远端 `D1` 的 `Access Counter 118(1)` **先**完成绑定更新并返回跨片确认，主片 `D0-MMU` **随后**才向本地 `D0-FBHUB 114(0)` 发送本地绑定确认以更新 `D0` 的 `Access Counter 118(0)`（图中 `TLB` 绑定等待则对应 `FIG. 8` 左列的 `Wait Local & Rem die bind TLB ack`）。
  3. **“第 256 次访问”的硬件计数口径**：随后 `D0` 上的 `SM0` 连续访问当前驻留在主机 `SYSMEM 12` 中的远端虚拟页 `GVA_Page`（对应物理页 `PA_HostPage`）；由于普通 SM 访存可能被片上缓存命中过滤或合并，此处“达到 `Threshold = 256`”特指**实际穿过 `C2C HBI` 抵达 `D1` 出片枢纽 `HSHUBC2C 122` 并被 `Access Counter 118(1)` 计数的第 256 次符合条件的外部远端访问**。
  4. **启发式迁页与清零作用域对照**：假设 `UVM Driver` 收到携带 `{relative_engine_id=2, IBP=0x7F00, aperture=SYSMEM, GVA_Page, notify_tag[dielet_id=1]}` 的通知后，根据性能启发式策略判定将该页从 `SYSMEM 12` 迁移至本地 `VIDMEM 16` 有收益并完成一致性与页表更新；最后在阶段三中明确对比 **`Trigger Register` 整片清零** 与 **`HOST method` 单标签定向清零** 的作用域差异。

#### 逐跳硬件走查（严格对应 `US12645596B2 FIGS. 6, 7, 8 [左列], 9` 及 `col. 9–12`）

```mermaid
sequenceDiagram
    participant FECS0 as "D0: FECS 116(0) & GPC 104(0) SM0"
    participant MMU0 as "D0: MMU 110(0) & FBHUB 114(0) & AC 118(0)"
    participant CX as "跨 C2C HBI 片间网: CXBAR 112(0)<->112(1)"
    participant MMU1 as "D1: MMU 110(1) & FBHUB 114(1)"
    participant HX as "外部访存通路: D0 MXBAR 106(0)->HXBAR 108(0)==>D1"
    participant C2C1 as "D1: HSHUBC2C 122 & Access Counter 118(1)"
    participant UVM as "主机 CPU/SOC 14: UVM Driver & SYSMEM 12"

    Note over FECS0,C2C1: 阶段一：跨 CXBAR 112 防竞态绑定 (FIG. 8 左列 + col. 10-11：远端 D1 AC 先更新，本地 D0 FBHUB/AC 后确认!)
    FECS0->>MMU0: Client-Bind-Req: D0-FECS 向 D0-MMU 发起绑定 (rel_id=2, IBP=0x7F00, aperture=SYSMEM)
    Note over MMU0: FIG. 8 左列：D0-MMU 执行 Fetch PDB -> Assign PDBID (并进入 Wait Local & Rem die bind TLB ack)
    MMU0->>CX: 经 CXBAR 112 / C2C HBI 向次片转发 D0-Bind-Req
    CX->>MMU1: 送达 D1-MMU 110(1) (执行 Update PDB cache / Bind TLB)
    Note over MMU1: 复用 mmuhubtlb2hub 发 7 字段包 {subid:未使用, abs_id:10, resp:ACK, rel_id:2, IBP:0x7F00, aperture:SYSMEM, flag:remote_bind_info}
    MMU1->>C2C1: Bind ACTR Bind Ack: D1-FBHUB 114(1) 将绑定信息写入远端 AC 118(1) 内部 RAM / LUT[10]
    MMU1-->>CX: 确认远端 AC 118(1) 已收妥更新 (防竞态!) 后，D1-MMU 发回跨片 D1-Bind-Ack
    CX-->>MMU0: 送达 D1-Bind-Ack 至 D0-MMU 110(0)
    Note over MMU0: D0-MMU 随后发 7 字段本地确认包 (flag:local_bind_ack) 至 D0-FBHUB 114(0) -> 更新本地 AC 118(0) LUT[10]
    MMU0-->>FECS0: 返回最终 Bind-Ack，D0-FECS 配置完成发出 done 信号，调度器允许启动 D0-SM0 任务!

    Note over FECS0,UVM: 阶段二：D0-SM0 跨片借道 D1 HSHUBC2C 远端访存与 PA 索引计数器累加 (FIGS. 6, 7)
    FECS0->>HX: D0-SM0 访问远端页 GVA_Page/PA_HostPage (携绝对 VEID=10, GFID=1) -> 经 MXBAR 106(0) -> HXBAR 108(0)
    HX->>C2C1: 跨 C2C HBI (教学建模经 HXBAR 108(1)) 路由至次片激活的 HSHUBC2C 122 出片
    C2C1->>UVM: 经 C2C 端口读取主机 SYSMEM 12 中的 PA_HostPage 并返回数据给 D0-SM0
    Note over C2C1: HSHUBC2C 122 片内链路将 {GVA_Page, PA_HostPage, VEID=10, GFID=1} 写入 D1 AC 118(1)
    Note over C2C1: AC 118(1) 用绝对 VEID=10 查已就绪的 LUT[10] 关联绑定信息，并用 PA_HostPage 索引计数器组执行 INC
    C2C1-->>UVM: 第 256 次到达 HSHUBC2C 的有效远端访问达 Threshold=256! 写 D1 通知缓冲并中断 UVM Driver (上报 rel_id=2, IBP=0x7F00, aperture=SYSMEM, notify_tag[dielet_id=1])

    Note over MMU0,UVM: 阶段三：UVM 启发式迁页与两类清零接口的作用域对比 (FIGS. 6, 9, col. 11-12)
    Note over UVM: UVM Driver 依据启发式策略判定迁移有益，将热页从 SYSMEM 12 迁入本地 VIDMEM 16 并更新页表与一致性
    alt 对照方式 A (整片级粗粒度清零)：直写次片 Trigger Register (FIG. 9)
        UVM->>C2C1: 向 D1 的 Trigger Register 写 CLR -> 清除 D1 AC 118(1) 的全部 trackers/counters (会同时抹掉 D1 其他页面统计!)
    else 本场景优选方式 B (单标签精准清零)：下发定向 HOST method 跨片转发 (Targeted Remote Clear)
        UVM->>MMU0: 向接收片 (如 D0-FBHUB 114(0)) 下发携带 notify_tag (dielet_id=1) 的定向 HOST CLEAR 方法
        MMU0->>CX: 从 tag 查出目标 dielet_id=1 -> 经片间互连 (CXBAR 112 / C2C HBI CLEAR 通道) 转发至 D1
        CX->>MMU1: D1-FBHUB 114(1) 转发至 AC 118(1) -> 仅精准清除该 notify_tag 对应的单个计数器 (保留 D1 与 D0 其余热页计数!)
    end
```

把这三幕跨片协同串联起来，可以精准把握 `US12645596B2` 多 Dielet 互连与页迁移机制的三大核心设计：
1. **严格因果序的跨片防竞态绑定（阶段一）**：虽然绑定请求在主片 `D0` 上发起，但 `D0-MMU 110(0)` 先经片间互连让非发起侧 `D1` 通过 7 字段重格式化报文（`flag = remote_bind_info`）更新妥远端 `Access Counter 118(1)` 的内部 RAM / `LUT[10]` 并收回 `D1-Bind-Ack`，**然后**才用 `flag = local_bind_ack` 更新主片自己的 `D0-FBHUB 114(0)` / `Access Counter 118(0)` 并经 `FECS` `"done"` 放行任务调度——确保 `D0-SM0` 启动后发往 `D1` 出片端口的跨片访存绝不会遇到未绑定的空窗期！
2. **外部 I/O 端口跨片透明借道与 `MIG` 感知独立计数（阶段二）**：运行在 `D0-SM0` 上的应用无需感知 `C2C` 主机端口物理上位于 `D1`——访存请求沿 `GPC 104(0) -> MXBAR 106(0) -> HXBAR 108(0)` 跨 `C2C HBI` 由 `D1` 的 `HSHUBC2C 122` 出片访问 `SYSMEM 12`；守在 `D1` I/O 出口的 `Access Counter 118(1)` 以 `PA_HostPage` 索引计数器累加，以绝对 `VEID = 10` 查 `LUT`，并在达阈值通知中自动转换上报软件所需的 **`MIG` 相对 `VEID`（`rel_id = 2`）、`IBP`、`aperture`** 及编码了 `dielet_id = 1` 的 `notify_tag`。
3. **整片寄存器清零 vs. 单标签定向跨片 `HOST CLEAR` 的清晰分工（阶段三）**：当 `UVM Driver` 按启发式策略将热页迁入 `VIDMEM 16` 后，若只需重置该迁移页的追踪器而不破坏 `D1` 上其他正在积累的热页统计，则选用携带 `notify_tag (dielet_id=1)` 的定向 `HOST method`（即使命令下发到 `D0`，硬件也能依据 `tag` 内的 `dielet_id=1` 经 `CXBAR / C2C HBI` 精准转发给 `D1` 清除该单一项）；而 `FIG. 9` 的 `Trigger Register` 则用于需要一键清空整颗目标 Dielet 全部计数器的粗粒度重置场景！

---

## 第 12 章：七篇专利全景对比表与全部关键附图索引

### 12.1 跨越四代十七年（2009–2010 → 2018–2021 → 2022–2024 → 2024–2026）的七篇英伟达 GPU NoC 专利全景架构对比表

下表将本文深度解析的七份核心专利按四阶段时间演进脉络并列对比，帮助读者一眼把握英伟达 GPU 片上与片间网络 17 年间的完整架构脉络与设计边界：

| 对比维度 | 专利一（早期）：<br>`US 9,098,383 B1`<br>（合并/统一交叉开关） | 专利二（早期）：<br>`US 8,539,130 B2`<br>（多虚拟通道流控） | 专利三（中生代·上）：<br>`US 10,430,915 B2`<br>（双枢纽/跨卡压缩与计数） | 专利四（中生代·下）：<br>`US 10,915,445 B2`<br>（双开关与伙伴 L2 直连） | 专利五（近期·上）：<br>`US 2023/0289189 A1`<br>（分布式共享内存 DSMEM） | 专利六（近期·下）：<br>`US 12,020,035 B2`<br>（可编程数据多播 Multicast） | 专利七（最新多 Dielet）：<br>`US 12,645,596 B2`<br>（三类 XBAR 与跨片迁页） |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1. 申请与授权时间** | 临时 `2009-09-23` / 正式 `2010-06-02` / 授权 `2015-08-04` | 临时 `2009-09-24` / 正式 `2010-08-31` / 授权 `2013-09-17` | CIP 母案 `2017-12-28` / 正式 `2018-01-24` / 授权 `2019-10-01` | 正式 `2018-09-18` / 公开 `2020-03-19` / 授权 `2021-02-09` | 正式 `2022-03-10` / 公开 `2023-09-14` | 正式 `2022-03-10` / 授权 `2024-06-25` | 正式 `2024-03-17` / 公开 `2025-09-18` / 授权 `2026-06-02` |
| **2. 所处阶段与核心痛点** | 第一阶段：各模块（纹理/ROP）独立峰值专用通道闲置浪费大、布线面积膨胀。 | 第一阶段：异构流量共走串行开关引发队头阻塞、PCIe `113` 特定阻塞死锁与等时延迟恶化。 | 第二阶段：传统 PCIe 带宽受限且通常不同时支持对等窗口与对等原子组合，跨卡传未压缩数据带宽占用高且需硬件识别预加载/候选热页。 | 第二阶段：核心与 HBM2 扩张下，单分片归属 L2 致单体开关拥塞锁死核心规模且束缚缓存物理版图。 | 第三阶段：`128+ SM` + Tensor Core 下跨 SM 归约与每 `64~256` 周期同步被迫绕道高延迟 `L2`。 | 第三阶段：强扩展小 Tile（$64\times 64$）下多 SM 独立单播重复读 L2，带宽需求暴涨至 `267%`。 | 第四阶段：面向超越摩尔定律扩展的多 Dielet MCM 需呈现为单一逻辑 GPU、共享非对称高速 I/O 并消除跨片计数绑定竞态。 |
| **3. 核心片上/片间网络舞台** | 单体全局 **`Unified Crossbar 404`**（多切片 `602`）+ 接口 `402 / 406`。 | 单体全局 **`Unified Crossbar 404`** + `NI 402` + **`Peripheral IF 405`** + `NI 406`。 | **`Hub Client 162 ↔ FBHUB 163 (PCIe) ↔ HSHUB 142 (NVLink) ↔ 至少一张 XBAR 165`** + 分区内 **`L2 Xbar 365`**。 | 双分区 **`Crossbar 112-1 / 112-2`** + 伙伴 L2 点对点 **`Dedicated Connection 135`** + `HSHUB/FBHUB`。 | **单个 `GPC` 内部横向 `GXBAR`**（双 $6\times 6$ 平面 `GX0/GX1`，不占 `MXBAR` 主干）。 | **纵向 `REQ XBAR` $\to$ `LRC` $\to$ `RESP MXBAR`（奇偶 Multidrop）$\to$ `GXC_CPC` $\to$ `GPCARB-EG`**。 | **外部访存功能面 `MXBAR 106 ↔ HXBAR 108 ↔ HSHUBNVL 120 / HSHUBC2C 122`** + **额外片间 `CXBAR 112`**（跨 `C2C HBI`；`FIG. 6A` 底部绘有 `CTC-X`）。 |
| **4. 通信模式与数据流向** | 客户端读写（`GPC 208 ↔ Partition 215`；权利要求允许关联一或多目的端，未披露 CTA 多播/LRC）。 | 异构源至目的按 5 类 VC 隔离传输（`GPC 208 / Peripheral 403 ↔ Partition 215`）。 | 跨卡显存压缩格式直传（目的 `HSHUB` 在线解压 `144`）+ `Peer Aperture` 本地缓存/可选回写合并 + 对等原子。 | 区内局部交叉开关访存 + 跨区伙伴 L2 经 `135` 直接拉取/写穿透/失效同步（绕开对侧 `112` 与 `HSHUB`）。 | **横向对等直访（1-to-1）**：同 `GPC_CGA` 源 SM $\leftrightarrow$ 目标 SM 本地 SRAM。 | **纵向可编程一对多分发（1-to-$K$）**：Leader 发请求 $\to$ 单次读 L2 $\to$ 两级分离点入多核 `DSMEM`。 | **全封装跨片高速 I/O 访问**（任一 Dielet 引擎经 `MXBAR->HXBAR` 与 `C2C HBI` 访问任一 Dielet 的 `NVL/C2C`）+ 跨 `CXBAR` `MMU/FBHUB` 协同。 |
| **5. 存储层级作用域与寻址** | `SPM 310` `Shared Memory 306` 单 CTA 私有；共享 `L2 350`；含 `Unified Address Mapping 352`。 | 同左（`Shared Memory 306` 单 CTA 私有，共享 `L2 350`）。 | 本地 `L2 167` 支持缓存远端卡 **`Peer Aperture`** 并可选做 Write-back 合并；`Circular Buffer 174` 排队通知送往 `DRAM 168` 及/或驱动。 | `SM 440` `128KB Shared/L1` 仍单核私有；**L2 打破单分片锁定**，伙伴 L2 建 `LCN` 缓存远端显存或 `Aperture`。 | 跨 SM 可直访 **`DSMEM`**（`4GiB SWin64`；源端两表+`32:1 Mux`，目的端 `ShMemBase CAM`）。 | 写入同 `GPC_CGA` 多目标 `DSMEM`（支持跨 CTA 对称 `DataOffset` 与 `BarrierOffset`）。 | 多 Dielet（2/4 片）共享 `VIDMEM 16` 并向软件呈现为**单一统一处理器**；支持 `SYSMEM 12` 与跨卡 `peermem (16')` 页迁移。 |
| **6. 报文通道与元数据组织** | 虚线窄 `Command Path (408/412)` + 实线宽 `Data Path (410/414)` 双宽分离。 | 请求与数据包按选定 VC 穿越切片并在按 VC 划分的缓冲资源中排队。 | 跨卡链路直传压缩格式数据；`FBHUB/HSHUB` 访存提取 `{VA/PA, Pass ID, Context/Sub-Context}` 配合任意位宽（如 64b）掩码计数。 | `Cache Interface 130` 双接区内 `112` 与跨区 `135`；可选实施例中压缩元数据留守 `POC`，解压为未压缩数据后再经 `135` 传 `LCN`。 | 短写/短归约/短原子单包内联负载；长写/长原子/长归约采用首包命令 + 多包数据分离。 | 请求携 **随包元数据**；`LRC` 剥离为普通 L2 读，返回重挂 `mem2xx_prog_multicast_data_pd`。 | `HSHUB` 向 `AC 118` 传 `{VA, PA, VEID, GFID}`（`PA` 索引计数器）；可复用 `mmuhubtlb2hub` 发 7 字段重格式化绑定包（`subid, abs/rel id, resp, IBP, aperture, remote/local flag`）；通知上报相对 `VEID/IBP/aperture` 及编码 `dielet_id` 的 `notify_tag`。 |
| **7. 关键协议解耦或协同硬件** | **写配对逻辑（`512 / 612`）**：双向检查可用性并在预设周期窗口配对发送，未就绪可按 `714` 重选。 | 接口仲裁 `504`（二维分类选 VC）+ 开关仲裁 `510` + 可选底层共享存储缓冲。 | 目的 `HSHUB` 内嵌 **`Decompress 144`**（内部互连 `154` 可配未图示压缩/解压块）；配对计数器 **`170`（`171 / 172`）**。 | **`Cache State 125` + `Cache Interface 130`**（维护 `POC/LCN` 四态及可选 $n$ 路组相联共享追踪缓冲）。 | **`uTLB`** 在 SM2SM 路径复用做地址哈希防驻留拥塞；**`GPCARB-IG`** 作 L2/SM2SM 分叉点。 | **`LRC 212`** 卸载多播元数据；**两级分离点**（总线 `802` + `GPCARB-EG 920`）延迟按需复制。 | **`HXBAR 108`** 衔接高速枢纽；**`CXBAR 112`** 承载 `BIND/CLEAR` 等片间消息；**`Access Counter 118`** 内置绝对 `VEID->IBP LUT`；`MMU` 含 `PDB cache`（`FIG. 8` 展示 `D0-MMU` `Fetch PDB / Assign PDBID`）。 |
| **8. 流控、一致性与防竞态/防死锁** | 提及可用 VC 隔离流量；切片支持非阻塞优先或保证速率缓冲。 | **5 类流量分类 VC**：`Peripheral NB VC` 消除 CPU 写被停顿读阻塞的特定死锁依赖，`Isochronous VC` 保固定延迟。 | `171` 遇新 Pass 可复位识预加载页，`172` 新 Pass 不复位识迁移候选热页；`Control 173` 按如 `LRU` 替换。 | 写 `LCN` 穿透写 `POC` 保有效，写共享 `POC` 发失效（可选按 `count` 收 `ACK`）；**驱逐 `POC` 零 `135` 报文**，驱逐 `LCN` 可选趁空闲通知。 | 主动请求走 `VC_REQ (Blocking)`，读返回与写确认走 `VC_RESP (Non-Blocking)`，消除请求-响应协议死锁。 | **全有或全无多目标原子信用** + 多播优先信用器 `934` + `Prefill` / `Frontfill/Backfill` + 破饥饿机制。 | **防竞态 `Bind/Ack` 顺序**：强制非发起侧远端 `AC LUT` 先收妥绑定更新并返回确认，发起侧本地 `FBHUB/AC LUT` 后确认并放行上下文配置。 |
| **9. 软硬件协同、虚拟化与容错** | 硬件按优先级、写配对与就绪度透明调度。 | 硬件自动选 VC，亦支持应用程序显式指定或动态修改 VC。 | 驱动依通知在下一帧对应 Pass 前插入信号量同步异步 `Copy 187`，并可按 `FIG. 8` 实验对比拷贝收益。 | 可编程限制 `POC/LCN` 最大行数，按 `Memory Aperture` 开关 `LCN`；含 `Cooperative Groups` 与 UVM 页迁移。 | **`CGA` 层级**、`CWD` 两遍投机启动、`CGABAR` 双栏杆、双相位 `MEMBAR`、`GX0/GX1` 半带宽降级与 `DSMEM flush`。 | **`UTMALDG...MULTICAST`**、本地双条件 `SYNCS` 屏障快路径与后台合并 ACK + `MEMBAR.ASYNC`。 | 双片可同构并停用部分 `HSHUB`，`FIG. 6A` 四片为上二主同型/下二次同型（上下不同型，`D2` 标 `floorswept`）；`MIG` 支持；写 `Trigger Register` 清整片计数器 vs. 三模式 `HOST CLEAR`（含按 `tag` 定向清零）。 |

---

### 12.2 近期两份姊妹篇关联专利（DSMEM vs. Multicast）微观机制深度对比表

对于 2022 年同日提交的两份第三阶段姊妹篇专利，下表进一步保留了它们在 **12 个微观设计维度** 上的精确异同与底层咬合关系：

| 对比维度 | 近期专利五：`US 2023/0289189 A1`<br>（分布式共享内存 DSMEM） | 近期专利六：`US 12,020,035 B2`<br>（可编程数据多播 Programmatic Multicast） | 两者的底层协同关系 |
| :--- | :--- | :--- | :--- |
| **1. 解决的首要痛点** | 跨 SM 线程块交换数据（如 Split-K 归约）与高频同步（每 64~256 周期）被迫绕道高延迟 `L2 Cache`。 | 强扩展下小 Tile（如 $64 \times 64$）导致多个 SM 从 `L2 Cache` 重复拉取同一份输入数据，推高 L2 与 XBAR 带宽需求（图示高达 `267%`）。 | 一个消除“横向绕道 L2 的跨核通信流量”，一个消除“纵向重复读 L2 的冗余取数流量”。 |
| **2. 数据流动方向** | **横向（Peer-to-Peer, 1 对 1）**：同一 `GPC` 内源 SM $\leftrightarrow$ 目标 SM。 | **纵向分发（1 对多，$1 \to K$）**：源 SM 发请求（源 SM 不必是接收者）$\to$ `L2 Slice` $\to$ 同一 `GPC` 内多个目标 SM 的 `DSMEM`。 | 多播写入的目标存储空间正是各 CTA 的 `DSMEM`；多播的远端 ACK 回传亦经由互连交叉开关 `GXBAR 209` 不碰 L2。 |
| **3. 共同执行模型基石** | `CGA`（特别是 `GPC_CGA`），由 `CWD` 两遍投机启动保证所有 CTA 并发驻留同一 GPC 的一个或多个 SM（支持 `LOAD_BALANCING` 与 `MULTI_CAST` 模式）。 | 建立在 `GPC_CGA` 之上，配合 `MULTI_CAST` 调度模式（同一 CGA 在每个 SM 至多放 1 个 CTA）使各接收 CTA 分散于不同 SM。 | 共享 `CWD / GPM / MPC` 调度与生命周期管理链及 `gpc_local_cga_id` 命名空间。 |
| **4. 支持的操作与指令** | 跨 SM **读（`LD`/`LDS`）、写（`ST`/`STS`）、原子操作（`ATOM`）、单向归约（`Reduction`）**（共 9 类网络操作、10 种报文结构）及 `TMA`/`SYNCS` 访问。 | 基于 TMA 的多播加载 **`UTMALDG.dim{.IM2COL}{.MULTICAST}`**（`URc` 16-bit 掩码实施例中支持 `[0:15]` 前 16 个 CTA），可扩展至 `LDGSTS`。 | 多播本质上是“公共分片单次 L2 读取 + 公共路径单包传输 + 分离点复制写入多目标 `DSMEM` + 本地字节屏障记账”。 |
| **5. 核心片上网络舞台** | **`GXBAR`**（仅限单个 `GPC` 内部，实施例中由双 $6 \times 6$ 开关 `GX0`/`GX1` 构成逻辑 $12 \times 12$ 连通网，不占用 `MXBAR`）。 | **`REQ XBAR` $\to$ `LRC` $\to$ `RESP MXBAR`（奇偶多点投递子网 + 总线 `802`）$\to$ `GXC_CPC` $\to$ `GPCARB-EG` 多播交换机**。 | 在 CPC 内可共享 `SM -> TPCARB -> uTLB -> GPCARB-IG` 入口前端；理想条件下公共路径每份数据有效复用倍数最高达 $K$。 |
| **6. 寻址与路由机制** | `4 GiB SWin64` 分段窗口（`16 MiB`/槽位，容量对应零基 `CTAID 0..255`）；源端查 `SmCgaSlot(64)` + `SM2SM Routing Table(8)` + `32:1 Mux`，`uTLB` 做地址哈希；目的端查 `ShMemBase CAM(8)`。 | 指令提供张量描述符 `URa`、可选对称的 `DataOffset`/`BarrierOffset`（`{URb,URb+1}`）及 16-bit `CTA_ID mask`（`URc`）；示例元数据随包同行；目的端查 `{CGA-ID, CTA-ID} -> SMEM Base` 映射表。 | 目的端写入在功能上可复用同一套 `{CGA_ID, CTA_ID} -> SMEM Base` 映射机制（每 SM 每 CGA 单 CTA 时亦可仅凭 `CGA ID` 识别）。 |
| **7. 关键协议解耦硬件** | **`GPCMMU uTLB`** 在 SM2SM 通路上复用为地址哈希器（分散路径以缓解驻留拥塞 Camping）；**`GPCARB-IG`** 作为 L2 与 SM2SM 流量分叉点。 | **`LRC`（L2 Request Coalescer）** 保存多播元数据，向 `L2 Slice` 发送可不含多目标列表的读请求，使 L2 按与普通单播相同或相似方式处理。 | 均体现了“在网络接口/中间层消化路由与多播状态，降低核心 SRAM/L2 存储阵列耦合复杂度”的设计思想。 |
| **8. 虚拟通道与信用流控** | `VC_REQ (Blocking)` 走请求，`VC_RESP (Non-Blocking)` 走读返回与写 ACK（发送前仍过 `VC1 Credit check`），配合目标端 `RD Credit check` 避免请求堵死响应的协议死锁。 | `MXBAR 900` 与 `GPCARB 920` 采用 **全有或全无（All-or-Nothing）多目标原子信用获取**；`GPCARB 920` 设优先的 `vc multicast creditor`、`Prefill (1:M FPLRU)` + `Frontfill/Backfill (N:M NSLIP/WFA)` 及破饥饿机制。 | 精细的信用流控与补空调度旨在兼顾多播吞吐、交换矩阵资源利用率与单播/多播公平性。 |
| **9. 事务分类与源端计数器** | 属 **`sync`（同步类型）** 事务；源 SM 在实施例中仅维护按相位划分的合并总未决事务计数器（无需按目标 SM 拆分）。 | 属 **`async`（异步类型）** 事务；源 SM 仅维护合并总未决字节/请求计数器，与 `sync` 共同构成 **`{sync, async} × {Phase 0, Phase 1}` 共 4 个标量计数器**。 | 两类事务在源端统一纳入同一套“2 类型 × 2 相位”四标量计数器框架跟踪。 |
| **10. 接收端 ACK 合并条件与按相位记账** | 目标 SM 按源 SM 累计欠发的写 ACK（`WR ACK Coalesce`），需保留相位归属；触发条件为 **计数达到设定值“或（OR）”总线空闲**（`[0283]`）。 | 远端接收 SM 按源 SM 累计每个数据包的 ACK（源 SM 自收免发外部 ACK），通过 `ACK phase ID` 保留相位归属；实施例触发条件为 **计数足够大“且（AND）”总线空闲**（`col. 12 ll. 10-13`）。 | 均采用非对称记账与合并回传压缩返回网控制流量，但两份专利原文对合并发送的 OR / AND 触发条件表述有别。 |
| **11. 同步与内存序原语** | 启动/退出双门控硬件屏障 **`CGABAR.ARRIVE / WAIT`**；双相位翻转 **`MEMBAR`**（阻塞当前 CGA 后续新访存直至旧相位归零，同时避免冻结同 SM 其他无关 CGA）。 | 双层同步：① 接收端本地 **`SYNCS`** 屏障在“收齐期望字节 **且** 设定预期字节数的屏障 `ARRIVE` 全部完成”双条件满足时放行；② 发送端使用专用 **`MEMBAR.ASYNC`**（`MEMBAR.CTA/GPU` 不等待异步多播）。 | `CGABAR` 保障目标 CTA 的 `DSMEM` 已安全分配且未提前释放，是多播跨核安全写入的前提。 |
| **12. 异常处理与容错** | 目标端 CAM 未命中或越界时发回 `xx2shmem_ack_pd` 错误包，源 SM 归因至 `CGA` 级（PC 可能已不可得；若 CGA 已退出可忽略）；支持关停 `GX0/GX1` 半带宽降级与 TPC/CPC 屏蔽；退出必做 `DSMEM flush`。 | 目标端越界或目标 CTA 已退出时向源 SM 发回 **`NACK`**；上下文切换、CGA 退出与陷阱处理前借助 ACK/NACK 与 `MEMBAR.ASYNC` 确保无在途事务。 | 共同支撑了分布式片上网络在计算抢占（CILP）、异常恢复与部分硅片缺陷下的可靠性。 |

---

### 12.3 七篇专利全部关键附图完整索引与核对清单

为方便读者对照七份专利原稿进一步查阅，下表按时间演进顺序汇总了本文嵌入及核验的全部关键专利附图、经逐一视觉核实的相对文件路径、当前图片版式状态及原图细节核对看点：

#### （A）`US 9,098,383 B1`（Consolidated Crossbar That Supports a Multitude of Traffic Types）全部附图索引

| 专利图号（及卷页） | 相对图片文件路径 | 当前版式 | 核心微架构内容与原图核对看点 |
| :--- | :--- | :--- | :--- |
| **扉页代表图** | `images/US9098383B1/0_701_1624_385_580_0.jpg` | 正向 | 扉页缩略图（内容同 `FIG. 2`，展示含 `Crossbar Unit 210` 的 `Parallel Processing Subsystem 112`）。 |
| **FIG. 1** (`Sheet 1/9`) | `images/US9098383B1/2_238_168_1310_1900_0.jpg` | 正向 | `Computer System 100` 顶层结构（`CPU 102`、`Memory Bridge 105`、通信路径 `113`、`Parallel Processing Subsystem 112` 与 `Display Device 110`）。 |
| **FIG. 2** (`Sheet 2/9`) | `images/US9098383B1/3_239_241_1290_1865_0.jpg` | 正向 | `PPU 202(0)` 架构：展示 `Processing Cluster Array 230 (GPCs 208)`、`I/O Unit 205` 直连 `Crossbar Unit 210` 及 `Memory Interface 214 (Partition Units 215 -> DRAM 220)`。 |
| **FIG. 3A** (`Sheet 3/9`) | `images/US9098383B1/4_255_288_1290_1487_0.jpg` | 正向 | 早期 `GPC 208` 内部组成：`Pipeline Manager 305`、`SPM 310`、`Texture Unit 315`、`L1.5 Cache 335`、`PreROP 325`、`Work Distribution Crossbar 330` 与 `MMU 328`。 |
| **FIG. 3B** (`Sheet 4/9`) | `images/US9098383B1/5_368_141_1133_1605_0.jpg` | 正向 | 早期 `Partition Unit 215` 内部组成：共享可读可写 `L2 Cache 350`、`FB DRAM Interface 355` 与 `ROP 360`。 |
| **FIG. 3C** (`Sheet 5/9`) | `images/US9098383B1/6_277_158_1247_1885_0.jpg` | 正向 | 早期 `SPM 310` 内部组成：单 CTA 私有 `Shared Memory 306`、`L1 Cache 320`、`Unified Address Mapping Unit 352` 及 `Uniform L1 Cache`（同值/统一常量数据 L1 缓存；图面可见标号 `375`，提取文本 `col. 11 l. 7` 记为 `371`）。 |
| **FIG. 4** (`Sheet 6/9`) | `images/US9098383B1/7_262_150_1277_1801_0.jpg` | 正向 | **必看核心拓扑图**：`Unified Crossbar 404` 通过虚线窄命令通路（`408/412`）与实线宽数据通路（`410/414`）连接各 `GPC (NI 402)` 与 `Partition Unit (NI 406)`。 |
| **FIG. 5** (`Sheet 7/9`) | `images/US9098383B1/8_272_508_1265_1212_0.jpg` | 正向 | **必看接口微架构图**：`Graphics NI 402` 内 `MMU 328`、`Ingress Unit 502`（含 `Command Buffer 504` / `Data Buffer 506`）、`Command/Data Arbiter 508/510` 与 **`Write-Pairing Logic 512`**（注：图面可见 `504` 同时标于 `Command Buffer` 与 `Egress Unit`；右下虚线箭头朝下结合出口功能可推定为箭头方向绘制不一致）。 |
| **FIG. 6** (`Sheet 8/9`) | `images/US9098383B1/9_249_130_1272_1439_0.jpg` | 正向 | **必看切片微架构图**：`Crossbar Slice 602` 内按源划分的 `Crossbar Command Buffers 604(0)..(S-1)`、`Crossbar Data Buffers 606(0)..(S-1)` 以及并列排布的 `Arbiters 608/610` 与 `Write-Pairing Logic 612`。 |
| **FIG. 7** (`Sheet 9/9`) | `images/US9098383B1/10_255_208_1289_1738_0.jpg` | 正向 | 选包与写配对方法流程 `700`：`702 -> 704 -> 706 -> 708`（`No -> 716`；`Yes -> 710`：`Yes -> 712`，`No -> 714 -> (A) -> 708` 改选其他候选命令包）。 |

#### （B）`US 8,539,130 B2`（Virtual Channels for Effective Packet Transfer）全部附图索引

| 专利图号（及卷页） | 相对图片文件路径 | 当前版式 | 核心微架构内容与原图核对看点 |
| :--- | :--- | :--- | :--- |
| **扉页代表图** | `images/US8539130/0_650_1490_480_712_0.jpg` | 正向 | 扉页缩略图（内容同 `FIG. 2` 基准 `Parallel Processing Subsystem 112` 架构）。 |
| **FIG. 1** (`Sheet 1/8`) | `images/US8539130/1_286_265_1264_1776_0.jpg` | 正向 | 包含主机 `CPU 102`、PCIe `Communication Path 113`、`Parallel Processing Subsystem 112` 与 `Display Device 110` 的计算机系统图（揭示主机写与显示等时流来源）。 |
| **FIG. 2** (`Sheet 2/8`) | `images/US8539130/2_325_338_1154_1713_0.jpg` | 正向 | 与 `US9098383B1 FIG. 2` 完全同源的 `PPU 202(0)` 与 `Crossbar Unit 210` 顶层图。 |
| **FIGS. 3A, 3B, 3C** (`Sheets 3-5/8`) | `images/US8539130/3_300_624_1180_1121_0.jpg`<br>`images/US8539130/4_362_484_1046_1162_0.jpg`<br>`images/US8539130/5_297_292_1204_1700_0.jpg` | 正向 | 与 `US9098383B1 FIGS. 3A-3C` 完全同源的 `GPC 208`、`Partition Unit 215`（含 `L2 Cache 350`）与 `SPM 310` 内部框图。 |
| **FIG. 4** (`Sheet 6/8`) | `images/US8539130/6_286_416_1195_1526_0.jpg` | 正向 | **必看异构拓扑图**：在 `Unified Crossbar 404` 上正式纳入 **`Peripheral Units 403`**（CPU/显示/视频解码/DMA）与 **`Peripheral Interface 405`**。 |
| **FIG. 5** (`Sheet 7/8`) | `images/US8539130/7_306_442_1182_1180_0.jpg` | 正向 | **必看虚拟通道微架构图**：接口层 `Ingress 502`、`Arbitration Logic 504`、`Egress 506` 与交叉开关层 `Virtual Channel Buffer(s) 508(0)..(Z-1)`、`Arbitration Logic 510`（注：图面可见顶部印为 `Peripheral Interface 404`［结合 `FIG. 4` 应为 `405`］、第二个缓冲框重复印为 `508(0)`［推测应为 `508(1)`］，且图面未单独画出正文提及的 `NI 406`）。 |
| **FIG. 6** (`Sheet 8/8`) | `images/US8539130/8_395_421_963_1392_0.jpg` | 正向 | 虚拟通道二维选路流程 `600`（`602 -> 604 识别请求类型 -> 606 识别源客户端类型 -> 608 选择 VC -> 610 传输`；注：图面可见 `608` 与 `610` 间缺少连接箭头）。 |

#### （C）`US 10,430,915 B2`（Multi-GPU Frame Rendering）全部附图索引

| 专利图号（及卷页） | 相对图片文件路径 | 当前版式 | 核心微架构内容与原图核对看点 |
| :--- | :--- | :--- | :--- |
| **扉页代表图** | `images/US10430915/0_568_1541_645_644_0.jpg` | 正向 | 扉页缩略图（内容同 `FIG. 1A` 方法 `100`：监控跨处理器远端内存访问并生成超阈值通知流程）。 |
| **FIGS. 1A, 1B, 1C** (`Sheets 1-3/16`) | `images/US10430915/1_335_626_904_1044_0.jpg`<br>`images/US10430915/2_340_742_885_813_0.jpg`<br>`images/US10430915/3_338_834_892_710_0.jpg` | 正向 | 访问计数器超阈值通知流程 `100`（`102->104->106->108`）、远端页拷贝至本地内存流程 `110` 与驱动调度预测预拷贝命令流程 `120`。 |
| **FIG. 1D** (`Sheet 4/16`) | `images/US10430915/4_282_420_1230_1503_0.jpg` | 正向 | 多 GPU 屏幕空间棋盘格/分块协同渲染表面 `130`、`Clip Map 131` 与两颗 `GPU 139(0..1)` 内的 `Clipping Circuit 138`（应用负载背景图）。 |
| **FIG. 1E** (`Sheet 5/16`) | `images/US10430915/5_281_696_1220_1034_0.jpg` | 正向 | **必看跨卡压缩直传图**：源 `GPU 139(0)` 经 `XBAR 146(0) -> HSHUB 142(0) -> High-Speed Data Link 150` 直发压缩格式数据，目的 `GPU 139(1)` 在 **`HSHUB 142(1)` 内嵌 `Decompress 144`** 在线解压后入 `XBAR 146(1)`、经**内部互连 `154`**（正文说明其上可可选配置未图示的压缩器模块适配分区映射）送达 `Client 148(D)`（注：正文 `col. 9 l. 51` 曾将 `142(1)` 误拼为 `HSBUB`）。 |
| **FIG. 1F** (`Sheet 6/16`) | `images/US10430915/6_269_387_1250_1551_0.jpg` | 正向 | **必看双枢纽与计数总图**：`Hub Client(s) 162 <-> FBHUB 163 (PCIe 161) <-> HSHUB 142 (NVLink 150) <-> 至少一张 XBAR 165 <-> GPC(s) 166 / L2 Caches 167`，右侧双枢纽流量可见 **`Access Counter Subsystem 170`（`171(0..C) / 172(0..C)`）**，底部画于 `GPU 139` 框内的 `Circular Buffer 174`（含 `175(0..D)` 与 `Control 176`）上方连 `L2 Caches 167`、左侧连框外 `DRAMs 168`。 |
| **FIG. 1G** (`Sheet 7/16`) | `images/US10430915/7_244_620_1287_999_0.jpg` | 正向 | **必看异步预拷贝时序图**：`Frame 182(0) Pass 184(0)` 触发 `Notification 186`，驱动在 `Frame 182(1) Pass 184(1)` 之前调度带信号量同步的异步 `Copy Operation 187`。 |
| **FIGS. 2, 3A** (`Sheets 8-9/16`) | `images/US10430915/8_290_386_1211_1572_0.jpg`<br>`images/US10430915/9_284_411_1233_1458_0.jpg` | 正向 | 通用基准 `PPU 200`（含 `Host Interface 210` 虚线连 `Hub 235`、`XBar 270`、`Partition Unit 280`）与 `GPC 250`（含 `TPC 320`、`MPC 330`、`SM 340`）。 |
| **FIG. 3B** (`Sheet 10/16`) | `images/US10430915/10_285_403_1222_1447_0.jpg` | 正向 | **必看内存分区内局部开关图**：展示 `Memory Partition 280` 内 `ROP 350`（`ROP Manager 355`、`CROP 352`、`ZROP 354`）经 **`L2 Xbar 365`** 访问 `L2 360` $\leftrightarrow$ `Memory Interface 370` 的路径（正文 `col. 17 ll. 30-31` 同时说明 `L2 360` 耦合至 `XBar 270` 与 `Memory Interface 370`）。 |
| **FIGS. 4, 5, 6** (`Sheets 11-13/16`) | `images/US10430915/11_448_489_880_1286_0.jpg`<br>`images/US10430915/12_327_260_796_1731_0.jpg`<br>`images/US10430915/13_503_285_814_1770_0.jpg` | 正向 | 基准 `SM 340`（192 Cores + `64KB` Shared/L1）、计算机系统 `500` 与图形渲染流水线 `600`。 |
| **FIGS. 7A, 7B, 7C** (`Sheets 14-15/16`) | `images/US10430915/14_588_282_670_737_0.jpg`<br>`images/US10430915/14_351_1272_1092_788_0.jpg`<br>`images/US10430915/15_375_928_937_669_0.jpg` | 正向 | **必看多卡混合互连拓扑**：2-GPU `700`（`FIG. 7A`）、4-GPU 双对等高速域 `702`（`FIG. 7B`: `150(0)` & `150(1)` + `PCIE 710`）与 4-GPU 统一高速互连域 `704`（`FIG. 7C`: `High-Speed Link 150` + `PCIE 710`；正文 `col. 25 l. 11` 记作 `150(0)`，且正文说明 `PCIE 710` 可耦合未图示的 `CPU`）。 |
| **FIG. 8** (`Sheet 16/16`) | `images/US10430915/16_325_476_1131_1255_0.jpg` | 正向 | 驱动程序动态实验评估页面迁移/拷贝性能收益的控制流程 `800`。 |

#### （D）`US 10,915,445 B2`（Coherent Caching of Data for High Bandwidth Scaling）全部附图索引

| 专利图号（及卷页） | 相对图片文件路径 | 当前版式 | 核心微架构内容与原图核对看点 |
| :--- | :--- | :--- | :--- |
| **扉页代表图** | `images/US10915445/0_462_1670_852_546_0.jpg` | 正向 | 扉页左右并列双拼图：左侧为 `FIG. 1A` 双处理器分区子系统 `100`，右侧为 `FIG. 1B` 经 `Dedicated Connection 135` 直连的伙伴缓存对 `115-1 / 115-2`。 |
| **FIG. 1A** (`Sheet 1/11`) | `images/US10915445/2_209_347_1358_1667_0.jpg` | 正向 | **必看双分区总图**：`Processor 105-1 / 105-2`、4 个 `PU 110` vs. 6 个 `Cache 115`、拆分 `Crossbar Network 112-1 / 112-2`、6 条跨区水平伙伴直连线、`HSHUB`（NVLink）与 `FBHUB`（PCIe/低速 IP）`-> System/Host Memory 122`（注：图面左侧 `HSHUB` 与 `FBHUB` 直接双向相连，`112-1/112-2` 下方曲线为无箭头引线，且如正文 `col. 3 l. 5` 所述省略了 `Local Memory Slice 120`）。 |
| **FIG. 1B** (`Sheet 2/11`) | `images/US10915445/3_211_477_1349_1365_0.jpg` | 正向 | **必看伙伴缓存微架构图**：`Cache 115-1 / 115-2` 内部 `Cache State 125`、`Cache Interface 130`、`Cache Line Storage 118-1 / 118-2`、底部 `Local Memory Slice 120-1 / 120-2` 与跨区 **`Dedicated Connection 135`**（注：正文 `col. 3 l. 36` 将 `105-2` 误印为 `1105-2`）。 |
| **FIG. 1C** (`Sheet 3/11`) | `images/US10915445/4_373_237_983_1937_0.jpg` | 正向 | **必看写一致性与角色切换流程 `150`**：步骤 `155 -> 160 -> 165 -> 170`（物理行 `POC -> LCN` 切换）`-> 175 -> 180`（写 `LCN` 穿透至 `POC`）`-> 185 -> 190`（写 `POC` 失效 `LCN` 并更新为 `not shared`；右上图号裁切显示 `15`）。 |
| **FIG. 2A** (`Sheet 4/11`) | `images/US10915445/5_317_244_1131_1846_0.jpg` | 正向 | **必看非对称驱逐流程 `200`**：`205 -> 210`（若是 `POC` 则直接跳 `235` 静默释放、零 `135` 报文、`LCN` 继续服役；若是 `LCN` 则走 `215 -> 220 -> 225 -> [230] -> 235` 通知 `POC` 改回 `not shared`）。 |
| **FIG. 2B** (`Sheet 5/11`) | `images/US10915445/6_212_274_1354_1709_0.jpg` | 正向 | **必看伙伴集读请求决策流程 `240`**：涵盖本地 `POC/LCN` 命中（`250 Yes`）、归属 `POC` 加载（`260 Yes -> 265 -> 268`）、跨 `135` 拉取伙伴 `POC` 并按窗口策略可选分配 `LCN`（`270 -> 275 -> [280 -> 285] -> 290`）。 |
| **FIG. 3** (`Sheet 6/11`) | `images/US10915445/7_220_279_1331_1794_0.jpg` | 正向 | 中生代 `PPU 300` 顶层架构：正式纳入高速 **`NVLink 310`**、片上 **`Hub 330`**、C 形 **`XBar 370`**、`GPC 350(X)`、`Memory Partition Unit 380(U)` 与同封装 `HBM2 Memory 304(Y)`。 |
| **FIG. 4A** (`Sheet 7/11`) | `images/US10915445/8_221_338_1341_1612_0.jpg` | 正向 | 中生代 `GPC 350` 内部架构：已出现含 **`MPC 430`** 与 `SM 440` 的 **`DPC 420(V)`** 层级、`WDX 480` 与 `MMU 490`（尚未出现近期专利的 `TMAU 112` 与 `GXBAR`）。 |
| **FIG. 4B** (`Sheet 8/11`) | `images/US10915445/9_217_283_1352_1613_0.jpg` | 正向 | **必看硬件落地锚点图**：`Memory Partition Unit 380` 内 `ROP 450`、**`L2 Cache 460`（即 `Cache 115`）** 与 `Memory Interface 470`，`L2 Cache 460` 右侧明确引出一进一出两条水平箭头标注 **`Dedicated Connection 135`**。 |
| **FIG. 5A** (`Sheet 9/11`) | `images/US10915445/10_253_265_1296_1843_0.jpg` | 正向 | 中生代 `SM 440` 内部架构：含集成初代 `Tensor Cores` 的 `Core 550(L-1)`、片内 `Interconnect Network 580` 以及合并后的单核私有 `128 KB Shared Memory/L1 Cache 570`。 |
| **FIG. 5B** (`Sheet 10/11`) | `images/US10915445/11_218_356_1340_1531_0.jpg` | 正向 | 多 PPU 高速互连系统 `500`：`CPU 530`、`Switch 510`、PCIe `302` 以及 `Parallel Processing Module 525` 内通过多条 **`NVLink 310`**（图面每颗 PPU 绘出 5 条双向连线）全互连的 4 颗 `PPU 300`。 |
| **FIG. 5C** (`Sheet 11/11`) | `images/US10915445/12_217_286_1344_1698_0.jpg` | 正向 | 完整计算机系统 `565`：在 `FIG. 5B` 基础上纳入 `Main Memory 540`、`Network Interface 535`、`Display Devices 545`、`Input Devices 560` 与系统总线 `575`（注：图面左右两列上下 `PPU 300` 间仅绘 1 条而非 `FIG. 5B` 的 2 条垂直 `NVLink` 箭头）。 |

#### （E）`US 2023/0289189 A1`（Distributed Shared Memory）关键附图索引

| 专利图号 | 相对图片文件路径 | 当前版式 | 核心微架构内容与看点 |
| :--- | :--- | :--- | :--- |
| **FIG. 1C** | `images/US20230289189A1/2_409_365_747_742_-1.jpg` | 正向 | 强扩展（Strong Scaling）下保持问题规模不变、以右下角省略号完整示意增加并行处理核心数的原图（正文 §1.2 引用补充 `US12020035 FIG. 1C` 裁剪处）。 |
| **FIG. 3** | `images/US20230289189A1/6_333_313_985_1804_-1.jpg` | 正向 | `GPU -> GPC -> TPC -> SM -> Core` 基础硬件分区层级。 |
| **FIG. 5** | `images/US20230289189A1/8_290_678_1107_1489_0.jpg` | 正向（已转正） | 双微 GPU（`uGPU0`/`uGPU1`）计算资源（`160-0..7`）与 L2/物理内存分区资源（`170-0..11`, `165`）隔离映射图（支撑 `MIG` 多实例分区，正文 §6.2 引用）。 |
| **FIG. 5A** | `images/US20230289189A1/9_313_234_1164_1959_0.jpg` | 正向（已转正） | 双微 GPU（`uGPU0`/`uGPU1`）、`GPC(4)`、`XBAR`、`FBP(L2+FB)`、`HBM`、`NVL(12)` 与 `HUB` 基准芯片顶层图（无 `LRC`，可与 `US12020035 FIG. 6` 对比）。 |
| **FIG. 6** | `images/US20230289189A1/10_357_189_1101_2028_0.jpg` | 正向（已转正） | 三代 GPU 跨精度算力（纵轴刻度 `64~32768`、实际柱值 `512` 至 `Gen. 3 dense BIN` 的 `32768 MACs/clock/SM`）与所需操作数输入带宽（稠密 `2->4->8KB`，稀疏最高 `12KB/clk/SM`）对比。 |
| **FIGS. 10A & 10B** | `images/US20230289189A1/14_282_588_1201_1269_0.jpg` | 正向（已转正） | 传统四级线程层次 vs. 新增的 `GPU-CGA -> uGPU-CGA -> GPC-CGA` 硬件亲和层次。 |
| **FIG. 12** | `images/US20230289189A1/16_284_810_1116_1279_-1.jpg` | 正向 | 四类网格模式（`Legacy Grid`、`GPC_CGAs`、`GPU_CGAs`、`GPU_CGAs of GPC_CGAs`）。 |
| **FIG. 13** | `images/US20230289189A1/18_263_450_1228_1537_-1.jpg` | 正向 | `CWD <-> GPM <-> MPC <-> SM` 线性内存槽与 `GPC_CGA` 槽分配、完成计数及 `Dsmem_flush_done` 闭环。 |
| **FIG. 15B** | `images/US20230289189A1/21_311_207_1160_2012_0.jpg` | 正向 | 多级工作分发器（`GPU2GPC WD 420a` 与 `GPC2SM WD 420b`），支撑两遍投机启动。 |
| **FIG. 15C-2** | `images/US20230289189A1/23_247_895_1271_867_-1.jpg` | 正向 | 硬件投机启动（`508 Speculative Launch -> 510 Fit?`）、运行及 `516 Flush DSMEM` 完整流程图。 |
| **FIGS. 16A & 16B** | `images/US20230289189A1/24_412_402_939_1616_0.jpg` | 正向（已转正） | 各 SM 本地 `Shared Mem` 中的 `DSMEM0..N` 经专用互连拼接为统一可直访逻辑共享空间。 |
| **FIG. 17C** | `images/US20230289189A1/26_339_561_974_1325_-1.jpg` | 正向 | 不同 `GPC_CGA` 之间的 `CTA DSMEM` 与 `CGA Linear Shared Memory` 硬件域隔离。 |
| **FIG. 18** | `images/US20230289189A1/27_449_357_736_1734_-1.jpg` | 正向 | 通用地址空间中的 `4 GiB SWin64 DSMEM` 窗口与 `16 MiB` 步长分段槽位（256 槽位按零基容量对应 `CTAID 0..255`，原图末项印作 `CTAID = 256` 存在一位偏差）。 |
| **FIG. 19** | `images/US20230289189A1/28_288_740_1097_962_-1.jpg` | 正向 | 源端两张映射表（`SmCgaSlot(64)` + `SM2SM Routing Table(8)`）与 `32:1 Mux` 及目的端 `ShMemBase CAM(8)` 查询流水线。 |
| **FIG. 20** | `images/US20230289189A1/29_553_1578_37_35_-1.jpg` | 提取残片（文字见原稿 193~225 行） | 启动分配期与退出释放期的两道 `CGABAR` 硬件屏障门控（注：图像文件仅含宽 35 × 高 37 像素［`35×37`］转轴小图标，正文 §7.5 已依据原稿第 193~225 行图面文字及 `[0267]~[0277]` 完整重建时序图）。 |
| **FIG. 21A** | `images/US20230289189A1/30_225_250_1317_1964_0.jpg` | 正向（已转正） | **必看核心总图**：单个 `GPC`（3 `CPC` × 6 `SM`）内黑色全局 `L2/MXBAR` 通路与点状局部 `SM2SM/GXBAR` 通路的精确端口连接。 |
| **FIG. 21A-1** | `images/US20230289189A1/31_283_420_1094_1592_-1.jpg` | 正向 | SM 内部 `TMA`/计算核、`Memory Arbitration/Crossbar`、`Shared Memory Banks` 与 `GNIC2TEX x4` / `TEX2(T)GNIC` 接口。 |
| **FIG. 21B** | `images/US20230289189A1/32_244_189_1290_2012_0.jpg` | 正向（已转正） | **必看拓扑详图**：`GXBAR` 内部双 $6 \times 6$ 开关平面（`GX0`, `GX1`）连接 `IG0..2` 与奇偶出口 `EG0..5`（18 个 SM）的逐端口连线（注：原稿 Markdown 中曾被 OCR 误标为 21C，原图左下角实印 `FIG. 21B`）。 |
| **FIG. 21C** | `images/US20230289189A1/33_230_519_1259_1196_-1.jpg` | 正向 | 同 TPC 双 SM 共用前端 `SM -> TPCARB -> uTLB -> GPCARB-IG` 并在 `GPCARB-IG` 分叉至 `GXBAR` 与 `MXBAR`。 |
| **FIG. 21D** | `images/US20230289189A1/34_227_421_1231_1325_-1.jpg` | 正向 | 跨 SM 请求走 `VC-B`、响应走 `VC-RESP` 的协议死锁避免闭环路由。 |
| **FIG. 22** | `images/US20230289189A1/35_313_231_1033_1967_0.jpg` | 正向（已转正） | **必看微架构图**：`SM_m` 与 `SM_n` 内部的 `Count check`、`VC0/VC1/RD Credit check`、`SHM Arbitration + XBAR` 与 `WR ACK Coalesce` 全细节。 |
| **FIGS. 23A & 23B** | `images/US20230289189A1/36_523_291_950_1738_0.jpg`<br>`images/US20230289189A1/37_426_491_992_1173_0.jpg` | 正向 | DSMEM 跨核请求、执行与响应/合并 ACK 返回的 `6002 ~ 6028` 完整步骤流程图。 |

#### （F）`US 12,020,035 B2`（Programmatically Controlled Data Multicasting）关键附图索引

| 专利图号 | 相对图片文件路径 | 当前版式 | 核心微架构内容与看点 |
| :--- | :--- | :--- | :--- |
| **FIGS. 1A, 1C, 1D, 1E** | `images/US12020035/2_220_86_1230_1948_-1.jpg`<br>`images/US12020035/3_394_369_691_728_-1.jpg`<br>`images/US12020035/4_216_117_1310_2052_-1.jpg`<br>`images/US12020035/5_580_855_416_629_-1.jpg` | 正向 | 深度学习分块并行、强扩展例示、小 Tile 导致的 `267%`（`128 B/clk/SM`）L2 带宽增长以及 GEMM 矩阵乘冗余读取示意。 |
| **FIG. 2A** | `images/US12020035/6_391_442_840_1575_-1.jpg` | 正向 | **必看多播总览图**：`GPC 202`（`SM 204/206`）、`REQ XBAR 208`、`LRC 212`（含追踪表 `222`）、`L2Slice 220`、`RESP XBAR 210` 与 ACK 回传所经的 `GXBAR 209`。 |
| **FIG. 2B** | `images/US12020035/7_481_694_642_1065_-1.jpg` | 正向 | `LRC 212` 内部三模块（`L2 Req Generator 238`、`Tracking Circuitry and Metadata Storage 222`、`Mcast Rsp Generator 240`）。 |
| **FIGS. 3 & 4** | `images/US12020035/8_562_379_572_1694_-1.jpg`<br>`images/US12020035/9_532_715_601_1010_-1.jpg` | 正向 | 包含多个 `Cluster (CGA)` 的网格与同一 CGA 内各 `CTA SMEM` 互访概念图。 |
| **FIG. 5** | `images/US12020035/10_450_358_732_1732_-1.jpg` | 正向 | 印制内容与 `US20230289189A1 FIG. 18` 相同，为 `SWin64 4 GiB` DSMEM 地址映射图（同样存在末项标为 `CTAID = 256` 而非零基 `255` 的一位偏差；注意该专利说明书第 8 栏文字描述的是线性内存槽分配电路，与出版图面存在错位）。 |
| **FIG. 6** | `images/US12020035/11_274_239_1223_1954_0.jpg` | 正向（已转正） | **必看全芯片图**：在双 `uGPU` 架构的 `XBAR` 与每组叠放 `FBP (L2 Cache)` 图标之间嵌入叠放 `LRC` 椭圆图标的顶层芯片图。 |
| **FIG. 7** | `images/US12020035/12_222_254_1315_1921_0.jpg` | 正向（已转正） | **必看多播通路详图**：展示下方 `LRC 704` 包头多目标扩展、中间主副响应开关 `706` 奇偶多点投递选择以及上方 `GPC 708` 内 3 个 `CPC 710` 的 `GPCARB-EG0/EG1` 连接。 |
| **FIG. 8** | `images/US12020035/13_470_599_684_1249_-1.jpg` | 正向 | `MXBAR 706` 经总线 `802` 物理多点投递至 3 个 `GXC_CPC 806` 做位掩码过滤再入 `GNIC 808`（第一级分离点）。 |
| **FIG. 9A** | `images/US12020035/14_313_514_1051_1409_-1.jpg` | 正向 | `MXBAR MULTI-DROP SWITCH 900` 内部全有或全无信用器（`904`）与 `nslip/wfa` 调度器（`906`）。 |
| **FIG. 9B** | `images/US12020035/15_284_495_1106_1449_-1.jpg` | 正向 | **必看交换机微架构图**：`GPCARB MULTI-CAST SWITCH 920` 内部优先多播信用器（`934`）、`Prefill (1:M FPLRU)` + `Frontfill/Backfill (N:M NSLIP WFA)` 调度器（`926`）与 `starvation breaking mechanism`（第二级分离点）。 |
| **FIGS. 10, 11A, 11B, 12** | `images/US12020035/16_294_373_1169_1611_0.jpg`<br>`images/US12020035/17_273_320_1234_1714_0.jpg`<br>`images/US12020035/18_286_498_1189_1336_0.jpg`<br>`images/US12020035/19_328_403_1130_1536_0.jpg` | 正向 | 通用 `PPU 1000`、`GPC 1050`（展示与 SM 耦合的 **`TMAU 112`**）、内存分区 `1080` 及 `SM 1140` 内部结构。 |

#### （G）`US 12,645,596 B2`（Hardware Assisted Page Migration in a Multi-Dielet Processing System）全部附图索引

| 专利图号（及卷页） | 相对图片文件路径 | 当前版式 | 核心微架构内容与原图核对看点 |
| :--- | :--- | :--- | :--- |
| **扉页代表图** | `images/US12645596B2/0_678_1544_405_603_0.jpg` | 正向（已转正） | 扉页缩略图（内容同 `FIG. 4A`：`2.5D Inter-dielet Routing` 十字硅中介层四裸片粒互连示意）。 |
| **FIGS. 1A, 1B, 1C, 2A & 2B** (`Sheets 1-4/14`) | `images/US12645596B2/2_361_619_776_1223_-1.jpg`<br>`images/US12645596B2/3_337_565_1087_1307_0.jpg`<br>`images/US12645596B2/4_332_332_1114_1745_-1.jpg`<br>`images/US12645596B2/5_538_141_699_2075_0.jpg` | 正向（部分已转正） | 背景参照图：传统 GPU 经低速链路访问主机 `SYSMEM`、显式拷贝以及单 GPU 下 UVM 页迁移引擎在显存空闲（`FIG. 2A`）与显存满载替换（`FIG. 2B`）时的工作流。 |
| **FIG. 3A** (`Sheet 5/14`) | `images/US12645596B2/6_357_352_968_1730_0.jpg` | 正向 | **背景封装演进图（`prior art`）**：左右并列对比左侧 `Monolithic GPU`（耦合 4 组堆叠 DRAM `Stacked DRAM`）与右侧多裸片粒 `MCM`（`SYS+I/O` + 4 颗 `GPU Module (dielet)` + 8 组堆叠 DRAM `Stacked DRAM`）。 |
| **FIG. 3B** (`Sheet 6/14`) | `images/US12645596B2/7_372_536_898_1374_-1.jpg` | 正向（已转正） | **背景架构图（`prior art`）**：四颗 GPU 模块裸片粒（`D0/GPM 0`、`D1/GPM 1`、左下 `D2/GPM 3`、右下 `D3/GPM 2`）构成的 $2\times 2$ 片间互连与各自片内 `XBAR`（对外向软件呈现为单一统一处理器）。 |
| **FIGS. 4A & 4B** (`Sheet 7/14`) | `images/US12645596B2/8_524_1543_649_433_-1.jpg`<br>`images/US12645596B2/8_635_296_494_950_-1.jpg` | 正向（已转正） | **必看中介层布线对比图**：`2.5D Inter-dielet Routing`（平面 `Interposer` 相邻+斜向走线）vs. `3.5D Inter-dielet Routing`（上层 `D0/D1` 与下层 `D2/D3` 夹持中间水平 `Interposer` 垂直堆叠，底部经 `Pads` 搭载于 `PCB`，右下 `PCB` 上绘有 `DRAM`）。 |
| **FIGS. 5 & 5A** (`Sheets 8-9/14`) | `images/US12645596B2/9_336_361_1127_1688_-1.jpg`<br>`images/US12645596B2/10_254_195_1257_1900_0.jpg` | 正向（`FIG. 5` 已转正） | 双 Dielet `GPU 100`（`FIG. 5A` 右侧，配 `VIDMEM 16`）与对等双 Dielet `GPU 100'`（`FIG. 5A` 左侧，配 `VIDMEM 16'`）经 `NVLINK` 互连并共同连接上方 `CPU/SOC 14`（内含 `UVM Driver`）与 `SYSMEM 12` 的双域迁页系统 `50'`（每颗 Dielet 含独立 `Access Counter`）。 |
| **FIG. 6** (`Sheet 10/14`) | `images/US12645596B2/11_383_401_1013_1637_0.jpg` | 正向 | **必看双 Dielet 三类 XBAR 总图**：上下双片（`Dielet 0 / 100(0)` 与 `Dielet 1 / 100(1)`）中外部访存功能路径 **`GPC 104 ↔ MXBAR 106 ↔ HXBAR 108 ↔ HSHUBNVL 120 / HSHUBC2C 122`**（跨 `C2C HBI` 共享端口）+ 右侧额外片间 **`CXBAR 112`**（垂直 `CLEAR` 连接 `FBHUB 114`，垂直 `BIND` 连接 `MMU 110`；`CXBAR` 字母 `C` 原文未展开）+ 出口 `Access Counter 118`。 |
| **FIG. 6A** (`Sheet 11/14`) | `images/US12645596B2/12_277_233_1237_1983_0.jpg` | 正向 | **必看 4-Dielet 封装图**：上方两颗同型主片 `Primary 102a (D0, 接 CPU 200 / Memory 300)` 与 `Primary 102b (D2, 顶部标有 floorswept)`、下方两颗同型次片 `Secondary 102c/102d (D1/D3)`（上下两组结构不同）、上下交界 `CTCHBI` 与仅见于图面底部的 `CTC-X`（注：图面存在两处疑似标号不一致——`D0` 内印 `MXBAR 106(1)`，`D1/D3` 底框印 `HSHUBNVL 122(1)/(3)`）。 |
| **FIG. 7** (`Sheet 12/14`) | `images/US12645596B2/13_237_484_1100_1475_-1.jpg` | 正向（已转正） | **必看计数器电路图**：`Access Counter Circuit 118` 内置由 `MMU` 经 `FBHUB` 更新的 **`LUT`（`VEID 0..N -> IBP 0..N`，按绝对 `VEID` 维护）**，结合 `PA` 索引计数器组（`Counter`）执行 `INC/CLR` 与 `Threshold -> Notify`。 |
| **FIG. 8** (`Sheet 13/14`) | `images/US12645596B2/14_376_421_1086_1598_0.jpg` | 正向 | **必看跨片防竞态绑定流图**：上图区为 `Pri-Dielet 100(0)`、下图区为 `Sec-Dielet 100(1)`，左列（`D0` 客户端发起）与右列（`D1` 客户端发起）均展示 `D0-MMU` 执行 `Fetch PDB / Assign PDBID`，并确保非发起侧远端 `FBHUB / AC LUT` 先完成 `Bind ACTR Bind Ack` 后才更新发起侧本地 `FBHUB / LUT` 与返回 `Bind-Ack`。 |
| **FIG. 9** (`Sheet 14/14`) | `images/US12645596B2/15_284_404_1084_1542_0.jpg` | 正向 | 展示 `CPU/SOC 14` 上的 `UVM Driver` 向 `GPU dielet (0)` 或 `GPU dielet (1)` 各自的 `Trigger Register` 写入 `CLR` 以清除该颗 Dielet 的全部 `trackers/counters`（正文另结合 `FIG. 6` 披露支持全局广播或按 `notify_tag` 中 `dielet_id` 定向本地/远端清零单个计数器的三模式 `HOST method`）。 |
