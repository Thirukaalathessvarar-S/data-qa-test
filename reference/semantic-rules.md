# Semantic rules — starting heuristics

These are **starting points**, not answers. Always confirm against how the field is used in
the code and against the domain, then let the human decide (Phase 4).

## Quantities and money

| Field looks like | Type | Proposed rule | Typical ambiguity to ask about |
|---|---|---|---|
| `stock`, `inventory`, `qty`, `quantity`, `count`, `units` | integer | required, `>= 1` on create, `>= 0` on update, `step 1`, reasonable max (e.g. 100000) | Can a product be listed out of stock? |
| `cartQuantity`, `orderQty` | integer | `>= 1`, `<= stock` | Max per order? |
| `price`, `amount`, `cost`, `mrp`, `total` | decimal | required, `> 0`, 2 decimal places, max | Free items allowed (price 0)? |
| `salePrice`, `discountPrice` | decimal | `> 0`, `< price` | Equal to price allowed? |
| `discount`, `percent`, `%` | number | `0–100` | Percent or absolute amount? |
| `tax`, `vat`, `gst` | number | `0–100` (percent) | Fixed list of slabs (enum)? |
| `weight`, `height`, `width`, `size` | decimal | `> 0`, unit known | Unit (kg/g, cm/m)? |

## People and contact

| Field | Rule |
|---|---|
| `email` | required, email format, trim + lowercase, unique for accounts |
| `phone`, `mobile` | digits / E.164, length by country, no letters |
| `name`, `firstName`, `fullName` | required, trim, 1–100 chars, not only spaces/digits |
| `age` | integer 0–150 (or min 13/18 for sign-up — ask) |
| `dob`, `birthDate` | valid date, in the past, implies age rule |
| `password` | min length (8+), not echoed back, never stored plain |
| `pincode`, `zip`, `postalCode` | country format (e.g. India: 6 digits) |

## Content

| Field | Rule |
|---|---|
| `title`, `productName` | required, trim, 2–120 chars, maybe unique per catalog |
| `description` | optional or required (ask), max length (e.g. 2000) |
| `tags`, `category` | enum or from list; array vs single string — check data |
| `image`, `imageUrl`, `avatar` | required for products? URL or path format, allowed extensions, file size |
| `alt` | required when image present (accessibility) |
| `slug` | lowercase, `a-z0-9-`, unique |
| `rating`, `stars` | integer or .5 steps, `1–5` |
| `review`, `comment` | trim, min length, max length |

## Dates, status, IDs

| Field | Rule |
|---|---|
| `startDate`/`endDate` | valid dates, `end > start` |
| `expiry`, `deliveryDate` | in the future |
| `status`, `role`, `type` | enum of known values only |
| `id` | server-generated; client must not set it on create |
| `createdAt`, `updatedAt` | server-generated, read-only |
| `isActive`, `inStock`, `featured` | real boolean, not `"true"` string |

## Cross-cutting checks for every field

- **Type drift:** HTML inputs give strings. A number field saved as `"10"` breaks sorting,
  math (`"10" + 1 = "101"`) and comparisons. Check what reaches storage.
- **Empty vs missing vs whitespace:** `""`, `"   "`, `null`, field absent — all handled?
- **Client-only validation:** if the API accepts it, it is not validated.
- **Derived invariants:** if code does `stock - qty`, then `stock` must be a number and the
  result must not go below 0.
- **Consistency:** the same field in different forms (create vs edit) should have the same
  rules unless the human decides otherwise.
