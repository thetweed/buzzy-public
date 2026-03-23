# Buzzy — Architecture

## Overview

Buzzy is structured around three distinct concerns: **metronome engine**, **data persistence**, and **UI**. These layers are intentionally decoupled so the timing-critical audio/haptic path is never blocked by UI updates or database operations.

```
┌─────────────────────────────────────────┐
│                 SwiftUI Views            │
│  MetronomeView · ProfileListView        │
│  SettingsView                           │
└───────────────┬─────────────────────────┘
                │ @ObservableObject / Combine
┌───────────────▼─────────────────────────┐
│           MetronomeManager              │
│  (orchestration + state)                │
└───┬───────────────────────┬─────────────┘
    │                       │
┌───▼──────────┐   ┌────────▼──────────┐
│ AudioMetronome│   │   HapticManager   │
│    Engine    │   │                   │
│ AVAudioEngine│   │ CoreHaptics +     │
│              │   │ UIImpactFeedback  │
└──────────────┘   └───────────────────┘
                       │
┌──────────────────────▼──────────────────┐
│         PersistenceController           │
│  Core Data + CloudKit                   │
│  Profile · PracticeSession entities     │
└─────────────────────────────────────────┘
```

---

## Metronome Engine

### MetronomeManager

The central `ObservableObject` that the UI binds to. It owns the audio and haptic engines and is responsible for:

- Coordinating engine start/stop with session tracking
- Applying tempo and time signature changes at runtime
- Implementing tap tempo with a rolling average over up to 8 recent taps (tap interval resets after >2 seconds of inactivity)
- Bridging app lifecycle events (`scenePhase` changes) to engine restarts

### AudioMetronomeEngine

A thin wrapper around `AVAudioEngine` that schedules audio buffers with a **100ms lookahead** to absorb scheduling jitter. Each beat is a synthesized click — a distinct tone for the accented beat 1 and a softer tone for all other beats. When BPM changes, the engine reschedules from the next beat boundary to avoid audible glitches.

### HapticManager

A two-tier implementation:

1. **Core Haptics** — used on devices that support it; provides fine-grained intensity control so accented beats feel meaningfully different from regular beats
2. **UIImpactFeedbackGenerator** — automatic fallback on older hardware; maps accent/regular to `.heavy` / `.light` styles

The haptic engine handles its own lifecycle, restarting after interruptions (phone calls, backgrounding) and re-initializing when the app returns to the foreground.

---

## Data Layer

### Entities

**Profile**
- Stores a named metronome configuration: BPM, time signature (numerator + denominator), accent toggle, theme color, favorite flag
- Timestamps: `createdAt`, `lastUsed`
- One-to-many relationship with `PracticeSession`
- BPM validated in range 40–220; time signature values validated against supported combinations

**PracticeSession**
- Linked (optionally) to a `Profile`
- Records: start/end time, duration (seconds), beat count, BPM and time signature at time of practice
- Efficiency score derived from beat timing consistency
- Indexed on `startTime` and `createdAt` for performant date-range queries

### PersistenceController

A singleton `NSPersistentCloudKitContainer` configured with:

- **Persistent history tracking** — required for CloudKit sync and cross-process change detection
- **Remote change notifications** — triggers context merges when CloudKit delivers updates
- **Property-based merge policy** — in-memory changes win over persistent store conflicts
- An **in-memory store** for SwiftUI Preview data, so previews never touch the real store

---

## State & Reactivity

`MetronomeManager` is an `@ObservableObject`. UI components subscribe via `@StateObject` / `@ObservedObject`. Published properties drive real-time updates (current beat indicator, BPM display, session timer). Combine is used internally to debounce BPM slider input before committing engine changes.

---

## App Lifecycle

Buzzy is configured for **background audio** via `Info.plist` audio background mode. `MetronomeManager` observes `scenePhase`:

- **Active** → ensure engines are ready, restart haptic engine if needed
- **Background** → audio continues; haptic engine suspended (haptics are unavailable in background)
- **Inactive** → no-op (covers control center pull-down, mid-transition states)

---

## Key Design Decisions

**Why pre-schedule audio?**
AVAudioEngine buffers have non-trivial latency. Scheduling 100ms ahead provides a stable timing window regardless of CPU load, keeping the click track accurate even under UI pressure.

**Why two haptic implementations?**
Core Haptics requires a capable Taptic Engine (iPhone 8+). Falling back gracefully to `UIImpactFeedbackGenerator` keeps the haptic mode functional on the full supported device range without conditional UI branches — the `HapticManager` interface is identical regardless of which path is active.

**Why CloudKit over a simple local store?**
Musicians often practice on multiple devices. CloudKit sync means profiles and session history follow the user across iPhone and iPad without any manual export/import.

**Why a singleton PersistenceController?**
Core Data's `NSManagedObjectContext` is not thread-safe, and a single shared controller with a well-defined main-thread context makes it straightforward to reason about access patterns. The singleton is injected into the SwiftUI environment so any view can access it without prop-drilling.
