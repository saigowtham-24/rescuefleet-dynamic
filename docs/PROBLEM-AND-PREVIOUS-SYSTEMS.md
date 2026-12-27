# Problem, Previous Systems, and How RescueFleet Dynamic Overcomes Them

## 1. The problem (PS3 05/13)
After a flood, emergency teams need aerial assessment and assistance at many
locations at once. A fleet of virtual drones — each with different battery,
range, speed and sensor (thermal / camera / LiDAR / medical) — must be
assigned to tasks with different priorities and people counts, avoiding
no-fly zones, while balancing competing objectives: coverage, completion
time, battery use, safety separation and mission priority. When conditions
change (new urgent task, blocked route, storm, weak battery, drone failure),
the plan must be re-made live, fast enough to feel interactive, and the
change must be explained with before/after numbers.

## 2. How previous / existing approaches fall short

### 2.1 Manual / nearest-drone (greedy) dispatch
A human coordinator, or a simple rule "send the nearest free drone", is easy
but blind: it ignores sensor match (a camera drone sent to find people in
smoke), battery reserve (a drone that cannot return), priority decay (a
critical task reached late loses lives), and future tasks (the nearest drone
now may be the only thermal drone needed next). It also cannot re-balance
the whole fleet when something changes.

### 2.2 Static pre-planned routes
Routes drawn once before launch look good in a presentation but break on
first contact with reality: a new SOS, a blocked corridor, rising wind or a
failed drone invalidates the plan, and there is no mechanism to recompute
assignments, prove the new plan is better, or show what changed.

### 2.3 Our own previous version (teammate's rescuefleet-ai)
The earlier team version had a genuinely strong 2D planner brain — A*
routing, genetic assignment, greedy baseline, Pareto plans, Monte Carlo,
conflict detection and battery reserve. Its weaknesses were in the
experience and integration layer:
- The 3D command center was a **separate hardcoded scene** (its own fixed
  5 drones / 10 tasks / preset numbers), disconnected from the 2D planner:
  a judge change in one view was invisible in the other, so it felt static.
- **Fleet size was fixed at 5** in both pages; the user could not command
  "use 8 drones".
- Tasks could only be added by **form or map click** — no natural prompt,
  no voice input, no spoken/audio feedback.
- Drone failure existed only as a **probability inside Monte Carlo
  futures** plus battery-cut reassignment; there was no live "drone failed
  mid-mission → its tasks visibly move to another drone, with reasons"
  moment, which is the strongest judge demonstration.
- The 3D view drained battery by elapsed time and had **no final
  battery-after-completion report**.

## 3. How RescueFleet Dynamic overcomes each weakness
| Weakness | Overcome by |
|---|---|
| Nearest-drone blindness | Genetic algorithm + local search scoring people × priority × sensor match × survivability decay − time/energy penalties; greedy kept only as the honest baseline with improvement % |
| Static plans | One shared live state; every judge change (voice/prompt/click) triggers re-planning in ~200 ms with a before→after delta table |
| Disconnected 2D/3D views | Single simulation engine: map, FPV camera video, fleet panel, scores, conflicts and battery report all render the same state |
| Fixed fleet | User-commanded fleet size 3–12 (voice/prompt/slider), heterogeneous drones generated per command |
| Form-only input | Prompt parser + voice recognition + spoken announcements + alert audio; map click and buttons remain as fallback |
| Failure only statistical | Live failure event: drone stops, SIGNAL LOST camera, pending tasks re-planned from current positions/batteries, each reassignment explained, AT RISK flag if infeasible, recover supported |
| Battery as a draining bar | Battery as a hard constraint (≥8% return reserve) + completion report: start → used → after tasks → after return, SAFE/WARNING/CRITICAL |
| One black-box answer | Pareto modes Max Lives / Fastest / Safest expose the trade-off; Monte Carlo median + worst-decile expose robustness; conflicts listed with resolutions; runtime displayed |

## 4. What is still honestly limited
Simulation only (survivability, drain and failure rates are stated
assumptions); voice recognition needs Chrome + mic + internet with typed
fallback; FPV is a simulated camera rendered from state, not a real video
stream; conflict resolution uses altitude layers + launch stagger rather
than a full UTM deconfliction loop. See `ARCHITECTURE-AND-BACKEND.md` for
how a backend would be added if this moved toward real operations.
