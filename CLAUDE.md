# CLAUDE.md

## What this is

**Nyelvtanuló füzet**: a German→Hungarian vocabulary learning game for kids — a Duolingo-style single-page web app —
with a second, **Romanian practice section** (Román) for a Hungarian-speaking child doing a
Romanian school workbook. The two sections are switched by notebook tabs at the top of each home page.
The whole app is **one self-contained file: `index.html`** (HTML + CSS + JS, ~6800 lines).

There is **no build step, no package manager, no dependencies, and no test suite**.
Do not introduce any of those unless explicitly asked.

## Deployment

GitHub Pages, the same way as the sibling `exam_learning` app: repo
`dezsovarga/nyelvtanulo`, Pages serves the `main` branch root as-is, live at
https://dezsovarga.github.io/nyelvtanulo/. To publish a change: commit and `git push`;
Pages rebuilds in about a minute. Only `index.html`, `CLAUDE.md` and `.gitignore` are in the
repo: the source photos (`images/`, `images_ro/`) are git-ignored on purpose (copyrighted book
pages, school worksheets) and must never be committed. Progress lives in each browser's
`localStorage`, so the hosted copy and a local `file://` copy keep separate progress.

## Running it

```
open index.html
```

That's the entire workflow. Edit the file, reload the browser. Verification is manual — click
through the affected game mode in the browser.

## Files

| Path | Role |
|---|---|
| `index.html` | The entire application |
| `WhatsApp Image 2026-05-10 at *.jpeg` | Photos of the school worksheets the vocabulary was transcribed from — source material, not used at runtime |
| `images_ro/work_book/<page>.jpg` | The child's Romanian workbook (caiet, grade 2, units I–III, pages 3–41), with his own answers written in. The Romanian exercise types and content are modelled on them, not copied |
| `images_ro/book/<page>.jpg` | The matching Romanian textbook (manual, pages 9–49). Workbook tasks often say "pe baza textului din manual" and refer to these pages |
| `images_ro/scenarios/*.jpg` | Picture-dictionary spreads (not from the textbook) that became the **extra lessons** Találkozáskor, Lefekvés and Bevásárlás. Named by topic, not page number: their printed numbers belong to another book and would clash with `book/` |
| `images_ro/cuprins.jpg` | The textbook's table of contents (page 4), the source of `RO_BOOK` |
| `.claude/settings.local.json` | Permissions (allows `open *`) |

All `images_ro/` photos are source material, never loaded at runtime (only the `lesson` path is shown as text). Files in `book/` and `work_book/` are named by the page number printed on the page, so the two folders share numbers; when adding photos, rename them the same way.

The vocabulary in `WORDS` comes from those worksheet photos (e.g. the `tiere` list matches the
"Tiere" sheet 1:1, in order). If asked to add words from a new photo, read the image and
transcribe it into a new `WORDS` category the same way.

## Architecture

`index.html` has three parts, in order:

1. **`<style>`** — all CSS, section-commented (`/* MATCHING */`, `/* SETTINGS */`, …).
   See **Design system** below. Use the `:root` variables, never raw hex.
2. **`<body>`** — the home screen is `.sheet-head` (title + stats) → `.daily` (word of the day)
   → `.sheet-cols` (topics | play), then four more static screens, each `<div class="screen" id="...">`:
   `homeScreen`, `leaderboardScreen`, `lessonScreen`, `resultsScreen`, `speedResultsScreen`
   (and, for Romanian, `roHomeScreen`, `roTestScreen` and `settingsScreen`).
   Only one carries `.active` at a time; `showScreen(id)` swaps it. Plus a global toast
   (`#toast`) and streak badge (`#streak`).
3. **`<script>`** — data, state, the timed-round engine, and one render function per game mode.

### Settings panels

The home screen's two toggles (`Gyorskör mód`, `Szó mutatása`) share the `.setting-*` classes.
Each panel sets its own `--accent` custom property (orange by default, `.blue` for the listen
panel) and the switch, border and duration buttons all read that variable — add a third setting
by copying the markup and giving it an accent class, not by duplicating the CSS.
`renderTimedPanel()` paints both from state on every `renderHome()`.

### State

```js
state            // points, wordsLearned (Set), bestStreak, currentStreak, current lesson progress
matchState       // matching game
memoryState      // memory game
timed            // Gyorskör mód: on/seconds preference + the live clock
showListenWord   // Hallgasd meg!: show the German word while it is spoken
```

Persistence is `localStorage` only, two keys:

- `germanHunState` — `{ totalPoints, wordsLearned[], bestStreak }` via `loadState()` / `saveState()`.
  Note `wordsLearned` is a `Set` in memory but serialized as an array. Also persists the player's
  `timedOn` / `timedSeconds` / `showListenWord` preferences.
- `germanHunScores` — ONE flat list of timed results, each `{mode, seconds, name, score, correct,
  wrong, date}`. A "ranking list" is a filtered *view*, not its own storage: `boardFor(mode,
  seconds)` filters and sorts, `addScore()` trims each `(mode, seconds)` bucket to 10. Duration is
  part of a score's identity — ranking a 30s run against a 120s run would rank the clock, not the
  player — so adding a value to `DURATIONS` creates new boards with no migration needed.
- `germanHunRomanian` — the Romanian section's own progress; see **Romanian section** below.
  `germanHunState` also persists `section`, the language tab that was open last.
- `germanHunLeaderboard` — the retired pre-`MODES` key. `migrateOldLeaderboard()` folds it into
  `germanHunScores` as `quiz`/60s on first load, then deletes it. Don't reintroduce this key.

Both loads are wrapped in `try/catch` returning a default — keep that, corrupted storage must not
break the app for a kid.

### Game modes

Five modes, declared in `MODES` (name, emoji, words-per-round):

| Mode | Render fn | Board size |
|---|---|---|
| `match` (Párosítás) | `renderMatch()` | 8 |
| `quiz` (Kvíz) | `renderQuiz()` | 10 |
| `memory` (Memória) | `renderMemory()` | 6 |
| `write` (Írás) | `renderWrite()` | 10 |
| `listen` (Hallgasd meg!) | `renderListen()` | 10 |

Hallgasd meg can run two ways, switched by the **Szó mutatása** toggle (`showListenWord`,
default on): with the word shown (`#listenWord` beside the speaker) it is an audio+spelling
pairing — hear and read the same word at once; with it off it is a pure listening test and the
word is never rendered. Both are intentional, so don't "fix" either one; change the default only
if asked.

Írás can be answered by **typing or speaking**, switched by the **Válasz kimondása** toggle
(`writeByVoice`, default off; the toggle disables itself when `SpeechRec` is missing). Voice mode
keeps the same `#writeInput` — it just becomes read-only and the recogniser fills it, so
`checkWrite()` scores a spoken answer through exactly the same path as a typed one.

- Recognition language follows the answer (`data-lang` → `de-DE` / `hu-HU`), and all of
  `maxAlternatives` are searched for a match before falling back to the engine's first guess.
- **Spoken answers are article-forgiving** (`spokenMatches()`): recognisers routinely drop or
  merge a short `der`/`die`/`das` or `a`/`az`, so "Affe" is accepted for "der Affe". Typed
  answers stay strict — don't loosen those.
- **Every failure path returns the keyboard.** `voiceFallback()` unlocks the input, relabels the
  mic button to Ellenőrzés, rewrites the hint, and explains what happened, for no permission, no
  speech, an engine error, or no `SpeechRec` at all. A child must never be stuck with a dead mic.
- `abortVoice()` runs on re-render, on Segítség and on `goHome()`, so a live recogniser never
  outlives its question.

Note that microphone permission is generally **not granted to `file://` pages**, so voice input
usually needs the app served over http (`python3 -m http.server`). The fallback covers it, but
that is why the toggle is off by default.

Írás has a second button, **Segítség** (`showWriteHelp()`): it reveals the answer and scores the
word as a miss, so a learner who is stuck still sees the word instead of guessing blindly. It
shares the wrong-answer path (`markWrong()`, no points, streak reset) but pauses 2500ms rather
than 1500ms, because the point is to read a word you did not know. `writeAnswered()` guards both
buttons so a stray Enter during the reveal cannot score the same word twice.

`startLesson(mode)` is the single entry point for all of them, timed or not. Untimed, a mode
advances with `state.lessonStep++` → `updateProgress()` → re-render, and calls `showResults()`
once `lessonStep >= lessonWords.length`.

### Gyorskör mód (timed rounds)

The `timed` object (`{on, seconds, timeLeft, running, hidden}`) turns ANY mode into a clocked
round. This replaced the old standalone `speed` mode, whose `speedState` and duplicated
quiz/leaderboard code are gone. When `timed.on`:

- `startTimedRound()` runs the 3-2-1 `showCountdown()`, then `startTimer()` + `renderCurrentMode()`
- the header clock (`#lessonTimer`) shows the countdown, and `updateProgress()` repurposes the
  progress bar as a draining timer bar instead of a step counter
- the round never self-terminates: question modes (quiz/write/listen) call `refillIfNeeded()` to
  reshuffle the pool, board modes (match/memory) call `finishBoard()` to deal a fresh board
- `endTimedRound()` → `showTimedResults()` → name prompt + that board's ranking

All modes share `markCorrect()`'s scoring, so timed scores are comparable within a mode. Any new
mode must honour `timed.running` in its "round over" branch, or it will end early against the clock.

### Scoring

- Every mode, timed or not: `markCorrect()` awards `10 + min(currentStreak * 2, 20)` and saves
  state. One formula everywhere is what makes a mode's ranking list meaningful — don't give a
  mode its own scoring.
- `markWrong()` resets `currentStreak` to 0. `bestStreak` only ever grows.

## Romanian section (Román)

Everything lives in one script block headed `ROMÂNĂ`, just before `// INIT`, plus the static
`roHomeScreen`. It reuses the lesson screen, `markCorrect()` / `markWrong()` (same scoring formula),
toasts, `matchClick()` and the results screen; it never touches `MODES`, the timed rounds or the
leaderboards (Romanian rounds are always untimed: they are for learning, with explanations).

- **`section`** (`'de'` | `'ro'`, persisted in `germanHunState`) decides which home `goHome()`
  opens, and `stats()` returns `state` or `ro`, so points / learned words / best streak are kept
  per section. `switchSection()` is the tab handler.
- **Storage**: `germanHunRomanian` = `{ totalPoints, wordsLearned[], bestStreak, levels, miss,
  readDone, roOnly, tests, topic, upTo }` via `loadRo()` / `saveRo()` (called from `loadState()` / `saveState()`).
  `levels[mode]` is 1–3; `miss[word]` counts mistakes; `readDone[textId]` counts reads; `topic` is
  the selected lesson / theme and `upTo` the "Eddig tanultuk" lesson (both dropped on load if the
  key no longer exists).
- **Content** (data only, add freely):
  - `RO_WORDS`: themes (and the three extra lessons); every word lives in exactly one theme. Each word is `[syllables, hungarian, emojiPicture]`, e.g.
    `["ca-să", "ház", "\u{1F3E0}"]`. The hyphenated syllables are the single source: the plain
    word, the syllable game and speech derive from them, so **syllabify correctly** (school rules:
    `ia`, `ie`, `ea`, `oa`, `iu` stay in one syllable; a final short `i` is not its own syllable:
    `luni`, `o-che-lari`). Same uniqueness rule as `WORDS`: no shared Hungarian meanings, and
    keep pictures unique too. Leave the
    picture `""` when it would be mistaken for another word's (`motan` beside `pisică`, every diminutive but `ursuleț`);
    shops are `\u{1F3EA}` plus what they sell. A picture is an emoji, a few emoji (`pădure` is three trees), or
    an `RO_DRAW` entry: a small inline SVG for things no emoji shows clearly. Drawings keep their
    own fill colours in both themes; only the outline is a token (`--draw-line`). The `exercitii` topic teaches the workbook's instruction verbs.
  - `RO_FILL` (gap fill, with a Hungarian `why`), `RO_ORDER` (sentence building), `RO_DIALOG`
    (question/answer pairs), `RO_TEXTS` (reading texts with true/false and multiple-choice
    questions; `o[0]` is the right option). Each item has `lvl` 1–3, its book lesson `l` (an
    `RO_BOOK` key, or `"extra"` for material not tied to the book) and an optional theme `t`.
  - `RO_SPOTS` / `RO_CONFUSE` / `RO_TIPS`: the letters drilled by Hiányzó betű, the
    Hungarian-speaker mistakes used as wrong options, and the explanation for each.
- **Exercise types** are `RO_MODES` entries: `build(level)` returns the round's items,
  `render()` draws `state.lessonWords[state.lessonStep]`. Choice questions set `roRound.q` and
  use `roChoiceHtml()` / `roChoose()`; tile exercises use `roDrawTiles()` / `roTileTap()`.
  A new type is one entry plus a render function.
- **Teaching loop**: every task shows its Romanian workbook-style instruction above a
  Hungarian one (`roTask()`). A wrong answer goes through `roWrong()`: it shows an explanation,
  waits for **Értem, tovább**, and re-asks the item once at the end of the round. `pickWords()`
  puts missed and unlearned words first; the **Hibáim** topic appears when there are misses.
  `roFinishRound()` raises a mode's level after a round of 80% or better, and lowers it below 40%.
- **Settings page** (`settingsScreen`, `showSettingsPage()` / `renderSettingsPage()`): opened with the gear on the
  Romanian home; for now it holds only Csak románul. Put further Romanian preferences there as `.setting-panel`s.
- **Csak románul** (`ro.only`, toggle on the settings page, **default on**, persisted in
  `germanHunRomanian` as `roOnly`; the old `only` key is ignored on purpose, since it held `false` on every
  device that never chose): exercise screens drop every Hungarian helper (task line, translations,
  the Magyarul button) and use Romanian explanations and buttons via `tr(hu, ro)`. So every
  explanation needs both languages: `why` / `wr` on `RO_FILL` and reading questions, and
  `RO_TIPS` / `RO_TIPS_RO`. Hungarian stays only where it *is* the exercise (Írás prompt,
  Párosítás column, Hallgasd meg! options); Mondatépítés then hides its Hungarian
  prompt. Its tiles never show which word comes first: `roPlainWords()` drops the punctuation and
  the capitals (names keep theirs), in practice and in both tests, so give an `alt` for every
  other valid word order.
- **The book** (`RO_BOOK`, from `images_ro/cuprins.jpg`): the Romanian home follows the textbook's
  table of contents, units → lessons, in the order he learns them at school. Unit I *Din nou la
  școală* (textbook 9–19, workbook 3–8): `u1_vacanta`, `u1_scoala`, `u1_place`, `u1_litere`,
  `u1_citesc`, `u1_recap`; Unit II *Sunetele și literele a, e, c, i, s, ă, j* (20–43, workbook 9–35):
  `u2_a` (Paltonul nou, oa), `u2_e` (La aeroport, ea), `u2_c` (Cartea cu animale preferate), `u2_i`
  (Filmul, ia/ie), `u2_s` (Meseriile preferate), `u2_ah` (Copiii ascultători, ua/uă), `u2_j`
  (Jocul Lego, Hai la joacă!, Surpriza), `u2_recap`; Unit III *Sunetele și literele ș, ț* (44–49,
  workbook 36–41) so far: `u3_sh` (Cocoșelul și șarpele; s / ș, singular and plural `frumos / frumoși`,
  past tense) and `u3_tz` (Invitația; t / ț, diminutives `casă / căsuță`, plurals `robot / roboți`, future
  `ne vom juca`). **Unit III is unfinished**: its title lists only the letters covered so far (the book goes on
  to î, â and the ce/ci groups), and it has no `recap` until those pages are photographed. When they are, extend the
  unit's `ro`, `hu` and `pages` and add `u3_recap`; `roEvalPick()` copes with a unit that has no recap. A lesson has `pages` (textbook), `wb`
  (workbook), optional `parts`, `phrases` and `letters`, and `words`: a space-separated list of
  Romanian spellings (multi-word expressions set off with `|`) that resolves to the theme's word
  objects, so a word exists once and its progress is shared. It owns every item with `l: "<key>"`.
  A `kind: "recap"` lesson covers its whole unit plus its own items, and its Dolgozat is the unit's
  Evaluare. `RO_LESSONS` / `RO_LESSON_ORDER` are built from it.
  - **Selection** is one function, `roScope()`: a book lesson, a unit recap, an extra lesson, a
    theme, Hibáim, or everything (limited to the lessons up to **Eddig tanultuk**, `ro.upTo`, when
    it is set). It returns `{ words, has(item), strict, test }`, and `roPool`, `pickItems`,
    `roOptionsFor`, `roPickText`, the dialogue distractors, `roTestPick` and `startRoTest` all ask
    it. Lessons are strict (never borrow other content); a theme too small for an exercise borrows
    from everything. An exercise type with no material in the selected lesson is hidden on the home
    page and left out of the test (every book lesson has
    material for Olvasás: at least two reading texts).
  - **Letters**: a lesson's `letters` (II.4: `ia`, `ie`) are drilled first by Hiányzó betű
    (`roFocus()`, `roLetterPool()`); they must be `RO_SPOTS` keys.
    `s` is otherwise drilled only from level 2, and `t` only in a lesson that lists it (`u3_tz`), see `roSpots()`.
  - **Extra lessons**: `talalkozas` (Találkozáskor), `culcare` (Lefekvés) and `bevasarlas` (Bevásárlás), from
    `images_ro/scenarios/`, stay `RO_WORDS` topics with `lesson`, `uses` and `phrases`; their items
    keep `t: "<key>"` and `l: "extra"` (only `bevasarlas` has `RO_BANK` sets, so the other two leave
    Melyik szó hova? out and their Dolgozat has 25 questions). A Romanian spelling may exist only once in all of `RO_WORDS`:
    `casă` is the house, so the till is the entry `la casă`. Themes sit in the folded **Témák** box under the book.
  - **Texts** from the textbook are retold in short sentences with the same characters and facts,
    so the workbook's A/F questions about them still work. Retell, never copy: the repo is public.
    The other `RO_TEXTS` stories are our own, written around the lesson's words. A text has 6–7
    questions (a round asks them all), and each `why` / `wr` quotes the sentence that answers it.
  - **To add a book lesson** (the rest of Unit III and later): its entry in `RO_BOOK`, any new words in a theme,
    and `l`-tagged `RO_FILL` / `RO_ORDER` / `RO_DIALOG` / `RO_TEXTS` items, enough of each kind for
    every exercise type at level 1 (Unit III lessons have 18 fill, 15 order, 12 dialogue, 4 bank and 3 texts each), and
    `RO_BANK` sets and `RO_COLOR_NOUNS` for its things. Verify as described under **Checking Romanian content**. Test scores carry `lesson` = the key, so each lesson, unit and
    extra lesson keeps its own best score (`roLessonInfo()` names them, also old keys).
- **Types taken from the Evaluare page (textbook 43)**: **Szótagolás** (`split`, `renderRoSplit()`):
  the child taps the gaps where syllables end; right only if every break matches `syl` (one-word
  entries of 2+ syllables, `roSplitPool()`). **Melyik szó hova?** (`bank`, `renderRoBank()`, data
  `RO_BANK`): one word list for three sentences, each word used once, one word left over (`extra`);
  practice and test both hand in with a button, the test scores per right sentence. Write every
  `RO_BANK` set so each word fits exactly one gap and the extra word fits none (never two
  adjectives of one gender or two colours that could swap); each set has `l`, `lvl`, `why` / `wr`.
- **Evaluare – Felmérő** (`startRoEval()`, `RO_EVAL`): a second test button that reproduces the
  Evaluare page (textbook 43): its five exercise types (`colors`, `picwrite`, `split`, `order`,
  `bank`), three of each, 15 exercises for 100 points, graded per type like the book's five
  evaluation boxes plus an overall calificativ. `roEvalPick()` takes three distinct items from the
  selected lesson, then its unit, then everything taught. Its sentence building uses only sentences of
  `RO_EVAL_ORDER_MIN`–`RO_EVAL_ORDER_MAX` (4–6) words, and never adds the level-3 extra word.
  As on the page, its words are shown in lower case and without the final mark (`roPlainWords()`),
  so the order has to come from the meaning; sentences with a name are skipped there
  (`roEvalOrderFits()`, `roNames()`: capitalised words found mid-sentence, plus a short list of
  names that only ever start one; add a new character's name there if it only starts sentences). Both tests share `roStartTest()`; a
  Felmérő score is saved with `kind: 'eval'` and has its own best score.
  **Milyen színű?** (`colors`, `renderRoColors()`, data `RO_COLOR_NOUNS` / `RO_COLORS`; only
  things that really come in any colour, never animals or people, and the selected lesson's own come first): a picture
  (one or three of a thing, plural half the time at every level) and a colour square; the options
  are another colour and the other number in the same colour (level 3 adds a fourth), so the colour
  has to agree with the noun, and the Felmérő always has one singular and one plural (`roColorPhrase()`: a neuter noun takes the
  masculine form in the singular and the feminine one in the plural). **Írd le a rajzot!**
  (`picwrite`): Írás with the picture only (`renderRoWrite(true)`, `roPicWritePool()` skips
  qualities, verbs, colours, days and instruction words, and `RO_NOT_DRAWABLE`: words like `vârstă`
  whose picture only makes sense beside the word). The picture must be nameable on its own, so
  view a new one at full size, without its word, before adding it.
- **Checking Romanian content**: there is no test suite, so after adding data run a throwaway script in the
  browser console that checks: no duplicate `ro` / `hu` / `pic` in `getRoAll()`; every `RO_BOOK` word resolves (the
  app also logs `RO_BOOK: unknown word`); each `RO_ORDER` `alt` uses exactly the words of `s`; `a` is in `o`; for each
  lesson every `RO_MODES[m].build(1..3)` returns items; `startRoTest()` gives 27 and `startRoEval()` 15 exercises
  worth 100 points with no `roItemKey()` repeated. Names that only start sentences go in `roNames()`. This adds
  points and scores to that browser's `localStorage`, so never run it where the child's real progress is.
- **Calificative**: Dolgozat results also show the school mark (`roCalif()`, `RO_CALIF`):
  Foarte bine from 85 points, Bine from 65, Suficient from 45, else Insuficient, overall and per
  exercise, and beside a lesson's best score.
- **Dialogue meaning groups**: `RO_DIALOG` items that ask the same thing (`Cum te numești?` /
  `Cum te cheamă?`) share a `k`, and are never offered as each other's wrong options.
- **Dolgozat (test)**: the draw is **purely random on purpose** (`roRandom`): missed or unlearned words, the
  current level and the least-read story get no preference, unlike practice and the Felmérő. The level still caps the
  difficulty of sentence items. `startRoTest()` asks 27 questions covering every `RO_MODES` type:
  `RO_TEST_COUNT` says how many of each (unlisted types get one). `roTestPick()` takes that many different
  random items, or the whole board for `board` modes, from `roScope()` (a lesson with too little material
  gets fewer; the Olvasás questions share one story), and splits exactly 100 points over them (`roTestPoints()`). The exercises are the
  practice renderers themselves, run with `roRound.test = true`: the shared answer paths
  (`roChoose`, `roCheckTiles`, `roCheckWrite`, and `roCheckPairs` for the neutral numbered pairing
  that replaces `matchClick` in a test) then call `roTestAnswer({frac, given, right, explain})`
  instead of giving feedback, so nothing turns green or red during a test. Tiles wait for a
  **Kész, beadom** button instead of auto-checking, Segítség and Magyarul are hidden, and every
  exercise can be skipped. `roTestGrade()` is the only place points are added up
  (`round(frac * pts)`, capped per exercise and at 100). Partial credit: matching per right pair,
  Írás half for a right word missing its ă â î ș ț. Results (`roTestScreen`) show the score, a
  breakdown with one line per type and a Hungarian mistake review (explanations built through `roHu()`);
  missed words go to Hibáim, and scores are kept in `ro.tests` (last 20). No word is asked twice in
  one test (`roUsed`; only a lesson too small for that repeats one), in the Felmérő too. **A new exercise type
  joins the test automatically** if its renderer sets `roRound.ask` (the question shown in the
  review) and its answer path calls `roTestAnswer()` when `roRound.test` is set.
- Typed Romanian is accent-forgiving (`normalizeStr()` folds ă â î ș ț and the cedilla ş ţ),
  but a missing diacritic is still pointed out, and on-screen ă â î ș ț keys are provided.
- The Romanian **Hallgasd meg!** (`renderRoListen()`) is audio only at every level: the written word
  appears only after a wrong answer, or when the device has no Romanian voice.
- Speech: `speakRomanian()` (`ro-RO`) shares `speakText()` / `getVoice(lang)` with `speakGerman()`.
  macOS ships a Romanian voice (Ioana); check one is installed before debugging silence
  (System Settings › Accessibility › Read & Speak, called Spoken Content on older macOS).
  `getVoice()` prefers Enhanced/Premium voices. If no `ro` voice exists, `speakText()` refuses
  to speak Romanian (toast) rather than let the browser read it with its default English voice,
  and `renderRoVoiceHint()` on the Romanian home shows the voice in use, or install steps.

## Design system — "Füzet"

The app is styled as a page of a Hungarian squared exercise book (`kockás füzet`), the same
object the vocabulary was photographed from. **Dark mode is the same notebook after dark: a
classroom blackboard** — slate ground, chalk-drawn ruling, pastel chalk instead of coloured
pencil. Both themes are one design, not two; neither is the dark Duolingo look it started as.

**Every colour in component CSS is a token — there are zero literal hex values below `:root`.**
That is what makes the theme a pure token swap, so keep it that way: a new component reads
`var(--…)`, and a genuinely new colour gets a token in *all three* palette blocks.

Themes live in three blocks that must stay in sync:
1. `:root` — the light palette.
2. `@media (prefers-color-scheme: dark) :root:not([data-theme="light"])` — dark, for the first
   paint before JS runs (without it a dark-preferring machine flashes white).
3. `:root[data-theme="dark"]` — dark, for an explicit choice from the 🌙/☀️ button.

Blocks 2 and 3 are identical by design. `theme` (`null` = follow the system) persists in
`germanHunState`; `applyTheme()` stamps `data-theme` on `<html>`, and a `matchMedia` listener
re-applies on system change *only while the player has not chosen*.

- **Paper and ruling.** `body` carries a real 24px CSS grid (`--u`), and layout spacing snaps to
  that unit. `--paper`, `--paper-warm`, `--rule`, `--rule-soft` are the sheet; `--ink` /
  `--ink-soft` are pen navy.
- **Coloured pencils (chalk in dark), semantic.** `--blue` (interactive), `--green` (correct),
  `--red` (wrong), `--yellow` (points), `--violet`, `--orange`, `--pink`. `--correct` /
  `--wrong` / `--gold` alias these, so JS that adds `.correct` / `.wrong` needs no colour
  knowledge. Fills pair with `--on-accent` for legible text on top, tinted states use
  `--tint-*`, and raised surfaces use `--surface` — never `#fff`.
- **Type.** `--display` (Arial Rounded MT Bold → Trebuchet MS) for headings, prompts, numbers and
  the words themselves; `--body` (Trebuchet MS) for UI text. Two families, clearly distinct roles.
- **Three component vocabularies — keep them distinct.** Topics are dashed cut-out boxes that go
  solid-and-tinted when *circled* (`.cat-btn.selected`); modes are paper tabs with a coloured
  left spine (`.mode-btn`); settings are quiet ruled boxes. Flattening these into one rounded
  card style is what the design is avoiding.
- **One bold thing.** The word of the day (`.daily`) is the hero on home; inside an exercise the
  prompt word is. Everything else stays quiet. The write input is a writing line, not a box.
- **Motion** is limited to answer feedback (star burst, shake) and respects
  `prefers-reduced-motion`.

Avoid the generated-page tells this design was checked against: ALL-CAPS eyebrow labels, meta
strings joined with middle dots (say "Kvíz, 60 másodperc", not "Kvíz • 60s"), identical cards
with one shadow everywhere, and `→` glued to button text.

## Conventions — follow these exactly

**Both languages are spelled correctly, with full accents.** Hungarian carries á é í ó ö ő ú ü ű
(`"Tanulj németül!"`, `"Párosítás"`, `"a ló"`, `"hétfő"`) and German keeps its umlauts and ß
(`"März"`, `"der Bär"`, `"die Gießkanne"`). Written literally as UTF-8 in the source — not as HTML
entities or `\u` escapes. The file is UTF-8 and declares `<meta charset="UTF-8">`; keep it that way.
(Earlier revisions used accent-free ASCII Hungarian; that is no longer the convention.)

**Emoji are escaped, never literal.** In JS: `'\u{1F31F}'`. In HTML: `&#x1F600;`. Keep this —
mixing in raw emoji breaks the file's consistency.

**Answer checking is accent-insensitive** via `normalizeStr()`, which folds `ä ö ü ß`,
`á é í ó ő ú ű` and Romanian `ă â î ș ț` (plus cedilla `ş ţ`) down to ASCII on both sides. A child typing `marz` for `März`, or `a lo` for
`a ló`, is still correct — so displaying accents costs nothing in write mode. If you add a
language feature that compares text, route it through `normalizeStr()`, and if you introduce a
character it does not fold, add it there too.

**Rendering style**: mode renderers build markup as a template literal and assign to
`lessonArea.innerHTML`, wiring interaction through inline `onclick="..."` attributes. This is the
house style — match it rather than introducing event delegation or a framework. When interpolating
a word into an inline handler, escape quotes the way the existing code does:
`o.de.replace(/'/g, "\\'")`.

**Feedback on every answer**: correct → green class + `showToast(..., 'correct')` + `spawnStars(x, y)`;
wrong → red class, reveal the right answer, `showToast(..., 'wrong')`. Keep new interactions
consistent with this, and keep the ~600–1500ms delay before advancing so the kid can read it.

## Adding vocabulary

`WORDS` is the single source of truth. A category is:

```js
kulcs: {
  name: "Magyar nev", emoji: "\u{1F600}", words: [
    { de: "der Hund", hu: "a kutya" },
  ]
},
```

Add the key and it appears automatically — `renderHome()` builds the category grid from
`Object.entries(WORDS)`, and the "Összes szó" button aggregates everything via `getAllWords()`.
`renderDaily()` also picks the home page's word of the day from the same pool, keyed on the day
number so it is stable for 24 hours. Nothing else needs touching.

German nouns carry their article (`der`/`die`/`das`) and the Hungarian side carries `a`/`az` to
match; verbs and phrases are bare (`tanzen` / `táncolni`). Never let two different German words
share one Hungarian translation — a 4-choice question can then have two right answers but score
only one (why `die Mauer` is `a kőfal`, and the two rabbits are `a házinyúl` / `a mezei nyúl`). Memory and quiz modes need at least
4 words in the selected category to build distractors.

## Text-to-speech (listen mode)

`speakGerman()` uses the Web Speech API with `lang: 'de-DE'`, `rate: 0.85`, through the shared
`speakText(text, btn, lang)`. `getVoice(lang)` caches one voice per language, preferring a local
one, and the cache is cleared on `onvoiceschanged`. While an utterance
plays it adds `.speaking` to the speaker button AND to `#listenWord` when that element shows the
same text, clearing both on `onend` *and* `onerror` — without the error branch a machine with no
German voice would leave the word lit forever. Availability
varies by browser/OS — if listen mode seems broken, check the machine actually has a German voice
installed before changing code.

## Audience

The user is a Hungarian speaker building this for a child learning German. Keep the UI simple,
encouraging, and forgiving — no punishing mechanics, no dead ends, always a way back to
`goHome()`.
