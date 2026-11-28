# Decision card: the Phase 4 HIL question

One field per `AskUserQuestion` call. The question text must make sense on its own (the human
may read only the dialog, maybe on a phone).

## Fields of the call

- **header** (max 12 chars): the field name, e.g. `stock`, `pincode`, `items.qty`
- **question**: built from the template below, ending with a question mark
- **options**: 2–4, the proposed rule set first with `(Recommended)`, then a realistic
  alternative, then `Skip this field`; put the full rule set in each option's `description`
- **multiSelect**: false

## Question template

```
[#<n>/<total>] <Entity>.<field> (<screen> · <METHOD /endpoint>)
Found: <what the probe proved, or "already enforced at every layer">.
Existing bad records: <count and example, or "none">.
Decision: type <type> · required <yes/no> · min <..> · max <..> · step <..> · length <..> ·
format <..> · enum <..> · unique <yes/no> · normalize <trim/lowercase/Number()> ·
create vs edit <same / differs: ..>.
Changes: <form attrs, client schema, payload conversion, API DTO, DB model, types>.
Apply this rule?
```

Leave out properties that do not apply (no `enum` line for a price), but always show type,
required and the bounds for numbers / length for strings.

## Example

```
[#1/27] Product.stock (admin/products · POST /product, PUT /product/:id)
Found: stock 0, -5 and 1.5 were saved through the form and the API; "abc" was rejected only by the DB.
Existing bad records: 2 products with stock 0.
Decision: type integer · required yes · min 1 on create, min 0 on edit · max 100000 · step 1 ·
normalize Number().
Changes: form input min/step, yup schema, API DTO, Mongoose min, types stock:number.
Apply this rule?
```

Options:
1. `Min 1 create, 0 edit (Recommended)`: integer, required, 1–100000 on create, 0–100000 on edit
2. `Min 0 everywhere`: integer, required, 0–100000 on create and edit
3. `Skip this field`: no change, listed as open in the report

## Already-correct field

```
[#14/27] User.email (login · POST /auth/login)
Found: already enforced at every layer (format, required, trim + lowercase).
Decision: keep as is.
Keep this rule?
```

Options: `Keep as is (Recommended)`, `Change it` (the human then types the new rule).
