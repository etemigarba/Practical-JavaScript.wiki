# FAQ

**Do I need to pay, register or ask permission to use this course?**
No. MIT licensed, Copyright (c) 2026 Prof. Etemi Joshua Garba. Teach it, edit it,
refactor it, translate it, redistribute it. Keep the licence notice; that is all.
See [ADOPTION.md](../../ADOPTION.md).

**Do I need MongoDB installed?**
No. The API and all 31 tests run on an in-memory repository. Set `MONGODB_URI` only
when you want the real thing.

**Why not TypeScript / React / Docker?**
They are not in the deck. This course teaches the JavaScript underneath them, and
`docs/wiki` points at them as next steps rather than pretending to cover them.

**Why `node:test` instead of Jest, when the slide says Jest?**
Jest needs an experimental flag for native ES modules; `node:test` is built in and
reads almost identically. Both are explained in [Testing](../testing.md), including
how to convert the suite to Jest in two steps.

**Why `bcryptjs` instead of `bcrypt`?**
Identical API, pure JavaScript, no native build tools — so `npm install` works on
every student machine. Documented in the
[slide-to-code map](../slide-to-code-map.md).

**Can I open the HTML files by double-clicking them?**
No — ES modules and `fetch` need a real origin. Run `npm run serve:client`.

**Something is broken.**
[Troubleshooting](../troubleshooting.md), then open an issue with the file, the
command, your `node -v`, and the error.

**Can I use AI on the coursework?**
Yes, and you must log it — 10% of the mark. Record what you rejected and why.

**I finished. What now?**

- **A framework** — React or Vue. You already know the state → render loop.
- **TypeScript** — types on the JavaScript you already write.
- **Read the docs** — MDN for the language; official docs for every library.
- **Build in public** — one small repository a month beats one tutorial a week.

Resources: MDN Web Docs (developer.mozilla.org) · JavaScript.info · Node.js and
Express official docs · MongoDB University.

**Can I contribute a fix?**
Please. [CONTRIBUTING.md](../../CONTRIBUTING.md).
