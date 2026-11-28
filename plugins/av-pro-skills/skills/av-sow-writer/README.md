# av-sow-writer

Writes the scope of work (SOW) an AV integrator attaches to a proposal.

Give it a proposal or equipment list grouped by room, your company name and
the client. It returns:

- an executive summary in plain language
- for each room, in the proposal's own order: a short description a client
  can read straight through, then a numbered equipment and work list in
  which every item starts with a clear action label (Furnish and install,
  Install, Connect, Re-use, Relocate, Remove, Configure) and has no model
  numbers
- infrastructure considerations: what the rooms need from the building, and
  a table of who provides the power, network and other surrounding work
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
| `references/writing-rules.md` | How to write the narrative, item form, action labels, words to avoid |
| `references/equipment-specs.md` | Which specifications to state for each kind of equipment |
| `references/responsibilities.md` | Infrastructure topics, and typical lines for responsibilities, assumptions and exclusions |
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

The output below is based on what the skill produced for that input, edited
to match the current rules.

---

# Scope of Work

## Executive Summary

Tannery Row Partners is refreshing two meeting rooms on the second floor of 40 Tannery Row: Room 201, a conference room that seats twelve, and Room 204, a huddle room that seats four. When the work is finished, the client wants both rooms to run Microsoft Teams the same way, and wants people to be able to share a laptop without hunting for cables.

This scope of work is based on the Maple Fork AV proposal for the two rooms and on the notes from sales that accompany it. The scope covers the new equipment listed for each room, its installation, and the existing and client-provided items that will be re-used or installed. Each room is described below, followed by the building work the systems depend on and the assumptions and exclusions.

## System Descriptions

### Room 201 - Conference Room

**Description**

Room 201 is a conference room for up to twelve people and will be used for meetings and Microsoft Teams Rooms video calls. On the display wall, a new 75-inch display on a tilting wall mount will replace the existing 55-inch display, which goes back to the client. Below the new display, a Microsoft Teams Rooms video bar will be mounted. Its 4K camera frames the people in the room automatically, and it has built-in loudspeakers. A 10-inch tabletop touch controller comes in the same kit.

People will share a laptop without a cable by plugging in one of two USB-C wireless presentation transmitters. The existing HDMI cable at the table, which the client owns, will remain in place. A ceiling array microphone with built-in echo cancellation and four ceiling loudspeakers will be installed. Behind the display, an audio processor will handle echo cancellation and mixing. A two-channel amplifier, powered over the network, completes the audio equipment.

**Equipment and work**

Maple Fork AV will:

#### Displays and Mounts

1. **Furnish and install** (1) black, 75-inch, 3840x2160, 16:9 commercial display rated for 16 hours a day, 7 days a week. Replaces the existing 55-inch display, which goes back to the client.
2. **Furnish and install** (1) tilting wall mount for the 75-inch display.

#### Conferencing

3. **Furnish and install** (1) Microsoft Teams Rooms video bar kit, consisting of:
   - a. black video bar with a 4K camera with automatic framing and built-in loudspeakers, mounted below the display.
   - b. black, 10-inch tabletop touch controller, powered by Power over Ethernet (PoE).

#### Video Sources and Distribution

4. **Furnish and install** (1) wireless presentation receiver with (2) USB-C transmitters.
5. **Re-use** (1) existing, client-owned HDMI cable at the table.

#### Audio System

6. **Furnish and install** (1) white, 24"x24" ceiling tile array microphone with built-in echo cancellation and Dante network audio.
7. **Furnish and install** (1) audio processor with 8 Dante network audio inputs and 8 Dante network audio outputs, performing echo cancellation and mixing, behind the display.
8. **Furnish and install** (4) white, 6.5-inch in-ceiling loudspeakers.
9. **Furnish and install** (1) 2-channel amplifier powered by PoE+ (the higher-power version of PoE).

### Room 204 - Huddle Room

**Description**

Room 204 is a huddle room for up to four people and will be used for small meetings and calls. The existing 55-inch display, which the client owns, will stay in place, and a new all-in-one video bar will be mounted on top of it. Behind the display, Maple Fork AV will install a computer supplied by the client, which people will use with a wireless keyboard and mouse that the client also provides. To share a laptop without a cable, people will plug in one of two USB-C wireless presentation transmitters.

**Equipment and work**

Maple Fork AV will:

#### Displays and Mounts

1. **Re-use** (1) existing, client-owned 55-inch display.

#### Conferencing

2. **Furnish and install** (1) black all-in-one video bar, mounted on top of the display.
3. **Install** (1) owner furnished equipment (OFE) computer behind the display, with an OFE wireless keyboard and mouse.

#### Video Sources and Distribution

4. **Furnish and install** (1) wireless presentation receiver with (2) USB-C transmitters.

## Infrastructure Considerations

The new 75-inch display in Room 201 needs a power outlet behind it, which the client's electrician will add. In the same room, the touch controller is powered by Power over Ethernet (PoE), meaning it takes its power through its network cable, and the amplifier is powered the same way using PoE+.

The client's IT team runs the network and will provide the network switch ports for the AV equipment.

**Responsibilities**

| Task | Responsible | Needed by |
|---|---|---|
| Add a power outlet behind the new 75-inch display in Room 201 | Client's electrician | Before the display is installed |
| Provide network switch ports for the AV equipment | Client IT | |
| Supply the OFE computer, wireless keyboard and mouse for Room 204 | Client | Before installation |

## Assumptions and Exclusions

**Assumptions**

1. Existing equipment that is re-used (the 55-inch display in Room 204 and the HDMI cable in Room 201) is in working order. Faults found will be reported to the client.
2. Owner furnished equipment will be delivered in working order before installation.
3. Work will take place during normal weekday working hours.
4. Ceilings at device locations in Room 201 are accessible.

**Exclusions**

1. Repair or replacement of owner furnished or existing equipment.
2. Installing, configuring or updating software on client computers.
3. Electrical power, conduit and structural backing.
4. Patching and painting.
5. Network switches and network cabling outside the AV equipment locations.

---

**Open questions**

These are not part of the SOW. Each answer could change the scope, the price or who does the work.

1. **Room 204 and Microsoft Teams.** The client wants both rooms to run Teams the same way, but the proposal names Microsoft Teams Rooms only for Room 201. For Room 204 it lists a video bar with no platform stated and a client computer. Is Room 204 meant to be a Teams Rooms room? If so, what platform does the video bar run, is the client computer a Teams Rooms computer, and does Room 204 need a touch controller like Room 201?
2. **Room 204 video bar.** What is built into the video bar (camera, microphones, loudspeakers), and what is its field of view? How do the video bar and the client computer connect to each other and to the display?
3. **Wireless presentation receivers.** In each room, what does the receiver connect to (the display, the video bar or the computer), and where is it mounted?
4. **Existing HDMI cable in Room 201.** What does the cable at the table connect to at its other end, and should it connect to the new system?
5. **Room 201 audio.** Which loudspeakers will carry call audio, the video bar's or the four ceiling loudspeakers? How do the ceiling microphone, audio processor, amplifier and video bar connect? Where does the amplifier mount, and what are its power per channel and output type and the loudspeakers' power or tap setting?
6. **Network.** How many ports are needed, and do they need PoE or PoE+ at a stated wattage? Who runs network cable from the client's switch to each device location, and who sets the network addresses and network segments for the AV devices, including the Dante network audio devices?
7. **Teams licenses and accounts.** Who provides the Microsoft Teams Rooms licenses and room accounts, and who signs the room systems in?
8. **Setup and programming.** The proposal lists no configuration work. Is Maple Fork AV setting up the audio processor, the Teams Rooms system and the wireless presentation receivers, and is any training or handover included?
9. **Returning the 55-inch display from Room 201.** Who takes it down, when, and where in the building should it go?

**Lines to review**

These assumptions and exclusions came from the standard typical lines, not from the proposal or the sales notes. Keep or strike each one.

- Assumptions 1, 2, 3 and 4.
- Exclusions 1, 2, 3, 4 and 5. Exclusion 3 also covers the wall backing for the 75-inch display mount, exclusion 4 covers patching and painting where the 55-inch display comes off the wall, and exclusion 2 matters if the Room 204 computer needs Teams software.

---

## Notes

- Output is a drafting aid. Read every SOW against the proposal before it
  goes to a client.
- The skill writes scope only. Prices, payment terms, warranty terms and
  contract language stay in your proposal and contract.