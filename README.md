# LensCue — Offline Near-Lens Teleprompter

> **Showcase Repository** — Public portfolio overview (architecture, UI previews, and engineering highlights).  
> Source code is maintained in a private repository; live walkthroughs are available on request for technical interviews.

LensCue is a cross-platform (**Windows Desktop** via Tauri v2 + Rust/Win32 + React 19 and **Native Android** via Kotlin + Jetpack Compose) near-lens teleprompter engineered for **100% offline operation**, **zero telemetry**, **OS-level capture exclusion (Ghost Mode)**, **adaptive voice-paced scrolling**, and **native RTL/Persian Auto-Bidi** typography.

---

## Visual Preview

<table>
  <tr>
    <td width="64%" valign="top">
      <strong>Windows Studio Editor — Rich Script &amp; Live Prompter</strong><br /><br />
      <img src="assets/desktop-editor.png" alt="LensCue Windows Studio Editor with rich text formatting, live prompter preview, and typography/VAD controls" width="100%" />
    </td>
    <td width="36%" valign="top">
      <strong>Near-Lens Floating HUD — Frameless Overlay</strong><br /><br />
      <img src="assets/desktop-lens-hud.png" alt="LensCue frameless dark-glass Near-Lens HUD positioned beneath the webcam bezel" width="100%" />
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <strong>Native RTL / Persian &amp; Auto-Bidi Support (Vazirmatn)</strong><br /><br />
      <img src="assets/desktop-rtl-bidi.png" alt="LensCue Studio Editor rendering mixed Persian RTL and English technical terms with bundled Vazirmatn font" width="100%" />
    </td>
  </tr>
</table>

---

## Key Capabilities

- **Near-Lens Floating Mode**:
  - **Windows**: Collapses the studio editor into a frameless, always-on-top dark-glass HUD centered beneath the webcam bezel (`compute_lens_origin` with multi-monitor & DPI scaling) and restores exact editor geometry on exit.
  - **Android**: Foreground `LensOverlayService` using `WindowManager` with `DisplayCutout` awareness, 2D drag/resize, and one-tap return to the editor.
- **Ghost Mode (OS Capture Exclusion)**: Uses `SetWindowDisplayAffinity(WDA_EXCLUDEFROMCAPTURE)` on Windows 10/11 and `WindowManager.LayoutParams.FLAG_SECURE` on Android so the script stays invisible in Zoom, Google Meet, OBS, and screen recordings.
- **Click-Through Lock with Hitbox Polling**: Applies `WS_EX_LAYERED | WS_EX_TRANSPARENT` on Windows so clicks pass through to slides or code underneath, while a `40ms` Win32 cursor-hitbox watcher (`GetCursorPos` + `GetWindowRect`) keeps the top-left Lock button responsive.
- **Offline Voice Flow (Adaptive VAD)**:
  - `1st-order` `300Hz–3000Hz` vocal band-pass filter rejecting fan rumble and desk clicks.
  - Logarithmic `-46dB` to `-14dB` sensitivity curve with Schmitt-trigger hysteresis (`60%` hold) and `850ms` hangover gating.
  - Rolling `2000ms` syllable-onset cadence estimator (`140ms` refractory period) that dynamically adapts scroll speed between `0.55x` and `1.45x`, plus blank-gap auto-glide across paragraph spacing.
- **WYSIWYG Rich Script Editor**: Supports bold, italic, underline, highlight, headings, bullet lists, HTML-tag-safe Find & Replace, Mirror Mode, custom typography/glass opacity, and automatic RTL/LTR direction detection (`Auto-Bidi`) with bundled **Vazirmatn** fonts.
- **Wi-Fi LAN PC Remote**: Control LensCue on Windows from LensCue Android over shared Wi-Fi via UDP auto-discovery (`14291`) and PIN-authenticated HTTP (`14290`) — zero cloud, zero accounts.

---

## System Architecture

```mermaid
flowchart LR
    subgraph WIN["Windows Desktop (Tauri v2 · Rust · React 19)"]
        UI["Studio Editor & Near-Lens HUD<br/>React 19 · TypeScript · Tailwind v4"]
        VADW["Voice Flow & Bidi Engine<br/>300–3000Hz VAD · Auto-Bidi · HTML Sanitizer"]
        CORE["Tauri Native Bridge & Global Hotkeys<br/>Ctrl+Alt+P / Up / Down / L / O"]
        WIN32["Win32 Overlay Engine (windows-sys)<br/>WDA_EXCLUDEFROMCAPTURE · WS_EX_TRANSPARENT<br/>40ms Lock Hitbox Watcher"]
        SRV["LAN Remote Server (Rust std::net)<br/>HTTP :14290 · UDP Beacon :14291"]
    end

    subgraph AND["Android App (Kotlin · Jetpack Compose · SDK 36)"]
        AUI["Editor & PC Remote Sheet<br/>Material 3 · RichScriptEditor"]
        OVL["LensOverlayService (WindowManager)<br/>FLAG_SECURE · DisplayCutout Snap"]
        VADA["MicVoiceTracker & VadEngine<br/>16kHz Vocal Band-Pass · Syllable Pace"]
        CLI["PcRemoteClient<br/>UDP Discovery Listener · Pin HTTP Client"]
    end

    UI <--> VADW
    UI <--> CORE
    CORE --> WIN32
    CORE <--> SRV

    AUI <--> OVL
    OVL <--> VADA
    AUI <--> CLI

    SRV -.->|"UDP LAN Broadcast (:14291)"| CLI
    CLI -->|"HTTP + X-LensCue-Pin (:14290)"| SRV
```

---

## Security & Engineering Highlights

| Area | Implementation |
|---|---|
| **Capture Exclusion & Click-Through** | Enforces `WDA_EXCLUDEFROMCAPTURE` (Windows) and `FLAG_SECURE` (Android) at the window/compositor boundary; restricts click-through lock to active Lens Mode with Win32 cursor hitbox polling for instant unlock. |
| **Hardened Local LAN Protocol** | OS-seeded SipHash 4-digit PIN, constant-time byte comparison (`constant_time_eq`), 5-failure / `30s` auth lockout, browser `Origin` header rejection, strict 11-action allowlist, `8KB` HTTP request cap, max `8` concurrent clients, Android private-IPv4 & sender-IP verification, and LAN NIC prioritization (`192.168.x.x` over VPN/WSL interfaces). |
| **Cross-Platform DSP & VAD Parity** | Identical vocal band-pass, logarithmic dB mapping, Schmitt-trigger hysteresis, syllable-pace cadence adaptation, and blank-gap detection implemented in both TypeScript and Kotlin. |
| **Sanitization & Release Hardening** | Strict HTML sanitizer + tag-safe Find & Replace preventing markup corruption; Android release builds use R8/ProGuard minification, resource shrinking, and exclude `dependenciesInfo` from APKs/bundles. |
| **Automated Verification** | **19** Windows TypeScript unit tests (`vitest run`: VAD, rich-text sanitizer, Auto-Bidi), **8** Rust unit tests (`cargo test`: Win32 geometry/hitbox, LAN PIN/throttle/IP selection), plus Kotlin JUnit engine tests (`CoreEngineTest`). |

---

## Tech Stack

- **Windows Desktop**: Tauri v2, Rust (`windows-sys 0.59`, `tauri-plugin-global-shortcut`, `serde`), React 19, TypeScript 5.7, Tailwind CSS v4, Vite 6, Vitest
- **Android**: Kotlin 2.3, Jetpack Compose (Material 3), Android SDK 36 (`minSdk 26`), `kotlinx-serialization-json`, JUnit 4
- **Typography**: Bundled **Vazirmatn** (Arabic/Persian + Latin, SIL OFL 1.1)

---

## Source Code Availability

This repository is intentionally maintained as a **showcase** without application source code. If you are reviewing this project for a role and would like a guided code walkthrough or architecture deep-dive, feel free to reach out.
