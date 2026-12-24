# corot (Redmi K60 Ultra) SukiSU Kernel + AnyKernel3

只构建红米 K60 至尊版（corot，MTK MT6985，5.15.180 android13-8）的 SukiSU 内置内核，并打包为 AnyKernel3 刷入包。

## 来源

- 内核源码：`realme-kernel-opensource/realme_GT5_GT5240W-AndroidB-common-source` @ `46a5565a0982`
- 配置：从 corot 实机 `/proc/config.gz` 导出（thin LTO），锁定 vermagic `5.15.180-android13-8-00021-g46a5565a0982-ab13743836`
- Root：SukiSU-Nova 内置（builtin），`CONFIG_KSU_MANUAL_SU=y`
- AK3 模板：`WildKernels/AnyKernel3` 分支 `gki-2.0` + 本仓库 `ak3/anykernel.sh`

## 使用

Actions → **Build corot (Redmi K60 Ultra) SukiSU Kernel + AnyKernel3** → Run workflow

- `enable_kpm`：默认关闭（已知可能内核 panic）
- `make_release`：默认开启，生成 Release 附带 `Image.gz` 与 `corot-sukisu-AnyKernel3.zip`

## 刷入

- 推荐：TWRP 或内核刷入工具刷 `corot-sukisu-AnyKernel3.zip`
- 或：解包原厂 boot.img，仅替换 kernel 为 `Image.gz` 后重打包，`fastboot flash boot`
- 刷前备份 boot，MTK 机型确认已关闭 vbmeta 校验
- 需安装对应版本的 SukiSU-Nova 管理器 APK
