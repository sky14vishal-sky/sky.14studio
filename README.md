# Sky.14Studio

A Mac-first Premiere Pro editing panel for animated text, motion, guides, transitions, captions and downloading.

## About

Sky.14Studio is a standalone Premiere Pro extension panel providing an organized toolkit for video editors. Built as a native macOS experience with a night-sky/cyan visual identity, it includes:

- **Library** — Search, favorites and recents; add your own media to My Assets
- **Text** — Design animated text with live preview, render or add as live Premiere text
- **Captions** — Transcribe, import SRT/VTT, type and edit captions, render or use native caption track
- **Motion** — Categorized presets and one-click transitions and effects
- **Guides** — Platform safe-zone overlays for Reels, TikTok, Shorts and custom frames
- **Tools** — Adjustment layers, nest/unnest, fill/fit/center/reset, duplicate, cut at playhead
- **Download** — Save video, audio or images from links with yt-dlp, optionally import
- **Help** — Quick start, common problems, Mac requirements and feature descriptions

## Trend 2026 (original content)

New keyframed transitions and effect types implemented as native keyframes over Sky.14Studio's motion engine. They do not reuse Premiere Pro's built-in effects.

### New Transitions
- Wobble Cross — soft rotational wobble across the cut
- iPhone Drift — smooth cinematic drift with soft diagonal push
- Dab Cut — fast directional snap for a quick dab cut
- Whip Roll — whip pan with counter-rotating roll
- Swish — diagonal swish with scale and directional blur
- Tilt Whip — vertical whip with counter-rotating tilt
- Spin Whip — spin and whip combined

### New Effect Types
- Tween Wobble — continuous tween-style wobble
- Heartbeat — double pulse
- Snap Zoom — fast zoom hit with sharp settle
- Breathe — slow in-and-out scale
- Sway — gentle side-to-side rotation

## Install on macOS

1. Open the package folder and double-click **Install Sky.14Studio.command**.
2. Restart Premiere Pro.
3. Open **Window > Extensions > Sky.14Studio**.

The installer copies the extension to:
```
~/Library/Application Support/Adobe/CEP/extensions/com.sky14studio.panel
```

It also enables unsigned CEP extensions for the current user.

### Requirements
- macOS and Adobe Premiere Pro 22.0 or newer.
- `ffmpeg` for text rendering and captions.
- `yt-dlp` for the Download tab.

Install the helpers with Homebrew:
```bash
brew install ffmpeg yt-dlp
```

The panel finds them on PATH or in standard Homebrew locations. Motion, Guides, Tools and Help work without them.

## Build from source

Node.js and npm are required.

```bash
npm ci
npm run dev           # browser preview at http://127.0.0.1:4317
npm run build:mac     # build/com.sky14studio.panel
npm run install:mac   # build + install into current user's CEP folder
npm run package:mac   # build + installable folder and zip in dist/
npm test              # boundary, core, manifest and generator tests
npm run branding      # regenerate the Sky.14Studio icons
```

The Mac build script is `tools/build-sky-mac.js`. It wraps the Vite panel build, copies the CEP shell, fonts and icons, and installs executable Mac helper wrappers for ffmpeg and yt-dlp.

## Where files live

```
~/Documents/Sky.14Studio/
  Library/       bundled asset pack (if installed)
  My Assets/     your own imports
  Renders/       rendered text clips
  Guides/        generated guide images
  Downloads/     default download folder
  Templates/     saved adjustment-layer template
  state.json     favorites, recents, styles, curves and preferences
```

## Development notes

- `cep/` is the CEP panel shell, manifest, Node host bridge and ExtendScript.
- `src/ui/src/` is the React panel: tabs, components and the motion/text/guide engines.
- `src/core` and `src/dev-ingestor` are core systems used by the CEP panel.
- CEP unsigned-extension loading is required; the installer sets `PlayerDebugMode` for CSXS 11–18.

## Credits

Sky.14Studio is an original application built for macOS video editors. All code, design, and implementation is original to this project.

---