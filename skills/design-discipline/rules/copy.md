# Copy

The frontend-design skill covers how interface words should read: naming things the way readers
name them rather than the way the system was built, describing instead of selling, active voice,
an action keeping the same name from the control through to the confirmation, failure and emptiness
as direction rather than mood, and a conversational tone with each element doing one job. Read that
skill for the writing itself. **This file does not restate it.**

What it adds is the part that cannot be done by writing well one string at a time: an inventory
that catches the same intent wearing three labels, the constraints translation puts on a layout,
what a control's label may not do, where a line may break, what a claim has to name, what a label
and a group of items have to tell the reader, and what about the product's own making a reader is
not told.

## One label per intent

Two strings share an intent when activating either runs the same operation or lands the reader in
the same place. A product offering "Get started" on the home screen, "Start now" in the header,
and "Begin" in the empty state has one intent wearing three labels; two of them get deleted.

The surviving phrasing goes into a lexicon listing the intent, the phrasing, and every place it
appears; its default home is `.design/lexicon.md`, beside the declaration. Every action string in
the product appears in that lexicon. Written one at a time, all
three of those labels are good strings — the defect only exists at the level of the set, which is
why it needs an inventory rather than better writing.

## Banned strings, listed once

These and their variants do not appear, and the count below finds them: "Something went wrong",
"Oops", "Sorry", "An error occurred". Nor does any error text leaving the reader with nothing to do
next. This list is the only definition of the banned strings; where an error appears and when it
clears belongs to states.md.

Filler tokens, banned on the same terms: just, simply, easily, please, actually.

Praise adjectives, which belong to a product page rather than to an interface: powerful, seamless,
effortless, revolutionary, magical, blazing, unleash, supercharge, next-generation.

Words standing in for a figure the brief or the product's data supplies: many, thousands,
countless. The figure is the one thing a reader could check; the word hides it.

The lists name the English instances. The bans sit on the intent — apology, filler, praise, a word
for a supplied figure — and hold in every language the product ships; each shipped language's
equivalents are recorded in the lexicon and counted the same way.

## A claim names this product

A claim is a string that says what this product is, does, has, or gives. A claim is empty when it
names nothing of this product's that a reader could check against it — the modern way to work,
everything in one place, built for teams; the test is the one rules/tokens.md puts to a declared
value's reason. A claim that names something this product does or has, which other products also do
or have — free shipping past a sum, water bottled at its source — is not empty. A title or a section
label names a place — Settings, Recent — and is not a claim; a headline is a claim, not a title.
Where the product belongs to a brand that already exists, the wording the brand gives itself — its
name, its tagline — read from the brand's own material or the brand's owner's own words is a fact on
the same terms as its colors and typefaces (rules/tokens.md); such a claim is not empty. Where
neither the brief nor the product's material supplies what a claim would say, the session writes no
claim: the string names the job the claim would fill and the run's last message lists it as missing from the
brief, the same way Facts the brief did not supply, below, lists a missing fact.

## Said once

A fact, a claim, a title, or a section label is stated once on a screen. A second string carrying
nothing the first did not — a caption restating the heading, a lead repeating the title, the same
claim in a second language — is counted below. A second language shipped as texture rather than
as translation is a choice: the recorded exceptions entry names it and where it goes, as
rules/anti-slop.md asks of every exception.

## What a sorting word stands for is named

A sorting word is a word for the way things were divided — period, type, category, level, other. It
says that they were divided, and not which of them these are. Whoever divided them knows; the reader
knows the word and cannot tell what it stands for here. "Other types" over a row of trails, "Picks
for this period" with the period named nowhere, a line saying the picks change with the period, a
menu row reading "Other" are four. The string names the things themselves — "Coast and forest
trails" — or, where they are too many for a line, what they share, in the reader's words: "Trails
without a climb". The words here are the English ones; the rule holds in every language the product
ships.

The name may stand beside the word instead of in the same string: in the line under it, in the items
it heads, in the value next to it. Four uses are plain as they are. The label of a field, a filter,
or a column — "Category" on a field that asks for one — names the division itself, which is what the
reader is choosing by or reading down. "Other" offered as the last answer to a question means none
of the answers above it. A word that is part of a name — a plan's, a model's — divides nothing. A
word the platform itself puts on its own control stays as the platform has it.

## A group says what chose its items

Where the product shows part of a larger collection — four trails out of thirty, a row of cards
picked for the reader — the label over the group says what or who chose those items, or when they
come up: "Trails open this week", "Short walks near you", "Our guides' picks". "Trails" over four of
the thirty, or "For you" over the cards, leaves the reader unable to tell why these are here and the
rest are not. "New", "Saved", and "Order history" already say it. A group showing everything of its
kind, at once or as the reader scrolls, turns pages, or opens the rest in place, needs only its
name, and so does one the reader put together, searched for, or filtered. A group with no label of
its own is read with the screen's title.

The repair is a rewritten label first, and a line under it only where the label cannot hold the
answer; that line says only what the label does not (Said once, above). One such line is a choice;
a line under label after label is a form filled in, a default rules/anti-slop.md lists, and
the repair moves what each says into its label. A line the reader needs and a label cannot hold —
what a setting changes, beside each setting — stays, however many there are. What chose the items is
said as the reader would say it — near you, open this week — not as the code computes it (The
product's making stays out of its words, below). It is read from the brief or the code; code that
only takes the first few of a list in no stated order says nothing. Where neither says, no reason is
made up: the label stays, the group is no repair, and the run's last message lists what chose them
as missing from the brief.

## The product's making stays out of its words

A string tells the reader what this is, what happened to something of theirs, or what they can do
next. A string that tells them how the product was made or how it works inside — the tools it was
built with, the steps its server takes, what the brief or the person asked the session for, the
name a value is stored under — answers a question nobody using the product asked. "Built with a
static site generator", "Real data, no mocks", "Save 3 contacts as relation: known" are three. Say
what it means for the reader, or cut the string.

The same fact stays where the reader decides or acts by it: that a file never leaves their device,
where they are choosing whether to open it; that their upload waits behind others, with what they
can do meanwhile; how a tool for developers is built, where its readers choose it for that. Two
strings are not counted here: a credit a license requires, and one naming the job a missing fact or
claim would fill.

## Numbers and dates are copy

Counts are abbreviated, prices carry their currency, trailing zeros are cut, and every numeric and
date string comes out of a locale formatter rather than being assembled from parts. One quantity
rendered two ways in one product is the defect this catches.

## Facts the brief did not supply

A fact a string needs — a time, a price, a count, a name — that neither the brief nor the
product's data supplies is not invented. The string names the job the fact would fill, and the
run's last message lists the fact as missing from the brief.

## Translation

Rendered length changes by a large factor between languages, in both directions. No layout depends
on how long a string is: no action control sized to fit its source-language label, no title assumed
to hold one line, no truncation used as a layout device.

Verify each surface with the longest translation on hand. Where no translations exist yet, pad the
source strings by the same multiple states.md uses for its long-content test. Build sentences from
whole strings with placeholders rather than by joining fragments, because word order and agreement
do not survive concatenation.

## A control's label holds one line

A title wraps; the label of a control with a shape drawn around it — a button, a tab, a link in a
navigation or a menu — does not. The label holds one line at every supported width under the
longest translation on hand or, where no translation exists, the source label. A label that wraps
reads as a broken control, not as a long one; the repair is a shorter label or a row that reflows,
never the wrap. A row or a card that is itself the control carries a title, and a link with nothing
drawn around it — in a column of links, in running text — wraps with its text.

## Where a line breaks

A line breaks where its language breaks it. No line opens with a mark that belongs to the line
before — a closing bracket, a closing quotation mark, a comma, a full stop — and no title,
heading, or name set over more than one line, and no short text standing on its own — a lead, a
claim, a caption, three lines or fewer — ends on a last line of one character, punctuation not
counted: 「…案内しま / す。」 is one. Both come more
from the data than from the design: a name with a bracket in it can become one word no break may
enter, and a narrow width then breaks it wherever it must. So both are read under the longest real
values the product shows — its longest name, title, label — at the width of every checked size
(rules/layout.md).

A title, a heading, or a name set over more than one line breaks between words, never inside one.
Where the language sets no spaces between words, the break falls between phrases — 「きょうを /
はじめる」, not 「きょうをはじ / める」. A change of size or column moves the break as much as
the text does, so it is read the same way: under the longest real values, at the width of every
checked size.

## Inspection

Run this before a surface is called finished. All-caps label styles and glyphs appended to action
text are counted in anti-slop.md, including the exception. Run that count in the same pass.

### The count

- Distinct phrasings per intent: 1.
- Actions whose verb changes anywhere between the control and the last record of it: 0.
- Strings, labels included, that tell how the product was made or works inside — a tool, a
  processing step, an instruction from the brief, a stored value's name — where the reader neither
  decides nor acts by it, a credit a license requires and a string naming the job a missing fact or
  claim would fill excepted: 0.
- Strings that name a thing only by a sorting word — period, type, category, level, other — where
  neither the string, the line under it, the items it heads, nor the value beside it names what the
  word stands for, counting none of these: the label of a field, a filter, or a column; "other" as
  the last answer to a question; a word that is part of a name; a word the platform supplies: 0
  (What a sorting word stands for is named, above).
- Groups showing part of a larger collection the product chose from, where neither the label — the
  screen's title, where the group has none — nor the line under it says what or who chose the items
  or when they come up, a group whose rest the reader reaches in place, by scrolling, paging, or
  opening it, and one the reader put together, searched for, or filtered excepted: 0 (A group says
  what chose its items, above). Read what fills each group in the code, or in the brief where only
  sample data stands behind it; code that takes the first few of a list in no stated order says
  nothing. A group where neither says is left off the repair list and named in the run's last
  message, as missing from the brief; such groups on the list, or missing from the message: 0.
- Screens where two or more section labels each have a line under them that could be cut, or moved
  into its label, with the reader losing nothing: 0 (A group says what chose its items, above).
- Praise adjectives in descriptive copy: 0.
- Words — many, thousands, countless — standing in for a figure the brief or the product's data
  supplies: 0.
- Facts, claims, titles, and section labels stated twice on one screen — a second reader-visible
  string carrying nothing the first did not: 0.
- Claims — strings saying what this product is, does, has, or gives — that name nothing of this
  product's, titles and section labels and the brand's own wording excepted: 0.
- Claims the brief did not supply that the run does not list for the person as missing, counting none already
  counted on the line above, a claim carrying a fact — a figure, a name — belonging to the facts
  counts below: 0.
- Filler tokens: 0.
- Reader-visible strings set in title case: 0 unless the declaration records a reason. Where the
  platform's own guidelines set standard actions in title case, that is a reason, and it gets
  written down like any other.
- Banned strings and their variants: 0.
- Error strings carrying an apology, first person, an exclamation mark, or no next move: 0.
- Terms outside the named audience's vocabulary that are neither replaced nor defined at first
  use: 0.
- Numeric and date strings assembled by hand rather than produced by a locale formatter: 0.
- Quantities of the same kind rendered in two different formats: 0.
- Reader-visible facts — a time, a price, a count, a name — with no source in the brief or the
  product's data: 0. Facts the brief lacks that the run does not list for the person as missing: 0.
- Layouts that break under the longest translation on hand, or under source strings padded by
  the states.md multiple: 0.
- Labels of controls with a shape drawn around them — buttons, tabs, links in a navigation or a
  menu — set on more than one line at any supported width, under the longest translation on hand
  or, where none exists, the source label: 0. A link with nothing drawn around it, in a column of
  links or in running text, wraps with its text and is not counted here; the padded strings of the
  count above test the layout, not this line.
- Lines opening with a closing bracket, a closing quotation mark, or punctuation that belongs to
  the line before, under the longest real values at the width of every checked size: 0.
- Titles, headings, names, and short text standing on its own — three lines or fewer — whose last
  line holds one character, punctuation not counted, under the same values: 0.
- Titles, headings, and names set over more than one line with a break inside a word — inside a
  phrase, where the language sets no spaces between words — under the same values: 0.
- Sentences assembled by joining fragments rather than built from whole strings and
  placeholders: 0.
- Action strings absent from the lexicon: 0.

### The checks

- The inventory. Every reader-visible string in the surface is listed with its location and its
  role: action, title, section label, claim, placeholder, status, error, empty state. One reading of
  this list serves every count above that reads strings, and the status-label count in anti-slop.md.
- The verb trace. Each action is followed from the control through the in-progress state, the
  confirmation, and any later record, comparing the verb at every stop.
- The lexicon diff. The inventory is compared against the lexicon entry by entry. If a string has
  no entry, that string goes on the repair list.
- The audience. One phrase naming the audience sits with the lexicon. If no such phrase exists,
  the missing phrase goes on the repair list.

## Platform notes

- Where a platform publishes its own words for standard actions — the cancel and confirm pair in a
  modal, the back destination, share, settings — use those words rather than a synonym, because
  readers match system chrome across every app they own. iOS, Android, and desktop web each state
  these terms in their own interface guidelines.
- Where a platform centralizes reader-visible strings in a resource catalog, the inventory reads
  the catalog. Where strings live inline in view source, it extracts quoted strings from the view
  layer instead. The resulting table is the same either way.
- Number and date rendering goes through the platform's locale formatter. Hand-built numeric and
  date formats are a defect.
- Web: Unicode's line-breaking rules (UAX #14) allow no break between a letter and an opening
  bracket, so `Name(Live)` is one word, and an emergency break — `overflow-wrap: anywhere` — can
  set the closing bracket alone. A zero-width space before the opening bracket, added where the
  value is rendered, gives the break a place. `text-wrap: balance` evens a title's lines and falls
  back to the ordinary break where unsupported; `line-break: strict` keeps closing marks off a
  line's start in Japanese.
- Web: `word-break: auto-phrase` keeps a break out of a Japanese phrase, from Chrome 119 and only
  where the element declares `lang="ja"`; elsewhere the ordinary break stands. `word-break:
  keep-all` allows no break inside Chinese, Japanese, or Korean text, and a `<wbr>` between two
  phrases then gives the line its place to break.
