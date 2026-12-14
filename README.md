# Xray Manager

在 Linux 服务器上通过交互菜单管理 Xray 线路。安装完成后输入 `xray` 打开菜单，输入 `0` 退出。打开菜单不会自动下载或执行更新。

## 首次安装

使用 root 登录全新服务器，确认已安装 curl，再运行以下命令。脚本会下载到本地文件，以便安装时保存同一份管理脚本。

```bash
curl -fsSL https://raw.githubusercontent.com/robtloise-ship-it/xray-manager/main/install.sh -o /root/xray-manager.sh && bash /root/xray-manager.sh install
```

命令下载的是 main 分支当前版本。也可以先单独下载并检查 [install.sh](install.sh)，再执行 `bash /root/xray-manager.sh install`。请勿使用管道执行交互式安装。

## 打开菜单

```bash
xray
```

如果服务器已有同名程序，安装器会保留它并提示使用 `xray-manager`。完整命令始终可用。

| 操作 | 命令 |
| --- | --- |
| 打开管理菜单 | `xray-manager` |
| 查看线路列表 | `xray-manager list` |
| 查看运行状态 | `xray-manager status` |
| 查看帮助 | `xray-manager --help` |
| 更新 Xray-core | `xray-manager update` |

## 已有安装

下载并核对新版脚本后，使用 `bash /root/xray-manager.sh menu` 打开已有安装的菜单。仅查看菜单时无需升级。

升级管理脚本前，备份服务配置、数据、管理脚本和 systemd 单元文件。确认有独立 SSH 连接后，在维护窗口运行 `bash /root/xray-manager.sh upgrade`。升级会重启服务。现有安装沿用原服务名和数据目录，兼容安装版本 `0.2.25`。

## 运行环境

- 使用 systemd 和 apt 的 Ubuntu 22.04、24.04、26.04 或 Debian 12、13。
- 新安装默认使用 `/etc/xray-manager/` 和 `/var/lib/xray-manager/`。
- 首次安装及核心更新需要联网下载依赖，部分诊断功能会查询公网 IP。
- 环境变量详见 `--help`。请妥善保管配置、密钥与备份。
