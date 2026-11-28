# data-qa-test — Claude skill

A Claude Code skill that runs semantic data and form QA across the **frontend and the backend**,
and checks with a human on **every field** before changing anything.

It was made because an admin "Add product" form saved products with **stock 0**, and no layer
(not the input, the client schema, the API or the database) stopped it.

## What it does
0. **Scope and access.** Finds the frontend and the backend, checks that both are running,
   and gets test credentials for admin endpoints.
1. **Discover every data point.** Create and edit forms, values sent without a form (cart
   quantity, status dropdowns), API bodies, params, nested objects and model fields. The
   numbered inventory sets how many questions you will be asked.
2. **Think semantically.** Works out what a valid value is from what the field means and how
   the code uses it: stock is a whole number of at least 1, price is above 0, an email is an
   email, a quantity can't exceed stock, and so on.
3. **Gap analysis and probes.** Checks which layers enforce the rule, then proves each gap by
   sending bad values to the API and through the UI. It also counts existing records that
   already break the rule. It probes only local or test hosts, tags every record it creates
   and deletes them afterwards.
4. **Human in the loop, every field, one at a time.** For each field it shows a decision card:
   data type, required, min, max, step, length, format, enum, unique, create vs edit, and the
   layers it will change. You approve it, choose an alternative, skip the field or type your
   own rule. Fields that are already correct are shown too, so you confirm every data point.
   You can answer from the Claude mobile app.
5. **Apply.** Puts each approved rule into the frontend and the backend (and DB or types),
   following the project's own style skill or guide.
6. **Re-test and report.** Runs the same bad values again on create and edit, and writes a
   before/after report.

## Install
Copy the folder into your Claude skills directory:

```bash
git clone https://github.com/Thirukaalathessvarar-S/data-qa-test.git ~/.claude/skills/data-qa-test
```

Then, in Claude Code, say something like `run data-qa-test on this project` or
`/data-qa-test`.

## Files
- `SKILL.md`: the workflow
- `reference/semantic-rules.md`: rule heuristics by field meaning
- `reference/probe-values.md`: bad and edge values for each data type, plus how to probe them
- `reference/stack-detection.md`: where validation lives in common stacks, and why bad data
  still gets saved
- `templates/decision-card.md`: the exact question format for each field
- `templates/report.md`: the final report layout

## Changelog
- **v2:** every field gets its own decision card (already-correct fields too); covers edit
  forms, non-form payloads, nested data and existing bad records; Phase 0 for access and
  style; count check between inventory and questions.
- **v1:** first version.
