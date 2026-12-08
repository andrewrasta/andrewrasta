# M-Vave SMK-37 Custom Firmware Ports

Open-source **M-Vave FM-1** custom firmwares ported to the **M-Vave SMK-37 Pro, SMK-37 Elite & MKE-P37** with full flash-guard protection (`trimdat`, BTIF, stock USR, `key_mac`), velocity keybed, 16 RGB pads, faders, encoders, and pitch/mod wheels.

### Live Web Tools
- **🎹 [SMK-37 Firmware Hub](https://andrewrasta.github.io/smk37/)** — One-click WebMIDI installer for all **42 live firmwares**, SMK-37 Radar feed, Tools directory & FAQ
- **🛡 [In-Browser Hardware Checker](https://andrewrasta.github.io/smk37/#checker)** — Verify `.fwsc` CRCs, SMK-37 vs FM-1 calibration safety, live WASM CPU boot & `.elf` 4-byte SRAM alignment before flashing
- **▶ [SMK-37 Browser Simulator](https://andrewrasta.github.io/fm1-emu/smk37/)** — Try all 42 ports live in your browser with WebAssembly audio & controls

---

### Ported Firmwares (42 Live)

| Firmware | Version | Category | Upstream Author | Port Repo & Release |
|---|---|---|---|---|
| **JIANT FM (Full Flash)** *(HW Tested)* | `v0.9.18` | groovebox | [@juanjiant-bit](https://github.com/juanjiant-bit/JIANT) | [Repo](https://github.com/andrewrasta/JIANT) · [Release](https://github.com/andrewrasta/JIANT/releases/tag/v0.9.18-smk37.1) |
| **JIANT FM BIO (RAM-Only)** *(HW Tested)* | `V10.8.96` | groovebox | [@juanjiant-bit](https://github.com/juanjiant-bit/JIANT) | [Repo](https://github.com/andrewrasta/JIANT/tree/smk37-v10) · [Release](https://github.com/andrewrasta/JIANT/releases/tag/V10.8.96-smk37.1) |
| **Clipper** | `1.3.1` | groovebox | [@isod89](https://github.com/isod89/clipper-fm1) | [Repo](https://github.com/andrewrasta/clipper-fm1) · [Release](https://github.com/andrewrasta/clipper-fm1/releases/tag/v1.3.1-smk37.1) |
| **LOOM-8** | `0.25` | groovebox | [@charlesvestal](https://github.com/charlesvestal/fm1-loom) | [Repo](https://github.com/andrewrasta/fm1-loom) · [Release](https://github.com/andrewrasta/fm1-loom/releases/tag/v0.25-smk37.1) |
| **GR!MM** *(HW Tested)* | `3.0` | synth | [@GRiMMBIENT](https://github.com/GRiMMBIENT/grimm) | [Repo](https://github.com/andrewrasta/grimm) · [Release](https://github.com/andrewrasta/grimm/releases/tag/v3.0-smk37.1) |
| **Hortator** | `1.0.1` | drums | [@DeadActive](https://github.com/DeadActive/hortator) | [Repo](https://github.com/andrewrasta/hortator) · [Release](https://github.com/andrewrasta/hortator/releases/tag/drum-v1.0.1-smk37.1) |
| **sloopDX** | `4.0.2` | groovebox | [@zvenson](https://github.com/zvenson/dxsloop) | [Repo](https://github.com/andrewrasta/dxsloop) · [Release](https://github.com/andrewrasta/dxsloop/releases/tag/v4.0.2-smk37.1) |
| **HYP-1** | `1.5` | synth | [@RustyPawz](https://github.com/RustyPawz/fm1-HYP1) | [Repo](https://github.com/andrewrasta/fm1-HYP1) · [Release](https://github.com/andrewrasta/fm1-HYP1/releases/tag/v1.5-smk37.1) |
| **FM-106** | `1.02` | synth | [@patttf](https://github.com/patttf/fm-106) | [Repo](https://github.com/andrewrasta/fm-106) · [Release](https://github.com/andrewrasta/fm-106/releases/tag/v1.02-smk37.1) |
| **Golana** | `1.3` | synth | [@Gadlele](https://github.com/Gadlele/Golana) | [Repo](https://github.com/andrewrasta/Golana) · [Release](https://github.com/andrewrasta/Golana/releases/tag/v1.3-smk37.1) |
| **FiMba-1** | `0.6` | synth | [@jadamsowers](https://github.com/jadamsowers/fm1-fimba) | [Repo](https://github.com/andrewrasta/fm1-fimba) · [Release](https://github.com/andrewrasta/fm1-fimba/releases/tag/v0.6-smk37.1) |
| **CS-1** | `0.3.4` | synth | [@twochannels](https://github.com/twochannels/CS-1) | [Repo](https://github.com/andrewrasta/CS-1) · [Release](https://github.com/andrewrasta/CS-1/releases/tag/v0.3.4-smk37.1) |
| **Jangada** | `1.0.1` | groovebox | [@zednaked](https://github.com/zednaked/jangada) | [Repo](https://github.com/andrewrasta/jangada) · [Release](https://github.com/andrewrasta/jangada/releases/tag/v1.0.1-smk37.1) |
| **TRIBE** | `0.3-beta` | drums | [@apiel](https://github.com/apiel/fm1-tribe) | [Repo](https://github.com/andrewrasta/fm1-tribe) · [Release](https://github.com/andrewrasta/fm1-tribe/releases/tag/v0.3-smk37.1) |
| **X0X-RMX** | `1.1.0` | drums | [@Mr-Roboto](https://github.com/Mr-Roboto/fm1-x0x-rmx) | [Repo](https://github.com/andrewrasta/fm1-x0x-rmx) · [Release](https://github.com/andrewrasta/fm1-x0x-rmx/releases/tag/v1.1.0-smk37.1) |
| **LCD-4** | `1.0.0` | looper | [@devrvega](https://github.com/devrvega/LCD-4) | [Repo](https://github.com/andrewrasta/LCD-4) · [Release](https://github.com/andrewrasta/LCD-4/releases/tag/v1.0.0-smk37.1) |
| **PIGEON** | `0.5.0` | groovebox | [@TheShrimpBlimp](https://github.com/TheShrimpBlimp/pigeon) | [Repo](https://github.com/andrewrasta/pigeon) · [Release](https://github.com/andrewrasta/pigeon/releases/tag/v0.5.0-smk37.1) |
| **OPN-1** | `2.0.0` | chiptune | [@putchdev](https://github.com/putchdev/opn-1) | [Repo](https://github.com/andrewrasta/opn-1) · [Release](https://github.com/andrewrasta/opn-1/releases/tag/v2.0.0-smk37.1) |
| **SID-1** | `1.0.0` | chiptune | [@putchdev](https://github.com/putchdev/sid-1) | [Repo](https://github.com/andrewrasta/sid-1) · [Release](https://github.com/andrewrasta/sid-1/releases/tag/v1.0.0-smk37.1) |
| **MIN-1** | `0.2.2` | synth | [@Reytian](https://github.com/Reytian/fm1-min1) | [Repo](https://github.com/andrewrasta/fm1-min1) · [Release](https://github.com/andrewrasta/fm1-min1/releases/tag/v0.2.2-smk37.1) |
| **BOP-1** | `1.0.0` | synth | [@devrvega](https://github.com/devrvega/BOP-1) | [Repo](https://github.com/andrewrasta/BOP-1) · [Release](https://github.com/andrewrasta/BOP-1/releases/tag/v1.0.0-smk37.1) |
| **NOIZ DEMONS** | `1.0` | groovebox | [@SPIKE-the-Percussionist](https://github.com/SPIKE-the-Percussionist/noiz_demons) | [Repo](https://github.com/andrewrasta/noiz_demons) · [Release](https://github.com/andrewrasta/noiz_demons/releases/tag/v1.0-smk37.1) |
| **analogBEAST** *(HW Tested)* | `2.0.0-rc2` | synth | [@dzwerg](https://github.com/dzwerg/analogBEAST) | [Repo](https://github.com/andrewrasta/analogBEAST) · [Release](https://github.com/andrewrasta/analogBEAST/releases/tag/v2.0.0-rc2-smk37.1) |
| **Gnomad** | `1.0.0-r12` | groovebox | [@kpalaniuk](https://github.com/kpalaniuk/gnomad-firmware) | [Repo](https://github.com/andrewrasta/gnomad-firmware) · [Release](https://github.com/andrewrasta/gnomad-firmware/releases/tag/v1.0.0-r12-smk37.1) |
| **FM1-CHORD** *(HW Tested)* | `1.0` | synth | [@math0ne](https://github.com/math0ne/fm1-chord) | [Repo](https://github.com/andrewrasta/fm1-chord) · [Release](https://github.com/andrewrasta/fm1-chord/releases/tag/v1.0-smk37.1) |
| **SPAMPY** *(HW Tested)* | `1.2-r080` | groovebox | [@Spampy-Droid](https://github.com/Spampy-Droid/SPAMPY-0.0-r949) | [Repo](https://github.com/andrewrasta/SPAMPY-0.0-r949) · [Release](https://github.com/andrewrasta/SPAMPY-0.0-r949/releases/tag/v1.2-r080-smk37.1) |
| **handy-1 (h1)** | `0.4.0` | synth | [@jakehandy](https://github.com/jakehandy/h1) | [Repo](https://github.com/andrewrasta/h1) · [Release](https://github.com/andrewrasta/h1/releases/tag/v0.4.0-smk37.1) |
| **Erik37** *(HW Tested)* | `1.3` | synth | [@genkigenki](https://github.com/genkigenki/erik37) | [Repo]() · [Release](https://github.com/genkigenki/erik37/releases/tag/v1.3) |
| **Snoop37 (SLOOP)** *(HW Tested)* | `2.8.5` | groovebox | [@genkigenki](https://github.com/genkigenki/sloop-fm1) | [Repo]() · [Release](https://github.com/genkigenki/sloop-fm1/releases/tag/v2.8.5) |
| **Ghoulbox (Felucca)** *(HW Tested)* | `2.1` | groovebox | [@genkigenki](https://github.com/genkigenki/Felucca) | [Repo]() · [Release](https://github.com/genkigenki/Felucca/releases/tag/ghoulbox-smk37-v2.1) |
| **Makkuro37** *(HW Tested)* | `0.3` | synth | [@genkigenki](https://github.com/genkigenki/Makkuro37) | [Repo]() · [Release](https://github.com/genkigenki/Makkuro37/releases/tag/v0.3) |
| **Vector37** *(HW Tested)* | `0.3.2` | synth | [@genkigenki](https://github.com/genkigenki/Vector37) | [Repo]() · [Release](https://github.com/genkigenki/Vector37/releases/tag/v0.3.2) |
| **Speak37** *(HW Tested)* | `1.0` | synth | [@genkigenki](https://github.com/genkigenki/Speak37) | [Repo]() · [Release](https://github.com/genkigenki/Speak37/releases/tag/v1.0) |
| **Polly** *(HW Tested)* | `0.4.1` | groovebox | [@genkigenki](https://github.com/genkigenki/fm1-polly) | [Repo]() · [Release](https://github.com/genkigenki/fm1-polly/releases/tag/smk37-v0.4.1) |
| **AISLING** | `1.8.2` | synth | [@stephencummins](https://github.com/stephencummins/smk37-aisling) | [Repo]() · [Release](https://github.com/stephencummins/smk37-aisling/releases/tag/v1.8.2) |
| **JamesOS-K** *(HW Tested)* | `1.0.1` | groovebox | [@aarongrando](https://github.com/aarongrando/JamesOS) | [Repo]() · [Release](https://github.com/aarongrando/JamesOS/releases/tag/v1.0.1) |
| **KLINGKLANG (fm1-dock)** *(HW Tested)* | `1.1.1` | synth | [@joakimeriksson](https://github.com/joakimeriksson/fm1-klingklang) | [Repo]() · [Release](https://github.com/joakimeriksson/fm1-dock/releases/tag/v1.1.1) |
| **fm1-dock** *(HW Tested)* | `1.1.1` | synth | [@joakimeriksson](https://github.com/joakimeriksson/fm1-dock) | [Repo]() · [Release](https://github.com/joakimeriksson/fm1-dock/releases/tag/v1.1.1) |
| **ESPER** | `1.0` | groovebox | [@Esper-Doll](https://github.com/Esper-Doll/esper) | [Repo]() · [Release](https://github.com/Esper-Doll/esper) |
| **FMel-1 (Mellotron)** *(HW Tested)* | `1.0` | synth | [@genkigenki](https://github.com/genkigenki/fmel-1) | [Repo]() · [Release](https://github.com/genkigenki/fmel-1/tree/smk37) |
| **Melodee** *(HW Tested)* | `1.3.6` | groovebox | [@genkigenki](https://github.com/genkigenki/melodee) | [Repo]() · [Release](https://github.com/genkigenki/melodee/tree/smk37) |
| **fm1-dock Digital** *(HW Tested)* | `1.1.1` | synth | [@joakimeriksson](https://github.com/joakimeriksson/fm1-dock) | [Repo]() · [Release](https://github.com/joakimeriksson/fm1-dock/releases/tag/v1.1.1) |

---

*All ports are GPL-3.0-only, credit their original FM-1 authors, and build on [Felucca](https://github.com/hugelton/Felucca), [genkigenki/fm1-to-smk37](https://github.com/genkigenki/fm1-to-smk37), and [joakimeriksson/fm1-emu](https://github.com/joakimeriksson/fm1-emu).*
