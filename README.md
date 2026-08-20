# Wiki source

These pages are the source for the repository's **GitHub Wiki**. Each file is a
standalone wiki page; links use wiki page names, not file paths.

## Publishing

```bash
git clone https://github.com/<user>/<repo>.wiki.git
cp docs/wiki/*.md <repo>.wiki/
cd <repo>.wiki && git add . && git commit -m "Publish course wiki" && git push
```

`_Sidebar.md` renders as the navigation sidebar on every page.

| File                           | Page                     |
| ------------------------------ | ------------------------ |
| `Home.md`                      | Landing page             |
| `Getting-Started.md`           | Install and first run    |
| `Part-1-Absolute-Beginners.md` | Part 1                   |
| `Part-2-Intermediate.md`       | Part 2                   |
| `Part-3-Track-A-Frontend.md`   | Track A                  |
| `Part-3-Track-B-Logic.md`      | Track B                  |
| `Part-3-Track-C-Backend.md`    | Track C                  |
| `Capstones.md`                 | The three projects       |
| `Assessment.md`                | Weights and marking      |
| `FAQ.md`                       | Questions and next steps |
