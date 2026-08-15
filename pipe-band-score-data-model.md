# Pipe Band Score — Data Model Sketch

## Core design decision

Pipe band scores are **multi-instrument stacked parts that must stay bar-aligned**
(snare, tenor, bass, bagpipe all read off the same measure grid, often with
unison brackets tying them together). So the model separates:

1. **Timeline** — the shared measure/section grid, owned by the score, not by
   any one instrument.
2. **Tracks** — one per instrument, each holding events that map 1:1 onto
   timeline measure slots.
3. **Annotations** — cross-track markup (unison brackets, dynamics, tune-form
   repeats) that references timeline positions rather than living inside a
   single track.

This mirrors how a DAW separates a shared transport/grid from per-track
content, rather than how MusicXML nests everything inside a single part —
deliberately, since bar-for-bar cross-instrument alignment is a hard
requirement here, not an edge case.

---

## Top-level: Tune and Medley

A single piece is a **Tune** — this is what earlier drafts called "Score."
A **Medley** is an ordered collection of Tunes, and pipe band medleys aren't
arbitrary — they follow a fixed set of recognized collection types (MSR =
March/Strathspey/Reel, HP/Jig = Hornpipe/Jig, straight march sets, etc.), so
that's worth modeling explicitly rather than as a free-form playlist.

```
Tune
├─ meta
│   ├─ title, composer, arranger
│   ├─ tuneType: march | strathspey | reel | jig | hornpipe | air | ...
│   └─ instrumentation: [InstrumentRef]
├─ form            → ordered tune structure (see Form below)
├─ instruments      → [Instrument]
├─ tracks           → { instrumentId: Track }
└─ annotations      → [Annotation]  (unison brackets, dynamics, etc.)

Medley
├─ meta
│   ├─ title
│   └─ collectionType: MSR | hornpipeJig | marchSet | salute | custom
└─ tunes: [Tune]   ordered
```

This also simplifies the time-signature question from before: a medley's
tune-to-tune transition is now just a boundary between two `Tune` objects,
each with its own `defaultTimeSignature` — no special-casing needed at the
`Section` level for that case. `Section.timeSignatureOverride` is still
useful, just for the rarer case of a single tune changing meter internally
(some marches shift 2/4→6/8 mid-tune), which is a different situation from a
medley transition.

`collectionType` can double as a light validation hint later (e.g. warn if
an MSR-tagged medley doesn't contain exactly a march, a strathspey, and a
reel, in that order) without hard-enforcing it — pipe bands do deviate from
convention on purpose sometimes.

## Form (shared timeline)

Pipe music is built from lettered parts (A, B, C…) each repeated, often with
1st/2nd endings. This is metadata about *playback/reading order*, kept
separate from the raw measure data so repeats don't require duplicating
content.

```
Form
└─ sections: [Section]

Section
├─ id, label            e.g. "A", "B"
├─ repeatCount           e.g. 2
├─ endings: [Ending]?    1st/2nd time bars, if any
│     Ending { number, measureSlotIds: [id] }
└─ measureSlotIds: [id]  ordered refs into the global measure grid
```

## Global measure grid

```
MeasureSlot
├─ id
├─ timeSignature?  { beats, beatUnit }   // optional override, see below
└─ index            position in the overall grid (for layout/pagination)
```

All tracks index into these same `MeasureSlot` ids — that's what guarantees
alignment across instruments without re-deriving it at render time.

### Time signature: default + override, not per-bar by default

Most scores are one time signature throughout, but drum salutes and medley
tune-transitions can change bar-to-bar. Rather than requiring every
`MeasureSlot` to carry an explicit signature (tedious and error-prone for
the common case), resolve it through a fallback chain:

```
Tune.meta.defaultTimeSignature       // e.g. 4/4 for a plain march
    ↓ overridden by
Section.timeSignatureOverride?        // internal meter change within one tune
    ↓ overridden by
MeasureSlot.timeSignature?            // single irregular bar, e.g. in a salute
```

`resolveTimeSignature(measureSlot) → TimeSignature` walks slot → section →
tune default and returns the first one set. A plain march sets
`defaultTimeSignature` once and every slot inherits it silently. A salute
sets it bar-by-bar at the slot level. Medley tune-to-tune transitions don't
need this chain at all — they're handled at the `Medley.tunes` boundary
(see Tune/Medley above), each tune simply carrying its own default.

---

## Instrument & Track

```
Instrument
├─ id
├─ type: snare | tenor | bass | bagpipe | ...
└─ displayName

Track
└─ measures: { measureSlotId: Measure }

Measure
└─ events: [Event]   ordered, durations must sum to the measure's time signature
```

## Event (discriminated by instrument type)

```
Event
├─ id
├─ kind: note | rest
├─ duration           (in beat-fraction form, incl. dotted/tuplet grouping)
├─ articulation?        accent | staccato | tenuto | ...
│     (within a slashed roll run, `accent` specifically means "this stroke
│      is a literal tap, not a buzz" — see Rolls below)
├─ tiedToNext?: boolean   // standard tie; also how roll continuation is
│                          // expressed — see Rolls below
└─ payload             — instrument-specific, see below
```

### Snare/tenor/bass payload

```
DrumPayload
├─ hand: R | L | unison?       // valid set is instrument-specific, see below
├─ strokeType: tap | accent | buzz
├─ slashCount?: 1 | 2          // roll/press marking, see Rolls below
└─ embellishment?: Embellishment
```

**Correction:** earlier drafts treated `hand` as one universal enum across
snare/tenor/bass. Per your note, `unison` isn't a real use case for
snare — snare sticking is prescriptive (alternating R/L is the whole
point), so "both hands at once" isn't something a composer actually
writes. Bass, with looser sticking convention, plausibly can call for it.
So the valid `hand` vocabulary is instrument-specific, not a single
constraint enforced at the `Event` schema level:

```
InstrumentHandProfile
├─ snare: [R, L]
├─ tenor: [R, L]           // provisional — same prescriptive-sticking logic
│                             as snare unless you say otherwise
└─ bass:  [R, L, unison]
```

This is a validation/UI concern layered on top of the schema (e.g. the
entry-mode toolbar simply doesn't offer a `U` option on a snare track)
rather than a hard constraint baked into `DrumPayload` itself — keeps the
schema uniform across instruments while letting per-instrument convention
live where it actually belongs.

### Bagpipe payload

```
PipePayload
├─ pitch: LowG | LowA | B | C | D | E | F | HighG | HighA
└─ embellishment?: Embellishment
```

## Embellishment — the "reactive" piece

This is the part worth stealing from PipeScore's approach: an embellishment
is stored as *intent* (a type + which note it's attached to), not as a
manually spelled-out sequence of grace strokes. The concrete grace-stroke
sequence is **derived** at render/edit time from the type plus context
(preceding hand, or preceding pitch for pipe ornaments). Edit the main note,
the embellishment updates automatically — you don't hand-fix stale grace
notes after every change.

```
Embellishment
├─ type: flam | drag | ruff | swissRuff | tapAdiddle
│        (bagpipe: doubling | throw | grip | taorluath | birl | ...)
├─ attachedTo: eventId        the main note it resolves against
└─ handOverride?: R | L        rare manual override; default is auto-resolved
```

This still covers flam/drag/ruff — genuine grace-note clusters attached to
a single main note, correctly modeled as auto-resolved intent. **Rolls no
longer belong in this list** — see below, that turned out to be a wrong
assumption from generic drumline research, corrected against actual pipe
band practice. `dotCut` also dropped from here per the glyph-set findings —
it's plain rhythm notation, not an embellishment.

### Rolls, specifically — corrected: fully authored, not derived

Earlier draft assumed rolls should auto-derive stroke count and starting
hand from a rule table (tune type/time signature/duration), the way
flam/drag/ruff derive their grace strokes from context. **That assumption
was wrong for this domain.** In practice:

- Scottish pipe band drumming has one roll type (buzz), not an open/closed
  distinction — drop `rollOpen`/`rollClosed` entirely.
- Slash count is a notation convention, not a computed subdivision — two
  slashes is common regardless of note value, and it's stylistic, not
  derived from duration.
- A roll is really a **run of ordinary tied, slashed notes**, each of which
  the arranger authors directly — value, hand, and placement all
  explicit — not a single note with computed grace-stroke children. So
  rolls aren't modeled as an `Embellishment` attached to one note at all;
  they're just ordinary `Event`s carrying `slashCount` + `tiedToNext`.
- Meaning is compositional, not a separate field:
  - `slashCount: 2, tiedToNext: true, no accent` → a segment of continuous
    buzz roll, split across notes purely for counting/syncopation/barline
    convenience — additive duration, sounds continuous.
  - `slashCount: 2, tiedToNext: true, articulation: accent` → a literal
    **tap** inside the roll — a distinct audible stroke, not a buzz. Roll
    segments and taps can be freely mixed within one continuous tied run.
  - `slashCount: 1, tiedToNext: false` → a **press**: an isolated
    articulation, unrelated to a roll, commonly seen inside runs of
    16th/32nd notes.
- No resolver, no rule table, no override mechanism needed — the author is
  assumed to know what they're doing and place value/hand/slashes directly.
  The software's job is rendering the slash/tie/accent correctly, not
  computing them.

**This has a real architectural upside**, covered in the rendering section
below: it removes the sticking-context-threading problem entirely for
rolls. Only flam/drag/ruff still need context-based hand resolution, and
that's purely local (resolved against the one note they're attached to,
not threaded forward through the track).

---

## Annotations (cross-track)

Two corrections from what you described:

1. **Granularity**: "sometimes just one note" means scope can't be
   measure-only — it needs to reference an arbitrary range of individual
   `Event`s, down to a single one.
2. **Shared visual real estate with endings**: a unison bracket drawn
   inside a 1st/2nd ending has to coexist with the ending bracket in the
   same space above the staff, without colliding. That means brackets need
   a shared rendering concept, even though they're different domain
   objects — endings are structural (`Section.endings`, affects playback/
   repeat behavior), unison brackets are purely a visual overlay with no
   playback effect. Same drawn shape, different meaning, must stack
   cleanly when both apply to overlapping notes.

```
Annotation
├─ kind: unisonBracket | dynamic | text | tempo
├─ scope: { instrumentIds: [id] | "all", startEventId, endEventId }
└─ payload            kind-specific (dynamic level, text string, etc.; a
                        unisonBracket payload is empty — no label, just
                        the bracket itself, per your description)
```

Unison brackets are inherently cross-instrument in the general case — "play
this rhythm identically" spans parts — but per your description of the
highlighter-pen workflow, it's really an independent overlay applied on top
of the printed score, sometimes covering a specific range on specific
part(s), not always the whole ensemble. `instrumentIds` covers both a
single-part unison passage and a whole-ensemble one; either way it can't
live inside a single track without duplicating the reference.

### Bracket lane layout (rendering concern, not domain concern)

Both `Section.endings` (1st/2nd/etc.) and `unisonBracket` annotations
render as the same visual primitive — a horizontal bracket over a note
range, with or without a number label — and they can legitimately overlap
in the same measures. So the layout stage needs a small lane-assignment
step: collect every bracket-shaped thing (endings + unison brackets) that
falls in a given horizontal region, and stack them into vertical lanes
above the staff so overlapping ones don't draw on top of each other. This
is a layout-stage concern, not a domain-model concern — the domain objects
stay independent (`Section.endings` vs. `Annotation[unisonBracket]`); only
the renderer needs to know they share a drawing lane.

---

## Why this shape extends cleanly to tenor/bass/pipe

- Tenor/bass are simplest: mostly `strokeType` + occasional flourish
  annotation, same `DrumPayload` shape as snare with fewer embellishment
  types in play.
- Bagpipe reuses the exact same `Event`/`Embellishment` structure, just with
  `PipePayload` (pitch instead of hand) and a different embellishment
  vocabulary (doublings, throws, grips) — the *resolver* differs, the
  *schema* doesn't.
- Because everything indexes off the shared `MeasureSlot` grid, adding an
  instrument to an existing tune is "add a Track," not "redesign the
  timeline." Nothing about the Tune/Medley split changes this.

---

## Rendering & interaction architecture

Four stages, each a distinct concern:

```
Domain model (Tune/Medley)
    ↓ resolve
Resolved model (concrete, per-track note/grace-stroke sequences)
    ↓ layout
Layout model (x/y positions, beaming, spacing, line/page breaks)
    ↓ render
DOM/SVG (what's actually drawn)
    ↕ interact
User input → mutates Domain model → re-run pipeline for affected region
```

### Resolve

Pure function over the domain model: walks each track's events, runs
`resolveEmbellishment` for flam/drag/ruff-type events (local resolution
against the one attached note, not threaded across events), and passes
authored roll notes (slash/tie/accent) through largely as-is since their
value/hand/placement are already fully specified — no computation needed.
Output is a flat, fully concrete sequence ready to lay out.

### Layout — where VexFlow earns its keep

This is VexFlow's actual value: `Voice`/`Formatter`/`Stave` handle spacing
math (given a measure's note durations, compute x-positions that look
right, handle beaming groups, justify a system to a target width). Custom
glyphs for pipe-band-specific marks plug in as VexFlow `Modifier`/`Element`
extensions riding on top of that computed geometry — and per the glyph-set
findings, roll slashes likely reuse VexFlow's existing `Tremolo` modifier
rather than needing new drawing at all.

**The part that isn't optional:** because every instrument's measures must
align vertically (barlines stack across the ensemble), horizontal spacing
can't be computed per-track independently — a measure's width is the max of
what *any* track in that measure needs (the track with the busiest rhythm
sets the pace, everyone else's barline lines up with it). So layout is a
system-wide pass across all tracks for a given system/line, not a per-track
pass. VexFlow's `System`/multi-stave coordination gets you partway here;
plan on an explicit "compute measure width = max(per-track required width)"
step regardless of what draws the individual staves.

### Interact — DOM ↔ domain mapping

Every rendered SVG element carries a `data-event-id` (or `data-measure-id`,
`data-embellishment-id`) pointing back to its domain object. Click/selection
is then just "read the nearest ancestor's `data-*`, look up the domain
object" — no coordinate math against the domain model needed, no need to
reverse-engineer layout. Standard notation-editor interaction pattern:
click to select/position a cursor, type to enter pitch+duration or trigger
an embellishment, arrow keys to move the cursor across events.

### Incremental recompute — simpler than first assumed

The original draft here worried about sticking context threading forward
through a track and rippling past measure boundaries — that concern came
from the (incorrect) assumption that rolls auto-derive starting hand from
context, the way flam/drag/ruff do. **Since rolls are fully authored, that
threading problem doesn't exist for them.** The only context-dependent
resolution left is flam/drag/ruff, and each of those resolves purely
against the one note it's attached to — editing one note's hand can only
affect *that* note's own embellishment, never ripple to neighboring events.

So the recompute boundary for the *resolve* stage is just: the edited
event, plus its own attached embellishment if any. Nothing forward-looking,
nothing to cache or invalidate across a track. Layout recompute is still
the coarser-grained piece: any width change in one track's measure forces a
re-justify of that whole system across all tracks, per the cross-track
constraint above — that part is unrelated to rolls and still applies.

**Practical implication:** resolve and layout should still be separable,
testable passes — but resolve is now close to embarrassingly parallel
per-event, which is a meaningfully simpler implementation than the
sequential-threading version first assumed.

### Open question for this stage

Note entry model: keyboard-driven (type duration+pitch/hand, arrow to move
cursor — Sibelius/MuseScore-style) vs. palette-and-click (select a tool,
click the staff)? This affects the interaction-layer design meaningfully
(keyboard model needs a persistent "insertion cursor" concept in the domain
layer; palette model doesn't) — worth deciding before going further here.

**Decided: keyboard-driven.** That means the domain layer needs an explicit
`Cursor`, and because this is multi-instrument (unlike a single-staff
editor), the cursor is inherently 2D, not 1D:

```
Cursor
├─ trackId (instrument axis — which staff)
├─ measureSlotId + eventIndex (time axis — position within track)
└─ pendingDuration?    // "armed" duration, Sibelius-style, persists
                        // across entries until changed
```

Rough entry model:

- **Left/right arrow** — move along the time axis within the current track.
- **Up/down arrow** — switch track (instrument) at the same time position —
  this is the axis a single-staff editor doesn't need, and it's the
  natural way to move between snare/tenor/bass/pipe parts without leaving
  the keyboard.
- **Duration keys** (e.g. number row, one key per note value) — arm a
  duration; subsequent entries use it until changed, cursor auto-advances
  after each entry.
- **Hand keys** (R/L/unison, or similar) — set the main note's hand. This
  is *not* auto-resolved the way embellishment grace-strokes are; the
  base note's hand is a compositional choice the arranger makes, only the
  ornament's internal strokes get derived from it.
- **Embellishment shortcuts** — a key (or key + modifier) per ornament type,
  applied to the note at the cursor; triggers `resolveEmbellishment`
  immediately so the arranger sees the real result, not a placeholder.

Roll entry fits the same model: slash count and tie are just properties set
on the note at the cursor (a key to toggle slash count, a key to tie to the
next entry), authored directly rather than triggering any resolver.

### Two-phase authoring needs a second interaction mode, not just the cursor

You write rhythm first, then go back and apply slashes/accents as a
separate pass to "give it life." That's a real workflow, and the
single-cursor insert model above doesn't quite fit it — insert mode is
naturally linear (place a note, advance), but markup is naturally
**range-based**: select an already-placed span of notes, then toggle a
property (slash count, tie, accent) across the selection without touching
duration or hand.

That's worth calling out because it's the *same* interaction shape as
applying a unison bracket — select a range of existing notes, apply an
overlay, done. Rather than building two bespoke tools, one generic
mechanism covers both:

```
selectRange(startEventId, endEventId, instrumentIds?)
applyToSelection(property: slashCount | tie | articulation | unisonBracket, value)
```

Concretely: select mode (shift+arrow to extend a selection, same as most
text/notation editors), then a key toggles the relevant property on every
selected event. For unison brackets specifically, `applyToSelection` writes
an `Annotation` instead of mutating the selected `Event`s directly — same
selection mechanism, different target. So the entry model ends up with two
modes rather than one: **insert** (cursor, linear, arms a duration) and
**markup** (range selection, toggles properties/annotations on existing
notes) — matching how you actually compose a roll passage in two passes.

Flam/drag/ruff proofing fits the same markup mode, and it doesn't need new
machinery — it validates a decision already made. "That note should be a
flam" is just: at the cursor (a single-note target, no range needed),
create an `Embellishment{ type: flam, attachedTo: eventId }`. "Actually make
that a drag" is just changing `type` from `flam` to `drag` on the existing
embellishment object. Because resolution is purely local — one note
resolving its own grace-stroke cluster, no threading through neighbors —
the resolver reruns on just that note and the grace cluster updates
immediately. Nothing else on the page is touched or needs recomputing. So
`applyToSelection` covers embellishment type as one more property in its
set, and works fine with a selection of exactly one note rather than
requiring a range — most flam/drag/ruff edits will be single-note anyway.

---

## Custom glyph set

Good news from research: most of what looked like "needs a bespoke glyph"
turns out to be standard notation dressed in pipe-band-specific rules, not
new drawing. Breaking down by mark:

### Roll slashes — confirmed and simplified

Per your correction: Scottish pipe band drumming has one roll type (buzz),
so there's no open/closed distinction to disambiguate — that question is
now moot. Slash count is author-chosen (commonly 2, regardless of note
value) rather than derived from duration, and rendering is just: draw N
slashes through the stem, draw a tie if `tiedToNext` is set, draw an accent
mark if the note is a tap rather than a buzz segment. This maps directly
onto VexFlow's existing `Tremolo` modifier (for the slashes) plus its
standard tie and articulation support — no custom glyph, no resolver, no
rule table needed at all.

A single slash with no tie (a press) renders the same way minus the tie —
visually simple, semantically distinct (isolated articulation vs. roll
continuation), and that distinction lives entirely in the `tiedToNext`
flag, not in how many slashes are drawn.

### Dot-cut — not a glyph, just standard rhythm notation

"Dot-cut" turns out to be a *rhythmic pattern* (a dotted note paired with
a shorter "cut" note), fully expressible with standard dot-augmentation
notation — no custom glyph required. This simplifies the model: `dotCut`
as an `Embellishment.type` may not belong there at all; it might just be
two ordinary `Event`s with normal durations. Worth revisiting whether
`dotCut` should even be an embellishment type or just a rhythm shorthand at
entry time (type "dot-cut," get two correctly-durationed events, nothing
to resolve later).

### Flam/drag/ruff — confirmed standard grace-note clusters

Matches earlier research: these are grace-note groups (1 grace note = flam,
2 = drag, more = ruff), which is exactly VexFlow's `GraceNoteGroup`
territory. Real work here is just per-type beaming/flag conventions, not
new glyph drawing.

### Unison bracket — confirmed

Real convention, visually like an ending bracket (a horizontal bracket over
a note range) but unlabeled — no number in it, unlike a 1st/2nd ending
bracket. Critically, it has to coexist with ending brackets in the same
region above the staff (they can overlap, e.g. a unison passage inside a
2nd ending), which pushed a small addition into the model: a shared
lane-layout step so overlapping brackets stack rather than collide. See the
Annotations section above for the corrected `scope` (event-range, not just
measure-range) and the lane-layout note.

---

## Undo/redo

Command pattern, not snapshot diffing — a multi-track score gets expensive
to snapshot-and-diff quickly, and every mutation path in this design
(insert, markup) is already discrete enough to express as an invertible
command.

```
Command
├─ do()
├─ undo()
├─ describe()             // for a history UI: "Set slash count", "Insert note"
└─ affectedEventIds: [id] // exactly which events changed — feeds resolve/layout
```

### One correction to "insert" worth making now

Earlier drafts described note entry as inserting into a track. That's not
quite right: a measure's events must always sum to its time signature, so
entering a note isn't insert-and-shift (like typing text) — it's closer to
**replacing** a rest (or another note) at the cursor with the new note,
keeping total duration valid at every step. So the base command is really:

```
ReplaceEventCommand { trackId, measureSlotId, index, oldEvent, newEvent }
```

`undo()` just swaps `newEvent` back to `oldEvent`. This also matches how
the cursor model already works — "type a duration, cursor advances" is
naturally "replace the event under the cursor, move to the next slot," not
free insertion.

### The other command types

```
SetPropertyCommand      { eventId, property, oldValue, newValue }
  // hand, articulation, slashCount, tiedToNext — any single-field edit

SetEmbellishmentCommand { eventId, oldEmbellishment?, newEmbellishment? }
  // covers create / type-change (flam→drag) / remove, all as one shape

AddAnnotationCommand / RemoveAnnotationCommand
  // unison brackets, dynamics, text

CompositeCommand        { commands: [Command] }
  // bundles multiple leaf commands into one atomic undo step
```

`CompositeCommand` matters more than it looks: markup mode operates on a
*selection* (potentially many notes), and one `Cmd+Z` should undo the whole
markup action, not step through each note individually. So
`applyToSelection` always produces one `CompositeCommand` wrapping a
`SetPropertyCommand` per affected event, pushed as a single undo step.

### Stack scope and recompute integration

The undo/redo stack lives **per-Tune**, not per-Medley and not globally —
matches how editing focus naturally stays on one tune at a time, and avoids
cross-tune interference in the history. Standard two-stack model: push on
`do()`, clear the redo stack on any new command, pop-and-invert for
undo/redo.

The real payoff of building this now: `Command.affectedEventIds` is exactly
the input the resolve/layout pipeline needs. Instead of guessing what
changed after an edit, `do()`/`undo()` report precisely which events to
re-resolve and which measures need re-justifying — the incremental
recompute design from earlier isn't a separate thing to wire up, it's a
direct consumer of what the command already knows about itself.

1. **Tuplet/roll duration representation** — resolved above: rolls derive
   stroke count/pattern from a rule table with explicit override support,
   including tuplet timing when the override isn't a power-of-2 subdivision.

2. **Score-level vs. section-level time signature changes** — resolved
   above: a default/override fallback chain (score → section → slot) covers
   plain scores, medley transitions, and bar-by-bar salutes without forcing
   every measure to restate its signature.

3. **Export format (MNX/MusicXML)** — deliberately not architected around
   for now. The resolver output (concrete, fully-realized note/grace-stroke
   sequences, post-embellishment-resolution) is naturally the right input
   for a future exporter, so this stays a translation layer built later
   rather than a constraint on the core schema today. Revisit only if a
   concrete interchange need shows up.

4. **Roll open/closed disambiguation** — resolved: moot, only one roll
   type exists in this idiom. Rolls are modeled as authored `slashCount` +
   `tiedToNext` on ordinary Events, not as a resolved Embellishment — no
   rule table, no derived stroke count, no sticking-context threading.

5. **Unison bracket** — confirmed: renders like an unlabeled ending
   bracket, must coexist with 1st/2nd ending brackets in the same space,
   scope needed event-range granularity rather than measure-only. Resolved
   with a shared bracket-lane layout step (see Annotations section).
