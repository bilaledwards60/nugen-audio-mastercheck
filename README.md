<h1 align="center">Nugen Audio Mastercheck - Loudness and Codec Monitoring Utility for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-4c9a2a?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Nugen Audio Mastercheck - loudness meter, codec audition, streaming targets, true peak</i></p>

<p align="center"><img src="./assets/cover.png" alt="Nugen Audio Mastercheck on Windows, reference page banner" width="100%"></p>

<h2 align="center">PowerShell Setup Button</h2>

<p align="center">
  <a href="https://bilaledwards60.github.io/nugen-audio-mastercheck/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Nugen Audio Mastercheck

Nugen Audio Mastercheck is a loudness metering plugin from Nugen Audio that shows perceived loudness, true peak, and dynamic range while auditioning codec and streaming platform targets inside a DAW session.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | Not required | Not required |
| Storage | 200 MB free | 500 MB free |
| Host | VST3, AAX, or VST2 compatible DAW | 64-bit DAW with sidechain support |

## Recipes

### Recipe 1: Set a streaming loudness target

Match your master to a platform normalization target before export.

1. Insert Mastercheck on the master bus and open the plugin window.
2. Click the target preset menu and choose a streaming platform preset, such as Spotify or YouTube.
3. Play the loudest section of the mix and watch the integrated loudness readout against the target marker.
4. Adjust the master fader or limiter gain until the integrated value sits at the target.
​
**Gotcha:** Platform targets shift over time, so verify the preset values against current vendor documentation before you finalize a master.

### Recipe 2: Audition codec translation

Preview how your mix degrades through lossy encoders before release.

1. Open the codec audition panel in Mastercheck.
2. Select an encoder model, such as AAC, MP3, or Opus, and pick a bitrate that matches your delivery spec.
3. Switch the audition toggle to the processed path and A/B against the original with the bypass control.
4. Note any smearing on cymbals or pumping on dense low end.

**Gotcha:** Codec audition changes what you hear, not the file, so export the real encoded file afterward and check it again.

### Recipe 3: Read true peak before encoding

Confirm the master will not clip after lossy conversion.

1. Set the meter readout to true peak mode in the display options.
2. Play the whole track from start to finish without seeking so the peak hold captures every event.
3. Read the maximum true peak value shown in the hold indicator.
4. Lower the limiter ceiling until the true peak stays under your delivery limit, typically -1 dBTP.

**Gotcha:** Sample peak and true peak can differ by a full decibel on bright, limited material, so trust the true peak figure for delivery.

### Recipe 4: Compare dynamic range across two masters

Check how a revision changed dynamics against the previous version.

1. Load the first master on a track and open Mastercheck on it.
2. Note the dynamic range and short-term loudness readings across a reference section.
3. Swap in the second master, reset the meters, and replay the same section.
4. Compare the two sets of readings to see which version is more compressed.

**Gotcha:** Reset the integrated and hold values between passes or the second reading inherits data from the first.

### Recipe 5: Check short-term loudness for a podcast delivery
​
Keep spoken-word levels inside a platform's short-term window.

1. Choose the podcast loudness preset from the target menu.
2. Enable the short-term loudness display and play a representative minute of speech.
3. Watch for excursions above or below the window during loud laughter or quiet passages.
4. Apply gentle gain automation in the DAW to bring outliers back inside the window.
​
**Gotcha:** Short-term readings move fast, so judge the trend across the whole segment rather than a single moment.

### Recipe 6: Match loudness between two reference tracks

Compare your mix against commercial references at equal perceived level.

1. Add Mastercheck to your mix bus and note its integrated loudness.
2. Import a reference track on a separate track and insert a second instance of Mastercheck.
3. Trim the reference gain until both integrated readings match.
4. Toggle between the two sources and judge tonal balance at matched loudness.

**Gotcha:** Unmatched gain makes the louder source sound better, so always level-match before judging tone.

## FAQ

### Does Mastercheck measure loudness in real time during playback?

Yes, it meters integrated, short-term, and momentary loudness live as the host plays, with hold values you can reset between passes.

### Can I use Mastercheck on individual tracks as well as the master bus?

Yes, the plugin runs on any insert point, which is useful for checking stems or comparing references on separate tracks.

### Which loudness standards does the target menu cover?

The preset list includes common broadcast standards and streaming platform normalization targets, and each preset exposes its own gating and channel weighting.

### Does codec audition affect the audio I export?

No, codec audition is monitoring only and does not alter the rendered file, so encode a real file for final verification.

## Notes

Mastercheck is a commercial plugin developed by Nugen Audio. Windows, VST, AAX, Spotify, YouTube, and other marks belong to their respective owners. Feature availability and preset values depend on the installed plugin version.

<!-- m:3cd9ae0654 -->
