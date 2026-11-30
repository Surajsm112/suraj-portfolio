Act as a senior frontend engineer and UI/UX designer. Build a complete, production-quality personal portfolio website for me in this folder, and make the changes directly in the repository (don't just describe them).

## About me (replace every [PLACEHOLDER] with my real details; never invent facts)
- Name: [FULL NAME] — initials for logo: [XX]
- Role/headline: [e.g. Java Backend Engineer | Spring Boot | Microservices]
- Current company, location, years of experience: [..]
- One-line intro (max 2 lines): [..]
- Short about paragraph (2–3 lines) + 6 strengths: [..]
- Experience (role, company, location, period, 3–7 short bullets each): [..]
- Skills grouped by category (Backend, Messaging/Caching, Databases, Frontend, DevOps, Testing/API tools, Monitoring, Collaboration): [..]
- 4–6 projects (title, 1-line summary, tech tags, my contribution, challenges solved, verified impact only if true): [..]  — sanitized: no client names, internal URLs, credentials or proprietary code
- AI tools I use + one line on how: [e.g. ChatGPT, Claude, Windsurf, GrammarlyGO]
- 5 hobbies/interests (short titles): [..]
- Education: [degree, school, year] (or leave a placeholder)
- Email, phone (optional), LinkedIn, GitHub, location: [..] — if something is empty, hide it in the UI instead of inventing it
- My photo: I will drop it in at `frontend/public/profile.webp`
- My real resume PDF: I will drop it in at `frontend/public/resume/<Name>_Resume.pdf` (ship a clearly labelled placeholder PDF until then)

## Tech stack
- Frontend: React + Vite, JavaScript (ES6+), React Router (custom 404 page), Framer Motion, Lucide React, plain CSS with CSS variables (tokens.css, base.css, components.css, sections.css, print.css). No paid APIs or UI libraries.
- Backend (small, optional): Java Spring Boot with `POST /api/contact` and `GET /api/health`, bean validation, in-memory per-IP rate limit, honeypot field, CORS from an env var, messages saved to a JSONL file, optional SMTP forwarding via env vars, a Maven wrapper and a few MockMvc tests. Use the Java/Node versions installed on my machine (check them first and pick compatible versions).
- Clean structure: `src/{components,sections,pages,data,hooks,utils,styles}`. ALL content lives in `src/data/*.js` (profile, experience, skills, projects, ai, hobbies) so I can edit without touching components.

## Design (modern, clean, icon-led, very little text)
- Premium dark theme by default (deep navy-black, violet/indigo/blue gradient accents), light/dark toggle persisted in localStorage, subtle grid background and glow in the hero.
- Fonts: Space Grotesk (headings), Inter (body), JetBrains Mono (small labels) via Google Fonts.
- Use icons everywhere for quick understanding: coloured rounded icon tiles (violet/blue/green/rose/amber/cyan tones), tech logos from the free Devicon set via jsDelivr (`https://cdn.jsdelivr.net/gh/devicons/devicon@v2.15.1/icons/<name>/<name>-original.svg`) on white rounded tiles, with a Lucide icon fallback when a logo is missing or fails to load.
- Sticky navbar: logo mark + name, links (Home, About, Experience, Skills, Projects, AI Tools, Hobbies, Contact), gradient "Download Resume" button, theme toggle, mobile hamburger menu (Esc closes, focus-safe), active-section highlight, smooth scroll.
- Hero: green availability pill (configurable, hide if empty), "Hi, I'm" + big gradient name, one role line, one short sentence, buttons (Explore My Work / Download Resume / Contact Me), social icon buttons (only if configured). Right side: my portrait in a gradient-bordered rounded frame with glow, floating tech-logo tiles, and a small code card "Building scalable systems". Below: a 4-item stats bar with icons (years, company, location, specialization).
- About: short paragraph + 6 strength rows with coloured icon tiles; beside it a decorative code-editor card with a caption.
- Experience: vertical timeline, icon tile per job, role/company/period, compact bullets.
- Skills: filter chips (All + each category) and category cards showing logo/icon tiles with names only; outline the "core" stack and add a small legend. No proficiency percentages.
- Projects: compact icon cards (title, 3-line summary, 3 tags) with technology filter chips (only tags shared by 2+ projects); clicking opens an accessible modal (overview, tech, highlights, contribution, challenges, verified impact shown only when `impactVerified: true`; focus trap, Esc to close, scroll lock).
- AI Tools: section "AI Tools I Use to Build Smarter" — 4 icon cards with a one-line blurb, an icon workflow row (Understand Problem → Research → Design Solution → Implement → Test → Review → Document) and a short disclaimer that AI output is always reviewed, validated and tested by me.
- Resume: slim card with a checklist (summary, experience, skills, projects, education, contact) and buttons: Download (real PDF), View resume (expands an on-page resume sheet) and Print (print.css prints only the resume sheet on white).
- Hobbies: 5 icon cards with hover lift.
- Contact: connect list (email with copy-to-clipboard button, LinkedIn, GitHub, location) + form (name, email, subject, message) with client validation and ARIA error messages. Honest behaviour: if `VITE_API_URL` is set, POST to the Java API and show success ONLY on a real 2xx; otherwise open a prefilled `mailto:` and say clearly that nothing has been sent yet; if neither is configured show an error. Never fake a "sent" message.
- Footer: logo, tagline, nav links, social icons. Back-to-top button.
- Mobile-first and responsive (375 / 768 / 1024 / 1440), no horizontal overflow, 44px touch targets, `prefers-reduced-motion` respected (MotionConfig reducedMotion="user"), reveal-on-scroll animations, semantic HTML, skip link, good contrast, SEO title/description/Open Graph/favicon, lazy-loaded logos.
- Config via `.env.local` (VITE_EMAIL, VITE_PHONE, VITE_GITHUB_URL, VITE_LINKEDIN_URL, VITE_API_URL, VITE_BASE) with a committed `.env.example`; `.gitignore` for node_modules, dist, target, .env*. No secrets in frontend code.

## Process
1. Inspect the folder and installed Node/Java versions first.
2. Build everything above, then run lint and the production build (add a postbuild step that copies index.html to 404.html), and the backend tests; fix all errors and console warnings.
3. Run it and check it visually at ~375px and desktop widths; fix any horizontal overflow, broken icons or layout bugs.
4. Write a README: local setup, how to edit the data files, how to replace photo/resume, contact-form behaviour, free deployment (Vercel/Cloudflare Pages/GitHub Pages for the frontend; any free Java host for the backend), and an honest "what was and wasn't verified" section.
5. Tell me exactly what is still a placeholder (links, resume PDF, unverified claims) before I publish.
