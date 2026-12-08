# Snow Country

A tiny generative music toy that lives entirely in one HTML file — no build step, no assets, no dependencies. All sound is synthesized live with the Web Audio API; all visuals are drawn as ASCII glyphs on a canvas.

**Play it:** https://thealiasalias.github.io/snow-country/

## How it works

The poster's five-stop gradient (`#D6DADF → #252A32`) becomes the instrument: pitch rises along the gradient, from deep sub at the bottom to sparkle bells at the top. A seeded generator composes a looping pentatonic landscape (chord-tone-aware melody, anchored bass, soft pads, brushed “snow” noise), and a playhead sweeps the field striking each glyph it touches.

- **Click anywhere** to start the music
- **Drag** on the field to paint notes — right-drag erases, clicking a note again makes it louder. Everything is in key, so you can't play a wrong note
- **Click a gradient band** on the left rail to snow notes into that part of the field
- **Flow meter** builds as notes trigger and unlocks echo sparkles
- **REC** records a take and downloads it (`webm`/`m4a`)

Keyboard: `Space` play · `R` new snow · `M` more snow · `C` clear sky · `↑`/`↓` tempo.

The `ascii` pill cycles glyph ramps (ascii / dots / blocks / stars). Four keys are built in: C major, A minor, G major, and F major pentatonic.

## Run locally

Open `index.html` in any modern browser, or serve the folder:

```sh
python3 -m http.server
```

Designed in homage to the “Snow Country” gradient poster — `--gradient-snow-country`, effect `ascii`, ramp `.:-=+*#%@`.
