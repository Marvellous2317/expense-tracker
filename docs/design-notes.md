# Design notes: what to take from the Fruitful reference

Source: a screen recording of fruitful.com (landing page and onboarding). We borrow the **feel**, not the brand: no copied logo, text, illustrations or layout copied wholesale.

## Visual language
- **Calm palette:** a soft sage-green to pale-blue gradient wash behind hero sections, otherwise white. One confident green for primary actions. Soft pastel "category colours" (yellow, light blue, green, pink) on data cards.
- **Typography:** large, tight, neutral sans-serif headlines with short two-line statements. Small muted grey body text. A second line of a headline in lighter grey ("Just turn it on, / and watch it work."). The onboarding chat uses a serif for the assistant's voice.
- **Cards:** white, rounded (about 16–20px), very soft shadows, generous padding. Pill buttons and pill chips.
- **Flow lines:** thin green connector lines and nodes link cards into a tree or timeline. This is the signature motif, and it maps naturally to *money flowing into categories*.

## Motion and interaction
- **Intro:** the logo mark fades in on the gradient, then a flow diagram (Income → Bills / Spend / Goals) draws itself, then the hero copy cross-fades in.
- **Scroll-driven storytelling:** a phone mockup stays pinned while its content changes per section. A vertical timeline line fills as you scroll and numbered steps (01–04) light up, while cards slide in alongside.
- **Branching connector** that draws from one node into two cards on scroll.
- **Hero input:** a large rounded "What's your biggest money goal?" field with quick-pick chips underneath.
- **Testimonials:** a masonry grid of cards that drifts or parallaxes.
- **FAQ:** an accordion with a smooth height animation and soft line illustrations in the margins.
- **Onboarding as a conversation:** one question at a time, numbered options (keyboard 1–5), a progress pill at the top, and the user's answer echoed as a chat bubble.

## How this maps to our app
| Fruitful pattern | Our use |
|---|---|
| Income → categories flow tree | **Import moment:** transactions stream out of the account node and flow into category nodes. Totals count up live. |
| Pinned phone + timeline steps | Landing page: "Import → Categorise → Review → Understand" |
| Conversational onboarding | First run: add accounts, choose banks, privacy consents, upload the first CSV |
| Pastel category cards with bars | Category totals on the dashboard |
| Chips under input | Quick filters: This month · All accounts · Needs review |
| Accordion FAQ | Privacy and data questions (what we store, how to delete) |

Respect `prefers-reduced-motion`: every animation needs a calm fallback.
