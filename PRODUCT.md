# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

- **Primary:** Hiring leaders and recruiters evaluating Pushkar Patil for senior technology strategy, FinOps/TBM, cloud architecture, or hybrid strategy-and-engineering roles.
- **Job to be done:** Quickly verify career trajectory, enterprise impact, hands-on technical range, and credentials—and reach out directly for roles or advisory conversations.

## Product Purpose

Personal portfolio website for Pushkar Patil (`patilpushkarp.github.io`), a Technology Strategy Consultant based in Pune, India. It exists to substantiate his background across enterprise technology economics and hands-on engineering and to convert interest into direct conversations via email or LinkedIn (with access to a 1-page resume and shipped project portfolio).

## Positioning

Combines enterprise technology economics and executive advisory (Accenture Strategy, managing ~$100M in monthly IT spend, MBA in Digital Enterprise Management from IIM Udaipur) with hands-on electronics/data/software engineering (VJTI B.Tech, Deloitte USI data engineering & AWS architecture, and six independent full-stack/analytics projects)—paired with personal discipline from competing as a national-level speed skater.

## Operating Context

- Static site built with Nuxt 4 and deployed to GitHub Pages via `.github/workflows/deploy.yml` (`npx nuxt build --preset github_pages`).
- Structured career, project, education, and contact data lives in `app/data/resume.json`, consumed through `app/composables/useResume.ts`.
- Active routes:
  - `/` — Home showcase (`hero`, `milestones`, `vision`, `philosophy`, `contact` footer)
  - `/about` — Background, featured project preview, working principles, and education
  - `/experience` — Detailed career timeline and categorized impact pillars (Accenture Strategy, Deloitte USI)
  - `/projects` — Six featured initiatives with links, descriptions, and specification index
  - `/resume` — One-page resume view paired with downloadable PDF (`public/Pushkar_Patil_resume.pdf`)
  - `/contact` — Location, LinkedIn, GitHub, Resume link, and direct `mailto:` outreach
  - `/privacy`, `/terms` — Legal policies

## Capabilities and Constraints

- **Confirmed accurate facts:** All current figures, career entries, education records, and the six listed projects in `app/data/resume.json` are accurate and must be preserved as stated.
- **Public contact details:** Email (`patilpushkarp@gmail.com`), phone (`+917506606405`), LinkedIn (`https://www.linkedin.com/in/patilpushkarp/`), and GitHub (`https://github.com/patilpushkarp`) are intentionally published.
- **Privacy commitment:** Zero ad tracking, behavioral profiling, or invasive third-party trackers; only information intentionally sent via direct contact is processed (documented in `app/pages/privacy.vue`).
- **Static hosting constraint:** Must build cleanly as a static GitHub Pages output (`./.output/public`) with no required runtime server backend.
- **Minor data note (unmodified):** `app/data/resume.json` lists `basics.stats.projects` as `"8"` while `projects` contains 6 entries, and `basics.stats.experience` as `"6"`; preserve unless the user explicitly updates `resume.json`.

## Brand Commitments

- **Identity & Name:** Pushkar Patil — "Technology Strategy Consultant" based in Pune, Maharashtra, India.
- **Voice & Perspective:** Direct, structured, commercially grounded, bridging boardroom strategy and engineering execution.
- **Canonical External Links:**
  - LinkedIn: `https://www.linkedin.com/in/patilpushkarp/`
  - GitHub: `https://github.com/patilpushkarp`
  - Project destinations: `technology-value-intelligence`, `iti-h.com`, `madaatih.com`, `index-study`, `vedanam.xyz`.

## Evidence on Hand

- **Structured profile data:** `app/data/resume.json` (Accenture Strategy, Deloitte USI, IIM Udaipur, VJTI Mumbai, 6 projects, skills).
- **Resume PDF:** `public/Pushkar_Patil_resume.pdf`.
- **Portraits & editorial photography:** `public/hero-portrait-serious.png`, `public/pushkar-portrait.jpg`, `public/blue-lotus.png`, `public/about-me.png`, `public/contact-me.jpg`, `public/profile.png`, plus alternate portrait variants in `public/`.
- **Project visuals:** `public/projects/tvi.svg`, `public/projects/iti-h.jpg`, `public/projects/madaatih.jpg`, `public/projects/index-study.jpg`, `public/projects/vedanam.jpg`.
- **Institution photos:** `public/schools/iim.jpg`, `public/schools/vjti.jpg`.
- **Favicons & manifest:** `public/favicon.ico`, `public/favicon_io/`.
- **Absences not to fabricate:** No verified third-party testimonials, press citations, client logos beyond employer names (`Accenture Strategy`, `Deloitte USI`), or user analytics metrics exist in the repo.

## Product Principles

1. **Lead with measurable commercial impact.** Anchor claims in concrete enterprise outcomes (e.g., ~$100M monthly IT spend managed, $5M CIO cost savings, $20M healthcare savings, cycle-time reductions) rather than generic skill lists.
2. **Prove both strategy and execution.** Keep executive advisory credentials and hands-on shipped engineering artifacts equally visible and verifiable.
3. **Direct path to conversation.** Make contacting Pushkar, reviewing the resume, and verifying LinkedIn/GitHub effortless from every surface.
4. **Respect visitor privacy and simplicity.** Maintain zero ad tracking and static, fast-loading delivery suitable for GitHub Pages.

## Accessibility & Inclusion

- Uses `NuxtRouteAnnouncer` in `app/app.vue`, semantic `<main>`/`<nav>`/`<section>` landmarks, and descriptive `alt`/`aria-label` attributes where implemented.
- No formal regulatory compliance target (e.g., WCAG AAA) has been established beyond solid web accessibility fundamentals.
