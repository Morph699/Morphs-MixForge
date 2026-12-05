<img width="896" height="442" alt="image" src="https://github.com/user-attachments/assets/3193da1f-c5cf-4783-8e8a-c18fd8bda874" />

# Morphs MixForge Studio
### Mobile DJ Console, Ambient Soundscape Generator & Direct-to-Device Recorder
*Production Version: v1.6 | Author: Morphs Creations*

---

## 🎧 Overview

**Morphs MixForge Studio** is a zero-latency, client-side mobile DJ workstation and ambient soundscape generator engineered specifically for touchscreens, mobile browsers, and Android hybrid containers. Designed with a physical hardware aesthetic, MixForge combines dual vinyl turntables, precision 3-band EQs, an 8-pad performance sampler, procedural sound beds, and a built-in LameJS MP3 recording studio into a single self-contained application.

MixForge eliminates the traditional limits of mobile WebViews. By combining **local IndexedDB persistence**, **Android 13/14+ safe file ingestion**, and a **direct Termux Localhost streaming pipe**, MixForge allows you to load, mix, sample, encode, and export live master audio sets straight into your phone’s storage without web-share limits, cloud upload stalls, or network drops.

---

## 🎛️ Key Modules & Architecture

### 1. Dual Physical Turntables & Adaptive DJ Desk
* **Hardware-Accurate Platters:** Interactive vinyl turntables featuring real-time angular rotation, tonearm tracking, dynamic theme-reactive platter glow rings, and spindle labels.
* **Dual Responsive Layouts:**
  * **Portrait Mode:** Space-optimized layout with stacked dual waveform displays, single-tap Deck A/B focus switches, a bottom crossfader, and sub-tabs toggling between turntables and mixer faders.
  * **Landscape Mode:** Expands automatically into a full 3-column physical console (Deck A, Central Mixer & Peak VU, Deck B).
* **High-Precision Pitch & Cue:** Real-time scrubbing via touch-friendly canvas waveforms, cue points with instant recall, seamless looping, and vertical pitch faders adjustable from subtle tempo matching (±8%) to ultra-wide pitch shifting (0.5x–2.0x).
* **3-Band Isolator EQ & Crossfader:** Independent Low, Mid, and High shelf/peaking filters with smooth cut or full -36 dB surgical frequency kill isolators, paired with selectable **Smooth Equal-Power** or **Sharp Scratch Cut** crossfader curves.

### 2. Quick-Fire Sampler Launchpad & Tap Tempo
* **8-Pad Performance Grid:** Low-latency launchpad featuring 8 built-in synthesized effects (Lazer, Sub Drop, Rise, Clap, Horn, Rimshot, Sweep, and Drop FX) synthesized purely through Web Audio math.
* **Live Snip-to-Pad:** Snip any 8s to 60s section directly from a playing deck and immediately assign it to a sampler pad.
* **Custom Audio Ingestion:** Load your own audio files (`.mp3`, `.wav`, `.ogg`, `.flac`, `.m4a`) from your device into persistent pad slots.
* **One-Shot & Looping Modes:** Toggle between instant stabs and rhythmic loops with dedicated pad volume controls.
* **Tap Tempo Engine:** Interactive BPM counter that calculates and displays running tempo over an 8-beat sliding window.

### 3. FocusFlow Procedural Sound Beds & Real-Time Auto-Ducking
* **8 Mathematical Ambient Synthesizers:** Generate continuous, non-repeating procedural noise and tone beds completely air-gapped without external audio loops:
  * *Soft Fan* (Filtered pink noise with 60 Hz hum)
  * *Night Crickets* (Multi-oscillator high-frequency burst synthesis)
  * *Cosmic Drone* (Sub-bass triangle & detuned sine drone)
  * *Binaural Alpha* (216 Hz / 226 Hz tuned stereo phase beat)
  * *Rain Shower* (Dual-bandpass pink noise array)
  * *Alpine Wind* (Resonant sweep with low-frequency modulation)
  * *Ocean Waves* (Brownian noise with low-frequency swell)
  * *Wind Chimes* (Pentatonic modal strikes: 528, 660, 792, 1056, 1320 Hz)
* **Intelligent Bass Auto-Ducking:** When active, MixForge wiretaps the master low-frequency energy. Heavy kick drums or bass drops from the DJ decks automatically attenuate ambient beds, restoring ambient volume during breakdowns.

### 4. Direct Termux Localhost Bridge (`127.0.0.1:8765`)
* **Zero-Internet Phone Disk Pipe:** Bypasses Android WebView download restrictions, corrupted file renames, and cloud storage quotas by streaming audio files directly to `/sdcard/Music/mixforge` over an internal HTTP socket.
* **DupeSweep Auto-Minimizing Architecture:** The setup card on Tab 1 provides one-tap folder chips and copyable Python server one-liners. Upon detecting a live connection, it automatically collapses into a slim status banner to maximize screen space.
* **Private Network Access (PNA) Shield:** Preflight `OPTIONS` responses include `Access-Control-Allow-Private-Network: true` to prevent Chromium and Android 13/14+ security policies from blocking localhost transfers.
* **1 MB Chunked Buffer Streaming:** Prevents memory spikes in Termux by streaming audio data in controlled chunks.
* **In-Place Tab 4 Utilities:** Ping the server, check saved takes (`ls -lh`), kill the Python process (`pkill -f 8765`), or clear history directly from the Vault tab without switching views.

### 5. Automated MP3 Encoding Studio & IndexedDB Vault
* **Embedded LameJS Pipeline:** Master mix recordings automatically decode PCM streams and encode them directly into compressed `.mp3` files upon stopping the take.
* **Progress HUD:** Displays live encoding percentage and elapsed conversion time via the `#snipProgressWrap` bar.
* **Non-Volatile IndexedDB Storage:** All mix takes and deck snips are auto-committed into an internal IndexedDB database, surviving browser closures, tab switches, and memory purges.
* **Dual Export Engine:** Save files via standard browser downloads, the native mobile Share Sheet, or the Termux direct-disk stream.

### 6. Visual Ergonomics & Morphs Theme Mixer
* **10 High-Contrast WCAG AAA Themes:** Includes Soft Slate, Dark Stealth, Matrix Green, Cyber Yellow, Cyber Pink, Dracula Purple, Blood Matrix, Nordic Frost, Solarized Ocean, and Sunset Amber.
* **Theme 11 Custom Theme Mixer:** Blend any two themes together across an arbitrary 0–100% ratio with real-time swatch preview and anti-whiteout UI guards.
* **Hardware Dead-Zone Shield:** Inserts an adjustable diagonal safe spacer to shift all buttons and controls below device camera cutouts, notches, and broken upper digitizer rows.
* **Screen Wake Lock Sentinel:** Automatically holds a screen wake lock while recording or playing to prevent sleep modes from throttling the Web Audio thread.

---

## 👑 Tier Entitlements & Gating Architecture

MixForge Studio operates under the universal Morphs Creations 3-tier offline cryptographic licensing model (Symbol `_`, ASCII 95). Unlocking is performed offline using mathematical checksum parity without requiring external license servers.

| Feature / Capability | Core Free Edition | Supporter Tier (`'D'`) | Standard Suite (`'S'`) | Pro Premier Suite (`'P'`) |
| :--- | :---: | :---: | :---: | :---: |
| **Master Recording Output** | Raw WebM | Raw WebM | **MP3 (128 kbps)** | **MP3 (224 kbps High-Bitrate)** |
| **Recording Time Ceiling** | Max **1:30 min** | Max **2:30 min** | Max **10:00 min** | **Unlimited Set Length** |
| **Deck Snip Duration** | 8s & 15s | Up to 30s | Up to 60s (Auto-MP3) | Up to 60s (Auto-MP3) |
| **Pitch Fader Range** | ±8% Standard | ±16% Expanded | **0.5x – 2.0x Ultra-Wide** | **0.5x – 2.0x Ultra-Wide** |
| **3-Band EQ Depth** | Clamped to -18 dB | Clamped to -18 dB | Clamped to -18 dB | **Full -36 dB Isolator Kill** |
| **Crossfader Curves** | Smooth Equal-Power | Smooth Equal-Power | **Smooth + Scratch Cut** | **Smooth + Scratch Cut** |
| **Sampler Launchpad** | 2 Custom Slots | 4 Custom Slots + Repeat | 6 Custom Slots + BPM | **All 8 Custom Slots + Snip-to-Pad** |
| **Procedural Sound Beds** | 2 Beds (Fan, Crickets) | 4 Beds (+Drone, Binaural) | 6 Beds (+Rain, Wind) | **All 8 Beds + Bass Auto-Ducking** |
| **Termux Localhost Stream** | Locked | Locked | Locked | **Unlocked (Direct Disk Pipe)** |
| **Color Themes** | Slate & Stealth | + Matrix Green | + Cyber Yellow & Pink | **All 10 Themes + Custom Theme Mixer** |
| **Typography Scaling** | Small & Medium | Small & Medium | + Large (15px) | **+ Extra Large (17px)** |

---

## 🔒 Security, Privacy & Container Hygiene

* **Zero Plaintext Telemetry:** Contact email addresses and external relays are dynamically resolved from ASCII byte arrays at runtime (`[109,111,114,...]`).
* **Android 13/14+ File Ingestion (`accept="*/*"`):** Completely circumvents Android's forced Google Photo Picker, opening the system file manager (Samsung My Files / DocumentsUI) while verifying genuine audio MIME types client-side [1].
* **AppCreator24 Builder Protection:** Source code contains strictly single-line `//` comments inside JavaScript to prevent compiler mangling and dead-button syntax failures.
* **In-Memory Hot Reset Standard:** Master factory resets operate purely in RAM (`localStorage.clear()`, IndexedDB wipe, AudioContext teardown, and DOM state reversion) without calling `window.location.reload()`, eliminating white-screen crashes in Android WebViews.
