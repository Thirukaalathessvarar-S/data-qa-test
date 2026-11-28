# data-qa-test — Claude skill

A Claude Code skill that runs semantic data and form QA across the **frontend and the backend**,
and checks with a human on **every field** before changing anything.

It was made because an admin "Add product" form saved products with **stock 0**, and no layer
(not the input, the client schema, the API or the database) stopped it.

## What it does
1. **Discover.** Maps every form, payload, API endpoint and model field, end to end.
2. **Think semantically.** Works out what a valid value is from what the field means:
   stock is a whole number of at least 1, price is above 0, an email is an email, and so on.
3. **Gap analysis and probes.** Checks which layers enforce the rule, then proves each gap by
   sending bad values to the API and through the UI. It probes only local or test hosts, tags
   every record it creates and deletes them afterwards.
4. **Human in the loop, one field at a time.** For each field it proposes a rule set (data
   type, required, min/max, format and so on) and waits for you to approve it, choose an
   alternative, skip the field or type your own rule. You can answer from the Claude mobile app.
5. **Apply.** Puts each approved rule into the frontend and the backend (and DB or types).
6. **Re-test and report.** Runs the same bad values again and writes a before/after report.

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
- `reference/stack-detection.md`: where validation lives in common stacks
- `templates/report.md`: the final report layout
