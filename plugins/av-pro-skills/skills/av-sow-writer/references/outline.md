# SOW outline

Sections appear in this order. Optional sections are left out entirely when
they do not apply; never include an empty heading.

```text
Scope of Work
  Project Overview
  Project-Wide Standards             (optional)
  Scope by Room
    <Room or location 1, named as in the source>
      Purpose
      <Subsection, named as in the source>
      ...
      Signals                        (when the room needs it)
      Controls                       (when the room needs it)
    <Room or location 2>
      ...
  Options                            (optional)
  Service and Support                (optional)
  Responsibilities
  Assumptions and Exclusions
```

## Project Overview

Two short paragraphs a non-technical client can read in a minute.

1. **The situation.** Who the client is, where the work is, what the rooms
   are used for and what the client wants to be able to do afterwards.
2. **The result.** Room by room, one sentence each on what people will be
   able to do when the work is finished. Name the main equipment in plain
   words. No signal lists, no specifications beyond a screen size.

For more than about six rooms, replace paragraph 2 with a table: Room, What
changes, What people can do afterwards.

## Project-Wide Standards (optional)

Use when rooms share equipment (a central rack, networked video or audio
between rooms) or when roughly ten or more rooms are built to a common
design. A numbered list of the decisions that apply everywhere, such as the
conferencing platform, how video and audio are distributed, how rooms are
controlled, and how devices connect to the network. Each room can then refer
back to it instead of repeating it.

## Scope by Room

The core of the document. One heading per room or location, in the exact
order of the source.

Each room has, in this order:

1. **Purpose.** One sentence starting "Purpose:" that says what the room is
   for once the work is done.
2. **Scope items.** Grouped under the source's own subsection names, in the
   source's order. If the source has no subsections, one list for the room.
   Each item is written to the item form in `writing-rules.md`. Item numbers
   run continuously through the room (they do not restart at each
   subsection), so any item can be cited as "Room 201, item 6".
3. **Signals** (only for a room with more than one video source, a video
   switcher or an audio processor). A table:

   | Signal | Kind | Direction | Status | Location or connection |
   |---|---|---|---|---|
   | Table HDMI | Video | In | Existing, OFE | Cable at table |

   Kind is Video or Audio. Direction is In or Out. Status is New, Existing
   or OFE (owner furnished equipment). List only signals the source states.
   A signal path the source leaves unclear goes in the open questions.
4. **Controls** (only for a room with a control panel or keypad). A lettered
   list of what a user can do from it. List only functions the source states
   or the user confirms. If the source names a panel but not what it does,
   leave the list out and ask in the open questions.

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

## Responsibilities

A table of the work around the AV scope that someone must do, and who does
it. Build it from `responsibilities.md`.

| Task | Responsible | Needed by |
|---|---|---|

## Assumptions and Exclusions

Two numbered lists, built from `responsibilities.md`:

- **Assumptions.** Conditions the scope and price depend on.
- **Exclusions.** Work that is not included.
