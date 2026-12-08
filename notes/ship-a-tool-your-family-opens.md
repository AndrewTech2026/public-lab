# Ship a tool your family opens

Shipped **2026-12-09** (twice-weekly cadence).

Live demo: [今天玩什么 · toy-picker](https://andrewtech2026.github.io/toy-picker/) · repo: [`AndrewTech2026/toy-picker`](https://github.com/AndrewTech2026/toy-picker)

## Problem

Agent notes and checklists are easy to publish. A stranger (or your own household) rarely *opens* them twice.

This week’s real ask was narrower: a parent staring at a pile of toys, deciding “what do we play today?” Decision fatigue beats any architecture essay. The product had to work offline on a phone, keep a personal toy list, and remember what actually got played — not sync to a backend.

## What I shipped

One static page on GitHub Pages (`index.html` only):

| Surface | Behavior |
|---------|----------|
| Draw | Shake / draw one / draw three / “pick for me”, with category filters |
| Skip | “Don’t want this today” is a first-class action, not a failed draw |
| Log | After play: like / meh / never again + rough duration |
| Review | Filter history to see what stuck |
| Library | Add/edit toys; seed defaults; restore defaults |
| Survive refresh | `localStorage` + export / import backup |

No account, no server, no “AI recommends Montessori.” The interesting loop is **draw → play → log → review**, so the lottery gets smarter for *this* kid without a model.

## What I’d do next

- Treat “will a non-engineer open this tomorrow?” as a ship gate for at least one public artifact a month.
- For local-first tools: backup/export on day one — phones get wiped; feelings about a toy list don’t.
- Keep the demo link in the repo `homepage` field so GitHub itself is the install path.
- Resist feature gravity (accounts, clouds, recommendation engines) until the household has used the dumb version for a week.

## Anti-goal

Farming green squares with another abstract reliability note while the only user-facing thing that week stays private. This slot exists because a family tool went public on Pages first; the lesson is the secondary artifact.
