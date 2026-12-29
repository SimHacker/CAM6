# Cellular automata: CAM6, CelLab, von Neumann's constructor, and Sandspiel

A cellular automaton is a grid of cells, each with a small state, all updated together by one rule
that looks only at each cell's neighbors. Simple rules make lifelike, chemical and computational
behavior. Don Hopkins wrote CAM6.js in 2013, a JavaScript simulator of Tommaso Toffoli and Norman
Margolus's CAM-6 cellular automata machine, and has written about cellular automata on Hacker News
many times. This page gathers those writings, refined, with links to the originals and into
[CAM6.js](javascript/CAM6.js).

Try it: [donhopkins.com/home/CAM6](https://donhopkins.com/home/CAM6).

## The people

WWSFF character folders hold more about each.

- **[Tommaso Toffoli](https://en.wikipedia.org/wiki/Tommaso_Toffoli)** and
  **[Norman Margolus](https://en.wikipedia.org/wiki/Norman_Margolus)** built the CAM-6 at MIT,
  a hardware cellular automata machine on a PC card programmed in Forth, and wrote *Cellular
  Automata Machines: A New Environment for Modeling* (1987).
  ([Toffoli](https://github.com/SimHacker/WillWrightShowForFood/tree/main/characters/tommaso-toffoli),
  [Margolus](https://github.com/SimHacker/WillWrightShowForFood/tree/main/characters/norman-margolus))
- **[Rudy Rucker](https://en.wikipedia.org/wiki/Rudy_Rucker)**, mathematician and science fiction
  writer, and **[John Walker](https://en.wikipedia.org/wiki/John_Walker_(programmer))**, founder of
  Autodesk, made CelLab, a cellular automata laboratory Autodesk published for the PC.
  ([Rucker](https://github.com/SimHacker/WillWrightShowForFood/tree/main/characters/rudy-rucker),
  [Walker](https://github.com/SimHacker/WillWrightShowForFood/tree/main/characters/john-walker))
- **John von Neumann** designed the first self-reproducing cellular automaton, with 29 states.
- **Max Bittker** made Sandspiel, and with **Lu Wilson** (TodePond) made Sandspiel Studio.

## CAM6.js

CAM6.js reimplements the CAM-6 in JavaScript, data driven and modular, with comments throughout
explaining its architecture. Rules can be lookup tables, as on the CAM-6, defined in JavaScript
instead of Forth, or hand-written functions, among them heat diffusions with error-diffusion
dithering and von Neumann's 29-state automaton. It runs fast in plain, unoptimized JavaScript,
which Don credits to the Self project's technology, which found its way into Java and JavaScript.

- [CAM6.js source](javascript/CAM6.js)
- [Toffoli and Margolus's book](https://donhopkins.com/home/Tommaso_Toffoli_Norman_Margolus_Cellular_Automata_Machines.pdf)

## How it grew

From the comments at the top of CAM6.js: it began as a CAM-6 simulator in C and Forth, compatible
with Toffoli and Margolus's Forth software. Don found the hardware and the book, wrote an emulator of
the hardware in C, linked it into Mitch Bradley's Sun Forth, and made Forth maps of its data
structures, so the book's rule programs ran on the simulator. Then it took on a life of its own,
with many more rules and image-processing effects, and was translated to C++ and Python, and finally
rewritten from the ground up in JavaScript.

## Rules you can play

The CAM-6's neighborhoods are its address lines: Moore's eight neighbors and the center, von
Neumann's four, and Margolus's rotationally symmetric blocks, good for billiard balls, with an extra
phase of time. Beyond the book's rules (billiard balls, critters, Tron, Brian's Brain, Life), Don's
own include:

- **The worms**, Belousov–Zhabotinsky reactions in three temperaments: yuppie worms, uptight and
  angular; middle-class worms, rolly-polly; and bohemian worms, rough and rustic.
- **The marbles**, heat diffusions that carry the remainder of each average on to the next cell,
  like error-diffusion dithering, so heat tunnels through several cells a frame. They wrap from 255
  to 0 and boil. Wavy, fiery, freaky, twisty, twistier and fuzzy marble choose among sixteen
  convolution kernels by a phase offset that shifts with time, with each cell's value, and with x
  and y, which stirs, twists and zigzags them. The "frob" target heats or cools the whole system,
  and the mouse wheel does it by hand.
- **Funky Flower**, where the top four bits of each cell choose its kernel, so you paint planets
  and moons that each flow their own way in a wrapped universe.
- **RISCA**, the ridiculous instruction set cellular automaton: the top four bits are an opcode and
  the bottom four the data, so you paint with rules, Life beside Brian's Brain beside copiers that
  slide data off in one direction, logic gates, and TORBEN, a more turbulent ANNEAL that slithers
  over everything like gray goo.

## SimCity and live performance

SimCityNet for Unix has the cellular automata built in, drawn with SimCity's own tiles: traffic,
grass and fire happen to be in an interesting order, the editing tools paint cells, and the monster
still stomps around. The same code also ran full screen in a framework for performing live graphics
to music, with drawing tools, a joystick, overlapping rectangles each running its own rule, rules
that keep symmetry, and Freaky Putty, Don's Interval Research video effect, feeding a camera's video
back through the cellular automata at parties and raves, where people saw themselves in the
graphics.

- [CAM6 Demo (2022)](https://www.youtube.com/watch?v=LyLMHxRNuck)
- [Cellular SimCity (2016)](https://www.youtube.com/watch?v=P8KJ--drZO8)
- [Cellular Automata Demo, live (2016)](https://www.youtube.com/watch?v=nQQBmkmmCw4)
- [Cellular Automata and Video Feedback Demo Reel (2016)](https://www.youtube.com/watch?v=eCVJ08gK2o8)
- [Freaky Putty](https://donhopkins.com/home/interval/freaky-putty.html)

## Making it fast on a CPU

Three techniques, described in the code's own comments:

- **Two buffers.** One holds the past and one the future; after each step they swap, so nothing is
  copied.
- **No edge tests.** Wrapping the cells in a border removes the eight conditional branches in the
  inner loop that would otherwise check for the edges.
- **Sliding the neighborhood.** Moving along a row, the rule reuses six of the nine neighbors it
  loaded for the last cell, so it loads three per cell instead of nine.

These help a CPU; a GPU updating every cell in parallel needs different tricks.

- [The optimization notes in CAM6.js](javascript/CAM6.js#L263)
- [Don on the best Game of Life implementations (2025)](https://news.ycombinator.com/item?id=43032347)

## EcoLiBra, and ECO

CelLab's EcoLiBra rule runs three automata on different bit planes: ANNEAL decides blobs of land
and water, and LIFE and BRIAN'S BRAIN each live in one of them. Don's variant, ECO, runs BRIAN'S
BRAIN in the water and DEATH, LIFE's complement, on the land, and adds a heat diffusion in the
planes above that the two spill into. He explained the choice to Alan Kay in 2015: DEATH's empty
space excites BRIAN'S BRAIN and BRAIN's empty space excites DEATH, "so there's a lot more
excitement along the sea shores that way!" It's the default rule when CAM6.js starts.

- [EcoLiBra in CelLab's manual](https://www.fourmilab.ch/cellab/manual/rules.html#EcoLiBra)
- [CelLab](https://www.fourmilab.ch/cellab/)
- [Brian's Brain](https://en.wikipedia.org/wiki/Brian%27s_Brain)
- [ECO in CAM6.js](javascript/CAM6.js#L3331)
- [Don on EcoLiBra and ECO (2020)](https://news.ycombinator.com/item?id=22438816)

## CelLab and chaos at Autodesk

Rudy Rucker demonstrated CelLab on video, including a Belousov–Zhabotinsky reaction mapped onto a
3D model's texture. Walker has since published CelLab freely on his site, Fourmilab.

- [Rucker's CelLab page](https://www.rudyrucker.com/oldhomepage/cellab.htm)
- [Don on Rucker, Walker and CelLab (2025)](https://news.ycombinator.com/item?id=43032497)

## Von Neumann's universal constructor

Von Neumann's 29-state automaton was the first design for a machine in a cellular universe that
could build any machine, itself included. CAM6.js implements it, starting from C code by Renato
Nobili and Umberto Pesavento and rewritten to document itself, with names like
`pointedToByExcitedOrdinaryOrSpecial`.

A construction arm is a wire whose tip is an arrow pointing into empty space. Bits sent down it
build a cell there, through intermediate "sensitized" states. Machines must be built with the
power off, then switched on, which is why Buckley's work on organs that initialize
themselves the first time they come alive, like a constructor in C++, matters. Factorio players
will recognize the arm's tape: a blueprint that drones build unpowered, then connect.

What CAM6.js still needs for it: rule-specific editing tools and templates to stamp down, since
painting anything non-trivial cell by cell is impossibly tedious.

- [Von Neumann universal constructor](https://en.wikipedia.org/wiki/Von_Neumann_universal_constructor)
- [Buckley, "Signal crossing solutions in von Neumann self-replicating cellular automata", in Automata-2008, pp. 453–503](https://donhopkins.com/home/documents/automata2008reducedsize.pdf)
- [Don on the constructor (2020)](https://news.ycombinator.com/item?id=22737079), [and Buckley's paper](https://news.ycombinator.com/item?id=22738598)

## Reversible cellular automata

Toffoli and Margolus's book also explores reversible rules, which lose no information and can run
backward, among them billiard-ball computers, where gliding particles collide like balls on a table
to compute.

- [Reversible cellular automaton](https://en.wikipedia.org/wiki/Reversible_cellular_automaton)
- [Billiard-ball computer](https://en.wikipedia.org/wiki/Billiard-ball_computer)
- [Don on reversible computing (2025)](https://news.ycombinator.com/item?id=42701524)

## Sandspiel, and rules you can see inside

Max Bittker's Sandspiel is a falling-sand toy: sand, water, fire, plants and more, each a little
rule. Sandspiel Studio, with Lu Wilson, asks what happens when you add a blocks-based visual
language, so you can look inside a rule, change it, write your own for new kinds of particle, and
share them with a community. Don's version of Max's flower rule grows potatoes underground and
fancy flowers above.

That is what CAM6.js was reaching for: its old TODO comments describe tools you drag over the
cells, sensors you drive like turtles, and a visual data-flow language for wiring them up. In 2018
Don proposed connecting CAM6.js to Snap! for exactly that.

- [Sandspiel](https://sandspiel.club/)
- [Sandspiel Studio](https://studio.sandspiel.club/)
- [Don on Sandspiel (2023)](https://news.ycombinator.com/item?id=34561910)
- [Don on artificial life and cellular automata, a weird technical scene (2022)](https://news.ycombinator.com/item?id=33700318)

## Where it goes next

A planned CAM device for the Machine Room's PDP-7: Forth driving a cellular automata machine on a
raster display with an 8-bit color map, drawn by MicropolisCore's tile renderer. See
[CAM-6 in WWSFF](https://github.com/SimHacker/WillWrightShowForFood/tree/main/packages/cabinet) and
the Patreon post on the cellular automata machine.

## The originals on Hacker News

| Date | Thread | Comment |
|---|---|---|
| 27 February 2020 | Ecosim | [EcoLiBra and ECO](https://news.ycombinator.com/item?id=22438816) |
| 31 March 2020 | Von Neumann Universal Constructor | [The 29-state rule in CAM6.js](https://news.ycombinator.com/item?id=22737079) |
| 31 March 2020 | Von Neumann Universal Constructor | [Buckley's signal crossings](https://news.ycombinator.com/item?id=22738598) |
| 24 September 2022 | Theory of Self-Reproducing Automata | [Organs that construct themselves](https://news.ycombinator.com/item?id=32960397) |
| 22 November 2022 | What weird technical scene are you fond of? | [Artificial life and Sandspiel](https://news.ycombinator.com/item?id=33700318) |
| 28 January 2023 | Making Sandspiel | [Sandspiel Studio](https://news.ycombinator.com/item?id=34561910) |
| 14 January 2025 | Reversible computing escapes the lab | [Reversible automata](https://news.ycombinator.com/item?id=42701524) |
| 13 February 2025 | Best implementation of Conway's Life | [Optimizations](https://news.ycombinator.com/item?id=43032347), [CelLab](https://news.ycombinator.com/item?id=43032497) |

↑ [README](README.md)
