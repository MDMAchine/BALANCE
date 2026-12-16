# BALANCE User Manual

- Manual Version: V2.7.28
- Plugin: BALANCE
- Plugin Version: 2.7.28
- Developer: A&E Concepts | MDMAchine
- Formats: VST3, CLAP, Standalone (Windows 10/11, x64); AU, VST3, CLAP, Standalone (macOS, Universal: Apple silicon and Intel)
- Price: Free
- Date: 2026-12-15 (control reference 11A and window modes 3A added; Known Limits corrected)

Supersedes: BALANCE_Manual_V2_7_24.md

---

## Changes since 2.7.16

| Version | Change |
|---|---|
| **2.7.17** | Footer brand label corrected to "MDMAchine". Display only, no audio change. |
| **2.7.18** | In the plugin (VST3 and CLAP), the integrated LUFS reading, LRA, and the accumulated measurement data are now saved with the DAW session and restored when you reload the project. The measurement continues from where it left off rather than starting fresh. No sound change. |
| **2.7.19** | The ABOUT panel link and the footer freeware link now open the public BALANCE page on GitHub (github.com/MDMAchine/BALANCE). The old website link, which no longer worked, is removed. No sound change. |
| **2.7.20** | The Windows and Mac beta builds drop an unused code stub. No sound change and no layout change. |
| **2.7.21** | CSV LOG (standalone) now ends each log file with a one-line session summary: duration, integrated LUFS, LRA and the highest true peak. No sound change. |
| **2.7.22** | New Amber display theme: settings menu > **Theme** > Phosphor / Amber (section 11). The choice is saved on your computer and applies to every open BALANCE window. Display only, no sound change. |
| **2.7.23** | HISTORY: right-click the graph and choose **Save last 30 s as CSV...** to write what the graph shows to a file (section 5). CSV LOG and the history save now ask before overwriting an existing file, including when BALANCE adds the .csv ending to the name you typed, and CSV LOG now tells you when it cannot create the folder (section 16). No sound change. |
| **2.7.24** | Windows standalone: new **LOOPBACK** SOURCE choice next to FILE and INPUT. It meters whatever the default output device is playing (section 13A). The VST3 and CLAP plugins do not contain it. The plugin audio path is unchanged and still passes audio through bit for bit. |
| **2.7.25** | The RENDER panel TARGET choice now follows the Phosphor / Amber theme the moment you switch it, instead of keeping the old colours until the window was reopened. Display only, no sound change. |
| **2.7.26** | Medium mint glow on three things only: the selected (solid) pills, the LUFS TARGET value arc, and a soft halo behind the big LUFS-I readout (section 11). Text, the LUFS TARGET label, the mint boxes and the BALANCE wordmark are drawn exactly as before. The glow is skipped in ECO mode and in the LITE and MINI layouts. Display only: the plugin audio path is unchanged and still passes audio through bit for bit. |
| **2.7.27** | Footer fix: the bottom status line of the full-size window no longer cuts off at the right edge (MINI and LITE have no footer). The tips area and the ABOUT and SNAP buttons now sit side by side without overlapping, the tips text is not chopped at a fixed length, and the right-hand readout shows the sample rate with its unit (for example 44.1 kHz / 24 smp). Muted grey text on the Phosphor and Amber themes is a little brighter so small labels are easier to read. Display only, no sound change; the audio path is untouched and still passes audio through bit for bit. |
| **2.7.28** | Look refresh, display only: the accent colour is now mint #5EF2C8, the RMS trace is cyan (#7DD3FC), the PEAK trace is amber (#FBBF24) and the LUFS-S trace takes the accent colour. Labels and section titles use the Inter typeface and numeric readouts use JetBrains Mono, both built into the plugin (SIL Open Font License, texts in the download). The Amber theme colours are unchanged. No sound change; the audio path is untouched and still passes audio through bit for bit. |

---

## 1. Overview

BALANCE is a free stereo and dynamics reference meter for mixing and mastering.
It measures loudness (BS.1770-4 LUFS), true peak, dynamic range, stereo
correlation, and spectral content in real time. It never modifies the audio
passing through it; the host hears exactly what it sent in.

The standalone app adds a built-in file player, a hosted-plugin slot for
A/B comparisons, and an offline render with optional normalization.

BALANCE is free to use in any project and runs as soon as you open it.

![BALANCE standalone, main window with test_input.wav playing at 0:03 (Spotify -14 LUFS target, goniometer scope)](images/BALANCE_main.png)

---

## 2. Installation

**VST3 (Windows):**
Copy `BALANCE.vst3` (the entire folder) to `C:\Program Files\Common Files\VST3\`
or any custom VST3 folder your DAW scans. Restart the DAW and rescan.

**CLAP (Windows):**
Copy `BALANCE.clap` to `C:\Program Files\Common Files\CLAP\` or your DAW's
CLAP folder. Restart and rescan.

**Standalone:**
Copy `BALANCE.exe` to any folder and run it directly. No installer is needed.
The standalone opens a floating window and uses your default audio device.
Click **SOURCE** in the header to choose a different audio device.

**"Audio input is muted to avoid feedback loop" banner:** the standalone mutes its audio input by default, so a microphone feeding your speakers cannot howl. While it is muted, the banner shows across the top of the window and the meters only see audio played inside BALANCE (reference files or a hosted plugin). To meter a live input, click **Settings...** on the banner and turn off **Mute audio input**; use headphones or an input that does not hear your speakers. On macOS the same banner appears; allow microphone access when macOS asks, or the input stays silent.

**Formats in one sentence:** VST3 and CLAP insert on a track and meter what the
track sends. The standalone runs outside your DAW and can play reference files
or host another plugin for comparison.

---

## 3. Plugin vs. Standalone Layouts

BALANCE has two visual layouts depending on how you open it.

### Plugin layout (VST3 / CLAP)

The plugin window is narrower because the PLAYER, HOSTED VST3, and RENDER
panels are hidden -- those features require a standalone app environment and
have no meaning on a DAW track. The meters reflow to use the freed space,
giving wider history, scope, and Bark strip panels, and a taller loudness
and spectrum row.

A **preset bar** runs across the top: left and right arrows step through
presets, the centre shows the current preset name (with an asterisk when
you have changed it), **S** saves a user preset, and **A / B** toggle the
A/B compare slots (see Section 12).

There is no BYPASS button. BALANCE never processes audio, so the host's own
bypass is the correct control. Bypassing in the host simply stops sending
samples to the plugin; BALANCE's measurements pause and resume cleanly.

### Standalone layout

The standalone window (1280 x 820 base size) is divided into these areas,
top to bottom:

| Area | What it shows |
|---|---|
| Header strip | SOURCE selector (FILE / INPUT / LOOPBACK; LOOPBACK is Windows standalone only, section 13A), device chooser, target preset, ANIM (switches every animation layer on or off), ECO, scale, PIN (keeps the window always on top; standalone only), **CSV LOG** (records meter data to a CSV file; standalone only) |
| PLAYER strip | File transport: LOAD, play/pause, seek bar, LOOP, eject, filename, recent files |
| LOUDNESS + target | LUFS-I, short-term LUFS, momentary LUFS, LRA, true peak, LUFS target knob, IN/OUT meters |
| HISTORY panel | 30-second rolling graph of peak, RMS, and LUFS-short-term |
| SPECTRUM panel | Real-time frequency spectrum |
| CHROMA panel | 12-bin pitch-class energy wheel |
| SCOPE panel | Selectable scope: Goniometer, Phase Scope, Corr-Time, Waterfall, Spectrum, Chroma |
| Bottom tiles | CREST, PLR, DR, CORR M/S, LRA tiles |
| MONO / SUB row | Mono-fold check (sub energy vs. mono sum) and stereo Bark strip |
| MOTION strip | Seven animation on/off buttons |
| HOSTED VST3 panel | Load a plugin for listen comparison (standalone only) |
| RENDER panel | Offline render of the loaded file through the hosted plugin (standalone only) |

The footer shows the version number, sample rate, block size, and the MDMAchine brand label. The **ABOUT** button opens a credits and version panel, **SNAP** saves a screenshot of the window, **TIPS** turns hover tooltips on or off, and the curved arrows next to the device chooser are undo and redo.

![Loudness, History, Spectrum (Mid/Side, -40 dB range), Chroma and Scope (goniometer) panels while a file plays](images/BALANCE_meters.png)

---

## 3A. Window Modes (VIEW: FULL / LITE / MINI)

The **VIEW** box in the header switches the window between three layouts. The choice is saved with the session. It changes only what you see: the measurements keep running underneath and the audio path is untouched.

| VIEW | Size at 100% | What it shows |
|---|---|---|
| **FULL** | Normal window (section 3) | Everything described in this manual. |
| **LITE** | 640 x 340 | A reduced view: big LUFS-I, M and S loudness, LRA, TP, PLR, DR, the CORR strip, and the MONO and SUB lights. |
| **MINI** | 560 x 100 | A skinny strip: LUFS-I, LUFS-S, TP, CORR with the M and S levels in dB, and the SUB light. |

LITE and MINI keep their own shape when you resize (drag an edge or corner, from 75% to 200% of the size above). The VIEW box is also on the LITE and MINI header, so you can go back to FULL from there. The mint glow (section 11) is not drawn in LITE and MINI.

---

## 4. Loudness Panel (BS.1770-4)

BALANCE measures loudness per the ITU-R BS.1770-4 standard: K-weighted
mean-square summed across channels (not averaged), gating applied for the
integrated and LRA readings.

| Readout | What it means |
|---|---|
| **I** (integrated LUFS) | Gated whole-program loudness since last reset. The label shows elapsed time ("I 4:32") so you know how long the measurement has been running. In the plugin (VST3 and CLAP), this reading and LRA are saved with the DAW session and restored when you reopen the project. |
| **S** (short-term LUFS) | 3-second sliding window. Responds to section-level changes. |
| **M** (momentary LUFS) | 400 ms sliding window. Shows the loudness of individual phrases. |
| **LRA** | Loudness range: the span between the quieter and louder parts of the program. |
| **TP** (true peak) | Maximum true peak (between-sample peak), estimated with the BS.1770-4 Annex 2 four-times polyphase filter. Flashes red above 0 dBTP, warm amber above -0.5 dBTP. Click **[R]** next to the I readout to reset I, LRA, TP, DR, and Crest in one step. |

**LUFS Target knob:** Sets your target in the range -30 to -6 LUFS (default
-14 LUFS). Double-click or right-click to type a value directly (clamped to
the -30 to -6 LUFS range). Ctrl+click resets to the default (-14 LUFS). A
tooltip on the knob describes these gestures. The panel shows how far the
integrated reading is above or below target. Presets can change the target;
the knob can also be set directly.

**IN / OUT meters:** A small pair of RMS-bar / peak-tick meters on the right
side of the LOUDNESS panel shows instantaneous signal level (-60 to 0 dBFS).
BALANCE is pass-through, so IN and OUT are always equal.

---

## 5. History Panel

A 30-second rolling graph of your signal, updated every 100 ms.

**Scale buttons:** -24 / -36 / -60 / -90 choose the dB window of the graph
(how much headroom the y-axis covers). The setting is saved with the session.

**Trace buttons:** PEAK / RMS / LUFS-S switch individual traces on or off.
RMS is smoothed over 300 ms (three 100 ms chunks) to reduce per-beat jitter.

Transport discontinuity markers appear as thin vertical lines when the playhead
jumps (loop boundary, skip). Up to eight markers are kept.

**Save last 30 s as CSV (2.7.23):** Right-click the history graph and choose **Save last 30 s as CSV...**. The item is greyed out until the graph has some data. It works in the standalone and in the plugin. The save dialog opens in the same folder as CSV LOG (default `Documents\MDMAchine\BALANCE`; the last-used folder is remembered, see section 16) and suggests the name `BALANCE_history_YYYYMMDD_HHMMSS.csv`. If you pick a name that already exists, BALANCE asks before it overwrites the file.

The file holds two comment lines that start with `#`, a header row, then one row per 100 ms chunk of the graph, oldest first:

| Column | Unit | What it holds |
|---|---|---|
| time_s | s | Age of the chunk relative to now: -29.9 for the oldest chunk of a full graph, 0.0 for the newest |
| Peak_dBFS | dBFS | Peak level in that chunk |
| RMS_dBFS | dBFS | RMS level (300 ms average, as in the graph) |
| LUFS_S | LUFS | Short-term loudness (3 s window) |
| Transient | 0 / 1 | 1 if an onset was detected in that chunk |

The last line of the file is a summary comment:

`# SESSION_SUMMARY window_s=<seconds> session_lufs_i=<LUFS> session_lra_lu=<LU> max_peak_dbfs=<dBFS>`

`window_s` is how many seconds of history the file holds (30.0 for a full graph, less while the graph is still filling). `session_lufs_i` and `session_lra_lu` are the same integrated loudness and loudness range as the readout: measured **since the last integrated reset**, not limited to the 30 seconds in the file. `max_peak_dbfs` is the highest Peak_dBFS value in the rows. Spreadsheets and scripts that skip `#` lines read the data rows as normal. If the file cannot be written (the folder cannot be created, or the file is locked or read-only), a warning box names the file and nothing is saved.

---

## 6. Spectrum Panel

Real-time log-frequency spectrum from a dedicated 4096-point Hann-windowed
FFT, refreshed at 60 Hz. A +3 dB/oct tilt is applied so pink noise reads
flat -- the label "-3 dB/oct" in the top corner confirms the tilt is active.

**Panel buttons:** -20 / -40 / -60 / -80 pick the range floor, **L+R** shows the
mono sum, **L/R** shows left and right as two traces, **M/S** shows mid and side,
**L** shows the left channel alone, **R** shows the right channel alone,
**1/3** toggles 1/3-octave smoothing, **FRZ** freezes the current trace, and
**REF** draws a dashed ghost of the loaded reference file's long-term average
spectrum behind the live trace. The same choices are in the right-click menu.

**M/S view:** The M/S option shows the mid (sum) and side (difference) spectra
as separate traces (the `spec_stereo` setting, see section 11A). The L and R
options each draw one trace in the same style.

**Range:** Right-click to select the dB range preset: +42 down to -20 (tight),
-40 (normal, the default), -60 (wide) or -80 dB (full). Setting is saved with
the session.

**1/3 Oct smoothing:** Right-click to toggle. When on, adjacent bins are
averaged using a 1/3-octave bandwidth window; the label "1/3 OCT" appears at
the top. Useful for comparing tonal balance at a glance without per-bin
jitter.

**Freeze:** FRZ or the right-click menu captures the current
spectrum as a gold trace overlay. The word "FREEZE" appears at the top while
active. Freeze state is not saved with a preset.

![Spectrum right-click menu with range, display and channel-mode choices (no file loaded)](images/BALANCE_spectrum_menu.png)

**Crosshairs:** Hover over the spectrum to see a crosshair with a floating
label showing the exact frequency (Hz), level (dB), and musical note name.

---

## 7. Chroma Panel

A 12-segment wheel showing the pitch-class energy distribution across the
program -- in other words, which notes are loudest in the mix at any moment.
Each segment's brightness and size reflects the energy in that pitch class
(C, C#, D... through B). The dominant pitch class is shown as a large label
in the centre.

With no signal present, the wheel dims and shows no key label.

**Circle of Fifths layout:** The **LINEAR** and **5THS** buttons in the panel title (or a right-click on the wheel) switch between
chromatic order (C at the top, then C# D etc.) and circle-of-fifths order
(C G D A E B F# C# G# D# A# F). The CoF layout groups harmonically
related notes together and can make key relationships more obvious.

---

## 8. Scope Panel

A single panel with a selectable display mode. Click anywhere in the scope to
cycle through all six modes. You can also use the dropdown in the panel title.

![Scope mode dropdown, six modes with GONIOMETER checked](images/BALANCE_scope_menu.png)

| Mode | What you see |
|---|---|
| **Goniometer** | Traditional phosphor-persistence vectorscope. L-R on the horizontal axis, L+R on the vertical. A signal dead in the centre is mono; a wide smear is wide stereo; a horizontal line is out-of-phase. |
| **Phase Scope** | Two oscilloscope lanes, L and R overlaid. |
| **Corr-Time** | Correlation coefficient over a ~10-second window. +1 is fully in-phase, 0 is uncorrelated, -1 is out-of-phase. Suppressed on silence; shows "NO SIGNAL". |
| **Waterfall** | Scrolling time-frequency heatmap (green = in phase, red = out of phase per Bark band). |
| **Spectrum** | The same real-time spectrum as the Spectrum panel above, shown here when those panels are hidden (plugin builds) or when you prefer it in the scope slot. |
| **Chroma** | The same chroma wheel as the Chroma panel. |

The scope panel uses the full available height. Broadband correlation is shown
in the CORR M/S tile (see Section 9).

---

## 9. Bottom Tiles

| Tile | What it shows |
|---|---|
| **CREST** | Peak-to-RMS ratio in dB. Holds for 5 seconds then decays at 12 dB/s. Higher values = more transient / dynamic material. |
| **PLR** | Peak-to-Loudness Ratio: true-peak max minus integrated LUFS. Shows "--" until both are valid. |
| **DR** | Gated LUFS-Short-term range: the difference between the loudest and quietest short-term windows above the gate (-50 LUFS absolute, -20 LU relative). Shows "--" until primed. |
| **CORR M/S** | Combined correlation and Mid/Side tile. The title row shows "CORR M/S" on the left and **DELTA** (the difference between recent and longer-term correlation) on the right, with a **SIDE HEAVY** flag when the side signal dominates. Below that: the broadband correlation value as a horizontal bar with a ball indicator and peak-hold ticks; click the bar to clear the ticks. The bottom two rows show the **M** (Mid) and **S** (Side) RMS levels over the last 400 ms. With no signal, all values show "--". |
| **LRA** | Repeated for at-a-glance reference alongside the other tiles. |

---

## 10. MONO / SUB Row and Bark Strip

**Sub safety indicator:** Monitors the sub-bass energy below 120 Hz. When
the mono-summed sub energy is significantly weaker than the stereo sub energy
(more than about 2 dB loss), the indicator pulses red -- a warning that your
low end may collapse on mono playback systems. No sub cancellation detected
shows as a neutral state. With no signal present, the MONO and SUB lights
show dim dots with "--" readouts.

**Bark strip:** 24 frequency bands across the hearing range (Bark scale), each
showing the L/R correlation in that band. Green tint on bands at or above
5 kHz (normal stereo wideness in the highs). Red tint on sub-200 Hz bands
below the zero line (phase cancellation risk in the lows). Hover over a band
to see its centre frequency. With no signal, the strip draws no bars.

---

## 11. Motion Strip (MOTION)

Seven buttons control the animated elements of the display. Each maps to a
parameter that is saved with the session:

| Button | What it controls |
|---|---|
| **REACT** | Reactive layer animations (scopes, meter flash) respond to the signal. |
| **IDLE** | Status panel breathes gently when there is no signal. |
| **TRAIL** | Phosphor persistence on the goniometer (labelled TRAIL to fit the tile). |
| **GRID** | Show/hide the grid lines on the history and spectrum panels. |
| **PK FLASH** | True-peak readout flashes on a new maximum above -1 dBTP. |
| **BARK** | Bark strip band animations. |
| **TICKS** | Transient tick marks on the history graph. |

Turn some or all off if you need lower CPU use, or use **ECO** mode in the
header to halve the paint rate while keeping measurement accuracy unchanged.

### Theme (Phosphor / Amber)

Click the settings (gear) icon in the header, or right-click an empty part of the window, to open the animation menu (the **ANIM** button itself only switches every animation layer on or off). Below the animation choices, ECO Mode and **UI Scale**, the **Theme** submenu lists **Phosphor** (the default green-on-dark look) and **Amber** (amber on a warm dark chassis). The theme is a viewing preference like the UI scale: it is saved in a small settings file in your user folder (`BALANCE_theme.settings`, in the MDMachine settings folder under your user application data folder; on macOS under Application Support), not in the DAW project or in presets. It applies to every open BALANCE window at once and never changes a measurement. In Amber the near-limit warning colour is a deeper orange so that it stays distinct from the amber traces; the hot (red), cool (blue) and target-pair colours are the same in both themes.

**Mint glow (2.7.26).** The selected (solid) pills, the LUFS TARGET value arc and the big LUFS-I readout carry a medium mint glow drawn behind them. It is a display effect only: the text and shapes on top are drawn as before, and the glow is skipped in ECO mode and in the LITE and MINI layouts.

---

## 11A. Control Reference (saved settings)

BALANCE has 22 settings that your DAW can see, save with the project and automate. None of them touches the audio: BALANCE passes audio through bit for bit whatever these are set to. The name in the first column is the setting's ID as the host lists it. **Bold** is the default.

| ID | Control | Choices or range | Default |
|---|---|---|---|
| `display_mode` | Scope panel mode (section 8) | Goniometer, Phase Scope, Corr-Time, Waterfall, Spectrum, Chroma | **Goniometer** |
| `lufs_target` | LUFS TARGET knob (section 4) | -30 to -6 LUFS in 0.1 steps | **-14 LUFS** |
| `anim_reactive` | REACT button (section 11) | On, Off | **On** |
| `anim_idle` | IDLE button | On, Off | **On** |
| `anim_persist` | TRAIL button | On, Off | **On** |
| `anim_gridpulse` | GRID button (show graph grids) | On, Off | **On** |
| `anim_peakflash` | PK FLASH button | On, Off | **On** |
| `anim_barkanim` | BARK button | On, Off | **On** |
| `anim_transients` | TICKS button | On, Off | **On** |
| `eco_mode` | ECO button | On, Off | **Off** |
| `ui_scale` | UI Scale (section 11, settings menu) | 75%, 100%, 125%, 150%, 200% | **100%** |
| `ui_mode` | VIEW box (section 3A) | FULL, LITE, MINI | **FULL** |
| `hist_scale` | History scale buttons (section 5), dB floor of the graph | -24, -36, -60, -90 | **-60** |
| `show_peak_trace` | PEAK trace button (section 5) | On, Off | **On** |
| `show_rms_trace` | RMS trace button | On, Off | **On** |
| `show_lufs_trace` | LUFS-S trace button | On, Off | **On** |
| `spec_range` | Spectrum range buttons (section 6), floor below the +42 dB top | -20, -40, -60, -80 | **-40** |
| `chroma_cof` | LINEAR / 5THS buttons (section 7) | On = 5THS, Off = LINEAR | **Off** |
| `spec_smooth` | 1/3 smoothing button (section 6) | On, Off | **Off** |
| `spec_freeze` | FRZ button (section 6) | On, Off | **Off** |
| `spec_stereo` | Spectrum channel buttons (section 6) | L+R, L/R, M/S, L only, R only | **L+R** |
| `ref_ghost` | REF button in the spectrum header (section 6) | On, Off | **Off** |

Notes: the spectrum freeze and the window scale are never changed by a preset (section 12). `ui_mode`, `ui_scale` and `ref_ghost` change only what you see.

---

## 12. Presets and A/B Compare

### Presets

BALANCE ships with 56 factory presets (Init plus 55 named presets) covering
common workflows: streaming masters, broadcast, mixing, mastering, genre
profiles, analysis views, and low-CPU modes.

A preset sets the LUFS target and view parameters (scope mode, history scale
and traces, spectrum range, stereo mode and smoothing, chroma layout,
animation, ECO). UI scale and spectrum freeze are never changed by a preset.
In the **plugin**, pick presets from the preset bar at the top or from your
DAW's preset browser. In the **standalone**, the target combo in the header picks a delivery
target: Spotify -14, YouTube -14, Apple Music -16, Broadcast -23, CD Master -10
or Club -8 LUFS. In the plugin you can save your own presets with the **S** button.

![Standalone delivery target menu, six targets with Spotify -14 LUFS checked](images/BALANCE_targets.png)

### A/B Compare (plugin)

The A and B buttons in the preset bar store two independent parameter
snapshots. Switching to a slot you have not used yet starts as a copy of the
current settings. Switching back to the other slot restores its snapshot.

A/B slots are session-local: they live only while the plugin window is open.
They are not saved with the host project. Use them for quick before/after
checks within a session.

---

## 13. Standalone: File Player (PLAYER strip)

Click **LOAD** or drag any audio file (WAV, AIFF, FLAC, MP3, OGG) anywhere on
the window. The file is read entirely into memory; there is no disk activity
during playback.

Up to three reference files can be loaded at the same time. Each goes into
its own slot. Right-click the seek bar to switch the active slot. Switching
slots resets all holds.

| Control | What it does |
|---|---|
| Play / pause button | Starts and stops file playback. If the file reached the end, playback rewinds first. |
| Seek bar | Click or drag to jump to any position. |
| Cue markers | Right-click the seek bar to set Cue A or Cue B, jump to them, or clear them. Markers are drawn as gold (A) and blue (B) vertical lines. When LOOP is on, the A-to-B region loops. |
| LOOP button | Loops the file (or the A-B region if cues are set). |
| Eject | Unloads the current slot. |
| MATCH button | Levels the file to match the current integrated LUFS of the live input, using a K-weighted offline pass computed at load time. Click again to return to unity gain. |

**Auto-measure on load:** Loading a file resets all holds and starts playback
automatically. Drop a finished master onto BALANCE and the readouts at the
end are your certified whole-file numbers.

**Resampling:** Files at any sample rate are resampled to the device rate using
Catmull-Rom interpolation -- the same quality as the true-peak estimator.

---

## 13A. Standalone: SOURCE choices and LOOPBACK

The three SOURCE buttons in the header pick what the meters listen to. They work like radio buttons: exactly one is on.

| Button | What the meters hear |
|---|---|
| FILE | The reference file playing in the PLAYER strip (section 13). |
| INPUT | The audio input device chosen in the device chooser. |
| LOOPBACK | Whatever your default output device is playing right now (a DAW, a browser, a streaming app). Windows standalone only. |

**What LOOPBACK captures:** the mix going to the Windows default output device. Nothing needs routing.

**The BALANCE output is muted while LOOPBACK is on.** If BALANCE played the capture back to the same device it would hear itself. You keep hearing the other program as normal; only BALANCE's own output is silent.

**Standalone only.** LOOPBACK exists in the standalone app on Windows. The VST3 and CLAP plugins do not contain it, and the button does not appear on macOS. The plugin formats meter the track they sit on and pass the audio through untouched.

**Turning LOOPBACK off:** picking INPUT turns LOOPBACK off, and so does loading a file with FILE or LOAD. Clicking LOOPBACK a second time does not turn it off, because the three buttons are a radio group. Turning LOOPBACK on unloads any file in the PLAYER, because the file player and LOOPBACK never run together.

A steady -20 dBFS 1 kHz tone played through the default output reads -20.0 LUFS and -20.0 dBTP on BALANCE with LOOPBACK on, and -inf with it off.

---

## 14. Standalone: Hosted Plugin (HOSTED VST3 panel)

The HOSTED VST3 panel lets you load a single VST3 plugin into BALANCE's signal
chain and compare what the signal sounds like before and after it.

| Control | What it does |
|---|---|
| **LOAD VST3** | Opens a file browser to pick a .vst3 bundle. |
| **EDITOR** | Opens the hosted plugin's own window. |
| **UNLOAD** | Removes the plugin from the chain. |
| **LISTEN: DRY** | You hear the file playback without the plugin. BALANCE meters follow the METER tap setting. |
| **LISTEN: HOSTED** | You hear the file through the plugin. BALANCE meters follow the METER tap setting. |
| **LISTEN: CHAIN** | You hear the file through the plugin, and BALANCE meters are locked to B POST (what you hear is exactly what is measured). |
| **HOST BYP** (BYPASS VST) | The plugin keeps running but its output is swapped for the delay-matched dry signal. Useful to keep the plugin warm while checking the bypass state. All switches crossfade over about 10 ms. |
| **METER: A PRE / B POST** | Picks what the BALANCE meters read. A PRE = the signal before the plugin (latency-matched dry). B POST = the signal after the plugin. The panel shows short-term LUFS for both, the POST minus PRE difference, and the hosted plugin latency in samples. |

The signal chain when HOSTED is active: FILE > hosted plugin > BALANCE meters.
The plugin runs before the analysis, so the meters read the processed output.

In VST3 and CLAP formats this panel says "Standalone only" and the audio
passes through untouched.

---

## 15. Standalone: Offline Render (RENDER panel)

Renders the file loaded in the PLAYER offline, on a background thread, through
the hosted plugin or dry.

| Control | What it does |
|---|---|
| **THROUGH DRY / VST3** | Choose whether the offline render uses the hosted plugin or processes the file without it. |
| **NORMALIZE** | OFF: render at unity (or with MATCH gain if enabled). LUFS-I: apply a static gain so the rendered file's integrated LUFS matches the LUFS TARGET knob. |
| **TP CEILING** | Cap the true peak at -0.1, -0.5, -1.0, or -3.0 dBTP. If the normalization gain would push the true peak above the ceiling, the gain is reduced to stay under it. There is no limiter; the ceiling is enforced by reducing the gain only. |
| **TARGET** | When NORMALIZE is set to LUFS-I, the target is read from the LUFS TARGET knob. You can also pick -9, -14, -16, -23, or -24 LUFS directly from the combo. For PEAK mode (NORMALIZE: PEAK), the target is the TP CEILING. |
| Progress | A progress bar shows render progress. When done, a result line shows the output LUFS-I, true peak, and the gain applied. |

The output is written as a 24-bit WAV next to the source file, named
`<original_name>_balance.wav`. In VST3 and CLAP formats this panel says
"Standalone only".

---

## 16. Standalone: CSV Log

The **CSV LOG** button in the header records real-time meter values to a comma-separated file at 30 Hz (30 rows per second). This button appears only in the standalone build; the plugin build hides it.

**Starting a log:** Click **CSV LOG**. The standard Save File dialog opens with a suggested filename in the format `BALANCE_YYYYMMDD_HHMMSS.csv`. The default location is `Documents\MDMAchine\BALANCE`; the last-used directory is remembered between sessions.

**While logging:** The button displays the elapsed recording time as **REC mm:ss**. Click the button again at any time to stop and flush the file.

**Columns:** Each row contains ten values:

| Column | Unit | What it measures |
|---|---|---|
| time | s | Elapsed seconds since logging started |
| LUFS_M | LUFS | Momentary loudness (400 ms window) |
| LUFS_S | LUFS | Short-term loudness (3 s window) |
| LUFS_I | LUFS | Integrated loudness since last reset |
| TruePeak | dBTP | Maximum true peak since last reset |
| PeakL | dBFS | Instantaneous peak, left channel |
| PeakR | dBFS | Instantaneous peak, right channel |
| Corr | | Broadband stereo correlation (-1 to +1) |
| Mid | dB | Mid (sum) RMS level |
| Side | dB | Side (difference) RMS level |

**Session summary footer:** When you stop the log, BALANCE adds one last line to the file, after the data rows:

`# SESSION_SUMMARY duration_s=<seconds> lufs_i=<LUFS> lra_lu=<LU> max_true_peak_dbtp=<dBTP>`

The line starts with `#`, so spreadsheets and scripts that skip comment lines read the data rows exactly as before. `duration_s` is how long the log ran. `lufs_i` and `lra_lu` are the integrated loudness and loudness range measured **since the last integrated reset**, not since the log started: if you want them to cover only the logged passage, reset the integrated measurement just before you start the log. `max_true_peak_dbtp` is the highest value the TruePeak column showed during the log; it reads `-inf` if you stopped the log before the first row was sampled. If the file was moved or deleted while logging, no footer is written.

**Limits and error handling:**
- Logging automatically terminates when the file reaches the 50 MB size limit.
- If a write failure occurs (disk full, file locked, or permission denied), logging halts and an error notification appears within about 3 seconds.
- If the folder for the file cannot be created, a message names the folder and the log does not start (2.7.23).
- If the file name you choose already exists, BALANCE asks "Overwrite it?" before it starts (2.7.23). BALANCE always saves the file with a `.csv` ending, so if you type a name such as `session` or `session.txt` and `session.csv` already exists, you are asked about `session.csv`. Choose **Cancel** to keep the old file; no log is started.

To save the on-screen history graph instead of a live recording, see section 5 (right-click the graph, **Save last 30 s as CSV...**).

---

## 17. Mono Handling

BALANCE accepts a mono track (mono in, mono out) as well as stereo.

On a mono track, channel 0 feeds both analysis channels (dual-mono analysis).
All scopes, the Bark strip, and the history graph behave as if L equals R.
The audio passes through without modification.

**Loudness on a mono track:** Integrated, short-term, momentary LUFS and LRA
follow strict single-channel BS.1770: the K-weighted power is halved to weight
a single channel correctly. A -18 dBFS 1 kHz sine on a mono track reads about
-21 LUFS. Peak, RMS, true peak, and the other meters are measured as
dual-mono and are unchanged.

The standalone hosted-plugin slot is skipped on a mono device.

---

## 18. Undo / Redo

Ctrl+Z undoes and Ctrl+Shift+Z (or Ctrl+Y) redoes most parameter changes.
The undo history covers LUFS target, display mode, history and spectrum
settings, and other metered parameters. It excludes animation toggles, ECO
mode, UI scale, and spectrum freeze. The history is cleared when the
session reloads.

---

## 19. Known Limits

Features that do not exist in every build:

| Feature | Status |
|---|---|
| **LOOPBACK** | Windows standalone only (section 13A). The VST3, CLAP and AU plugins and the macOS standalone do not have it. |
| Player status session restore | The player position and loaded file are not saved across sessions. |

MINI and LITE are in this release (VIEW box, section 3A).

Additional known limits:

- The RENDER TP CEILING applies a static gain reduction only. It does not
  use a limiter, so a signal with a very high crest factor may still clip
  between the render gain and the measured true peak.
- Offline render progress and results are shown only while the BALANCE window
  is open. There is no saved render log.
- Cue points, the A/B file match state, and the recent-files list are
  session-local and are not saved with a DAW project or standalone settings.

---

## 20. Status Indicators

The centre status area shows one of these states at any time:

| Status | Meaning |
|---|---|
| NO SIGNAL | No audio is arriving (or only silence is present). |
| OK | Signal present, true peak below -0.5 dBTP, correlation positive. |
| CAUTION | Marginal stereo correlation (between about 0.1 and 0.35). Check the Bark strip. |
| OUT OF PHASE | Correlation strongly negative. The signal may collapse on mono playback. |
| CLIPPING | True peak is at or above 0 dBTP. The readout shows the peak level in dBTP. Sub cancellation is noted here if also detected. |

---

## 21. Tips

- **Delivery check in one step:** drag a finished master onto the standalone,
  let it play through, and read I, LRA, and TP when it stops.
- **Compare a reference track:** load a commercial reference with LOAD, enable
  MATCH to level-match it to your session LUFS, then toggle the DAW/REF
  chip to switch between your mix and the reference while the spectrum
  and goniometer update in real time.
- **Check mono compatibility:** switch the Corr-Time scope and watch the
  correlation over time. The sub-safety row turns red if the low end
  will fold badly.
- **Low CPU:** enable ECO in the header (halves paint rate) and turn off the
  IDLE animation. Measurement accuracy is unchanged.
- **Resize the window:** drag any edge or corner. The window snaps to the
  nearest UI scale preset (75 / 100 / 125 / 150 / 200 %). The scale is
  saved with the DAW session.
- **Resume a long session:** reopen the DAW project and the plugin's integrated
  LUFS and LRA will be right where you left them -- no need to replay the
  whole session to get the numbers back.

---

## 22. Format and Platform Notes

- VST3 and CLAP: stereo or mono main bus only. No sidechain.
- Standalone: works on any audio device available to JUCE. Click SOURCE to
  switch devices.
- BALANCE reports zero latency to the host. It does not affect your DAW's
  plugin delay compensation.
- BALANCE does not participate in the MDMAchine ChainBus (freeware identity
  rule: it reads no ChainBus data and writes none).
- Nothing to register or unlock: BALANCE simply runs.

---

## Test host results

Each row comes from a saved log or a recorded run, with the build it ran on and the date of the run.

| Format | Platform | Build | Check | Result | Date |
|---|---|---|---|---|---|
| VST3 | Windows | 2.7.16 (deployed build of 2026-10-24) | Validator, strictness 5, with GUI (Suite Manager verify) | Passed | 2026-10-24 |
| VST3 (state code) | Windows | 2.7.18 (2168f90f) | LUFS readout test: integrated value, relative gate, state reload | U1, U2, U3 pass; teeth builds fail as expected (U2 reads about -23 with the gate off) | 2026-11-07 |
| VST3 | Windows | 2.7.18 (deployed) | TestHost 1.18.14: parameter list, offline render of the 6 s test file, measured with observer-cli | 22 parameters loaded; render exit 0; output peak -4.85 dBFS, true peak -4.72 dBTP, RMS -22.80 dBFS, gated -18.75 LUFS (input gated -18.48 LUFS, 1 s silent tail added); log listed below the table | 2026-11-13 |
| Standalone | Windows | 2.7.18 (deployed) | Manual screenshots, 6 s test file played | Meters, menus and footer version 2.7.18 shown | 2026-11-12 |
| AU, VST3, Standalone | macOS | 2.7.18 (2168f90f, Mac work build) | Architecture check (lipo) | Universal: x86_64 and arm64 | 2026-11-07 |
| AU | macOS | 2.7.18 (2168f90f, Mac work build) | AU validator (auval) | AU VALIDATION SUCCEEDED; bogus-ID teeth run fails as expected | 2026-11-07 |
| VST3 | macOS | 2.7.18 (2168f90f, Mac work build) | TestHost offline render | Peak -4.85 dBFS, RMS -22.80 dBFS, exit 0 | 2026-11-07 |
| AU, VST3, CLAP, Standalone | macOS | 2.7.16 (Mac beta pack) | Architecture check (lipo) | Universal: x86_64 and arm64 in all four | 2026-11-12 |
| AU, VST3, CLAP, Standalone | macOS | 2.7.16 (Mac beta pack) | Code signature check (codesign, strict) | Signature valid in all four | 2026-11-12 |
| VST3 | Windows | 2.7.18 (deployed) | pluginval, strictness 5 | SUCCESS, 0 failed | 2026-11-13 |
| CLAP | Windows | 2.7.18 (deployed) | clap-validator | 44 run, 31 pass, 0 fail, 1 warning (state-invalid-random), 12 skipped | 2026-11-13 |
| AU, VST3, CLAP, Standalone | macOS | 2.7.18 (Mac beta pack, be23bd59) | Architecture check (lipo) | Universal: x86_64 and arm64 in all four | 2026-11-13 |
| AU, VST3, CLAP, Standalone | macOS | 2.7.18 (Mac beta pack, be23bd59) | Code signature check (codesign, strict) | Exit 0 in all four | 2026-11-13 |
| CLAP | macOS | 2.7.18 (Mac beta pack, be23bd59) | clap-validator 0.4.1 | 44 run, 32 pass, 0 fail, 1 warning, 11 skipped | 2026-11-13 |
| VST3 | Windows | 2.7.23 (7d240fadd, VST3 dll sha256 6f697340...) | Validator, strictness 5, with GUI, run on the dll taken out of the 2.7.23 beta zip | SUCCESS, no failures | 2026-12-07 |
| AU | macOS | 2.7.23 (7d240fadd) | AU validator (auval) | AU VALIDATION SUCCEEDED, component version 2.7.23. The beta pack holds the same binary (sha256 identical to the validated build) | 2026-12-07 |
| AU, VST3, CLAP, Standalone | macOS | 2.7.23 (Mac beta pack, 7d240fadd) | Architecture check (lipo), code signature check (codesign, strict), after unzipping the pack | Universal: x86_64 and arm64 in all four; signature valid in all four | 2026-12-07 |

The Windows TestHost run of 2026-11-13 is logged in Project_Files/BALANCE/docs/test_logs/ (file testhost_win_2.7.18_20261113.txt). The 2026-12-07 Windows validator run is logged there too (file pluginval_s5_2.7.23_zip_20261207.txt).

The 2.7.20 build removes source code only and changes no processing. The 2.7.21 build only adds the CSV LOG footer line (standalone, message thread), 2.7.22 adds the Amber theme (display colours) 2.7.23 adds the history CSV save and the overwrite prompt (message thread), 2.7.25 fixes a theme colour on the RENDER panel 2.7.26 adds the mint glow, 2.7.27 fixes the footer layout and brightens muted text and 2.7.28 refreshes the colours and typefaces (all display only); per the changelog none of them touches the audio path. The TestHost specification sheet at the end of this manual was measured on 2.7.20 and was not measured again for 2.7.28; it still describes the 2.7.28 sound.

On 2026-11-13 the 2.7.18 validators ran on Windows (pluginval, clap-validator) and a 2.7.18 Mac beta pack was built and checked (lipo, codesign, clap-validator); those logs are in Project_Files/BALANCE/docs/test_logs/ (file validators_2.7.18_20261113.md). The 2026-11-07 macOS rows ran on a 2.7.18 build in the Mac work folder; the 2.7.16 rows are kept for history.

---

## Support and links

- Website: https://mdmachine.audio
- Support email: support@mdmachine.audio
- Bug reports and downloads: https://github.com/MDMAchine/BALANCE

---

*End of BALANCE User Manual V2.7.28 (plugin version 2.7.28)*
