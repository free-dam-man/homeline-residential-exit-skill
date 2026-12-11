# 推荐主路径：多国热备 + 一个入口 + 一份订阅（2026-12-11）

这是现在的**推荐主路径**。旧的「每国一个 Docker 网关 + 每国一个独立 Xray 端口」保留在 SKILL.md 第 3 节，作为**旧方案**，不再推荐。

本文件和相关模板只含占位符：没有真实服务器 IP、出口 IP、UUID、密钥、域名或订阅地址。

## 架构

```text
手机/电脑客户端
  │  一份订阅，里面每个国家一条链接
  ▼
你已有的一个入口（任意一台你自己的 VPS 上已有的 VLESS 入站，端口不变）
  或：没有现成入口时，新建一个独立入站，仍然只对外开这一个端口
  │  每个国家一个独立用户（UUID），按用户分流
  ├── 用户 hl-jp → 本机 SOCKS 127.0.0.1:<JP_SOCKS>
  ├── 用户 hl-kr → 本机 SOCKS 127.0.0.1:<KR_SOCKS>
  ├── 用户 hl-us → 本机 SOCKS 127.0.0.1:<US_SOCKS>
  ├── 用户 hl-uk → 本机 SOCKS 127.0.0.1:<UK_SOCKS>
  └── 用户 hl-hk → 本机 SOCKS 127.0.0.1:<HK_SOCKS>
        │
        ▼
Mihomo（只监听 127.0.0.1）每个国家一个 <CC>-HOME fallback 组
  ├─ 1) 该国 Docker 粘住主线（网关容器 OpenVPN + 本机 SOCKS，带 kill switch）
  └─ 2) 该国 <CC>-OVPN-POOL 热备池（Mihomo 用户态 OpenVPN，url-test 选延迟低的）
        │
        ▼
VPN Gate 志愿者节点 → 出口 = 该国志愿者节点 IP
```

要点：

- **对外一个端口**：客户端只连入口的那一个端口，国家由所用的用户（UUID）决定。不需要每个国家再开一个公网端口。
- **一份订阅**：一个订阅文件/地址里包含所有国家的链接，同一个地址、同一个端口，不同 UUID，不同显示名。
- **中转不绑定某一台机器**：入口可以是你自己任何一台已有的入口，只要它和 Mihomo 在同一台机器上（本机 SOCKS 互通），或者你自己能安全地把两者接通。不要求是某个特定地区的机器。
- **显示名用对应国家的家宽名**：`🇯🇵 日本家宽`、`🇰🇷 韩国家宽`、`🇺🇸 美国家宽`、`🇬🇧 英国家宽`、`🇭🇰 香港家宽`。名字只是标签，交付时仍以实测出口国家为准。

## 组件和模板

| 作用 | 模板 | 说明 |
|---|---|---|
| 拉候选、测延迟、连上后验国家、生成 Mihomo 运行配置、定时刷新 | `templates/refresh_pool.py.example` | 去敏重写版。运行参数见 `templates/homeline.env.example` |
| Mihomo 运行配置的静态样例 | `templates/mihomo-homeline.example.yaml` | 看结构用；实际运行配置由 refresh 脚本生成 |
| 在已有 Xray 入口上追加按用户分流 | `templates/xray-hub-relay.example.json` | 只追加用户、出站、规则 |
| Docker 粘住主线网关 | `templates/gateway-v2-entrypoint.sh.example` 等旧方案模板 | 主线部分沿用旧方案的网关 |
| 生成一份多国订阅和二维码 | `templates/make_subscription.py.example` | 从本机私有 JSON 读 UUID，不写死任何值 |

## 步骤

1. **只读扫描**：`templates/scan-vps.sh`。确认 TUN、Docker、已有入口和监听端口。已有入口属于「原有服务」：动它之前要先给使用者看方案并得到同意，先备份。
2. **每国 Docker 粘住主线**（可选但推荐）：按旧方案第 3 节步骤 3–5 建网关，SOCKS 只发布在 `127.0.0.1`。把各国网关的本机 SOCKS 端口写进 `docker_gws.local.json`（格式见 refresh 脚本说明），凭证写进 `homeline.env`。
3. **Mihomo**：安装一个支持 `type: openvpn` 的 Mihomo，固定版本。把 `refresh_pool.py.example` 复制为 `refresh_pool.py`，配置 `homeline.env`，先 `--dry-run` 看各国候选和验证结果，再 `--once` 生成 `runtime.yaml` 并启动 Mihomo，之后用 systemd 以守护模式运行。
4. **中转**：按 `xray-hub-relay.example.json` 在入口上为每个国家追加一个用户、一个指向该国本机 SOCKS 的出站、一条按用户分流的规则。`xray run -test` 通过后再重载入口，并确认入口原有节点仍然可用。
5. **订阅**：用 `make_subscription.py.example` 生成一份包含全部国家的订阅和二维码。
6. **验证**：每个国家经对外入口连续 3 次 `generate_204`，查出口国家/城市/ASN/hosting，再用外部真实客户端连一次。

## refresh 脚本做什么

1. 从官方 VPN Gate API `https://www.vpngate.net/api/iphone/` 拉候选。默认跳过 SoftEther 运营网段（`public-vpn*` / `219.100.37.*`）。可选的本机 seeds 文件只放在你自己机器上，不提交。
2. TCP OpenVPN 握手探测，记录握手延迟。
3. **优先延迟更低的点**：每国按握手延迟从低到高（同延迟再看 API Speed）排序，取前一批做下一步。
4. **连上后核对**：为候选启动一个一次性 Mihomo（只有这一个 OpenVPN），经它查出口国家；国家不符丢弃；再用 ip-api 查 `hosting`，`hosting=true` 丢弃。每国最多保留 8 个通过验证的热备，仍按握手延迟从低到高排。
5. 生成运行配置：每国 `<CC>-OVPN-POOL`（url-test，`interval: 10`、`tolerance: 50`、`lazy: false`、`expected-status: 204`）；每国 `<CC>-HOME`（fallback：Docker 主线在前，热备池在后，`interval: 8`）；每国一个只监听 `127.0.0.1` 的 SOCKS 入口。没有任何可用成员的国家落到 `REJECT`，不会从 VPS 自己的 IP 出去。
6. 通过 Mihomo 控制器重载并预热各组。守护模式每 900 秒刷新一次；任一国家通过验证的热备少于 2 个时，下次 180 秒后再刷。

OpenVPN 所需的 CA / 客户端证书 / 客户端私钥在运行时从 API 返回的公开 `.ovpn` 配置里读取，模板本身不内置任何密钥。

CDN 分流（部分静态/视频域名走 VPS 直连）默认**关闭**；打开后这些域名看到的是 VPS 的机房 IP。

## 实测情况（如实）

2026-12-11 在运维者自己的部署上：

- 经同一个入口端口，日本、韩国、美国、英国、香港五个用户都连续 3 次返回 204，实测出口国家与名字一致。这是服务器侧经入口测试，不是手机端测试。
- 热备数量：日本、韩国、美国各有数个；香港只有 1 个；英国为 0（只剩 Docker 主线）。英国、香港的热备经常很稀。
- 纯净度：五个出口当天 ip-api 都是 `hosting=false`；但 proxycheck 上美国、英国较干净，日本、韩国、香港出现代理标记。**不能说五国都是高纯净家宽。**
- 掉线切换耗时**没有实测**（没有人为掐断主线计时）。
- 当天之后旧的每国直连端口已停用，只保留一个入口端口和一份订阅。

## 模板验证状态

`templates/refresh_pool.py.example` 是按运维部署的逻辑去敏重写的，不是原文件的逐字副本。本次在另一台机器上只做了语法检查和一次 `--dry-run`：API 拉取和握手探测有结果，但一次性 Mihomo 的连上后核对在那台机器上全部失败（隧道握手完成但数据不通），所以**整条模板流程未在干净环境复现通过**。使用前请先 `--dry-run`，看 `[verify] PASS` 是否出现，再决定是否启用。

## 口径

- VPN Gate 志愿者节点 = **志愿者家宽**，不是严格意义上的正式真家宽，也不是机场。
- 节点会掉、IP 会变，没有 SLA；住宅出口不等于匿名。
