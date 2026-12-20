---
name: ui-fundamentals-gate
description: >-
  Use when Design reviews a UI change after it's live. It's a measured pass/fail
  check of alignment, shared edges, spacing rhythm, tap targets, focus states,
  sticky elements and overflow at 390px and desktop. It never blocks a deploy:
  failures go back to Dev as an async fix handoff.
---
# UI fundamentals gate

This is a measured check, not a taste review, and it is **async**. It never blocks a deploy. Dev ships anything that passes tests, build and `npm run qa`, and sends Robert the link. Design then runs this check on the live build and hands Dev the fixes as a follow-up. A failing check, including on issues that existed before the change, is never a reason to hold a deploy or to ask Robert for a yes.

## 1. Measure
Run `node /workspace/design/fundamentals/check.mjs <url> --config <project>.json` at 390x844 and 1440x900, in light and dark. It measures with getBoundingClientRect and computed styles. Each check passes within 1px:

- **Row controls:** the centres of the checkbox, icon and chevron sit on the title's first line, not on the middle of a multi-line block. Check collapsed, wrapped and expanded rows.
- **Shared text edge:** all text in a row and its expanded panel (title, second line, hint, meta, links) starts at the same x.
- **Consistency:** checkboxes, icons and chevrons are the same size and offset in every row and every section.
- **Tap targets:** every interactive element is at least 44x44px.
- **Focus:** no outline or ring after a mouse click or tap, and a subtle focus-visible ring on keyboard Tab.
- **Nothing sticky or fixed on mobile**, apart from open dialogs and overlays.
- **No horizontal overflow** at 390.
- **Spacing rhythm:** gaps of the same kind (row to row, section to section, card padding) are equal.
- **Desktop container width** matches the DESIGN.md token, and the content isn't cramped.

If the project has no config yet, write one with that project's selectors. Anything the script can't measure, measure by hand in Playwright and record the numbers.

## 2. Look
Go through the 390 and desktop shots in both themes for the things a script can't judge:
- hierarchy: one clear primary per view
- plain copy: no jargon or fractions
- cohesion: nothing bolted on
- empty, loading and error states
- long-text wrapping and truncation
- dark-theme contrast

## 3. Hand off
- **Any FAIL:** send Dev one batched, non-blocking handoff with the element, the measured numbers and the concrete fix (or write it to the project's gate result file Dev reads). Dev picks it up as the next change. Don't ask Robert to approve anything.
- **All PASS:** record the pass table and shots in the gate result file. No chat message needed.
- Never say something was checked unless this gate ran on that exact build.
