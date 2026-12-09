---
title: 让 AI 带我刷了一台 Redmi AC2100：短测全过，晚上还是被 OOM 杀了三次
subtitle: 一台做中继的旧路由器，改成全屋透明代理网关的七天
date: 2026-12-07
tags:
  - OpenWrt
  - AI 编程
  - 网络
---

11 月 30 日，我把网线插进 Redmi AC2100 的 LAN 口，回到电脑前告诉 Codex：网线接好了，可以检查刷机条件了。

原厂后台能打开，型号 RM2100，固件 MiWiFi `2.0.23`，都对得上。SSH 却一直超时。

我想试试让 AI 带着做一次硬件活，结果第一天就卡在一个连不上的端口上。

这台路由器原本在家里做无线中继。我想把它改成一个独立网关：手机、电脑、电视连上它就能分流，不用逐台配代理；连原来的主 Wi‑Fi，一切照旧。

做完回头看，Codex 核对得比我细，分区大小、哈希、日志，一样不落。可要不要往下走、短测过了算不算数，最后还是得我拍板。

## 串口线还没到，先等着

SSH 不通，原计划是走串口：从 Bootloader 用 TFTP 把 OpenWrt 临时加载到内存，先跑起来再说。Codex 把 RM2100 专用的 `initramfs-kernel` 下载好，SHA‑256 也和官方清单对过了。

问题是 USB‑TTL 还没到货，Windows 里自然找不到 COM 口。我只能守着一根网线干等。

转机出在原厂固件自己身上。它的 Web 后台登录后有个命令注入漏洞，能直接开出 root。串口线还没寄到，倒先从网页后台进去了，这处最出乎我意料。

Codex 沿着那根网线验证了 root SSH 能登录，我才同意放下串口方案，改走有线首刷。

## 切启动分区那一下

动闪存之前，先把退路备齐。九个分区（Bootloader、设备配置、无线校准数据和两套固件）都备份到电脑上，每份大小和分区表对过，路由器和电脑两头的 SHA‑256 也逐份比过。

还有一个容易漏的问题：电脑本来也经 Redmi 上网，它一重启，电脑就跟着断。我在现场把电脑的上网路径挪开，只留那根直连网线做管理。

Codex 把官方的 OpenWrt 25.12.6 镜像写进 `kernel1` 和 `rootfs0`，读回来哈希一致，才去改启动标志。原厂 Bootloader 一个字节没动。

切启动分区那一下，我挺紧张的，盯着屏幕等它重启。

它起来了，有线能进 OpenWrt，再重启一次也稳。救砖工具和原厂镜像还在电脑里备着，好在没用上。

## 先让它能正常上网，再谈代理

OpenWrt 第一次启动，Redmi 和主路由的管理地址撞了，都是 `192.168.1.1`。我靠那根直连网线确认自己进的是哪一台。

Codex 把 Redmi 的下游挪到 `192.168.8.1/24`，有线口和两个 Wi‑Fi 频段放在一起。上联还是 2.4 GHz 无线，从主路由拿地址，再做 NAT。电脑重新拿到 `192.168.8.243`，国内网站和 OpenWrt 官网都返回 200，这时代理还关着。

这一步我特意留作对照。以后网页打不开，先看终端能不能到 Redmi、Redmi 能不能直连上网，最后才轮到代理。

等后面代理也接上，整台网关的流量是这么走的：

![Redmi 网关的流量路径](./images/topology.png)

主路由那边什么都不用改，家里别的设备连原来的 Wi‑Fi 照常走。

## 电脑上能用的节点，路由器上超时

我本来想直接用电脑上的 Shadowsocks。Windows 客户端自己的 SOCKS 能打开 Google 和 YouTube，可它存的服务器字段解析不出标准域名或 IP。Codex 拿两条活动连接的 IP 去路由器上单测，两次都超时。

只好换一个 Hysteria 2 节点。Codex 在路由器上临时跑客户端，比了两种端口：固定 UDP `443` 时，Google 1.16 秒返回 204，YouTube 首页 3.46 秒返回 200；只用跳跃端口时，客户端说握手成功，两个请求却都在 5 秒内超时。

那就固定 `443`。

启用 PassWall 之后，又卡在了 DNS：本地 SOCKS 和 DNS 转发的端口没对上，节点明明能用，下游就是解析不了 Google。改对之后，两个 Wi‑Fi 频段都打开了 Google、YouTube 首页和百度。停掉代理，国内网站照常；重启路由器，规则和进程自己回来。

## 晚上又断了，这次 Wi‑Fi 还连着

12 月 2 日，我想换洛杉矶的 VLESS 节点，跟 Codex 说先单独测，测过了再改默认。`443` 和 `8443` 两个入口都通过，默认用 `443`，`8443` 留作备用。

12 月 7 日网络开始抽风。我没多想，直接让 Codex 去查，只问了一句：内存不足会不会把代理拖掉？

它先测回程。Redmi 放在离主路由隔了好几堵墙的房间，信号只有 −84 dBm，对主路由 ping 50 次丢 1 次，最慢一次将近 591 ms。再翻内核日志，已经躺着 7 条 Xray 因内存不足被杀的记录，交换空间是零。

我给了两个条件：无线回程先不动，洛杉矶节点也先留着。改法分两步，先开压缩交换；Xray 要是还被杀，再给它加内存软限制。

第一步是 32 MiB 的 zram。Codex 先备份配置，在官方源上模拟安装，确认内核模块对得上 Linux 6.12.112，再启用并设成开机启动。改完，Google、YouTube 首页和百度各测三次，全过。

晚上 22:50 左右，代理又断了。

管理页能开，百度能通，只有 Google 超时。Redmi 没重启，Xray 却在三分钟里被内核杀了 3 次。出事前后的一次采样里，可用内存是 0 KiB，zram 用了 31,972 KiB，几乎填满。

各测三次全过，扛不住一个晚上。

第二步，给 Xray 单独设 `GOMEMLIMIT=24MiB`。这是 Go 运行时的软限制，进程实际占的内存还可能更高。改完，Google 和百度三次全过，YouTube 首页初测只过了 1 次，复测过了 2 次。那晚回程信号还掉到过 −87 dBm。

22:58，新一轮 24 小时观察开始跑，每 30 秒记一次可用内存、zram、Xray 进程和新增 OOM。

## 还没做完的

24 小时观察还没跑完。1080p 连续播 15 分钟、电视端播放，都还没验。路由器要不要挪位置，得我在原位置和新位置各测一轮回程再说。

再断网，我会先开 Redmi 管理页、百度和 Google 三个页面。只有 Google 打不开，就把时间记下来，交给 Codex 去对 Xray 和 OOM 日志。

先让它跑满这 24 小时再说。

## 附：配置清单

- 设备：Redmi AC2100（RM2100），原厂 MiWiFi 2.0.23
- 系统：OpenWrt 25.12.6，`ramips/mt7621`，`mipsel_24kc`，首刷写入 `kernel1` 与 `rootfs0`（SquashFS 根镜像 + UBIFS 覆盖层）；原厂入口为已登录后台的命令注入（CWE‑78）
- 网络：下游 `192.168.8.1/24`，上联 2.4 GHz 无线客户端，WAN 区 NAT
- 代理：PassWall 26.11.23-r1，nftables TCP `REDIRECT`；DNS 走 `dnsmasq-full`、ChinaDNS-NG、`dns2socks`
- 首版节点：Hysteria 2 v2.14.0，固定 UDP `443`，SNI 加 `pinSHA256` 证书指纹校验
- 现用节点：Xray 26.11.9，VLESS + REALITY + Vision，TCP `443`，`8443` 备用
- 内存：zram 32 MiB（LZO，`/proc/swaps` 显示 32,764 KiB），Xray `GOMEMLIMIT=24MiB`
- 观察：12 月 7 日 22:58 起 24 小时，每 30 秒记录一次，初始可用内存 24,500 KiB

## 参考

- [OpenWrt 25.12.6 ramips/mt7621 镜像目录](https://downloads.openwrt.org/releases/25.12.6/targets/ramips/mt7621/)
- [小米官方路由器恢复指南](https://cdn.cnbj1.fds.api.mi-img.com/ics-resources/articles/643f4d73fe3837ff80593ad1.html)
- [MITRE CWE‑78：OS 命令注入](https://cwe.mitre.org/data/definitions/78.html)
- [OpenWrt 防火墙配置](https://openwrt.org/docs/guide-user/firewall/firewall_configuration)
- [Hysteria 2 客户端完整配置](https://v2.hysteria.network/docs/advanced/Full-Client-Config/)
- [PassWall 26.11.23-1](https://github.com/Openwrt-Passwall/openwrt-passwall/releases/tag/26.11.23-1)
- [OpenWrt zram-swap 启动脚本](https://github.com/openwrt/openwrt/blob/v25.12.6/package/system/zram-swap/files/zram.init)
- [Linux 6.12 zram 文档](https://docs.kernel.org/6.12/admin-guide/blockdev/zram.html)
- [Go GC 指南：内存限制](https://go.dev/doc/gc-guide#Memory_limit)
