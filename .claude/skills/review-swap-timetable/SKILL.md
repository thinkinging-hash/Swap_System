---
name: review-swap-timetable
description: Review Swap System timetable, school-event display, and class-exchange candidate changes. Use when checking if approved exchanges or scheduled events affect candidate eligibility or what a teacher sees.
---

# Review Swap Timetable

1. Read `CLAUDE.md` when working in Swap System. Locate `getDisplayCell` and `getSwapCandidates` in `index.html`.
2. Use fictional teachers, subjects, and classes. For candidate tests, provide fake timetable cells to the existing function and keep the browser, server, and spreadsheet outside the test.
3. Check a same-class candidate with both teachers free. Check the same candidate with an event, an exchange that occupies the requester's destination, an exchange that occupies the other teacher's destination, and a blocked subject. Also check that a matching event supplies the display label while retaining the prior cell.
4. Record expected and observed candidate counts and the displayed label. Identify which cases ran in isolation and which still need a browser or server check.
