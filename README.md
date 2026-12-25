# corot (Redmi K60 Ultra) SukiSU-Nova + SUSFS Kernel

只构建红米 K60 至尊版（corot，MTK MT6985，5.15.78 android13-8，对应 MIUI 14.0.14）内核，产出 `corot-sukisu-boot-lz4.img`（lz4 legacy 内核 boot 镜像，与原厂 boot 内核格式一致）与 AnyKernel3 刷入包。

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
| `corot-sukisu-boot-lz4.img` | header v4 + AVB 哈希尾（64MB 分区），内核由 `Image.gz` 解压为 `Image` 后再按原厂 lz4 legacy（`lz4 -l -12`，magic `02 21 4c 18`）重压为 `Image.lz4` 打包；header 不写 os_version（与原厂 boot 一致） |
| `corot-sukisu-AnyKernel3.zip` | AnyKernel3 刷入包（内含 `Image.gz`；`do.devicecheck=1` 限 `corot`，`patch_vbmeta_flag=1` 关 vbmeta 校验，非 5.15 GKI 中止） |

## 刷入

- 推荐（保留原厂 init_boot/vendor_boot 不动）：TWRP 或内核刷入工具刷 `corot-sukisu-AnyKernel3.zip`
- fastboot 刷 boot 分区：`fastboot flash boot corot-sukisu-boot-lz4.img`（刷前先备份原厂 `boot.img`）
- 原厂 boot 内核压缩格式为 lz4 legacy（`02 21 4c 18`），工作流先 `gzip -dc Image.gz` 再用 `lz4 -l -12` 重压并做 `cmp` 回环校验，确认 magic 后才 `mkbootimg`；AVB 哈希尾由工作流随机生成 RSA2048 密钥自签名，仅解锁 BL 使用
- 需安装对应版本（35203 附近）的 SukiSU-Nova 管理器 APK
