# The Writing Circuit

A timetabled writing class that runs in the browser. Sessions depart on a fixed schedule in Irish time. Everyone on the same departure gets the same prompts at the same moment. Writing is saved only in the browser on the device (localStorage). There is no server, no accounts and nothing is sent anywhere.

## Session Classes & Schedules

### The Writing Circuit (60 minutes)
Departures: **10:00** and **14:00** Irish time

1. **Set intention** (5 min) - What are you bringing today?
2. **Part 1: Structured exercises** (20 min) - 3 focused writing exercises from the bank
3. **Break** (5 min) - Animated natural scene
4. **Part 2: Unstructured writing** (25 min) - Free writing, follow your project
5. **Break** (2 min) - Quick pause
6. **Close with gratitudes** (3 min) - Three things you're grateful for

### Micro Writing Session (32-33 minutes)
Departures: **Every hour** (00:00–23:00 Irish time)

**Warmup** (7 minutes):
1. **Set intention** (1 min) - What do you want from this session?
2. **How do you feel?** (1 min) - Click words to turn them green. Pick the one that describes you now.
3. **5-minute freewrite** (5 min) - Write continuously without stopping

**Craft exercises** (22 minutes):
4. **Remove words to clarify** (5 min) - Click words to whiteout them. Carve away everything unnecessary, leaving only the core meaning.
5. **Carve new meaning** (5 min) - Click words to whiteout them. Discover or create unexpected meanings hidden in the text.
6. **Fill in the gaps** (5 min) - Complete sentences with your own words
7. **Complete the poem** (5 min) - Fill blanks in poetic text
8. **Break the cliché** (5 min) - Finish the first half of a cliché in a way nobody would expect
9. **Reorder the paragraph** (5 min) - Drag shuffled sentences to arrange them in order, then see the original

**Closing** (4 minutes):
10. **How do you feel now?** (1 min) - Click words to turn them green. Notice if it's different from the start.
11. **Three gratitudes** (3 min) - Things you're grateful for

### Other Specialized Classes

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
| `program` | Class-based timing configuration. Each class defines `warmup` and `craft` with `minutes` (array) and `interludes` (true/false). E.g. circuit has 3 warmup exercises of [6,7,7] min; micro has 2 warmup exercises of [2,12] min |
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
- `wordLimit`: (optional) if set, the exercise auto-advances when this many words are written. Used for freewrite exercises.
- `timeLimit`: (optional) intended time limit in seconds (for reference; auto-advance based on wordLimit takes precedence).

Each session's picks are seeded from the departure, so everyone on the same departure gets identical prompts.

**Testing locally:** the page loads `exercises.json`, which browsers block when you open the file directly. Run `python3 -m http.server 8000` in the folder and open `http://localhost:8000`. Use **Practice run** at 30× speed with **Skip ahead** to check new exercises quickly. A JSON typo shows a "Couldn't load exercises.json" message on the board.

## Where to edit the code

In `index.html`:

- `BLOCKS`: defines the block order and lengths for the circuit session (the original 90-min format)
- `buildProgram()`: constructs each session's exercise sequence. It now reads class-specific timing from exercises.json and conditionally adds interludes and gratitudes
- `renderBoard()`: the departures board display. Currently shows the next 4 upcoming sessions; edit the slice limit to show more or fewer
- `tick()`: the main game loop. Handles time display, interlude animation, and now checks for word-limit auto-advance on freewrite exercises
- `showInterlude()`: renders the animated natural scenes between blocks (pond, fireflies, tide, snow)

The intro text on the lobby page also names the departure times, so update it if you change them.

## Recent Developments (December 2026)

### Micro Writing Session UI Enhancements (December 7, 2026 - Evening)
Transformed the micro session from text-based interactions into highly interactive, tactile controls:
- **Click to select**: Feeling check-ins now use clickable word chips that turn green
- **Click to carve**: Elision exercises use click-to-whiteout (words disappear when clicked)
- **Drag to order**: Paragraph reordering now uses drag-and-drop interface
- **Much faster interactions**: No typing needed for supporting exercises; focus stays on writing
- **Game-like feel**: Interactive controls make the session feel playful, not form-filling
- **Instant feedback**: Visual state changes (green chips, whited words, moving items) provide immediate confirmation

Enhanced exercises:
- `feeling-checkin`: Clickable word chips (choose from 12 per session) instead of text input
- `feeling-checkout`: Same clickable interface for end-of-session reflection
- `elision-clarity`: Click words to whiteout and reveal carved sentence in real-time
- `elision-carve`: Click words on rich narrative paragraphs to discover hidden meanings
- `break-cliche`: Now shows first half only (cliché openings) for more creative completion
- `paragraph-builder`: Drag sentences from left panel to right canvas to reorder

### Earlier Developments: Micro Session Structure (December 7, 2026 - Afternoon)
Completely redesigned the micro session structure with emotional awareness and varied writing techniques:
- **Mirrored feeling check-ins**: Begin and end with an emotional check-in (1 min each)
- **5 distinct exercise types**: Two elision variations (clarity vs. meaning-making), addition, poetry, cliché-breaking, and paragraph reordering
- **Rich content banks**: 24 feeling words, emotionally-focused paragraphs for carving, gap sentences, shuffled paragraphs from famous texts
- **Total time**: 32-33 minutes designed for deeper exploration
- **Purpose**: Complete arc from intention → freewrite → exercises → reflection → gratitude

### Previous Features (Still Active)
**Cleaner Departures Board**
- Schedule board shows only the next 4 upcoming sessions
- Completed sessions automatically hidden

**Class-Based Program Configuration**
- Each class (circuit, micro, scientific, creative, pair, therapeutic) can have:
  - Custom exercise pools
  - Custom program timing (minutes per exercise)
  - Custom interlude behavior
  - Custom closing/gratitude structure

See `dev_log.txt` for detailed technical notes on all changes.

## Next steps

- The "Download as Markdown" button works on your own site. In the Claude preview, use "Copy my writing" instead.
- Try the hourly Micro Writing Session departures with the new 11-step flow
- Customize the micro session exercises or add new content to the banks in exercises.json
