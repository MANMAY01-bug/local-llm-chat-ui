<div align="center">

# ? windows-local-llm-kit

**A portable Windows `.exe` that turns any `.gguf` model into a browser chat ¡ª no install, no cloud, no API keys.**

[![Platform](https://img.shields.io/badge/Windows%2010%2F11-x64-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows)
[![Portable](https://img.shields.io/badge/Portable-no%20installer-blueviolet?style=for-the-badge)](#-quick-start)
[![Offline](https://img.shields.io/badge/Offline-100%25-green?style=for-the-badge)](#-privacy)
[![GGUF](https://img.shields.io/badge/Models-GGUF-orange?style=for-the-badge)](#-picking-a-model)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE.txt)

[Quick Start](#-quick-start) ¡¤ [The files](#-the-files) ¡¤ [How it works](#-how-it-works) ¡¤ [Models](#-picking-a-model) ¡¤ [Troubleshooting](#-troubleshooting)

</div>

---

## What this is

A **single portable Windows executable** for running GGUF language models locally. You launch it, pick a `.gguf` file you already downloaded, and it opens a familiar chat interface in your usual browser ¡ª complete with text input, settings, chat history, and code highlighting.

There is **no installer and no default model**. The program ships without any bundled weights; you always bring your own `.gguf`.

> [!NOTE]
> Windows 10 22H2+ / Windows 11, **x64 only**. ARM64 is not supported.

---

## ? Quick Start

1. Drop these three files into any folder:
   - `llm-win1.0.exe`
   - `gup.xml`
   - `libcurl.dll`
2. Double-click `llm-win1.0.exe`
3. In the window that opens, select your `.gguf` model file
4. Your default browser opens automatically to the local chat page
5. Start typing.

There is no installation step. No command line, no config files to write by hand, no accounts. If all three files are in the same folder, double-clicking the `.exe` is the whole setup.

> [!IMPORTANT]
> All three files must stay **in the same folder**. The `.exe` will not start without `libcurl.dll` next to it, and it needs `gup.xml` to load your settings ¡ª this is the #1 issue people hit on Windows.

---

## ? The files

| File | Required | What it does |
|---|---:|---|
| `llm-win1.0.exe` | ? | Main program ¡ª loads the model, starts a local HTTP server, serves the chat UI, and opens the browser |
| `gup.xml` | ? | Configuration file ¡ª stores generation settings, server port, and UI preferences |
| `libcurl.dll` | ? | HTTP transport. Must sit next to the `.exe`; the program will not start without it |

---

## ? How it works

The program runs as **two cooperating pieces on your own machine**:

```text
©°©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©´         ©°©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©´
©¦  llm-win1.0.exe         ©¦  HTTP   ©¦  Your browser            ©¦
©¦  (local HTTP server     ©¦?©¤©¤©¤©¤©¤©¤©¤?©¦  (renders the chat UI,   ©¦
©¦   on 127.0.0.1, runs    ©¦ localhost©¦  sends prompts, receives ©¦
©¦   the model, serves UI) ©¦         ©¦  streamed replies)       ©¦
©¸©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¼         ©¸©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¤©¼
              ©¦
              ¨‹
       .gguf model file
       (loaded from disk)
```

- The `.exe` loads the model into RAM/VRAM, exposes a small HTTP API on `127.0.0.1`, and serves the chat interface directly to your browser.
- The browser opens the chat UI, which talks to that API using standard `fetch()` calls.
- `gup.xml` is read on startup to apply your saved settings (port, context size, temperature, etc.).
- **Nothing leaves the machine.** The server binds to loopback only.

This is why `libcurl.dll` ships alongside: the program handles its own HTTP transport rather than relying on whatever the system provides.

---

## ? What you get in the chat

- **Text input** with send button and keyboard shortcuts
- **Settings panel** ¡ª context size, temperature, system prompt
- **Chat history** ¡ª persisted locally between launches
- **Code highlighting** ¡ª fenced code blocks render with syntax colours
- **Streaming replies** ¡ª tokens appear as they're generated, no waiting for the full answer

---

## ? Picking a model

You bring the model ¡ª the program doesn't download anything and ships with no default. Any **GGUF** file works, but size matters more than name. A rough guide to what your hardware can handle:

| Your GPU VRAM (or system RAM if CPU-only) | Comfortable model size (Q4_K_M) |
|---|---|
| 4 GB | 3B |
| 6 GB | 3B¨C7B |
| 8 GB | 7B¨C8B |
| 12 GB | 7B¨C14B |
| 16 GB | 13B¨C14B |
| 24 GB | 13B¨C32B |
| 48 GB+ | up to 70B |

`Q4_K_M` is the usual sweet spot between quality and size for GGUF models. Larger quantizations (`Q5_K_M`, `Q6_K`, `Q8_0`) improve quality slightly and cost proportionally more memory.

> [!WARNING]
> The numbers above are **weights only**. Context and runtime overhead add roughly **15¨C20%**. If your model "almost fits" ¡ª it probably doesn't. Pick the next tier down.

### Where to find GGUF models

The program doesn't ship models or point to a specific host. Common sources are Hugging Face repositories tagged `gguf` ¡ª search by model family (Llama, Qwen, Mistral, Gemma, Phi) plus `gguf`. Download a single `.gguf` file, not a whole repo.

---

## ? Privacy

- The HTTP server binds to **`127.0.0.1`** ¡ª nothing is exposed to your local network.
- No telemetry, no analytics, no "phone home".
- No accounts, no API keys, no cloud inference.
- Chat history lives on your disk, in whatever folder you launched from.

The only network activity is whatever **your browser** does independently (and there shouldn't be any once the chat page loads).

---

## ? Requirements

- Windows 10 22H2 or Windows 11, x64
- A modern browser (Edge, Chrome, Firefox ¡ª anything from 2022+)
- A `.gguf` model file of your choice
- Enough RAM/VRAM for the model you pick (see table above)

No .NET runtime, no Visual C++ Redistributable, no Python, no extra installs.

---

## ? Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `libcurl.dll was not found` | DLL missing or blocked | Keep all files together; unblock the zip before extracting (Properties ¡ú Unblock) |
| `0xc000007b` on launch | 32-bit DLL next to 64-bit exe | Re-download the release; ensure the bundled `libcurl.dll` is the x64 one |
| Browser shows "site can't be reached" | Local server didn't start or port busy | Check the console window for the exact URL; close other programs on that port and retry |
| Browser doesn't open automatically | Default browser not registered | Manually open the URL printed in the console window |
| Nothing to chat with on first run | No model selected (there is no default) | Pick a `.gguf` file when prompted |
| Settings are not saving | `gup.xml` is missing or read-only | Ensure `gup.xml` is in the same folder and not marked as read-only |
| Model loads but replies are very slow | Model too large for GPU ¡ú falling back to CPU | Pick a smaller model or a lower quantization |
| SmartScreen warning on first run | Unsigned build | Verify SHA256 against the release page; click "More info" ¡ú "Run anyway" |

---

## ? FAQ

**Does it download models for me?**
No. You download the `.gguf` yourself and point the program at it. There is no default model and no catalog.

**Does it need an installer?**
No. Three files in a folder, double-click the `.exe`. Uninstalling = deleting the folder.

**Can I use it on macOS or Linux?**
No. This is Windows-only by design.

**Does it work without a GPU?**
Yes, but slowly. CPU-only inference on a small model (3B Q4) is usable for casual chat; anything larger gets frustrating quickly.

**Is my conversation sent anywhere?**
No. Everything stays on your machine. See [Privacy](#-privacy).

**Why three files instead of one?**
`libcurl.dll` is a shared dependency ¡ª bundling it statically would balloon the `.exe` and complicate updates. `gup.xml` is kept separate so you can easily edit or back up your settings without rebuilding the program.

---

## ? Changelog

### v1.0.0 ¡ª 2026-12-01
- Initial release
- Portable `.exe` + `gup.xml` + `libcurl.dll`
- Loads any GGUF model, serves a local chat UI on `127.0.0.1`
- Settings: context size, temperature, system prompt (stored in `gup.xml`)
- Persisted chat history
- No bundled models, no default model, no installer

---

## ? Contributing

Bug reports are most useful when they include:
- Windows version (`winver`)
- The exact error text or a screenshot
- The model file's name and quantization (e.g. `qwen2.5-7b-instruct-q4_k_m.gguf`)
- Whether GPU acceleration is active

Open an issue in the **Issues** tab of this repository.

---

## ? License

This project is released under the **MIT License** ¡ª see [LICENSE.txt](LICENSE.txt).

Bundled third-party component:

- `libcurl.dll` ¡ª [curl license](https://curl.se/docs/copyright.html), see [LICENSE-libcurl.txt](LICENSE-libcurl.txt)

<div align="center">

**If this saved you an evening of setup ¡ª ? the repo.**

</div>
