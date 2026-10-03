# Selene Run

A 2D orbital flight simulator in a single HTML file. Open `index.html` in a browser; no build step.

Fly a two-stage rocket from the pad on the planet Tellus into orbit, transfer to its moon Selene, land, and return home.

- Newtonian gravity from both bodies, with Selene on a real circular orbit and its own sphere of influence
- Exponential atmosphere with drag, engine efficiency that varies with air pressure, fuel burn and staging
- Rotating, procedurally shaped terrain and oceans; landings must be under 12 m/s and within ~30° of upright
- Map view with a predicted trajectory, apoapsis and periapsis markers and Selene encounter prediction
- Time warp up to ×100,000, SAS hold/prograde/retrograde/radial modes, a parachute for the capsule
- Seven-step flight plan, touch controls on phones

Controls: `A`/`D` rotate, `W`/`S` or `Shift` throttle, `Z`/`X` full/cut, `Space` stage, `1 2 3 4 0` SAS modes,
`,` `.` time warp, `M` map, `Tab` map focus, wheel or `+`/`-` zoom, `P` parachute, `H` help.
