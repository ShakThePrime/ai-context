---
paths:
  - "**/*.{tsx,jsx,vue,svelte,astro,html}"
---

# Web UI

These rules apply to code that renders HTML in a browser. They add to `ui.md`.

## Semantics and accessibility

- Use semantic HTML. Use buttons for actions, links for navigation, and logical headings and landmarks. Label controls. [MDN HTML accessibility](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/HTML)

## Performance

- Keep content needed for the initial view and primary interaction readily available. Defer substantial, noncritical code or media when that reduces initial work. Do not lazy load the image expected to drive Largest Contentful Paint (LCP). [Optimizing LCP](https://web.dev/articles/optimize-lcp)
- Use the framework's documented route or component splitting when it fits. In browser-rendered React, a large UI that opens on demand can use `lazy` at module scope with a `Suspense` fallback. [React lazy](https://react.dev/reference/react/lazy)
- When a change can materially affect loading or rendering, measure before and after under the same conditions, on a production build where possible. Report the results. [React Profiler](https://react.dev/reference/react/Profiler)

## Browser verification

- Exercise the affected flow at representative narrow and wide viewports. Use Playwright MCP when configured and no built-in browser is available.
