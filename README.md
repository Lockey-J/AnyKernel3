# corot (Redmi K60 Ultra) SukiSU-Nova + SUSFS Kernel

只构建红米 K60 至尊版（corot，MTK MT6985，5.15.180 android13-8）内核，并打包为 AnyKernel3 刷入包。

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

- `make_release=true` 会创建 Release，附带 `corot-sukisu-Image.gz` 与 `corot-sukisu-AnyKernel3.zip`

## 刷入

- 推荐：TWRP 或内核刷入工具刷 `corot-sukisu-AnyKernel3.zip`
- 或：解包原厂 boot.img，仅替换 kernel 为 `Image.gz` 后重打包，`fastboot flash boot`
- 刷前备份 boot，MTK 机型确认已关闭 vbmeta 校验
- 需安装对应版本（35203 附近）的 SukiSU-Nova 管理器 APK
