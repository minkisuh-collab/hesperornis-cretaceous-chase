# Hesperornis: A Cretaceous Chase

A single-screen, hand-animated browser game about a *Hesperornis* — a toothed,
semi-aquatic diving bird of the Cretaceous period. The whole adventure plays out
as **one continuous swim** (not separate pages), rendered procedurally on an
HTML5 canvas with a painterly, prehistoric look.

## Play

Just open `index.html` in any modern browser. No build step, no dependencies.

Or serve it locally:

```bash
python3 -m http.server 8765
# then visit http://localhost:8765
```

## Controls

- **Space bar** (or click/tap): start the game, and surge upward while swimming.
- During the ending, **click a fish** to catch it.

## The journey (five scenes, one smooth game)

1. **Game Start** — A sunny Cretaceous shore. Press Space and the Hesperornis
   dives into the sea to chase a fish.
2. **No Pause, Only Survival** — Rise over the drifting rocks; a hit sends you
   back to a Return button.
3. **Mosasaur Approaching** — The huge apex predator looms in from behind, but
   the nimble Hesperornis bursts ahead and leaves it in the dust.
4. **Everyone slows… Except you.** — The water turns murky, then clears.
5. **Journey Complete** — Pick one of three fish (*Flute*, *MB*, *Tennis*) and
   eat it.

## Files

- `index.html` — page shell and canvas.
- `style.css` — layout, framing, and UI styling.
- `game.js` — all game logic, animation, and procedural art.

## Credits

Character designs based on reference art of *Hesperornis* and *Mosasaurus*,
and on the original storyboard sketches in this repo.
