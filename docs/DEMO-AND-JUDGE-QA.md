# Demo Script and Judge Q&A

Live: https://saigowtham-24.github.io/rescuefleet-dynamic/
2D planner: https://saigowtham-24.github.io/rescuefleet-dynamic/2d.html
3D city view: https://saigowtham-24.github.io/rescuefleet-dynamic/3d.html
Drone-camera video: https://saigowtham-24.github.io/rescuefleet-dynamic/video.html

## 3-minute demo
1. Say/type **"use 6 drones"**, press **▶ Start mission**. Point at planner
   runtime (~200 ms) and the **vs Greedy** improvement.
2. **"Add urgent task at school, 18 people, priority 5, needs thermal"** —
   thermal drone assigned, announcement plays, before/after updates.
3. Judge blocks a route on the map (or say **"storm"**) — A* re-routes
   around it; conflicts list shows each resolution.
4. **Hero moment:** mid-flight, **"fail drone 3"** — alert, SIGNAL LOST
   camera, pending tasks reassigned with spoken + logged explanations,
   before/after shows the cost. Optionally **"recover drone 3"**.
5. Click the drone carrying the urgent task — watch its **camera feed**.
6. Mission completes → **battery report** per drone after return, coverage,
   completion time. Close: "We don't send the nearest drone. And when one
   fails, the fleet heals itself in under a second."

Backup: typed commands do everything voice does; the file also runs
offline/locally if venue internet dies. Screen-record the demo in advance.

## Likely judge questions, short answers
- **Is this a real algorithm or hard-coded?** Real: A* routing on the grid,
  genetic algorithm (population 48, up to 58 generations) + local search
  over assignments/order, greedy baseline and Monte Carlo computed live on
  the current scenario. Change anything and every number recomputes.
- **Why not just send the nearest drone?** Greedy is our baseline — it
  ignores sensor match, battery reserve, priority decay and future tasks.
  The improvement % on screen is measured against it on identical physics.
- **How do you know a drone failed?** In the simulator, failure is an event
  injected by command/button, flipping the drone to FAILED (stopped, grey,
  SIGNAL LOST). In a real fleet the same status change comes from telemetry
  heartbeat loss or a fault code; the planner reaction is identical.
- **What happens to its tasks?** Completed stay done; pending return to the
  pool and are re-planned from surviving drones' current positions and
  batteries, respecting sensor match and the 8% return reserve. Each move
  is explained in the log; infeasible tasks are flagged AT RISK with a
  reason instead of being dropped.
- **What if no drone can take a task?** It shows AT RISK in red with the
  reason (e.g. reserve would break). Say "add drone" and it gets covered —
  try it live.
- **How is battery handled?** Drain from distance + wind + service time;
  hard constraint that every drone lands with ≥8% reserve; completion
  report shows start → used → after tasks → after return per drone.
- **How are conflicts resolved?** Timelines sampled every 15 s; separation
  (<300 m) and route overlaps listed, resolved by altitude layers
  (60–100 m) + launch stagger. Honest limit: not a full UTM loop.
- **Why three plans (Max Lives/Fastest/Safest)?** Objectives compete; Pareto
  weight presets let judges see the trade-off instead of one black box.
- **What is Monte Carlo for?** 120 simulated futures with wind shocks and
  5% failure chance; median and worst-decile lives show the plan is robust,
  not tuned to perfect weather.
- **Is a backend required?** No — virtual simulator, whole optimisation in
  ~200 ms in the browser, static GitHub Pages deploy, offline-capable.
  Future path (real telemetry/multi-operator): Node/FastAPI + WebSockets +
  MQTT + Postgres. See ARCHITECTURE-AND-BACKEND.md.
- **What are the limitations?** Synthetic scenario; survivability/drain/
  failure rates are stated assumptions; voice needs Chrome+mic+internet
  with typed fallback; FPV is a simulated camera from the same state.
