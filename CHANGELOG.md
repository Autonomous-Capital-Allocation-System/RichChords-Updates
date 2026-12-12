# RichChords release notes

## 1.2.0 (2026-12-12)

Founders pass support: ACAS Founders can load their pass from the new **Founders pass...** item in the footer (checked on your computer, nothing is sent anywhere). Founders get a gold FOUNDER chip that opens the Founders lounge, and a **GOLD** switch for a gold look, saved with the project. Sound, parameters and automation are unchanged. Something is hidden in this version: get rich, then knock. Also: a new instance opens at the default window size, and Mac footer labels are steadier. Updated user guide.

## 1.1.0 (2026-11-12)

New VOX mode for vocals: richer vocals without blurring the words (small detune, gentle doubler chorus, short low-shimmer tail with a 40 ms pre-delay, softer Glow, the effect kept behind the singer, and a de-esser on the effect). The logo turns into RICH VOX while VOX is on. Pad, Lead and Pluck sound exactly as in 1.0.0; older projects open unchanged. Updated user guide.

## 1.0.0 (2026-10-18)

First full release. Code-signed installers (Windows Authenticode; macOS Developer ID + notarized), updates that download and install from inside the plug-in, a hardened editor and a new 1.0 user guide. Still free: no license, no activation, no telemetry.

## 0.2.3

- New Pump knob: tempo-synced ducking on every beat, locked to your DAW's
  playhead - the sidechained-pad breathing of melodic bass without routing
  a sidechain. 0% is off; older projects load with Pump off and sound
  exactly as before.
- Width now stacks four detuned unison voices on top of the stereo delay
  taps for real supersaw thickness.
- New high-resolution mascot film that tracks every knob accurately (the
  old film looped twice and drifted out of step).

## 0.2.2

- DHC Studio credit: the artist's logo sits in the bottom-right of the
  control panel and links to the DHC Studio Spotify artist page.

## 0.2.1

Hardening release from an edge-case audit - no sound changes.

- Survives NaN/Inf audio from misbehaving upstream plugins; the wet chain
  self-heals instantly instead of going permanently silent.
- Stable at any sample rate (verified 22.05 kHz through 192 kHz).
- Host bypass switches (Live device on/off, Logic bypass) now drive the
  plug-in's click-free bypass and stay in sync with the power button.
- Corrupted saved state can no longer open a zero-size editor window.
- Shift mid-drag changes knob sensitivity smoothly instead of jumping.
- Reported reverb tail corrected to 15 s.

## 0.2.0

- Bolder, crystalline voicing: allpass diffusion networks around the shimmer
  pitch-shifter (smooth instead of grainy), 6-voice Dimension-style chorus,
  hotter unison widening, brighter tank damping, additive mix law.
- New Radiance stage on Glow: 3-band OTT-style upward/downward compression
  on the wet bus for the dense, vibrant melodic-bass sheen.
- Bypass power button (click-free A/B; the mascot goes broke).
- Resizable interface: opens compact, drag-resize to taste, size persists.
- Windows: hardened WebView startup for Ableton Auto-Scale to eliminate the
  first-open white screen.

## 0.1.0

- First test release.
- Five-macro chain: unison widener (Width), ensemble chorus (Lush), shimmer
  reverb (Space), exciter (Glow), equal-power dry/wet (Mix).
- Pad / Lead / Pluck modes rescale the internal ranges behind the same knobs.
- Mono-safe low end: wet side channel high-passed at 150 Hz, reverb input
  high-passed at 170 Hz.
- Broke-to-rich mascot animation driven by Mix, Space, and Width.
- Manual, privacy-preserving update check.
