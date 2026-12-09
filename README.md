# HTML Text Editor

Edit the words in a finished HTML document, in its own live preview, and save
back to the same file — without changing a single byte of formatting.

Built for the Switch document templates — A4 white papers and 16:9
presentations — but it works on any self-contained HTML file. It has been tested
against documents from several design systems, including a second document skill
with its own typefaces, palette and page conventions, and flowing layouts with no
pages at all.

**What you see is what prints.** The preview renders the file exactly as its PDF
will — including paragraphs that are wrapped across several lines in the HTML
source, which earlier versions showed with spurious line breaks.

## The guarantee

Most WYSIWYG HTML editors render your file into a DOM, let you edit, then write
the DOM back out. That round-trip rewrites the whole file: attribute order
changes, quotes normalise, indentation reflows, comments disappear.

This one never serializes a DOM. It records the exact byte offsets of every text
run in the source and splices your edits into the original string. Anything you
didn't type is not rewritten — it is not even touched.

Verified against a real 339KB A4 white paper (7 embedded WOFF2 fonts, inline SVG
logo, 22 fixed pages):

| Check | Result |
|---|---|
| Full no-op round-trip vs original | md5-identical |
| Text runs found | 880 (371 editable, 508 whitespace, 1 `<title>`) |
| After editing 2 paragraphs — runs changed | exactly 2 |
| After editing 2 paragraphs — markup bytes changed | 0 of 311,930 |
| Reversing those edits | reproduces the original file exactly |
| Embedded font blobs / `FONTS-START` markers | intact |
| Editor's own instrumentation in saved file | none |

The same holds for presentations. Editing the cover heading of a 13-slide client
deck changed 1 run and left all 307,763 markup bytes identical.

## Editing

Click any text and type. Select a word, a sentence or a whole paragraph (a
triple-click) and type over it to replace it; select it and press Delete to empty
it. Undo works as normal, and every change is listed in the **Review panel** under
**Changes** — with what it was, what it is now, and an Undo for each one — and
underlined in green on the page until you save (switch that off in the panel).

**Find and replace** (⌘F) changes a product name, a date or a client's name
everywhere at once. It searches every piece of text, shows how many matches there
are, steps through them slide by slide, and replaces only text it can write back
safely — matches in read-only text are counted and left alone. With **Match case**
off, a replacement follows the capitalisation of what it replaces ("stockist" →
"retailer" turns "Stockist" into "Retailer"). **Replace all** can be undone in one
click.

## The Review panel

The panel docks on the right and the document makes room for it, so it never
covers the page or a deck's own slide arrows. It has three tabs:

- **Comments** — your notes for Claude, and Claude's replies.
- **Changes** — every unsaved edit and pending deletion, each with Show and Undo.
- **Checks** — whether every page or slide still fits, with a Show button that
  goes straight to the problem, plus anything the preview couldn't load.

The pills in the toolbar open the matching tab. ⌘\ shows and hides the panel.

## Flagging text for Claude

Editing only solves wording. For anything needing judgement — a claim to check, a
paragraph to restructure, a tone problem — select the text and click **Comment**
(or press ⌘K). A selection can run across bold and plain text, as long as it stays
within one paragraph. Click highlighted text in the document to jump to its comment.

To change a comment, click **Edit** on its card (or double-click the note): it
becomes a text box right there — ⌘↵ or **Save** keeps it, Esc or **Cancel** leaves
it, and Undo puts the old wording back. **Remove** deletes a comment, also with
Undo. A comment Claude has already answered is reopened first, because its answer
was to the old wording.

Comments are stored in the file itself, in one marker-delimited HTML comment
before `</body>`:

```html
<!-- SWITCH-REVIEW-START
[{"id":1,"kind":"page","page":3,"quote":"…","note":"expand this"}]
SWITCH-REVIEW-END -->
```

HTML comments don't render, so the PDF is unaffected and the file stays valid for
`make-selfcontained.py` and `generate-pdf.py`. Removing every comment restores the
file byte-for-byte.

So one file carries both your wording fixes and your notes. **Copy brief for
Claude** saves the file first, then puts a plain-text request on the clipboard to
paste to Claude.

**Leave the tab open while Claude works.** The editor watches the file. When Claude
changes it, the page updates by itself, keeping your place. If you have unsaved
changes at that moment, it asks first, then loads Claude's version and carries your
edits and new comments across — and lists any edit it couldn't place because Claude
reworded that same text. It never saves over a newer file: if the file changed
since you opened it, Save stops and offers the new version instead.

**Claude answers in the file.** Rather than deleting a comment it has dealt with,
it marks the thread `addressed` (or `declined`) with a note saying what it did — so
reopening the document shows *"Claude changed this: rewrote the paragraph and added
the FDA reference"* instead of a silent absence. Answered threads sort below open
ones, take a calmer highlight, and can be reopened with one click. **Clear these**
tidies them once you've read them, and can be undone.

Commented ranges are highlighted in the preview using the CSS Custom Highlight
API, which paints arbitrary ranges without touching the DOM — the only technique
that doesn't break the attributes-only instrumentation rule.

You can comment on text the editor can't *edit*, including script-generated page
numbers and slide counters. Comments are anchored by their quoted text plus
surrounding context and the element they sit in, so they survive edits elsewhere.
If the quoted text itself changes, the comment is kept and flagged rather than
silently dropped.

## Deleting a paragraph or a section

Select any text and the actions offer **Delete paragraph** and, where it holds
more than that one block, **Delete section** — labelled with what it contains, so
it is never a blind delete. Deletions are pending until you save: the block is
hidden, listed under **Changes**, and **Restore** puts it back.

The engine removes exactly the element's own bytes and the line break before it,
nothing else. Anything without an explicit closing tag is refused rather than
guessed at, table cells can't be deleted individually (the row is the unit), and
pages and slides are protected because deleting one changes pagination.

**On fixed-page templates nothing moves up to fill the gap** — each page is a
rigid card that never reflows, so the space stays empty and the panel says so.
Flowing documents reflow normally.

## When a document isn't self-contained

A document that references its fonts by relative path — `url('../../Design
System/fonts/DM-Sans_normal_400.ttf')` — can't resolve them in the preview, which
is built from the file's own bytes and has no folder to look in. It used to render
in a fallback typeface with no explanation.

The editor now **lends the document its own copies of the seven Switch brand
faces, and the real logotype** for a Switch logo image that can't be found — with
the colour taken from the background behind it, mint on dark, green on light. Two
rules keep that safe:

- only faces that actually *failed* are substituted, so a self-contained document's
  embedded fonts are never overridden;
- the substitute `<style>` goes into the render copy, never the file.

Anything still missing — a cover graphic, a photograph, a non-brand typeface — is
named in an amber pill in the toolbar and listed under **Checks**. Images that aren't
recognisably a logo are left alone on purpose; inventing a replacement would
misrepresent the document.
Editing and saving are unaffected either way; only the appearance is. Running
`make-selfcontained.py` on the document fixes it permanently.

## Overflow warnings

Fixed-page templates use fixed-size cards and **never auto-flow content** — so
making a paragraph longer doesn't push text to the next page, it clips it,
silently, in the generated PDF.

The editor re-runs the same measurement each template's own script uses, after
every keystroke, and reuses the template's `.has-overflow` class so the red
warning banner the design system already draws appears live. Pages laid out
without a `.page-body` content box get an extra check on their fixed-height text
columns, so text is flagged when it overruns its column — not only once it reaches
the paper edge. A full sweep of every card, hidden slides included, runs before
saving and asks for confirmation if anything overflows.

It also reports how much spare room the tightest page or slide has, in
millimetres — but only where that figure means something. Covers and full-bleed
panels are left out because they fill the page by design and would always read
"0mm", hiding the page that is genuinely tight; so are pages built entirely from
absolutely positioned boxes, where the measurement would find the page number
rather than the text.

After saving, regenerate the PDF as usual with `generate-pdf.py`. From skill v1.4 it
also checks the PDF's letter spacing and warns if it has come out uneven — a fault
of the PDF step on some machines, never of the HTML.

## Saving

⌘S saves into the same file and leaves you exactly where you were — the same
scroll position, the same slide. The toolbar shows a dot and the tab title a •
while anything is unsaved.

## Recent documents

Documents you've opened are listed on the home screen and reopen in a click. The
browser asks permission again each session — a stored handle isn't standing
consent — and an entry whose file has moved is dropped from the list rather than
left to fail.

## Zoom and the document title

A4 pages are wider than most laptop windows, so a page that doesn't fit is scaled
to the window automatically (and again when the panel opens or closes) until you
zoom by hand. The toolbar has a zoom control with a **Fit** button. It uses the CSS `zoom` property, not a `transform`, so the
caret stays where it is drawn and overflow measurement is unaffected. Zoom is
hidden for presentations, which already scale themselves to the viewport.

`<title>` lives in `<head>` and so has nothing to click in the preview. The
**Title** button opens a field for it.

## Branding

The interface follows the Switch design system (Kit v1.1):

- **Canonical "Shades of Sage" palette** — `green-unknown` chrome, `bean-green`
  for the primary action and accents, `misty-mint` on dark, `possible-purple`
  reserved for counts and review annotation, keeping it off the main accents.
- **Brand fonts, local WOFF2** — DM Sans 400/500/700 throughout, Source Serif 4
  sparingly for the cover-meta line. Converted from the kit's own TTFs with
  `fontTools`, same as `make-selfcontained.py` does. No Google Fonts.
- **The real logotype**, inlined as SVG (viewBox 1080×340, all seven elements)
  and recoloured with `currentColor` — `misty-mint` on the dark toolbar. Never a
  text approximation.
- **Brand devices reused rather than reinvented** — the 2×2 geometric motif on
  the empty state, 3px `bean-green` left-border callouts, `→` arrow bullets in
  `bean-green`, and light/dark alternation between the empty state and the chrome.
- **Alert colours** are the only non-palette values. `#c0392b` is taken directly
  from the templates' own overflow badge, so a warning here matches the warning
  drawn on the page itself; `#c9821f` is its lower-severity partner.

## Browser support

**Chrome or Edge** for saving in place — they support the File System Access
API, which is what lets a web page write back to a file you chose.

Safari and Firefox cannot write to local files. The editor still opens and edits
documents there, but Save downloads an edited copy instead.

## Deploying to GitHub Pages

The editor is entirely client-side. Documents are opened by the browser and
never uploaded anywhere, so a public repo is fine — it contains the editor, not
your content.

1. Create a new repository on github.com.
2. Upload `index.html` and the `src/` folder (drag them into the repo page, or
   `git push`).
3. Repo → **Settings** → **Pages** → set Source to `main` / `/ (root)` → Save.
4. Wait a minute, then open `https://<your-username>.github.io/<repo>/`.

HTTPS comes free, which the File System Access API requires. For a Dock icon,
open the page in Chrome and use **Install page as app**.

`.gitignore` blocks `*.html` except `index.html`, plus PDFs and Office files, so
client documents cannot be committed by accident.

## Known limitations

- **Text only.** Styling, layout and structure cannot be changed — by design.
  Pressing Return, bold and italic shortcuts, dragging text in, and anything else
  that would alter the document's structure is blocked. Pasting works, but always
  arrives as plain text, with line breaks turned into spaces. Use a comment for
  anything structural.
- **Comments stay within one paragraph.** A selection spanning several paragraphs
  can't carry a comment; the editor says so and suggests what to select instead.
- **Typing over a mix of bold and plain text** is refused — change one part at a
  time. (Selecting all of one part and typing over it works.)
- **Logo and SVG text are locked**, so the Switch logotype can't be broken.
- **Script-generated text is read-only.** Slide counters and page numbers are
  written at runtime, so they have no fixed counterpart in the source. The editor
  detects this and says so on load.
- **Documents that aren't self-contained** render with substituted brand fonts and
  a warning about anything still missing. Run `make-selfcontained.py` for an exact
  preview.
- **Text inside inline SVG can be commented on but not edited** — SVG elements have
  no `contentEditable` property, so the browser won't make them an editing host.

The full running list, including what's fixed and what's deliberately out of
scope, is in [SNAGS.md](SNAGS.md).

## Development

```bash
npm test
```

40 tests covering the entity codec, the scanner (script/style interiors,
quoted-attribute edge cases, comments, SVG, whitespace), instrumentation, edit
application, overlap rejection, the review block (round-trip, replacement rather
than stacking, `-->` escaping, unparseable blocks, composition with edits), and
block deletion (exact byte range, refusal without a closing tag, nesting,
superseding edits), and four round-trip tests against a real production document.

Those four skip unless you point them at one — client documents are never
committed. Run them against several, from different design systems, and include
one that already has review comments in it:

```bash
HEP_FIXTURE="/path/to/a/document.html" npm test
```

To exercise the UI, serve the folder and open it:

```bash
python3 -m http.server 8765
```

`window.__hep` exposes `load()`, `state()`, `type()`, `comment()`, `comments()`,
`deleteAt()`, `deletions()`, `restoreAll()`, `setZoom()`, `build()`, `save()`,
`find()`, `replaceAll()`, `checkDisk()`, `goToSlide()` and `openPanel()` for driving
the editor from the console. See `CLAUDE.md` for how to test saving in place.
