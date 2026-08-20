# Part 3 · Track A — Frontend (UI and UX)

**Slides 35–40 · week 9 · `src/part3-advanced/track-a-frontend/`**

Build a maintainable interface with no framework, so frameworks make sense later.

```bash
npm run serve:client
# http://localhost:5173/src/part3-advanced/track-a-frontend/browser/
```

| Slide | Topic                          | File                                                                |
| ----: | ------------------------------ | ------------------------------------------------------------------- |
|    36 | Components without a framework | `browser/components.{html,js}`, `browser/components/StudentCard.js` |
|    37 | State in, render out           | `browser/state-render.{html,js}`                                    |
|    38 | Events at scale                | `browser/events.{html,js}`                                          |
|    39 | Accessibility and UX           | `browser/accessibility.{html,js}`                                   |
|    40 | Build tooling with Vite        | `vite-upgrade.md`                                                   |

## The four ideas

1. **A component is a function** — data in, DOM node out. No hidden state, no
   surprises. This is what React does; here you do it by hand once.
2. **One source of truth** — state lives in one object, `setState` is the only writer,
   `render()` is the only place that touches the DOM. Every bug has one place to look.
3. **Delegation** — one listener on the container survives every re-render and costs
   one handler instead of a thousand. Debounce input, throttle scroll.
4. **Accessibility is not a phase** — semantic elements, a label per input, a visible
   focus ring, `aria-live` for async changes, 4.5:1 contrast, and never colour alone.

## The accessibility checklist (slide 39)

- [ ] Semantic HTML first — a `div` with `onclick` is not keyboard reachable
- [ ] Every input has a `<label for>` or `aria-label`; placeholders are not labels
- [ ] Tab through the whole feature: visible focus, no traps
- [ ] Async results, errors and counts announced with `aria-live`
- [ ] Contrast 4.5:1; state never signalled by colour alone
- [ ] `prefers-reduced-motion`, resizable text and dark mode respected

## Why no framework here

Everything in this track transfers unchanged to React, Vue or Svelte — those tools
automate the state→render loop you build by hand in `state-render.js`. Learn the loop
first and the framework becomes a convenience rather than a mystery.
