# Provided Limitations and How the System Addresses Each

These are the limitations provided by the organisers for the
multi-objective autonomous drone fleet mission planning simulator, and how
RescueFleet Dynamic addresses every one of them. All of it is demonstrable
live at the public links in the README (2D planner, 3D city view and
drone-camera video all render the same live mission state).

## 01 — Fully virtual 2D/grid environment; no physical drone, IoT device or hardware integration is required
Addressed: the whole simulator is virtual — a 64×42 grid flood map (2D
planner) plus a 3D flooded-city view and a simulated drone-camera (FPV)
video panel, all rendered in the browser from one shared state. No drone,
IoT device, backend, API key or hardware of any kind is needed; it runs
offline after load and deploys as a static site.

## 02 — Model multiple drones, tasks, battery/energy limits, no-fly zones and task priorities
Addressed: a user-commanded fleet of 3–12 drones; rescue tasks with place,
people count, priority P1–P5 and required sensor; a battery/energy model
(drain from distance + wind + service time, hard ≥8% return-to-base
reserve, live battery bars, completion report); static no-fly zones plus
judge-added blocked areas; and priorities that directly weight the
optimisation objective.

## 03 — Implement a real assignment and route-planning method (multi-objective optimization / vehicle-routing heuristics / evolutionary optimization)
Addressed: A* search routes each leg around no-fly zones and blockages;
a genetic algorithm (evolutionary optimisation: population, tournament
selection, crossover, mutation, elitism) plus local search optimises
drone–task assignment and task order against a multi-objective score —
expected lives (people × priority × sensor match × survivability decay)
minus completion-time, energy and uncovered-task penalties. Pareto modes
(Max Lives / Fastest / Safest) expose the trade-offs.

## 04 — Judges can add tasks, change priorities, introduce a blocked zone or reduce battery, then trigger re-planning
Addressed: every one of these is a live judge control, by voice, typed
prompt, button or map click — `add urgent task at school, 18 people,
priority 5, needs thermal`, priority +/−, block-route mode / `block the
north route`, `cut drone 2 battery to 30 percent`, plus storm/wind, fleet
resize and drone fail/recover. Each change snapshots the before state,
re-plans, and shows a before→after delta table.

## 05 — Show routes, assignments, conflicts and objective scores; compare plans by completion time, coverage, energy use and constraint violations
Addressed: routes are drawn on both the 2D map and the 3D city (at altitude
layers); the task board shows every assignment with ETA and reason; the
conflicts panel lists each conflict with its resolution; objective scores
(expected lives, coverage, completion time incl. return, energy used,
violations, vs-greedy improvement, Monte Carlo, runtime) are computed live;
and plans are compared through the Pareto modes and the before→after table
covering completion time, coverage, energy use and constraint violations.

## 06 — Drones differ in range, speed and sensor type, and the differences are used in assignment decisions
Addressed: drones are heterogeneous — thermal / camera / LiDAR / medical
sensors, different speed, starting battery, drain rate, range and altitude
layer. Sensor match (1.0 match / 0.72 mismatch), speed-driven arrival time,
battery feasibility including return reserve, and range limits all enter
the assignment scoring and hard constraints, so the right drone is sent,
not merely the nearest.

## 07 — Compare the chosen method with at least one simple baseline (greedy nearest-task assignment)
Addressed: a greedy nearest-task baseline is computed on the identical live
scenario with identical physics after every re-plan, and the improvement
percentage of the optimised plan over greedy is displayed continuously
("vs Greedy" score), so the comparison is honest and always current.

## 08 — Detect and report conflicts (overlapping routes, separation violations) and show how each was resolved
Addressed: plan timelines are sampled every 15 seconds of mission time;
separation violations (drones within 300 m) and overlapping route segments
are detected and listed individually, each with its resolution — altitude
layers (60–100 m) and launch stagger — and the violations score counts
anything unresolved or at risk rather than hiding it.

## 09 — Report planner runtime and keep re-planning fast enough to feel interactive
Addressed: planner runtime in milliseconds is displayed in the header and
score panel after every re-plan. A full re-plan (A* + genetic algorithm +
local search + greedy + Monte Carlo + conflicts) typically takes roughly
200 ms — well under a second even at 12 drones — so judge changes redraw
routes and scores interactively.

## Honest modelling assumptions
Simulation only: survivability decay, drain rates and the Monte Carlo
failure chance are stated assumptions, not measured data. Voice recognition
needs Chrome + microphone + internet, with typed commands as the guaranteed
fallback. The drone-camera panel is a simulated video feed rendered from
the same state, not a real camera stream. Conflict resolution uses altitude
layers + launch stagger rather than a full UTM deconfliction loop.
