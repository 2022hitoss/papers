(19) United States (12) Patent Application Publication Mugu et al. (10) Pub. No.: US 2023/0070690 A1

(43) Pub. Date: Mar. 9, 2023

(54) VIRTUAL CHANNEL STARVATION-FREE ARBITRATION FOR SWITCHES

(71) Applicant: NVIDIA Corporation, Santa Clara, CA (US)

(72) Inventors: Anil Mugu, Kerala (IN); Srijith Haridas, Karnataka (IN)

(21) Appl. No.: 17/508,356

(22) Filed: Oct. 22, 2021

(30) Foreign Application Priority Data

Sep. 8, 2021 (IN) 202111040728

Publication Classification

(51) Int. Cl.

H04L 12/863 (2006.01)

H04L 12/933 (2006.01)

H04L 12/721 (2006.01)

H04L 12/801 (2006.01)

(52) U.S. Cl.

CPC ........ H04L 47/6225 (2013.01); H04L 49/109 (2013.01); H04L 45/44 (2013.01); H04L 47/39 (2013.01)

(57)

## ABSTRACT

A switching system having input ports and output ports and comprising an input queued switch with virtual channels. Typically only one of these can, at a given time, access a given output port from among the output ports. Typically the input queued switch includes arbiter apparatus which controls the input ports and output ports to ensure that at least one input port, from among the input ports, transmits at most one cell at a time, and/or that at least one output port, from among the output ports, which receives a cell, receives that cell over only 1 virtual channel (VC) from among the virtual channels. The arbiter apparatus may function as a dispatch unit in which typically, at least one output port, from among the output ports, receives at most one cell at a time.

![0_213_1264_1350_705_0.jpg](images/fig01.jpg)

![1_304_306_961_1837_-1.jpg](images/fig02.jpg)

![2_256_275_1163_1902_-1.jpg](images/fig03.jpg)

Fig. 2

![3_217_155_1332_1998_0.jpg](images/fig04.jpg)

![4_236_580_1296_968_0.jpg](images/fig05.jpg)

Fig. 4

![5_220_343_1281_1710_-1.jpg](images/fig06.jpg)

![6_230_569_1317_1305_0.jpg](images/fig07.jpg)

![7_225_263_1315_1787_0.jpg](images/fig08.jpg)

Fig. 8

![8_228_317_1329_1694_0.jpg](images/fig09.jpg)

Fig. 9

![9_347_462_890_1518_0.jpg](images/fig10.jpg)

ปี!

![10_238_254_1203_1913_0.jpg](images/fig11.jpg)

![11_387_872_1002_702_0.jpg](images/fig12.jpg)

![12_239_246_1288_1931_0.jpg](images/fig13.jpg)

![13_458_478_849_571_0.jpg](images/fig14.jpg)

Simple LRU VC select Grant vector:

![13_726_1205_337_541_0.jpg](images/fig15.jpg)

Fig. 14

![14_386_465_989_591_0.jpg](images/fig16.jpg)

Wrap based LRU VC select Grant vector:

![14_764_1207_329_536_0.jpg](images/fig17.jpg)

Fig. 15

![15_237_258_1299_1941_0.jpg](images/fig18.jpg)

![16_207_285_1359_1869_0.jpg](images/fig19.jpg)

![17_356_249_1071_1935_0.jpg](images/fig20.jpg)

![18_231_289_1186_1868_-1.jpg](images/fig21.jpg)

Fig. 18A

IV 0690/00/2702 SN 27 Jo 81 133H 3207 64.HBN

![19_365_254_1045_1931_0.jpg](images/fig22.jpg)

![20_221_248_1291_1947_0.jpg](images/fig23.jpg)

![21_347_245_952_1942_0.jpg](images/fig24.jpg)

Эды бы

ARB Efficiency: RR vs LRU

ARB Efficiency

![22_390_337_841_1682_-1.jpg](images/fig25.jpg)

解 perf ratio_rr 立 perf ratio_lru

Mar. 9, 2023 Sheet 22 of 23 US 2023/0070690 A1

![22_1368_1110_86_226_-1.jpg](images/fig26.jpg)

<table><tr><td>Crediting scheme</td><td>RTT</td><td>MTU</td><td>Ready queue depth</td><td>Extra credit</td><td>Total credit /VC/Destination</td><td>Total credit or Buffer Size</td></tr><tr><td>Pre creditor</td><td>10</td><td>5</td><td>1</td><td>25</td><td>41</td><td>492</td></tr><tr><td>Credit at dispatch</td><td>10</td><td>5</td><td>0</td><td>0</td><td>15</td><td>180</td></tr></table>

Fig. 21

## VIRTUAL CHANNEL STARVATION-FREE ARBITRATION FOR SWITCHES

## CROSS REFERENCE TO RELATED APPLICATION

[0001] This application claims the benefit of India Patent Application No. 202111040728 filed Sep. 8, 2021, the disclosure of which is incorporated herein by reference in its entirety.

## FIELD OF THE DISCLOSURE

[0002] This invention relates generally to switches, and more specifically to graphics processing unit (GPU) switching systems.

## BACKGROUND

[0003] Wang, Wen-Fong & Li, Jhih-Sian & Lu, Ching-Sung. (2011). Design of a Crosspoint Queued router for a micro-network in SoCs. 10.1109/ICACC.2011.6016470, whose abstract is available online, describes that "Due to the advancement of manufacturing process for integrated circuits, more functional units can be integrated into a System on Chip (SoC). It causes the challenge of communication aspect in a SoC. Therefore, the design of Network on Chip (NoC) was proposed. Most research of NoC employs a kind of Input-Queued (IQ) switch architecture with VOQ (Virtual Output Queue) scheme."

[0004] A virtual channel router is described in Kavaldjiev, N. & Smit, G. J. M. & Jansen, P. G. (2004). A virtual channel router for on-chip networks. 289-293. 10.1109/SOCC.2004. 1362438, whose abstract is available online.

[0005] Example methods for virtual channel flow control are described in W. Dally, Virtual Channel Flow Control, IEEE Trans. Parallel Distributed Syst., vol. 3, no. 2, pp. 194-205, March 1992.

[0006] Crossbar switches are described at the following https online location: en.wikipedia.org/wiki/Crossbar switch.

[0007] A iSLIP Scheduling Algorithm is described in N. McKeown, The ISLIP Scheduling Algorithm for Input-Queued Switches, IEEE Transactions on Networking, Vol 7, pp. 188-201, April 1999.

[0008] This list of Changes and New Feature History of Nvidia products: https://docs.mellanox.com/m/view-rendered-page.action?abstractPageId=43718262 refers to support for configuring Virtual Output Queuing (VoQ).

[0009] This research paper, available at the following https online location:

[0010] research.nvidia.com/sites/default/files/pubs/2018- 11_Exploiting-Idle-Resources/Stashing_SC18.pdf describes 5x5 tile crossbars which use a virtual-output-queued (VOQ) architecture, with four packets worth of storage per virtual channel.

[0011] The research paper by Wladek Olesinski jointly with Hans Eberle of NVIDIA, available at the following https www location: researchgate.net/publication/ 221171914_Scalable_Alternatives_to_Virtual_Output_

Queuing describes that virtual output queues (VOQs) are commonly used to avoid head of line blocking in switches. Similarly, Wikipedia's entry on "Virtual output queueing" describes that "Virtual output queueing (VOQ) is a technique used in certain network switch architectures where, rather than keeping all traffic in a single queue, separate queues are maintained for each possible output location. It addresses a common problem known as head-of-line blocking. In VOQ, the physical buffer of each input port maintains a separate virtual queue for each output port. Therefore congestion on an egress port will block only the virtual queue for this particular egress port. Other packets in the same physical buffer destined to different (non-congested) output ports are in separate virtual queues and can therefore still be processed. In a traditional setup, the blocked packet for the congested egress port would have blocked the whole physical buffer, resulting in head-of-line blocking . . . . VOQ can achieve 100% throughput performance with an effective scheduling algorithm. This scheduling algorithm should be able to provide a high speed mapping of packets from inputs to outputs on a cycle-to-cycle basis. The VOQ mechanism provides throughput at a much higher rate than the crossbar switches without it".

[0012] Virtual channels are described e.g. in this online https reference: ieeexplore.ieee.org/stamp/stamp. jsp?tp=&arnumber=134508.

[0013] The reference at the following http online location: cva.stanford.edu/classes/ee382c/ee482b/research/jhsu.pdf

[0014] describes scheduling in which "each input is routed to every output that is requested in the buffer. The randomness in choosing the grant in step 2 ensures that . . . no input-output flow is starved."

[0015] Data buffers are described generally in Wikipedia's entry on "Data buffer". The terms fabric and matrix are used in the art (e.g. in the following https www location: sdx-central.com/networking/virtualization/definitions/what-is-networking-switch-fabric/) to refer to the topology of a

switch (e.g. the IQ switch described herein) which determines which source is routed to which destination.

## SUMMARY OF THE DISCLOSURE

[0016] Scheduling algorithms are useful e.g. in crossbar switches.

[0017] Certain embodiments seek to provide practical high-performance systems, by providing a scheduling algorithm with all or any appropriate subset of the following properties.

[0018] High Throughput: An algorithm that keeps the backlog low in the Virtual Output Queues aka VOQ's; ideally, the algorithm will sustain an offered load up to 100% on each input and output; and/or

[0019] Starvation Free: The algorithm typically does not allow a non-empty Virtual Output Queue aka VOQ to remain unserved indefinitely; and/or

[0020] Fast: To achieve the highest bandwidth switch, it is desired that the scheduling algorithm does not become the performance bottleneck; the algorithm therefore typically finds a match as quickly as possible; and/or

[0021] Convenient to Implement: algorithm which is fast in practice, and may be implemented in special-purpose hardware, preferably within a single chip.

[0022] Certain embodiments seek to provide virtual channel RR-LRU iSLIP arbitration, e.g. for "credit at dispatch" switches, which is starvation free. Arbiter apparatus uses an RR-LRU arbitration scheme to make connections, over which to transmit at least one packet through a switch, between input and output ports, and in that RR-LRU arbitration scheme, a first set of arbiters uses a Round Robin (RR) arbitration scheme and a second set of arbiters uses a Least Recently Used (LRU) scheme.

[0023] Certain embodiments seek to provide plural virtual channel specific round robin arbiters such that when credit of any virtual channel runs out, a credit-at-dispatch scheme may mask all requests to that virtual channel's specific round robin arbiter whose round robin pointer may be stuck (frozen) until credit is returned to that virtual channel, thereby to ensure that no VC requests remain unserved indefinitely, thanks to credit-at-dispatch request masking.

[0024] Certain embodiments seek to provide arbiter apparatus serving an input queued switch typically having plural input ports and/or plural output ports and/or plural virtual channels and/or credit-based flow control, which typically ensures that at least one, or typically every one of the plural input ports, transmits at most 1 cell at a time, and/or ensures that at least one, or typically every one of, the plural output ports, receives at most 1 cell at a time and/or ensures that at least one (typically each) output port, from among the plural output ports, receives a cell over only 1 virtual channel (VC) (from among the plural virtual channels) at a time, thereby to function as a dispatch unit.

[0025] At least the following embodiments are included in the scope of the present invention:

[0026] Embodiment 1. A switching system having plural input ports and plural output ports and comprising: an input queued switch with plural virtual channels, only one of which can, at a given time, access a given output port from among the plural output ports, wherein the input queued switch includes arbiter apparatus which controls the plural input ports and plural output ports to ensure that at least one input port, from among the plural input ports, transmits at most one cell at a time, and also that at least one output port, from among the plural output ports, which receives a cell, receives that cell over only 1 virtual channel (VC) from among the plural virtual channels, and wherein the arbiter apparatus functions as a dispatch unit in which at least one output port, from among the plural output ports, receives at most one cell at a time.

[0027] Embodiment 2. A system according to any preceding embodiment wherein the arbiter apparatus comprises:

[0028] a first set of arbiters which selects, for at least one output port O,

[0029] at least one input port from among the plural input ports; and

[0030] at least one virtual channel from among the plural virtual channels characterized in that the at least one input port has at least one queued cell, whose destination is output port \( \mathrm{O} \) , in each of the at least one virtual channel, and

[0031] a second set of arbiters, which selects, for each input port I from among the plural input ports, at least one output port \( \mathrm{O} \) , from among the output ports, characterized in that the first set of arbiters selected input port I for output port \( \mathrm{O} \) .

[0032] Embodiment 3. A system according to any preceding embodiment wherein the first set includes, for each of plural output ports, a subset of arbiters to select, at least once, an input port I from among input ports which is requesting that output port as the input port I's destination and a virtual channel \( \mathrm{V} \) from among virtual channels which is requesting that output port as virtual channel V's destination, thereby to provide plural subsets of arbiters.

[0033] Embodiment 4. A system according to any preceding embodiment wherein at least one subset of arbiters includes an arbiter per virtual channel, thereby to define a DV arbiter per virtual channel, thus providing plural DV arbiters.

[0034] Embodiment 5. A system according to any preceding embodiment wherein the at least one subset of arbiters also includes virtual channel select logic to select among the plural arbiters.

[0035] Embodiment 6. A system according to any preceding embodiment wherein plural input port requests all to a single virtual channel and whose destinations all comprise a single output port, are all connected to a single DV arbiter in a single subset of arbiters, whereas input port requests to different virtual channels, but whose destinations all comprise a single output port, are connected to different DV arbiters in a single subset of arbiters.

[0036] Embodiment 7. A system according to any preceding embodiment wherein at least one DV arbiter uses an arbitration scheme to select among input ports, and wherein the arbitration scheme used by the DV arbiter comprises a Round-robin scheme which uses circular priority to grant the requests.

[0037] Embodiment 8. A system according to any preceding embodiment wherein the DV arbiter updates the circular priority only after receiving an accept, from the second set of arbiters, through the virtual channel select logic.

[0038] Embodiment 9. A system according to any preceding embodiment wherein the virtual channel select logic uses an arbitration scheme to select a DV arbiter to pass a granted input port, from among the plural input ports, to the second set of arbiters, from among plural DV arbiters which each have a granted source.

[0039] Embodiment 10. A system according to any preceding embodiment wherein the arbitration scheme used by the virtual channel select logic comprises a round robin arbitration scheme.

[0040] Embodiment 11. A system according to any preceding embodiment wherein the DV arbiter selected by the virtual channel select logic generates a WRAP signal when all active input ports in that DV arbiter are granted or before again granting an input port.

[0041] Embodiment 12. A system according to any preceding embodiment wherein once the VC select logic has selected a DV arbiter, thereby to define a currently selected DV arbiter, the VC select logic moves to a new DV arbiter only after receiving a WRAP signal from the currently selected DV arbiter.

[0042] Embodiment 13. A system according to any preceding embodiment wherein the virtual channel select logic passes an accept to a selected DV arbiter, when and only when the second set of arbiters accepts a grant from the first set of arbiters.

[0043] Embodiment 14. A system according to any preceding embodiment wherein at least one arbiter in the second set of arbiters uses a priority scheme in which a request, which has a given priority, receives a grant before other requests, which have priorities lower than the given priority, receive grants.

[0044] Embodiment 15. A system according to any preceding embodiment wherein the switch uses credit-based flow control, whereby packets are transmitted to an output port, from among the output ports, only when buffer space is known to exist at the destination of the output port, to avoid packet drop in at least one switch.

[0045] Embodiment 16. A system according to any preceding embodiment wherein, to support the credit-based flow control, the switch maintains a counter for every destination per virtual channel, which keeps track of buffer space per destination by decrementing the counter for every packet sent to a given destination and incrementing the counter for every credit returned from the given destination, and wherein credits are returned from a destination D from among the output ports, whenever a destination buffer at destination D is freed up.

[0046] Embodiment 17. A system according to any preceding embodiment wherein Virtual Output Queues store incoming packets, and wherein each destination's and virtual channel's credit counter generates a ready indication whenever a given destination and a given virtual channel have enough credit to accommodate a packet, and wherein, when the ready indication is asserted, requests to transmit packets through the switch in all input ports' Virtual Output Queue of the destination and virtual channel are exposed to the dispatch unit, else all requests to transmit packets through the switch are masked, thereby to provide a "credit at dispatch" scheme of credit-based flow control.

[0047] Embodiment 18. A switching method comprising: [0048] providing an input queued switch with plural virtual channels, only one of which can, at a given time, access a given output port from among plural output ports; and

[0049] using an arbiter apparatus to control plural input ports and the plural output ports, to ensure that at least one input port, from among the plural input ports, transmits at most one cell at a time, and also that at least one output port, from among the plural output ports, which receives a cell, receives that cell over only one virtual channel (VC) from among the plural virtual channels,

[0050] thereby to function as a dispatch unit in which at least one output port, from among the plural output ports, receives at most one cell at a time.

[0051] Embodiment 19. A system according to any preceding embodiment wherein the system has \( \mathrm{N} \) inputs, \( \mathrm{M} \) outputs, and K virtual channels and wherein the arbiter apparatus finds a set of up to min (M, N) cells to transmit over the switch.

[0052] Embodiment 20. A system according to any preceding embodiment and wherein the priority scheme comprises a round robin scheme.

[0053] Embodiment 21. A system according to any preceding embodiment and wherein the priority scheme comprises a Least Recently Used (LRU) scheme in which at least one request which got a grant less recently, has higher priority relative to requests which got grants more recently.

[0054] Embodiment 22. A system according to any preceding embodiment wherein, to support the credit-based flow control, the switch maintains a counter for every destination per virtual channel, which keeps track of buffer space per destination by incrementing the counter for every packet sent to a given destination, and decrementing the counter for every credit returned from the given destination and wherein credits are returned from a destination D from among the output ports, whenever a destination buffer at destination D is freed up.

[0055] Embodiment 23. A system according to any preceding embodiment wherein the virtual channel select logic does not pass the given virtual channel's DV arbiter's grants when the ready indication is not high.

[0056] Embodiment 24. A system according to any preceding embodiment wherein the DV arbiter does not grant inputs when the ready indication is not high.

[0057] Embodiment 25. A system according to any preceding embodiment wherein the counter is incremented each time a packet is sent to the given destination and is decremented each time a credit returns from the given destination.

[0058] Embodiment 26. A system according to any preceding embodiment wherein at least one arbiter, corresponding to a source \( \mathrm{S} \) , in the second set of arbiters, uses a priority scheme to accept at least one grant, from among plural grants to source S.

[0059] Embodiment 27. A system according to any preceding embodiment wherein at least one arbiter in the second set of arbiters uses a priority scheme to accept a grant from among the grants of DCS which have granted to this source.

[0060] Embodiment 28. A system according to any preceding embodiment wherein the arbiter apparatus ensures that each input port, from among the plural input ports, transmits at most one cell at a time, and also that each output port, from among the plural output ports, which receives a cell, receives that cell over only 1 virtual channel (VC) from among the plural virtual channels, and wherein the arbiter apparatus functions as a dispatch unit in which each output port, from among the plural output ports, receives at most one cell at a time.

[0061] Embodiment 29. A switching method comprising, in an input queued switch with plural virtual channels, only one of which can, at a given time, access a given output port from among plural output ports:

[0062] controlling plural input ports and the plural output ports, to ensure that at least one input port, from among the plural input ports, transmits at most one cell at a time, and also that at least one output port, from among the plural output ports, which receives a cell, receives that cell over only one virtual channel (VC) from among the plural virtual channels,

[0063] whereby at least one output port, from among the plural output ports, receives at most one cell at a time.

[0064] The following terms may be construed either in accordance with any appropriate definition thereof appearing in literature in the relevant field of technology or in accordance with the specification, or to include in their respective scopes, the following:

[0065] Arbiters: include electronic devices that allocate access to shared resources. Arbiters mentioned herein may comprise synchronous arbiters. Typically, each arbiter herein is a 2D arbiter aka "2D ARB".

[0066] Arbitration scheme: intended to include any scheme which determines the efficiency of (say) a crossbar switch. Commonly used arbitration schemes are Round Robin (RR), Least Recently Used (LRU).

[0067] Arbitration e.g. VOQ arbitration: intended to include scheduling of virtual output queues typically including resolving plural concurrent access wishes.

[0068] Space: intended to include availability of a resource.

[0069] Area: intended to include a Si (silicon) area where a given resource may be implemented in a given design.

[0070] Credit: An available resource at a given space. Flow controls are used to prevent any packet drop within switches. In creditor-based flow control, packets are dispatched to destination if destination is guaranteed to have space or credit to accommodate the packet. Thus, credit may be due to an interface protocol used to implement a given resource.

[0071] DCS set or DCS: In arbiter apparatus, a first set of arbiters which selects at least one source and at least one virtual channel requesting at least one destination.

[0072] SCD set or SCD: a second set of arbiters which typically selects among destinations which have selected at least one source.

[0073] Destination DCS: in the first set, a subset of arbiters, for each of plural destinations, which may select, at least once, a source from among sources requesting that destination and a virtual channel from among virtual channels requesting that destination. Typically, there are plural subsets of arbiters, thus plural destination DCSs.

[0074] DV arbiter: Typically at least one subset of arbiters includes an arbiter (aka DV arbiter) per virtual channel, which typically yields plural arbiters (aka plural DV arbiters).

[0075] Credit counter: A switch typically uses credit-based flow control, in which packets are transmitted to a destination only when buffer space is known to exist at the destination. The switch typically maintains a counter (aka credit counter) to support the credit-based flow control, for every destination per virtual channel.

[0076] iSLIP: referred to herein as one example of a round-robin matching algorithm or of an iterative round-robin scheduling algorithm.

[0077] iSLIP arbitration: According to the reference at the following online http location: cva.stanford.edu/classes/ ee382c/ee482b/research/jhsu.pdf:

[0078] "ISLIP steps . . . are:

[0079] 1. Request. Each input sends a request to every output for which it has a queued cell.

[0080] 2. Grant. If an output receives any requests, it chooses the one that appears next in a fixed, round-robin schedule starting from the highest priority element. The output notifies each input whether or not its request was granted. The pointer to the highest priority element of the round-robin schedule is incremented (modulo N) to one location beyond the granted input if and only if the grant is accepted in Step 3.

[0081] 3. Accept. If an input receives a grant, it accepts the one that appears next in a fixed, round-robin schedule starting from the highest priority element. The pointer to the highest priority element of the round robin schedule is incremented (modulo) \( \mathrm{N} \) to one location beyond the accepted output."

[0082] Thus typically, iSLIP uses round robin arbitration. [0083] The following online location: nms.lcs.mit.edu/ 6829-papers/islip-ton.pdf also describes an iSLIP algorithm.

[0084] RR-LRU iSLIP arbitration: Least Recently Used (LRU) and Round Robin (RR) arbitration schemes are known. In conventional nomenclature for iSLIP arbitration schemes, the DCS arbitration scheme precedes the SCD arbitration scheme. For example, IRR-LRU iSLIP means the DCS has an RR aka round robin arbitration scheme whereas the SCD has an LRU scheme. It is appreciated that the LRU-LRU iSLIP arbitration scheme suffers from severe performance loss hence is from that point of view at least, undesirable compared to the RR-LRU iSLIP arbitration scheme on which embodiments herein are focused.

[0085] A "request" (e.g. to transmit packets through a switch, or a virtual channel "requesting" a destination) occurs in iSLIP arbitration in which there is a "request" stage during which each input port sends a request to at least one (typically each) output port \( \mathrm{O} \) for which that input port has at least one queued cell whose destination is \( \mathrm{O} \) . According to certain embodiments, each virtual channel (VC) of each input port sends a request to at least one (typically each) output port \( \mathrm{O} \) for which that virtual channel (VC) of that input port has at least one queued cell whose destination is \( \mathrm{O} \) .

[0086] A request is "active" when, for a given destination and a given virtual channel, the request is waiting to be served or dispatched (as opposed to a request which has already been dispatched which is no longer "active".

[0087] Cell: plural portions of a packet; cells are the granularity at which a switching system works.

[0088] Circular priority: In round robin schemes, requests are typically granted in a circular priority, starting from the request adjacent or next to or coming after the most recently granted request.

[0089] "Pre-creditor" crediting scheme: typically, Virtual Output Queues aka VOQs store incoming requests. A credit counter generates "ready" whenever a destination corresponding to that credit counter has enough credit to accommodate a request. In a typical "pre-creditor" crediting scheme, aka "pre creditor scheme", credit-based flow control is supported by crediting incoming requests in Virtual Output Queues and placing the incoming requests in a ready queue by deducting credit from the credit counter. The dispatch unit dispatches the packets in the ready queue based on a suitable arbitration scheme e.g. as described herein. The LRU arbitration scheme may be used to credit requests. This typically increases buffer size(credit) needed at destination hence area significantly because:

[0090] Credits are consumed before dispatching and/or

[0091] Ready queue increases the structural latency and/or

[0092] Destination typically needs extra credit (buffer space) in order to credit all Virtual Output Queue requests.

[0093] "Credit at dispatch": a scheme in which credit counter/s generates "ready" (a ready indication) whenever a given destination has enough credit to accommodate a request. only when "ready" is asserted, are requests from sources exposed to a dispatch unit. Credit counters may be per destination per virtual channel (VC) and may mask/ unmask requests in corresponding virtual channels (VC's) corresponding destination Virtual Output Queue.

[0094] Dispatcher: is intended to include a scheduler comprising a scheduling algorithm running on a hardware processor, or 2D ARB as described herein. The dispatcher may, in addition to the Scheduler, include a fabric (matrix) unit e.g. as shown in FIG. 1.

[0095] Fabric: A diagram of a fabric is available at the following https link: etherealmind.com/wp-content/uploads/ 2011/07/what-switch-fabric-pt2-6.jpg

[0096] GPU: graphics processing unit

[0097] Si: silicon

[0098] Performance: may include a rate at which packet transmission occurs in a given switching system.

[0099] Wrap: Typically includes an Indication from arbiter that all active requests have been granted at least once since the beginning of a current arbitration window. The term "Arbitration window" as used herein may refer to a duration of time which elapses between wrap assertions or from reset to a first wrap assertion.

[0100] The terms "scheduler", "dispatcher", "dispatch switch" "arbiter" (e.g. 2D arbiter) and "dispatcher unit" may be interchanged herein.

[0101] The term "IQ switch" aka input queued switch typically, e.g. as shown in FIG. 9, includes an input queue and/or a dispatcher or dispatch unit which typically includes an arbiter and/or fabric/matrix, as shown in FIG. 1. A credit flow control block may be provided which may be needed only in a credit based flow control use-case.

[0102] The terms input, "input port" and source may be interchanged herein.

[0103] Also, the terms output, "output port", and destination may be interchanged herein.

[0104] The terms space, area and credit may be interchanged herein.

## BRIEF DESCRIPTION OF THE DRAWINGS

[0105] FIG. 1 is a simplified block diagram illustration of an input queued switch and associated input ports, output ports and destination buffer, all provided in accordance with certain embodiments. Typically, a given output port is connected to only one destination. This is typically the case for all of the output ports in the switch. Typically, destinations buffer space are not shared among output ports.

[0106] FIG. 2 is a simplified block diagram illustration of an input queued switch as a node interconnected with other nodes in a network, e.g. via physical channels which connect nodes, all provided in accordance with certain embodiments. Each node, e.g. computer/memory/network switches (switching system), typically generates and/or consumes and/or reroutes packets and/or cells and/or other information.

[0107] FIG. 3 is a simplified block diagram illustration of an input queued switch with multiple virtual channels and credit-based flow control ("credit at dispatch") provided in accordance with certain embodiments, which may be used standalone or in any context shown or described herein.

[0108] FIG. 4 is a simplified block diagram illustration of a Credit at Dispatch scheme for credit-based flow control, as provided in accordance with certain embodiments, which may be used standalone or in any context shown or described herein (e.g. to implement the "credit at dispatch" of the switch in FIG. 3).

[0109] FIG. 5 is a simplified block diagram illustration of a Dispatch Unit (2-D arbiter) for \( \mathrm{N} \times \mathrm{M} \) switch with \( \mathrm{K} \) virtual channels (VC's), provided in accordance with certain embodiments, which may be used standalone or in any context shown or described herein.

[0110] FIG. 6 is a simplified block diagram illustration of a Destination Choose Source (DCS) arbiter, aka DCS arbiter, provided in accordance with certain embodiments, which may be used standalone or in any context shown or described herein.

[0111] FIG. 7 is a simplified block diagram illustration of a Source Choose Destination (SCD) arbiter, aka SCD arbiter provided in accordance with certain embodiments, which may be used standalone or in any context shown or described herein.

[0112] FIG. 8 is a simplified block diagram illustration of a pre-creditor scheme for credit-based flow control provided in certain embodiments.

[0113] FIG. 9 is a simplified block diagram illustration of a \( 2 \times 3 \) switch with two virtual channels, all provided in accordance with certain embodiments.

[0114] FIG. 10 is a simplified block diagram illustration of a existing 2D arb for \( 2 \times 3 \) switch with 2 virtual channels (VCs), all provided in accordance with certain embodiments.

[0115] FIG. 11 is a simplified block diagram illustration of an example of Starvation for RR DCS for \( \mathrm{D}_0 \) destination with a "credit at dispatch" scheme, all provided in accordance with certain embodiments.

[0116] FIG. 12 is a simplified block diagram illustration of a Rolling RR DCS for Do destination, all provided in accordance with certain embodiments.

[0117] FIG. 13 is a simplified block diagram illustration of a Starvation free Rolling RR DCS for \( \mathrm{D}_0 \) destination with a "credit at dispatch" scheme, all provided in accordance with certain embodiments.

[0118] FIG. 14 is a simplified block diagram illustration of an Example of Bandwidth unfairness with simple LRU virtual channel select logic, all provided in accordance with certain embodiments.

[0119] FIG. 15 is a simplified block diagram illustration of an Example of Bandwidth fairness with Wrap based LRU virtual channel select logic, all provided in accordance with certain embodiments.

[0120] FIG. 16 is a simplified block diagram illustration of Rolling RR-LRU 2D arb for \( 2 \times 3 \) switch with 2 virtual channels (VCs), all provided in accordance with certain embodiments.

[0121] FIGS. 17a-17b, taken together, form a simplified block diagram illustration of RR-LRU 2D arbiter with pre-creditor crediting scheme for \( 2 \times 3 \) switch with 2 virtual channels (VCs), which has area/power penalty, all provided in accordance with certain embodiments.

[0122] FIGS. 18a-18b, taken together, form a simplified block diagram illustration of an RR-LRU 2D arbiter provided in accordance with certain embodiments which uses a "credit at dispatch" crediting scheme for a \( 2 \times 3 \) switch with 2 virtual channels (VCs) which has a virtual channel (VC) starvation issue.

[0123] FIGS. 19a-19b, taken together, form a simplified block diagram illustration of starvation free Rolling RR-LRU 2D arbiter with a "credit at dispatch" crediting scheme for a \( 2 \times 3 \) switch with 2 virtual channels (VCs), all provided in accordance with certain embodiments.

[0124] FIG. 20 is a simplified block diagram illustration of an ARB efficiency RR+LRU vs LRU+LRU 2D ARB, all provided in accordance with certain embodiments.

[0125] FIG. 21 is a table comparing total credit between pre creditor scheme vs. "credit at dispatch" schemes, which is useful in understanding certain embodiments.

## DETAILED DESCRIPTION OF CERTAIN EMBODIMENTS

[0126] A switching system is now described, e.g. as shown in FIG. 9. The switching system may have plural input ports and plural output ports and may include an input queued (IQ) switch with plural virtual channels, only one of which can, at a given time, access a given output port from among the plural output ports; this is typically the case for any given output port from among the plural output ports.

[0127] Typically, the input queued switch includes arbiter apparatus which controls the input ports and output ports to ensure that each input port transmits at most one cell at a time, and also that each output port which receives a cell, receives that cell over only one of the switch's virtual channels (VCs). The arbiter apparatus aka arbiter typically functions as a dispatch unit in which each output port, from among the plural output ports, receives at most one cell at a time.

[0128] Re FIG. 9's fabric (matrix) unit, typically, each input is uniquely connected to each output through a dedicated crosspoint or junction. The resulting set of crosspoints or junctions, for all inputs and outputs, may be referred to using the term Fabric or "Switch fabric" or Matrix. Packets may be transferred between a given input and a given output by selecting the cross point which uniquely connects that input to that output. This crosspoint selection is typically carried out by the Arbiter.

[0129] The Credit flow control block of FIG. 9, may be implemented in hardware and may run a "credit at dispatch" or "pre creditor" scheme, or any other appropriate scheme having logic for assigning credits to virtual channels and for incrementing or decrementing those credits under certain conditions. The Credit flow control block's exercise of flow control typically comprises allowing a packet for arbitration only if the packet's destination is guaranteed to have space or credit to accommodate the packet.

[0130] The Input Queued (IQ) switch architecture, e.g. as shown in FIG. 1 is commonly used in high-speed switches. FIG. 1 is a simplified block diagram illustration of an input queued switch along with input ports, output ports and destination buffer.

[0131] It is appreciated that the input queued switch e.g. of

FIG. 1 is typically itself a node e.g. as shown in FIG. 2. [0132] In Input Queued architecture, buffers are deployed at the input of the switches. When a single queue is used at the input, IQ switches suffer from a problem, termed Head of Line (HOL) blocking, in which a request to a free destination is blocked by request to a destination that is busy. HOL blocking is eliminated by using Virtual Output Queuing (VOQ), where requests to each destination are stored in a separate queue. To improve network throughput and avoid deadlock, virtual channels (VCs) may be introduced. A virtual channel transports the independent packet or cell between nodes by (optionally increasing and then) dividing the resource (buffer storage) associated with each physical channel into several groups, where dividing may be done by the designer of the switch. Each virtual channel (VC) has its own set of VOQs for each output at each input. Virtual channels (VCs) may compete against one another to get access to physical channels.

[0133] Typically, a switching system is responsible for distributing resources. When distributing, typically, virtual channel resources must not be oversubscribed and/or conflict over a physical channel must be avoided.

[0134] Each input can receive up to one packet at a time which contain tag with destination details and virtual channel (VC) details. Based on virtual channel (VC) and destination detail, an arriving packet is moved to corresponding virtual channels (VCs) destination Virtual Output Queue. FIG. 3 shows N \( \times \) M input queued switch with multiple (K) virtual channels, Virtual Output Queue and credit-based flow control.

[0135] Flow control may be used to avoid any packet drop in switches. Specifically, Credit-based flow control may be used to avoid any packet drops in switches. In credit-based flow control, packets are transmitted when (typically only when) buffer space is known to exist at the destination. To support credit-based flow control, a switch typically maintains counters for every destination per virtual channel (VC). This keeps track of buffer space at each destination D e.g. by decrementing the counter for every packet sent to destination, and incrementing the counter for every credit returned from destination D. Credits are returned from a destination whenever a destination buffer frees up. For a multi-VC switch, e.g. as shown in FIG. 1, each virtual channel (VC) has its own buffer at destination, credit counters at switch, and independent flow control.

[0136] Virtual Output Queues aka VOQ's typically store the incoming requests. A credit counter typically generates "ready" (a ready indication) whenever the destination has enough credit to accommodate a request. When "ready" is asserted, requests in all sources' Virtual Output Queue/s aka VOQ are typically exposed to the dispatch unit, else all requests are, typically, masked. Credit counters are per destination per virtual channel (VC) and are responsible for masking/unmasking of requests in corresponding virtual channels' (VCs') corresponding destination Virtual Output Queue. This scheme is referred to as a "credit at dispatch" scheme. FIG. 4 shows the "credit at dispatch" scheme for credit-based flow control.

[0137] In input queued switches, each input port can transmit at most 1 cell at a time. Each output port can receive at most 1 cell at a time and each output port can receive cells over only 1 virtual channel (VC) at a time. A dispatch unit may ensure that above constraints are met. In an N input, M output, and K VC switch, a dispatch unit may find a set of up to min (N, M) cells to transmit over the switch.

[0138] FIG. 5 is a simplified block diagram illustration of a Dispatch Unit ("2-D arbiter") for an N×M switch with K Virtual Channels (VCs) according to an embodiment of the invention. The Dispatch unit is referred to as a 2-D arbiter since the dispatch unit includes two sets of arbiters. The first set of arbiters, termed a "destination choose source" or "DCS" or "DCS set", selects sources and virtual channels (VCs) requesting that destination. (e.g. selects a source and a virtual channel (VC) per destination) The first set of arbiters is typically followed by a second set of arbiters, termed a "source choose destination (SCD)" which selects among destinations which have selected this source (e.g. selects a destination, from among plural destinations which have selected a given source).

[0139] The Destination Choose Source (DCS), or first set of arbiters in the 2-D arbiter, typically provides each destination with a DCS, or DCS arbiter (aka "destination DCS") to select among the sources requesting that destination. A Destination Choose Source (DCS) or "destination DCS" also typically includes VC select logic to arbitrate among the virtual channels (VCs) to that destination. Typically, the DCS arbiters of every destination are, functionally, exactly the same. For simplicity of explanation a single destination's DCS is now described, an example of which is illustrated in FIG. 6.

[0140] FIG. 6 is a simplified block diagram illustration of a DCS arbiter of a destination DM or D_M. The DCS arbiter of FIG. 6 typically includes arbiters for every virtual channel (VC) e.g. one arbiter per virtual channel. Each of these arbiters may be referred to as a "destination VC" arbiter or as a DV arbiter. The DCS arbiter of FIG. 6 also typically includes VC select logic to select among the DV arbiters. Typically, source requests to the same destination and the same virtual channel (VC) are connected to the same DV arbiter of the same DCS, whereas source requests to the same destination, but different virtual channels (VCs), are connected to different DV arbiters of the same DCS, as shown in FIG. 6. Each DV arbiter typically uses a suitable arbitration scheme e.g. a round-robin arbitration scheme to select among the sources. The round robin scheme typically uses a pointer which points to the highest priority request and is incremented (modulo \( \mathrm{N} \) ) to one location beyond the granted request. The arbiter e.g. DV arbiter typically selects the requesting input at or after the pointer in the round-robin schedule. All DV arbiters typically run in parallel and typically grant one of the sources. Typically, a DV arbiter updates its pointer only after receiving a Source Choose Destination (SCD) accept through the VC select logic.

[0141] The VC select logic (e.g. of FIG. 6) typically selects a DV arbiter from among all the DV arbiters which have a granted source. The selected DV arbiter grant (DCS grant) is passed to the SCD (e.g. of FIG. 3). The VC select logic uses a suitable arbitration scheme, e.g. a round robin arbitration scheme or least recently used scheme, to select among DV arbiters. The DV arbiter so selected generates a WRAP signal when all active sources in that DV arbiter are granted. Typically, the VC select logic is allowed to move to a new DV arbiter only after receiving a WRAP signal from currently selected DV arbiter. If the SCD (e.g. of FIG. 5) accept the grants from this DCS, then the VC select logic passes the accept to the selected DV arbiter.

[0142] A DCS with DV arbiter in a round robin arbitration scheme and VC select logic either in a round robin arbitration scheme or least recently used scheme, is referred as a "Rolling-RR arbiter" (e.g. the "Rolling RR DCS" of FIG. 6).

[0143] Referring again to FIG. 5, the Source Choose Destination (SCD), or "SCD set" is the second set of arbiters in the 2-D arbiter of FIG. 5. According to certain embodiments, every source has an SCD (aka "source SCD") which selects among destination DCSs which have selected this source. Typically then, an SCD set includes plural source SCDs, one for each source. An SCD (typically each of the source SCDs) uses a suitable scheme e.g. a Least Recently Used (LRU) scheme or round robin scheme, to accept DCS grants. In an LRU scheme, at least one request (typically any request) which got a grant least recently, has highest priority relative to requests which got grants more recently, and is thus the first request in line to get the grant. Functionally the SCD arbiter of every source is exactly same (typically all source SCDs are functionally exactly the same).

[0144] FIG. 7 is a simplified block diagram illustration of a Source Choose Destination arbiter for a source SN or S_N.

[0145] Typically, the dispatch unit of FIG. 5 makes a connection between input and output nodes by performing all or any subset of the following operations 1-4, in any suitable order e.g. as shown:

[0146] Operation 1: Each input sends a request to at least one (typically each) output, to every virtual channel (VC) for which the input has at least one queued cell.

[0147] Operation 2: for each destination, each DV arbiter selects one source, from among the sources which have a request to this destination and virtual channel (VC). Typically, this results in one selected source per virtual channel (VC) per destination.

[0148] Operation 3: Each destination's VC select logic selects one of the DV arbiters' grants, from among the DV arbiters of this destination which have grants. Typically, this results in one selected virtual channel (VC) per destination.

[0149] Operation 4: Each source then arbitrates among those destination DCSs which have selected this source. Typically, this results in one selected destination per source.

[0150] It is appreciated that input queued switches may use any suitable crediting scheme to support credit-based flow control, such as but not limited to the following:

[0151] "Pre-creditor" scheme: in this scheme incoming requests are pre credited by deducting the destination credit and Dispatcher unit dispatches the pre credited requests e.g. as shown in FIG. 8.

[0152] "Credit at dispatch": Credits are deducted only for dispatched request. Requests are placed to dispatch unit when destination has enough credit to support at least one request e.g. as shown in FIG. 4.

[0153] The existing Dispatch unit (e.g. FIG. 5 which is for a \( 2 \times 3 \) switch with 2 virtual channels aka VCs may use any suitable arbitration scheme to make connections between input and output ports, such as but not limited to the following:

[0154] RR-LRU arbitration scheme: DCS arbiter uses Round Robin (RR) arbitration scheme and SCD arbiter uses Least Recently Used (LRU) scheme.

[0155] LRU-LRU arbitration scheme: DCS arbiter uses Least Recently Used (LRU) arbitration scheme and SCD arbiter uses Least Recently Used (LRU) scheme.

[0156] It is appreciated that existing switches may use the following combinations of crediting scheme and dispatch unit arbitration scheme:

[0157] "Pre-creditor" with RR-LRU algorithm - which may have a area/power penalty; or

[0158] "Credit at dispatch" with LRU-LRU algorithm-which may have a performance penalty.

[0159] Conventionally, a "Credit at dispatch" scheme, with an RR-LRU arbitration scheme, has performance, power and area benefit but may have a virtual channel (VC) starvation issue i.e. there may be VC request/s which remain unserved indefinitely. The dispatch unit described herein, e.g. the Rolling RR DCS-SCD illustrated in FIG. 5) solves the virtual channel (VC) starvation issue and also makes switches performance, power and area efficient.

[0160] An example of starvation may be appreciated by considering by way of example the \( 2 \times 3 \) switch with 2 virtual channels (VCs) shown in FIG. 9. An existing RR-LRU dispatch unit for the \( 2 \times 3 \) switch in FIG. 9, as shown in FIG. 10, has a DCS set, with a round robin arbiter per destination which selects a source and a virtual channel per destination, and a Source Choose Destination (SCD) set, with an LRU arbiter per source. An example of starvation is shown in FIG. 11, in which the DCS ARB \( \mathrm{D}_0 \) arbiter has 4 requests, \( \mathrm{S}_0\mathrm{VC}_0 \) , \( \mathrm{S}_0\mathrm{VC}_1\mathrm{\;S}_1\mathrm{VC}_0 \) and \( \mathrm{S}_1\mathrm{VC}_1 \) .

[0161] The example of starvation shown in FIG. 11 involves two sources \( \mathrm{S}_0,\mathrm{\;S}_1 \) , and two Virtual channels \( \mathrm{VC}_{\mathrm{O}},\mathrm{VC}_1 \) -going to a destination \( \mathrm{D}_{\mathrm{O}} \) .

[0162] \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_{\mathrm{O}} \) and \( \mathrm{S}_1\mathrm{VC}_{\mathrm{O}} \) , belong to the same virtual channel, say \( \mathrm{VC}_0 \) .

[0163] \( \mathrm{S}_0\mathrm{VC}_1 \) and \( \mathrm{S}_1\mathrm{VC}_1 \) , belong to the same virtual channel, say \( \mathrm{VC}_1 \) .

[0164] A round robin pointer moves in the S0VC0- >S0VC1->S1VC0->S1VC1->S0VC0 . . . direction. If VC0 credit is available only after 3 clock cycles have elapsed from the time the VC0 credit is consumed, and if VC1 credit is always available, then \( \mathrm{D}_0 \) ARB may grant the request in the following order; the clock cycles 1-6 below may be seen in the top left, top right, middle left, middle right, bottom left and bottom right portions, respectively, of FIG. 11:

[0165] Clock cycle 1: Both \( \mathrm{VC}_0 \) and \( \mathrm{VC}_1 \) credits are available, and all 4 requests are exposed to ARB. ARB pointer is at \( \mathrm{S}_0\mathrm{VC}_0 \) and the ARB grants request \( \mathrm{S}_0\mathrm{VC}_0 \) . ARB pointer is updated to favor the request which is just after the one granted, i.e. \( \mathrm{S}_0\mathrm{VC}_1 \) . Grant of (or responsive to) request \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_{\mathrm{O}} \) consumes \( \mathrm{VC}_{\mathrm{O}} \) credit.

[0166] Clock cycle 2: \( \mathrm{VC}_{\mathrm{O}} \) credit is not available and all \( \mathrm{VC}_{\mathrm{O}} \) requests are masked. ARB grants request \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_1 \) . ARB pointer is updated to point to next request \( \mathrm{S}_1\mathrm{VC}_{\mathrm{O}} \) . Grant of request \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_1 \) consumes \( \mathrm{VC}_1 \) credits.

[0167] Clock cycle 3: ARB sees request from only \( \mathrm{S}_0\mathrm{VC}_1 \) and \( \mathrm{S}_1\mathrm{VC}_1 \) . ARB pointer will skip \( \mathrm{S}_1\mathrm{VC}_0 \) since the request is masked by credit unavailability and, instead, ARB grants request \( \mathrm{S}_1\mathrm{VC}_1 \) . ARB pointer is updated to point to next request i.e. request \( \mathrm{S}_0\mathrm{VC}_0 \) .

[0168] Clock cycle 4: \( \mathrm{VC}_0 \) credit is returned, and ARB sees all 4 requests. Since ARB pointer is at request \( \mathrm{S}_0\mathrm{VC}_0 \) the ARB grants request \( \mathrm{S}_0\mathrm{VC}_0 \) . ARB pointer is updated to point to the next request which is \( \mathrm{S}_0\mathrm{VC}_1 \) . Grant of request \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_{\mathrm{O}} \) consumes \( \mathrm{VC}_{\mathrm{O}} \) credits.

[0169] Clock cycle 5: \( \mathrm{VC}_{\mathrm{O}} \) credit not available due to grant to \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_{\mathrm{O}} \) in previous clock cycle, as occurred in clock cycle 2. The ARB grants request \( \mathrm{S}_0\mathrm{VC}_1 \) and ARB pointer is updated to favor the next request.

[0170] Clock cycle 6: \( \mathrm{VC}_{\mathrm{O}} \) credit is not available, and ARB sees requests from only \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_1 \) and \( \mathrm{S}_1\mathrm{VC}_1 \) as occurred in clock cycle 3. The ARB pointer will skip \( \mathrm{S}_1\mathrm{VC}_{\mathrm{O}} \) since the request is masked by credit unavailability, and, instead, the ARB grants request \( \mathrm{S}_1\mathrm{VC}_1 \) .

[0171] Unfortunately, the above scenario can repeat ad infinitum causing request \( \mathrm{S}_1\mathrm{VC}_0 \) to be "starved" i.e. to remain unserved indefinitely.

[0172] However, according to certain embodiments, a "credit at dispatch" scheme is used by masking a request when credit not available to ensure no request is granted other than when credit is available. The masking feature of the "credit at dispatch" scheme, and the skipping that occurs in the round robin aka RR algorithm, yield virtual channel victimization. However, certain embodiments herein solve the virtual channel victimization problem by decoupling the masking feature of the credit at dispatch scheme from the skipping that occurs in round robin algorithms i.e. the embodiment may freeze a round robin pointer corresponding to virtual channel request/s which is/are (e.g. currently) masked by the "credit at dispatch" scheme. This may be achieved by splitting a single round robin arbiter into plural virtual channel specific round robin arbiters, or by replacing a single round robin arbiter with plural round robin arbiters, each of which is virtual channel-specific, in combination with virtual channel select logic to select one of the DV arbiter grant vectors, to avoid two grants to the same destination (Rolling RR DCS).

[0173] FIG. 12 shows a Rolling RR DCS for destination DO. When credit of any virtual channel runs out, the "credit at dispatch" scheme may mask all requests to that virtual channel's "exclusive" round robin arbiter and the round robin pointer may be stuck (frozen) until credit is returned to that virtual channel. As a result, i.e. due to this credit-at-dispatch request masking, no requests are skipped (e.g. no VC requests remain unserved indefinitely).

[0174] Still referring to the above presented virtual channel victimization scenario with RR arbiter replaced by Rolling-RR DCS arbiter, assume for simplicity that the virtual channel select logic is simple LRU. The clock cycles 1-4 below may be seen in the top left, top right, bottom left and bottom right quadrants, respectively, of FIG. 13:

[0175] Clock cycle 1: Both \( \mathrm{VC}_{\mathrm{O}} \) and \( \mathrm{VC}_1 \) credits are available, \( \mathrm{D}_0\mathrm{VC}_0\mathrm{ARB} \) sees request from \( \mathrm{S}_0\mathrm{VC}_0 \) and \( \mathrm{S}_1\mathrm{VC}_0 \) , \( \mathrm{D}_0\mathrm{VC}_1 \) arbiter sees requests from \( \mathrm{S}_0\mathrm{VC}_1 \) and \( \mathrm{S}_1\mathrm{VC}_1 \cdot \mathrm{D}_0\mathrm{VC}_0 \) ARB grants request \( \mathrm{S}_0\mathrm{VC}_0 \) and \( \mathrm{D}_0\mathrm{VC}_1 \) arb grants request \( \mathrm{S}_0\mathrm{VC}_1 \) . VC select logic selects or accepts grants from \( \mathrm{D}_0\mathrm{VC}_0 \) ARB. Virtual channel select logic pointer is updated to point to \( \mathrm{D}_0\mathrm{VC}_1 \) ARB. DV ARB pointer is updated if, and only if the grant is accepted by virtual channel select logic. In this case only \( \mathrm{VC}_0 \) ARB pointer is updated to point to next request i.e. request \( \mathrm{S}_1\mathrm{VC}_0 \) and \( \mathrm{D}_0\mathrm{VC}_1 \) ARB pointer are unchanged. Grant to request \( \mathrm{S}_0\mathrm{VC}_0 \) consumes \( \mathrm{VC}_0 \) credit.

[0176] Clock cycle 2: \( \mathrm{VC}_0 \) credit is not available due to grant to \( \mathrm{S}_0\mathrm{VC}_0 \) in previous clock cycle; all \( \mathrm{VC}_0 \) requests are masked. As a result, \( \mathrm{D}_0\mathrm{VC}_0 \) ARB sees no request. the pointer of \( \mathrm{D}_0\mathrm{VC}_1 \) ARB (which sees requests from \( \mathrm{S}_0\mathrm{VC}_1 \) and \( \mathrm{S}_1\mathrm{VC}_1 \) ) is at request \( \mathrm{S}_0\mathrm{VC}_1 \) so \( \mathrm{D}_0\mathrm{VC}_1 \) ARB grants request \( \mathrm{S}_0\mathrm{VC}_1 \) . The VC select logic pointer is at \( \mathrm{D}_0\mathrm{VC}_1 \) thus the \( \mathrm{D}_0\mathrm{VC}_1 \) grants are accepted. VC select logic pointer is updated to favor \( \mathrm{D}_0\mathrm{VC}_0\mathrm{ARB} \) . The \( \mathrm{D}_0\mathrm{VC}_1\mathrm{ARB} \) pointer is updated to favor request \( \mathrm{S}_1\mathrm{VC}_1 \) . The grant of request \( \mathrm{S}_0\mathrm{VC}_1 \) consumes \( \mathrm{VC}_1 \) credits.

[0177] Clock cycle 3: \( \mathrm{VC}_0 \) credit has not yet returned thus \( \mathrm{D}_0\mathrm{VC}_0 \) ARB sees no request. \( \mathrm{D}_0\mathrm{VC}_1 \) ARB sees requests from \( \mathrm{S}_0\mathrm{VC}_1 \) and \( \mathrm{S}_1\mathrm{VC}_1 \cdot \mathrm{D}_0\mathrm{VC}_1 \) ARB grants request \( \mathrm{S}_1\mathrm{VC}_1 \) . \( \mathrm{VC} \) select logic pointer is at \( \mathrm{D}_0\mathrm{VC}_0 \) but since there is no grant from \( \mathrm{D}_0\mathrm{VC}_0 \) , the VC select logic accepts grants from \( \mathrm{D}_0\mathrm{VC}_1 \) . The \( \mathrm{D}_0\mathrm{VC}_1\mathrm{ARB} \) pointer is updated to favor request \( \mathrm{S}_{\mathrm{O}}\mathrm{VC}_1 \) .

[0178] Clock cycle 4: \( \mathrm{VC}_{\mathrm{O}} \) credit is returned. The \( \mathrm{D}_{\mathrm{O}}\mathrm{VC}_{\mathrm{O}} \) ARB sees requests \( \mathrm{S}_0\mathrm{VC}_0 \) and \( \mathrm{S}_1\mathrm{VC}_0 \) . The \( \mathrm{D}_0\mathrm{VC}_1 \) ARB sees requests \( \mathrm{S}_0\mathrm{VC}_1 \) and \( \mathrm{S}_1\mathrm{VC}_1 \) . The \( \mathrm{D}_0\mathrm{VC}_0 \) ARB grants request \( \mathrm{S}_1\mathrm{VC}_0 \) and \( \mathrm{D}_0\mathrm{VC}_1 \) ARB grants request \( \mathrm{S}_0\mathrm{VC}_1 \) . VC select logic pointer, which is at \( \mathrm{D}_0\mathrm{VC}_0 \) , accept grants from \( \mathrm{D}_0\mathrm{VC}_0 \) ARB. The VC select logic pointer is updated to favor \( \mathrm{D}_{\mathrm{O}}\mathrm{VC}_1 \) ARB grants. The \( \mathrm{D}_0\mathrm{VC}_0 \) ARB pointer is updated to favor request \( \mathrm{S}_0\mathrm{VC}_0 \) .

[0179] Thus in the above example, all requests are granted in 4 cycles, and zero requests are skipped, thereby to eliminate starvation.

[0180] The virtual channel select logic typically decides which DV ARB grants need to be considered. Having conventional or simple LRU logic with a grant pointer updated for every grant from DV ARB will lead to unfairness between virtual channels, e.g. as shown in FIG. 5. In this example VC0 has requests from both S0 and S1 whereas VC1 has only a request from S0. With this kind of traffic pattern, S0VC1 gets 50% of the bandwidth, whereas remaining 50% bandwidth is split between S0VC0 and S1VC0. This bandwidth split is seen in the grant vector in FIG. 14. The reason for this unfairness is, typically, that the grant pointer of the virtual channel select logic is updated for every grant from DV ARB, irrespective of the number of requests presented to that DV ARB. However, this bandwidth aka BW unfairness may be remedied by updating the virtual channel select logic grant pointer only after all active requests in the selected DV ARB are serviced e.g. as shown in FIG. 15. Virtual channel select logic may have input (e.g. wrap input) from DV ARB's which indicates when all active requests have been serviced. After (or responsive to) receiving wrap input, the virtual channel select logic pointer may be updated to favor the next DV ARB. As is apparent from the grant vector of FIG. 15, all requests, irrespective of their virtual channels, may get equal bandwidth.

[0181] FIG. 16 shows a starvation free dispatch unit (Rolling RR-LRU) described herein for \( 2 \times 3 \) switch with 2 virtual channels (VCs) in FIG. 9.

[0182] FIGS. 17a-17b, taken together, show a pre-creditor crediting scheme with an existing RR-LRU dispatch unit for a \( 2 \times 3 \) switch with 2 virtual channels (VCs), shown in FIG. 9, which has area and power penalty.

[0183] Area: Pre-creditor vs Credit at dispatch: The table of FIG. 21 shows buffer depth for a \( 6 \times 6 \) switch with 2 virtual channels, assuming maximum transaction unit (MTU) 5, ready queue depth 1, and RTT (round trip latency excluding ready queue) 10. Extra credit indicates the credit which may be required to expose request/s from all sources to a destination per Virtual channel. From the table of FIG. 21, it is apparent that the pre-creditor scheme requires 2.7 times more credit compared to the "credit at dispatch" scheme. This factor increases with increase in switch size and in the number of virtual channels. A "credit at dispatch" scheme does not need a ready queue, thus the "credit at dispatch" crediting scheme is area efficient compared to the pre creditor scheme e.g. as shown in the table of FIG. 21.

[0184] These equations may be used for computation of credit:

[0185] Credit at dispatch

RTT+MTU

[0186] Pre creditor

RTT+MTU+ready queue depth+Extra credit (EC)

Where EC=(#src-1)*MTU

[0187] Performance: RR-LRU vs LRU-LRU: The graph of FIG. 20 shows ARB efficiency, comparing RR-LRU vs LRU-LRU arbitration schemes. From the graph it is apparent that in all test cases RR-LRU has more or higher or better performance compared to LRU-LRU, with a max performance gain of 30% and a min performance gain of 1%. These results are given for single beat only, for multi beat only, and for a mix of single beat and multi beat traffic, for a \( 6 \times 6 \) switch.

[0188] From the graph (ARB efficiency RR vs LRU) of FIG. 20, it is apparent that the RR-LRU arbitration scheme has performance gain over LRU-LRU arbitration and from the table of FIG. 21, it is apparent that creditor at dispatch has area, hence power benefit, over pre creditor. Creditor at dispatch with Rolling RR-LRU arbitration scheme has both area/power and performance benefits, and is starvation free. Thus, virtual channel starvation free Rolling RR-LRU iSLIP algorithm is a useful solution for switches generally.

[0189] FIGS. 18a-18b, taken together, show the "credit at dispatch" crediting scheme with existing RR-LRU dispatch unit (for \( 2 \times 3 \) switch with 2 virtual channels aka VCs in FIG. 9) which has a virtual channel (VC) starvation issue.

[0190] FIGS. 19a-19b, taken together, show the "credit at dispatch" crediting scheme with starvation free Rolling RR-LRU dispatch unit described herein, for \( 2 \times 3 \) switch with 2 virtual channels aka VCs in FIG. 9. Thus FIGS. 19a-19b illustrate a "credit at dispatch" scheme with a Rolling RR-LRU dispatch unit which is a starvation free scheme.

[0191] The term "all" is used herein for simplicity, to describe example embodiments. It is appreciated however that alternatively, whatever is said herein to be true of or to characterize or to pertain to, "all" members of, or "each" member of, or "every" member of, a certain set can also, in other embodiments, be true of, or characterize or pertain to, most but not all members of that set, or all but a few members of that set, or at least one (but less than all) member/s of the set.

[0192] For example, a scheme may mask "all" requests, as described herein. But alternatively, most but not all requests, or all but a few requests, or plural requests, but less than all, may be masked. To give another example, flow controls are used to prevent any packet drop within switches as described herein. But alternatively, flow controls may be used to prevent most but not all packet drop within switches, or all but a few packet drop within switches, or at least one (but less than all) packet drop/s within switches.

[0193] It is appreciated that software components of the present invention may, if desired, be implemented in ROM (read only memory) form. The software components may, generally, be implemented in firmware or hardware, if desired, using conventional techniques. It is further appreciated that the software components may be instantiated, for example as a computer program product, or on a tangible medium. In some cases, it may be possible to instantiate the software components as a signal interpretable by an appropriate computer, although such an instantiation may be excluded in certain embodiments of the present invention.

[0194] It is appreciated that various features of the invention which are, for clarity, described in the contexts of separate embodiments may also be provided in combination in a single embodiment. Conversely, various features of the invention which are, for brevity, described in the context of a single embodiment, may also be provided separately, or in any suitable sub-combination.

[0195] It will be appreciated by persons skilled in the art that the present invention is not limited by what has been particularly shown and described hereinabove. Rather the scope of the invention includes, inter alia, the appended claims and equivalents thereof.

1. A switching system having plural input ports and plural output ports and comprising:

an input queued switch with plural virtual channels, only one of which can, at a given time, access a given output port from among said plural output ports,

wherein the input queued switch includes an arbiter apparatus that controls said plural input ports and plural output ports to ensure that at least one input port, from among said plural input ports, transmits at most one cell at a time, and also that at least one output port, from among said plural output ports, which receives a cell, receives that cell over only 1 virtual channel (VC) from among said plural virtual channels,

wherein said arbiter apparatus functions as a dispatch unit in which at least one output port, from among said plural output ports, receives at most one cell at a time.

2. A system according to claim 1 wherein the arbiter apparatus comprises:

a first set of arbiters which selects, for at least one output port O,

at least one input port from among said plural input ports; and

at least one virtual channel from among said plural virtual channels characterized in that said at least one input port has at least one queued cell, whose destination is output port O, in each of said at least one virtual channel, and

a second set of arbiters, which selects, for each input port I from among said plural input ports, at least one output port \( \mathrm{O} \) , from among said output ports, characterized in that said first set of arbiters selected input port I for output port \( \mathrm{O} \) .

3. A system according to claim 2 wherein the first set includes, for each of plural output ports, a subset of arbiters to select, at least once, an input port I from among input ports which is requesting that output port as the input port I's destination and a virtual channel \( \mathrm{V} \) from among virtual channels which is requesting that output port as virtual channel V's destination, thereby to provide plural subsets of arbiters.

4. A system according to claim 3 wherein at least one subset of arbiters includes an arbiter per virtual channel, thereby to define a DV arbiter per virtual channel, thus providing plural DV arbiters.

5. A system according to claim 4 wherein the at least one subset of arbiters also includes virtual channel select logic to select among said plural DV arbiters.

6. A system according to claim 3 wherein plural input port requests all to a single virtual channel and whose destinations all comprise a single output port, are all connected to a single DV arbiter in a single subset of arbiters, whereas input port requests to different virtual channels, but whose destinations all comprise a single output port, are connected to different DV arbiters in a single subset of arbiters.

7. A system according to claim 4 wherein at least one DV arbiter uses an arbitration scheme to select among input ports, and wherein said arbitration scheme used by said DV arbiter comprises a Round-robin scheme which uses circular priority to grant the requests.

8. A system according to claim 7 wherein the DV arbiter updates said circular priority only after receiving an accept, from the second set of arbiters, through the virtual channel select logic.

9. A system according to claim 5 wherein the virtual channel select logic uses an arbitration scheme to select a DV arbiter to pass a granted input port, from among said plural input ports, to the second set of arbiters, from among plural DV arbiters which each have a granted source.

10. A system according to claim 9 wherein said arbitration scheme used by the virtual channel select logic comprises a round robin arbitration scheme.

11. A system according to claim 5 wherein the DV arbiter selected by the virtual channel select logic generates a WRAP signal when all active input ports in that DV arbiter are granted or before again granting an input port.

12. A system according to claim 5 wherein once the VC select logic has selected a DV arbiter, thereby to define a currently selected DV arbiter, the VC select logic moves to a new DV arbiter only after receiving a WRAP signal from the currently selected DV arbiter.

13. A system according to claim 5 wherein the virtual channel select logic passes an accept to a selected DV arbiter, when and only when the second set of arbiters accepts a grant from the first set of arbiters.

14. A system according to claim 2 wherein at least one arbiter in the second set of arbiters uses a priority scheme in which a request, which has a given priority, receives a grant before other requests, which have priorities lower than the given priority, receive grants.

15. A system according to claim 5 wherein said switch uses credit-based flow control, whereby packets are transmitted to an output port, from among said output ports, only when buffer space is known to exist at the destination of said output port, to avoid packet drop in at least one switch.

16. A system according to claim 15 wherein, to support said credit-based flow control, the switch maintains a counter for every destination per virtual channel, which keeps track of buffer space per destination by decrementing the counter for every packet sent to a given destination and incrementing the counter for every credit returned from said given destination, and wherein credits are returned from a destination D from among said output ports, whenever a destination buffer at destination D is freed up.

17. A system according to claim 16 wherein Virtual Output Queues store incoming packets, and wherein each destination's and virtual channel's credit counter generates a ready indication whenever a given destination and a given virtual channel have enough credit to accommodate a packet, and wherein, when the ready indication is asserted, requests to transmit packets through said switch in all input ports' Virtual Output Queue of said destination and virtual channel are exposed to the dispatch unit, else all requests to transmit packets through said switch are masked, thereby to provide a "credit at dispatch" scheme of credit-based flow control.

18. A switching method comprising:

providing an input queued switch with plural virtual channels, only one of which can, at a given time, access a given output port from among plural output ports; and

using an arbiter apparatus to control plural input ports and said plural output ports, to ensure that at least one input port, from among said plural input ports, transmits at most one cell at a time, and also that at least one output port, from among said plural output ports, which receives a cell, receives that cell over only one virtual channel (VC) from among said plural virtual channels,

thereby to function as a dispatch unit in which at least one output port, from among said plural output ports, receives at most one cell at a time.

19. A system according to claim 1 wherein the system has \( \mathrm{N} \) inputs, \( \mathrm{M} \) outputs, and \( \mathrm{K} \) virtual channels and wherein the arbiter apparatus finds a set of up to min (M, N) cells to transmit over the switch.

20. A system according to claim 14 and wherein said priority scheme comprises a round robin scheme.

21. A system according to claim 14 and wherein said priority scheme comprises a Least Recently Used (LRU) scheme in which at least one request which got a grant less recently, has higher priority relative to requests which got grants more recently.

22. A system according to claim 15 wherein, to support said credit-based flow control, the switch maintains a counter for every destination per virtual channel, which keeps track of buffer space per destination by incrementing the counter for every packet sent to a given destination, and decrementing the counter for every credit returned from said given destination and wherein credits are returned from a destination D from among said output ports, whenever a destination buffer at destination D is freed up.

US 2023/0070690 A1

23. A system according to claim 17 wherein the virtual channel select logic does not pass said given virtual channel's DV arbiter's grants when said ready indication is not high.

24. A system according to claim 17 wherein the DV arbiter does not grant inputs when said ready indication is not high.

25. A system according to claim 16 wherein the counter is incremented each time a packet is sent to said given destination and is decremented each time a credit returns from said given destination.

26. A system according to claim 2 wherein at least one arbiter, corresponding to a source S, in the second set of arbiters, uses a priority scheme to accept at least one grant, from among plural grants to source \( \mathrm{S} \) .

27. A system according to claim 2 wherein at least one arbiter in the second set of arbiters uses a priority scheme to accept a grant from among grants of DCS which have granted to this source.

28. A system according to claim 1 wherein said arbiter apparatus ensures that each input port, from among said plural input ports, transmits at most one cell at a time, and also that each output port, from among said plural output ports, which receives a cell, receives that cell over only 1 virtual channel (VC) from among said plural virtual channels,

and wherein said arbiter apparatus functions as a dispatch unit in which each output port, from among said plural output ports, receives at most one cell at a time.

29. A switching method comprising, in an input queued switch with plural virtual channels, only one of which can, at a given time, access a given output port from among plural output ports:

controlling plural input ports and said plural output ports, to ensure that at least one input port, from among said plural input ports, transmits at most one cell at a time, and also that at least one output port, from among said plural output ports, which receives a cell, receives that cell over only one virtual channel (VC) from among said plural virtual channels,

whereby at least one output port, from among said plural output ports, receives at most one cell at a time.