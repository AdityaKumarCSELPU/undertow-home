# DECISIONS.md

**Track:** Part 2 — The Premium Home Page
**Product:** Undertow — a believable pitch for infrastructure that sits in front of a team's
own scraper and handles identity rotation, pacing, and failure recovery.

## 1. Why this approach over the alternative I rejected

I rejected a component framework (React/Next + Tailwind) in favor of a single static
HTML/CSS/JS file. For a one-page marketing site with no routing, no data layer, and no
state that needs to survive a refresh, a framework buys nothing but build tooling and a
slower iteration loop — every animation, hover state, and the theme toggle are trivially
expressible in plain CSS/JS. It also means the deliverable deploys anywhere (GitHub Pages,
Netlify drag-and-drop, a single `<script>` tag) with zero build step, which matters more
for a take-home than architectural purity. If this were a real multi-page marketing site
with a CMS-driven blog and A/B tested sections, I'd reach for Next.js instead — that's the
threshold where a framework starts paying for itself.

## 2. One trade-off under the time limit

The product panel's "live" extraction log is a scripted loop through ten canned events
(`setInterval`), not a real backend. It's honest about what it is — a mock dashboard card
showing the *shape* of the product's behavior, not a claim of real telemetry — but with a
real week I'd wire it to a tiny actual backend (even a static JSON file that updates via a
cron job hitting one real public API) so the "live" framing is literally true, not just
illustratively true. I chose the mock because building believable *fake* motion is fast and
low-risk, while building a real (even trivial) backend risked eating the time budget for
the one thing this track is actually graded on: visual craft.

## 3. Where I used AI tools, and what I changed afterward

I used Claude to generate the full first pass of the HTML/CSS/JS in one file, following a
design plan (palette, type pairing, layout, signature element) I specified up front rather
than leaving open-ended. After generation I checked, by hand:
- **Tag balance and structure** — ran a quick script to confirm every `<div>`, `<svg>`, and
  `<script>` tag closes (this file is long enough that a mismatched tag is an easy miss).
- **The "no fake numbers" constraint** — read every line of copy specifically looking for
  invented testimonials, user counts, or logos, since that's the single thing this brief
  says it grades hardest on. Removed anything that read as a claim rather than a
  description of mechanics (e.g., the stat panel shows *simulated request outcomes*, not
  "10,000 happy customers").
- **Responsive behavior** — traced the CSS by hand for the 390px and 1440px breakpoints
  (nav collapses, hero CTAs stack, the panel's two-column layout drops to one column) rather
  than trusting that it would "just work."
- **Dark mode completeness** — verified every color reference goes through a CSS custom
  property with no hardcoded hex left over, since half-dark mode was explicitly called out
  as worse than none.

I can walk through and justify every CSS variable, the theme-toggle logic, and the Konami
easter-egg listener line by line in a follow-up call.
