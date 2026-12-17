<p align="center">
  <img src="docs/images/header.svg" alt="BALANCE: stereo and dynamics reference meter" width="900">
</p>

<p align="center">
  <img src="docs/images/balance_mark.svg" alt="BALANCE" width="316">
</p>

# BALANCE

Free stereo and dynamics reference meter for mixing and mastering, from MDMAchine Audio.

Built by **MDMAchine Audio**. Explore the full plugin suite at **[https://mdmachine.audio/](https://mdmachine.audio/)**.

**[Download Latest Release (Win & macOS)](https://github.com/MDMAchine/BALANCE/releases/latest)**

**0 subscriptions · 0 accounts · 0 telemetry · Free for personal and commercial music production**

![BALANCE v2.7.28 main window](docs/balance_gui.png)

## What it does

BALANCE measures your mix in real time and never changes the sound. Leave it on your master bus.

- **Bit-transparent pass-through.** Zero processing on the audio path: what goes in comes out bit for bit, so it is safe to leave strapped across the master bus permanently.
- **Loudness and dynamics.** Integrated, short-term and momentary LUFS (BS.1770-4), true peak, crest factor, PLR, DR and loudness range (LRA), with a peak (amber) and RMS (cyan) history graph and a LUFS target knob with presets such as Spotify at -14 LUFS.
- **Stereo and spectrum.** Real-time spectrum analyser with L/R, M/S, left and right views, stereo correlation and balance meters, mono-compatibility and sub-bass warning lights, a goniometer scope, a chroma wheel, and a dashed reference ghost spectrum from a loaded reference track.
- **Measurement export.** Right-click the history graph to save the last 30 seconds as CSV; the standalone can also log a whole session to CSV.
- **Flexible workspace.** Resizable FULL, LITE and MINI views, so it fits a big monitor or a thin strip in your DAW.
- **Standalone extras.** A file player for reference tracks, a hosted-plugin slot for A/B comparison, an offline render, and on Windows a LOOPBACK source that meters whatever your default output device is playing (a browser, a streaming app, a DAW) with no routing cables.

## Downloads

| Platform | Formats | File |
|---|---|---|
| Windows 10/11 (x64) | VST3, CLAP, Standalone `.exe` | `MDMAchine_BALANCE_2.7.28_win_r1.zip` |
| macOS Universal (Apple silicon and Intel) | AU, VST3, CLAP, Standalone `.app` | `MDMAchine_BALANCE_2.7.28_mac_r1.zip` |

Get them from the **[Releases page](https://github.com/MDMAchine/BALANCE/releases/latest)**. Check each download against `SHA256SUMS.txt` before installing. `INSTALL.txt` has the install paths and steps. The user manual (PDF and Markdown) is in each zip and in the `Manual` folder here.

The Windows binaries are not code-signed. The Mac builds are ad-hoc signed, not notarized.

### macOS Sequoia 15 and later: clear the quarantine flag

macOS blocks unsigned downloads the first time. After unzipping, run this once in Terminal, pointing at the folder you unzipped:

```
xattr -dr com.apple.quarantine ~/Downloads/<Unzipped_Folder>
```

Then copy the plugins to their folders as described in `INSTALL.txt`. If you already installed them, run the same command on the installed copies (for example `~/Library/Audio/Plug-Ins/VST3/BALANCE.vst3`).

## Sources (standalone)

The standalone app has three SOURCE buttons in the header: FILE, INPUT and LOOPBACK. Exactly one is on at a time.

- **FILE** meters the reference file playing in the PLAYER strip.
- **INPUT** meters the audio input device you chose.
- **LOOPBACK** meters whatever your default output device is playing. BALANCE's own output is muted while LOOPBACK is on, so it cannot hear itself. LOOPBACK is Windows standalone only: the VST3, CLAP and AU plugins do not contain it.

## Reporting a bug

Open an issue on this repository. Include the plugin version (2.7.28), your OS and DAW, what you did and what happened. Each zip contains `BUG_REPORT_TEMPLATE.txt` with the questions that help most.

## Support and licence

- Website: **[https://mdmachine.audio/](https://mdmachine.audio/)**
- Email: **support@mdmachine.audio**
- Issues: https://github.com/MDMAchine/BALANCE/issues

BALANCE is freeware. You can use it for free in personal and commercial music production, and you can share the unmodified official release archives for free with credit to MDMAchine and a link back to [https://mdmachine.audio/](https://mdmachine.audio/). It is distributed as binaries only; reverse engineering is not permitted except where the law says that restriction cannot apply. See `LICENSE.txt` for the full terms. BALANCE embeds the Inter and JetBrains Mono typefaces under the SIL Open Font License 1.1; the texts are in `ThirdParty/`.

Built by **MDMAchine Audio** · [https://mdmachine.audio/](https://mdmachine.audio/) · support@mdmachine.audio
