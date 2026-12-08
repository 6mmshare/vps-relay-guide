# Realm + Clash VPS 中转部署手册

## 1. 架构
客户端 → A（Realm TCP 转发）→ B（已有 VLESS + Reality 服务）→ 互联网。A 不终止 TLS，B 保留原配置。仅用于有权使用的服务器。以下 IP 均为文档保留地址，必须替换。

| 参数 | 示例 |
|---|---|
| A | 192.0.2.10 |
| B1 | 198.51.100.11:443 |
| B2 | 198.51.100.12:443 |
| A 监听端口 | 23457、23458 |

## 2. 前置检查
在 A 的 Ubuntu/Debian root SSH 会话执行。先替换示例 IP，确保 SSH 有独立管理路径。
```bash
apt update
apt install -y wget curl tar netcat-openbsd mtr-tiny
uname -m
mtr -rw -c 10 198.51.100.11
nc -vz -w 5 198.51.100.11 443
nc -vz -w 5 198.51.100.12 443
```
MTR 不代表 TCP 可用，TCP 连通也不代表代理认证成功。

## 3. 安装 Realm
在 https://github.com/zhboner/realm/releases 核对版本、架构、资产名称及校验值（如提供）。以下版本为部署示例，并非最新版本声明。
```bash
mkdir -p /root/realm
cd /root/realm
ARCH=$(uname -m)
VERSION=v2.9.6
wget -O realm.tar.gz "https://github.com/zhboner/realm/releases/download/${VERSION}/realm-${ARCH}-unknown-linux-musl.tar.gz" && tar -zxf realm.tar.gz && chmod +x realm && ./realm --version
```
下载失败时停止并检查发行页。ARM64 通常显示 aarch64。

## 4. 转发配置
将 [config.example.toml](config.example.toml) 内容替换为实际目标后保存到 /root/realm/config.toml。单节点删除第二个 endpoints 段。每个节点使用独立监听端口。VLESS TCP 可在协议内承载 UDP，Clash udp 与 Realm use_udp 不等价。

## 5. systemd
将 [realm.service](realm.service) 保存到 /etc/systemd/system/realm.service。
```bash
systemctl daemon-reload
systemctl enable --now realm
systemctl status realm --no-pager
ss -lntp | grep realm
```
预期 active (running)、enabled、两个端口监听。生产环境可迁移到专用低权限账户；此模板保留原部署结构。

## 6. 防火墙
先检查 iptables -L -n、nft list ruleset。已使用 UFW 时检查 ufw status，按需执行 ufw allow 23457/tcp、ufw allow 23458/tcp。未安装 UFW 不必为此安装或关闭现有防火墙。检查云厂商安全组，固定来源 IP 时优先限制来源。

## 7. 原始订阅
优先使用 HTTPS，不要公开订阅链接或原始配置。
```bash
umask 077
read -rs -p 'Subscription URL: ' SUB_URL; echo
curl -fSL --max-time 20 "$SUB_URL" -o /root/original-clash.yaml
unset SUB_URL
```
订阅端口不等于代理端口，一个订阅可以包含多个出口。逐个核对 server、port、uuid、network、tls、flow、servername、reality-opts、client-fingerprint。只改变入口 server、port；改名时同步代理组。不同节点认证参数不一定相同。

## 8. Clash 配置
使用 [clash.example.yaml](clash.example.yaml)，适用于 VLESS TCP Reality Vision。替换所有示例地址和占位凭据，保存为 UTF-8 relay.yaml。其他协议保留原始字段。不要提交实际配置。

## 9. 验证
使用 Mihomo 内核，导入本地配置，保留原订阅备用，开启系统代理和 Rule 模式。Windows PowerShell：
```powershell
Test-NetConnection 192.0.2.10 -Port 23457
Test-NetConnection 192.0.2.10 -Port 23458
curl.exe -x http://127.0.0.1:7890 https://api.ipify.org
```
分别手动切换节点测试，也可访问 https://api.ipify.org/ 或 https://ip.sb/ 。出口应与原节点直接使用时一致（NAT 时不一定等于节点地址）。确认新配置已启用，必要时检查客户端连接日志。

## 10. 排错及维护
- 重启 Realm 时 SSH 断开：若 SSH 经该代理传输，可能中断；改用独立管理路径。
- ufw: command not found：仅表示未安装 UFW。
- 监听地址不是命令，不要直接执行。
- A 到 B 超时：检查 B 服务端口、安全组、路由。
- 客户端到 A 超时：检查 A 监听和入站防火墙。
- TCP 通但代理失败：核对原始 Reality 参数和客户端内核。
- AUTO 可能切换出口，需固定出口时手动选择节点。
```bash
systemctl status realm --no-pager
systemctl is-enabled realm
ss -lntp | grep realm
journalctl -u realm -n 100 --no-pager
journalctl -u realm -f
```
新增节点前备份 cp -a /root/realm/config.toml /root/realm/config.toml.bak，增加 endpoints、放行端口、同步客户端，通过独立 SSH 路径执行 systemctl restart realm。失败时恢复备份并重启。

## 11. 实际部署记录（脱敏）
Ubuntu 24.04 LTS x86_64；一个入口两个出口。第一条 A→B MTR 10 次采样平均约 1ms、0% 丢包；两个 B 的 TCP 443 均连通。Realm active/running、enabled，双端口监听。用户观察到两个预期出口 IP，在新配置启用的前提下符合预期。SSH 曾在重启时断开后恢复，原因未独立验证。UFW 未安装，未独立审计防火墙及长期稳定性。

## 12. 安全与归档
仅保存脱敏模板，不归档真实 IP、订阅令牌、UUID、公钥、short-id、SNI、主机名及原始截图。建议轮换曾公开泄露的凭据。遵守当地法律及服务条款。
