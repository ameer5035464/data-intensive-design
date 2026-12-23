# data-intensive-design

A skill for Claude that helps design, build and review software that stays correct when things go wrong, copes with real growth, and is safe to change.

- **New projects:** starts from what must never go wrong and the expected load, then the simplest design that fits. Records decisions in `DATA_DESIGN.md`.
- **Every change to stored data:** applies 12 ground rules on constraints, race conditions, retries, migrations and more.
- **Existing projects:** reviews the code with a checklist ordered by damage.

## Install

**Claude app:** download `data-intensive-design.skill` from this repository, then open Plugins, choose Add, then Upload plugin.

**Claude Code:**

```
/plugin marketplace add ameer5035464/data-intensive-design
/plugin install data-intensive-design@data-intensive-design-marketplace
```

## Try it

> Review this project using data-intensive-design and show me the most serious risks first.

## Credit

Inspired by *Designing Data-Intensive Applications* by Martin Kleppmann (O'Reilly, 2017). This is an independent, unofficial project, written in its own words. It is not affiliated with or endorsed by the author or publisher, and it does not replace the book, which is well worth reading.

Database behaviour changes between versions. Check `engine-notes.md` against current documentation before relying on it.
