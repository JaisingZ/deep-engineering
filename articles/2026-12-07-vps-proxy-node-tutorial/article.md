---
title: 从零搭建个人 VPS 代理节点：Xray Reality + Hysteria2
subtitle: 完整流程，以及交给 Grok Bot 来搭时你只需要做什么
date: 2026-12-07
tags:
  - VPS
  - Xray
  - Grok Bot
---

这篇教程讲的是我们实际搭建 Vultr 东京和洛杉矶节点的完整流程。按顺序做下来，大约 30 分钟能搭出一台已经加固、带备用线路的节点。文中尖括号里的内容，比如 `<服务器IP>`、`<UUID>`，都要换成你自己的值。

![整体架构：客户端经 fallback 组走 Reality 主线或 Hysteria2 备线，汇合到同一台 VPS 再出网](./images/architecture.png)

## 一、选购 VPS

- **服务商：** Vultr、搬瓦工、DMIT 等都可以，这里以 Vultr 为例。
- **机房：** 洛杉矶和东京从国内访问比较稳。东京延迟更低，洛杉矶的 IP 更"干净"，适合访问 OpenAI、Gemini 这类对地区敏感的服务。
- **配置：** 1 核、1GB 内存、25GB 硬盘，每月 5 美元，含约 1TB 流量，个人用完全够。
- **系统：** Ubuntu 22.04 LTS。
- **创建时上传 SSH 公钥**，以后就不用密码登录了。在本地生成密钥：

```bash
ssh-keygen -t ed25519 -f ~/.ssh/vps_key
```

把 `~/.ssh/vps_key.pub` 的内容粘贴到 Vultr 的「SSH Keys」里，开机器时勾选它。

> 计费提醒：Vultr 的机器关机（Stop）后照样收费，只有销毁（Destroy）才停止计费。

## 二、首次登录与系统更新

```bash
ssh -i ~/.ssh/vps_key root@<服务器IP>
apt update && apt upgrade -y
apt install -y curl wget unzip ufw fail2ban unattended-upgrades
reboot
```

重启后重新登录。

## 三、系统加固

![系统加固清单：SSH 仅密钥登录、防火墙、防暴力破解、自动安全更新、BBR 加速](./images/hardening.png)

### 1. SSH 只允许密钥登录

```bash
cat > /etc/ssh/sshd_config.d/10-hardening.conf <<'EOF'
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin prohibit-password
MaxAuthTries 3
EOF
sshd -t && systemctl reload ssh
```

改完**先别关当前窗口**，另开一个终端测试能不能用密钥登录，确认没问题再关。

### 2. 防火墙

```bash
ufw default deny incoming
ufw default allow outgoing
ufw limit 22/tcp
ufw allow 443/tcp
ufw allow 443/udp
ufw allow <起始端口>:<结束端口>/udp
ufw enable
```

443/tcp 给 Xray 用，443/udp 和 <起始端口> 到 <结束端口> 这段 UDP 端口给 Hysteria2 用。

### 3. fail2ban 防暴力破解

```bash
cat > /etc/fail2ban/jail.local <<'EOF'
[sshd]
enabled = true
maxretry = 5
findtime = 10m
bantime = 1h
EOF
systemctl enable --now fail2ban
```

### 4. 自动安全更新

```bash
dpkg-reconfigure -plow unattended-upgrades
```

### 5. 开启 BBR 加速，限制日志大小

```bash
cat > /etc/sysctl.d/99-proxy.conf <<'EOF'
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
net.ipv4.tcp_fastopen = 3
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
EOF
sysctl --system

mkdir -p /etc/systemd/journald.conf.d
printf '[Journal]\nSystemMaxUse=200M\n' > /etc/systemd/journald.conf.d/00-size.conf
systemctl restart systemd-journald
```

用 `sysctl net.ipv4.tcp_congestion_control` 检查，输出 `bbr` 就说明生效了。

## 四、主线路：Xray VLESS + Reality

Reality 的原理是把代理流量伪装成访问一个真实大网站（比如 `<伪装站点>`）的 TLS 连接。它不需要域名和证书，在外人看来就是普通的 HTTPS 流量，是目前最稳的方案之一。

### 1. 安装 Xray

```bash
bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install
```

### 2. 生成参数

```bash
xray uuid            # 得到 <UUID>
xray x25519          # 得到私钥和公钥
openssl rand -hex 8  # 得到 <shortId>
```

`xray x25519` 会输出两行。私钥填在服务端，公钥给客户端用。新版本会把公钥那一行标成 `Password`，它就是客户端链接里的 `pbk`。

### 3. 写配置 `/usr/local/etc/xray/config.json`

```json
{
  "log": { "loglevel": "warning" },
  "inbounds": [{
    "port": 443,
    "protocol": "vless",
    "settings": {
      "clients": [{ "id": "<UUID>", "flow": "xtls-rprx-vision" }],
      "decryption": "none"
    },
    "streamSettings": {
      "network": "tcp",
      "security": "reality",
      "realitySettings": {
        "dest": "<伪装站点>:443",
        "serverNames": ["<伪装站点>"],
        "privateKey": "<私钥>",
        "shortIds": ["<shortId>"]
      }
    },
    "sniffing": { "enabled": true, "destOverride": ["http", "tls", "quic"] }
  }],
  "outbounds": [
    { "protocol": "freedom", "tag": "direct" },
    { "protocol": "blackhole", "tag": "block" }
  ]
}
```

想再多一条备用 TCP 线路，可以把整个 inbound 复制一份，端口改成 <备用端口>，然后执行 `ufw allow <备用端口>/tcp`。

### 4. 启动并检查

```bash
xray run -test -c /usr/local/etc/xray/config.json
systemctl enable --now xray
systemctl status xray
ss -tlnp | grep 443
```

### 5. 客户端链接

```
vless://<UUID>@<服务器IP>:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=<伪装站点>&fp=chrome&pbk=<公钥>&sid=<shortId>&type=tcp#MyVPS
```

## 五、备用线路：Hysteria2 + 端口跳跃

Hysteria2 基于 UDP（QUIC 协议），在丢包多的网络上速度更好。端口跳跃让客户端在 <起始端口> 到 <结束端口> 之间不停换端口，单个端口被限速或封掉也不容易断。它和 Xray 可以同时用 443，因为一个走 TCP、一个走 UDP，互不冲突。

### 1. 安装

```bash
bash <(curl -fsSL https://get.hy2.sh/)
```

### 2. 生成自签证书

```bash
openssl req -x509 -nodes -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 \
  -keyout /etc/hysteria/server.key -out /etc/hysteria/server.crt \
  -subj "/CN=<站点B>" -days 36500
chown hysteria:hysteria /etc/hysteria/server.key /etc/hysteria/server.crt
openssl x509 -in /etc/hysteria/server.crt -noout -fingerprint -sha256
```

最后一条命令输出的是证书指纹，记下来，客户端要用它来锁定证书。

### 3. 写配置 `/etc/hysteria/config.yaml`

```yaml
listen: :443
tls:
  cert: /etc/hysteria/server.crt
  key: /etc/hysteria/server.key
auth:
  type: password
  password: <强随机密码>
masquerade:
  type: proxy
  proxy:
    url: https://<站点B>
    rewriteHost: true
```

密码可以用 `openssl rand -base64 24` 生成。

```bash
systemctl enable --now hysteria-server
systemctl status hysteria-server
```

### 4. 端口跳跃，写进 ufw 以便重启后仍然生效

先用 `ip -o -4 route show to default` 查出网卡名，一般是 `enp1s0` 或 `eth0`。然后编辑 `/etc/ufw/before.rules`，在文件**最开头**加上：

```
*nat
:PREROUTING ACCEPT [0:0]
-A PREROUTING -i enp1s0 -p udp --dport <起始端口>:<结束端口> -j REDIRECT --to-ports 443
COMMIT
```

保存后执行 `ufw reload`，再用 `iptables -t nat -L PREROUTING -n` 确认这条规则在。

### 5. 客户端链接

```
hysteria2://<密码>@<服务器IP>:443/?sni=<站点B>&insecure=1&pinSHA256=<证书指纹>&mport=<起始端口>-<结束端口>#MyVPS-HY2
```

## 六、客户端怎么连

| 平台 | 推荐软件 | 导入方式 |
|---|---|---|
| Windows | v2rayN | 复制链接，在软件里选「从剪贴板导入」，路由模式选「绕过大陆」 |
| Android | FlClash | 导入 Clash 配置文件，能自动切换备用线路 |
| Mac | Clash Verge Rev | 导入 Clash 配置文件 |

Clash（mihomo 内核）配置的关键部分如下，三条线路放进一个 fallback 组，主线路断了会自动切到下一条：

```yaml
proxies:
  - name: VPS-Reality
    type: vless
    server: <服务器IP>
    port: 443
    uuid: <UUID>
    network: tcp
    tls: true
    udp: true
    flow: xtls-rprx-vision
    servername: <伪装站点>
    client-fingerprint: chrome
    reality-opts:
      public-key: <公钥>
      short-id: <shortId>
  - name: VPS-HY2
    type: hysteria2
    server: <服务器IP>
    port: 443
    ports: <起始端口>-<结束端口>
    password: <密码>
    sni: <站点B>
    skip-cert-verify: true
    fingerprint: <证书指纹，去掉冒号并小写>

proxy-groups:
  - name: PROXY
    type: fallback
    proxies: [VPS-Reality, VPS-HY2]
    url: https://www.gstatic.com/generate_204
    interval: 300

rules:
  - GEOSITE,CN,DIRECT
  - GEOIP,CN,DIRECT
  - MATCH,PROXY
```

![客户端 fallback 流程：主线 Reality / TCP 443 不通时，自动切到 Hysteria2 / UDP](./images/fallback-flow.png)

## 七、验证与日常维护

- **检查出口：** 连上后打开 `https://api.ipify.org`，显示的应该是服务器 IP。
- **检查 AI 服务：** 能打开 chatgpt.com 和 gemini.google.com，说明出口地区没有问题。
- **看日志：** 用 `journalctl -u xray -n 50` 和 `journalctl -u hysteria-server -n 50`。
- **看登录情况：** `fail2ban-client status sshd` 看封了多少 IP。`last -i` 看谁登录过，不认识的 IP 要马上查。
- **定期重启：** 如果 `/var/run/reboot-required` 这个文件存在，说明内核已经更新，找个空闲时间重启一次。
- **流量：** 在 Vultr 后台能看到本月用了多少，超出套餐的部分会另外收费。

## 八、常见问题

1. **能连上但很慢：** 先检查 BBR 有没有生效。还慢就换 Hysteria2，它在丢包多的晚高峰通常更好。
2. **偶尔断几分钟：** 多半是国内到服务器的线路短时波动，服务器本身没事。用带 fallback 的 Clash 配置，断了会自动切换。
3. **Reality 连不上：** 检查客户端填的 `pbk` 是不是公钥，不是私钥。再检查 `sni`、`sid` 是否和服务端一致，本机时间误差是否超过 90 秒。
4. **Hysteria2 连不上：** 确认 ufw 已经放行 UDP，端口跳跃规则还在，客户端填了 `mport`。有些网络会直接丢弃 UDP，那种环境只能用 Reality。
5. **IP 被封：** 新开一台机器，换个机房或换个 IP，按本教程重新部署一遍，配置照搬，只需要换 IP。

## 九、交给 Grok Bot 来搭：你只做几件它做不了的事

上面八节，我们实际是交给 Grok Bot 做的。它有自己的一台 Linux 电脑，能调 Vultr API、SSH 进服务器、跑测试；碰到付款、登录、读你电脑这类动作，会停下来等你。整套流程分三段。

### 1. 开机前：你给钥匙，它开门

- **说清楚要什么：** 比如「Vultr 东京，1 核 1GB，Ubuntu 22.04，VLESS + Reality，带 Hysteria2 备线，先别动现有节点」。红线写在前面，它会照着守。
- **API 密钥走密钥表单：** 它会弹一个输入框，你把 Vultr API Key 填进去。它看不到明文，只能在命令的环境变量里用。
- **API 返回 401 先别急着换密钥：** 我们第一次就是这样，返回内容写的是「未授权的 IP 地址」。Vultr 的 API 访问控制按来源 IP 拦截，去后台把它那台电脑的出口地址加进白名单就行。
- **账号被冻或要验证付款：** 只有你能处理。它会先确认没开机器、没扣款，等你处理完再从断点继续。

### 2. 搭的时候：它做，并且自己验

- 开机器、上传 SSH 公钥、更新系统、加固、装 Xray 和 Hysteria2，都由它在服务器上完成。
- 伪装站点先在服务器本机做一次 TLS 1.3 握手，能通再写进配置。
- 加固前先只读审计一遍，再按优先级改。改 SSH 时，第一个会话一直开着，每改一步另开新连接验证。
- 出口验证用三条命令：看出口 IP；看 `chatgpt.com/cdn-cgi/trace` 的地区；不带密钥请求 `api.openai.com/v1/models`，返回 401 说明请求已经到达，返回 403 才是地区被拦。

### 3. 搭完以后：客户端、排障和值守

- **客户端配置：** 它直接给你 v2rayN 能导入的链接，以及手机 FlClash 用的 Clash 配置，三条线路放进 fallback 组。
- **电脑上的排障：** 浏览器能用、命令行不行时，它可以在你批准后只读检查你的电脑：看 TUN 有没有真的起来，环境变量里的代理端口对不对。
- **值守：** 让它建一个定时任务，比如每天 8 点到 23 点每三小时只读检查一次登录来源、配置改动、新端口和服务状态。日常被 fail2ban 挡住的爆破不打扰你，有异常才提醒。
- **断线排查：** 你说「连不上」，它先看服务器日志，确认服务器有没有收到你的连接，再判断是服务器的问题，还是你到服务器之间的线路。

### 你亲手要做的

![分工对照：Bot 负责开通、加固、安装和验证，你只做密钥、白名单、付款、登录和批准读电脑这五件事](./images/grokbot-division.png)

回头数一遍，我们亲手做的只有五件事：填 API 密钥、改 API 白名单、验证付款、重新登录一次账号、批准它读你的电脑。其余都可以交给它。

> 提醒：服务器的初始 root 密码和各种密钥会留在它的工作目录里，加固完成后让它清理掉。分享配置链接时，也只发给你自己的设备。
