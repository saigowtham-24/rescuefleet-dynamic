# Architecture and Backend Decision

## Short answer
**No backend is required for this simulator, and none is used.**
RescueFleet Dynamic is a fully virtual simulator (provided limitation 01: no
physical drone, IoT device or hardware integration). Everything — state,
A* routing, genetic optimizer, greedy baseline, Monte Carlo, conflict
detection, command parsing, voice in/out, FPV rendering — runs in the
browser from a single `index.html` (2D map + 3D city view + drone-camera
video, one shared state) with zero external dependencies. It is
deployed as a static site on GitHub Pages and works offline after load
(voice recognition is the only feature needing Chrome + mic + internet).

## Why client-only is the right choice here
- **The computation is small:** a 64×42 grid, ≤12 drones, tens of tasks.
  A full re-plan (A* + genetic algorithm + Monte Carlo + conflicts) takes
  roughly 200 ms in the browser, so a server would add latency, not remove it.
- **No shared data:** one judge, one screen, synthetic scenario. There is
  nothing to persist, authenticate, or synchronise between users.
- **Demo reliability:** no server to wake up, no API keys, no CORS, no
  hosting cost, no venue-internet dependency. The live link either loads
  or it doesn't — and the file also opens locally.
- **Voice is a browser API:** Web Speech API (recognition + synthesis) and
  Web Audio run client-side by design.

## Current architecture
```
Voice ─┐
Prompt ┼─► Command parser ─► Single simulation state ─► Planner engine
Clicks ─┘        (echo/errors)   (drones/tasks/zones/     A* · Genetic+local search
                                  wind/clock)             Greedy · Pareto · Monte Carlo
                                                          Conflicts · Battery model
                                                                │
              ┌──────────────┬──────────────┬──────────────────┤
              ▼              ▼              ▼                  ▼
           2D map      FPV video      Fleet/scores/      Voice + audio
                                      conflicts/report   announcements
```
Repository layout:
```
index.html        the entire app: 2D + 3D + video (inline CSS/JS, zero dependencies)
2d.html           public entry page -> app in 2D planner view
3d.html           public entry page -> app in 3D city view
video.html        public entry page -> app on drone-camera video
README.md         overview, live links, limitations summary, algorithms, demo
REQUIREMENTS.md   functional/non-functional + limitations traceability
docs/             provided limitations, previous systems, how it works,
                  architecture & backend, feature plan, demo & judge Q&A
```

## When a backend WOULD be required
Add a backend only when one of these becomes true:
1. **Real drones / telemetry:** live GPS, battery and fault-code streams,
   command uplink to aircraft. Failure detection then comes from heartbeat
   loss instead of a judge-triggered event.
2. **Multi-user coordination:** several operators/judges sharing one live
   mission, role-based access, audit log.
3. **Persistence:** saved scenarios, mission history, after-action reports
   across sessions/devices.
4. **Heavier optimisation or AI:** city-scale fleets (100+ drones), real
   weather/map APIs, or LLM-based natural-language understanding beyond the
   offline keyword parser.
5. **Real video:** drone camera streams (RTSP/WebRTC) instead of the
   simulated FPV panel.

## What we would use then (future architecture)
| Layer | Choice | Why |
|---|---|---|
| API server | Node.js + Express **or** Python + FastAPI | FastAPI if the optimiser grows into Python (OR-Tools/scipy); Node if staying in JS end-to-end |
| Realtime | WebSockets (Socket.IO / native ws) | Push telemetry, failure events and re-plans to all operators instantly |
| Drone link | MQTT broker (e.g. Mosquitto / HiveMQ) | Standard lightweight pub/sub for telemetry + commands |
| Database | PostgreSQL (or Supabase for hosted Postgres + auth) | Missions, tasks, assignments, event log; PostGIS if real coordinates matter |
| Cache/queue | Redis | Live fleet state, re-plan job queue |
| Auth | Supabase Auth / Firebase Auth / JWT | Operator accounts and roles without building auth from scratch |
| Video | WebRTC (mediasoup / LiveKit) | Low-latency drone camera streams |
| Hosting | Render/Railway/Fly.io (API) + GitHub Pages/Vercel (frontend) | Cheap, simple deploys for a student/hackathon scale |
| Weather/maps | OpenWeather + OpenStreetMap/Leaflet | Real wind and geography instead of the synthetic grid |

The planner itself would move server-side unchanged in logic: state in
Postgres/Redis, A* + genetic optimiser as a service, results pushed over
WebSockets. The current single-state design is deliberately shaped so that
migration is a transport change, not a rewrite.

## Bottom line for judges
"For a virtual simulator, a backend would be complexity without benefit:
the whole optimisation runs in ~200 ms in the browser, works offline, and
deploys as a static page. We have a defined path — FastAPI/Node +
WebSockets + MQTT + Postgres — for the day real telemetry and multiple
operators enter the picture."
