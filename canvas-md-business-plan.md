# Canvas-MD Business Plan & Proposal

---

## Executive Summary

Canvas-MD is a desktop application that downloads course materials from the Canvas Learning Management System and converts them into organized, searchable markdown files. Its free tier (Study Mode) acquires users through word-of-mouth at universities. Its paid tier (AI Mode) uses a credit-based micropayment system to generate AI-powered study materials (study guides, flashcards, practice exams, concept glossaries) with 60-75% gross margins. The product is designed for a frictionless transition to a hosted SaaS model as the user base grows, with 80%+ code reuse between the desktop app and the SaaS platform.

**Target market:** College students at Canvas LMS institutions (4,000+ universities, 30M+ students globally).

**Revenue model:** Credit pack sales ($3 / $5 / $10) for AI features. Free core product drives adoption.

**Competitive advantage:** No existing product combines Canvas integration, local markdown conversion, and AI study material generation in a single tool. Closest competitors (Notion AI, Quizlet, Anki) require manual content entry.

**Initial traction strategy:** Word-of-mouth at Indiana University Bloomington, expanding to other Canvas schools organically.

**SaaS transition:** The desktop app architecture is deliberately designed so that the React frontend and FastAPI backend port directly to a hosted model. The cloud backend built for credit processing becomes the SaaS foundation.

---

## 1. Problem Statement

College students face a fragmented, manual workflow for turning lecture materials into effective study resources.

**The current reality:**
1. Professors upload slides (PPTX) and handouts (PDF) to Canvas
2. Students download them manually, one file at a time
3. Files accumulate in a disorganized Downloads folder
4. To study, students either re-read raw slides (inefficient) or manually create their own notes, flashcards, and study guides (time-consuming)
5. Tools like Quizlet, Anki, and Notion require manual data entry from lecture content
6. No existing tool automates the pipeline from "materials on Canvas" to "organized, AI-enhanced study resources on my computer"

**The pain points:**
- Downloading 25+ files per course per semester is tedious and error-prone
- PowerPoint slides are hard to search and reference quickly
- Creating flashcards and study guides manually takes 2-5 hours per exam
- Students who fall behind on note-taking never catch up
- Existing AI study tools (ChatGPT, Claude) require copy-pasting content, which breaks at scale

**The opportunity:** Automate the entire pipeline from Canvas to study-ready materials in minutes, not hours.

---

## 2. Solution

Canvas-MD solves this in two layers:

### Study Mode (Free)
- One-click download of all lecture materials from any Canvas course
- Automatic conversion to clean, searchable markdown with images preserved
- Organized directory structure mirroring the professor's course modules
- Speaker notes extracted from PowerPoint files
- Incremental sync (re-run to catch new uploads, skip already-downloaded files)
- Works offline after initial download

**Value proposition:** "All your lecture materials, organized and searchable, in 60 seconds."

### AI Mode (Paid)
- Study guide generation (per-module synthesis of all lectures)
- Flashcard generation with Anki-compatible export
- Practice exam generation (multiple choice, T/F, short answer with hidden answers)
- Concept glossary with cross-references
- Image and diagram descriptions (AI explains what each figure shows)
- Real-time cost estimation before processing
- Credit-based payment (no subscriptions, no commitments)

**Value proposition:** "A complete study kit for every course, generated in minutes for a few dollars."

---

## 3. Market Analysis

### Total Addressable Market (TAM)

Canvas LMS is the most widely used learning management system in higher education.

- **4,000+ institutions** use Canvas globally
- **30+ million students** have Canvas accounts
- Canvas dominates in the US (used by the majority of 4-year universities) and has growing international presence

If even 1% of Canvas students (300,000) used Study Mode, and 10% of those (30,000) converted to AI Mode spending an average of $10/semester, that's $300,000/semester or $600,000/year in revenue.

### Serviceable Addressable Market (SAM)

Starting at IU Bloomington:
- ~45,000 enrolled students
- Virtually all courses use Canvas
- Assuming 5% adoption in Year 1 (~2,250 students) with 15% AI Mode conversion (~337 paying users)
- Average spend: $8/semester
- Year 1 IU revenue: ~$5,400 (two semesters)

Expanding to 5 Big Ten schools in Year 2:
- ~250,000 combined students
- 3% adoption (~7,500), 15% AI conversion (~1,125 paying)
- Average spend: $10/semester
- Year 2 revenue: ~$22,500

### Competitive Landscape

| Competitor | What It Does | Why Canvas-MD Wins |
|---|---|---|
| **Quizlet** | Manual flashcard creation + AI generation from pasted text | Doesn't integrate with Canvas. User must manually copy content. $36/year subscription. |
| **Anki** | Manual flashcard creation (free, powerful) | No AI generation. No Canvas integration. Steep learning curve. |
| **Notion AI** | AI writing assistant in notes | Doesn't download from Canvas. General-purpose, not study-optimized. $10/month. |
| **ChatGPT/Claude** | General AI, can process pasted content | No Canvas integration. Manual copy-paste doesn't scale. No structured output. |
| **Canvas Grab** | Downloads all files from Canvas to local directory | No conversion. No AI. Raw file dump only. Developer-only tool (Python CLI). |
| **Course Hero / Chegg** | Study resources (often from other students) | $15-20/month subscription. Not from YOUR professor's actual lectures. Academic integrity concerns. |

**Canvas-MD's moat:** It's the only tool that connects directly to Canvas, handles the conversion pipeline, and generates AI study materials in one seamless workflow. Competitors either require manual input or don't produce study-specific output.

---

## 4. Business Model

### Revenue Stream: Credit Pack Sales

| Pack | Price | Credits | Stripe Fee | Net Revenue | API Cost (est.) | Gross Profit | Margin |
|---|---|---|---|---|---|---|---|
| Starter | $3.00 | 10 | $0.39 | $2.61 | $0.70 | $1.91 | 64% |
| Standard | $5.00 | 20 | $0.45 | $4.55 | $1.40 | $3.15 | 63% |
| Bulk | $10.00 | 50 | $0.59 | $9.41 | $3.50 | $5.91 | 59% |

API cost assumes Claude Haiku 4.5 at $1/$5 per million tokens, with each credit consuming approximately $0.07 in API fees.

**Typical user spending:**
- Light user (1-2 features per course, 3 courses): $3-5/semester (Starter pack)
- Medium user (full suite, 4-5 courses): $5-10/semester (Standard pack)
- Heavy user (all courses, multiple runs): $10-20/semester (Bulk pack)

### Customer Acquisition Cost (CAC)

**Free tier CAC: $0.** Study Mode costs nothing to deliver (runs locally on user's machine).

**AI Mode conversion cost: ~$0.21 per user.** Each new account gets 3 free credits as a signup bonus. At ~$0.07 per credit in API cost, that's $0.21 to give every new user a taste of AI Mode. This is the cost of one-third of a campus vending machine coffee.

**Word-of-mouth amplifier:** Referral program gives 3 credits to both referrer and new user. Cost: $0.42 per successful referral. With organic virality (students share tools with classmates and study groups), CAC stays near zero.

### Unit Economics

**Per paying user per semester:**
- Average revenue: $8.00
- Stripe fees: ~$0.50
- API costs: ~$2.50
- Cloud hosting (allocated): ~$0.10
- **Net profit per user per semester: ~$4.90 (61% net margin)**

**Breakeven on cloud infrastructure:**
- Railway hosting: $5/month = $60/year
- Domain: $12/year
- Total fixed costs: ~$72/year
- Breakeven: 15 paying users per year (at $4.90 profit each)

That's absurdly achievable. You need 15 friends to buy a single credit pack each to cover all infrastructure costs.

---

## 5. Go-To-Market Strategy

### Phase 1: IU Bloomington Launch (Months 1-3)

**Target:** 200-500 Study Mode users, 30-75 AI Mode conversions.

**Tactics:**
- Personal network: Share with classmates, study groups, friends in CS/business/stats courses
- Reddit: Post to r/IndianaUniversity, r/college, r/studytips (genuine product, not spam)
- Discord: IU student Discord servers, CS/engineering channels
- In-person demos: Show friends the before/after (raw Canvas files vs. organized markdown + AI study guide)
- Course-specific targeting: Process your own courses, share the output quality as proof
- Feedback loop: First 50 users get 10 free credits in exchange for feedback

**Key metric:** Conversion rate from Study Mode → AI Mode. Target: 15-20%.

### Phase 2: Organic Expansion (Months 4-8)

**Target:** 1,000-3,000 Study Mode users across multiple schools.

**Tactics:**
- Referral program: 3 credits each for referrer + new user
- Word-of-mouth: Students transfer, have friends at other schools, share in broader communities
- SEO: Landing page targeting "download Canvas materials", "Canvas to markdown", "AI study guide generator"
- YouTube: 2-minute demo video showing the full workflow
- Product Hunt launch: Free product + AI angle performs well on PH

**Growth lever:** Canvas-MD works with ANY Canvas institution. A student at Purdue, Ohio State, or UCLA can use it immediately with zero changes. Growth is limited only by awareness, not compatibility.

### Phase 3: SaaS Transition (Months 9-14)

**Target:** 5,000+ users, transition to hosted model for broader market.

**What changes:**
- Users no longer download a desktop app
- Web app at canvasmd.app with Canvas OAuth (one-click login, no API token setup)
- Conversion runs on cloud servers instead of locally
- Same credit system, same UI
- Mobile-friendly (works in any browser)
- Subscription option alongside credit packs (e.g., $5/month for 30 credits + Study Mode in cloud)

**Why this is the right time:** By month 9, you have validated the product-market fit with hundreds of paying users, you understand the unit economics precisely from real usage data, and the codebase is architected for this transition (80%+ reuse).

### Phase 4: Scale (Months 15+)

**Targets:** University partnerships, institutional licensing.

**Opportunities:**
- **Institutional licenses:** Sell directly to university IT departments or student success offices. "$2/student/semester for unlimited AI study materials for all enrolled students." At a 40,000-student university, that's $80,000/semester.
- **LMS integrations:** Build a Canvas LTI (Learning Tools Interoperability) integration that embeds directly in the Canvas interface. Students click a button within Canvas, no separate app needed.
- **Multi-LMS expansion:** Adapt the backend for Blackboard, Brightspace (D2L), Moodle. Same conversion + AI pipeline, different LMS API connector.
- **Professor-facing tools:** "Convert your lecture slides to accessible markdown notes for students with disabilities." Accessibility compliance is a strong institutional selling point.

---

## 6. Financial Projections

### Year 1 (Desktop App Phase)

| Quarter | Study Mode Users | AI Mode Users | Revenue | API Costs | Stripe Fees | Hosting | Net Profit |
|---|---|---|---|---|---|---|---|
| Q1 (launch) | 200 | 30 | $240 | $75 | $15 | $15 | $135 |
| Q2 | 500 | 75 | $600 | $190 | $40 | $15 | $355 |
| Q3 (summer dip) | 300 | 40 | $320 | $100 | $20 | $15 | $185 |
| Q4 | 800 | 120 | $960 | $300 | $60 | $15 | $585 |
| **Year 1 Total** | **800** | **~265** | **$2,120** | **$665** | **$135** | **$60** | **$1,260** |

Assumptions: Average AI Mode spend of $8/semester. Q3 dip for summer. Conservative growth.

This isn't life-changing money, but it validates the model and covers all costs with profit. More importantly, it builds a user base of 800+ students who've experienced the product.

### Year 2 (Multi-School + SaaS Transition)

| Quarter | Study Mode Users | AI Mode Users | Revenue | API Costs | Hosting | Net Profit |
|---|---|---|---|---|---|---|
| Q1 | 1,500 | 225 | $2,250 | $700 | $30 | $1,320 |
| Q2 (SaaS launch) | 3,000 | 450 | $4,500 | $1,400 | $50 | $2,650 |
| Q3 | 2,000 | 300 | $3,000 | $940 | $50 | $1,810 |
| Q4 | 5,000 | 750 | $7,500 | $2,350 | $100 | $4,550 |
| **Year 2 Total** | **5,000** | **~1,725** | **$17,250** | **$5,390** | **$230** | **$10,330** |

Year 2 adds the SaaS version mid-year, removes the install barrier, and expands to multiple schools. Still conservative: 5,000 users across hundreds of universities is a tiny fraction of the Canvas market.

### Year 3 (Scale + Institutional Sales)

If you land even one institutional deal (university-wide license) in Year 3, the economics change dramatically. A single mid-size university paying $2/student/semester for 20,000 students = $80,000/year from one client. Three such deals plus continued direct-to-student revenue could put you at $200,000-300,000 ARR.

---

## 7. SaaS Transition — Technical Detail

### What Changes

| Component | Desktop App | SaaS |
|---|---|---|
| Frontend | Bundled in app, served from localhost | Hosted on Vercel or Cloudflare Pages |
| Study Mode backend | Runs locally on user's machine | Runs on cloud servers (Railway, Fly.io, or AWS) |
| Canvas auth | Manual API token (user generates in Canvas) | Canvas OAuth2 (one-click browser flow) |
| File storage | Local filesystem | Temporary cloud storage (S3/R2), ZIP download to user |
| Conversion | Python running locally | Python running on cloud (same code, different hosting) |
| AI Mode | Already routes through cloud backend | Same, no change |
| Credits/Payments | Already handled by cloud backend | Same, no change |

### What Stays the Same (80%+ reuse)

- React frontend (swap localhost URLs for production URLs)
- FastAPI route structure
- Conversion pipeline (pptx2md, markitdown, image extraction)
- AI Mode prompts and processing logic
- Credit system and Stripe integration
- User accounts and auth

### Canvas OAuth2 (SaaS requirement)

The SaaS version replaces manual API tokens with Canvas OAuth2. User clicks "Connect Canvas" → redirected to their school's Canvas login → approves the app → redirected back with an auth code → your backend exchanges it for an access token.

This requires a **Canvas Developer Key** per institution. IU's Canvas admin can create one for you. For scaling to other schools, you'll need to onboard each school's Canvas admin (or use Instructure's global developer key program if available).

### Infrastructure Scaling for SaaS

The conversion pipeline is CPU-bound (no GPU needed). A single Railway instance ($5/month) handles Study Mode for dozens of concurrent users. Scaling to thousands requires:
- Horizontal scaling: multiple backend instances behind a load balancer
- Job queue: Celery or ARQ for async conversion jobs
- Temporary storage: S3-compatible (Cloudflare R2 is free for 10GB/month) for holding files during conversion
- CDN: Cloudflare for frontend static assets

Estimated SaaS infrastructure at 5,000 users:
- Railway (backend): $20-50/month
- Cloudflare R2 (temp storage): Free-$5/month
- Vercel (frontend): Free
- Turso (database): Free tier
- **Total: $25-55/month**

---

## 8. Risk Analysis

### Technical Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Canvas API changes or deprecation | Low | High | Canvas API is stable and versioned. `canvasapi` library tracks changes. Pin API version. |
| Anthropic pricing increase | Medium | Medium | Credit system decouples your pricing from API pricing. Absorb small increases, pass large ones to credit pricing. Switch to OpenAI or another provider if needed. |
| Conversion quality issues on complex slides | Medium | Low | Support multiple conversion engines. Full-page rendering fallback. User can report issues. |
| macOS/Windows code signing issues | Low | Medium | Apple Developer account (have it). SignPath for Windows (free for OSS). Documented fallback instructions. |

### Business Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Low conversion to AI Mode | Medium | High | 3 free credits let users experience value before paying. Optimize onboarding to showcase AI output quality. Study Mode alone is still a useful portfolio project. |
| Canvas blocks or rate-limits the tool | Low | High | Tool uses official API with proper auth. Not scraping. Follows Canvas API Terms of Service. Institutional partnership in SaaS phase eliminates this risk. |
| Competition from Canvas itself | Low | High | Canvas is an LMS platform, not a study tool company. They're unlikely to build AI study material generation. If they do, it will be generic, not as focused. |
| Academic integrity concerns | Medium | Medium | Position as a study aid, not a cheating tool. AI generates practice questions and study guides from the student's own course materials, which is no different from making flashcards by hand. Clear messaging in marketing. |
| Student budget sensitivity | Medium | Low | Credit packs start at $3. Full semester costs $5-15. This is dramatically cheaper than any alternative (Chegg $15/mo, Course Hero $10/mo, textbooks $200+). |

### Regulatory / Policy Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| University policy against Canvas API tools | Low | Medium | Using the official, documented, user-authorized API. Students generate their own tokens. No different from the dozens of existing Canvas tools. |
| FERPA concerns | Low | Medium | Student data stays on the student's machine in Study Mode. AI Mode transmits lecture content (not student records). Privacy policy clearly states what data is processed. |
| Stripe payment regulations for student users | Low | Low | Stripe handles all compliance. No age restrictions on credit card transactions in the US for 18+ college students. |

---

## 9. Team & Resources

### Current Team

**Anthony** — Solo founder (for now). CS student at IU Bloomington with specializations in AI and security. Relevant skills: Python, JavaScript, React, FastAPI, API integration, macOS/Windows development. Has deployed production software (MSC label maker), built iOS apps (Plater), and has experience with system administration and infrastructure.

### What's Needed Later

| Role | When | Why |
|---|---|---|
| Beta testers (5-10 friends) | Sprint 6 | QA the install experience, find UX issues |
| Designer (contract) | Pre-SaaS launch | Landing page, marketing materials, app icon/branding |
| Second developer (part-time) | If institutional sales develop | Handle school onboarding, LTI integration, scale engineering |

The product is scoped for a solo developer through the desktop app phase and early SaaS transition. Additional help only becomes necessary if institutional sales create support/onboarding load.

---

## 10. Milestones & Timeline

| Milestone | Target Date | Success Criteria |
|---|---|---|
| Study Mode MVP | Week 6 | Can download + convert a full IU course to markdown |
| Cloud backend + credits live | Week 9 | Stripe Checkout works, credits can be purchased and spent |
| AI Mode MVP | Week 12 | Study guide + flashcard generation working end-to-end |
| macOS + Windows installers | Week 14 | Non-technical friend installs and uses successfully |
| IU beta launch | Week 15 | 20+ active users, first credit pack purchased |
| Public launch | Week 18 | Landing page live, 100+ users, product on Reddit/PH |
| SaaS beta | Month 9 | Web version with Canvas OAuth, 500+ users on desktop |
| SaaS launch | Month 12 | Desktop app sunsetted or maintained alongside SaaS |
| First institutional contact | Month 14 | Meeting with IU student success office or IT |
| $1,000 MRR | Month 18 | Sustainable revenue milestone |

---

## 11. Funding & Budget

### Startup Costs (Out of Pocket)

| Item | Cost | Notes |
|---|---|---|
| Apple Developer Account | $0 | Already have through student program |
| Domain (canvasmd.app) | $12/year | Or similar domain |
| Railway hosting | $5/month | Cloud backend, scales to zero when idle |
| Stripe account | $0 | Free to create, fees are per-transaction |
| Anthropic API (development) | ~$20 | Total during development, using Haiku |
| SignPath.io (Windows signing) | $0 | Free for open source |
| GitHub (hosting + CI/CD) | $0 | Free for public repos |
| Vercel (SaaS frontend hosting) | $0 | Free tier |
| **Total Year 1 startup cost** | **~$100** | |

### Ongoing Costs (Scale with Revenue)

| Item | Cost | Scales With |
|---|---|---|
| Anthropic API | ~30% of credit revenue | Number of AI Mode users |
| Stripe fees | ~7% of credit revenue | Number of transactions |
| Railway hosting | $5-50/month | Traffic volume |
| Domain renewal | $12/year | Fixed |
| **Total ongoing margin** | **~60%+ of revenue** | |

### Funding Needed: $0

This project requires no external funding. Startup costs are under $100. Variable costs (API, Stripe) are covered by revenue from credit sales. The product can be built, launched, and scaled to profitability as a solo bootstrapped project.

If you later pursue institutional sales, you may want a small budget for a professional website and marketing materials (~$500-1,000), but that's self-funded from product revenue at that point.

---

## 12. Exit / Long-Term Vision

### Option A: Lifestyle Business
Continue as a solo founder generating $2,000-5,000/month from direct-to-student sales. Low stress, passive income while pursuing your career in cybersecurity. Product requires minimal maintenance once stable.

### Option B: EdTech Startup
Pursue institutional sales aggressively. Raise a small seed round ($100K-250K) to hire a sales person and a second engineer. Target $500K-1M ARR within 3 years. Attractive acquisition target for Canvas/Instructure, an LMS competitor, or an EdTech company.

### Option C: Acqui-hire / Strategic Acquisition
The Canvas integration expertise, user base, and LTI implementation make this an attractive acquisition target for companies like:
- **Instructure** (Canvas parent company) — could integrate directly into Canvas as a premium feature
- **Chegg / Course Hero** — adding AI study material generation from actual course content
- **Quizlet** — Canvas integration they don't currently have
- **An AI company** — vertical AI in education is a hot space

### Option D: Open Source Core
Open-source Study Mode entirely. Keep AI Mode as the commercial product. This accelerates adoption (students trust open-source tools), provides community contributions for LMS adapters (Blackboard, Moodle, D2L), and positions the AI features as the clear value-add worth paying for.

---

## 13. Why Now

Three trends converge to make this the right time:

1. **AI API costs have plummeted.** Claude Haiku at $1/$5 per MTok makes per-course AI processing cost less than $1. Two years ago, this same workload would have cost $10-20 per course, making the micropayment model unviable.

2. **Canvas dominance is established.** Canvas won the LMS war in US higher education. Building on their API means building on a stable, dominant platform, not a risky bet.

3. **Students expect AI study tools.** The generation entering college now has used ChatGPT since high school. They expect AI-enhanced study workflows. But they're manually copying slides into ChatGPT because no one has built the integration layer from LMS to AI. Canvas-MD is that integration layer.

---

## Appendix: Key Assumptions

- Canvas API remains freely accessible to authenticated students
- Anthropic Haiku pricing stays at or below $1/$5 per MTok (or equivalent alternatives exist)
- Credit pack conversion rate (Study Mode → AI Mode) of 15-20%
- Average AI Mode spend of $8-10 per semester per paying user
- Word-of-mouth growth of 3-5x per semester at target schools
- No significant competitor enters this specific niche within 12 months of launch
