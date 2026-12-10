# moosa.tv Circuit Lab

A circuit simulator for moosa.tv students that runs in the browser. Build circuits on a breadboard, press **Start Simulation**, and watch current flow. Switch to the schematic view to see the same circuit as a diagram, program an Arduino Uno, follow the **Missions** to bring electricity from a power station to your home, or build, program and fly a quadcopter in the **Drone Lab**.

**Live:** https://ziakhan029-hub.github.io/moosa-tv-circuit-lab/

## Sections

The lab is split into sections, picked with the tabs under the title. Each section has its own modules, and more modules are added over time.

| Section | Modules |
|---|---|
| **Electronics** | Circuits (breadboard workbench), Arduino (blocks and code), Drone Lab |
| **Electrical Power** | Power grid (missions from the power station to your home), AC circuits, Power systems (EE) |
| **Mechanical** | Gears, Levers & pulleys, Springs & pendulums, Four-stroke engine, Robot arm, Car workshop |

Add `?sec=el`, `?sec=pw` or `?sec=me` to the URL to open a section directly.

## Mechanical lab

Each module is a live simulator with sliders, readouts, four challenges and a short "How it works" note.

- **Gears:** set teeth on the motor and output gears, add an idler or a second compound stage. Gears mesh tooth to tooth; ratio, output speed, torque, direction and losses update live.
- **Levers and pulleys:** move the fulcrum and balance a load on a lever, or lift a crate with 1 to 6 supporting ropes and see the force saved and the extra rope pulled.
- **Springs and pendulums:** drag the weight or the bob and let go. Real-time physics (RK4 for the pendulum), a live graph, measured period and an energy split, on Earth, the Moon, Mars or Jupiter.
- **Four-stroke engine:** a cut-away cylinder with piston, connecting rod, crankshaft, flywheel, camshafts, valves and spark plug, plus a pressure–volume chart. Slow, medium or real speed, and step stroke by stroke.
- **Robot arm:** a three-joint arm with inverse kinematics. Click or drag to aim, Space to grab, or drive each joint yourself. Pick up blocks, fill the bin, build a tower.
- **Car workshop:** a full 3D garage (WebGL2, no libraries) with a car whose bonnet is open; drag to orbit, scroll to zoom, click real 3D parts. There are ten customer job cards, each with one hidden fault (flat battery, corroded terminal, blown fuel pump fuse, crank sensor, ignition coil, fouled plug, drive belt, alternator, cooling fan, headlight bulb). Use the key, inspect parts, probe with a multimeter (volts or ohms, live while cranking), read and clear codes with a scan tool, then replace parts. Stars drop for parts replaced for nothing, codes left stored, or a customer comeback.
  - Workshop tools on the right edge of the view open as draggable windows: multimeter (dial OFF/V/Ω, probe leads drawn to the part), oscilloscope (coil firing spikes, crank sensor tooth pattern), diagnostic system (identify, fault codes, live data, clear), fuel pressure gauge on the rail test port, jump starter, wiring diagram, work order (pick the cause: a wrong cause costs a star) and invoice.
  - The engine has a two-tone cover: click it to lift it off and reach the coils, plugs and injectors (refit it from the side panel).
  - A dashboard panel with RPM and temperature gauges, warning lights and an OFF / ON / START key. Camera views: engine close-up, bay, top-down, free 3D.
  - Synthesised engine sound (Web Audio): idle with misfire stumbles, starter whine, solenoid clicks on a weak battery, fuel pump prime, cooling fan, belt squeal. Mute from the tools menu.

## What it does

- **Breadboard view.** Drag parts onto the workbench, click a terminal or breadboard hole to start a wire, and click another to finish it. Click empty space while drawing to add a bend.
- **Schematic view.** The circuit is laid out automatically as a standard diagram. Live currents are shown in green.
- **Simulation.** DC nodal analysis with piecewise-linear diodes and transistors. Capacitors and inductors are stepped in time. Parts burn out when pushed past their limits, and a message explains why.
- **Arduino Uno.** Write a sketch in the Code panel. It runs against the circuit: `digitalWrite`, `analogWrite` (PWM), `digitalRead`, `analogRead`, `delay`, `millis`, `tone` and `Serial` all work. Output appears in the Serial Monitor.
- **Block coding.** Programs can be built from blocks in the **Blocks** tab instead of typed. The blocks cover pins on and off, brightness, waiting, sounds, repeat, "if button pressed", "if sensor reading" and printing. Each pin menu shows what is wired to that pin, and the blocks turn into real Arduino code, which you can see in the **Code** tab.
- **AI helper (Claude version only).** In the claude.ai copy of the lab, the **✦ AI helper** tab lets students describe what they want in English, Urdu or Roman Urdu. It reads the parts and wires on the board, writes blocks or code to match, and points out wiring mistakes such as a missing resistor or the wrong pin. It runs on the viewer's own Claude account, so on this GitHub Pages copy the tab only explains that and links to the Claude version.
- **Missions: power station to your home.** Press **Missions** for four guided missions. Students light up a home with a pole transformer, then find out why a 230 V line wastes almost half its power over 100 km. Next they use a step-up transformer and a grid substation to feed a town 300 km away, and finally they build the whole grid themselves. Each mission ticks off its goals live and explains the idea once it is complete.
- **Mobile.** On phones the board fills the screen. Parts open from **+ Parts**, other tools sit in the **⋯** menu, and you can pinch to zoom.

## Parts (37)

| Category | Parts |
|---|---|
| Power | 9V Battery, AA Battery, Coin Cell, DC Power Supply, Solar Cell |
| Power grid | Power Station (11 kV), Step-up Transformer (11 → 132 kV), Grid Substation (132 → 11 kV), Pole Transformer (11 kV → 230 V), Power Line (10–300 km), Your Home, Town |
| Microcontroller | Arduino Uno |
| Passive | Resistor, Potentiometer, Capacitor, Inductor, Photoresistor (LDR), Thermistor (NTC), Fuse |
| Semiconductors | Diode, Zener Diode, NPN Transistor, PNP Transistor, N-MOSFET |
| Switches & control | Slideswitch, Toggle Switch (SPDT), Pushbutton, Relay |
| Output | LED, RGB LED, Light Bulb, DC Motor, Buzzer |
| Measure | Voltmeter, Ammeter |
| Prototyping | Breadboard |

## How the power grid is simulated

Voltages are AC RMS values, solved as a steady state. Transformers are ideal, with a 1% winding loss, and each wire of a power line has 0.1 Ω per km. Parts burn out if they get far more voltage than they are made for, and a transformer burns if it is wired backwards.

## AC circuits mode

Open **Electrical Power → AC circuits**. It has its own board, parts and labs, at college / first-year university level.

- **Parts:** AC Source (sine, square or DC; voltage, frequency, phase), Resistor, Inductor (with coil resistance), Capacitor, Switch, AC Ammeter and AC Voltmeter. Values can be set with preset chips or a log slider.
- **Engine:** modified nodal analysis with complex phasors (RMS). Sources at different frequencies are solved one at a time and added (superposition); a square wave is expanded into its Fourier series (odd harmonics up to the 63rd). DC steady state treats capacitors as open and inductors as short circuits. Short circuits across a source are detected and explained.
- **Instruments panel:**
  - *Scope:* up to seven traces (source V and I, meters, and the selected part's V and I), 1–10 cycles, with the phase shift and time delay measured.
  - *Phasors:* a rotating phasor diagram drawn beside its sine waves. A series circuit shows KVL head-to-tail; a parallel circuit shows KCL.
  - *Power:* P, Q, S and power factor, a power triangle, the instantaneous power p(t), and a power factor correction calculator.
  - *Sweep:* supply current, input impedance, Bode gain (for any voltmeter) or X_L/X_C against frequency on log axes. It marks resonance, the half-power points, bandwidth, Q and the −3 dB cut-off. Click the chart to set the source frequency.
  - *Transient:* time-domain simulation of a switch opening or closing, or of power-on, using MNA with trapezoidal companion models (or backward Euler, to compare). It plots voltages and currents on two scales and reads values where you click. It finds the natural frequencies from the circuit's state matrix and reports τ = RC or L/R, or α, ω₀, ζ, the ringing frequency and the overshoot. Opening a switch in series with an inductor shows the voltage spike.
  - *Thévenin:* pick any R, L or C as the load to get V_th, Z_th, the Norton current, a check against the simulation, conjugate matching for maximum power (with the capacitor or inductor value needed), a power-vs-resistance curve, and a superposition table when there are several sources.
  - *Maths:* step-by-step working (impedances or admittances, I = V/Z, voltage across each part), or the MNA matrix for other circuits.
- **Labs (11), predict then observe:** meet the sine wave; R, L and C on their own; series RLC and impedance; resonance, Q and bandwidth (with an answer box); parallel resonance; power factor correction; charging a capacitor; switching an inductor (and its spark); RLC step response and damping; Thévenin and maximum power; superposition. There is also an RC low-pass filter example for Bode plots.
- **Checked against hand calculations:** for example, series RLC (20 Ω, 100 mH, 47 µF, 10 V, 50 Hz) gives 241 mA ∠61.2° leading and resonance at 73.4 Hz; the 10 Ω + 50 mH motor at 230 V needs 144 µF for unity power factor. Transients match the exact solutions: RC gives 63.2% at τ, and the 10 Ω / 100 mH / 47 µF step response matches v_C(t) = V[1 − e^(−αt)(cos ω_d t + (α/ω_d) sin ω_d t)] to within 0.2%.

## Drone Lab

Open **Electronics → Drone Lab** (or the card at the top of the parts panel) to design, build, program and fly a quadcopter. It follows the same four steps as a real university drone project, and is written for beginners: plain-language explanations, ready-made kits, guided assembly and an Easy flying mode, with the full engineering detail one click away.

1. **Parts.** Start from a ready-made kit (Trainer, Racer, Heavy lifter) or choose a frame (250 mm, F450, 650 mm), motors (2205 2300KV, 2306 2450KV, 2212 920KV, 3508 580KV), propellers (5" to 13"), ESCs (20, 30 or 45 A), a LiPo battery (3S/4S, 1300 to 5200 mAh), a flight controller (Arduino Nano or Uno with an MPU-6050, or an F4 board), a receiver, extras (barometer, GPS, FPV camera) and a payload. Each part shows a small drawing and says what it does. A summary answers three questions (Can it fly? How long? Any problems?), and the full numbers are one click away: all-up weight, maximum thrust, thrust-to-weight ratio, hover throttle, hover current and flight time. It warns when props are too big for the frame, an ESC or motor would be overloaded, the battery's C rating is too low, or the drone cannot lift itself.
2. **Assembly.** Eight guided steps on a detailed top-view drawing (the arms that need attention pulse), with a progress bar and a wiring diagram: mount the motors and ESCs, fit and orient the flight controller, connect the ESC signal wires to outputs M1–M4, wire and bind the receiver, spin-test each motor's direction (and swap two wires to reverse it), fit CW or CCW props, and strap on the battery (its position moves the centre of gravity). A pre-flight check lists every mistake. Mistakes have real effects in flight: a backwards flight controller, swapped ESC wires or a wrong prop flips the drone, and a reversed motor makes it spin.
3. **Code.** *Easy settings* shows how the loop works (sticks → wanted tilt → PID → mixer → motors) and gives plain-named sliders: reaction strength (P), smoothing (D), lean correction (I), self-levelling and turning grip. *Full code*: the flight controller runs an Arduino-style sketch: an angle-mode PID controller (an outer angle loop, an inner rate PID and a quad-X mixer) that students can read and change. It uses `readRC`, `readAngle`, `readGyro`, `readAltitude`, `readClimbRate`, `readGPS`, `readBattery`, `writeMotor`, `millis`, `micros` and `Serial`. `loop()` runs at 250 Hz on an Arduino or 1 kHz on the F4. Constants written as `float NAME = 1.0;` get live tuning sliders.
4. **Fly.** *Easy mode* (on by default) holds height and position for you: press **Take off**, move with the arrow keys, let go to stop, press **Land**. Turn it off to fly on raw throttle like a real pilot. The 3D view is drawn with WebGL: sunlight with real-time shadows, a sky with moving clouds, distance fog, mountains, a forest, houses, a lake with reflections, a road with moving cars and street lights, swaying grass, a windsock that follows the wind, and a detailed drone with metal motors, spinning props, LEDs and rotor dust. The camera works like a third-person game: it follows behind the drone, you drag to look around and scroll to zoom, and it swings back behind the drone when you let go. Press C to switch between Follow, FPV (onboard camera) and Pilot view. Browsers without WebGL 2 get the simpler 2D view. Also: on-screen sticks or the keyboard (W/S throttle, A/D yaw, arrow keys pitch and roll, Space to arm, R to reset), wind (off, light or gusty), a roll and pitch graph, and a serial monitor. Crashes explain what happened and the likely cause.

**Physics.** Each motor is a brushless DC motor model (KV, winding resistance, no-load current, response lag) driving a propeller with thrust C_T·ρ·n²·D⁴ and drag torque C_P·ρ·n²·D⁵/2π. The battery voltage sags with current and state of charge. The airframe is a 6-degree-of-freedom rigid body stepped every 1 ms, with drag, gusts, gyro noise and filter delay. ESCs burn out when overloaded. PID gains behave as they do on a real drone: if they are too low the drone wobbles and drifts in wind, and if they are far too high it shakes.

**Missions (6):** three for beginners and three challenges. Choose the parts; assemble and wire it; first hover; tune the PID in a gusty wind; fly through three gates and land on a pad; write your own altitude-hold code.

## Advanced mode (EE / power systems)

Open **Electrical Power → Power systems (EE)**. Advanced mode has its own board and works with single-line diagrams of three-phase networks, at university or diploma level.

- **Parts:** External Grid, Generator (coal, gas, hydro, nuclear, diesel), Solar Farm, Wind Farm, Busbar, Transformer (Z%, X/R, vector group YNd1 / Dyn11 / YNyn0 / Yd1, HV tap), Line / Cable (132, 33 and 11 kV overhead, 11 kV cable, 400 V), Circuit Breaker with an IEC overcurrent and earth-fault relay, Load (P, pf, daily profile), Induction Motor, Capacitor Bank, Unbalanced 400 V load.
- **Load flow:** per-unit on a 100 MVA base, Newton–Raphson, with generator reactive limits. Busbars show kV, pu and angle (including transformer phase shift). Lines and transformers show MW, MVAr and % loading.
- **Inspector:** live readings, waveforms and a phasor diagram, plus the maths behind each value.
- **Study panel:**
  - *Faults:* 3-phase, line-to-ground, line-to-line and double line-to-ground faults with fault impedance, using sequence networks (zero-sequence paths follow the vector groups). Relays trip in time order. The study checks breaking capacity, discrimination and the 0.3 s grading margin.
  - *24 hours:* load, solar and wind profiles, merit-order dispatch, load shedding and curtailment, with cost and CO₂ totals.
  - *Frequency:* trips a generator on an island network. Uses the swing equation with inertia H, governor droop and three stages of under-frequency load shedding.
- **Exercises (8):** power factor correction, tap-changer voltage control, unbalanced loads and the neutral, fault level vs breaker rating (with a hand-calculation answer box), earth faults and vector groups, protection grading, line congestion and dispatch, and a day on an island grid.

## Arduino sketch support

Sketches are translated from Arduino C++ to JavaScript in the browser, so no compiler or server is needed. Supported: global variables and arrays, `#define`, your own functions, `if`/`for`/`while`/`switch`, and the common Arduino functions. Not supported yet: classes and structs, pointers, libraries (`#include` lines are ignored), and exact integer maths. Division of two `int`s gives a decimal result.

## Running it locally

It is a single file. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server
```

Circuits are saved in the browser's local storage. A link can open a mode directly: add `?mode=basic`, `?mode=ac` or `?mode=adv`, or `?drone=1` to open the Drone Lab.

## License

© 2026 Zia Khan (ziak6666@gmail.com). All rights reserved. The code is public to view only; see [LICENSE](LICENSE).
