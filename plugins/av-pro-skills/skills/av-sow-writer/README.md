# av-sow-writer

Writes the scope of work (SOW) an AV integrator attaches to a proposal.

Give it a proposal or equipment list grouped by room, your company name and
the client. It returns:

- a project overview in plain language
- the scope room by room, in the proposal's own order, every item starting
  with a clear action label (Furnish and install, Install, Re-use, Relocate,
  Remove, Configure) and described without model numbers
- a signals table for rooms that need one
- a responsibilities table: who does the power, network, accounts and other
  surrounding work
- assumptions and exclusions
- a separate list of open questions for anything the source did not say

It will not invent quantities, specifications or responsibilities. What it
cannot find, it asks about. It can also check an existing SOW against the
same rules.

## What is in the folder

| File | Purpose |
|---|---|
| `SKILL.md` | The steps Claude follows |
| `references/outline.md` | Section order and what each section holds |
| `references/writing-rules.md` | Item form, action labels, words to avoid, style |
| `references/equipment-specs.md` | Which specifications to state for each kind of equipment |
| `references/responsibilities.md` | Topics and typical lines for responsibilities, assumptions and exclusions |
| `references/checklist.md` | The checks run on every draft |

## Sample

The company, client, manufacturers and model numbers below are made up.

### Input

```text
Write the scope of work for this proposal.

Company: Maple Fork AV
Client: Tannery Row Partners
Project: Second floor meeting room refresh, 40 Tannery Row. Two rooms. The
client wants both rooms to run Microsoft Teams the same way and wants laptop
sharing without hunting for cables.

Proposal, in order:

ROOM 201 - CONFERENCE ROOM (seats 12)

Displays and Mounts
- 1x Orvane CD-75U4, 75" commercial display, 3840x2160, 16:9, 16/7 rated, black. Replaces existing 55" display.
- 1x Halden TWM-80 tilting wall mount

Conferencing
- 1x Orvane RoomBar 500-T kit for Microsoft Teams Rooms: black video bar (4K camera with auto-framing, loudspeakers), mounts below display. Kit includes 10" black tabletop touch controller, PoE.

Video Sources and Distribution
- 1x Castlink WP-2C wireless presentation receiver with 2 USB-C transmitters
- Existing HDMI cable at table (client owned, stays)

Audio System
- 1x Sennet CA-24W ceiling array microphone, white, 24"x24" tile, Dante, built-in AEC
- 1x Sennet DSP-8D audio processor, 8 Dante in / 8 Dante out, AEC and mixing, behind display
- 4x Sennet C6-W 6.5" in-ceiling loudspeakers, white
- 1x Sennet PA-2P 2-channel PoE+ amplifier

ROOM 204 - HUDDLE ROOM (seats 4)

Displays and Mounts
- Existing 55" display stays (client owned)

Conferencing
- 1x Orvane RoomBar 200 all-in-one video bar, black, mounts on top of display
- Client provided PC behind display, client provided wireless keyboard and mouse

Video Sources and Distribution
- 1x Castlink WP-2C wireless presentation receiver with 2 USB-C transmitters

Notes from sales: client IT runs the network and will give us the ports.
Client's electrician is adding an outlet behind the new 75". Old 55" from 201
goes back to the client.
```

### Output

The output below is what the skill produced for that input, with the open
questions shortened for this page.

---

# Scope of Work

Tannery Row Partners, second floor meeting room refresh, 40 Tannery Row

## Project Overview

Tannery Row Partners is refreshing two meeting rooms on the second floor of 40 Tannery Row: a 12-seat conference room (Room 201) and a 4-seat huddle room (Room 204). The client wants both rooms to run Microsoft Teams meetings the same way, and wants people to share a laptop screen without hunting for cables.

In Room 201, people will hold Microsoft Teams Rooms meetings on a new 75-inch display with a video bar camera, ceiling microphone and ceiling loudspeakers, start them from a tabletop touch controller, and share a laptop wirelessly or over the existing table cable. In Room 204, people will join video meetings from the client's room computer using a new video bar on the existing 55-inch display, and share a laptop wirelessly.

## Scope by Room

### Room 201 - Conference Room

Purpose: Microsoft Teams Rooms meetings and laptop presentation for up to 12 people.

Maple Fork AV will:

#### Displays and Mounts

1. **Furnish and install** (1) black, 75-inch, 3840x2160, 16:9 commercial display rated for 16 hours a day, 7 days a week. Replaces the existing 55-inch display, which is returned to the client.
2. **Furnish and install** (1) tilting wall mount for the 75-inch display.

#### Conferencing

3. **Furnish and install** (1) Microsoft Teams Rooms video bar kit, made up of:
   - a. (1) black video bar with a 4K camera with auto-framing and built-in loudspeakers, mounted below the display. The camera keeps the people in the room framed without anyone adjusting it.
   - b. (1) black, 10-inch tabletop touch controller, powered over the network (Power over Ethernet, PoE).

#### Video Sources and Distribution

4. **Furnish and install** (1) wireless presentation receiver with (2) USB-C transmitters. A guest plugs a transmitter into a laptop to share its screen.
5. **Re-use** (1) existing HDMI cable at the table.

#### Audio System

6. **Furnish and install** (1) white, 24"x24" ceiling array microphone with built-in echo cancellation and Dante® network audio. It picks up the room without microphones on the table.
7. **Furnish and install** (1) audio processor with 8 Dante inputs and 8 Dante outputs, performing echo cancellation and mixing, mounted behind the display.
8. **Furnish and install** (4) white, 6.5-inch in-ceiling loudspeakers.
9. **Furnish and install** (1) 2-channel amplifier powered by PoE+.

#### Signals

| Signal | Kind | Direction | Status | Location or connection |
|---|---|---|---|---|
| Wireless presentation | Video | In | New | (2) USB-C transmitters to the receiver |
| Table HDMI | Video | In | Existing | Cable at table |
| Ceiling array microphone | Audio | In | New | Dante |
| In-ceiling loudspeakers | Audio | Out | New | Through the new amplifier |

### Room 204 - Huddle Room

Purpose: video meetings and laptop presentation for up to 4 people.

Maple Fork AV will:

#### Displays and Mounts

1. **Re-use** (1) existing 55-inch display in its current position.

#### Conferencing

2. **Furnish and install** (1) black all-in-one video bar, mounted on top of the display.
3. **Install** (1) owner furnished equipment (OFE) computer behind the display, with (1) OFE wireless keyboard and mouse.

#### Video Sources and Distribution

4. **Furnish and install** (1) wireless presentation receiver with (2) USB-C transmitters. A guest plugs a transmitter into a laptop to share its screen.

## Responsibilities

| Task | Responsible | Needed by |
|---|---|---|
| Power outlet behind the 75-inch display in Room 201 | Client's electrician | Before installation |
| Network switch ports for the AV devices in Rooms 201 and 204 | Client IT | Before installation |
| Computer, wireless keyboard and mouse for Room 204 (OFE) | Client | Before installation |
| Return of the existing 55-inch display from Room 201 to the client | Maple Fork AV | During installation |

## Assumptions and Exclusions

### Assumptions

1. The existing items that are re-used (the 55-inch display in Room 204 and the HDMI cable at the Room 201 table) are in working order. Faults found will be reported to the client.
2. The OFE computer, wireless keyboard and mouse for Room 204 will be delivered in working order before installation.
3. Work will take place during normal weekday working hours.
4. The Room 201 ceiling is accessible at the microphone and loudspeaker locations.
5. The equipment list may change after notice to proceed if a site visit finds different device locations or cable routes.

### Exclusions

1. Repair or replacement of OFE or existing equipment.
2. Installing, configuring or updating software on the Room 204 computer.
3. Electrical power and outlets, conduit and structural backing.
4. Patching and painting.
5. Network switches and network cabling outside the AV equipment locations.

---

**Open questions** (not part of the SOW)

1. Room 201: where do the wireless presentation receiver and the table HDMI cable connect (display, video bar or another input)?
2. Room 201: how do the video bar, audio processor and ceiling microphone connect to each other, and which loudspeakers play the far end of a call: the bar's own, the ceiling loudspeakers, or both?
3. Room 201 amplifier: power per channel, output type and mounting location are not stated.
4. Room 201: which devices need PoE, and at what wattage? Client IT needs this to provide the right ports.
5. Room 201: what should the touch controller do beyond starting meetings (volume, source selection)? A Controls list will be added once confirmed.
6. Room 204: the client wants both rooms to run Teams the same way, but Room 201 is a Teams Rooms kit and Room 204 is a computer with a video bar. Is that difference accepted, and who sets up Teams on the computer?
7. Room 204: what is built into the video bar, how does it connect to the computer, and how does a user switch between the computer and a laptop?
8. Both rooms: who provides network cable to each device, and who provides the Teams licenses and room accounts?
9. Both rooms: who provides power at the device locations other than the 75-inch display?
10. Are there access, badge or after-hours requirements, and is training wanted?

**Lines to review** (these came from the skill's typical lines, not from the proposal; keep or strike each one)

- Assumptions 1 to 5.
- Exclusions 1, 2, 4 and 5, and the conduit and backing part of exclusion 3.

---

## Notes

- Output is a drafting aid. Read every SOW against the proposal before it
  goes to a client.
- The skill writes scope only. Prices, payment terms, warranty terms and
  contract language stay in your proposal and contract.
- Dante® is a registered trademark of Audinate Pty Ltd. It is named here only
  to describe a network audio connection. This project is not affiliated
  with or endorsed by Audinate or any other manufacturer.
