<h1 align="center"> AppleFlow</h1>

<p align="center">
  <strong>Zero-MitM Routing Engine & Local Config Doctor for Apple Intelligence, Photos High-Quality Clean Up & Mandarin Siri</strong><br>
  Built for iOS / iPadOS / macOS 26–27
</p>

<p align="center">
  <a href="https://kianuni.github.io/AppleFlow/"><strong>Open Interactive Web Studio & Config Doctor</strong></a> ·
  <a href="README.md">简体中文</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://github.com/Kianuni/Erosion-CN">Erosion-CN</a> ·
  <a href="https://github.com/Kianuni/AppleLens">AppleLens</a> ·
  <a href="https://lokeyink.com/">Lokey (Zero-Network iOS Keyboard)</a>
</p>

---

## Overview

**AppleFlow** provides a lightweight, zero-MitM routing rule architecture verified on iOS / macOS 26–27:

1. **Mandarin Siri & Call Screening Stay on Real-IP `DIRECT`**: Keeps `guzzoni.apple.com`, `*.siri.apple.com`, and `*.smoot.apple.com` out of overseas proxies and Fake-IP (`198.18.0.0/15`), preventing Siri connection errors.
2. **Complete Apple PCC & Photos High-Quality Clean Up Above Catch-All Apple Rules**: Routes `gspe1-ssl.ls.apple.com`, `api-siri-prod.apple.com`, `issuer.apple.com`, `ropes.apple.com`, `mask*.icloud.com`, `app.apple.com`, and `apple-relay.*` through your low-latency US proxy with UDP 443 (`QUIC`) enabled, preventing `PrivateCloudComputeError Code=32033` caused by `Apple_All` direct leaks or `QUIC-BLOCK`.
3. **Zero MitM**: Certificate pinning in iOS 27.2+ breaks MitM on `gspe1-ssl.ls.apple.com`. AppleFlow uses zero scripts and zero MitM certificates.
4. **Dual Compatibility Across `< 27.3` and `iOS 27.3 / 27.3.1+`**: Standard `AppleFlow` modules preserve full compatibility across `iOS 26.0 - 27.2.1` and `27.3+` (keeping domestic Wi-Fi geolocation and local App Store traffic untouched). Non-Mainland devices work in full on `27.3+`; Mainland (`CH/A`) devices unlocked via [Erosion-CN (`v1.0.12+`)](https://github.com/Kianuni/Erosion-CN) can continue using standard `AppleFlow` for Mandarin Siri + Writing Tools + ChatGPT (note that `27.3+` blocks cloud Photos Clean Up/Outpaint locally on `CH/A` hardware before network transmission), or use the dedicated optional `modules/AppleFlow-SiriAI-CHA.sgmodule` when running Traditional Chinese (Taiwan) / English `Siri AI (Beta)` while retaining `CH/A`.
5. **Local Auto-Redacting Config Doctor & Exit Region Probe**: Audit your Surge `.conf` or Mihomo / Clash `.yaml` strictly in local browser memory (with automatic proxy credential & subscription URL redaction), and inspect real connected exit regions across split-routing lanes in the [Web Studio](https://kianuni.github.io/AppleFlow/).

## Quick Subscribe

- **Surge (`AppleFlow-Full.sgmodule`, Universal 26.x ~ 27.3+ Mandarin Siri)**: `https://raw.githubusercontent.com/Kianuni/AppleFlow/main/modules/AppleFlow-Full.sgmodule` (supports `#!arguments=Policy:PROXY`)
- **Surge (`AppleFlow-SiriAI-CHA.sgmodule`, Optional 27.3+ `Siri AI Beta` TW/EN & Retained `CH/A`)**: `https://raw.githubusercontent.com/Kianuni/AppleFlow/main/modules/AppleFlow-SiriAI-CHA.sgmodule`
- **Loon (`AppleFlow.plugin`)**: `https://raw.githubusercontent.com/Kianuni/AppleFlow/main/modules/AppleFlow.plugin`
- **Shadowrocket (`AppleFlow.module`)**: `https://raw.githubusercontent.com/Kianuni/AppleFlow/main/modules/AppleFlow.module`
- **Stash (`AppleFlow.stoverride`)**: `https://raw.githubusercontent.com/Kianuni/AppleFlow/main/modules/AppleFlow.stoverride`
- **Mihomo / Clash Meta**: [`modules/AppleFlow-Mihomo.yaml`](modules/AppleFlow-Mihomo.yaml) & [`rules/clash/`](rules/clash/)
- **Combined US AI Rule-Set (`Apple-AI-All`)**: [`rules/surge/Apple-AI-All.list`](rules/surge/Apple-AI-All.list) · [`rules/clash/Apple-AI-All.yaml`](rules/clash/Apple-AI-All.yaml) · [`rules/sing-box/Apple-AI-All.json`](rules/sing-box/Apple-AI-All.json) · [`rules/quantumultx/AppleFlow-All.list`](rules/quantumultx/AppleFlow-All.list)

## Ecosystem · Enable · Route · Observe

**AppleFlow** pairs with **[Erosion-CN](https://github.com/Kianuni/Erosion-CN)** and **[AppleLens](https://github.com/Kianuni/AppleLens)** as the routing layer of our open-source Apple Intelligence ecosystem — covering **device enablement**, **zero-MitM split routing**, and **real-time observability**:

| Stage | Project | Role | What It Solves |
| :--- | :--- | :--- | :--- |
| **1. Unlock & Baseline** | **[Erosion-CN](https://github.com/Kianuni/Erosion-CN)** | iOS / iPadOS system customization & `MobileGestalt` toolkit | Safely enables Apple Intelligence, eSIM, and FaceTime Audio on supported hardware/builds (`CH/A`), backed by in-place verification and dual-vault factory restore |
| **2. Zero-MitM Routing** | **AppleFlow** *(This Repo)* | Minimal zero-MitM rulesets + [Interactive Web Config Doctor](https://kianuni.github.io/AppleFlow/) | Keeps Mandarin Siri (`guzzoni.apple.com`) on real-IP `DIRECT` while steering blind-signing token issuers, PCC relays, and AI extensions cleanly to UDP-enabled US exit nodes |
| **3. Observability & Diagnostics** | **[AppleLens](https://github.com/Kianuni/AppleLens)** | Native macOS MenuBar Radar + Workbench + CLI read-only diagnostics suite | Monitors On-Device / Apple PCC / External LLM traffic live, bridges USB iPhone logs with zero third-party tools, probes 4 exit lanes + QUIC + TLS pinning, and decodes `Apple_Intelligence_Report.json` offline |

```text
  [1. Erosion-CN] Device Enablement ──▶ [2. AppleFlow] Zero-MitM Routing ──▶ [3. AppleLens] macOS Radar · Probe · Report Lens
```

> ⌨️ **Everyday Offline Input & Privacy Tools**: Prefer native iOS restraint without the thin built-in Pinyin dictionary? Try **[Lokey](https://lokeyink.com/)**: 1:1 native iOS 26 feel across 26-key Full Pinyin (with phrase swipe), pure English offline completion & autocorrect, native 2-row 9-key T9 & Xiaohe/Ziranma/Microsoft/Sogou Shuangpin, plus zero-copy [556k Grammar-Enhanced Frost Pack](https://github.com/Kianuni/lokey-frost-pack) & browser [Pack Studio](https://studio.lokeyink.com/), zero networking code in binary ([App Store](https://apps.apple.com/app/lokey/id6837653938) · [Audit Repo](https://github.com/Kianuni/Lokey-Audit)). When sharing diagnostic screenshots on macOS, pair with **[Cutlo](https://github.com/Kianuni/Cutlo)** (`476 KB` zero-network screenshot & anti-AI redaction tool), alongside [WQGuard](https://github.com/Kianuni/WQGuard) · [Enkard](https://github.com/Kianuni/Enkard) · [Camlo](https://github.com/Kianuni/Camlo).

---

## License

Released under the [MIT License](LICENSE).
