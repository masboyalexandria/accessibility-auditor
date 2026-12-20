# Accessibility audit — https://masboyalexandria.hashnode.dev

**Score: 92/100** · 0 critical · 2 major · 0 minor

Score formula: 100 − 8×critical − 4×major − 2×minor (floor 0).

## Measured facts

| Check | Result |
|---|---|
| Elements scanned | 189 |
| Headings (h1 count) | 5 (1) |
| Images | 0 — alt coverage 100% (0 missing, 0 decorative-empty) |
| Form controls | 0 — 0 unlabeled |
| Contrast pairs measured | 0 — 0 failing |

## Findings (fix list, worst first)

- **[MAJOR]** WCAG 2.4.4 / 4.1.2 · line 1 — Link to "https://masboyalexandria.hashnode.dev/cdn-cgi/cont" has no accessible name (no text, no aria-label).
  Fix: Add link text or an aria-label describing the destination.
- **[MAJOR]** WCAG 4.1.2 · line 1 — aria-hidden="true" on focusable <a> — keyboard users can tab to invisible content.
  Fix: Remove aria-hidden or make the element non-focusable.

## Honest limits

Static analysis of the delivered HTML: it cannot verify live keyboard tab order, screen-reader announcements, focus visibility, or JS-rendered content. Contrast uses a simplified cascade (descendant selectors and :root variables supported; child/sibling combinators, media queries, external stylesheets and gradients are not resolved — pages styled only by external CSS report 0 contrast pairs rather than guessing). This is an engineering audit input, not a legal WCAG conformance attestation.

