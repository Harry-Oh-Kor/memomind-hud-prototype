# MemoMind One HUD & Field-Inspection Prototypes

UI prototypes for a hands-free **commercial-district field inspection assistant** built around the camera-free MemoMind One glasses.

> All data in these prototypes is mock data. No real business data is included.

## Files

| File | What it shows |
|---|---|
| `hud-sim.html` | Simulator of the 640×350 green monochrome HUD: district radar, mini-map navigation, inspection progress, store briefing, music control |
| `field-inspection-prototype.html` | Phone-side workflow: district polygon, numbered store markers, moving position marker, auto "visited" check within 10 m, store detail on approach |

Open either file in a browser. No build step.

## Concept

- **Phone = brain, glasses = terminal.** The Flutter phone app (in development, separate private project) holds the data, maps, inspection state machine and reports.
- **Glasses = hands-free I/O.** The HUD shows short district stats and the next store; nod / shake confirms geofence prompts ("Start inspection here?"); open-ear audio reads longer summaries; the mic records voice notes.
- **Attention filter.** Short and private → HUD. Long → audio. Tables and maps → "check phone".
- **Integration path.** MemoMind Developer Platform and the documented BLE protocol.

## Status

Prototype / design exploration. The production phone app is developed with Flutter (offline maps, geofencing, local SQLite).
