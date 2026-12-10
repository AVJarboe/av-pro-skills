# av-sow-writer

Writes the scope of work (SOW) an AV integrator attaches to a proposal.

Give it a bill of materials (or a proposal or equipment list) and your
company name. It writes the scope from the bill of materials and returns:

- a short executive summary: the client and project, the areas included,
  who prepared it, what goes out with it and next steps
- for each room, in the proposal's own order: a short description a client
  can read straight through, then a numbered equipment and work list in
  which every item starts with a clear action label (Furnish and install,
  Install, Connect, Re-use, Relocate, Remove, Configure) and has no model
  numbers (a signals list is added only if you ask for one)
- infrastructure considerations: what the rooms need from the building, and
  a table of who provides the power, network and other surrounding work
- assumptions and exclusions

It writes what the source says and leaves out what it does not. It will not
invent quantities, specifications, connections or responsibilities. It can
also check an existing SOW against the same rules.

## Sample

A short example. The company, client, address and part numbers are made up.

Input:

````markdown
Write the SOW for this. We're Example AV. Drawings go out with it.

Bill of materials: Sample Clinic, 100 Example Street, Huddle Room Refresh

HUD 101 - HUDDLE ROOM (4 SEATS)

| Qty | Part # | Description | Location | Notes |
|---|---|---|---|---|
| 1 | XD-55U | 55" 4K commercial display, black | Wall | Replaces existing 43" display, return to client |
| 1 | XM-55F | Fixed wall mount | Wall | |
| 1 | XB-200 | Small-room video bar, black: camera, microphones, speakers (USB) | Below display | |
| 1 | XW-R1 | Wireless presentation receiver | Behind display | |
| 1 | XW-B2 | USB-C transmitter buttons (pair) | Table | |
| 1 | | Existing table connectivity box (HDMI/USB-C) | Table | Integrate only |

Notes
- Power at the display by Sample Clinic's electrician before install.
- Sample Clinic IT to provide 2 PoE switch ports.
- Guests must be able to share without joining the Sample Clinic network.
````

Output:

````markdown
# Scope of Work

**Sample Clinic, 100 Example Street, Huddle Room Refresh**

## Executive Summary

Sample Clinic is refreshing one huddle room at 100 Example Street.

This scope covers HUD 101 - Huddle Room, which gets a 55-inch display, a
video bar and wireless laptop sharing.

Example AV prepared this scope of work from the project's bill of materials.

Drawings are included with this scope of work.

## System Descriptions

### HUD 101 - Huddle Room

**Description**

HUD 101 is a huddle room with four seats. A 55-inch display for showing
shared content will be mounted on the wall in place of the existing 43-inch
display, which will be returned to the client. A video bar with a camera,
microphones and loudspeakers built in will be installed below the display
for video calls. A wireless presentation receiver behind the display and a
pair of transmitters at the table will let people share a laptop, and guests
will be able to share without joining the Sample Clinic network. The
existing table connectivity box will remain, and Example AV will connect it.

**Equipment and work**

Example AV will:

1. **Furnish and install** (1) black, 55-inch, 4K commercial display on the wall. Replaces the existing 43-inch display, which will be returned to the client.
2. **Furnish and install** (1) fixed wall mount on the wall.
3. **Furnish and install** (1) black small-room video bar with a built-in camera, microphones and loudspeakers and a USB connection, below the display.
4. **Furnish and install** (1) wireless presentation receiver behind the display.
5. **Furnish and install** (1) pair of USB-C wireless presentation transmitters at the table.
6. **Connect** (1) existing table connectivity box with HDMI and USB-C, at the table.

## Infrastructure Considerations

The display location needs power, which Sample Clinic's electrician will
provide before installation.

HUD 101 needs 2 switch ports with Power over Ethernet, which Sample Clinic
IT will provide.

| Task | Responsible | Needed by |
|---|---|---|
| Power at the display location | Sample Clinic's electrician | Before installation |
| 2 Power over Ethernet switch ports | Sample Clinic IT | |

## Assumptions and Exclusions

**Assumptions**

1. Existing equipment that is re-used is in working order. Faults found will be reported to the client.
2. Work will take place during normal weekday working hours.
3. The equipment list will be revised if a site visit after notice to proceed finds different device locations or cable routes.

**Exclusions**

1. Repair or replacement of owner furnished or existing equipment.
2. Installing, configuring or updating software on client computers.
3. Electrical power, conduit and structural backing.
4. Patching and painting.
5. Network switches and network cabling outside the AV equipment locations.

The assumptions and exclusions are standard lines; edit them to suit the job.
````

## What is in the folder

| File | Purpose |
|---|---|
| `SKILL.md` | The steps Claude follows |
| `references/outline.md` | Section order and what each section holds |
| `references/writing-rules.md` | How to write the narrative, item form, action labels, words to avoid |
| `references/equipment-specs.md` | Which specifications to state for each kind of equipment |
| `references/responsibilities.md` | Infrastructure topics, and typical lines for responsibilities, assumptions and exclusions |
| `references/checklist.md` | The checks run on every draft |

## Notes

- Output is a drafting aid. Read every SOW against the proposal before it
  goes to a client.
- The skill writes scope only. Prices, payment terms, warranty terms and
  contract language stay in your proposal and contract.