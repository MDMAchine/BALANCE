# Changelog

## 2.7.28 - 2026-12-16

- Look refresh, display only: the accent colour is now mint #5EF2C8, the RMS trace is cyan (#7DD3FC), the PEAK trace is amber (#FBBF24) and the LUFS-S trace takes the accent colour. Labels and section titles use the Inter typeface and numeric readouts use JetBrains Mono, both built into the plugin (SIL Open Font License, texts in the download). The Amber theme colours are unchanged. No sound change; the audio path is untouched and still passes audio through bit for bit.

## 2.7.27

- Footer fix: the bottom status line of the full-size window no longer cuts off at the right edge (MINI and LITE have no footer). The tips area and the ABOUT and SNAP buttons now sit side by side without overlapping, the tips text is not chopped at a fixed length, and the right-hand readout shows the sample rate with its unit (for example 44.1 kHz / 24 smp). Muted grey text on the Phosphor and Amber themes is a little brighter so small labels are easier to read. Display only, no sound change; the audio path is untouched and still passes audio through bit for bit.

## 2.7.26

- Medium mint glow on three things only: the selected (solid) pills, the LUFS TARGET value arc, and a soft halo behind the big LUFS-I readout (section 11). Text, the LUFS TARGET label, the mint boxes and the BALANCE wordmark are drawn exactly as before. The glow is skipped in ECO mode and in the LITE and MINI layouts. Display only: the plugin audio path is unchanged and still passes audio through bit for bit.

## 2.7.25

- The RENDER panel TARGET choice now follows the Phosphor / Amber theme the moment you switch it, instead of keeping the old colours until the window was reopened. Display only, no sound change.

## 2.7.24

- Windows standalone: new **LOOPBACK** SOURCE choice next to FILE and INPUT. It meters whatever the default output device is playing (section 13A). The VST3 and CLAP plugins do not contain it. The plugin audio path is unchanged and still passes audio through bit for bit.

## 2.7.23

- HISTORY: right-click the graph and choose **Save last 30 s as CSV...** to write what the graph shows to a file (section 5). CSV LOG and the history save now ask before overwriting an existing file, including when BALANCE adds the .csv ending to the name you typed, and CSV LOG now tells you when it cannot create the folder (section 16). No sound change.

## 2.7.22

- New Amber display theme: settings menu > **Theme** > Phosphor / Amber (section 11). The choice is saved on your computer and applies to every open BALANCE window. Display only, no sound change.

## 2.7.21

- CSV LOG (standalone) now ends each log file with a one-line session summary: duration, integrated LUFS, LRA and the highest true peak. No sound change.

## 2.7.20

- The Windows and Mac beta builds drop an unused code stub. No sound change and no layout change.

## 2.7.19 - 2026-11-20

First public release.

- The About link opens the BALANCE GitHub page. No sound change.

## 2.7.18 - 2026-11-19

- The integrated LUFS reading, LRA and accumulated measurement data are saved with the DAW session (VST3 and CLAP) and continue from where they left off when the project reloads. No sound change.
- The manual footer shows the correct version.

## 2.7.17

- Footer brand label corrected to "MDMAchine". Display only, no audio change.
