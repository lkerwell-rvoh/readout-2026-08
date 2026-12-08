# Protected documents

Twenty-eight encrypted static pages, in four groups.

**2027 strategy**

- `/` — full research readout
- `/deck/` — discussion deck
- `/strategy/` — PM strategy
- `/story/` — the whole picture

**Maintenance phase** — start at the dashboard, which links to everything else

- `/maintenance/dashboard/` — index of everything below
- `/maintenance/kickoff/` — kickoff deck, 18 slides
- `/maintenance/` — clickable prototype, 26 annotated screens
- `/maintenance/mvp/` — MVP prototype, 22 screens, scoped for 3/1
- `/maintenance/design-brief/` — product design brief
- `/maintenance/mvp-design-brief/` — MVP product design brief
- `/maintenance/prd-draft/` — north-star PRD draft
- `/maintenance/mvp-prd-draft/` — MVP PRD draft
- `/maintenance/synthesis/` — research synthesis
- `/maintenance/language/` — member-facing copy and house style
- `/maintenance/lifecycle/` — lifecycle and marketing plan
- `/maintenance/canvas/` — value proposition canvas
- `/maintenance/notes/` — meeting notes, filtered to maintenance

`/maintenance/prd/` redirects to `/maintenance/design-brief/`. The creative brief and PRD became the
product design brief; the technical PRD is a separate document.

**MyPlan concept**

- `/myplan/deck/` — early-concept walkthrough deck, 15 slides
- `/myplan/breakdown/` — one page: key components, tools to support intervention, and components of behavior change
- `/myplan/concept/` — app concept, the plan as a syllabus, 24 sketches of 22 screens
- `/myplan/review/` — UX review of the app concept
- `/myplan/prototype/` — tappable prototype of the app concept, 22 screens and 9 working paths
- `/myplan/walkthrough/` — the first four weeks in 17 steps and three points, for the team
- `/myplan/v2/` — MyPlan v2: visit-note bullets become weekly goals, with a visit-to-visit roadmap, in 14 steps
- `/myplan/customize/` — secondary concept: customize a goal, one flow shown on three example goals
- `/myplan/coach/` — the plan for a group coaching program: goals shared after a group visit, picked after the visit, in 10 steps
- `/myplan/v3/` — MyPlan v3: one home page for three programs, with the week's focus and a set of recommended goals, in 9 steps

**Goals**

- `/goals/by-session/` — the goal library mapped to the weekly group sessions: which goals each session names, teaches, or relates to, across 42 weeks

Each page is AES-256-CBC encrypted with a key derived via PBKDF2-HMAC-SHA256
(6,000,000 iterations) and authenticated with HMAC-SHA256. Decryption happens
client-side in the browser via WebCrypto; the passphrase is never transmitted.

The plaintext is not present in this repository in any form.

Passphrase is distributed separately. Internal use only.
