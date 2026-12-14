# Daily Dash

An 8-bit racer with the camera behind the car. Every day there is a new track, and everyone in the world gets the same one. It is one HTML file with no build step and no downloads, so open `index.html` in a browser to play.

## Controls

| Key | Action |
|---|---|
| Up / W | Gas |
| Down / S | Brake |
| Left / Right (A / D) | Steer |
| Enter | Select, or retry after a race |
| Esc | Back to the menu |
| R | Restart the race |
| M | Sound on or off |

Phones and tablets get on-screen buttons. The speedometer moves to the top of the screen so the buttons don't cover it.

## What's in this build (steps 1–4 of the plan)

1. **Camera behind the car.** It's a pseudo-3D road drawn row by row onto a 320×180 canvas and scaled up with crisp pixels. Hills, curves, fog and three layers of scrolling background are included. It's plain 2D canvas, so it runs smoothly on an older laptop.
2. **Driving physics.** The drivetrain comes from *Midnight Metro*: gear ratios, torque curve, 7,400 rpm redline, auto-shift points, aero drag `0.408·k·v²`, rolling resistance, engine braking and the way the steering eases in and out. For cornering, each bend asks for `κ·v²` of sideways grip and the tyres can give at most `grip·g`. A car that runs out of grip slides wide and loses speed. Running off the road and hitting scenery slow you down.
3. **Six cars as stat sheets.** Adding a car only means adding a row to `CARS`. Each one has a real trade-off:

   | Car | Body | Strength | Weakness |
   |---|---|---|---|
   | Pip | hatchback | nimble, light | lowest top speed (≈208 km/h) |
   | Aster | coupe | all-rounder | nothing special |
   | Vela GT | sports | fastest (≈271 km/h), most grip | worst off-road |
   | Brute | muscle | huge pull | slides in corners |
   | Ridge | pickup | barely slowed off-road | heavy |
   | Hauler | van | keeps the most speed in crashes | slowest to 100 |

   The sprites are drawn in code as rear-view pixel art. They're built from real proportions: width, roof height, ground clearance, wheel size, tyre width, glass height and how much narrower the roof is than the body. Each car has five steering frames, brake lights with a centre third brake light, and 11 paint colours.
4. **Seeded track generator with a 5-theme daily rotation.** The same key always builds the same track: `DAILY-YYYY-MM-DD` for the daily race, or a 4-letter code for Free Run. That same function is what online rooms will use. The theme rotates every day:

   | Day | Theme | Character |
   |---|---|---|
   | 1 | Frostbite Pass | snowy and twisty, with less grip and falling snow |
   | 2 | Sunscorch Dunes | big dunes and long sweepers; sand off the road is very slow |
   | 3 | Sunset Coast | fast sweepers, palms, a sun over the sea |
   | 4 | Pine Valley | rolling hills and mixed corners |
   | 5 | Neon City | night streets with sharp corners; building walls stop you hard |

   Each theme has its own sky, mountains, roadside scenery, road colours, grip level and type of road. Sharp corners get chevron warning signs.

A race is 2 laps, roughly 60–90 seconds. Your best time for each track is saved in the browser.

## Testing a specific track

- `?theme=0..4` opens Free Run on that theme.
- `?code=ABCD` sets the Free Run track code.
- `?car=pip|aster|vela|brute|ridge|hauler` picks the car.
- `?state=race&auto=1` lets the autopilot drive.
- `?touch=1` forces the touch controls on.

## Next steps

5. Race rules: traffic, checkpoints and a "daily car" twist
6. Chiptune music
7. Results card you can share, streaks, and a countdown to the next track
8. Garage progression: coins, unlocks and upgrades
9. Online rooms: a room code becomes the track seed, and each player broadcasts their position
10. Daily leaderboard and the day's best run as a ghost car
