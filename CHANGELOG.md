# Changelog

All changes since the hackathon baseline tag `hackathon-v1` (`c51c244`). The app remains a single `index.html` with CDN-only dependencies and no build step.

## Phase 1 — Live Gemini + visible 4-agent pipeline

- Added a settings modal for a user-supplied Gemini API key. The key is stored only in `localStorage` (`synapse.config.v1`), entered at runtime, sent only in the `x-goog-api-key` header, and never written into the file, a URL, or a log.
- Replaced the single mapping call with four visible agents: **EXTRACTOR → LINKER → PRIORITIZER → PLANNER**. Each stage has its own prompt, strict JSON schema, client-side validation, one corrective retry, and an independent cached/local fallback.
- Added **UNDER THE HOOD**: a HUD panel that opens during a run and shows each agent's status, streamed summary, and per-stage timing. Keyboard shortcut `U`.
- Split the intro entry points: **TRY THE DEMO** runs the cached sample and sample calendar with zero network calls; **MAP MY BRAIN** runs the live pipeline and opens settings when no key is present.
- Added an always-visible **LIVE / DEMO** badge on the intro and map, and a global 30-second pipeline budget with abort support.

## Phase 2 — Calendar-aware planning, brain load, local session

- Added a seven-day **calendar timestrip** along the bottom of the map showing imported `.ics` busy blocks and scheduled focus blocks, with per-day overflow counts.
- Added a deterministic focus scheduler that places up to six focus-path tasks into real free time (09:00–21:00, 15-minute alignment, 30–90 minute blocks), avoiding imported events and earlier focus blocks.
- Added **EXPORT .ICS** to download the scheduled focus plan as a Google Calendar-compatible file.
- Added the **BRAIN LOAD** gauge to the HUD: the sum of node urgency, with animated drain as tasks are completed.
- Persisted the map, calendar, schedule, generated plans, checked steps, and completed nodes to `localStorage` (`synapse.session.v1`). Reopening the app or pressing **RESUME LAST MAP** restores progress, including cached plans.

## Phase 3 — Presentation polish

- Added a cinematic boot sequence: a full-screen boot veil, decrypting title, staged panel rise, and Vanta zoom. Any key or pointer press skips it, and `prefers-reduced-motion` settles directly to the final state.
- Added label collision avoidance: projected screen-space label boxes, priority-ordered placement, forced labels for YOU / selected / neighbors, and a visible-label cap.
- Strengthened the map: brighter node glow, larger priority rings, critical halos, denser link particles, slower auto-rotate, higher camera damping, and longer fly-to transitions.
- Added synthesized WebAudio cues (click, stage tick, stage chime, task completion) with a mute toggle persisted in `localStorage` (`synapse.sound.v1`). No audio files or new network requests.
- Added a responsive phone layout for the intro, HUD, map controls, inspector, pipeline panel, timestrip, and focus button down to 360 px, including safe-area insets.
- Added **HOW IT WORKS**, a judge-facing overlay explaining dump → four agents → map → action plan, with keyboard shortcuts and a local-key privacy note.

## Phase 4 - Calm onboarding and map simplification

- Rebuilt the landing as a single promise: **"Turn the chaos in your head into a plan."**, one short subline, and two actions: **Get started** and **Watch how it works**. The old input panel, terminal, HUD, and map are hidden until a map exists.
- Added a full-screen 3-step setup wizard: bring a calendar (`.ics` import, sample calendar, or skip), brain dump (one textarea with an example placeholder), then map it (saved Gemini key or an inline key field plus a demo option).
- Added a roughly 25-second motion tour over demo data: typed dump, calendar connection, four agent stages, graph growth, node plan, step check and node burst, then the focus path. It has progress dots, Skip, Replay, and a **Your turn** call to action.
- Replaced the visible priority, pipeline, and export controls with a compact icon toolbar and tooltips. Settings stays in the toolbar. Keyboard shortcuts still work and now sync the toolbar state.
- Simplified the map: shorter graph labels, sentence-case priority bands (**Do now**, **Schedule**, **Delegate**, **Drop**), and a leaner inspector with title, one-line reason, steps, and Execute / Done.
- Added three first-map coach marks, persisted in `localStorage` (`synapse.coach.v1`) so they appear once.
- Copy pass: shorter, plainer language and no em dashes in visible UI strings. The offline demo, local-only key handling, and every existing element ID still work.

## Verification

- Static only, per the final testing constraint: no browser/CDP/headless run.
- Main inline script parses cleanly with `vm.Script` (4,274 lines); CSS braces balanced (727/727); no duplicate element IDs; all required IDs present exactly once.
- `console.` count: 0. Hard-coded API-key pattern count: 0. `openai` references: 0. API key never placed in a URL.
- External script tags remain the approved CDN set only: Tailwind, Three.js, 3d-force-graph, GSAP, Vanta, Lenis.
- Demo path audited at source level: `runAgentPipeline({demo:true})` returns the cached map and simulated stage timings before any network call; the sample calendar and cached plans require no key.

## Known risks

- Runtime behavior, live Gemini calls, WebAudio levels, label placement, the new wizard/tour timing, and mobile layout were not exercised in a real browser in this cycle; the final Chrome pass is manual.
- Calendar scheduling is deterministic and client-side; unusual all-day or cross-midnight events may produce conservative busy blocks.
- A restored session older than seven days may contain focus blocks outside the current timestrip window.
