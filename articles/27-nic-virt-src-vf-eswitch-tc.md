# 从 SR-IOV 到 vDPA（四·源码）：VF 使能、eSwitch 切换与 TC 卸载

> 原理篇到此结束。从本篇起进入源码篇，逐章跟读 mlx5_core 对应路径，把前面的机制落到代码（以 Linux v6.12 为准）。本篇覆盖三条调用链：VF 如何从 sysfs 一路使能、eSwitch 如何在模式间切换并注册 representor、TC flower 规则如何被解析并下发到硬件流表。

## 1. 源码：VF 使能与生命周期

原理篇讨论 VF 直通时指出，创建与管理 VF 的始终是主机侧 PF 驱动，guest 内的驱动只负责操作这一个功能。本章下沉到源码，沿 `mlx5_core` 驱动跟读这条分工在内核中的落点：主机写 sysfs 后如何进入驱动回调，PF 驱动如何备好资源并触发 VF 枚举，关闭时按什么顺序拆解，以及 VF 在 guest 内加载时如何识别自身身份、避免重复 PF 的切分职责。以下以 Linux v6.12 为准，代码取自 `drivers/net/ethernet/mellanox/mlx5/core/sriov.c`、`main.c` 与 `drivers/pci/iov.c`；行号随版本可能变动，定位时应以函数名为准。

### 1.1 从 sysfs 到 sriov_configure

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

### 1.2 VF 使能流程

![VF 使能调用链](../images/24-nic-virt-code-vf.png)

使能分为设备侧与 PCI 侧两段，由 `mlx5_sriov_enable`（`sriov.c:179`，static）串起。它先取 devlink 锁，调用 `mlx5_device_enable_sriov` 完成设备侧的 VF 准备（186），随即释放锁（188），再在锁外调用 `pci_enable_sriov` 触发 PCI 层的枚举（193）——devlink 锁只保护设备侧准备，并不覆盖 `pci_enable_sriov`。两段的顺序不能颠倒：设备侧要先把 VF 在硬件中使能、备好资源，PCI 层才能把它们作为功能实例呈现到总线上。

设备侧的工作在 `mlx5_device_enable_sriov`（`sriov.c:72`）中完成。它首先调用 `mlx5_eswitch_enable` 打开 eSwitch、为 `num_vfs` 个 VF 建立转发上下文（78）；随后逐个 VF 循环：先经 blocking notifier 发出 `MLX5_PF_NOTIFY_ENABLE_VF` 通知（90），再调用 `mlx5_core_enable_hca(dev, vf + 1)` 使能该 VF 的 HCA 功能（92），设置其 MSI-X 向量数（98），标记 `vfs_ctx[vf].enabled`（106）；对 IB 端口类型的设备，还需借 `sriov_restore_guids` 恢复该 VF 的 GUID 与策略（111）。这些步骤失败时以 `continue` 跳过单个 VF 并告警，而非让整个使能失败。

这一步准备的资源可分三类。其一是 eSwitch 侧：每个 VF 需要一个 vport 与转发上下文，由 `mlx5_eswitch_enable` 一并建立，这是 VF 日后能接入硬件交换、被 representor 管理的前提。其二是功能侧：每个 VF 的 HCA 需经 `mlx5_core_enable_hca` 单独使能并分配 MSI-X 向量，二者决定了 VF 能否上报中断、能否被驱动正常使用。其三是身份侧：对 IB 端口，VF 的 GUID 与状态策略需从保存的 `vfs_ctx` 中恢复，使其在子网中拥有稳定的标识。三者都落在设备内部、靠固件命令完成，因此在 PCI 枚举之前必须先做好。

设备侧就绪后，`mlx5_sriov_enable` 调用 `pci_enable_sriov(pdev, num_vfs)`（`sriov.c:193`）。这一层进入 PCI 核心的 `sriov_enable`（`iov.c:597`）：它核对 `num_VFs` 是否已使能（612），读取 InitialVFs 并校验请求数量不超过 TotalVFs 与 InitialVFs 的约束（615-622），确认 IOV BAR 资源数量与记录一致（631），检查末个 VF 的 BDF 是否落在总线号范围内（636），再经 `pci_enable_resources` 使能 IOV BAR 资源（643）。

参数校验的核心是数量边界。`sriov_enable` 读取设备报告的 InitialVFs，要求请求数量不超过 TotalVFs；在不支持 VF Migration 能力的情况下，请求数量还不得超过 InitialVFs（615-622）。这一约束的用意在于：TotalVFs 是硬件的理论上限，而 InitialVFs 是复位后默认可用的数量，超出 InitialVFs 的 VF 需要额外的迁移或重配置支持才能启用。数量合法之后，核心还要确认 BAR 资源足够——`nres` 与 `iov->nres` 不一致即判定 IOV BAR 未全部就绪并返回 `-ENOMEM`（631-634），因为每个 VF 的 BAR 窗口都要系统预留地址空间。

校验通过后，核心写 NumVFs（675），置位 Control 中的 VF Enable 与 VF MSE（676-680），调用 `sriov_add_vfs` 为每个 VF 建立 `pci_dev`（682）——这一步即按 First VF Offset 与 VF Stride 推算出各 VF 的 BDF，创建 virtfn 并登记其 physfn，VF 由此出现在总线上。VF 并不需要一套全新的地址规划：它的 BAR 尺寸由 PF 的 SR-IOV Capability 中 VF BAR0-5 字段给出，核心据此为每个 VF 分配窗口，这正是原理篇所说「VF 自身不具备配置地址资源的能力」在代码中的体现。最后发出 `KOBJ_CHANGE` uevent 并记录 `num_VFs`（686-687）。

失败的回滚按层展开。若 `pci_enable_sriov` 返回错误，`mlx5_sriov_enable` 立即调用 `mlx5_device_disable_sriov(dev, num_vfs, true, true)`（196）撤销先前的设备侧准备。若失败发生在 PCI 核心内部（例如 `pcibios_sriov_enable` 或 `sriov_add_vfs`），`sriov_enable` 跳到 `err_pcibios` 标签，清除 VF Enable 与 MSE 位并回写 Control（692-696），调用 `pcibios_sriov_disable`，最后把 NumVFs 复位为 0（703）。两层各自的回滚保证失败后不残留半个使能状态。

### 1.3 VF 关闭与回退

关闭由 `mlx5_sriov_disable`（`sriov.c:201`）承担，其顺序与使能相反：先做 PCI 层停用，再做设备层拆解。函数开头即调用 `pci_disable_sriov(pdev)`（207），再取 devlink 锁调用 `mlx5_device_disable_sriov`（209）。PF 驱动卸载时也走同一函数，`remove_one` 在拆除设备前先调用 `mlx5_sriov_disable(pdev, false)`（`main.c:2015`），参数 `false` 表明这不是调整数量，而是整体卸载。

PCI 层的 `pci_disable_sriov`（`iov.c:1083`）进入 `sriov_disable`（716）：先经 `sriov_del_vfs` 逐个移除 VF 的 `pci_dev`（723），使系统不再持有这些功能实例；随后清除 VF Enable 与 MSE 位并回写 Control（724-728），`ssleep(1)` 给硬件一个稳定的窗口，再调用 `pcibios_sriov_disable`，最后把 `num_VFs` 与 NumVFs 归零（735-736）。

设备层的 `mlx5_device_disable_sriov`（`sriov.c:126`）从最后一个 VF 倒序循环（134）：对每个已使能的 VF 先发出 `MLX5_PF_NOTIFY_DISABLE_VF` 通知（140），再调用 `mlx5_core_disable_hca(dev, vf + 1)` 停用其 HCA 功能（142），清 `vfs_ctx[vf].enabled`（147）；随后 `mlx5_eswitch_disable_sriov` 拆除 eSwitch 的 VF 上下文（150）。收尾阶段尤其关键：它调用 `mlx5_wait_for_pages` 等待 VF 占用的内存页被回收（168、175），若超时则告警。这一等待依据设备内部按功能维护的页计数器（`page_counters`）判断资源是否已归还，代码分别针对 `MLX5_EC_VF` 与 `MLX5_VF` 两类计数等待（168、175），并在 ECPF 场景下跳过对 host VF 页的等待（172）。它构成关闭顺序中「先停访问、后放资源」的技术保证：仅停用 HCA 并不等于硬件已释放全部内存，必须确认在途页回收完毕，PF 才可以安全地把这些资源交还系统或重新分配。

两段的先后正是为了避免在途访问与悬挂引用。PCI 层先移除 VF 设备，此后没有新的 MMIO 与 DMA 能指向这些功能，绑定到 VF 的驱动也随之解绑；设备层再停用 HCA 并等待页回收，确保硬件侧不再有未完成的请求指向即将释放的资源。若反过来先拆设备层、再撤 PCI 层，VF 设备在此期间仍可能被访问，落到已失效的硬件上下文之上。这与规范要求的「修改 NumVFs 前先清 VF Enable、先停访问再改配置」一脉相承。使能与停用因此构成一对对称的逆序：使能是设备侧先备资源、PCI 层后枚举；停用是 PCI 层先撤设备、设备侧后清资源。

还有一条与驱动重载相关的路径值得区分：它针对的是复位、错误恢复、devlink reload、suspend 等**保留 PCI 层 VF** 的重载，而非完整卸载。完整 unbind 时，`remove_one` 先调用 `mlx5_sriov_disable(pdev, false)`（`main.c:2015`），其中的 `pci_disable_sriov` 会连同 PCI 层的 VF 一起撤除（见 7.3）。而上述重载路径只重载驱动、保留 PCI 层 VF：此时 `mlx5_load`（由 `mlx5_load_one` 经 `mlx5_load_one_devl_locked` 调用）在 `main.c:1406` 调用 `mlx5_sriov_attach`，后者在 `mlx5_core_is_pf` 为真且 `pci_num_vf` 非零时（`sriov.c:257`）重新执行设备侧使能（`sriov.c:255-261`），把已存在的 VF 在硬件中重新建立；对应的 `mlx5_unload` 调用 `mlx5_sriov_detach`（`main.c:1454`），仅做设备侧拆解而不触碰 PCI 层（`sriov.c:264-270`）。attach/detach 与 enable/disable 的分工由此清晰：前者服务于保留 PCI 层 VF 的驱动重载（复位、恢复、reload、suspend），后者服务于 sysfs 上对 VF 数量的增减、连 PCI 层一并处理。

### 1.4 guest 侧的 VF probe

VF 经 VFIO 直通给 guest 后，guest 内核在总线枚举时看到的是一个普通的 PCIe 功能，按其 device ID 匹配驱动并调用 probe。`mlx5` 的 `probe_one`（`main.c:1949`）在初始化时先判定身份：设备 ID 表为每个 VF 型号带上 `MLX5_PCI_DEV_IS_VF` 标志（例如 `main.c:2227` 起的各 VF 条目），`probe_one` 据此写入 `coredev_type`：

```c
dev->coredev_type = id->driver_data & MLX5_PCI_DEV_IS_VF ?
		 MLX5_COREDEV_VF : MLX5_COREDEV_PF;
```

（`main.c:1965-1966`）这一字段随后由 `mlx5_core_is_vf` 判定——它只比较 `coredev_type` 是否等于 `MLX5_COREDEV_VF`（`driver.h:1231`）；与之对应的 `mlx5_core_is_pf` 则比较是否为 `MLX5_COREDEV_PF`（`driver.h:1226`）。后续初始化据此分岔。

最直接的分岔落在 SR-IOV 相关路径上。`mlx5_sriov_init`（`sriov.c:295`）开头即判断 `if (!mlx5_core_is_pf(dev)) return 0;`（301-302），VF 因此不分配 `vfs_ctx`、不建立 notifier 链——它没有 VF 可供切分，自然不承担 PF 的切分职责。`mlx5_sriov_attach`（`sriov.c:255`）同样对非 PF 直接返回 0（257-258），于是 VF 不会执行 `mlx5_device_enable_sriov` 这条设备侧使能路径。guest 内的 VF 实例继续完成自身的设备注册：映射 BAR、建立与硬件对话所需的基础设施并向上注册（以太网与 RDMA 侧的具体注册留待后续章节），但整个过程不触及创建与切分 VF 的那部分逻辑。

需要说明的是，VF 侧仍拥有自己的命令接口与事件队列，初始化时据此与固件交互，这也是它能独立映射 BAR、注册网口与 RDMA 设备的原因；但这套接口只够它管理自身。凡触及端口配置、全局资源或 eSwitch 的操作，仍须由 PF 侧代为完成，VF 拿到的是「操作自己这一份」的权限，而非「管理整张卡」的权限。当 VF 被复位或从 guest 中移除时，`mlx5_core` 按与 probe 相反的顺序拆除，注销它曾向以太网与 RDMA 子系统注册的实体，其生命周期始终系于 PF。

这一分岔正是原理篇所述分工在代码里的体现：VF 驱动是一个「使用者」而非「管理者」。它按自身的 device ID 加载，走的是与 PF 相同的驱动、不同的初始化分支；能操作的范围限于这一个功能，既无法创建下一层 VF，也无法配置其他功能的资源。凡涉及较高权限、影响全局的操作仍要经 PF 侧转交，因此 PF 驱动的存在是 VF 可用的前提——这与关闭时 VF 随 PF 一起拆除的现象互为表里。

### 1.5 小结

把这一章收拢：VF 的创建、使能与关闭全部由主机侧 PF 驱动完成——sysfs 写入经 PCI 核心交给 `mlx5_core_sriov_configure`，使能时先备好设备侧资源再调 `pci_enable_sriov` 枚举 VF，关闭时先撤 PCI 层设备、再清设备侧资源并等待页回收。guest 内的 `mlx5_core` 只是在 probe 时由 `mlx5_core_is_vf` 识别出自己是 VF，走一条跳过切分职责的初始化分支，获得对单个功能的使用权。创建与控制始终留在 PF 侧，guest 仅获得使用权，这正是 VF 直通把数据面交给 guest、把管控留在主机的源码依据，也与前面原理篇对 VF 直通的划分相呼应。

## 2. 源码：eSwitch 模式切换与 representor 注册

前述讨论 eSwitch 与 representor 的章节说明，模式切换改变的是转发决策的归属：legacy 由硬件按默认规则转发，switchdev 把策略交给主机软件。本章沿 `mlx5_core` 跟读这一划分在内核中的落点：一条 devlink 命令如何进入驱动，切换时为何要先拆旧模式再建新模式，以及 representor 在何处被注册、如何与 vport 绑定。先交代一处与旧版本不同之处：v6.12 中并不存在 `mlx5_eswitch_mode_set` 这一函数，devlink 的 ops 仍在 `devlink.c` 的 `mlx5_devlink_ops` 中登记 `.eswitch_mode_set = mlx5_devlink_eswitch_mode_set`（`devlink.c:321`），但函数体位于 `eswitch_offloads.c`（`eswitch_offloads.c:3734`），由它直接编排「关旧模式、开新模式」，再分别落到 `mlx5_eswitch_disable_locked` 与 `esw_offloads_start`/`esw_offloads_stop`。以下以 Linux v6.12 为准，代码取自 `devlink.c`、`dev.c`、`eswitch.c`、`eswitch_offloads.c`、`en_rep.c`、`esw/legacy.c`、`esw/devlink_port.c` 与 `sf/devlink.c`；行号随版本可能变动，定位时应以函数名为准。

### 2.1 从 devlink 到驱动的模式切换

![eSwitch 模式切换与 representor 注册调用链](../images/24-nic-virt-code-rep.png)

`devlink dev eswitch set pci/<BDF> mode switchdev` 由 devlink 的 generic netlink 接口接收，核心按 devlink 实例找到驱动注册的 `devlink_ops`，调用其中的 `eswitch_mode_set`。mlx5 的挂接点在 `mlx5_devlink_ops`（`devlink.c:321`），函数体为 `mlx5_devlink_eswitch_mode_set`（`eswitch_offloads.c:3734`）。

进入函数后先做参数与环境校验。固件正在复位时拒绝并返回 `-EBUSY`（3745-3748），因为此时设备状态不可依赖；`esw_mode_from_devlink`（3628）把 devlink 的 `DEVLINK_ESWITCH_MODE_LEGACY` 与 `DEVLINK_ESWITCH_MODE_SWITCHDEV` 映射为内部的 `MLX5_ESWITCH_LEGACY` 与 `MLX5_ESWITCH_OFFLOADS`，其余取值返回 `-EINVAL`（3750-3751）；Socket Direct 多 PF 形态下禁止切到 switchdev（3753-3757），此时 uplink 由多个 PF 共享，rep 语义不成立。随后先 `mlx5_lag_disable_change` 停掉 LAG 变更（3759），再 `mlx5_esw_try_lock` 尝试独占 eSwitch（3760），失败返回负值：锁已被占用或正在切换时为 `-EINVAL`，用户计数非零时为 `-EBUSY`；若目标模式与当前一致则直接返回（3768）；有 IPsec SA 或策略占用（`num_block_mode` 非零）时拒绝（3771-3776）。

校验通过后，函数先把目标模式写进 `MLX5_PRIV_FLAGS_SWITCH_LEGACY` 标志：切 legacy 置位、切 offloads 清除（3781-3784）。该标志并不决定 eSwitch 的实际模式，而是告诉 rep 卸载路径「这是模式切换、不是驱动卸载」——`mlx5e_vport_uplink_rep_unload` 据此决定是否注销 uplink netdev（`en_rep.c:1536`）。接着无条件调用 `mlx5_eswitch_disable_locked` 拆除旧模式（3785），再按目标分派：switchdev 走 `esw_offloads_start`（3793），legacy 走 `esw_offloads_stop` 并 `mlx5_rescan_drivers`（3795-3796）。这里用的是 `_locked` 变体而非 `mlx5_eswitch_disable`：后者在拆除后会把 `esw->mode` 置为 legacy（`eswitch.c:1662-1671`），而模式切换需要由 start/stop 自己设定新模式，不能先被改写；LAG 的停与启也由本函数成对完成（3759、`enable_lag` 标签 3806-3807）。

`mlx5_esw_try_lock`（定义见 `eswitch.c:2334-2346`）的返回值兼作「取锁结果」与「当前模式」：它取 eSwitch 的 `mode_lock` 写锁，成功时返回 `esw->mode`，失败返回负值（3760-3765）。取到锁后函数把 `eswitch_operation_in_progress` 置真并释放写锁（3778-3779），使耗时的拆除与重建不再持有 `mode_lock`，同时让其它配置路径依据该标记避让；重建结束再取锁清标记（3801-3803），最后经 `enable_lag` 恢复 LAG。目标模式与当前相同时之所以直接返回（3768），是为了让重复执行同一条命令保持幂等，也避免一次无意义的流量中断。

两种模式对驱动的意义，一在 rep 是否注册，一在转发策略由谁决定，后者落到代码上即 legacy FDB 与 offloads FDB 两套对象。legacy 下 `esw_legacy_enable`（`esw/legacy.c:218`）建立固定的 legacy 表并按默认规则启用各 vport；switchdev 下 `esw_offloads_enable`（`eswitch_offloads.c:3517`）建立卸载用的 FDB、steering 与代表各 vport 的 rep。rep 只在 switchdev 存在还体现在设备模型层：`eth-rep` auxiliary device 的支持判定 `is_eth_rep_supported` 要求 `is_mdev_switchdev_mode` 为真（`dev.c:43-54`、`include/linux/mlx5/eswitch.h:211`），因此只有 switchdev 下才会生成该 aux device 并绑定 `mlx5e_rep` 驱动，legacy 下 rep 驱动根本不出现。就连 vport 的链路状态也随模式易主：legacy 把它置为 `AUTO`，由硬件按默认规则决定（`esw/legacy.c:228-229`）；offloads 把它置为 `DOWN`，由 rep 在 `ndo_open` 时把 vport 的 admin state 置为 UP 并打开 carrier（`eswitch_offloads.c:3560-3564`、`en_rep.c:688-692`）。驱动职责的差异由此落到实体上：legacy 只准备 vport 与默认表，switchdev 额外注册 rep，把策略与链路状态的控制入口一并交给主机软件。

### 2.2 先关旧模式，再开新模式

`mlx5_eswitch_disable_locked`（`eswitch.c:1633`）先向 eSwitch 的使用者发出「即将离开」通知（1640），再注销 EQ notifier 与事件处理器（1642-1643），保证拆除过程中不再收到 vport 事件。若 FDB 已建立，清标志后按 `esw->mode` 调用 `esw_offloads_disable` 或 `esw_legacy_disable`（1649-1655），最后销毁 rate node（1658-1659）。注意此时 `esw->mode` 仍是旧值，因为新模式要等 start/stop 才写入，所以这里拆除的正是旧模式的对象。offloads 分支的 `esw_offloads_disable`（`eswitch_offloads.c:3616`）顺序为：先 `mlx5_eswitch_disable_pf_vf_vports` 逐个卸载 PF、VF、EC-VF vport 的 rep 并停用 vport，再卸载 uplink rep（3618-3619），随后撤 vport metadata、销毁 steering 表、释放映射与 metadata、停用 RoCE（3620-3624）。也就是说，VF 与 uplink 的 representor netdev 在切模式的第一步就被注销，规则所依附的 steering 表随后整体销毁；这正是前述讨论 eSwitch 的章节所说「切换会打断在途流量」的源码依据。在单个 vport 上，`mlx5_eswitch_unload_vport` 同样是先 `mlx5_esw_offloads_unload_rep` 再 `mlx5_esw_vport_disable`（`eswitch.c:1122-1126`），先摘 netdev、后关 vport，避免规则仍指向一个正在关闭的 vport，这也与注册时先开 vport、再建 rep 的顺序相反。

legacy 一侧的拆除由 `esw_legacy_disable`（`esw/legacy.c:237`）完成：先 `mlx5_eswitch_disable_pf_vf_vports` 关掉 PF 与各 VF 的 vport，再删除 `mc_promisc` 相关的 uplink 规则与 VEPA 规则，最后销毁 legacy FDB 与 legacy 表（241-247）。两条分支的共同点是先撤外部可见的接口（rep netdev 或 vport），再销毁内部表结构，顺序与注册相反。

拆除完成后才开新模式。switchdev 分支先检查是否有活跃的 devlink trap，有则拒绝（3787-3792），再进 `esw_offloads_start`（2333）：它先把 `esw->mode` 置为 `MLX5_ESWITCH_OFFLOADS`（2338），再调 `mlx5_eswitch_enable_locked`（2339）。后者在 FDB 能力校验、ACL namespace 初始化与 VF 数量更新之后按模式分派；offloads 分支先 `mlx5_rescan_drivers`（`eswitch.c:1512`）按新模式增减 aux device，创建（或重建）`eth-rep` 并让 `mlx5e_rep_probe` 注册 rep ops，再调用 `esw_offloads_enable`（1513）。`esw_offloads_enable`（`eswitch_offloads.c:3517`）依次启用 RoCE、初始化 metadata、建立 steering，再把各 VF vport 的 link state 置为 down（3560-3564），随后加载 uplink rep（3566-3567，源码注释要求它必须先加载），最后 `mlx5_eswitch_enable_pf_vf_vports` 加载 PF 与各 VF 的 vport 及 rep（3571）。

不能原地切换，原因在对象依赖。rep 是 offloads 模式的产物，legacy 下不存在；steering 表、vport metadata 与 RoCE 状态都绑定在 offloads 模式上；vport 在两种模式下的事件集也不同，legacy 用 `MLX5_LEGACY_SRIOV_VPORT_EVENTS`，offloads 用 `MLX5_VPORT_UC_ADDR_CHANGE`。这些对象无法在保留旧模式的前提下逐项改写，只能整体拆除再按新模式的依赖顺序重建。

失败回退按层展开。`esw_offloads_start` 若 `mlx5_eswitch_enable_locked` 失败，把 `esw->mode` 退回 legacy 并 `mlx5_rescan_drivers` 撤掉刚建的 rep aux device，然后返回错误（2340-2345）；`enable_locked` 自身在失败时注销 notifier 并清理 ACL namespace（`eswitch.c:1531-1534`）；`esw_offloads_enable` 的各个 `err_*` 标签则按相反顺序撤销 steering、metadata 与 RoCE（3577 起）。需要说明的是，这条回退只把 `esw->mode` 改回 legacy 并移除 rep，并不重建 legacy FDB——旧表已在 `disable_locked` 中拆除。因此 switchdev 失败后设备处于 legacy 模式但转发并未恢复，需重新下发模式设置或重载驱动；回退保证的是不停留在 offloads 的半建状态，而非转发不中断。反向切回 legacy 由 `esw_offloads_stop`（3596）负责：先把 `esw->mode` 置为 legacy（3601）；若本机不是 PF 或未启用 SR-IOV，则无需 legacy FDB，直接返回（3606-3607）；否则以 `MLX5_ESWITCH_IGNORE_NUM_VFS` 调 `enable_locked` 重建 legacy 表（3609）。返回后 devlink 侧再 `mlx5_rescan_drivers`（3796），删除 `eth-rep` aux device、解绑 rep 驱动。可见「关」与「开」并非对称的两个函数，而是一条依次执行的流水线：先由 `_locked` 拆除旧对象，再由 start/stop 建立新对象，失败则把模式字段回落到 legacy。

这与 VF 使能时走的入口需区分开。`mlx5_eswitch_enable`（`eswitch.c:1545`）供 VF 数量变化与驱动加载调用：FDB 尚未建立时它才走完整的 `enable_locked`，已建立时只按增量 `mlx5_eswitch_load_vf_vports` 增减 VF vport（1564-1577），并不重建整张表。模式切换要换掉的是整套对象，不能走增量路径，因此 devlink 回调直接使用 `_locked` 与 offloads 的 start/stop。

### 2.3 representor 的注册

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

### 2.4 小结

模式切换改变的是控制权归属，而非数据路径本身。legacy 下 `esw_legacy_enable` 建一套默认 FDB，vport 按硬件默认规则转发，rep 的初始化与加载都被模式判断提前挡掉；switchdev 下驱动重建 offloads FDB 与 steering，注册 uplink、VF、SF 的 rep，把每个 rep 绑定到 vport 与 devlink port，策略入口由此交给 `tc` 与 OVS。切换之所以要「先关后开」，是因为两种模式的对象集与依赖不同，必须整体拆除再按顺序重建，失败则把模式字段回落到 legacy，转发需重新使能方才恢复。驱动在这条链条上只负责执行：策略由主机软件写入 rep，驱动把它翻译为硬件流表，转发仍在硬件内完成。这与前述讨论 eSwitch 与 representor 的章节对控制权归属的划分一致，也为随后讲规则卸载的一章留下接口——rep 提供了入口，规则如何被翻译与装入设备，是下一章的内容。

## 3. 源码：TC flower 规则卸载

前述讨论 eSwitch 与 representor 的章节交代了规则入口：rep 是一个普通 netdev，其 `ndo_setup_tc` 指向 `mlx5e_rep_setup_tc`，规则从此进入驱动。本章沿一条 `tc filter add dev <rep> ingress ... flower ... action ...` 跟读规则从 tc 分类器到固件流表项的全过程，并在末尾交代未命中报文的去向。以 Linux v6.12 为准，代码取自 `en_tc.c`、`en/rep/tc.c`、`eswitch_offloads.c`、`fs_core.c` 与 `fs_cmd.c`；行号随版本可能变动，定位时以函数名为准。

### 3.1 从 tc flower 到驱动回调

![TC flower 卸载调用链](../images/24-nic-virt-code-tc.png)

tc 用户态把命令编码为 netlink 消息，内核的 flower 分类器（`net/sched/cls_flower.c`）据此构造 `flow_cls_offload`，再经 `tcf_block` 对该网口调用 `ndo_setup_tc`，类型为 `TC_SETUP_BLOCK`。对 representor 而言，`ndo_setup_tc` 即 `mlx5e_rep_setup_tc`（`en_rep.c:804` 登记，函数定义见 `en/rep/tc.c:247`）。它先把 `f->unlocked_driver_cb` 置真，再对 `TC_SETUP_BLOCK` 调 `flow_block_cb_setup_simple`，把 `mlx5e_rep_setup_tc_cb`（`en/rep/tc.c:181`）登记为块回调；真正下发规则时，块回调收到 `TC_SETUP_CLSFLOWER`，转调 `mlx5e_rep_setup_tc_cls_flower`（`en/rep/tc.c:132`），在 `FLOW_CLS_REPLACE` 分支进入 `mlx5e_configure_flower`（`en_tc.c:4813`）。

这条入口的 flags 在 rep 侧被固定为 `INGRESS | ESW_OFFLOAD`（`en/rep/tc.c:184`）。原因在方向语义：rep 是 vport 在主机侧的句柄，挂在 rep 入口方向的规则，匹配的是从该 vport 送入 eSwitch 的报文；对 VF rep 而言，就是 guest 由该 VF 发出的上行流量。驱动据此把规则归入 eSwitch 的 tc 表（`get_tc_ht` 在 `ESW_OFFLOAD` 下返回 `rpriv->tc_ht`），并在 `mlx5e_tc_add_flow`（`en_tc.c:4738`）中按 `esw->mode` 分派：switchdev 走 `mlx5e_add_fdb_flow`，否则只作普通网卡的 NIC 卸载（4752-4757）。因此能走到 FDB 的，是 switchdev 下的 rep 规则，这与前述讨论 eSwitch 与 representor 的章节「在 rep 上挂规则即向对应 vport 下发策略」一致。规则最终匹配的源端口，在下发表内由 `mlx5_eswitch_set_rule_source_port`（`eswitch_offloads.c:123`）写入 `in_rep->vport`，方向语义由此落成硬件匹配键。需要说明的是，源端口并非用户可填的 flower 字段，用户侧的匹配键只描述报文本身的特征，源 vport 由驱动依据规则挂在哪个 rep 上补入。

块回调这一层还解释了规则为何按 block 而非按单个网口下发：当多个 rep（例如 LAG 的两个成员）共享同一个 tc block 时，同一条规则会被逐一投递给每个回调，同一 cookie 因而可能被多次提交。`mlx5e_configure_flower` 因此先以 cookie 查重，再通过 `is_flow_rule_duplicate_allowed` 容许非 uplink rep 的重复规则各自记录源网口（4861-4862），既避免重复落表，又保留了每个源设备各一份的语义。块回调只在 block 绑定到该 rep 时建立、解绑时撤销，规则的下发与清理都发生在绑定有效期内。规则的生命周期也系于此：删除走 `mlx5e_delete_flower`，统计走 `mlx5e_stats_flower`，三者以同一 cookie 在 `rpriv->tc_ht` 中定位同一条 flow，软件侧因此始终握有已下发规则的索引。

### 3.2 解析与组织 flow

`mlx5e_configure_flower` 先做外围把关：取 eSwitch 引用（4822）、按 IPsec 与 tc 的互斥关系加锁（4825），再以 cookie 在 tc 表内查重（4832），重复则不重复下发；通过后调 `mlx5e_tc_add_flow`，最终进入 `__mlx5e_add_fdb_flow`（4521）。这一层做三件事。

其一是分配两侧表示。`mlx5e_alloc_flow` 建立 `mlx5e_tc_flow`（软件侧 flow 句柄）与 `mlx5_flow_attr`（下发用属性）；`mlx5e_flow_esw_attr_init` 记录 ingress 侧的 rep 与设备（`esw_attr->in_rep`、`in_mdev`），并选定计数设备。命名空间此时已经确定为 FDB：`mlx5e_get_flow_namespace`（`en_tc.c:635`）对 eswitch flow 返回 `MLX5_FLOW_NAMESPACE_FDB`，之后的匹配键与动作都按 FDB 编码。

其二是解析匹配键。`parse_cls_flower`（3150）把 flower 的匹配字段逐项翻译进 `mlx5_flow_spec` 的匹配值与掩码——MAC、以太类型、VLAN、IPv4/IPv6、传输层端口、隧道内外层等——同时得到 outer/inner 两层匹配深度。匹配键之外，conntrack 相关的匹配由 `mlx5_tc_ct_match_add` 补充。

其三是解析动作。`parse_tc_fdb_actions`（4266）先 `flow_action_supported` 校验动作集合，再 `parse_tc_actions` 把每个动作翻译为硬件动作与目的端口：`mirred` redirect 落成目的 vport 或转发表，drop、VLAN、封装/解封装、改写、计数等分别置位 `attr->action` 或对应字段。随后校验内部端口（OVS）规则的目的数量限制，并由 `actions_match_supported` 最终裁定是否可卸载。至此一条规则被拆成「匹配键 + 动作 + 目的」三段，分别存进 spec 与 attr。

匹配键与动作之外，还有一层来源校验。`parse_cls_flower` 在 eswitch flow 上取出 `rpriv->rep`，若非 uplink rep 且 eSwitch 设置了 inline 模式，则要求匹配深度不低于该模式，否则拒绝（3175-3181）——因为 VF 的 vport 无法在硬件内补齐更深的解析，规则要么在入口处一次解析到位，要么只能退回软件。这一限制约束的是「这条规则能否在本 vport 上真正于硬件生效」，与动作是否合法是两重独立的校验。

回到 `mlx5e_tc_add_fdb_flow`（1903），它做命名空间与优先级的边界检查：chain 与 prio 必须落在 esw chains 支持的范围内（`mlx5_chains_get_chain_range`、`mlx5_chains_get_prio_range`），越界返回 `-EOPNOTSUPP`；再处理隧道解封装、OVS 内部端口等特殊情形，最后依 flow 是否带 `SLOW` 标志决定走上文两条下发分支中的一条（2013-2016）。

### 3.3 下发到硬件流表

普通规则经 `mlx5e_tc_offload_fdb_rules`（1453）下发。该函数本身很薄：若 attr 带 `MLX5_ATTR_FLAG_SLOW_PATH`，直接交 `mlx5_eswitch_add_offloaded_rule`；否则经 `mlx5e_tc_rule_offload`（487）——在 switchdev 下同样收敛到 `mlx5_eswitch_add_offloaded_rule`——并在需要 split（一条规则同时转发到多个目的）时额外调 `mlx5_eswitch_add_fwd_rule` 建镜像转发表。可见无论快慢，真正落表的入口都是 `mlx5_eswitch_add_offloaded_rule`（`eswitch_offloads.c:659`）。

该函数先校验模式为 `MLX5_ESWITCH_OFFLOADS` 且支持 VLAN 动作，再把 attr 中的动作译成 `mlx5_flow_act`（VLAN push、modify header、计数等）。目的数组由 `esw_setup_dests` 处理 vport、转发表等目的，counter 目的另在 `mlx5_eswitch_add_offloaded_rule`（约 723–727 行）内补入。随后选择 FDB 表：规则指定了 chain 与 prio 的，取 esw chains 中对应的表（`mlx5_chains_get_table`）；否则用 `attr->ft` 指向的专用表。选定 `attr->ft`（`mlx5_chains_get_table`）之后，再在 `mlx5_eswitch_set_rule_source_port` 中把源端口写进匹配键。随后调 `mlx5_add_flow_rules`（`fs_core.c:2418`）。若规则的转发目的需要先做隧道封装或二层改写，驱动还会在目的端口前挂一张临时表（term table），先改写再转发；这部分由 `mlx5_eswitch_termtbl_required` 判定后改走 `mlx5_eswitch_add_termtbl_rule`，其最终落表仍经 `mlx5_add_flow_rules`。

`mlx5_add_flow_rules` 转到 `_mlx5_add_flow_rules`（2303），这一层是软件侧的流表模型：先 `build_match_list` 在该表内找出所有匹配条件被本条规则覆盖的流组（flow group）；找得到就并入已有组，找不到则 `alloc_auto_flow_group` 新建一个组、`alloc_fte` 新建表项，再由 `add_rule_fg`（1959）→ `add_rule_fte`（1699）落定。最后经 `root->cmds->create_fte`/`update_fte` 调到 `mlx5_cmd_set_fte`（`fs_cmd.c:518`），以 `MLX5_CMD_OP_SET_FLOW_TABLE_ENTRY` 命令把表项写进固件。命令里带表 ID、流组 ID、流索引、匹配值与掩码、动作与目的，固件据此把这条 FTE 装进对应流表。到这一步，一条 flower 规则彻底变成硬件流表中的一行。

这里有两级抽象需要区分。流组（flow group）是一组共享相同匹配能力、在表内占据连续索引区间的表项容器；表项（FTE）才是承载具体匹配值与动作的一行。`_mlx5_add_flow_rules` 先在已有组中寻找能容纳本规则的组，找不到才新建。组按匹配的具体程度排定优先级，越具体的组越靠前；匹配时依组序尝试，落在第一个能容纳该报文的组。因此硬件匹配并非逐条线性查找，而是先在表内按组的区间定位、再在组内匹配具体表项。这也是同一张表在规则增多时不会退化为逐条比较的原因。

FDB 的优先级链是理解「装到哪里」的关键。一张 FDB 被划分为若干优先级的表：`FDB_TC_OFFLOAD`、`FDB_FT_OFFLOAD`、`FDB_TC_MISS`，再到 `FDB_SLOW_PATH`（`include/linux/mlx5/fs.h:116-125`；slow_fdb 表即按 `FDB_SLOW_PATH` 建立，`eswitch_offloads.c:1883`）。tc 规则的 chain/prio 映射到这串表上的若干级：同一张表内，组的匹配越具体优先级越高；一张表没有命中时按优先级落到下一张。规则沿链装入后，从 vport 进入 eSwitch 的报文按优先级逐级匹配，首个命中即执行其动作。这一结构把控制面的 chain/prio 语义映射为硬件可逐级退让的表链，也是 slow path 得以存在的前提。

### 3.4 未命中与 slow path

未命中任何快路径表项的报文，最终落到 slow_fdb 的 miss 组。该组由 `esw_create_miss_group`（`eswitch_offloads.c:1785`）建立，按目的 MAC 的某一位匹配，容纳 `MLX5_ESW_MISS_FLOWS + 1` 个槽位；组内规则由 `esw_add_fdb_miss_rule`（1353）添加，动作是转发到 `esw->manager_vport`，即管理该 eSwitch 的主机侧 vport。于是未命中的报文被硬件定向到主机，进入内核协议栈与软件数据面（OVS datapath 或 rep 的软件路径），由软件决定去向。这正是前述讨论 eSwitch 与 representor 的章节所述「未命中走慢路径」的代码落点。

慢路径有两种触发。其一是上述「找不到任何规则」的自然未命中，报文落在 slow_fdb 的 miss 组。其二是规则本身暂不可快转发：当规则带有封装动作、但下一跳邻居尚未解析时，动作解析会置 `SLOW` 标志，`mlx5e_tc_add_fdb_flow` 改走 `mlx5e_tc_offload_to_slow_path`（1497），把这条规则的目的事先指向 slow_fdb（`esw_setup_slow_path_dest`，`eswitch_offloads.c:254`），报文因此先交给软件处理封装。待邻居就绪，驱动重新下发为正常快路径规则（reoffload 路径），此后同类报文在硬件内直接转发。两种触发导向同一结果：首包进软件，后续进硬件。

软件的介入不止于兜底。报文被 miss 组送到管理 vport 后，由主机上的软件交换逻辑（如 OVS datapath）或 rep 的协议栈处理：软件在首包上完成查表、学习与决策，并据结果向驱动下发一条 flower 规则；驱动成功装表后，后续同流报文在到达慢路径之前就被快路径表项命中，不再上交主机。软件也未命中任何规则的报文，则按该 vport 的正常协议栈路径处置。慢路径因此是「规则尚未覆盖」时的通用出口，而非某条规则的固定归宿。

规则是否真的进了硬件，由 tc 核心的 in_hw 标记表达，这一标记并非驱动直接写入。驱动对一次 `FLOW_CLS_REPLACE` 只要返回 0，即表示卸载成功；tc 核心在 `tc_setup_cb_add` 中统计块回调的成功次数（`net/sched/cls_api.c:3646`），只要 ok_count 大于零，就在 `tc_cls_offload_cnt_update`（3560）里置 `TCA_CLS_FLAGS_IN_HW`，并使 `TCA_FLOWER_IN_HW_COUNT` 加一。查询规则时 in_hw 为真，即表示至少被一个驱动回调接受、已装入硬件。若驱动返回错误而规则未带 skip_sw，tc 仍把规则保留在软件数据面，此时 in_hw 为假，报文只能走慢路径；若规则带 skip_sw，软件侧本就不装，卸载失败即整条规则失败。进入 mlx5 前还有一道门：`mlx5e_tc_add_flow` 先调 `tc_can_offload_extack`（`en_tc.c:4749`），网口未开启卸载或规则带 skip_hw 时直接返回 `-EOPNOTSUPP`。in_hw 因此如实区分了「软件已接受」与「硬件已执行」，也解释了为何同一条流在规则下发前后会经历从慢路径到快路径的切换：in_hw 置位、且规则目的不再是 slow_fdb 时，命中报文才真正绕开主机。对多个 rep 共享同一 block 的场景，in_hw_count 记录的是成功接受该规则的设备数，同一规则在不同 rep 上可能有不同的归属。

### 3.5 小结

把这一章收拢：一条 tc flower 规则经 representor 的 `ndo_setup_tc` 进入 `mlx5e_configure_flower`，解析为匹配键、动作与目的三段，经 `mlx5e_tc_add_fdb_flow` 做命名空间与优先级校验，由 `mlx5e_tc_offload_fdb_rules` 收敛到 `mlx5_eswitch_add_offloaded_rule`，选定 FDB 表后交给 `mlx5_add_flow_rules`，最终以 `SET_FLOW_TABLE_ENTRY` 命令写进固件流表。未命中的报文由 slow_fdb 的 miss 组转交管理 vport、上报主机软件；规则下发成功并以 in_hw 标记确认后，命中报文便在硬件内直接转发。这正对应「控制面在软件、数据面在硬件」的分工：软件持有并编译策略，硬件按流表逐包转发；两者的接缝是一条条被翻译成 FTE 的规则，慢路径只是这条接缝尚未接上时的兜底。

