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
| M | Sound: all on, then music off, then muted |
| P / Esc | Pause a solo race |
| G | Ghost car on or off |
| C | Copy your result after a race |
| N | Change your racer name (on the leaderboard screen) |

**Controllers** (Xbox or PlayStation layout): stick or d-pad steers, RT or A is gas, LT or X brakes, Start pauses. In menus the d-pad or stick moves, A picks and B goes back. Inside the claude.ai frame the browser may not allow controllers; they work when the game is opened on its own.

Phones and tablets get on-screen buttons. The speedometer moves to the top of the screen so the buttons don't cover it.

## What's in this build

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

## Race rules (step 5)

- **Traffic.** Slower cars drive in the three lanes; Neon City has the most. Where each car is depends only on the track and the race clock, so every player meets the same traffic. Running into the back of one costs speed.
- **Checkpoint and splits.** Each lap has a checkpoint gantry halfway round. At the checkpoint and the line, the game shows your time against your best run on that track, in green when you're ahead and red when you're behind.
- **Boost pads.** Each lap has 4 glowing lane pads on gentle stretches. They give about 1.5 seconds of extra push.
- **Daily car.** On about half of all days, everyone drives the same car in the daily race. The title screen says which.

## Online rooms

Online racing uses the **room** feature of Claude artifacts. It only connects in the Claude artifact version of the game, not when you open the file straight from GitHub.

1. Pick **ONLINE RACE**, then type a name.
2. **CREATE A ROOM** to get a 4-letter code to share with friends, **JOIN** with a friend's code, or **QUICK RACE** to land in a public room.
3. Whoever has been in the room longest is the host. The host picks the track theme, the number of laps (1 to 5), and whether everyone chooses their own car or drives the same one, then presses Enter to start.
4. Everyone in the lobby gets the same 3-2-1 countdown on the same track, generated from the room code and race id, and sees the others' cars with name tags plus a live **POS** counter.
5. The results table fills in as people finish. Press Enter to go back to the lobby, where the host can start a rematch. Anyone who arrives mid-race joins the next one.

How it works: each player shares a small status (name, car, distance raced, lane, speed and finish time) about 12 times a second, and the game smooths other cars between updates. Cars pass through each other; there are no collisions between players yet. Your friends need access to the artifact to join, so share it with them from its page on claude.ai.

## Small extras

- **Share your result.** After a race, press C or tap the yellow button to copy a short result with emoji: track number, time, car, split squares against your old best (green is faster, red is slower), close calls and your streak. If the browser blocks the clipboard, a box with the text pops up so you can copy it by hand.
- **Daily streak.** Finish the daily race on consecutive days to build a streak. It shows on the title and finish screens.
- **New-track countdown.** The title and finish screens count down to the next daily track, at your local midnight.
- **Pause.** P or Esc pauses a solo race, with Resume, Restart and Quit. The game also pauses itself if you switch tabs. Online races can't be paused.
- **Speed lines.** Pixel streaks fly past above about 200 km/h and during boosts.
- **Ghost car.** Your best run on each track is saved and comes back as a see-through car to race against. G turns it on or off. The browser keeps the 20 most recent ghosts.
- **Chiptune music.** Each theme has its own looping 8-bar tune, made in code with no audio files.
- **Near misses.** Passing traffic very closely without touching shows CLOSE!, gives a small speed kick and builds a combo.

## Coins and the garage

You earn coins every race:

| For | Coins |
|---|---|
| Finishing | 10 + 5 per lap |
| First daily finish of the day | 50 |
| Streak (on that first daily finish) | 10 per day, up to 100 |
| New personal best | 25 |
| Medals (first time you reach each one on a track) | bronze 25, silver 50, gold 100 (half in Free Run) |
| Close calls | 3 each, up to 60 |
| Online races | 10 for finishing, plus 40 / 25 / 15 for 1st / 2nd / 3rd |

The garage sells:

- **Cars:** Pip and Aster are free. Hauler costs 300, Ridge 400, Brute 600 and Vela GT 900.
- **Paint:** 4 colours are free, plus each car's own colour. The others cost 40 each.
- **Decals:** Stripes 80, Number 7 100, Checker 120 and Bolt 150.
- **Upgrades:** Engine, Grip and Boost, 3 levels each, costing 120, 250 and 450 per level. **Upgrades only count in Free Run**, so the daily race and online rooms stay fair. If the daily race or an online host picks a car you don't own, you get it on loan for that race.

Everything is saved in your browser.

## Medals

Every track has bronze, silver and gold target times, shown before the race starts. To work them out, the game runs a careful driver round that exact track off-screen, with your car, traffic and weather. A clean run gets silver and gold needs a very tidy run. The tuning may need adjusting after real playtesting.

## Free Run menu

Free Run opens a track picker with a card for each of the 5 tracks, showing a picture, your best time and medal. You also pick:

- **Laps:** 1 to 5.
- **Traffic:** Off, Light, Normal or Heavy.
- **Weather:** Clear, Night or Storm. Snow gets a blizzard, and Neon City has Night and Storm.
- **Track code:** type one, or press left or right for a random one.

Night darkens everything, adds stars and the moon, and turns on headlights and taillights. Storms add rain, spray and lightning, and lower grip by 12%. The host of an online room picks traffic and weather too. The daily race is always Normal traffic in clear weather.

## Daily leaderboard

LEADERBOARD on the title screen shows today's times from everyone who has access to the artifact. Press Enter to race today's leader's ghost.

- **Posting:** your best daily time and its ghost are posted under your racer name, never your account name. Press N to change your name or turn posting off. Turning it off removes your entry.
- **Who can post:** it uses the artifact's shared storage, so posting needs Contributor access or higher. Viewers can read the board but can't post.
- **Fair play:** impossible times are ignored. The owner of the artifact can delete any entry, which is the only real protection against someone faking a time.

## Next steps

More tracks and themes, car damage, a season ladder for online rooms.
