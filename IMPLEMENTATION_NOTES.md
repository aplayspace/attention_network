# Implementation Notes for New Exercise Features

## Summary of Changes to exercises.json

### 1. Tag System for Exercise Classification
All exercises now have a `tags` array that categorizes them:

**Tag Categories:**
- **generative**: Creates new content from prompts
- **transformative**: Rewrites or reshapes existing text
- **editorial**: Cuts, refines, or curates text
- **analytical**: Examines and explains writing techniques
- **structured**: Has specific constraints or format
- **unstructured**: Open-ended writing space
- **freewriting**: Continuous, non-stop writing
- **creative**: Emphasizes imagination and invention
- **precision**: Focuses on exact word choice
- **constrained**: Limited vocabulary or form
- **emotional**: Explores feelings and relationships
- **revision**: Works with previously written text

### 2. Tag Exclusion Rules
In `_meta.tag_exclusions`:
```json
{
  "freewriting": ["freewriting"],
  "unstructured": ["unstructured"]
}
```

This means:
- Only ONE exercise with the "freewriting" tag should appear in a session
- Only ONE exercise with the "unstructured" tag should appear in a session

### 3. New Exercises Added

#### poem-restore (craft)
- **UI type**: `poem` (existing)
- **Tags**: generative, structured, creative, constrained
- **Features**:
  - Uses real published poems with blanks
  - Has `reveal` field showing original poem
  - Has `attribution` field for poet credit
  - Has `shareable: true` flag
- **Bank**: `real_poems` - array of objects with `blanked`, `original`, `attribution`

#### opening-lines (craft)
- **UI type**: `lines` (existing)
- **Tags**: transformative, structured, creative
- **Features**:
  - Shows bullet words from famous novel openings
  - Writer creates opening sentence
  - Has `reveal` and `attribution` fields
  - Has `shareable: true` flag
- **Bank**: `novel_openings` - array of objects with `bullets`, `original`, `attribution`

#### elision-sentence (craft)
- **UI type**: `lines` (existing)
- **Tags**: editorial, structured, precision
- **Features**:
  - Shows wordy sentence
  - Writer removes unnecessary words
- **Bank**: `elision_sentences` - array of objects with `original`

#### elision-carve (craft)
- **UI type**: `elision` ⚠️ **NEW UI TYPE NEEDED**
- **Tags**: editorial, structured, creative
- **Features**:
  - Interactive word-clicking to "white out" words
  - Carves new meaning from remaining words
  - Has `shareable: true` flag
- **Bank**: `elision_paragraphs` - array of objects with `original`

## Required Implementation in index.html

### 1. Tag-Based Exercise Selection Logic

Modify the exercise picker to:
1. Read `_meta.tag_exclusions` from exercises.json
2. When randomly selecting exercises for warmup/craft blocks:
   - Track which tags have been used
   - For each exclusion rule, ensure only ONE exercise with that tag appears
   - Example: If "word-association" (freewriting tag) is selected, exclude "curate" and "ways-to-say" from selection

**Suggested algorithm:**
```javascript
function selectExercises(pool, count, usedTags = new Set()) {
  const selected = [];
  const exclusions = exerciseData._meta.tag_exclusions;

  for (let i = 0; i < count; i++) {
    const available = pool.filter(ex => {
      // Check if any of this exercise's tags are excluded
      return !ex.tags.some(tag => {
        const excludeList = exclusions[tag];
        if (!excludeList) return false;
        // Check if any excluded tag has already been used
        return excludeList.some(excludedTag => usedTags.has(excludedTag));
      });
    });

    const chosen = randomChoice(available);
    selected.push(chosen);

    // Mark all this exercise's tags as used
    chosen.tags.forEach(tag => usedTags.add(tag));
  }

  return selected;
}
```

### 2. New 'elision' UI Type

Create a new UI renderer for `ui: "elision"`:

**Behavior:**
- Display paragraph text with each word as a clickable span
- Clicking a word toggles it between normal and "whited out" state
- Whited out words: `opacity: 0.2; text-decoration: line-through;` or similar
- Save state: array of word indices that are whited out
- Display carved result: show only non-whited words in sequence

**HTML structure:**
```html
<div class="elision-container">
  <div class="elision-text">
    <span class="word" data-index="0">In</span>
    <span class="word" data-index="1">the</span>
    <span class="word whited" data-index="2">modern</span>
    <!-- etc -->
  </div>
  <div class="carved-result">
    <strong>Your carved sentence:</strong>
    <p class="carved-text"><!-- dynamically updated --></p>
  </div>
</div>
```

**JavaScript:**
```javascript
function renderElisionExercise(exercise, content) {
  const words = content.split(/\s+/);
  const whitedIndices = new Set();

  const container = document.createElement('div');
  container.className = 'elision-text';

  words.forEach((word, i) => {
    const span = document.createElement('span');
    span.className = 'word';
    span.dataset.index = i;
    span.textContent = word + ' ';
    span.onclick = () => toggleWord(i);
    container.appendChild(span);
  });

  function toggleWord(index) {
    if (whitedIndices.has(index)) {
      whitedIndices.delete(index);
    } else {
      whitedIndices.add(index);
    }
    updateDisplay();
  }

  function updateDisplay() {
    // Update word styling
    container.querySelectorAll('.word').forEach((span, i) => {
      span.classList.toggle('whited', whitedIndices.has(i));
    });

    // Update carved result
    const carved = words
      .filter((_, i) => !whitedIndices.has(i))
      .join(' ');
    document.querySelector('.carved-text').textContent = carved;
  }
}
```

### 3. Attribution Display

For exercises with `attribution` field:
- After `reveal` is shown, display attribution
- Format: `<p class="attribution">— {attribution}</p>`
- Style: smaller, italic, right-aligned

### 4. Shareable Feature (Future Enhancement)

Exercises marked with `shareable: true` should offer sharing options:

**Option A: Local Gallery (Simple)**
- After completing exercise, show "Add to gallery" button
- Store results in localStorage with key like `gallery_{exerciseId}_{timestamp}`
- Create gallery page accessible from summary showing all shared results
- Filter by exercise type

**Option B: AI Curation (Advanced - requires backend/API)**
- Send completed sentence to Claude API
- Prompt: "Rate this response to the exercise '{title}' on grammatical correctness (0-1) and unusualness/creativity (0-1). Return JSON: {grammar: float, creativity: float}"
- Display top N most unusual+grammatical responses
- Requires: API key, backend proxy, or client-side API calls

**Option C: Peer Sharing (Most Complex)**
- Requires backend server
- Users can opt-in to share anonymously
- Results stored in database keyed by departure time + exercise ID
- Display random selection from same departure

**Recommendation**: Start with Option A (local gallery). This requires no backend and maintains the privacy-first ethos.

### 5. CSS Updates Needed

```css
/* Elision UI */
.elision-container {
  margin: 1em 0;
}

.elision-text {
  line-height: 1.8;
  font-size: 1.1em;
  margin-bottom: 2em;
  user-select: none;
}

.elision-text .word {
  cursor: pointer;
  padding: 0.1em 0.2em;
  border-radius: 2px;
  transition: all 0.2s ease;
}

.elision-text .word:hover {
  background: rgba(255, 255, 255, 0.1);
}

.elision-text .word.whited {
  opacity: 0.2;
  text-decoration: line-through;
  color: #666;
}

.carved-result {
  margin-top: 2em;
  padding: 1em;
  background: rgba(255, 255, 255, 0.05);
  border-left: 3px solid var(--accent-color);
  font-style: italic;
}

/* Attribution */
.attribution {
  margin-top: 1em;
  font-size: 0.9em;
  font-style: italic;
  text-align: right;
  opacity: 0.7;
}

/* Shareable indicator */
.shareable-badge {
  display: inline-block;
  font-size: 0.75em;
  padding: 0.2em 0.5em;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 3px;
  margin-left: 0.5em;
}
```

## Testing Checklist

- [ ] Tag exclusions work: no two "freewriting" exercises in same session
- [ ] Tag exclusions work: no two "unstructured" exercises in same session
- [ ] poem-restore shows blanked poem, allows filling, reveals original + attribution
- [ ] opening-lines shows chips of bullet words, allows sentence writing, reveals original + attribution
- [ ] elision-sentence shows wordy sentence, allows rewriting
- [ ] elision-carve shows clickable words, whiting out works, carved result updates
- [ ] All new exercises appear in random selection for craft block
- [ ] Shareable exercises show sharing option (if implemented)

## Content Banks Summary

New banks added to exercises.json:

1. **real_poems**: 5 public domain poems with blanked/original/attribution
2. **novel_openings**: 5 famous first lines as bullets/original/attribution
3. **elision_sentences**: 4 wordy sentences to trim
4. **elision_paragraphs**: 3 verbose paragraphs to carve

All are public domain or properly attributed.
