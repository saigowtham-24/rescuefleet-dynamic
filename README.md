# RescueFleet Dynamic — Drone Fleet Mission Planning Simulator

**Multi-Objective Autonomous Drone Fleet Mission Planning Simulator**

After a flood, a heterogeneous drone fleet must assess and assist people at many
locations. RescueFleet Dynamic assigns drones to tasks and routes them while
balancing competing objectives — expected lives, completion time, battery use,
safety separation and mission priority — and **re-plans live** when conditions
change: a judge adds an urgent SOS, blocks a route, raises the wind, cuts a
battery, or **fails a drone mid-mission and watches its tasks move to other
drones with a plain-language explanation**.

> "We don't send the nearest drone. And when one fails, the fleet heals itself
> in under a second."

## Live links (public — anyone can access, no login)
- **Main command center:** https://saigowtham-24.github.io/rescuefleet-dynamic/
- **2D planner:** https://saigowtham-24.github.io/rescuefleet-dynamic/2d.html
- **3D city view:** https://saigowtham-24.github.io/rescuefleet-dynamic/3d.html
- **Drone-camera video:** https://saigowtham-24.github.io/rescuefleet-dynamic/video.html

The 2D map, 3D flooded-city view and drone-camera video are three views of
the **same live mission** — switch with the 2D Map / 3D City toggle, or open
a direct link above. A task added, route blocked or drone failed in any view
updates every view together.

Everything runs from **one shared simulation state**: the 2D map, the 3D
city view, the drone camera (FPV video) panel, fleet panel, scores, conflicts, task board and
battery report always agree, because they all render the same state. No
backend, no build step, no API keys, no external dependencies — it works
offline and on GitHub Pages. (Voice *recognition* is the only feature that
needs Chrome + microphone + internet; typed commands do everything voice does.)

## Challenge → previous systems → how this overcomes them
Manual/nearest-drone dispatch ignores sensor match, battery reserve and
priority decay; static pre-planned routes break when conditions change; and
our previous team version, despite a strong 2D planner brain, had a separate
hardcoded 3D scene disconnected from the planner, a fixed fleet of 5,
form-only task entry, no voice/audio, failure only as a Monte Carlo
probability, and no battery-after-completion report. RescueFleet Dynamic
overcomes each: one shared live state for map/video/scores, user-commanded
fleet (3–12), voice + prompt + click input with spoken feedback, live
mid-mission failure reassignment with explanations, battery as a hard
constraint with a completion report, and before→after proof for every judge
change. Full analysis: [docs/PREVIOUS-SYSTEMS.md](docs/PREVIOUS-SYSTEMS.md).

## Is a backend required?
**No.** This is a fully virtual simulator; the whole optimisation runs in
the browser in ~200 ms, deploys as a static GitHub Pages site, and works
offline after load (voice recognition excepted). A backend becomes
necessary only for real drone telemetry, multi-operator sharing,
persistence, real video, or city-scale optimisation — the future stack
(Node/FastAPI + WebSockets + MQTT + Postgres) and migration path are in
[docs/ARCHITECTURE-AND-BACKEND.md](docs/ARCHITECTURE-AND-BACKEND.md).

## Provided limitations
The organisers' nine limitations — virtual grid environment; drones/tasks/
battery/no-fly/priorities; real assignment + routing method; judge-triggered
re-planning; routes/assignments/conflicts/scores with plan comparison;
heterogeneous drones used in decisions; greedy baseline comparison; conflict
detection with resolutions; reported interactive runtime — are each addressed
and demonstrable live. Full point-by-point mapping:
[docs/LIMITATIONS.md](docs/LIMITATIONS.md).

## Repository structure
```
index.html        the entire app (2D map + 3D city + FPV video, inline CSS/JS, zero dependencies)
2d.html           public entry page → opens the app in 2D planner view
3d.html           public entry page → opens the app in 3D city view
video.html        public entry page → opens the app on the drone-camera video
README.md         this file
REQUIREMENTS.md   functional/non-functional requirements + limitations traceability
docs/
  LIMITATIONS.md                   provided limitations 01–09, each addressed
  PREVIOUS-SYSTEMS.md              prior approaches, how we overcome them
  HOW-IT-WORKS.md                  step-by-step inputs, pipeline, failure flow
  ARCHITECTURE-AND-BACKEND.md      architecture + backend decision/future stack
  FEATURE-PLAN.md                  full feature plan
  DEMO-AND-JUDGE-QA.md             3-minute demo script + judge Q&A
```

## Run it

- **Live:** open any public link above (main / 2D / 3D / video).
- **Locally:** open `index.html` in any modern browser, or serve the folder:
  `python3 -m http.server 8000` then visit `http://localhost:8000`
  (add `?view=3d` for the 3D city, `?video=1` for the camera feed, or open
  `2d.html` / `3d.html` / `video.html`).

## Deploy on GitHub Pages

1. Push this folder's contents (`index.html`, `2d.html`, `3d.html`,
   `video.html`, `README.md`, `REQUIREMENTS.md`, `docs/`) to a GitHub repo,
   e.g. `rescuefleet-dynamic`, on the `main` branch.
2. Repo → **Settings → Pages → Build and deployment → Source: Deploy from a
   branch → Branch: `main` / `(root)` → Save.**
3. After ~1 minute the app is live at
   `https://<username>.github.io/rescuefleet-dynamic/`.

## How to drive it (voice, prompt, or click)

Type in the command bar, tap 🎤 **Speak** (Chrome), tap an example chip, or use
the judge-control buttons and map clicks. Every command echoes what it
understood; unparseable commands get a helpful example, never silence.

| Command | What happens |
|---|---|
| `use 8 drones` | Fleet resized (3–12), heterogeneous drones generated, re-planned |
| `add urgent task at school, 18 people, priority 5, needs thermal` | Task added at a known place, best drone assigned, announced |
| `add task at hospital, 6 people` | Defaults: priority 3, sensor auto |
| `add 3 random tasks` | Random SOS reports added and planned |
| `remove task 4` / `increase priority of hospital task` | Task board updates, re-plan |
| `block the north route` / `no-fly zone near bridge` | A* re-routes around the blockage |
| `storm` / `wind 35` | Wind changes ETAs, drain and Monte Carlo futures |
| `cut drone 2 battery to 30 percent` | Tasks move if the reserve would break |
| **`fail drone 3`** | **Hero feature — see below** |
| `recover drone 3` | Drone returns (battery at least 35%), fleet re-balances |
| `safest` / `fastest` / `max lives` | Pareto plan modes (objective weight presets) |
| `start mission` / `pause` / `reset` / `help` | Mission control |

Known places: school, hospital, bridge, market, temple, clinic, beach,
station, apartments, depot, colony, boats, rooftop, causeway. Unknown place
names still work — they get a deterministic map location.

### The failure-reassignment flow

1. `fail drone 3` (or the 💥 button) mid-mission: alert sound + spoken
   announcement, drone stops and greys out on the map, its camera feed shows
   SIGNAL LOST.
2. Its **completed tasks stay done**; unfinished tasks return to the pool.
3. The planner re-runs from every surviving drone's **current position and
   remaining battery**, respecting sensor match and the ≥8% return-to-base
   reserve.
4. The event log explains each move: *"Hospital task → Echo (thermal sensor
   match, ETA T+6.2 min, lands with 31% battery)."*
5. If no drone can safely take a task it is flagged **AT RISK** in red with
   the reason (e.g. "every drone would break the 8% reserve") — never
   silently dropped. Say `add drone` and watch it get covered.
6. Before → After table shows lives / coverage / time / energy / violations.

### Battery after completion

Live battery bars drain by distance + wind + service time. The mission report
shows per drone: **start % → used % → % after tasks → % after returning to
base**, tasks done, km flown, and SAFE / WARNING / CRITICAL status, plus fleet
average and lowest reserve. Battery is a hard planning constraint: no drone is
assigned work it cannot finish and still land with the 8% reserve.

## How the provided limitations are addressed

| # | Requirement | Implementation |
|---|---|---|
| 01 | Virtual 2D/grid environment | 64×42 grid flood map (canvas), no hardware |
| 02 | Drones, tasks, battery, no-fly zones, priorities | User-set fleet 3–12, prompt/map tasks, battery model, zones + judge blocks, P1–P5 |
| 03 | Real assignment + routing method | A* routing + genetic algorithm + local search (below) |
| 04 | Judge changes + re-planning | Voice/prompt/click: add task, priority, block, battery cut, storm, fail/recover drone |
| 05 | Routes, assignments, conflicts, scores; compare plans | Live routes, task board, objective scores, Pareto modes, before/after deltas |
| 06 | Heterogeneous drones used in decisions | Thermal/camera/LiDAR/medical sensors, speed, battery, drain, range, altitude all enter scoring |
| 07 | Baseline comparison | Greedy nearest-task baseline on the identical live scenario, improvement % shown |
| 08 | Conflicts detected + resolution shown | Separation (<300 m) and route-overlap sampling, each listed with its resolution |
| 09 | Runtime reported, interactive | Planner ms displayed every re-plan (typically well under 1 s) |

## Algorithms (explain these to judges)

- **A\*** search on the 64×42 grid (8-connected, no corner-cutting) routes
  around no-fly zones and judge-added blocks. Paths are cached per blockage
  version.
- **Genetic algorithm** over assignments + task order (population 48, up to 58
  generations, tournament selection, crossover, mutation, elitism), seeded
  with a sensor-aware heuristic, followed by **local search** (move each task
  to every other drone, keep improvements).
- **Objective:** expected lives — people × priority weight × sensor match
  (1.0 match / 0.72 mismatch) × survivability decay `exp(-arrival/τ)` — minus
  completion-time, energy and uncovered-task penalties. **Pareto modes**
  (Max Lives / Fastest / Safest) are weight presets over the same objective,
  so judges see trade-offs, not one black-box answer.
- **Hard constraints:** a task is only kept in a drone's sequence if the drone
  can still return to base with ≥8% battery and stay within range; otherwise
  the task is pruned and reported AT RISK with a reason.
- **Greedy baseline:** each drone repeatedly takes its nearest feasible task;
  evaluated with identical physics so the improvement % is honest.
- **Monte Carlo:** 120 futures per re-plan with wind shocks, speed noise and
  5% per-drone failure; median and worst-decile expected lives reported.
- **Conflicts:** plan timelines sampled every 15 s of mission time; pairs
  within 300 m and shared route cells are listed, resolved by altitude layers
  (60–100 m) and launch stagger.

## Demo script (≈3 minutes)

1. Say/type **"use 6 drones"**, press **▶ Start mission**. Point at planner
   runtime and the **vs Greedy** improvement.
2. **"Add urgent task at school, 18 people, priority 5, needs thermal"** —
   thermal drone assigned, announcement plays, before/after updates.
3. Judge clicks **⛔ Block route** on the map (or say "storm") — routes redraw
   around the blockage; conflicts list shows resolutions.
4. **Hero moment:** mid-flight, **"fail drone 3"** — alert, camera signal
   lost, its tasks flash to other drones, event log explains each
   reassignment, before/after shows the cost.
5. Click the drone now carrying the urgent task — watch its **camera feed**.
6. Mission completes → **battery report**: every drone's % after return,
   coverage, completion time. Close with the line at the top.

## Honest limitations

- Simulation only: survivability decay, drain rates and the 5% failure chance
  are stated modelling assumptions, not measured data. No real drone, weather
  or map API.
- Voice recognition uses the browser Web Speech API (Chrome + mic + internet);
  the typed prompt and buttons are the guaranteed fallback.
- The FPV panel is a simulated pseudo-3D camera rendered from the same state,
  not a real video stream.
- Conflict resolution uses altitude layers + launch stagger rather than a full
  UTM deconfliction loop.
- Scenario data is synthetic; place names are illustrative.

## Files

- `index.html` — the entire app: 2D planner + 3D city view + drone-camera
  video, one shared state (inline CSS/JS, zero dependencies).
- `2d.html` / `3d.html` / `video.html` — public entry pages that open the app
  in the 2D, 3D and video views respectively.
- `README.md` — this file. `REQUIREMENTS.md` and `docs/` — requirements,
  provided limitations, architecture, how-it-works, demo and judge Q&A.
