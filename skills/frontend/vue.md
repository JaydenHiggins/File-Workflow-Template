# Vue 3 Development Patterns (Composition API)

## Reactivity — ref vs reactive

### ref
- Use for primitives (strings, numbers, booleans) and single values.
- Access via `.value` in script, unwrapped automatically in templates.
- Also works for objects — and is generally preferred because it is explicit and refactorable.
```ts
const count = ref(0);
count.value++; // .value needed in script
```

### reactive
- Use for complex objects where you want direct property access without `.value`.
- Cannot reassign the entire object (loses reactivity). Cannot destructure without `toRefs()`.
- Avoid for top-level state — `ref()` is safer and more consistent.

### computed
- Cached derived state. Recalculates only when dependencies change.
- Always prefer `computed` over manual watchers for derived values.
```ts
const fullName = computed(() => `${first.value} ${last.value}`);
```

### watch vs watchEffect
- **watch**: Explicitly specify sources. Use when you need the old and new value, or want to react to specific state changes.
- **watchEffect**: Runs immediately, auto-tracks dependencies. Use for side effects that should re-run whenever any reactive dependency changes. Closer to React's useEffect but with automatic dependency tracking.

## Component Design

### Props
Define with TypeScript for full type safety:
```ts
const props = defineProps<{ title: string; count?: number }>();
```
Use `withDefaults()` for default values. Props are readonly — never mutate them.

### Emits
```ts
const emit = defineEmits<{ update: [value: string]; close: [] }>();
```
Prefer emitting events over mutating parent state. The parent decides how to handle the event.

### Provide / Inject
For deep prop drilling (theme, auth, config). Define injection keys as typed symbols:
```ts
const ThemeKey: InjectionKey<Ref<Theme>> = Symbol("theme");
provide(ThemeKey, theme);
// In child:
const theme = inject(ThemeKey)!;
```

### Slots
- **Default slot**: Content projection. Use for wrapper/layout components.
- **Named slots**: Multiple content areas (`<template #header>`).
- **Scoped slots**: Pass data back to the parent for rendering control.

## Pinia Store Patterns

### When to Use Stores vs Local State
- **Local state**: State used by one component or a parent-child pair. Default choice.
- **Pinia stores**: State shared across unrelated components, or state that persists across route navigations (cart, auth, user preferences).

### Store Structure
```ts
export const useCartStore = defineStore("cart", () => {
  const items = ref<CartItem[]>([]);
  const total = computed(() => items.value.reduce((sum, i) => sum + i.price, 0));
  function addItem(item: CartItem) { items.value.push(item); }
  return { items, total, addItem };
});
```
Use the setup syntax (function form) over the options syntax — it composes better with TypeScript and other composables.

### Store Best Practices
- Keep stores thin. Business logic belongs in composables; stores hold state and simple mutations.
- Use `storeToRefs()` when destructuring to preserve reactivity.
- Reset stores with `$reset()` (options syntax) or a custom reset function.

## Nuxt 3 Patterns

### Auto-Imports
Components, composables, and utilities from `components/`, `composables/`, and `utils/` are auto-imported. Do NOT manually import them — it defeats the convention and creates duplicates.

### File-Based Routing
`pages/users/[id].vue` maps to `/users/:id`. Use `definePageMeta()` for layout, middleware, and meta tags.

### Data Fetching
- **useFetch**: SSR-friendly fetch. Deduplicates between server and client.
- **useAsyncData**: When you need more control over the fetch function.
- **$fetch**: For client-only requests or inside server routes. NOT SSR-safe in components.

### Server Routes
`server/api/users.get.ts` creates a GET `/api/users` endpoint. Use for backend logic, database queries, and third-party API calls that need secrets.

## Common Mistakes

1. **Mutating props**: Vue warns but does not prevent it. Always emit events instead.
2. **Destructuring reactive objects**: `const { count } = reactive({ count: 0 })` loses reactivity. Use `toRefs()` or stick with `ref()`.
3. **Deep reactivity surprises**: `reactive()` deeply converts all nested objects. Large nested structures can cause performance issues — use `shallowRef()` or `shallowReactive()` for flat tracking.
4. **Forgetting to unwatch**: `watch()` and `watchEffect()` called inside `setup()` auto-cleanup on unmount. Outside setup, you must call the returned stop function manually.
5. **Using $fetch in components for SSR**: Use `useFetch` or `useAsyncData` instead. `$fetch` in components causes double-fetching (server + client).
6. **Over-using global state**: Not everything belongs in Pinia. If state is local to a feature, keep it in a composable.
