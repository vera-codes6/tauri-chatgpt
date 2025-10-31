<p align="center">
  <img width="180" src="./public/ChatGPT.png" alt="ChatGPT" />
  <p align="center"><b>ChatGPT Desktop (Unofficial)</b><br/>Tauri 2 + React + Vite + Tailwind</p>
</p>

---

Lightweight cross‑platform desktop wrapper for chatgpt.com with a custom titlebar, quick "Ask" composer, window pinning, theming, and download handling.

![](./docs/static/chatgpt-v2.gif)

Features
- Cross‑platform: Windows, macOS, Linux (Tauri 2)
- Custom draggable titlebar with: Back/Forward, Reload, Open current URL in browser, Always‑on‑top pin, Settings, Theme switcher (System/Light/Dark)
- Ask mode: inline quick composer that types into ChatGPT and submits
- Keyboard: Cmd/Ctrl + Enter to send in Ask mode
- External links open in default browser; downloads save to your OS Downloads folder and auto‑open
- Persistent config in OS config dir: com.nofwl.chatgpt/config.json; auto‑manages scripts (ask.js)

Tech stack
- Tauri 2 (Rust)
- React 18, Vite 5, TypeScript
- Tailwind CSS

Getting started (development)
1) Install prerequisites
   - Rust toolchain (stable)
   - Node.js and pnpm
   - Platform prerequisites for Tauri 2 (e.g., WebView2 Runtime on Windows)
2) Install deps
   - PowerShell: pnpm install
3) Run in dev
   - PowerShell: pnpm tauri dev

Build
- PowerShell: pnpm tauri build

Configuration
- Stored at: com.nofwl.chatgpt/config.json in your OS config directory
- Fields
  - theme: "system" | "light" | "dark" (changing restarts the app)
  - stay_on_top: boolean
  - ask_mode: boolean (toggles the Ask composer panel)
  - mac_titlebar_hidden: boolean (macOS)

Usage tips
- Toggle Ask mode from the titlebar Ask icon; type and press Cmd/Ctrl + Enter to send
- Theme switch cycles System → Light → Dark
- Pin keeps the window always on top
- Settings opens a separate window (placeholder for now)

Security and privacy
- This app wraps chatgpt.com. It does not require or store API keys; authentication happens in the embedded webview.

License
- AGPL‑3.0

Disclaimer
- Unofficial project. Not affiliated with OpenAI.