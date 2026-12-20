# a11y-auditor

**See it:** real sample output from a real run below · **More skills by Mas Boy on Agensi:** [Mas Boy on Agensi](https://www.agensi.io/r/MASBOY?to=/creators/masboyalexandria) (affiliate link)

![logo](logo.png)

This repository is a **showcase**: it shows real output from real runs. The full skill (script + instructions) is available on Agensi.

## Proof (real runs, 2 Dec 2026)

| Subject | Score | Critical/Major/Minor | Sample |
|---|---|---|---|
| Yield Snapshot landing page | 98/100 | 0/0/1 | [forge-landing-report.md](sample-output/forge-landing-report.md) |
| masboyalexandria.hashnode.dev (live) | 92/100 | 0/2/0 | [hashnode-home-report.md](sample-output/hashnode-home-report.md) |
| Planted-defect fixture (17 violations, 17/17 caught) | 28/100 | 4/7/6 | [broken-page-report.md](sample-output/broken-page-report.md) |

Score formula: 100 - 8xcritical - 4xmajor - 2xminor. Contrast ratios are computed from the page's own CSS (body 15.88:1, CTA 5.76:1 on the landing page; #999-on-white 2.85:1 on the fixture).

## Sample output (real run, excerpt)

From `broken-page-report.md`:

```markdown
# Accessibility audit — examples/broken-page.html

**Score: 28/100** · 4 critical · 7 major · 6 minor

Score formula: 100 − 8×critical − 4×major − 2×minor (floor 0).

## Measured facts

| Check | Result |
|---|---|
| Elements scanned | 23 |
| Headings (h1 count) | 2 (1) |
| Images | 2 — alt coverage 50% (1 missing, 0 decorative-empty) |
| Form controls | 2 — 1 unlabeled |
| Contrast pairs measured | 1 — 1 failing |

## Contrast (computed from the page's own CSS)

| Text | Background | Ratio | Needs | Verdict | Example |
|---|---|---|---|---|---|
| #999999 | #ffffff | 2.85:1 | 4.5:1 | **FAIL** | <p> "This gray text on white fails contrast." |

## Findings (fix list, worst first)

- **[CRITICAL]** WCAG 3.1.1 · line 2 — Missing lang attribute on <html> — screen readers cannot pick the right pronunciation.
  Fix: Add lang="en" (or the page language) to the <html> tag.
- **[CRITICAL]** WCAG 1.1.1 · line 7 — <img src="team-photo.jpg"> has no alt attribute.
  Fix: Add alt text describing the image, or alt="" if purely decorative.
- **[CRITICAL]** WCAG 1.3.1 / 4.1.2 · line 10 — <input type="email"> has no associated label (placeholder only — disappears on input).
  Fix: Add a <label for="…"> or aria-label naming this field.
- **[CRITICAL]** WCAG 1.4.3 · line 14 — Contrast 2.85:1 for #999999 text on #ffffff (<p> "This gray text on white fails contrast.") — needs 4.5:1.
  Fix: Change text color to #757575 (verified 4.61:1) or darken the background.
- **[MAJOR]** WCAG 2.4.2 · line 1 — Missing or empty <title>.
  Fix: Add a descriptive <title>.
- **[MAJOR]** WCAG 1.3.1 · line 6 — Heading level skips from h1 to h3: "Skipped a level".
  Fix: Use h2 here or add the missing level.
- **[MAJOR]** WCAG 2.4.4 / 4.1.2 · line 16 — Link to "/about" has no accessible name (no text, no aria-label).
  Fix: Add link text or an aria-label describing the destination.
- **[MAJOR]** WCAG 4.1.2 · line 17 — Button has no accessible name.
  Fix: Add visible text or an aria-label.
- **[MAJOR]** WCAG 2.1.1 · line 18 — <div role="button"> is not keyboard-focusable (no tabindex).
  Fix: Use a real <button>, or add tabindex="0" plus Enter/Space handlers.
- **[MAJOR]** WCAG 4.1.2 · line 19 — Unknown ARIA role "banana" on <div> — assistive tech will ignore it.
  Fix: Use a valid ARIA role or a native element.
- **[MAJOR]** WCAG 4.1.2 · line 20 — aria-hidden="true" on focusable <a> — keyboard users can tab to invisible content.
  Fix: Remove aria-hidden or make the element non-focusable.
- **[MINOR]** WCAG — · line 1 — No viewport meta tag — mobile zoom/layout may suffer.
  Fix: Add <meta name="viewport" content="width=device-width, initial-scale=1">.
- **[MINOR]** WCAG 2.4.1 · line 1 — No skip-to-content link among the first links.
  Fix: Add <a href="#main">Skip to content</a> as the first focusable element.
- **[MINOR]** WCAG 1.1.1 · line 8 — Alt text looks like a filename: "logo.png".
  Fix: Describe the image content, not its file name.
- **[MINOR]** WCAG 2.4.4 · line 15 — Generic link text "click here" — meaningless out of context.
  Fix: Name the destination, e.g. "Read the pricing guide".
- **[MINOR]** WCAG 2.4.3 · line 21 — Positive tabindex="3" on <span> hijacks natural tab order.
  Fix: Use tabindex="0" and fix DOM order instead.
- **[MINOR]** WCAG 4.1.1 · line 23 — Duplicate id "dup" (first at line 22).
  Fix: Make ids unique — label/ARIA references break otherwise.

## Honest limits

Static analysis of the delivered HTML: it cannot verify live keyboard tab order, screen-reader announcements, focus visibility, or JS-rendered content. Contrast uses a simplified cascade (descendant selectors and :root variables supported; child/sibling combinators, media queries, external stylesheets and gradients are not resolved — pages styled only by external CSS report 0 contrast pairs rather than guessing). This is an engineering audit input, not a legal WCAG conformance attestation.
```

## Get the full skill

**→ [Mas Boy's creator profile on Agensi](https://www.agensi.io/r/MASBOY?to=/creators/masboyalexandria)** — $9.99; the direct listing link replaces this line the moment it goes live.

## Pair it with

Pairs with our launch stack: Landing Page Builder builds the page, SEO Fixer makes it rank, GEO Fixer gets it cited by AI search — Accessibility Auditor makes sure everyone can actually use it. See the creator profile for the full kit.

---

Disclosure: links to Agensi on this page are affiliate links — if you sign up through them, Mas Boy may earn a commission at no extra cost to you.
