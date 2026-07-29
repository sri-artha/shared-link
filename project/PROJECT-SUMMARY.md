# AIReady marketing site — design build

A 10-page marketing site for **AIReady** (Artha Learning), built from the site-architecture
wireframe spec in `uploads/wireframe-architecture.html` and styled entirely in the AIReady
design system (Rubik, pastel atmosphere gradient, ink-deep `#1E052E`, purple `#6321A4`).

## Files

Each page is a self-contained Design Component that opens directly in a browser.

| File | Page | Notes |
|---|---|---|
| `Home.dc.html` | Home | 9 sections; animated 4-beat hero (ask → answer → practice → feedback) |
| `Demo Gallery.dc.html` | Demo gallery | Category filters; pulls the live published Google Sheet CSV, falls back to 9 curated demos |
| `Use Cases.dc.html` | 6 use-case pages | One page with a tab switcher + `#coaching`, `#roleplay`, `#feedback`, `#documents`, `#scenarios`, `#custom` anchors |
| `Resources.dc.html` | Resources | Three doors (L&D / IT & security / leadership) with real asset links |
| `Security.dc.html` | Security & data privacy | Patent-pending grounding, IT-review section |
| `Buying Process.dc.html` | How to buy AIReady | 5-step path + "making the case to leadership" |
| `Articles.dc.html` | Articles | Category filters |
| `FAQ.dc.html` | FAQ | 4 accordion groups incl. "How is this different?" |
| `Pricing.dc.html` | Pricing | Business $500/mo vs Enterprise turnkey |
| `Get Started.dc.html` | Get started | Three doors by buyer temperature + "what happens next" |
| `Site Nav.dc.html` | — | Shared fixed 72px nav with Resources dropdown |
| `Site Footer.dc.html` | — | Shared footer + optional CTA band (`showCtaBand`) |
| `AIReady Home.html` | — | Standalone offline export of the home page |
| `assets/` | — | Logos and illustrations copied from the design system |

**Nav and footer are centralized** — every page imports `Site Nav` and `Site Footer`, so
editing those two files updates the whole site.

## Key content decisions

- Hero: "You don't need more content. You need your content to **DO** more." ("DO" in deep purple)
- Primary CTA is **Book a Demo**; the demo-gallery CTA is **Get Inspired** (sitewide)
- Evidence section: three expanded stats — 87% satisfaction, 94.6% skill confidence,
  60% unprompted endorsement — plus a distinguished "Practice, Not Content" whitepaper card
- Benefits and use-case cards use lead-in + bulleted value copy rather than dense paragraphs
- Motion is calm per the design system: 1px hover lift, `scale(0.97)` press,
  4.2s hero beats, full `prefers-reduced-motion` fallback

## Open items

- **AI Roleplay Implementation Checklist** has no URL yet — that Resources row currently
  points at the assessment page.
- Buying guide and pricing guide are marked **Coming soon** on Resources.
- Log in, About, Contact, privacy policy, and terms are placeholder links pending URLs.
- FAQ answers and testimonials are written in-brand-voice as stand-ins; swap in verbatim
  copy from the live site where it exists.
- Use-case card 5 is titled "Hyper personalization" but still links to the
  `#scenarios` tab — rename the tab if you want them to match.
