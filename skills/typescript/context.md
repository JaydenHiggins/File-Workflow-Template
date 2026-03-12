# TypeScript Development Patterns

## Strict Mode Essentials

Enable these in `tsconfig.json` (or use `"strict": true` which includes all of them):
- **noImplicitAny**: Forces explicit typing where inference fails. Catches bugs from untyped function parameters.
- **strictNullChecks**: `null` and `undefined` are not assignable to other types. Eliminates the most common class of runtime errors.
- **strictFunctionTypes**: Enforces correct function parameter variance. Prevents subtle callback bugs.

Never disable strict checks on existing projects. For new code in a loose codebase, enable strict per-file with `// @ts-strict` (TypeScript 5.x+).

## Type Patterns

### Generics
Use when a function/class works with multiple types while maintaining type relationships:
```ts
function first<T>(arr: T[]): T | undefined {
  return arr[0];
}
// T is inferred: first([1, 2, 3]) returns number | undefined
```
Constrain generics when you need specific properties:
```ts
function getId<T extends { id: string }>(item: T): string {
  return item.id;
}
```

### Utility Types
- `Partial<T>` — All properties optional. Use for update/patch payloads.
- `Required<T>` — All properties required. Reverse of Partial.
- `Pick<T, K>` — Subset of properties. Use when you need only specific fields.
- `Omit<T, K>` — All except specified properties. Use for "everything except id" patterns.
- `Record<K, V>` — Object with keys of type K and values of type V. Use for dictionaries/maps.
- `ReturnType<T>` — Extract the return type of a function type.
- `Awaited<T>` — Unwrap Promise types. `Awaited<Promise<string>>` = `string`.

### Discriminated Unions
The most powerful pattern for modeling state:
```ts
type Result<T> =
  | { status: "success"; data: T }
  | { status: "error"; error: string }
  | { status: "loading" };

function handleResult(result: Result<User>) {
  switch (result.status) {
    case "success": return result.data; // TypeScript knows data exists
    case "error": return result.error;  // TypeScript knows error exists
    case "loading": return null;
  }
}
```
Use a literal string property as the discriminant. Prefer this over boolean flags.

## Type Narrowing

### Built-in Guards
- `typeof x === "string"` — Primitives.
- `x instanceof Date` — Class instances.
- `"key" in obj` — Object shape.
- `x !== null && x !== undefined` — Nullability.

### Custom Type Guards
```ts
function isUser(value: unknown): value is User {
  return typeof value === "object" && value !== null && "id" in value && "email" in value;
}

if (isUser(data)) {
  // data is typed as User here
}
```
Use `asserts value is T` for assertion-style guards that throw on failure.

## Interface vs Type

### Interfaces
- Object shapes and class contracts.
- Can be extended: `interface Admin extends User { role: string }`.
- Support declaration merging (useful for library augmentation).
- Better error messages in most IDEs.

### Types
- Unions: `type Status = "active" | "inactive"`.
- Intersections: `type AdminUser = User & { role: string }`.
- Mapped types, conditional types, template literal types.
- Primitives, tuples, and function types.

**Rule of thumb**: Use `interface` for objects you expect to extend. Use `type` for everything else.

## Runtime Validation with Zod

TypeScript types are erased at runtime. Validate external data (API responses, form inputs, env vars) with Zod:
```ts
import { z } from "zod";

const UserSchema = z.object({
  id: z.string().uuid(),
  email: z.string().email(),
  age: z.number().int().positive().optional(),
});

type User = z.infer<typeof UserSchema>; // Generates the TS type automatically

const result = UserSchema.safeParse(apiResponse);
if (result.success) {
  // result.data is typed as User
}
```
Define the schema once, derive the type. Never maintain both separately.

## Common Mistakes

1. **`any` abuse**: Use `unknown` when the type is genuinely unknown. `unknown` forces you to narrow before use; `any` disables all checking.
2. **Type assertion abuse**: `value as User` tells the compiler to trust you. Use narrowing or validation instead. Assertions should be rare and commented.
3. **Over-complicated generics**: If a generic type takes 4+ type parameters, refactor. Extract sub-types or use simpler patterns.
4. **Enum pitfalls**: Numeric enums allow invalid values at runtime. Prefer string literal unions (`type Color = "red" | "blue"`) or `as const` objects.
5. **Ignoring `strictNullChecks`**: Most "cannot read property of undefined" errors are caught by this flag. Fix the types instead of adding `!` non-null assertions.
6. **Not using `satisfies`**: When you want to validate a value matches a type but keep the narrower inferred type: `const config = { ... } satisfies Config`.

## tsconfig Essentials

### Node.js Backend
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "outDir": "dist",
    "rootDir": "src",
    "esModuleInterop": true,
    "skipLibCheck": true
  }
}
```

### Browser / React
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true
  }
}
```

### Library
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  }
}
```
Ship both ESM and CJS. Use `tsup` or `unbuild` for dual-format builds.
