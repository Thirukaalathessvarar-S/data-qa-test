# Where validation lives

Search these places for each field. Missing = gap.

## Frontend
- **HTML attributes:** `required`, `type="number|email|url|date"`, `min`, `max`, `step`,
  `minLength`, `maxLength`, `pattern` on `<input>/<textarea>/<select>`.
- **yup:** `yup.object({ ... })`, `.number().integer().min(1).required()`; check it is
  actually used on submit (`schema.validate(...)` or a resolver).
- **zod:** `z.object`, `z.coerce.number().int().min(1)`.
- **react-hook-form:** `register("stock", { required, min, valueAsNumber: true })`,
  `zodResolver` / `yupResolver`.
- **Formik:** `validationSchema`, `validate`.
- **Manual:** `handleSubmit` with `if (!value)` checks — often incomplete.
- **Payload building:** thunks / services (`createAsyncThunk`, axios calls). Check whether
  numbers are converted (`Number(...)`, `valueAsNumber`) before sending.
- **Types:** `interfaces/*.ts` — `stock: number` in TS does not convert runtime strings.

## Backend
- **json-server:** no validation at all. Options: a `--middlewares` file that validates
  POST/PUT/PATCH per resource, or json-server as a module with custom routes, or a real API.
- **Express:** middleware (`express-validator`, `joi`, `zod`, `celebrate`) on the route.
- **NestJS:** DTO classes with `class-validator` decorators + global `ValidationPipe`
  (`whitelist: true`, `transform: true`).
- **Mongoose:** schema `{ type: Number, required: true, min: 1 }`, `runValidators: true` on
  updates (otherwise `findByIdAndUpdate` skips validation!).
- **Prisma / SQL:** column types, `NOT NULL`, `CHECK (stock >= 0)`, unique indexes.
- **Django / DRF:** model field options + serializer validators.
- **FastAPI / pydantic:** `Field(ge=1)`, `conint`, `EmailStr`.
- **Spring:** `@NotNull`, `@Min`, `@Valid`.

## Typical "it saved anyway" causes
1. Validation only in the UI; API accepts anything.
2. Schema defined but never called on submit.
3. Input value is a string; `min` check on a string compares text, or `"0"` is truthy.
4. Update route skips validators (Mongoose `runValidators`, partial PATCH).
5. A falsy check like `if (!stock)` rejects `0` by accident in one place but `-5` passes.
