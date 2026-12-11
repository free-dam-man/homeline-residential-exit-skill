# 🏠 家宽出口节点 Skill：让你的 AI 帮你在自己的 VPS 上搭一条「住宅 IP」线路

> 机房 IP 太"假"？把这个仓库丢给你的 AI，它会一步一步问你要哪个国家，然后在你自己的 VPS 上搭出一条**出口是真实运营商宽带 IP** 的 VLESS+Reality 线路，最后给你一个链接和二维码，扫码就能用。

## 这是什么

一份给 AI 用的部署说明书（Skill）。推荐主路径（2026-12-11 落地）：

```text
你的手机/电脑 → 一份订阅（多个国家，名字如「🇯🇵 日本家宽」「🇰🇷 韩国家宽」…）
  → 你已有的一个入口，对外只用这一个端口（没有现成入口才新建一个）
  → 入口按用户（UUID）分流到各国本机 SOCKS（只绑 127.0.0.1）
  → 该国 Mihomo fallback：Docker 粘住主线 → Mihomo OpenVPN 热备池（检测更快，优先延迟更低的点）
  → VPN Gate 志愿者节点 → 互联网（出口 = 该国志愿者节点 IP）
```

- **一个入口 + 一份订阅 + 对外一个端口**是推荐做法，不是可选附加项。
- 中转挂在**你自己已有的一个入口**上即可，不要求是某一台特定机器或特定地区。
- 候选来自官方 VPN Gate API；候选连上后经隧道实测出口国家，国家不符或 `hosting=true` 的丢弃。
- 旧方案「一个国家一个端口、每国一个独立 Xray」仍保留在 SKILL.md 第 3 节，仅作参考，不再推荐。

全部用免费的东西：VPN Gate 公开节点 + 开源 Xray / Mihomo + Docker。只需要你有一台 VPS。

详见 [`docs/MAIN-PATH-HUB.md`](docs/MAIN-PATH-HUB.md)。

## 实测状态（如实）

**2026-12-11 推荐主路径（服务器侧经同一个入口端口测试，非手机端）：** 日本、韩国、美国、英国、香港五个用户都连续 3 次返回 204，实测出口国家与名字一致。热备：日本、韩国、美国各有数个，香港 1 个，英国 0 个。纯净度各国不一，不能说五国都高纯净。掉线切换耗时未实测。详见 [`docs/MAIN-PATH-HUB.md`](docs/MAIN-PATH-HUB.md)。

以下是旧方案（一国一个端口）的早期实测记录：

2026-10-21 在一台 512MB Debian 13 VPS 上，**只照本仓库从零重搭了一遍**（见 SKILL.md 第 2D 节）：

| 国家 | 状态 | 说明 |
|---|---|---|
| 🇰🇷 KR | ✅ 跑通 | 出口为韩国大型运营商宽带，非机房标记 |
| 🇯🇵 JP | ✅ 跑通（⚠️ 非真家宽） | 排名靠前的 JP 节点大多在 SoftEther 网段（AS36599），不是家庭宽带；新版脚本默认排除，需你同意才用 |
| 🇺🇸 US | ✅ 跑通 | 美国地区运营商，非机房标记，是否家宽待确认；可用节点很少 |
| 🇰🇷🇺🇸 KR+US（第二台机） | ✅ 跑通 | 另一位测试者在 GCP e2-micro（Debian 12，约 1GB 内存，原有 Xray 和 shadowsocks 未受影响）上实测，KR、US 出口都是家庭宽带运营商；手机端待测 |
| 🇬🇧 UK | ❌ 未建成 | 测试时 VPN Gate 上没有英国节点 |

- 服务器端探测 + 外部真实 Xray 客户端都已验证出口国家；kill switch 实测不漏 VPS 本机 IP。**手机端测试待补**，欢迎反馈。
- 住宅节点会掉线、IP 会变。网关每分钟测一次真实流量，断流自动重启，链接不变。
- **定时巡检换节点是可选的**（`templates/heal.sh.example`，间隔自定）；不装也能用，节点彻底死了再手动重扫即可。

技术总结见 [`docs/TECH-SUMMARY.md`](docs/TECH-SUMMARY.md)。

## 现在的主路径包含什么

- 每国 **Docker 粘住主线 + Mihomo OpenVPN 热备池** + `fallback`
- **更快的掉线检测**：热备池 `url-test` 约 10 秒、国家 `fallback` 约 8 秒、`lazy: false`、`expected-status: 204`；池子每 900 秒刷新，某国热备少于 2 个时 180 秒后再刷；每国最多 8 个热备
- **优先延迟更低的点**：候选按握手延迟从低到高排序后再做连上后核对
- **连上后强制验国家**，并拒绝 `hosting=true`（池子里的国家标记会撒谎）
- 候选源用官方 VPN Gate API；不要依赖已 404 的第三方 FraudScore CSV
- **挂在已有入口上做中转**：每个国家一个用户，按用户分流到该国本机 SOCKS
- **对外一个端口，一份订阅包含多国**，显示名用对应国家的家宽名

说明：[`docs/MAIN-PATH-HUB.md`](docs/MAIN-PATH-HUB.md) · 模板 [`templates/refresh_pool.py.example`](templates/refresh_pool.py.example) · [`templates/xray-hub-relay.example.json`](templates/xray-hub-relay.example.json) · [`templates/make_subscription.py.example`](templates/make_subscription.py.example) · [`README_UPGRADE.md`](README_UPGRADE.md) · [`docs/mihomo-multicountry.md`](docs/mihomo-multicountry.md) · [`docs/post-connect-geo-gate.md`](docs/post-connect-geo-gate.md) · 当日实录 [`docs/FIELD-NOTES-2026-12-11.md`](docs/FIELD-NOTES-2026-12-11.md)

**口径：** VPN Gate 志愿者节点 = **志愿者家宽**，不是机场，也不要写成「五个都是高纯净真家宽」。实测里各国代理标记不一样；英国/香港热备经常很稀（当天香港 1 个、英国 0 个）；故障切换耗时没有实测，以你自己的压测为准。

**模板状态：** `refresh_pool.py.example` 是去敏重写版；本次未在干净环境复现通过整条流程，使用前先 `--dry-run`。

## 怎么用（交给你的 AI）

1. 准备一台能装 Docker 的 Linux VPS，以及能改防火墙/安全组的权限。
2. 把本仓库（尤其是 `SKILL.md` 和 `templates/`）交给你的 AI 助手，说："按这个 Skill 帮我部署一条家宽线路"。
3. AI 会**向导式**一步步问你：要哪些国家、挂在哪个已有入口上……你自己选。默认对外一个端口、一份订阅。
4. AI 部署后必须**实测出口**（国家、运营商、是否机房标记），测出来是什么就如实告诉你，不会夸大。
5. 拿到一份包含多国的订阅和二维码，导入 Shadowrocket / Clash / sing-box / v2rayN 即可。

### 小白一键启动口令（整段复制，丢给 Muse 或其他 AI）

```
请按这个公开仓库的 SKILL.md「推荐主路径：多国热备 + 一个入口 + 一份订阅」，帮我在我的 VPS 上搭志愿者家宽出口，最后给我一份能导入客户端的订阅和二维码：
https://github.com/free-dam-man/homeline-residential-exit-skill

我需要准备的：一台能装 Docker、支持 TUN 的 Linux VPS；如果 VPS 上已经有一个代理入口（比如某个 VLESS 端口），告诉你它的端口或名字就行，没有也没关系。

规则：
1. 先完整读 SKILL.md 的推荐主路径，以及 docs/MAIN-PATH-HUB.md；templates/ 里的去敏模板（refresh_pool.py.example、mihomo-homeline.example.yaml、xray-hub-relay.example.json、make_subscription.py.example）能用就直接用。旧的「一个国家一个端口」方案不要用，除非我明确要求。
2. 只用免费方案，不开任何付费服务，不替我注册账号。
3. 不要问我密码。你先在自己那边生成一把专用的 ed25519 钥匙（注释写 homeline-agent），给我一条命令让我粘到 VPS 终端执行（把公钥加进 authorized_keys，并打印 VPS 的公网 IP），我只回你 IP 和用户名（默认 root）。私钥留在你那边。交付时附上撤销命令：sed -i '/homeline-agent$/d' ~/.ssh/authorized_keys。我不会用终端的话，就在你的远程浏览器里打开 VPS 商家的网页控制台，我自己登录，你来操作。
4. 连上后先跑只读扫描 templates/scan-vps.sh，不装、不改任何东西。然后给我一份带默认值的方案：国家默认日本、韩国、美国、英国、香港；对外入口默认挂在我已有的一个入口上做中转（没有就新建一个端口）；对外只用一个端口；所有国家放进同一份订阅；节点名用对应国家的家宽名，例如「🇯🇵 日本家宽」「🇰🇷 韩国家宽」「🇺🇸 美国家宽」「🇬🇧 英国家宽」「🇭🇰 香港家宽」。方案编好号，我回数字改某项，回「继续」或没反对就开工。只有三种情况必须停下等我：机器没有 TUN、要改动已有入口或已有服务的现有配置、有破坏性操作。
5. 每个国家：Docker 粘住主线 + Mihomo OpenVPN 热备池；掉线检测用较快的参数（热备池 url-test 约 10 秒、国家 fallback 约 8 秒、lazy: false、expected-status 204）；候选按握手延迟从低到高优先；候选源用官方 VPN Gate API（https://www.vpngate.net/api/iphone/）。
6. 候选连上后必须经隧道实测出口国家，国家不符就丢弃；ip-api 显示 hosting=true 的也丢弃。
7. 中转：在入口上给每个国家加一个独立用户，按用户分流到该国的本机 SOCKS（只监听 127.0.0.1）。改已有入口前先备份，只追加、不删改原有用户和规则，改完先确认原有节点还能用。
8. 你自己验证：每个国家经对外入口连续测 3 次 generate_204，查出口 IP 的国家、城市、运营商/ASN、是否机房；再用真实客户端从外部连一次。国家不对、是机房、某个国家暂时没有可用节点或热备很少（英国、香港经常这样），都直接如实告诉我，由我决定。
9. 最后给我：一份订阅（含全部国家）和它的二维码，各国出口实测结果（标明测量时间），遇到的坑和解决办法。UUID、密钥、订阅地址只发给我，不写进任何公开的地方。
```

> ⚠️ AI 不应擅自改动你 VPS 上已有的服务和端口。挂到已有入口做中转时，AI 要先备份、只追加用户/出站/规则，并在你同意后才改；改完确认原有节点仍可用。

更多细节、踩坑记录见 [`docs/DETAILS.md`](docs/DETAILS.md) 和 [`SKILL.md`](SKILL.md)，上游来源审计见 [`templates/SOURCES.md`](templates/SOURCES.md)。

## 🙋 欢迎实测反馈

请在 [Issues](../../issues) 里贴你的结果（**不要贴 IP、UUID、密钥、链接等敏感信息**）：VPS 厂商与内存、国家、是否跑通、出口 ASN/运营商、手机端是否能用、遇到的坑。

## 致谢

- 候选节点排序、接收 UDP 节点、失败信号立即跳过等思路参考了 [vpnbox](https://github.com/sajadinmaker/vpnbox)（MIT）。
- [Xray-core](https://github.com/XTLS/Xray-core)、[microsocks](https://github.com/rofl0r/microsocks)、[VPN Gate](https://www.vpngate.net/) 志愿者。

## 免责声明

- 本项目仅供学习与网络技术研究，请遵守你所在地及 VPS 所在地的法律法规和服务条款。
- VPN Gate 节点由志愿者提供，可用性、速度、安全性均无保证；请勿用于违法用途，勿公开分享你的线路。
- 住宅出口不等于匿名，也不保证任何服务不封号。使用后果自负。

## License

[MIT](LICENSE)
