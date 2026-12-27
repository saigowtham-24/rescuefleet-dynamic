# RescueFleet Dynamic — Full Feature Plan
### Multi-Objective Autonomous Drone Fleet Mission Planning Simulator

**One-line idea:** One live simulation engine drives the 2D map, 3D view, drone-camera video, scores and voice announcements — so when a judge changes anything (by voice, prompt, or click), every screen updates together and the fleet visibly re-plans.

**Why change the current version:** The existing 2D planner has a real brain (A* routing, genetic-algorithm assignment, greedy baseline, Pareto plans, Monte Carlo, conflict detection, battery reserve). But the 3D page is a separate hardcoded scene (fixed 5 drones / 10 tasks), drone count cannot be changed, tasks cannot be added by prompt, there is no voice/audio, and drone failure exists only as a probability inside Monte Carlo — there is no live "drone failed → its tasks move to another drone" moment.

---

## 1. Core architecture (the most important decision)

```
                 ┌─────────────────────────────────────────────┐
  Voice ───────► │                                             │
  Prompt text ─► │   COMMAND PARSER  →  SIMULATION STATE       │
  Clicks ──────► │   (one single source of truth)              │
                 │        │                                    │
                 │        ▼                                    │
                 │   PLANNER ENGINE                            │
                 │   A* routes · Genetic assignment ·          │
                 │   Greedy baseline · Pareto · Monte Carlo ·  │
                 │   Conflict detection · Battery model        │
                 └───────┬──────────┬──────────┬───────────────┘
                         ▼          ▼          ▼
                      2D map     3D view    Scores / report
                         └──────────┴──────────┘
                                    ▼
                    Voice announcements + audio alerts
                    Drone-camera (FPV) video panel
```

Rule: **no screen keeps its own copy of drones/tasks.** Every view renders from the same state. This single rule fixes the "static" feeling.

Tech: plain HTML/CSS/JS, Canvas for the 2D map, isometric Canvas for the 3D city view (no CDN), Web Speech API for voice in/out, Web Audio for alert sounds. No backend, no API keys, works on GitHub Pages, works offline after load (except voice recognition, which needs Chrome + internet — typed prompt is always the fallback).

---

## 2. Feature list

### A. User-controlled fleet (your requirement: "no. of drones is user command")
- Command or slider: **"Use 8 drones"** (range 3–12).
- Each drone is generated different: name (Alpha, Bravo…), sensor (thermal / camera / LiDAR / medical-lift), speed, starting battery %, range, drain rate, altitude layer (60–100 m), color.
- Fleet panel shows every drone live: status (idle / en route / scanning / returning / failed / landed), current task, ETA, battery bar draining in real time.
- Changing fleet size mid-demo re-plans instantly and shows before/after.

### B. Tasks by prompt (your requirement: "tasks also use prompt")
- Natural prompt examples the parser must understand:
  - "Add urgent task at school, 18 people, priority 5, needs thermal"
  - "Add task at hospital, 6 people" (defaults: priority 3, sensor auto)
  - "Add 3 random tasks"
  - "Remove task 4" / "Increase priority of hospital task"
  - "Block the north route" / "Add no-fly zone near the bridge"
  - "Storm" / "Wind 35"
  - "Cut drone 2 battery to 30 percent"
  - "Fail drone 3" / "Recover drone 3"
  - "Use 8 drones" / "Start mission" / "Pause" / "Reset"
- Parser: keyword + number + place-name matching (offline, no AI API needed, instant). Every command echoes back what it understood: *"Added: School — 18 people, P5, thermal. Re-planning…"* If it cannot parse, it says so and suggests an example — never silently does nothing.
- Map click and form entry still work as backup (judges who prefer clicking).

### C. Voice + audio (your requirement)
- **Voice in:** microphone button (Web Speech API, Chrome). Speak a command, see the transcript, it executes like a typed prompt.
- **Voice out:** spoken announcements for big events only — mission start, urgent task added, drone failed + reassignment result, mission complete with battery summary. Mute toggle always visible.
- **Audio alerts:** short beeps/siren chirp for SOS and failure (Web Audio, generated — no sound files needed). Volume/mute control.
- Fallback: if mic is denied or browser unsupported, show a clear message and keep typed prompt fully working. The demo must never depend on voice succeeding.

### D. Video (your requirement)
- **Drone-camera FPV panel:** a live simulated camera view from the selected drone (3D camera mounted on it), with HUD overlay: drone name, altitude, speed, battery %, target task, distance to target. Click any drone to switch its feed. This is the "video" judges watch.
- Optional stretch (only if time): webcam snapshot to drop an SOS pin, or gesture commands. **Recommendation: skip gestures** — unreliable under demo pressure; voice + prompt + click is already three input modes.

### E. Drone failure + reassignment (your main requirement)
Live, visible, step-by-step — this is the demo's hero moment:
1. Judge says/clicks **"Fail drone 3"** (or battery hits critical, or random failure toggle).
2. Drone 3 stops, turns grey/red, drops to a "failed" marker; alert sound + voice: *"Drone 3 has failed."*
3. Its **completed tasks stay completed**. Its current + pending tasks return to the unassigned pool, shown flashing.
4. Planner re-runs **from current reality**: each surviving drone's current position, remaining battery, current task progress — not from base.
5. Each orphaned task is scored against every surviving drone: sensor match, ETA, battery feasibility **including return-to-base reserve (≥8%)**, priority urgency. Best feasible drone wins; genetic optimizer re-balances the whole fleet so one drone doesn't get overloaded.
6. Routes redraw with animation; event log explains in plain words: *"Hospital task → Drone 5 (thermal match, ETA 4.2 min, lands with 31% battery). School task → Drone 1…"*
7. Before/after panel: completion time, coverage, energy, expected lives — before failure vs after reassignment.
8. If **no drone can safely take a task**, it is marked **AT RISK / UNCOVERED** in red with the reason ("no thermal drone with enough battery") — never silently dropped. Judge can then add a drone by voice and watch it get covered.
9. "Recover drone 3" brings it back and re-plans again.

### F. Battery after completion (your requirement)
- Live battery bars during flight (drain based on distance + wind + sensor/service time, not just elapsed time).
- **Mission report card at completion**, per drone: start % → used % → % after last task → **% after returning to base**, distance flown, tasks done, status SAFE / WARNING / CRITICAL.
- Fleet summary: average battery left, lowest reserve, total energy, coverage %, completion time.
- Battery is a hard constraint during planning: a drone is never assigned a task it cannot finish and still return with the reserve floor. Cutting a battery live forces visible reassignment (same flow as failure).

### G. Planner brain (keep from current version, feed it live state)
- **A\*** routing on the grid around no-fly zones and judge-added blocks.
- **Genetic algorithm + local search** over assignments and task order; objective balances priority/people/sensor match/survivability vs time, energy, conflict penalties.
- **Greedy nearest-task baseline** computed on the *same* live scenario; improvement % shown ("+18% expected lives vs greedy").
- **Pareto plans:** Max Lives / Fastest / Safest — judge can switch and see trade-offs.
- **Monte Carlo futures** (wind shock + failure chance): median and worst-decile outcomes.
- **Conflicts:** separation (<300 m) and route-overlap detection, each listed with its resolution (altitude layer, launch stagger, re-route). Zero unresolved, or honestly flagged.
- **Runtime** displayed every re-plan (target < 1 s; show actual ms).

### H. Judge controls + before/after (problem-statement requirement)
- One panel, big buttons: Add urgent SOS · Block route · Storm shock · Cut battery · Fail drone · Change priority · Add drone.
- Every judge action captures a **before snapshot**, re-plans, and shows a **before → after delta table**: completion time, coverage, energy use, constraint violations, expected lives, runtime.
- Event log timeline of everything that happened, in plain language.

### I. Scenario controls
- Preset scenarios: Normal flood · Urgent SOS mid-mission · Storm + blocked route · Drone failure.
- Randomize scenario button (new task positions/people/priorities) — proves it's not memorized/static.
- Reset button restores the starting scenario.

---

## 3. How each problem-statement point is covered

| # | Requirement | How this plan covers it |
|---|---|---|
| 01 | Virtual 2D/grid environment | 2D grid planner + synced 3D city, no hardware |
| 02 | Drones, tasks, battery, no-fly, priorities | User-set fleet, prompt tasks, battery model, zones, P1–P5 |
| 03 | Real assignment + routing method | A* + genetic algorithm + local search, Monte Carlo, Pareto |
| 04 | Judge changes + re-planning | Voice/prompt/click: add task, priority, block, battery cut, fail drone |
| 05 | Routes, assignments, conflicts, scores; compare plans | Live map + tables + before/after + Pareto comparison |
| 06 | Heterogeneous drones used in decisions | Sensor/speed/range/battery differ and drive scoring |
| 07 | Baseline comparison | Greedy nearest-task on identical live scenario, % improvement |
| 08 | Conflict detection + resolution shown | Separation/overlap list with resolution per conflict |
| 09 | Runtime reported, interactive re-plan | ms shown per re-plan, target < 1 s |

Plus your additions: voice in, voice/audio out, FPV video, user-chosen drone count, prompt tasks, live failure reassignment, battery-after-completion report.

---

## 4. Screen layout (single page, no switching needed during demo)

- **Top bar:** title, mission clock, coverage %, wind, re-plan runtime, mute + mic buttons.
- **Left:** command bar (type or speak) with example chips; judge controls; event log.
- **Center:** 2D map (routes, zones, tasks) with 3D toggle — or split view if screen allows.
- **Right:** fleet panel (live battery/status), FPV video panel, scores + before/after, conflicts list.
- **Bottom / popup at end:** mission report card with battery-after-completion per drone.

Design rule: a judge should understand the screen in 5 seconds — big numbers, plain words, color = status.

---

## 5. Build order (so something demoable exists at every step)

1. **Phase 1 — One engine:** merge 2D planner state as the single source of truth; make 3D render from it. User-set drone count. *(Fixes "static".)*
2. **Phase 2 — Failure + battery report:** Fail/Recover drone with step-by-step reassignment + event log + before/after; mission report card. *(Your hero feature.)*
3. **Phase 3 — Prompt commands:** command parser for all commands above + example chips.
4. **Phase 4 — Voice + audio:** mic input, spoken announcements, alert sounds, mute/fallback handling.
5. **Phase 5 — Video FPV + polish:** drone-camera panel with HUD, animations, scenario presets, randomize.
6. **Phase 6 — Demo hardening:** test scenarios, offline check, screen-recorded backup demo, README + pitch numbers updated from the live app.

Reuse from teammate's repo: A*, genetic optimizer, greedy baseline, Pareto, Monte Carlo, conflict logic, battery-reserve model, 3D city scene. Rewrite: state management (single engine), 3D data binding, command layer, failure flow, report card.

---

## 6. Judge demo script (≈3 minutes)

1. "Use **6 drones**" (voice or type) → fleet appears, plan computes, routes draw. Point at runtime + greedy improvement %.
2. "Add urgent task at school, 18 people, priority 5, thermal" → thermal drone gets it, before/after updates, system announces it.
3. Judge blocks a route / "Storm" → routes redraw around the block, conflicts listed with resolutions.
4. **Hero moment:** "Fail drone 3" mid-flight → alert, its tasks flash, reassignment explained in the log, new routes, before/after. Voice announces the result.
5. Switch FPV video to the drone now carrying the urgent task.
6. Mission completes → report card: every drone's battery after return, coverage, time. Close: *"We don't send the nearest drone — and when one fails, the fleet heals itself in under a second."*

---

## 7. Risks and fallbacks

- **Voice recognition** needs Chrome + mic permission + internet. Fallback: typed prompt does everything; never let the demo depend on voice.
- **Judge adds impossible task** (inside no-fly zone / no feasible drone): show AT RISK with reason — that's a feature, not a bug; then "add a drone" fixes it live.
- **Performance with 12 drones / many tasks:** cap genetic generations by fleet size; show runtime honestly.
- **Venue internet dies:** everything except voice recognition runs offline; keep a screen-recorded backup.

## 8. Acceptance checklist (done = all true)

- [ ] Drone count changeable by voice, prompt, and slider; re-plans live
- [ ] Task added by spoken and typed prompt, correctly parsed and echoed
- [ ] Failing any drone reassigns its unfinished tasks with a plain-language explanation
- [ ] Uncoverable task is flagged AT RISK with a reason, not dropped
- [ ] Battery % after completion + after return shown per drone in the report
- [ ] 2D, 3D, FPV, scores always agree (same state)
- [ ] Before/after shown for every judge change; greedy comparison + runtime visible
- [ ] Conflicts listed with resolutions; mute works; typed fallback works with mic denied
