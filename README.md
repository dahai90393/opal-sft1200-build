# GL-SFT1200 Opal · OpenWrt 25.12

[构建任务](https://github.com/dahai90393/opal-sft1200-build/actions/workflows/opal.yml) · [源码和打包规则](.github/workflows/opal.yml) · [社区版上游](https://codeberg.org/kjansik/openwrt-for-sft1200/src/tag/v8-sft1200-25.12/README.sft1200.md)

仅适用于 GL.iNet GL-SFT1200（Opal，SiFlower SF19A2890）。这是非官方实验构建。编译和镜像检查通过后，仍需在实机验证启动、网口、无线和代理。

## 编译内容

基于社区 v8 版本，选择中文 LuCI、PassWall 26.12.26-1、Xray 26.12.22、dnsmasq-full 和 nftables 透明代理模块。默认禁用硬件与软件流量分载。镜像不携带个人订阅、用户的无线密码、私有插件或账户设置。

## 取得和检查产物

1. 在 Actions 选择成功的 Opal 25.12 任务，在 Artifacts 下载固件压缩包。诊断归档不含可刷写固件。
2. 解压后在该目录用 sha256sum -c SHA256SUMS 校验文件。Windows 可用 PowerShell 的 Get-FileHash -Algorithm SHA256 分别计算并与清单比对。
3. 核对设备标签、manifest 包版本、revisions.txt 和校验结果。首次刷写前先保存原系统、配置、无线校准数据和官方恢复镜像，确认可以用有线方式进入恢复页。不要改写引导程序或校准分区。

## 镜像和首次连接

- factory.img 用于设备匹配的 U-Boot 固件恢复界面。不要把它上传到普通 LuCI 升级页。
- sysupgrade.tar 只用于已验证兼容的同系系统升级。从旧厂商系统迁移不要保留旧设置，也不要强制跳过固件检查。
- 初次启动先断开外网和上游网络，通过网线连接 LAN，使用自动获取 IP 的电脑查看默认网关。先设置管理员密码，再设置独立的无线密码和加密方式、启用无线。PassWall 需自行导入配置。
- [GL.iNet 恢复流程](https://docs.gl-inet.com/router/en/4/faq/debrick/) · [原厂恢复固件](https://dl.gl-inet.com/router/sft1200/stable)。恢复原厂会清除插件和设置。

## 复现

在 Actions 页手动运行 Opal 25.12，使用标准 Ubuntu 运行器。任务从指定提交获取源代码，重新构建镜像。固件清单与校验通过后才发布编译产物。请勿将备份、密钥或订阅提交到此仓库。
