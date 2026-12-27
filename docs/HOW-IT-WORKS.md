# RescueFleet Dynamic — How It Works (Step-by-Step Guide)
Live: https://saigowtham-24.github.io/rescuefleet-dynamic/
2D planner: https://saigowtham-24.github.io/rescuefleet-dynamic/2d.html
3D city view: https://saigowtham-24.github.io/rescuefleet-dynamic/3d.html
Drone-camera video: https://saigowtham-24.github.io/rescuefleet-dynamic/video.html
Repo: https://github.com/saigowtham-24/rescuefleet-dynamic

## 1. The challenge in one line
After a flood, many locations need help and a few different drones must be assigned to them. The system must decide **which drone → which task → in what order → by which route**, balancing coverage, completion time, battery, safety distance and priority — and re-plan instantly when conditions change.

## 2. Requirements and provided limitations and where each is handled
1. Virtual 2D/grid environment → 64×42 grid flood map on canvas, no hardware.
2. Drones, tasks, battery, no-fly zones, priorities → fleet panel, task board, battery bars, red zones, P1–P5.
3. Real assignment + routing → A* routing + genetic algorithm + local search.
4. Judge changes + re-planning → voice/prompt/click commands, before→after table.
5. Routes, assignments, conflicts, scores → map routes, task board, conflicts list, score panel, Pareto modes.
6. Different drones used in decisions → sensor/speed/battery/range/altitude all enter scoring.
7. Baseline comparison → greedy nearest-task on the same scenario, improvement % shown.
8. Conflicts + resolution → separation (<300 m) and route overlap, resolved by altitude layers + launch stagger.
9. Runtime → planner milliseconds shown after every re-plan (typically ~200 ms).

## 3. Inputs — what they are and how to give them
| Input | Meaning | How to give it |
|---|---|---|
| Number of drones (3–12) | Fleet size; each drone auto-generated different (sensor, speed, battery, range, altitude) | Say/type `use 8 drones`, or slider |
| Task | Place, people count, priority 1–5, needed sensor | `add urgent task at school, 18 people, priority 5, needs thermal`; map click (SOS mode); example chips |
| No-fly / blockage | Area drones must not cross | `block the north route`; Block mode + map click |
| Weather | Wind km/h; storm shock | `storm`, `wind 35`, wind slider/button |
| Battery change | Simulate weak drone | `cut drone 2 battery to 30 percent`; battery controls |
| Drone failure | Drone stops mid-mission | `fail drone 3`; 💥 button. `recover drone 3` brings it back |
| Plan preference | Trade-off choice | `max lives` / `fastest` / `safest` |
| Mission control | Start/pause/speed/reset/randomize | Buttons or `start mission`, `pause`, `reset` |

Voice: tap 🎤 Speak (Chrome + mic permission), speak the same command. The system speaks back big events and plays alert sounds; mute toggle available. Typed prompt always works as fallback.

## 4. How the system handles an input (core pipeline)
1. **Parse** — command text/voice/click becomes a structured change (e.g. task = {place: school, people: 18, priority: 5, sensor: thermal}). It echoes what it understood; bad commands get a helpful example.
2. **Snapshot BEFORE** — current scores saved for the before→after table.
3. **Update state** — one shared simulation state (drones, tasks, zones, wind, clock). Map, camera video, fleet, scores all read this same state, so they never disagree.
4. **Route (A*)** — for each drone→task leg, A* searches the grid avoiding no-fly zones/blocks: f = g (distance so far) + h (estimated distance to goal).
5. **Assign (genetic algorithm)** — many candidate plans (who does which tasks, in what order) are generated, scored, crossed over and mutated over generations; local search then tries moving each task to another drone and keeps improvements.
6. **Score (multi-objective)** — expected lives = people × priority weight × sensor match (1.0 match / 0.72 mismatch) × survivability decay exp(-arrival/τ); minus time, energy and uncovered penalties. Pareto modes change the weights: Max Lives / Fastest / Safest.
7. **Hard constraints** — a drone only keeps tasks it can finish and still return to base with ≥8% battery, within range. Otherwise the task is pruned and flagged AT RISK with the reason.
8. **Compare + stress-test** — greedy nearest baseline on identical physics (improvement %); Monte Carlo 120 futures with wind shocks + 5% failure chance (median + worst-decile); conflicts sampled every 15 s, listed with resolutions; runtime measured.
9. **Animate + announce** — routes redraw, drones fly, battery drains by distance+wind+service, event log explains decisions, voice announces big events, before→after delta shows.

## 5. How do we know a drone has failed?
In this simulator there is no physical drone, so failure is an **event injected into the state**, exactly like a judge would test:
- Judge/user triggers it: `fail drone 3` (voice/prompt) or the 💥 button — simulating motor failure / signal loss / crash.
- The drone's status flips to FAILED: it stops moving, greys out on the map, its camera feed shows SIGNAL LOST, alert sound + spoken announcement fire, event log records the time and its unfinished tasks.
- (In a real fleet this same status change would come from telemetry: heartbeat/telemetry packets stop arriving, GPS/battery reports freeze, or the drone reports a fault code. The planner's reaction is identical — only the source of the signal differs.)
- Monte Carlo also *predicts* failure risk before it happens (5% per drone per future), so plans are chosen to be robust, not just fast.

### Reassignment after failure, step by step
1. Completed tasks stay completed. Current + pending tasks of the failed drone return to the unassigned pool (flashing).
2. Planner re-runs from **current reality**: surviving drones' current positions, remaining battery, tasks already in progress.
3. Each orphaned task is evaluated against every surviving drone: sensor match, ETA, battery feasibility including return reserve, priority urgency; the genetic optimizer re-balances the whole fleet.
4. New routes draw; event log explains: "Hospital task → Echo (thermal match, ETA T+6.2 min, lands with 31% battery)."
5. Before→after table quantifies the cost of the failure. If no drone can safely take a task → AT RISK in red with reason; `add drone` covers it live.

## 6. Battery after completion
Report card per drone: start % → used % → % after tasks → **% after returning to base**, tasks done, km flown, SAFE/WARNING/CRITICAL; fleet average + lowest reserve. This proves no drone was planned into a one-way trip.

## 7. Judge demo procedure (≈3 minutes)
1. `use 6 drones` → Start mission. Point at runtime + vs-Greedy improvement.
2. `add urgent task at school, 18 people, priority 5, needs thermal` → thermal drone assigned, announcement, before/after.
3. Block a route on the map (or `storm`) → A* re-routes, conflicts + resolutions shown.
4. Mid-flight: `fail drone 3` → alert, SIGNAL LOST, tasks reassigned with explanations, before/after.
5. Click the drone carrying the urgent task → watch its camera (FPV) feed.
6. Finish → battery report. Close: "We don't send the nearest drone. And when one fails, the fleet heals itself in under a second."

## 8. Honest limitations (say these before judges find them)
Simulation only; survivability/drain/failure rates are stated assumptions; voice recognition needs Chrome+mic+internet (typed fallback always works); FPV is a simulated camera from the same state, not a real video stream; conflict resolution uses altitude layers + launch stagger, not full UTM.
