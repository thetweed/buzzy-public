# Buzzy — Design Notes

## Concept

Buzzy's visual identity is built around a **bee and honey** metaphor. The name, the warmth of the palette, and the tactile nature of the product (something that buzzes in your hand) all point toward the same place. The goal was a theme that feels playful without being childish — something a serious musician could keep on their phone without embarrassment, but that has genuine personality.

---

## Color System

The palette is drawn from the natural colors of honey and honeycomb:

| Role | Color | Notes |
|---|---|---|
| Primary | Golden Yellow `#FFD400` | Main accent, BPM slider, interactive elements |
| Amber | Warm amber | Secondary accent, session indicators |
| Cream | Off-white | Background in light mode |
| Brown Stripe | Dark warm brown | Decorative accents, borders |

Dark mode shifts the background to a deep warm neutral while preserving the amber/yellow accents, so the honey palette reads correctly in both light and dark contexts.

### Gradients

Two main gradients are defined system-wide:

- **Honey gradient** — a vertical sweep from golden yellow to amber, used on primary buttons and the beat visualizer glow
- **Background gradient** — a subtle warm wash behind the main metronome view, giving depth without competing with the content

### Shadow & Glow

Active states (the metronome running, beat 1 accent) use a warm amber glow rather than a hard drop shadow. This keeps the aesthetic soft and consistent with the honey metaphor, and gives clear visual feedback without harsh contrast.

---

## Typography & Layout

No custom typefaces — the app uses SF Pro (system font) throughout, which keeps it legible at all sizes and compatible with Dynamic Type. Hierarchy is established through weight (heavy BPM numerals, regular labels) and size rather than through decorative fonts.

The main metronome view is intentionally sparse: large BPM number front and center, beat visualizer below, controls underneath. Everything the musician needs in one glance, nothing they don't.

---

## Beat Visualizer

The beat indicator row shows one circle per beat in the current time signature. On each tick, the active beat lights up with the honey gradient and glow effect. Beat 1 uses a larger, more intense pulse when accent mode is on. This gives the musician a visual anchor to match against what they're hearing or feeling.

---

## BPM Category Labels

Rather than just displaying a number, Buzzy maps BPM to traditional Italian tempo markings and pairs each with a character:

| Range | Marking | Character |
|---|---|---|
| 40–59 | Grave | 🐢 |
| 60–65 | Largo | 🚶 |
| 66–75 | Adagio | 🌊 |
| 76–107 | Andante | ☕ |
| 108–119 | Moderato | 🚲 |
| 120–155 | Allegro | 🏃 |
| 156–175 | Presto | 🚀 |
| 176–220 | Prestissimo | ⚡ |

These labels are purely informational — a light touch of musical context that rewards musicians who know their terminology while being perfectly readable to those who don't.

---

## Interaction Design

**Tap Tempo** — a large, full-width tap target so it can be hit reliably while playing an instrument. No need to look at the phone.

**Profile Cards** — designed to be scannable at a glance: name large, BPM and time signature smaller below. Favorite profiles surface to the top of the list automatically.

**Settings Sheet** — presented modally so the musician can adjust preferences and return to the metronome without losing their place.
