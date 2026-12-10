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