# CoThinker — AI Keyboard for Team Chats

**CoThinker** is a native Android Input Method Editor (IME) that turns your mobile keyboard into an executive thinking partner and productivity assistant—working directly inside messaging apps like **WhatsApp**, **Slack**, **Telegram**, and **Google Messages** without switching tools.

> **Demo Video:** Watch the 2m42s product walkthrough in [`CoThinker_Demo_Final.mp4`](./CoThinker_Demo_Final.mp4) (with subtitles in [`CoThinker_Demo_Subtitles.srt`](./CoThinker_Demo_Subtitles.srt)).

---

## Screenshots

| Enhance & Main Keyboard | Flow (Diagram Injection) | Ask (SME Brainstorm) | Live Voice Assistant | Categorized Emoji Board |
| :---: | :---: | :---: | :---: | :---: |
| <img src="./docs/screenshots/keyboard_enhance.png" width="180" alt="Enhance and QWERTY Keyboard" /> | <img src="./docs/screenshots/flow_diagram.png" width="180" alt="Flow Diagram Injection in WhatsApp" /> | <img src="./docs/screenshots/ask_sme.png" width="180" alt="Ask SME Brainstormer with Key Takeaway" /> | <img src="./docs/screenshots/live_voice.png" width="180" alt="Live Voice Turn-by-Turn Assistant" /> | <img src="./docs/screenshots/emoji_board.png" width="180" alt="Categorized Emoji Board" /> |

---

## Core Features

### 1. Enhance — Executive Clarity in One Tap
- Rewrites rough, rushed, or unstructured drafts into clear, concise executive messages.
- Supports inline transformation instructions (e.g., *"make it formal"*, *"make it bulleted"*, *"fix grammar"*).
- Strips conversational filler and outputs paste-ready text—tap the green checkmark to replace your draft immediately.

### 2. Flow — Voice/Text-to-Diagram Injection
- Describe a process or architecture by typing or using voice dictation (`SpeechRecognizer`).
- Generates valid Mermaid.js `graph TD` syntax via an AI router, sanitizes it (`MermaidSanitizer`), and renders it offline in an isolated headless `WebView` (`MermaidRenderService`) using a bundled `mermaid.min.js`.
- Rasterizes the SVG onto a solid white `#FFFFFF` `<canvas>` for dark-mode compatibility, exports a high-resolution PNG via `FileProvider`, and injects it directly into the chat input using Android's `InputConnectionCompat.commitContent()` API.

### 3. Ask — On-Demand SME Brainstormer
- Act as an embedded Subject Matter Expert right inside your keyboard with dedicated starter chips:
  - **Pros & Cons**, **Key Strategy**, **Counterarguments**, and **Quick** (`< 50` words concise reply).
- Highlights the top takeaway in a pastel card at the top, followed by clean, plain-text insights with zero markdown asterisks or broken mobile tables.
- **Live Voice Mode:** Speak turn-by-turn with CoThinker using `SpeechRecognizer` + Android `TextToSpeech` (`TTS`) to pressure-test ideas out loud, then tap **Wrap Up & Conclude** to synthesize the discussion and insert the final decision into your chat.

### 4. Everyday Typing & UX
- Full native QWERTY layout with Shift/Caps, Backspace, Space, and a categorized **Emoji Board** (Smileys, Gestures, Work, Symbols).
- Dynamic top status bar that displays parsing/recording feedback with word wrapping without obstructing action buttons.
- **Companion Setup App (`MainActivity`)** for enabling the IME, selecting CoThinker as the active keyboard, granting `RECORD_AUDIO` permission, and testing mic & API connectivity.

---

## Architecture

```mermaid
flowchart TD
    User([User Input / Voice]) --> IME[CothinkInputMethodService]
    IME -->|SpeechRecognizer| STT[Voice Transcript]
    IME -->|Enhance| Enhancer[GroqTextEnhancer]
    IME -->|Ask / Live Voice| SME[GroqSmeBrainstormer + TTS]
    STT & IME -->|Flow| Router[AiDiagramRouter: Groq / Gemini]
    Router -->|Mermaid graph TD| Sanitizer[MermaidSanitizer]
    Sanitizer --> Render[MermaidRenderService: Headless WebView + mermaid.min.js]
    Render -->|SVG to Canvas PNG| Cache[FileProvider content:// URI]
    Cache -->|Preview: Approve / Discard| Commit[InputConnectionCompat.commitContent]
    Commit -->|image/png| HostApp[WhatsApp / Google Messages / Team Chat]
```

---

## Tech Stack

- **Language & Platform:** Kotlin, Android SDK (`minSdk = 26`, `targetSdk = 34`, JVM Toolchain 21)
- **UI & Concurrency:** Material Components, ViewBinding, `kotlinx-coroutines-android`
- **Networking & AI:** `OkHttp` (`4.12.0`), `AiDiagramRouter` supporting Groq (`qwen/qwen3.8-27b` default, `openai/gpt-oss-20b` fallback) and Gemini endpoints
- **Voice & Speech:** Android `SpeechRecognizer` (STT) and `TextToSpeech` (TTS)
- **Diagram Rendering:** Local `mermaid.min.js` + `mermaid_bridge.html` inside an isolated `MermaidRenderService` (`WebView` -> `<canvas>` -> Base64 PNG)
- **Rich Content Injection:** `androidx.core.content.FileProvider` + `InputConnectionCompat.commitContent`

---

## Project Structure

```text
.
├── app/src/main/
│   ├── AndroidManifest.xml                  # Permissions (RECORD_AUDIO, INTERNET), IME & Render services, FileProvider
│   ├── assets/
│   │   ├── mermaid.min.js                   # Bundled offline Mermaid.js renderer
│   │   └── mermaid_bridge.html              # WebView SVG-to-PNG canvas rasterizer bridge
│   ├── java/com/cothink/keyboard/
│   │   ├── ai/
│   │   │   ├── AiDiagramRouter.kt           # Routes diagram generation to Groq or Gemini based on API key
│   │   │   ├── BuiltInConfig.kt             # Default/fallback model & built-in key configuration
│   │   │   ├── DiagramGenerator.kt          # Diagram generation interface
│   │   │   ├── GeminiDiagramGenerator.kt    # Gemini Mermaid diagram generator
│   │   │   ├── GroqDiagramGenerator.kt      # Groq Mermaid diagram generator
│   │   │   ├── GroqSmeBrainstormer.kt       # Ask / Quick / Live Voice SME brainstormer
│   │   │   ├── GroqTextEnhancer.kt          # Enhance text rewriting engine & sanitizer
│   │   │   ├── MermaidSanitizer.kt          # Strips markdown fences & sanitizes Mermaid syntax
│   │   │   ├── SmeBrainstormer.kt           # SME brainstormer interface
│   │   │   └── TextEnhancer.kt              # Text enhancer interface
│   │   ├── renderer/
│   │   │   └── MermaidRenderService.kt      # Isolated headless WebView PNG rendering service
│   │   ├── service/
│   │   │   └── CothinkInputMethodService.kt # Core Android IME, keyboard/emoji/Ask/Flow/Live Voice UI & commitContent
│   │   └── ui/
│   │       └── MainActivity.kt              # Companion setup, IME picker, mic & API diagnostics
│   └── res/                                 # Layouts (keyboard_view.xml, activity_main.xml), drawables, XML configs
├── docs/
│   └── screenshots/                         # App screenshots used in README
├── CoThinker_Demo_Final.mp4                 # Edited 1080p product demo video
├── CoThinker_Demo_Subtitles.srt             # Synchronized demo subtitles
├── PLAN.md                                  # Initial architecture & sprint specification
└── release.sh                               # Build debug APK, tag, push, and publish GitHub Release
```

---

## Getting Started

### Prerequisites
- Android Studio / Android SDK (Compile SDK 34, Min SDK 26)
- JDK 21
- Android device or emulator with microphone & speech recognition support

### Build & Install

```bash
# Build the debug APK
./gradlew assembleDebug

# Install onto a connected Android device via ADB
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

### Enable CoThinker on Your Device
1. Open the **CoThinker** companion app (`MainActivity`).
2. Tap **Enable IME** to turn on **CoThinker** in Android's *On-screen keyboard* settings.
3. Tap **Select IME** to switch your active keyboard to **CoThinker**.
4. Grant **Microphone (`RECORD_AUDIO`)** permission and run the in-app Mic & API tests.
5. Open WhatsApp, Slack, or Google Messages and start typing or speaking.

### Publishing a Release
Use [`release.sh`](./release.sh) to build the APK, commit/push changes, and create a GitHub release via `gh`:

```bash
./release.sh v1.0.1 "Release notes here"
```
