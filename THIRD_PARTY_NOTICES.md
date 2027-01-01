# Third-Party Open-Source Notices — Ogene Music `0.1beta1`

**Copyright © 2026–2027 [@MrChidube](https://x.com/MrChidube). All rights reserved.**

- **Created by:** [@MrChidube](https://x.com/MrChidube)
- **Support Development:** [Buy Me a Coffee](https://buymeacoffee.com/cshelling)

This document lists the permissively licensed open-source audio libraries, font software, Android/Kotlin runtime libraries, and public measurement conventions bundled in **Ogene Music `0.1beta1`** (`com.ogenemusic.player`), matching the offline **Studio -> Credits & Copyrights** screen inside the application.

---

## 1. Original Work & Independent Compatibility Notice

**Ogene Music**, the **Ogene Engine `0.1beta1`** 64-bit DSP architecture and voicing curves, the Walkman per-port profile system, and the custom interface design are original works by **@MrChidube** (governed by [LICENSE](LICENSE)).

**Ogene Music** is an independent software product and is not affiliated with, endorsed by, or sponsored by Sony Group Corporation (`Sony®`, `Walkman®`, `NW-WM1AM3`). All third-party product names and trademarks remain the property of their respective owners.

---

## 2. Native Audio Decoder Libraries

- **Xiph.Org Foundation Audio Libraries (`libFLAC 1.4.3`, `libogg 1.3.5`, `libvorbis 1.3.7`, `libopus 1.5.2`, `opusfile 0.12`)**
  - Copyright © 2000–2009 Josh Coalson; Copyright © 1994–2024 Xiph.Org Foundation and Contributors.
  - Licensed under the **BSD 3-Clause License**.
- **WavPack `5.7.0` Hybrid Lossless / DSD Audio Compression Library (`libwavpack`)**
  - Copyright © 1998–2024 David Bryant / Conifer Software.
  - Licensed under the **BSD 3-Clause License**.
- **Apple Lossless Audio Codec (`ALAC`)**
  - Copyright © 2011 Apple Inc. All rights reserved.
  - Licensed under the **Apache License, Version 2.0**.
- **`dr_wav` & `dr_mp3` Single-Header Audio Decoders (`mackron/dr_libs`)**
  - Written by David Reid.
  - Placed in the Public Domain / licensed under **MIT-0**.

---

## 3. Open Headphone Measurement Ecosystem (`AutoEq`, `Squig.link` & `JM-1`)

- **AutoEq Open Parametric Conventions & Bundled Reference Targets**
  - Copyright © Jaakko Pasanen & AutoEq Contributors (**MIT** / **CC0**).
- **Squig.link Public Measurement Compatibility**
  - Compatible with public `Squig.link` measurement databases across `IEC 711` and `B&K 5128` test fixtures.
- **JM-1 (`PopAvg-DF`) Diffuse-Field Target Methodology**
  - Population-average `B&K 5128` diffuse-field baseline with user-adjustable spectral tilt, sub-bass shelf, and ear-gain trim.

---

## 4. DSP & Psychoacoustic Literature References

- **Sophocles J. Orfanidis (1997) & Andrew Simper / Cytomic (2013):** 64-bit trapezoidal linear State-Variable Filter parametric EQ with Orfanidis Nyquist-matched bandwidth pre-warping and independent dual-mono L/R Auto-Preamp headroom evaluation.
- **O. Kirkeby & P. A. Nelson (1998), J. Blauert, S. Linkwitz & J. Meier:** Minimum-Speaker-Offset Stereo-Dipole crosstalk cancellation, Blauert directional HRTF band shaping, Haas precedence early reflections, and `30°` Linkwitz-Meier loudspeaker monitor crossfeed.
- **Robert Bristow-Johnson (RBJ Audio EQ Cookbook):** 64-bit Direct-Form II Transposed Mid/Side biquad shelving and peaking stages.
- **ITU-R BS.1770-4, ITU-R BS.775 & TPDF Quantization Theory:** K-weighted integrated loudness normalization (`-16 LUFS` ReplayGain), ITU-R BS.775 multichannel stereo downmixing, `-0.15 dBTP` true-peak limiting, and 16-bit triangular-PDF dithering.

---

## 5. Typography (`SIL Open Font License 1.1`)

- **Plus Jakarta Sans** — Copyright © 2020 Tokotype (Gumpita Rahayu), with Reserved Font Name `"Plus Jakarta Sans"`. Licensed under the **SIL Open Font License, Version 1.1** (`OFL-1.1`).
- **JetBrains Mono** — Copyright © 2020 JetBrains s.r.o., with Reserved Font Name `"JetBrains Mono"`. Licensed under the **SIL Open Font License, Version 1.1** (`OFL-1.1`).

---

## 6. Android & Kotlin Open-Source Libraries (`Apache-2.0`)

- **AndroidX Jetpack, Compose Material 3 & Media3 Session** — Copyright © Google LLC / The Android Open Source Project (**Apache License, Version 2.0**).
- **Kotlin Standard Library, Coroutines & Serialization** — Copyright © JetBrains s.r.o. and Kotlin Contributors (**Apache License, Version 2.0**).
- **Coil Image Loader** — Copyright © Coil Contributors (**Apache License, Version 2.0**).

Full license texts for the BSD 3-Clause License, Apache License Version 2.0, MIT / MIT-0 License, and SIL Open Font License 1.1 are included offline inside the Ogene Music application under **Studio -> Credits & Copyrights**.
