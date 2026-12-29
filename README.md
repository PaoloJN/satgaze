<h1 align="center">Satgaze</h1>

<p align="center">
  Everything in orbit, live, around one globe.<br>
  Follow any satellite, ride along with it, see when it passes over you,<br>
  and look up at the sky it is crossing, all in a browser tab.
</p>

<p align="center">
  <a href="https://satgaze.com"><b>satgaze.com</b></a>
</p>

<p align="center">
  <a href="#what-this-is">What this is</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#where-things-stand">Where things stand</a> ·
  <a href="#where-is-the-code">Where is the code</a> ·
  <a href="#built-on">Built on</a>
</p>

<p align="center">
  <a href="https://satgaze.com/satellite/25544">
    <img src="docs/media/iss.webp" alt="The whole Earth in the middle, wrapped in thousands of satellites coloured by height, with the International Space Station selected over Central Asia: its orbit, ground track and footprint on the globe, live figures and next passes on the left, and the sortable satellite list on the right" width="820">
  </a>
</p>

---

## What this is

A live satellite tracker built by [Paolo Nessim](https://paolonessim.com), a
sibling of [Planegaze](https://github.com/PaoloJN/planegaze). It shows more
than 30,000 tracked objects at once (working satellites, spent rocket bodies
and debris) where they are right now, and lets you:

- turn and zoom a 3D globe with every object coloured by its height,
- click any object for its speed, height, what it is over, who owns it, when
  it launched and what it is for,
- ride along with it, with its orbit, its path over the ground and the area
  it can be seen from drawn on the Earth,
- see its next passes over your own location, and which ones you can actually
  see with your eyes,
- jump to a pass and watch it happen, or run time at up to an hour a second,
- open a sky view that shows what is above you, and on a phone follows where
  you point it,
- filter down to space stations, Starlink, GPS, weather satellites and more,
- see the latest launches and what is about to fall back to Earth,
- star satellites and get an alert when one rises over you,
- share a link to any object: each one has
  [its own page](https://satgaze.com/satellite/25544).

There is no account, no ads and nothing to install.

## How it works

**The maths runs in your browser.** There is no server streaming positions.
The page downloads one catalog of orbits, then works out where everything is
with SGP4, the standard model for objects in Earth orbit, many times a second.

**Workers and shared memory.** Doing that for 30,000 objects on the main
thread would freeze the page. The catalog is split across Web Workers that
write positions straight into one shared block of memory, which the renderer
reads without copying. A slow machine skips updates and never queues them.

**One draw call.** Every object is a point in a single three.js `Points`
mesh, built by hand, not with a React wrapper. Filters are an index buffer,
so hidden objects cost nothing. Colour is kept for data: height, orbit class
or object type.

**A clock you can move.** Everything reads one simulated clock, so pausing,
speeding up and jumping to a pass moves the dots, the lines, the pass list
and the sky view together.

**The catalog.** A daily job pulls the newest orbit of every object still up
from [Space-Track](https://www.space-track.org), merges in
[CelesTrak](https://celestrak.org) for names and fresher orbits, and drops
what has come down. Orbits older than 30 days are greyed out, because a stale
orbit is a wrong position.

**App.** Next.js, TypeScript, Tailwind, shadcn/ui and Jotai, hosted on Vercel.

## Where things stand

| Area | State |
|---|---|
| Catalog | More than 30,000 objects, refreshed daily. Classified objects are not in any public catalog, so they are not here |
| Globe | Live positions, colour by height, orbit or type, day and night, filters and search |
| Selected object | Orbit, ground track, footprint, live figures, description and its own page |
| Passes | The next 72 hours over your location, marked when visible by eye. Brightness is not predicted yet |
| Time | Pause, six speeds up to an hour a second, jumps, back to now |
| Sky view | Works by dragging on a computer. Following the phone's sensors is new and lightly tested |
| Phones | Works, with a simpler layout. Lightly tested |
| Tests | 59 unit tests for the orbit, pass, clock and sky maths. The globe and the interface are untested |
| Hosting | Online at [satgaze.com](https://satgaze.com) |

## Where is the code

Not here yet. Satgaze is still a work in progress: the code changes a lot
from week to week, parts of it are untested, and I want to tidy it up and
check what I am allowed to republish of the data it ships with before I open
it. Until then this repository is the project's public home, and the code
stays private, all rights reserved.

Found a bug, or have an idea?
[Open an issue](../../issues), or find me at
[paolonessim.com](https://paolonessim.com) and
[@PaoloJNN](https://x.com/PaoloJNN).

## Built on

- [Space-Track](https://www.space-track.org): the catalog of tracked objects
  and their orbits.
- [CelesTrak](https://celestrak.org): names and fresher orbits for active
  satellites and debris groups.
- [satellite.js](https://github.com/shashwatak/satellite-js): SGP4 in
  JavaScript.
- [three.js](https://threejs.org): the globe and everything on it.
- [Next.js](https://nextjs.org), [Tailwind CSS](https://tailwindcss.com),
  [shadcn/ui](https://ui.shadcn.com) and [Jotai](https://jotai.org).
