# Infrastructure, responsibilities, assumptions and exclusions

These closing parts record the work around the AV scope: what the rooms need
from the building, who provides it, what the scope depends on, and what is
not included. `<Company>` is the company short name.

## Infrastructure Considerations narrative

A few short paragraphs, in prose, on what the AV systems need from the
building and from others. Write one paragraph per topic that applies, in
this order, and skip the rest:

1. **Power.** Where power is needed, and which devices are powered over the
   network instead.
2. **Network.** That devices connect to the client's network, and what the
   AV systems need from it as far as the source says.
3. **Pathways and structure.** Cable routes, ceiling access, and walls or
   ceilings that carry mounted equipment.
4. **Furniture and millwork.** Equipment housed in or on client furniture.
5. **Room conditions.** Lighting, room noise, echo or heat, only when the
   source raises them or the equipment makes them matter (a camera in a
   room with a window wall behind the table, for example, when the source
   says so).

Write only what the source states. State each need as a need and name who
meets it: "The new display needs a power outlet behind it, which the
client's electrician will add." A need the source does not mention (power
for the other devices, wall backing, cable routes) does not go in this
narrative, however obvious it seems; it goes in the open questions. Do not
describe how devices connect to each other here either. Give a figure
(watts, heat, weight, port count) only when the source gives it. This
narrative and the table below must agree, and the table has a row only for
a task the source assigns to someone.

A need with no named owner is raised once: as an open question, or, when a
typical exclusion already covers it, under "Lines to review". Not both.

## Responsibilities table

Go through every topic below. A topic gets a row when it applies to this
project and the source or the user says who is responsible. A topic that
applies but has no stated owner goes in the open questions; never assign it
by guesswork. Leave out topics that do not apply.

Read what the source assigns narrowly. "Client IT will give us the ports"
assigns switch ports to Client IT. It does not assign network addresses,
network cabling, licenses or accounts; those are still unassigned.

Columns: **Task** (one task per row, specific to this project),
**Responsible** (`<Company>`, Client, Client IT, Electrician, or the named
trade), **Needed by** (for example "before installation", "before equipment
is ordered"). Fill in Needed by only when the source or the user gives the
timing, or when the task plainly has to come first, such as power at a
display before the display is installed. Otherwise leave it blank. Do not
invent dates.

| Topic | Applies when | Typical task wording |
|---|---|---|
| Electrical power | A new powered device or a new device location | Power outlet at each display, rack and powered device location |
| Pathways | Cable passes through walls, floors or closed ceilings | Conduit, floor boxes and cable pathways between named locations |
| Wall and ceiling structure | Anything is wall or ceiling mounted | Backing or structure able to carry the mounted equipment |
| Patching and painting | An existing device is removed or moved | Patch and paint surfaces exposed by removed equipment |
| Network cabling | Devices connect to the client's network | Network cable from the client's switch to each device location |
| Switch ports and network power | Networked or network-powered devices | Switch ports, with Power over Ethernet at the wattage each device needs |
| Network setup | Any networked system | Network addresses, network segments and traffic rules for the AV devices |
| Security review | The client approves devices or restricts remote access | Security requirements shared before equipment is ordered |
| Conferencing accounts | Rooms run a conferencing platform | Platform licenses and room accounts; signing the room systems in |
| Telephone service | A phone line or voice-over-IP connection is in scope | Line or voice service details and credentials |
| Rack space and furniture | Equipment goes in client racks, credenzas or millwork | Rack space, ventilation and furniture openings |
| Control layout approval | Custom control programming or touch panel layouts | Review and approval of the touch panel layout |
| Removal and disposal | Old equipment comes out | Removal of named equipment; disposal or return to the client |
| Site access | Occupied, secure or after-hours sites | Access, escorts, badges and agreed working hours |
| Other trades | Other work must finish before AV can start | The named work, complete before installation |
| Training and handover | Training or documentation is in scope | Number of training sessions; documents handed over |

## Assumptions

Conditions the scope and price depend on. Include a line when it is true of
this project. Typical lines:

1. Existing equipment that is re-used is in working order. Faults found will
   be reported to the client.
2. Owner furnished equipment will be delivered in working order before
   installation.
3. Work will take place during normal weekday working hours.
4. Ceilings at device locations are accessible.
5. The equipment list may change after notice to proceed if a site visit
   finds different device locations or cable routes.

## Exclusions

Work that is not part of the scope. Include a line only when it is relevant
to this project's rooms and equipment. Typical lines:

1. Repair or replacement of owner furnished or existing equipment.
2. Installing, configuring or updating software on client computers.
3. Electrical power, conduit and structural backing.
4. Patching and painting.
5. Network switches and network cabling outside the AV equipment locations.
6. Changes to the touch panel layout after it has been approved.

An exclusion must not contradict the Responsibilities table or a scope item.
If `<Company>` is doing the patching, it is not an exclusion.

Raise each gap once. If a typical exclusion covers work nobody has been
assigned (for example patching and painting), include the exclusion and list
it under "Lines to review". Do not also ask about it in the open questions.

## Lines that came from this file

Assumptions and exclusions taken from the typical lines above, and not from
the source or the user, are the company's commercial position, and the user
may not want them. After the SOW, tell the user which lines those are so
they can keep or strike them.
