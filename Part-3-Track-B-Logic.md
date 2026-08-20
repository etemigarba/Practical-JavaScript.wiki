# Part 3 · Track B — Logic (Algorithms and Data Structures)

**Slides 41–47 · week 10 · `src/part3-advanced/track-b-logic/`**

Choose the right structure, then measure before you optimise.

| Slide | Topic                     | Demo                        | Importable      |
| ----: | ------------------------- | --------------------------- | --------------- |
|    42 | Complexity                | `01-complexity.js`          | —               |
|    43 | Map and Set               | `02-map-and-set.js`         | —               |
|    44 | Stack and Queue           | `03-stack-queue.js`         | `structures.js` |
|    45 | Recursion and memoisation | `04-recursion.js`           | `algorithms.js` |
|    46 | Sorting and searching     | `05-sorting-searching.js`   | `algorithms.js` |
|    47 | Everyday algorithms       | `06-everyday-algorithms.js` | `utils.js`      |

The demo files print; the importable files export. `tests/utils.test.js` covers the
importable ones — 16 assertions you can read as a specification.

## Complexity, in the terms you meet daily

| Class      | Looks like                                           |
| ---------- | ---------------------------------------------------- |
| O(1)       | `map.get`, `obj.key`, `arr[i]`, `push`               |
| O(log n)   | binary search on sorted data                         |
| O(n)       | `map`, `filter`, `includes`, one pass                |
| O(n log n) | `sort` — the practical ceiling                       |
| O(n²)      | a loop inside a loop, or `includes()` inside `map()` |

**The fix**, and it is nearly always this one: index once into a `Set` or `Map`, then
look up. `01-complexity.js` measures the difference on 4,000 records — roughly ten
times faster, and the gap widens with n.

## The five functions you will actually write

`groupBy` · `paginate` · `unique` · `sortBy` · `sum` — small, named, pure, in
`utils.js`, unit tested. Write them once and stop rewriting them in every component.

## Practice

- Reduce one O(n²) report in your own code to O(n) and prove it with `console.time`.
- Implement `Queue` with a head pointer and explain why `Array.shift()` is O(n).
- Memoise a recursive function and explain what the cache key must be.
