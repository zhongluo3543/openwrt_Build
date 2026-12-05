# N1 Honk Lite

基于上游 ImmortalWrt 25.12 的斐讯 N1 精简构建配置。

## 设计目标

- 设备：Phicomm N1 / Amlogic S905D / armsr-armv8。
- 内核：6.12+，工作流默认使用 openwrt_packit 的 6.18.y。
- 代理：Honk + 官方 daeuniverse OpenWrt feed + LuCI 管理界面。
- Wi-Fi：N1 板载 AP6255/BCM43455 SDIO；USB RTL8811 家族先启用上游 rtl8xxxu 驱动。
- 软件包源：ImmortalWrt 上游 feeds；只额外添加 Honk 官方 feed。移除 Momo、OpenClash、Passwall、SSR Plus、mihomo 等多套代理栈。
- 默认 LAN 地址：192.168.3.1。

## 构建

在 GitHub Actions 中手动运行 N1-Honk-Lite。产物包含 N1 打包镜像、rootfs 和最终 .config。

## Honk 注意事项

Honk 需要 Linux 6.12+、eBPF、TCX、BTF 和 bpffs。工作流在编译前检查内核配置，缺少关键能力时会失败，不发布无法启动 Honk 的固件。ImmortalWrt 内核若已内置 BTF，使用 vmlinux-btf-builtin 软件包。

首次部署请保留有线管理/救援方式。Honk 仍处于 alpha 阶段，先验证启动、LAN 转发、IPv4/IPv6 和 Wi-Fi，再替换主路由。

## USB 无线网卡

“RTL8811”不足以确定芯片后缀。RTL8811AU、RTL8811CU/RTL8821CU 使用的驱动并不相同。当前精简配置启用上游 kmod-rtl8xxxu；若设备实际为 CU，请先用 lsusb -nn 确认 USB ID，再添加匹配驱动，避免默认固件携带不兼容模块。
