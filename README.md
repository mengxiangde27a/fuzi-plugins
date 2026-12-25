# fuzi-plugins

夫子影视（iPanda）扩展插件在线目录。壳子「增强功能 → 扩展插件 → 在线目录」
拉取本仓库 `index.json`，插件包放在 Releases。

## 插件

| 插件 | 版本 | 说明 |
|---|---|---|
| MPV 播放内核 | 1.0.0 | libmpv 内核（硬解/倍速/请求头），经典界面专用，安卓 8+，arm64 |

## 包格式

`.fpm` 为 ZIP：`manifest.json` / `classes.dex` / `lib/arm64-v8a/*.so` /
`files.sha256`（逐文件哈希）/ `signer.pub` / `signature.sig`（SHA256withRSA）。
安装前壳子验签验哈希，确认弹窗显示来源与发布者指纹。
插件与壳子同进程运行，不是沙箱，只安装信任来源的插件。

MPV 插件发布者指纹：
`F575 C670 D57F B3E6 193D C2B9 BF0E 4A98 9B9C 43B7 9806 857E 70AB E23D 61C2 F1CB`

## 许可证

MPV 插件包含 libmpv（mpv v0.42.0）与 FFmpeg，来自
[io.github.midasvo:libmpv:1.5.1](https://github.com/midasvo/libmpv-android)，
GPL-3.0-or-later；对应源码见上游仓库。插件封装代码 GPL-3.0。
