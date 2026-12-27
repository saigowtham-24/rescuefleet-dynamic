# Requirements — RescueFleet Dynamic

## System requirements (to run / demo)
- Any modern browser (Chrome/Edge/Firefox/Safari) for the simulator,
  typed prompt, buttons, map, FPV video, scores and battery report.
- **Voice recognition:** Chrome (desktop/Android) + microphone permission +
  internet (Web Speech API). Everything voice does, typing also does.
- **Voice announcements / alert sounds:** browser speech synthesis + Web
  Audio; mute toggle provided. First click/keypress may be needed before
  audio is allowed by the browser.
- No backend, no database, no API keys, no build step, no package installs.
  There is intentionally **no `requirements.txt` / `package.json`** — the
  app is a single dependency-free `index.html` (see
  `docs/ARCHITECTURE-AND-BACKEND.md` for when that would change).
- Local run: open `index.html`, or `python3 -m http.server 8000`
  (`2d.html` / `3d.html` / `video.html` open the 2D, 3D and video views).
- Public live links (anyone can access): main
  https://saigowtham-24.github.io/rescuefleet-dynamic/ · 2D
  https://saigowtham-24.github.io/rescuefleet-dynamic/2d.html · 3D
  https://saigowtham-24.github.io/rescuefleet-dynamic/3d.html · video
  https://saigowtham-24.github.io/rescuefleet-dynamic/video.html
- Deploy: GitHub Pages, deploy from branch `main` / `(root)`.

## Functional requirements
1. Virtual 2D grid flood environment with base, no-fly zones, judge blocks.
2. User-commanded fleet size 3–12; heterogeneous drones (sensor, speed,
   battery, drain, range, altitude) generated and used in decisions.
3. Tasks with place, people, priority P1–P5, required sensor; added by
   voice, typed prompt, example chips, or map click.
4. Real planner: A* routing + genetic algorithm + local search;
   multi-objective score (lives/coverage/time/energy/safety/priority).
5. Live re-planning on: add task, priority change, blockage, storm/wind,
   battery cut, drone failure/recovery, fleet resize — each with
   before→after comparison (time, coverage, energy, violations, lives).
6. Live failure reassignment with plain-language explanations and AT RISK
   flagging for infeasible tasks.
7. Greedy nearest-task baseline on the identical scenario + improvement %.
8. Pareto plan modes: Max Lives / Fastest / Safest.
9. Monte Carlo robustness: median + worst-decile over simulated futures.
10. Conflict detection (separation, route overlap) with resolution shown.
11. Battery model with ≥8% return reserve; live bars; completion report
    (start → used → after tasks → after return, SAFE/WARNING/CRITICAL).
12. FPV drone-camera video panel synced to the selected drone.
13. Voice input, spoken announcements, audio alerts, mute; typed fallback.
14. Event log, mission clock, play/pause/speed, randomize, reset, help.

## Non-functional requirements
- Re-plan runtime displayed; target < 1 s (typically ~200 ms) so judging
  feels interactive even at 12 drones.
- Single shared state: map, video, fleet, scores, conflicts and report can
  never disagree.
- No fake numbers: every metric computed from current state and physics.
- Graceful failure: unparseable command → helpful example; mic denied →
  typed prompt; infeasible task → AT RISK with reason, never dropped.
- Offline-capable after load (except voice recognition); zero external
  requests, so venue internet failure does not kill the demo.
- Readable at demo distance: large numbers, colour = status, plain words.

## limitations traceability
| # | Requirement | Where |
|---|---|---|
| 01 | Virtual 2D/grid, no hardware | `index.html` 2D grid + 3D city + video; docs/LIMITATIONS.md |
| 02 | Drones/tasks/battery/zones/priorities | Fleet + task panels, battery model, zones |
| 03 | Real assignment + routing | A* + genetic + local search (README algorithms) |
| 04 | Judge changes + re-plan | Command bar, judge controls, before/after |
| 05 | Routes/assignments/conflicts/scores, plan comparison | Map, task board, conflicts, Pareto, deltas |
| 06 | Heterogeneous drones in decisions | Sensor/speed/battery/range/altitude scoring |
| 07 | Simple baseline comparison | Greedy nearest-task, improvement % |
| 08 | Conflicts reported + resolved | Separation/overlap list with resolutions |
| 09 | Runtime reported, interactive | Planner ms per re-plan, ~200 ms typical |
