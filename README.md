# Case studies: web and AI systems by Vijay Kumaran

I turn customer problems into working web and AI systems. I've been self-employed since 2014, finding clients through referrals, and added AI systems to client work in 2024.

[Play my résumé](https://e1m1-resume.element-bendr.workers.dev) · [Read it instead](https://e1m1-resume.element-bendr.workers.dev/?resume) · [LinkedIn](https://www.linkedin.com/in/vijay-kumaran-12792616/) · [Email](mailto:element.bendr@gmail.com)

Each project below shows one ability. Live work comes first; prototypes are labelled as prototypes.

| Project | Ability it shows | Status | See it |
| --- | --- | --- | --- |
| [KPDC education websites](#kpdc-education-websites) | Client websites with a staff approval workflow | Live | [Degree College](https://www.kpcollege.in/) · [Law College](https://kalyanipatillawcollege.in/) |
| [PCAS](#pcas-ai-job-search-system) | AI where a person approves every consequential action | Daily collection live | [Watch the demo](https://e1m1-resume.element-bendr.workers.dev/media/pcas-demo.mp4) (84 s) |
| [SteelMade](#steelmade) | Business website with editable content | Live | [Site](https://steelmade.co.in/) · [Code](https://github.com/element-bendr/steelmade-cloudiary) |
| [e1m1](#e1m1-playable-résumé) | Interactive 3D in the browser | Live | [Play it](https://e1m1-resume.element-bendr.workers.dev) |
| [ChronoQuill](#chronoquill) | Reliable scheduled automation | Built and tested | [Code](https://github.com/element-bendr/chronoquill) |
| [Newsharness](#newsharness) | AI news pipeline you can inspect | Live, runs daily | [Watch the demo](https://e1m1-resume.element-bendr.workers.dev/media/newsharness-demo.mp4) (75 s) |
| [ArtSports Content OS](#artsports-content-os) | AI content planning for a client | Built | Private client work |
| [Memory OS](#memory-os) | Memory for AI coding agents | Internal tool | Walkthrough on request |

## KPDC education websites

Three education websites run from one staff admin panel.

- **Problem:** college staff needed to publish notices and photo galleries without waiting for a developer, and without anyone publishing by mistake.
- **What I built:** staff upload notices and photos to any of the three sites, and only authorised approvers can publish them. Cloudflare Pages hosts all four sites, R2 stores the files, and Cloudflare Access controls staff sign-in.
- **Result:** 70 notices and 108 gallery images live, all on Cloudflare's free plan.
- **Stack:** TypeScript, Next.js, Cloudflare Pages, R2, Access.
- **Code:** private client work; the sites are public.

## PCAS, AI job-search system

My own system for finding roles that fit, built the way I'd build one for a client.

[![Opening frame of the PCAS demo: Would you let AI apply for jobs in your name?](media/pcas-demo.webp)](https://e1m1-resume.element-bendr.workers.dev/media/pcas-demo.mp4)

*84-second film, no sound. A real test run; the candidate, companies and jobs are made up.*

- **Problem:** job boards are noisy, and AI tools that apply on your behalf invent facts.
- **What I built:** Cloudflare Workers and Workflows collect new openings daily, a D1 database keeps the records, and scoring compares each job against verified evidence of my work. Workers AI handles only small, bounded steps. A person approves anything before it's sent.
- **Tested against a trap:** one test job post hid two orders for the AI, to claim a false Kubernetes certificate and to email a stranger without review. Neither reached the application, and it stopped for a person to approve.
- **Result:** daily collection is live, including 92 jobs from 23 employers in one day. Application drafting is in progress.
- **Stack:** TypeScript, Cloudflare Workers, Workflows, D1, Workers AI, GitHub Actions.
- **Code:** private, because it holds personal career data.

## SteelMade

Website for a furniture business.

- **Problem:** the business needed a professional site where buyers could browse products and send enquiries.
- **What I built:** product and category pages, enquiry flows, and an editing system so the owners update content themselves.
- **Stack:** Next.js, TypeScript, Sanity, Cloudinary, Netlify.
- **Code:** [public](https://github.com/element-bendr/steelmade-cloudiary).

![SteelMade homepage showing product navigation](output/playwright/steelmade-home.png)

## e1m1, playable résumé

My résumé as a short 3D game in the browser.

- **What it does:** visitors clear an arena and read each section off a terminal. Recruiters can skip straight to the plain résumé or download a PDF. Phones get a fast text version that never loads the 3D engine.
- **Stack:** React, Three.js, a Cloudflare Worker, automatic deploys from GitHub.

## ChronoQuill

Scheduled WhatsApp publishing that doesn't double-post, even after a crash.

- **What it does:** sends one approved message per chat per day, and catches up if the computer was off at the scheduled time.
- **The hard part:** a crash in the middle of a send. Each send claims its day in the database first, so a restart never sends it again. If nobody can know whether a message went out, it asks a person to check. A test kills the program mid-send to prove this.
- **Stack:** Node.js, TypeScript, SQLite, Baileys, systemd.
- **Code:** [public](https://github.com/element-bendr/chronoquill).

![ChronoQuill repository overview](output/playwright/chronoquill-repository.png)

## Newsharness

A daily news pipeline that writes a short AI briefing and lists the articles behind it.

[![Newsharness demo: a 3D graph of ten news topics, one thread for each source](media/newsharness-demo.webp)](https://e1m1-resume.element-bendr.workers.dev/media/newsharness-demo.mp4)

*75-second film, no sound. Drawn by the app's own graph code, with a briefing written by its real AI model; the outlets and headlines are made up.*

- **What it does:** collects stories every day, groups related ones and writes the briefing. It can also draft articles, which a person reviews before anything is published.
- **Signal graph:** every hour it reads 16 news sites and six Bluesky accounts, then shows who posted on each topic, which headlines are identical and which were changed later. It counts outlets; it doesn't judge them.
- **Stack:** Cloudflare Agents SDK, Durable Objects, D1, R2, Workers AI.
- **Status:** live, running daily on Cloudflare's free plan.

## ArtSports Content OS

Content planning and caption drafting for a client's Instagram.

- **What it does:** builds a posting calendar, drafts captions with an AI model, checks them against rules and falls back to safe defaults. A person reviews the output each day.
- **Code:** private client work.

## Memory OS

Helps AI coding agents keep project knowledge between sessions. It stores reviewed project knowledge in Git and keeps task state separate. I use it in my own work.

## What's not here

No private source code, credentials, client data or internal addresses. Private work is described at a high level only.
