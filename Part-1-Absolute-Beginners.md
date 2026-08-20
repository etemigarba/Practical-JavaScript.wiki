# Part 1 — Absolute Beginners

**Slides 4–17 · weeks 1–4 · `src/part1-beginners/`**

Run any file with `node src/part1-beginners/<file>`.

| Slide | Topic                    | File                       | What you leave with                                      |
| ----: | ------------------------ | -------------------------- | -------------------------------------------------------- |
|     5 | Running JavaScript       | `01-running-js.js`         | Console, `<script>`, and `node file.js`                  |
|     6 | Variables and types      | `02-variables-types.js`    | `const` by default, `let` when it changes, `typeof`      |
|     7 | Strings                  | `03-strings.js`            | Template literals; strings are immutable                 |
|     8 | Operators and truthiness | `04-operators.js`          | `===` always; the six falsy values                       |
|     9 | Conditionals             | `05-conditionals.js`       | `if` / ternary / `switch`, and when each fits            |
|    10 | Loops                    | `06-loops.js`              | `for`, `for...of`, `Object.entries`, `break`, `continue` |
|    11 | Functions                | `07-functions.js`          | Return, do not print. One job per function               |
|    12 | Arrays                   | `08-arrays.js`             | Which methods mutate and which copy                      |
|    13 | Objects                  | `09-objects.js`            | Dot vs bracket, `this`, arrays of objects                |
|    14 | Errors and debugging     | `10-errors-debugging.js`   | Read the message; the four errors you meet first         |
|    15 | The DOM                  | `browser/11-dom.{html,js}` | `querySelector`, `textContent`, `addEventListener`       |

## The browser files

```bash
npm run serve:client
# http://localhost:5173/src/part1-beginners/browser/11-dom.html
```

Opening them as `file://` will not work — ES modules and `fetch` need a real origin.

## Common beginner traps in this part

- `'5' + 1` is `'51'`. Convert with `Number()` before arithmetic.
- `marks.sort()` sorts as text: `[10, 2, 33]` stays wrong. Pass a comparator.
- `push` changes the original array; `slice` does not.
- `innerHTML` with user input is an XSS hole. Use `textContent`.
- A function with no `return` returns `undefined`, not the last value.

**Next:** [Capstone 1](Capstones) then [Part 2](Part-2-Intermediate).
