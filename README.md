# TalentTapped — AI-Powered Career Advancement Platform

> Live at [www.talenttapped.com](https://www.talenttapped.com)

---

## Overview

TalentTapped is a career platform built for tech job seekers and students in India's competitive hiring market. It combines an AI-powered resume analysis engine, a real-time resume builder, a curated job portal, and a career blog — all under one roof.

The platform is live, actively used, and built around a core belief: most qualified candidates get filtered out before a human ever reads their resume. TalentTapped fixes that.

---

## Problem Statement

The modern job application funnel is broken for candidates:

- **ATS systems silently reject 75%+ of resumes** before a recruiter sees them — not because the candidate is unqualified, but because of formatting, missing keywords, or poor structure.
- **Resume advice is generic.** Most tools give vague feedback. Candidates need specific, role-aware, actionable analysis.
- **Job discovery is fragmented.** Quality tech roles are scattered across LinkedIn, company career pages, and founder posts — with no single curated source.
- **Students and early-career professionals** have no structured way to understand what's blocking their shortlisting.

TalentTapped addresses all three layers: fix the resume, find the right jobs, and understand what's holding you back.

---

## Key Features

![TalentTapped Home](./screenshots/home.png)

### ResumeLens — AI Resume Analyzer
The core AI feature. Users upload their resume, select a target role and experience level, and receive a comprehensive LLM-powered analysis:

- **ATS Compatibility Score** (0–100) with section-wise breakdown
- **Missing Keywords** — exact terms from the job description that are absent
- **Risk Flags** — formatting patterns, red flags, and structural issues that hurt ATS parsing
- **Readability & Visual Impression Score** — how the resume reads to a human recruiter
- **Grammar & Tone Assessment** — professional tone analysis
- **Improvement Recommendations** — specific, actionable suggestions per section

Powered by a dedicated backend service using **Groq LLM** for fast, structured resume parsing and analysis. The system supports 9 profession categories with curated default job descriptions, and accepts custom JDs for targeted analysis.

![ResumeLens ATS Analyzer](./screenshots/ats.png)

### Real-Time Resume Builder
A production-grade WYSIWYG resume editor with:

- **7 ATS-optimized templates** — Professional, Elegant, Modern, Executive, Classic, Compact, Impact
- **Live side-by-side preview** with real-time rendering
- **Intelligent page-breaking algorithm** — handles both single-column and two-column layouts, measuring DOM sections to break pages accurately at A4 boundaries
- **Delta-based autosave** — only changed sections are sent to the backend (MongoDB `$set` with dot-notation), reducing payload size and preventing data loss
- **Server-side PDF export** via headless Puppeteer with a browser pool (max 5 concurrent), font settling delay, and data-ready polling
- **Template switching** without data loss, using a canonical v3 schema with 15+ section types
- **Undo/redo history**, drag-and-drop section reordering, rich text editing with DOMPurify sanitization
- **Multi-tab conflict resolution** via BroadcastChannel API and version-based optimistic locking

![Resume Builder](./screenshots/builder.png)

### Smart Job Portal
A curated job board aggregating high-intent tech roles:

- Advanced filtering by location, experience, salary range, skills, company type, and date posted
- Application tracking with view/apply/confirm analytics
- Admin-side bulk import, applicant status management, and job analytics dashboard
- 6 major Indian tech hubs, 8 job categories, 50+ companies, 100+ skill tags

![Job Portal](./screenshots/jobs.png)

### Career Blog
A Medium-inspired content platform for career advice, resume tips, interview prep, and industry trends — with rich text editing, categories, SEO optimization, and pagination.

![Career Blog](./screenshots/blog.png)

### Mock Interview Platform *(in development)*
Peer-to-peer mock interview request feed, session management, and structured feedback — designed to close the loop between resume optimization and interview readiness.

---

## Vision

TalentTapped's roadmap is built around making AI the co-pilot for every stage of the job search:

- **Resume → Analysis → Rewrite loop**: Users get feedback, Claude rewrites weak bullet points in their voice, they re-analyze and iterate
- **Job-description-aware resume tailoring**: One-click resume customization for a specific JD, powered by LLM diff and rewrite
- **Interview prep integration**: After landing an interview, Claude generates role-specific practice questions based on the user's resume and the JD
- **Career trajectory insights**: LLM-powered gap analysis between a user's current profile and their target role, with a structured 90-day action plan

The platform already has the infrastructure — auth, resume schema, job data, user profiles, async processing pipeline. What it needs is a more capable LLM at the center of the analysis and rewriting features.

---

## Why This Project Deserves Support

TalentTapped is solving a real, measurable problem for a large and underserved audience — tech job seekers and students who are qualified but invisible to recruiters because of fixable resume issues.

The platform is already live and in use, with real users running ATS checks, building resumes, and applying to jobs. This isn't a prototype — it's a production system with auth, async processing pipelines, PDF generation infrastructure, and a credit-based subscription model.

The next phase of development is entirely AI-driven:

1. **In-editor LLM rewriting** — Users get feedback on weak bullet points and can rewrite them with AI assistance directly inside the resume editor, without leaving the flow.

2. **Job-description-aware resume tailoring** — One-click resume customization for a specific JD, using LLM diff and rewrite to surface the most relevant experience.

3. **Career gap analysis** — LLM-powered comparison between a user's current profile and their target role, with a structured action plan.

The infrastructure is in place. The user base is growing. Access to better AI tooling directly translates to faster iteration on features that have real impact on people's careers.

---

## Stats

| Metric | Value |
|---|---|
| Tech companies listed | 900+ |
| Curated job roles | 2,000+ |
| Resume scores checked | 1,000+ |
| Community members | 2,000+ |

---

## License

MIT License — see `LICENSE` for details.

---

© 2026 TalentTapped. All Rights Reserved.
