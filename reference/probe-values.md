# Probe values

Pick the values that matter for the field's meaning; you don't need all of them. Tag probe
records (e.g. title `QA-TEST stock=-5`) and delete them afterwards.

## Integer (stock, quantity, age, rating)
`0`, `-1`, `-5`, `1` (valid edge), `1.5`, `"10"` (string), `"abc"`, `""`, `"   "`, `null`,
field missing, `1e3`, `999999999999`, `NaN`, `Infinity`

## Decimal / money (price, discount)
`0`, `-0.01`, `0.01` (valid edge), `10.999` (precision), `"359"` (string), `"₹359"`,
`"1,000"`, `""`, `null`, huge value, `101` for a percent

## String (title, name, description)
`""`, `"   "`, `"a"`, 1 char under/over the max length, 10 000 chars, leading/trailing spaces,
emoji / non-Latin text (should usually be accepted), `<script>alert(1)</script>` (must be
stored/rendered safely, not executed), only digits `"12345"`

## Email / phone / postal code
`"a"`, `"a@"`, `"a@b"`, `"A@B.COM"` (normalization), duplicate of an existing record,
phone with letters, too short, too long

## Date
`"2026-02-30"`, past vs future as required, end before start, `""`, wrong format

## Enum / boolean
value not in the list, wrong case, `"true"` string instead of `true`, `1`/`0`

## Array (tags, longDescription)
`[]`, `[""]`, a plain string instead of an array, very many items

## Identity / server fields
client-sent `id`, `createdAt`, `role: "admin"` on a public form (mass-assignment) — the
server must ignore or reject them

## How to probe

API (bypasses the UI — the real test of the backend):
```bash
curl -s -X POST http://localhost:3000/product \
  -H "Content-Type: application/json" \
  -d '{"title":"QA-TEST stock=0","price":359,"stock":0}' -w "\nHTTP %{http_code}\n"
```
Then GET the record to see what was actually stored and with which type.

Frontend: open the form in the browser, fill the bad value, submit, and check:
did the form block it with a clear message? did a request go out (network tab)? was it saved?
