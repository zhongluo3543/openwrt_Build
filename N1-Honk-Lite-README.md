# N1 Honk Lite

斐讯 N1（Amlogic S905D，2GB RAM）精简固件构建。基础用户空间使用 ImmortalWrt 25.12，Honk 使用 daeuniverse 官方 feed，最终启动镜像由 unifreq/openwrt_packit 的 N1/S905D 流程制作。

## 当前构建输入（固定版本）

- ImmortalWrt：`7e9c221aed5a738a24d2665dc80184a84c9ec595`
- daeuniverse/openwrt-packages：`2feceaca37f9f54754a95a574a86220f508854ac`
- unifreq/openwrt_packit：`8884af9fb82e4848599d73ec7ee934a10c0853a0`
- N1 启动内核：沿用 master 主线的 `breakingbadboy/OpenWrt` `kernel_stable` Release，选择 `6.18.y` 并启用自动追踪最新补丁版本。这样先保持与已成功构建的主线一致；若后续要追求完全可复现，再在完成内核能力验收后固定具体版本。

## N1 硬件适配

- SoC：Amlogic S905D。
- 启动：packit 的 `mk_s905d_n1.sh`，使用 N1 专用 DTB、启动文件和镜像分区布局。
- 板载无线：AP6255 / BCM43455 SDIO。packit 的 N1 脚本负责加入 N1 对应的 Broadcom 固件命名和 brcmfmac 自动加载配置。
- USB 无线：用户设备为 RTL8811CU；ImmortalWrt 配置选择 rtw88 8821cu 驱动包。**但 packit 会删除 rootfs 原有的 `/lib/modules` 与 `/lib/firmware`，再写入其外部内核模块和固件包。因此，ImmortalWrt 构建阶段选中的 rtw88 包并不能证明最终镜像中一定存在可用的 RTL8811CU 驱动。必须检查 packit 模块包是否包含 `rtw88_8821cu.ko` 及其依赖，并在 N1 实机上用 `lsusb`、`modinfo`、`dmesg` 验证。**
- 网络：IPv4/IPv6、nftables、TUN 和网络诊断工具。
- 管理：LuCI + Honk；不预装 OpenClash、Passwall、SSR Plus、Momo 等重复代理栈。
- 默认 LAN 地址：192.168.3.1。

## 内核边界与重要限制

这里有两套不同用途的内核：

1. ImmortalWrt armsr/armv8 构建内核：用于构建用户空间包及其构建期依赖。工作流会检查其 BPF、cgroup BPF、TCX、BTF 和 Honk 默认 UDP NFQUEUE 所需的 nftables 配置；检查路径明确限定在 `target-*/linux-armsr_armv8/`，避免误读 `toolchain-*` 下的宿主工具链内核配置。
2. 最终 N1 运行内核：由 packit 从 `breakingbadboy/OpenWrt` 下载，沿用主线 `6.18.y` stable 自动更新策略。packit 的 N1 脚本会从该内核发布包中提取 boot、modules 和 DTB，并且会替换 rootfs 原有的 `/lib/modules`、`/lib/firmware`。

因此，**ImmortalWrt 内核配置检查通过，不等于最终 N1 运行内核的 BPF/TCX/BTF 已经通过检查**；同样，ImmortalWrt 编译出来的 kmod 也不会原样保留在最终镜像中。必须对 packit 的实际内核配置、模块归档和最终镜像另做验收。工作流会尝试检查 packit 下载的模块归档中是否存在 RTL8811CU、AP6255、NFQUEUE、TPROXY、TUN 模块，并读取 boot 归档内的内核配置检查 BPF/TCX/BTF/NFQUEUE；若归档未暴露或缺项，会输出警告，不能视为实机验收通过。不要把“Actions 构建成功”当成 Honk 和两张无线网卡已经可用。

## 构建流程修正

工作流沿用主线的 ImmortalWrt armsr/armv8 + packit N1/S905D 打包路线，并保留显式构建 host tools 和 cross toolchain 的步骤，避免此前因交叉编译器和 host 工具未生成而失败。内核检查按 Honk 官方文档的必需项执行：TCX/eBPF 与 NFQUEUE；`NET_CLS_BPF`、`NET_ACT_BPF` 并非 TCX 必需项，内核 BTF/ftrace 中，BTF 对当前打包方式是必需的：Honk 通过 `vmlinux-btf` 虚拟依赖，由 `vmlinux-btf-builtin` 假定运行内核提供 `/sys/kernel/btf/vmlinux`；因此 packit 运行内核必须实际启用 `CONFIG_DEBUG_INFO_BTF`。ftrace 仅影响可选的 UDP receive-trace fallback。N1 packit 内核选择与 master 保持一致，采用 stable `6.18.y` 自动追踪。内核验收按 Honk 官方要求检查 `CONFIG_NET_CLS_ACT` / `CONFIG_NET_XGRESS`；旧式 `CONFIG_NET_CLS_BPF` 和 `CONFIG_NET_ACT_BPF` 并非 Honk TCX 数据路径的必需条件，不再错误地将其作为构建失败条件。构建输入固定到提交 SHA，rootfs tar 会先校验并统一成 packit 要求的 gzip 格式。

## 软件源

- 基础系统及常规软件包：ImmortalWrt。
- Honk、LuCI Honk 和 BTF builtin：daeuniverse 官方 OpenWrt packages feed。
- N1 启动、DTB 和外部运行内核：packit / breakingbadboy kernel release。
- 不混用第三方代理大合集 feed。

## 验收要求

1. 构建验收：工具链、rootfs、N1 镜像和 SHA256 全部生成。
2. 内核验收：最终运行内核实际具备 Honk 所需 BPF、cgroup BPF、TCX、BTF、nftables/NFQUEUE 等能力；OpenWrt 构建内核检查不能替代运行内核检查。
3. 无线验收：AP6255 和 RTL8811CU 的驱动、固件及 USB ID 匹配正常。
4. Honk 验收：IPv4/IPv6 流量处理正常，重启后配置仍然有效。

在最终运行内核和 RTL8811CU 模块验证完成之前，不建议将该固件作为唯一主路由固件刷入。首次测试应保留有线救援通道。
