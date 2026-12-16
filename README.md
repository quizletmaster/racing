# Daily Dash

![Daily Dash](thumb.png)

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
| H | Horn (rivals just ahead in your lane move over) |
| V | Watch the replay (on the results screen) |
| E / Left Shift, Q / Left Ctrl | Gear up / gear down, when Gears is set to Manual in Settings |

**Controllers** (Xbox or PlayStation layout): stick or d-pad steers, RT or A is gas, LT or X brakes, Start pauses, RB/LB shift gears in manual, Y is the horn. In menus the d-pad or stick moves, A picks and B goes back. Inside the claude.ai frame the browser may not allow controllers; they work when the game is opened on its own.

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
4. **Seeded track generator with an 8-place daily rotation.** The same key always builds the same track: `DAILY-YYYY-MM-DD` for the daily race, or a 4-letter code for Free Run. That same function is what online rooms will use. The theme rotates every day:

   | Day | Theme | Character |
   |---|---|---|
   | 1 | Frostbite Pass | snowy and twisty, with less grip and falling snow |
   | 2 | Sunscorch Dunes | big dunes and long sweepers; sand off the road is very slow |
   | 3 | Sunset Coast | fast sweepers, palms, a sun over the sea |
   | 4 | Pine Valley | rolling hills and mixed corners |
   | 5 | Neon City | night streets with sharp corners; building walls stop you hard |
   | 6 | Volcano Ridge | lava fields, glowing rocks, falling embers; tight and hilly |
   | 7 | Maple Hollow | golden fields and red and orange maples; wet leaves cost a little grip |
   | 8 | Lunar Loop | grey craters under a starry sky with the Earth overhead; very little grip |

   The first three daily tracks (13 to 15 December 2026) kept the old 5-place order, so old times and ghosts still match. From 16 December the rotation runs through all 8.

   Each theme has its own sky, mountains, roadside scenery, road colours, grip level and type of road. Sharp corners get chevron warning signs.

A race is 2 laps, roughly 60–90 seconds. Your best time for each track is saved in the browser.

## Testing a specific track

- `?theme=0..7` opens Free Run on that theme.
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

How it works: each player shares a small status (name, car, distance raced, lane, speed and finish time) about 12 times a second, and the game smooths other cars between updates. Players can bump each other. Your friends need access to the artifact to join, so share it with them from its page on claude.ai.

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

Free Run opens a track picker that scrolls through all 8 tracks, showing a picture, your best time and medal. You also pick:

- **Laps:** 1 to 5.
- **Traffic:** Off, Light, Normal or Heavy.
- **Weather:** Clear, Night or Storm. Snow gets a blizzard, and Neon City has Night and Storm.
- **Track code:** type one, or press left or right for a random one.
- **Rivals:** off, or 3 or 5 CPU rivals on easy, medium or hard.

Volcano Ridge's storm is an ash storm, and Lunar Loop has no weather at all. Night darkens everything, adds stars and the moon, and turns on headlights and taillights. Storms add rain, spray and lightning, and lower grip by 12%. The host of an online room picks traffic and weather too. The daily race is always Normal traffic in clear weather.

## Daily leaderboard

LEADERBOARD on the title screen shows today's times from everyone who has access to the artifact. Press Enter to race today's leader's ghost.

- **Posting:** your best daily time and its ghost are posted under your racer name, never your account name. Press N to change your name or turn posting off. Turning it off removes your entry.
- **Who can post:** it uses the artifact's shared storage, so posting needs Contributor access or higher. Viewers can read the board but can't post.
- **Fair play:** impossible times are ignored. The owner of the artifact can delete any entry, which is the only real protection against someone faking a time.

## Crashes and damage

Hits throw pieces of your car across the road: paint chips, black trim and glass. The screen flashes and shakes, the sound has a crunch, a thump and breaking glass, and phones buzz. Your car gets visibly dented over the race, and a hard hit spins it out. Traffic you hit wobbles and brakes. Screen shake and vibration can be turned off in Settings.

## CPU rivals

Rivals drive the track's ideal line at a skill level and are paced against **your** car's medal times, so they stay fair whatever you drive:

| Level | Finishes around |
|---|---|
| Easy | between bronze and silver |
| Medium | silver |
| Hard | between silver and gold |

They slow for traffic and change lanes to get past, close up a little when far behind, and can be bumped (they get dented too). A **POS** counter shows your place, and the finish screen lists everyone's times. Winning pays 40 coins (25 for 2nd, 15 for 3rd), halved in Free Run.

## Career

CAREER on the title screen has three cups of four events: **Rookie**, **Pro** and **Legend**. Each event sets the place, laps, traffic, weather and rivals, and has a goal: finish in the top 3, win, or beat the silver or gold time. Meeting a goal the first time pays 60 to 500 coins, and finishing every event in a cup opens the next one. Your garage upgrades count in Career.

## Weekly challenge

WEEKLY is one track, one car and 5 hard rivals over 3 laps, the same for everyone from Monday to Sunday. Finishing it pays 40 coins once a week, and winning pays 150 once a week. Upgrades don't count, so it's a fair fight.

## Achievements and profile

PROFILE shows your stats (races, wins, distance, top speed, gold medals, close calls, best combo, crashes, best streak, coins earned, career and places) and 22 achievements, such as *Clean Run* (2+ laps without a hit), *Needle Threader* (a close-call combo of 5), *Globetrotter* (finish in all 8 places) and *Legend* (all 12 career events). Each one pays coins once and pops up a banner when you earn it.

## Settings

Music and sound volume, km/h or mph, screen shake, vibration, first-race tips, big touch buttons, minimap, racer name and a reset. Phones held upright get a "turn sideways" prompt, which can be dismissed.

## Minimap

A small map in the corner draws the lap from the track's corners and shows you (green), rivals (orange), online players (pink) and your ghost (blue). It can be turned off in Settings.

## Supercar Pack

Five original hypercars, each based on a type of real-world hypercar (researched for proportions, speed, sound and what the back looks like), with made-up names and no badges:

| Car | Type | Top speed | Character | Price |
|---|---|---|---|---|
| Filigree V12 | jewel-like art piece, gold and carbon, four pipes in a diamond | ~324 km/h | lightest, rear drive, deep V12, best with manual gears | 1,500 |
| Scarlet Vee | red racer with a chopped tail and pop-up spoiler | ~320 km/h | quickest all-rounder, raspy jet-like V6 | 1,800 |
| Ember Longtail | papaya, see-through light outlines, wing that rises when braking | ~329 km/h | rear drive and tail-happy, the drift car | 2,000 |
| Hexfang V12 | lime wedge with chevron lamps and hex pipes | ~334 km/h | all-wheel-drive launch beast, screaming V12 | 2,200 |
| Sovereign 16 | two-tone blue and carbon, one full-width light bar, airbrake | ~363 km/h | unbeatable top speed, heavy in corners | 3,000 |

The whole pack costs 7,000 coins (a 3,500 saving), and less if you already own some of it. **Test drives are free** from the SUPERCARS screen; they pay no race coins. An ad on the title screen shows the newest pack you don't own yet. More packs are planned: each is one more entry in `PACKS`, with its cars added to `CARS`.

## Rally Pack

Five original rugged machines (knobby tyres, high clearance, mud flaps, roof racks and spares). They get extra grip on dirt and barely slow down off the road, and they **shove traffic out of the way** instead of stopping dead when they hit it. The monster truck **drives right over cars and flattens them**.

| Car | Type | Top speed | Character | Price |
|---|---|---|---|---|
| Gravel Ghost | rally hatch with a roof wing and livery | ~233 km/h | nimble, quick off the line, flies on gravel | 1,200 |
| Serengeti 4x4 | safari wagon with roof rack, spare on the door, ladder and snorkel | ~243 km/h | heavy, shoves cars aside | 1,400 |
| Dune Raider | desert rally raider with two spares in a mesh tail | ~261 km/h | fast on any ground | 1,800 |
| Sandlash | trophy truck with an open tube cage and long-travel shocks | ~268 km/h | long legs, big jumps | 2,200 |
| Ironhoof | monster truck on giant tyres, flames on the tailgate | ~233 km/h | flattens traffic, 4.5 tonnes | 3,000 |

The whole pack is 6,500 coins. **CAR PACKS** on the title screen has a tab for each pack, with free test drives. Crushed cars pay coins, and there are badges for flattening 10 cars and shoving 25.

**Savanna Rally** is a tenth place: a dirt road through dry grassland with acacia trees, termite mounds, giraffes and zebras under a snow-capped mountain. Road cars lose grip on the dirt; rally cars don't. It's in Free Run, the weekly challenge and online rooms.

## World Pack (expansion)

Volcano Ridge, Maple Hollow, Lunar Loop, Jump Park and Savanna Rally are the **World Pack**, 5,000 coins (B in Free Run, or the BUY WORLD button). Without it you can still race those places when the daily race, the weekly challenge, a career event or a friend's room lands there, and Free Run lets you take them for a free test drive with no coins. Places you had already raced before the expansion existed stay yours. Owning the pack lets you pick them in Free Run, in the track editor and as a room host.

## Track editor

Free Run > T (or BUILD A TRACK). Build a lap from up to 60 pieces: straight, curve left/right, sharp left/right, S-bend, hill up/down, chicane and jump ramp. Pick the place and laps, see the lap drawn as a map, test drive it, and share it as a code such as `E02SCSDUWSHSJSQS` (place, laps, then one letter per piece). Anyone can load the code and get the exact same track. Home-made tracks are for fun: they pay no coins and do not count for stats, missions or badges (the same goes for test drives). Traffic scales with the length of the track, so short and long tracks are just as busy as normal ones.

## Slipstream, damage and sound

- **Slipstream:** tuck in behind a car or rival (within about 15 m, same lane) and drag drops by up to 35%; SLIPSTREAM shows with wind streaks.
- **Damage slows you:** a battered car loses up to 30% power and 10% grip and smokes. Settings > Damage > Looks only turns this off.
- **Engine voices:** V8 rumble, V12 wail, turbo whistle, electric whine and buzzy micro engines, by car. Rain hiss in storms, wind that grows with speed and in blizzards and ash storms.

## Tuner, Micro and Future packs

| Pack | Cars | Price |
|---|---|---|
| Tuner | Nitro Hatch, Booster Van, Katana Drift, Kaze GT, Midnight R: wings, wide arches, neon underglow, liveries and big exhausts | 4,500 |
| Micro | Bubble One, Trike, Kei Truck, Kei Box, Putt Putt (a golf cart): slow but narrow, so they slip past traffic that would stop a normal car | 1,800 |
| Future | Nova Pod and Hoverjet (hover cars, no slowdown off the road), Prism Truck (armoured, shoves traffic), Pulse GT, Volt X (electric, 0-100 in 2.9 s) | 9,000 |

The title-screen ad rotates between these three packs. The pack screen has a **BUY COINS** button that opens a **placeholder** coin shop: it shows example prices but takes no payment and asks for no card details. Real purchases would need an adult's account with a payment provider and a server.

Jumps now use arcade gravity (falls about twice as fast, and faster on the way down than up); the Lunar Loop still floats a little.

## Mod shop

GARAGE > MOD SHOP, for any car you own. Mods count in Free Run and Career only, so the daily race, the weekly challenge and online rooms stay fair.

**Parts** (3 levels each, 120 / 250 / 450 coins):

| Part | What it does |
|---|---|
| Engine | +7% torque a level |
| Tyres | +3.5% grip a level |
| Nitro | boost pads push 25% harder a level |
| Brakes | +10% stopping a level |
| Suspension | less slowdown off the road, a little more grip |
| Overdrive | a taller 6th gear (0.86 to 0.71): more top speed when the engine can pull it |
| Lightweight | -4% weight a level |
| Bull bar | shove traffic aside instead of stopping, +2% weight a level |

**Tuning** (free, 7 steps each): suspension soft/stiff, brake bias front/rear (rear makes the tail slide when you brake into a turn, good for drifting), gearing for acceleration or top speed, downforce low/high (grip against drag), and steering slow/quick. The screen shows your car's top speed, 0-100, grip, brakes and weight against stock as you change things.

## Replays

Every race is recorded: your car, the rivals, and every car you crushed or shoved. On the results screen press V or tap REPLAY. Switch between the CHASE, TV (trackside, cuts as you pass) and HELI cameras with left/right, change speed from 0.25x to 4x with up/down, Enter pauses and Esc goes back.

## Online tournaments

In an online room the host can set MODE to **CUP OF 4 RACES**. The cup picks four different tracks; points are 10, 8, 6, 5, 4, 3, 2, 1 for each finish. Points show next to every name in the lobby and under the results, and everyone's screen keeps the same table. After the 4th race the cup winner is shown, and prizes are 150 / 90 / 60 / 30 coins by final place, plus 20 season points and the Cup Winner badge for the winner. Enter then starts a new cup.

## Manual gears, horn and mirror

- **Manual gears:** Settings > Gears > Manual. E or Left Shift shifts up, Q or Left Ctrl shifts down (RB/LB on a controller, + and - buttons on phones). The engine bounces off the rev limiter if you don't shift, a SHIFT light flashes near the redline, and a downshift that would over-rev the engine is refused. Shifting at the redline is a little quicker than the automatic.
- **Horn:** H, Y on a controller, or the horn button on phones. Rivals just ahead in your lane move over. Each car has its own pitch.
- **Rear-view mirror:** a strip at the top of the screen shows the road and every car behind you, with headlights at night, and flashes red when someone is right on your bumper. It can be turned off in Settings.

## Jumps, Jump Park and drifting

- **Jumps:** the car now has its own height. When the road drops away faster than gravity can pull it down, the car flies, with a shadow on the road, the camera rising with it, and a dusty landing; heavy landings shake the screen and cost a little speed. You can fly over traffic. Air time pays coins (up to 60 a race). On the Lunar Loop gravity is lower, so jumps float.
- **Jump Park:** a ninth place, a stunt arena with grandstands, tyre walls, cones and striped ramps with JUMP signs. It's in Free Run, the weekly challenge and online rooms, but not in the daily rotation. Volcano Ridge and Lunar Loop also get a few ramps.
- **Drift scoring:** sliding through corners at speed builds a DRIFT score with a growing multiplier. It's banked when you straighten up and lost if you crash. Drift points pay coins (up to 80 a race).

## Daily twists

From 16 December 2026, about 4 in 10 days get a twist, the same for everyone: **Mirror Track** (every bend goes the other way), **Rush Hour** (heavy traffic), **Boost Bonanza** (12 pads a lap), **Night Race**, **Van Day** (everyone in the Hauler) or **Supercar Day** (everyone gets the Sovereign 16 on loan). The title screen shows the day's twist.

## Daily missions

MISSIONS on the title screen shows 3 jobs a day (easy, medium, hard), the same for everyone, such as "Get 12 close calls in one race", "Finish a race in Lunar Loop" or "Earn a gold medal". They pay 30, 60 and 120 coins, plus a 100-coin bonus for doing all three. You get one free reroll a day, and progress bars show your best so far.

## Online seasons

Each month is a season. Online races give season points (10 for finishing plus 25 / 15 / 8 / 4 for 1st to 4th, scaled down in small rooms). Ranks are Bronze, Silver (100), Gold (250), Platinum (500) and Diamond (900). Your rank badge shows next to your name in the lobby and on your profile. When a new month starts you get coins for the rank you ended on (50 to 800). Seasons are kept on your device.

## Ideas for later

Brainstormed and not built yet, roughly from quickest to biggest:

- **Photo mode:** pause, hide the HUD, move the camera, save a PNG.
- **Drift leaderboard:** a shared board for the best drift score of the day.
- **Arcade mode:** checkpoints add time to a countdown clock, classic arcade style.
- **Weekly leaderboard:** a shared board for the weekly challenge (needs a new storage rule).
- **Shared season ladder:** season points on a board everyone can see (needs a new storage rule).
- **More packs:** a Classics Pack, a Kei and Tuner Pack, and a secret car unlocked by the Legend achievement.
- **Save replays:** keep your best run's replay per track, and share it.
- **More places:** a rainy Tokyo-style expressway, a beach boardwalk and a frozen lake with ice-road physics.
- **Car colours from photos:** pick a paint from any picture.

