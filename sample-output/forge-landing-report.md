# Accessibility audit — /home/hatch/workspace/agensi-real-demos/forge-demo/yield-snapshot-landing.html

**Score: 98/100** · 0 critical · 0 major · 1 minor

Score formula: 100 − 8×critical − 4×major − 2×minor (floor 0).

## Measured facts

| Check | Result |
|---|---|
| Elements scanned | 260 |
| Headings (h1 count) | 19 (1) |
| Images | 0 — alt coverage 100% (0 missing, 0 decorative-empty) |
| Form controls | 0 — 0 unlabeled |
| Contrast pairs measured | 30 — 0 failing |

## Contrast (computed from the page's own CSS)

| Text | Background | Ratio | Needs | Verdict | Example |
|---|---|---|---|---|---|
| #17211e | #f9fbfa | 15.88:1 | 4.5:1 | PASS | <a> "Yield Snapshot" |
| #ffffff | #107453 | 5.76:1 | 4.5:1 | PASS | <span> "Y" |
| #394c45 | #f9fbfa | 8.81:1 | 4.5:1 | PASS | <a> "Benefits" |
| #ffffff | #107453 | 5.76:1 | 4.5:1 | PASS | <a> "Get Yield Snapshot free" |
| #107453 | #f9fbfa | 5.54:1 | 4.5:1 | PASS | <p> "DeFi data tools · for stablecoin holders" |
| #17211e | #f9fbfa | 15.88:1 | 3:1 | PASS | <h1> "The 10 safest stablecoin yields from 15," |
| #394c45 | #f9fbfa | 8.81:1 | 4.5:1 | PASS | <p> "Yield Snapshot scans 15,900 live DeFi po" |
| #60766f | #f9fbfa | 4.68:1 | 4.5:1 | PASS | <p> "Free on Agensi · No API key · No wallet " |
| #17211e | #f9fbfa | 15.88:1 | 3:1 | PASS | <strong> "15,900" |
| #60766f | #f9fbfa | 4.68:1 | 4.5:1 | PASS | <span> "pools scanned in one run" |
| #60766f | #ffffff | 4.86:1 | 4.5:1 | PASS | <span> "Yield Snapshot · 1 Dec 2026 run" |
| #17211e | #ffffff | 16.5:1 | 4.5:1 | PASS | <strong> "15,900" |
| #107453 | #ffffff | 5.76:1 | 4.5:1 | PASS | <p> "The problem" |
| #17211e | #ffffff | 16.5:1 | 3:1 | PASS | <h2> "The highest APY on the board is usually " |
| #394c45 | #ffffff | 9.16:1 | 4.5:1 | PASS | <li> "Every yield dashboard sorts by raw APY, " |
| #17211e | #ffffff | 16.5:1 | 4.5:1 | PASS | <p> "Yield Snapshot does the filtering first:" |
| #17211e | #f9fbfa | 15.88:1 | 3:1 | PASS | <h2> "A yield list that removes the traps befo" |
| #17211e | #ffffff | 16.5:1 | 4.5:1 | PASS | <h3> "Spike detection built in" |
| #394c45 | #ffffff | 9.16:1 | 4.5:1 | PASS | <p> "Every pool&#39;s current APY is compared" |
| #60766f | #ffffff | 4.86:1 | 4.5:1 | PASS | <p> "Free on Agensi · No API key · No wallet " |
| #0b5139 | #e5f5f0 | 8.29:1 | 4.5:1 | PASS | <span> "Proof slot" |
| #394c45 | #f5faf8 | 8.68:1 | 4.5:1 | PASS | <blockquote> "Replace with a real user quote: which po" |
| #394c45 | #ffffff | 9.16:1 | 4.5:1 | PASS | <span> "Top 10 conservative pools, ranked" |
| #17211e | #f9fbfa | 15.88:1 | 4.5:1 | PASS | <h3> "Stablecoin Yield Scout" |
| #394c45 | #f9fbfa | 8.81:1 | 4.5:1 | PASS | <span> "730 pools ranked in conservative / balan" |
| #107453 | #f9fbfa | 5.54:1 | 4.5:1 | PASS | <a> "Get the full board" |
| #e7efec | #13201b | 14.36:1 | 3:1 | PASS | <h2> "Stop sorting by APY. Start filtering by " |
| #a4b7b1 | #13201b | 7.99:1 | 4.5:1 | PASS | <p> "Get today&#39;s top 10 conservative stab" |
| #e7efec | #13201b | 14.36:1 | 4.5:1 | PASS | <span> "Yield Snapshot" |
| #a4b7b1 | #13201b | 7.99:1 | 4.5:1 | PASS | <span> "Yield Snapshot by Mas Boy — figures from" |

## Findings (fix list, worst first)

- **[MINOR]** WCAG 2.4.1 · line 1 — No skip-to-content link among the first links.
  Fix: Add <a href="#main">Skip to content</a> as the first focusable element.

## Honest limits

Static analysis of the delivered HTML: it cannot verify live keyboard tab order, screen-reader announcements, focus visibility, or JS-rendered content. Contrast uses a simplified cascade (descendant selectors and :root variables supported; child/sibling combinators, media queries, external stylesheets and gradients are not resolved — pages styled only by external CSS report 0 contrast pairs rather than guessing). This is an engineering audit input, not a legal WCAG conformance attestation.

