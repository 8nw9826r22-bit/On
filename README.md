# SIMFLATTC

Browser driving sim (three.js, no build step). Serve the folder statically (GitHub Pages works) and open `index.html`; add to the iPhone home screen if you like.
Locally: `python3 -m http.server`, then http://localhost:8000.

Controls: W/S throttle/brake, A/D steer, Space handbrake, E/Q shift, M manual/auto, L lights, N day/night, **P cycles M140i -> M6 GT3 -> Alfa 4C -> Bronco -> 911 RWB**, T traction control, Enter respawn, C next camera (Shift+C previous), R live reflections on/off, V reset chase view.

## Pedals
Keyboard: W/S (or arrows) apply 50 % gas / brake; hold **Shift** for 100 %. Touch: GAS and BRAKE are sliders - press for that amount (bottom 0 %, top 100 %), slide down to ease off, release to stop.

## World
Flat grid, 3 km x 3 km with walls at the edge. Chase camera: drag to orbit, wheel / pinch to zoom, V or double-click resets.

## Lighting
Fixed low sun (~30 deg) with soft 2048 shadows that follow the car, a gradient sky, a contact-shadow patch, and live reflections (R toggles; off by default on touch devices). N switches to night.

## Cars
The BMW M140i is the default car. The 116d and M4 GT3 were removed in this version.

### 2018 BMW M6 GT3
No working lights yet (L does nothing in this mode). 4.4 l twin-turbo V8, ~585 PS, 1330 kg, RWD, 6-speed sequential, slicks plus downforce, ABS and TC. Checked in the sim: 0-100 km/h 3.6 s, 0-200 km/h 9.2 s. Values are in `MODES.m6` in `index.html`.

### 2014 Alfa Romeo 4C Launch Edition (new)
Loaded the first time you select it (P).

| | Real car (factory / tested) | Sim |
|---|---|---|
| Engine | 1750 TBi I4, 177 kW (240 PS) at 6000 rpm, 350 Nm 2200-4250 rpm, limit 6500 | same curve (plateau a little above 350 Nm, as measured cars make more) |
| Gearbox | Alfa TCT 6-speed dual dry clutch: 4.154 / 2.269 / 1.435 / 0.978 / 0.755 / 0.622, final drive 4.118 | same ratios, 0.12 s shifts, launch control behaviour |
| Chassis | RWD mid-engine, wheelbase 2.380 m, track 1.639 / 1.604 m, 41 / 59 % weight, ~1,025-1,118 kg | 1050 kg, same geometry and distribution |
| Tyres | 205/40 R18 front, 235/35 R19 rear | grip about 1.1 g lateral |
| 0-100 km/h | 4.5 s claimed, about 4.2 s tested | 4.6 s |
| 0-200 km/h | about 17.6 s tested | 16.2 s |
| Quarter mile | about 12.5 s tested | 12.8 s |
| Top speed | 258 km/h | 262 km/h |
| 100-0 km/h | 36 m claimed, about 31 m tested | 34 m |
| Lateral grip | 1.1 g claimed, about 1.0 g tested | about 1.05-1.1 g |
| Turning circle | 12.1 m | about 12.6 m |

Every sim figure is within 10 % of the real car. Mass, CdA (0.68 m2), downforce and tyre grip are estimates. All values are in the `MODES.a4c` table in `index.html`. Body paint is Rosso Alfa (the model ships white).

**4C lights** (L = headlights + tail lights, brake pedal = brake lights, `window.A4L.force={head,run,brake}` forces states for testing, set it to `null` afterwards). All light comes from the model's own lamp mesh (`...LightA_Material1`, one mesh, one material). That material is cloned, the original is untouched, and its own base-colour atlas (texture 21, UV0) and emissive texture (texture 22, TEXCOORD_1) are used; a small shader reads texture 22 through UV1 and gates each region:

| Texture 22 region (UV1) | Geometry | Behaviour |
|---|---|---|
| white disc, u>0.55, 0.45<v<0.93 | front bi-halogen projector lens | headlights, warm white |
| small white dot, u>0.8, v<0.22 | 5 LED bullets per side | headlights, cool white |
| outer ring of 20 squares (radius > 0.2 around 0.33,0.33) | rear ring, one quad per LED | running (dim) and brake (bright) |
| inner ring + centre cup (radius < 0.2) | rear ring interior | brake only |
| six white bars, u 0.67-0.80 | number-plate lamps | running |
| UV0 strip at the top of the base atlas | high-mounted brake lamp | brake (faint with running lights) |
| amber arcs | side markers / indicators | not driven, stay dark |

Running, brake and head states are independent. The dark gaps between the LEDs are preserved. The only extra light source is a dim red point light behind the car and the existing ground beam (halogen coloured). Which rear elements belong to the brake function was inferred from the model (the inner ring is dim in the supplied emissive map) and the reference photo (both rings plus the high-mount lamp lit when braking), not from Alfa documentation.

### 2021 Ford Bronco 2-door (new)
Loaded the first time you select it (P). 2.3 l EcoBoost (224 kW / 441 Nm), 10-speed automatic, 4x4 in auto mode (35 % of torque to the front axle), 1961 kg, 255/70 R16-class all-terrain tyres, 2.55 m wheelbase, ~0.75 g skidpad.
Sim vs reference: 0-100 km/h 6.6 s (Car and Driver-style test: 0-60 mph 6.3 s), 100-0 km/h 46.6 m (70-0 mph 197 ft = 47.3 m at 100 km/h), skidpad 0.74 g (0.71 g tested). The reference tests were of a First Edition; mass, tyre grip and the 35 % front torque split are estimates.
**Lights** (L: off -> DRL + tail -> headlights; the brake pedal drives brake lights independently of L; `window.BRL.force={drl,head,run,brake}` forces states for testing, set it to `null` afterwards):
| State | Front DRL ring | Main projector | Rear running | Brake |
|---|---|---|---|---|
| Off | off | off | off | off (on when braking) |
| DRL | on | off | on | on when braking |
| Headlights | on | on | on | on when braking |
Only the 20.7 cm circular light-guide ring (DRL) and the projector reflector faces (main) of the front lamp mesh, and the pink C-shaped light-pipe pixels of the rear lamp texture, emit light; housings, lenses, reflectors and reflex strips stay dark. The head state also drives two real spot lights (road beam); the rear adds a faint red spill light. Indicators and reverse lights are not fitted, and the horizontal grille light bars from the reference photo are not separate lit parts in this model.

### 2021 Porsche 911 Rauh-Welt (new, no lights yet)
Custom/modified 964-based widebody, rear engine, RWD, 2-way limited-slip diff, ~500 bhp (peak ~505 bhp at 7000 rpm, 600 Nm at 5000), 1250 kg (38 % front), 6-speed, sticky tyres plus aero kit.
Sim: 0-100 km/h 3.95 s (target 4.0), 100-0 km/h 31.2 m (target 32), about 1.0-1.15 g lateral. Engine, mass and tyre grip are chosen to hit the owner's targets; they are not measured values.
The model file ships oversize (~13 %) and with all four wheels merged into three meshes; the sim scales it to a 2.27 m wheelbase and splits the wheels by position.

## Credits and licences
- BMW M140i model: Ddiaz Design, CC BY 4.0.
- BMW M6 GT3 model: "2018 BMW M6 GT3" by Ddiaz Design, **CC BY-NC-SA 4.0** (non-commercial, share-alike). Do not use it in anything commercial.
- Alfa Romeo 4C model: "2014 Alfa Romeo 4C Launch Edition (MY15)" by Ddiaz Design, **CC BY-NC-SA 4.0** (non-commercial, share-alike). Do not use it in anything commercial.
- Porsche 911 RAUH-Welt [FREE] model: autoNgraphic, CC BY 4.0 (https://sketchfab.com/3d-models/porsche-911-rauh-welt-free-0e1f5e1c0ddc4c3f88b8484461146a79).
- Ford Bronco 2-door model: "2021 Ford Bronco 2-door" by Ddiaz Design, **CC BY-NC-SA 4.0** (non-commercial, share-alike).
