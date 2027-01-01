# Ogene Music — `0.1beta1`

- **Created by:** [@MrChidube](https://x.com/MrChidube)
- **Download Latest Beta (`0.1beta1`):** [GitHub Releases (`OgeneMusic-0.1beta1-arm64-v8a-release.apk`)](https://github.com/cshelling/ogene-music/releases/tag/0.1beta1)
- **Bug Reports & Device Feedback:** [GitHub Issues](https://github.com/cshelling/ogene-music/issues)
- **Support Development:** [Buy Me a Coffee](https://buymeacoffee.com/cshelling)

**Ogene Music** (`com.ogenemusic.player`) is an offline, ad-free 64-bit Hi-Res local audio player engineered for **Sony Walkman `NW-WM1AM3` (`YY1304B`)**, Android 10–16 Hi-Res DAPs, and Android smartphones paired with external USB-C DACs.

Built for unrooted stock Android firmware (`~8.6 MB` native `arm64-v8a` APK), Ogene Music pairs the 64-bit double-precision **Ogene Engine `0.1beta1`** Zero-Crossover Direct-Path mastering core with a 3-tier stock Bit-Perfect hardware output waterfall—delivering tactile sub-bass authority, forward out-of-head vocals, and fluid 60 fps one-handed navigation with **zero ads, zero accounts, zero cloud telemetry, and zero root requirements**.

---

## Hardware Showcase

| Home & Listening Deck | Library & Smart Crates | Now Playing & `Hold-to-Compare` |
| :---: | :---: | :---: |
| ![Home — Walkman Console, Resume Card & Pinned Albums](docs/screenshots/01_home_listening_deck.png) | ![Library — Pinned Playlists & Smart Crates](docs/screenshots/02_library_smart_crates.png) | ![Now Playing — 12 ms Hold-to-Compare Signal Pill](docs/screenshots/03_now_playing_hold_compare.png) |
| **Walkman Signal Console**, **Resume Card** & **Pinned Albums** | **Pinned Playlists**, **Smart Crates** & **24-Bit Vault** | **`12 ms`** raised-cosine **`Hold-to-Compare`** bypass pill |

| `Ogene Sound Lab` & 15 Voicings | `24-Band Orfanidis PEQ` & `AutoEQ` | Live Hardware Signal Chain |
| :---: | :---: | :---: |
| ![Ogene Sound Lab — 15 Mastering Voicings](docs/screenshots/04_ogene_sound_lab_voicings.png) | ![24-Band Orfanidis PEQ with AutoEQ & Squig.link](docs/screenshots/05_orfanidis_peq_autoeq.png) | ![Signal Path & Audio HAL](docs/screenshots/06_synced_lyrics_and_output.png) |
| **`Ogene Engine 0.1beta1`** & **15 Mastering Voicings** | **`24-Band Orfanidis PEQ`**, **`AutoEQ`** & **`Squig.link`** | End-to-end **Audio HAL** & **`-0.15 dBTP`** signal chain |

---

## Download & APK Verification (`0.1beta1` Beta)

- **Official Release Page:** <https://github.com/cshelling/ogene-music/releases/tag/0.1beta1>
- **Package ID:** `com.ogenemusic.player` (`0.1beta1`)
- **System Requirements:**
  - **Architecture:** 64-bit ARM (`arm64-v8a`)
  - **OS:** Stock unprivileged **Android 10 – Android 16 (`API 29–36`)**
  - **USB Bit-Perfect Note:** Android 14+ (`API 34+`) is required for OS-level Tier-1 exclusive USB-C Bit-Perfect output; Tier-2 DAP Direct Hardware Offload and Tier-3 64-bit Hi-Res PCM run across Android 10–16.

### Authenticity & Checksum Verification

Every official Ogene Music release APK is signed with the creator's release certificate:

- **Official APK Signing Certificate SHA-256:**
  ```text
  fb2ca0c481f8db2f8bac79f6e85a6a6682ea5496d41f5d6f6a2c4297712f9918
  ```
- **`OgeneMusic-0.1beta1-arm64-v8a-release.apk` File SHA-256:**
  ```text
  11554ab4cbc337f4b89b4c3888147a16d9c7e42a60bf4b8a7b57c22ae7d51edc
  ```

Verify your downloaded APK before installing (macOS / Linux):

```bash
# Verify against the published .sha256 file (Linux)
sha256sum -c OgeneMusic-0.1beta1-arm64-v8a-release.apk.sha256

# Or compute the SHA-256 digest directly (macOS / Linux)
shasum -a 256 OgeneMusic-0.1beta1-arm64-v8a-release.apk
```

---

## Key Features

### 1. `Ogene Engine 0.1beta1` — 64-Bit Zero-Crossover Direct-Path DSP

Conventional consumer "sound enhancers" split music through multi-band crossover networks and compressors that smear vocal attacks and percussion timing. **Ogene Engine `0.1beta1`** keeps midrange and treble on a single 64-bit double-precision **Zero-Crossover Direct-Path**:

- **Pure Bit-Perfect + 15 Mastering Voicings + Custom Studio:**
  - **Pure Bit-Perfect:** Untouched `0`-float integer pass-through.
  - **15 Mastering Voicings** across 7 Sound Lab families, midrange loudness-matched (`300 Hz – 3.5 kHz` within `±0.6 dB`) so toggling bypass reveals true tonal, spatial, and dynamic contrast rather than a simple volume jump.
  - **Custom Studio:** Full manual control over all studio rack stages and your 24-band PEQ profile.
- **Clickless `12 ms` `Hold-to-Compare` A/B Pill:** Press and hold the active voicing pill on Now Playing at any moment to crossfade in `12 ms` (raised-cosine ramp, zero audio stream reopens) into `Pure Bit-Perfect` dry reference, and release to return immediately to your active voicing.
- **Frontal Out-of-Head 3D Stage Externalization:** Combines a Blauert frontal HRTF contour (`2.7–3.4 kHz` forward presence, `8.0–8.6 kHz` pinna concha depth cue, `11.5–16 kHz` externalization air) with band-limited stereo-dipole crosstalk cancellation, decorrelated cross-lateral early reflections inside the `11–31 ms` Haas precedence window, `< 120 Hz` center-anchored sub-bass punch, and `30°` Linkwitz-Meier loudspeaker crossfeed—projecting the stage **in front of and outside the head** instead of behind the neck.
- **R2R Ladder, Vacuum Tube & Transformer Iron Harmonics:** Independent even-order (`H2` triode / discrete ladder) and envelope-normalized odd-order (`H3` push-pull / nickel-iron) analog harmonic stages extending down to `45 Hz` without hollowing out midrange body on `0 dBFS` masters, plus an authentic `8.8 kHz` NOS upper-treble relaxation contour.
- **`24-Band Orfanidis PEQ`, `Squig.link` & `AutoEQ (JM-1)`:** Nyquist-matched 64-bit trapezoidal SVF parametric EQ across 24 bands (`Peaking`, `Low/High Shelf`, `Low/High Pass`, `Band-Pass`, `Notch`, `All-Pass`) with independent Left/Right dual-mono Auto-Preamp headroom evaluation, built-in `Squig.link` (`IEC 711` & `B&K 5128`) measurement browser, EqualizerAPO `Filters.txt` import, and 1-tap `JM-1` target fitting.
- **5 Live `±5` Quick Macros & `-0.15 dBTP` True-Peak Guard:** Sculpt any active voicing live with **Sub-Slam**, **Transient Punch** (`92 Hz` LF kick punch + `2.2 kHz` HF snap), **Harmonic Body**, **Stage Width**, and **`3.15 kHz` Orfanidis De-Glare**, plus Spectral Tilt, Channel Balance, ITU-R BS.1770-4 ReplayGain (`-16 LUFS`), and an instant-attack, `8 ms` fast-release **`-0.15 dBTP` True-Peak Guard**.

### All 15 Mastering Voicings (`0.1beta1`)

| Sound Lab Family | Voicing | Sonic Signature |
| :--- | :--- | :--- |
| **Signature & Reference** | **Ogene Signature** | Flagship all-rounder: tactile `< 60 Hz` sub authority, clean `200 Hz` anti-mud pocket, rich vocal chest, forward out-of-head vocal focus, and silky top-octave air. |
| **Signature & Reference** | **Nearfield Mastering Monitors** | Realistic `±30°` studio-monitor phantom center projected in front of the listener via calibrated Linkwitz-Meier loudspeaker crossfeed and `13 ms` studio room cues. |
| **Bass & Slam** | **Seismic Sub-Slam** | Deep `< 58 Hz` subterranean excursion paired with a surgical lower-mid mud cut so vocals stay crystal clear while sub drops hit physically. |
| **Bass & Slam** | **Dynamic Kick & Macro-Punch** | Fast `65–120 Hz` kick-drum impact, low-end magnetic grip, and crisp snare snap tuned for rock, funk, Afrobeats, hip-hop, and electronic percussion. |
| **Vocal & Intimacy** | **Velvet Lead Vocal** | Steps the lead singer forward in the room with lush chest fundamentals, intimate upper-mid presence, smooth sibilance control, and liquid Class-A warmth. |
| **Vocal & Intimacy** | **Unplugged & Breath Intimacy** | Front-row acoustic and jazz presentation revealing breath decay, upright-bass wood resonance, and string pluck detail in an intimate small-club space. |
| **Frontal 3D Stage** | **Frontal Holographic 3D** | Out-of-head forward 3D sphere combining Blauert frontal HRTF projection, `14.5–23 ms` Haas reflections, expansive lateral/depth layering, and mono-anchored sub. |
| **Frontal 3D Stage** | **Grand Concert Hall** | Expansive orchestral scale with wide architectural hall width, `19.5–31.5 ms` wood-hall reflections, and soaring high-ceiling air without hollowing center soloists. |
| **Detail & Speed** | **Titanium Micro-Detail** | Fast transient edge, black inter-instrument silence, and high micro-contrast across `4–16 kHz` without `3.15 kHz` glare. |
| **Detail & Speed** | **Electrostatic Air & Speed** | Weightless `10–18 kHz` ribbon/EST-inspired top-octave shimmer, agile taut bass, and pinpoint lateral imaging. |
| **R2R, Tube & Iron** | **NOS R2R Discrete Ladder** | Dense midrange note weight, natural non-oversampling upper-treble relaxation (`zero` digital glare), and rich discrete ladder texture. |
| **R2R, Tube & Iron** | **Vintage Multibit R2R** | Classic multibit DAC muscularity with authoritative mid-bass punch, saturated lower-mid density, and tactile physical presence. |
| **R2R, Tube & Iron** | **300B SET Triode** | Lush second-harmonic (`H2`-dominant) direct-heated triode glow across `55 Hz – 3.8 kHz`, blooming vocal fundamentals, and fatigue-free treble. |
| **R2R, Tube & Iron** | **Class-A Tube & Transformer Iron** | Balanced `H2 + H3` tube richness paired with nickel-iron low-frequency grip, saturation density, and wide dynamic swing. |
| **Low-Volume Contour** | **Midnight ISO-226 Contour** | Equal-loudness compensation tuned for quiet late-night listening (`10–25 / 120` Walkman steps), restoring sub-bass weight and top-end sparkle without midrange shout. |

---

### 2. Hardware Output & Audio Format Support

- **3-Tier Stock Unprivileged Output Waterfall:**
  1. **Tier 1 — Android 14+ USB-C Bit-Perfect:** Exclusive hardware sample-rate and bit-depth negotiation (`MIXER_BEHAVIOR_BIT_PERFECT`) plus stereo **DSD DoP v1.1** (`176.4k` / `352.8k`) on supported external USB-C DACs.
  2. **Tier 2 — Dedicated DAP Direct Hardware Offload:** Native `44.1 – 384 kHz` (`16` / `24` / `32-bit`) direct hardware offload on Sony Walkman and Android Hi-Res DAPs.
  3. **Tier 3 — 64-Bit Hi-Res PCM:** High-precision 64-tap Kaiser-Sinc floating-point output for shared Android sinks and Bluetooth (`LDAC` / `aptX` / `AAC`).
- **Local Formats, Playlists & Synced Lyrics:**
  - `DSD64` / `DSD128` (`.dsf`, `.dff` via DoP v1.1 & high-precision PCM decoding)
  - `FLAC`, `WAV` (including `.w64`), `ALAC`, `WavPack` (`.wv`), `APE`, `AIFF`, `Opus`, `Ogg Vorbis`, `AAC` / `M4A`, `MP3`
  - ITU-R BS.775 stereo downmix for `5.1` / `7.1` multichannel files
  - Sample-accurate single-file `.cue` virtual album splitting, `.m3u8` / `.m3u` playlists, and hardware audio-clock synced `.lrc` / `.ttml` lyrics with per-track `±50 ms` timing offset
- **`<= 64 MB` User-Space RAM Staging:** Stages active tracks into RAM so removable microSDXC cards can idle during playback.

---

### 3. Sony Walkman `NW-WM1AM3` & Handheld UX

- **Sony Walkman `NW-WM1AM3` (`YY1304B`) Synergy:**
  - **Passive Per-Port Auto-Profile Memory:** Automatically saves and restores each output route's voicing, 24-band PEQ profile, preamp trim, and Quick Macros across **`4.4mm Balanced`**, **`3.5mm SE`**, **`USB-C DAC`**, and **`Bluetooth`**.
  - **Instant Wired Unplug Guard:** Pulling a wired plug pauses playback immediately before audio routing can fall back.
  - **Sony Direct Source Tip:** On Walkman DAPs, set Sony's Sound Adjustment app to **Direct Source ON** when using Ogene Engine voicings or PEQ so two equalizers are not stacked in series.
- **One-Handed Portrait Layout & Library Control:**
  - **Listening Deck & `Pinned Albums (6 / 6)`:** Pin up to 6 favorite records to Home in a thumb-friendly 3×2 deck alongside the millisecond-accurate **Resume** card and **Reference Test Bench** (with a 1-tap Dry vs Ogene Engine toggle).
  - **`Pinned Playlists` & Touch-Hold Drag Reorder:** Pin favorite playlists to the top of Library and reorder songs effortlessly via touch-hold drag-and-drop.
  - **Multi-Path Selectable Library:** Pick exact music folders across Internal Storage and removable microSDXC (no unwanted ringtone, alarm, or voice-note sweeps), with isolated per-folder `Scan` / `Rescan` / `Remove`, Cold-Boot microSD Mount Guard, and independent controls for Album Artwork vs `.lrc` lyrics caching.

---

## Feedback, Compatibility Reports & Support

Testing `0.1beta1` on a Walkman, DAP, phone, or USB-C DAC dongle? Bug reports, DAC compatibility notes, and feature suggestions are welcome:

- **Open an Issue:** [GitHub Issues — Bug Report / Feature Request](https://github.com/cshelling/ogene-music/issues/new/choose)
- **Creator on X:** [@MrChidube](https://x.com/MrChidube)
- **Support Future Updates:** [Buy Me a Coffee](https://buymeacoffee.com/cshelling)

---

## License & Notices

Copyright © 2026–2027 [@MrChidube](https://x.com/MrChidube). All rights reserved. Official release binaries are provided for personal download and installation under the terms in [LICENSE](LICENSE). Third-party open-source component notices are documented in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and inside the app under **Studio -> Credits & Copyrights**.
