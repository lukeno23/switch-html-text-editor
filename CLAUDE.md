# Switch HTML Text Editor — working notes

Context for picking this up later. `README.md` is user-facing; this file is for
whoever develops it next. `SNAGS.md` is the backlog and the record of *why* each
fix was needed. `CHANGELOG.md` is the dated log of what shipped in which commit —
add an entry with every push.

Live: https://lukeno23.github.io/switch-html-text-editor/
Repo: https://github.com/lukeno23/switch-html-text-editor (public)

## What it is

A single static page that opens a self-contained Switch HTML document, renders it
in an iframe exactly as it will print, lets the user edit the text in that live
preview, and saves back to the same file on disk — changing only the bytes of the
text they touched.

Two files do the work: `src/patch-engine.js` (pure, tested, no DOM) and
`index.html` (UI + browser wiring). No build step, no dependencies, no backend.

## The invariants

Break any of these and the tool silently corrupts client documents. They are the
whole point of the design.

1. **Never serialize a DOM back to the file.** The engine records `[start,end)`
   byte offsets of every text run in the raw source and splices edits into the
   original string. A DOM round-trip would reflow indentation, reorder
   attributes, drop comments and endanger the 7 embedded base64 WOFF2 blobs and
   the `FONTS-START`/`FONTS-END` markers that `make-selfcontained.py` needs.

2. **Untouched runs are never rewritten.** `applyEdits` drops an edit when the
   DECODED text is unchanged *or* when the encoded bytes match the raw bytes, and
   both checks are load-bearing. `decodeEntities` knows far more entities than
   `encodeText` re-emits — `&middot;` decodes to `·` and encodes back to a literal
   `·` — so an encoded-only comparison concludes the run changed and rewrites
   bytes nobody touched. That shipped briefly and a real document caught it: 30
   footer runs would have been rewritten by a no-op save. Don't "normalise" text
   on the way through, and don't remove either check. The same goes for the
   review block: `save()` only calls `writeReview()` when `reviewDirty()`, because
   Claude writes the block on one line with `json.dumps` and rewriting it in the
   editor's layout on every save is a change nobody asked for.

3. **Only render-verified nodes become editable.** `wireElement()` compares the
   rendered text node against the scanned source run and refuses the element if
   they differ. Anything the scanner mis-modelled ends up read-only, never
   mis-written. If you loosen this check you remove the safety net.

4. **Script-generated text must stay read-only.** The deck's `1 / 13` counter and
   page numbers are written at runtime and have no fixed counterpart in the
   source. Invariant 3 catches them automatically — that's why the load message
   reporting "N left read-only" is normal, not a bug.

5. **Instrumentation must never reach disk.** `instrument()` adds `data-hep`
   attributes to a *copy* used only for rendering; `installHighlightStyle()` and
   `restoreBrandFonts()` inject `<style>` elements into that copy's `<head>`; and
   `restoreLogos()` rewrites `img src` on it. Saving always builds from the
   pristine `scan.source`. Assert `data-hep`, `contenteditable`, `spellcheck`,
   `hep-highlight-style`, `hep-font-substitutes` and `data-hep-logo-substitute`
   are absent from any saved output. Comment, edit, find and flash highlights are
   all CSS Custom Highlights — no DOM at all — and their styles, plus the dashed
   focus outline on the block being edited, live in `hep-highlight-style`.

6. **Exactly one region outside the text runs may be written: the review block.**
   This is the single, deliberate exception to invariant 2. It is bounded — one
   marker-delimited HTML comment (`SWITCH-REVIEW-START` / `SWITCH-REVIEW-END`)
   immediately before `</body>`, written only by `writeReview()`, never inside a
   text run. It is safe because HTML comments do not render (so the PDF is
   unaffected) and `scanDocument()` skips comments (so it can never become
   editable text). Removing every comment must restore the file byte-for-byte —
   there is a test for exactly that, on a real document. On a document that has
   already been reviewed, the block is part of the original, so the equivalent
   guarantee is that rewriting its own comments reproduces it exactly; the test
   checks that too, and once failed for assuming the first case. Do not widen this
   exception; if something else needs persisting, it goes in this block.

7. **Deleting a block is the second bounded exception.** `applyEdits` accepts
   element ids to remove outright, markup and all. It is bounded three ways: the
   element must have an explicitly recorded closing tag (see below), the range is
   exactly `[openTagStart, closeTagEnd)` plus the newline and indent before it,
   and nothing else in the file is touched. There is a test asserting the output
   equals the source with precisely that span cut out.

## How source and preview are correlated

The hard problem is knowing which rendered text node maps to which source bytes,
given the browser's HTML parser does error recovery the scanner doesn't model.

1. `scanDocument()` walks the raw source, building elements with their direct
   child text runs and offsets. It is a scanner, not a spec parser — it skips
   `script`/`style` interiors, comments, doctype, `head` and `svg`.
2. `instrument()` adds `data-hep="<elementId>"` to the open tag of each element
   holding editable text. **Attributes only** — no structural change, so layout
   and selectors are unaffected. Verified: the Switch templates use no attribute
   selectors, and `:first-child`/`:last-child` are unaffected by attributes.
3. The iframe renders the instrumented copy. For each `[data-hep]` element, its
   non-whitespace direct child text nodes are matched to that element's editable
   runs **by ordinal, then confirmed by text equality**. Scoping ordinals inside
   a single element keeps table foster-parenting and whitespace quirks harmless.

Why not wrap each text node in a span: it would make the span the first element
child, breaking `:first-child` rules. Attributes are the only safe instrument.

**Entity coverage decides editability, not just display.** Step 3 compares the
scanned source text against the rendered DOM text, so an entity the scanner can't
decode (`&eacute;` in the source, `é` on screen) fails the comparison and makes
its whole element read-only. `ENTITY_CODE_POINTS` therefore carries the full HTML4
Latin-1 set plus common punctuation — 166 names. Expanding it is safe and makes
more text editable; `encodeText` stays deliberately minimal, re-emitting only the
parsing-critical characters and the invisible ones (NBSP, soft hyphen, en/em/thin
space) that would otherwise be impossible to spot in a diff. Editing a run does
rewrite its entity spelling; leaving it alone does not, which is invariant 2.

## Review comments

Comments let the user flag text for Claude instead of fixing it themselves, which
covers everything editing can't: restructuring, tone, claims to check.

- **Quotes are matched per BLOCK, not per text node** (since 26 Nov).
  `blockOf()` groups text nodes by their nearest block (`p`, `li`, `td`, a heading,
  a `div`…; SVG labels by their `<text>`), `blockTextOf()` builds each block's
  collapsed text with a map back to (node, offset), and `findRange()` searches those,
  so a quote can cross `<strong>` and still become an exact Range. Matching per node
  meant a triple-clicked paragraph that opened in bold — house style — could never
  be commented on. `quotable()` clamps a triple-click (which reaches into the next
  block) to the block holding selected text, and refuses only a genuine multi-block
  selection. Old comments still resolve: their node-local context is a suffix of
  the block-level context.
- **`findRange()` walks every text node under `<body>`.** It must not filter by
  structure: requiring a `.page`/`.slide` ancestor meant comments on flowing
  documents were written to the file and came back permanently stale. Scoring on
  quote, context and element id is what makes anchoring accurate.
- **Matching is whitespace-insensitive, and has to be.** A quote comes from
  `Selection.toString()`, which reports text as *rendered* — whitespace collapsed
  — while the node holds whatever the source file wrapped and indented.
  `collapseWhitespace()` builds each node's collapsed text plus a map back to raw
  offsets, so a match still yields an exact Range. Comparing literally only ever
  worked by accident, and it also breaks the moment Claude rewraps a paragraph.
- **Anchored by content, not offsets.** Each comment stores its quoted text, ~24
  characters of context either side, and the `data-hep` element id as a
  tiebreaker. `findRange()` scores candidates on those three and takes the best.
  Byte offsets would break the moment anything above them changed; content
  anchors survive edits elsewhere and survive Claude rewriting the document.
- **Stale anchors are flagged, never dropped.** If the quote no longer matches,
  the comment stays in the file, is marked in the panel, and isn't highlighted.
- **Highlighting uses the CSS Custom Highlight API.** It paints arbitrary ranges
  with zero DOM change, which is the only technique compatible with invariant 3's
  attributes-only rule — wrapping the range in a `<span>` would make it the first
  element child and break `:first-child`.
- **Comments can attach to read-only text**, including the script-generated slide
  counter, since commenting needs no mapped run.
- **An unquotable selection gets an explanation, not silence.** `unquotableReason()`
  distinguishes crossing an inline boundary from spanning blocks, and `#selectHint`
  appears where the Comment button would be. The templates lead paragraphs with
  `<strong>`, so users hit this constantly — don't quietly drop the hint. Every
  path that rejects a selection must also clear `pendingSelection`, or a stale one
  could be committed against the wrong text.
- **Editing a comment** happens in its card (`startEditing()` / `commitEditing()`).
  The draft lives in `editing`, not only in the textarea, and `renderComments()`
  restores focus and caret, because the panel redraws on every keystroke in the
  document. Only open comments are editable: an answered one was answered against
  its old wording, so it is reopened first. The box stops key events reaching the
  editor's shortcuts, and ⌘S there commits the edit before saving.
- Only the fields in `PERSISTED` reach the file; `range` and `resolved` are
  working state. `dirty()` covers edits *and* comment changes, so reopening a
  file that already has comments is correctly not dirty.
- **Claude answers by writing back, not deleting.** `status` (`addressed` /
  `declined`) and `response` are persisted, so a reopened document shows a resolved
  thread with what Claude did rather than a silent absence. Open threads sort first
  and keep the purple highlight; answered ones get a calmer green
  (`::highlight(hep-review-done)`). "Copy brief for Claude" carries only open ones —
  an answered thread is not work to redo. SKILL.md step 6 is the other half of this
  contract; the two must stay in step.

## Deleting blocks

The scanner records `closeTagStart`/`closeTagEnd` when the tag stack unwinds, and
**only for the element the closing tag actually closes**. Anything popped above it
was closed implicitly — which this scanner does not model — so it gets `null` and
`elementRange()` refuses it. That is why an unclosed `<li>` cannot be deleted: the
end is a guess, and guessing here corrupts files.

Containers carry no `data-hep`, because only elements with editable text are
instrumented. `sourceIdFor()` therefore climbs the DOM and the scanned tree in
lockstep from a known-mapped descendant, **checking tag names agree at every
step**. Divergence means the parser did something the scanner didn't model, so the
element is simply not offered. Same principle as invariant 3: derive, then verify.

Other rules worth keeping:

- `<td>`/`<th>` are deliberately not deletable — removing one cell breaks its
  row's column count. `<tr>` is the unit instead.
- `.page`, `.slide`, `.page-body`, `.wrap`, `main` and `body` are protected, as is
  anything containing a `.page`/`.slide`. Deleting a page changes pagination,
  which is a rebuild, not a text edit.
- Deletions are **pending until save**: the element is hidden in the render copy
  (`display:none` on a copy that never reaches disk) rather than removed. Undo is
  therefore free — the nodes and their run mapping are still intact — and the
  integrity net never sees a mutated DOM.
- A deletion supersedes pending edits and comments inside it. Both are dropped at
  queue time so the counts stay honest, and `applyEdits` skips any that remain
  rather than throwing on the overlap.
- Nested deletions collapse to the outer range; partially overlapping ones throw.
- **On fixed-page templates nothing reflows into the gap.** Each `.page` is a
  rigid card, so a deletion leaves white space and nothing moves up from the next
  page. The panel says so, because otherwise it reads as a bug. Flowing documents
  reflow normally, which is where the feature earns most of its value.

## Editing safety

**`reconcile(host)` is the single place edits are recorded** (since 26 Nov). On
every input it reads every run under the edited element back from scratch, because
the browser does not always edit a text node in place: select all of one and type,
and Chrome replaces it; delete all of one, and Chrome removes it — and the
`<strong>` holding it — outright. Before this, the first was refused as a structural
change and the second went unrecorded (blank on screen, still in the file). Rules:

- A **new** text node is adopted into a run whose node has gone only if it sits in
  that run's own element, or in a freshly recreated element of the same tag (`b`
  counts for `strong`, `i` for `em`; Chrome may wrap it in `<font>`/`<span style>`,
  which is render-only). Anything else new — or runs out of source order
  (`runsInOrder()`) — restores the element. `knownNodes` (every node present at
  wire time) is how "new" is decided; `restore()` adds what it puts back.
- A run whose node is gone is recorded as `''`. The file then holds
  `<strong></strong>`, which renders as nothing — matching the screen.
- NBSPs the browser inserts to keep a space visible become ordinary spaces again
  unless the run already contained NBSPs. Without that, deleting a bold lead-in
  rewrote the next run's leading space as `&nbsp;`.
- `subtreeRuns` (element id → every run beneath it) exists because the input event
  names the outermost editing host, and the runs of a removed `<strong>` can't be
  found from the DOM any more.

`clampToSoleRun()` lets the guard accept a selection that only *looks* wider than
one run (a triple-click), re-issuing the edit via `execCommand` on the clamped range
so the undo stack survives. `refillable()` lets typing into an emptied element
through, for `reconcile()` to adopt. Typing over bold *and* plain text together is
still refused — there is no right answer for which run gets the text.

`contenteditable="true"` sits on the *parent element* (no DOM change), with two
layers under it:

- `guardInput` (beforeinput, capture) allows only a whitelist of input types and
  rejects any target range that crosses a text-node boundary or lands on an
  unmapped node.
- `onInput` re-checks that the element's text nodes are still the mapped ones. If
  not, `restore()` puts back the snapshot **and re-wires the element plus every
  `[data-hep]` descendant** — re-wiring only direct children silently leaves
  nested `<strong>` read-only. That bug happened once; don't reintroduce it.

**It must not go back to `plaintext-only`.** Chrome gives that mode a UA
`white-space: pre-wrap` no author rule can override, so the source file's own line
wrapping renders as real line breaks the moment an element becomes editable — a
third of the editable elements in every test document rendered differently from
the printed page, and overflow was measured against that inflated text. `true`
renders faithfully and gives up nothing: every extra input type it permits
(`insertParagraph`, `insertLineBreak`, `formatBold`, `insertFromDrop`,
`insertHTML`, the list commands) is absent from `SAFE_INPUT` and refused. Verify
that by dispatching each type at a wired element and asserting `defaultPrevented`.

`pastePlainText` keeps paste plain, and **repeats the guard's range check itself**
because `execCommand` does not raise `beforeinput` — anything routed through
`execCommand` is invisible to `guardInput`, so it cannot be assumed. That also
means scripted `execCommand('bold')` from the console *will* corrupt an element
where a real ⌘B is blocked; don't mistake that for a user-reachable path when
testing.

Document keybindings are contained by stopping `keydown`/`keypress`/`keyup`
propagation while the caret is in editable text, without `preventDefault` so the
character still inserts. The presentation template binds Space, ArrowRight and
PageDown on `window`; without this, typing a space advances the slide.

## The round trip with Claude

The point of the tool is: comment → Claude edits the file → come back. So the file
is watched (`checkDisk()`, every 2s while visible and on focus) and `save()` checks
it too (`changedOnDisk()`, comparing size, mtime and finally the text against
`baseline`). Before this, saving from a tab left open silently overwrote Claude's
work.

- Nothing unsaved → `reloadFromDisk(false)` quietly, keeping the view.
- Unsaved work → a banner; on request `reloadFromDisk(true)` carries it across.
  Edits are re-applied by the text they replaced (`was`), at the same ordinal among
  identical runs, through the normal `reconcile()` path; edits whose text Claude
  changed go to `lostEdits` and are listed under Changes, never guessed. New
  (unsaved) comments are appended; reworded notes and removals of comments that
  were already in the file are re-applied by id (since 9 Dec — before that they
  were silently lost); pending deletions are reported, not re-applied.
- No reload happens while the composer or a comment edit box is open
  (`editing`), so nothing half-typed is thrown away.
- `save()` never writes over a changed file. It shows the same banner instead.
- "Copy brief for Claude" saves first, because the brief says the comments are in
  the file.

Every reload of the preview — save, discard, a new version — goes through
`captureView()`/`restoreView()`, which keeps scroll, zoom, scroll-mode and the
current slide. `goToSlide()` drives the deck's own `#next`/`#prev` buttons (falling
back to its arrow keys) so the template's own index and counter stay in step;
setting `.active` from outside would desync them. Show me, Find and the Checks tab
all use it via `reveal()`.

## The review panel and find

The panel docks on the right and the stage shrinks (`body.panel-open #stage`), so
it never covers the document — the old bottom dock hid the deck's slide arrows.
Under 1000px it floats over instead. `renderAll()` redraws the three tabs, the
pills and the save state; call it rather than the individual renderers.
`html, body` use `overflow: clip`, not `hidden`: `scrollIntoView` on a card
scrolled a `hidden` body sideways and shifted the whole editor.

Find searches every text node but replaces only mapped, editable ones (read-only
matches are counted). A replacement writes the text node and calls `reconcile()`,
exactly like typing, so it is listed under Changes and undone there or via the
toast. With Match case off, `matchCase()` follows the found text's capitalisation.

## Lending the document our fonts

`restoreBrandFonts()` substitutes the editor's bundled brand faces for any
`@font-face` that failed, which is what makes a non-self-contained document look
right. Two invariants inside it:

- **Only failed faces are replaced.** A self-contained document has working
  embedded fonts and overriding them would change what the preview shows. Faces
  load lazily, so each one is explicitly `load()`ed to find out whether it works —
  reading `.status` alone reports `unloaded` for anything not yet used.
- **The substitute `<style>` is render-copy only**, like the highlight style. Assert
  `hep-font-substitutes` is absent from saved output (invariant 5).

It runs at the top of `wire()`, before anything measures layout, because overflow
and headroom are measured against the rendered type. `wire()` is therefore async
and the frame `load` handler catches its rejection.

`restoreLogos()` does the same for images, and only for images: every broken image
across the ten test documents is a Switch logo referenced by relative path, and the
editor carries the real logotype. The colour is read from the background actually
behind the image — mint on a dark panel, green-unknown on a light one — rather than
guessed from the filename. Anything not recognisably a logo (a cover graphic, a
photograph) is left broken on purpose: inventing a replacement would be a lie about
the document.

Anything unfixable — a stray image, a non-brand typeface — goes in the `#fidelity`
pill rather than being silently ignored. All seven Switch faces are bundled in
`assets/fonts/` (~207KB); four are used by the editor's own chrome, the other three
exist purely to lend to documents.

## Telling a page card from a `div.page`

`.page` and `.slide` are ordinary class names. `looksLikeCards()` requires a
`.page-body`/`.slide-body`, or several cards that clip overflow, before treating a
document as paged — one real document uses `.page` for a content-height wrapper
and got a meaningless "0mm spare" plus a pointless zoom control. Everything that
labels a location (`onSelectionChange`, `queueDeletion`, the fit pill) goes through
`cards()` so the whole UI agrees about whether the document has pages at all.

## Overflow checking

Both templates use fixed-size cards that never reflow, so longer text is clipped
in the PDF rather than flowing on. The editor mirrors each template's own
measurement so it agrees with `generate-pdf.py`:

- Pages: `scrollHeight - clientHeight` on `.page-body`.
- Slides: both axes on `.slide`, with `.bleed` elements excluded.

**A card with no content box has no such contract**, and watching only the card
edge notices a spill late — one real document's text column stops 16mm short of
the paper, so text collided with the page number while the editor still said the
page fit. Those cards therefore also get `textBoxSpill()`, which checks the boxes
holding their text — but **only those positioned against both top and bottom**. A
block with auto height grows with its text and can never clip it, and asking it
anyway reports a few pixels of spill on every heading with tight line-height,
because the letters paint outside the box. That briefly flagged every cover in the
test set as overflowing. Cards that do carry `.page-body` are untouched by this,
so the editor and `generate-pdf.py` still agree exactly where it matters.

Note `scrollHeight` can never report *spare* room — with `overflow:hidden` it is
clamped to the box. Headroom therefore comes from real geometry (children's
bounding rects) and is reported in millimetres by `headroomMM()`, which reports
nothing rather than a misleading figure in three cases:

- No `.slide-body`: cover, statement and divider slides fill their canvas by
  design, so measuring them returns 0mm and masks the genuinely tight slide.
- **Out-of-flow children only.** A running head and a page number pinned to the
  card edges are chrome, not content. One document reported a constant "9mm spare"
  on all fifteen pages — the gap between its page number and the paper edge.
- **Content flush with the box edge.** A cover's flex spacer, a full-bleed panel or
  a full-height wrapper ends flush however little text it holds, so the card claims
  0mm and is named the tightest in the document. The threshold is 0.5mm. The
  margin is thinner than it first looked: the 20 Aug documents never went below
  17mm, but a real table page on 24 Aug left **2mm**. That is still four times the
  threshold, but it means a page genuinely filled to within half a millimetre would
  be reported with no figure rather than as tight — the pill names the next page
  instead. Overflow still fires the instant it spills, which is what protects the
  PDF. If this ever misleads someone, detect stretching directly rather than by
  flushness.

Overflow is still checked on every card in all three cases. A warning that is
always on is a warning nobody reads, which is the whole point of withholding these.

Overflow is reported in the Checks tab. Its header has no `.bar` on purpose any
more — the old section's missing `.bar` crashed `setTally()` on every overflowing
document from 20 Aug to 26 Nov. Layout errors are caught inside `wire()` so they can
never again stop a document being edited.

Hidden slides report zero size, so the sweep needs `scroll-mode` on the body.
`withAllVisible()` saves and restores the selection range and scroll position
around that relayout, and everything inside is synchronous so no intermediate
paint occurs — which is what makes a full sweep safe on every keystroke. Don't
reintroduce a visible-slide-only fast path; it silently missed overflows.

Zoom uses the CSS `zoom` property, never a `transform`: `transform` scales
painting but not hit-testing, so the caret would land away from where it is
drawn. Because `scrollHeight`, `clientHeight` and the millimetre probe all scale
together, overflow readings are identical at any zoom. `measureMM()` is re-run at
the top of `refreshLayout()` for that reason. Zoom is hidden for decks, whose
template already scales itself.

## Recent documents

A `FileSystemFileHandle` survives in IndexedDB, so a document can be reopened
without the picker. The handle is **not** permission: on a new session the browser
requires a fresh grant, which is why `reopenRecent()` runs from a click — asking
needs a user gesture. A handle whose file has moved throws on `getFile()`, so that
entry is dropped from the list rather than left to fail again.

## Testing

```bash
npm test
```

40 tests. Four of them round-trip a real production document and skip unless you
point them at one — client documents are never committed. Include at least one
document that has already been through the editor, with a review block in it;
that is the shape the first-generation fixtures never had:

```bash
HEP_FIXTURE="/path/to/a/document.html" npm test
```

The strongest check, worth re-running after engine changes: scan the original and
the saved file, assert the concatenated **markup** (everything outside text runs)
is byte-identical, assert only the intended runs differ, and assert reversing
those edits reproduces the original exactly.

Run it against **several documents from different design systems**, not just one.
Every serious bug so far was found by the first document outside the pair the
engine was built against: the `&middot;` no-op rewrite, accented characters
locking elements, and commenting being impossible without page cards. Assertions
must not assume Switch structure either — assert on what the document actually
carries (`if (src.includes(marker))`), or the suite fails on its own assumptions.

For UI work, serve the folder (`.claude/launch.json` defines the `editor` config
on port 8765) — ES modules won't load from `file://`. `window.__hep` exposes
`load()`, `state()`, `type()`, `comment()`, `comments()`, `deleteAt()`,
`deletions()`, `restoreAll()`, `setZoom()`, `build()`, `save()`, `find()`,
`replaceAll()`, `checkDisk()`, `goToSlide()`, `openPanel()` and `editComment()`.

**Testing save in place without a file picker:** the in-app browser has no
`showOpenFilePicker`, but `navigator.storage.getDirectory()` (OPFS) hands out real
`FileSystemFileHandle`s. Write the document there, pass `(await h.getFile(), h)` to
`__hep.load()`, and `save()` exercises the real write path; writing to the same
handle from the console simulates Claude editing the file. OPFS then holds client
documents — empty it afterwards.

Three traps when testing from the console. `load()` starts with a `confirm()` when
there are unsaved changes, and an automated context auto-dismisses it so `load()`
returns early and you silently keep the previous document's state — reload the
page between loads, and check `state().fileName` before trusting a result. The
browser also caches `index.html` hard, so after an edit a plain reload can serve
the old code and make a working fix look broken; load `index.html?v=N` with a new
`N` each time, and confirm the new code is live by searching the page source for a
name you just added. And `__hep.comment()` skips hidden elements, because a hidden
slide can't be selected by a real user either. `state().unverifiedElements` should be 0 for
documents and 1 for decks (the slide counter).

## Branding

The chrome follows the Switch design system in `../Switch PDF Generator/switch-design-system.md`.
Canonical palette, DM Sans + Source Serif 4 as local WOFF2 in `assets/fonts/`
(converted from the kit's TTFs with `fontTools`, same as `make-selfcontained.py`),
the real logotype as inline SVG recoloured via `currentColor`, plus the 2×2
geometric motif, 3px bean-green left-border callouts and `→` arrow bullets.

`--alert: #c0392b` is lifted from the templates' own overflow badge so warnings
match. It and `--caution` are the only non-palette values. `possible-purple`
carries counts and review annotation, keeping it clear of the main accents.

## When the PDF is wrong but the HTML isn't

Not the editor's fault, but it arrives as an editor complaint, so it belongs here.
In August a delivered PDF had "offers" set as "of fers", "the" as "t he", about a
hundred times, while the HTML was perfect. Chromium had snapped every glyph to a
whole device pixel — font hinting in the Linux sandbox where the skills generate
PDFs; it never happens on macOS, so it cannot be reproduced from a Mac.

Both skills' `generate-pdf.py` now launch Chromium with `--font-render-hinting=none`
and check their own output afterwards (skill v1.4). To diagnose by hand: decompress
the PDF's content streams and read the `Td` offsets between glyphs — whole numbers
plus one constant means snapped, varied fractions mean correct. Printing from the
editor would avoid the sandbox entirely, which is part of why that spike is now
near the top of `SNAGS.md`.

The same investigation found a trap worth knowing: a PDF made in a background
browser tab, or measured from one, reports a zero-size viewport, so a self-scaling
deck renders blank and every layout figure is meaningless. Front the tab first.

## Deploying

Push to `main`; GitHub Pages serves the root. `.nojekyll` stops Jekyll touching
the JS. Pages takes a minute or two — poll until the build's `commit` matches
`HEAD`, since `builds/latest` returns the previous build until the new one starts.

## Picking this up again

Read `SNAGS.md` first: it holds the agreed upgrade shortlist under "Proposed
upgrades", the open limitations, and — most usefully — *why* each fixed bug happened.

**State as of 9 Dec 2026.** Deployed as `273ff00` (comment editing), on top of `0411e91` (26 Nov). A full re-test found seven bugs (all fixed) and
brought the review panel, the watched-file round trip and find and replace — see
CHANGELOG and SNAGS. Before that, the last behaviour change was `d7e540e` (24 Aug). The second
design system has been tested twice — four documents on 20 Aug, which found five
bugs, and two more on 24 Aug, including one that had already been reviewed, which
found a test that assumed otherwise. Everything is written up in `SNAGS.md` and
`CHANGELOG.md`. The largest find — the preview rendering the source file's own line
wrapping — had been in every document since the beginning and only showed because
that family writes its paragraphs across several lines. A document family nobody
has opened here is still the most valuable test available.

Three things worth remembering:

- **Verify user input as a user, not with `execCommand`.** Scripted `execCommand`
  raises no `beforeinput`, so it walks straight past `guardInput` and can corrupt an
  element that a real keystroke could never touch. Type with real keys, or dispatch
  a cancelable `beforeinput` and assert `defaultPrevented`. Note also that a browser
  automation harness may deliver character input to the preview iframe but not
  BackSpace or shortcut chords (in Nov it delivered BackSpace and ⌘F but not ⌘Z, and
  sent ⌘\\ with an empty key name) — check a keystroke lands before concluding anything
  from it, and remember a background tab has a zero-size viewport, which makes a
  self-scaling deck render blank and every layout figure meaningless.
- **The editor and the document skills are one contract.** `switch-documents` is at
  v1.4 as of 24 Aug 2026 (org settings updated; the Drive copies of the kit and
  Team Guide still need refreshing). A second document skill, for another brand,
  deliberately shares the editor's conventions — `.page-body`/`.slide-body`,
  `.bleed`, `.has-overflow` and the `window.__switchLayoutReport` name — so that one
  editor serves both. If you change how the review block is written or read, SKILL.md
  step 6 changes with it in **both** skills, and only a release gets that to users:
  a five-file version bump (the Team Guide carries the version twice) plus an org
  upload per skill. Bundle it with a real change rather than shipping alone.
- **Test breadth is what finds bugs here.** Every serious defect so far came from the
  first document in an unfamiliar style, never from more tests on familiar ones. Ask
  for a new file before calling a feature done — a new document family has found a
  bug every single time.

## House rules

- **This repo is public.** No client or brand names in files, commit messages,
  test fixture paths, or test data strings — that last one has caught me twice.
  `grep -rniE "<clientnames>" $(git ls-files)` before every commit. `.gitignore` blocks `*.html` except `index.html`, plus PDFs
  and Office files.
- The tool's URL is referenced from `switch-documents` SKILL.md step 5, the packaged
  `.skill` bundle, the Team Guide and the announcement email — **and from four files
  of the second document skill**: its SKILL.md, its `generate-pdf.py`, and both of
  its templates. **Changing the deployed URL breaks both skills**; it derives from
  the GitHub username and repo name, so don't rename the repo.
- **Never name the second brand, its typefaces or its clients here.** Its specifics,
  paths and document locations live in this project's private memory. The typeface
  names nearly leaked into `SNAGS.md` once and were caught by the pre-commit grep —
  add them to the grep, not just the brand name.
