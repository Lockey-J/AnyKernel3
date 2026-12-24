# corot (Redmi K60 Ultra) SukiSU-Nova + SUSFS Kernel

只构建红米 K60 至尊版（corot，MTK MT6985，5.15.180 android13-8）内核，并产出 `boot.img` 系列镜像与 AnyKernel3 刷入包。

## 构建特性

| 项目 | 配置 |
|---|---|
| KernelSU 变体 | SukiSU-Nova（builtin 分支，固定版本 35203） |
| SUSFS | v2.4.0（gki-android13-5.15），SUSFS Inline Hooks |
| LTO | thin |
| ZRAM / LZ4KD | 未开启 |
| BBG 基带保护 | 开启 |
| 网络增强 | BBRv3 / IPSet（65534）/ Qdisc / CIFS 开启 |
| Re-Kernel | 未开启 |
| NoMount 挂载元模块 | 启用 |
| Droidspaces | 未开启 |
| KPM | 不开启 |
| vermagic | 固定 `5.15.180-android13-8-00021-g46a5565a0982-ab13743836` |

## 来源

- 内核源码：`realme-kernel-opensource/realme_GT5_GT5240W-AndroidB-common-source` @ `46a5565a0982`
- 设备配置：corot 实机 `/proc/config.gz` 导出（`device-thin.config`），thin LTO
- SukiSU-Nova：`builtin` 分支 `c776d8ab`
- SUSFS：`simonpunk/susfs4ksu` `gki-android13-5.15` `50603784`
- AK3 模板：`WildKernels/AnyKernel3` `gki-2.0` + `ak3/anykernel.sh`

## 使用

Actions → **Build corot (Redmi K60 Ultra) SukiSU + SUSFS Kernel** → Run workflow

- `make_release=true` 会创建 Release，附带以下 `.img` 镜像与 `corot-sukisu-AnyKernel3.zip`
- 构建日志按 24 个步骤输出中文进度：`[01/24 准备]` ~ `[24/24 发布]`，每行说明该步骤对应内容

| 产物 | 说明 |
|---|---|
| `corot-sukisu-boot.img` | header v4 + AVB 哈希尾（64MB 分区），内核为未压缩 `Image` |
| `corot-sukisu-boot-gz.img` | 同上，内核为 gzip 压缩 `Image.gz`（**MTK/corot 原厂格式，优先刷这个**） |
| `corot-sukisu-boot-lz4.img` | 同上，内核为 lz4 压缩 `Image.lz4` |
| `corot-sukisu-AnyKernel3.zip` | AnyKernel3 刷入包（内含 `Image.gz`，由 recovery/内核工具刷入并保留原厂 ramdisk） |

## 刷入

- 推荐（保留原厂 init_boot/vendor_boot 不动）：TWRP 或内核刷入工具刷 `corot-sukisu-AnyKernel3.zip`
- fastboot 刷 boot 分区：`fastboot flash boot corot-sukisu-boot-gz.img`（MTK 原厂为 gzip 内核；未确认格式时先备份原厂 boot.img）
- 刷前备份 boot，确认已处理 vbmeta 校验（否则 MIUI 会提示「设备内部有问题」）
- 需安装对应版本（35203 附近）的 SukiSU-Nova 管理器 APK
