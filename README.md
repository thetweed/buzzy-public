# Buzzy

**Buzzy** is a native iOS metronome app built for musicians and music students who want a reliable, expressive practice companion. It combines precise audio click tracks with tactile haptic feedback, a clean bee-and-honey visual theme, and tools for tracking practice over time.

> Screenshots coming soon.

---

## Features

### Core Metronome
- BPM range of 40–220 with smooth adjustment via slider or direct input
- **Tap tempo** with automatic averaging across up to 8 recent taps (resets after a 2-second pause)
- Supported time signatures: 2/4, 3/4, 4/4, 5/4, 6/8, 7/8
- Optional **accent on beat 1** for measure emphasis
- Animated beat visualizer that reflects the current time signature in real time
- BPM category labels with character — *Grave*, *Largo*, *Adagio* through *Presto* and *Prestissimo*

### Dual Feedback Modes
- **Audio mode** — synthesized click track via AVAudioEngine, scheduled 100ms ahead for timing accuracy, with distinct tones for accented vs. regular beats
- **Haptic mode** — Core Haptics on supported devices, with automatic fallback to UIImpactFeedbackGenerator; different intensities for accented beats
- Switch between audio and haptic in real time without interrupting the tempo

### Profiles
- Save any metronome configuration (BPM, time signature, accent, theme color) as a named profile
- Mark profiles as favorites for quick access
- Sort by favorite status, last used, or creation date
- Duplicate a profile with a custom name
- Validation enforces sensible BPM and time signature values

### Practice Session Tracking
- Sessions start and stop automatically with the metronome
- Each session records: BPM, time signature, start time, total duration, and beat count
- Efficiency score calculated from beat consistency
- Session history displayed with human-readable timestamps (*Today at*, *Yesterday*, *Jan 15*)
- Sessions can be linked to profiles for per-piece tracking
- Statistics aggregated by date range

### Sync & Persistence
- Core Data store with full **CloudKit** sync via `iCloud.com.counts.Buzzy`
- Persistent history tracking and remote change notifications for multi-device consistency
- Background audio continues uninterrupted when the app is backgrounded

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Swift |
| UI | SwiftUI |
| Audio | AVFoundation / AVAudioEngine |
| Haptics | Core Haptics, UIImpactFeedbackGenerator |
| Persistence | Core Data |
| Sync | CloudKit |
| Reactive state | Combine / `@Observable` |
| Platform | iOS |

---

## Architecture

See [docs/architecture.md](docs/architecture.md) for a full breakdown of the engine design, data model, and key implementation decisions.

---

## Design

See [docs/design.md](docs/design.md) for notes on the visual language, color system, and the bee/honey theme.

---

## Roadmap

See [ROADMAP.md](ROADMAP.md) for planned features and longer-term goals.

---

## License

© Laurie. All rights reserved. See [LICENSE](LICENSE).
