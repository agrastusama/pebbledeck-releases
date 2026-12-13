<div align="center">
  <img src="./media/pebble.png" width="68" alt="">
  <h1>Pebble Deck</h1>
  <p><strong>Turn your phone or tablet into a control deck for your PC.</strong><br>
  Build the layout on Windows. Tap a key on Android to run it.</p>
  <p>
    <a href="https://pebbledeck-beta.pages.dev/#download"><strong>Download the free beta</strong></a>
    &nbsp; · &nbsp; <a href="https://pebbledeck-beta.pages.dev/setup">Setup guide</a>
    &nbsp; · &nbsp; <a href="https://discord.gg/mx7xCnU3M3">Join Discord</a>
    &nbsp; · &nbsp; <a href="https://github.com/agrastusama/pebbledeck-releases/releases">Release notes</a>
  </p>
  <br>
  <img src="./media/daily-essentials.png" width="760" alt="A four-column Pebble Deck with playback, mute, volume, copy, paste, undo and save keys">
  <p><sub>Daily essentials &nbsp; / &nbsp; 4 × 2 layout &nbsp; / &nbsp; Graphite</sub></p>
</div>

## Build a deck for what you do

Keep a game or presentation in focus while you control your PC from a second screen. Drag actions onto keys, pick icons and colors, then switch between pages or save a separate profile for each setup.

| Deck | What to put on it |
| --- | --- |
| **Live stream** | Switch OBS scenes, show or hide a camera source, and trigger a sound clip. |
| **Gaming** | Launch a game, adjust desktop volume and trigger your Discord mute shortcut. |
| **Study** | Start a timer, open your notes and pause music without leaving a lecture. |
| **Development** | Launch your editor, open documentation and run your usual keyboard shortcuts. |

Add a clock or audio widget beside your keys. For soundboard clips, set the volume, loop mode and playback duration separately for each button.

## Get your first key working

1. **Install both apps.** Get the Windows x64 installer and Android APK from the [download page](https://pebbledeck-beta.pages.dev/#download). Open Pebble Deck on both devices.
2. **Pair over Wi-Fi.** Connect both devices to the same trusted network. On Windows, choose **Pair device**. Scan the QR code inside Pebble Deck on Android. Approve on the PC only if both codes match.
3. **Try Play / Pause.** Start music on the PC. Drag **Play / Pause** onto an empty key in the desktop editor, choose **Save & apply**, then tap the key on your phone.

<details>
<summary><strong>Which platforms can I download?</strong></summary>

The public beta pairs Windows x64 with an Android phone or tablet. macOS, iPhone and iPad builds are not available here yet. Desktop and mobile releases have separate version numbers.

The Windows beta is unsigned and may trigger a publisher warning. Keep your security protections enabled. Each [release](https://github.com/agrastusama/pebbledeck-releases/releases) includes SHA-256 checksums for checking downloaded files.

</details>

<details>
<summary><strong>What needs extra setup?</strong></summary>

OBS controls require OBS Studio with its WebSocket server enabled and configured. Discord mute and deafen use your configured shortcuts. Soundboard clips can play through speakers or headphones. Sending them into voice chat also requires a compatible virtual audio device and selecting the mixed input in your call app.

</details>

<details>
<summary><strong>Where does my data go?</strong></summary>

Deck controls travel over an encrypted local connection. You can pair without an account. Optional usage statistics are off by default. See the [privacy policy](https://pebbledeck-beta.pages.dev/privacy) for details.

</details>

## Help shape the beta

[Join Pebble Deck Support on Discord](https://discord.gg/mx7xCnU3M3) for setup help, bug reports and feature requests. If something breaks, include both app versions, the steps you took and what happened. Keep pairing codes and private details out of screenshots.

---

<sub>This repository hosts official Pebble Deck downloads and release notes. The application source is private.</sub>
