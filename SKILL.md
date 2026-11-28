---
name: data-qa-test
description: Semantic data & form QA across frontend AND backend. Finds every form, input, API payload, query/param and stored model field (create AND edit, nested objects, non-form data like cart quantity or order status), reasons about what each value MEANS (stock can't be 0 or negative on create, price must be > 0, email must be an email, quantity must be an integer...), compares that with what is actually enforced in the UI, client schema, payload type, API and database, probes the gaps against the running app, then stops at a human-in-the-loop checkpoint for EVERY field with a decision card (data type, required, min, max, step, length, format, enum, unique...) so the human approves, changes or skips it before anything is changed. Use when the user says "data qa", "data_qa_test", "data-qa-test", "test my forms", "validate all fields", "form validation audit", "the form accepts bad data", "stock 0 is accepted", "add min/required/type validation", or reports that invalid data got saved.
---

# data-qa-test

Goal: no field in the app may accept a value that makes no sense for what it represents.
The bug class this skill exists for: an admin "Add product" form saves a product with
`stock: 0` (or `-5`, or `"abc"`, or empty) because nothing (not the input, the client schema,
the API or the DB) says otherwise.

The skill tests **semantically**: it decides rules from what a field *means* in this domain
and how the code uses it, not only from its declared type. It never changes code on its own
judgment. Every field goes through the human first, **one field at a time**, and the human
sees the full decision (type, required, min, max ...) before saying yes.

Read these as you need them:
- `reference/semantic-rules.md`: field meaning → rule heuristics.
- `reference/probe-values.md`: boundary and hostile values per data type, how to probe.
- `reference/stack-detection.md`: where validation lives in common stacks, and the usual
  "it saved anyway" causes.
- `templates/decision-card.md`: the exact HIL question format (Phase 4).
- `templates/report.md`: the final report layout.

---

## Phase 0: Scope and access

1. **Frontend and backend.** Find both. The backend may be in the same repo, a sibling
   folder (`../*_backend`, `server/`, `api/`) or another repo. If you cannot find it, ask the
   human for the path. If the backend is a mock (`json-server`), record that **there is no
   server-side validation at all**; that is itself a finding.
2. **Running app.** Check whether the frontend dev server and the API are running (ports from
   `package.json`, `.env`, `vite.config`, `main.ts`). Start them if needed, using the
   project's own scripts. Note the API base URL.
3. **Auth for probes.** Admin or user endpoints need a token. Use test accounts from the
   project's seed / fixture / example-config files, or ask the human for test credentials.
   Never use real personal accounts or passwords for other services.
4. **Style.** If the project has a style skill or guide (for example `digital-copy`, a
   CLAUDE.md, a lint config), load it now; Phase 5 must follow it.

## Phase 1: Discover every data point (read-only)

Do not edit anything in this phase. "Every" means every field that can carry user or admin
data into storage, not only visible forms:

- **Forms:** create and edit forms (they often differ), multi-step forms, modals, filters
  that are saved, file uploads.
- **Non-form payloads:** values the UI sends without a form (cart quantity +/−, status
  dropdowns, toggles, ratings, "add to cart" quantity).
- **API surface:** every `POST` / `PUT` / `PATCH` body, route params (`:id` format), query
  params that reach the DB (page, limit, sort, search).
- **Nested data:** objects and arrays inside bodies (`address.pincode`, `items[].quantity`,
  `images[]`, `longDescription[]`).
- **Models:** every stored field, including fields no form sets (server-generated ids,
  totals, timestamps) to make sure the client cannot set them.

For each data point record: entity, screen / route, endpoint, field, label, input type,
client rules (HTML attributes, schema), **payload type actually sent** (`e.target.value` is
always a string), server rules (DTO / validator / middleware), DB rules (schema type,
`required`, `min`, `CHECK`, unique), and real sample values from seed data or the DB.

Write the inventory to a scratch file as a numbered table. Its row count is the number of
HIL questions Phase 4 must ask; nothing may be skipped silently.

## Phase 2: Think semantically, per field

For each field decide what a *valid* value is, weighing in this order:
1. **Domain meaning** of the field and entity (`stock` on a product listed for sale;
   `discount` as a percentage; `rating` 1–5; an Indian `pincode` is 6 digits).
2. **Usage in code.** Usage reveals invariants: the cart subtracts `stock`; price is
   multiplied by quantity; rating renders stars; `status` drives a `switch`.
3. **Existing data** and seed values.
4. Name and label heuristics in `reference/semantic-rules.md`.

Produce a full rule set per field: **data type**, **required**, **min / max**, **integer vs
decimal and precision (step)**, **length**, **format / pattern**, **enum**, **unique**,
**cross-field rules** (`salePrice < price`, `endDate > startDate`, `quantity <= stock`),
**normalization** (trim, lowercase email, number conversion) and **context differences**
(stock may be `>= 1` on create but `>= 0` on edit once it can sell out). Ambiguity like that is
exactly what the human decides.

Give each rule set a one-line reason and a confidence (high / medium / low).

## Phase 3: Gap analysis and probing

Compare the rule set with every layer: **UI input → client schema → payload type → API
validation → DB schema.** A rule enforced only in the UI is a gap, because the API can be
called directly. Mark each layer ✅ enforced / ❌ missing / ⚠ wrong (sent as a string, checked
on create but not on update, error message unclear).

Then **prove** the gaps with values from `reference/probe-values.md`:
- **API probe** first (it bypasses the UI and tests the real guard): send the bad value to
  the endpoint and read back what was stored and with which type.
- **Frontend probe:** fill the form in the browser (the built-in browser or Playwright),
  submit, and check: did it block with a clear message, did a request go out, was it saved?
- Probe **only local or clearly test / staging hosts**, never production. If unsure, ask.
- Ask the human once before the first write probe: "I will create test records named
  `QA-TEST <field>=<value>` on <host> and delete them afterwards. OK?" Tag every probe
  record and delete everything you created when done.
- **Existing bad data:** query the DB / list endpoint for records that already break the
  proposed rule (products with `stock <= 0`, prices stored as strings). Report the count; what
  to do with them is part of that field's HIL question.
- Record per probe: value sent → status code → stored? → what was stored.

## Phase 4: Human in the loop, EVERY field, ONE at a time

**This is the core of the skill. Never batch fields into one question, never apply a rule the
human has not approved, and never skip a field without asking.**

Ask with the `AskUserQuestion` tool, **one question per call** (fallback: a plain chat
question, then wait). Order: data-corrupting fields first (stock, price, quantity, totals,
status, ids), then contact / format fields, then cosmetic text. Use the exact format in
`templates/decision-card.md`. Each question stands on its own, since the human may answer from
a phone, and shows:

- what the field is and where it lives (entity.field, screen, endpoint)
- what the probe proved (e.g. "stock 0, -5 and 'abc' were saved via the form and the API")
- **the decision**, property by property: data type, required, min, max, step / precision,
  length, format, enum, unique, normalization, create vs edit
- the layers that will change (form, client schema, payload conversion, API, DB, types)
- existing bad records, if any, and what to do with them

Options (2–4), recommended first and labeled `(Recommended)`:
1. the proposed rule set `(Recommended)`
2. a realistic alternative (`min 0` instead of `min 1`, optional instead of required,
   different max)
3. `Skip this field`

The human can always type a custom rule through "Other".

Fields that are **already correct at every layer** still get their own question, with
`Keep as is (Recommended)` first, so the human sees and confirms every data point.

Rules for this checkpoint:
- A field with several rules (type + required + min) is **one** question with one rule set.
- If the human types a custom rule, restate it exactly in your next message before applying.
- Keep a decision log: # → field → decision → final rule → layers to change.
- If the human says "same for all similar fields", you may reuse the decision for fields of
  the same meaning (every `price`), but list those fields in one confirming question first.
- Count check: decision log rows must equal inventory rows before Phase 5 ends.

## Phase 5: Apply approved rules (frontend AND backend)

Apply only approved fields, exactly as approved:
1. **Frontend:** input attributes (`type="number"`, `min`, `step`, `maxLength`, `inputMode`),
   the client schema (yup / zod ...) with a clear message that names the field, the
   required-star on the label when the field is required, and payload conversion
   (`Number(value)`) before sending. Follow the project's style skill / guide from Phase 0.
2. **Backend:** validation in the DTO / validator / middleware returning 400 with a field
   message; on update routes too (partial updates often skip validation). If the backend is a
   mock with no place for validation, tell the human and offer options (HIL again).
3. **DB and types:** model constraints (`min`, `required`, enum, unique, Mongoose
   `runValidators` on updates) and TypeScript types (`stock: number`, not `string`).
4. Existing bad records: only what the human chose (fix, report, or leave).
5. Keep changes minimal and per field; do not refactor unrelated code.

## Phase 6: Re-test and report

- Re-run the same probes for every changed field: each bad value is now rejected at the UI
  **and** at the API (400), and valid edge values still pass (`stock: 1`, `price: 0.01`).
- Check create **and** edit paths.
- Delete every probe record you created.
- Run the project's build / lint / tests if it has them; report pre-existing failures as
  pre-existing.
- Write the report with `templates/report.md` and show it: fields checked, every decision,
  changes per layer, probes before and after, skipped fields, existing bad data, open items.

## Safety

- Read-only until Phase 5; edit only approved fields.
- Probes only on local or test hosts, with one-time permission, tagged and cleaned up.
- Probe values are obviously fake: no real credentials, payment data or personal data.
- Do not commit or push unless the human asks.
