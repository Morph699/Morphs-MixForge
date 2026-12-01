<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/e9455612-c72e-4f34-8811-7ec1d04457ef" />

Morphs MixForge Studio (v1.6)

High-Performance Mobile DJ Workstation, Live Sampler & Ambient Audio Lab
Studio & Author: Morphs Creations

Overview

Morphs MixForge Studio v1.6 is a lightweight, zero-dependency,
hardware-accelerated web and hybrid mobile audio workstation. Built specifically
to eliminate the constraints of standard web browsers and Android WebView
containers (AppCreator24, Web2Android, Hermit, local file:/// runtimes),
MixForge combines responsive dual-deck vinyl mixing, a quick-fire sample
launchpad, procedural ambient soundscapes with intelligent ducking, local
IndexedDB session archiving, and a direct-to-device localhost Termux streaming
engine.

Key Workspaces & Core Modules

1. 🎛️ Dual-Deck DJ Console (#tab-desk)

  - Responsive Physical Turntables: Realistic animated jog wheels, rotating
    vinyl platters, theme-reactive label gradients, and tonearm assemblies that
    automatically engage upon track playback.
  - Interactive Dual Waveform Strips: Dual touch-and-scrub audio waveforms
    offering real-time playhead tracking, millisecond scrubbing, and
    high-contrast styling across both light and dark themes.
  - Studio-Grade 3-Band Channel EQ: Independent shelving and peaking bi-quad
    filter chains (Highshelf @ 3.5kHz, Peaking Mid @ 1.0kHz, Lowshelf @ 250Hz)
    with full dB boost/cut controls.
  - Variable Pitch & Tempo Sliders: Precision tempo control faders allowing
    \pm50\% to 200\% playback rate manipulation with real-time pitch correction.
  - Dual-Curve Master Crossfader: Hardware crossfader supporting switchable
    operational curves:
      - Smooth Curve: Equal-power trigonometric crossfade for seamless,
        transparent transitions.
      - Scratch Cut: Sharp cut response curve tuned for rapid hip-hop cuts and
        beat chopping.
  - Hardware Deck Snipping: Instant segment grabber capable of
    slicing 8s, 15s, 30s, or 60s clips directly from active playheads and
    committing them to the Vault as lightweight MP3 or WAV files.
  - Stereo Master VU Peak Meters: Dual-channel visualizer monitoring live master
    bus dynamics and peak transients.
  - Dynamic View Topology: Intelligently adapts between an optimized portrait
    interface (Deck toggling & EQ sub-panels) and an expanded 3-column landscape
    workstation layout.

2. 🎹 Quick-Fire Sampler & Tap-Tempo Engine (#tab-sampler)

  - 8-Pad Launchpad: Instant-response audio launchpad with dynamic visual
    feedback, individual pad volume management, and independent loop/one-shot
    repeat toggles.
  - Built-In Procedural Synthesis FX: Zero-asset sound generators ready on boot
    (⚡ Lazer, 💥 Sub Drop, 🚀 Rise, 👏 Clap, 📣 Horn, 🥁 Rimshot, 🌊 Sweep, 💿 Drop
    FX).
  - Custom Pad Mapping & Storage: Load external audio files or assign snipped
    clips directly from the Vault into any pad slot with persistent memory
    retention across restarts.
  - Tap-Tempo BPM Counter: Multi-strike moving average BPM detector with quick
    reset for tempo matching.

3. 🌊 FocusFlow Procedural Ambient Beds (#tab-ambient)

  - 8 Mathematical Ambient Generators: 100% air-gapped synthesis engines
    requiring zero audio samples:
    1.  🧠 Binaural Alpha: 216 Hz / 226 Hz phase-locked stereo entrainment tone.
    2.  🌌 Cosmic Drone: 55 Hz triangle + 110.2 Hz filtered sub harmonic bed.
    3.  🦗 Night Crickets: Micro-burst randomized high-frequency chirps
        (4750–5050 Hz).
    4.  💨 Soft Fan: Lowpass-filtered pink noise paired with a 60 Hz hum
        generator.
    5.  🌊 Ocean Waves: Brownian noise modulated by a 0.12 Hz LFO swell.
    6.  🌧️ Rain Shower: Multi-bandpass filtered noise array.
    7.  🌬️ Alpine Wind: Dynamic resonant bandpass sweep with 0.14 Hz LFO
        modulation.
    8.  🎐 Wind Chimes: Algorithmic pentatonic modal strikes
        (528, 660, 792, 1056, 1320 Hz).
  - Intelligent Bass Auto-Ducking: Live frequency analyser continuously wiretaps
    low-end energy (<150 Hz) from active DJ decks, automatically side-chaining
    and attenuating ambient background beds to keep kick drums clear and punchy.

4. 💾 Local Vault & Termux Localhost Receiver (#tab-vault)

  - Persistent IndexedDB Architecture (MixForgeVaultDB v2): Fully offline
    internal database retaining mix takes, deck snips, imported audio, custom
    pad assignments, and cached encoder scripts directly in device memory.
  - Termux Localhost Receiver Bridge (127.0.0.1:8765): Completely bypasses
    Android WebView binary download locks, filename scrambling, and sandbox
    isolation. MixForge pipes takes directly into Android device storage
    (/sdcard/Music/mixforge, /sdcard/Download/mixforge, or /sdcard/mixforge) via
    an automated single-line Python HTTP server with collision-proof
    auto-incremented numbering.
  - Cached In-Browser MP3 Encoder (lamejs v1.2.1): Asynchronously decodes and
    caches the LAME engine inside IndexedDB for offline MP3 encoding with
    non-blocking time-sliced progress feedback and automatic uncompressed WAV
    fallback.
  - Live Master Mix Recorder: Records the composite master output bus (decks,
    active sampler hits, and ambient soundscapes) directly into local memory,
    offering instant playback previews and one-tap exports.

Ergonomics, Theme Mixer & Mobile Shielding

  - Universal 11-Theme Suite + Theme Mixer:
      - 10 Master WCAG AAA High-Contrast Presets: Soft Slate (Light Default),
        Dark Stealth (OLED Black), Matrix Green, Cyber Yellow, Cyberpunk Pink,
        Dracula Purple, Blood Matrix, Nordic Frost, Solarized Ocean, and Sunset
        Amber.
      - Custom Theme Mixer (Theme 11): Real-time linear interpolation blending
        any two themes across 10 semantic CSS color tokens with active
        WCAG 4.5:1 text luminance verification and input anti-whiteout shields.
  - Hardware Dead-Zone / Notch Buffer Shield: Shifts interactive controls and
    modals below front-facing camera cutouts, digitizer dead rows, or physical
    display notches.
  - In-Memory Hot Reset Engine: Zero-reload factory reset routine clearing
    storage, indexed databases, Web Audio pipelines, and volatile UI state
    entirely in RAM, preventing WebView crashes, white-screen stalls, and lost
    hardware bindings.
  - Privacy & Support Identity: Dynamically resolves official developer contact
    endpoints via runtime ASCII byte arrays ([109,111,114,...]), leaving zero
    plaintext addresses exposed in source code.
