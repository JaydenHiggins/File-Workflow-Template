# Next.js Development Patterns (App Router)

## App Router Architecture

### File Conventions
- `layout.tsx` — Shared UI that wraps child routes. Persists across navigations (does not remount).
- `page.tsx` — Unique UI for a route. This is what makes a route publicly accessible.
- `loading.tsx` — Instant loading state using Suspense. Shown while the page streams in.
- `error.tsx` — Error boundary for the segment. Must be a Client Component.
- `not-found.tsx` — 404 UI for the segment. Triggered by `notFound()`.
- `route.ts` — API endpoint (Route Handler). Cannot coexist with `page.tsx` in the same folder.

### Route Groups
Use `(groupName)` folders to organize without affecting the URL path:
```
app/(marketing)/about/page.tsx  → /about
app/(dashboard)/settings/page.tsx → /settings
```
Useful for applying different layouts to different sections.

## Server Components vs Client Components

### Decision Tree
1. Does the component need browser APIs (window, document), event listeners, or hooks (useState, useEffect)? → **Client Component**
2. Does it fetch data, access backend resources, or render static content? → **Server Component** (default)
3. Does it use a third-party library that requires client-side JS? → **Client Component**

### Key Rules
- Server Components are the default in the App Router. Do NOT add "use client" unless needed.
- Client Components can import Server Components only as children (via `{children}` prop), not directly.
- Move "use client" as far down the tree as possible. Wrap only the interactive leaf, not the whole page.
- Server Components can pass serializable props to Client Components (no functions, classes, or Date objects).

## Data Fetching

### Server Components
Fetch directly in the component using async/await. Next.js deduplicates identical fetch requests automatically.
```tsx
async function ProductPage({ params }: { params: { id: string } }) {
  const product = await db.product.findUnique({ where: { id: params.id } });
  return <ProductDetail product={product} />;
}
```

### Client Components
Use SWR or React Query for client-side data fetching with caching, revalidation, and optimistic updates.

### Server Actions
Use for mutations (form submissions, data writes). Define with "use server" directive.
```tsx
async function createOrder(formData: FormData) {
  "use server";
  await db.order.create({ data: parseForm(formData) });
  revalidatePath("/orders");
}
```
Prefer server actions over API route handlers for mutations triggered by UI.

## Route Handlers vs Server Actions

- **Route Handlers** (`route.ts`): For webhooks, third-party API integrations, or endpoints consumed by external clients.
- **Server Actions**: For mutations triggered by your own UI (forms, buttons). Simpler, type-safe, and support progressive enhancement.

## Middleware

Runs before every request. Use for cross-cutting concerns:
- **Authentication**: Check session/token, redirect to login if missing.
- **Redirects**: URL migrations, locale-based routing.
- **Geo-routing**: Route based on `req.geo` for regional content.

Keep middleware lightweight — it runs on every request including static assets. Use `matcher` config to limit scope:
```ts
export const config = { matcher: ["/dashboard/:path*", "/api/:path*"] };
```

## Rendering and Caching

### Static Rendering (Default)
Pages with no dynamic data are rendered at build time. Use for marketing pages, docs, blog posts.

### Dynamic Rendering
Triggered automatically when using `cookies()`, `headers()`, `searchParams`, or `noStore()`. The page renders on every request.

### Incremental Static Regeneration (ISR)
Revalidate static pages on a time interval:
```tsx
fetch(url, { next: { revalidate: 3600 } }); // Revalidate every hour
```
Or revalidate on demand with `revalidatePath()` or `revalidateTag()`.

### Caching Layers
1. **Request Memoization**: Dedupes identical fetches within a single render.
2. **Data Cache**: Persists fetch results across requests (controlled by revalidate).
3. **Full Route Cache**: Caches rendered HTML/RSC payload for static routes.
4. **Router Cache**: Client-side cache of visited routes (auto-managed).

When debugging stale data, work backwards through these layers.

## Common Mistakes

1. **"use client" everywhere**: Defeats the purpose of Server Components. Only add it where you need interactivity or browser APIs.
2. **Not leveraging Server Components for data fetching**: Fetching on the server eliminates client-side waterfalls and keeps secrets safe.
3. **Large client bundles**: Import heavy libraries only in Client Components and use `next/dynamic` for lazy loading.
4. **Ignoring caching defaults**: `fetch()` in Server Components is cached by default. Use `{ cache: "no-store" }` or `noStore()` for dynamic data.
5. **Putting secrets in Client Components**: Environment variables without `NEXT_PUBLIC_` prefix are NOT available on the client. This is a feature, not a bug.
6. **Not using `loading.tsx`**: Free Suspense boundary per route segment. Always add it for routes with data fetching.
