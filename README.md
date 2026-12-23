<div align="center">

# 🎨 Colorful ASCII Eye

**A zero-dependency, single-file TypeScript project powered by Bun.**
<br/>
Renders 879 frames of full-color anti-aliased ASCII eye animation in a native Win32 window, synced directly to `eye.mp3` via Windows Media Foundation & `winmm` — no npm packages, no `node_modules`, no `eye.mp4` required.

<p>
  <img src="https://img.shields.io/badge/Bun-1.4%2B-000000?style=for-the-badge&logo=bun&logoColor=white" alt="Bun" />
  <img src="https://img.shields.io/badge/TypeScript-Only-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Dependencies-0%20npm%20packages-22C55E?style=for-the-badge" alt="Zero Dependencies" />
  <img src="https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows" />
  <img src="https://img.shields.io/badge/FPS-30%20(2805%20cap)-F59E0B?style=for-the-badge" alt="FPS" />
</p>

<!-- Replace YOUR_USERNAME/YOUR_REPO with your GitHub repository slug after pushing -->
<p>
  <img src="https://img.shields.io/github/stars/YOUR_USERNAME/YOUR_REPO?style=flat-square&color=FACC15&logo=github" alt="GitHub Stars" />
  <img src="https://img.shields.io/github/forks/YOUR_USERNAME/YOUR_REPO?style=flat-square&color=60A5FA&logo=github" alt="GitHub Forks" />
  <img src="https://img.shields.io/github/issues/YOUR_USERNAME/YOUR_REPO?style=flat-square&color=FB7185&logo=github" alt="GitHub Issues" />
  <img src="https://img.shields.io/github/repo-size/YOUR_USERNAME/YOUR_REPO?style=flat-square&color=A78BFA" alt="Repo Size" />
  <img src="https://img.shields.io/github/last-commit/YOUR_USERNAME/YOUR_REPO?style=flat-square&color=34D399" alt="Last Commit" />
  <img src="https://hits.sh/github.com/YOUR_USERNAME/YOUR_REPO.svg?style=flat-square&label=visitors&color=00E5FF&labelColor=1F2937" alt="Visitors" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="License" />
</p>

<img src="assets/demo-closeup.png" width="90%" alt="Colorful ASCII Eye Preview" />

</div>

> [!NOTE]
> Once you push this folder to GitHub, replace `YOUR_USERNAME/YOUR_REPO` in the badge URLs above (and in the stats cards below if you enable them) so **stars**, **forks**, **issues**, **repo size**, **last commit**, and **visitors** update automatically.

---

## 📸 Screenshots & Animation Frames

<p align="center">
  <img src="assets/demo-frames.png" width="92%" alt="Animation Progression Filmstrip" />
</p>

<details>
<summary><b>View full native Win32 window screenshot</b></summary>
<br/>
<p align="center">
  <img src="assets/demo-window.png" width="420" alt="Native Win32 Window Screenshot" />
</p>
</details>

---

## ✨ Highlights

- **Zero npm packages** — pure TypeScript on Bun (`bun:ffi` + `Bun.inflateSync`) calling built-in Windows DLLs directly.
- **No `eye.mp4` required** — all **879** full-color `110 × 124` ASCII frames (`active rows 35..80`, delta-encoded + zlib level 9) are embedded directly inside `colour_eye.ts` (`~1.19 MB` compressed, decompresses in **`14.9 ms`**).
- **Synced background audio (`eye.mp3`)** — decodes MP3/WAV/M4A/AAC/FLAC via Windows Media Foundation and streams through an 8-slot (`~800 ms`) `winmm` `waveOut` ring buffer locked to the hardware audio clock.
- **Seamless looping for the full track** — the `29.30s` eye animation loops cleanly until the entire `70.545s` `eye.mp3` finishes, then exits automatically.
- **Crisp anti-aliased rendering** — 4× supersampled `Courier New` 9pt bold glyph atlas blitted into a `770 × 1364` 32-bit DIB backbuffer (`0.36 ms`/frame).
- **Fit-to-screen native window** — scales proportionally with `HALFTONE` `StretchBlt` on `1080p` displays and supports resizing/maximizing with aspect-ratio letterboxing.

---

## 🧭 Architecture Diagram

```mermaid
flowchart LR
    subgraph Startup["Startup (~15 ms)"]
        A["colour_eye.ts"] --> B["Embedded Deflate Blob<br/>(879 frames, 1.19 MB)"]
        B --> C["Bun.inflateSync<br/>(14.9 ms)"]
        A --> D["GDI 4x Supersample<br/>Courier New 9pt Bold"]
        D --> E["Glyph Alpha Atlas<br/>(7x11 cells, 9 chars)"]
    end

    subgraph Audio["Audio Pipeline (eye.mp3)"]
        F["eye.mp3<br/>(70.545s, 44.1 kHz Stereo)"] --> G["Media Foundation<br/>IMFSourceReader"]
        G --> H["16-bit PCM Chunks<br/>(8-slot ~800ms ring)"]
        H --> I["winmm waveOut<br/>Hardware Audio Clock"]
    end

    subgraph Render["Real-Time Loop (30 FPS)"]
        C --> J["EmbeddedAsciiPlayer<br/>Delta Decode + RGB6->RGB8"]
        E --> J
        J --> K["Uint32Array DIB<br/>770x1364 Backbuffer"]
        K --> L["Win32 BitBlt / StretchBlt<br/>Colorful ASCII Video"]
        I -->|"waveOutGetPosition()"| M["A/V Clock Sync"]
        M --> J
    end
```

### Audio–Video Sync & Loop Timeline

```mermaid
sequenceDiagram
    participant Main as colour_eye.ts
    participant Audio as MFAudioPlayer (eye.mp3)
    participant Anim as EmbeddedAsciiPlayer
    participant Win as Win32 Window

    Main->>Audio: open("eye.mp3", startSec) & pre-fill 8 slots
    Main->>Win: Show "Colorful ASCII Video" window
    loop Every ~33.3 ms until ESC / Close / Audio EOF
        Main->>Audio: pump() ring buffer
        Main->>Anim: renderNext(pixels, loop=true)
        Note over Anim: Rewinds seamlessly after frame 878 (29.3s)
        Main->>Win: present() via BitBlt / HALFTONE StretchBlt
        Audio-->>Main: getPlayedSeconds() (hardware clock)
        Main->>Main: Adjust sleep deadline for drift > 15 ms
    end
    Audio-->>Main: isFinished() == true (70.545s)
    Main->>Audio: waveOutReset() & close
    Main->>Win: DestroyWindow() & clean exit (code 0)
```

---

## 📊 Performance & Status Bars

All metrics below were measured locally on Windows x64 with Bun `1.4.5`.

| Metric                                         | Value                               | Status                        |
| :--------------------------------------------- | :---------------------------------- | :---------------------------- |
| **ASCII Accuracy vs Python (`colour_eye.py`)** | `98.59% – 98.86%`                   | `██████████` `98.7%` avg      |
| **Embedded Frame Decompression**               | `14.91 ms` (all 879 frames)         | `██████████` Instant          |
| **Average Render Time (Embedded)**             | `0.36 ms / frame` (`2,805 FPS` cap) | `██████████` `98.9%` headroom |
| **Target Frame Budget (`30 FPS`)**             | `33.33 ms / frame`                  | `█░░░░░░░░░` `1.1%` used      |
| **Audio Ring Buffer**                          | `8 slots × 100 ms` (`~800 ms`)      | `██████████` Glitch-free      |
| **External npm Dependencies**                  | `0` packages                        | `██████████` Zero             |
| **Embedded Animation Grid**                    | `110 × 124` (`770 × 1364 px`)       | `██████████` Exact match      |
| **Active Non-Black Rows Packed**               | `46 / 124` (rows `35..80`)          | `████░░░░░░` `37%` stored     |
| **Default Audio Duration (`eye.mp3`)**         | `70.545 s` (`44.1 kHz`, stereo)     | `██████████` Full track       |

```text
Pipeline Efficiency (vs 33.3 ms @ 30 FPS budget)
  Embedded decode + glyph blit : ▎ 0.36 ms   (  1.1% of frame budget)
  Idle / event polling headroom: ████████████████████████████████ 32.97 ms (98.9%)
```

---

## 📁 Project Structure

```text
d:\ascii-girl\
├── colour_eye.ts           # Standalone Bun/TypeScript app (Win32 GUI + Media Foundation + embedded frames)
├── eye.mp3                 # Background audio track (70.545s, stereo 44.1 kHz)
├── README.md               # Project documentation, badges & Mermaid diagrams
└── assets/
    ├── demo-closeup.png    # High-res cropped preview (frame 150, 770x550)
    ├── demo-frames.png     # 2x2 animation progression filmstrip
    ├── demo-full.png       # Full logical canvas render (770x1364)
    └── demo-window.png     # Live native Win32 window screenshot
```

---

## 🚀 Quick Start

### Requirements

- **Windows x64** (uses built-in `user32.dll`, `gdi32.dll`, `kernel32.dll`, `ole32.dll`, `winmm.dll`, `mfplat.dll`, `mfreadwrite.dll`)
- **[Bun](https://bun.sh/) `1.4+`**

### Run

```pwsh
cd d:\ascii-girl
bun run colour_eye.ts
```

That's it — the colorful ASCII eye animation and `eye.mp3` start together immediately and exit automatically once the full audio track finishes.

### Optional CLI Flags

| Flag                     | Description                                                                 | Example                                  |
| :----------------------- | :-------------------------------------------------------------------------- | :--------------------------------------- |
| `--audio=<path>`         | Play a different local audio file (`.mp3`, `.wav`, `.m4a`, `.aac`, `.flac`) | `bun run colour_eye.ts --audio=song.mp3` |
| `--start=<sec \| mm:ss>` | Start audio playback from a specific timestamp                              | `bun run colour_eye.ts --start=1:05`     |
| `--mute`                 | Run silently (plays embedded animation once, `~29.3s`)                      | `bun run colour_eye.ts --mute`           |
| `--video=<path>`         | Decode & play an external MP4/video file instead of the embedded frames     | `bun run colour_eye.ts --video=eye.mp4`  |

### Controls

| Action                | Behavior                                                       |
| :-------------------- | :------------------------------------------------------------- |
| `Esc`                 | Stop audio & animation immediately and exit (`code 0`)         |
| Window `X` / `Alt+F4` | Stop audio & animation immediately and exit (`code 0`)         |
| Resize / Maximize     | Scales cleanly with aspect-ratio-preserving black letterboxing |

---

## 🛠️ Built With

- **Runtime:** [Bun](https://bun.sh/) (`bun:ffi`, `Bun.inflateSync`, `performance.now`)
- **Language:** Pure TypeScript (zero npm packages)
- **Graphics & Windowing:** Native Win32 (`user32.dll`, `gdi32.dll`) + 4× supersampled `Courier New` bold glyph atlas
- **Audio Decoding & Output:** Windows Media Foundation (`mfplat.dll`, `mfreadwrite.dll`, `ole32.dll`) + `winmm.dll` (`waveOut`)

---

## 🙌 Credits

- Original Python/OpenCV/Pygame concept inspired by `Ascii-Pixel` (`colour_eye.py`).
- Rebuilt from scratch as a standalone, zero-dependency TypeScript + Bun executable.

<div align="center">
  <sub>Made with ❤️ using pure TypeScript, Bun, and Windows native APIs.</sub>
</div>
