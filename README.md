# Bisik. — Official Desktop Releases (Windows & macOS)

[![Website](https://img.shields.io/badge/Website-usebisik.com-D94E1F)](https://usebisik.com)
[![Chrome Web Store](https://img.shields.io/badge/Chrome%20Web%20Store-Bisik.%20Extension-1C1917)](https://chromewebstore.google.com/detail/gplopjghkoaokdkboilkjchlpmbgblga)
[![Platforms](https://img.shields.io/badge/Platforms-Windows%2010%2F11%20%7C%20macOS%20(M1--M4%20%26%20Intel)-1565C0)](#direct-downloads)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local--First%20%7C%20Zero--PII-2E7D32)](https://usebisik.com/privacy)

Official binary distribution portal for **Bisik. Desktop Standalone & Clean Presenter View** by **PT Rynertia Arc Tech**.

> **Runs 100% standalone without Chrome** over **Zoom Desktop, Discord, Microsoft Teams, VooV (腾讯会议), DingTalk, Feishu, Webex & Google Meet** — capturing live meeting audio directly (no captions/CC required), indexing up to **5 simultaneous PDF/DOCX/Image files** (120+ pages each + Smart Visual Reader) locally in `< 5 ms`, featuring an **Under-Camera Eye-Contact Dock** (`Top-Center` default + 1-click Side Panel toggle), **Offline Local BM25F Rescue** when your network drops mid-call, and staying **invisible during Screen Share** via native OS display protection (`WDA_EXCLUDEFROMCAPTURE` on Windows & `NSWindowSharingNone` on macOS).

---

## Direct Downloads

All installers below automatically point to the latest stable release from **[GitHub Releases](https://github.com/renxlice/bisik-releases/releases/latest)**:

| Operating System | Architecture | Direct Installer |
| :--- | :--- | :--- |
| **Windows 10 / 11** | `x64` | **[Download Bisik. Desktop — Windows (.exe)](https://github.com/renxlice/bisik-releases/releases/latest/download/Bisik-Stealth-Setup-Windows.exe)** |
| **macOS (Apple Silicon)** | M1 / M2 / M3 / M4 (`arm64`) | **[Download Bisik. Desktop — MacBook M1–M4 (.dmg)](https://github.com/renxlice/bisik-releases/releases/latest/download/Bisik-Stealth-macOS-arm64.dmg)** |
| **macOS (Intel)** | `x64` | **[Download Bisik. Desktop — MacBook Intel (.dmg)](https://github.com/renxlice/bisik-releases/releases/latest/download/Bisik-Stealth-macOS-x64.dmg)** |
| **Integrity Checksums** | All Platforms | **[Download SHA256SUMS.txt](https://github.com/renxlice/bisik-releases/releases/latest/download/SHA256SUMS.txt)** |

### Verify Installer Integrity (SHA-256)

Every release publishes cryptographic checksums in `SHA256SUMS.txt` (and Bisik.'s built-in auto-updater verifies them fail-closed before launching any update):

**Windows PowerShell:**
```powershell
Get-FileHash .\Bisik-Stealth-Setup-Windows.exe -Algorithm SHA256
```

**macOS Terminal:**
```bash
shasum -a 256 Bisik-Stealth-macOS-arm64.dmg
```

Compare the resulting hash against `SHA256SUMS.txt`.

Using Google Meet, Zoom Web, Teams Web, or Discord inside Google Chrome?  
Install the official **[Bisik. Chrome Extension](https://chromewebstore.google.com/detail/gplopjghkoaokdkboilkjchlpmbgblga)** — installing both on the same laptop automatically shares **1 device slot (`1/2`)** and syncs your plan in real time.

---

## Quick Start (30 Seconds)

1. **Install** the `.exe` (Windows) or drag the app from `.dmg` into **Applications** (macOS).
2. **Choose Your Plan:** Start immediately with the **3-Month Free Plan (90 days, no credit card)** — or enter a **Bisik. Pro** license key once checkout opens.
3. **Connect Your API Key:** Open **Settings** and paste your free [Google Gemini](https://aistudio.google.com/apikey) and/or [Groq](https://console.groq.com/keys) API key — or use **DeepSeek**, **Alibaba Qwen (with Qwen3-ASR)**, or **Moonshot Kimi** directly in Mainland China without a VPN *(adding a Groq or Qwen key enables `< 0.5s` live desktop voice transcription)*.
4. **Upload Up to 5 Local Docs (Optional):** Add PDF, DOCX, PNG/JPG/WebP images, TXT, MD, or CSV files (120+ pages/file, coordinate tables, native Word/Excel XML charts, and Smart Visual Reader — 100% on-device) plus Additional Notes.
5. **Choose From 7 Speaking Modes & Start Listening** (`Alt+S`) — toggle **Under-Camera Eye-Contact Dock** vs **Side Panel** in 1 click, press `Alt+H` to hide/show, and `Alt+Q` to answer immediately.

Full step-by-step guide: **[usebisik.com/setup](https://usebisik.com/setup)**

---

## Privacy & Security

- **100% Local-First & Zero-PII:** Your uploaded documents, notes, transcripts, and API keys never touch Rynertia Arc Tech servers.
- **No Bot Joins Your Call:** Bisik. runs locally on your machine with zero meeting bots.
- **Clean Presenter View:** Protected at the OS compositor level (`WDA_EXCLUDEFROMCAPTURE` / `NSWindowSharingNone`) so your notes never appear in shared screens.
- **Poor-Network Resilience:** If your internet cuts out mid-meeting, Bisik. automatically surfaces top matching local excerpts via **Offline Local BM25F Rescue** and resumes live AI automatically once connectivity returns.
- Read our **[Privacy Policy](https://usebisik.com/privacy)**, **[Terms of Service](https://usebisik.com/terms)**, **[14-Day Refund Policy](https://usebisik.com/refunds)**, and **[Security Policy](./SECURITY.md)**.

---

## Support & Official Links

- **Official Website:** https://usebisik.com
- **English / 中文 Portals:** https://usebisik.com/en/ · https://usebisik.com/zh/
- **30-Second Setup Guide:** https://usebisik.com/setup
- **Clean Presenter View:** https://usebisik.com/en/clean-presenter-view
- **Zero-Bot Comparison:** https://usebisik.com/en/vs-otter-fireflies-cluely
- **Chrome Web Store:** https://chromewebstore.google.com/detail/gplopjghkoaokdkboilkjchlpmbgblga
- **Email Support:** hello@usebisik.com
- **Instagram Support:** [@rynertiaarc](https://www.instagram.com/rynertiaarc)

*Note: This repository is strictly for publishing verified official installers and release notes. Application source code is maintained privately by PT Rynertia Arc Tech.*
