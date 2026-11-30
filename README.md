# The Writing Circuit

A timetabled writing class that runs in the browser. Sessions depart at 10:00 and 14:00 Irish time. Everyone on the same departure gets the same prompts at the same moment. Writing is saved only in the browser on the device (localStorage). There is no server, no accounts and nothing is sent anywhere.

## Session Structure (60 minutes)

1. **Set intention** (5 min) - What are you bringing today?
2. **Part 1: Structured exercises** (20 min) - 3 focused writing exercises from the bank
3. **Break** (5 min) - Animated natural scene
4. **Part 2: Unstructured writing** (25 min) - Free writing, follow your project
5. **Break** (2 min) - Quick pause
6. **Close with gratitudes** (3 min) - Three things you're grateful for

## Class Variants

The core "Writing Circuit" class selects from all exercises. Specialized classes are available:

- **Scientific Writing** - Precision, clarity, and voice for research writing
- **Creative Writing** - Poetry, fiction, and imaginative exercises
- **Pair Work Session** - Designed for partnered discussion and reflection
- **Therapeutic Writing** - Introspective and emotionally-focused prompts

## Files

- `index.html`: the app (HTML, CSS and JavaScript in one file)
- `exercises.json`: departures, classes, exercise templates and content banks
- `.nojekyll`: tells GitHub Pages to serve files as they are

## Run locally

Serve the folder (opening index.html directly won't load the exercises):

```
python3 -m http.server 8000
# then open http://localhost:8000
```

## Publish on GitHub Pages

1. Create a new repository on GitHub (e.g. `writing-circuit`).
2. From this folder:
   ```
   git init
   git add .
   git commit -m "The Writing Circuit MVP"
   git branch -M main
   git remote add origin https://github.com/<your-username>/writing-circuit.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, then choose `main` and `/ (root)` and save.
4. After a minute or two the site is live at `https://<your-username>.github.io/writing-circuit/`.

### Custom domain (optional)

Add a file called `CNAME` containing your domain (e.g. `writingcircuit.ie`), point a DNS CNAME record at `<your-username>.github.io`, and turn on **Enforce HTTPS** under Settings → Pages.

## Adding exercises (exercises.json)

All content lives in `exercises.json`. You edit it without touching any code. Commit it to GitHub and the live site picks it up within a minute or two.

| Section | What it does |
| --- | --- |
| `departures` | Each departure time and the class it runs, e.g. `{ "time": "14:00", "class": "scientific" }` |
| `classes` | Named class types. `"warmup": "*"` allows every exercise; a list of ids restricts it |
| `program` | Minutes for Part 1 (structured) and Part 2 (unstructured) exercises. Part 1 gets 3 exercises totaling 20 min; Part 2 gets 25 min of free writing |
| `pinned` | Fix the exact exercises for one departure: key is `YYYY-MM-DD-HH:MM`, e.g. `"2026-12-01-10:00"` |
| `exercises` | The templates (below) |
| `banks` | Lists of content that templates draw from: seed words, clichés, poems… |

### An exercise template

```json
{
  "id": "unexpected-endings",
  "block": "warmup",
  "title": "Unexpected endings",
  "ui": "lines",
  "mode": "inline",
  "pick": { "stems": "stems:4" },
  "instruction": "<p>Finish these sentences in surprising ways.</p>",
  "show": "list:stems",
  "items": "stems"
}
```

- `block`: `warmup` or `craft`.
- `ui`: the writing canvas:
  - `text`: a plain page
  - `lines`: one line per item; `mode` is `inline` (the item starts the line) or `above` (the item is a label above the line)
  - `words`: word chips that turn green when used; set `"words": "<pick name>"`
  - `poem`: type into the `____` blanks; set `"frame": "<pick name>"`
  - `stream`: chat-style bubbles; set `"placeholder"`
- `pick`: draws fresh content for each session from `banks`. `"bank"` picks one item and `"bank:4"` picks four different items. Items can be text, lists or objects (e.g. `reverse_pairs`).
- `instruction`: HTML. Use `{name}` or `{name.field}` to drop in a pick.
- `show`: how picks are displayed: `chips:name`, `list:name`, `pre:name`. A display that the canvas already shows is hidden automatically.
- `items` / `words` / `frame`: which pick feeds the canvas (or a fixed list, e.g. `["Version 1","Version 2"]`).
- `reveal`: a pick shown during the last 2 minutes (e.g. the original sentence).

Each session's picks are seeded from the departure, so everyone on the same departure gets identical prompts.

**Testing locally:** the page loads `exercises.json`, which browsers block when you open the file directly. Run `python3 -m http.server 8000` in the folder and open `http://localhost:8000`. Use **Practice run** at 30× speed with **Skip ahead** to check new exercises quickly. A JSON typo shows a "Couldn't load exercises.json" message on the board.

## Where to edit the code

In `index.html`: `BLOCKS` (block order and lengths), `buildProgram` (fixed parts of the session: intention, non-stop writing, outdraft, pair work and gratitudes), and `showInterlude` (the nature scenes). The intro text on the lobby page also names the departure times, so update it if you change them.

## Next steps

- The "Download as Markdown" button works on your own site. In the Claude preview, use "Copy my writing" instead.
