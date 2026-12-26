# Navigation

None of this shows up in a screenshot. All of it shows up the moment someone starts pressing
things. A step is not designed until three things about it are written in its surface's structure entry
(rules/layout.md): what back does from
here, on every gesture that counts as back; whether returning here has to stay possible at all;
and which destination this is in the first place. A step leaving any of the three blank is
unfinished, however finished the screen looks.

## Advance or move on

Stack history when this is a place the reader will want to come back to. Replace history when
coming back would land them in a state the product has already left behind.

Back reverses navigation and nothing else. A sent message stays sent, a charge stays charged, a
deleted row stays deleted. Wherever back looks like it undid something that happened, either the
event had not actually happened yet, or that step should have replaced history instead of stacking
it.

## Choosing the container

One question comes before the container: does this need to cover the screen at all? What can be
done where the reader already is — renaming a row, changing one setting, reading a few more lines
about an item — is done there, in the row or in room that opens beside it. Covering the screen takes
the reader out of what they were doing and costs them an action to get back, so it is spent where
it buys something: steps that need the reader's whole attention, a short task the place it starts
from has no room for, content that wants the whole display, a choice that has to be settled before
anything else goes on, a mechanism the system provides. That the content was easier to build as a
layer is not one of them.

Where it cannot be done in place, two questions settle almost every case. Is what sits underneath
still needed while this is open? Does this run in more than one step?

| The situation | The container | What it owns |
|---|---|---|
| Underneath is irrelevant, and there are steps | Modal | Its own history, and its own cancel and confirm |
| Underneath is irrelevant, and there is one step | Sheet sized to its content | The platform's dismiss gesture, and dismissal on touching the dimmed surface behind it |
| Underneath is irrelevant, and the content wants the whole display | Full screen | One explicit close control |
| Underneath stays visible and stays meaningful | Overlay | Nothing; the screen below keeps its controls |
| A destructive choice needs confirming | Confirmation container | The destructive verb as its own button, kept away from cancel |
| Sharing, picking a file or photo, entering credentials, browsing in place | The system-provided mechanism | Everything. Do not rebuild it |

The last row generalizes. Where the environment already supplies a control, use the one it
supplies rather than building a replica: toggles, sliders, segmented choices, date and time
pickers, contextual menus. A replica gives itself away on timing alone — a few tens of
milliseconds off the real one, and the reader registers the interface as fake without being able
to say why. Restyling the supplied control is fair; reimplementing its behavior is not.

Two follow-ups settle the arguments the table does not.

A sheet that grew past one step was the wrong container from the beginning. Count the steps; more
than one, re-present it as a modal.

Anything addressable from outside the running session belongs to navigation history rather than to
component state. If a pasted link, a notification, or a share can land there, the surface is a
route, and routes survive a reload and a cold start.

Whatever covers the screen — a modal, a sheet, a full screen — closes on back, on every gesture
that counts as back, and leaves the reader where they were beneath it; a modal holding unsaved
work asks first, as Blocking back allows. Back that leaves the product, or the screen beneath,
while it is open is the defect, whether or not the container has an address of its own.

One modal or sheet is open at a time. Where work in one leads to another, the first closes before
the second opens, or the second becomes a step inside the first — which makes a sheet a modal, as
above. Two stacked leave the reader working out which one a press of back closes and what is still
waiting underneath. Two things may open above a modal or a sheet: one confirmation, such as the
question before unsaved work is discarded, and a mechanism the system provides. A full screen is the screen
while it is open, so a modal or a sheet above it is the first, not the second.

## One-way doors

Sending the reader to the home screen after they signed in, finished onboarding, or paid is a
defect, even though nothing crashed. It is the most common one in this file.

The doors themselves: signing in, reaching the end of onboarding whether by finishing or skipping,
completing a purchase, ending a session. Past any of them, no press of back leads into what
preceded it. Press back on the first screen beyond the door and the flow ends, or the product
does. It never replays onboarding, and it never shows the sign-in screen a second time.

What survives the door is the reader's place. Where a single action was what raised the sign-in —
saving, following, buying — it opens above the screen that asked and finishes that action there,
leaving the reader on the item they touched with the work done. A purchase screen opened from
inside a feature closes back onto that feature, now unlocked.

## Blocking back

Temporary state inside a screen consumes the first back and then gets out of the way: an expanded
search field closes, selection mode exits, an in-screen sheet dismisses, and the next back leaves
the screen. That is not blocking. That is the state cleaning up after itself.

Blocking proper is justified twice and no more. An irreversible request is still running, taking
seconds, showing its progress. Or a modal holds unsaved work and asks before discarding it.
Holding a reader inside a rating prompt, a funnel, or an upsell by taking back away is a defect.

## The screen moves when the reader moves it

Nothing navigates, closes, or moves on without an action of the reader's. A layer that closes
itself on a timer, a step that advances when a countdown nobody started runs out, a screen that
leaves after showing its result for a while — each takes the next move from a reader who may
still be reading. A timer the reader started and can see is theirs, and a timeout the product must
enforce says so before it acts. A transient message leaving on its own is not counted here — an
error that waits for the reader is rules/states.md's — and content that advances inside a screen
is rules/motion.md's.

## Sections are siblings, not steps

Three to five of them, and each control carries a written label alongside whatever mark stands for
it. An icon on its own is a guess the reader has to make every visit, and it is a guess they lose
often enough that icon-only navigation fails recognition outright. The label stays visible rather
than appearing on hover or on press, because the reader needs it before they commit to touching
anything.

Where they sit follows how many there are. Up to about seven fit a bar along one edge of the
screen. A side navigation spends a column of every screen on them and earns that column only past
seven, where a bar no longer holds them; below that, it is a template the product reached for.

Top-level sections stand beside one another rather than in sequence, so nothing directional plays
between them. Each keeps a history of its own, restored when the reader comes back to it. What
happens when the section already in view is selected again is a platform convention rather than a
design decision, and the Platform notes below say which convention applies where.

Screens demanding full attention — composing, playing, checking out — sit above the sections
rather than inside one. A deep link arrives with a way into the product: history beneath it where
the product owns the stack, a visible link to the parent where it does not. Into a history the
product does not own, nothing is written beneath the page the reader arrived on — an entry put
there so that back stays in the product is a trap, not a way in. An entry the reader's own move
puts above where they are is the history working.

A cold start never shows a signed-out screen to a reader who is signed in. That is the decision.
How it gets satisfied is a timing question rather than a navigation one, and holding the first
paint until session state resolves is only one of the answers — states.md carries the threshold a
cold start has to meet, and holding the paint is the easiest way to miss it.

## What to take from a flow that works

When a studied flow works, write down which container each step used — stacked screen, modal,
sheet, overlay — beside the words that step showed, in the declaration's references entry
(rules/tokens.md), on that reference's lines.

## Inspection

Nothing in this file can be answered from the source. Walk the flow and press back at every step
before counting anything. Where no flow can be driven, the run says the
counts were not taken; an untaken count is not a pass.

### The count

- Steps leaving any of the three opening questions unwritten — what back does, whether returning
  has to stay possible, which destination this is: 0.
- Steps that stack history where back re-enters a state the product has already left: 0.
- Sheets carrying more than one step: 0.
- Modals, sheets, and full screens holding only what could be done in place — one setting, a rename,
  a few more lines about an item: 0. One that holds steps, a task the place has no room for, content
  that wants the whole display, a choice to settle before anything else, or a mechanism the system
  provides is not counted.
- Modals and sheets opened above another that is still open, counting neither one confirmation nor a
  mechanism the system provides, and confirmations opened above a confirmation: 0.
- Tasks of the same shape presented in different containers: 0.
- One-way doors where back lands anywhere other than out of the flow, or the screen that started
  it with the work completed: 0.
- Screens where back does nothing while no irreversible request is running and no modal holds
  unsaved work: 0.
- Modals, sheets, and full screens that back does not close, back leaving the product or the
  screen beneath instead: 0.
- Screens and layers that navigate, close, or move on without an action of the reader's — a timer
  the reader started and can see, a timeout the product must enforce that says so before it acts,
  and a transient message excepted: 0.
- Sections that reopen at their first screen instead of where they were left: 0.
- Screens returned to by back that lost the state they were left in — scroll position, loaded
  items, an applied filter: 0.
- Deep links opened from a cold start with no way into the product — one press of back leaves it,
  and nothing on the screen leads to the parent: 0.
- Entries written beneath the page the reader arrived on, into a history the product does not
  own: 0.
- Top-level sections: 3 to 5, or a written reason for the number chosen.
- Top-level section controls whose label is not visible without touching or hovering: 0.
- Side navigations holding seven destinations or fewer, counting none the declaration's recorded
  exceptions name: 0.
- Cold starts showing a signed-out screen to a signed-in reader: 0.
- Controls reimplementing one the environment supplies, with nothing stated that the supplied one
  could not do: 0.
- Linkable surfaces held in component state rather than in navigation history: 0.

### The checks

- Every step in the flow, stacked or replaced. Walk the flow and write down which one each step
  did. A step whose back re-enters a state the product has moved past is a replace written as an
  advance.
- Every surface in the feature, listed beside its container.
- Back from every one-way door. Press back once at each door and write down where you landed.
- Section history and deep links. Switch sections, drill in, switch away, switch back, then open a
  deep link from a cold start and press back once. Then open each layer, reload, and press back
  once. Write down what each produced.
- Presentation lines in the declaration's references entry, where the declaration holds one. If
  the entry does not hold one line per step of the studied flow, it captured layout alone and carries nothing that transfers to a different subject.

## Platform notes

The semantics above are the specification. Each environment supplies its own mechanism.

| Semantic | Native app screen stack | Web routing and history |
|---|---|---|
| Advance | push a screen onto the stack | push a history entry |
| Move on | replace the top of the stack | replace the current history entry |
| Finish a flow at a known place | dismiss back to a named screen | replace with the target route |
| Modal with steps | modal presentation wrapping its own stack | routed dialog with its own history |
| Short interruption | detented sheet | dialog or sheet, still addressable by URL when linkable |
| Overlay | transparent modal presentation | layer over the current route, route unchanged |
| Destructive confirmation | action sheet with the destructive choice styled as destructive | modal dialog with the destructive choice as its own button, separated from cancel |
| Section history | one stack per tab | one history per section, restored on switch |
| Re-selecting the current section | returns to that section's first screen | conventionally does nothing; resetting the section surprises readers |
| One-way door | guarded route group entered by replace | route guard plus a history replace |

Back is a different gesture in each place and all of them have to arrive at the same state: a
header chevron, an edge swipe, a hardware or system gesture back, and the browser back button. The
same route stack has to survive a reload, a pasted URL, and a restored session, which is why any
linkable surface cannot live in component state.

The product owns a native app's screen stack, and may synthesize the parent screens beneath a
deep link. The browser's history is the reader's, shared across every site they visit, and the
product does not own it: a web page opened directly writes no entry beneath itself, and its way
into the product is a visible link to the parent.

A layer with no address of its own, on the web, pushes one history entry as it opens — the same
URL, a state marking the layer — closes on `popstate`, and has its own close control call
`history.back()`, so one press never leaves two entries. That entry sits above the page, put there
by the reader's own move.
