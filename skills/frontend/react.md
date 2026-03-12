# React Development Patterns

## Hooks — When to Use Each

- **useState**: Simple local state (toggles, form inputs, counters). Use initializer function for expensive defaults: `useState(() => computeExpensive())`.
- **useEffect**: Synchronize with external systems (API calls, subscriptions, DOM manipulation). NOT for derived state or transforming data on render.
- **useCallback**: Stabilize function references passed to memoized children or used in dependency arrays. Do NOT wrap every function — only when it causes measurable re-render issues.
- **useMemo**: Cache expensive computations. The cost of memoization itself is non-zero; profile before applying everywhere.
- **useRef**: Mutable values that do NOT trigger re-renders (DOM refs, timers, previous values).

## Component Patterns

### Controlled vs Uncontrolled
- **Controlled**: Parent owns state, passes value + onChange. Use for forms that need validation, conditional logic, or shared state.
- **Uncontrolled**: Component owns state internally via ref. Use for simple forms where you only need the value on submit.

### Compound Components
Group related components that share implicit state via Context:
```jsx
<Select onChange={handleChange}>
  <Select.Option value="a">Alpha</Select.Option>
  <Select.Option value="b">Beta</Select.Option>
</Select>
```

### Render Props / Children as Function
Pass rendering control to the consumer. Prefer hooks over render props in modern React — use render props only when you need to share behavior across class and function components.

## State Management — When to Upgrade

1. **Local state (useState)**: Default choice. State used by one component or passed to direct children.
2. **Lifting state up**: When siblings need the same state. Lift to nearest common ancestor.
3. **Context (useContext)**: When prop drilling exceeds 2-3 levels for low-frequency updates (theme, auth, locale). NOT for high-frequency updates like form inputs.
4. **Zustand / Jotai**: When you need global state with frequent updates, derived state, or persistence. Zustand for single store; Jotai for atomic/bottom-up state.
5. **React Query / SWR**: Server state is NOT client state. Use these for caching, refetching, and synchronizing with APIs.

## Performance

- **React.memo**: Wrap components that receive the same props frequently but re-render due to parent changes. Combine with useCallback/useMemo for prop stability.
- **Lazy loading**: `React.lazy()` + `<Suspense>` for route-level code splitting. Do not lazy-load small components.
- **Key prop**: Use stable, unique identifiers (database IDs). NEVER use array index as key when list items can be reordered, added, or removed.
- **Virtualization**: For lists over 100+ items, use react-window or tanstack-virtual instead of rendering all items.

## Common Mistakes

1. **useEffect dependency arrays**: Include ALL values from the component scope that change over time. The linter is almost always right — do not disable the exhaustive-deps rule.
2. **Stale closures**: Functions inside useEffect/useCallback capture values from their render. Use refs for mutable current values or add dependencies.
3. **Unnecessary re-renders**: Defining objects/arrays inline in JSX creates new references every render. Extract to useMemo or move outside the component if static.
4. **useEffect for derived state**: If you can compute it during render, do so. `const fullName = first + " " + last;` does NOT need useEffect + setState.
5. **Fetching in useEffect without cleanup**: Always handle race conditions with abort controllers or cleanup flags for async effects.

## File Conventions

- **PascalCase** for component files: `UserProfile.tsx`, `OrderList.tsx`
- Co-locate tests: `UserProfile.test.tsx` next to the component
- Co-locate styles: `UserProfile.module.css` or `UserProfile.styles.ts`
- One exported component per file as the default export
- Shared hooks in a `hooks/` directory, prefixed with `use`: `useAuth.ts`
- Barrel exports (`index.ts`) only at feature boundaries, not for every directory

## Testing

- Use React Testing Library — test behavior, not implementation details
- Query by role, label, or text (accessible queries first), not by test-id
- Prefer `userEvent` over `fireEvent` for realistic interactions
- Test what the user sees and does, not internal state or hook return values
