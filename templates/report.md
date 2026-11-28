# Data QA report — <project> — <date>

## Summary
- Entities checked: <n>  ·  Fields checked: <n>
- Gaps found: <n> (critical <n>)  ·  Approved & fixed: <n>  ·  Skipped by human: <n>
- Backend: <stack> — <has / has no> server-side validation
- Inventory rows: <n>  ·  HIL questions asked: <n> (must be equal)

## Decisions (one row per field, in the order asked)

| # | Entity.field | Screen / endpoint | Before (UI / client / API / DB) | Probe result before | Human decision | Final rule |
|---|---|---|---|---|---|---|
| 1 | Product.stock | admin/product · POST /product | ❌ / ❌ / ❌ / ❌ | `0`, `-5`, `"abc"` saved | Approved | required integer, min 1 |

## Changes per layer
- **Frontend:** <files and what changed>
- **Backend:** <files and what changed>
- **DB / types:** <files and what changed>

## Re-test (after)

| Entity.field | Bad values | UI blocked? | API rejected? | Valid edge accepted? |
|---|---|---|---|---|
| Product.stock | 0, -5, 1.5, "abc", "" | ✅ | ✅ 400 | ✅ `1` |

## Existing bad data

| Entity.field | Records breaking the rule | Human decision | Done |
|---|---|---|---|
| Product.stock | 2 (stock 0) | report only | listed, not changed |

## Skipped / open items
- <field> — skipped by human / needs backend that does not exist yet / ...

## Cleanup
- Probe records created: <n> · deleted: <n>
