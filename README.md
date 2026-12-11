# AI Automation Case Studies

Public, sanitized case studies of AI automation and web systems by **Vijay Kumaran**.

I turn customer problems into working web and AI systems: self-employed since 2014 through referrals, adding AI systems to client work since 2024.

[Play my résumé](https://e1m1-resume.element-bendr.workers.dev) · [LinkedIn](https://www.linkedin.com/in/vijay-kumaran-12792616/) · [Email](mailto:element.bendr@gmail.com)

## Cloudflare Daily News Intelligence Agent — newsharness

- **System:** Cloudflare-native daily news intelligence system.
- **Problem solved:** Daily intelligence workflows often become untraceable AI summaries. This system makes collection, source tracking, provider observability, clustering, extraction, drafts, publishing, and reporting inspectable.
- **What it does:** Runs scheduled news intelligence workflows using Cloudflare Agents SDK, Durable Objects, D1, R2, modular collection providers, provider observability, story clustering, extraction, enrichments, article drafts, public publishing, weekly synthesis, and content refresh checks.
- **What this proves:** Cloudflare Agents SDK, Durable Objects, D1/R2 architecture, AI workflow automation, provider observability, evals, run traces, and inspectable AI reporting.
- **Status:** Built MVP / Cloudflare-native intelligence system.
- **Public/private note:** The repository is private. This public case study is sanitized; source can be discussed in a technical walkthrough where appropriate.

## AI Coding-Agent Memory System — memory-os

- **System:** Governed memory operating system for AI coding agents.
- **Problem solved:** AI coding agents lose context, repeat mistakes, and mix temporary task state with durable knowledge.
- **What it does:** Uses Git-reviewed Markdown as canonical truth, GBrain retrieval, Postgres/pgvector projections, Beads task state, agent skills, evidence/date/source/owner rules, setup/verify/sync/backup/restore workflows, and verification-gated handoffs.
- **What this proves:** AI-assisted engineering operations, memory governance, Postgres/pgvector usage, agent workflow architecture, and evidence-based automation discipline.
- **Status:** Built internal AI coding-agent memory system.
- **Public/private note:** The repository is private. This public case study is sanitized; source can be discussed in a technical walkthrough where appropriate.

## Multi-Site Institutional Publishing System — trifecta-kpdc

- **System:** Multi-site institutional publishing system.
- **Problem solved:** Institutions need to manage notices, PDFs, galleries, metadata, and public updates without depending on a developer for every small change.
- **What it does:** Three public websites run from one private staff admin panel. Staff upload notices and photos to any of the three sites, and only authorised approvers can publish. Cloudflare Pages hosts all four sites, R2 stores notices and galleries, and Cloudflare Access controls staff sign-in.
- **What this proves:** Business/admin system delivery, multi-site monorepo architecture, staff publishing workflows, Cloudflare deployment planning, production readiness, and handover discipline.
- **Status:** Live, with 70 notices and 108 gallery images, all on Cloudflare's free plan.
- **Public/private note:** The repository is private. This public case study is sanitized; source and client material are not published. Live public sites: [Kalyani Patil Degree College](https://www.kpcollege.in/) and [Kalyani Patil Law College](https://kalyanipatillawcollege.in/).

## SteelMade — production furniture brand website

- **System:** Production furniture brand website.
- **Problem solved:** A furniture/manufacturing brand needed a professional web presence with product/category discovery and enquiry paths.
- **What it does:** Production website using Next.js, TypeScript, Sanity for content editing, Cloudinary, and Netlify for responsive brand presentation, product/category navigation, and quote/enquiry-focused flows.
- **What this proves:** Real client delivery, production website build, media-heavy brand website, deployment workflow, and client-facing business outcome.
- **Status:** Production client website.
- **Public/private note:** [Live site](https://steelmade.co.in/) and [public implementation](https://github.com/element-bendr/steelmade-cloudiary) are available.

![SteelMade public homepage showing product navigation and a collection entry point](output/playwright/steelmade-home.png)

## ChronoQuill — WhatsApp publishing automation

- **System:** WhatsApp publishing automation service.
- **Problem solved:** Recurring WhatsApp publishing needs predictable scheduling, duplicate prevention, missed-send recovery, and reviewable operations.
- **What it does:** Local-first deterministic quote ingestion and WhatsApp publishing using Node.js, TypeScript, SQLite, Baileys, CLI operations, persistent auth, inbound reply capture, and systemd deployment.
- **What this proves:** Workflow automation, deterministic scheduling, WhatsApp operational tooling, CLI/service design, and local-first automation.
- **Status:** Built local automation service.
- **Public/private note:** [Public implementation](https://github.com/element-bendr/chronoquill) is available. It is documented as a local automation service.

![ChronoQuill public repository overview](output/playwright/chronoquill-repository.png)

## ArtSports Content OS — structured content automation

- **System:** Structured content planning and caption-generation workflow for Instagram.
- **Problem solved:** Manual content planning creates inconsistent output, missed schedules, and weak review control.
- **What it does:** Uses deterministic calendar planning, YAML schemas, prompt compilation, bounded LLM captions, deterministic fallbacks, validation, retries, manifests, and daily briefs.
- **What this proves:** AI-assisted content operations, human-reviewable outputs, structured planning, deterministic generation discipline, and operator-friendly briefs.
- **Status:** Built content workflow system.
- **Public/private note:** The repository is private. This public case study is sanitized; source and client material are not published.

## Mnemos — governed AI memory prototype

- **System:** Governed AI memory system / prototype.
- **Problem solved:** Knowledge ingestion from web/PDF/paper sources needs reviewable structure instead of loose AI summaries.
- **What it does:** Uses Next.js UI, Node.js control plane, Playwright executor, Postgres source of truth, LLM runtime adapters, patch protocol, audit logs, Docker Compose, health checks, and topic-based notes.
- **What this proves:** Governed AI memory design, LLM patch-review architecture, Playwright ingestion, Dockerized local AI system, auditability, and health-check thinking.
- **Status:** Governed AI memory system / prototype.
- **Public/private note:** The repository is private. This public case study is sanitized; source and internal implementation details are not published.

## Private-work policy

This repository contains no private source code, credentials, client data, internal URLs, or copied Git history. Private work is represented only by factual, high-level system summaries.
