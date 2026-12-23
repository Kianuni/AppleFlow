# Changelog

All notable changes to **AppleFlow** are documented in this file.

## [v1.0.5](https://github.com/Kianuni/AppleFlow/releases/tag/v1.0.5) (2026-12-23)

### 双版本兼容拆分与文档同步 (`< 27.3` & `27.3+`)
- 调整默认通用规则集（`Apple-PCC`、`Apple-AI-All` 及 7 大客户端标准模块）：仅保留对 `< 27.3`（`26.0 - 27.2.1`）与 `27.3+` 双向零副作用的 4 条纯 PCC / 资格备用域（`smp-device-content.apple.com`、`mask-api.fe2.apple-dns.net`、`apple-relay.mask.apple-dns.net`、`apple-carry-relay.cloudflare.com`），从默认通用列表中移出 `gs-loc-cn.apple.com` 与 `bag.itunes.apple.com`，避免影响国内 Wi-Fi 辅助定位与国区 App Store 访问。
- 新增 `27.3+` 可选专项模块 `modules/AppleFlow-SiriAI-CHA.sgmodule`：专供不使用大陆简体中文 Siri、改为繁体中文（台湾）或英文开启玻璃球 `Siri AI (Beta)`（含仅改 `RegionCode = LL` 保留 `CH/A` 后缀）的场景按需选用，与默认简体中文 Siri 通用模块彻底解耦。
- 同步更新 `README.md`、`README_EN.md` 与在线工作台说明，覆盖 `Erosion-CN v1.0.12+` 在 `iOS 26.0 - 27.4 beta` 下的双版本兼容用法。

**Full Changelog**: https://github.com/Kianuni/AppleFlow/compare/v1.0.4...v1.0.5

---

## [v1.0.4](https://github.com/Kianuni/AppleFlow/releases/tag/v1.0.4) (2026-12-23)

### 分流规则更新 (Routing Rules)
- 新增 6 条保留 `CH/A` 销售地区后缀与 `iOS 27.3.1` 场景下的轻量化资格与 PCC 备用中继域名：`gs-loc-cn.apple.com`、`bag.itunes.apple.com`、`smp-device-content.apple.com`、`mask-api.fe2.apple-dns.net`、`apple-relay.mask.apple-dns.net`、`apple-carry-relay.cloudflare.com`。
- 同步更新 `Apple-PCC`、`Apple-AI-All`、`AppleFlow-All` 规则集、7 大客户端模块、在线工作台 `docs/rules-data.js` 及 Clash / Mihomo / Stash `fake-ip-filter`（保持 `guzzoni.apple.com` 直连，不代理 `icloud-content.com` 与安装包下载域名）。

**Full Changelog**: https://github.com/Kianuni/AppleFlow/compare/v1.0.3...v1.0.4

---

## [v1.0.3](https://github.com/Kianuni/AppleFlow/releases/tag/v1.0.3) — 2026-12-16

### 分流规则与文档更新 (Routing Rules & Docs)
- **补齐 `Apple-AI-Ext` 的 xAI / Grok 域名**：在 `Apple-AI-Ext`、`Apple-AI-All`、`AppleFlow-All`、7 大客户端模块与在线工作台同步新增 `DOMAIN-SUFFIX,x.ai` 与 `DOMAIN-SUFFIX,grok.com`。
- **更新 `iOS 27.3 正式版 (24C69)` 边界说明**：明确外版设备可继续正常使用 AppleFlow；国行（`CH/A`）在 `27.3 beta 2+` 与 `27.3 正式版` 已封堵 `worse_query` 并切入本土千问策略，需完整海外版 Apple 智能 / PCC 的国行设备请停留在 `iOS 27.0 – 27.2.1`。

**Full Changelog**: https://github.com/Kianuni/AppleFlow/compare/v1.0.2...v1.0.3

---

## [v1.0.2](https://github.com/Kianuni/AppleFlow/releases/tag/v1.0.2) — 2026-12-12

### 分流规则升级 (Routing Rules)
- **新增 iOS 27 / 27.3 在线 Siri AI 云端接口分流（[#2](https://github.com/Kianuni/AppleFlow/issues/2)）**：在 `Apple-PCC`、`Apple-AI-All`、`AppleFlow-All` 规则集、7 大客户端模块、在线工作台生成器及 Clash / Mihomo / Stash `fake-ip-filter` 中同步补齐 `DOMAIN,api-siri-prod.apple.com`，解决在线 Siri AI 请求落入 `Apple_All` 直连导致的连接报错，同时不影响 `guzzoni.apple.com` / `*.siri.apple.com` 的中文语音与来电筛选直连。

**Full Changelog**: https://github.com/Kianuni/AppleFlow/compare/v1.0.1...v1.0.2

---

## [v1.0.1](https://github.com/Kianuni/AppleFlow/releases/tag/v1.0.1) — 2026-11-14

### 分流规则升级 (Routing Rules)
- **补齐 `Apple-PCC` 盲签名与相册「高质量消除」闭环**：新增 `*.issuer.apple.com`（PCC 盲签名令牌签发）与 `*.ropes.apple.com`（PCC ROPES 隐私推理网关），配合 `mask*.icloud.com`、`ss-cleanup-proxy-prod.us-east-1m.app.apple.com` 与 `*.app.apple.com`，彻底解决因规则被 `Apple_All` 截胡直连导致的相册高质量消除 `PrivateCloudComputeError Code=32033` 报错。
- **全面升级 `Apple-AI-Ext`（扩展至 25 条精选生产域名）**：
  - **OpenAI / ChatGPT**：新增 ChatGPT 高级实时语音 (Advanced Voice) WebRTC 域名（`chatgpt.livekit.cloud`、`host.livekit.cloud`、`turn.livekit.cloud`）、`sora.com`、`chat.com`、`oaistatsig.com` 及 `openai.com.cdn.cloudflare.net`；
  - **Anthropic / Claude**：新增 `claudeusercontent.com`（Claude Artifacts 代码/网页预览沙盒与附件渲染）及 `claude.com`；
  - **Google 视觉识图与 Gemini（精准去误伤）**：**移除宽泛的 `DOMAIN-SUFFIX,googleapis.com` 与 `DOMAIN-SUFFIX,gstatic.com`**（避免劫持 YouTube、Google 地图、网页字体等日常请求去美区），改为仅保留 `lens.google.com` 并精准收录锁美区的 **Gemini / AI Studio / DeepMind** 核心域名（`gemini.google.com`、`gemini.gstatic.com`、`generativelanguage.googleapis.com`、`proactivebackend-pa.googleapis.com`、`robinfrontend-pa.googleapis.com`、`aistudio.google.com`、`alkalimakersuite-pa.clients6.google.com`、`deepmind.google`）。
- **补齐 IPv6 推送网段同步**：同步在线工作台 `Apple-APNs-Direct` 规则预览与 Sing-box 导出的 4 条苹果官方 APNs `IP-CIDR6` 子网。

### 在线工作台与配置体检 (Web Studio & Config Doctor)
- **新增代理节点层 `UDP / QUIC` 能力排雷**：Config Doctor 现可直接在本地检测节点参数级的 QUIC/UDP 隐患（Surge 的 `udp-relay=false`、`block-quic=on`、纯 `HTTP/HTTPS` 代理协议、Shadowsocks/SOCKS5 漏写 `udp-relay=true`；以及 Clash / Mihomo / Stash YAML 节点的 `udp: false` 或漏声明 `udp: true`），并在本地内存自动脱敏抹除节点地址/密码时无损保留布尔检测标志。
- **优化在线出口探针**：将仅支持客户端双向证书 (mTLS) 的私有端点替换为 `apple-relay.fastly-edge.com`，消除 Safari 浏览器端假超时误报。
- **排障指南完善**：补充相册「高质量消除」`Code=32033` / `QUIC-BLOCK` 排查清单与自建 VPS 防火墙 UDP 443 放行说明。

**Full Changelog**: https://github.com/Kianuni/AppleFlow/compare/v1.0.0...v1.0.1

---

## [v1.0.0](https://github.com/Kianuni/AppleFlow/releases/tag/v1.0.0) — 2026-11-13

- 首个正式版本发布：专为 iOS / iPadOS / macOS 26–27 打造的 **100% 零 MitM** Apple 智能与中文 Siri 极简分流方案。
- 支持 Surge 5/6、Loon、Shadowrocket、Stash、Mihomo (Clash Meta)、Quantumult X、Sing-box 7 大客户端模块与正交规则集。
- 上线纯本地自动脱敏「配置体检 (Config Doctor)」与四通道实际出口区域探针（https://kianuni.github.io/AppleFlow/）。
