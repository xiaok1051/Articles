# 从 SR-IOV 到 vDPA：网卡与 DPU 的虚拟化数据面

> 一张物理网卡如何被切分给多台虚拟机，三种虚拟化形态的本质差异究竟在哪里。

## 引言

在数据中心与云环境中，一台物理服务器上通常运行着数十台虚拟机，而物理网卡的数量有限、成本高昂。若为每台虚拟机分配一张独立网卡，无论是端口数、PCIe 槽位还是采购成本都无法承受。若让所有虚拟机共用同一张网卡、由主机软件完成报文转发，数据面又要经过主机 CPU 的协议栈与多次内存拷贝，吞吐与延迟都无法满足 RDMA、NFV 这类对性能敏感的业务。随着 DPU 的普及，这一问题进一步延伸到设备侧：交换、安全与转发逻辑开始从主机下沉到网卡自身的处理器与硬件交换单元。于是，网卡自身的虚拟化成为绕不开的课题——如何让一张物理网卡在硬件层面被切分成多个互不干扰的实例，分别交给不同的虚拟机使用，并在必要时把转发与控制逻辑一并迁移到设备侧。

在进入这个话题之前，系列中讲 PCIe 驱动的那篇已经从主机侧说明了设备如何被驱动：BAR 如何映射、MMIO 如何访问寄存器、MSI-X 如何上报中断、DMA 如何在主机内存与设备之间搬运数据，以及 probe 流程如何把这一切串起来。讲解 RNIC 内部架构的那篇则转入设备内部，说明网卡为何要把工作拆成控制面与数据面两条通路、芯片上有哪些功能块、一条管理命令与一次数据收发分别在设备内部如何流转。这两篇的共同前提是「一张物理设备对应一台主机」。本篇把这个前提放宽：当同一张设备需要被切分、同时服务多台虚拟机，甚至下沉到 DPU 之上时，前述的 BAR、中断、DMA 与设备模型会发生怎样的变化。

本系列讨论的虚拟化方案主要有三种形态：guest 侧由 QEMU 模拟设备、数据面经由主机软件的 virtio 软件路径；把设备功能在硬件上切分并直通给虚拟机的 VF 直通（基于 SR-IOV）；以及让虚拟机保留 virtio 前端、把数据面交给硬件后端的 vDPA。三者实现路径差异很大，但主线论点一致——它们本质上都在回答同一个问题：数据面的控制权交给谁。是交给在主机软件中转发报文的 virtio 后端，是交给虚拟机内直接驱动硬件 VF 的 guest 驱动，还是交给既兼容 virtio、又由硬件执行收发的 vDPA 后端。此外，把交换与控制一并下沉到设备侧的 DPU，以及在其上以 SF（Scalable Function）与硬件 vSwitch 为基础设施的形态，则是本篇后续章节讨论的延伸。

全文分为两部分：原理篇共 6 章，依次介绍 VM 网络的三种形态，SR-IOV 与 VF 直通，eSwitch、representor 与规则卸载，vDPA 与热迁移，虚拟机里的 RDMA，以及 DPU 形态下的 SF、DPU 承载 vSwitch 的情形；源码篇共 5 章，分别跟读 VF 使能与生命周期，eSwitch 模式切换与 representor 注册，TC flower 规则卸载，vDPA 数据面，以及 guest RDMA 与 SF 的设备模型。

### 术语表

| 术语 | 含义 |
| --- | --- |
| PF | Physical Function，SR-IOV 中拥有完整配置能力、负责创建和管理 VF 的物理功能。 |
| VF | Virtual Function，由 PF 创建的轻量 PCIe 功能，可直通给虚拟机。 |
| SF | Scalable Function，由 devlink 创建的轻量切分单元，不依赖 SR-IOV Capability。 |
| eSwitch | 网卡内部的硬件交换单元，连接 uplink 与各 vport。 |
| vport | eSwitch 上的虚拟端口，每个 VF、SF、uplink 各对应一个。 |
| representor | 主机侧为 vport 暴露的影子网口，供 ip、tc、OVS 管理。 |
| vDPA | 一种让虚拟机使用 virtio 前端、由硬件后端完成数据面收发的加速框架。 |
| devlink | 内核的设备配置接口，用于管理 eSwitch 模式、端口、SF 等。 |

## 1. VM 网络的三种形态

虚拟化网卡要同时满足两组相互冲突的诉求：虚拟机既希望看到一块「标准」的网卡、从而无需改动即可运行、随时可以迁移，又希望收发性能贴近物理设备。围绕如何取舍，业界形成了三种典型形态——virtio 软件路径、VF 直通与 vDPA。三者表面上是三种实现，实质是在回答同一个问题：一次收发的控制权，到底落在软件、硬件，还是两者的分工之间。本章先分别刻画三种形态的数据通路与控制权归属，再横向对比，最后给出可用于自查的观察命令。

### 1.1 virtio 软件路径

guest 内看到的网卡并不是真实硬件，而是 QEMU 依据 virtio 规范模拟出来的设备。以 `virtio-net-pci` 为例，QEMU 在 guest 的 PCI 配置空间与 BAR 中伪造出一块网卡，guest 加载的是 virtio-net 驱动，而非厂商的原生驱动。驱动与设备之间以 virtqueue 交互；一个 virtqueue 由描述符表（descriptor table）、可用环（avail ring）与已用环（used ring）三者组成：描述符表登记缓冲区的地址与长度，avail ring 由驱动填写、告诉设备哪些描述符可以取走，used ring 则由设备填写、告诉驱动哪些描述符已经处理完毕。设备模型并不只是模拟队列：virtio 规范还定义了一组特性位（feature bits），guest 驱动与设备在初始化时协商要启用的能力，例如多队列、校验和卸载与合并缓冲区，QEMU 按需实现这些特性，因此 guest 看到的是一块能力受限于软件实现的网卡。

一次发送的流程可以拆成几步。guest 驱动把待发缓冲区登记进描述符、更新 avail ring，然后向设备的寄存器写入一次 kick。后端有两种常见接法，kick 的投递方式也随之不同。其一是 QEMU 进程内模拟收发的设备模型：kick 落在被模拟的 MMIO 地址上，处理器产生 vmexit，控制权交给 hypervisor，由 QEMU 用户态读出请求并完成收发。其二是 vhost-net，把处理下沉到内核线程：QEMU 启动时通过 ioctl 把 virtqueue 地址与 guest 内存映射交给内核，并把 kick 对应的 MMIO 地址注册为 ioeventfd；此后 guest 的每次 kick 由 KVM 直接向 eventfd 发信号、唤醒 vhost 内核线程，不再经过 QEMU 用户态。vhost 线程读出 avail ring 中的描述符，按地址取出 guest 缓冲区中的数据，再经 tap 设备注入主机协议栈或网桥。此后报文可能被本机某个 socket 接收，也可能经网桥或 Open vSwitch 转发到另一张网口、甚至另一个 virtio 设备，每一步都在主机软件中完成。

由于 vhost 线程运行在主机内核，访问 guest 内存需要借助 QEMU 建立的内存映射，把 guest 物理地址翻译为主机虚拟地址；报文在 guest 缓冲区与主机侧收发缓冲之间要经历拷贝。处理完成后，vhost 线程更新 used ring，再经 irqfd 触发中断注入，通知 guest 有新的完成项；下一次 kick 又经 ioeventfd 唤醒后端。整个过程里，guest 只负责发起描述符，真正的搬运与转发始终由 hypervisor 一侧的软件完成。

这条路径的好处是 guest 完全无需感知底层硬件：任何具备 virtio 驱动的系统都能直接启动，设备状态是纯软件结构，可以被完整保存与恢复，因而热迁移与快照都不依赖特定硬件，兼容性与可迁移性在三者中最好。代价则是每一个报文都要跨越 guest 与 hypervisor 的边界：kick 与通知各带来一次陷出与中断，数据还要经历多次内存访问与拷贝，吞吐与延迟受限于主机 CPU。控制权因此落在软件一侧——virtqueue 只是请求的载体，决定报文如何搬运、发往何处的，是 QEMU 与 vhost 组成的软件后端。

### 1.2 VF 直通

SR-IOV 让一张物理网卡在硬件上呈现为多个 PCIe 功能：PF 保留完整的配置与管理能力，负责创建与配置 VF；每个 VF 拥有独立的配置空间、BAR 与 MSI-X 中断，可被视为一块轻量网卡。VF 的数量与呈现方式由 PF 决定：主机通过写 PF 的 SR-IOV Capability 设置 NumVFs，启用后总线枚举出相应数量、各自拥有独立 BDF 的 VF，再逐个绑定到 `vfio-pci`。VF 直通的做法是把某个 VF 通过 VFIO 交给 guest：主机侧用 `vfio-pci` 接管该 VF，再借助 IOMMU（Intel VT-d 或 AMD-Vi）为 guest 建立地址翻译，使 VF 发出的 DMA 只能落在分配给该 guest 的内存范围内，既完成地址映射，也提供一层硬件隔离。

在这个模型里，guest 加载的是厂商原生驱动，例如 `mlx5_core` 的 VF 实例。驱动像操作一块真实网卡那样访问寄存器：doorbell 直接写入硬件，收发描述符通过 DMA 直接读写 guest 内存。除初始化阶段的配置外，报文从 guest 到硬件的路径上不再有 hypervisor 参与——没有 virtqueue 模拟，没有 vmexit，也没有主机侧的拷贝。这正是其性能得以贴近原生网卡的原因。从数据通路看，guest 应用的报文由原生驱动构造成描述符并写 doorbell，网卡按描述符直接 DMA 读取后发送；接收侧对称，硬件按接收环把报文直接写入 guest 内存并投递中断。整条通路上 hypervisor 只在建立阶段出现，此后不再被逐包唤醒。

代价随之而来。在纯直通、未启用 eSwitch 与 representor 的情况下，主机丧失了数据面的可见性：报文不再经过主机软件，主机无法直接查看或介入某个 VF 的流量；若要恢复这种可见性，则需借助网卡内的 eSwitch 与 representor 旁路，这部分留待讲 eSwitch 的章节展开。更棘手的是可迁移性——VF 的队列状态、doorbell 与在途 DMA 都驻留在硬件中，难以像软件设备那样被暂停、序列化再恢复，因此带直通 VF 的虚拟机通常无法直接热迁移。控制权落在硬件一侧：guest 驱动与网卡直接对话，hypervisor 退居初始化与 IOMMU 配置的角色。

### 1.3 vDPA

vDPA 试图同时保留 virtio 的兼容性与直通的性能，手段是把前端与后端拆开。guest 侧仍然看到标准的 virtio-net 设备，使用未经改动的 virtio 驱动，virtqueue 的布局与 virtio 规范完全一致；但在主机侧，virtqueue 不再由 QEMU 或 vhost 软件模拟，而是由 vDPA 框架把队列地址、大小与就绪状态通过一组配置操作下发到硬件。硬件后端据此直接到 guest 内存中读取描述符、执行收发，再把结果写回 used ring、直接向 guest 注入中断。kick 由 guest 写给硬件的 doorbell，通知也由硬件发出，数据面因此不经过主机 CPU。在主机侧，vDPA 设备经 vDPA 总线注册，向上可由 `vhost-vdpa` 暴露给 QEMU；QEMU 把它接到 guest 的 virtio-net 前端，前端与后端之间只交换队列与特性的配置，不再参与逐包处理。

由此可以刻画出一个清晰的划分：前端是软件，即 guest 内的 virtio 驱动；后端是硬件，即网卡上的收发引擎。兼容性来自前端——guest 无需厂商驱动，设备模型仍是 virtio。可迁移性同样来自前端——设备状态以 virtio 的形式存在；在硬件后端与迁移框架均支持队列暂停、状态保存与恢复（含脏页跟踪）的前提下，其迁移流程可与软件 virtio 保持一致，这是 vDPA 相比纯 VF 直通的关键改进，迁移的细节留待专章展开。性能则来自后端——报文由硬件直接搬运，绕开了陷出与拷贝。

限制也源于这一划分。数据面被约束在 virtio 的数据模型之内：队列数量、特性位与卸载能力都要映射到 virtio 的语义中，硬件某些超出该模型的能力无法直接暴露给 guest；同时它要求网卡本身提供 vDPA 支持。控制权于是被一分为二——控制面以 virtio 的软件形式呈现给 guest 与迁移框架，数据面则交给硬件执行，这正是它兼顾兼容与性能的取舍所在。

### 1.4 三种形态对比

![三种虚拟化形态对比：virtio 软件路径、VF 直通与 vDPA](../images/24-nic-virt-three-modes.png)

上图把三条路径并排对照：virtio 软件路径的收发全程经过 QEMU 或 vhost；VF 直通让 guest 驱动直连硬件；vDPA 则前端保留 virtio、后端交给硬件。沿性能、隔离、可管控性与可迁移性四个维度归纳如下。

| 形态 | 性能 | 隔离 | 可管控性 | 可迁移性 |
| --- | --- | --- | --- | --- |
| virtio 软件路径 | 较低，每个报文需经陷出与多次内存访问 | 由 hypervisor 的软件边界保证，依赖主机实现 | 最强，全部流量经过主机，策略与观测可直接施加 | 最好，设备状态为纯软件结构，可完整序列化 |
| VF 直通 | 接近原生，数据面绕过 hypervisor | 由 IOMMU 提供硬件级的 DMA 隔离 | 较弱，数据面不经过主机，需借 eSwitch 与 representor 旁路管控 | 困难，硬件队列状态难以暂停与序列化 |
| vDPA | 接近原生，收发由硬件后端直接完成 | 硬件队列隔离，控制面经 virtio 暴露 | 中等，控制面可管、数据面不经过主机 | 较好，virtio 状态可序列化，但需硬件支持暂停与恢复 |

三种形态没有一种能在所有维度上占优。virtio 软件路径以性能换取兼容、管控与迁移的便利；VF 直通以可管控性与可迁移性换取接近原生的性能；vDPA 则在两者之间取折中，用 virtio 前端保留兼容与迁移语义、用硬件后端换回性能，但受制于 virtio 模型的表达力与硬件支持程度。需要强调的是，上表的四个维度都是定性判断，具体强弱还取决于实现细节：软件后端的效率随 vhost 的成熟度与多队列优化而变化，VF 的可迁移性取决于厂商是否提供设备状态跟踪，vDPA 的可用性则取决于硬件对队列暂停与恢复的支持程度。因此，选择的落点并不是「谁更快」，而是「谁把控制权放在了业务可接受的位置」——性能敏感且可牺牲迁移的业务倾向于把控制权交给硬件，需要精细管控与弹性迁移的业务则倾向于留在软件。

### 1.5 可复现观察命令

本节命令用于在具备 SR-IOV 网卡的主机上自行印证前述概念，属可选的动手环节；不具备相应硬件的读者可以跳过，不影响对原理的理解。命令中的 `<BDF>` 需替换为网卡 PF 的 PCI 地址，形如 `0000:3b:00.0`。

- `sudo lspci -vv -s <BDF>`：查看设备的 SR-IOV Capability。读取扩展能力需要 root 权限，故以 `sudo` 运行；从中读取 NumVFs 与 VF 使能状态，确认 PF 最多可切出多少 VF、当前是否已启用。
- `ip link show`：查看 PF 网口及其下挂的 VF 列表，确认 VF 是否已经生成。
- `devlink dev eswitch show pci/<BDF>`：查看该设备 eSwitch 的当前模式（例如 legacy 或 switchdev），它是后续讨论规则卸载与 representor 的前提；该命令适用于 mlx5 这类支持 eSwitch 的驱动。

## 2. SR-IOV 与 VF 直通

上一章把 VF 直通列为三种形态之一，并指出它的数据面绕过 hypervisor。本章下沉一层，说明这张「轻量网卡」在 PCIe 层面是如何被切分出来的、主机与 guest 各自承担什么职责，以及直通在性能之外为什么离不开 IOMMU。理解这条链路，是后续讨论 eSwitch 管控与热迁移的基础。

### 2.1 PF 与 VF 的切分模型

SR-IOV 把一个物理 PCIe 功能拆成两类实体。一类是 PF（Physical Function），保留完整的配置空间、BAR 与管理能力，负责切分与配置；另一类是由它创建出来的若干 VF（Virtual Function），每一个都是独立的 PCIe 功能，拥有各自的配置空间、BAR 与 MSI-X 中断表，在总线上对应各自的路由 ID（即 BDF）。VF 在硬件上是轻量的功能实例，与 PF 共享同一套物理端口、PHY 与大部分收发引擎，并没有独立的物理网络接口；它之所以看起来像一块独立网卡，是因为配置空间与 BAR 被切分，DMA 与中断可以按功能独立寻址。

一个 PF 最多能切出多少 VF 由设备能力决定：TotalVFs 报告硬件支持的最大 VF 数，InitialVFs 报告复位后默认可用的 VF 数（可小于 TotalVFs），而 NumVFs 是当前使能数，不超过 TotalVFs。VF 的呈现方式与启用数量，则由 SR-IOV Extended Capability 中的若干字段控制：

| 字段 | 作用 |
| --- | --- |
| VF Enable | SR-IOV Control 中的使能位。置位后 VF 才真正生效、可被枚举与访问；清零则 VF 关闭。VF 能否被访问还受 SR-IOV Control 中 VF MSE（Memory Space Enable）位控制。 |
| NumVFs | 当前启用的 VF 数量。写 0 关闭全部 VF；规范要求修改该字段前先把 VF Enable 清零。 |
| TotalVFs / InitialVFs | 只读。TotalVFs 报告硬件支持的最大 VF 数；InitialVFs 报告复位后默认可用的 VF 数，可小于 TotalVFs。 |
| First VF Offset | VF1 的路由 ID 相对 PF 的偏移，用于推算第一个 VF 的 BDF。 |
| VF Stride | 相邻两个 VF 的路由 ID 步长。偏移与步长一起，即可算出全部 VF 的 BDF。 |
| VF BAR0–5 | 描述系统为每个 VF 分配的 BAR 窗口尺寸，为 VF 提供资源窗口。 |
| VF Device ID | 报告 VF 对外呈现的 PCI 设备 ID。 |

在硬件实现上，每个 VF 的 BAR 大小由上述能力字段给出，系统在启用 VF 时按这些尺寸为每个 VF 分配各自的 BAR 窗口。这些窗口与 PF 自身的 BAR 相互独立，是系统眼中的独立资源；在硬件内部它们通常来自同一块寄存器地址空间的切分，但这一内部布局对系统并不可见。这也是必须先由 PF 驱动完成资源分配、VF 才能被枚举的原因：VF 本身不具备配置自身地址资源的能力。

VF 与 PF 的差异不止于 BAR 的切分。按规范，VF 的配置空间不包含 SR-IOV Extended Capability，它既不能再创建下一层 VF，也不具备管理其他功能的能力；其 Device ID、BAR 与 MSI-X 各自独立，主机据此把它当作一块普通 PCIe 设备对待。VF 的路由 ID 落在 PF 规划好的区间内，主机侧则通过 sysfs 中的 physfn 链接记录二者的从属关系。当 VF 数量较多、单条总线不足以容纳时，还需借助 ARI（Alternative Routing-ID Interpretation）扩展功能号空间，此时 VF Stride 以功能号为粒度；未启用 ARI 时，VF 往往要跨总线排布。因此 VF 数量上限既受硬件能力约束，也受拓扑与 ARI 支持情况的约束。

### 2.2 VF 使能流程

使能的入口在主机侧。Linux 为 PF 的 PCI 设备导出 `sriov_numvfs` 属性，写入一个非零数值即请求创建相应数量的 VF。写入即触发 PF 驱动注册的 `sriov_configure` 回调；按规范要求，NumVFs 只能在 VF Enable 清零时修改，因此驱动先完成这一前提、把 NumVFs 设为目标值并备好 VF 所需资源，再置位 VF Enable 使之生效。启用之后，PCI 核心依据 First VF Offset 与 VF Stride 推算出每个 VF 的 BDF，逐个建立 `pci_dev`，标记其为 virtfn 并记录所属 PF（physfn），VF 随之出现在总线上。

接着是把 VF 交给 guest。常见做法是先将 VF 从主机驱动解绑、绑定到 `vfio-pci`：主机侧由 VFIO 接管该 VF 的 BAR、MSI-X 与 DMA，并借助 IOMMU 为它建立隔离的地址域；随后 QEMU 以 `-device vfio-pci,host=<VF BDF>` 把它映射进 guest 的配置空间。guest 启动后枚举到这块设备，按厂商与设备 ID 加载原生驱动的 VF 实例，例如 `mlx5_core`。至此 VF 由 guest 内的驱动操作，收发与中断都在 guest 视角下完成。

绑定并非只有 VFIO 一种去向。同一张网卡的 VF 也可以留在主机上由普通驱动使用，或交给 DPDK 这类用户态框架，或在未启用虚拟化时直接作为一块网口工作；具体选择取决于这个 VF 要服务的是虚拟机、容器还是主机自身的进程。对直通而言，关键在于让 VFIO 成为该 VF 在主机侧的唯一所有者，避免主机驱动与 guest 驱动同时操作同一份硬件状态。

这里有一条容易忽略的分工：创建与管理 VF 的始终是主机侧的 PF 驱动。主机上的 PF 驱动必须保持加载，VF 才存在；把 VF 绑定到 `vfio-pci` 只是转移了这一个功能的使用权，并不接管 PF 的切分职责。一旦卸载 PF 驱动或对 PF 做复位，VF 会随之消失，guest 内的设备也会失效。VF 驱动本身运行在 guest 内，只负责操作这一个功能，不参与 VF 的创建。两侧职责分离，正是 SR-IOV 能同时服务多台虚拟机的结构前提。

生命周期上还有两点值得留意。其一是复位：VF 在被重新分配前通常要经过一次 Function Level Reset，清空队列与在途状态，避免上一任使用者的残留影响到下一任。其二是控制面协同：VF 自己只持有数据面所需的资源，多数设备上，队列创建、内存注册等操作仍需经 PF 一侧转交硬件完成，因此 guest 内的 VF 驱动看似独立，实际仍依赖主机侧 PF 驱动的配合。这也解释了为何 PF 驱动出现异常会同时波及所有下挂的 VF。

### 2.3 数据路径与 Doorbell

![SR-IOV 切分与 IOMMU 数据路径](../images/24-nic-virt-sriov.png)

VF 被直通后，guest 驱动对硬件的访问不再经过 hypervisor 的软件模拟。发送时，驱动在 guest 内存中构造好描述符，把描述符地址与队列索引写入 VF 的 doorbell 寄存器；这是对 VF BAR 的一次普通 MMIO 写，由于该 BAR 已映射进 guest，这次写直接落到硬件，不产生 vmexit。网卡依据 doorbell 中的队列索引定位发送环，再按描述符里的地址直接 DMA 读取 guest 内存中的数据并发送。接收侧对称：硬件按接收环把报文直接写入 guest 内存，再通过 VF 的 MSI-X 向 guest 投递中断。除初始化阶段的配置外，逐包路径上 hypervisor 不再出现，也没有主机侧的拷贝与协议栈处理。这正是 VF 直通性能接近原生网卡的原因：控制权交给了 guest 驱动与硬件，hypervisor 退居配置与地址翻译的角色。

需要区分的是配置空间与数据面。VF 的 PCI 配置空间访问仍由 VFIO 与 QEMU 截获并模拟，读写配置寄存器依旧会产生陷出；但收发所依赖的 BAR 映射已在建立阶段完成对接，逐包路径不再经过这一层。中断的投递同样走硬件直通：VFIO 把 MSI-X 向量与 eventfd 关联，硬件触发中断后经 irqfd 直接注入 guest，不依赖主机线程转发。队列侧也有类似的批量化设计，驱动把一批描述符登记完毕后只写一次 doorbell，硬件据此批量取走请求，减少 MMIO 次数；每个 VF 拥有自己独立的 doorbell 页与中断向量，彼此互不干扰。

同一条路径也解释了它的代价。数据面不经过主机软件，主机便失去了对它的可见性与介入点，相关管控需借助 eSwitch 与 representor 旁路，后续讨论 eSwitch 与 representor 的章节会展开。更难处理的是状态：队列、doorbell 与在途 DMA 都驻留在硬件中，缺乏统一的暂停与序列化接口，虚拟机监控器难以像对待软件设备那样把这些状态完整保存下来，带直通 VF 的虚拟机因此通常无法直接热迁移。性能的来源与管控的缺口相伴而生。

### 2.4 IOMMU、SMMU 与 ATS/PASID

直通之所以在安全上可行，前提是设备侧的 DMA 也被约束在 guest 的内存范围内，承担这一职责的是 IOMMU。在 x86 上它体现为 Intel VT-d 或 AMD-Vi，在 Arm 上则是 SMMU（System MMU）。IOMMU 位于设备与内存之间，对设备发出的每一次 DMA 做地址重映射：设备看到的是 IOVA，IOMMU 按每个设备的地址域把它翻译为主机物理地址，并检查访问是否越界。VFIO 正是利用这一机制，为直通的 VF 建立只覆盖该 guest 内存的映射；一旦 VF 试图访问范围之外的地址，翻译失败、访问被拦截。若没有 IOMMU，一个有缺陷或恶意的 VF 就能对主机任意内存发起 DMA，直通便无从谈起。因此 IOMMU 不是性能优化项，而是直通的安全底线。

ATS（Address Translation Services）在此之上减少翻译开销。启用后，设备可以就某个地址向 IOMMU 发起翻译请求，把结果缓存在设备内的地址转换缓存（ATC）中，后续 DMA 直接使用缓存结果，不必每次都交由 IOMMU 查表。其思路与 CPU 侧的地址缓存一致，只是发生在设备一侧。

PASID（Process Address Space ID）则为 DMA 附带地址空间标识。TLP 中携带的 PASID 让同一个设备可以同时代表多个地址空间发起访问，IOMMU 据此为不同 PASID 选择不同的翻译上下文。在虚拟化与共享虚拟地址（SVA）场景中，PASID 使设备能区分属于不同进程或不同地址空间的访存，从而在单个设备上实现更细粒度的隔离与寻址。三者的分工可以概括为：IOMMU 决定一次 DMA 能否访问某块内存，ATS 让地址翻译结果可在设备侧缓存，PASID 则标明这次访问属于哪个地址空间。页表的具体格式与 TLB 的替换细节不在本章展开。

回到隔离粒度：它由 IOMMU group 决定。IOMMU 以 group 为最小单位建立地址域，同一 group 内的设备只能分配给同一台虚拟机，无法拆分给不同 guest；一个 VF 能否被单独直通，取决于它是否与 PF 及其他 VF 分属不同的 group，而这通常要求 PCIe 拓扑提供 ACS（Access Control Services）支持。PASID 在设备直通中并非隔离所必需——每个 VF 已有独立的地址域，足以把 DMA 限制在 guest 内存内——它的价值主要体现在共享虚拟地址等需要单设备承载多个地址空间的场景。理解这三者的分工，也就理解了直通方案在安全边界上的依赖：不是 VF 本身可信，而是 IOMMU 让不可信的 VF 也只能访问被允许的内存。

### 2.5 可复现观察命令

本节命令用于在具备 SR-IOV 网卡的主机上印证前述概念，属可选的动手环节。命令中的 `<PF>` 需替换为 PF 的网口名（如 `ens1f0`），`<VF BDF>` 需替换为某个 VF 的 PCI 地址（如 `0000:3b:00.2`）。

- `cat /sys/class/net/<PF>/device/sriov_numvfs`：读取该 PF 已启用的 VF 数量；该属性即前述 NumVFs 字段在 sysfs 中的呈现，写入它即可创建或销毁 VF。
- `ip link show`：列出 PF、VF 网口及其在 PF 上的 vf 配置行（MAC、VLAN、信任状态等）。
- `sudo lspci -vv -s <VF BDF>`：查看该 VF 的配置空间，其中可见其 BAR 与 MSI-X 能力；结合 `/sys/bus/pci/devices/<VF BDF>/physfn` 链接，可确认它由哪个 PF 创建。

## 3. eSwitch、representor 与规则卸载

## 4. vDPA 与热迁移

## 5. 虚拟机里的 RDMA

## 6. DPU 形态：SF 与 DPU 上的 vSwitch

## 7. 源码：VF 使能与生命周期

## 8. 源码：eSwitch 模式切换与 representor 注册

## 9. 源码：TC flower 规则卸载

## 10. 源码：vDPA 数据面

## 11. 源码：guest RDMA 与 SF 的设备模型

## 收尾
