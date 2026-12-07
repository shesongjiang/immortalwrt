# MelonPi M21 — ImmortalWrt 板级支持分支（melonpi-m21）

本仓库是 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) 的 fork，在固定上游基线
`c4c69cfede1bd4a28fa01b9079a7eb61ef4fed4a` 之上，以普通提交的形式加入了
**MelonPi M21**（MediaTek MT7621，16 MiB SPI NOR，无无线/无 PCIe）的板级支持与
CPE 面板/主题。**clone 本分支后无需打任何补丁即可编译。**

- fork 分支：`melonpi-m21`
- 上游基线：`c4c69cfede1bd4a28fa01b9079a7eb61ef4fed4a`（ImmortalWrt master）
- 固件发布与历史补丁：<https://github.com/shesongjiang/melonpi-m21-openwrt>
- 许可证：ImmortalWrt 及其组件遵循各自上游许可证；本板新增代码按 **GPL-2.0-only** 发布，
  详见仓库根目录 `LICENSE`。上游版权与署名保留不变。

## 本分支相对上游包含的提交

- `ramips: add support for MelonPi M21` — 板级 DTS、`mt7621.mk` image 定义、`02_network`、`platform.sh`
- `luci: add MelonPi CPE theme and overview panel` / `luci: polish CPE theme and overview panel UI`
  — `package/luci-theme-cpe`、`package/luci-app-cpe-panel`
- `ramips: declare MelonPi M21 board metadata explicitly`
- `luci: simplify CPE overview for the wired-only board` 等面板迭代
- `luci-app-cpe-panel: keep mmcblk controller number when grouping storage`
- `ramips: melonpi-m21: use 1-bit SD bus with card-detect polling`
- `ramips: melonpi-m21: default LAN 192.168.66.1 and generic automount`
- `luci-app-cpe-panel: show mounted state with mount point in storage row`
- `ramips: melonpi-m21: fix TF card hardware CD detection`
- `melonpi-m21: add defconfig and board build notes`

## 硬件要点

| 项目 | 规格 |
|---|---|
| SoC | MediaTek MT7621，880 MHz，2C4T |
| 内存 | 256 MiB DDR3 |
| Flash | 16 MiB SPI NOR（firmware 分区 16064 KiB） |
| 有线 | 1× WAN（gmac1）+ 1× LAN（MT7530 port 1） |
| 存储 | USB 3.0（xhci）+ microSD（sdhci，1-bit 总线；CD 接 MT7621 G3/ND_CLE，SD 模式下为该 pad 的原生 SD_CD，50 MHz high-speed） |
| 无线 / PCIe | 无（DTS 删除 pcie 控制器与 PHY） |
| 串口 | UART0，`console=ttyS0,115200` |
| 默认 LAN | `192.168.66.1/24`，DHCP 池 `192.168.66.100–200` |
| 自动挂载 | 任意 TF/U 盘挂到 `/mnt/<设备名>`（vfat/exFAT/ext4，不绑 UUID） |

## 构建步骤（clone fork → 直接编译）

```bash
# 1. 克隆本分支（不要 --depth 1 以外的浅克隆也可，但建议完整克隆以便切换）
git clone -b melonpi-m21 https://github.com/shesongjiang/immortalwrt.git
cd immortalwrt

# 2. feeds：使用本分支提供的 feeds 配置（官方 5 个 feed + QModem）
cp melonpi-m21.feeds.conf feeds.conf
./scripts/feeds update -a
# QModem 固定到与发布镜像一致的 commit（可选但推荐）
# 注意：scripts/feeds update 是浅克隆，需先补全历史
git -C feeds/qmodem fetch --unshallow
git -C feeds/qmodem checkout --detach d28f330ee40ab5cc866e491e925a2e9e230c001a
./scripts/feeds install -a

# 3. 使用本分支的 defconfig（等价于发布镜像的 .config）
cp melonpi-m21.defconfig .config
make defconfig

# 4. 编译
make -j"$(nproc)"
```

已验证：按上述步骤干净 clone 后，`make defconfig` 成功，且保留
`DEVICE_melonpi-m21`、`luci-theme-cpe`、`luci-app-cpe-panel`、`luci-app-qmodem-next`
与 vfat/exfat/ext4 内核模块；27 个板级/面板关键文件与发布所用工作树逐文件一致。
产物：`bin/targets/ramips/mt7621/*melonpi-m21*squashfs-sysupgrade.bin`（上限 16064 KiB）。

> 说明：`.config` 属于构建产物，**不纳入版本库**；仓库只提供 `melonpi-m21.defconfig`。
> `feeds.conf` 同样被上游 `.gitignore` 忽略，因此以 `melonpi-m21.feeds.conf` 形式提供。

## 与发布仓库的关系

`melonpi-m21-openwrt` 仓库保留：固件 release、桌面交付包、`build.sh` 一键构建脚本、历史补丁
（`board/0001-*`、`0002-*`）。当两者内容可能重复时，**以本 fork 分支的源码为准**；补丁仅用于
复现历史版本或向上游提交。
