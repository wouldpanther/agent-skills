---
name: "react-patterns"
description: "Use when writing, reviewing or debugging React code: re-renders, memoization, keys, context, refs, stale closures, effects, portals, data fetching and error handling."
---

# React patterns

## Before you start

1. Follow the project's existing conventions.
2. For performance work, measure first (React DevTools Profiler), change one thing, measure again.
3. **Don't guess:** if you're unsure about a React API, or it depends on the version, check the official docs at https://react.dev for the project's React version. If you can't access the docs, say you're unsure.

## 1. Re-renders

- State updates start re-renders. A component that re-renders also re-renders the components it renders, even if their props did not change.
- Changing a plain variable or a ref does not re-render.
- State inside a custom hook belongs to the component that calls it, including state in hooks nested inside that hook.

Fix slow updates with composition before memoization.

**Move state down** into the smallest component that needs it:

```jsx
function SettingsButton() {
  const [open, setOpen] = useState(false);
  return (
    <>
      <button onClick={() => setOpen(true)}>Settings</button>
      {open && <SettingsDialog onClose={() => setOpen(false)} />}
    </>
  );
}
```

**Pass slow parts as children or props.** Elements created by a parent are not re-rendered when the receiving component's own state changes:

```jsx
function ScrollPanel({ children }) {
  const [y, setY] = useState(0);
  return (
    <div onScroll={(e) => setY(e.currentTarget.scrollTop)}>
      <Indicator y={y} />
      {children}
    </div>
  );
}
// <ScrollPanel><HeavyList /></ScrollPanel>
```

## 2. Component API design

- Too many `iconColor`, `iconSize` style props? Accept an element: `<Button icon={<Alert size="small" />} />`.
- The child needs the parent's state or props? Accept a function: `renderIcon={(state) => <Icon active={state.hovered} />}`.
- Sharing stateful logic: write a custom hook. Keep render props for logic tied to a DOM element the component renders.
- Avoid `cloneElement` for injecting defaults except in trivial cases; it silently overrides or loses props.
- Higher-order components: use only for cross-cutting behaviour around callbacks, lifecycle or DOM events. Spread incoming props through.

## 3. Memoization

- `useCallback` keeps the same function; `useMemo` keeps the result of a calculation.
- Memoizing a prop helps only if the receiver is wrapped in `React.memo`, uses it as a hook dependency, or passes it to something that does.
- One unstable prop defeats `React.memo`. Watch for `{...props}`, `children`, inline objects, and values coming from other hooks.
- `children` is a prop: memoize the element itself if the parent is memoized.
- Use `useMemo` for calculations that measurement shows are expensive.

## 4. Reconciliation and keys

- React matches elements by type and position (or key). Same match: update. Different type: unmount and mount, losing state.
- **Never declare a component inside another component.** It is a new type on every render, so it remounts, flickers and loses focus.
- `cond ? <Input id="a" /> : <Input id="b" />` reuses state. Give each a different `key` to separate them.
- Dynamic lists need stable ids as keys. Index keys break on reorder, insert or delete. Random keys remount everything.
- Change a `key` on purpose to reset state, for example `<Profile key={userId} />`.

## 5. Context

- Every consumer re-renders when the provider value changes. `React.memo` cannot stop that.
- Memoize the value object and its functions.
- Split data and actions into separate contexts. `useReducer` helps because `dispatch` is stable.
- To shield a component from unrelated changes, read context in a thin wrapper and pass one value to a memoized child.
- For large, frequently changing state, use a store with selectors.

## 6. Refs and imperative APIs

- A ref is a mutable box that survives renders. Updating it is immediate and causes no re-render.
- Use state for anything shown on screen or passed as a prop that must update. Use refs for DOM nodes, timer ids and values read only in handlers.
- Do not read or write `ref.current` during render, apart from one-time lazy setup.
- DOM refs are set after mount, so read them in effects or handlers.
- To expose `focus()` or `shake()` from a component, use `useImperativeHandle`.

## 7. Stale closures

A function sees the values from the render that created it. It goes stale when stored in a ref, a timer, a subscription, a `useCallback` with missing dependencies, or a custom `React.memo` comparison that ignores callbacks.

First choice: correct dependencies. When the function identity must stay stable but read fresh values:

```js
function useStableCallback(fn) {
  const ref = useRef(fn);
  useLayoutEffect(() => { ref.current = fn; });
  return useCallback((...args) => ref.current(...args), []);
}
```

Do not call the returned function during render.

## 8. Debounce and throttle

The debounced function must be created once, or every render makes a new timer. It must also see current state:

```js
function useDebounced(fn, ms) {
  const latest = useStableCallback(fn);
  const debounced = useMemo(() => debounce(latest, ms), [latest, ms]);
  useEffect(() => () => debounced.cancel(), [debounced]);
  return debounced;
}
```

Keep the input's own state update immediate; debounce only the expensive work such as the request.

## 9. Layout and flicker

- Measuring the DOM in `useEffect` and then adjusting can flash the wrong layout. Use `useLayoutEffect`, which runs before paint.
- It blocks painting, so use it only for this.
- It does not run on the server. With SSR, render a placeholder until mounted.

## 10. Portals and stacking

- `overflow: hidden` clips absolute children. `position: fixed` escapes that, but `transform` on an ancestor changes what it is fixed to.
- Nothing escapes a stacking context through `z-index`. Render modals, menus and tooltips with `createPortal`.
- Portalled content still follows the React tree for context, re-renders and synthetic events.
- It follows the DOM tree for CSS, native listeners and native form submission.

## 11. Data fetching

- Plain fetch works, but you must handle caching, errors and cancellation yourself. A 3rd party library handles much of this. Either way, avoid waterfalls
- Decide what the user should see first, then design loading around that.
- Avoid waterfalls: a child that fetches only after its parent finished loading. Start independent requests together (`Promise.all`, or separate parallel promises so each part renders when ready).
- Browsers limit parallel requests per host on HTTP/1.1, so do not let minor requests block important ones.

## 12. Race conditions

A slow old response can overwrite a newer one. Always cancel or ignore it:

```js
useEffect(() => {
  const controller = new AbortController();
  setError(null);
  fetch(url, { signal: controller.signal })
    .then((res) => {
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      return res.json();
    })
    .then(setData)
    .catch((e) => {
      if (e.name !== 'AbortError') setError(e);
    });
  return () => controller.abort();
}, [url]);
```

## 13. Errors

- A render error with no error boundary unmounts the whole app. Use the framework's error boundaries: check its skill or official docs first.
- Boundaries catch errors from rendering and lifecycle code below them, not from event handlers, timers or promises.
- Use `try/catch` for those. It cannot catch a child component's render error.

## Review checklist

- State as low as possible?
- Any component declared inside a component?
- Stable keys on dynamic lists?
- Does each `memo`, `useMemo`, `useCallback` actually do something?
- Context value memoized?
- Effects cleaned up, requests cancelled?
- Errors handled for both rendering and async code?