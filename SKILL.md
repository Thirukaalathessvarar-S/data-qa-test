---
name: data-qa-test
description: Semantic data & form QA across frontend AND backend. Finds every form, input, payload and stored field, reasons about what each value MEANS (stock can't be 0 or negative on create, price must be > 0, email must be an email, quantity must be an integer...), compares that with what is actually enforced in the UI, client validation, API and database, probes the gaps, and then stops at a human-in-the-loop checkpoint for EACH field to let the human approve, change or skip the proposed rule (min value, data type, required, max length, format, enum...) before anything is changed. Use when the user says "data qa", "data_qa_test", "test my forms", "validate all fields", "form validation audit", "the form accepts bad data", "stock 0 is accepted", "add min/required/type validation", or reports that invalid data got saved.
---

# data-qa-test

Goal: no field in the app may accept a value that makes no sense for what it represents.
Example of the bug class this skill exists for: an admin "Add product" form saves a product
with `stock: 0` (or `-5`, or `"abc"`, or empty) because nothing — not the input, not the
client schema, not the API, not the DB — says otherwise.

The skill does **semantic** testing: it decides rules from what a field *means* in this
domain, not only from its declared type. It never changes code on its own judgment: every
rule goes through the human first, **one field at a time**.

Read these as you need them:
- `reference/semantic-rules.md` — field-name/domain → rule heuristics.
- `reference/probe-values.md` — boundary and hostile values per data type.
- `reference/stack-detection.md` — where validation lives in common stacks.
- `templates/report.md` — the final report layout.

---

## Phase 1 — Discover (read-only)

Map the whole data path. Do not edit anything in this phase.

1. **Stack.** Read `package.json` / `requirements.txt` / `pom.xml` / `go.mod` etc. Note
   frontend framework, form library (react-hook-form, Formik, plain state), schema library
   (yup, zod, joi, class-validator, pydantic...), backend (Express, Nest, json-server,
   Django, FastAPI, Spring...), and storage (Mongo/Mongoose, Prisma, SQL, `db.json`...).
   See `reference/stack-detection.md`.
2. **Backend location.** It may be in the same repo, a sibling folder, or a separate repo.
   If you cannot find it, ask the human where it is (path or repo). If the backend is a mock
   like `json-server`, record that **there is no server-side validation at all** — that is
   itself a finding.
3. **Inventory every entity and field.** For each form / API endpoint / model, list:
   - entity (Product, User, Order, Review...) and the screen/route (e.g. `admin/product`)
   - field name, label, input type, placeholder
   - client rules (HTML attrs `required/min/max/step/pattern/maxLength`, schema rules)
   - payload type actually sent (string vs number! `e.target.value` is always a string)
   - server rules (validator, DTO, middleware) and DB rules (schema type, `required`,
     `min`, constraints, `NOT NULL`, `CHECK`, unique)
   - real sample values from seed data / fixtures / DB
4. Write the inventory to a scratch file as a table so nothing is skipped.

## Phase 2 — Think semantically, per field

For each field, decide what a *valid* value is, using (in this order of weight):
1. Domain meaning of the field and entity (`stock` on a product being created for sale;
   `discount` as a percentage; `age` of a person; `rating` 1–5).
2. How the value is used elsewhere in code (cart subtracts `stock`? price multiplied by qty?
   rating renders stars?) — usage reveals invariants.
3. Existing data and seed values.
4. Name/label heuristics in `reference/semantic-rules.md`.

Produce, for each field: **type**, **required?**, **min/max**, **integer vs decimal &
precision**, **length**, **format/pattern**, **enum**, **uniqueness**, **cross-field rules**
(`salePrice <= price`, `endDate > startDate`), **normalization** (trim, lowercase email).
Note *context* differences: `stock` may be `>= 1` when **creating** a listing but `>= 0` once
it can sell out — that kind of ambiguity is exactly what the human decides.

Give each proposed rule a short reason and a confidence (high / medium / low).

## Phase 3 — Gap analysis and probing

Compare the proposed rule against every layer: **UI input → client schema → payload type →
API validation → DB schema.** A rule enforced only in the UI is a gap (the API can still be
called directly). Mark each layer ✅ enforced / ❌ missing / ⚠ wrong (e.g. sent as string).

Then **prove** the important gaps with probes from `reference/probe-values.md`:
- **API probe:** send the bad value straight to the endpoint (curl / fetch) and see if it is
  stored. **Frontend probe:** fill the form in the browser (Playwright or the built-in
  browser) and submit.
- Probe **only local or clearly test/staging hosts**. Never against production. If unsure
  which environment a URL is, ask first.
- Ask the human once before the first write probe ("I will create test records like
  `QA-TEST <field>` on <host> and delete them afterwards — OK?"). Tag every probe record so it
  is easy to find, and delete what you created when done.
- Record: value sent → status code → stored? → what was stored (e.g. `"0"` as a string).

## Phase 4 — Human in the loop: ONE field at a time

**This is the core of the skill. Never batch decisions and never apply a rule the human has
not approved.** For each field that has a gap or a proposed change, ask with the
`AskUserQuestion` tool (fallback: a plain chat question and wait), ordered by severity
(data-corrupting first, e.g. stock/price/quantity before cosmetic text fields).

Each question must stand on its own, because the human may answer from a phone:

- Header: the field, e.g. `stock`
- Question: entity + field + what the probe proved + the proposed rule, e.g.
  *"Product.stock (admin/product): stock 0, -5 and 'abc' were all saved. Proposed: required
  integer, min 1 on create, enforced in form + API + DB. Apply?"*
- Options (2–4), recommended first and labeled `(Recommended)`:
  1. the proposed rule — `(Recommended)`
  2. a realistic alternative (e.g. `min 0` instead of `min 1`, or optional instead of required)
  3. `Skip this field`
  (The human can always type a custom rule via "Other".)

Rules for this checkpoint:
- One field per question. If a field needs several rules (type + required + min), present
  them together as one rule set for that field, not as separate questions.
- If the human types a custom rule, restate it back in the next step's summary exactly.
- Keep a decision log: field → decision → final rule → layers to change.
- If the human says "apply the same to all similar fields", you may reuse the decision for
  fields of the same meaning (e.g. every `price`), but list them in the next question to
  confirm.

## Phase 5 — Apply approved rules (frontend AND backend)

Only after a field is approved:
1. **Frontend:** input attributes (`type="number"`, `min`, `step="1"`, `required`,
   `maxLength`), the schema (yup/zod...), convert payload types (`Number(value)`), show a clear
   error message. Follow the project's existing style and any style skill it has.
2. **Backend:** validation in the route/DTO/model, returning 400 with a field error. If the
   backend is a mock (json-server) with no place for validation, tell the human and offer
   options (middleware for json-server via `--middlewares`, or a real API) — HIL again.
3. **DB / types:** model constraints and TypeScript interfaces so the type is correct
   (`stock: number`, not `string`).
4. Prefer one shared schema used by both sides when the stack allows it.
5. Keep changes minimal and per-field; do not refactor unrelated code.

## Phase 6 — Re-test and report

- Re-run the same probes for every changed field; each bad value must now be rejected at the
  UI **and** at the API. Valid edge values must still be accepted (e.g. `stock: 1`).
- Delete probe records you created.
- Run the project's build / lint / tests if available.
- Write the report using `templates/report.md` and show it to the human: fields checked,
  decisions, what changed per layer, probe results before/after, skipped fields, and
  anything that still needs work.

## Safety

- Read-only until Phase 5; edit only approved fields.
- Probes only on local/test hosts, with one-time permission, tagged and cleaned up.
- Never put real credentials, payment data or personal data in probes; use obviously fake
  values.
- Do not commit or push unless the human asks.
