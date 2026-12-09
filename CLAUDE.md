# CLAUDE.md — Lalita's product design portfolio

Handoff notes so any Claude session (any account) can pick up this project.
Last updated: 2026-11-30.

> This repo is **public** (GitHub Pages). Never write private project data,
> NDA material, passwords or access codes into this file or the site.

## What this is

- Personal portfolio of **Lalita Mahaisiriyodom**, product designer in Munich, open to senior product design roles (leaning toward strategy / business design).
- Live: https://sinelalita.github.io/product-design-portfolio/
- Repo: `Sinelalita/product-design-portfolio` (personal GitHub, branch `main`).
- Plain HTML + CSS, no build step. Push to `main` → GitHub Pages redeploys in ~1 min.
- Built in Nov 2026, starting from her 2022 PDF portfolio
  (`Design Portfolio_Lalita Mahaisiriyodom_2022.pdf`, kept locally, not in the repo).

## Files

- `index.html` — home: hero, 01 Selected work (cards), 02 About (+ "What I bring": 3 cards — strategy backed by research, untangling work across teams, AI products prototyped in code — then toolbelt, quote), 03 Experience, contact.
- `work/*.html` — case studies:
  1. `ditto.html` — Digital Product School × SAP, 2026 (batch 27 "Flowtomatic"). Latest role, case 01.
  2. `accident-busters.html` — DPS × BMW, AISIN, LSBG, 2022. Sole designer.
  3. `teleops.html` — AI & Robotics Ventures, 2021.
  4. `creator-studio.html` — TrueID In-Trend, 2020.
  5. `service-blueprint.html` — TrueID In-Trend, 2019 (title "Where did my reward go?" — kept on purpose).
- A "More recent work / Coming soon" card holds space for smartpatient (2022–2026) and Redcare (2026–now).
- `style.css` — single stylesheet. **After any CSS change, bump the `?v=` query** in `index.html` and every `work/*.html` (currently `v=2.5`) so browsers fetch the new file.
- `img/` — exports. Prefix per project (`ditto-`, `ab-`, `teleops-`, `intrend-`, `blueprint`). Use 2x exports from Figma; never blurry screenshots.

## Visual direction (Iteration 2: toned-down brutalism)

- Hard grid, mono labels, one accent. One loud element per screen. 2px lines for structure, 1px inside. The work is the star; the frame stays calm.
- Tokens in `:root`: paper `#f3f1ec`, ink `#0b0b0b`, muted `#55524c`, accent `#ff4f00`.
- Fonts: Archivo (display/body), IBM Plex Mono (labels).
- Site is capped at a centered 1600px "sheet" with side borders on big screens.
- Iteration 1 was full brutalism; Lalita felt it clashed with the work (name too big, sketch images too large). Keep supporting images modest.
- Design proposals are laid out in her Figma file first, she comments, then changes go live:
  https://www.figma.com/design/xYiRuvLKVhy4sePUDleDIU/Lalita_design_portfolio

## Writing voice (important)

- **Human, first person, her personality** — not systematic or AI-sounding. She flagged "Nine capabilities, each backed by real work…" style copy as too AI. Match the tone of her old PDF portfolio.
- Plain, short sentences. No buzzword stacks, no "in-demand" skill tags.
- **Titles say what she did** (action-led), e.g. "Researching three robot teams to design one shared platform".
- **Card and intro text: lead with the problem, then what she did**, then impact if there is one.
- Lead with "Lalita" only — no nickname "Sine" on the site.
- Before rewriting copy, show before → after for her to review (in Figma or in chat) unless she says "apply".

## Facts to keep straight

- Current role: Product Designer at Redcare Pharmacy (hero "Currently" line). DPS × SAP ended in 2026.
- Experience (newest first): Redcare Pharmacy / Shop Apotheke Product Designer (2026–now) · DPS × SAP Interaction Designer (2026, Ditto) · smartpatient GmbH Product Designer (2022–2026) · DPS Interaction Designer (2022, Accident Busters) · AI & Robotics Ventures UX Designer & Researcher (2021–2022) · Fluxus / TrueID In-Trend UX/UI (2019–2021) · Indy Dish UX/UI (2018–2019).
- Languages: English, Thai, German B1–B2 (not working level — don't overstate).
- Tools listed (3 plain-text groups, no boxed tags): Design & prototyping: Figma, FigJam, Figma Make · Research & data: Maze, Hotjar, Google Analytics, Intercom, FullStory · Code & AI: React, HTML & CSS, Claude Code. Languages sit on one line below. (Removed on purpose: SAP UI5, Lovable, v0, Cursor, and the Teamwork group Miro/Jira/Confluence/Notion/GitHub, since everyone uses them.)
- LinkedIn: https://www.linkedin.com/in/sinelalita

## Source material (may become inaccessible)

- Ditto designs: DPS Figma file "Design_file_flowtomatic_Ditto"; product at showditto.de. DPS/SAP access may end — the 2x images already in `img/` are the keepers.
- Accident Busters: DPS Figma file "Busters_design"; repo `DigitalProductschool/batch15--accident-busters`.

## Open work / next steps

1. **Write up smartpatient and Redcare case studies** (replaces the "Coming soon" card). Lalita is gathering project records and insights; keep anything confidential out of the public site.
2. Fill gaps found when comparing with a senior designer's portfolio she admires:
   - A clear 1–2 line positioning statement (what kind of designer, what kind of problems).
   - Each case study opens with "what this shows about me", then numbers/outcome first.
   - A "judgment" story (pushing back / saying no based on research).
   - Leadership beyond her own projects.
3. Her answers to a questionnaire covering all of this are in `private/Portfolio Questionnaire.md` (git-ignored, local only, never commit or publish it). Partly filled as of 2026-11-30; rewrite her answers into site copy in her voice.

## Private context (git-ignored `private/`, local only)

- `private/chat-history/` — readable copies of past Claude chats on this project. Read `2026-11-29 Win's portfolio review + questionnaire.md` for the full analysis of the senior designer's portfolio and what to apply here; `2026-11-25 Building the portfolio site.md` for every design and copy decision.
- `private/claude-artifacts/` — offline copies of Claude canvases and docs (Ditto logo, storyboard, demo script, DPS shirt).
- Never commit, push or publish anything from `private/`.

## How to work with Lalita

- Show visual options in Figma before building; she reviews via Figma comments.
- Small focused commits with descriptive messages, then push so she can check live.
- Ask before adding claims, numbers or skills she hasn't confirmed.
