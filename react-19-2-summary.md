# React 19.2 Release Summary

**Release Date:** October 1, 2025  
**Third release in the last year** (following React 19 in December and React 19.1 in June)

## 🆕 New React Features

### `<Activity />` Component
- Break your app into controllable and prioritizable "activities"
- Alternative to conditional rendering
- **Two modes:**
  - `visible`: Shows children, mounts effects, allows normal updates
  - `hidden`: Hides children, unmounts effects, defers updates until React has nothing else to work on
- **Use cases:**
  - Pre-render hidden parts users might navigate to next
  - Save state when users navigate away
  - Load data, CSS, and images in background
  - Maintain state for back navigation (input fields, etc.)

```jsx
// Before
{isVisible && <Page />}

// After
<Activity mode={isVisible ? 'visible' : 'hidden'}>
  <Page />
</Activity>
```

### `useEffectEvent` Hook
- Solves the problem of effects re-running when non-essential dependencies change
- Separates "event" logic from effect dependencies
- **Key benefits:**
  - Prevents unnecessary effect re-runs
  - Always sees latest props and state
  - Should NOT be in dependency array
- **Requirements:**
  - Must be declared in same component/hook as the effect
  - Need `eslint-plugin-react-hooks@6.1.0` for proper linting

```jsx
// Before - theme change causes reconnection
useEffect(() => {
  const connection = createConnection(serverUrl, roomId);
  connection.on('connected', () => {
    showNotification('Connected!', theme);
  });
  connection.connect();
  return () => connection.disconnect();
}, [roomId, theme]); // theme causes unnecessary reconnects

// After - theme change doesn't cause reconnection
const onConnected = useEffectEvent(() => {
  showNotification('Connected!', theme);
});

useEffect(() => {
  const connection = createConnection(serverUrl, roomId);
  connection.on('connected', () => {
    onConnected();
  });
  connection.connect();
  return () => connection.disconnect();
}, [roomId]); // Only roomId matters for connection
```

### `cacheSignal`
- Know when `cache()` lifetime is over
- Allows cleanup/abort work when cached result no longer needed
- **Triggers when:**
  - React completes rendering successfully
  - Render is aborted
  - Render fails

```jsx
import { cache, cacheSignal } from 'react';

const dedupedFetch = cache(fetch);

async function Component() {
  await dedupedFetch(url, { signal: cacheSignal() });
}
```

### Performance Tracks
- New Chrome DevTools performance profiles
- **Two custom tracks:**
  1. **Scheduler ⚛**: Shows React work priorities (blocking vs transition), update scheduling, render timing
  2. **Components ⚛**: Shows component tree rendering, effects, mount/blocked states

## 🌐 New React DOM Features

### Partial Pre-rendering
- Pre-render static parts of app ahead of time
- Serve from CDN, then resume with dynamic content
- **New APIs:**
  - `prerender()` with AbortController
  - `resume()` for SSR streams
  - `resumeAndPrerender()` for SSG static HTML

```jsx
// Pre-render
const {prelude, postponed} = await prerender(<App />, {
  signal: controller.signal,
});

// Resume for SSR
const resumeStream = await resume(<App />, postponed);

// Resume for SSG
const { prelude } = await resumeAndPrerender(<App />, postponedState);
```

## 📋 Notable Changes

### Batching Suspense Boundaries for SSR
- **Fixed behavioral bug** between client and server rendering
- Suspense boundaries now batch reveals for short time
- More content revealed together (better UX)
- Prepares for `<ViewTransition>` support
- **Smart heuristics:** Stops batching if approaching 2.5s LCP threshold

### SSR: Web Streams Support for Node.js
- `renderToReadableStream` now available for Node.js
- `prerender` now available for Node.js
- New resume APIs available for Node.js

### `eslint-plugin-react-hooks` v6
- **Breaking:** Flat config by default in `recommended` preset
- **Migration:** Use `recommended-legacy` for legacy config
- New React Compiler powered rules (opt-in)

### Updated `useId` Prefix
- **Changed from:** `:r:` (19.0.0) or `«r»` (19.1.0)
- **Changed to:** `_r_`
- **Reason:** Support View Transitions and XML 1.0 name compatibility

## 🐛 Key Bug Fixes

### React Core
- Fixed infinite `useDeferredValue` loop in popstate events
- Fixed crash when submitting forms with Client Actions
- Fixed stack overflow on wide trees during Hot Reload
- Improved component stacks in various places
- Fixed bug with `React.use` inside `React.lazy` components

### React DOM
- Stopped warnings for ARIA 1.3 attributes
- Fixed deeply nested Suspense issues
- Avoided hanging when suspending after aborting during render

## 🔗 Important Links
- [Activity docs](/reference/react/Activity)
- [cacheSignal docs](/reference/react/cacheSignal)
- [React Performance Tracks docs](/reference/dev-tools/react-performance-tracks)
- [Full Changelog](https://github.com/facebook/react/blob/main/CHANGELOG.md)

## 💡 Key Takeaways
1. **Performance Focus:** New tools for better performance monitoring and optimization
2. **Developer Experience:** Better hooks (`useEffectEvent`) and debugging tools
3. **SSR Improvements:** Better streaming, partial pre-rendering capabilities
4. **Future-Ready:** Preparing for View Transitions and advanced rendering patterns
