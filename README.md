# SYNAPSE

**Live for judges:** https://deebee08.github.io/synapse/

SYNAPSE turns a messy brain dump into a live 3D neural map of tasks, people, and deadlines — then into a plan you can run. A four-agent Gemini pipeline extracts threads, links dependencies, ranks priorities, and schedules a focus path around your real calendar.

Built as a single `index.html` at the Berkeley AI Builders Hackathon (Dec 4, 2026), then upgraded for the final submission without changing the core concept.

## What it does

- **Calm onboarding** - one promise, a three-step setup wizard, and a roughly 25-second motion tour, with secondary map controls in a compact icon toolbar.
- **Four visible agents** — EXTRACTOR → LINKER → PRIORITIZER → PLANNER. Each stage is its own strict-JSON Gemini call with validation, one corrective retry, and a cached/local fallback.
- **UNDER THE HOOD** — a HUD panel that lights up each agent, streams a short output summary, and records per-stage timing.
- **3D neural map** — glow-coded node types, priority rings, critical halos, animated growth, camera fly-to, and label collision avoidance.
- **Per-node action plans** — steps, time estimates, and an Execute action that drafts step one.
- **Focus path** — an ordered sequence across the graph, with a cinematic focus run and a synth insight overlay.
- **Priority view** — four bands (Do now / Schedule / Delegate / Drop) plus a live TOP 5.
- **Calendar-aware scheduling** — import a Google Calendar `.ics`, see seven days of busy blocks in the timestrip, and let the planner slot focus tasks into real free time.
- **Export to Google Calendar** — download the scheduled focus plan as a `.ics`.
- **BRAIN LOAD gauge** — total urgency in the HUD, draining as tasks are completed.
- **Resume** — maps, plans, checked steps, completions, schedule, calendar, and progress persist in `localStorage`.
- **Presentation** — cinematic boot, synthesized sound with mute, responsive phone layout, and a judge-facing HOW IT WORKS overlay.

## Run

1. Open `index.html` in Chrome. There is no build step, server, or package install.
2. Press **TRY THE DEMO** for the cached sample map, sample calendar, and cached plans. No API key and no AI network calls are required.
3. For live AI, open the settings gear, paste a Google AI Studio Gemini key, and press **MAP MY BRAIN**. The app calls `gemini-2.0-flash`.
4. Optionally import a `.ics` file or use the sample calendar before mapping.
5. After the map renders, press **EXPORT .ICS** to take the focus plan into Google Calendar.

The demo path is intentionally independent of the live API: with no key, an offline connection to Gemini, or a failing call, the app still runs four simulated stages and renders the cached map and plans. The CDN libraries (Three.js, 3d-force-graph, GSAP, Vanta, Lenis, Tailwind) must be reachable on first load or already cached by the browser.

### Keyboard

| Key | Action |
| --- | --- |
| `⌘/Ctrl + Enter` | Map the current dump |
| `P` | Toggle priority view |
| `F` | Replay focus path |
| `U` | Toggle UNDER THE HOOD |
| `Esc` | Close the top overlay |

## Privacy

- The Gemini key is entered by the user at runtime and stored only in `localStorage` (`synapse.config.v1`).
- It is never written into `index.html`, a URL query parameter, a log, or a committed file.
- Live requests send it in the `x-goog-api-key` header to `generativelanguage.googleapis.com` only.
- With no key, the app makes no AI network calls. There is no backend and no analytics.

## Screenshots

Drop final captures into `docs/screenshots/` using these names:

| View | File |
| --- | --- |
| Cinematic intro + LIVE/DEMO badge | `docs/screenshots/01-intro.png` |
| 3D neural map + BRAIN LOAD + timestrip | `docs/screenshots/02-map.png` |
| UNDER THE HOOD four-agent run | `docs/screenshots/03-pipeline.png` |
| Node inspector + action plan + EXECUTE | `docs/screenshots/04-plan.png` |
| HOW IT WORKS overlay | `docs/screenshots/05-how-it-works.png` |
| Phone layout | `docs/screenshots/06-mobile.png` |

## Tech stack

- [3d-force-graph](https://github.com/vasturiano/3d-force-graph) + [Three.js](https://threejs.org/)
- [GSAP](https://gsap.com/)
- [Vanta](https://www.vantajs.com/)
- [Lenis](https://lenis.darkroom.engineering/)
- [Tailwind CSS](https://tailwindcss.com/) via CDN
- Google Gemini REST API (`gemini-2.0-flash`)
- WebAudio for synthesized cues — no audio files

Everything ships in one `index.html`; changes since the hackathon baseline are listed in [CHANGELOG.md](CHANGELOG.md).

## Built with Qoder

SYNAPSE Studio is an agent team working inside Qoder. Each member owned a separate surface of the single file, and the Architect sequenced edits so they never collided:

- **SYNAPSE Architect** — scoped every upgrade, partitioned the file, reviewed all diffs against the feature-protection list, ran the release gate, and owns the final ship/no-ship call.
- **SYNAPSE UI Polisher** — mission-control HUD, 3D graph aesthetics, cinematic intro, GSAP motion, label decluttering, sound and mute, responsive phone layout, and the HOW IT WORKS overlay. Never touched the AI pipeline or demo cache.
- **SYNAPSE AI Engineer** — Gemini key handling and `localStorage` privacy, four-stage prompts and JSON schemas, validation, retries, cached fallbacks, calendar scheduling, `.ics` export, BRAIN LOAD, and session persistence. No visual restyling.
- **SYNAPSE QA Reviewer** — read-only quality gate: flow testing, console/network checks, exact repro steps, and regression verification. The final cycle used static checks only because the in-app browser was unavailable; the manual Chrome pass remains with the team.

Built in Qoder at the Berkeley AI Builders Hackathon, Dec 4 2026. Upgraded for final submission Dec 8 2026.
