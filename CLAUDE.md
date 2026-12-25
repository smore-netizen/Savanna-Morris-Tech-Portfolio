# Savanna Morris — Portfolio: Project Memory

Personal portfolio site for Savanna Morris (GTM, Growth & AI Systems).
Read this before editing. Keep it updated when facts change.

## How the site works
- Single page: `index.html` (inline CSS + JS, no build step). Assets sit at the repo root.
- Hosted on **GitHub Pages from `main`**: https://smore-netizen.github.io/Savanna-Morris-Tech-Portfolio/
- Merging to `main` triggers the "pages build and deployment" workflow (~1 min). The live site can
  serve a cached copy for ~10 min; tell Savanna to hard refresh (Cmd+Shift+R) or use a private window.
- Workflow: edit on a branch → PR → merge to `main`. Savanna has approved direct merges when she asks.

## Editing conventions
- Check every visual change with Playwright screenshots at **1280px and 390px** widths; no horizontal scroll.
- **Keep card grids balanced — no empty grey cells.** Grids: `.rn-grid` (3 cols; `#right-now` is 2×2: workshop, AI agents, TapIn, Cloudera),
  `#builds .samples-grid` (2 cols), `.lead-grid` (Leadership & Character, currently 6 cards).
  If adding/removing a card leaves a gap, rebalance (add a card, or change the column count).
- Copy style: plain, specific, results-first. Don't invent numbers; ask Savanna for real metrics.
- Write prose in full first-person sentences ("I built…", "Sparrow is…"). No sentence fragments or taglines like
  "Proof I can…" / "A grounding experience: X without Y"; she finds them AI-sounding. Resume-style experience
  bullets ("Own communications for…") and short labels/list items are fine.
- Never publish internal/confidential employer details (internal event names, compensation or bonus timing).
- This repo is public: keep this file free of anything private.
- Don't put her email or other private contact details anywhere new. Calendly link already on the site is fine.
- Images: compress to ~1200px wide JPG (`convert ... -resize 1200x -strip -quality 80`).
  iPhone HEIC files with depth data don't convert here; ask for JPG.

## Key facts (as of November 2026)

### Sparrow — RuthAI & Google AI for Social Good Hackathon (Nov 13, 2026)
- **Sparrow is the product/business. Finch is Sparrow's AI agent (a bird). Don't mix these up.**
- Google office, Playa Vista. ~50 selected from 400+ applicants; 1,000+ applied for the reception.
- **2nd place out of 11 teams (11 total, including hers).** 6 hours to build MVP + deck + pitch.
- Judges (creators; names are their Instagram handles, do NOT link): CatGPT, Zoey Unlimited, Chantel Jeffries.
- Media interviewed/photographed the team.
- **Savanna's role:** frontend, UI/UX for platform and landing page, the pitch, and all branding
  (company name, logo, font, color palette, escape button, privacy acknowledgements).
- Product: helps women going through divorce find resources and get financially organized.
  Finch = long-running Gemini case agent with private memory; "tweets" tips every 30s; cited case wiki,
  what's-missing checks, five-year projection, lawyer prep brief. Finance dashboard (finds hidden assets),
  personalized onboarding by relationship status, pdf-lib court forms, divorce checklist with progress bar,
  Google Maps lawyer locator (directions, search, call in-app). Firebase Auth/Firestore/Storage.
- Stack: React 18 + Vite, Tailwind, Lucide, React Router v7, Node/Express, TypeScript, Multer, pdf-lib,
  Google Maps API, Gemini Flash, Google AI Studio, NotebookLM, Google Flow, Antigravity IDE.
- Roadmap: language translation; financial education for women in any relationship status.
- Repo `github.com/dzymachine/ruthAI` is **private** (she's a collaborator). Add a "View the code"
  button only once it's public. Team plans to deploy soon.
- Photos (professional, Nov 2026): `sparrow-stage.jpg` (pitching on stage, Builds card), `sparrow-group.jpg` +
  `sparrow-audience.jpg` (side by side in `.cs-gallery` in the case study; stacked on phones).
- Site: first card in Builds, case study `#cs-sparrow`, top stat, marquee line.

### Bridgeline — Entrepreneurship class project, Pepperdine (Dec 2026)
- Her original idea; passed the class's interview-based feasibility test; two classmates chose to join →
  she led a team of 3. Interviewed ~20 students: students struggle to network (no time, too few university
  resources). Ended with a final presentation. Not a real company.
- Product: alumni-hosted office visits in LA, Chicago, NYC; year-round events; 5 industry tracks; tiers
  ($79 trip / $149 / $249 founding); 20-spot founding cohort.
- Her role: brand + design system, built the desktop/mobile site with AI tools, business model.
- Repo `smore-netizen/BridgeLine-`; live at https://smore-netizen.github.io/BridgeLine-/ .
- Site: case study `#cs-bridgeline` (after Rappi), image `bridgeline.jpg` (homepage screenshot) in
  `.cs-gallery.single`. The pages load Tailwind from cdn.tailwindcss.com, which this sandbox blocks; to
  re-screenshot, build the CSS with tailwindcss@3 + the page's inline config and inject it via Playwright route.

### TapIn — her own company (NOT Vibes)
- Founder. Consumer career platform. Selected for the **inaugural cohort of the Waves Innovation
  Accelerator — one of 10 startups chosen from 100+ applicants**.
- Validating demand via customer interviews with college seniors; testing core mechanic with an
  AI-assisted workflow. Site: venture block under Vibes + Right Now card.

### Vibes — Founding Chief Growth Officer
- Real-time atmosphere map (find restaurants/bars/cafés by how a place feels). Sole growth officer.
- **Still in beta**; currently planning/strategizing the business model ahead of LA launch.

### AI & Your Career Workshop Series (Pepperdine Career Center)
- 3 sessions she designed and teaches; supported by the Career Center.
- Session 1 (Nov 4): AI fluency + building a personal AI assistant (cover letters in your voice,
  resume tailoring, networking messages, skill-gap learning projects). **5 students.**
- Session 2 (Nov 11): prompt structuring, tokenization, which LLM for which task. **5 students.**
- Session 3: Dec 2, 2:30–3:30 p.m., CCB 341. Update attendance/feedback afterward.
- Site links `AI_Career_Selected_Slides.pdf` (8 selected slides) + "Request the full curriculum" → Calendly.
  Line: "Available to bring this series to your campus or team." She wants to take it to other universities.
- Attendance is small; frame as small hands-on groups rather than headline the count.

### Service Leadership Capstone — North Hollywood Interfaith Food Pantry (NHIFP), Aug–Dec 2026 (DONE)
- Team lead/manager of a 5-person student team ("5 by 5 Consulting"). Don't name teammates or the client's
  staff on the site. Pantry: est. 1983, 1,000+ neighbors served weekly.
- Methodology: 10 interviews (NHIFP board + Pepperdine staff), 2 site visits over 3 months, media audit
  (NHIFP + competitor websites/Instagram), 5 books analyzed, 16-person focus group with younger volunteers.
- Findings: board stretched thin, aging volunteers, paper check-in → lost cards/errors, no one owns grants/outreach.
- Delivered 5 tools (final deck): Google Sheets outreach & fundraising tracker (Communications / Operations /
  Finance tabs; 40+ grants, 30+ donors), PR packet (~10 templates), branding & voice guide, sign-in & ID plan
  (shift staffing, digital client tracking, thermal ID printers), job postings (Director; student interns).
  Plus a 9-month implementation timeline. Biweekly client meetings Sep 11 – Dec 11. Final presentation to the
  president + a board member.
- Her own work: managed team, built slide/report templates, edited everything, submitted; built the
  Communications tab; did the sign-in & ID recommendation alone.
- Client quote: "We can implement these right away. These are exactly what we need." Professor: "phenomenal".
- Site: Experience entry, case study `#cs-nhifp` (after Bridgeline; `.cs-gallery.pair` = `nhifp-team.jpg` team
  photo + `nhifp-methodology.jpg`).
  LinkedIn: company = the pantry, employment type = Contract.

### Student Programming Board
- Harry Potter-themed late-night event (Nov 7, 2026): $15,000 budget, 390+ attendees; negotiated vendor
  pricing, coordinated logistics, delegated roles, adapted through 30 mph winds.
- Still co-managing a major annual event (13% of Campus Life budget) — ask for results when done.

### Cloudera — Acting Co-Lead, Internal Communications and Social Impact (Oct 2026 – Mar 2027)
- Site version condensed to 4 bullets (five launches, newsletters/templates, Cloudera Conversations,
  EVOLVE reporting + partner spotlights + impact report). Wanted: a real metric (e.g., open rates).

### Other
- Paid guest speaker (sermons) at Woodland Hills Christian Church — twice. In Leadership & Character.

## Open items / ask Savanna about
- Session 3 attendance + student quotes; Career Center testimonial.
- ruthAI repo going public → add code/live link. App screenshot could replace the stage photo on the Builds card.
- (Done: professional hackathon photos added.)
- Cloudera acting co-lead metrics; Vibes beta/business-model milestones.
- Resume: `Savanna_Morris_Resume.pdf` (1 page, Dec 2026; her Word file exported with LibreOffice, which ran
  to 2 pages, so a few bullets were trimmed to fit). Includes NHIFP + Cloudera acting co-lead bullets. Calls
  TapIn "Stealth Startup". Intranet revamp kept vague until announced. Linked from the Download Resume button.
