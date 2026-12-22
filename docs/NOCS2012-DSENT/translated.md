# DSENT - A Tool Connecting Emerging Photonics with Electronics for Opto-Electronic Networks-on-Chip Modeling

Chen Sun, Chia-Hsin Owen Chen, George Kurian, Lan Wei, Jason Miller, Anant Agarwal, Li-Shiuan Peh and Vladimir Stojanovic

> 
陈孙 (Chen Sun)、陈嘉信 (Chia-Hsin Owen Chen)、George Kurian、Lan Wei、Jason Miller、Anant Agarwal、李诗璇 (Li-Shiuan Peh) 和 Vladimir Stojanovic




Department of Electrical Engineering and Computer Science

> 
电气工程与计算机科学系 (Department of Electrical Engineering and Computer Science)




Massachusetts Institute of Technology

> 
麻省理工学院 (Massachusetts Institute of Technology)




Cambridge, MA 02139

Email: \{sunchen, owenhsin, gkurian, lanwei, jasonm, agarwal, peh, vlada\}@mit.edu

> 
电子邮件：\{sunchen, owenhsin, gkurian, lanwei, jasonm, agarwal, peh, vlada\}@mit.edu




Abstract-With the rise of many-core chips that require substantial bandwidth from the network on chip (NoC), integrated photonic links have been investigated as a promising alternative to traditional electrical interconnects. While numerous optoelectronic NoCs have been proposed, evaluations of photonic architectures have thus-far had to use a number of simplifications, reflecting the need for a modeling tool that accurately captures the tradeoffs for the emerging technology and its impacts on the overall network. In this paper, we present DSENT, a NoC modeling tool for rapid design space exploration of electrical and opto-electrical networks. We explain our modeling framework and perform an energy-driven case study, focusing on electrical technology scaling, photonic parameters, and thermal tuning. Our results show the implications of different technology scenarios and, in particular, the need to reduce laser and thermal tuning power in a photonic network due to their non-data-dependent nature.

> 
摘要——随着众核芯片 (many-core chips) 的兴起，这些芯片需要片上网络 (NoC) 提供大量带宽，集成光子链路 (integrated photonic links) 已被研究作为传统电互连 (electrical interconnects) 的有前景替代方案。尽管已提出大量光电片上网络 (optoelectronic NoC)，但迄今为止对光子架构 (photonic architectures) 的评估不得不采用若干简化，这反映出需要一种建模工具 (modeling tool)，能够准确刻画这一新兴技术 (emerging technology) 的权衡及其对整个网络 (overall network) 的影响。在本文中，我们提出 DSENT，一种用于电网络与光电网络 (electrical and opto-electrical networks) 快速设计空间探索 (design space exploration) 的 NoC 建模工具。我们解释建模框架 (modeling framework)，并进行一项能量驱动 (energy-driven) 的案例研究 (case study)，重点关注电技术缩放 (electrical technology scaling)、光子参数 (photonic parameters) 和热调谐 (thermal tuning)。我们的结果展示了不同技术场景 (technology scenarios) 的影响，特别是由于激光器 (laser) 和热调谐功耗 (thermal tuning power) 的非数据相关 (non-data-dependent) 特性，需要降低光子网络 (photonic network) 中的这些功耗。




Index Terms-photonics; networks on chip; power

> 
索引词-光子学 (photonics)；片上网络 (networks on chip)；功耗 (power)




## I. INTRODUCTION

As CMOS technology scales into the deep sub-100 nm regime, improvements in transistor density have resulted in greater processor parallelism as the means to improve processor performance, leading to ever-higher processor core counts. The rise of the many-core era, however, comes with the challenge of designing the on-die interconnect fabric to allow for efficient delivery of bits between an ever increasing number of processor cores, memories, and specialized IP blocks both on- and off-chip. Traditional approaches, such as the shared bus or global crossbars, scale poorly in either performance or cost for large numbers of network endpoints, driving the need for efficient Network-on-Chip (NoC) architectures to tackle the communication requirements of future many-core machines.

> 
随着CMOS工艺微缩至深亚100纳米阶段，晶体管密度的提升使得处理器并行度不断提高，以此作为提升处理器性能的手段，从而导致处理器核数量持续攀升。然而，众核 (many-core) 时代的到来也带来了设计片上互连结构的挑战，需要实现数量日益增多的处理器核 (processor core)、存储器以及片上与片外专用IP模块之间比特的高效传输。传统方法（如共享总线 (shared bus) 或全局交叉开关 (crossbar)）在应对大量网络端点时，在性能或成本方面的可扩展性均较差，这推动了高效片上网络 (Network-on-Chip, NoC) 架构的需求，以应对未来众核机器的通信要求。




Recognizing the potential scaling limits of electrical interconnects, architects have recently proposed emerging nanophotonic technology as an option for both on-chip and off-chip interconnection networks $\lbrack1,2,3,4\rbrack$ . As optical links avoid the capacitive, resistive and signal integrity constraints imposed upon electronics, photonics allows for efficient realization of physical connectivity that is costly to accomplish electrically.

> 
认识到电互连 (electrical interconnect) 的潜在扩展极限，架构师们近来提出将新兴的纳米光子 (nanophotonic) 技术作为片上与片间互连网络的一种选择 $\lbrack1,2,3,4\rbrack$。由于光链路 (optical link) 避开了施加于电子器件之上的电容、电阻和信号完整性约束，光子学 (photonics) 能够高效地实现那些用电学方式实现起来代价高昂的物理连接。




Photonics technology itself, however, remains immature and there remains a great deal of uncertainty in its capabilities. Whereas there has been significant prior work on electronic NoC modeling (see Section II-C), evaluations of photonic NoC architectures have not yet evolved past the use of fixed energy costs for photonic devices and interface circuitry $\lbrack1,3,4,5\rbrack$ , whose values also vary from study to study. In order to gauge the true potential of this emerging technology, inherent interactions between electronic/photonic components and their impact on the NoC need to be quantified.

> 
光子技术 (photonics technology) 本身尚不成熟，其能力仍存在很大不确定性。尽管此前在电子片上网络 (electronic NoC) 建模方面已有大量工作（见第 II-C 节），但对光子片上网络 (photonic NoC) 架构的评估尚未突破对光子器件 (photonic devices) 和接口电路 (interface circuitry) 采用固定能量成本的做法 $\lbrack1,3,4,5\rbrack$，而这些成本值在不同研究之间也各不相同。为了评估这项新兴技术的真正潜力，需要量化电子/光子 (electronic/photonic) 组件之间的固有相互作用及其对片上网络 (NoC) 的影响。




In this paper, we propose a unified framework for photonics and electronics, DSENT (Design Space Exploration of Networks Tool), that enables rapid cross-hierarchical area and power evaluation of opto-electronic on-chip interconnects ${}^1$ . We design DSENT for two primary usage modes. When used standalone, DSENT functions as a fast design space exploration tool capable of rapid power/area evaluation of hundreds of different network configurations, allowing for impractical or inefficient networks to be quickly identified and pruned before more detailed evaluation. When integrated with an architectural simulator [6, 7], DSENT can be used to generate traffic-dependent power-traces and area estimations for the network [8].

> 
在本文中，我们提出了一个面向光子学与电子学的统一框架 DSENT（Design Space Exploration of Networks Tool），它能够对光电片上互连 (opto-electronic on-chip interconnects) 进行快速的跨层次面积与功耗评估 ${}^1$。我们为 DSENT 设计了两种主要使用模式。当独立使用时，DSENT 作为快速设计空间探索 (design space exploration) 工具，能够对数百种不同网络配置进行快速的功耗/面积评估，从而在更详细的评估之前快速识别并剔除不切实际或效率低下的网络。当与架构模拟器 (architectural simulator) [6, 7] 集成时，DSENT 可用于生成网络的流量相关 (traffic-dependent) 功耗轨迹与面积估计 [8]。




Through DSENT, our paper makes the following contributions:

> 
借助 DSENT，本文作出以下贡献：




- Presents the first tool that is able to capture the interactions at electronic/photonic interface and their implications on a photonic NoC.

> 
- 提出了首个能够捕捉电子/光子接口 (electronic/photonic interface) 处的相互作用及其对光子片上网络 (NoC) 影响的工具。




- Provides the first network-level modeling framework for electrical NoC components featuring integrated timing, area, and power models that are accurate (within 20%) in the deep sub-100 nm regime.

> 
- 提供了首个面向电学片上网络 (electrical NoC) 组件的网络级建模框架 (network-level modeling framework)，该框架具有集成的时序 (timing)、面积 (area) 和功耗 (power) 模型，在深亚100纳米 (deep sub-100 nm) 区间内的精度在20%以内。




- Identifies the most profitable opportunities for photonic network optimization in the context of an entire optoelectronic network system. In particular, we focus on the impact of network utilization, technology scaling and thermal tuning.

> 
- 在整个光电网络系统 (optoelectronic network system) 背景下，确定了光子网络优化 (photonic network optimization) 中最具效益的机会。特别地，我们重点关注网络利用率 (network utilization)、技术缩放 (technology scaling) 和热调谐 (thermal tuning) 的影响。




---

${}^1$ We focus on the modeling of opto-electrical NoCs in this paper, though naturally, DSENT's electrical models can also be applied to pure electrical NoCs as well

> 
${}^1$ 本文主要关注光电片上网络 (opto-electrical NoC) 的建模，不过自然，DSENT 的电学模型同样也可以应用于纯电学片上网络 (pure electrical NoC)。




---

![Fig. 1: A typical opto-electronic NoC including electrical routers and links, and a wavelength devision multiplexed intra-chip photonic link.](images/fig01.jpg)

Fig. 1: A typical opto-electronic NoC including electrical routers and links, and a wavelength devision multiplexed intra-chip photonic link.

> 
图1：典型的光电片上网络 (opto-electronic NoC)，包括电路由器 (electrical router) 与链路 (link)，以及一条波分复用 (wavelength division multiplexing) 片内光子链路 (intra-chip photonic link)。




The rest of the paper is organized as follows. Section II introduces the main building blocks of photonic NoCs and recaps existing work in photonic architectures and NoC modeling. We describe the DSENT framework in Section III and present its models for electrical and optical components in Sections IV and V, respectively. Validation of DSENT is shown in Section VI. Section VII presents an energy-efficiency-driven network case-study and Section VIII concludes the paper.

> 
本文其余部分组织如下。第II节介绍光子片上网络 (photonic NoC) 的主要构建模块，并回顾光子架构与片上网络建模 (NoC modeling) 方面的现有工作。我们在第III节描述 DSENT 框架，并在第IV节和第V节分别给出其电学与光学组件 (electrical and optical components) 的模型。DSENT 的验证 (validation) 在第VI节给出。第VII节给出一个能效驱动的网络案例研究 (case-study)，第VIII节总结全文。




## II. BACKGROUND

## A. Silicon Photonics Technology

a) Waveguides, Couplers, and Lasers: Waveguides are the primary means of routing light within the confines of a chip. Vertical grating couplers [9] allow light to be directed both into and out-of the plane of the chip and provide the means to bring light from a fiber onto the chip or couple light from the chip into a fiber. In this paper, we assume commercially available off-chip continuous wave lasers, though we note that integrated on-chip laser sources are also possible $\lbrack10,11\rbrack$ .

> 
a) 波导 (waveguide)、耦合器 (coupler) 与激光器 (laser)：波导是在芯片范围内路由光的主要手段。垂直光栅耦合器 (grating coupler) [9] 使光能够被导入芯片平面内或导出芯片平面，并提供了将光从光纤 (fiber) 引入芯片、或将光从芯片耦合进光纤的途径。本文假设采用商用的片外连续波激光器 (off-chip continuous wave laser)，不过我们也指出，集成片上激光源 (integrated on-chip laser source) 同样是可能的 $\lbrack10,11\rbrack$ 。




b) Ring Resonators: The optical ring resonator is the primary component that enables on-chip wavelength division multiplexing (WDM). When coupled to a waveguide, rings perform as notch filters; wavelengths at resonance are trapped in the ring and can be potentially dropped onto another waveguide while wavelengths not at resonance pass by unaffected. The resonant wavelength of each ring can be controlled by adjusting the device geometry or the index of refraction. As resonances are highly sensitive to process mismatches and temperature, ring resonators require active thermal tuning [12].

> 
b) 微环谐振器 (ring resonator)：光学微环谐振器是实现片上波分复用 (WDM) 的主要组件。当耦合到波导 (waveguide) 时，微环起到陷波滤波器 (notch filter) 的作用；处于谐振状态的波长被捕获在微环中，并可能被下载到另一条波导上，而不处于谐振状态的波长则不受影响地通过。每个微环的谐振波长可以通过调整器件几何结构或折射率来控制。由于谐振对工艺失配和温度高度敏感，微环谐振器需要主动热调谐 (thermal tuning) [12]。




c) Ring Modulators and Detectors: Ring modulators modulate its resonant wavelength by electrically influencing the index of refraction [13]. By moving a ring's resonance in and out of the laser wavelength, the light is modulated (on-off keyed). A photodetector, made of pure germanium or SiGe, converts optical power into electrical current, which can then be sensed by a receiver [14] and resolved to electrical ones and zeros. Photodetectors standalone are generally wideband and require ring filters for wavelength selection in WDM operation.

> 
c) 微环调制器与光电探测器 (Ring Modulators and Detectors)：微环调制器 (ring modulator) 通过电学方式影响折射率 (index of refraction) 来调制其谐振波长 (resonant wavelength) [13]。通过使微环的谐振 (resonance) 移入和移出激光波长，光被调制为开关键控 (on-off keying)。由纯锗 (pure germanium) 或硅锗 (SiGe) 制成的光电探测器 (photodetector) 将光功率 (optical power) 转换为电流，该电流随后可由接收机 (receiver) 感测 [14] 并解析为电学上的 1 和 0。独立的光电探测器通常具有宽带 (wideband) 特性，在波分复用 (WDM) 操作中需要微环滤波器 (ring filter) 进行波长选择 (wavelength selection)。




d) Photonic Links: The dynamics of a wavelength-division-multiplexed (WDM) photonic architecture are shown in Figure 1. Wavelengths are provided by an external laser source and coupled into an on-chip waveguide. Each wavelength is modulated by a resonant ring modulator dropped at the receiver by a matching ring filter. Using WDM, a single waveguide can support dozens of independent data-streams on different wavelengths.

> 
d) 光子链路 (Photonic Links)：波分复用 (wavelength-division-multiplexed, WDM) 光子架构的动态特性如图 1 所示。波长由外部激光源 (external laser source) 提供，并耦合到片上波导 (on-chip waveguide) 中。每个波长由谐振微环调制器 (resonant ring modulator) 调制，并在接收机 (receiver) 处由匹配的微环滤波器 (matching ring filter) 下路。采用波分复用 (WDM)，单根波导可支持数十个不同波长的独立数据流 (data-streams)。




## B. Prior Photonic NoC Architectures

Many photonics-augmented architectures have been proposed to address the interconnect scalability issue posed by rapidly rising core-counts, The Corona [4] architecture uses a global 64x64 optical crossbar with shared optical buses employing multiple matching ring modulators on the same waveguide. Firefly [3] and ATAC [2] also feature global crossbars, but with multiple matching receive rings on the same waveguide in a multi-drop bus configurations. The photonic clos network [5] replaces long electrical links characteristic of clos topologies with optical point-to-point links (one set of matching modulator and receiver ring per waveguide) and performs all switching electrically. Phastlane [15] and Columbia [16] networks use optical switches in tile-able mesh-like topologies. While each of these prior works performs evaluations of their respective networks, we note that the analyses in these prior works all rely on fixed numbers for active photonic devices and electronic components, making it difficult to explore design tradeoffs and interactions between photonics and electronics.

> 
许多光子增强架构 (photonics-augmented architecture) 已被提出，以解决由快速攀升的核心数量 (core-count) 所带来的互连可扩展性 (interconnect scalability) 问题。Corona [4] 架构采用全局 64x64 光交叉开关 (optical crossbar)，并借助共享光总线 (shared optical bus)，在同一波导 (waveguide) 上使用多个匹配微环调制器 (matching ring modulator)。Firefly [3] 和 ATAC [2] 同样采用全局交叉开关，但在多点总线配置 (multi-drop bus configuration) 中于同一波导上使用多个匹配接收微环 (receive ring)。光子 Clos 网络 (photonic Clos network) [5] 用光点对点链路 (optical point-to-point link)（每条波导配备一组匹配的调制器与接收微环 (modulator and receiver ring)）替代 Clos 拓扑特有的长电链路 (electrical link)，并且所有交换均在电域完成。Phastlane [15] 和 Columbia [16] 网络在可平铺的类网格拓扑 (tile-able mesh-like topology) 中使用光开关 (optical switch)。尽管这些先前工作均对各自网络进行了评估，但我们注意到，这些先前工作中的分析都依赖于有源光子器件 (active photonic device) 和电子组件 (electronic component) 的固定数值，因而难以探索设计权衡 (design tradeoff) 以及光子与电子之间的相互作用 (interactions between photonics and electronics)。




## C. Existing NoC Modeling Tools

Several modeling tools have been proposed to estimate the timing, power and area of NoCs. Chien proposed a timing and area model for router components [17] that is curve-fitted to only one specific process. Peh and Dally proposed a timing model for router components [18] based on logical effort that is technology independent; however, only one size of each logic gate and no wire model is considered in its analysis. These tools also only estimate timing and area, not power.

> 
已有若干建模 (modeling) 工具被提出，用于估计片上网络 (NoC) 的时序 (timing)、功耗 (power) 和面积 (area)。Chien 提出了一种路由器 (router) 组件的时序与面积模型 [17]，该模型仅针对一种特定工艺 (process) 进行曲线拟合。Peh 和 Dally 提出了一种基于逻辑努力 (logical effort) 的路由器组件时序模型 [18]，该模型与工艺无关；然而，其分析中仅考虑每种逻辑门 (logic gate) 的一种尺寸，且未考虑连线模型 (wire model)。这些工具同样只估计时序与面积，而不估计功耗。




Among all the tools that provide power models for NoCs [19, 20, 21, 22], Orion [19, 22], which provides parametrized power and area models for routers and links, is the most widely used in the community. However, Orion lacks a delay model for router components, allowing router clock frequency to be set arbitrarily without impacting energy/cycle or area. Furthermore, Orion uses a fixed set of technology parameters and standard cell sizing, scaling the technology through a gate length scaling factor that does not reflect the effects of other technology parameters. For link components, Orion supports only limited delay-optimal repeated links. Orion does not model any optical components.

> 
在所有为片上网络 (NoC) 提供功耗模型的工具 [19, 20, 21, 22] 中，Orion [19, 22] 为路由器 (router) 和链路 (link) 提供了参数化的功耗与面积模型，是学术界使用最为广泛的工具。然而，Orion 缺少路由器组件的延迟模型 (delay model)，这使得路由器时钟频率 (clock frequency) 可以被任意设定，而不会影响每周期能耗 (energy/cycle) 或面积。此外，Orion 使用固定的工艺参数集和标准单元 (standard cell) 尺寸，通过一个门长缩放因子 (gate length scaling factor) 来缩放工艺，而这并不能反映其他工艺参数的影响。对于链路组件，Orion 仅支持有限的延迟最优中继链路 (delay-optimal repeated link)。Orion 未对任何光学元件 (optical component) 进行建模。




PhoenixSim [23] is the result of recent work in photonics modeling, improving the architectural visibility concerning the trade-offs of photonic networks. PhoenixSim provides parameterized models for photonic devices. However, PhoenixSim lacks electrical models, relying instead on Orion for all electrical routers and links. As a result, PhoenixSim uses fixed numbers for energy estimations for electrical interface circuitry, such as modulator drivers, receivers, and thermal tuning, losing many of the interesting dynamics when transistor technology, data-rate, and tuning scenarios vary. PhoenixSim in particular does not capture trade-offs among photonic device and driver/receiver specifications that result in an area or power optimal configuration.

> 
PhoenixSim [23] 是近期光子学建模 (photonics modeling) 工作的成果，提升了对光子网络 (photonic networks) 权衡关系的架构可见性 (architectural visibility)。PhoenixSim 为光子器件 (photonic devices) 提供参数化模型 (parameterized models)。然而，PhoenixSim 缺乏电学模型 (electrical models)，而是依赖 Orion 处理所有电学路由器 (electrical routers) 和链路 (links)。因此，PhoenixSim 对电接口电路 (electrical interface circuitry) 的能耗估计 (energy estimations) 使用固定数值 (fixed numbers)，例如调制器驱动电路 (modulator drivers)、接收机 (receivers) 和热调谐 (thermal tuning)，从而在晶体管技术 (transistor technology)、数据速率 (data-rate) 和调谐场景 (tuning scenarios) 变化时丢失了许多有意义的动态特性 (dynamics)。PhoenixSim 尤其未能捕捉光子器件 (photonic devices) 与驱动/接收机规格 (driver/receiver specifications) 之间的权衡关系 (trade-offs)，而这些权衡会影响面积或功耗最优配置 (area or power optimal configuration)。




To address shortcomings of these existing tools, we propose DSENT to provide a unified electrical and optical framework that can be used to model system-scale aggressive electrical and opto-electronic NoCs in future technology nodes.

> 
为解决这些现有工具的不足，我们提出 DSENT，以提供一个统一的电学与光学框架 (electrical and optical framework)，该框架可用于在未来工艺节点 (technology node) 下对系统级激进式电学与光电片上网络 (opto-electronic NoC) 进行建模。




## III. DSENT FRAMEWORK

In our development of the generalized DSENT modeling framework, we observe the constant trade-offs between the amount of required user input and overall modeling accuracy. All-encompassing technology parameter sets can enable precise models, at the cost of becoming too cumbersome for predictive technologies where only basic technology parameters are available. Overly simplistic input requirements, on the other hand, leaves significant room for inaccuracies. In light of this, we design a framework that allows for a high degree of modeling flexibility, using circuit- and logic-level techniques to simplify the set of input specifications without sacrificing modeling accuracy. In this section, we introduce the generalized DSENT framework and the key features of our approach.

> 
在我们开发通用 DSENT 建模框架 (modeling framework) 的过程中，我们观察到所需用户输入量与整体建模精度之间始终存在权衡。包罗万象的工艺参数集 (technology parameter sets) 能够实现精确模型，但代价是在仅能获得基本工艺参数 (technology parameters) 的预测性工艺 (predictive technologies) 中变得过于繁琐。另一方面，过于简化的输入要求会为不准确性留下显著空间。鉴于此，我们设计了一个具备高度建模灵活性的框架，利用电路级和逻辑级 (circuit- and logic-level) 技术来简化输入规范 (input specifications) 集合，同时不牺牲建模精度。本节介绍通用 DSENT 框架以及我们方法的关键特性。




## A. Framework Overview

DSENT is written in $\mathrm{C} + +$ and utilizes the object-oriented approach and inheritance for hierarchical modeling. The DSENT framework, shown in Figure 2, can be separated into three distinct parts: user-defined models, support models, and tools. To ease development of user-defined models, much of the inherent modeling complexity is off-loaded onto support models and tools. As such, most user-defined models involve just simple instantiation of support models, relying on tools to perform analysis and optimization. Like an actual electrical chip design, DSENT models can leverage instancing and multiplicity to reduce the amount of repetitive work and speed up model evaluation, though we leave open the option to allow, for example, all one thousand tiles of a thousand core system to be evaluated and optimized individually. Overall, we strive to keep the run-time of a DSENT evaluation to a few seconds, though this will vary based upon model size and complexity.

> 
DSENT 采用 $\mathrm{C} + +$ 编写，并利用面向对象方法 (object-oriented approach) 和继承 (inheritance) 进行层次化建模 (hierarchical modeling)。如图 2 所示，DSENT 框架可分为三个不同部分：用户定义模型 (user-defined models)、支持模型 (support models) 和工具 (tools)。为简化用户定义模型的开发，大量固有的建模复杂性被转移至支持模型和工具中。因此，大多数用户定义模型仅涉及对支持模型的简单实例化 (instantiation)，并依赖工具进行分析和优化。与实际电芯片设计类似，DSENT 模型可利用实例复用 (instancing) 和多重性 (multiplicity) 来减少重复工作并加速模型评估，不过我们保留这样的选项：例如，允许对一个千核系统中的全部一千个瓦片 (tile) 分别进行评估和优化。总体而言，我们力求将一次 DSENT 评估的运行时间控制在几秒内，尽管这会因模型规模和复杂性而异。




## B. Power, Energy, and Area Breakdowns

The typical power breakdown of an opto-electronic NoC can be formulated as Equation 1. The optical power is the wall-plug laser power (lost through non-ideal laser efficiency and optical device losses). The electrical power consists of the power consumed by electrical routers and links as well as electric-optical interface circuits (drivers and receivers) and ring tuning.

> 
光电片上网络 (opto-electronic NoC) 的典型功耗分解可用公式 1 表示。光功率 (optical power) 即电源输入端口处的激光器功率 (wall-plug laser power)（因激光器效率非理想和光器件损耗而损失）。电功率 (electrical power) 由电路由器 (electrical router) 和链路 (link)、电光接口电路 (electric-optical interface circuit)（驱动器 (driver) 和接收机 (receiver)）以及微环调谐 (ring tuning) 所消耗的功率组成。




$$
P_{\text{ total }} = P_{\text{ electrical }} + P_{\text{ optical }}\tag{1a}
$$

> 
$$
P_{\text{ total }} = P_{\text{ electrical }} + P_{\text{ optical }}\tag{1a}
$$




$$
\begin{gathered}P_{\text{ electrical }} = P_{\text{ router }} + P_{\text{ link }} + \\ P_{\text{ interface }} + P_{\text{ tuning }}\end{gathered}\tag{1b}
$$

> 
$$
\begin{gathered}P_{\text{ 电 }} = P_{\text{ 路由器 }} + P_{\text{ 链路 }} + \\ P_{\text{ 接口 }} + P_{\text{ 调谐 }}\end{gathered}\tag{1b}
$$




$$
P_{\text{ optical }} = P_{\text{ laser }}\tag{1c}
$$

> 
$$
P_{\text{optical}} = P_{\text{laser}} \tag{1c}
$$




Power consumption can be split into data-dependent and non-data-dependent parts. Non-data-dependent power is defined as power consumed regardless of utilization or idle times, such as leakage and un-gated clock power. Data-dependent power is utilization-dependent and can be calculated given an energy per each event and frequency of the event. Crossbar traversal, buffer read and buffer write are examples of high-level events for a router. Power consumption of a component can thus be written as $P = P_{NDD} + \sum E_i \cdot f_i$ , where $P_{NDD}$ is the total non-data-dependent power of the module and $E_i, f_i$ are the energy cost of an event and the frequency of an event, respectively.

> 
功耗 (power consumption) 可分为数据相关 (data-dependent) 和非数据相关 (non-data-dependent) 两部分。非数据相关功耗 (non-data-dependent power) 定义为无论利用率 (utilization) 或空闲时间如何都会消耗的功耗，例如漏电 (leakage) 和未门控时钟功耗 (un-gated clock power)。数据相关功耗 (data-dependent power) 依赖于利用率，可在给定每个事件的能量和事件频率时计算得到。交叉开关遍历 (crossbar traversal)、缓冲读取 (buffer read) 和缓冲写入 (buffer write) 是路由器 (router) 的高层事件 (high-level events) 示例。因此，组件的功耗 (power consumption) 可写为 $P = P_{NDD} + \sum E_i \cdot f_i$ , 其中 $P_{NDD}$ 是该模块的总非数据相关功耗 (non-data-dependent power)，$E_i, f_i$ 分别是事件的能量成本 (energy cost) 和事件频率 (frequency of an event)。




Area estimates can be similarly broken down into their respective electrical (logic, wires, etc.) and optical (rings, waveguides, couplers, etc.) components. The total area is the sum of these components, with a further distinction made between active silicon area, per-layer wiring area, and photonic device area (if a separate photonic plane is used).

> 
面积估计可以类似地分解为各自的电学组件（electrical components，如逻辑、布线等）和光学组件（optical components，如微环、波导、耦合器等）。总面积为这些组件的总和，并进一步区分有源硅面积（active silicon area）、每层布线面积（per-layer wiring area）和光子器件面积（photonic device area，若使用独立的光子平面（photonic plane））。




We note that while the area and non-data-dependent power can be estimated statically, the calculation for data-dependent power requires knowledge of the behavior and activities of the system. An architectural simulator can be used to supply the event counts at the network- or router-level, such as router or link traversals. Switching events at the gate- and transistor-level, however, are too low-level to be kept track of by these means, motivating a method to estimate transition probabilities (Section IV-D).

> 
我们注意到，虽然面积 (area) 和非数据相关功耗 (non-data-dependent power) 可以静态估计，但数据相关功耗 (data-dependent power) 的计算需要了解系统的行为和活动。可使用架构模拟器 (architectural simulator) 提供网络级或路由器级 (network- or router-level) 的事件计数 (event counts)，例如路由器或链路遍历 (router or link traversals)。然而，门级和晶体管级 (gate- and transistor-level) 的开关事件 (switching events) 层次过低，无法通过这些手段跟踪，因此需要一种估计转移概率 (transition probabilities) 的方法（第IV-D节）。




## IV. DSENT MODELS AND TOOLS FOR ELECTRONICS

As the usage of standard cells is practically universal in modern digital design flows, detailed timing, leakage, and energy/op characterization at the standard-cell level can enable a high degree of modeling accuracy. Thus, given a set of technology parameters, DSENT constructs a standard cell library and uses this library to build models for the electrical network components, such as routers and repeated links.

> 
由于标准单元 (standard cell) 的使用在现代数字设计流程 (digital design flow) 中几乎普遍存在，在标准单元 (standard cell) 层面进行详细的时序 (timing)、漏电 (leakage) 和每次操作能量 (energy/op) 表征 (characterization)，可实现高度建模精度 (modeling accuracy)。因此，给定一组技术参数 (technology parameters)，DSENT 构建标准单元库 (standard cell library)，并利用该库为电气网络组件 (electrical network components)（如路由器 (router) 和中继链路 (repeated links)）构建模型。




## A. Transistor Models

We strive to rely on only a minimal set of technology parameters (a sample of which is shown in Table I) that captures the major characteristics of deep sub-100 nm technologies without diving into transistor modeling. Both interconnect and transistor properties are paramount at these nodes, as interconnect parasitics play an ever larger role due to poor scaling trends [25]. These parameters can be obtained and/or calibrated using ITRS roadmap projection tables for predictive technologies or characterized from SPICE models and process design kits when available.

> 
我们力求仅依赖一组最小的工艺参数 (technology parameters)（表 I 展示了其中一部分示例），这些参数能够捕捉100 nm以下深亚微米工艺技术 (deep sub-100 nm technologies) 的主要特征，而无需深入晶体管建模 (transistor modeling)。在这些工艺节点上，互连 (interconnect) 和晶体管 (transistor) 特性都至关重要，因为由于微缩趋势 (scaling trends) 不佳，互连寄生参数 (interconnect parasitics) 发挥着越来越大的作用 [25]。这些参数可利用针对预测性技术 (predictive technologies) 的 ITRS 路线图预测表 (ITRS roadmap projection tables) 获得和/或校准，或在可获得时通过 SPICE 模型 (SPICE models) 和工艺设计套件 (process design kits) 进行表征。




<table><tr><td>Process Parameters</td><td>45 nm SOI</td><td>11 nm TG</td></tr><tr><td>Nominal Supply Voltage $(V_{DD})$</td><td>1.0V</td><td>0.6V</td></tr><tr><td>Minimum Gate Width</td><td>150 nm</td><td>40 nm</td></tr><tr><td>Contacted Gate Pitch</td><td>200 nm</td><td>44 nm</td></tr><tr><td>Gate Capacitance / Width</td><td>1.0 fF/um</td><td>2.42 fF/um</td></tr><tr><td>Drain Capacitance / Width</td><td>0.6 fF/um</td><td>1.15 fF/um</td></tr><tr><td>Effective On Current / Width [24]</td><td>650 uA/um</td><td>738 uA/um</td></tr><tr><td>Single-transistor Off Current</td><td>200 nA/um</td><td>100 nA/um</td></tr><tr><td>Subthreshold Swing</td><td>100 mV/dec</td><td>80 mV/dec</td></tr><tr><td>DIBL</td><td>150 mV/V</td><td>125 mV/V</td></tr><tr><td>Interconnect Parameters</td><td>45 nm SOI</td><td>11 nm TG</td></tr><tr><td>Minimum Wire Width</td><td>150 nm</td><td>120 nm</td></tr><tr><td>Minimum Wire Spacing</td><td>150 nm</td><td>120 nm</td></tr><tr><td>Wire Resistance (Min Pitch)</td><td>0.700 Ω/um</td><td>0.837 Ω/um</td></tr><tr><td>Wire Capacitance (Min Pitch)</td><td>0.150 fF/um</td><td>0.167 fF/um</td></tr></table>

TABLE I: DSENT electrical parameters

> 
表 I：DSENT 电气参数 (electrical parameters)




Shown values are for NMOS transistors and the global wiring layer

> 
所示数值适用于NMOS晶体管和全局布线层




![Fig. 2: The DSENT framework with examples of network-related user-defined models.](images/fig02.jpg)

Fig. 2: The DSENT framework with examples of network-related user-defined models.

> 
图 2：DSENT 框架及与网络相关的用户定义模型示例。




![Fig. 3: Standard cell model generation and characterization. In this example, a NAND2 standard cell is generated.](images/fig03.jpg)

Fig. 3: Standard cell model generation and characterization. In this example, a NAND2 standard cell is generated.

> 
图 3：标准单元 (standard cell) 模型生成与特征化。在此示例中，生成了一个 NAND2 标准单元。




Currently, DSENT supports the $45\mathrm{\;nm},32\mathrm{\;nm},22\mathrm{\;nm},14\mathrm{\;nm}$ and $11\mathrm{\;nm}$ technology nodes. Technology parameters for the $45\mathrm{\;nm}$ node are extracted using SPICE models. Models for the $32\mathrm{\;nm}$ node and below are projected [26] using the virtual-source transport of [27] and the parasitic capacitance model of [28]. A switch from planar (bulk/SOI) to tri-gate transistors is made for the $14\mathrm{\;nm}$ and $11\mathrm{\;nm}$ nodes.

> 
目前，DSENT 支持 $45\mathrm{\;nm},32\mathrm{\;nm},22\mathrm{\;nm},14\mathrm{\;nm}$ 和 $11\mathrm{\;nm}$ 工艺节点 (technology nodes)。$45\mathrm{\;nm}$ 节点的工艺参数 (technology parameters) 使用 SPICE 模型提取。$32\mathrm{\;nm}$ 及以下节点的模型通过 [26] 预测，采用了 [27] 的虚拟源输运 (virtual-source transport) 和 [28] 的寄生电容模型 (parasitic capacitance model)。对于 $14\mathrm{\;nm}$ 和 $11\mathrm{\;nm}$ 节点，进行了从平面型 (planar)（体硅/SOI）晶体管到三栅晶体管 (tri-gate transistors) 的切换。




## B. Standard Cells

The standard-cell models (Figure 3) are portable across technologies, and the library is constructed at run-time based on design heuristics extrapolated from open-source libraries [29] and calibrated with commercial standard cells.

> 
标准单元 (standard cell) 模型（图 3）可跨工艺移植，该库是在运行时根据从开源库 [29] 外推得到的设计启发式规则构建的，并用商用标准单元进行了校准。




We begin by picking a global standard cell height, $H = \; H_{ex} + \alpha \cdot (1 + \beta) \cdot W_{\min}$ , where $\beta$ represents the P-to-N ratio, $W_{\min}$ is the minimum transistor width, and $H_{ex}$ is the extra height needed to fit in supply rails and diffusion separation. $\alpha$ is heuristically picked such that large (high driving strength) standard cells do not require an excessive number of transistor folds and small (low driving strength) cells do not waste too much active silicon area. For each standard cell, given a drive strength and function, we size transistors to match pull-up and pull-down strengths, folding if necessary. As lithography limitations at deep sub-100 nm force a fixed gate orientation and periodicity, the width of the cell is determined by the max of the number of NMOS or PMOS transistors multiplied by the contacted gate pitch, with an extra gate pitch added for separation between cells.

> 
我们首先选取一个全局标准单元高度 (global standard cell height)，$H = \; H_{ex} + \alpha \cdot (1 + \beta) \cdot W_{\min}$，其中 $\beta$ 表示 P 型与 N 型之比 (P-to-N ratio)，$W_{\min}$ 是最小晶体管宽度 (minimum transistor width)，而 $H_{ex}$ 是容纳电源轨 (supply rails) 与扩散区间隔 (diffusion separation) 所需的额外高度。$\alpha$ 通过启发式选取，使得大尺寸、即高驱动强度 (high driving strength) 的标准单元 (standard cell) 不需要过多的晶体管折叠 (transistor folds)，而小尺寸、即低驱动强度 (low driving strength) 的单元不会浪费过多有源硅面积 (active silicon area)。对于每个标准单元，在给定驱动强度 (drive strength) 与功能的情况下，我们调整晶体管尺寸以匹配上拉与下拉强度 (pull-up and pull-down strengths)，必要时进行折叠。由于深亚 100 nm 下的光刻限制 (lithography limitations) 迫使栅极取向与周期性 (gate orientation and periodicity) 固定，单元宽度由 NMOS 或 PMOS 晶体管数量的最大值乘以接触栅间距 (contacted gate pitch) 决定，并额外增加一个栅间距 (gate pitch) 用于单元间隔离 (separation between cells)。




## C. Delay Calculation and Timing Optimization

To allow models to scale with transistor performance and clock frequency targets, we apply a first-order delay estimation and timing optimization method. Using timing information in the standard cell models, chains of logic are mapped to stages of resistance-capacitance (RC) trees, shown in Figure 4a. An Elmore delay estimate $\lbrack30,31\rbrack$ between two points $i$ and $k$ can be formed by summing the product of each resistance and the total downstream capacitance it sees:

> 
为使模型能够随晶体管性能和时钟频率目标进行缩放，我们采用一阶延迟估计与时序优化方法。利用标准单元（standard cell）模型中的时序信息，将逻辑链映射为电阻电容（resistance-capacitance, RC）树的各级，如图4a所示。两个点 $i$ 与 $k$ 之间的埃尔莫尔（Elmore）延迟估计 $\lbrack30,31\rbrack$ 可通过将每个电阻与其所看到的总下游电容的乘积求和来构成：




$$
t_{d, i - k} = \ln (2) \cdot \mathop{\sum}\limits_{n = i}^k\mathop{\sum}\limits_{m = n}^{k}R_n \cdot C_m\tag{2}
$$

> 
$$
t_{d, i - k} = \ln (2) \cdot \mathop{\sum}\limits_{n = i}^k\mathop{\sum}\limits_{m = n}^{k}R_n \cdot C_m\tag{2}
$$




Note that any resistances or capacitances due to wiring parasitics is automatically factored along the way. If a register-to-register delay constraint, such as one imposed by the clock period, is not satisfied, timing optimization is required to meet the delay target. To this end, we employ a greedy incremental timing optimization algorithm. We start with the identification of a critical path. Next, we find a node to optimize to improve the delay on the path, namely, a small gate driving a large output load. Finally, we size up that node and repeat these three steps until the delay constraint is met or if we realize that it is not possible and give up. Our method optimizes for minimum energy given a delay requirement, as opposed to logical-effort based approaches employed by existing models $\lbrack18,32,33\rbrack$ , which optimize for minimum delay, oblivious to energy. Though lacking the rigorousness of timing optimization algorithms used by commercial hardware synthesis tools, our approach runs fast and performs well given its simplicity.

> 
注意，由布线寄生效应 (wiring parasitics) 引起的任何电阻 (resistance) 或电容 (capacitance) 都会在此过程中自动计入。如果不满足寄存器到寄存器延迟约束 (register-to-register delay constraint)（例如由时钟周期 (clock period) 施加的约束），则需要时序优化 (timing optimization) 以满足延迟目标 (delay target)。为此，我们采用贪心增量时序优化算法 (greedy incremental timing optimization algorithm)。首先识别关键路径 (critical path)。接下来，我们找到一个待优化的节点 (node) 以改善该路径上的延迟，即一个小尺寸门 (small gate) 驱动大输出负载 (large output load)。最后，我们增大该节点的尺寸，并重复这三个步骤，直到满足延迟约束，或意识到无法满足而放弃。我们的方法在给定延迟要求下优化最小能耗 (minimum energy)，而现有模型 $\lbrack18,32,33\rbrack$ 所采用的基于逻辑努力 (logical effort) 的方法则优化最小延迟，忽略能耗。尽管缺乏商业硬件综合工具 (commercial hardware synthesis tools) 所用时序优化算法的严谨性 (rigorousness)，但我们的方法运行快速，且鉴于其简单性表现良好。




## D. Expected Transitions

The primary source of data-dependent energy consumption in CMOS devices comes from the charging and discharging of transistor gate and wiring capacitances. For every transition of a node with capacitance $C$ to voltage $V$ , we dissipate an energy of $E = \frac{1}{2}C \cdot V^2$ . To calculate data-dependent power usage, we sum the energy dissipation of all such transitions multiplied by their frequency of occurrence, $P_{DD} = \sum C_i \cdot V_i^2 \cdot f_i$ . Node capacitance $C_i$ can be calculated for each model and, for digital logic, $V_i$ is the supply voltage. The frequency of occurrence, $f_i$ , however, is much more difficult to estimate accurately as it depends on the pattern of bits flowing through the logic. As event counts and signal information at the logic gate level are generally not available except through structural netlist simulation, DSENT uses a simplified expected transition probability model [34] to estimate the average frequency of switching events. Probabilities derived using this model are also used with state-dependent leakage in the standard cells to form more accurate leakage calculations.

> 
CMOS 器件中数据相关能耗 (data-dependent energy consumption) 的主要来源是晶体管栅极电容和布线电容的充电与放电。对于电容为 $C$ 的节点每次跃迁到电压 $V$，我们会耗散能量 $E = \frac{1}{2}C \cdot V^2$。为了计算数据相关功耗，我们将所有此类翻转的能量耗散乘以其发生频率后求和，$P_{DD} = \sum C_i \cdot V_i^2 \cdot f_i$。节点电容 $C_i$ 可以针对每个模型进行计算；对于数字逻辑，$V_i$ 是电源电压 (supply voltage)。然而，发生频率 $f_i$ 要准确估计则困难得多，因为它取决于流经逻辑的比特模式 (bit pattern)。由于逻辑门级的事件计数和信号信息通常无法获得（除非通过结构化网表仿真 (structural netlist simulation)），DSENT 使用简化的期望翻转概率模型 (expected transition probability model) [34] 来估计开关事件的平均频率。利用该模型得到的概率还会与标准单元中的状态相关漏电 (state-dependent leakage) 结合，以形成更准确的漏电计算。




![Fig. 4: DSENT's delay calculation and timing optimization framework. In (a), delay is estimated by mapping standard cells to sets of input capacitances and output drive resistances. Using these delay calculations, timing optimization in (b) may begin by incrementally sizing up cells until all delay constraints are met.](images/fig04.jpg)

Fig. 4: DSENT's delay calculation and timing optimization framework. In (a), delay is estimated by mapping standard cells to sets of input capacitances and output drive resistances. Using these delay calculations, timing optimization in (b) may begin by incrementally sizing up cells until all delay constraints are met.

> 
图 4：DSENT 的延迟计算与时序优化框架。在 (a) 中，延迟通过将标准单元 (standard cell) 映射为输入电容 (input capacitance) 与输出驱动电阻 (output drive resistance) 的集合来估计。利用这些延迟计算，(b) 中的时序优化 (timing optimization) 可以从逐步增大单元尺寸 (sizing up) 开始，直到满足所有延迟约束 (delay constraint)。




## E. Summary

DSENT models a technology-portable set of standard cells from which larger electrical components such as routers and networks are constructed. Given a delay or frequency constraint, DSENT applies (1) timing optimization to size gates for energy-optimality and (2) expected transition propagation to accurately gauge the power consumption. These features allow DSENT to outpace Orion in estimating electrical components and in projecting trends for future technology nodes.

> 
DSENT 对一组工艺可移植 (technology-portable) 的标准单元 (standard cell) 进行建模，并由此构建路由器 (router) 和网络等更大规模的电学组件。在给定延迟或频率约束的情况下，DSENT 会应用 (1) 时序优化 (timing optimization) 来调整门尺寸 (gate sizing) 以实现能量最优 (energy-optimality)，以及 (2) 期望跳变传播 (expected transition propagation) 来准确评估功耗 (power consumption)。这些特性使 DSENT 在估算电学组件以及预测未来工艺节点 (technology node) 的趋势方面超越 Orion。




## V. DSENT MODELS AND TOOLS FOR PHOTONICS

A complete on-chip photonic network consists of not only the photonic devices but also the electrical interface circuits and the tuning components, which are a significant fraction of the link energy cost. In this section we present how we model these components in DSENT.

> 
完整的片上光子网络 (on-chip photonic network) 不仅由光子器件 (photonic devices) 组成，还包括电接口电路 (electrical interface circuits) 和调谐组件 (tuning components)，这些部分在链路能量成本 (link energy cost) 中占据相当大的比例。在本节中，我们介绍如何在 DSENT 中对这些组件进行建模。




## A. Photonic Device Models

Similar to how it builds the electrical network model using standard cells, DSENT models a library of photonic devices necessary to build integrated photonic links. The library includes models for lasers, couplers, waveguides, ring resonators, modulators and detectors. The total laser power required at the laser source is the sum of the power needed by each photodetector after applying optical path losses:

> 
与使用标准单元 (standard cell) 构建电网络模型类似，DSENT 还对构建集成光子 (integrated photonic) 链路所必需的光子 (photonic) 器件库进行建模。该库包含针对激光器 (laser)、耦合器 (coupler)、波导 (waveguide)、微环谐振器 (ring resonator)、调制器 (modulator) 和探测器 (detector) 的模型。激光源 (laser source) 处所需的总激光功率，等于在计入光路损耗 (optical path loss) 之后每个光电探测器 (photodetector) 所需功率之和：




$$
P_{\text{ laser }} = \sum P_{\text{ sense }, i} \cdot 10^{\text{ loss }_i/10}\tag{3}
$$

> 
$$
P_{\text{ laser }} = \sum P_{\text{ sense }, i} \cdot 10^{\text{ loss }_i/10}\tag{3}
$$




where $P_{\text{ sense }, i}$ is the laser power required at photodetector $i$ and $loss_i$ is the loss to that photodetector, given in $\mathrm{dB}$ . Note that additional link signal integrity penalties (such as near-channel crosstalk) are lumped into $loss_i$ as well.

> 
其中 $P_{\text{ sense }, i}$ 是光电探测器 (photodetector) $i$ 处所需的激光器 (laser) 功率，而 $loss_i$ 是到该光电探测器的损耗 (loss)，以 $\mathrm{dB}$ 给出。注意，额外的链路信号完整性代价 (signal integrity penalties)（如邻近信道串扰 (near-channel crosstalk)）也被归入 $loss_i$ 中。




## B. Interface Circuitry

The main interface circuits responsible for electrical-to-optical and optical-to-electrical conversion are the modulator drivers and receivers. The properties of these circuits affect not only their power consumption, but also the performance of the optical devices they control and hence the laser power [12].

> 
负责电光转换与光电转换的主要接口电路是调制器驱动电路 (modulator driver) 和接收机 (receiver)。这些电路的特性不仅会影响其自身的功耗，还会影响它们所控制的光学器件的性能，进而影响激光器 (laser) 功率 [12]。




1) Modulator Driver: We adopt the device models of [12] for a carrier-depletion modulator. We first find the amount of charge $\Delta Q$ that must be depleted to reach a target extinction ratio, insertion loss, and data-rate. Using equations for a reverse-biased junction, we map this charge to a required reverse-biased drive voltage $(V_{RB})$ and calculate the effective capacitance using charge and drive voltage $C_{eff} = \Delta Q/V_{RB}$ . Based on the data-rate, we size a chain of buffers to drive $C_{eff}$ . The overall energy cost for a modulator driver can be expressed as:

> 
1) 调制器驱动电路 (Modulator Driver)：对于载流子耗尽型调制器 (carrier-depletion modulator)，我们采用文献[12]中的器件模型。我们首先确定达到目标消光比 (extinction ratio)、插入损耗 (insertion loss) 和数据速率 (data-rate) 所需耗尽的电荷量 $\Delta Q$。利用反向偏置结 (reverse-biased junction) 的方程，我们将该电荷量映射为所需的反向偏置驱动电压 $(V_{RB})$，并利用电荷量与驱动电压计算有效电容 $C_{eff} = \Delta Q/V_{RB}$。基于数据速率，我们确定驱动 $C_{eff}$ 的缓冲器链 (chain of buffers) 的尺寸。调制器驱动电路的总能耗可表示为：




$$
E_{\text{ driver }} = \frac{1}{\gamma}\Delta Q \cdot \max (V_{DD}, V_{RB}) + E_{\text{ buf }}(C_{eff}, f)\tag{4}
$$

> 
$$
E_{\text{ driver }} = \frac{1}{\gamma}\Delta Q \cdot \max (V_{DD}, V_{RB}) + E_{\text{ buf }}(C_{eff}, f)\tag{4}
$$




where $\gamma$ is the efficiency of generating a supply voltage of $V_{RB}$ and $E_{buf}(C_{eff}, f)$ is the energy consumed by the chain of buffers that are sized to drive $C_{eff}$ at a data-rate $f$ .

> 
其中，$\gamma$ 是产生电源电压 (supply voltage) 为 $V_{RB}$ 时的效率，$E_{buf}(C_{eff}, f)$ 是缓冲器链 (buffer chain) 所消耗的能量，该缓冲器链的尺寸经过选择，以便在数据速率 (data rate) 为 $f$ 时驱动 $C_{eff}$。




2) Receiver: We support both the TIA and integrating receiver topologies of [12]. For brevity, we focus the following discussion on the integrating receiver, which consists of a photodetector connected across the input terminals of a current sense-amplifier. Electrical power and area footprints of the sense-amplifier is calculated based on sense-amplifier sizing heuristics and scaled with technology, allowing calculation of switching power. To arrive at an expression for receiver sensitivity $(P_{\text{ sense }})$ , we begin with an abbreviated expression for the required voltage buildup necessary at the receiver sense amp's input terminal:

> 
2) 接收机 (Receiver)：我们支持 [12] 中的跨阻放大器 (TIA) 与积分型接收机 (integrating receiver) 两种拓扑。为简洁起见，以下讨论聚焦于积分型接收机，它由一个跨接在电流灵敏放大器 (current sense-amplifier) 输入端子两端的光电探测器 (photodetector) 组成。灵敏放大器的电功耗与面积开销根据灵敏放大器尺寸启发式方法计算，并随工艺缩放，从而可计算开关功耗。为得到接收机灵敏度 (receiver sensitivity) $(P_{\text{ sense }})$ 的表达式，我们从接收机灵敏放大器输入端所需电压建立量的简略表达式开始：




$$
V_d = v_s + v_{os} + v_m + \Phi (BER) \cdot \sqrt{\sum \sigma_n^2}\tag{5}
$$

> 
$$
V_d = v_s + v_{os} + v_m + \Phi (BER) \cdot \sqrt{\sum \sigma_n^2}\tag{5}
$$




which is the sum of the sense-amp minimum latching input swing $(v_s)$ , the sense-amp offset mismatch $(v_{os})$ , a voltage margin $(v_m)$ , and all Gaussian noise sources multiplied by the number of standard deviations corresponding to the receiver bit error rate. The required input can then be mapped to a required laser power requirement, $P_{\text{ sense }}$ at the photodetector:

> 
即灵敏放大器 (sense-amp) 的最小锁存输入摆幅 $(v_s)$、失调失配 $(v_{os})$、电压裕量 $(v_m)$，以及所有高斯噪声源 (Gaussian noise sources) 乘以与接收机误码率 (receiver bit error rate) 对应的标准差 (standard deviation) 倍数之和。随后，可将所需输入映射为光电探测器 (photodetector) 处所需的激光功率 (laser power) $P_{\text{ sense }}$：




$$
P_{\text{ sense }} = \frac{1}{R_{pd}} \cdot \frac{ER}{ER - 1} \cdot V_d \cdot C_{in} \cdot \frac{2 \cdot f}{1 - 2 \cdot f \cdot t_j}\tag{6}
$$

> 
$$
P_{\text{ sense }} = \frac{1}{R_{pd}} \cdot \frac{ER}{ER - 1} \cdot V_d \cdot C_{in} \cdot \frac{2 \cdot f}{1 - 2 \cdot f \cdot t_j}\tag{6}
$$




where $R_{pd}$ is the photodetector responsivity (in terms of amps/watt), $ER$ is the extinction ratio provided by the modulator, $C_{in}$ is the total parasitic capacitance present at the receiver input node, $f$ is the data rate of the receiver, and $t_j$ is the clock uncertainty. The factor of 2 stems from the assumption that the photodetector current is given only half the clock period to integrate; the sense-amp spends the other half in the precharge state.

> 
其中 $R_{pd}$ 是光电探测器响应度 (photodetector responsivity)（以安培/瓦特为单位），$ER$ 是调制器 (modulator) 提供的消光比 (extinction ratio)，$C_{in}$ 是接收机 (receiver) 输入节点处存在的总寄生电容 (parasitic capacitance)，$f$ 是接收机的数据速率 (data rate)，$t_j$ 是时钟不确定性 (clock uncertainty)。系数 2 源于如下假设：光电探测器 (photodetector) 电流只有半个时钟周期 (clock period) 可用于积分；灵敏放大器 (sense-amp) 在另一半时钟周期内处于预充电状态 (precharge state)。




3) Serializer and Deserializer: DSENT provides models for a standard-cell-based serializer and deserializer (SerDes) blocks, following a mux/de-mux-tree topology [35]. These blocks provide the flexibility to run links and cores at different data-rates, allowing for exploration of optimal data-rates for both electrical and optical links.

> 
3) 串行器与解串器 (Serializer and Deserializer)：DSENT 提供了基于标准单元 (standard-cell-based) 的串行器与解串器 (SerDes) 模块模型，其采用复用/解复用树拓扑 (mux/de-mux-tree topology) [35]。这些模块提供了灵活性，可使链路 (link) 与核心 (core) 以不同的数据速率 (data-rate) 运行，从而能够探索电链路与光链路的最优数据速率。




## C. Ring Tuning Models

An integrated WDM link relies upon ring resonators to perform channel selection. Sensitivity of ring resonances to ring dimensions and the index of refraction leaves them particularly vulnerable to process- and temperature-induced resonance mismatches $\lbrack36,37,38\rbrack$ , requiring active closed-loop tuning methods that add to system-wide power consumption [5]. In DSENT, we provide four models for four alternative ring tuning approaches [12]: full-thermal tuning, bit-reshuffled tuning, electrically-assisted tuning, and athermal tuning.

> 
集成波分复用 (WDM) 链路依赖微环谐振器 (ring resonator) 执行信道选择。微环谐振对微环尺寸和折射率 (index of refraction) 的敏感性使其特别容易受到工艺和温度引起的谐振失配 (resonance mismatch) 的影响 $\lbrack36,37,38\rbrack$，因此需要主动闭环调谐 (active closed-loop tuning) 方法，而这些方法会增加全系统功耗 [5]。在 DSENT 中，我们针对四种备选微环调谐 (ring tuning) 方法提供了四种模型 [12]：全热调谐 (full-thermal tuning)、比特重排调谐 (bit-reshuffled tuning)、电辅助调谐 (electrically-assisted tuning) 和无热调谐 (athermal tuning)。




Full-thermal tuning is the conventional method of heating using resistive heaters to align their resonances to the desired wavelengths. Ring heating power is considered non-data-dependent, as thermal tune-in and tune-out times are too slow to be performed on a per-flit or per-packet basis and thus must remain always-on. Bit-reshufflers provide freedom in the bit-positions that each ring is responsible for, allowing rings to tune to its closest wavelength instead of a fixed absolute wavelength. This reduces ring heating power at the cost of additional multiplexing logic. Electrically-assisted tuning uses the resonance detuning principle of carrier-depletion modulators to shift ring resonances. Electrically-tuned rings do not consume non-data-dependent ring heating power, but is limited in tuning range and requires bit-reshufflers to make an impact. Note that tuning distances too large to be tuned electrically can still be bridged using heaters at the cost of non-data-dependent heating power. Athermal tuning represents an ideal scenario in which rings are not sensitive to temperature and all process mismatches have been compensated for during postprocessing.

> 
全热调谐 (Full-thermal tuning) 是使用电阻加热器 (resistive heaters) 加热以使微环谐振对准目标波长的传统方法。微环加热功耗被视为非数据相关 (non-data-dependent) 的，因为热调谐的建立与撤销时间过慢，无法按微片 (flit) 或按分组 (packet) 执行，因此必须始终保持开启。比特重排器 (Bit-reshufflers) 为每个微环负责的比特位置提供灵活性，使微环能够调谐到其最接近的波长，而不是固定的绝对波长。这以额外的复用逻辑 (multiplexing logic) 为代价降低了微环加热功耗。电辅助调谐 (Electrically-assisted tuning) 利用载流子耗尽型调制器 (carrier-depletion modulators) 的谐振失谐原理来移动微环谐振。电调谐微环不消耗非数据相关的微环加热功耗，但其调谐范围有限，并且需要比特重排器才能发挥作用。注意，过大而无法进行电调谐的调谐距离仍可使用加热器来弥补，但代价是产生非数据相关的加热功耗。无热调谐 (Athermal tuning) 代表一种理想场景：微环对温度不敏感，且所有工艺失配均已在后处理 (postprocessing) 中得到补偿。




## D. Optical Link Optimization

Equations 4 and 6 suggest that both the modulator driver's energy cost and the laser power required at the photodetector depend on the specification of extinction ratio and insertion loss of the modulator on the link. This specification can be used to tradeoff power consumption of the modulator driver circuit with that of the laser. This is an optimization degree of freedom that DSENT takes advantage of, looping through different combinations to find one that results in the lowest overall power consumption.

> 
方程 4 和 6 表明，调制器驱动电路 (modulator driver) 的能量成本以及光电探测器 (photodetector) 处所需的激光器 (laser) 功率，均取决于链路上调制器的消光比 (extinction ratio) 和插入损耗 (insertion loss) 的规格。该规格可用于在调制器驱动电路与激光器的功耗之间进行权衡。这是 DSENT 所利用的一个优化自由度，它通过遍历不同组合来寻找能够实现最低总功耗的方案。




## E. Summary

DSENT provides models not only for optical devices but also for the electrical backend circuitry including modulator driver, receiver and ring tuning circuits. These models enable link optimization and reveal tradeoffs between optical and electrical components that previous tools and analysis could not accomplish using fixed numbers.

> 
DSENT 不仅为光学器件 (optical devices) 提供模型，还为电学后端电路 (electrical backend circuitry) 提供模型，包括调制器驱动电路 (modulator driver)、接收机 (receiver) 和微环调谐电路 (ring tuning circuits)。这些模型支持链路优化 (link optimization)，并揭示光学组件 (optical components) 与电学组件 (electrical components) 之间的权衡 (tradeoffs)，而以往的工具和分析使用固定数值无法实现这一点。




## VI. Model Validation

We validate DSENT results against SPICE simulations for a few electrical and optical models. For the receiver and modulator models, we compare against a few early prototypes available in literature (fabricated at different technology nodes) to show that our results are numerically within the right range. We also compare our router models with a post-place-and-route SPICE simulation of a textbook virtual channel router and with the estimates produced by Orion2.0 [22] at the $45\mathrm{\;nm}$ SOI technology node. To be fair, we also report the results obtained from a modified Orion2.0 where we replaced Orion2.0's original scaling factors with characterized parameters for the $45\mathrm{\;nm}$ SOI node and calibrated its standard cells with those used to calibrate DSENT. Overall, the DSENT results for electrical models are accurate (within 20%) compared to the SPICE simulation results. We note that the main source of inaccurate Orion2.0 results is from the inaccurate technology parameters, scaling factors, and standard cell sizing. The recalibrated Orion2.0 reports estimations at the same order of the SPICE results. The remaining discrepancy is partly due to insufficient modeling detail in its circuit models. For example, pipeline registers on the datapath and the multiplexers necessary for register-based buffers are not completely modeled by Orion2.0.

> 
我们针对若干电学与光学模型 (electrical and optical models)，将 DSENT 结果与 SPICE 仿真 (SPICE simulations) 进行验证。对于接收机 (receiver) 和调制器 (modulator) 模型，我们与文献中可获得的、在不同工艺节点 (technology nodes) 上制造的若干早期原型 (early prototypes) 进行比较，以表明我们的结果在数值上处于合理范围。我们还将我们的路由器 (router) 模型与教科书中的虚通道路由器 (virtual channel router) 的布局布线后 (post-place-and-route) SPICE 仿真结果，以及在 $45\mathrm{\;nm}$ SOI 工艺节点 (technology node) 下由 Orion2.0 [22] 产生的估计值进行比较。为公平起见，我们还报告了修改后的 Orion2.0 所获得的结果：我们将 Orion2.0 的原始缩放因子 (scaling factors) 替换为 $45\mathrm{\;nm}$ SOI 节点的表征参数 (characterized parameters)，并使用与校准 DSENT 相同的标准单元 (standard cells) 对其标准单元进行校准。总体而言，与 SPICE 仿真结果相比，DSENT 的电学模型 (electrical models) 结果准确（误差在 20% 以内）。我们注意到，Orion2.0 结果不准确的主要来源是不准确的工艺参数 (technology parameters)、缩放因子 (scaling factors) 和标准单元尺寸调整 (standard cell sizing)。重新校准后的 Orion2.0 报告的估计值与 SPICE 结果处于同一数量级 (same order)。剩余差异部分归因于其电路模型 (circuit models) 中建模细节 (modeling detail) 不足。例如，数据通路 (datapath) 上的流水线寄存器 (pipeline registers) 以及基于寄存器的缓冲区 (register-based buffers) 所需的多路选择器 (multiplexers) 未被 Orion2.0 完全建模。




## VII. EXAMPLE PHOTONIC NETWORK EVALUATION

Though photonic interconnects offer potential for improved network energy-efficiency, they are not without their drawbacks. In this section, we use DSENT to perform an energy-driven photonic network evaluation. We choose a 256-tile version of the 3-stage photonic clos network proposed by [5] as the network for these studies. Like [5], the core-to-ingress and egress-to-core links are electrical, whereas the ingress-to-middle and middle-to-egress links are photonic. The network configuration parameters are shown in Table III. While DSENT includes a broader selection of network models, we choose this topology because there is an electrical network that is logically equivalent (an electrical clos) and carries a reasonable balance of photonic and electrical components. To obtain network-level event counts with which to animate DSENT's physical models, we implement the clos network in Garnet [6] as part of the GEM5 [40] architecture simulator. Though the GEM5 simulator is primarily used to benchmark real applications, we assume a uniform random traffic pattern to capture network energy at specific loads. Given network event counts, DSENT takes a few seconds to generate an estimation.

> 
尽管光子互连 (photonic interconnects) 在提升网络能效 (energy-efficiency) 方面具有潜力，但它们并非没有缺点。在本节中，我们使用 DSENT 进行能量驱动的光子网络评估。我们选择 [5] 提出的 3 级光子 Clos 网络 (3-stage photonic clos network) 的 256 瓦片版本作为这些研究的网络。与 [5] 一样，核心到入口 (core-to-ingress) 和出口到核心 (egress-to-core) 链路是电链路，而入口到中间 (ingress-to-middle) 和中间到出口 (middle-to-egress) 链路是光子链路。网络配置参数如表 III 所示。虽然 DSENT 包含更广泛的网络模型选择，但我们选择此拓扑 (topology) 是因为存在一个逻辑等价的电网络（电 Clos），并且它承载了光子和电组件的合理平衡。为了获得用于驱动 DSENT 物理模型的网络级事件计数 (network-level event counts)，我们在 Garnet [6] 中实现了 Clos 网络，作为 GEM5 [40] 架构模拟器 (architecture simulator) 的一部分。尽管 GEM5 模拟器主要用于对真实应用进行基准测试，但我们假设均匀随机流量模式 (uniform random traffic pattern) 以捕获特定负载下的网络能量。给定网络事件计数，DSENT 只需几秒钟即可生成估计。




TABLE II: DSENT validation points.

> 
表 II：DSENT 验证点。




<table><tr><td colspan="2">Model</td><td>Ref. Point</td><td>Orion2.0</td><td>Orion2.0 (re-calibrated)</td><td>DSENT</td><td>Configuration</td></tr><tr><td colspan="2">Ring Modulator Driver (fJ/bit)</td><td>[39]-50</td><td>N/A</td><td>N/A</td><td>60.87 (21.74%)</td><td>11 Gb/s, ER = 10 dB, IL = 6 dB</td></tr><tr><td colspan="2">Receiver (fJ/bit)</td><td>[14]-52</td><td>N/A</td><td>N/A</td><td>43.02 (-14.0%)</td><td>3.5 Gb/s, 45 nm SOI</td></tr><tr><td rowspan="6">Router</td><td>Buffer (mW)</td><td>SPICE-6.93</td><td>34.4 (396%)</td><td>3.57 (-48.5%)</td><td>7.55 (8.94%)</td><td>- 6 input/output ports</td></tr><tr><td>Crossbar (mW)</td><td>SPICE-2.14</td><td>14.5 (578%)</td><td>1.26 (-41.1%)</td><td>2.06 (-3.74%)</td><td>- 64-bit flit width</td></tr><tr><td>Control (mW)</td><td>SPICE-0.75</td><td>1.39 (85.3%)</td><td>0.31 (-58.7%)</td><td>0.83 (10.7%)</td><td>- 8 VCs per port</td></tr><tr><td>Clock Dist. (mW)</td><td>SPICE-0.74</td><td>28.8 (3791%)</td><td>0.36 (-51.4%)</td><td>0.63 (-17.5%)</td><td>- 16 buffers per port</td></tr><tr><td>Total (mW)</td><td>SPICE-10.6</td><td>91.3 (761%)</td><td>5.56 (-47.5%)</td><td>11.2 (5.66%)</td><td>- 1 GHz clock frequency</td></tr><tr><td>Total Area (mm²)</td><td>Encounter-0.070</td><td>0.129 (84.3%)</td><td>0.067 (-4.29%)</td><td>0.062 (-11.2%)</td><td>- 0.16 flit injection rate</td></tr></table>

TABLE III: Network Configuration

> 
表 III：网络配置 (Network Configuration)




<table><tr><td>Network Configuration</td><td>Values</td></tr><tr><td>Number of tiles</td><td>256</td></tr><tr><td>Chip area (divided equally amongst tiles)</td><td>$400\mathrm{\;mm}^2$</td></tr><tr><td>Packet length</td><td>80 Bytes</td></tr><tr><td>Flit width</td><td>128 bits</td></tr><tr><td>Core frequency</td><td>2 GHz</td></tr><tr><td>Clos configuration $(\mathrm{m},\mathrm{n},\mathrm{r})$</td><td>16, 16, 16</td></tr><tr><td>Link latency</td><td>2 cycles</td></tr><tr><td>Link throughput</td><td>128 bits/core-cycle</td></tr><tr><td>Router Configuration</td><td>Values</td></tr><tr><td>Number pipelines stages</td><td>3</td></tr><tr><td>Number virtual channels (VC)</td><td>4</td></tr><tr><td>Number buffers per VC</td><td>4</td></tr></table>

TABLE IV: Default Technology Parameters

> 
表 IV：默认工艺参数




<table><tr><td>Technology Parameters</td><td>Default Values</td></tr><tr><td>Process technology</td><td>11 nm TG</td></tr><tr><td>Optical link data-rate</td><td>2 Gb/s</td></tr><tr><td>Laser efficiency</td><td>0.25</td></tr><tr><td>Coupler loss</td><td>2 dB</td></tr><tr><td>Waveguide loss</td><td>1 dB/cm</td></tr><tr><td>Ring drop loss</td><td>1 dB</td></tr><tr><td>Ring through loss</td><td>0.01 dB</td></tr><tr><td>Modulator loss (optimized)</td><td>0.01-10.0 dB</td></tr><tr><td>Modulator extinction (optimized)</td><td>0.01-10.0 dB</td></tr><tr><td>Photodetector Capacitance</td><td>5 fF</td></tr><tr><td>Link bit error rate</td><td>$10^{-15}$</td></tr><tr><td>Ring tuning model</td><td>Bit-Reshuffled [12, 41]</td></tr><tr><td>Ring heating efficiency</td><td>100 K/mW</td></tr></table>

In the following studies, we investigate the impact of different circuit and technology assumptions using energy cost per bit delivered by the network as our evaluation metric. Unless otherwise stated, the default parameters set in Table IV are used. The parameters we sweep are organized by section in Table V.

> 
在以下研究中，我们以网络传递每比特的能量成本作为评估指标，考察不同电路与技术假设的影响。除非另有说明，均使用表 IV 中设置的默认参数。我们扫描的参数按章节整理于表 V 中。




TABLE V: Sweep Parameters Organized by Section

> 
表 V：按章节组织的扫描参数 (sweep parameters)




<table><tr><td>Section</td><td>Sweep Parameter</td><td>Sweep Range</td></tr><tr><td>VII-A</td><td>Electrical Process</td><td>45 nm SOI, 11 nm Tri-Gate</td></tr><tr><td rowspan="2">VII-B</td><td>Waveguide Loss</td><td>0.0-2.5 dB</td></tr><tr><td>Ring Heating Efficiency</td><td>10-400 K/mW</td></tr><tr><td rowspan="2">VII-C</td><td>Tuning Model</td><td>Full-Thermal, <br> Bit-Reshuffled [12, 41], Electrically-Assisted [12]</td></tr><tr><td>Link Data-Rate</td><td>2-32 Gb/s per $\lambda$</td></tr></table>

## A. Scaling Electrical Technology and Utilization Tradeoff

We first compare the photonic clos network with an electrical equivalent, where all photonic links are replaced with electrical links of equal latency and throughput (128 wires, each at $2\mathrm{GHz}$ ). We perform this comparison at the $45\mathrm{\;nm}$ SOI and $11\mathrm{\;nm}$ Tri-Gate technology nodes, representing present and future electrical technology scenarios, respectively. Energy per bit is plotted as a function of achieved network throughput (utilization) and a breakdown of the energy consumption at three specific throughputs is shown in Figure 5.

> 
我们首先将光子 Clos 网络 (photonic Clos network) 与电气等效网络 (electrical equivalent) 进行比较，其中所有光子链路 (photonic link) 均被替换为具有相同延迟 (latency) 和吞吐率 (throughput) 的电气链路（128 根导线 (wire)，每根 $2\mathrm{GHz}$）。我们在 $45\mathrm{\;nm}$ 绝缘体上硅 (SOI) 和 $11\mathrm{\;nm}$ 三栅 (Tri-Gate) 工艺节点 (technology node) 下进行这一比较，分别代表当前和未来的电气技术场景。每比特能耗 (energy per bit) 被绘制为已实现网络吞吐率 (throughput)（利用率 (utilization)）的函数，图 5 显示了在三个特定吞吐率下的能耗 (energy consumption) 分解。




Note that in all configurations, the energy per bit rises sharply at low network utilizations, as non-data-dependent (NDD) power consumption (leakage, un-gated clocks, etc.) is amortized across fewer sent bits. This trend is more prominent in the photonic clos as opposed to the electrical clos due to a significantly higher NDD power stemming from the need to perform ring thermal tuning and to power the laser. As a result, the electrical clos becomes energy-optimal at low utilizations (Figure 5b). The photonic clos presents smaller data-dependent (DD) switching costs, however, and thus performs more efficiently at high utilization (Figure 5d).

> 
需要注意的是，在所有配置中，每比特能量 (energy per bit) 在网络利用率 (network utilization) 较低时都会急剧上升，因为非数据相关 (non-data-dependent, NDD) 功耗（漏电、未门控时钟等）被分摊到更少的发送比特上。由于需要进行微环热调谐 (ring thermal tuning) 并为激光器 (laser) 供电，NDD 功耗显著更高，因此这一趋势在光子 Clos 网络 (photonic Clos) 中比在电 Clos 网络 (electrical Clos) 中更为明显。结果，电 Clos 网络在低利用率下成为能量最优 (energy-optimal)（图 5b）。然而，光子 Clos 网络具有更小的数据相关 (data-dependent, DD) 开关成本 (switching costs)，因此在利用率较高时表现得更高效（图 5d）。




Comparing $45\mathrm{\;nm}$ and $11\mathrm{\;nm}$ , it is apparent that both photonic and electrical clos networks benefit significantly from electrical scaling, as routers and logic become cheaper. Though wiring capacitance scales slowly with technology, link energies still scale due to a smaller supply voltage at $11\mathrm{\;nm}(0.6\mathrm{\;V})$ . Laser and thermal tuning cost, however, scale marginally, if at all, allowing the electrical clos implementation to benefit more. In the $11\mathrm{\;nm}$ scenario, the electrical clos is more efficient up to roughly half network of the saturation throughput. As networks are provisioned to not operate at high throughputs where contention delays are significant, energy efficiency at lower utilizations is critical.

> 
比较 $45\mathrm{\;nm}$ 与 $11\mathrm{\;nm}$ 时，可以明显看出，光子 (photonic) Clos 网络和电 (electrical) Clos 网络都显著受益于电学缩放 (electrical scaling)，因为路由器 (router) 与逻辑电路 (logic) 变得更便宜。尽管布线电容 (wiring capacitance) 随工艺缩放较慢，但由于 $11\mathrm{\;nm}(0.6\mathrm{\;V})$ 下电源电压 (supply voltage) 更低，链路能耗 (link energy) 仍会缩放。然而，激光器 (laser) 与热调谐 (thermal tuning) 成本即使会缩放也幅度很小，从而使电 Clos 实现方案获益更多。在 $11\mathrm{\;nm}$ 场景下，电 Clos 在吞吐率达到约网络饱和吞吐率 (saturation throughput) 的一半之前都更高效。由于网络在配置时不会运行在竞争延迟 (contention delay) 显著的高吞吐率下，较低利用率 (utilization) 下的能效 (energy efficiency) 至关重要。




## B. Photonics Parameter Scaling

For photonics to remain competitive with electrical alternatives at the $11\mathrm{\;nm}$ node and beyond, photonic links must similarly scale. The non-data-dependent laser and tuning power as particularly problematic, as they are consumed even when links are used sporadically.

> 
为使光子技术（photonics）在 $11\mathrm{\;nm}$ 节点及更先进节点上仍能与电学替代方案（electrical alternatives）保持竞争力，光子链路（photonic links）也必须相应地按比例微缩。非数据相关（non-data-dependent）的激光器（laser）功耗与调谐（tuning）功耗尤其成问题，因为即使链路（links）只是偶尔使用，这部分功耗也会被消耗。




![Fig. 5: Comparison of network energy per bit vs network throughput (a) and the energy per bit breakdown at various throughputs (b-d) for the electrical clos (EClos) and photonic clos (PClos) at both the 45nm and 11nm technology nodes. Utilization is plotted up to the point where the network saturates (defined as when the latency reaches $3 \times$ the zero-load latency.](images/fig05.jpg)

Fig. 5: Comparison of network energy per bit vs network throughput (a) and the energy per bit breakdown at various throughputs (b-d) for the electrical clos (EClos) and photonic clos (PClos) at both the 45nm and 11nm technology nodes. Utilization is plotted up to the point where the network saturates (defined as when the latency reaches $3 \times$ the zero-load latency.

> 
图 5：在 45nm 和 11nm 两种工艺节点 (technology node) 下，电 Clos (EClos) 与光子 Clos (PClos) 的每比特网络能耗 (network energy per bit) 随网络吞吐率 (network throughput) 变化的比较 (a)，以及在不同吞吐率下的每比特能耗分解 (b-d)。利用率 (utilization) 绘制至网络达到饱和 (saturate) 的点（定义为延迟 (latency) 达到零负载延迟 (zero-load latency) 的 $3 \times$ 时）。




![Fig. 6: Sensitivity of the photonic clos network to a few select technology parameters. All plots assume the 11 nm electrical technology model.](images/fig06.jpg)

(b) Sensitivity to heating efficiency. Energy per bit vs throughput (left) and energy per bit breakdown at $16\mathrm{Tb}/\mathrm{s}$ throughput (right)

> 
(b) 对加热效率 (heating efficiency) 的敏感性。每比特能耗 (energy per bit) 与吞吐率的关系（左）以及 $16\mathrm{Tb}/\mathrm{s}$ 吞吐率下的每比特能耗分解（右）




Fig. 6: Sensitivity of the photonic clos network to a few select technology parameters. All plots assume the 11 nm electrical technology model.

> 
图6：光子Clos网络对若干选定技术参数的敏感度。所有图均假设采用11 nm电学技术模型。




In Figure 6, we evaluate the sensitivity of the photonic clos to waveguide loss and ring heating efficiencies, which affect laser and tuning costs. We see that our initial loss assumption of $1\mathrm{\;dB}/\mathrm{cm}$ brings the photonic clos quite close to the ideal $(0\mathrm{\;dB}/\mathrm{cm})$ and the network could tolerate up to around $1.5\mathrm{\;dB}/\mathrm{cm}$ before laser power grows out of proportion. Ring tuning power will also fall with better heating efficiency. However, it is not clear whether a $400\mathrm{\;K}/\mathrm{mW}$ efficiency is physically realizable and it is necessary to consider potential alternatives.

> 
在图6中，我们评估了光子 Clos (photonic clos) 对波导损耗 (waveguide loss) 和微环加热效率 (ring heating efficiency) 的敏感性，这些因素会影响激光器与调谐成本 (laser and tuning costs)。我们发现，初始损耗假设为 $1\mathrm{\;dB}/\mathrm{cm}$ 时，光子 Clos 已相当接近理想情况 $(0\mathrm{\;dB}/\mathrm{cm})$，并且在激光器功率 (laser power) 过度增长之前，网络可容忍高达约 $1.5\mathrm{\;dB}/\mathrm{cm}$ 的损耗。随着加热效率的提高，微环调谐功耗 (ring tuning power) 也会下降。然而，$400\mathrm{\;K}/\mathrm{mW}$ 的效率是否物理上可实现尚不明确，并且有必要考虑潜在的替代方案。




## C. Thermal Tuning and Data-Rate

Per wavelength data-rate of an optical link is a particularly interesting degree of freedom that network designers have control over. Given a fixed bandwidth that the link is responsible for, an increase in data-rate per wavelength means a decrease in the number of WDM wavelengths required to support the throughput. This affects the number of ring resonators and, as such, can impact the tuning power.

> 
光链路的每波长数据速率 (per wavelength data-rate) 是网络设计者可以控制的一个特别值得关注的自由度 (degree of freedom)。在链路负责固定带宽 (bandwidth) 的前提下，每波长数据速率的提升意味着支撑该吞吐率 (throughput) 所需的 WDM 波长数量减少。这会影响微环谐振器 (ring resonator) 的数量，并因此可能对调谐功耗 (tuning power) 产生影响。




Under the more conservative full-thermal (no bit-reshuffling) tuning scenario (Figure 7a), the energy spent on ring heating is dominant and will scale proportionally with the number of WDM channels (and thus inversely with per wavelength data-rate). Modulator and receiver energies, however, grow with data-rate as a result of more aggressive circuits. Laser energy cost per bit grows with data-rates due to a relaxation of modulator insertion loss/extinction ratios as well as clock uncertainty becoming a larger fraction of the receiver evaluation time. Routers and electrical links remain the same, though a small fraction of energy is consumed for serialization/deserialization (SerDes) at the optical link interface. These trends result in an optimal data-rate between $8 - 16\mathrm{\;Gb}/\mathrm{s}$ , where ring tuning power is balanced with other sources of energy consumption, given the full-thermal tuning scenario.

> 
在更保守的全热调谐（full-thermal tuning）场景（无比特重排（bit-reshuffling））（图7a）下，用于微环加热（ring heating）的能量占主导，并将与波分复用（WDM）通道数成正比扩展（因而与每波长数据速率成反比）。然而，调制器（modulator）和接收机（receiver）的能量会随数据速率增长，这是因为电路更为激进。由于调制器插入损耗（insertion loss）/消光比（extinction ratio）的放宽，以及时钟不确定性（clock uncertainty）在接收机评估时间中所占比例变大，每比特激光器（laser）能量成本随数据速率增长。路由器（router）和电链路（electrical links）保持不变，不过在光链路接口处有一小部分能量消耗于串行化/解串行化（serialization/deserialization，SerDes）。这些趋势导致最佳数据速率处于 $8 - 16\mathrm{\;Gb}/\mathrm{s}$ 之间；在给定全热调谐场景下，此时微环调谐功耗（ring tuning power）与其他能量消耗来源达到平衡。




![Fig. 7: A comparison of three thermal-tuning strategies discussed in Section V-C. Link data-rate is used as a degree of freedom to balance tuning power with other sources of power consumption. Since the throughput of each link is 128 bits/core-cycle at a 2GHz core clock, a data-rate of 2, 4, 8, 16, 32 Gb/s per wavelength $(\lambda)$ implies 128,64,32,16,8 wavelengths per link, respectively. All energy breakdowns are shown for half of saturation throughput (16.5 Tbls.](images/fig07.jpg)

Fig. 7: A comparison of three thermal-tuning strategies discussed in Section V-C. Link data-rate is used as a degree of freedom to balance tuning power with other sources of power consumption. Since the throughput of each link is 128 bits/core-cycle at a 2GHz core clock, a data-rate of 2, 4, 8, 16, 32 Gb/s per wavelength $(\lambda)$ implies 128,64,32,16,8 wavelengths per link, respectively. All energy breakdowns are shown for half of saturation throughput (16.5 Tbls.

> 
图 7：第 V-C 节中讨论的三种热调谐策略 (thermal-tuning strategies) 的比较。链路数据速率 (link data-rate) 被用作一个自由度，以平衡调谐功耗 (tuning power) 与其他功耗 (power consumption) 来源。由于每条链路在 2GHz 核心时钟 (core clock) 下的吞吐率 (throughput) 为 128 比特/核心周期，因此每个波长 $(\lambda)$ 的数据速率 (data-rate) 分别为 2、4、8、16、32 Gb/s 时，意味着每条链路分别有 128、64、32、16、8 个波长。所有能耗分解 (energy breakdowns) 均针对饱和吞吐率 (saturation throughput) 的一半（16.5 Tbls.




This trend is no longer true once bit-reshuffling (the default scenario we assumed for Sections VII-A and VII-B) is considered, shown in Figure 7b. Following the discussion in V-C, a bit-reshuffler gives rings freedom in the channels they are allowed to tune to. At higher data-rates, there are fewer WDM channels and hence rings that require tuning. However, the channel-to-channel separation (in wavelength) is also greater. Given the presence of random process variations, sparser channels means each ring requires, on average, more heating in order to align its resonance to a channel. These two effects cancel each other out. Since the bit-reshuffler logic itself consumes very little power at the $11\mathrm{\;nm}$ node, ring tuning costs are small and remain relatively flat with data-rate.

> 
一旦考虑比特重排 (bit-reshuffling)（我们在第 VII-A 和 VII-B 节中假设的默认场景），如图 7b 所示，这一趋势便不再成立。按照第 V-C 节中的讨论，比特重排器 (bit-reshuffler) 使微环 (ring) 在其可调谐到的通道上具有自由度。在更高的数据速率下，波分复用 (WDM) 通道更少，因此需要调谐的微环也更少。然而，通道间（波长）间隔也更大。鉴于存在随机工艺偏差 (random process variations)，更稀疏的通道意味着每个微环平均需要更多加热，才能将其谐振对齐到某个通道。这两种效应相互抵消。由于比特重排器逻辑本身在 $11\mathrm{\;nm}$ 节点处消耗的功耗非常小，微环调谐成本较低，并随数据速率保持相对平稳。




If electrical-assistance is used (Figure 7c), tuning power favors high WDM channel counts (low data-rates). This is a consequence of the limited resonance shift range that carrier-depletion-based electrical tuners can achieve. At high WDM channel counts where channel spacing is dense, rings can align themselves to a channel by electrically biasing the depletion-based tuner without a need to power up expensive heaters. By contrast, when channels are sparse, ring resonances will often have to be moved a distance too far for the depletion tuner to cover and costly heaters must be used to bridge the distance. As such, the lowest data-rate, $2\mathrm{\;Gb}/\mathrm{s}$ per wavelength, is optimal under this scenario. A well-designed electrically-assisted tuning system could completely eliminate non-data-dependent tuning power. Hence, it is a promising alternative to aggressive optimization of ring heating efficiencies.

> 
如果使用电辅助 (electrical-assistance)（图 7c），调谐功耗有利于高波分复用 (WDM) 通道数（低数据速率）。这是基于载流子耗尽的电调谐器 (carrier-depletion-based electrical tuner) 所能实现的谐振偏移范围有限的结果。在通道间隔密集的高 WDM 通道数下，微环可通过向基于载流子耗尽的调谐器施加电偏置来对准某个通道，而无需启动昂贵的加热器 (heater)。相比之下，当通道稀疏时，微环谐振往往需要移动的距离超出耗尽型调谐器的覆盖范围，必须使用昂贵的加热器来跨越该距离。因此，在该场景下，最低数据速率（每波长 $2\mathrm{\;Gb}/\mathrm{s}$）是最优的。设计良好的电辅助调谐系统可以完全消除非数据相关调谐功耗 (non-data-dependent tuning power)。因此，它是激进优化微环加热效率 (ring heating efficiency) 的一种有前景的替代方案。




## VIII. CONCLUSION

Integrated photonic interconnects is an attractive interconnect technology for future manycore architectures. Though it promises significant advantages over electrical technology, evaluation of photonics in existing proposals have relied upon significant simplifications. To bring additional insight into the dynamic behavior of these active components, we developed a new tool - DSENT - to capture the interactions between photonics and electronics. By introducing standard-cell-based electrical models and interface circuit models, we complete the connection between photonic devices and the rest of the opto-electrical network. Using our tool, we show that the energy-efficiency of a photonic NoC is poor at lower utilizations due to non-data-dependent laser and tuning power. These two components do not scale with electrical process technology and, in the case of thermal tuning, limited in photonics scaling potential. Using DSENT's tuning models, we show that an electrically-assisted tuning scheme can eliminate non-data-dependent ring heating power for an NoC, significantly lowering the overhead of photonics and improve network energy efficiency. We will be releasing DSENT open-source [42].

> 
集成光子互连 (integrated photonic interconnects) 是面向未来众核 (manycore) 架构的一种有吸引力的互连技术。尽管相比电互连技术 (electrical technology) 有望带来显著优势，但现有提案中对光子技术 (photonics) 的评估仍依赖于大幅简化。为了进一步洞察这些有源组件 (active components) 的动态行为，我们开发了一个新工具——DSENT——以刻画光子与电子部分之间的相互作用。通过引入基于标准单元 (standard cell) 的电学模型和接口电路模型，我们补全了光子器件与光电网络 (opto-electrical network) 其余部分之间的连接。利用该工具，我们表明：在较低利用率 (utilization) 下，光子片上网络 (photonic NoC) 的能量效率较差，原因在于非数据相关 (non-data-dependent) 的激光器和调谐功耗。这两部分不会随电学工艺技术 (electrical process technology) 而缩放；对于热调谐 (thermal tuning) 而言，其在光子缩放潜力方面也受限。借助 DSENT 的调谐模型，我们表明电辅助调谐方案 (electrically-assisted tuning scheme) 可以消除片上网络 (NoC) 中非数据相关的微环加热 (ring heating) 功耗，显著降低光子技术的开销并提升网络能量效率。我们将开源发布 DSENT [42]。




## ACKNOWLEDGMENT

The authors would like to thank the Integrated Photonics teams at both University of Colorado, Boulder and MIT. This work was supported in part by DARPA, NSF, FCRP, MARCO IFC, SMART LEES, Trusted Foundry, Intel, APIC, MIT CICS, and NSERC.

> 
作者谨向科罗拉多大学博尔德分校 (University of Colorado, Boulder) 和麻省理工学院 (MIT) 的集成光子 (Integrated Photonics) 团队致谢。本工作部分得到 DARPA、NSF、FCRP、MARCO IFC、SMART LEES、Trusted Foundry、Intel、APIC、MIT CICS 和 NSERC 的支持。




## REFERENCES

[1] S. Beamer et al., "Re-architecting DRAM memory systems with monolithically integrated silicon photonics," in ISCA, 2010.

> 
[1] S. Beamer 等，“采用单片集成硅光子的 DRAM 存储系统重构，” 载于 ISCA，2010。




[2] G. Kurian et al., "ATAC: A 1000-core cache-coherent processor with on-chip optical network," in PACT, 2010.

> 
[2] G. Kurian 等，〈ATAC：一种带片上光网络 (on-chip optical network) 的 1000 核缓存一致性 (cache-coherent) 处理器〉，载于 PACT，2010。




[3] Y. Pan et al., "Firefly: Illuminating on-chip networks with nanophoton-ics," ISCA, 2009.

> 
[3] Y. Pan 等，“Firefly：以纳米光子学点亮片上网络，”ISCA，2009。




[4] D. Vantrease et al., "Corona: System implications of emerging nano-photonic technology," in ISCA, 2008.

> 
[4] D. Vantrease 等，〈Corona：新兴纳米光子技术的系统影响〉，载于 ISCA，2008。




[5] A. Joshi et al., "Silicon-photonic clos networks for global on-chip communication," in NOCS, 2009.

> 
[5] A. Joshi 等，〈面向全局片上通信的硅光子 (silicon-photonic) Clos 网络〉，载于 NOCS，2009。




[6] N. Agarwal et al., "GARNET: A detailed on-chip network model inside a full-system simulator," in ISPASS, 2009, pp. 33-42.

> 
[6] N. Agarwal 等，“GARNET：全系统模拟器 (full-system simulator) 内的详细片上网络 (on-chip network) 模型”，载于 ISPASS，2009，第 33-42 页。




[7] J. E. Miller et al., "Graphite: A distributed parallel simulator for multicores," in HPCA, 2010.

> 
[7] J. E. Miller 等，“Graphite：一种面向多核 (multicores) 的分布式并行模拟器 (simulator)，” 载于 HPCA，2010。




[8] G. Kurian et al., "Cross-layer energy and performance evaluation of a nanophotonic manycore processor system using real application workloads," in IPDPS, 2012.

> 
[8] G. Kurian 等，“使用真实应用工作负载的纳米光子（nanophotonic）众核（manycore）处理器系统的跨层（cross-layer）能耗与性能评估”，载于 IPDPS，2012。




[9] D. Taillaert et al., "Compact efficient broadband grating coupler for silicon-on-insulator waveguides," OL, vol. 29, no. 23, pp. 2749-2751, 2004.

> 
[9] D. Taillaert 等人，“用于绝缘体上硅波导的紧凑高效宽带光栅耦合器 (grating coupler)，” OL，第 29 卷，第 23 期，第 2749-2751 页，2004 年。




[10] J. Liu et al., "Ge-on-si laser operating at room temperature," OL, vol. 35, no. 5, pp. 679-681, 2010.

> 
[10] J. Liu 等人，“室温下工作的硅基锗 (Ge-on-Si) 激光器”，《光学快报》(OL)，第 35 卷，第 5 期，第 679-681 页，2010 年。




[11] "Intel hybrid silicon laser," Website, http://techresearch.intel.com/ProjectDetails.aspx?Id=149.

> 
[11] “英特尔混合硅激光器 (Intel hybrid silicon laser),” 网站 (Website), http://techresearch.intel.com/ProjectDetails.aspx?Id=149.




[12] M. Georgas et al., "Addressing link-level design tradeoffs for integrated photonic interconnects," in CICC, 2011.

> 
[12] M. Georgas 等，“解决集成光子互连 (integrated photonic interconnects) 的链路级设计权衡 (link-level design tradeoffs)，”载于 CICC，2011。




[13] C. Pollock and M. Lipson, Integrated Optics. Springer, 2003.

> 
[13] C. Pollock and M. Lipson, Integrated Optics. Springer, 2003.




[14] M. Georgas et al., "A monolithically-integrated optical receiver in standard 45-nm soi," in ESSCIRC, 2011.

> 
[14] M. Georgas 等，“标准 45 纳米 SOI 工艺中的单片集成光接收机 (monolithically-integrated optical receiver)”，载于 ESSCIRC，2011。




[15] M. J. Cianchetti et al., "Phastlane: a rapid transit optical routing network," in ISCA, 2009.

> 
[15] M. J. Cianchetti 等人，“Phastlane: a rapid transit optical routing network”，载于 ISCA，2009 年。




[16] G. Hendry et al., "Circuit-switched memory access in photonic interconnection networks for high-performance embedded computing," in ICS, 2010.

> 
[16] G. Hendry 等，〈高性能嵌入式计算 (high-performance embedded computing) 中光子互连网络 (photonic interconnection network) 的电路交换 (circuit-switched) 存储器访问 (memory access)〉，ICS，2010。




[17] A. A. Chien, "A cost and speed model for k-any n-cube wormhole routers," in HOTI, 1993.

> 
[17] A. A. Chien，“k-any n-cube 虫孔路由器 (wormhole router) 的成本与速度模型 (cost and speed model)，”载于 HOTI，1993。




[18] L.-S. Peh and W. J. Dally, "A delay model and speculative architecture for pipelined routers," in HPCA, 2001.

> 
[18] L.-S. Peh 与 W. J. Dally，《流水线路由器的延迟模型与推测架构 (A delay model and speculative architecture for pipelined routers)》，载于 HPCA，2001。




[19] H. Wang et al., "Orion: A power-performance simulator for interconnection networks," in MICRO, 2002.

> 
[19] H. Wang 等， “Orion: A power-performance simulator for interconnection networks，” 载于 MICRO，2002。




[20] N. Banerjee et al., "A power and performance model for network-on-chip architectures," in DATE, 2004.

> 
[20] N. Banerjee 等，“一种片上网络 (network-on-chip) 架构的功耗与性能模型”，载于 DATE，2004。




[21] J. Balfour and W. J. Dally, "Design tradeoffs for tiled CMP on-chip networks," in ICS, 2006.

> 
[21] J. Balfour and W. J. Dally，《分块式 (tiled) 芯片多处理器 (CMP) 片上网络的设​​计权衡 (Design tradeoffs for tiled CMP on-chip networks)》，载于 ICS，2006年。




[22] A. Kahng et al., "ORION 2.0: A fast and accurate NoC power and area model for early-stage design space exploration," in DATE, 2009.

> 
[22] A. Kahng 等，〈ORION 2.0：一种用于早期设计空间探索 (design space exploration) 的快速且准确的片上网络 (NoC) 功耗与面积模型〉，载于 DATE，2009 年。




[23] J. Chan et al., "PhoenixSim: a simulator for physical-layer analysis of chip-scale photonic interconnection networks," in DATE, 2010.

> 
[23] J. Chan et al., “PhoenixSim: a simulator for physical-layer analysis of chip-scale photonic interconnection networks,” in DATE, 2010.




[24] M. H. Na et al., "The effective drive current in CMOS inverters," in IEDM, 2002.

> 
[24] M. H. Na 等，“CMOS 反相器 (inverter) 中的有效驱动电流 (effective drive current)，” 载于 IEDM，2002。




[25] D. C. Pham et al., "Overview of the architecture, circuit design, and physical implementation of a first-generation cell processor," JSSC, vol. 41, no. 1, pp. 179-196, 2006.

> 
[25] D. C. Pham 等人，“第一代 Cell 处理器 (first-generation cell processor) 的架构 (architecture)、电路设计 (circuit design) 与物理实现 (physical implementation) 概述”，JSSC，第 41 卷，第 1 期，第 179-196 页，2006 年。




[26] A. Khakifirooz and D. Antoniadis, "MOSFET performance scaling - part II: Future directions," ITED, vol. 55, no. 6, pp. 1401-1408, 2008.

> 
[26] A. Khakifirooz and D. Antoniadis, "MOSFET performance scaling - part II: Future directions," ITED, vol. 55, no. 6, pp. 1401-1408, 2008.




[27] A. Khakifirooz et al., "A simple semiempirical short-channel MOSFET current-voltage model continuous across all regions of operation and employing only physical parameters," ITED, vol. 56, no. 8, pp. 1674 -1680, 2009.

> 
[27] A. Khakifirooz 等，“一种简单的半经验短沟道 MOSFET 电流-电压模型，在所有工作区连续且仅使用物理参数，” ITED，第 56 卷，第 8 期，第 1674 -1680 页，2009 年。




[28] L. Wei et al., "Parasitic capacitances: Analytical models and impact on circuit-level performance," ITED, vol. 58, no. 5, pp. 1361 -1370, 2011.

> 
[28] L. Wei 等，“寄生电容：解析模型及其对电路级性能的影响”，ITED，第 58 卷，第 5 期，第 1361 -1370 页，2011 年。




[29] "NCSU FreePDK45," Online Website, http://www.eda.ncsu.edu/wiki/ FreePDK.

> 
[29] “NCSU FreePDK45”，在线网站 (Online Website)，http://www.eda.ncsu.edu/wiki/ FreePDK。




[30] R. Gupta et al., "The elmore delay as a bound for rc trees with generalized input signals," IEEE TCAD, vol. 16, no. 1, pp. 95-104, 1997.

> 
[30] R. Gupta 等，“作为广义输入信号下 RC 树边界的 Elmore 延迟 (The elmore delay as a bound for rc trees with generalized input signals)，” IEEE TCAD，第 16 卷，第 1 期，第 95-104 页，1997 年。




[31] J. M. Rabaey et al., Digital Integrated Circuits: A Design Perspective, second edition. Prentice Hall, 2003.

> 
[31] J. M. Rabaey 等，《数字集成电路：设计视角（第二版）》(Digital Integrated Circuits: A Design Perspective, second edition)，Prentice Hall，2003。




[32] "CACTI6.5," Online Website, http://www.hpl.hp.com/research/cacti.

> 
[32] “CACTI6.5，”在线网站 (Online Website)，http://www.hpl.hp.com/research/cacti。




[33] S. Li et al., "McPAT: An integrated power, area, and timing modeling framework for multicore and manycore architectures," in MICRO, 2009.

> 
[33] S. Li 等，“McPAT：面向多核（multicore）与众核（manycore）架构的集成功耗（power）、面积（area）与时序（timing）建模框架”，载于 MICRO，2009。




[34] R. Marculescu et al., "Probabilistic modeling of dependencies during switching activity analysis," IEEE TCAD, vol. 17, no. 2, pp. 73 -83, 1998.

> 
[34] R. Marculescu 等人，“开关活动分析 (switching activity analysis) 期间依赖性 (dependencies) 的概率建模 (probabilistic modeling)，” IEEE TCAD，第 17 卷，第 2 期，第 73 -83 页，1998 年。




[35] H. Hatamkhani et al., "A 10-mW 3.6-Gbps I/O transmitter," in VLSIC, 2003.

> 
[35] H. Hatamkhani et al., "A 10-mW 3.6-Gbps I/O transmitter," in VLSIC, 2003.




[36] J. S. Orcutt et al., "Nanophotonic integration in state-of-the-art CMOS foundries," OpEx, vol. 19, no. 3, pp. 2335-2346, 2011.

> 
[36] J. S. Orcutt 等，“最先进的 CMOS 代工厂中的纳米光子集成 (Nanophotonic integration in state-of-the-art CMOS foundries)，” OpEx，第 19 卷，第 3 期，第 2335-2346 页，2011 年。




[37] S. Selvaraja et al., "Fabrication of uniform photonic devices using 193nm optical lithography in silicon-on-insulator," ECIO, 2008.

> 
[37] S. Selvaraja 等，〈利用 193 纳米光学光刻在绝缘体上硅中制备均匀光子器件〉，ECIO，2008。




[38] C. Nitta et al., "Addressing system-level trimming issues in on-chip nanophotonic networks," in HPCA, 2011.

> 
[38] C. Nitta 等，〈解决片上纳米光子 (nanophotonic) 网络中的系统级修调 (trimming) 问题〉，载于 HPCA，2011。




[39] P. Dong et al., "High speed silicon microring modulator based on carrier depletion," in Natl. Fiber Optic Engineers Conf., 2010.

> 
[39] P. Dong 等人，“基于载流子耗尽的高速硅基微环调制器 (High speed silicon microring modulator based on carrier depletion)，” 发表于 Natl. Fiber Optic Engineers Conf.，2010年。




[40] N. Binkert et al., "The GEM5 simulator," CAN, vol. 39, pp. 1-7, 2011.

> 
[40] N. Binkert et al., “GEM5模拟器 (The GEM5 simulator),” CAN, vol. 39, pp. 1-7, 2011.




[41] ", "The role of optics in future high radix switch design," ISCA, 2011.

> 
[41] “光学在未来高基数交换机 (high radix switch) 设计中的作用，”ISCA，2011。




[42] "Download link," Website, http://www.rle.mit.edu/isg/technology.htm.

> 
[42] “下载链接”，网站，http://www.rle.mit.edu/isg/technology.htm。
