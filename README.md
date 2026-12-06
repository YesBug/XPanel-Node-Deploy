# XPanel Node Deploy

使用一条命令在独立 Linux VPS 上部署 XPanel 托管节点。安装器启动 Xboard-Node 和 Cloudflare DDNS，让节点由现有 XPanel 面板配置和管理。

## 一条命令部署

在节点 VPS 的交互式终端运行

```bash
curl -fsSL https://raw.githubusercontent.com/YesBug/XPanel-Node-Deploy/main/deploy-node.sh | sudo bash
```

脚本会交互询问面板地址、托管机器 ID 和 Token、节点域名与 Cloudflare DNS API Token。Token 输入会隐藏。

在 Docker 官方安装文档当前列出的 Ubuntu 或 Debian 版本上，如果尚未安装 Docker，脚本会通过 Docker 官方 APT 软件源安装 Docker Engine 与 Compose 插件。其他 Linux 发行版及未列出的系统版本需预先安装 Docker Engine 和 Compose 插件。已安装 Docker 的服务器也需有 Compose 插件。

## 运行前准备

1. 在 XPanel 后台创建并启用「节点机器托管」，记下机器 ID 与专属 Token。
2. 在「节点管理」创建节点并绑定对应托管机器，配置协议、连接域名、监听端口及证书参数。
3. 把节点权限组关联到可用套餐。
4. 准备具有 Cloudflare Zone DNS Edit 权限的 API Token，并为每台节点使用独立域名。
5. 在 VPS 云安全组及主机防火墙开放后台节点配置所需的 TCP/UDP 端口。

XPanel 面板需能被节点 VPS 访问。节点域名使用 Cloudflare DNS only。安装脚本默认配置 Xray 核心并维护 IPv4 A 记录。

SixMS 使用私有修复镜像 `ghcr.io/yesbug/xpanel-node:reality-9bb5f14`，支持 AMD64 和 ARM64。先用有该包读取权限的账号执行 `sudo docker login ghcr.io`，在节点目录（默认 `/opt/xpanel-node`）的 `.env` 设置 `XPANEL_NODE_IMAGE=ghcr.io/yesbug/xpanel-node:reality-9bb5f14`，再运行安装命令。已有默认配置也可用这种方式更新。离线加载同名镜像后可用 `--configure-only` 生成配置，再执行 `docker compose up -d`。未指定镜像时使用公开的上游 Xboard-Node。上游 v1.13 在部分 Reality 目标站会出现握手记录超限。

## 部署后检查

```bash
cd /opt/xpanel-node
sudo docker compose ps
sudo docker compose logs --tail=100 node ddns
```

Cloudflare A 记录应指向节点 VPS 的公网 IPv4，后台应显示托管机器心跳和节点状态。使用有效套餐账号测试订阅连接及流量上报。

如果 `node` 日志持续出现 `machine nodes status 403: Machine not found or disabled`，请在 XPanel「节点机器托管」中确认 `MACHINE_ID` 对应的机器存在且处于启用状态，并确认 `MACHINE_TOKEN` 是该机器当前的 Token。重置 Token 后，服务器上的 `/opt/xpanel-node/compose.yaml` 也要更新，再运行 `sudo docker compose up -d --force-recreate node`。同时确认 `API_HOST` 指向正确的 XPanel 面板根地址。不要把 Token 粘贴到公开日志或聊天中。

凭据保存在 /opt/xpanel-node/compose.yaml，文件权限为 600。再次运行相同安装命令会复用该配置、拉取镜像并更新容器。

需要使用 Xboard-Node sing-box 核心时，可把 Compose 配置中的 KERNEL_TYPE: xray 改成 KERNEL_TYPE: singbox，然后执行 sudo docker compose up -d。实际可用协议依所选核心及面板下发配置而定。

## 许可

Apache License 2.0，见 [LICENSE](LICENSE)。
