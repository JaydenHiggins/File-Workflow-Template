# Svelte 5 Development Patterns

## Reactivity Model (Runes)

Svelte 5 uses runes — compiler-level primitives that replace the old `$:` reactive declarations.

### $state
Declares reactive state. Works with primitives, objects, and arrays. Objects and arrays are deeply reactive.
```svelte
<script>
  let count = $state(0);
  let items = $state<string[]>([]);
</script>
```
Reassignment and mutations both trigger updates. No `.value` needed.

### $derived
Computed values that recalculate when dependencies change. Replaces `$:` labels for derived state.
```svelte
let doubled = $derived(count * 2);
let total = $derived(items.reduce((sum, i) => sum + i.price, 0));
```
For multi-line computations use `$derived.by(() => { ... return value; })`.

### $effect
Side effects that re-run when reactive dependencies change. Use sparingly — most logic should be in event handlers or $derived.
```svelte
$effect(() => {
  document.title = `Count: ${count}`;
});
```
Cleanup by returning a function from the effect. Effects only run in the browser, not during SSR.

### $props
Declare component props with destructuring:
```svelte
let { name, count = 0, children } = $props<{ name: string; count?: number; children?: Snippet }>();
```

### $bindable
Mark a prop as two-way bindable when you want the parent to use `bind:propName`:
```svelte
let { value = $bindable() } = $props();
```

## Component Patterns

### Events
Svelte 5 uses callback props instead of `createEventDispatcher`:
```svelte
<!-- Child -->
let { onclick } = $props<{ onclick: (value: string) => void }>();
<button onclick={() => onclick("clicked")}>Click</button>

<!-- Parent -->
<Child onclick={(v) => console.log(v)} />
```

### Snippets (Replacing Slots)
Svelte 5 replaces slots with snippets for content projection:
```svelte
{#snippet header()}
  <h1>Title</h1>
{/snippet}

<Card {header}>
  <p>Default content as children snippet</p>
</Card>
```

### Context
Share data across deeply nested components without prop drilling:
```svelte
// Parent
import { setContext } from "svelte";
setContext("theme", theme);

// Child
import { getContext } from "svelte";
const theme = getContext<Theme>("theme");
```

## SvelteKit

### File-Based Routing
```
src/routes/
  +page.svelte          → /
  +layout.svelte        → shared layout
  about/+page.svelte    → /about
  blog/[slug]/+page.svelte → /blog/:slug
```

### Load Functions
Run on the server (or during client navigation) to provide data to pages:
```ts
// +page.server.ts — always runs on server, has access to DB/secrets
export async function load({ params }) {
  const post = await db.post.findUnique({ where: { slug: params.slug } });
  return { post };
}
```
- `+page.ts` — universal load (runs server + client). Use for public API calls.
- `+page.server.ts` — server-only load. Use for database queries, secret API keys.

### Form Actions
Handle form submissions with progressive enhancement:
```ts
// +page.server.ts
export const actions = {
  default: async ({ request }) => {
    const data = await request.formData();
    await db.item.create({ data: { name: data.get("name") } });
    return { success: true };
  },
};
```
Works without JavaScript. Use `enhance` action for SPA-like behavior with JS enabled.

### Hooks
- `hooks.server.ts`: Intercept every request. Use for auth, logging, security headers.
- `hooks.client.ts`: Handle client-side errors globally.

## Store Patterns (Svelte 4 Compatibility)

Stores still work in Svelte 5 but runes are preferred for new code.
- **writable**: Read-write store. Subscribe with `$storeName` syntax.
- **readable**: Read-only store. Good for external data sources (time, geolocation).
- **derived**: Computed store from other stores.

## When Svelte Shines

Svelte is an excellent choice when:
- Bundle size matters (e.g., embedded widgets, landing pages). Svelte compiles away the framework.
- You want minimal boilerplate and a gentle learning curve.
- Performance is critical for animations and transitions (built-in transition system).
- You are building a full-stack app with SvelteKit (comparable to Next.js/Nuxt).

Consider other frameworks when:
- You need a massive ecosystem of third-party component libraries (React dominates here).
- Your team already has deep expertise in React or Vue.
- You are building a mobile app (React Native has no Svelte equivalent).

## Common Mistakes

1. **Using $effect for derived state**: If you are setting state inside an effect based on other state, use $derived instead.
2. **Forgetting that $state objects are deeply reactive**: Mutations to nested properties trigger updates. Use `$state.raw()` for large objects where deep reactivity is wasteful.
3. **Not using .server.ts for secrets**: Load functions in `+page.ts` run on the client too. Database calls and API keys belong in `+page.server.ts`.
4. **Overusing stores in Svelte 5**: With runes, you rarely need stores. Use $state in a shared .svelte.ts module instead.
5. **Ignoring progressive enhancement**: SvelteKit form actions work without JS. Do not assume JS is always available.
