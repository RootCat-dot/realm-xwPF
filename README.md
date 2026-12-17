# Realm xwPF 国内直连二改版

本项目是 [zywe03/realm-xwPF](https://github.com/zywe03/realm-xwPF) 的二次修改版本（Fork），专门为**国内 VPS 直连**场景开发。

原项目的功能、用法、参数说明请到原项目查看：https://github.com/zywe03/realm-xwPF

## 国内直连一键安装

```bash
wget -qO- https://gh-proxy.com/https://raw.githubusercontent.com/RootCat-dot/realm-xwPF/main/xwPF.sh | sudo bash -s install
```

## 二改说明

原项目在国内机器上直连安装时，脚本和模块从 GitHub Raw 拉取，经常拉不到。本二改版只改下载链路，不改原项目功能：

- 脚本、lib 模块、Realm 二进制、附加脚本（端口流量狗、测速、故障转移等）的下载默认走 gh-proxy 加速
- 加速源失败时自动回退到 v6.gh-proxy.org，再失败回退 GitHub 直连
- 支持自定义加速前缀：安装前设置环境变量 `GH_PROXY_PREFIX` 即可换加速源
- 更新后加速地址保持不变，不需要每次手动 sed 替换

## 致谢与许可

- 原项目：[zywe03/realm-xwPF](https://github.com/zywe03/realm-xwPF)，MIT License
- Realm 本体：[zhboner/realm](https://github.com/zhboner/realm)
- 本二改版沿用 MIT License，功能归原作者所有
