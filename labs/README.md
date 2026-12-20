# Labs

Weekly technique-focused exercises for DCDA 30833.

Each lab isolates a single concept and includes:
- `index.html` — HTML wrapper to run your sketch
- `sketch.js` — Your p5.js code (or `style.css` for Lab 0)
- `reflection.md` — 3-5 sentence response to the reflection prompts

## Lab List

| Lab | Title | Concept |
|-----|-------|---------|
| 00 | Structure & Surface | HTML/CSS as systems |
| 01 | Rule Without Random | Deterministic emergence |
| 02 | Random Without Design | Pure chaos |
| 03 | Controlled Randomness | Taming chance |
| 04 | One-Hue World | Color as constraint |
| 05 | Palette as Prison | Limited color systems |
| 06 | Text as Object | Text as visual material |
| 07 | Prompt as Material | AI prompting as constraint |
| 08 | Envelope Only | Sound shape without pitch |
| 09 | Rhythm Without Notes | Temporal pattern |
| 10 | Mapping Without Message | Data → behavior |
| 11 | Three Mappings | Same data, different systems |
| 12 | System Translation | Identity across rewrites |
| 13 | Failure Harvest | Productive glitch |

## Adding a Lab

Labs 0 and 1 are already here. For each lab after that:

1. **Make its folder,** named like the others: `lab-02-random-without-design/`.
2. **Copy Lab 1's `index.html` into it** for a working wrapper. For the sound
   labs (8 and 9), also add the Tone.js `<script>` line the lab gives you.
3. **Add `sketch.js` and `reflection.md`.**
4. **Add a link to it in `labs/index.html`,** below the line for Lab 1.
5. **Push, then open the lab's live URL** from your Labs page to check that the
   link and the sketch both work.

## Running Labs

To preview a lab before you push, open its folder in VS Code, right-click
`index.html` and choose **Open with Live Server**. Double-clicking `index.html`
works only while the sketch loads no files; from Lab 10 on it doesn't (see
"Running Sketches Locally" in the main `README.md`).
