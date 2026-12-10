<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/blastpad-logo-dark-bg.svg">
    <img alt="Blastpad" src="assets/blastpad-logo-light-bg.svg" height="80">
  </picture>
</p>

<p align="center"><b>English</b> · <a href="README.es.md">Español</a></p>

<p align="center">
  <a href="https://github.com/klubelar-org/Blastpad-soundboard/releases/latest"><b>⬇ Download the latest version</b></a>
</p>

**Blastpad is a soundboard for Windows that plays sounds through your microphone.**

Your sounds are mixed with your voice in real time, so everyone in your voice chat or game hears them as if they came from your mic. You hear them in your headphones too, and you can fire them with a hotkey without leaving the game.

<p align="center">
  <img alt="Blastpad main window" src="assets/screenshot-main-en.png" width="820">
</p>

- **Works with any app that lets you choose a microphone:** voice chats, video calls and games.
- **Your voice keeps flowing:** sounds play on top of it, with separate volumes for your voice, the sounds and your headphones.
- **Global hotkeys** that work while a game is in front, plus "Stop all" and "Mute my voice".
- **Easy library:** drag and drop MP3, WAV, OGG, FLAC or M4A, organise them in categories and even out their volume on import.
- **Blastpad Trim included:** trim, clean up and record audio, and save it straight to your library.
- **Installer or portable version**, in English and Spanish.

## How it works

```
Your mic ──► Blastpad ──► CABLE Input ══► CABLE Output ──► voice chat / game
               ▲    │
   your sounds ┘    └──► your headphones (only the sounds, not your voice)
```

Blastpad can't create a microphone on its own. It relies on **VB-Audio Virtual Cable**, a free program that adds a virtual audio cable with two ends:

- **CABLE Input:** Blastpad sends your voice and the sounds here.
- **CABLE Output:** your voice chat app or game uses this as if it were your microphone.

## Contents

1. [How it works](#how-it-works)
2. [Requirements](#requirements)
3. [Install Blastpad](#1-install-blastpad)
4. [Install VB-Audio Virtual Cable](#2-install-vb-audio-virtual-cable)
5. [Set up Blastpad](#3-set-up-blastpad)
6. [Set up your voice chat app or game](#4-set-up-your-voice-chat-app-or-game)
7. [Where to get sounds](#where-to-get-sounds)
8. [Usage](#usage)
9. [Blastpad Trim](#blastpad-trim)
10. [Troubleshooting](#troubleshooting)
11. [Where your data is stored](#where-your-data-is-stored)
12. [Feedback](#feedback)
13. [License](#license)

## Requirements

- 64-bit Windows 10 or 11.
- [VB-Audio Virtual Cable](https://vb-audio.com/Cable/), which is free.
- Sounds in MP3, WAV, OGG, FLAC or M4A.

## 1. Install Blastpad

Go to the [latest release](https://github.com/klubelar-org/Blastpad-soundboard/releases/latest) and download one of these:

| File | What it is |
|---|---|
| `Blastpad-Setup-<version>.exe` | **Installer** (recommended). No administrator rights needed. Adds Blastpad to the Start menu, lets you choose the language, the sounds folder and whether to start with Windows, and can be uninstalled from Windows Settings. [Blastpad Trim](#blastpad-trim) is an optional component, ticked by default. |
| `Blastpad-<version>-portable.zip` | **Portable version.** Extract the ZIP anywhere (even a USB stick) and run `blastpad.exe`. It includes Blastpad Trim (`blastpad-trim.exe`). Your settings and sounds stay inside that folder. |

To update, run the new installer over the old one, or replace `blastpad.exe` and `blastpad-trim.exe` in the portable folder. Your sounds and settings are kept.

> [!NOTE]
> **Windows protected your PC?** Blastpad isn't digitally signed, so Windows SmartScreen may warn you the first time you open the installer or the app. Click **More info** → **Run anyway**. If you want to check that the download is intact, compare its SHA-256 (`Get-FileHash <file>` in PowerShell) with the one in `SHA256SUMS.txt` from the release.

## 2. Install VB-Audio Virtual Cable

1. Download the Windows package from <https://vb-audio.com/Cable/>.
2. Extract the ZIP to a folder.
3. Right-click `VBCABLE_Setup_x64.exe` → **Run as administrator** → **Install Driver**.
4. **Restart your PC.**

> [!IMPORTANT]
> After installing, Windows sometimes makes "CABLE Input" the default sound output, and then you stop hearing your PC. If that happens:
> 1. Go to **Settings → System → Sound**.
> 2. Under **Output**, choose your headphones or speakers again.

## 3. Set up Blastpad

1. Open Blastpad from the Start menu (or `blastpad.exe` in the portable version).
2. Click **Settings** (top right) and check the devices:

| Setting | What to choose |
|---|---|
| **Microphone** | Your real microphone. When you speak, the **Mic level** bar should move. |
| **Virtual mic output** | **CABLE Input (VB-Audio Virtual Cable)**. It is usually selected automatically and shows a **Detected** badge. |
| **My headphones** | Your headphones or speakers, so you hear the sounds too. |

If you plug in or unplug headphones while the app is open, click **Refresh**.

If you see **VB-Audio Virtual Cable not detected** at the top, go back to step 2. Check that you installed it as administrator and restarted your PC.

<p align="center">
  <img alt="Blastpad settings" src="assets/screenshot-settings-en.png" width="820">
</p>

The app is in English and Spanish. To switch, use **Settings → Language**.

## 4. Set up your voice chat app or game

The rule is always the same: **choose "CABLE Output" as your microphone**. Don't choose your real mic: your voice already gets there through Blastpad.

1. Open the audio or voice settings of your voice chat app or game.
2. As the **microphone** (or input device), choose **CABLE Output (VB-Audio Virtual Cable)**.
   - If there's no microphone option, make it the Windows default microphone: **Settings → System → Sound → Input → CABLE Output**.
3. **Turn off voice processing** if the app has it: **noise suppression**, **echo cancellation** and **automatic gain control**. If you leave them on, the app may mistake the sounds for background noise and cut or mute them. If it can't be turned off completely, set it as low as possible.
4. **Check the input mode:**
   - With **voice activity**, turn off automatic sensitivity and lower the threshold, so the start of each sound isn't cut off.
   - With **push-to-talk**, sounds are only sent while you hold the key down.

Other people hear the sounds just like your voice. To play them without leaving a game, use [hotkeys](#hotkeys).

## Where to get sounds

Blastpad doesn't come with any sounds: you add your own.

A good place to find them is **[myinstants.com](https://www.myinstants.com)**, a huge collection of memes and short sound effects:

1. Find a sound and open its page.
2. Click **Download MP3**.
3. In Blastpad, click **Import** or drag the MP3 onto the window.

You can also use any MP3, WAV, OGG, FLAC or M4A file you already have.

> [!NOTE]
> The sounds on those websites belong to their authors. Check that you're allowed to use them, and use them responsibly.

## Usage

### Sounds

- **Add sounds:** click **Import** → **Files…**, or drag the files onto the window. You can add several at once.
  - Blastpad keeps its own copy in its sounds folder, so you can delete or move the original.
  - **Import** → **Folder…** imports a whole folder. You can keep it as a subfolder.
  - With **Normalize volume on import** turned on, which is the default, very loud or very quiet sounds are adjusted so they all sound alike.
- **Sounds folder:** **Folder** opens it. Any audio file you copy there yourself is added when you click **Reload** (`F5`).
- **Play:** click the sound's card. Click again to stop it.
- **Per-sound options:** the card's **⋯** button, or right-click. You can rename it, assign a hotkey, change its volume, colour and category, or delete it.
  - **Preview (only me):** the sound plays in your headphones but others don't hear it. Useful for checking a sound first.
- **Categories:** the **+** button next to the tabs creates one. Right-click a tab to rename or delete it. When you delete a category, its sounds move to **All**.
- **Search:** `Ctrl+F`.

### Bottom bar

- **My voice:** your voice's volume on the virtual mic. The button on its left mutes it.
- **Sounds:** the sounds' volume for other people.
- **My headphones:** the sounds' volume in your headphones. It doesn't change what others hear.
- **Stop all:** stops every sound.

### Hotkeys

Each sound can have its own key:

1. Open the sound's **⋯** menu → **Assign hotkey**.
2. Press the key or combination. While you hold it, it shows on screen (`Ctrl+Shift+…`).
3. When you release it, it is saved.

In that window, `Esc` cancels and `Backspace` removes the hotkey.

**Allowed shortcuts:**
- A single key: `F1`, `Num 1`, `Pause`, `Insert`…
- A combination: `Ctrl`, `Alt`, `Shift` or `Win` plus a key, such as `Ctrl+Shift+1`, `Alt+F2` or `Ctrl+Alt+Num 5`.

**Shortcuts that aren't allowed:**
- Letters, numbers, Space, Enter or Tab without `Ctrl`, `Alt` or `Win`. You would no longer be able to type them in chat.
- Shortcuts that Windows reserves: `Alt+F4`, `Alt+Tab`, `Ctrl+Alt+Del`, `F12` on its own and nearly all `Win` ones.

**Shortcuts already in use:** if you pick a key another sound already uses, Blastpad asks whether to reassign it to the new sound.

**Stop all and Mute my voice:**
- While the Blastpad window is in front, `Esc` stops all sounds and `F12` mutes your voice.
- To use them from a game, give them a key in **Settings → Hotkeys → Change**.

**Things to keep in mind:**
- **Hotkeys work even when Blastpad is minimized or in the tray,** with the game in front. If you only want them while its window is in front, turn off **Settings → General → Hotkeys work inside games**.
- **A key you assign is only received by Blastpad.** If you assign `F1`, the game no longer gets `F1`. Pick keys your game doesn't use.
- **Number pad keys** (`Num 0`–`Num 9`) only work with **Num Lock** on.
- **If another app already uses a shortcut,** Blastpad shows a warning and the key turns red on the card. Pick another one.

### Playback settings

- **Latency:** how long your voice takes to reach others.
  - **Low · 10 ms** gives the least delay, but some computers stutter with it.
  - If your voice sounds choppy, try **Normal** or **Safe**.
  - Below it you can see your voice's actual delay.
- **When another sound starts:**
  - **Mix them:** the new sound plays together with the earlier ones.
  - **Stop the previous one:** the new sound stops the ones that were playing.

### System tray and starting with Windows

- **Closing the window:** with the X, Blastpad keeps running next to the clock (it may be hidden under `^`), and your voice and hotkeys stay active. To quit completely, right-click its icon → **Quit**.
  - If you'd rather have the X quit the app, turn off **Minimize to tray on close**.
- **Start with Windows:** Blastpad opens minimized in the tray when you turn on your PC.
  - It remembers where `blastpad.exe` was when you turned the option on. If you move the portable version, turn the option off and on again.
- If you open Blastpad while it's already running, the window that was already open comes to the front.

## Blastpad Trim

**Blastpad Trim** is an audio trimmer that comes with Blastpad. Use it to keep just the part of a sound you want, clean it up and save it straight to your sounds folder. It opens MP3, WAV, OGG, FLAC and M4A files up to 30 minutes long.

<p align="center">
  <img alt="Blastpad Trim" src="assets/screenshot-trim-en.png" width="820">
</p>

**Opening it**
- **From Blastpad:** the **Blastpad Trim** card in the **Tools** column opens it empty. A sound's **⋯** menu → **Open in Blastpad Trim** opens it with that sound.
- **On its own:** **Blastpad Trim** in the Start menu, or `blastpad-trim.exe` in the portable version. You can also drop an audio file onto its window.
- If the card says **Download**, Blastpad Trim isn't installed. Run the installer again and tick **Blastpad Trim**.

**Editing**
- Drag on the waveform to select a part, then **Keep only the selection** or **Delete selection** (`Del`).
  - Cuts in the middle are smoothed automatically so you won't hear clicks.
  - Removed parts can be brought back with **Restore**.
- **Remove silence** at the start and the end, and also in the middle if you tick **Also silence in the middle**.
- **Normalize to −1 dB**, and add a **Fade in** and a **Fade out**.
- **Listen** with `Space`:
  - **My headphones:** only you can hear it.
  - **Through the mic:** it plays through the virtual cable, the way your voice chat or game will hear it.
- `Ctrl+Z` and `Ctrl+Y` undo and redo. Your original file is never changed.

**Saving**
- **Save to Blastpad** (`Ctrl+S`) saves it as a WAV in your sounds folder. When you go back to Blastpad, it's already there; if not, click **Reload** (`F5`).
- **Save as…** saves it anywhere else.

**Recording what's playing on your PC**
1. Click **Record**. In **Record from**, choose the output you want to record. By default it's the one Windows uses.
2. Click **Start** and play what you want to record.
   - **Stop** pauses the recording.
   - **Start** carries on with the same recording.
3. Click **Finish**: the recording opens in the trimmer, ready to cut and save. **Discard** throws it away.

Recordings can be up to 10 minutes long. Some protected content can't be recorded and comes out silent.

> [!NOTE]
> What you record belongs to its authors. Check that you're allowed to use it, and use it responsibly.

## Troubleshooting

**Nobody can hear me.**
- **In your voice app:** the microphone must be **CABLE Output**.
- **In Blastpad's Settings:**
  - **Microphone:** your real mic. The level bar should move when you speak.
  - **Virtual mic output:** CABLE Input.
- **In the bottom bar:** your voice must not be muted, and the **My voice** volume must not be at 0.

**People hear me, but not the sounds.**
- Check the **Sounds** volume.
- Make sure the sound doesn't have **Preview (only me)** turned on.

**Sounds arrive clipped or cut short.**
- Turn off noise suppression, echo cancellation and automatic gain control in your voice chat app. See [step 4](#4-set-up-your-voice-chat-app-or-game).

**My voice sounds robotic or choppy.**
- Raise **Latency** to **Normal** or **Safe**.
- If Settings reports dropouts, close heavy programs or try another USB port for your headphones.

**I can't hear the sounds in my headphones.**
- Check **My headphones** in Settings and the **My headphones** volume in the bottom bar.
- If you unplugged your headphones, plug them back in and click **Refresh**.

**I stopped hearing my PC after installing VB-Cable.**
- Windows changed the default output. See the note in [step 2](#2-install-vb-audio-virtual-cable).

**Hotkeys don't work in my game.**
- Turn on **Hotkeys work inside games**.
- Check that the key isn't red on the card. If it is, another app already uses it.
- For `Num` keys, turn Num Lock on.
- If the game runs as administrator, try running Blastpad as administrator too.

## Where your data is stored

| | Installer | Portable |
|---|---|---|
| **Settings** (`config.json`) | Next to `blastpad.exe`, by default in `%LOCALAPPDATA%\Programs\Blastpad` | Next to `blastpad.exe` |
| **Sounds** | The folder you chose when installing (by default `%APPDATA%\Blastpad\sounds`) | `sounds\`, next to `blastpad.exe` |
| **Blastpad Trim preferences** (`trim.json`) | Next to `blastpad-trim.exe` | Next to `blastpad-trim.exe` |

- `config.json` stores devices, volumes, settings, the sound library and hotkeys. Hotkeys are readable text, for example `"Ctrl+Shift+1"`.
- To move your sounds, use **Settings → Folders → Sounds folder → Change…**. Blastpad offers to move the ones you already have.
- If Blastpad can't write next to `blastpad.exe` (for example, inside `C:\Program Files`), it saves its settings in `%APPDATA%\Blastpad` and tells you.
- To back up everything or take it to another PC, copy `config.json` and the sounds folder while Blastpad is closed.
- Uninstalling never deletes your sounds, `config.json` or `trim.json`, in case you reinstall.
- If `config.json` gets damaged, Blastpad keeps it as `config.json.bak` and starts with the default settings.

To open a folder such as `%APPDATA%\Blastpad`, type the path into File Explorer's address bar.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/klubelar-org/Blastpad-soundboard/issues). Please include your Windows version, what you did and what happened.

## License

Blastpad is free to use, but it isn't open source. It's released under the [PolyForm Strict License 1.0.0](LICENSE).

In short:

- **You may** use it for any noncommercial purpose: personal use, entertainment, learning, hobby projects, or within charities, educational institutions or government bodies.
- **You may not** distribute it, change it, or build new works based on it.
- **No warranty:** it comes as is, and the author isn't liable for any damage it may cause.

This summary is only a guide: the text in [`LICENSE`](LICENSE) is what applies.

### Credits

- [VB-Audio Virtual Cable](https://vb-audio.com/Cable/), by VB-Audio Software. Installed separately, under its own license.
- [Inter](https://rsms.me/inter/) and [JetBrains Mono](https://www.jetbrains.com/lp/mono/) fonts, under the SIL Open Font License.
- [Phosphor](https://phosphoricons.com/) icons.
- Blastpad is built with Rust and open-source libraries. Their licenses are in [`THIRD_PARTY_LICENSES.html`](THIRD_PARTY_LICENSES.html), which is also included with the app.
