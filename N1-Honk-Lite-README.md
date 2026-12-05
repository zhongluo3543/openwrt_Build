# N1 Honk Lite

斐讯 N1（Amlogic S905D，2GB RAM）精简固件构建。基础系统使用 ImmortalWrt 25.12 上游，Honk 使用 daeuniverse 官方 feed。

## N1 硬件适配

- SoC：Amlogic S905D，armsr/armv8 generic rootfs，由 openwrt_packit 按 S905D 设备布局打包。
- 板载无线：AP6255 / BCM43455 SDIO，保留 brcmfmac、对应 N1 固件和 mac80211。
- USB 无线：按用户确认的 RTL8811CU 配置上游 mac80211 的 rtw88 驱动栈：kmod-rtw88、kmod-rtw88-usb、kmod-rtw88-8821c、kmod-rtw88-8821cu。不要用 rtl8xxxu 代替。
- USB：USB 2.0 主控、存储和 UAS 支持。
- 网络：IPv4/IPv6、nftables、TUN、诊断工具。
- 管理：LuCI + Honk/Doona；不预装 OpenClash、Passwall、SSR Plus、Momo 等重复代理栈。
- 默认 LAN 地址：192.168.3.1。

## 内核与 Honk

Honk 要求 Linux 6.12+、BPF/TCX 和 BTF。构建阶段会检查 BPF、TCX 相关内核选项和 BTF。N1 打包内核分支默认设为 6.12.y，避免之前默认 6.18.y 与 ImmortalWrt 25.12 内核模块 ABI 不一致的风险。不要在未经整套内核模块重编译的情况下单独替换运行内核。

## 软件源

- 基础系统及常规软件包：ImmortalWrt 上游 feeds。
- Honk、LuCI Honk 和 BTF builtin：daeuniverse 官方 OpenWrt packages feed。
- 不混用第三方代理大合集 feed。

## 构建和验证状态

GitHub Actions 自动构建 N1 rootfs 并通过 openwrt_packit 生成 S905D 启动镜像。构建成功只代表产物生成；首次启动仍需验证有线 LAN、板载 AP6255、USB RTL8811CU、Honk 启动、IPv4/IPv6 透明代理和重启持久性。保留有线救援通道，不要未测试就替换主路由。

RTL8811CU 在 Linux 主线中由 rtw88_8821cu 驱动支持；本配置选择该驱动而不是 rtl8xxxu。不同厂商 USB ID 仍可能影响设备匹配，系统启动后可用 lsusb 与 dmesg 验证。
