# corot (Redmi K60 Ultra) SukiSU-Nova + SUSFS Kernel

只构建红米 K60 至尊版（corot，MTK MT6985，5.15.78 android13-8，对应 MIUI 14.0.14）内核，产出 `corot-sukisu-boot-gz.img`（gzip 内核 boot 镜像）与 AnyKernel3 刷入包。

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
| vermagic | 固定 `5.15.78-android13-8-00003-g0382289e12ab-ab10346281`（同 MIUI 14.0.14 原厂内核） |

## 来源

- 内核源码：`MiCode/Xiaomi_Kernel_OpenSource` `corot-t-oss` @ `cb2ab59a621b`（Redmi K60 Ultra Android T 官方开源，5.15.78）
- 设备配置：MIUI 14.0.14 原厂 `/proc/config.gz`（`device-stock.config`），LTO 改为 thin
- SukiSU-Nova：`builtin` 分支 `c776d8ab`
- SUSFS：`simonpunk/susfs4ksu` `gki-android13-5.15` `50603784`
- AK3 模板：`WildKernels/AnyKernel3` `gki-2.0` @ `e1e9dce9` + `ak3/anykernel.sh`
- kernel_patches：`WildKernels/kernel_patches` @ `b261b9ed`
- NoMount：`maxsteeel/nomount` @ `cd1cc931`
- BBG：`vc-teahouse/Baseband-guard` @ `48d9fdea`

## 使用

Actions → **Build corot (Redmi K60 Ultra) SukiSU + SUSFS Kernel** → Run workflow

- `make_release=true` 会创建 Release，附带以下 `.img` 镜像与 `corot-sukisu-AnyKernel3.zip`
- 构建日志按 24 个步骤输出中文进度：`[01/24 准备]` ~ `[24/24 发布]`，每行说明该步骤对应内容

| 产物 | 说明 |
|---|---|
| `corot-sukisu-boot-gz.img` | header v4 + AVB 哈希尾（64MB 分区），内核为 gzip 压缩 `Image.gz`（corot 原厂即 gzip 内核，仅保留此一种 boot 镜像） |
| `corot-sukisu-AnyKernel3.zip` | AnyKernel3 刷入包（内含 `Image.gz`；`do.devicecheck=1` 限 `corot`，`patch_vbmeta_flag=1` 关 vbmeta 校验，非 5.15 GKI 中止） |

## 刷入

- 推荐（保留原厂 init_boot/vendor_boot 不动）：TWRP 或内核刷入工具刷 `corot-sukisu-AnyKernel3.zip`
- fastboot 刷 boot 分区：`fastboot flash boot corot-sukisu-boot-gz.img`（刷前先备份原厂 `boot.img`）
- boot 镜像 `os_version` / `os_patch_level` 由工作流 env `BOOT_OS_VERSION` / `BOOT_OS_PATCH_LEVEL` 控制（当前 `13.0.0` / `2023-10`，按 MIUI 14.0.14 原厂值配置）
- 需安装对应版本（35203 附近）的 SukiSU-Nova 管理器 APK
