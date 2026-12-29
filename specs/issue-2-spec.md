# Technical Specification — Issue #2

## 1. Issue Overview

| Field       | Value                                                                        |
|-------------|------------------------------------------------------------------------------|
| Title       | Inside the footer, when hover onto the "Cookie Policy" nothing being displayed |
| Description | Hovering "Cookie Policy" in the footer should display text about the policy  |
| Labels      | None (no milestone, no comments)                                             |
| Priority    | Low                                                                          |
| State       | **Closed** as completed on 2026-12-23 by PR #3                               |

## 2. Problem Analysis

**Original cause:** before PR #3, the Cookie Policy link was an `<a>` with a label and a hover highlight, but no tooltip content.

**History of the fix:**

| Commit    | Effect on the footer links |
|-----------|----------------------------|
| `895fa6d` (PR #3) | Added `src/components/Tooltip.jsx`; policy links became focusable `<button>`s wrapped in it |
| `b256a25` (PR #6) | Wrapped "Contact Us" in the same component |
| `aba572b` ("skills") | Removed the `Tooltip` import and replaced all four with inline tooltip markup and longer copy |

**Current state (from code reading, not checked in a browser):**

- The reported symptom is not present: Cookie Policy has inline hover markup in `src/components/Footer.jsx`.
- `aba572b` dropped behavior that PR #3 delivered:
  - The three policy links are `<a>` elements without `href`, so they cannot receive keyboard focus.
  - No tooltip appears on focus, including on "Contact Us" (only `group-hover:` is used).
  - `role="tooltip"` and `aria-describedby` are gone. The hidden tooltip text is now part of each link's content.
- `Tooltip.jsx` has no importers.

The commit message does not say whether this replacement was intentional. Confirm before implementing.

## 3. Proposed Solution

No change is needed for the hover report itself. The optional follow-up restores keyboard and screen-reader support:

- Reuse `Tooltip` for all four links and keep the current, longer copy.
- Use `<button type="button">` for the three policy entries; keep `Link` for "Contact Us".
- Pass title and body to `text` as `<span className="block">` elements. `Tooltip` renders inside a `<span>`, so `<p>` and `<div>` would be invalid there.

**Trade-off:** `Tooltip` differs slightly in look (`w-64`, `text-sm`, translucent gray-800) from the inline version (`w-72`, `text-xs`, gray-900). Adopting it removes four copies of the same markup.

This is follow-up work on a closed issue, so track it in a new issue or reopen #2.

## 4. Step-by-Step Implementation

1. **Confirm intent** — check that the inline markup in `aba572b` was not a deliberate design choice.
2. **Branch** — `fix/footer-tooltip-keyboard-access` off `main`.
3. **Import** — `import { Tooltip } from "./Tooltip";` in `Footer.jsx`.
4. **Replace the four inline tooltips** — wrap each trigger in `Tooltip`, moving the copy into `text`.
5. **Restore focus styles** — `focus-visible:text-white` on triggers, `group-focus-visible:opacity-100` on highlights.
6. **Verify** — run the checks below.

## 5. Verification Strategy

### Unit Tests
- Not available: the project has no test framework, and adding one is out of scope.

### Integration Tests
- Not available, for the same reason.

### Manual Checks
- Hover "Cookie Policy" → title and text appear; they disappear on mouse leave.
- Tab through the footer → each of the four links takes focus and shows its tooltip.
- Screen reader → link name is the label only; tooltip text is read as its description.
- Narrow mobile viewport → tooltips are not clipped (the footer has `overflow-hidden`).
- "Contact Us" click → navigates to `/contact`.
- `npm run build` and `npm run lint` → no new errors.

## 6. Files to Modify

| File Path | Nature of Change |
|-----------|------------------|
| `src/components/Footer.jsx` | Replace inline tooltip markup with `Tooltip`; restore focusable triggers |

## 7. New Files to Create

None.

## 8. Existing Utilities to Leverage

| Utility | Benefit |
|---------|---------|
| `src/components/Tooltip.jsx` | Handles hover, focus and ARIA linkage; currently unused |

## 9. Acceptance Criteria

- Hovering "Cookie Policy" shows text about the policy (the issue's requirement; present in code).
- Follow-up: all four footer links show their tooltip on keyboard focus.
- No automated tests (no framework); manual checks pass.
- No regressions in footer layout or navigation.

## 10. Out of Scope

- Actual policy pages or routes
- Rewriting the policy copy
- Cookie consent banner or preferences
- Touch-specific tooltip behavior
- Adding a test framework
