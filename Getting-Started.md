# Getting Started

## Prerequisites

- **Node.js 20 LTS or newer** (22 recommended) — `node -v`
- **npm 10+** — ships with Node
- A current browser
- Git
- _Optional:_ VS Code with the ESLint and Prettier extensions
- _Optional:_ MongoDB — only for Track C on a real database

## Install

```bash
git clone <your-fork-url> practical-javascript
cd practical-javascript
npm install
npm test
```

31 passing tests means the whole repository works on your machine.

## Your first five minutes

```bash
node src/part1-beginners/02-variables-types.js
node src/part2-intermediate/01-map-filter-reduce.js
npm run serve:client     # then open http://localhost:5173/
npm start                # the API on http://localhost:4000/health
```

## The commands you will use

| Command                | Does                                         |
| ---------------------- | -------------------------------------------- |
| `npm test`             | Run every test                               |
| `npm run lint`         | ESLint                                       |
| `npm run format`       | Prettier, writes changes                     |
| `npm start`            | Track C API on :4000                         |
| `npm run dev`          | Same API, restarts on save                   |
| `npm run serve:client` | Static server on :5173 for the browser demos |

## How to study this repository

1. Read the slide.
2. Run the file named in [the slide-to-code map](../slide-to-code-map.md).
3. **Break it.** Change a value, delete a line, predict the error, check.
4. Do the lab from an empty file. Reading code is not learning code.

Stuck? [Troubleshooting](../troubleshooting.md).
