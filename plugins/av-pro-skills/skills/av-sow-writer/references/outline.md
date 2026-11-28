# SOW outline

Sections appear in this order. Optional sections are left out entirely when
they do not apply; never include an empty heading.

```text
Scope of Work
  Executive Summary
  Project-Wide Standards             (optional)
  System Descriptions
    <Room or location 1, named as in the source>
      Description                    (narrative paragraphs)
      Equipment and work             (numbered list under the source's subsections)
      Signals table                  (only when the user asks for one)
      Controls list                  (only when functions are stated)
    <Room or location 2>
      ...
  Options                            (optional)
  Service and Support                (optional)
  Infrastructure Considerations
  Assumptions and Exclusions
```

Heading levels in Markdown are fixed: `# Scope of Work`, `##` for the main
sections, `###` for each room, `####` for each of the source's subsections
inside a room's Equipment and work list. A project title line under the
first heading is plain bold text, not a heading. Subsection names are always
real headings, never italic or bold text.

The document works on two levels. The Executive Summary and each room's
Description are prose a client can read straight through to understand what
they are getting. Each room's Equipment and work list is the precise record
that can be checked against the proposal line by line.

## Executive Summary

Two to four short paragraphs covering the four jobs below, in this order.
Leave a job out if the source gives nothing for it. When a job needs only
one sentence, join it to the paragraph before or after it; do not leave a
string of one-sentence paragraphs.

1. **The project.** Who the client is, where the work is, which rooms are
   involved and what they are used for.
2. **The goal.** What the client wants to be able to do when the work is
   finished, in the client's own terms.
3. **The basis.** What this scope of work is based on: the proposal (with
   its number, revision or date if given), site visits and discussions with
   the client, as far as the source says.
4. **What is included and what comes next.** In a sentence or two, what the
   scope covers (equipment, installation, the rooms) and any next step the
   source states, such as a site survey or a layout approval.

No equipment lists, signal lists or specifications here. A screen size or a
platform name is as detailed as it gets.

For more than about six rooms, add a short table after paragraph 2: Room,
What changes.

## Project-Wide Standards (optional)

Use when rooms share equipment (a central rack, networked video or audio
between rooms) or when roughly ten or more rooms are built to a common
design. A numbered list of the decisions that apply everywhere, such as the
conferencing platform, how video and audio are distributed, how rooms are
controlled, and how devices connect to the network. Each room can then refer
back to it instead of repeating it.

## System Descriptions

The core of the document. One heading per room or location, in the exact
order of the source. Each room has the parts below, in this order.

### 1. Description

Plain prose that walks the reader through the finished room, so that
someone who has never seen the proposal can picture it and knows what each
part is for.

Match the length to the room. A small room (up to about ten items) gets one
paragraph, and a medium room two or three. A large room, or one whose
equipment is spread over several places (a chamber plus a control room and
an operator desk, for example), gets one short paragraph for each area or
each system group, as many as it takes. Every paragraph stays at two to five
sentences of ordinary length. Never pack a long list of devices into one
sentence to keep the paragraph count down; add a paragraph.

- Open with one sentence on what the room is and what it will be used for.
- Then move through the room by place: the display wall or front of the
  room, the table or seating, the ceiling, the rear or side walls, and where
  the equipment is housed. Use only locations the source states. Where the
  source gives no location for an item, describe it by what it does and do
  not place it.
- For each element say what it is and what it is for, in the same sentence:
  "A ceiling microphone will pick up people at the table for calls."
- Say what is new, what is existing and stays, and what the client provides.
- Mention every significant item. Mounts, cables, power supplies, rack
  hardware and accessories do not need a mention.
- State what the room will be used for only as the source or the user
  states it. Do not work out the room's uses from the equipment list.
- Write in the future tense: "will be mounted", "will provide".

The Description explains. It does not add. It must not state a
specification, a quantity, a connection, a signal path or a capability that
is not in the source.

Prose is where guesses slip in, because a sentence reads better when it
links things together. Do not link them. Describe each device on its own,
by what the source says it is and does:

| Do not write | Write |
|---|---|
| "an amplifier will power the four ceiling loudspeakers" | "Four ceiling loudspeakers and a two-channel amplifier will be installed." |
| "the processor will mix the microphone audio" | "An audio processor behind the display will handle echo cancellation and mixing." |
| "the receiver sends the laptop's picture to the display" | "People will share a laptop by plugging in a wireless transmitter." |
| "the touch controller will sit on the table to run the Teams system" | "A 10-inch tabletop touch controller is part of the Teams Rooms kit." |

Never say that one device drives, feeds, powers, controls, connects to or
sends anything to another unless the source says so. Never speculate
("may", "probably", "is likely to") anywhere in the SOW; a possibility
belongs in the open questions. If the client wants something the equipment list does
not clearly deliver (for example two rooms that work the same way when their
equipment differs), describe what each room receives and raise the
difference in the open questions; do not write that the room "runs" or
"joins" a platform the source does not give it.

### 2. Equipment and work

Under the bold label "**Equipment and work**", a numbered list of
everything the company supplies, installs, re-uses, moves or removes in the
room, written to the item form in `writing-rules.md`.

- Group the items under the source's own subsection names, in the source's
  order, as headings. If the source has no subsections, one list.
- A cable schedule, and any sheet of bulk cable, connectors or installation
  materials, each become one item at the end of the list, under a heading
  named for the sheet (see "Cable and materials" in `writing-rules.md`).
  They are never listed line by line.
- One source line, one item. Item numbers run continuously through the room
  (they do not restart at each subsection), so any item can be cited as
  "Room 201, item 6".
- Items state what the thing is. What it is for was said in the Description
  and is not repeated here.

### 3. Signals (only on request)

Not a standard part of a room. Include it only when the user asks for a
signals table or an input and output list. Do not add one because the
source happens to contain a cable schedule or a signal flow drawing, and do
not raise it as an open question. When the user asks, build it only from
what the source states, under the bold label "**Signals**":

| Signal | Kind | Direction | Status | Location |
|---|---|---|---|---|
| Table HDMI | Video | In | Existing | At the table |

Kind is Video or Audio. Direction is In or Out. Status is New, Existing or
OFE (owner furnished equipment). Location is where the source or destination
physically is, or "Not stated". The table lists what goes in and what comes
out. It never says which device a signal feeds or passes through unless the
source says so in those terms.

### 4. Controls (optional)

Include only when the source or the user states what the control panel or
keypad does. Under the bold label "**Controls**", a lettered list of what a
user can do from it. If the source names a panel but not its functions,
leave the list out and ask in the open questions.

The only headings inside a room are the source's own subsections.
"Equipment and work", "Signals" and "Controls" are bold labels.

A single-room project uses the same structure under one room heading.

## Options (optional)

Include when the source prices an alternate or add-on. One numbered entry per
option, each stating:

a. what it changes, citing the room and item number it replaces or adds to
b. what stays the same
c. the changed items, written in item form

## Service and Support (optional)

Include only when the source includes a service plan or support terms.
Numbered items restating what the source gives: what is covered, how often
visits happen, and how fast the response is. Add nothing the source does not
state.

## Infrastructure Considerations

What the rooms need from the building and from other people for the AV
systems to be installed and to work. Build it from `responsibilities.md`.
Two parts:

1. **Narrative.** One or two short paragraphs, or a short paragraph per
   topic, covering the topics that apply and that the source gives
   information on: power, network, cable pathways, wall and ceiling
   structure, furniture and millwork, and room conditions that affect the
   result (lighting on faces for video calls, room noise and echo for audio
   calls, heat from equipment). State needs as needs: "The 75-inch display
   needs a power outlet behind it." Give a figure (watts, heat, weight,
   port count) only when the source gives it.
2. **Responsibilities table.** Who does each task.

   | Task | Responsible | Needed by |
   |---|---|---|

## Assumptions and Exclusions

Two numbered lists, built from `responsibilities.md`:

- **Assumptions.** Conditions the scope and price depend on.
- **Exclusions.** Work and items that are not included.
