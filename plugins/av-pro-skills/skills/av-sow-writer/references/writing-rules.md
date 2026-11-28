# Writing rules

`<Company>` below means the company short name the user gave.

## The five rules that matter most

1. Prose first, list second. The client reads the narrative; the list is the
   record. Every list item starts with an action label that says who
   supplies the item and what happens to it.
2. Describe equipment by what it is, not by part number. Brand names are
   allowed. Model numbers and part numbers never appear.
3. Rooms, subsections and items follow the source's order and names, so the
   SOW can be checked against the proposal line by line.
4. State only what the source or the user states. Gaps go in the open
   questions.
5. No vague scope words (see "Words that cause disputes").

## Narrative sections

The Executive Summary, each room's Description and the Infrastructure
Considerations narrative are prose. They are what a client actually reads.

- Full sentences in short paragraphs. No bullets inside the narrative.
- Third person, future tense: "`<Company>` will install", "A ceiling
  microphone will pick up", "The existing display will remain".
- Organize a room's Description by place in the room, front to back or
  wall, table, ceiling, equipment location. Pair each thing with its
  purpose in the same sentence.
- Plain words a facilities manager would use. Use a technical term only
  when the client will meet it again, and say what it means the first time.
- Describe equipment generically: "a 75-inch display", "a ceiling
  microphone". Full specifications belong in the Equipment and work list.
- Counts in the narrative are written as words or plain numerals ("four
  ceiling loudspeakers") and must match the list.
- The narrative explains what the list contains. It never contains anything
  the list and the source do not. No connections, signal paths, placements
  or capabilities the source does not state.
- Two to five sentences per paragraph. A small room needs one paragraph; a
  large room needs one per area or system group. Keep sentences short: no
  more than three devices named in one sentence.
- A banned word that appears in the source's own text may be quoted from the
  source, not adopted as the SOW's wording.

Example of the form (invented room; do not reuse its details):

```text
The boardroom will be used for presentations and video calls with up to
sixteen people. An 86-inch display will be mounted on the front wall in
place of the existing projector and screen, with a camera below it to show
the people at the table to the far end of a call. Two microphones in the
ceiling will pick up everyone at the table, so nothing needs to sit on the
table itself. The existing ceiling loudspeakers will remain in use. A touch
panel on the table will start calls and adjust the volume.
```

## Item form

Each room's Equipment and work list opens with the line "`<Company>`
will:" and the items below it complete that sentence.

```text
N. **Action label** (qty) color, specifications, generic equipment type[, mounting or location]. [What it replaces.]
```

Quantity is a numeral in parentheses, including (1).

### Action labels

Use exactly these, in bold:

| Label | Meaning |
|---|---|
| **Furnish and install** | `<Company>` supplies the item and installs it |
| **Install** | The owner supplies the item, `<Company>` mounts or places it and connects it. Mark it OFE |
| **Connect** | The item is the owner's or existing and is in place or placed by others. `<Company>` connects and terminates it only. Use this when the source says "integrate only", "terminate only" or similar |
| **Re-use** | An existing item stays in place and in service |
| **Relocate** | An existing item moves. Say from where to where |
| **Remove** | An existing item comes out. Say where it goes afterwards |
| **Configure** | Setup or programming work with no hardware, when the source includes it |

Examples of the form:

```text
1. **Furnish and install** (1) black, 86-inch, 3840x2160, 16:9 commercial display rated for 16 hours a day, on a fixed wall mount. Replaces the existing projector and screen.
2. **Furnish and install** (2) white, 24"x24" ceiling array microphones with built-in echo cancellation.
3. **Install** (1) owner furnished (OFE) computer behind the display.
4. **Connect** (1) OFE cable television receiver in the equipment rack.
5. **Remove** the existing ceiling projector and return it to the client.
```

If the source is unclear whether an owner's item is mounted by the company
or only connected, use **Connect** and ask in the open questions.

### Cable and materials

A SOW names the cabling scope; it does not reprint the schedule.

- A cable schedule becomes one item: "**Furnish and install** the (98)
  cable runs listed in the cable schedule, Rev A", with the count by signal
  type if the schedule gives it, and any labeling or rating requirement the
  schedule states.
- A sheet of bulk cable, connectors, labels, fasteners or other installation
  materials becomes one item: "**Furnish and install** the cable,
  connectors and installation materials listed in <sheet name, revision>."
- Name the sheet and revision exactly, so the item can be checked.
- Installation requirements those sheets state (plenum rating, firestopping,
  support spacing, labeling) go in Infrastructure Considerations, not in a
  list of twenty items.

## Matching the source

- Keep the wording of room and subsection names, but use normal
  capitalization: a source heading in all capitals becomes "Room 201 -
  Conference Room". Leave seat counts and sales notes out of headings.
- One source line, one scope item. If the source lists a mount on its own
  line, the mount is its own item. If the source bundles it with the display,
  describe it in the display's item.
- A kit is one item. List what is in the kit as lettered sub-items.
- Accessories the source lists under a parent item (patch cables, adapters,
  included power supplies) are covered by the parent and are not listed.

## Turning a model number into a description

Replace each part number with what the item is: color, the specifications
`equipment-specs.md` calls for, and a generic type. Keep the brand only when
it tells the reader something useful, for example the conferencing platform
or a brand the client has standardized on.

## Saying what an item does

What an item is for belongs in the room's Description, not in the list. The
list item states what the thing is and, when it replaces something, what:
"Replaces the existing display."

Wherever purpose is stated:

- It must not add a feature, a specification, a mounting method or a
  connection the source does not state. The examples in this file show the
  form only; never carry a detail from an example into a real SOW.
- Write it for the person using the room, not for a technician.
- Do not open two neighbouring sentences the same way.

## Words that cause disputes

These words hide scope. Do not use them. Say the specific thing instead.

| Do not write | Write instead |
|---|---|
| as required, as needed, as necessary | the quantity, or who decides and when |
| etc., and so on, including but not limited to | the complete list |
| turnkey, complete system, fully functional | the items and functions being delivered |
| industry standard, best practice | the specific standard or method, or nothing |
| seamless, state of the art, cutting edge | what the user can actually do |
| all, any, every (about work to be done) | the count or the named locations |
| support, integrate with, work with (about another system) | the exact connection and who configures each end |
| minor, reasonable, typical | a number or a limit |

## Owner furnished and existing equipment

- "Existing" means already installed in the room. "Owner furnished" means
  the owner supplies an item that is new to the room. An item is one or the
  other, not both. If the source calls an item both ("existing owner
  furnished"), treat it as existing and confirm in the open questions.
- When the source says a new item replaces an old one, say so in the new
  item, including where the old one goes if the source says. Add a separate
  **Remove** item only when the source lists the removal on its own line.
- Write "owner furnished equipment (OFE)" the first time, then "OFE".
- Mark every OFE and every existing item wherever it appears, including in
  the Signals table.
- Only items `<Company>` supplies use "Furnish and install".

## Lists and style

- Scope items are numbered. Sub-items are lettered (a, b, c).
- Tables are used for Signals and Responsibilities. Everything else is
  paragraphs and lists.
- Use one name for one thing throughout. Do not switch between "touch panel"
  and "touch controller" for the same device.
- Capitalize proper names and sentence starts only: "ceiling array
  microphone", not "Ceiling Array Microphone".
- Plain punctuation: commas, periods and parentheses. No dashes used as
  punctuation, no exclamation marks.
- Direct and factual. No sales language.
