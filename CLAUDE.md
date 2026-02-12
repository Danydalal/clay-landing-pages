# Clay Personalized Landing Pages

## Project
Build personalized landing pages for prospects listed in `landing-page-prospects.csv`, using Clay branding.

## Source Files
- `landing-page-prospects.csv` — Prospect list (name, title, company, website, LinkedIn)
- `clay_icp.pdf` — Clay's Ideal Customer Profile (growth-stage B2B SaaS, outbound agencies)
- `clay_value_prop.pdf` — Clay's value proposition (waterfall enrichment, Claygent AI agents, spreadsheet UX, consolidated GTM stack)

## Design Decisions
- **Personalization**: Deep role-based. Tailor pain points, use cases, and messaging to each prospect's title and likely priorities (e.g., RevOps sees CRM enrichment and stack consolidation, Growth sees outbound scaling, GTM Engineer sees workflow building).
- **CTA**: "Book a Demo" — links to `https://clay.com/demo`
- **Format**: One self-contained `.html` file per prospect with all CSS inlined. No external dependencies besides the logo.
- **Logo**: Pull from `https://cdn.prod.website-files.com/61477f2c24a826836f969afe/6778506d788ebf16fef48551_Clay%20primary%20logo.png`
- **File naming**: `{firstname}-{lastname}-{company}.html` (lowercase, e.g., `sarah-mitchell-retool.html`)

## Page Structure
1. Nav — Clay logo + "Book a Demo" button
2. Hero — Badge for role category, personalized headline with name + company, role-specific subhead, CTA
3. Pain points — 4 cards with role-specific challenges drawn from `clay_icp.pdf` pain triggers
4. Solution — 3 cards mapping Clay capabilities to the prospect's priorities
5. Stats bar — 3x enrichment, 80% time reduction, 150+ providers, 4.9 G2 rating
6. Social proof — OpenAI, Anthropic, Canva, Ramp, Rippling, Vanta, Intercom, Notion
7. Bottom CTA — Personalized closing headline with name + company, demo button
8. Footer — Clay logo

## Style
- Clean, modern, minimal design
- Purple gradient accent (`#5b4cd6` to `#7c3aed`)
- Dark section for stats (`#1a1a2e`)
- Fully responsive (mobile + desktop)
