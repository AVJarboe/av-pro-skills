---
name: av-sow-writer
description: Writes an audiovisual (AV) scope of work from a bill of materials, proposal or equipment list. Produces an executive summary, a plain-language description of each room followed by a numbered equipment and work list with no model numbers, infrastructure considerations with a responsibilities table, and assumptions and exclusions. Use when someone asks for an AV scope of work, SOW, system description or scope narrative for an AV integration project, or wants an existing AV SOW rewritten or checked.
---

# AV scope of work writer

Write the scope of work (SOW) an AV integrator attaches to a proposal.
The scope is written from the bill of materials: every room, item and
quantity in the SOW comes from it. A proposal or plain equipment list is
treated the same way. Below, "the source" means that bill of materials
and any notes the user gives with it.

The SOW has two readers. A client reads the prose (the executive summary and
the description of each room) to understand what they are getting. A
reviewer checks each room's numbered list against the bill of materials line
by line. Both parts use plain language, no model numbers and no vague scope
words.

The SOW is written in the user's own company name and for their real client
and project. Use the names they give you.

## The one rule

Write what the source says. If the source does not say it, leave it out.
Never invent a quantity, size, color, specification, connection or
responsibility, and never guess to fill a gap. Where the source contradicts
itself, use the stated quantity and leave the conflicting detail out. A
shorter SOW that is all true is the goal.

## Step 1: Read the bill of materials

Read all of it, including every sheet of a workbook. Take from it:

- the client, the site and the project name
- the rooms or locations, in the order given, and the groups inside each
  (the source's own subsection or system names)
- every line: quantity, what the item is, where it goes, and whether the
  company supplies it, the owner supplies it, or it is existing
- any notes on who does the surrounding work (power, network, pathways)
- whether drawings, a budget or other documents go out with the SOW, and
  any next step, if the user or the source says so

A source for one large room grouped by system (video, audio, control) is one
room with those groups as its subsections.

Ask the user a question only in two cases: no company name was given (ask
for the short name that goes in "`<Company>` will:"), or there is no
equipment list at all. Otherwise do not ask; write.

## Step 2: Write

Follow `references/outline.md` for the sections and their order, and
`references/writing-rules.md` for how to write the prose and the list items.
Use `references/equipment-specs.md` for which specifications to state when
the source gives them, and `references/responsibilities.md` for the closing
sections.

For each room, write the Equipment and work list first, straight from the
bill of materials. Then write the room's Description from that list, so the
prose cannot contain anything the list does not. Signal or input and output
lists are not part of a room unless the user asks for one.

The SOW describes scope. Leave prices, payment terms, warranty terms and
contract language to the proposal and the contract.

## Step 3: Check and deliver

Run `references/checklist.md` against the draft and fix what fails. Then
deliver the SOW in Markdown, and nothing after it except one line telling
the user that the assumptions and exclusions are standard lines to edit to
suit the job. If the user wants a Word file or PDF, produce the Markdown
first, then convert it.

Do not add a list of open questions, missing information or review notes.
If the user asks what the source left out, answer then.

If the user gives you an existing SOW to check instead of a source to write
from, run the checklist against it, report each failed line with the sentence
that fails, and offer a corrected version.
