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

上一章讨论了 VF 直通：数据面交给 guest 驱动与硬件，代价是主机失去了对 VF 流量的介入点。要在恢复管控的同时又不把逐包转发拖回主机 CPU，就需要网卡内部提供一个可以下策略的硬件交换单元：报文在硬件内按规则决定去向，主机只负责把规则装入设备。本章围绕这一机制展开，先说明 eSwitch 与 vport 的结构，再说明主机侧如何经由 representor 管理它们，随后交代 switchdev 模式的切换与代价，最后说明 OVS 与 tc 规则如何编译并卸载到硬件执行。

### 3.1 eSwitch 与 vport

eSwitch 是网卡内部的一个硬件交换单元，位于物理上联口（uplink）与若干虚拟端口之间。它不像 Open vSwitch 那样运行在主机 CPU 上，而是嵌在网卡芯片里的一块转发逻辑，承担端口之间的二层转发、过滤与动作执行。一张物理网卡经 uplink 与外部网络相连，内部则分发出多个虚拟端口，分别对应不同的使用者；报文从哪一侧进来、应当送往哪个端口，都由这块交换单元决定。

这些虚拟端口称为 vport。VF、SF 以及 uplink 各自在 eSwitch 上对应一个 vport：一个 VF 被创建后，硬件为它分配一个 vport，这个 VF 收发的报文在 eSwitch 看来都是从该 vport 进出；SF 同理；uplink 自身也占一个 vport，代表通往外部网络的出口。PF 通常也持有一个对应的 vport，用于承载主机自身的报文。vport 在设备内部以端口 ID 标识，这条 ID 是硬件转发时定位端口的依据，也正是主机侧把规则挂到指定端口的锚点。在 devlink 的端口模型里，每个 vport 对应一个 devlink port，port 记录着它与 VF、SF 或 uplink 的关系以及 vport 编号；主机把规则写到某个端口句柄，驱动再依据编号定位设备内的 vport。VF、SF 的创建与销毁对应 vport 的分配与回收，这层对应关系由 PF 驱动在设备侧维护，对上层则通过 devlink 展示。

转发在 eSwitch 硬件内完成。从 uplink 进入的报文按报文特征（目的 MAC、VLAN、以太类型、五元组等）匹配规则，被定向到某个 vport；从某个 vport 发出的报文，同样按规则决定是走上联口、发往另一个 vport，还是被丢弃。在两个 vport 之间直接转发的情形称为 hairpin，即报文在交换单元内部从一个虚拟端口绕回另一个虚拟端口、不经过外部网络，典型用于同一主机内两台虚拟机之间的互通。eSwitch 的转发表由控制面下发，而非依赖硬件自主学习；端口之间允许哪些流向、以何种方式转发，都需要由规则事先定义，未加规则的方向则按默认行为处理。整个匹配与转发由硬件流水线执行，主机 CPU 不参与逐包处理，正是这一点让 VF 直通在获得管控的同时保住了性能。主机的作用因此体现在控制面——把规则写好，而不是在数据面搬运报文。

### 3.2 representor

![eSwitch、vport 与 representor 拓扑](../images/24-nic-virt-eswitch.png)

主机侧如何管理这些 vport？做法是为每个 vport 暴露一个影子网口，称为 representor。representor 是绑定在 PF 驱动之上的一个普通 netdev，出现在 `ip link` 的列表中，因此 `ip`、`tc`、Open vSwitch 这些主机侧工具可以像操作真实网口那样对它配置。它承载的是控制入口，而非对应的数据面：在 representor 上下发的规则，会被驱动翻译为设备侧的转发配置，作用于它代表的那个 vport；报文本身并不一定经过这个网口。

按代表的端口不同，representor 分为几类。uplink representor 代表物理上联口，其入口方向对应从外部网络进入设备的报文，通常在 OVS 中作为「上联」一侧接入，写在其上的规则即影响从外部进来的流量。VF representor 代表某个 VF 的 vport；挂在某个 representor 入口（ingress）方向的规则，匹配的是从该 vport 送入 eSwitch 的报文——对 VF representor 而言，即 guest 由该 VF 发出的上行流量，可按源 MAC、IP、传输层端口等字段对它分流。若要过滤或重定向发往某个 VF 的报文，规则需挂在其它端口的入口方向，例如在 uplink representor 的 ingress 上匹配，再用 `mirred egress redirect dev <vf-rep>` 之类的动作转发到该 VF 的 representor。SF representor 同理，代表某个 SF 的 vport。三类 representor 共用同一套管理接口，区别只在于它们背后挂接的是哪个 vport；representor 的数量随 VF、SF 的数量增长，一台运行大量虚拟机的宿主机上会出现与之对应的成组 representor。

需要强调的是，representor 并不是对应虚拟网口的数据面副本，也不是那块 VF 网卡在主机侧的一份拷贝。它的存在是为了给主机软件一个可寻址的配置句柄；只有当规则明确要求把报文送往该 representor 时（例如慢路径处理或控制报文），报文才会被重定向到它的内核协议栈。把「在 representor 上挂规则」理解为「向对应 vport 下发策略」，是理解后续卸载过程的关键；二者的对应关系由驱动依据 devlink port 与 vport 编号建立。一个 representor 与它所代表的 vport 一一对应，移除 representor 只是撤去了该 vport 在主机侧的配置入口，并不等于删除 vport 本身——vport 随 VF、SF 的存在而存在，representor 是它在主机侧的管理映射。

### 3.3 switchdev 模式

PF 驱动有两种工作模式，决定 representor 是否存在、转发策略由谁决定。在普通网卡模式（legacy 模式）下，驱动不注册 representor，eSwitch 按硬件的默认行为转发，主机软件无法对这些 vport 之间的转发施加精细策略。在 switchdev 模式下，驱动把每个 vport 注册为一个 representor，并把 vport 之间的转发决策交给主机侧软件：由 `tc` 或 OVS 下发规则，硬件 eSwitch 负责执行。模式经 devlink 设置，是前文观察命令中 `devlink dev eswitch` 一类操作的直接对象。模式以 PF 为单位设置，同一 PF 下的所有 VF 与 SF 共享这一模式，因此一次切换会波及这个 PF 所属的全部 vport，而非某一个虚拟端口。

switchdev 模式是规则卸载的前提。只有切到该模式，主机才握有每个 vport 的配置句柄（representor），才能把针对某个 VF 或 SF 的转发策略写进硬件。它实质上是把「谁决定转发」从硬件的默认行为转交到主机软件：软件持有策略，硬件执行策略。这一划分与本章开头所述的目标一致——管控回到主机，而转发仍留在硬件。

两种模式之间的切换并非无副作用的开关。切换时驱动需要拆解并重建 eSwitch 的转发路径：销毁旧的端口对象、注册或撤销 representor、重置已有的转发规则，返回普通模式时先前下发的规则也随之失效。这些动作会打断正在运行的流量，造成该网卡上各 vport 转发路径的短暂中断。因此切换模式应在维护窗口内进行，而不宜在线操作。切回普通模式时，此前在 switchdev 下建立的 representor 与规则随之被一并移除；反过来，从普通模式切入 switchdev 之后，同样需要重新下发全部策略。这一代价是规划虚拟化网卡运维时必须预先计入的。

### 3.4 OVS/TC 规则卸载

switchdev 模式下，转发策略由主机软件定义、执行由硬件完成，二者的衔接就是规则卸载。控制面仍在软件：管理员或编排系统通过 OVS 流表或 `tc` 的 flower 分类器表达转发意图——报文应当如何分类、命中后执行什么动作（转发到哪个端口、丢弃、做封装等）。数据面则交给硬件 eSwitch：软件把规则编译成硬件可执行的流表项装入设备，匹配与动作都在硬件内完成。

![OVS/TC 规则卸载到 eSwitch 的路径](../images/24-nic-virt-tc-offload.png)

以 `tc` 为例，flower 分类器用一组匹配字段（如源/目的 MAC、IP 地址、传输层端口、VLAN）连同动作来描述一条规则，规则通过 `dev` 参数绑定到某个 representor、通过方向参数绑定到入口或出口方向。以入口方向的规则为例，它匹配的是从该 representor 所代表 vport 送入 eSwitch 的报文；驱动接到规则后，把它从 flower 的表示形式翻译为设备侧流表项：匹配字段被编码为硬件可识别的匹配键与掩码，动作被翻译为硬件动作，整条规则被安装到该 vport 对应的流表位置。安装完成后，从该 vport 进入 eSwitch 的报文在硬件内按流表匹配并执行动作，不再上交主机。OVS 经由同样的机制把它的流表下沉到硬件：OVS 的 datapath 流表被转换为 flower 规则，再沿上述路径装入 eSwitch，因此一条流在软件规则与硬件流表之间存在明确的对应关系。规则是否真正落入硬件，可由规则条目上的卸载状态标记判断：`tc` 在查询规则时会标明其是否已装载进硬件（例如 `in_hw` 标记），据此可以区分「软件已接受」与「硬件已执行」两种状态。

未命中任何规则的报文走慢路径。硬件将其作为「未命中」上报，驱动把这类报文送到代表对应 vport 的软件路径（例如 OVS 的 datapath 或该 representor 的内核协议栈），由软件处理并决定去向。软件在首次处理某条流后，可以把对应的规则卸载到硬件，此后属于同一条流的报文便走快路径，由硬件直接转发。快慢路径的分工正是卸载的意义所在：少数首包经过软件以建立规则，绝大多数后续报文由硬件处理，主机 CPU 的逐包负担因而大幅降低。需要留意的是，此时控制面与数据面是分离的——规则写在软件、执行在硬件，因此既能通过软件侧接口查看与更新已下发的策略，实际转发又由硬件承担；一旦硬件流表的容量或匹配能力不足以容纳某条规则，报文只能回到慢路径处理，卸载的效果也随之受限。

### 3.5 可复现观察命令

本节命令用于在支持 eSwitch 的网卡（如 mlx5 系列）上印证前述概念，属可选的动手环节。命令中的 `<BDF>` 需替换为 PF 的 PCI 地址（形如 `0000:3b:00.0`），`<rep>` 需替换为某个 representor 的网口名。

- `devlink dev eswitch show pci/<BDF>`：查看该设备 eSwitch 当前所处的模式（例如 legacy 或 switchdev），据此判断 representor 是否存在、规则能否卸载。
- `devlink dev eswitch set pci/<BDF> mode switchdev`：把设备切换到 switchdev 模式，切换后驱动才会注册 representor。该操作会重置转发状态、拆解并重建转发路径，影响正在运行的流量，必须在维护窗口执行。
- `devlink port show`：查看 eSwitch 的各个端口及其类型（uplink、VF、SF），确认 vport 与 devlink port 的对应关系。
- `ip link show`：查看主机侧暴露的 representor 网口，通常以上联口名加后缀或编号的方式命名，可与上一条命令中的端口对应起来。
- `tc filter show dev <rep> ingress`：查看挂在某个 representor 入口方向的 tc 规则，即已经下发到对应 vport 的策略。

## 4. vDPA 与热迁移

前文讨论 eSwitch 与规则卸载的章节说明了 VF 直通下主机如何借硬件交换单元恢复管控，却也留下一个未解的取舍：VF 直通的数据面虽接近原生，但队列、doorbell 与在途 DMA 都驻留硬件，缺少统一的序列化接口，带直通的虚拟机因而难以热迁移。三种形态概览里曾提到，vDPA 以 virtio 前端保留兼容与迁移语义、以硬件后端换回性能，迁移的细节留待专章展开，本章即落在此处。下面下沉一层，说明 vDPA 框架在主机侧如何组织设备、vhost-vdpa 如何把它接到 guest 的 virtio 前端、数据面为何不必经过主机 CPU 逐包处理，以及这套划分如何使热迁移成为可能。

### 4.1 vDPA 框架的两层模型

vDPA 在内核中是作为一条总线与一套框架注册的，其定位是把支持 virtio 数据模型的硬件统一暴露给上层，不绑定任何具体厂商。框架把设备能力抽象为两层：管理设备 mgmtdev 与数据设备 vdpa device。

mgmtdev 是管理实体，代表一块能够提供 vDPA 能力的底层设备，例如某个 PCI 功能。它自身不直接向 guest 提供数据通道，职责是创建、销毁与配置数据设备。系统中有哪些管理设备、它们分别支持哪种设备类型（如 net），可由 `vdpa mgmtdev show` 列出。vDPA 因此不是为某一家厂商定制的私有机制，而是各厂商驱动把自身注册进框架后共享的一套接口。

vdpa device 是数据实体，由某个 mgmtdev 创建。它向 virtio 前端提供一组 virtqueue，以及设备状态与协商后的特性位；对外描述的是队列数量与大小、可用特性、设备状态等 virtio 语义，而非厂商私有的寄存器布局。创建一个 vdpa device 后，可对其做使能、禁用、设置队列等操作。一个 mgmtdev 可以创建多个 vdpa device，每个设备拥有自己的 virtqueue 资源，能创建的数量取决于具体驱动与硬件。区别在于 mgmtdev 与 vdpa device 之间的分工是按 virtio 语义定义的，而非按 PCIe 功能的物理切分。每个 vdpa device 以独立设备名的形式注册在 `/sys/bus/vdpa` 下（如 vdpa0），并对应一个字符设备，供上层的 vhost-vdpa 后端打开使用。

两层之间由一组配置操作衔接：框架定义读取设备配置空间、设置状态位、下发 virtqueue 地址与大小等操作，由底层驱动实现，上层则通过这些操作驱动设备。这组配置操作就是后文反复出现的「控制路径」，它与逐包收发所依赖的「数据路径」是两回事。

### 4.2 vhost-vdpa 与 virtio 前端对接

vdpa device 只是框架内的对象，要让 QEMU 使用，还需一个后端把它的 virtqueue 接入 guest 的 virtio 前端。承担这一角色的是 vhost-vdpa，它是内核 vhost 子系统中的 vDPA 后端。

vhost-vdpa 与 vhost-net 并列于 vhost 子系统，二者的差别在于后端由谁执行收发：vhost-net 由主机内核线程逐包处理软件 virtio 环，vhost-vdpa 则把 virtqueue 交给硬件，后端自身不参与逐包搬运。QEMU 通过打开某个 vdpa device 对应的字符设备接入这个后端；设备创建后，该字符设备出现在 `/dev` 下，QEMU 以 vhost-vdpa 的形式把它接到 virtio-net 设备。在 QEMU 命令行上，这一接法体现为一对参数——一个绑定到该字符设备的 netdev，以及以该 netdev 为后端的 virtio-net-pci 设备，二者都不引入厂商专用的设备类型，因此 guest 一侧也无需厂商驱动。

对接发生在 guest 启动的初始化阶段。guest 内的 virtio-net 驱动按 virtio 规范完成特性协商、创建 virtqueue，QEMU 则把这些队列的地址、大小与就绪状态，连同协商后的特性位，经 vhost-vdpa 的接口下发；vhost-vdpa 再调用框架的配置操作，把队列信息交给底层硬件。此后前端与后端不再逐包交互，仅在队列与状态变更时交换配置。由于 guest 看到的始终是标准的 virtio-net 设备——同样的 PCI 配置空间、同样的 feature bits、同样的 virtqueue 布局——virtio 驱动无需任何改动，任何自带 virtio 驱动的系统都能直接使用。兼容性正来自这一层：设备模型仍是 virtio，而非厂商原生设备。

这里已能看出控制路径与数据路径的分野。控制路径自 guest 的配置请求出发，经 QEMU、vhost-vdpa、框架配置操作抵达硬件，负责建立和修改队列；数据路径则由前端与硬件直接往来，下一节展开。把两者分开，是理解 vDPA 数据面与迁移的前提。

### 4.3 数据面

![vDPA 框架与数据面：virtio 前端对接硬件后端](../images/24-nic-virt-vdpa.png)

virtqueue 是 guest 内存中的结构，由描述符表、可用环与已用环组成。在配置阶段，vhost-vdpa 已把队列的地址与大小经框架交给硬件，硬件因此获知 virtqueue 在 guest 内存中的位置，后续可自行访问，无需主机软件代为读环。

一次发送的路径如下。guest 驱动把待发缓冲区登记进描述符、更新可用环，然后写 doorbell。doorbell 被映射进 guest 的地址空间，这次 MMIO 写直接落到硬件，不产生 vmexit；硬件据此定位发送环，按描述符中登记的地址直接 DMA 读取 guest 内存中的数据并发送。接收侧对称：硬件按接收环把报文直接 DMA 写入 guest 内存，再向 guest 注入中断，驱动在中断处理中读取已用环、归还缓冲区。这些队列地址在使用前会被翻译到设备可访问的地址域（启用 IOMMU 时即经其映射），使设备能在自己的地址域内访问 guest 内存，隔离方式与 VF 直通一致。

与纯软件 virtio 相比，差别在于省去了一层软件环。软件路径中，可用环由 QEMU 或 vhost 内核线程读取，缓冲区数据由软件取出、转发，处理完成后再由软件回写已用环、注入通知；这一读环、取数据、转发、回写的过程构成另一层「环」，逐包消耗主机 CPU。vDPA 把这层环交给硬件，硬件直接读描述符、取数据、回写完成项，软件环随之消失，只剩 virtio 前端与硬件之间的一组硬件队列。

与 VF 直通相比，差别在于语义仍是 virtio。guest 驱动是 virtio 驱动而非厂商原生驱动，队列结构、特性位与中断方式都由 virtio 规范定义；硬件在内部按厂商实现完成收发，但对外呈现的仍是 virtio 队列。数据面虽由硬件执行，走的却是 virtio 的数据模型，这正是它兼顾兼容与性能的取舍：既拿到了硬件直连的性能，又保留了 virtio 的抽象。

### 4.4 热迁移

热迁移要在不停机的前提下，把一台主机上运行中的设备状态搬到另一台主机。可迁移的前提因此很明确：设备完成一次收发所依赖的状态能够被打包、传输并在目标主机上重建。vDPA 之所以能迁移，关键在于需要迁移的状态集中在可控的控制路径上，而数据面硬件只需在切换窗口短暂配合暂停。

迁移涉及的状态可分三类。其一是 virtqueue 的配置状态：队列数量、大小、地址，以及协商后的特性位与设备配置空间（如 MAC、MTU）。这些都以 virtio 语义存在，由 vhost-vdpa 与框架持有，可通过配置操作读取、保存，再在目标主机按同样的操作写回。其二是设备状态位，即 virtio 规范定义的 ACKNOWLEDGE、DRIVER、DRIVER_OK 等，它们刻画设备当前处于初始化、就绪还是运行阶段，是恢复时重建状态的依据。其三是脏页跟踪：预拷贝阶段 guest 仍在运行、内存仍在被改写，要保证目标主机上的内存一致，需跟踪这一过程中被修改的页，在最终切换前把剩余差量同步过去；硬件作为 DMA 的发起者，其对 guest 内存的写入也须纳入这一跟踪。

一次迁移的过程可概括为三个阶段。运行期：开启脏页跟踪，guest 继续运行，内存按多轮预拷贝同步到目标主机，每轮只传送自上一轮以来被改写的脏页。切换窗口：暂停 vCPU 与设备，使硬件停止取走新描述符、把已处理项回写、冻结在途操作，随后做最后一次差量同步，并保存 virtio 设备状态（队列配置、特性位与设备状态位）。目标端：按保存的状态重建 virtqueue 与设备，恢复特性位与设备状态位，再恢复 guest 运行。由此可见，「暂停」只发生在切换窗口这一短暂阶段，运行期与预拷贝阶段 guest 并不停机。协议与状态格式的具体细节不在本章展开，此处关心的是这些状态是否恰好在可暂停、可序列化的位置上。

这正是 vDPA 相对 VF 直通的差别所在。VF 的队列游标、doorbell、在途 DMA 以及硬件内部的处理进度都驻留在硬件中，且没有像 virtio 那样标准化的状态描述，主机无法通用地暂停、读出并重建——带直通 VF 的虚拟机因此通常无法直接热迁移，除非厂商另行提供专门的迁移支持，这一情形留待讨论 guest RDMA 的章节再议。vDPA 用 virtio 前端把状态收拢到控制路径，用统一的配置操作使状态可读可写，硬件只需支持在暂停点冻结，迁移便得以成立。

需要强调的是，vDPA 的这一能力并非无条件，它要求硬件后端支持队列暂停与恢复，能按 virtio 语义保存与重建状态，并能配合脏页跟踪；框架提供了统一接口，但某一型号设备能否真正迁移，仍取决于硬件、驱动与迁移框架各自的支持程度。由于读写这些状态都走同一组框架操作，迁移逻辑不必为每个厂商单独编写，厂商之间的差别仅在于驱动对这些操作的实现程度。换言之，vDPA 把「可迁移」从硬件私有的黑盒问题，转成了框架层面可描述、可验证的问题，至于具体设备做到哪一步，须以硬件与框架的实测为准。

### 4.5 可复现观察命令

本节命令用于在具备 vDPA 能力的网卡上印证前述概念，属可选的动手环节，需要 root 权限。命令中的 `<BDF>` 需替换为该管理设备对应的 PCI 地址，形如 `0000:3b:00.0`。

- `vdpa mgmtdev show`：列出系统中可用的管理设备及其支持的设备类型，确认有哪些底层设备可以创建 vDPA 设备。
- `vdpa dev add name vdpa0 mgmtdev pci/<BDF>`：基于指定管理设备创建一个名为 vdpa0 的 vDPA 设备。该操作会切出队列、占用硬件资源，应在测试环境执行，不宜在生产业务网卡上随意操作。
- `vdpa dev del vdpa0`：删除该 vdpa 设备并释放其占用的队列与硬件资源。
- `vdpa dev show`：查看已创建的 vDPA 设备及其状态，确认 vdpa0 是否成功创建、对应哪个管理设备。
- `ip link show vdpa0`：查看该 vDPA 设备在主机侧对应的网口 vdpa0，确认网口已随设备创建而生成。

## 5. 虚拟机里的 RDMA

前几章讨论的虚拟化形态都围绕以太网数据面展开：VF 直通把网卡切给虚拟机，eSwitch 与 representor 恢复主机侧管控，vDPA 以 virtio 前端换回可迁移性。对 RDMA 而言，情形有所不同。RDMA 的语义建立在 verbs 之上——应用通过 QP、CQ、MR 直接向网卡下发工作请求，由硬件完成 DMA 与传输，整条路径既不经过内核协议栈，也不经过主机软件转发。这决定了让虚拟机使用 RDMA 最直接的做法是把一个 VF 直通给 guest，由 guest 自己运行完整的 RDMA 驱动栈。本章据此展开：先说明 guest 内这套栈如何组织、控制与数据路径如何落到 VF 硬件，再从主机侧观察同一张 VF 的 vport 与 GID，随后讨论为什么带 RDMA 的虚拟机难以热迁移，最后给出可复现的观察命令。

### 5.1 guest 内的完整 RDMA 栈

![虚拟机内的 RDMA 栈与主机侧 vport 的对应关系](../images/24-nic-virt-vm-rdma.png)

VF 直通给 guest 之后，guest 内部看到的不再是一块需要 virtio 模拟的网卡，而是一块带 RDMA 能力的 PCIe 功能。guest 的 PCI 子系统枚举到它，按厂商与设备 ID 加载 `mlx5_core` 的 VF 实例；这个实例与主机上 PF 所用的驱动同源，只是运行在 guest 内、只操作这一个 VF。`mlx5_core` 负责最贴近硬件的一层：映射 BAR、建立命令通道、处理中断与事件队列，为上层提供与设备对话的基础设施。

在 `mlx5_core` 之上，`mlx5_ib` 作为 RDMA 设备驱动注册一个 IB 设备，向内核 RDMA 子系统报告它的端口、GID 表与能力。再往上是由 `ib_core` 承载的通用 verbs 层：它统一各个厂商 IB 设备的接口，把用户态发来的请求分派到具体的厂商驱动。用户态一侧则是 `rdma-core` 提供的库，应用调用 `ibv_open_device`、`ibv_create_qp`、`ibv_post_send` 这类 `ibv_*` API，经 `/dev/infiniband` 下的 uverbs 设备与内核交互。

于是 guest 内的栈自下而上依次为：硬件、`mlx5_core`（VF 实例）、`mlx5_ib`、`ib_core`，最上层是用户态的 `rdma-core` 与 `ibv_*` 接口。反过来从用户态看，一次 verbs 调用向下穿过 `rdma-core`、`ib_core`、`mlx5_ib`，再由 `mlx5_core` 落到 VF 的硬件寄存器与队列。这条链路与物理机上运行 RDMA 时别无二致，差别只在于最底层的设备是一个 VF，而非整张网卡。正因如此，guest 视角下它就是一块真实的 HCA：`ibv_devices` 能列出它，`ibv_devinfo` 能读到它的端口与固件信息，应用无需任何改动即可运行。

控制路径与数据路径都在 guest 与 VF 硬件之间完成。控制路径指创建 QP、CQ、MR 这类对象的操作：用户态经 uverbs 把请求交给 `ib_core`、`mlx5_ib`，再由 `mlx5_core` 通过命令通道提交给硬件，硬件分配资源并返回句柄，这条路径要经过一次系统调用进入 guest 内核。数据路径则几乎不再陷入内核：队列内存由用户态分配并经 uverbs 注册，doorbell 与 UAR 页则经 mmap 映射到用户态，此后应用直接把工作请求写入发送队列并敲 doorbell，硬件据此直接 DMA 读取 guest 内存并发送，完成后把完成项写入 CQ。逐包不经过 hypervisor、也无主机侧拷贝，这一点与前述 VF 直通的数据路径相同；RDMA 的特殊之处在于它在此之上叠加了 GID、QP、CQ、MR 这组资源维度。

需要说明一处与主机侧的耦合：guest 内的 `mlx5_core` 虽然独立操作 VF，但某些需要较高权限的命令（例如涉及端口配置或全局资源的操作）仍要经主机侧 PF 驱动转交硬件完成，这与前述讨论 VF 直通时所述的控制面协同一致。VF 自身不具备配置全局资源的能力，因此 PF 驱动必须保持加载；一旦 PF 侧出现异常或复位，guest 内的 RDMA 设备也会随之受影响。

这套栈随之遵循 VF 的生命周期。guest 内核在枚举到 VF 时依次 probe `mlx5_core` 与 `mlx5_ib`，后者注册 IB 设备、使 `ibv_*` 接口可见；当 VF 被复位、从 guest 中移除，或 guest 关机时，两者按相反顺序拆除，IB 设备从 `ib_core` 注销，应用已建立的 QP 与 MR 随之失效。也正因如此，直通 VF 的生命周期与主机侧 PF 的状态绑在一起：PF 一旦被卸载或复位，VF 消失，guest 内由这套栈暴露的 HCA 也随之消失，正在运行的 RDMA 连接随之中断。理解这一耦合，是后续讨论迁移为何困难的前提之一。

### 5.2 PF 侧的视野与 vport 映射

从主机侧看，这块在 guest 内被当作 HCA 使用的 VF，只是 eSwitch 上的一个 vport。VF 创建时，PF 驱动在设备内为它分配端口资源并登记对应的 vport，devlink 端口模型据此记录 vport 与 VF 的从属关系；VF 收发的报文在 eSwitch 内部都以该 vport 的身份进出。guest 内的 RDMA 设备之所以能收发，前提正是这个 vport 已被正确配置并与物理上联口连通；vport 未就绪，guest 内的端口便无法承载流量。

资源划分与管控由 PF 驱动承担。VF 能使用多少队列、能注册多少内存区域、能用哪些 GID，都受 PF 的分配与策略约束；PF 负责把这些资源切分给各个 VF，并在 VF 复位或回收时清理其占用，避免上一任使用者的残留影响下一任。这种「VF 执行、PF 管控」的分工，与以太网 VF 的情形同构，只是 RDMA 侧多了一层与 GID、QP 相关的资源维度，管控的内容因此更宽。

再看 guest 内 HCA 的端口与物理端口的关系。一块 RDMA 网卡在主机上有一个物理端口，对应一个 netdev；在 RDMA 子系统里它呈现为一个 IB 端口。VF 直通给 guest 后，guest 内的 IB 设备同样报告一个端口，但其背后共享的是同一张网卡的物理端口与收发引擎。端口的身份主要由 GID 刻画：GID 是一个 128 位标识，在 RoCE 场景下由端口的 MAC 或 IP 地址连同 RoCE 版本构造——RoCEv1 的 GID 基于 MAC 派生，RoCEv2 的 GID 则由该端口的 IPv4 或 IPv6 地址派生；一个 IB 端口通常维护一张 GID 表，按版本与地址各占若干条目。因此 guest 内看到的 GID，取决于分配给这个 VF 的 MAC 与 IP，而非物理端口本身；把握住「GID 由地址与 RoCE 版本构造」这一点，即可理解 guest 内端口身份的来源，具体表项格式不在本章展开。

主机侧要观察或配置这个 vport，仍借助前述讨论 eSwitch 与 representor 的章节所介绍的 VF representor 机制；就 RDMA 而言，主机通过它能看到该 VF 对应的端口与报文计数，却仍看不到 guest 内 QP、CQ、MR 的运行状态。

### 5.3 RDMA 热迁移为什么困难

把一台运行 RDMA 业务的虚拟机热迁移到另一台主机，难在状态的分布与形态。一次收发所依赖的状态并非集中在一处，而是散落在多个对象与表中：QP 含有发送与接收队列的游标、序号与连接上下文，CQ 含有消费指针与事件状态，MR 登记着已注册内存的地址与访问权限，GID 表则记录在端口上、可依据地址配置重建。这些对象一部分驻留在硬件内部，一部分以硬件可见的表项形式存在，彼此之间还有关联——QP 指向它所使用的 CQ 与 MR，完成项按 QP 汇入 CQ。要迁移就得把这一整组相互关联的状态在同一时刻冻结、读出并重建。

问题在于，GID 表虽可依据地址配置重建，但 QP、CQ、MR 及在途状态缺乏统一的暂停与序列化接口。virtio 之所以可迁移，是因为它的队列、特性位与设备状态都由规范统一定义，可以被逐项读出、保存再写回；而 RDMA 的 QP、CQ、MR 状态是厂商私有的硬件结构，没有一套跨厂商的、可逐字段读写的标准描述，主机无法像对待 virtio 设备那样把整份状态打包。更棘手的是纯直通下的可见性：VF 的状态只存在于硬件与 guest 驱动之间，主机侧根本看不到某个 QP 当前处理到哪一条工作请求、在途 DMA 是否已经完成、哪一次完成事件尚未上报，自然也无从在迁移时把它冻结并转存。

还有一层协议层面的复杂性。RDMA 连接是有状态的、两端的：本地 QP 一旦被冻结，远端并不知情，未确认的工作请求可能被重传，连接上下文也可能因超时而失效；迁移因此不能只在本地冻结，还要让远端在切换窗口内与目标端重新对齐。这与 virtio 的情形不同——virtio 的收发是本地的前端与后端之间的事，迁移时只需设备两端配合，不牵涉第三个远端实体。冻结本地状态、协调远端、在目标端重建连接上下文，这三件事叠加在一起，使 RDMA 的迁移远比搬动一个无连接的网卡复杂。

vDPA 式的划分在这里难以直接套用。vDPA 能把状态收拢到控制路径，是因为它迁移的是一台 virtio 网络设备——前端是标准 virtio，后端硬件只需在暂停点配合冻结。RDMA 设备没有等价的通用前端：verbs 的语义直接建立在硬件队列与内存注册之上，没有一层像 virtio 那样把状态抽象出来、可供迁移框架统一处理的中间表示。缺少这层前端，vDPA 式「前端可序列化、后端可冻结」的划分便失去了着力点。

当前的努力集中在设备层面。以内核在 Linux v6.12 中的进展为准，除了通用的 `vfio-pci`，还提供了针对 mlx5 的 VFIO 变体驱动，并配套了 VF 迁移所需的基础设施，使 VF 的状态可以在源端保存、在目标端恢复，从而为带直通 VF 的虚拟机迁移提供一条路径。但这类能力的边界必须如实看待：它是否可用、能迁移到什么程度，取决于具体的硬件与固件版本；而 RDMA 资源本身（QP、CQ、MR、GID 等上层对象）能否被完整迁移，支持仍然有限。换言之，VF 层面的迁移框架已经出现，但这并不等于「带 RDMA 应用的虚拟机可以无缝热迁移」——设备的迁移与业务状态的接续并非同一件事。因此在现阶段，带 RDMA 的虚拟机迁移仍应按「有条件的、依赖硬件与厂商支持」来规划，而不宜当作通用方案。

### 5.4 可复现观察命令

本节命令用于在具备 RDMA 网卡与 SR-IOV 能力的环境中印证前述概念，属可选的动手环节，需要相应的硬件，以及 rdma-core（`ibv_*` 工具，收发测试可用 `perftest`）与 iproute2（`rdma`、`devlink`）两套工具。guest 内的命令需在直通 VF 的虚拟机中执行，主机侧命令需在宿主机上执行。

guest 内：

- `rdma link show`：列出 guest 内的 RDMA 设备与端口状态，确认 VF 已作为一块 HCA 出现。
- `ibv_devices`：列出 guest 内可见的 IB 设备名，验证 `ibv_*` 接口能够发现这块设备。
- `ibv_devinfo -v`：查看设备与端口的详细信息，包括端口状态、GID 表、固件版本与能力位，可据此对照前述端口与 GID 的来源。

主机侧：

- `devlink port show`：查看 VF 在 eSwitch 上的 devlink 端口与 vport 归属，端口模型与 representor 的对应关系见前述讨论 eSwitch 与 representor 的章节。
- `rdma link show`：列出 RDMA 设备与端口，以及其与 netdev 的对应关系；vport 归属由上一条 `devlink port show` 观察。

这些命令呈现的是设备与端口的静态信息与连接状态，不涉及收发性能；若要验证数据路径，可在两台均启用 RDMA 的主机或虚拟机之间用 `perftest` 做基本的连通与收发测试，具体结果随硬件与环境而异，不应作为通用结论。

## 6. DPU 形态：SF 与 DPU 上的 vSwitch

前几章讨论的虚拟化都发生在主机之内：VF 把网卡切给虚拟机，eSwitch 与 representor 把管控收回主机，vDPA 用 virtio 前端换回可迁移性，guest 内的 RDMA 则把整条 verbs 栈搬进虚拟机。这些形态有一个共同前提——切分与转发由主机侧的 PF 驱动主导，eSwitch 由主机配置。随着 DPU 的普及，这个前提开始松动：交换、安全与转发逻辑逐步从主机下沉到网卡自身的处理器与硬件交换单元，切分单元也从 VF 转向更轻量、可按需创建的实体。本章讨论这一形态赖以成立的两个基础设施——SF（Scalable Function）与 DPU 承载的 vSwitch。行文上先说明 SF 这一切分单元如何创建、如何呈现，再把它与 VF 并排对比、交代取舍，随后说明 DPU 如何在设备内部承载 vSwitch，最后给出可复现的观察命令。

### 6.1 Scalable Function

SF 是一种比 VF 更轻量的切分单元。它与 VF 的相似之处在于都把 PF 的资源切出一份、独立成可被驱动操作的功能实例，不同之处在于呈现方式不依赖 PCIe。VF 是真正的 PCIe 功能，拥有独立的配置空间、BAR 与 MSI-X 中断表，必须经总线枚举才能出现；SF 则不走这条路径——它不依赖 PF 的 SR-IOV Capability，也不占用独立的 PCIe BAR 与配置空间，因而不在 PCIe 总线的枚举空间之内。设备之所以能提供这种切分，是因为切分所需的资源由 PF 在设备内部直接划出，不必为每一个实例伪造一份完整的 PCIe 功能。

SF 的创建与销毁由 devlink 发起。在 devlink 的端口模型里，SF 以一个端口的形式建模，其 `flavour` 取值为 `pcisf`；这个端口记录着两样标识：`pfnum` 指明它归属哪个 PF，`sfnum` 则是这个 SF 的编号。创建一条 SF 端口，等同于向 PF 驱动请求切出一份功能资源；销毁它则回收这份资源。编号由使用者给出，驱动据此在设备内定位并分配对应的实例。

创建之后还需激活，SF 才真正生效。激活的实质是让 PF 驱动把这个实例以 auxiliary device 的形式注册到 auxiliary 总线上。auxiliary bus 是一条用于承载「由父设备切出的子设备」的总线，它不要求子设备拥有独立的 PCIe 配置空间，正好契合 SF 这种依附于 PF 的实例。auxiliary device 出现后，对应的驱动按设备名匹配并 probe，向上注册操作系统可见的实体——通常是一个 netdev，具备 RDMA 能力的设备还会同时注册一个 IB 设备。至此 SF 才像一块网卡那样出现在系统里，可被 `ip`、`tc`、OVS 或 RDMA 工具使用。需要强调的是，`devlink port add` 之后端口先以 inactive 状态存在（`devlink port show` 可见），执行 `state active` 后才创建 auxiliary device 并绑定驱动。

SF 名字里的「可扩展」正落在这里。由于不占用 PCIe 总线的枚举空间，SF 的数量不再受 Bus 号、ARI 或 VF Stride 这类拓扑约束的限制，而是按需创建：需要多少就请求多少，用毕即销毁。在容器或 DPU 这类需要大量轻量网络实例的场景里，这一特性比 VF 更合适——VF 的切分粒度受硬件能力与总线拓扑双重制约，而 SF 把数量约束交还给设备自身的资源。也正因如此，SF 常被用作容器网络与 DPU 上虚拟端口的切分单元。

从系统视角看，SF 最终呈现为一个 auxiliary 设备名，按名字即可判断它属于哪块 PF、编号多少，这一命名与 devlink 端口里的 `pfnum`、`sfnum` 相互印证。驱动据此把 SF 与它的 devlink port、vport 一一对应起来，管理侧无需依赖 PCIe BDF 即可定位某一个实例，这也是它不占用总线枚举空间所带来的直接便利。

SF 接入的仍是同一套 eSwitch。每创建一个 SF，设备便为它分配一个 vport，并建立从 SF 到该 vport 的对应关系；这与 VF 的情形同构，SF 收发的报文在 eSwitch 内部同样以该 vport 的身份进出。主机侧或 DPU 侧为这个 vport 暴露一个 SF representor，`ip`、`tc`、OVS 即可像操作 VF representor 那样对它下发策略。换言之，SF 虽不以 PCIe 功能的形式出现，却在 eSwitch、vport 与 representor 这层模型里与 VF 站在同一位置——它更换的是实例如何呈现给系统，而非报文如何转发。

SF 的生命周期依附于 PF。SF 由 PF 驱动在设备内切分，创建与激活都经 devlink 交给 PF 驱动执行；一旦 PF 驱动卸载或 PF 被复位，其下所有 SF 随之消失。因此在把 SF 交给容器或虚拟机使用时，主机（或 DPU）侧的 PF 驱动必须保持运行，这与 VF 依赖 PF 的前提一致。与 VF 的差别在于回收粒度：SF 可以逐条创建、逐条销毁，不必像写 `sriov_numvfs` 那样一次性调整整组 VF 的数量，这种细粒度使 SF 更适合按需伸缩的场景。

### 6.2 SF 与 VF 的取舍

把 SF 与 VF 并排来看，二者的差别集中在创建路径、资源呈现与数量约束三处。

| 维度 | VF | SF |
| --- | --- | --- |
| 创建方式 | 写 PF 的 SR-IOV Capability，经 `sriov_numvfs` 等接口设置使能数量 | 经 devlink 创建端口，`flavour` 取 `pcisf`，以 `pfnum` 与 `sfnum` 标识 |
| 配置空间来源 | 拥有独立的 PCIe 配置空间与 BAR、MSI-X | 由 PF 代管，经 auxiliary bus 呈现，不占独立 PCIe 配置空间 |
| 数量与总线约束 | 受 Bus 号、ARI、VF Stride 等拓扑与硬件能力双重限制 | 不受 PCIe 总线枚举空间限制，按需创建与销毁 |
| 驱动绑定路径 | 作为 PCIe 功能被总线枚举，由 PCI 驱动 probe | 以 auxiliary device 注册，由 auxiliary 驱动 probe |
| 典型场景 | 传统虚拟机直通，一 VF 服务一 guest | DPU 与容器规模切分，数量弹性、随用随建 |

从这张表可以看出，VF 与 SF 并不是同一事物的两个版本，而是针对不同约束的两种切分方式。VF 以「完整的 PCIe 功能」换取通用性：任何能枚举 PCIe 的系统都能直接使用，代价是每个 VF 都占用配置空间、BAR 与总线资源，数量受总线拓扑限制，其创建经 `sriov_numvfs` 这类 sysfs 接口一次性设定，配套工具与运维习惯也相对成熟。SF 则以「放弃独立 PCIe 呈现」换取数量弹性：配置交给 PF 代管、实例挂在 auxiliary 总线上，省去了前者的资源开销与拓扑约束，创建、激活、销毁均经 devlink 端口接口逐步完成，可逐条处理，但只能出现在支持 auxiliary bus 与 devlink 的新式驱动与内核上，适用范围不如 VF 普适。二者并不互斥，同一张 PF 可以同时提供 VF 与 SF。选择哪一种，取决于场景更看重通用、可直通的虚拟机，还是规模弹性优先的容器与 DPU 切分。

### 6.3 DPU 承载 vSwitch

![SF、devlink port 与 DPU 承载的 vSwitch](../images/24-nic-virt-dpu-sf.png)

前面讨论的切分与转发，都假设 PF 驱动运行在主机上、eSwitch 由主机配置。DPU 改变了这一分工。DPU 是一块自带处理器与硬件交换单元的设备，主机把它当作网卡使用，而它自身可以运行一套完整的软件栈。于是原先在主机上运行的 Open vSwitch、vRouter 这类转发与控制逻辑，可以整体下沉到 DPU 上运行；主机不再为租户间与出口转发承担逐包开销，自身的协议栈与控制流量仍在主机侧运行。

在这套分工里，DPU 同时管理两侧的端口：一侧是通往外部网络的 uplink，另一侧是面向 host 的端口。host 上的计算实例通过 SF 或 VF 接入 DPU 的 eSwitch，它们的数据面在 DPU 的交换单元内完成转发，控制面则由运行在 DPU 上的 OVS 或 vRouter 定义。SF 在这里扮演切分单元的角色：SF 创建在 DPU 暴露给 host 的 PF 上，由该 PF 所在域的 devlink 发起创建，其 vport 与 SF representor 归 eSwitch 所在域（DPU/ECPF）统一编排。这与前几章「主机管理 eSwitch」的结构同构，只是管理者从主机移到了 DPU 自身。

这条分工的关键，在于把「端口」拆成两层来看。对 host 而言，它看到的只是接入 DPU 的 SF 或 VF，以及与之对应的网口；真正决定报文去向的 eSwitch 与规则位于 DPU 一侧，host 既不下发也不持有。对 DPU 而言，它既能看到各 host 端口的 vport 与 representor，又能看到通往外部网络的 uplink，两端都在它的掌控之下，转发策略因而可以在设备内部统一编排。这种集中也带来运维视角的变化：排查一条 host 流量的路径，不再只看主机上的 OVS 流表，而要同时观察 DPU 上的规则与 vport 状态；SF、VF 的端口、representor 与规则都集中在 DPU 的 devlink 与 tc、OVS 接口上。

分工改变的不仅是位置，还有边界。转发逻辑下沉之后，主机与 DPU 之间形成一条新的信任边界：主机上的租户流量要经 DPU 转发，DPU 因此处在数据通路的必经之处，主机对这些流量的可见性随之减弱。故障域同样随之变化——DPU 上的转发或控制面一旦异常，影响的是它承载的全部 host 端口，而非某一条流。这些影响涉及安全与高可用的设计，超出本章范围，此处只指出：把转发下沉到 DPU，换取的是主机 CPU 的卸载与数据面的集中管控，代价则是把一部分信任与可靠性责任一并交给设备侧。SF 之所以常与这种形态配套，也正因为它能按需创建、随实例伸缩，与 DPU 上频繁增删的租户端口相契合。

### 6.4 可复现观察命令

本节命令用于在支持 SF 的网卡（以 mlx5 系列为例）上印证前述概念，属可选的动手环节。命令中的 `<BDF>` 需替换为 PF 的 PCI 地址（形如 `0000:3b:00.0`），`<port>` 需替换为 `devlink port show` 中该 SF 端口的标识，`<N>` 为自行指定的 SF 编号。命令均需 root 权限，且不同内核与驱动版本对 SF 的支持程度不一，实际可用的字段以本机 `devlink` 的输出为准。

- `devlink port add pci/<BDF> flavour pcisf pfnum 0 sfnum <N>`：在指定 PF 上创建一个 SF 端口，`pfnum` 指明所属 PF，`sfnum` 为该 SF 的编号，即前述建模为 `flavour pcisf` 的端口；若固件或驱动未启用 SF 支持，或资源上限不足，该命令会报错，具体以本机为准。
- `devlink port function set pci/<BDF>/<port> state active`：激活该 SF，使其以 auxiliary device 形式被枚举并绑定驱动，从而注册出 netdev（或 RDMA 设备）。激活会实际切出并占用硬件资源，应在测试环境执行。
- `devlink port show`：查看包括 SF 在内的各端口及其类型，确认 SF 端口已创建、归属于哪个 PF。
- `devlink dev show`：查看设备与辅助设备（auxiliary device）的呈现，确认 SF 激活后对应的 auxiliary 设备是否出现。

## 7. 源码：VF 使能与生命周期

原理篇讨论 VF 直通时指出，创建与管理 VF 的始终是主机侧 PF 驱动，guest 内的驱动只负责操作这一个功能。本章下沉到源码，沿 `mlx5_core` 驱动跟读这条分工在内核中的落点：主机写 sysfs 后如何进入驱动回调，PF 驱动如何备好资源并触发 VF 枚举，关闭时按什么顺序拆解，以及 VF 在 guest 内加载时如何识别自身身份、避免重复 PF 的切分职责。以下以 Linux v6.12 为准，代码取自 `drivers/net/ethernet/mellanox/mlx5/core/sriov.c`、`main.c` 与 `drivers/pci/iov.c`；行号随版本可能变动，定位时应以函数名为准。

### 7.1 从 sysfs 到 sriov_configure

主机通过 PF 的 sysfs 属性 `sriov_numvfs` 控制 VF 数量。该属性由 PCI 核心在 `drivers/pci/iov.c` 中导出，写入处理函数 `sriov_numvfs_store`（`iov.c:415`）完成一系列校验后才交给驱动。它先以 `kstrtou16` 解析数值（423），超过 TotalVFs 时返回 `-ERANGE`（426 为判断行、427 为返回行）；随后 `device_lock` 锁住设备（429），若请求数量与当前 `num_VFs` 相同则直接返回（431）；PF 未绑定驱动（435）或驱动未注册 `sriov_configure` 回调（442）均返回 `-ENOENT`；请求为 0 时走停用分支（450），而希望在已有 VF 的状态下再次使能则拒绝并返回 `-EBUSY`（455-459）。校验通过后，核心调用驱动的 `sriov_configure(pdev, num_vfs)`（462），并核对返回值与请求数量。

驱动的挂接点在 `main.c` 的 `pci_driver` 结构中：`mlx5_core_driver`（`main.c:2271`）以 `.sriov_configure = mlx5_core_sriov_configure`（2280）注册回调。该函数定义于 `sriov.c:213`，签名与 PCI 核心约定一致，按数量分派到使能与停用两条路径：

```c
int mlx5_core_sriov_configure(struct pci_dev *pdev, int num_vfs)
{
	struct mlx5_core_dev *dev = pci_get_drvdata(pdev);
	struct mlx5_core_sriov *sriov = &dev->priv.sriov;
	int err = 0;

	mlx5_core_dbg(dev, "requested num_vfs %d\n", num_vfs);

	if (num_vfs)
		err = mlx5_sriov_enable(pdev, num_vfs);
	else
		mlx5_sriov_disable(pdev, true);

	if (!err)
		sriov->num_vfs = num_vfs;
	return err ? err : num_vfs;
}
```

成功时函数返回请求的 `num_vfs`（`return err ? err : num_vfs;`）；即便个别 VF 使能失败、在设备侧以 `continue` 跳过，返回值仍是请求的数量，不会因此减少。这里还体现了 SR-IOV 的一条硬性约束：VF 只支持整体停用，不支持部分关闭。`sriov_numvfs_store` 因此在 `num_VFs` 非零时拒绝再次使能并返回 `-EBUSY`（455-459），要求先写 0 关掉全部 VF、再写目标数量——这与规范中「NumVFs 只能在 VF Enable 清零时修改」一致。至于返回值的语义，核心仅在驱动返回值与请求数不一致时告警（`%d VFs requested; only %d enabled`），并不会按返回值回改记录；此时 NumVFs 已由 `sriov_enable` 内的 `pci_iov_set_numvfs`（iov.c:675）按请求值写入。至此，一次 sysfs 写入被转成驱动内部的一次使能或停用调用。

### 7.2 VF 使能流程

![VF 使能调用链](../images/24-nic-virt-code-vf.png)

使能分为设备侧与 PCI 侧两段，由 `mlx5_sriov_enable`（`sriov.c:179`，static）串起。它先取 devlink 锁，调用 `mlx5_device_enable_sriov` 完成设备侧的 VF 准备（186），随即释放锁（188），再在锁外调用 `pci_enable_sriov` 触发 PCI 层的枚举（193）——devlink 锁只保护设备侧准备，并不覆盖 `pci_enable_sriov`。两段的顺序不能颠倒：设备侧要先把 VF 在硬件中使能、备好资源，PCI 层才能把它们作为功能实例呈现到总线上。

设备侧的工作在 `mlx5_device_enable_sriov`（`sriov.c:72`）中完成。它首先调用 `mlx5_eswitch_enable` 打开 eSwitch、为 `num_vfs` 个 VF 建立转发上下文（78）；随后逐个 VF 循环：先经 blocking notifier 发出 `MLX5_PF_NOTIFY_ENABLE_VF` 通知（90），再调用 `mlx5_core_enable_hca(dev, vf + 1)` 使能该 VF 的 HCA 功能（92），设置其 MSI-X 向量数（98），标记 `vfs_ctx[vf].enabled`（106）；对 IB 端口类型的设备，还需借 `sriov_restore_guids` 恢复该 VF 的 GUID 与策略（111）。这些步骤失败时以 `continue` 跳过单个 VF 并告警，而非让整个使能失败。

这一步准备的资源可分三类。其一是 eSwitch 侧：每个 VF 需要一个 vport 与转发上下文，由 `mlx5_eswitch_enable` 一并建立，这是 VF 日后能接入硬件交换、被 representor 管理的前提。其二是功能侧：每个 VF 的 HCA 需经 `mlx5_core_enable_hca` 单独使能并分配 MSI-X 向量，二者决定了 VF 能否上报中断、能否被驱动正常使用。其三是身份侧：对 IB 端口，VF 的 GUID 与状态策略需从保存的 `vfs_ctx` 中恢复，使其在子网中拥有稳定的标识。三者都落在设备内部、靠固件命令完成，因此在 PCI 枚举之前必须先做好。

设备侧就绪后，`mlx5_sriov_enable` 调用 `pci_enable_sriov(pdev, num_vfs)`（`sriov.c:193`）。这一层进入 PCI 核心的 `sriov_enable`（`iov.c:597`）：它核对 `num_VFs` 是否已使能（612），读取 InitialVFs 并校验请求数量不超过 TotalVFs 与 InitialVFs 的约束（615-622），确认 IOV BAR 资源数量与记录一致（631），检查末个 VF 的 BDF 是否落在总线号范围内（636），再经 `pci_enable_resources` 使能 IOV BAR 资源（643）。

参数校验的核心是数量边界。`sriov_enable` 读取设备报告的 InitialVFs，要求请求数量不超过 TotalVFs；在不支持 VF Migration 能力的情况下，请求数量还不得超过 InitialVFs（615-622）。这一约束的用意在于：TotalVFs 是硬件的理论上限，而 InitialVFs 是复位后默认可用的数量，超出 InitialVFs 的 VF 需要额外的迁移或重配置支持才能启用。数量合法之后，核心还要确认 BAR 资源足够——`nres` 与 `iov->nres` 不一致即判定 IOV BAR 未全部就绪并返回 `-ENOMEM`（631-634），因为每个 VF 的 BAR 窗口都要系统预留地址空间。

校验通过后，核心写 NumVFs（675），置位 Control 中的 VF Enable 与 VF MSE（676-680），调用 `sriov_add_vfs` 为每个 VF 建立 `pci_dev`（682）——这一步即按 First VF Offset 与 VF Stride 推算出各 VF 的 BDF，创建 virtfn 并登记其 physfn，VF 由此出现在总线上。VF 并不需要一套全新的地址规划：它的 BAR 尺寸由 PF 的 SR-IOV Capability 中 VF BAR0-5 字段给出，核心据此为每个 VF 分配窗口，这正是原理篇所说「VF 自身不具备配置地址资源的能力」在代码中的体现。最后发出 `KOBJ_CHANGE` uevent 并记录 `num_VFs`（686-687）。

失败的回滚按层展开。若 `pci_enable_sriov` 返回错误，`mlx5_sriov_enable` 立即调用 `mlx5_device_disable_sriov(dev, num_vfs, true, true)`（196）撤销先前的设备侧准备。若失败发生在 PCI 核心内部（例如 `pcibios_sriov_enable` 或 `sriov_add_vfs`），`sriov_enable` 跳到 `err_pcibios` 标签，清除 VF Enable 与 MSE 位并回写 Control（692-696），调用 `pcibios_sriov_disable`，最后把 NumVFs 复位为 0（703）。两层各自的回滚保证失败后不残留半个使能状态。

### 7.3 VF 关闭与回退

关闭由 `mlx5_sriov_disable`（`sriov.c:201`）承担，其顺序与使能相反：先做 PCI 层停用，再做设备层拆解。函数开头即调用 `pci_disable_sriov(pdev)`（207），再取 devlink 锁调用 `mlx5_device_disable_sriov`（209）。PF 驱动卸载时也走同一函数，`remove_one` 在拆除设备前先调用 `mlx5_sriov_disable(pdev, false)`（`main.c:2015`），参数 `false` 表明这不是调整数量，而是整体卸载。

PCI 层的 `pci_disable_sriov`（`iov.c:1083`）进入 `sriov_disable`（716）：先经 `sriov_del_vfs` 逐个移除 VF 的 `pci_dev`（723），使系统不再持有这些功能实例；随后清除 VF Enable 与 MSE 位并回写 Control（724-728），`ssleep(1)` 给硬件一个稳定的窗口，再调用 `pcibios_sriov_disable`，最后把 `num_VFs` 与 NumVFs 归零（735-736）。

设备层的 `mlx5_device_disable_sriov`（`sriov.c:126`）从最后一个 VF 倒序循环（134）：对每个已使能的 VF 先发出 `MLX5_PF_NOTIFY_DISABLE_VF` 通知（140），再调用 `mlx5_core_disable_hca(dev, vf + 1)` 停用其 HCA 功能（142），清 `vfs_ctx[vf].enabled`（147）；随后 `mlx5_eswitch_disable_sriov` 拆除 eSwitch 的 VF 上下文（150）。收尾阶段尤其关键：它调用 `mlx5_wait_for_pages` 等待 VF 占用的内存页被回收（168、175），若超时则告警。这一等待依据设备内部按功能维护的页计数器（`page_counters`）判断资源是否已归还，代码分别针对 `MLX5_EC_VF` 与 `MLX5_VF` 两类计数等待（168、175），并在 ECPF 场景下跳过对 host VF 页的等待（172）。它构成关闭顺序中「先停访问、后放资源」的技术保证：仅停用 HCA 并不等于硬件已释放全部内存，必须确认在途页回收完毕，PF 才可以安全地把这些资源交还系统或重新分配。

两段的先后正是为了避免在途访问与悬挂引用。PCI 层先移除 VF 设备，此后没有新的 MMIO 与 DMA 能指向这些功能，绑定到 VF 的驱动也随之解绑；设备层再停用 HCA 并等待页回收，确保硬件侧不再有未完成的请求指向即将释放的资源。若反过来先拆设备层、再撤 PCI 层，VF 设备在此期间仍可能被访问，落到已失效的硬件上下文之上。这与规范要求的「修改 NumVFs 前先清 VF Enable、先停访问再改配置」一脉相承。使能与停用因此构成一对对称的逆序：使能是设备侧先备资源、PCI 层后枚举；停用是 PCI 层先撤设备、设备侧后清资源。

还有一条与驱动重载相关的路径值得区分：它针对的是复位、错误恢复、devlink reload、suspend 等**保留 PCI 层 VF** 的重载，而非完整卸载。完整 unbind 时，`remove_one` 先调用 `mlx5_sriov_disable(pdev, false)`（`main.c:2015`），其中的 `pci_disable_sriov` 会连同 PCI 层的 VF 一起撤除（见 7.3）。而上述重载路径只重载驱动、保留 PCI 层 VF：此时 `mlx5_load`（由 `mlx5_load_one` 经 `mlx5_load_one_devl_locked` 调用）在 `main.c:1406` 调用 `mlx5_sriov_attach`，后者在 `mlx5_core_is_pf` 为真且 `pci_num_vf` 非零时（`sriov.c:257`）重新执行设备侧使能（`sriov.c:255-261`），把已存在的 VF 在硬件中重新建立；对应的 `mlx5_unload` 调用 `mlx5_sriov_detach`（`main.c:1454`），仅做设备侧拆解而不触碰 PCI 层（`sriov.c:264-270`）。attach/detach 与 enable/disable 的分工由此清晰：前者服务于保留 PCI 层 VF 的驱动重载（复位、恢复、reload、suspend），后者服务于 sysfs 上对 VF 数量的增减、连 PCI 层一并处理。

### 7.4 guest 侧的 VF probe

VF 经 VFIO 直通给 guest 后，guest 内核在总线枚举时看到的是一个普通的 PCIe 功能，按其 device ID 匹配驱动并调用 probe。`mlx5` 的 `probe_one`（`main.c:1949`）在初始化时先判定身份：设备 ID 表为每个 VF 型号带上 `MLX5_PCI_DEV_IS_VF` 标志（例如 `main.c:2227` 起的各 VF 条目），`probe_one` 据此写入 `coredev_type`：

```c
dev->coredev_type = id->driver_data & MLX5_PCI_DEV_IS_VF ?
		 MLX5_COREDEV_VF : MLX5_COREDEV_PF;
```

（`main.c:1965-1966`）这一字段随后由 `mlx5_core_is_vf` 判定——它只比较 `coredev_type` 是否等于 `MLX5_COREDEV_VF`（`driver.h:1231`）；与之对应的 `mlx5_core_is_pf` 则比较是否为 `MLX5_COREDEV_PF`（`driver.h:1226`）。后续初始化据此分岔。

最直接的分岔落在 SR-IOV 相关路径上。`mlx5_sriov_init`（`sriov.c:295`）开头即判断 `if (!mlx5_core_is_pf(dev)) return 0;`（301-302），VF 因此不分配 `vfs_ctx`、不建立 notifier 链——它没有 VF 可供切分，自然不承担 PF 的切分职责。`mlx5_sriov_attach`（`sriov.c:255`）同样对非 PF 直接返回 0（257-258），于是 VF 不会执行 `mlx5_device_enable_sriov` 这条设备侧使能路径。guest 内的 VF 实例继续完成自身的设备注册：映射 BAR、建立与硬件对话所需的基础设施并向上注册（以太网与 RDMA 侧的具体注册留待后续章节），但整个过程不触及创建与切分 VF 的那部分逻辑。

需要说明的是，VF 侧仍拥有自己的命令接口与事件队列，初始化时据此与固件交互，这也是它能独立映射 BAR、注册网口与 RDMA 设备的原因；但这套接口只够它管理自身。凡触及端口配置、全局资源或 eSwitch 的操作，仍须由 PF 侧代为完成，VF 拿到的是「操作自己这一份」的权限，而非「管理整张卡」的权限。当 VF 被复位或从 guest 中移除时，`mlx5_core` 按与 probe 相反的顺序拆除，注销它曾向以太网与 RDMA 子系统注册的实体，其生命周期始终系于 PF。

这一分岔正是原理篇所述分工在代码里的体现：VF 驱动是一个「使用者」而非「管理者」。它按自身的 device ID 加载，走的是与 PF 相同的驱动、不同的初始化分支；能操作的范围限于这一个功能，既无法创建下一层 VF，也无法配置其他功能的资源。凡涉及较高权限、影响全局的操作仍要经 PF 侧转交，因此 PF 驱动的存在是 VF 可用的前提——这与关闭时 VF 随 PF 一起拆除的现象互为表里。

### 7.5 小结

把这一章收拢：VF 的创建、使能与关闭全部由主机侧 PF 驱动完成——sysfs 写入经 PCI 核心交给 `mlx5_core_sriov_configure`，使能时先备好设备侧资源再调 `pci_enable_sriov` 枚举 VF，关闭时先撤 PCI 层设备、再清设备侧资源并等待页回收。guest 内的 `mlx5_core` 只是在 probe 时由 `mlx5_core_is_vf` 识别出自己是 VF，走一条跳过切分职责的初始化分支，获得对单个功能的使用权。创建与控制始终留在 PF 侧，guest 仅获得使用权，这正是 VF 直通把数据面交给 guest、把管控留在主机的源码依据，也与前面原理篇对 VF 直通的划分相呼应。

## 8. 源码：eSwitch 模式切换与 representor 注册

前述讨论 eSwitch 与 representor 的章节说明，模式切换改变的是转发决策的归属：legacy 由硬件按默认规则转发，switchdev 把策略交给主机软件。本章沿 `mlx5_core` 跟读这一划分在内核中的落点：一条 devlink 命令如何进入驱动，切换时为何要先拆旧模式再建新模式，以及 representor 在何处被注册、如何与 vport 绑定。先交代一处与旧版本不同之处：v6.12 中并不存在 `mlx5_eswitch_mode_set` 这一函数，devlink 的 ops 仍在 `devlink.c` 的 `mlx5_devlink_ops` 中登记 `.eswitch_mode_set = mlx5_devlink_eswitch_mode_set`（`devlink.c:321`），但函数体位于 `eswitch_offloads.c`（`eswitch_offloads.c:3734`），由它直接编排「关旧模式、开新模式」，再分别落到 `mlx5_eswitch_disable_locked` 与 `esw_offloads_start`/`esw_offloads_stop`。以下以 Linux v6.12 为准，代码取自 `devlink.c`、`dev.c`、`eswitch.c`、`eswitch_offloads.c`、`en_rep.c`、`esw/legacy.c`、`esw/devlink_port.c` 与 `sf/devlink.c`；行号随版本可能变动，定位时应以函数名为准。

### 8.1 从 devlink 到驱动的模式切换

![eSwitch 模式切换与 representor 注册调用链](../images/24-nic-virt-code-rep.png)

`devlink dev eswitch set pci/<BDF> mode switchdev` 由 devlink 的 generic netlink 接口接收，核心按 devlink 实例找到驱动注册的 `devlink_ops`，调用其中的 `eswitch_mode_set`。mlx5 的挂接点在 `mlx5_devlink_ops`（`devlink.c:321`），函数体为 `mlx5_devlink_eswitch_mode_set`（`eswitch_offloads.c:3734`）。

进入函数后先做参数与环境校验。固件正在复位时拒绝并返回 `-EBUSY`（3745-3748），因为此时设备状态不可依赖；`esw_mode_from_devlink`（3628）把 devlink 的 `DEVLINK_ESWITCH_MODE_LEGACY` 与 `DEVLINK_ESWITCH_MODE_SWITCHDEV` 映射为内部的 `MLX5_ESWITCH_LEGACY` 与 `MLX5_ESWITCH_OFFLOADS`，其余取值返回 `-EINVAL`（3750-3751）；Socket Direct 多 PF 形态下禁止切到 switchdev（3753-3757），此时 uplink 由多个 PF 共享，rep 语义不成立。随后先 `mlx5_lag_disable_change` 停掉 LAG 变更（3759），再 `mlx5_esw_try_lock` 尝试独占 eSwitch（3760），失败返回负值：锁已被占用或正在切换时为 `-EINVAL`，用户计数非零时为 `-EBUSY`；若目标模式与当前一致则直接返回（3768）；有 IPsec SA 或策略占用（`num_block_mode` 非零）时拒绝（3771-3776）。

校验通过后，函数先把目标模式写进 `MLX5_PRIV_FLAGS_SWITCH_LEGACY` 标志：切 legacy 置位、切 offloads 清除（3781-3784）。该标志并不决定 eSwitch 的实际模式，而是告诉 rep 卸载路径「这是模式切换、不是驱动卸载」——`mlx5e_vport_uplink_rep_unload` 据此决定是否注销 uplink netdev（`en_rep.c:1536`）。接着无条件调用 `mlx5_eswitch_disable_locked` 拆除旧模式（3785），再按目标分派：switchdev 走 `esw_offloads_start`（3793），legacy 走 `esw_offloads_stop` 并 `mlx5_rescan_drivers`（3795-3796）。这里用的是 `_locked` 变体而非 `mlx5_eswitch_disable`：后者在拆除后会把 `esw->mode` 置为 legacy（`eswitch.c:1662-1671`），而模式切换需要由 start/stop 自己设定新模式，不能先被改写；LAG 的停与启也由本函数成对完成（3759、`enable_lag` 标签 3806-3807）。

`mlx5_esw_try_lock`（定义见 `eswitch.c:2334-2346`）的返回值兼作「取锁结果」与「当前模式」：它取 eSwitch 的 `mode_lock` 写锁，成功时返回 `esw->mode`，失败返回负值（3760-3765）。取到锁后函数把 `eswitch_operation_in_progress` 置真并释放写锁（3778-3779），使耗时的拆除与重建不再持有 `mode_lock`，同时让其它配置路径依据该标记避让；重建结束再取锁清标记（3801-3803），最后经 `enable_lag` 恢复 LAG。目标模式与当前相同时之所以直接返回（3768），是为了让重复执行同一条命令保持幂等，也避免一次无意义的流量中断。

两种模式对驱动的意义，一在 rep 是否注册，一在转发策略由谁决定，后者落到代码上即 legacy FDB 与 offloads FDB 两套对象。legacy 下 `esw_legacy_enable`（`esw/legacy.c:218`）建立固定的 legacy 表并按默认规则启用各 vport；switchdev 下 `esw_offloads_enable`（`eswitch_offloads.c:3517`）建立卸载用的 FDB、steering 与代表各 vport 的 rep。rep 只在 switchdev 存在还体现在设备模型层：`eth-rep` auxiliary device 的支持判定 `is_eth_rep_supported` 要求 `is_mdev_switchdev_mode` 为真（`dev.c:43-54`、`include/linux/mlx5/eswitch.h:211`），因此只有 switchdev 下才会生成该 aux device 并绑定 `mlx5e_rep` 驱动，legacy 下 rep 驱动根本不出现。就连 vport 的链路状态也随模式易主：legacy 把它置为 `AUTO`，由硬件按默认规则决定（`esw/legacy.c:228-229`）；offloads 把它置为 `DOWN`，由 rep 在 `ndo_open` 时把 vport 的 admin state 置为 UP 并打开 carrier（`eswitch_offloads.c:3560-3564`、`en_rep.c:688-692`）。驱动职责的差异由此落到实体上：legacy 只准备 vport 与默认表，switchdev 额外注册 rep，把策略与链路状态的控制入口一并交给主机软件。

### 8.2 先关旧模式，再开新模式

`mlx5_eswitch_disable_locked`（`eswitch.c:1633`）先向 eSwitch 的使用者发出「即将离开」通知（1640），再注销 EQ notifier 与事件处理器（1642-1643），保证拆除过程中不再收到 vport 事件。若 FDB 已建立，清标志后按 `esw->mode` 调用 `esw_offloads_disable` 或 `esw_legacy_disable`（1649-1655），最后销毁 rate node（1658-1659）。注意此时 `esw->mode` 仍是旧值，因为新模式要等 start/stop 才写入，所以这里拆除的正是旧模式的对象。offloads 分支的 `esw_offloads_disable`（`eswitch_offloads.c:3616`）顺序为：先 `mlx5_eswitch_disable_pf_vf_vports` 逐个卸载 PF、VF、EC-VF vport 的 rep 并停用 vport，再卸载 uplink rep（3618-3619），随后撤 vport metadata、销毁 steering 表、释放映射与 metadata、停用 RoCE（3620-3624）。也就是说，VF 与 uplink 的 representor netdev 在切模式的第一步就被注销，规则所依附的 steering 表随后整体销毁；这正是前述讨论 eSwitch 的章节所说「切换会打断在途流量」的源码依据。在单个 vport 上，`mlx5_eswitch_unload_vport` 同样是先 `mlx5_esw_offloads_unload_rep` 再 `mlx5_esw_vport_disable`（`eswitch.c:1122-1126`），先摘 netdev、后关 vport，避免规则仍指向一个正在关闭的 vport，这也与注册时先开 vport、再建 rep 的顺序相反。

legacy 一侧的拆除由 `esw_legacy_disable`（`esw/legacy.c:237`）完成：先 `mlx5_eswitch_disable_pf_vf_vports` 关掉 PF 与各 VF 的 vport，再删除 `mc_promisc` 相关的 uplink 规则与 VEPA 规则，最后销毁 legacy FDB 与 legacy 表（241-247）。两条分支的共同点是先撤外部可见的接口（rep netdev 或 vport），再销毁内部表结构，顺序与注册相反。

拆除完成后才开新模式。switchdev 分支先检查是否有活跃的 devlink trap，有则拒绝（3787-3792），再进 `esw_offloads_start`（2333）：它先把 `esw->mode` 置为 `MLX5_ESWITCH_OFFLOADS`（2338），再调 `mlx5_eswitch_enable_locked`（2339）。后者在 FDB 能力校验、ACL namespace 初始化与 VF 数量更新之后按模式分派；offloads 分支先 `mlx5_rescan_drivers`（`eswitch.c:1512`）按新模式增减 aux device，创建（或重建）`eth-rep` 并让 `mlx5e_rep_probe` 注册 rep ops，再调用 `esw_offloads_enable`（1513）。`esw_offloads_enable`（`eswitch_offloads.c:3517`）依次启用 RoCE、初始化 metadata、建立 steering，再把各 VF vport 的 link state 置为 down（3560-3564），随后加载 uplink rep（3566-3567，源码注释要求它必须先加载），最后 `mlx5_eswitch_enable_pf_vf_vports` 加载 PF 与各 VF 的 vport 及 rep（3571）。

不能原地切换，原因在对象依赖。rep 是 offloads 模式的产物，legacy 下不存在；steering 表、vport metadata 与 RoCE 状态都绑定在 offloads 模式上；vport 在两种模式下的事件集也不同，legacy 用 `MLX5_LEGACY_SRIOV_VPORT_EVENTS`，offloads 用 `MLX5_VPORT_UC_ADDR_CHANGE`。这些对象无法在保留旧模式的前提下逐项改写，只能整体拆除再按新模式的依赖顺序重建。

失败回退按层展开。`esw_offloads_start` 若 `mlx5_eswitch_enable_locked` 失败，把 `esw->mode` 退回 legacy 并 `mlx5_rescan_drivers` 撤掉刚建的 rep aux device，然后返回错误（2340-2345）；`enable_locked` 自身在失败时注销 notifier 并清理 ACL namespace（`eswitch.c:1531-1534`）；`esw_offloads_enable` 的各个 `err_*` 标签则按相反顺序撤销 steering、metadata 与 RoCE（3577 起）。需要说明的是，这条回退只把 `esw->mode` 改回 legacy 并移除 rep，并不重建 legacy FDB——旧表已在 `disable_locked` 中拆除。因此 switchdev 失败后设备处于 legacy 模式但转发并未恢复，需重新下发模式设置或重载驱动；回退保证的是不停留在 offloads 的半建状态，而非转发不中断。反向切回 legacy 由 `esw_offloads_stop`（3596）负责：先把 `esw->mode` 置为 legacy（3601）；若本机不是 PF 或未启用 SR-IOV，则无需 legacy FDB，直接返回（3606-3607）；否则以 `MLX5_ESWITCH_IGNORE_NUM_VFS` 调 `enable_locked` 重建 legacy 表（3609）。返回后 devlink 侧再 `mlx5_rescan_drivers`（3796），删除 `eth-rep` aux device、解绑 rep 驱动。可见「关」与「开」并非对称的两个函数，而是一条依次执行的流水线：先由 `_locked` 拆除旧对象，再由 start/stop 建立新对象，失败则把模式字段回落到 legacy。

这与 VF 使能时走的入口需区分开。`mlx5_eswitch_enable`（`eswitch.c:1545`）供 VF 数量变化与驱动加载调用：FDB 尚未建立时它才走完整的 `enable_locked`，已建立时只按增量 `mlx5_eswitch_load_vf_vports` 增减 VF vport（1564-1577），并不重建整张表。模式切换要换掉的是整套对象，不能走增量路径，因此 devlink 回调直接使用 `_locked` 与 offloads 的 start/stop。

### 8.3 representor 的注册

需要先更正一个按旧版本形成的印象：v6.12 中没有 `mlx5e_rep_register_vport_reps` 这一函数，rep 的注册拆成了「注册 ops」与「按 vport 实例化 netdev」两步。

第一步发生在 `eth-rep` auxiliary driver 的 probe。`mlx5e_rep_driver` 的 id 表匹配 `mlx5_core.eth-rep`（`en_rep.c:1791-1794`），probe 为 `mlx5e_rep_probe`（1769），它只做一件事：`mlx5_eswitch_register_vport_reps(esw, &rep_ops, REP_ETH)`（1777）。`mlx5_eswitch_register_vport_reps`（`eswitch_offloads.c:4072`）把 `rep_ops` 存进 `esw->offloads.rep_ops[REP_ETH]`，并遍历所有 rep，对「应当有 rep」的 vport 把其 ETH 状态置为 `REP_REGISTERED`（4082-4086）；`mlx5_eswitch_vport_has_rep`（4058）排除非 ECPF 管理者的 host PF 等不应有 rep 的 vport。此时还没有任何 rep netdev 被创建。

`rep_ops` 含四个回调：`load`、`unload`、`get_proto_dev` 与 `event`（`en_rep.c:1762-1767`），分别负责按 vport 建/拆 netdev、把 netdev 作为协议设备暴露、以及在多 PF 配对等事件中维护 rep 间的发送队列。注册 ops 只提供能力，真正调用仍由模式运行时决定，这正是把注册拆成两步的原因：`eth-rep` 驱动可以在不关心 vport 数量的情况下提供统一实现，rep 的多寡则随 VF、SF 变化由 eswitch 侧按需加载。

第二步由模式启用触发。`mlx5_esw_offloads_rep_load`（2544）对指定 vport 的每种 rep 类型调用 `__esw_offloads_load_rep`（2514），后者以 `cmpxchg` 把状态从 `REP_REGISTERED` 推为 `REP_LOADED`，再调用 `rep_ops->load`（2517-2519）。`rep_ops.load` 即 `mlx5e_vport_rep_load`（`en_rep.c:1763`、1610）。它按 vport 分成两条路。

其一是 uplink。`mlx5e_vport_uplink_rep_load`（1498）不新建 netdev，而是取出已有的 uplink 网口（`mlx5_uplink_netdev_get`），用 `mlx5e_netdev_change_profile` 把它切换到 uplink representor profile（1510）。这样 uplink rep 沿用原网口的名字与 ifindex，切回 legacy 时再切回 NIC profile，网口的连续性得以保持。

其二是 VF 与 SF。`mlx5e_vport_vf_rep_load`（1543）新建 netdev：`mlx5e_create_netdev`、`mlx5e_build_rep_netdev`（1561）、profile init、`mlx5e_attach_netdev`；随后取该 vport 的 devlink port，用 `SET_NETDEV_DEVLINK_PORT` 把 netdev 与之绑定（1584），最后 `register_netdev`（1588）。SF 走同一分支，区别只在 vport 的来源与 devlink port 的属性：VF 用 `devlink_port_attrs_pci_vf_set`（`esw/devlink_port.c:47`）记录 pfnum 与 VF 编号，SF 用 `devlink_port_attrs_pci_sf_set`（119）记录 pfnum 与 sfnum，建立入口分别是 `mlx5_esw_offloads_pf_vf_devlink_port_init`（59）与 `mlx5_esw_offloads_sf_devlink_port_init`（122）。SF 的情形还多一层约束：devlink 在创建 SF 端口时就要求设备已处于 switchdev（`sf/devlink.c:319-323`），因此 SF 及其 rep 不会在 legacy 下出现，这与前述讨论 SF 时所说「SF 接入同一套 eSwitch」的前提一致。

netdev 与 vport 的绑定有两处。其一在驱动内部：`rpriv->rep = rep`，rep 上记录 `vport`，后续从 netdev 取到 rep 即可定位 vport。其二在设备模型层：netdev 经 `SET_NETDEV_DEVLINK_PORT` 绑定到对应 devlink port，`ip link` 中 `pf0vf0`、`pf0sf0` 一类的名字通常由这组 devlink port 属性派生，经 udev 重命名得到。rep 与 vport 因此一一对应：rep 是 vport 在主机侧的可寻址句柄，移除 rep 只是撤去句柄，vport 仍随 VF、SF 的存在而存在。

谁来触发第二步，决定了 rep 的数量与时机。`esw_offloads_enable` 先加载 uplink rep（3566-3567），再 `mlx5_eswitch_enable_pf_vf_vports`（`eswitch.c:1291`）按需加载 PF、ECPF、EC-VF 与 VF 的 vport。VF 的入口是 `mlx5_eswitch_load_vf_vports`（1227），逐个调用 `mlx5_eswitch_load_pf_vf_vport`（1128）：先 `mlx5_esw_offloads_init_pf_vf_rep` 建 devlink port，再 `mlx5_eswitch_load_vport`（1102），后者先 `mlx5_esw_vport_enable` 打开 vport，再 `mlx5_esw_offloads_load_rep`（1111）实例化 rep。SF 的入口是 `mlx5_eswitch_load_sf_vport`（1164），同样在建好 SF devlink port 后走 `load_vport`（1175-1179）。于是 rep 的集合始终跟随 vport：VF 增加或 SF 创建就多一个 rep，反之注销。legacy 下同一条路径并未改道，只是两处 rep 入口以模式判断提前返回：`mlx5_esw_offloads_init_pf_vf_rep` 与 `mlx5_esw_offloads_load_rep` 都在 `esw->mode != MLX5_ESWITCH_OFFLOADS` 时返回 0（`eswitch_offloads.c:2578-2579`、2608-2609），vport 照常启用，rep 与 devlink port 却不建立。关键判断如下：

```c
int mlx5_esw_offloads_load_rep(struct mlx5_eswitch *esw, struct mlx5_vport *vport)
{
	int err;

	if (esw->mode != MLX5_ESWITCH_OFFLOADS)
		return 0;
	...
}
```

（`eswitch_offloads.c:2604-2609`）这一处提前返回，正是「legacy 无 representor」在代码中的确切落点：vport 的启用逻辑两种模式共用，是否把它映射为 rep 由模式决定。

rep 承载 tc/OVS 规则入口的方式也在注册路径里。`mlx5e_build_rep_netdev`（`en_rep.c:882`）在 `CONFIG_MLX5_CLS_ACT` 下为 netdev 打开 `NETIF_F_HW_TC`（895），并装配 rep 专用的 `netdev_ops`，其中 `ndo_setup_tc` 指向 `mlx5e_rep_setup_tc`（804）。规则从 rep 的 ingress 方向进入，经 `ndo_setup_tc` 落到驱动，再翻译为设备侧流表，作用于该 rep 所绑定的 vport；规则安装的具体路径留待讲 TC flower 的一章展开。

注销是注册的逆序，且分两段。`esw_offloads_disable` 先 `mlx5_eswitch_disable_pf_vf_vports` 经 `mlx5_eswitch_unload_vport` 注销 VF 的 rep netdev，再卸载 uplink rep（`eswitch_offloads.c:3618-3619`）；uplink rep 的卸载依据 `MLX5_PRIV_FLAGS_SWITCH_LEGACY` 决定是否 `unregister_netdev`，模式切换时保留 netdev 只切回 NIC profile（`en_rep.c:1534-1538`）。SF 的 rep 不走这条路径，它在 SF 端口被删除时经 `mlx5_eswitch_unload_sf_vport`（`eswitch.c:1190`）调用同一个 `mlx5_eswitch_unload_vport` 拆除（1198）。随后 `mlx5_rescan_drivers` 删除 `eth-rep` aux device，`mlx5e_rep_remove`（1781）再调 `mlx5_eswitch_unregister_vport_reps`（1788）把各 rep 状态清回 `REP_UNREGISTERED`。两段分别对应「实例」与「ops」：前者拆 netdev 与 devlink port，后者撤掉 provider 的注册。

### 8.4 小结

模式切换改变的是控制权归属，而非数据路径本身。legacy 下 `esw_legacy_enable` 建一套默认 FDB，vport 按硬件默认规则转发，rep 的初始化与加载都被模式判断提前挡掉；switchdev 下驱动重建 offloads FDB 与 steering，注册 uplink、VF、SF 的 rep，把每个 rep 绑定到 vport 与 devlink port，策略入口由此交给 `tc` 与 OVS。切换之所以要「先关后开」，是因为两种模式的对象集与依赖不同，必须整体拆除再按顺序重建，失败则把模式字段回落到 legacy，转发需重新使能方才恢复。驱动在这条链条上只负责执行：策略由主机软件写入 rep，驱动把它翻译为硬件流表，转发仍在硬件内完成。这与前述讨论 eSwitch 与 representor 的章节对控制权归属的划分一致，也为随后讲规则卸载的一章留下接口——rep 提供了入口，规则如何被翻译与装入设备，是下一章的内容。

## 9. 源码：TC flower 规则卸载

前述讨论 eSwitch 与 representor 的章节交代了规则入口：rep 是一个普通 netdev，其 `ndo_setup_tc` 指向 `mlx5e_rep_setup_tc`，规则从此进入驱动。本章沿一条 `tc filter add dev <rep> ingress ... flower ... action ...` 跟读规则从 tc 分类器到固件流表项的全过程，并在末尾交代未命中报文的去向。以 Linux v6.12 为准，代码取自 `en_tc.c`、`en/rep/tc.c`、`eswitch_offloads.c`、`fs_core.c` 与 `fs_cmd.c`；行号随版本可能变动，定位时以函数名为准。

### 9.1 从 tc flower 到驱动回调

![TC flower 卸载调用链](../images/24-nic-virt-code-tc.png)

tc 用户态把命令编码为 netlink 消息，内核的 flower 分类器（`net/sched/cls_flower.c`）据此构造 `flow_cls_offload`，再经 `tcf_block` 对该网口调用 `ndo_setup_tc`，类型为 `TC_SETUP_BLOCK`。对 representor 而言，`ndo_setup_tc` 即 `mlx5e_rep_setup_tc`（`en_rep.c:804` 登记，函数定义见 `en/rep/tc.c:247`）。它先把 `f->unlocked_driver_cb` 置真，再对 `TC_SETUP_BLOCK` 调 `flow_block_cb_setup_simple`，把 `mlx5e_rep_setup_tc_cb`（`en/rep/tc.c:181`）登记为块回调；真正下发规则时，块回调收到 `TC_SETUP_CLSFLOWER`，转调 `mlx5e_rep_setup_tc_cls_flower`（`en/rep/tc.c:132`），在 `FLOW_CLS_REPLACE` 分支进入 `mlx5e_configure_flower`（`en_tc.c:4813`）。

这条入口的 flags 在 rep 侧被固定为 `INGRESS | ESW_OFFLOAD`（`en/rep/tc.c:184`）。原因在方向语义：rep 是 vport 在主机侧的句柄，挂在 rep 入口方向的规则，匹配的是从该 vport 送入 eSwitch 的报文；对 VF rep 而言，就是 guest 由该 VF 发出的上行流量。驱动据此把规则归入 eSwitch 的 tc 表（`get_tc_ht` 在 `ESW_OFFLOAD` 下返回 `rpriv->tc_ht`），并在 `mlx5e_tc_add_flow`（`en_tc.c:4738`）中按 `esw->mode` 分派：switchdev 走 `mlx5e_add_fdb_flow`，否则只作普通网卡的 NIC 卸载（4752-4757）。因此能走到 FDB 的，是 switchdev 下的 rep 规则，这与前述讨论 eSwitch 与 representor 的章节「在 rep 上挂规则即向对应 vport 下发策略」一致。规则最终匹配的源端口，在下发表内由 `mlx5_eswitch_set_rule_source_port`（`eswitch_offloads.c:123`）写入 `in_rep->vport`，方向语义由此落成硬件匹配键。需要说明的是，源端口并非用户可填的 flower 字段，用户侧的匹配键只描述报文本身的特征，源 vport 由驱动依据规则挂在哪个 rep 上补入。

块回调这一层还解释了规则为何按 block 而非按单个网口下发：当多个 rep（例如 LAG 的两个成员）共享同一个 tc block 时，同一条规则会被逐一投递给每个回调，同一 cookie 因而可能被多次提交。`mlx5e_configure_flower` 因此先以 cookie 查重，再通过 `is_flow_rule_duplicate_allowed` 容许非 uplink rep 的重复规则各自记录源网口（4861-4862），既避免重复落表，又保留了每个源设备各一份的语义。块回调只在 block 绑定到该 rep 时建立、解绑时撤销，规则的下发与清理都发生在绑定有效期内。规则的生命周期也系于此：删除走 `mlx5e_delete_flower`，统计走 `mlx5e_stats_flower`，三者以同一 cookie 在 `rpriv->tc_ht` 中定位同一条 flow，软件侧因此始终握有已下发规则的索引。

### 9.2 解析与组织 flow

`mlx5e_configure_flower` 先做外围把关：取 eSwitch 引用（4822）、按 IPsec 与 tc 的互斥关系加锁（4825），再以 cookie 在 tc 表内查重（4832），重复则不重复下发；通过后调 `mlx5e_tc_add_flow`，最终进入 `__mlx5e_add_fdb_flow`（4521）。这一层做三件事。

其一是分配两侧表示。`mlx5e_alloc_flow` 建立 `mlx5e_tc_flow`（软件侧 flow 句柄）与 `mlx5_flow_attr`（下发用属性）；`mlx5e_flow_esw_attr_init` 记录 ingress 侧的 rep 与设备（`esw_attr->in_rep`、`in_mdev`），并选定计数设备。命名空间此时已经确定为 FDB：`mlx5e_get_flow_namespace`（`en_tc.c:635`）对 eswitch flow 返回 `MLX5_FLOW_NAMESPACE_FDB`，之后的匹配键与动作都按 FDB 编码。

其二是解析匹配键。`parse_cls_flower`（3150）把 flower 的匹配字段逐项翻译进 `mlx5_flow_spec` 的匹配值与掩码——MAC、以太类型、VLAN、IPv4/IPv6、传输层端口、隧道内外层等——同时得到 outer/inner 两层匹配深度。匹配键之外，conntrack 相关的匹配由 `mlx5_tc_ct_match_add` 补充。

其三是解析动作。`parse_tc_fdb_actions`（4266）先 `flow_action_supported` 校验动作集合，再 `parse_tc_actions` 把每个动作翻译为硬件动作与目的端口：`mirred` redirect 落成目的 vport 或转发表，drop、VLAN、封装/解封装、改写、计数等分别置位 `attr->action` 或对应字段。随后校验内部端口（OVS）规则的目的数量限制，并由 `actions_match_supported` 最终裁定是否可卸载。至此一条规则被拆成「匹配键 + 动作 + 目的」三段，分别存进 spec 与 attr。

匹配键与动作之外，还有一层来源校验。`parse_cls_flower` 在 eswitch flow 上取出 `rpriv->rep`，若非 uplink rep 且 eSwitch 设置了 inline 模式，则要求匹配深度不低于该模式，否则拒绝（3175-3181）——因为 VF 的 vport 无法在硬件内补齐更深的解析，规则要么在入口处一次解析到位，要么只能退回软件。这一限制约束的是「这条规则能否在本 vport 上真正于硬件生效」，与动作是否合法是两重独立的校验。

回到 `mlx5e_tc_add_fdb_flow`（1903），它做命名空间与优先级的边界检查：chain 与 prio 必须落在 esw chains 支持的范围内（`mlx5_chains_get_chain_range`、`mlx5_chains_get_prio_range`），越界返回 `-EOPNOTSUPP`；再处理隧道解封装、OVS 内部端口等特殊情形，最后依 flow 是否带 `SLOW` 标志决定走上文两条下发分支中的一条（2013-2016）。

### 9.3 下发到硬件流表

普通规则经 `mlx5e_tc_offload_fdb_rules`（1453）下发。该函数本身很薄：若 attr 带 `MLX5_ATTR_FLAG_SLOW_PATH`，直接交 `mlx5_eswitch_add_offloaded_rule`；否则经 `mlx5e_tc_rule_offload`（487）——在 switchdev 下同样收敛到 `mlx5_eswitch_add_offloaded_rule`——并在需要 split（一条规则同时转发到多个目的）时额外调 `mlx5_eswitch_add_fwd_rule` 建镜像转发表。可见无论快慢，真正落表的入口都是 `mlx5_eswitch_add_offloaded_rule`（`eswitch_offloads.c:659`）。

该函数先校验模式为 `MLX5_ESWITCH_OFFLOADS` 且支持 VLAN 动作，再把 attr 中的动作译成 `mlx5_flow_act`（VLAN push、modify header、计数等）。目的数组由 `esw_setup_dests` 处理 vport、转发表等目的，counter 目的另在 `mlx5_eswitch_add_offloaded_rule`（约 723–727 行）内补入。随后选择 FDB 表：规则指定了 chain 与 prio 的，取 esw chains 中对应的表（`mlx5_chains_get_table`）；否则用 `attr->ft` 指向的专用表。选定 `attr->ft`（`mlx5_chains_get_table`）之后，再在 `mlx5_eswitch_set_rule_source_port` 中把源端口写进匹配键。随后调 `mlx5_add_flow_rules`（`fs_core.c:2418`）。若规则的转发目的需要先做隧道封装或二层改写，驱动还会在目的端口前挂一张临时表（term table），先改写再转发；这部分由 `mlx5_eswitch_termtbl_required` 判定后改走 `mlx5_eswitch_add_termtbl_rule`，其最终落表仍经 `mlx5_add_flow_rules`。

`mlx5_add_flow_rules` 转到 `_mlx5_add_flow_rules`（2303），这一层是软件侧的流表模型：先 `build_match_list` 在该表内找出所有匹配条件被本条规则覆盖的流组（flow group）；找得到就并入已有组，找不到则 `alloc_auto_flow_group` 新建一个组、`alloc_fte` 新建表项，再由 `add_rule_fg`（1959）→ `add_rule_fte`（1699）落定。最后经 `root->cmds->create_fte`/`update_fte` 调到 `mlx5_cmd_set_fte`（`fs_cmd.c:518`），以 `MLX5_CMD_OP_SET_FLOW_TABLE_ENTRY` 命令把表项写进固件。命令里带表 ID、流组 ID、流索引、匹配值与掩码、动作与目的，固件据此把这条 FTE 装进对应流表。到这一步，一条 flower 规则彻底变成硬件流表中的一行。

这里有两级抽象需要区分。流组（flow group）是一组共享相同匹配能力、在表内占据连续索引区间的表项容器；表项（FTE）才是承载具体匹配值与动作的一行。`_mlx5_add_flow_rules` 先在已有组中寻找能容纳本规则的组，找不到才新建。组按匹配的具体程度排定优先级，越具体的组越靠前；匹配时依组序尝试，落在第一个能容纳该报文的组。因此硬件匹配并非逐条线性查找，而是先在表内按组的区间定位、再在组内匹配具体表项。这也是同一张表在规则增多时不会退化为逐条比较的原因。

FDB 的优先级链是理解「装到哪里」的关键。一张 FDB 被划分为若干优先级的表：`FDB_TC_OFFLOAD`、`FDB_FT_OFFLOAD`、`FDB_TC_MISS`，再到 `FDB_SLOW_PATH`（`include/linux/mlx5/fs.h:116-125`；slow_fdb 表即按 `FDB_SLOW_PATH` 建立，`eswitch_offloads.c:1883`）。tc 规则的 chain/prio 映射到这串表上的若干级：同一张表内，组的匹配越具体优先级越高；一张表没有命中时按优先级落到下一张。规则沿链装入后，从 vport 进入 eSwitch 的报文按优先级逐级匹配，首个命中即执行其动作。这一结构把控制面的 chain/prio 语义映射为硬件可逐级退让的表链，也是 slow path 得以存在的前提。

### 9.4 未命中与 slow path

未命中任何快路径表项的报文，最终落到 slow_fdb 的 miss 组。该组由 `esw_create_miss_group`（`eswitch_offloads.c:1785`）建立，按目的 MAC 的某一位匹配，容纳 `MLX5_ESW_MISS_FLOWS + 1` 个槽位；组内规则由 `esw_add_fdb_miss_rule`（1353）添加，动作是转发到 `esw->manager_vport`，即管理该 eSwitch 的主机侧 vport。于是未命中的报文被硬件定向到主机，进入内核协议栈与软件数据面（OVS datapath 或 rep 的软件路径），由软件决定去向。这正是前述讨论 eSwitch 与 representor 的章节所述「未命中走慢路径」的代码落点。

慢路径有两种触发。其一是上述「找不到任何规则」的自然未命中，报文落在 slow_fdb 的 miss 组。其二是规则本身暂不可快转发：当规则带有封装动作、但下一跳邻居尚未解析时，动作解析会置 `SLOW` 标志，`mlx5e_tc_add_fdb_flow` 改走 `mlx5e_tc_offload_to_slow_path`（1497），把这条规则的目的事先指向 slow_fdb（`esw_setup_slow_path_dest`，`eswitch_offloads.c:254`），报文因此先交给软件处理封装。待邻居就绪，驱动重新下发为正常快路径规则（reoffload 路径），此后同类报文在硬件内直接转发。两种触发导向同一结果：首包进软件，后续进硬件。

软件的介入不止于兜底。报文被 miss 组送到管理 vport 后，由主机上的软件交换逻辑（如 OVS datapath）或 rep 的协议栈处理：软件在首包上完成查表、学习与决策，并据结果向驱动下发一条 flower 规则；驱动成功装表后，后续同流报文在到达慢路径之前就被快路径表项命中，不再上交主机。软件也未命中任何规则的报文，则按该 vport 的正常协议栈路径处置。慢路径因此是「规则尚未覆盖」时的通用出口，而非某条规则的固定归宿。

规则是否真的进了硬件，由 tc 核心的 in_hw 标记表达，这一标记并非驱动直接写入。驱动对一次 `FLOW_CLS_REPLACE` 只要返回 0，即表示卸载成功；tc 核心在 `tc_setup_cb_add` 中统计块回调的成功次数（`net/sched/cls_api.c:3646`），只要 ok_count 大于零，就在 `tc_cls_offload_cnt_update`（3560）里置 `TCA_CLS_FLAGS_IN_HW`，并使 `TCA_FLOWER_IN_HW_COUNT` 加一。查询规则时 in_hw 为真，即表示至少被一个驱动回调接受、已装入硬件。若驱动返回错误而规则未带 skip_sw，tc 仍把规则保留在软件数据面，此时 in_hw 为假，报文只能走慢路径；若规则带 skip_sw，软件侧本就不装，卸载失败即整条规则失败。进入 mlx5 前还有一道门：`mlx5e_tc_add_flow` 先调 `tc_can_offload_extack`（`en_tc.c:4749`），网口未开启卸载或规则带 skip_hw 时直接返回 `-EOPNOTSUPP`。in_hw 因此如实区分了「软件已接受」与「硬件已执行」，也解释了为何同一条流在规则下发前后会经历从慢路径到快路径的切换：in_hw 置位、且规则目的不再是 slow_fdb 时，命中报文才真正绕开主机。对多个 rep 共享同一 block 的场景，in_hw_count 记录的是成功接受该规则的设备数，同一规则在不同 rep 上可能有不同的归属。

### 9.5 小结

把这一章收拢：一条 tc flower 规则经 representor 的 `ndo_setup_tc` 进入 `mlx5e_configure_flower`，解析为匹配键、动作与目的三段，经 `mlx5e_tc_add_fdb_flow` 做命名空间与优先级校验，由 `mlx5e_tc_offload_fdb_rules` 收敛到 `mlx5_eswitch_add_offloaded_rule`，选定 FDB 表后交给 `mlx5_add_flow_rules`，最终以 `SET_FLOW_TABLE_ENTRY` 命令写进固件流表。未命中的报文由 slow_fdb 的 miss 组转交管理 vport、上报主机软件；规则下发成功并以 in_hw 标记确认后，命中报文便在硬件内直接转发。这正对应「控制面在软件、数据面在硬件」的分工：软件持有并编译策略，硬件按流表逐包转发；两者的接缝是一条条被翻译成 FTE 的规则，慢路径只是这条接缝尚未接上时的兜底。

## 10. 源码：vDPA 数据面

前述讨论 vDPA 与热迁移的章节把 vDPA 概括为「virtio 前端在软件、数据面在硬件」：guest 看到的是标准 virtio 设备，硬件则直接读写 virtqueue。本章沿设备创建、virtqueue 建立、门铃与中断三条路径，跟读这一分工在源码中的落点，说明内核与 vhost-vdpa 只承担初始化与通知，数据面的报文不经过主机软件。以 Linux v6.12 为准，代码取自 `drivers/vdpa/vdpa.c`、`drivers/vdpa/mlx5/net/mlx5_vnet.c`、`drivers/vdpa/mlx5/core/resources.c`、`drivers/vhost/vdpa.c` 与 `drivers/vhost/vhost.c`；行号随版本可能变动，定位时以函数名为准。

### 10.1 设备创建：从 mgmtdev 到 vdpa device

![vDPA 数据面调用链](../images/24-nic-virt-code-vdpa.png)

vDPA 设备由用户态显式创建，入口是 `vdpa dev add` 携带的 netlink 消息。vDPA 的 generic netlink 族把 `VDPA_CMD_DEV_NEW` 的 doit 指到 `vdpa_nl_cmd_dev_add_set_doit`（`vdpa/vdpa.c:595`）。该函数先把 MAC、MTU、最大队列对数与特性位等属性解析进 `vdpa_dev_set_config`，凡涉及网络属性的请求还要求 `CAP_NET_ADMIN`（660-661）。随后在 `vdpa_dev_lock` 下调用 `vdpa_mgmtdev_get_from_attr`（439），按消息中的 bus 与 device 名在全局 mgmtdev 链表里查找匹配的管理设备，再将其能力位与请求逐项比对，最终调用 `mdev->ops->dev_add(mdev, name, &config)`（698）。比对发生在两处：`vdpa_nl_cmd_dev_add_set_doit` 要求请求的属性位落在 mgmtdev 的 `config_attr_mask` 之内（672，掩码由 `mlx5v_probe` 在 4094 处按硬件能力设定），越界即返回 `-EOPNOTSUPP`；`mlx5_vdpa_dev_add` 内再对 `supported_features`（4100）与请求特性取交集。二者共同构成「用户想要」与「硬件能给」之间的收缩。

这里需要区分「管理设备」与「vDPA 设备」两级对象。mgmtdev 表示「谁有能力创建某个类别的 vDPA 设备」，是底层物理设备的能力抽象，由驱动在探测时经 `vdpa_mgmtdev_register`（337）注册进链表，本身不是可用的 virtio 设备；`dev_add` 回调返回后，才真正产生一个挂到 vDPA 总线上的 vdpa device，供 `/dev/vhost-vdpa` 使用。换言之，mgmtdev 是工厂，vdpa device 是按其能力生产出的产品。

mlx5 的实现说明这套抽象落在哪种总线之上。`mlx5v_driver`（`mlx5_vnet.c:4139`）是一个 auxiliary 驱动，其 id 表匹配 `MLX5_ADEV_NAME ".vnet"`（4132），即 mlx5 core 为 PF 或 SF 创建的 `vnet` 辅助设备；它的 `probe`（`mlx5v_probe`，4078）取得该辅助设备承载的 `mlx5_core_dev`，构造 `mlx5_vdpa_mgmtdev`，登记 `mdev_ops` 与 `mlx5_vdpa_ops`，再调 `vdpa_mgmtdev_register`（4110）。因此 mlx5 的 vDPA 不以某个 PCI function 为宿主，而是附着在 SF 的辅助设备上——这与前述讨论 DPU 与 SF 的章节所述「SF 作为可组合设备单元」的模型一致：mgmtdev 的宿主是 SF，vdpa device 是它派生出的 virtio 实例。`mdev_ops` 除 `dev_add`/`dev_del` 外还提供 `dev_set_attr`（`mlx5_vdpa_set_attr`），用于在不重建设备的前提下更新 MAC 等可调属性。

`mlx5_vdpa_dev_add`（`mlx5_vnet.c:3817`）承担生产。它先校验配置特性必须同时含 `VIRTIO_F_VERSION_1` 与 `VIRTIO_F_ACCESS_PLATFORM`（3847-3848），并要求硬件支持 split 队列，据此确定最大队列数（数据队列成对，另加一个控制队列）。随后 `vdpa_alloc_device`（3878）分配 `mlx5_vdpa_net` 与内嵌的 `vdpa_device`，置 `mvdev->mdev` 指向底层 `mlx5_core_dev`，分配中断向量池与传输域等资源，最后置 `mvdev->vdev.mdev = &mgtdev->mgtdev` 并调 `_vdpa_register_device(&mvdev->vdev, max_vqs + 1)`（3993）。`_vdpa_register_device`（`vdpa/vdpa.c:248`）经 `__vdpa_register_device`（223）执行 `device_add`，把设备挂上 vdpa 总线；`nvqs` 取 `max_vqs + 1`，多出的一项即控制队列。注册成功后 `setup_vq_resources`（`mlx5_vnet.c:3083`）在尚未填充地址的空壳状态下预建各队列对象，为后续的地址下发预留对象。

销毁是创建的逆序。`vdpa dev del` 进入 `vdpa_nl_cmd_dev_del_set_doit`（`vdpa/vdpa.c:704`），按设备名在 vdpa 总线上找到 vdev，并校验 `vdev->mdev` 非空——只有用户经 mgmtdev 创建的设备才允许由用户删除，内核自动注册的设备不在此列；校验通过后调 `mdev->ops->dev_del`（730），即 `mlx5_vdpa_dev_del`，其内 `_vdpa_unregister_device`（`vdpa/vdpa.c:282`，`device_unregister`）摘除总线设备，再 `teardown_vq_resources` 拆除队列对象。当宿主 SF 整体消失时，`vdpa_mgmtdev_unregister`（360）以 `vdpa_match_remove` 遍历总线，把该 mgmtdev 名下的所有 vdpa 设备一并 `dev_del`。

vdpa device 挂上总线后，作为 vdpa 驱动注册的 `vhost_vdpa_driver`（`vhost/vdpa.c:1642`）会为新设备执行 `vhost_vdpa_probe`（1559）：它分配 `vhost_vdpa` 与 `nvqs` 个 `vhost_virtqueue`（1594），申请次设备号并 `cdev_device_add`（1608）创建 `/dev/vhost-vdpa` 字符设备。用户态随后打开的正是这个 cdev，下一节的 ioctl 皆由其 fops 承接。设备创建与字符设备就绪因此由总线上的 probe 串起，是「控制面只装配、不下场」在初始化阶段的又一例证。

### 10.2 virtqueue 建立：vhost-vdpa 把地址交给硬件

设备创建之后，用户态通过 `/dev/vhost-vdpa` 操作它，QEMU 由此把 guest 的 virtqueue 交给硬件。打开设备时 `vhost_vdpa_open`（`vhost/vdpa.c:1402`）先复位设备，再构造一组指向 `v->vqs[i]` 的指针数组，逐个设置 `handle_kick = handle_vq_kick`（1430），随后 `vhost_dev_init` 初始化 vhost 核心，并按需分配 IOMMU 域（`vhost_vdpa_alloc_domain`，1319）。此时队列结构已经就位，但地址与数量尚未填入。需要指出，本版内核没有名为 `vhost_vdpa_setup_vq` 的独立函数，virtqueue 的「建立」分散在若干 ioctl 分派上。在与 ring 相关的 ioctl 之前，用户态必须先以 `VHOST_SET_OWNER`（898）取得设备所有权；配置空间的写入则经 `VHOST_VDPA_SET_CONFIG` 进入 `vhost_vdpa_set_config`（382），由 `vhost_vdpa_config_validate`（340）按设备的 config 长度校验偏移与大小，防止越界写入。

队列参数的填写由 `VHOST_SET_VRING_*` 系列 ioctl 完成。`vhost_vdpa_unlocked_ioctl` 把与 ring 相关的命令转给 `vhost_vdpa_vring_ioctl`（632）。以 `VHOST_SET_VRING_ADDR` 为例，该函数先调用 vhost 核心的 `vhost_vring_ioctl`（`vhost/vhost.c:2129`），后者在 `vhost_vring_set_addr`（2053）里把用户态递交的 `desc_user_addr`、`avail_user_addr`、`used_user_addr` 存入 `vq->desc`、`vq->avail`、`vq->used`（2097-2100）；回到 vhost-vdpa 一侧，`VHOST_SET_VRING_ADDR` 分支把这些指针当作 `u64` 传给 `ops->set_vq_address(vdpa, idx, desc, avail, used)`（`vdpa.c:726-730`）。同一分派里，`VHOST_SET_VRING_NUM` 调 `ops->set_vq_num`、`VHOST_SET_VRING_BASE` 调 `ops->set_vq_state`、`VHOST_VDPA_SET_VRING_ENABLE` 调 `ops->set_vq_ready`（658）、`VHOST_SET_VRING_CALL` 调 `ops->set_vq_cb`（765）并注册中断旁路。地址类命令要求设备尚未进入 `DRIVER_OK`，否则拒绝，以免运行中改动 ring。状态推进由 `VHOST_VDPA_SET_STATUS` 触发 `vhost_vdpa_set_status`（301）：`status == 0` 时执行复位，`DRIVER_OK` 置位的那一次则逐队列 `vhost_vdpa_setup_vq_irq`（335）。

驱动侧对地址只做记录。`mlx5_vdpa_set_vq_address`（`mlx5_vnet.c:2452`）把三个地址写进 `mvq->desc_addr`、`device_addr`、`driver_addr`（2470-2472），并置 `MLX5_VIRTQ_MODIFY_MASK_VIRTIO_Q_ADDRS`（2473），此刻并不触碰硬件。真正的下发发生在队列对象的创建或修改命令里：`create_virtqueue`（878）在 `CREATE_GENERAL_OBJECT` 命令的 `virtio_q_context` 中写入 `desc_addr`、`used_addr`、`available_addr`（940-942），`fill_modify_virtqueue_cmd`（1306）在 `MODIFY_GENERAL_OBJECT` 命令中按同样的位掩码改写这三个字段（1331-1334）。于是 guest 递交的 virtqueue 地址被原样编码进硬件队列上下文，设备此后直接以这些地址访问 ring。

地址真正进入硬件有一个明确时机。`dev_add` 阶段的 `setup_vq_resources(ndev, false)`（`mlx5_vnet.c:4004`）只以未填充状态预建队列；待 `VHOST_VDPA_SET_STATUS` 使 `DRIVER_OK` 置位，`mlx5_vdpa_set_status`（3178）再调 `setup_vq_resources(ndev, true)`（3207），后者经 `setup_vq`（1498）最终以 `create_virtqueue(filled=true)` 把 `set_vq_address` 记录的地址写入 `CREATE_GENERAL_OBJECT` 命令。队列深度由 `set_vq_num`（2477）记录，尺寸变化时它置 `ndev->needs_teardown`（2494），`mlx5_vdpa_set_status` 据此先 `teardown_vq_resources` 拆除旧对象、再按新尺寸重建，使对象始终与当下 guest 配置一致；若设备此前已建立（`ndev->setup` 为真），则改走 `resume_vqs`（3201）恢复既有对象而非重建。由此可见，「记录地址」与「硬件可见」分属两个时刻：前者发生在 `VHOST_SET_VRING_ADDR`，后者集中在 `DRIVER_OK` 的这一次切换。除地址外，队列的消费断点同样经记录后下发：`VHOST_SET_VRING_BASE` 调 `mlx5_vdpa_set_vq_state`（2571），把 `last_avail_idx` 写入 `mvq->avail_idx` 与 `used_idx`（2593）并置相应修改位，使队列可在暂停后于同一断点恢复，这正是前述讨论 vDPA 与热迁移的章节所称「状态可导出」在队列层的实现。

这些地址是 guest 视角的地址，而非主机虚拟地址，必须经地址翻译才能落到正确的物理页。mlx5 的做法是内存区（MR）：`create_virtqueue` 在为队列填地址的同时，从 `mvdev->mres` 取对应地址空间的 MR 并把其 mkey 写入 `virtio_q_mkey`（`mlx5_vnet.c:946`），描述符组另有 `desc_group_mkey`（951）。MR 由 vhost-vdpa 上报的 IOTLB 映射建立——`vhost_vdpa_process_iotlb_msg`（`vhost/vdpa.c:1243`）在 `VHOST_IOTLB_UPDATE` 时经 `vhost_vdpa_process_iotlb_update` 落到底层 `vhost_vdpa_map`（992），后者先看 `ops->dma_map`（1006-1007），再对实现了 `set_map` 的设备调 `ops->set_map`（1009-1011），mlx5 侧 `mlx5_vdpa_set_map`（`mlx5_vnet.c:3373`）经 `set_map_data` 创建或更新 MR 并下发 mkey。对于自身不实现 `set_map`/`dma_map` 的设备，vhost-vdpa 改走另一条：`vhost_vdpa_alloc_domain`（`vhost/vdpa.c:1319`）为 `dma_dev` 分配 `iommu_paging_domain` 并 `iommu_attach_device`，由主机 IOMMU 完成 GPA 到 HPA 的翻译。两条路径的共同前提是：guest 内存必须先映射进设备可寻址的空间，硬件才能经该地址直接读写；这也是前述讨论 vDPA 与热迁移的章节强调内存映射须随设备状态一同迁移的原因。

### 10.3 数据面：门铃与中断

地址就位之后，数据面的两类事件——通知设备有新描述符、通知 guest 有完成——都被归结为对门铃与中断的转发，报文本身不经主机软件。

先看 kick。guest 向 virtio 通知寄存器写入队列号，QEMU 以 ioeventfd 接管该写，转发到 vhost 的 kick eventfd；vhost 核心在 `vhost_vring_ioctl` 的 `VHOST_SET_VRING_KICK`（`vhost/vhost.c:2185`）里对该 eventfd 启动 poll（`vhost_poll_start`，2258）。eventfd 就绪后，poll 工作回调 `handle_vq_kick`（`vhost/vdpa.c:166`），后者直接 `ops->kick_vq(v->vdpa, vq - v->vqs)`（173）。落到 mlx5，`mlx5_vdpa_kick_vq`（`mlx5_vnet.c:2428`）对数据队列执行 `iowrite16(idx, ndev->mvdev.res.kick_addr)`（2449）——`kick_addr` 是 `resources.c:280` 对一个 BAR 页 `ioremap` 得到的地址，这次写即向网卡门铃页写入队列索引，硬件据此启动该队列的取描述符与收发。门铃写入前还检查 `mvq->ready`，该标志由 `mlx5_vdpa_set_vq_ready`（2529）维护——`DRIVER_OK` 已置位时，置位动作进一步调 `resume_vq`（2550）把队列推到硬件就绪态，清位则 `suspend_vq`，这一对正是热迁移暂停与恢复时队列状态的切换点。控制队列（CVQ）不走门铃，而是把 `cvq_ent.work` 排入 `mvdev->wq`，由软件经 vringh 处理控制命令。控制队列是这条「不报文搬运」规则之外的特例。

再看完成与中断。硬件在队列上完成一批描述符后触发中断，mlx5 的向量由 `alloc_vector`（`mlx5_vnet.c:1458`）以 `request_irq` 注册 `mlx5_vdpa_int_handler`（1448）；该处理函数调用存放在 `ndev->event_cbs[idx]` 中的回调（`mlx5_vdpa_handle_completions` 在更新 CQ 后同样触发它，511），而这个回调正是 vhost-vdpa 经 `ops->set_vq_cb` 存入的 `vhost_vdpa_virtqueue_cb`（`vhost/vdpa.c:176`），它只做一件事：对 `vq->call_ctx.ctx` 这个 eventfd 执行 `eventfd_signal`。该 eventfd 须先由用户态经 `VHOST_SET_VRING_CALL`（765）交给 vhost-vdpa，未提供时 `vhost_vdpa_setup_vq_irq` 直接返回；提供后，QEMU 又把同一 eventfd 设为 KVM 的 irqfd，于是硬件中断经 MSI-X 抵达 `mlx5_vdpa_int_handler`，最终落到 guest 的中断控制器。

这条中断链还有一条旁路。`vhost_vdpa_setup_vq_irq`（`vhost/vdpa.c:198`）在 `DRIVER_OK` 时为每个队列向 irq bypass 框架注册 producer，`producer.irq` 取自 `ops->get_vq_irq` 返回的硬件中断号；KVM 一侧注册对应的 consumer（`virt/kvm/eventfd.c:449`）。二者配对成功后，硬件中断可绕过 eventfd 唤醒直接注入 guest，省去的正是「中断进入主机、唤醒线程、再转发」的软件环节。无论是否走旁路，完成路径对报文内容都不做搬移，只负责让 guest 看到 used ring 已推进。值得对照的是，kick 方向在本版路径中仍需经 vhost 的 poll 线程写一次门铃，而完成方向可借 irq bypass 完全绕过主机线程；两个方向都不搬运报文，差别仅在事件转发本身是否落在一个内核线程上。

把 kick 与完成合起来看，数据面的一次收发依次经过：guest 写通知 → 门铃 → 硬件读描述符并 DMA 收发到 guest 内存 → 硬件写 used ring 并中断 → guest。除控制队列与配置变更（`vhost_vdpa_config_cb` 经 `v->config_ctx` 通知，`vhost/vdpa.c:187`）外，全程没有 QEMU 或 vhost 线程参与报文搬运。这与 virtio 软件数据面形成对照：后者由 vhost-net 一类后端线程在 guest 与 tap 之间拷贝或转发，每包都要经过主机 CPU；vDPA 把这一步下沉到网卡，内核侧的 `kick_vq` 与中断回调只承担「把一次事件翻译成一次寄存器写或一次 eventfd 信号」的职责。前述讨论 SR-IOV 与 VF 的章节所述「VF 把数据面整体交给硬件」在 vDPA 中取得了一种兼容 virtio 前端的等价形态：同样是硬件直连 guest 内存，只是队列布局由 virtio 规范定义，因而保留了热迁移所需的可暂停、可导出状态。对 guest 而言，通知寄存器与中断的语义与纯 virtio 完全一致，它无从感知后端是软件还是硬件——这种透明性正是同一套设备状态得以在热迁移中前后台交接的基础。

### 10.4 小结

将本章收拢：`vdpa dev add` 经 `vdpa_nl_cmd_dev_add_set_doit` 选中 mgmtdev、调其 `dev_add`，在 mlx5 上落到附着于 SF 辅助设备的 `mlx5_vdpa_dev_add`，经 `vdpa_alloc_device` 与 `_vdpa_register_device` 产出挂在 vDPA 总线上的 vdpa device；`/dev/vhost-vdpa` 的 `VHOST_SET_VRING_*` 与 `VHOST_VDPA_SET_STATUS` 把 guest 的队列地址、数量与就绪状态交到驱动，`mlx5_vdpa_set_vq_address` 仅记录地址，真正的地址、mkey 与队列尺寸在 `create_virtqueue`/`fill_modify_virtqueue_cmd` 中编码进硬件队列对象；门铃由 `kick_vq` 写入 BAR 页，完成由硬件中断经 `set_vq_cb` 注册的回调归结为 eventfd 信号或经 irq bypass 直接注入 guest。内核与 vhost-vdpa 的职责因此严格限于两件事：初始化时建立队列与地址映射，运行时转发通知；数据面的报文始终在硬件与 guest 内存之间流动，不经过主机软件。这正是「前端软件、后端硬件」分工在代码中的确切形态，也解释了 vDPA 何以既能提供接近直通的数据面性能，又能保留 virtio 设备可暂停、可迁移的状态语义。

## 11. 源码：guest RDMA 与 SF 的设备模型

前两章分别跟读了 vDPA 的队列建立与规则卸载，本章换到另外两条线：guest 里的 RDMA 设备从何而来，以及 DPU 上成百上千个轻量函数如何被内核当作设备来管理。前者回答「VF 直通之后，虚拟机里的 `ibv_devinfo` 为什么能看到一块正常的 IB 卡」，后者回答「SF 没有 PCI 配置空间，凭什么能绑定驱动」。以 Linux v6.12 为准，代码取自 `infiniband/hw/mlx5/main.c`、`infiniband/hw/mlx5/ib_rep.c`、`mlx5/core/dev.c`、`mlx5/core/sf/devlink.c` 与 `mlx5/core/sf/dev/`；行号随版本可能变动，定位时以函数名为准。

### 11.1 guest 里的 IB 设备注册

guest 中的 VF 是一个普通 PCI 函数，`mlx5_core` 在 PCI 探测后接管它，但并不直接注册 IB 设备。核心驱动按协议把设备拆成若干辅助设备：`mlx5_register_device`（`dev.c:447`）触发 `mlx5_rescan_drivers_locked`，后者经 `add_drivers`（471）遍历 `mlx5_adev_devices` 表（233）。表中每一项以名字后缀与支持条件描述一种协议设备，例如 `rdma` 的项要求 `mlx5_rdma_supported` 且 `is_ib_enabled` 为真（241-243），另有 `eth`、`eth-rep`、`rdma-rep` 等（244-250）。条件满足时 `add_adev`（300）以 `dev->device` 为父设备创建 `auxiliary_device` 并挂上辅助总线（316-326）。

mlx5_ib 正是以辅助驱动的身份绑定这块设备。`mlx5r_probe`（`main.c:4972`）从 `mlx5_adev` 取回核心设备指针，先按链路层与 RoCE 状态选配置：以太网链路且未开启 RoCE 时用 `raw_eth_profile`，否则用 `pf_profile`（5008-5011），再 `ib_alloc_device` 并调 `__mlx5_ib_add`（5013）。后者（4670）按配置表的顺序逐个执行 stage，其中注册 IB 设备的是 `MLX5_IB_STAGE_IB_REG`（4748-4750），由 `mlx5_ib_stage_ib_reg_init`（4525）调用 `ib_register_device`（4536），设备名默认 `mlx5_%d`，LAG 场景下为 `mlx5_bond_%d`，父设备取 `mdev->pdev->dev`。端口数取 HCA 的 `num_ports` 与 `num_vhca_ports` 较大者（4985-4986），写入 `phys_port_cnt`（5006）；RoCE 初始化 stage 随后建立端口与 GID 表。

GID 的维护方式值得单独说明，因为它决定 guest 里 RDMA 地址从哪来。RoCE 的 GID 表按端口组织，其中 link-local 项由端口 MAC 生成，全局项则来自绑定到该端口的 netdev 上配置的 IPv4/IPv6 地址。驱动并不主动轮询，而是把地址变化当作 GID 事件处理：`ib_device_ops` 的 `add_gid`/`del_gid` 分别指向 `mlx5_ib_add_gid`（`main.c:658`）与 `mlx5_ib_del_gid`（671），二者最终都经 `set_roce_addr`（618）把地址写入硬件的 RoCE 地址表。于是，在 guest 里给 VF 的网口配上 IP，一条 RoCE v2 GID 便随之出现，`rdma_cm` 与 `ibv_modify_qp` 用到的地址空间由此建立。这套机制与裸机同源，区别仅在于 guest 的地址事件由 guest 内核处理，宿主不介入。

对 guest 而言，这条路径的结果与裸机没有区别：`ib_core` 看到一块字段齐全的 IB 设备，端口数、GID 与能力都来自 VF 的 HCA 能力以及它对应的 netdev，应用栈仍是 `rdma-core → ib_core → mlx5_ib → mlx5_core(VF) → 硬件`。差别只在宿主侧：VF 与 eSwitch vport 的绑定、以及该 vport 的转发策略由主机建立（见前述讨论 SR-IOV 与 VF、以及 eSwitch 与 representor 的章节），guest 既不感知 vport，也不参与策略。这正是 VF 直通的含义：数据面入口在 guest 内的驱动，控制面归属留在宿主。

### 11.2 PF 侧的 RDMA representor

switchdev 模式下，宿主还需要一个 RDMA 侧的句柄来观察每个 VF 的 RDMA 端口，这一职责由 RDMA representor 承担。它是一个独立的辅助设备 `mlx5_core.rdma-rep`（`dev.c:249-250`），支持条件为 `is_ib_rep_supported`；绑定后 `mlx5r_rep_probe`（`ib_rep.c:231`）调用 `mlx5_eswitch_register_vport_reps(esw, &rep_ops, REP_IB)`（239）把一组回调注册进 eSwitch。`rep_ops`（189-193）只有三个成员：`load`、`unload` 与 `get_proto_dev`，最后一项即 `mlx5_ib_rep_to_dev`（132），从 `rep->rep_data[REP_IB].priv` 取回对应的 IB 设备。

load 的两种走法决定了 representor 的存在形式。uplink rep 需要独立设备：`mlx5_ib_vport_rep_load`（48）分配 `mlx5_ib_dev`，把 `is_rep` 置真（102），端口数取整个 eSwitch 的 vport 总数（50），以 `raw_eth_profile` 调 `__mlx5_ib_add`（115），得到一个专供 rep 使用的 IB 设备。VF 与 SF 的 rep 不新建设备，走 `mlx5_ib_set_vport_rep`（10-27）：先经 `mlx5_eswitch_uplink_get_proto_dev` 取回 uplink 的 IB 设备（18），把 rep 记到 `port[vport_index]`（22），再用 `ib_device_set_netdev` 把该 IB 端口绑到 VF 的以太 rep netdev（24-26）；`mlx5_ib_get_rep_netdev`（207）取的是 `REP_ETH` 的 proto dev，因此 RDMA 端口与以太 representor 指向同一个 vport。unload 反向清理：先解开 netdev 绑定并清空 `rep_data`，uplink 再拆除专用设备。

由此可见，RDMA representor 不是第二套数据面，而是 uplink IB 设备上的一个附加端口：它的 netdev 指向某个 VF 的以太 rep，上层协议（地址解析、CM 等）据此把这个端口与 vport 对应起来。eth rep 是报文的入口，rdma rep 是同一 vport 在 RDMA 栈里的身份；前者承接改写与转发规则，后者让宿主侧的 RDMA 组件看见「这里有一个 VF 的 RDMA 端口」。两者都不复制 guest 的队列与内存。

### 11.3 SF 的设备模型：devlink port → auxiliary device

SF 的设备模型与 VF 完全不同，起点是 devlink。`devlink port add ... flavour pcisf` 进入 `mlx5_devlink_sf_port_new`（`devlink.c:301`），先做属性校验（310）：flavour 必须是 `DEVLINK_PORT_FLAVOUR_PCI_SF`，用户必须给出唯一的 `sfnum`，`pfnum` 必须匹配本设备（269-291）；再确认设备支持 SF 表（314-317）；最后要求 eSwitch 处于 switchdev 模式（319-323），否则直接拒绝。校验通过后 `mlx5_sf_add`（238）先从硬件函数表中分配一个 id（`mlx5_sf_alloc`，247），再调 `mlx5_eswitch_load_sf_vport`（251）在 eSwitch 内登记 devlink port 与该端口的 SF rep（`eswitch.c:1164`，其中 `mlx5_esw_offloads_init_sf_rep` 在 1175），最后使能 vport（1179）。至此控制面的 port 与 rep 就绪，但 SF 的驱动设备尚未出现。

真正的设备在 SF 被激活时由固件事件催生。VHCA 状态通知处理函数 `mlx5_sf_dev_state_change_handler`（`sf/dev/dev.c:156`）在收到 `ACTIVE` 事件（190）时调 `mlx5_sf_dev_add`（89）：构造 `auxiliary_device`，名字取自 `MLX5_SF_DEV_ID_NAME`，父设备为父 PF 的 PCI 设备（111-114），`bar_base_addr` 按 `sf_index` 从父设备的 BAR 表中切出（119），`auxiliary_device_init` 与 `auxiliary_device_add` 把它挂上辅助总线（123、130）。`mlx5_sf_dev_probe`（`sf/dev/driver.c:25`）匹配 `mlx5_core.sf`（120-123），为 SF 新建一个 `mlx5_core_dev`：分配自己的 devlink（32），`bar_addr` 与 `iseg_base` 指向那块 BAR 切片（39-40），`coredev_type` 标为 `MLX5_COREDEV_SF`（41），`parent_mdev` 指回父设备（42）。

初始化分两条路。父设备若是 eSwitch 管理器（`MLX5_ESWITCH_MANAGER` 为真），只做轻量初始化（47-48、71）：核心设备就位，暂不创建协议辅设备。否则走完整 `mlx5_init_one`（73），其末尾的 `mlx5_register_device`（`main.c:1493`）再次触发 `add_drivers`，于是 SF 得到自己的 `eth` 与 `rdma` 辅设备，mlx5e 与 mlx5_ib 以与 PF 完全相同的代码路径绑定，SF 上出现独立网口与 IB 设备。拆除是创建的逆序：`TEARDOWN_REQUEST` 或 `ALLOCATED` 事件调 `mlx5_sf_dev_del`（`sf/dev/dev.c:148`），辅助设备移除时 `mlx5_sf_dev_remove`（`driver.c:92`）释放 devlink 与映射。

状态机因此与设备的存在性一一对应。port new 之后 SF 处于 ALLOCATED：devlink port 与 rep 已在 eSwitch 中，辅助设备尚未创建。`devlink port function set state active` 使能 HCA（`mlx5_sf_activate`，`devlink.c:161`），固件随后的 ACTIVE 事件才创建辅助设备并绑定协议驱动；`state inactive` 则禁用 HCA（190），`TEARDOWN_REQUEST` 事件带走辅助设备，port 退回未激活状态，其配置仍保留。只有 `devlink port del` 才彻底回收：`mlx5_devlink_sf_port_del`（365）调 `mlx5_sf_del`（357），先 `mlx5_eswitch_unload_sf_vport` 撤销 rep 与 vport，再从函数表释放 id。这条「port 生命周期包裹设备生命周期」的设计，使 SF 的创建、上线、下线与删除都能通过 devlink 逐级完成，无需触碰 PCI。

与 VF 对照，差别在「函数从哪来」。VF 的函数由 PCIe 配置空间中的 SR-IOV capability 描述，数量在使能时固定，宿主须经 PCI 枚举与 rescan 才能看到；SF 的函数由固件在设备内部创建，没有 BDF，也不占 PCI 配置空间，宿主通过 devlink port 声明它、通过辅助总线绑定驱动，BAR 则从父设备已映射的 BAR 中按索引切片（119）。因此 SF 的创建是纯控制面操作，数量由设备能力（`mlx5_sf_max_functions`）而非 PCIe 结构限定，这正是 DPU 能承载大量轻量函数的结构原因。前述讨论 DPU 与 SF 的章节所述「用 devlink 管理函数生命周期」，在代码里就是这条 port new → 固件激活 → VHCA 事件 → 辅助设备 → 协议驱动绑定的链条。

### 11.4 小结

收拢本章：guest 里的 RDMA 是 VF 直通在 RDMA 上的直接应用——VF 作为 PCI 函数被 guest 的 `mlx5_core` 接管，核心按协议创建辅助设备，`mlx5_ib` 经 stage 表注册出一块与裸机无异的 IB 设备，端口与 GID 取自 VF 的 netdev；宿主不参与其数据面，只经 eSwitch vport 决定流量去向。RDMA representor 把同一 vport 在宿主 RDMA 栈里表示成 uplink 设备的一个端口，供上层观察与引导，但它不搬运报文。SF 则把设备模型从 PCI 搬到 devlink 与辅助总线：devlink 声明函数、固件负责激活、辅助设备承载驱动、BAR 切片代替独立 BAR，从而摆脱了 SR-IOV 的固定函数数与枚举成本。

三条线共同的判据仍是控制权：guest 拥有 RDMA 数据面的队列与内存，宿主保留函数的创建、绑定与转发策略。SF 只是把「函数」这一层的创建方式，从硬件的静态划分改为软件的按需声明——形态不同，分工未变。

## 收尾

引言把三种形态并置，提出的是同一个问题：虚拟机的网络数据面，究竟交给谁执行。走完全篇再回看，这个问题可以拆成三条更具体的线索——报文由谁搬运、设备状态存在哪里、转发策略由谁持有。三条线索的组合，决定了性能、隔离与可迁移性之间的取舍。

### 三种形态放在一张表里

| 形态 | 数据面执行者 | 性能 | 隔离 | 主机侧管控 | 热迁移 | 典型场景 |
| --- | --- | --- | --- | --- | --- | --- |
| virtio 软件 | 主机 CPU 上的 QEMU/vhost 线程，在 guest 内存与 tap 之间转发 | 受主机 CPU 与内存带宽限制，每包都经过软件 | 强：设备完全模拟，边界清晰 | 完全：策略全在软件 vSwitch | 原生支持，状态都在内存里 | 通用云主机，对网络性能无极致要求 |
| VF 直通 | 网卡硬件，VF 直接 DMA guest 内存 | 接近裸机，绕过主机软件 | 硬件隔离，依赖 IOMMU/SMMU；函数数固定 | 弱：宿主只能经 eSwitch 观察与引导 | 困难：QP/MR/CQ 驻留硬件 | HPC、存储、NFV 等长期驻留的负载 |
| vDPA | 网卡硬件处理 virtqueue，前端仍是 virtio | 接近直通，事件路径基本不经主机线程 | 与直通同级的硬件隔离，队列布局受 virtio 约束 | 中：队列与内存可经 vhost-vdpa 管控，策略仍靠 eSwitch | 设计目标即支持：状态可暂停、导出、重建 | 需要迁移又要高性能的多租户云 |
| SF（DPU 上的延伸） | DPU 硬件，与 VF 同类的数据面 | 与 VF 同量级 | 函数级隔离，BAR 按切片分配 | 强：创建、上线、删除都在 devlink，vSwitch 可下沉到 DPU | 函数可重建，具体能力视实现而定 | DPU 承载大量轻量租户或服务函数 |

表中的 SF 不是与前三种并列的第四种虚拟化形态，而是 VF 式直通在 DPU 上的一种设备模型变化：数据面仍交给硬件，变的只是函数的创建方式——从 PCIe 配置空间的静态划分，改为 devlink 与辅助总线上的按需声明。把它单列，是因为在 DPU 场景里它决定了「一台设备能承载多少个网络身份」这一规模问题。

### 怎么选

选型的起点不是性能数字，而是负载是否可迁移。迁移需求一旦成立，VF 直通基本出局，因为 QP、MR、CQ 的状态驻留在硬件里，暂停与导出没有通用手段；可选的是 vDPA 与 virtio 软件两条路，前者性能接近直通、代价是设备与驱动都要支持 virtio 队列语义与状态导出，后者性能一般但兼容性与可迁移性最好。两者之间如何取舍，本质是问：这份负载的吞吐与延迟是否敏感到值得为它改造设备与宿主栈。

没有迁移需求时，判断依据转为性能与隔离的成本。VF 直通把数据面整体交给硬件，代价是宿主失去对每包转发的直接控制，函数数量还被 SR-IOV capability 固定；对长期驻留的存储、计算或 NFV 负载，这个交换通常划算。若同一台机器上要同时承载大量互相隔离的轻量身份，固定 VF 数就成了瓶颈，此时把函数创建下沉到 devlink（SF）与把交换下沉到 DPU，换来的是按需声明与集中管控。

多租户管控的意义要单独说。直通的弱管控并非安全缺陷，而是分工的结果：宿主把设备交给租户，自然看不到租户内部的每一条流。需要「看得见、管得住」的场景——例如云平台的网络安全组、东西向策略——要么在 eSwitch 上以 representor 与流表做粗粒度引导，要么退回 vDPA 或软件 vSwitch 换取队列级与内存级的可视性。这几种做法在本文的源码章节里都有对应的落点，选择哪一种，取决于策略需要精确到哪一层。

### 一条判据

面对本文之外的任何新方案——SmartNIC 厂商的私有加速、容器里的设备直通、云厂商的网络卸载——可以按三个问题归类。其一，报文由谁搬运：主机软件、设备硬件，还是前端软件加后端硬件？其二，设备状态存在哪里：可随时读写的内存，还是驻留硬件、需要专门机制才能导出的上下文？其三，转发策略由谁持有：软件 vSwitch、eSwitch 流表，还是下沉到 DPU 的控制平面？

三个答案组合起来，方案在性能、隔离与可迁移性上的位置就大致确定了。本文讨论的三种形态如此，DPU 与 SF 是对第一个问题的再次下放，对第三个问题的集中化；未来若出现新的虚拟化接口，多半也只是在这三个维度上重新分配控制权。理解这一点，比记住某个方案的具体实现更有用——实现会随内核版本变化，控制权的归属不会。

### 延伸阅读

- 传输层：本系列讨论 UEC 的文章，从以太网侧看大规模集群如何改造传输协议；它与本文的网络虚拟化是同一套硬件上的两个层次。
- 观测工具：讨论 RDMA 用户态工具的文章，交代了 `ibv_devinfo`、`rdma`、`devlink` 等命令背后的库与包归属，可用于复核本文各章的观察命令。
- Fabric 管理：讨论 OpenSM 的文章，说明 IB 网络的子网管理与路由；SR-IOV 或 vDPA 的 IB 端口进入 fabric 后，仍由这套机制统一管理。
- 硬件下探：讨论 PCIe 驱动与 RNIC 架构的文章，从配置空间、队列与命令接口的角度解释本文略过的硬件细节。
- 容器场景：SR-IOV CNI 与 RDMA shared device plugin 把本文的 vport、representor 与设备直通搬到容器编排层，思路同构，边界不同。

写到这里，三种形态的取舍已经清楚：它们不是优劣排序，而是控制权的三种分配方式。选择哪一种，取决于你愿意把数据面、状态与策略分别交给谁。
