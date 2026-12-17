# Selvin PaulRaj K — AI Engineer Portfolio

[![Next.js](https://img.shields.io/badge/Next.js-16.2.6-black?style=flat-square&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Framer Motion](https://img.shields.io/badge/Framer_Motion-12-FF0055?style=flat-square&logo=framer&logoColor=white)](https://www.framer.com/motion/)
[![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000?style=flat-square&logo=vercel&logoColor=white)](https://vercel.com/)
[![MCP Enabled](https://img.shields.io/badge/MCP-2024--11--05-7c3aed?style=flat-square)](https://selvinpaulraj.vercel.app/api/mcp)
[![Alpic](https://img.shields.io/badge/Deployed_on-Alpic.ai-6366f1?style=flat-square)](https://alpic.ai)

Personal portfolio for **Selvin PaulRaj K** — AI Engineer at PlantNxt Technologies, specialising in AI Agents, MCP servers, RAG pipelines, LangGraph multi-agent systems, and full-stack Next.js/Python applications.

**Live:** [selvinpaulraj.vercel.app](https://selvinpaulraj.vercel.app)  
**MCP endpoint:** [selvinpaulraj.vercel.app/api/mcp](https://selvinpaulraj.vercel.app/api/mcp)

---

## Case studies

14 scrollytelling case studies at [`/work`](https://selvinpaulraj.vercel.app/work). Each pins an architecture diagram (clusters, LLM calls, routing gates, human-in-the-loop interrupts, fan-out, retries) that animates step by step as you read, then shows measured results, a **How it's verified** block (harness, evals, guardrails, testing; missing items are omitted, never padded), in-depth notes, and design decisions. Content lives in `lib/data/caseStudies.json`. Private repos stay private: their case studies describe architecture only and link no code. Every number traces to the repo or portfolio data.

| Case study | Access | Headline |
|---|---|---|
| [DRI-MAS](https://selvinpaulraj.vercel.app/work/dri-mas) | Work · private repo | Turnaround cut from hours to minutes |
| [Akavizhi](https://selvinpaulraj.vercel.app/work/akavizhi) | Private repo | 9 specialist agents with scoped tools |
| [Jobs with Joe](https://selvinpaulraj.vercel.app/work/jobs-with-joe) | Private repo · live product | 12 job source adapters |
| [Company Synonym Agent](https://selvinpaulraj.vercel.app/work/company-synonym-agent) | Work · private repo | 2.67M company and subsidiary records indexed |
| [Deal Origination Framework (DOF)](https://selvinpaulraj.vercel.app/work/dof) | Work · private repo | 537 enterprise accounts monitored weekly |
| [Skill Proficiency Engine](https://selvinpaulraj.vercel.app/work/skill-proficiency) | Work · private repo | 5 canonical proficiency levels |
| [Invoice-to-PO Decision Workflow](https://selvinpaulraj.vercel.app/work/invoice-to-po) | Public repo · live demo | 0 / 600 false approvals on adversarial variants |
| [AEON](https://selvinpaulraj.vercel.app/work/aeon) | Private repo | 5 ai agents coordinated, plus the owner |
| [Finn Advisor](https://selvinpaulraj.vercel.app/work/finn-advisor) | Public repo | 16 read-only brokerage tools, verified live |
| [FleetVoice](https://selvinpaulraj.vercel.app/work/fleetvoice) | Private repo | 4 model paths plus a rules fallback |
| [ChunkLab](https://selvinpaulraj.vercel.app/work/chunklab) | Public repo · live demo | 11 chunking strategies |
| [SPR Studio](https://selvinpaulraj.vercel.app/work/spr-studio) | Private repo | 8 renders per script (4 formats × 2 styles) |
| [Instagram MCP Server](https://selvinpaulraj.vercel.app/work/instagram-mcp) | Public repo | 36 allow-listed instagram actions |
| [Outlook CLI](https://selvinpaulraj.vercel.app/work/outlook-cli) | Public repo · npm | 21 mcp tools |

## For recruiters and agents

| Endpoint | What it does |
|----------|--------------|
| [`/fit`](https://selvinpaulraj.vercel.app/fit) | Paste a job description → 0–100 fit score; every matched requirement cites the work bullet, project, or certification behind it, and unbacked requirements are listed as gaps. Runs in the browser, no LLM. |
| `/api/a2a` + [`/.well-known/agent-card.json`](https://selvinpaulraj.vercel.app/.well-known/agent-card.json) | A2A v0.3 JSON-RPC agent (`message/send`); skills `job_fit` and `profile`. |
| [`/ask`](https://selvinpaulraj.vercel.app/ask) | Grounded Q&A: BM25 over `lib/data` (`lib/ask/retrieve.ts`), answers may only use retrieved snippets, `[n]` citations validated, off-topic gate. Works without an LLM key (extractive mode). |
| [`/evals`](https://selvinpaulraj.vercel.app/evals) | Renders `lib/data/evals.json`, produced by `npm run evals` from `evals/golden.json` (retrieval hit@3/MRR, off-topic refusal, fit-check cases; `-- --llm` grades live answers). |
| [`/challenge`](https://selvinpaulraj.vercel.app/challenge) | Prompt-injection game, 5 levels of stacked defenses (`lib/ask/challenge.ts`). Needs `LLM_*`, `CHALLENGE_SALT` and a private `CHALLENGE_WORDS` list. |
| [`/resume.json`](https://selvinpaulraj.vercel.app/resume.json) | Resume in the [JSON Resume](https://jsonresume.org) schema, generated from `lib/data`. |
| [`/view/Selvin_Resume.pdf`](https://selvinpaulraj.vercel.app/view/Selvin_Resume.pdf) | The PDF resume. |

All three share `lib/fit/matchJob.ts` / `lib/data`, so the site, MCP server, and A2A agent never disagree.

## MCP Server

This portfolio is MCP-enabled. AI assistants (Claude, Cursor, Zed) can connect directly to portfolio data.

**Protocol:** MCP 2024-11-05 · HTTP JSON-RPC · CORS open

The server ships as two entry points that share one implementation: `app/api/mcp/route.ts` (Next.js, deployed on Vercel) and `mcp-server.ts` (standalone Node server, deployed on Alpic.ai). Both delegate to `lib/mcp/{definitions,dispatch,contact,github,router}.ts` — only JSON data loading differs (bundled import vs. `readFileSync`). See [DEPLOY.md § Architecture Notes](./DEPLOY.md#architecture-notes) for details.

### Resources

| URI | Data |
|-----|------|
| `selvin://profile` | Bio, contact, social links, expertise |
| `selvin://projects` | 44+ projects with tags and links |
| `selvin://skills` | Full technical skill set |
| `selvin://experience` | Work history and education |
| `selvin://certifications` | 20+ verified certifications |
| `selvin://recognition` | Awards and achievements |
| `selvin://case-studies` | In-depth case studies: flow, results, decisions |

### Tools

| Tool | Description |
|------|-------------|
| `search_projects(query, category, tech)` | Filter projects |
| `get_project_by_title(title)` | Single project lookup |
| `list_github_repos(per_page, page, sort)` | Live GitHub stats |
| `get_github_repo(repo)` | Single repo details |
| `filter_certifications(category, issuer)` | Filter certifications |
| `get_profile_summary()` | Full profile JSON |
| `get_case_study(slug?)` | One case study in depth, or the list when no slug is given |
| `match_job(job_description)` | Evidence-cited fit report for a JD (score, matches, gaps) |
| `contact_selvin(name, email, message)` | Send email via Resend |

### Connect

Add to your MCP config:
```json
{
  "mcpServers": {
    "selvin-portfolio": {
      "url": "https://selvinpaulraj.vercel.app/api/mcp"
    }
  }
}
```

---

## Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16.2.6 (App Router, Turbopack) |
| UI | React 19, TypeScript 5, Tailwind CSS 3 |
| Animation | Framer Motion 12 |
| Email | Resend 6, React Email |
| Icons | React Icons 5 |
| Analytics | Vercel Analytics, Vercel Speed Insights, Microsoft Clarity |
| Linting | ESLint 9 (flat config) |
| Deployment | Vercel |

---

## Architecture

Single-page portfolio. All sections render in `app/page.tsx` as a vertical stack:

```
Intro → About → Skills → Projects → Experience → Recognition → Certifications → Contact
```

### Data layer

All content lives in `lib/data/*.json` — never in component files.

| File | Contents |
|---|---|
| `lib/data/projects.json` | Project archive. Fields: `show`, `featured`, `private`, `order`, `categories`, `code`, `live`, `imageUrl` |
| `lib/data/experiences.json` | 8 entries. Fields: `dateStart`, `dateEnd`, `icon`, `order` |
| `lib/data/skills.json` | Skills grouped by category (`{ skills: { group: string[] } }`) |

`lib/data.tsx` imports JSON, transforms it (icon string to JSX, computes duration via `utils/calculateDuration.ts`), and re-exports typed arrays consumed by components.

### Navigation

`ActiveSectionContext` tracks the visible section. `useSectionInView(sectionName, threshold)` in `lib/hooks.ts` wires `IntersectionObserver` to the context. Every section component calls this hook and passes the returned `ref` to its `<section>` element.

`timeOfLastClick` prevents the observer from overriding the active section within 1 second of a nav click.

### Contact form

`actions/sendEmails.ts` is a Next.js Server Action using Resend. It sends to `selvinpaulgomathi@gmail.com` using a React Email template at `email/custom-email.tsx`.

### Theme

`ThemeContext` manages light/dark mode. Dark mode uses Tailwind's `dark:` variant. The `ThemeSwitch` component toggles it. A blocking inline script in `<head>` applies the saved theme before first paint to prevent FOUC.

### Performance

All sections below About are code-split via `next/dynamic` to reduce the initial bundle.

---

## Project structure

```
dev_portfolio/
├── actions/            # Next.js Server Actions
│   └── sendEmails.ts
├── app/                # App Router
│   ├── favicon.ico
│   ├── globals.css
│   ├── layout.tsx      # Root layout, metadata, structured data
│   ├── page.tsx        # Page composition
│   ├── error.tsx
│   ├── loading.tsx
│   └── not-found.tsx
├── components/         # Section and UI components
│   ├── Intro.tsx       # Hero with stats strip and particle canvas
│   ├── About.tsx
│   ├── Projects.tsx    # Filterable, paginated project grid
│   ├── Project.tsx     # Single project card
│   ├── Skills.tsx
│   ├── Experience.tsx
│   ├── Contact.tsx
│   ├── Header.tsx
│   ├── Footer.tsx
│   └── ui/             # Low-level UI primitives
├── context/
│   ├── active-section-context.tsx
│   └── theme-context.tsx
├── email/
│   └── custom-email.tsx
├── lib/
│   ├── data/           # JSON content files
│   │   ├── projects.json
│   │   ├── experiences.json
│   │   └── skills.json
│   ├── fit/matchJob.ts # Deterministic JD fit check (/fit, MCP match_job, A2A)
│   ├── data.tsx        # Transform + re-export
│   ├── hooks.ts        # useSectionInView
│   └── types.ts
├── public/
│   ├── favicon.svg     # SVG favicon (gold S on dark, scales perfectly)
│   ├── projects/       # Project screenshots
│   ├── view/Selvin_Resume.pdf  # The only resume file (old paths redirect here)
│   └── *.png           # Profile images
├── utils/
│   └── calculateDuration.ts
├── next.config.js
├── tailwind.config.ts
├── eslint.config.mjs   # ESLint 9 flat config
└── tsconfig.json
```

---

## Getting started

**Requirements:** Node.js 18+, `.env.local` with required keys.

```bash
npm install
npm run dev    # http://localhost:3000
npm run build
npm run lint
```

`.env.local`:
```
RESEND_API_KEY=re_xxxxxxxxxxxx
GITHUB_TOKEN=ghp_xxxxxxxxxxxx   # public_repo read scope
```

---

## Key patterns

- **Content changes** go in `lib/data/*.json`, not in component files.
- **Adding a nav item** requires updating the `links` array in `lib/data.tsx` — `SectionName` is derived from it.
- **Project images** go in `public/projects/`; skill icons in `public/skills/`.
- **Adding a section** requires: a component calling `useSectionInView`, an entry in `links`, and an import in `app/page.tsx`.

---

## Deployment

See **[DEPLOY.md](./DEPLOY.md)** for full instructions.

| Platform | Purpose | Trigger |
|----------|---------|---------|
| **Vercel** | Portfolio website + MCP endpoint | Push to `main` |
| **Alpic.ai** | Standalone MCP server (`mcp-server.ts`) | Push to `main` |

`alpic.json` at the project root points Alpic at the standalone server build: `buildCommand: "npm run build:mcp"`, `buildOutputDir: "dist"`, `startCommand: "node dist/mcp-server.js"`.

---

Built by [Selvin PaulRaj K](https://selvinpaulraj.vercel.app)
