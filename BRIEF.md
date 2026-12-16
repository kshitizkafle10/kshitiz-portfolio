# Kshitiz Portfolio Website — Starter Brief

Started 16 December 2026, in parallel with the hospitality forecaster.

## Goal
Secure an entry-level data/computer job first. Show real-world projects companies actually use, with occasional creative projects. Longer term, the same site can hold thoughts, songs, animations and Blender work — but job-securing comes first.

## Stack and cost
- **Astro + Tailwind + MDX** — free, fast, good for project case studies written in Markdown.
- **Cloudflare Pages** — free hosting from a public GitHub repo.
- **Streamlit Community Cloud** — free live demos, linked from project pages first (not embedded until it looks clean).
- **Custom domain: kshitizkafle.uk** — chosen 16 December 2026, bought on Cloudflare Registrar 16 Dec 2026, active, expires 16 Dec 2027, renewal $5.30/year. `.com` checked at $11.17/year and rejected for now; do not buy both.
- **Muse Free in VS Code** — plan first, small reviewed steps, save credits.

Total to launch: **£0**.

## Honesty rules for content
- Hospitality forecaster: clearly labelled synthetic demo data, work in progress until finished. Repo: github.com/kshitizkafle10/hospitality-forecaster
- Insurance MLOps project: built by Kshitiz with ChatGPT assistance — prompted, integrated, tested, debugged and learned along the way. Never present as unaided hand-written production experience.
- Background: MSc Big Data & Business Intelligence, University of Greenwich 2023–2024; BSc Computing; Front End Developer, Namaste Nepal, Dec 2019–Apr 2020; 3 years hospitality experience.
- Skills: Python, SQL, scikit-learn, pandas, NumPy, LightGBM, Power BI.
- Tone: casual, friendly, fun. Interests: basketball, podcasts, anime/shows, books bought more often than read, learning Blender. Keep fan edits out of the employer-facing summary unless Kshitiz asks.

## Structure (all options share this)
- **Home** — who he is, what role he wants, featured projects, CV/GitHub/LinkedIn links
- **Work** — serious project case studies (hospitality forecaster, insurance MLOps)
- **Lab** — small experiments and learning projects
- **Thoughts** — short posts / learning notes (MDX)
- **Creative** — later: Blender, animations, songs
- **About / CV** — background, skills, downloadable CV, contact

Each project page: problem → what I built → how it works → results/screenshots → what I learned → GitHub + live demo links.

## Design direction — CHOSEN 16 December 2026
### A. Two Doors (chosen by Kshitiz)
Homepage hero splits into “I'm hiring” (clean, professional: Work, CV, skills) and “I'm curious” (fun lab: experiments, thoughts, creative). One site, two moods. Best for job + personality.

### B. Clean Professional First
Simple, recruiter-first portfolio. Home, Work, About/CV up front; Lab/Thoughts/Creative tucked in nav. Safest for hiring, least fun.

### C. Fun Lab First
Playful, colourful, personality-led homepage, with Work still easy to find. Most memorable, small risk a conservative recruiter finds it less serious.

## Build milestones (small, reviewed, one Copilot prompt each)
1. **Setup** — create Astro project, Tailwind, MDX, Git repo, push to GitHub. Explain every file created.
2. **Layout + nav** — header, footer, dark/light basics, responsive check on phone width.
3. **Home page** — hero (per chosen design), featured projects, skills strip.
4. **Work index + first case study** — hospitality forecaster page, honestly labelled synthetic/WIP, link to GitHub.
5. **About/CV page** — background, skills, CV download, contact links.
6. **Lab + Thoughts scaffolding** — MDX collections, one sample post each.
7. **Deploy** — Cloudflare Pages from GitHub, check live URL on phone + desktop.
8. **Polish** — SEO title/description, favicon, social preview image, accessibility pass.
9. **Later** — insurance case study, Streamlit demo links, Creative section, optional .uk domain.

## How we work with Copilot (save credits, actually learn)
- Plan mode first for each milestone; Kshitiz reviews the plan before any code.
- One small step at a time; explain *why* before each change.
- Kshitiz reads the diff before keeping it; quiz/check understanding after each milestone.
- Keep `DECISIONS.md` and `LEARNING_LOG.md` updated.
- Commit after each working milestone with a clear message.

## First Copilot prompt (after design choice)
> Read this brief. We are building my portfolio with Astro + Tailwind + MDX, to deploy free on Cloudflare Pages. Design direction is A 'Two Doors': homepage hero splits into "I'm hiring" (clean/professional) and "I'm curious" (fun lab). Do not write code yet. Give me a plan for Milestone 1 only (project setup): exact commands, files that will be created and why, and how we will verify it runs locally. Keep it beginner-friendly and explain new terms plainly. I will review the plan before you change anything.
