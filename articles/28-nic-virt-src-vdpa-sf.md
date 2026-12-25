# 从 SR-IOV 到 vDPA（五·源码）：vDPA 数据面与 SF 设备模型

> 源码篇最后一篇，覆盖剩余两条路径：vDPA 设备如何从 mgmtdev 创建、virtqueue 地址如何经 vhost-vdpa 直达硬件；以及 guest 里的 IB 设备注册、宿主侧 RDMA representor，与 SF 从 devlink port 到 auxiliary device 的设备模型。

## 1. 源码：vDPA 数据面

前述讨论 vDPA 与热迁移的章节把 vDPA 概括为「virtio 前端在软件、数据面在硬件」：guest 看到的是标准 virtio 设备，硬件则直接读写 virtqueue。本章沿设备创建、virtqueue 建立、门铃与中断三条路径，跟读这一分工在源码中的落点，说明内核与 vhost-vdpa 只承担初始化与通知，数据面的报文不经过主机软件。以 Linux v6.12 为准，代码取自 `drivers/vdpa/vdpa.c`、`drivers/vdpa/mlx5/net/mlx5_vnet.c`、`drivers/vdpa/mlx5/core/resources.c`、`drivers/vhost/vdpa.c` 与 `drivers/vhost/vhost.c`；行号随版本可能变动，定位时以函数名为准。

### 1.1 设备创建：从 mgmtdev 到 vdpa device

![vDPA 数据面调用链](../images/24-nic-virt-code-vdpa.png)

vDPA 设备由用户态显式创建，入口是 `vdpa dev add` 携带的 netlink 消息。vDPA 的 generic netlink 族把 `VDPA_CMD_DEV_NEW` 的 doit 指到 `vdpa_nl_cmd_dev_add_set_doit`（`vdpa/vdpa.c:595`）。该函数先把 MAC、MTU、最大队列对数与特性位等属性解析进 `vdpa_dev_set_config`，凡涉及网络属性的请求还要求 `CAP_NET_ADMIN`（660-661）。随后在 `vdpa_dev_lock` 下调用 `vdpa_mgmtdev_get_from_attr`（439），按消息中的 bus 与 device 名在全局 mgmtdev 链表里查找匹配的管理设备，再将其能力位与请求逐项比对，最终调用 `mdev->ops->dev_add(mdev, name, &config)`（698）。比对发生在两处：`vdpa_nl_cmd_dev_add_set_doit` 要求请求的属性位落在 mgmtdev 的 `config_attr_mask` 之内（672，掩码由 `mlx5v_probe` 在 4094 处按硬件能力设定），越界即返回 `-EOPNOTSUPP`；`mlx5_vdpa_dev_add` 内再对 `supported_features`（4100）与请求特性取交集。二者共同构成「用户想要」与「硬件能给」之间的收缩。

这里需要区分「管理设备」与「vDPA 设备」两级对象。mgmtdev 表示「谁有能力创建某个类别的 vDPA 设备」，是底层物理设备的能力抽象，由驱动在探测时经 `vdpa_mgmtdev_register`（337）注册进链表，本身不是可用的 virtio 设备；`dev_add` 回调返回后，才真正产生一个挂到 vDPA 总线上的 vdpa device，供 `/dev/vhost-vdpa` 使用。换言之，mgmtdev 是工厂，vdpa device 是按其能力生产出的产品。

mlx5 的实现说明这套抽象落在哪种总线之上。`mlx5v_driver`（`mlx5_vnet.c:4139`）是一个 auxiliary 驱动，其 id 表匹配 `MLX5_ADEV_NAME ".vnet"`（4132），即 mlx5 core 为 PF 或 SF 创建的 `vnet` 辅助设备；它的 `probe`（`mlx5v_probe`，4078）取得该辅助设备承载的 `mlx5_core_dev`，构造 `mlx5_vdpa_mgmtdev`，登记 `mdev_ops` 与 `mlx5_vdpa_ops`，再调 `vdpa_mgmtdev_register`（4110）。因此 mlx5 的 vDPA 不以某个 PCI function 为宿主，而是附着在 SF 的辅助设备上——这与前述讨论 DPU 与 SF 的章节所述「SF 作为可组合设备单元」的模型一致：mgmtdev 的宿主是 SF，vdpa device 是它派生出的 virtio 实例。`mdev_ops` 除 `dev_add`/`dev_del` 外还提供 `dev_set_attr`（`mlx5_vdpa_set_attr`），用于在不重建设备的前提下更新 MAC 等可调属性。

`mlx5_vdpa_dev_add`（`mlx5_vnet.c:3817`）承担生产。它先校验配置特性必须同时含 `VIRTIO_F_VERSION_1` 与 `VIRTIO_F_ACCESS_PLATFORM`（3847-3848），并要求硬件支持 split 队列，据此确定最大队列数（数据队列成对，另加一个控制队列）。随后 `vdpa_alloc_device`（3878）分配 `mlx5_vdpa_net` 与内嵌的 `vdpa_device`，置 `mvdev->mdev` 指向底层 `mlx5_core_dev`，分配中断向量池与传输域等资源，最后置 `mvdev->vdev.mdev = &mgtdev->mgtdev` 并调 `_vdpa_register_device(&mvdev->vdev, max_vqs + 1)`（3993）。`_vdpa_register_device`（`vdpa/vdpa.c:248`）经 `__vdpa_register_device`（223）执行 `device_add`，把设备挂上 vdpa 总线；`nvqs` 取 `max_vqs + 1`，多出的一项即控制队列。注册成功后 `setup_vq_resources`（`mlx5_vnet.c:3083`）在尚未填充地址的空壳状态下预建各队列对象，为后续的地址下发预留对象。

销毁是创建的逆序。`vdpa dev del` 进入 `vdpa_nl_cmd_dev_del_set_doit`（`vdpa/vdpa.c:704`），按设备名在 vdpa 总线上找到 vdev，并校验 `vdev->mdev` 非空——只有用户经 mgmtdev 创建的设备才允许由用户删除，内核自动注册的设备不在此列；校验通过后调 `mdev->ops->dev_del`（730），即 `mlx5_vdpa_dev_del`，其内 `_vdpa_unregister_device`（`vdpa/vdpa.c:282`，`device_unregister`）摘除总线设备，再 `teardown_vq_resources` 拆除队列对象。当宿主 SF 整体消失时，`vdpa_mgmtdev_unregister`（360）以 `vdpa_match_remove` 遍历总线，把该 mgmtdev 名下的所有 vdpa 设备一并 `dev_del`。

vdpa device 挂上总线后，作为 vdpa 驱动注册的 `vhost_vdpa_driver`（`vhost/vdpa.c:1642`）会为新设备执行 `vhost_vdpa_probe`（1559）：它分配 `vhost_vdpa` 与 `nvqs` 个 `vhost_virtqueue`（1594），申请次设备号并 `cdev_device_add`（1608）创建 `/dev/vhost-vdpa` 字符设备。用户态随后打开的正是这个 cdev，下一节的 ioctl 皆由其 fops 承接。设备创建与字符设备就绪因此由总线上的 probe 串起，是「控制面只装配、不下场」在初始化阶段的又一例证。

### 1.2 virtqueue 建立：vhost-vdpa 把地址交给硬件

设备创建之后，用户态通过 `/dev/vhost-vdpa` 操作它，QEMU 由此把 guest 的 virtqueue 交给硬件。打开设备时 `vhost_vdpa_open`（`vhost/vdpa.c:1402`）先复位设备，再构造一组指向 `v->vqs[i]` 的指针数组，逐个设置 `handle_kick = handle_vq_kick`（1430），随后 `vhost_dev_init` 初始化 vhost 核心，并按需分配 IOMMU 域（`vhost_vdpa_alloc_domain`，1319）。此时队列结构已经就位，但地址与数量尚未填入。需要指出，本版内核没有名为 `vhost_vdpa_setup_vq` 的独立函数，virtqueue 的「建立」分散在若干 ioctl 分派上。在与 ring 相关的 ioctl 之前，用户态必须先以 `VHOST_SET_OWNER`（898）取得设备所有权；配置空间的写入则经 `VHOST_VDPA_SET_CONFIG` 进入 `vhost_vdpa_set_config`（382），由 `vhost_vdpa_config_validate`（340）按设备的 config 长度校验偏移与大小，防止越界写入。

队列参数的填写由 `VHOST_SET_VRING_*` 系列 ioctl 完成。`vhost_vdpa_unlocked_ioctl` 把与 ring 相关的命令转给 `vhost_vdpa_vring_ioctl`（632）。以 `VHOST_SET_VRING_ADDR` 为例，该函数先调用 vhost 核心的 `vhost_vring_ioctl`（`vhost/vhost.c:2129`），后者在 `vhost_vring_set_addr`（2053）里把用户态递交的 `desc_user_addr`、`avail_user_addr`、`used_user_addr` 存入 `vq->desc`、`vq->avail`、`vq->used`（2097-2100）；回到 vhost-vdpa 一侧，`VHOST_SET_VRING_ADDR` 分支把这些指针当作 `u64` 传给 `ops->set_vq_address(vdpa, idx, desc, avail, used)`（`vdpa.c:726-730`）。同一分派里，`VHOST_SET_VRING_NUM` 调 `ops->set_vq_num`、`VHOST_SET_VRING_BASE` 调 `ops->set_vq_state`、`VHOST_VDPA_SET_VRING_ENABLE` 调 `ops->set_vq_ready`（658）、`VHOST_SET_VRING_CALL` 调 `ops->set_vq_cb`（765）并注册中断旁路。地址类命令要求设备尚未进入 `DRIVER_OK`，否则拒绝，以免运行中改动 ring。状态推进由 `VHOST_VDPA_SET_STATUS` 触发 `vhost_vdpa_set_status`（301）：`status == 0` 时执行复位，`DRIVER_OK` 置位的那一次则逐队列 `vhost_vdpa_setup_vq_irq`（335）。

驱动侧对地址只做记录。`mlx5_vdpa_set_vq_address`（`mlx5_vnet.c:2452`）把三个地址写进 `mvq->desc_addr`、`device_addr`、`driver_addr`（2470-2472），并置 `MLX5_VIRTQ_MODIFY_MASK_VIRTIO_Q_ADDRS`（2473），此刻并不触碰硬件。真正的下发发生在队列对象的创建或修改命令里：`create_virtqueue`（878）在 `CREATE_GENERAL_OBJECT` 命令的 `virtio_q_context` 中写入 `desc_addr`、`used_addr`、`available_addr`（940-942），`fill_modify_virtqueue_cmd`（1306）在 `MODIFY_GENERAL_OBJECT` 命令中按同样的位掩码改写这三个字段（1331-1334）。于是 guest 递交的 virtqueue 地址被原样编码进硬件队列上下文，设备此后直接以这些地址访问 ring。

地址真正进入硬件有一个明确时机。`dev_add` 阶段的 `setup_vq_resources(ndev, false)`（`mlx5_vnet.c:4004`）只以未填充状态预建队列；待 `VHOST_VDPA_SET_STATUS` 使 `DRIVER_OK` 置位，`mlx5_vdpa_set_status`（3178）再调 `setup_vq_resources(ndev, true)`（3207），后者经 `setup_vq`（1498）最终以 `create_virtqueue(filled=true)` 把 `set_vq_address` 记录的地址写入 `CREATE_GENERAL_OBJECT` 命令。队列深度由 `set_vq_num`（2477）记录，尺寸变化时它置 `ndev->needs_teardown`（2494），`mlx5_vdpa_set_status` 据此先 `teardown_vq_resources` 拆除旧对象、再按新尺寸重建，使对象始终与当下 guest 配置一致；若设备此前已建立（`ndev->setup` 为真），则改走 `resume_vqs`（3201）恢复既有对象而非重建。由此可见，「记录地址」与「硬件可见」分属两个时刻：前者发生在 `VHOST_SET_VRING_ADDR`，后者集中在 `DRIVER_OK` 的这一次切换。除地址外，队列的消费断点同样经记录后下发：`VHOST_SET_VRING_BASE` 调 `mlx5_vdpa_set_vq_state`（2571），把 `last_avail_idx` 写入 `mvq->avail_idx` 与 `used_idx`（2593）并置相应修改位，使队列可在暂停后于同一断点恢复，这正是前述讨论 vDPA 与热迁移的章节所称「状态可导出」在队列层的实现。

这些地址是 guest 视角的地址，而非主机虚拟地址，必须经地址翻译才能落到正确的物理页。mlx5 的做法是内存区（MR）：`create_virtqueue` 在为队列填地址的同时，从 `mvdev->mres` 取对应地址空间的 MR 并把其 mkey 写入 `virtio_q_mkey`（`mlx5_vnet.c:946`），描述符组另有 `desc_group_mkey`（951）。MR 由 vhost-vdpa 上报的 IOTLB 映射建立——`vhost_vdpa_process_iotlb_msg`（`vhost/vdpa.c:1243`）在 `VHOST_IOTLB_UPDATE` 时经 `vhost_vdpa_process_iotlb_update` 落到底层 `vhost_vdpa_map`（992），后者先看 `ops->dma_map`（1006-1007），再对实现了 `set_map` 的设备调 `ops->set_map`（1009-1011），mlx5 侧 `mlx5_vdpa_set_map`（`mlx5_vnet.c:3373`）经 `set_map_data` 创建或更新 MR 并下发 mkey。对于自身不实现 `set_map`/`dma_map` 的设备，vhost-vdpa 改走另一条：`vhost_vdpa_alloc_domain`（`vhost/vdpa.c:1319`）为 `dma_dev` 分配 `iommu_paging_domain` 并 `iommu_attach_device`，由主机 IOMMU 完成 GPA 到 HPA 的翻译。两条路径的共同前提是：guest 内存必须先映射进设备可寻址的空间，硬件才能经该地址直接读写；这也是前述讨论 vDPA 与热迁移的章节强调内存映射须随设备状态一同迁移的原因。

### 1.3 数据面：门铃与中断

地址就位之后，数据面的两类事件——通知设备有新描述符、通知 guest 有完成——都被归结为对门铃与中断的转发，报文本身不经主机软件。

先看 kick。guest 向 virtio 通知寄存器写入队列号，QEMU 以 ioeventfd 接管该写，转发到 vhost 的 kick eventfd；vhost 核心在 `vhost_vring_ioctl` 的 `VHOST_SET_VRING_KICK`（`vhost/vhost.c:2185`）里对该 eventfd 启动 poll（`vhost_poll_start`，2258）。eventfd 就绪后，poll 工作回调 `handle_vq_kick`（`vhost/vdpa.c:166`），后者直接 `ops->kick_vq(v->vdpa, vq - v->vqs)`（173）。落到 mlx5，`mlx5_vdpa_kick_vq`（`mlx5_vnet.c:2428`）对数据队列执行 `iowrite16(idx, ndev->mvdev.res.kick_addr)`（2449）——`kick_addr` 是 `resources.c:280` 对一个 BAR 页 `ioremap` 得到的地址，这次写即向网卡门铃页写入队列索引，硬件据此启动该队列的取描述符与收发。门铃写入前还检查 `mvq->ready`，该标志由 `mlx5_vdpa_set_vq_ready`（2529）维护——`DRIVER_OK` 已置位时，置位动作进一步调 `resume_vq`（2550）把队列推到硬件就绪态，清位则 `suspend_vq`，这一对正是热迁移暂停与恢复时队列状态的切换点。控制队列（CVQ）不走门铃，而是把 `cvq_ent.work` 排入 `mvdev->wq`，由软件经 vringh 处理控制命令。控制队列是这条「不报文搬运」规则之外的特例。

再看完成与中断。硬件在队列上完成一批描述符后触发中断，mlx5 的向量由 `alloc_vector`（`mlx5_vnet.c:1458`）以 `request_irq` 注册 `mlx5_vdpa_int_handler`（1448）；该处理函数调用存放在 `ndev->event_cbs[idx]` 中的回调（`mlx5_vdpa_handle_completions` 在更新 CQ 后同样触发它，511），而这个回调正是 vhost-vdpa 经 `ops->set_vq_cb` 存入的 `vhost_vdpa_virtqueue_cb`（`vhost/vdpa.c:176`），它只做一件事：对 `vq->call_ctx.ctx` 这个 eventfd 执行 `eventfd_signal`。该 eventfd 须先由用户态经 `VHOST_SET_VRING_CALL`（765）交给 vhost-vdpa，未提供时 `vhost_vdpa_setup_vq_irq` 直接返回；提供后，QEMU 又把同一 eventfd 设为 KVM 的 irqfd，于是硬件中断经 MSI-X 抵达 `mlx5_vdpa_int_handler`，最终落到 guest 的中断控制器。

这条中断链还有一条旁路。`vhost_vdpa_setup_vq_irq`（`vhost/vdpa.c:198`）在 `DRIVER_OK` 时为每个队列向 irq bypass 框架注册 producer，`producer.irq` 取自 `ops->get_vq_irq` 返回的硬件中断号；KVM 一侧注册对应的 consumer（`virt/kvm/eventfd.c:449`）。二者配对成功后，硬件中断可绕过 eventfd 唤醒直接注入 guest，省去的正是「中断进入主机、唤醒线程、再转发」的软件环节。无论是否走旁路，完成路径对报文内容都不做搬移，只负责让 guest 看到 used ring 已推进。值得对照的是，kick 方向在本版路径中仍需经 vhost 的 poll 线程写一次门铃，而完成方向可借 irq bypass 完全绕过主机线程；两个方向都不搬运报文，差别仅在事件转发本身是否落在一个内核线程上。

把 kick 与完成合起来看，数据面的一次收发依次经过：guest 写通知 → 门铃 → 硬件读描述符并 DMA 收发到 guest 内存 → 硬件写 used ring 并中断 → guest。除控制队列与配置变更（`vhost_vdpa_config_cb` 经 `v->config_ctx` 通知，`vhost/vdpa.c:187`）外，全程没有 QEMU 或 vhost 线程参与报文搬运。这与 virtio 软件数据面形成对照：后者由 vhost-net 一类后端线程在 guest 与 tap 之间拷贝或转发，每包都要经过主机 CPU；vDPA 把这一步下沉到网卡，内核侧的 `kick_vq` 与中断回调只承担「把一次事件翻译成一次寄存器写或一次 eventfd 信号」的职责。前述讨论 SR-IOV 与 VF 的章节所述「VF 把数据面整体交给硬件」在 vDPA 中取得了一种兼容 virtio 前端的等价形态：同样是硬件直连 guest 内存，只是队列布局由 virtio 规范定义，因而保留了热迁移所需的可暂停、可导出状态。对 guest 而言，通知寄存器与中断的语义与纯 virtio 完全一致，它无从感知后端是软件还是硬件——这种透明性正是同一套设备状态得以在热迁移中前后台交接的基础。

### 1.4 小结

将本章收拢：`vdpa dev add` 经 `vdpa_nl_cmd_dev_add_set_doit` 选中 mgmtdev、调其 `dev_add`，在 mlx5 上落到附着于 SF 辅助设备的 `mlx5_vdpa_dev_add`，经 `vdpa_alloc_device` 与 `_vdpa_register_device` 产出挂在 vDPA 总线上的 vdpa device；`/dev/vhost-vdpa` 的 `VHOST_SET_VRING_*` 与 `VHOST_VDPA_SET_STATUS` 把 guest 的队列地址、数量与就绪状态交到驱动，`mlx5_vdpa_set_vq_address` 仅记录地址，真正的地址、mkey 与队列尺寸在 `create_virtqueue`/`fill_modify_virtqueue_cmd` 中编码进硬件队列对象；门铃由 `kick_vq` 写入 BAR 页，完成由硬件中断经 `set_vq_cb` 注册的回调归结为 eventfd 信号或经 irq bypass 直接注入 guest。内核与 vhost-vdpa 的职责因此严格限于两件事：初始化时建立队列与地址映射，运行时转发通知；数据面的报文始终在硬件与 guest 内存之间流动，不经过主机软件。这正是「前端软件、后端硬件」分工在代码中的确切形态，也解释了 vDPA 何以既能提供接近直通的数据面性能，又能保留 virtio 设备可暂停、可迁移的状态语义。

## 2. 源码：guest RDMA 与 SF 的设备模型

前两章分别跟读了 vDPA 的队列建立与规则卸载，本章换到另外两条线：guest 里的 RDMA 设备从何而来，以及 DPU 上成百上千个轻量函数如何被内核当作设备来管理。前者回答「VF 直通之后，虚拟机里的 `ibv_devinfo` 为什么能看到一块正常的 IB 卡」，后者回答「SF 没有 PCI 配置空间，凭什么能绑定驱动」。以 Linux v6.12 为准，代码取自 `infiniband/hw/mlx5/main.c`、`infiniband/hw/mlx5/ib_rep.c`、`mlx5/core/dev.c`、`mlx5/core/sf/devlink.c` 与 `mlx5/core/sf/dev/`；行号随版本可能变动，定位时以函数名为准。

### 2.1 guest 里的 IB 设备注册

guest 中的 VF 是一个普通 PCI 函数，`mlx5_core` 在 PCI 探测后接管它，但并不直接注册 IB 设备。核心驱动按协议把设备拆成若干辅助设备：`mlx5_register_device`（`dev.c:447`）触发 `mlx5_rescan_drivers_locked`，后者经 `add_drivers`（471）遍历 `mlx5_adev_devices` 表（233）。表中每一项以名字后缀与支持条件描述一种协议设备，例如 `rdma` 的项要求 `mlx5_rdma_supported` 且 `is_ib_enabled` 为真（241-243），另有 `eth`、`eth-rep`、`rdma-rep` 等（244-250）。条件满足时 `add_adev`（300）以 `dev->device` 为父设备创建 `auxiliary_device` 并挂上辅助总线（316-326）。

这张表的下标顺序与支持条件共同决定了机器上会出现哪几种协议设备。数组按以太网、以太网 rep、RDMA、RDMA rep、multiport、vnet、dpll 的顺序排列（`dev.c:237-255`），`add_drivers` 自下标 0 遍历，于是 `eth` 辅设备先于 `rdma` 建出；GID 的地址事件正来自 netdev，这个次序使 `mlx5_ib` 绑定时底层网口已经就绪。条件之间则互相排斥：`is_eth_rep_supported` 要求设备是 eSwitch 管理器且处于 switchdev（`dev.c:43-55`），`mlx5_rdma_supported` 一旦发现 rep 或 multiport 成立便返回假（`dev.c:179-194`）。结果是在 switchdev 模式的 PF 上，普通的 `rdma` 辅设备不出现，由 `rdma-rep` 取代；而在 guest 的 VF 上，这两项前提都不成立，它拿到的是 `eth` 与 `rdma`。guest 看不到 rep 类设备，正因为它不是 eSwitch 的管理者。

mlx5_ib 正是以辅助驱动的身份绑定这块设备。`mlx5r_probe`（`main.c:4972`）从 `mlx5_adev` 取回核心设备指针，先按链路层与 RoCE 状态选配置：以太网链路且未开启 RoCE 时用 `raw_eth_profile`，否则用 `pf_profile`（5008-5011），再 `ib_alloc_device` 并调 `__mlx5_ib_add`（5013）。后者（4670）按配置表的顺序逐个执行 stage，其中注册 IB 设备的是 `MLX5_IB_STAGE_IB_REG`（4748-4750），由 `mlx5_ib_stage_ib_reg_init`（4525）调用 `ib_register_device`（4536），设备名默认 `mlx5_%d`，LAG 场景下为 `mlx5_bond_%d`，父设备取 `mdev->pdev->dev`。端口数取 HCA 的 `num_ports` 与 `num_vhca_ports` 较大者（4985-4986），写入 `phys_port_cnt`（5006）；RoCE 初始化 stage 随后建立端口与 GID 表。

GID 的维护方式值得单独说明，因为它决定 guest 里 RDMA 地址从哪来。RoCE 的 GID 表按端口组织，其中 link-local 项由端口 MAC 生成，全局项则来自绑定到该端口的 netdev 上配置的 IPv4/IPv6 地址。驱动并不主动轮询，而是把地址变化当作 GID 事件处理：`ib_device_ops` 的 `add_gid`/`del_gid` 分别指向 `mlx5_ib_add_gid`（`main.c:658`）与 `mlx5_ib_del_gid`（671），二者最终都经 `set_roce_addr`（618）把地址写入硬件的 RoCE 地址表。该函数按 GID 类型区分 RoCEv1 与 RoCEv2，并在 v2 下依据地址是否为 IPv4-mapped 决定三层类型（630-644），再经 `mlx5_core_roce_gid_set`（`lib/gid.c:117`）把版本、三层类型、MAC、VLAN 与端口号填进 `set_roce_address_in`，以 `MLX5_CMD_OP_SET_ROCE_ADDRESS` 命令（149）提交给硬件。于是，在 guest 里给 VF 的网口配上 IP，一条 RoCE v2 GID 便随之出现，`rdma_cm` 与 `ibv_modify_qp` 用到的地址空间由此建立。这套机制与裸机同源，区别仅在于 guest 的地址事件由 guest 内核处理，宿主不介入。

拆除按相反顺序进行。`delete_drivers`（`dev.c:506`）自数组末尾向前遍历（514），先移除后创建的协议设备：`rdma` 辅设备先于 `eth` 移除，`mlx5_ib` 因此在它所依赖的 netdev 消失之前先注销 IB 设备，端口与 GID 事件不会落到已释放的对象上。是否创建 `rdma` 辅设备还受 devlink 参数 `enable_rdma` 约束，`is_ib_enabled`（196-204）在 `add_drivers` 与 `delete_drivers` 两侧读同一个参数，该参数为 driverinit 类型（`mlx5/core/devlink.c:613`），改动在驱动重载后生效，两侧判断因此不会出现分歧。

对 guest 而言，这条路径的结果与裸机没有区别：`ib_core` 看到一块字段齐全的 IB 设备，端口数、GID 与能力都来自 VF 的 HCA 能力以及它对应的 netdev，应用栈仍是 `rdma-core → ib_core → mlx5_ib → mlx5_core(VF) → 硬件`。差别只在宿主侧：VF 与 eSwitch vport 的绑定、以及该 vport 的转发策略由主机建立（见前述讨论 SR-IOV 与 VF、以及 eSwitch 与 representor 的章节），guest 既不感知 vport，也不参与策略。这正是 VF 直通的含义：数据面入口在 guest 内的驱动，控制面归属留在宿主。

### 2.2 PF 侧的 RDMA representor

switchdev 模式下，宿主还需要一个 RDMA 侧的句柄来观察每个 VF 的 RDMA 端口，这一职责由 RDMA representor 承担。它是一个独立的辅助设备 `mlx5_core.rdma-rep`（`dev.c:249-250`），支持条件为 `is_ib_rep_supported`；绑定后 `mlx5r_rep_probe`（`ib_rep.c:231`）调用 `mlx5_eswitch_register_vport_reps(esw, &rep_ops, REP_IB)`（239）把一组回调注册进 eSwitch。`rep_ops`（189-193）只有三个成员：`load`、`unload` 与 `get_proto_dev`，最后一项即 `mlx5_ib_rep_to_dev`（132），从 `rep->rep_data[REP_IB].priv` 取回对应的 IB 设备。

load 的两种走法决定了 representor 的存在形式。uplink rep 需要独立设备：`mlx5_ib_vport_rep_load`（48）分配 `mlx5_ib_dev`，把 `is_rep` 置真（102），端口数取整个 eSwitch 的 vport 总数（50），以 `raw_eth_profile` 调 `__mlx5_ib_add`（115），得到一个专供 rep 使用的 IB 设备。VF 与 SF 的 rep 不新建设备，走 `mlx5_ib_set_vport_rep`（10-27）：先经 `mlx5_eswitch_uplink_get_proto_dev` 取回 uplink 的 IB 设备（18），把 rep 记到 `port[vport_index]`（22），再用 `ib_device_set_netdev` 把该 IB 端口绑到 VF 的以太 rep netdev（24-26）；`mlx5_ib_get_rep_netdev`（207）取的是 `REP_ETH` 的 proto dev，因此 RDMA 端口与以太 representor 指向同一个 vport。unload 反向清理：先解开 netdev 绑定并清空 `rep_data`，uplink 再拆除专用设备。

由此可见，RDMA representor 不是第二套数据面，而是 uplink IB 设备上的一个附加端口：它的 netdev 指向某个 VF 的以太 rep，上层协议（地址解析、CM 等）据此把这个端口与 vport 对应起来。eth rep 是报文的入口，rdma rep 是同一 vport 在 RDMA 栈里的身份；前者承接改写与转发规则，后者让宿主侧的 RDMA 组件看见「这里有一个 VF 的 RDMA 端口」。两者都不复制 guest 的队列与内存。

这也解释了 switchdev 下主机侧 RDMA 栈的形态：PF 的普通 `rdma` 辅设备被排除，`rdma-rep` 取而代之，宿主得到的是一个由 uplink IB 设备加若干 vport 端口组成的表示层，而非每个 VF 各有一块独立 IB 设备。`mlx5_ib_set_vport_rep` 先把 `port[vport_index].rep` 指向该 rep（`ib_rep.c:22`），再经 `ib_device_set_netdev` 把 IB 端口绑到 VF 的以太 rep 网口（`ib_rep.c:26`）；绑定一旦成立，该端口上的地址事件与 CM 解析就落在 VF 的 netdev 上，而不是物理上联口。因此 `rdma link show` 在宿主侧列出的这些端口，地址与状态取自各自的 vport，队列与完成却共用 uplink HCA 的硬件资源。representor 的定位由此明确：它是一个 vport 在 RDMA 栈中的身份，不是一份独立的数据面。这种共享也决定了它的规模特性：每增加一个 VF 或 SF，宿主侧只多一个 IB 端口和一条 netdev 绑定，不会多出队列、命令通道与中断向量；成百上千个 vport 的 RDMA 表示因此可以挂在同一块 uplink HCA 上。

### 2.3 SF 的设备模型：devlink port → auxiliary device

SF 的设备模型与 VF 完全不同，起点是 devlink。`devlink port add ... flavour pcisf` 进入 `mlx5_devlink_sf_port_new`（`devlink.c:301`），先做属性校验（310）：flavour 必须是 `DEVLINK_PORT_FLAVOUR_PCI_SF`，用户必须给出唯一的 `sfnum`，`pfnum` 必须匹配本设备（269-291）；再确认设备支持 SF 表（314-317）；最后要求 eSwitch 处于 switchdev 模式（319-323），否则直接拒绝。校验通过后 `mlx5_sf_add`（238）先从硬件函数表中分配一个 id（`mlx5_sf_alloc`，247），再调 `mlx5_eswitch_load_sf_vport`（251）在 eSwitch 内登记 devlink port 与该端口的 SF rep（`eswitch.c:1164`，其中 `mlx5_esw_offloads_init_sf_rep` 在 1175），最后使能 vport（1179）。至此控制面的 port 与 rep 就绪，但 SF 的驱动设备尚未出现。

真正的设备在 SF 被激活时由固件事件催生。VHCA 状态通知处理函数 `mlx5_sf_dev_state_change_handler`（`sf/dev/dev.c:156`）在收到 `ACTIVE` 事件（190）时调 `mlx5_sf_dev_add`（89）：构造 `auxiliary_device`，名字取自 `MLX5_SF_DEV_ID_NAME`，父设备为父 PF 的 PCI 设备（111-114），`bar_base_addr` 按 `sf_index` 从父设备的 BAR 表中切出（119），`auxiliary_device_init` 与 `auxiliary_device_add` 把它挂上辅助总线（123、130）。`mlx5_sf_dev_probe`（`sf/dev/driver.c:25`）匹配 `mlx5_core.sf`（120-123），为 SF 新建一个 `mlx5_core_dev`：分配自己的 devlink（32），`bar_addr` 与 `iseg_base` 指向那块 BAR 切片（39-40），`coredev_type` 标为 `MLX5_COREDEV_SF`（41），`parent_mdev` 指回父设备（42）。

初始化分两条路。父设备若是 eSwitch 管理器（`MLX5_ESWITCH_MANAGER` 为真），只做轻量初始化（47-48、71）：核心设备就位，暂不创建协议辅设备。否则走完整 `mlx5_init_one`（73），其末尾的 `mlx5_register_device`（`main.c:1493`）再次触发 `add_drivers`，于是 SF 得到自己的 `eth` 与 `rdma` 辅设备，mlx5e 与 mlx5_ib 以与 PF 完全相同的代码路径绑定，SF 上出现独立网口与 IB 设备。拆除是创建的逆序：`TEARDOWN_REQUEST` 或 `ALLOCATED` 事件调 `mlx5_sf_dev_del`（`sf/dev/dev.c:148`），辅助设备移除时 `mlx5_sf_dev_remove`（`driver.c:92`）释放 devlink 与映射。

状态机因此与设备的存在性一一对应。port new 之后 SF 处于 ALLOCATED：devlink port 与 rep 已在 eSwitch 中，辅助设备尚未创建。`devlink port function set state active` 使能 HCA（`mlx5_sf_activate`，`devlink.c:161`），固件随后的 ACTIVE 事件才创建辅助设备并绑定协议驱动；`state inactive` 则禁用 HCA（190），`TEARDOWN_REQUEST` 事件带走辅助设备，port 退回未激活状态，其配置仍保留。只有 `devlink port del` 才彻底回收：`mlx5_devlink_sf_port_del`（365）调 `mlx5_sf_del`（357），先 `mlx5_eswitch_unload_sf_vport` 撤销 rep 与 vport，再从函数表释放 id。这条「port 生命周期包裹设备生命周期」的设计，使 SF 的创建、上线、下线与删除都能通过 devlink 逐级完成，无需触碰 PCI。

两段式激活并非多余。`port new` 经 `mlx5_sf_hw_table_sf_alloc` 调 `mlx5_cmd_alloc_sf`（`sf/hw_table.c:130`）分配一个处于 `ALLOCATED` 状态的函数号，并登记对应 vport；`state active` 才经 `mlx5_cmd_sf_enable_hca`（`sf/devlink.c:181`）使能 HCA。中间这段窗口允许编排层先把端口声明出来，待实例真正上线再激活，失败时直接删除端口即可，不必回退一轮 PCI 操作。`mlx5_sf_activate` 在使能前还校验 VHCA 状态仍为 `ALLOCATED`（169），已附着则返回 `-EBUSY`，避免对同一函数重复使能；使能成功后状态置为 `ACTIVE`（185），固件事件随即到达。寄存器窗口同样按这片区域划分：`bar_base_addr` 由父设备 BAR 基址加上 `sf_index × sf_bar_length` 得到（`sf/dev/dev.c:119`），探测时 `bar_addr` 与 `iseg_base` 同置为该地址（`sf/dev/driver.c:39-40`），初始化使用独立的 `MLX5_SF_PROF` 配置（50，宏见 `mlx5_core.h:177`）。SF 因此没有独立配置空间，却有一块可寻址的寄存器窗口与自己的 profile，足以按完整设备走完初始化。

与 VF 对照，差别在「函数从哪来」。VF 的函数由 PCIe 配置空间中的 SR-IOV capability 描述，数量在使能时固定，宿主须经 PCI 枚举与 rescan 才能看到；SF 的函数由固件在设备内部创建，没有 BDF，也不占 PCI 配置空间，宿主通过 devlink port 声明它、通过辅助总线绑定驱动，BAR 则从父设备已映射的 BAR 中按索引切片（119）。因此 SF 的创建是纯控制面操作，数量由设备能力（`mlx5_sf_max_functions`）而非 PCIe 结构限定，这正是 DPU 能承载大量轻量函数的结构原因。前述讨论 DPU 与 SF 的章节所述「用 devlink 管理函数生命周期」，在代码里就是这条 port new → 固件激活 → VHCA 事件 → 辅助设备 → 协议驱动绑定的链条。

### 2.4 小结

收拢本章：guest 里的 RDMA 是 VF 直通在 RDMA 上的直接应用——VF 作为 PCI 函数被 guest 的 `mlx5_core` 接管，核心按协议创建辅助设备，`mlx5_ib` 经 stage 表注册出一块与裸机无异的 IB 设备，端口与 GID 取自 VF 的 netdev；宿主不参与其数据面，只经 eSwitch vport 决定流量去向。RDMA representor 把同一 vport 在宿主 RDMA 栈里表示成 uplink 设备的一个端口，供上层观察与引导，但它不搬运报文。SF 则把设备模型从 PCI 搬到 devlink 与辅助总线：devlink 声明函数、固件负责激活、辅助设备承载驱动、BAR 切片代替独立 BAR，从而摆脱了 SR-IOV 的固定函数数与枚举成本。

三条线共同的判据仍是控制权：guest 拥有 RDMA 数据面的队列与内存，宿主保留函数的创建、绑定与转发策略。SF 只是把「函数」这一层的创建方式，从硬件的静态划分改为软件的按需声明——形态不同，分工未变。

