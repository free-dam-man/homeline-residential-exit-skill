# Field notes — 2026-12-11 (Asia/Shanghai)

Honest operator notes from a live multi-country volunteer-home (VPN Gate) hub refresh.
**No production VPS IPs, UUIDs, subscription URLs, domains, or exit IPs in this file.**

## What landed

1. **Candidate source**
   - Primary list: official `https://www.vpngate.net/api/iphone/`
   - Older third-party FraudScore CSV mirrors returned **404** from the operator host; keep them only as optional fallbacks, do not depend on them.
   - Official API has **no FraudScore**. Ranking must not pretend it still does.

2. **Mihomo detection / failover knobs** (regenerated runtime; see also `templates/mihomo-homeline.example.yaml`)
   - OVPN `url-test`: `interval` 90→**10**, `tolerance` 120→**50**, `lazy` true→**false**, `expected-status` **204**
   - Country `fallback` (HOME): `interval` 30→**8**, same `expected-status` / non-lazy posture
   - Pool refresh: **900s** normal; if any country has fewer than 2 verified OVPN standbys → next refresh **180s**
   - Hot-standby depth: keep up to **8** handshake-alive OVPN candidates per country (was 6)

3. **Post-connect gate** (scrubbed rewrite shipped as `templates/refresh_pool.py.example`; concept in `docs/post-connect-geo-gate.md`)
   - After OpenVPN comes up, measure exit **through** that tunnel.
   - Reject on **country mismatch**.
   - Reject on ip-api `hosting=true`.
   - Pool `CountryShort` / CSV `cc` remain untrusted hints.

4. **Client packaging shape (recommended main path since 2026-12-11)**
   - All countries share **one** existing ingress on the operator's own VPS and **one** subscription; the ingress routes by user/UUID to per-country loopback SOCKS.
   - **One** public port. The older per-country direct ports were retired on the operator deployment.
   - Display names: **🇯🇵 日本家宽 / 🇰🇷 韩国家宽 / 🇺🇸 美国家宽 / 🇬🇧 英国家宽 / 🇭🇰 香港家宽**.
   - Per-country independent Xray ports are the **legacy** shape, no longer recommended.
   - Reusable scrubbed templates: `templates/refresh_pool.py.example`, `templates/homeline.env.example`, `templates/xray-hub-relay.example.json`, `templates/make_subscription.py.example`. See `docs/MAIN-PATH-HUB.md`.

## Standby reality (same day)

After rebuild + verify:

| Country | OVPN hot-standby (approx.) | Notes |
|---|---|---|
| JP | several (≈6) | OK depth |
| KR | several (≈7) | OK depth |
| US | several (≈4) | OK depth |
| HK | **1** | Sparse; triggers 180s refresh |
| UK / GB | **0** | Docker sticky only; no handshake-alive UK OVPN in pool at probe time |

## Purity — measured, not invented

Sources used: ipinfo + ip-api + proxycheck.io (+ similar). **No Scamalytics / no fake FraudScore.**

Common across the five live lines that day:

- ip-api `hosting=false`, `mobile=false`
- Measured country matched the label

Differentiated (do **not** market all five as “high-purity residential”):

| Country | proxycheck (that day) | Notes |
|---|---|---|
| US | proxy=no, risk **0**, type Business/residential-ish Spectrum class ASN | Cleanest on proxycheck among the five |
| UK | proxy=no, risk **0**, residential-class ISP ASN | Clean on proxycheck |
| JP | proxy=yes, type Shadowsocks, risk **66** | Carrier ASN; VPN Gate–typical proxy flag |
| KR | proxy=yes, Shadowsocks, risk **66** | ISP ASN; same caveat |
| HK | proxy=yes, Shadowsocks, risk **66** | HKT ASN; same caveat |

## Classification / SOP honesty

- VPN Gate volunteer exits are **volunteer home / 志愿者家宽**, not “formal residential broadband” in stricter SOP language.
- Do not claim airport-grade SLA, fixed IP, or anonymity.
- Failover **timing** (sticky docker kill → pool pick) was **not** intentionally measured that day (would disrupt live sticky exits).

## What this repo ships

Docs + placeholder templates, including a scrubbed refresh generator. The template was not reproduced end-to-end in a clean environment; run `--dry-run` first. Generate UUID / Reality / SOCKS secrets on **your** host. Never commit filled configs, live exit IP lists, or subscription blobs.
