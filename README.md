# Kairos — Focus Console

A desktop focus companion in a single HTML file: **timer · Pomodoro · stopwatch · clock**, one shared
session, eight living nature scenes, water-clear glass, and a soundscape synthesized entirely in the browser.

Open it, pick an atmosphere, start a block. Press `F` and the room becomes a clock.

---

## Quick start

1. Save the file as `index.html` (any name works).
2. Double-click it — no server, no install, no build.
3. Click anywhere once. Browsers block audio until a first gesture; after that the ambience fades in.

Everything is stored locally in your browser. Nothing is uploaded, and there are no network calls
except the Google Fonts stylesheet (the app falls back to system fonts offline).

---

## The four modes

| Mode | What it does |
|---|---|
| **Timer** | Countdown with presets (5 / 10 / 15 / 25 / 45 / 60 min) and hour · minute · second steppers you can hold to repeat. `+1:00` extends a running block. Shows the exact end time. |
| **Pomodoro** | Focus → short break → long break cycles. Focus, break lengths and round count are adjustable; auto-start can chain phases. Round dots track the cycle, and every completed focus block is logged. |
| **Stopwatch** | Centisecond precision, lap splits with **BEST** / **SLOW** flags, and a ring that sweeps once per minute. |
| **Clock** | Analog dial + digital readout, 12/24-hour, optional seconds, smooth or ticking sweep, greeting, date and timezone. |

Only one engine runs at a time — starting another pauses the previous one and tells you. A pill in the
top bar always shows the live session and jumps back to it. The browser tab title counts down too, so
Kairos works parked in a background tab.

Time is computed from timestamps, not ticks, so switching tabs or letting the laptop idle never drifts the clock.

---

## Atmosphere Studio (right panel)

Every control applies the instant you move it.

**Nature themes (8)** — Rainfall, Ocean, Forest, Misty Hills, Sunrise, Night Sky, Snowfall, Meadow.
Snowfall and Meadow are light themes; the rest are dark. Picking a theme also brings its matching scene.

**Living scenes (8)** — drawn on canvas, no image files:

| Scene | What moves |
|---|---|
| Rain | drifting clouds, two depths of rainfall, puddle ripples, fog, occasional lightning with distant thunder |
| Ocean | horizon glow, four wave bands with foam crests, water sparkles, a sailboat drifting past |
| Forest | god rays, two swaying tree layers, mist, fireflies |
| Hills | five parallax ridges, fog banks, faint stars, low sun, flocks of birds |
| Sunrise | pulsing sun with slow rays, underlit clouds, a hot-air balloon, sun-kissed ridge line |
| Night | twinkling stars, shooting stars, moon halo, pines, fireflies |
| Snow | clouds, snow ridges, snow-capped pines, two depths of snowfall |
| Meadow | sun, puffy clouds, rolling hills, dandelion seeds, butterflies, birds |

Scenes respond to pointer position with gentle parallax, and have **Density** and **Motion** sliders.

**Water glass & light**
- **Water-clear glass** — keeps only the edge light so the scene reads through like water.
- **Tint** — how much smoke (dark themes) or paper (light themes) sits in the glass.
- **Frost blur** — 0–28 px of backdrop frost.
- **Scene dim** — fades the scene toward black on dark themes and toward paper on light themes, so text keeps full contrast at every level.
- **Glow & bloom** — halos on sun, moon, fireflies, lightning, rings and digits.
- **Film grain** — a fine overlay across the whole console.

**Soundscape** — ten ambiences, all generated live with WebAudio: Silence, Rain, Ocean, Stream, Wind,
Birdsong, Fireplace, Deep noise, White noise, Night. Switching crossfades. Volume is separate from tones.

**Tones** — five completion chimes (Crystal bell, Marimba, Pulse, Gong, Ascend) with a **Test** button,
their own volume, and an optional soft ticking while a session runs.

**Calm & magic** — one **Bubbles** toggle. See below.

**Pomodoro rhythm** — appears only in Pomodoro mode, so the Clock view stays uncluttered.

Shuffle (top of the panel) rolls a new theme + ambience; reset restores defaults with an Undo toast.

---

## Calm mode

Turning **Bubbles** on enters calm mode automatically — there is no second switch.

- A breathing pacer appears: **4 s in · 2 s hold · 6 s out**. It lives in the top bar on the home screen and as a glass orb on the left in fullscreen.
- Bubbles drift up through the scene. Click one to pop it: a ring burst, shards, a sparkle, a soft synthesized pop, and a quiet word — *let go, soften, breathe, release*.
- A counter keeps track of how many thoughts you put down.

Bubbles are **off by default**, and the tools sheet in fullscreen is opaque so bubbles never disturb it.

---

## Fullscreen

Press `F` or the Fullscreen button. `Esc` leaves. If the browser refuses the Fullscreen API (iOS Safari),
Kairos falls back to a full-viewport overlay that behaves the same.

- **Four clock faces** — Mono, Serif, Ring, Dial — chosen from preview buttons.
- **Focus source** — Auto, Timer, Pomodoro or Stopwatch. Auto follows whatever is running.
- **Readout style** — Card, Digits, Ring, Pie, Bar. Shown only when a session panel is actually visible.
- **Placement** — Below, Above, Left, Right. Also conditional on a visible session.
- **Scene dim** is available here too.
- The focus panel can be hidden (`H`, or the eye on the card) while the session keeps running.
- Tools live behind a palette button (`P`) and auto-hide when you go idle; the cursor and chrome fade with them.

When a block finishes, a celebration appears with confetti, the block's stats, and the right next action —
*Run it again*, *Start 5m break*, or *Enjoy the break* if auto-start already rolled it.

---

## Session log

Seeded with three believable blocks on first run so the panel is never empty.

- Today's focus total and block count.
- A daily goal stepper (30–480 min) with a progress bar and a "goal reached" state.
- Delete a single row or clear the log — both offer **Undo** for six seconds.

---

## Keyboard

| Key | Action |
|---|---|
| `Space` | Start / pause the current session |
| `R` | Reset the current mode |
| `L` | Lap (stopwatch) |
| `1` `2` `3` `4` | Timer · Pomodoro · Stopwatch · Clock |
| `F` | Enter / exit fullscreen |
| `P` | Fullscreen tools sheet |
| `C` | Cycle clock face (fullscreen) |
| `H` | Show / hide focus panel (fullscreen) |
| `B` | Bubbles / calm mode |
| `M` | Mute everything |
| `T` | Next theme |
| `E` | Next scene |
| `Esc` | Close celebration, or exit fullscreen |

Shortcuts are ignored while typing in a field.

---

## Data & privacy

- Settings and the session log live in `localStorage` under `kairos.v6`.
- No accounts, no analytics, no telemetry, no server.
- Clearing site data resets Kairos to defaults.

---

## Under the hood

- **One file**, vanilla ES2020+, no framework, no bundler, no package manager.
- **Canvas 2D** for scenes. Hill and tree silhouettes are baked once to offscreen canvases and composited with parallax each frame; device pixel ratio is capped at 1.75.
- **WebAudio** for every sound — noise buffers, filtered beds, LFO swells, scheduled crackles and chirps, additive bell partials. No audio files.
- **SVG** for rings, dials and the pie readout (`pathLength="100"` keeps progress math trivial).
- **One `requestAnimationFrame` loop** drives scenes, digits, rings and the fullscreen clock; a 300 ms watchdog keeps completion firing on time in background tabs.
- Type: Space Grotesk (interface), Spline Sans Mono (digits), Fraunces (serif clock and celebrations).
- Legibility is handled by surfaces, not glyph shadows: theme-aware dim, per-theme backdrop vibrancy, and a small tint floor. No doubled text at any setting.
- `prefers-reduced-motion` is respected; scrollbars are drawn in the palette; focus rings, `role="switch"`, `role="tablist"` and a live toast region are wired for assistive tech.

### Browser support

Modern Chromium, Firefox and Safari. `backdrop-filter` degrades to a tinted surface where unsupported,
and the Fullscreen API falls back to an overlay. Audio always waits for a first gesture.

### Honest limitations

- Background tabs are throttled by the browser, so a completion chime can land up to ~1 s late. The countdown itself never drifts.
- Settings are per browser profile — there is no sync between machines.
- Scenes are procedural, not photographic; there are no image assets to swap.

---

## Customizing

Everything lives in clearly marked blocks near the top of the `<script>`:

- `THEMES` — palettes, ink/muted contrast pairs, glass tint base, light/dark flag, paired scene.
- `SCENES` — scene list and icons; drawing code lives in `BG.draw`.
- `AMBS` / `AMB_BUILD` — ambience list and its synthesis graph.
- `CHIMES` — completion tones.
- `DEFAULTS` — every starting value, including Pomodoro rhythm, goal and fullscreen layout.

Add a theme by adding one entry to `THEMES`; the swatch grid, fullscreen dots and shuffle pick it up automatically.

---

## License

Personal use. Fonts are served by Google Fonts under their respective open licenses.
