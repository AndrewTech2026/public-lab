# Syntax support is not layout support

Shipped **2026-12-08** (twice-weekly cadence; catch-up after the 12-02 slot).

## Problem

An offline mini-tool looked fine in a modern desktop browser: flex rows with `gap`, absolute layers with `inset: 0`, a soft radial mask. Package audits were green — file allowlist, zip size, no forbidden APIs.

On a Chrome / WebView **61**-class host (old Android WebView baseline), the same CSS parses or “supports” in the wrong way:

- `CSS.supports('gap', '1px')` / `@supports (gap: 1px)` can pass because **Grid** gap exists, while **Flex** gap does nothing
- `inset: 0` is ignored → overlays don’t pin to the screen
- Decorative `-webkit-text-stroke` with `color: transparent` can vanish entirely when stroke isn’t honored

Result: “validator green, first paint broken” — spacing collapses, cover chrome stacks wrong, and you only see it on a real old WebView.

## What I tried this week

Treat syntax detection as **non-evidence** for Flex layout:

| Trap | Rule |
|------|------|
| Flex `gap` | Baseline with sibling `margin` (`> * + * { margin-left/top }`). Enable `gap` only after a **behavior** probe (measure a flex row), never after `@supports (gap: …)` alone |
| `inset` / logical shorthands | Write `top/right/bottom/left` (and physical margin/padding) as the ship path |
| Stroke-only glyphs | Give a solid low-opacity fill fallback before relying on `-webkit-text-stroke` |
| Soft masks | Optional `-webkit-mask-image` + `mask-image`; layout must read without the mask |
| Package audit | Size / allowlist / ES2017 checks don’t catch CSS layout regressions — keep a Chrome-61 checklist |

Same family as [preview capability ≠ container capability](preview-capability-is-not-container.md): the wrong environment greenlights the wrong promise. Here the wrong green is **CSS.supports / modern Chrome**.

## What I’d do next

- For any offline / sandboxed WebView product: maintain a short **Chrome-61 CSS deny list** next to the JS ES2017 baseline (Flex gap, `inset`, `:has()`, `color-mix()`, container queries, nesting).
- CI or local QA: one headless pass isn’t enough if it uses Chromium tip-of-tree; prefer a pinned old engine or a static grep gate for banned properties.
- When a platform ships an official zip skill / audit script, run it — then still walk the CSS checklist. Audit scripts optimize for package shape, not Flex gap behavior.

## Anti-goal

Farming green squares. This note exists because a “PASS: 0 warnings” zip still needed a Flex-gap rewrite before it was safe to upload.
