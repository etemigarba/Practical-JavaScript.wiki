# Part 2 — Intermediate

**Slides 18–33 · weeks 5–8 · `src/part2-intermediate/`**

| Slide | Topic                       | File                      | What you leave with                                      |
| ----: | --------------------------- | ------------------------- | -------------------------------------------------------- |
|    19 | map, filter, reduce         | `01-map-filter-reduce.js` | Transformation instead of loops                          |
|    20 | Destructuring, spread, rest | `02-destructuring.js`     | Copy before you mutate; shallow copies are shallow       |
|    21 | `?.` and `??`               | `03-safe-access.js`       | Default only for `null`/`undefined`, not for `0` or `''` |
|    22 | Scope and closures          | `04-closures.js`          | Private state; why `let` and `var` differ in a loop      |
|    23 | `this` and binding          | `05-this-binding.js`      | Methods regular, callbacks arrow                         |
|    24 | Classes and prototypes      | `06-classes.js`           | `extends`, `super`, `#private`, `static`                 |
|    25 | Modules                     | `07-modules.js`           | Named vs default; ESM vs CommonJS                        |
|    26 | Callbacks → promises        | `08-promises.js`          | Flat chains, one `catch`                                 |
|    27 | async / await               | `09-async-await.js`       | `try`/`catch`; `Promise.all` for independent work        |
|    28 | fetch                       | `10-fetch.js`             | `res.ok`; loading / success / error are all the feature  |
|    29 | JSON and localStorage       | `11-json-storage.js`      | Parse defensively; storage is not secret                 |
|    30 | The event loop              | `12-event-loop.js`        | Microtasks before timers; never block                    |
|    31 | npm and tooling             | `package.json`            | Scripts, lockfiles, dev vs runtime dependencies          |

## Support files

- **`fixtures.js`** — the three-student roster used across the part.
- **`fake-api.js`** — `getUser` / `getOrders` in both callback and promise form. The
  slides call these without defining them; here they exist, so the examples run.
- **`modules/math.js`, `modules/math.cjs`** — the two module systems side by side.

## Where people get stuck

- Forgetting `return` inside `.then()` — the chain silently receives `undefined`.
- `await` in a loop over independent work: use `Promise.all`.
- `fetch` does not throw on 404. Check `res.ok` yourself.
- `sort` mutates. `[...list].sort()`.
- `0 || fallback` gives the fallback; `0 ?? fallback` gives `0`.

**Next:** [Capstone 2](Capstones) then any [Part 3 track](Home).
