<div align="center">
  <img src="umingle.png" alt="Umingle Girl Radar" width="100%">

  <h1>Umingle Girl Radar</h1>

  <p><strong>Skip the boys. Find the girls.</strong><br>
  A Umingle userscript that watches the camera for you: peace sign to skip, automatic male / no-face / frozen / black-screen skipping, country blocklists, auto-hi to females, recording, gallery and more.</p>

  <p>
    <img alt="version" src="https://img.shields.io/badge/version-9.1-ff4d9d?style=flat-square">
    <img alt="works with" src="https://img.shields.io/badge/works%20with-Tampermonkey%20%7C%20Agent%20Huang-7c3aed?style=flat-square">
    <img alt="site" src="https://img.shields.io/badge/site-umingle.com-ec4899?style=flat-square">
  </p>

  <p>
    <a href="umingle.js">Download umingle.js</a> ·
    <a href="https://github.com/beverlymatildausa2/agent-huang">Get Agent Huang</a> ·
    <a href="https://github.com/ProtonPepe/umingle-girl-radar/issues">Report a bug</a>
  </p>
</div>

---

## Screenshot

<div align="center">
  <img src="screen.png" alt="Umingle Girl Radar settings and auto-skip panel on umingle.com" width="100%">
  <p><sub>Settings and the Auto-Skip panel running on <code>umingle.com/video/</code></sub></p>
</div>

---

## What it does

| Feature | What it does |
| :-- | :-- |
| Peace-sign auto-skip | Show a peace sign (two fingers) to your camera and it moves to the next person. |
| Skip males | Uses face detection + gender model; skips male partners after a confidence threshold. |
| Skip no-face | Skips someone who never shows their face. |
| Skip frozen / black camera | Skips frozen video or black screens automatically. |
| Country blocklist | Block whole countries and skip them the moment one connects. |
| Auto-hi to females | Sends your greeting automatically when a female is detected (optional auto-pause). |
| Recorder + gallery | Saves screenshots and per-partner video clips, view them in a built-in gallery, download individually or as a ZIP. |
| Move + resize videos | Drag and resize the local/remote video boxes; layouts are saved. |
| Optional dark mode | Extra dark theme for the page. **Off by default.** |
| Settings + hotkeys | Bottom-left gear opens all options. A small panel shows live detector status. |

Everything runs locally in your browser. Settings are saved in `localStorage`; captures stay on your device until you download them.

---

## Install

### Option 1 — Agent Huang (easy)

1. Install **Agent Huang** from **[github.com/beverlymatildausa2/agent-huang](https://github.com/beverlymatildausa2/agent-huang)** and follow its setup instructions.
2. In your browser's extension details page, enable **Allow User Scripts**.
3. Open Agent Huang, go to **Library -> Scripts** and add a new script named `Umingle Girl Radar`.
4. Open [`umingle.js`](umingle.js) from this repo, copy the whole file, and paste it into the script editor. Save and make sure it is enabled.
5. Open **https://umingle.com/video/** (reload the tab if it was already open).

Agent Huang understands `@require`, so the hand and face-detection libraries load automatically.

### Option 2 — Tampermonkey

1. Install the **Tampermonkey** extension in your browser.
2. Open [`umingle.js`](umingle.js) in this repo and copy the full source (`Ctrl+A`, `Ctrl+C`).
3. Click Tampermonkey -> **Create a new script...**, select everything in the editor, paste over it, and press `Ctrl+S` to save.
   - Or try **Utilities -> Install from URL** and paste:
     `https://raw.githubusercontent.com/ProtonPepe/umingle-girl-radar/main/umingle.js`
4. Make sure the script is enabled, then open **https://umingle.com/video/**.

### Option 3 — direct link

- Raw script: `https://raw.githubusercontent.com/ProtonPepe/umingle-girl-radar/main/umingle.js`
- Save it and add it to whichever userscript manager you use.

> You need internet access to `cdn.jsdelivr.net` and `cdnjs.cloudflare.com` once, so the userscript can load MediaPipe Hands, face-api.js and JSZip.

---

## Quick start

1. Open **https://umingle.com/video/** and allow camera + microphone access.
2. Click the **gear button** in the bottom-left corner to open the settings.
3. Set what you want enabled, then click **Save**.
4. Use the **peace panel** on the right:
   - **Pause All / Resume All** stops or resumes all automatic actions.
   - **Enable Peace / Disable Peace** toggles peace-sign auto-skip.
   - **Gallery** opens saved screenshots and recordings.
   - **Configure Country Skip List** opens the country blocklist.
5. Make sure **Master** is ACTIVE (green). The status line shows what the detectors see in real time (`No hand detected`, `PEACE SIGN DETECTED`, etc.).

### Hotkeys

| Key | Action |
| :-- | :-- |
| `D` | Skip / next person (script hotkey) |
| `S` | Stop / pause the call |
| `X` | Pause or resume all script automations |
| `Esc` | Umingle's own skip key (the script also uses this) |

### About the "Really? Esc" button

When a call just started, Umingle asks for a second key press (`Really? Esc`) before skipping. The script handles this automatically: it presses Escape, checks if the button changed to `Really?`, and confirms with a second press. This works for every skip type — peace, male, no-face, frozen, black and country filter.

---

## Settings overview

| Setting | Description |
| :-- | :-- |
| Master Enable | Overall on/off switch for automatic actions (recording keeps running). |
| Dark Mode | Extra dark theme. **Default: OFF.** |
| Allow Video Tools | Show the move/resize overlay on the video boxes. |
| Peace Auto-Skip | Skip when a peace sign is detected. |
| Peace Required Frames / Cooldown | How many detections in a row are needed and the minimum time between skips. |
| Skip Male Auto + Confidence + Frames | Skip when the gender model is confident enough for enough frames. |
| Skip No-Face Auto + Seconds | Skip if no face is detected for that long. |
| Skip Frozen Auto + Seconds | Skip if the remote video freezes. |
| Skip Black Auto + Seconds | Skip if the remote video is black. |
| Skip Country Auto + blocklist | Skip configured countries automatically. |
| Female Greeting Message | Text sent to detected females (default `hi`). |
| Pause On Female | Pause all automations after greeting a female. |
| Save Mode | Save face screenshots of partners to the gallery. |
| Record Mode + max seconds / stored | Record each partner's video; useful with the gallery and ZIP download. |
| Restart Video Enabled | Optional hook for a local server at `http://localhost:9999` on skips. |

---

## How it works

- **Peace sign:** MediaPipe Hands (loaded from jsDelivr) runs on your local camera and checks finger positions for the victory sign.
- **Gender / no-face:** face-api.js (TinyFaceDetector, landmarks, age/gender) runs on the remote video.
- **Frozen / black:** canvas pixel sampling compares frames and brightness.
- **Skipping:** Umingle ignores synthetic `.click()` on its Start/Skip button, so the script dispatches the Escape hotkey on the site's chat input instead, then auto-confirms `Really?` when needed.
- **Recording:** `MediaRecorder` captures the remote stream; a small WebM duration fixer repairs the file header before saving.
- **Storage:** everything is local. Captures are only kept in memory until you download them.

---

## Troubleshooting

- **Panel shows "Waiting for local camera":** make sure camera permission is allowed and you are on `https://umingle.com/video/`.
- **Hand or face detection unavailable:** the CDN scripts were blocked. Check that your userscript manager supports `@require` and that jsDelivr/cdnjs are reachable.
- **It does not skip:** the script must be enabled and **Master** active; also check that `Peace Auto-Skip` (or the relevant skip option) is on. The peace panel log should show `ACTION: pressed Escape (Start/Skip hotkey)`.
- **Umingle says to turn off your VPN:** that check is server-side on Umingle, not caused by this script. Change or disable your VPN and refresh.
- **Models take a few seconds:** first load downloads the models; give it a moment.

---

## Notes

- Use this for personal use and follow Umingle's rules and your local laws. Do not record or share other people's video without their consent.
- This project is not affiliated with or endorsed by Umingle.
- Built with [MediaPipe Hands](https://developers.google.com/mediapipe), [face-api.js](https://github.com/vladmandic/face-api) and [JSZip](https://stuk.github.io/jszip/).
- Works great alongside [Agent Huang](https://github.com/beverlymatildausa2/agent-huang).

<div align="center">
  <sub>Skip the boys. Find the girls.</sub>
</div>
