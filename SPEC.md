# The Writing Circuit - Product Specification

**Version:** 1.0
**Last Updated:** December 7, 2026
**Status:** Production

---

## 1. Project Overview

**The Writing Circuit** is a browser-based timetabled writing application. It delivers structured writing sessions that depart on a fixed schedule in Irish time (00:00–23:00). All participants joining the same departure receive identical prompts at the same moment, creating a shared experience across distributed locations.

### Key Principles
- **No backend**: Single-file deployment (index.html + exercises.json)
- **Privacy-first**: All data saved in browser localStorage only; nothing leaves the device
- **Seeded randomness**: Same departure time = same exercises for all participants
- **Flexible architecture**: Exercise templates + content banks allow endless customization without code changes

### Technical Stack
- **HTML5** / **CSS3** / **Vanilla JavaScript** (no frameworks)
- **GitHub Pages** deployment
- **LocalStorage** API for persistent session data
- **Canvas API** for animated interludes

---

## 2. Architecture

### File Structure
```
index.html          // Single-file app (HTML, CSS, JS)
exercises.json      // All content, departures, exercise templates, banks
.nojekyll          // GitHub Pages configuration
CNAME              // Custom domain (optional)
```

### Single-File Deployment
- **No build process** required
- **No dependencies** (vanilla JS, no npm packages)
- **~600 lines HTML** (index.html)
- **~720 lines JSON** (exercises.json)
- **Instant load**, no network requests except exercises.json

### Data Flow
```
exercises.json
    ↓
buildProgram() → generates exercise sequence based on:
    - Current time (Irish timezone)
    - Session class (circuit, micro, creative, etc.)
    - Seeded randomness (departure as seed)
    - Pinned overrides (optional)
    ↓
renderEx() → displays exercise UI
    ↓
S.data → stores user input in memory
    ↓
save() → persists to localStorage
```

---

## 3. User Flows

### Main Flow: Attending a Live Session
1. **Lobby**: User views departures board (next 4 sessions)
2. **Join**: Click "Step on" or "Wait on platform" button
3. **Boarding**: Wait for departure (shows countdown)
4. **Session starts**: Exercises render one-by-one
5. **User writes**: Input saved to localStorage automatically
6. **Summary**: View word counts, exercise completions, download as Markdown

### Alternate Flow: Practice Run
1. **Select class**: Dropdown (Micro, Circuit, Creative, etc.)
2. **Select speed**: 1× (real time), 10×, 30×
3. **Start**: Session runs at selected speed
4. **Skip ahead**: Button to jump to next exercise (practice only)

### Options (Persistent)
- **Write by hand**: Session shows prompts; user logs word counts at end
- **Venue screen**: Large-format display (projector/TV) for group sessions

---

## 4. Session Types

### 4.1 The Writing Circuit (60 minutes)
**Departures:** 10:00 and 14:00 Irish time

| Block | Type | Duration | Content |
|-------|------|----------|---------|
| Intention | Warmup | 5 min | "What are you bringing today?" |
| Exercises 1 | Structured | 20 min | 3 craft exercises (varies per departure) |
| Interlude 1 | Animation | 5 min | Animated natural scene |
| Free Writing | Unstructured | 25 min | "Write freely, follow your project" |
| Interlude 2 | Animation | 2 min | Animated natural scene |
| Gratitudes | Closing | 3 min | 3 gratitudes (today, week, year) |
| **Total** | | **60 min** | |

### 4.2 Micro Writing Session (28 minutes)
**Departures:** Every hour (00:00–23:00 Irish time)

| Step | Exercise | Duration | Interaction |
|------|----------|----------|-------------|
| 1 | Set intention | 1 min | Text input |
| 2 | Pick your mood | 1 min | Click words to turn green (PANAS) |
| 3 | Freewrite | 5 min | Text area |
| 4 | Elision: Clarity | 3 min | Click words to whiteout (7 sentences, in-place) |
| 5 | Carve meaning | 5 min | Click words to whiteout (1 paragraph) |
| 6 | Break clichés | 5 min | Complete sentence (5 "There's no..." starts) |
| 7 | Complete poem | 5 min | Type into blanks |
| 8 | Pick your mood now | 1 min | Click words to turn green (PANAS) |
| 9 | 3 gratitudes | 2 min | 3 text inputs |
| **Total** | | **28 min** | |

### 4.3 Specialized Classes (Configurable)
- **Scientific Writing**: Precision, clarity, voice for research
- **Creative Writing**: Poetry, fiction, imaginative exercises
- **Pair Work**: Partnered discussion and reflection
- **Therapeutic Writing**: Introspective, emotionally-focused

Each class can have:
- Custom exercise pool
- Custom timing (minutes per exercise)
- Animated interludes (yes/no)
- Gratitude format (3-item, custom)

---

## 5. Exercise Types & UI Patterns

### 5.1 Text Input
**UI Type:** `text` (default for freewrite, intention, gratitudes)

```
┌─────────────────────────────────┐
│ Your writing...                 │
│ [large text area, min 220px]    │
│                                 │
│ Word count: 342 words           │
└─────────────────────────────────┘
```

**Features:**
- Auto-save every keystroke
- Word counter at bottom
- Resizable
- Min height 220px

---

### 5.2 Lines Input
**UI Type:** `lines`

Two variants:
- **Mode: `above`** - Label above input
  ```
  Sentence 1 starter:
  [user types completion]

  Sentence 2 starter:
  [user types completion]
  ```

- **Mode: `inline`** - Item starts line
  ```
  "Every cloud has a…" [user completes]
  "The early bird…" [user completes]
  ```

**Features:**
- One line per item
- Enter key moves to next line
- Shows checkmark when line has content
- Used for: gap-fill, cliché completion, sentence starters

---

### 5.3 Word Chips (Green On Click)
**UI Type:** `words`

```
┌──────────────────────────────────────┐
│ [interested] [distressed] [excited]  │
│ [upset]  [strong]  [guilty]  [scared]│
│ [hostile]  [enthusiastic]  [proud]   │
├──────────────────────────────────────┤
│ Type your own: [input box]           │
└──────────────────────────────────────┘
```

**Interaction:**
- Click word → turns green (`.wchip.hit` class)
- Shows animation (pop)
- Track which words are "hit" (selected)
- Used for: mood check-in/out, emotional anchoring

**Data Structure:**
```javascript
S.data[exerciseId] = ["interested", "energized"]
```

---

### 5.4 Elision (Click-to-Whiteout)
**UI Type:** `elision` (single paragraph)

```
┌────────────────────────────────────────┐
│ The quick brown fox [jumped] over the  │
│ lazy dog in the [meadow].              │
│                                        │
│ Your carved sentence:                  │
│ The quick brown fox over the lazy dog. │
└────────────────────────────────────────┘
```

**Interaction:**
- Click word → `color: white; background: white` (invisible)
- Click again → restore
- Shows carved result below in real-time (in `.carved` div)
- Used for: single-paragraph creative carving

**Data Structure:**
```javascript
S.data[exerciseId] = { whited: [1, 4, 7] }  // word indices
```

---

### 5.5 Elision Lines (In-Place Multi-Sentence)
**UI Type:** `elision-lines`

```
┌────────────────────────────────────────┐
│ Sentence 1: The quick brown fox...     │
│ [click words to remove]                │
│ Your version: The fox ran              │
│                                        │
│ Sentence 2: She walked through...      │
│ [click words to remove]                │
│ Your version: She walked in            │
└────────────────────────────────────────┘
```

**Interaction:**
- Each sentence is a `.elision-line` div
- Hover over word → slight background highlight
- Click word → white on white (invisible)
- Carved result appears below in red italics
- Each sentence maintains independent state

**Data Structure:**
```javascript
S.data[exerciseId] = {
  0: { whited: [1, 3, 5] },        // sentence 0 word indices
  1: { whited: [2, 4] },           // sentence 1 word indices
  2: { whited: [0, 1, 2] }         // sentence 2 word indices
}
```

---

### 5.6 Poem with Blanks
**UI Type:** `poem`

```
┌────────────────────────────────────────┐
│ In the morning I am [curious],         │
│ by noon a [flutter] of [feelings].     │
│ What I carry is [weight];              │
│ what I leave behind is [silence].      │
└────────────────────────────────────────┘
```

**Interaction:**
- Input expands width as user types (max 5-20 chars per blank)
- Filled blanks show no underline
- Used for: poetry completion, structured reflection

**Data Structure:**
```javascript
S.data[exerciseId] = ["curious", "flutter", "feelings", "weight", "silence"]
```

---

### 5.7 Stream (Chat Bubbles)
**UI Type:** `stream`

```
┌────────────────────────────────────────┐
│ ┌──────────────────────────────────┐   │
│ │ Grateful for today               │   │
│ └──────────────────────────────────┘   │
│ ┌──────────────────────────────────┐   │
│ │ Coffee and good conversation     │   │
│ └──────────────────────────────────┘   │
│                                        │
│ [input box] [Add button]              │
│ 2 items so far                       │
└────────────────────────────────────────┘
```

**Interaction:**
- Each item appears as bubble (pops in with animation)
- Backspace on empty line removes last item
- Used for: gratitudes, stream-of-consciousness lists

**Data Structure:**
```javascript
S.data[exerciseId] = ["item1", "item2", "item3"]
```

---

### 5.8 Drag and Drop
**UI Type:** `drag`

```
SOURCE                      CANVAS
┌──────────────────┐    ┌──────────────────┐
│ [Sentence 1]     │    │ Drag sentences   │
│ [Sentence 2]     │    │ here to arrange  │
│ [Sentence 3]     │    │                  │
│ [Sentence 4]     │    │ [user drags 2]   │
│ [Sentence 5]     │    │ [user drags 4]   │
└──────────────────┘    │ [user drags 1]   │
                        └──────────────────┘
```

**Interaction:**
- Sentences appear as draggable items on left
- Canvas on right for reordering
- Drag from left to canvas (clones to canvas)
- Hint text hides when all items placed
- Used for: paragraph reordering, narrative flow analysis

**Data Structure:**
```javascript
S.data[exerciseId] = [2, 4, 1, 3, 5]  // indices in user's chosen order
```

---

## 6. Exercise Template Structure (exercises.json)

### 6.1 Complete Example

```json
{
  "id": "break-cliche",
  "block": "craft",
  "title": "Break the cliché",
  "ui": "lines",
  "mode": "inline",
  "pick": { "cliches": "cliche_break_starts" },
  "instruction": "<p>Complete each cliché opening with something unexpected and fresh. The first half is given; complete it in a surprising way.</p>",
  "show": "list:cliches",
  "items": "cliches",
  "shareable": true,
  "tags": ["generative", "creative", "structured"]
}
```

### 6.2 Field Reference

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | ✓ | Unique identifier (kebab-case) |
| `block` | string | ✓ | `"warmup"` or `"craft"` |
| `title` | string | ✓ | Display title (1-4 words) |
| `ui` | string | ✓ | `"text"`, `"lines"`, `"words"`, `"poem"`, `"stream"`, `"elision"`, `"elision-lines"`, `"drag"` |
| `mode` | string |  | For `lines` only: `"inline"` or `"above"` |
| `pick` | object |  | Content selection from banks: `{ "name": "bank_name:count" }` |
| `instruction` | string | ✓ | HTML prompt text; use `{name}` to interpolate picks |
| `show` | string |  | How to display picks before canvas: `"chips:name"`, `"list:name"`, `"pre:name"` |
| `items` | string/array |  | What feeds the canvas (pick name or fixed array) |
| `words` | string |  | For `words` UI: which pick contains words |
| `frame` | string |  | For `poem` UI: poem text with `____` blanks |
| `reveal` | string |  | Optional answer shown in last 2 minutes |
| `reveal_delay` | number |  | Milliseconds before showing reveal (default 120000 = 2 min) |
| `shareable` | boolean |  | If true, shows "Add to gallery" button |
| `wordLimit` | number |  | Auto-advance freewrite when this many words reached |
| `timeLimit` | number |  | Intended duration in seconds (reference only) |
| `tags` | array |  | Semantic tags: `"emotional"`, `"editorial"`, `"generative"`, `"analytical"`, etc. |
| `attribution` | string |  | For `reveal`: source (e.g., author name) |

### 6.3 Content Picking Syntax

```json
"pick": {
  "name1": "bank_name",           // Pick 1 random item
  "name2": "bank_name:4",         // Pick 4 random items (different from each other)
  "name3": "bank_name:2.0"        // Not yet supported
}
```

**Examples:**
- `"feelings": "panas_words:12"` → Pick 12 PANAS words
- `"para": "carve_paragraphs"` → Pick 1 paragraph
- `"sentences": "elision_7_sentences"` → Pick 7 sentences

### 6.4 Template Interpolation

In `instruction` field, use:
- `{name}` → entire pick as string
- `{name.field}` → specific field if pick is an object
- Escaping: `{name}` becomes `esc(name)` in output (HTML-safe)

**Example:**
```json
"instruction": "<p>Remove unnecessary words from: {wordy}</p>"
```

Output if pick is "In my opinion, I believe that...":
```html
<p>Remove unnecessary words from: In my opinion, I believe that...</p>
```

---

## 7. Content Banks (exercises.json)

### 7.1 Simple String Array

```json
"panas_words": [
  "interested", "distressed", "excited", "upset", "strong",
  "guilty", "scared", "hostile", "enthusiastic", "proud",
  "irritable", "alert", "ashamed", "inspired", "nervous",
  "determined", "attentive", "jittery", "active", "afraid"
]
```

Used for: `pick: { "moods": "panas_words:12" }`

### 7.2 Multi-Line Strings

```json
"poems": [
  "In the morning I am ____,\nby noon a ____ of ____.\nWhat I carry is ____;\nwhat I leave behind is ____.",
  "This city is a ____\nthat ____ when it rains.\nIts people ____ like ____,\nand nobody ____."
]
```

Used for: `frame: "poems"` with `ui: "poem"`

### 7.3 Object Arrays (Shuffled + Original)

```json
"paragraphs_to_order": [
  {
    "shuffled": ["Sentence 2", "Sentence 1", "Sentence 3"],
    "original": "Sentence 1. Sentence 2. Sentence 3."
  },
  ...
]
```

Used for: `pick: { "para": "paragraphs_to_order" }` and `reveal: "para.original"`

### 7.4 Existing Banks

| Bank | Type | Count | Use Case |
|------|------|-------|----------|
| `panas_words` | strings | 20 | PANAS mood adjectives |
| `cliche_break_starts` | strings | 5 | "There's no..." clichés |
| `elision_7_sentences` | strings | 7 | Wordy sentences to trim |
| `carve_paragraphs` | strings | 5 | Narrative paragraphs for carving |
| `real_poems` | objects | 5 | Poems with blanks (name, original, attribution) |
| `poem-completion` | strings | 4 | Incomplete poems |
| `seeds` | strings | 24 | Story starter words |
| `cliches` | strings | 12 | Full clichés |

---

## 8. Session Configuration (exercises.json)

### 8.1 Departures

```json
"departures": [
  { "time": "10:00", "class": "circuit" },
  { "time": "14:00", "class": "circuit" },
  { "time": "00:00", "class": "micro" },
  { "time": "01:00", "class": "micro" },
  ...
  { "time": "23:00", "class": "micro" }
]
```

**Fields:**
- `time`: HH:MM (24-hour Irish time)
- `class`: class key (must exist in `classes`)

### 8.2 Classes

```json
"classes": {
  "circuit": {
    "name": "The Writing Circuit",
    "warmup": ["intention-circuit", "depart-word", "poetry-opening"],
    "craft": ["*"],
    "gratitudes": "gratitudes-standard"
  },
  "micro": {
    "name": "Micro Writing Session",
    "warmup": ["intention-micro", "mood-checkin", "freewrite-5"],
    "craft": ["elision-clarity", "elision-carve", "break-cliche", "poem-completion", "mood-checkout"],
    "gratitudes": "gratitudes-micro"
  }
}
```

**Fields:**
- `name`: Display name
- `warmup`: Array of exercise IDs (or `"*"` for all exercises tagged "warmup")
- `craft`: Array of exercise IDs (or `"*"` for all exercises tagged "craft")
- `gratitudes`: Single exercise ID for closing gratitudes block

### 8.3 Program (Timing)

```json
"program": {
  "circuit": {
    "warmup": { "minutes": [6, 7, 7], "interludes": true },
    "craft": { "minutes": [25], "interludes": true },
    "gratitudes": { "minutes": [3] }
  },
  "micro": {
    "warmup": { "minutes": [1, 1, 5], "interludes": false },
    "craft": { "minutes": [3, 5, 5, 5, 1], "interludes": false },
    "gratitudes": { "minutes": [2] }
  }
}
```

**Rules:**
- `minutes` array length must match exercise count in class definition
- Each number is duration in minutes for that exercise position
- `interludes: true` adds animated breaks between blocks
- If `interludes: false`, no breaks shown

### 8.4 Pinned Overrides (Optional)

```json
"pinned": {
  "2026-12-01-10:00": {
    "warmup": ["specific-ex-1", "specific-ex-2"],
    "craft": ["specific-ex-3"]
  }
}
```

Format: `YYYY-MM-DD-HH:MM` → forces specific exercises for one departure

---

## 9. Technical Implementation

### 9.1 Core Functions

#### `buildProgram(seed, clsKey)`
Generates exercise sequence for a session.

**Algorithm:**
1. Load class definition
2. Load program timing
3. Create seeded RNG from departure
4. For each block (warmup, craft, gratitudes):
   - Select N exercises from pool (filtered by tag exclusions)
   - Create exercise objects with timing
   - Add interludes if configured
5. Return array of exercise objects

**Output:**
```javascript
[
  { id: "arrive0", k: "arrive", t: "Set intention", start: 0, dur: 60, ... },
  { id: "p10", k: "p1", t: "Title", start: 60, dur: 300, ... },
  { id: "i10", k: "i1", t: "Break", start: 360, dur: 300, i: 1, kind: "interlude" },
  ...
]
```

#### `renderEx(exercise)`
Renders an exercise to the DOM.

**Steps:**
1. Update title, instructions, timer display
2. Call appropriate render function based on `exercise.ui`:
   - `renderLines(z, x)`
   - `renderWords(z, x)`
   - `renderPoem(z, x)`
   - `renderStream(z, x)`
   - `renderElision(z, x)`
   - `renderElisionLines(z, x)`
   - `renderDrag(z, x)`
   - Default: `<textarea>`
3. Set up event handlers
4. Auto-focus input if not venue/hand mode

#### `renderWords(z, x)`
Word chips that turn green on click.

**Features:**
- Displays chips from `x.words` array
- Each chip `.wchip` class
- Click toggles `.wchip.hit` class (green background)
- Tracks `S.data[x.id]` as array of selected words
- Shows `x.ph` (placeholder) input below for custom words

#### `renderElisionLines(z, x)`
Multiple sentences with in-place word removal.

**Features:**
- Each sentence is `.elision-line` div
- Words clickable, toggle `.whited` class (white on white)
- Carved result shown in `.carved-result` below each sentence
- Stores state per sentence: `S.data[x.id][sentenceIndex] = { whited: [1, 3, 5] }`

#### `tick()`
Main game loop (runs every 250ms).

**Checks:**
1. Session time vs. exercise timing
2. Advances to next exercise when time expires
3. Updates progress bar (rail visualization)
4. Shows interlude if applicable
5. Updates clock display
6. Checks word limit for auto-advance on freewrite

---

### 9.2 Seeded Randomness

```javascript
function hash(s) {
  let h = 2166136261;
  for (const c of s) {
    h ^= c.charCodeAt(0);
    h = Math.imul(h, 16777619);
  }
  return (h >>> 0) || 1;
}

function rng(seed) {
  let s = seed % 2147483647 || 1;
  return () => (s = s * 16807 % 2147483647) / 2147483647;
}
```

**Usage:**
```javascript
const r = rng(hash("2026-12-07-10:00"));  // Seeded from departure
const word = pick(r, wordArray);           // Random from array
const words = pickN(r, wordArray, 5);      // 5 different random items
```

**Guarantee:** Same seed → same random sequence (across browsers, devices)

---

### 9.3 Data Persistence

**Storage:**
```javascript
S.data[exerciseId] = { ... }  // In-memory
save()                        // → localStorage["wc:s:" + sessionId]
```

**On page load:**
```javascript
S.data = store.get("wc:s:" + sessionId) || {}
```

**Lifetime:** Session data stored until user clicks "Delete this session's writing"

---

### 9.4 Clock (Irish Time)

```javascript
function dublin() {
  const fmtD = new Intl.DateTimeFormat('en-GB', {
    timeZone: 'Europe/Dublin',
    hour: '2-digit', minute: '2-digit', second: '2-digit'
  });
  // Returns current time in Dublin timezone
}
```

All time calculations reference Dublin time, not browser local time.

---

## 10. UI/UX Design System

### 10.1 Color Palette

| Variable | Light | Dark | Usage |
|----------|-------|------|-------|
| `--bg` | #ffffff | #121212 | Page background |
| `--ink` | #111111 | #f1f0ec | Text color |
| `--mut` | #5d5d5a | #a9a8a2 | Muted text (labels, hints) |
| `--line` | #e4e3df | #2c2c2a | Borders, dividers |
| `--soft` | #f4f3ef | #1b1b1a | Soft background (panels, inputs) |
| `--red` | #e0362c | #e0362c | Accent (carved text, focus outline) |
| `--board` | #0f0f0f | #0f0f0f | Departures board background |

### 10.2 Typography

| Use Case | Font | Size | Weight | Line Height |
|----------|------|------|--------|-------------|
| Headlines | Archivo | 34–52px | 800 | 1.05 |
| Labels, UI | Archivo | 15–16px | 600 | 1.2 |
| Prompts | Newsreader | 19–24px | 400 | 1.45 |
| Body text | Newsreader | 19–21px | 400 | 1.6 |

**Fonts:**
- Archivo: Clear, sans-serif (UI chrome, board, timers)
- Newsreader: Serif (writing prompts, content, poems)

### 10.3 Spacing

- **Padding:** 16px, 20px, 28px (clamp for responsive)
- **Gap:** 8px (small), 10px (chips/items), 12px (sections), 20px (blocks)
- **Margin:** 0 (reset), 10px–20px (between sections)

### 10.4 Interactive States

| Element | Default | Hover | Active | Focus |
|---------|---------|-------|--------|-------|
| Button | ink bg | — | — | 3px red outline |
| Input | soft bg, line border | — | ink border | red outline |
| Chip | soft bg, line border | opacity 0.8 | hit: green bg | — |
| Word (elision) | text | opacity 0.8 | whited: white/white | — |
| Word (chips) | soft bg | opacity 0.8 | hit: green bg | — |

### 10.5 Animations

| Element | Animation | Duration | Easing |
|---------|-----------|----------|--------|
| Chip hit | pop (scale 0.6→1) | 350ms | ease-out |
| Bubble appear | pop + opacity | 300ms | ease-out |
| Word whiteout | opacity + color | 200ms | ease-in-out |
| Rail progress | scaleX | realtime | linear |
| Interlude | canvas render | realtime | n/a |

**Reduced motion:** `@media (prefers-reduced-motion: reduce)` removes pop animation

---

## 11. Features & Specifications

### 11.1 Departures Board

**Location:** Lobby page
**Display:** Next 4 upcoming sessions (today + tomorrow)

**Rows show:**
- Time (e.g., "10:00")
- Day + Session name + Status
- Action button

**Status Indicators:**
- Departed (grey) - "Arrived 11:00"
- Running now (red text) - "Running now · Block name · 5m 23s left in block"
- Boarding (countdown) - "Boarding · departs in 2m 45s"
- Future (normal) - "Departs in 3h 20m"

### 11.2 Session Progress

**Visual Indicators:**
- **Rail** (top): 6–9 segments representing blocks
  - `.seg` div filled proportionally (`.seg i` scaleX transform)
  - Red segment = current block
  - Interlude segments slightly faded
- **Clock** (right): Large timer (minutes:seconds)
  - Red text when less than 30s left
- **Block indicator** (right): "Exercise X of N · 5 min"

### 11.3 Exercise Routing

**Rules:**
1. If `ui: "text"` or missing UI → textarea
2. If `ui: "lines"` → `renderLines()`
3. If `ui: "words"` → `renderWords()`
4. If `ui: "poem"` → `renderPoem()`
5. If `ui: "stream"` → `renderStream()`
6. If `ui: "elision"` → `renderElision()`
7. If `ui: "elision-lines"` → `renderElisionLines()`
8. If `ui: "drag"` → `renderDrag()`

### 11.4 Hand Writing Mode

**Display:** Message replaces writezone
```
Write on paper for this one.
The clock keeps time; you'll log your counts at the end.
```

**At summary:** Shows manual input fields
- "Words written (estimate)"
- "Gratitudes written"

### 11.5 Venue Screen Mode

**Display:** Large format (60–80px fonts)
- Title much larger
- Prompt much larger
- Clock much larger
- Writezone hidden
- Full viewport use

**Use case:** Projected onto screen in physical classroom

### 11.6 Summary Screen

**After session ends, shows:**
- Title: "10:00 departure complete" (live) or "Practice run complete"
- Stats:
  - Total words written
  - Exercises with content
  - Gratitudes entered
  - Total session minutes
- Bar chart: Words per block
- Actions:
  - Copy as Markdown (clipboard or download)
  - Add to gallery (shareable exercises only)
  - Delete session data

### 11.7 Word Limit Auto-Advance

**For exercises with `wordLimit: 720`:**
- If total session words ≥ 720, freewrite auto-advances
- Checked every tick (every 250ms)
- Used for open-ended freewrite in short sessions

### 11.8 Reveal (Last 2 Minutes)

**For exercises with `reveal: "bank.field"`:**
- Shows during last 120 seconds of exercise
- Displays in `.reveal` section below prompt
- Format: bold label + content
- Example: Shows original sentence after user has carved it

---

## 12. Browser Support

| Browser | Min Version | Notes |
|---------|-------------|-------|
| Chrome | 90+ | Full support |
| Firefox | 88+ | Full support |
| Safari | 14+ | Full support |
| Edge | 90+ | Full support |
| Mobile Safari | 14+ | Full support (except drag-drop on touch) |

**Known Limitations:**
- Drag-and-drop on mobile is limited (use tap-to-reorder as future fallback)
- No IE11 support
- LocalStorage must be enabled

---

## 13. Data Structures

### 13.1 Session Object (S)

```javascript
{
  id: "2026-12-07-10:00",        // Departure date-time or "practice-123456"
  live: true,                     // true for live, false for practice
  depSec: 36000,                  // Departure seconds since midnight (Dublin time)
  label: "10:00",                 // Departure time display
  cls: "circuit",                 // Class key
  speed: 1,                       // Practice speed multiplier (1, 10, 30)
  ex: [ /* array of exercises */ ],
  data: { /* user input by exercise ID */ }
}
```

### 13.2 Exercise Object

```javascript
{
  id: "p10",                      // Unique ID
  k: "p1",                        // Block key (arrive, p1, i1, p2, i2, close)
  t: "Break the cliché",          // Title
  ui: "lines",                    // UI type
  mode: "inline",                 // For lines: inline or above
  kind: "write",                  // write, interlude, grat
  start: 420,                     // Start time in seconds (session start = 0)
  dur: 300,                       // Duration in seconds

  // Render-specific
  b: "<p>HTML instruction</p>",   // Full HTML (instruction + shows)
  lead: "<p>HTML instruction</p>", // HTML shown in prompt before canvas
  t: "Title",                     // Exercise title
  items: [ /* array for canvas */ ],
  words: [ /* words for chip UI */ ],
  frame: "poem text with ____",   // Frame for poem UI
  rv: "original answer",          // Reveal text (shown last 2 min)
  attr: "Attribution",            // Source for reveal

  // Config
  shareable: true,                // Show "Add to gallery" button
  wordLimit: 720,                 // Auto-advance if words >= this
  timeLimit: 300,                 // Intended time (reference only)
  elisionText: "paragraph text"   // For elision UI
}
```

### 13.3 User Data Structure (S.data)

**Varies by UI type:**

```javascript
// Text/textarea
S.data["ex1"] = "User's written text..."

// Lines
S.data["ex2"] = ["Line 1 response", "Line 2 response", ...]

// Words (chips)
S.data["ex3"] = ["selected", "words"]

// Poem
S.data["ex4"] = ["blank1", "blank2", "blank3", ...]

// Stream
S.data["ex5"] = ["item1", "item2", "item3"]

// Elision (single paragraph)
S.data["ex6"] = { whited: [0, 3, 5, 7] }  // word indices

// Elision lines
S.data["ex7"] = {
  0: { whited: [1, 2] },
  1: { whited: [0, 4] },
  2: { whited: [2] }
}

// Drag
S.data["ex8"] = [2, 0, 3, 1]  // indices in user's chosen order

// Gratitudes
S.data["ex_grat-0"] = "Today gratitude"
S.data["ex_grat-1"] = "Week gratitude"
S.data["ex_grat-2"] = "Year gratitude"
```

---

## 14. Error Handling

### 14.1 JSON Load Failure

**Trigger:** `exercises.json` doesn't load or is invalid JSON

**Display:** Error on departures board
```
Couldn't load exercises.json
Check the file is next to index.html and is valid JSON.
If you opened index.html straight from your computer, run a local server instead.
```

### 14.2 Class Not Found

**Trigger:** Departure references non-existent class

**Behavior:** Falls back to first available class (or "circuit" if exists)

### 14.3 Exercise Not Found

**Trigger:** Class references exercise ID that doesn't exist

**Behavior:** Exercise skipped; next exercise shown

---

## 15. Future Enhancements

### Potential Features
- **Touch-friendly drag** (for mobile)
- **Keyboard navigation** for drag-drop
- **Undo for elision**
- **Larger exercise banks**
- **Custom fonts per session**
- **Dark mode toggle**
- **Export to PDF**
- **Email digest of sessions**
- **Leaderboard (anon word counts)**
- **Custom departure times**
- **Branching exercises** (choose-your-own)

### Potential Integrations
- **Zapier:** Send writing to Notion, Google Docs
- **Email:** Summary delivered to inbox
- **Social:** Share results (anon)
- **Calendar:** iCal feed of departures

---

## 16. Deployment

### 16.1 Local Development

```bash
python3 -m http.server 8000
# Open http://localhost:8000
```

### 16.2 GitHub Pages

1. Create GitHub repo
2. Add index.html, exercises.json, .nojekyll
3. Push to main branch
4. Settings → Pages → Deploy from main branch
5. Live at `https://username.github.io/repo-name/`

### 16.3 Custom Domain

1. Add `CNAME` file: `yourdomain.com`
2. Point DNS CNAME to `username.github.io`
3. Enable HTTPS in GitHub Pages settings

---

## 17. QA Checklist

- [ ] Session starts at correct time (Irish time)
- [ ] All exercises render correctly
- [ ] User input saves to localStorage
- [ ] Word count updates in real-time
- [ ] Timer counts down correctly
- [ ] Progress rail animates
- [ ] Interlude displays (if configured)
- [ ] Seeded RNG produces same exercises for same departure
- [ ] Practice mode works at 1×, 10×, 30×
- [ ] Skip ahead button works (practice only)
- [ ] Summary displays correct word counts
- [ ] Download as Markdown exports correctly
- [ ] Hand writing mode shows input fields at end
- [ ] Venue mode displays large
- [ ] All UI types render (text, lines, words, poem, stream, elision, elision-lines, drag)
- [ ] Responsive design works on mobile
- [ ] Dark mode colors correct (if applicable)

---

## 18. Configuration Examples

### 18.1 Add New Session Class

**In exercises.json:**

```json
{
  "id": "my-class",
  "block": "craft",
  "title": "My Writing Prompt",
  "ui": "text",
  "instruction": "<p>Write about your experience.</p>",
  "wordLimit": 500,
  "shareable": true
}
```

Then in `classes`:
```json
"my-class": {
  "name": "My Class",
  "warmup": ["intention-micro"],
  "craft": ["my-class"],
  "gratitudes": "gratitudes-micro"
}
```

And in `program`:
```json
"my-class": {
  "warmup": { "minutes": [2], "interludes": false },
  "craft": { "minutes": [20], "interludes": false },
  "gratitudes": { "minutes": [2] }
}
```

### 18.2 Adjust Departure Times

**In exercises.json:**

```json
"departures": [
  { "time": "09:00", "class": "circuit" },
  { "time": "17:00", "class": "circuit" },
  { "time": "08:00", "class": "micro" },
  { "time": "12:00", "class": "micro" },
  { "time": "18:00", "class": "micro" }
]
```

---

## 19. Glossary

| Term | Definition |
|------|-----------|
| **Departure** | Fixed time when session begins (synced to Irish time) |
| **Seeded RNG** | Random generation that's identical for same departure |
| **Interlude** | Animated break between blocks (pond, fireflies, tide, snow) |
| **Block** | Section of session (warmup, craft, gratitudes) |
| **Exercise** | Single writing prompt (1–10 min) |
| **Bank** | Content collection (clichés, poems, sentences) |
| **Pick** | Random selection from bank for specific session |
| **UI** | Interactive component type (lines, words, poem, etc.) |
| **Canvas** | Area where user writes/interacts |
| **Reveal** | Optional answer shown at end (last 2 min) |
| **Gratitudes** | Closing reflective exercise (3 items) |
| **Markdown** | Download format for user's writing |

---

**End of Specification**
Version 1.0 | December 7, 2026
