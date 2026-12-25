# Graphics in a real window, in CobaltC

Twelve programs. Each is a standalone `.cb` file with its build line, arguments and controls in the header comment; `cobc -v` reports "lowered pathless and decided" for all of them, and they are formatted with `cobfmt`.

| File | What it is | Try |
|---|---|---|
| `mandelzoom.cb` | `games/mandelzoom.cb` moved from the terminal into a 960×600 SDL2 window: a Mandelbrot dive to 1.6 trillion times magnification that you can steer with the mouse | `./mandelzoom`, `./mandelzoom 2`, `./mandelzoom 3` |
| `mandelzoomV2.cb` | `mandelzoom` again with the graphics card working out every pixel in an OpenGL shader, as deep as the first goes (forty doublings) though the card's floats are of 32 bits. About five times quicker a picture on this machine, and almost no processor time | `./mandelzoomV2`, `./mandelzoomV2 2`, `./mandelzoomV2 1 300 a.ppm` (no window shown), `./mandelzoomV2 check` (the card's pictures checked against the processor's, both timed) |
| `swarm.cb` | A formation shooter in a 960×540 window with sound: fifty creatures march, drop at each edge and speed up as they are thinned; you have a ship, four rocks for cover and three lives. It plays by the rules of the 1970s arcade formation shooters, with its own creatures, pictures and name | `./swarm`, `./swarm demo` (a bot plays) |
| `talons.cb` | A swooping shooter in a 720×840 window with sound: 36 birds fly in on curling paths, form up, then dive at your glider in ones and threes. An owl shot in a dive may drop a second glider for double fire; every fourth stage is a flypast for bonus points. It plays by the rules of the early-1980s arcade swooping shooters, with its own birds, pictures and name | `./talons`, `./talons demo` (a bot plays) |
| `shards.cb` | A drifting shooter in a 960×720 window with sound: a ship that turns, thrusts and coasts in a wrap-around field of crystal shards that split in two when shot, prowlers that shoot back, and a shield that breaks what touches it. It plays by the rules of the late-1970s arcade rock-breaking shooters, with its own filled-crystal look, shield and name | `./shards`, `./shards demo` (a bot plays) |
| `relay.cb` | A crossing game in a 672×696 window with sound: a courier robot hops over five lanes of factory carts, then rides moving slabs and blinking pads over a drop to plug into five docks, against a one-minute clock. It plays by the rules of the early-1980s arcade road-and-river crossing games, with its own robot, factory and name | `./relay`, `./relay demo` (a bot plays) |
| `pantry.cb` | A maze chase in a 630×702 window with sound: a mouse eats every crumb in a pantry while four cats hunt it, each in its own way; cheese turns the cats timid for a few seconds so the mouse can send them home. It plays by the rules of the early-1980s arcade maze chases, with its own maze, animals and name | `./pantry`, `./pantry demo` (a bot plays) |
| `summit.cb` | A climbing game in a 672×768 window with sound: a climber goes up ledges and rope ladders while a yeti rolls snowballs down; jump them for 100, smash them with an ice axe for 300, and reach the top before the bonus runs out. It plays by the rules of the early-1980s arcade ladder-and-barrel climbing games, with its own mountain, characters and name | `./summit`, `./summit demo` (a bot plays) |
| `defrag.cb` | A disk defragmenter to watch, in a 1280×800 window with sound, in the manner of the DOS disk optimisers of the early 1990s: a map of 2,496 clusters starts as a random number of files scattered in pieces and ends with every file whole and packed to the front. The disk is made up; the moves on it are real | `./defrag`, `./defrag 7` (the disk seed 7 gives), `./defrag check 500` (no window) |
| `derelict.cb` | A first-person corridor shooter in a 960×600 window with sound: three decks of a drifting spaceship, sliding doors, a keycard and a locked door before each lift, and three kinds of alien. It is drawn by ray casting, as the early-1990s shooters of its kind were, with its own ship, aliens and name; every wall pattern and creature is made in the source | `./derelict`, `./derelict demo` (a bot plays), `./derelict bot 7 20000` (no window) |
| `galaxies.cb` | Nothing to play: two spiral galaxies of 120,000 stars fall together in a 1280×800 window, draw each other out into bridges and long tails, part, fall back and merge, while the camera circles; then a new pair begins. A simulation, not a recording: every star is moved each step by the pull of both galaxies' centres | `./galaxies`, `./galaxies 3` (the pair seed 3 gives), `./galaxies tell 3` (no window) |
| `galaxiesV2.cb` | `galaxies` again with the graphics card doing the work, through OpenGL shaders: 750,000 stars, each a pixel of the window fine, moved and drawn on the card. About a tenth of the processor time of `galaxies` | `./galaxiesV2`, `./galaxiesV2 3`, `./galaxiesV2 stars 2000000`, `./galaxiesV2 check` (the card's work checked and timed), `./galaxiesV2 tell 3` (no card) |

`mandelzoom` controls: wheel zooms around the pointer, dragging moves the picture, space stops or resumes the dive, `1` `2` `3` pick a place, `r` goes back to the start, `p` saves a PPM, `esc` or `q` leaves.

`swarm` and `talons` controls: left and right (or `a` `d`) move, space or up fires and starts, `p` pauses, `m` mutes, `esc` or `q` leaves.

`shards` controls: left and right (or `a` `d`) turn, up (or `w`) thrusts, space fires and starts, down (or `s`) raises the shield when charged; `p`, `m`, `esc` as above.

`relay` and `pantry` controls: arrows (or `w` `a` `s` `d`) hop or turn, space starts; `p`, `m`, `esc` as above.

`summit` controls: left and right walk, up and down climb, space jumps and starts; `p`, `m`, `esc` as above.

`defrag` controls: space or `r` a new disk, up and down faster and slower (six speeds), `p` pause, `m` sound, `esc` or `q` leave.

`derelict` controls: left and right turn, up and down (or `w` `s`) walk, `a` `d` sidestep, space or ctrl fires and starts; `p`, `m`, `esc` as above. Doors open by themselves.

`galaxies` and `galaxiesV2` controls: space for the next pair, `p` pause, `esc` or `q` leave. They have no sound. `galaxiesV2` needs OpenGL 3.3 and its library (`libGL.so.1`) as well as SDL2's.

Build any of them with `cobc -o NAME NAME.cb`.

## How `mandelzoom` reaches SDL2

- **No binding and no C file.** The 16 SDL functions it uses are declared in the program as `unsafe extern fn`, and the constants it needs are written out as `const`.
- **The `unsafe` is in one place.** A `resource struct Screen` owns the window, renderer and textures and destroys them in its `drop`; the rest of the program calls its methods and has no `unsafe` block.
- **Events are read in checked code.** SDL writes an event into a 64-byte array of ours and `read_le` takes the fields out by their offsets, so no C struct is declared.
- **The library is named by its full path**, `/usr/lib/x86_64-linux-gnu/libSDL2-2.0.so.0`, because this machine has SDL2's library but not its development package. With `libsdl2-dev` installed the line can be `extern "SDL2";`.

## What changed in `mandelzoom` from the terminal version

- **Two qualities of picture.** While the view moves, a quick picture at half size is stretched over the window. When it rests, the full-size picture is drawn with four samples a pixel, 20 rows at a time from the top, so the window still answers while it sharpens.
- **The quick picture shrinks when frames get slow.** A frame over 50 ms drops it to a quarter and then a sixth of the window; under 10 ms it grows back.
- **Points inside the set are cheaper.** `escape` stops when the orbit returns to a value it has had. Before this, the third place took 89 to 162 ms a frame at half size.
- **The colours follow the depth**, not the frame number, so a view at rest is one fixed picture.
- **Ten threads a strip**, not sixteen, whatever the machine has; this one has 4 processors.

## What was checked, and what was not

On 2026-12-13:

- `cobc --unittest --run mandelzoom.cb`: 6 tests pass. They check `escape` against points whose fate is known and against a plain version with no shortcuts (10,800 points), the event decoding against SDL2's documented offsets, that zooming keeps the point under the pointer, that strips drawn on threads equal the picture one thread draws, and the PPM writer.
- **In a real window on this desktop:** all three places dived to the 1.6e+12 limit and sharpened. Screenshots of the screen showed the window, its title and the picture. Quick frames took 18 to 39 ms at the moments sampled at places 2 and 3.
- **Off-screen (`SDL_VIDEODRIVER=dummy`):** `./mandelzoom N 400 out.ppm` for N = 1, 2, 3 each exited 0 in 7 to 11 seconds and saved a 960×600 picture; the one for place 1 was looked at.
- **Failures:** an unavailable video driver and an unwritable save path each print a message and exit 1.

Not checked: the mouse and the keys with a real hand on them. The decoding of their events is tested, and the functions they call are tested, but nobody turned the wheel or dragged the picture. During one run the dive at place 1 stopped at the start while the desktop was in use, most likely because typing meant for another window reached this one; it was not reproduced.

## How `swarm` is put together

- **The game knows nothing of SDL.** `step` takes the held controls and moves the game one sixtieth of a second on; all its chance comes from one seed, so a seed and the same inputs are the same game. The tests and the bot play it with no window.
- **Everything seen is drawn in CobaltC**, a pixel at a time into a 320×180 picture: sprites written as rows of text, a 3×5 letter set, rocks that are a bitmap shots chip holes in. SDL only stretches the picture three times.
- **Sound is computed at start** (square waves and hiss that slide in pitch) and handed to SDL's queue; an `SDL_AudioSpec` is filled in as 32 bytes, as events are read as bytes. With no sound device the game runs silent.
- **`./swarm demo SEED STEPS FILE.ppm`** has the bot play that many steps as fast as frames come, save the picture and print the score.

Checked on 2026-12-13 for `swarm`:

- `cobc --unittest --run swarm.cb`: 12 tests pass. Among them: left alone, the formation turns 13 times and lands, as the geometry says it must; a shot takes one creature and scores 10, 20 or 30 by row; a shot into a rock removes at most the 13 pixels of its hole; three bolts end the game and a shield stops one; two games from one seed stay identical for 6,000 steps while the bot clears a wave.
- **Off-screen**, the bot played seeds 1 to 6 for 30,000 steps each (over eight minutes of game) with no fault. It was on waves 2 to 8 at the end with best scores of 6,780 to 9,630, having lost and restarted along the way.
- **Pictures** saved at steps 1, 200, 700, 1,500 and 9,000 of seed 7 were looked at, and a screenshot of the real window showed the game running in it.
- With the real sound driver the program opened, played 600 steps and exited 0.

Not checked for `swarm`: playing it by hand, the title and game-over screens by eye (a test draws both and checks only that every pixel is set), and the sound by ear; every live run was made with sound off.

## How `talons` is put together

- **Built on `swarm`'s frame.** The window, picture, letters, sound queue and demo mode are the same code, copied so the file stands alone; the game and its pictures are new.
- **One rule makes every curve.** A bird has a place, a heading and up to four points to pass; each step it turns at most a fixed angle toward the next point and flies on. Entry swoops, dives and the return home are only different lists of points.
- **The formation breathes:** its columns spread and close on a sine of the step count, and a formed bird sits exactly on its place.

Checked on 2026-12-13 for `talons`:

- `cobc --unittest --run talons.cb`: 11 tests pass. Among them: left alone, all 36 birds reach their own places; a dive goes below the glider, off the bottom and back to its place; an owl takes the two kestrels beside the one below it; a swift scores 50 and an owl needs two shots; the second glider doubles the fire and is lost before a life; a flypast forms nothing, fires nothing and pays 200 a catch; two games from one seed stay identical for 8,000 steps.
- **Off-screen**, the bot played seeds 1 to 6 for 20,000 steps each with no fault. Five reached stages 15 to 18 without losing the game; one lost at 53,410 points and started again.
- **Pictures** saved at four moments of seed 7 were looked at, and a screenshot of the real window showed the bot's game running in it. With the real sound driver the program opened, played 600 steps and exited 0.

Not checked for `talons`: playing it by hand, the title, flypast and game-over screens by eye, and the sound by ear. The difficulty was tuned only against the bot, which dodges better than a person and aims worse, so it may be too hard or too easy for you.

## How `shards` is put together

- **Built on `swarm`'s frame** like `talons`, with new game code.
- **Everything is a polygon.** A shard is ten points round a middle at uneven distances, the ship four; each is turned by arithmetic and filled a row of pixels at a time between the places its outline crosses the row. What lies across an edge of the field is drawn on both sides.
- **The field wraps**, and every distance in the game is measured the short way round.

Checked on 2026-12-13 for `shards`:

- `cobc --unittest --run shards.cb`: 14 tests pass. Among them: one step of thrust adds exactly 0.06 along the heading and speed tops out at 3.5; a big shard is seven pieces and 520 points in all; a shot lasts 44 steps and four fly at most; a shard takes the ship unless the shield is up, which holds 70 steps and recharges in 600; a new ship waits for room in the middle; a prowler crosses in about 420 steps and the small one is worth 800; a filled square has exactly 81 pixels inside and 40 on its outline.
- **Off-screen**, the bot played seeds 1 to 6 for 20,000 steps each with no fault, losing and restarting along the way.
- **Pictures** saved at three moments of seed 7 were looked at, the real window was opened with the bot playing, and with the real sound driver the program played 600 steps and exited 0.

Not checked for `shards`: playing it by hand (the bot never thrusts, so flying is covered only by tests), the title and game-over screens by eye, and the sound by ear.

## How `relay` is put together

- **Built on `swarm`'s frame**, with new game code.
- **Nothing in a lane is stored.** Where each cart or slab is at step t is computed from t, so whether a square will be safe some steps from now has an exact answer. The bot plays by asking that question before every hop.
- **Scoring:** 10 for each new row on a trip, 50 for a dock plus 5 for each second left, 200 for a battery, 1,000 for the fifth dock; each level runs 15% faster than the one before, up to 2.2 times.

Checked on 2026-12-13 for `relay`:

- `cobc --unittest --run relay.cb`: 12 tests pass. Among them: lane things keep their spacing and speed over 2,000 steps; a pad is there 150 steps, blinks 40 and is gone 50; a hop is one square and then a rest of 8 steps; a cart 16 long takes a robot from 12 pixels before it to 12 after and no further; a slab carries the robot at its speed and off the side; a dock takes a robot within 6 pixels, once; five docks make a level; the clock and three losses end the game.
- **Off-screen**, the bot played seeds 1 to 6 for 20,000 steps each with no fault; its best scores on the first three were 5,350 to 8,520, which is several levels cleared.
- **Pictures** saved at three moments of seed 2 were looked at, the real window was opened with the bot playing, and with the real sound driver the program played 600 steps and exited 0.

Not checked for `relay`: playing it by hand, the title and game-over screens by eye, and the sound by ear.

## How `pantry` is put together

- **Built on `swarm`'s frame**, with new game code.
- **The maze is 21 rows of text in the source.** A test checks it is mirror-symmetric, walled, and that a flood from the mouse's square reaches every open square.
- **Exact movement.** Places are in units, 20 to a square, and everything moves 2 a step, so a mover is exactly on a square's middle when it chooses a turn. Cats are slowed by skipping steps (one in six on level 1, one in twenty from level 4).
- **Four hunting rules:** straight at the mouse; four squares ahead of it; the far side of it from the first cat; and one that hunts from a distance but heads for its corner when within six squares. They alternate between roaming to their corners and hunting.
- **Scoring:** 10 a crumb, 50 a cheese, 200/400/800/1600 for cats sent home on one cheese, 100 a level (up to 500) for a berry, an extra mouse every 10,000.

Checked on 2026-12-13 for `pantry`:

- `cobc --unittest --run pantry.cb`: 12 tests pass. Among them: the maze checks above (160 crumbs and 4 cheeses, matching an independent count of the source text); the mouse runs to a wall, eats 10 a crumb and takes a turn it was told of in advance; the side passage wraps; a cat catches the mouse; cheese turns a cat about and timid and the mouse sends it home through the door; each cat's target; cats stay on the lanes for 4,000 steps and all four are out by step 700; the last crumb brings the next level.
- **Off-screen**, the bot played seeds 1 to 6 for 20,000 steps each with no fault. It is not good at this game: best scores of 1,840 to 4,230, mostly without clearing the first level. In the test's 20,000-step game on seed 8 it did clear one.
- **Pictures** saved at two moments of seed 7 were looked at, the real window was opened with the bot playing, and with the real sound driver the program played 600 steps and exited 0.

Not checked for `pantry`: playing it by hand, the title and game-over screens by eye, and the sound by ear. Whether the difficulty suits a person is unknown; the bot plans only one step ahead of the cats.

## How `summit` is put together

- **Built on `swarm`'s frame**, with new game code.
- **The mountain is two tables:** six ledges (each but the ground and the top stops short at one side, where snowballs drop off) and nine ladders. A test checks every ladder joins two ledges and every open end is over the ledge below.
- **A jump rises 23 pixels**, enough to clear a snowball and not enough to reach the next ledge 36 up. A fall of more than 28 loses the climber, so walking off a ledge's end is fatal.
- **Snowballs** roll toward each ledge's open end, fall to the next, and one time in four go down a ladder they pass. Each level they roll faster and come more often.

Checked on 2026-12-13 for `summit`:

- `cobc --unittest --run summit.cb`: 12 tests pass. Among them: the mountain checks above; a jump lasts 30 steps and rises between 21 and 23.5 pixels; a ladder takes 45 steps; a ledge's end is a fatal drop; over 29 seeds a snowball visits every ledge in turn, never rises, and leaves at the bottom; a jumped snowball is 100, a met one a life, one met with the axe 300; the axe needs a jump and stops ladder-climbing while held; the top pays the bonus and starts a quicker level; the bonus running out costs a climber.
- **Off-screen**, the bot played seeds 1 to 6 for 20,000 steps each with no fault, with best scores of 18,600 to 51,800 (several mountains climbed each).
- **Pictures** saved at two moments of seed 7 were looked at, the real window was opened with the bot playing, and with the real sound driver the program played 600 steps and exited 0.

Not checked for `summit`: playing it by hand, the title and game-over screens by eye, and the sound by ear.

## How `defrag` is put together

- **Built on `swarm`'s window, letters and sound**, with a disk model in place of a game.
- **The disk is a table of files and a map.** Each file lists the clusters that hold its pieces in order; the map says what each cluster holds. A random disk is 35 to 80 per cent full of files of 1 to 170 clusters, written in short runs wherever there was room, with 12 system clusters at the front and a few unmovable ones elsewhere.
- **The optimiser moves one cluster at a time**, and only ever into a free cluster. For each file in turn it clears the place the next piece belongs (sending whatever is there to the last free cluster) and brings the piece in.
- **Unmovable clusters:** a file that would be cut in two by one is not put there. The first waiting file that fits the gap is taken out of turn; if none fits the gap is left empty.
- **The screen shows the model, not a script:** blue is a file's cluster, orange the file being moved, yellow a cluster in its final place, white and green the cluster just read and just written.

Checked on 2026-12-13 for `defrag`:

- `cobc --unittest --run defrag.cb`: 8 tests pass. Among them: the optimiser's exact moves on five small disks worked out by hand; 79 random disks whose map and file lists agree, with widely differing numbers of files; 59 disks optimised with a check after every move that one cluster went to a free place, and at the end that nothing unmovable moved, every file is in order and no free space is left except gaps in front of unmovable clusters.
- `./defrag check 2000`: disks 1 to 2,000 (26 to 168 files each, up to 114 of them in pieces) all ended tidy with no file split.
- **Pictures** of the start, middle and end of disk 7 were looked at; the real window was opened; with the real sound driver the program ran 300 frames and exited 0; a bad video driver and an unwritable picture path each exit 1 with a message.

Not checked for `defrag`: the keys by hand, and the sound by ear.

## How `derelict` is put together

- **Built on `swarm`'s frame**, with new game code.
- **A deck is 18 rows of text**, 24 squares wide: three kinds of wall, doors, the locked door, and where everything starts. A test checks each deck is walled, that every open square can be reached, and that the lift can be reached only through the locked door.
- **Ray casting:** for each of the 320 columns one ray is walked square by square (`cast`) to the first wall or shut door. The wall is drawn as a strip 240 / distance pixels high, from a 64×64 pattern worked out by `texel`, darker with distance.
- **Things on the floor** (aliens, pickups, the lift's beacon) are sorted farthest first and drawn column by column only where no wall is nearer.
- **Doors** slide aside when you or a woken alien come near, and a ray passes where the door has left. The locked one needs the card.
- **Aliens** sleep until they see you or hear a shot within ten squares' walk. They find you round corners by a table of each square's steps from yours. Crawlers and brutes bite; spitters stand off and spit. Each time round the three decks they are tougher, quicker and hit harder.
- **The blaster** hits the nearest alien within a third of a square of your line of fire with nothing between. An empty one regains a shot every second and a half.

Checked on 2026-12-13 for `derelict`:

- `cobc --unittest --run derelict.cb`: 12 tests pass. Among them: the deck checks above; rays from known places meet the right wall at distances worked out by hand, and stop at a door until it is open; walking pace, turning direction and stopping a body's width from a wall; a door opens, lets you through and shuts, and the locked one waits for the card; shots hit what is ahead and in sight and not what is aside or behind a wall, and a brute takes 4 to 6; an alien behind a shut door sleeps, wakes at a shot, comes through and bites; pickups; the lift brings the next deck; an alien in front of a wall is drawn and one behind it changes no pixel.
- **Off-screen**, `./derelict bot N 20000` for seeds 1 to 6 ran with no fault; the bot got to deck 9 or 10 each time and lost 0 to 2 lives.
- **Pictures** from ten moments of seed 7 were looked at (walls, doors, pipes, pickups, a crawler alive, dying and dead), the real window was opened with the bot playing, and with the real sound driver the program played 400 steps and exited 0.

Not checked for `derelict`: playing it by hand, the title and game-over screens by eye, and the sound by ear. The bot aims perfectly, so its easy passage says little about how hard the game is for a person.

## How `galaxies` is put together

- **The method is Toomre and Toomre's of 1972.** Each galaxy is a heavy centre with stars in orbit about it. The centres pull on each other and on every star; a star pulls on nothing. That is enough to make tidal tails, and it lets 120,000 stars be moved in a few milliseconds.
- **The orbit:** the two start 8 units apart with the speed of a fall from rest far away, aimed to pass 1.3 to 1.9 apart. A drag on the centres when they are close stands for the slowing real galaxies get from the stars they stir up; without it they would part for ever (a test checks that they do).
- **Units:** with a centre's mass 10¹¹ suns and a unit of length 10 kiloparsecs, one step is about 0.94 million years. The caption's years come from that and are no more exact than those two round numbers.
- **The picture is built like a photograph.** Each star adds its colour to the four pixels round where it falls; the sums are blurred at quarter size for glow; and a film-like curve turns light into brightness, applied to the brightest colour so that hue survives.
- **Speed:** the picture is 640×400, stretched smoothly to the window. Only squares of the picture that hold light are developed. Four threads move the stars. The file ends with notes on what was measured: among them why the graphics card is idle in this version, and a one-line slip that made an earlier build 14 times slower under the compiler of 13 December 2026 (Update 224), which Update 225 mended.

Checked on 2026-12-13 for `galaxies`:

- `cobc --unittest --run galaxies.cb`: 9 tests pass. Among them: two centres with no drag keep their energy (to 2 parts in 10,000), their angular momentum and their common centre, pass at the distance a closed form gives (1.5286 for the case tried, to 0.003), and never come back; with the drag, 24 seeds each pass at 1.2 to 2.0, part again and merge; a star on a circular orbit stays within 2 per cent of its radius and is back on time, at three radii; every star of a new galaxy is bound to its centre; a pass leaves no star flung at step 350 and hundreds by step 1,000; `project` against six hand-worked cases, and a lone star is drawn where it says; light is shared among four pixels with none lost; the developed picture keeps colour order and wipes the plate.
- `./galaxies tell N` for seeds 1 to 6: all merge, after 1.5 to 3.0 billion simulated years.
- **Pictures:** sheets of 8 moments of seed 3's whole encounter were looked at, and the real window was photographed 12 seconds in. Its caption read 652 million years, which is the full pace of sixty steps a second on this machine.
- A bad video driver and an unwritable picture path each exit 1 with a message.

Not checked for `galaxies`: the keys by hand, more than one encounter in a row in the real window, and how it runs on a slower machine (it is written to draw thirty pictures a second there and keep the story's pace, but that path was not exercised).

## How `mandelzoomV2` is put together

- **The difficulty:** a shader's floats are of 32 bits, enough for about 14 doublings of the dive; `mandelzoom` has 64 and goes 40.
- **The way round it (perturbation):** the processor, in CobaltC, works out the path of one point, the middle of the view, in 64 bits: at most 3,000 numbers, sent to the card as a texture for each picture. The card's shader works out for each pixel only how far its path is from that one, which is a small number that 32 bits hold well. When the sum loses its footing the pixel starts again from the beginning of the path (rebasing).
- **`escape_near`** is the shader's sum written again in CobaltC with the same 32-bit floats, so the method can be tested with no card.
- **Moving and at rest,** as in `mandelzoom`: a moving view is drawn at full size, a half, a quarter or a sixth, whichever the card keeps up with, and stretched; at rest it is drawn again with four samples a pixel, twenty rows a frame.
- **No spinning:** to time the card the program must wait for it. OpenGL's call for that (`glFinish`) kept a processor fully busy with this driver, so the program sets a fence and sleeps a millisecond at a time until the card passes it.
- The controls and command line are `mandelzoom`'s; the keys are the same.

Checked on 2026-12-14 for `mandelzoomV2`, on an NVIDIA GeForce GT 710 (driver 470, OpenGL 3.3 context):

- `cobc --unittest --run mandelzoomV2.cb`: 10 tests pass: the six of `mandelzoom`, and four new ones, among them the shader's sum done in CobaltC against 64-bit floats at 11 depths in each of the three places. No test touches the card.
- `./mandelzoomV2 check` does, and passes. At each place, every 8 doublings, it compares the card's counts for 36,000 pixels with the processor's.
  - **The pictures are not identical, and cannot be.** Where the set's threads are finer than a pixel, a pixel's colour hangs on the last bits of the sum. In Seahorse Valley about 90% of pixels are the same, 8% differ by what a quarter of a pixel's move would do, and 2% by more. In the other two places 97.6% to 99.9% are the same.
  - **The measure used:** the 64-bit picture compared with itself when every sample is moved a thousandth of a pixel has 5% of pixels differing by more than that in Seahorse Valley, against the card's 2%. The check requires the card to be no further off than that, and it is, everywhere down to 32 doublings.
  - **The deepest view (40 doublings) is shown and not judged:** there the processor's 64-bit sums are at their own limit, and 10% of Seahorse Valley's pixels differ. Which of the two is nearer the truth there was not found out.
  - **Time for a 960×600 picture:** the card 7 to 380 ms, the processor's ten threads 40 to 1,800 ms; the card is quicker by 2.5 to 6.5 times, most often about 5.
- **Pictures** saved from runs with no window shown were looked at: Seahorse Valley magnified 424,000 times and the spiral 176,000,000,000 times, both sharp and clean. The real window was photographed 12 seconds into a dive.
- **Processor time** in those 12 seconds: under half a second (shown as 0), against 32 seconds across the four processors for `mandelzoom`. Before the fence was put in, it was 11.
- A bad video driver and an unwritable path each exit 1 with a message.

Not checked for `mandelzoomV2`: the mouse and keys by hand (the code is `mandelzoom`'s, but nobody has dragged this window), any other card or driver, and a card without float textures.

## How `galaxiesV2` is put together

- **Who does what.** The processor, in CobaltC, works out the two centres' path (a dozen numbers a step), the stars' first places, the camera and the words. The card does everything that is done once for each star or each pixel.
- **Shaders** are small programs in OpenGL's own language, GLSL, kept in the `.cb` file as lines of text and compiled by the card's driver when the program starts. There are nine, making six programs: one moves a star, two put a star (of a galaxy, of the sky) in the picture, one shrinks, one blurs, one finishes a pixel.
- **The stars live on the card.** They are sent once for each encounter. Each step the card reads them from one pair of buffers and writes them, moved, to another (transform feedback); they never come back, except in `check`.
- **The picture** is the same photograph as before, made by the card: every star's light added into a picture of floats, two glows (a quarter and a sixteenth of the size, blurred), and the curve. It is made at the window's full 1280×800 where `galaxies` makes 640×400 and stretches it.
- **OpenGL is reached as SDL2 is:** `unsafe extern fn` declarations against `libGL.so.1`, with no C written. The constants are OpenGL's published numbers, typed in; the machine has no headers to take them from.

Checked on 2026-12-14 for `galaxiesV2`, on an NVIDIA GeForce GT 710 (driver 470, OpenGL 3.3 context):

- `cobc --unittest --run galaxiesV2.cb`: 10 tests pass: the eight of `galaxies` that do not concern its drawing, and two new ones (a show whose stars have gone to the card runs the identical course; the sky's stars and the shaders' text). No test touches the card.
- `./galaxiesV2 check` does, and passes:
  - **Movement.** 100,000 stars moved 1,500 steps by the card (32-bit floats) and by the processor (64-bit) differ by 0.00025 of a unit on average at the end, which is a fortieth of a pixel. 176 of them differ by more than a pixel: stars that pass close by a centre are thrown one way or another by the least difference. The check allows 1,000.
  - **Drawing.** One star alone is drawn in the pixel `project` names, and 0.9997 of its light arrives.
  - **Time.** With 750,000 stars a step takes 3.1 ms and a picture 10.4 ms. A million take 4.1 and 13.1, which is why the number is 750,000: the two must fit in a sixtieth of a second.
- **Pictures** of seed 3 were looked at from runs with no window shown (first pass, merged remnant), and the real window was photographed 12 seconds in: 646 million years, which is full pace.
- **Processor time:** in those 12 seconds `galaxiesV2` used 1 second of processor time and `galaxies` 11.
- A run of 3,100 frames went through the merger and into the next pair without fault; two million stars ran. A bad video driver, a driver with no OpenGL and an unwritable path each exit 1 with a message.

Not checked for `galaxiesV2`: any other card or driver (Intel, AMD, Mesa), the keys by hand, and what happens when the card is too slow for thirty pictures a second.

## Limits

- `mandelzoom`'s window is a fixed size and there is no text in it: the status is in the title bar. The other limits below are `mandelzoom`'s too.
- Deep in Seahorse Valley a frame at half size took up to 293 ms before the coarser levels were added; there the dive now runs at a quarter or a sixth of the window and looks soft until it rests.
- Magnification stops at 1.6e+12, where 64-bit floats can no longer tell neighbouring pixels apart.
- The event offsets are SDL2's. SDL3 lays its events out differently.
- `swarm` plays one sound after another, not mixed, and drops short ones when more than a tenth of a second is waiting. Its best score lasts only until the window closes.
- `talons` draws its birds upright whichever way they fly, and shares `swarm`'s sound limits. Its window is 840 pixels tall, which needs a screen of 900 or more.
- `shards`, `relay`, `pantry` and `summit` share `swarm`'s sound limits and keep their best score only until the window closes. Each has one layout: `pantry` one maze, `summit` one mountain, `relay` one set of lanes, made harder by speed alone.
- The seven files repeat the window, picture, letter and sound code, about 600 lines each, because every program here is standalone.
- `defrag` optimises a made-up disk in memory; it reads and writes no real disk. On a disk much smaller than the one on screen a large file may have no gap between unmovable clusters to fit in, and then stays in two pieces, which the screen reports.
- `derelict` has three decks, repeated with tougher aliens; floors and ceilings are plain shades; there is no mouse look and no map on screen.
- `galaxies` is not a full N-body simulation: stars feel the two centres only, never each other, and the drag that makes the centres merge is a stand-in with a strength chosen by eye. The merged remnant is therefore only roughly what a real merger leaves.
- `galaxiesV2` moves its stars with 32-bit floats. That changes no picture a person could tell from the other, but a star's path is not the same star's path in `galaxies` once it has passed close to a centre.
- `mandelzoomV2` on this card is no smoother to watch deep in the dive than `mandelzoom`: a full-size picture there takes the card 70 to 270 ms, so the moving view is drawn at a quarter size and sharpens when it stops. The gain is the processor left free and the sharpening done sooner.
