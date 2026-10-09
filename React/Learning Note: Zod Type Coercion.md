
## Context

While developing FocusYar, I encountered a goal retrieval issue. The goal existed in the database, but the application displayed a "Goal not found" message.

## Root Cause

The ID was received as a string, while the validation schema expected a number.

## Solution

```ts
import { z } from "zod";

export const readGoalSchema = z.object({
  id: z.coerce.number().int().positive(),
});
```

## Key Concepts

* `z.coerce.number()` attempts to convert input values to numbers.
* `z.number()` validates that the input is already a number; it does not coerce strings.
* `.int().positive()` adds integer and positive-number constraints.
* Coercion does not guarantee that a value represents an existing database record.

## Debugging Checklist

* [ ] Inspect the actual input value.
* [ ] Check the input's JavaScript type.
* [ ] Verify the Zod schema.
* [ ] Check the parsed result.
* [ ] Verify the database query and record existence.

## Takeaway

Check data types and validation boundaries before assuming that a database query is the source of a bug.

**Technologies:** TypeScript, Zod, Next.js, Prisma
