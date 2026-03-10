# Canvas-MD: Final Technical Plan

## Course Material Downloader & Markdown Converter with AI Study Tools

---

## Table of Contents

1. Product Overview
2. System Architecture
3. Tech Stack
4. Canvas API Integration
5. Study Mode — Full Specification
6. AI Mode — Full Specification
7. Cloud Backend (Credits, Payments, API Proxy)
8. Credit System & Pricing Engine
9. GUI Design & User Experience
10. macOS Distribution
11. Windows Distribution
12. Security Considerations
13. Full Project Structure
14. Development Roadmap
15. Gotchas & Edge Cases
16. Resource Index

---

## 1. Product Overview

Canvas-MD is a desktop application that connects to the Canvas LMS, downloads course lecture materials (PPTX, PDF), converts them to searchable markdown files with preserved images and structure, and optionally generates AI-powered study materials (study guides, flashcards, practice exams, concept glossaries) via a pay-per-use credit system.

**Two modes:**

- **Study Mode (Free):** Download, convert, and organize. No account required, no internet needed after download. This is the core product and stands alone as fully useful.
- **AI Mode (Paid, credit-based):** LLM-powered study material generation. Users buy credit packs through in-app Stripe Checkout. The app estimates cost before processing. All AI calls route through your cloud backend using your Anthropic API key. Users never touch an API key or developer console.

**Distribution:** Signed native installers for macOS (.dmg) and Windows (.exe via Inno Setup). Non-technical users download, install, and use without ever opening a terminal.

**Revenue model:** Credit pack sales with 60-75% gross margin after API and payment processing costs. Study Mode is the free acquisition channel. AI Mode is the monetization layer.

---

## 2. System Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    User's Browser                         │
│  ┌─────────────────────────────────────────────────────┐ │
│  │              Web Frontend (React)                    │ │
│  │  ┌───────────┐  ┌────────────┐  ┌───────────────┐  │ │
│  │  │  Course    │  │  Download  │  │  Conversion   │  │ │
│  │  │  Selector  │  │  Manager   │  │  Status       │  │ │
│  │  └───────────┘  └────────────┘  └───────────────┘  │ │
│  │  ┌───────────┐  ┌────────────┐  ┌───────────────┐  │ │
│  │  │  AI Mode  │  │  Credit    │  │  Settings     │  │ │
│  │  │  Panel    │  │  Store     │  │  Panel        │  │ │
│  │  └───────────┘  └────────────┘  └───────────────┘  │ │
│  └─────────────────────────────────────────────────────┘ │
└──────────────┬────────────────────────┬──────────────────┘
               │ localhost              │ HTTPS
               │ (Study Mode)           │ (AI Mode)
┌──────────────▼──────────┐  ┌──────────▼──────────────────┐
│   Local FastAPI Backend  │  │   Cloud Backend              │
│  ┌────────┐ ┌─────────┐ │  │  (Railway/Fly.io)            │
│  │ Canvas │ │Download │ │  │  ┌──────────┐ ┌───────────┐  │
│  │ Client │ │Manager  │ │  │  │  Auth &   │ │  Stripe   │  │
│  ├────────┤ ├─────────┤ │  │  │  Credits  │ │  Webhook  │  │
│  │Convert │ │ Image   │ │  │  ├──────────┤ ├───────────┤  │
│  │Pipeline│ │Handler  │ │  │  │  AI Proxy │ │  Usage    │  │
│  └────────┘ └─────────┘ │  │  │ (Anthropic│ │  Tracker  │  │
│                          │  │  │  API)     │ │           │  │
│  Runs on user's machine  │  │  └──────────┘ └───────────┘  │
│  No internet needed for  │  │                               │
│  Study Mode after DL     │  │  Handles AI requests,         │
└──────────────────────────┘  │  credit validation,            │
               │               │  payment processing            │
               ▼               └───────────────┬───────────────┘
         Local Filesystem                      │
         (organized output)              ┌─────▼──────┐
                                         │ Anthropic  │
                                         │ API (Haiku)│
                                         └────────────┘
```

### Key Architectural Decisions

**Study Mode is fully local.** The Canvas API calls, file downloads, and markdown conversion all run on the user's machine via the bundled FastAPI backend. After the initial download from Canvas, no internet is needed. This keeps Study Mode genuinely free with zero server cost to you.

**AI Mode routes through your cloud backend.** When the user triggers AI features, the local app sends the converted markdown content to your cloud service. The cloud service validates the user's credit balance, makes the Anthropic API call with your key, deducts credits, and returns the result. The user never sees an API key or knows Anthropic exists.

**Two-server split keeps costs minimal.** The local backend handles the heavy lifting (downloads, conversion). The cloud backend is lightweight (just proxying text to Anthropic and managing credits). A single $5/month Railway instance can handle thousands of users because each request is just a thin relay to Anthropic.

### Communication Pattern

**Local backend ↔ Frontend:** REST API + WebSocket on `localhost:PORT`. REST for request/response (course lists, config). WebSocket for real-time progress during downloads and conversions.

**Local app ↔ Cloud backend:** HTTPS REST. The local app sends AI requests to `https://api.canvasmd.app/v1/ai/process`. The cloud backend validates the auth token, checks credits, calls Anthropic, deducts credits, returns the response. Simple request/response, no WebSocket needed here since the user sees a progress spinner for individual AI operations.

---

## 3. Tech Stack

### Local App — Backend (Python 3.12)

| Component | Library | Role |
|---|---|---|
| Web framework | `FastAPI` + `uvicorn` | REST API + WebSocket, async-native |
| Canvas API | `canvasapi` | Handles auth, pagination, all Canvas endpoints |
| HTTP downloads | `httpx` (async) | Streaming downloads, retry, connection pooling |
| PPTX → Markdown | `pptx2md` | Slide structure preservation, image extraction |
| PDF → Markdown | `markitdown[all]` (Microsoft) | General-purpose, lightweight, no PyTorch |
| Image extraction (PPTX) | `python-pptx` | Slide shapes, images, speaker notes, charts |
| Image extraction (PDF) | `PyMuPDF` (fitz) | Embedded images, page rendering |
| Slide rendering fallback | LibreOffice (headless) | `.ppt` → `.pptx`, complex slide → image |
| Config | `tomli` / `tomli-w` | TOML config read/write |
| Keychain | `keyring` | Secure token storage (macOS Keychain, Windows Credential Manager) |
| Progress display | `rich` (CLI fallback) | Formatted output if CLI mode is used |

### Local App — Frontend

| Component | Library | Role |
|---|---|---|
| Framework | React 18 (Vite) | Component-based UI |
| Styling | Tailwind CSS | Utility-first, consistent design |
| WebSocket | Native API | Real-time progress from local backend |
| HTTP | `fetch` / `axios` | REST calls to local + cloud backends |
| Icons | `lucide-react` | Clean icon set |
| Toasts | `sonner` | Notifications |
| Payments | Stripe.js + `@stripe/stripe-js` | Embedded Checkout for credit purchases |

### Cloud Backend

| Component | Library/Service | Role |
|---|---|---|
| Framework | FastAPI (or Hono on Cloudflare Workers) | AI proxy endpoints, credit management |
| Database | Turso (SQLite edge) or Supabase (Postgres) | User accounts, credit balances, usage logs |
| Payments | Stripe | Credit pack purchases, webhooks |
| AI API | `anthropic` Python SDK | Proxied calls to Claude Haiku 4.5 |
| Auth | JWT (PyJWT) | Stateless auth tokens for local app ↔ cloud |
| Hosting | Railway ($5/mo) or Fly.io (free tier) | Lightweight, scales to zero when idle |
| Monitoring | Sentry (free tier) | Error tracking |

### Packaging & Distribution

| Target | Tool | Output |
|---|---|---|
| macOS | PyInstaller + `create-dmg` | Signed/notarized `.app` in `.dmg` |
| macOS signing | `codesign` + `notarytool` | Apple Developer certificate |
| Windows | PyInstaller + Inno Setup | `.exe` installer with setup wizard |
| Windows signing | SignPath.io (free for OSS) | EV certificate, zero SmartScreen warnings |
| CI/CD | GitHub Actions | Auto-build on tagged releases |

---

## 4. Canvas API Integration

### Authentication Flow

1. App launches, detects no config → opens Setup Wizard in browser
2. Wizard walks user through token generation with step-by-step screenshots:
   - "Log into Canvas at [your school URL]"
   - "Click your profile picture → Settings"
   - "Scroll to Approved Integrations → + New Access Token"
   - "Name it 'Canvas-MD', click Generate Token"
   - "Copy the token and paste it below"
3. Direct link opens `https://[school].instructure.com/profile/settings`
4. User pastes token → app validates via `GET /api/v1/users/self`
5. Success: "Connected as [Name]! You have [N] active courses."
6. Token stored securely in system keychain via `keyring` library

**Config file (`~/.canvas-md/config.toml`):**
```toml
[canvas]
base_url = "https://iu.instructure.com"
# Token stored in system keychain, not in this file

[output]
directory = "~/Canvas Notes"
file_types = "both"

[conversion]
engine = "auto"
extract_images = true
image_dpi = 200
include_speaker_notes = true

[account]
# Cloud backend auth
device_id = "uuid-generated-on-first-run"
auth_token = ""  # JWT from cloud backend, stored in keychain
```

### API Endpoints Used

**Course listing:**
```python
canvas = Canvas(base_url, token)
courses = canvas.get_courses(enrollment_state="active")
```

**Module enumeration (primary, preserves course structure):**
```python
modules = course.get_modules()
for module in modules:
    items = module.get_module_items()
    for item in items:
        if item.type == "File":
            file_obj = course.get_file(item.content_id)
```

**Files API (fallback for unlinked files):**
```python
all_files = course.get_files()
# Deduplicate against module-discovered files by file ID
```

### Rate Limiting

Canvas enforces ~700 requests per 10-minute window. Track `X-Rate-Limit-Remaining` header. When it drops below 50, pause for 30 seconds. File downloads use pre-signed S3 URLs that don't count against the rate limit.

---

## 5. Study Mode — Full Specification

Study Mode is the complete free product. No account, no payment, no cloud connection after download.

### 5.1 Course Selection

**UI:** Card grid of all active courses. Each card shows course name, code, term, and file count badge (PPTX/PDF breakdown). Multi-select with "Select All" option. Search/filter bar at top.

### 5.2 File Enumeration & Filtering

After course selection, the app displays a file tree organized by module with checkboxes. Quick filter buttons: "PPTX Only", "PDF Only", "Both", "All Files". Total download size estimate at bottom.

**Implementation:**
```python
PPTX_TYPES = {".pptx", ".ppt"}
PDF_TYPES = {".pdf"}

def passes_filter(file_obj, file_types):
    ext = Path(file_obj.display_name).suffix.lower()
    if file_types == "pptx": return ext in PPTX_TYPES
    elif file_types == "pdf": return ext in PDF_TYPES
    elif file_types == "both": return ext in PPTX_TYPES | PDF_TYPES
    else: return True
```

### 5.3 Download Pipeline

**Async download with concurrency limit and progress:**
```python
async def download_batch(files, output_dir, ws):
    semaphore = asyncio.Semaphore(5)
    async with httpx.AsyncClient(follow_redirects=True, timeout=120.0) as client:
        for i, file_info in enumerate(files):
            async with semaphore:
                dest = output_dir / file_info["module"] / "raw" / file_info["filename"]
                dest.parent.mkdir(parents=True, exist_ok=True)

                # Skip if already downloaded and same size
                if dest.exists() and dest.stat().st_size == file_info["size"]:
                    await ws.send_json({"type": "download", "file": file_info["filename"],
                                         "status": "skipped", "current": i+1, "total": len(files)})
                    continue

                async with client.stream("GET", file_info["url"]) as response:
                    total = int(response.headers.get("content-length", 0))
                    downloaded = 0
                    with open(dest, "wb") as f:
                        async for chunk in response.aiter_bytes(8192):
                            f.write(chunk)
                            downloaded += len(chunk)
                            await ws.send_json({"type": "download", "file": file_info["filename"],
                                                 "progress": downloaded/total if total else 0,
                                                 "current": i+1, "total": len(files)})
```

**Retry logic:** 3 attempts per file, exponential backoff (1s, 3s, 9s). Failed files are logged and reported, not fatal to the batch.

### 5.4 Conversion Pipeline

**Engine selection:**
```python
def select_engine(file_path):
    ext = file_path.suffix.lower()
    if ext == ".pptx": return "pptx2md"
    elif ext == ".ppt": return "libreoffice_then_pptx2md"
    elif ext == ".pdf": return "markitdown"
    else: return "markitdown"
```

**PPTX conversion (pptx2md):**
```python
from pptx2md import convert, ConversionConfig

def convert_pptx(input_path, output_dir):
    md_path = output_dir / "markdown" / input_path.with_suffix(".md").name
    img_dir = output_dir / "markdown" / "images"
    convert(ConversionConfig(
        pptx_path=input_path, output_path=md_path,
        image_dir=img_dir, disable_notes=False, enable_slides=True
    ))
    # Add YAML frontmatter
    inject_frontmatter(md_path, input_path)
    # Extract speaker notes via python-pptx
    notes = extract_speaker_notes(input_path)
    if notes: append_speaker_notes(md_path, notes)
```

**Speaker notes extraction:**
```python
from pptx import Presentation

def extract_speaker_notes(pptx_path):
    prs = Presentation(str(pptx_path))
    notes = []
    for i, slide in enumerate(prs.slides, 1):
        if slide.has_notes_slide:
            text = slide.notes_slide.notes_text_frame.text.strip()
            if text: notes.append({"slide": i, "text": text})
    return notes
```

**PDF conversion (markitdown):**
```python
from markitdown import MarkItDown

def convert_pdf(input_path, output_dir):
    md = MarkItDown()
    result = md.convert(str(input_path))
    md_path = output_dir / "markdown" / input_path.with_suffix(".md").name
    # Extract images separately via PyMuPDF
    img_count = extract_pdf_images(input_path, output_dir / "markdown" / "images")
    inject_frontmatter(md_path, input_path)
    md_path.write_text(generate_frontmatter(input_path) + "\n\n" + result.text_content)
```

**PDF image extraction:**
```python
import fitz

def extract_pdf_images(pdf_path, output_dir):
    output_dir.mkdir(parents=True, exist_ok=True)
    doc = fitz.open(str(pdf_path))
    count = 0
    for page_num in range(len(doc)):
        for img_idx, img in enumerate(doc[page_num].get_images(full=True)):
            try:
                base_image = doc.extract_image(img[0])
                img_name = f"page-{page_num+1:03d}-img-{img_idx:03d}.{base_image['ext']}"
                (output_dir / img_name).write_bytes(base_image["image"])
                count += 1
            except Exception: continue
    doc.close()
    return count
```

**Full-page rendering fallback (when extraction fails):**
```python
def render_pdf_pages(pdf_path, output_dir, dpi=200):
    doc = fitz.open(str(pdf_path))
    for page_num in range(len(doc)):
        pix = doc[page_num].get_pixmap(dpi=dpi)
        pix.save(str(output_dir / f"page-{page_num+1:03d}.png"))
    doc.close()
```

**Old .ppt handling:**
```python
import subprocess

def convert_ppt_to_pptx(ppt_path):
    subprocess.run(["libreoffice", "--headless", "--convert-to", "pptx",
                     "--outdir", str(ppt_path.parent), str(ppt_path)],
                    check=True, capture_output=True, timeout=60)
    return ppt_path.with_suffix(".pptx")
```

### 5.5 YAML Frontmatter

Every generated markdown file gets metadata:
```yaml
---
source_file: lecture-05-regression.pptx
source_type: pptx
course: STAT-S350 Intro to Statistical Inference
module: Week 05 - Linear Regression
converted_at: 2026-03-09T14:30:00
converter_engine: pptx2md
image_count: 12
slide_count: 34
has_speaker_notes: true
---
```

### 5.6 Output Directory Structure

```
~/Canvas Notes/
└── STAT-S350-Intro-to-Statistical-Inference/
    ├── Week-01-Intro-to-Probability/
    │   ├── raw/
    │   │   ├── Lecture-01-Slides.pptx
    │   │   └── Lecture-01-Handout.pdf
    │   └── markdown/
    │       ├── Lecture-01-Slides.md
    │       ├── Lecture-01-Handout.md
    │       └── images/
    │           ├── slide-01-img-001.png
    │           └── page-003-img-001.png
    ├── Week-02-Random-Variables/
    │   └── ...
    ├── Unlinked-Files/
    │   └── ...
    └── .canvas-md/
        ├── manifest.json
        └── conversion.log
```

The `manifest.json` tracks file IDs, hashes, and timestamps for incremental sync. Re-running skips already-downloaded files.

---

## 6. AI Mode — Full Specification

AI Mode is the paid feature layer. All AI processing runs through your cloud backend using your Anthropic API key. Users interact via credits, never API keys.

### 6.1 User Flow

1. User toggles AI Mode in the sidebar
2. If not logged in, prompted to create a Canvas-MD account (email + password, or "Sign in with Google")
3. Sees their credit balance (e.g., "12 credits remaining")
4. Selects which courses/modules to process
5. Selects which features: Study Guides, Flashcards, Practice Questions, Concept Glossary, Image Descriptions
6. App shows real-time cost estimate: "This will use approximately 8 credits"
7. If sufficient credits → "Generate Study Materials" button
8. If insufficient → "Buy Credits" opens Stripe Checkout inline
9. Processing begins with progress indicators per feature
10. Results saved to the local output directory alongside Study Mode files

### 6.2 Features

**Image & Diagram Descriptions:**
Sends extracted images + surrounding markdown context to Claude Haiku. Returns a 2-3 sentence description inserted as a blockquote caption beneath each image in the markdown.

**Study Guide Generation:**
Per-module synthesis. All lectures from a module are combined and sent to Haiku with a system prompt instructing it to produce a cohesive study guide organized by concept (not by source lecture). Output includes key concepts, definitions, formulas, and cross-references.

**Flashcard Generation:**
Haiku generates Q&A pairs in JSON format. The backend parses the JSON and builds an Anki-compatible `.apkg` file using `genanki`. Output includes 15-25 cards per lecture covering definitions, applications, and comparisons.

**Practice Question Generation:**
Produces a markdown document with multiple choice, true/false, and short answer questions. Answers hidden in HTML `<details>` tags for self-testing.

**Concept Glossary:**
Extracts key terms and definitions across all modules. Produces a single glossary document per course, organized alphabetically with cross-references to which lecture introduced each concept.

### 6.3 AI Request Flow (Local App → Cloud → Anthropic)

```python
# Local app side
async def request_ai_processing(content, features, auth_token):
    """Send AI processing request to cloud backend."""
    async with httpx.AsyncClient() as client:
        response = await client.post(
            "https://api.canvasmd.app/v1/ai/process",
            headers={"Authorization": f"Bearer {auth_token}"},
            json={
                "content": content,          # Markdown text from conversion
                "features": features,         # ["study_guide", "flashcards", ...]
                "images": encoded_images,     # Base64 images for description
                "metadata": {
                    "course": "STAT-S350",
                    "module": "Week 05"
                }
            },
            timeout=120.0
        )
        return response.json()
```

```python
# Cloud backend side
@app.post("/v1/ai/process")
async def process_ai_request(request: AIRequest, user: User = Depends(get_current_user)):
    # 1. Estimate token cost
    estimated_credits = estimate_credits(request.content, request.features)

    # 2. Check credit balance
    if user.credit_balance < estimated_credits:
        raise HTTPException(402, detail={
            "error": "insufficient_credits",
            "required": estimated_credits,
            "balance": user.credit_balance
        })

    # 3. Process each feature via Anthropic API
    results = {}
    actual_credits_used = 0

    for feature in request.features:
        prompt = build_prompt(feature, request.content, request.metadata)
        response = anthropic_client.messages.create(
            model="claude-haiku-4-5-20251001",
            max_tokens=4096,
            system=SYSTEM_PROMPTS[feature],
            messages=[{"role": "user", "content": prompt}]
        )
        results[feature] = response.content[0].text

        # Track actual token usage
        tokens_used = response.usage.input_tokens + response.usage.output_tokens
        actual_credits_used += tokens_to_credits(tokens_used)

    # 4. Deduct credits (use actual, not estimate)
    deduct_credits(user.id, actual_credits_used)

    # 5. Log usage
    log_usage(user.id, request.features, actual_credits_used)

    return {"results": results, "credits_used": actual_credits_used,
            "credits_remaining": user.credit_balance - actual_credits_used}
```

### 6.4 System Prompts

```python
SYSTEM_PROMPTS = {
    "study_guide": (
        "You are an expert academic tutor. Generate a comprehensive study guide "
        "from the provided lecture materials. Organize by concept, not by source lecture. "
        "Include key concepts with clear definitions, important formulas with explanations, "
        "relationships between topics, and common misconceptions. Use markdown formatting "
        "with headers, bold terms, and bullet points where appropriate."
    ),
    "flashcards": (
        "Generate flashcard Q&A pairs from the provided lecture content. "
        "Return ONLY valid JSON with no additional text. Each card should test one specific concept. "
        "Include a mix of: definition questions, application questions, comparison questions, "
        "and 'why' questions that test deeper understanding. "
        'Format: [{"question": "...", "answer": "...", "tags": ["topic1", "topic2"]}]'
    ),
    "practice_questions": (
        "Generate a practice exam from the provided lecture content. Include: "
        "5-8 multiple choice questions (4 options each, indicate correct answer), "
        "3-5 true/false questions with brief explanations, "
        "2-3 short answer questions with model answers. "
        "Format each answer inside <details><summary>Answer</summary>...</details> tags."
    ),
    "concept_glossary": (
        "Extract all key terms and concepts from the provided lecture content. "
        "For each term, provide: a clear definition (1-2 sentences), "
        "the context in which it was introduced, and any related terms. "
        "Format as a markdown glossary sorted alphabetically."
    ),
    "image_description": (
        "This image is from a lecture slide. The surrounding content discusses: {context}\n\n"
        "Describe what this image shows in 2-3 sentences, focusing on the key information "
        "a student would need to understand the concept being illustrated. "
        "If it's a chart or graph, describe the axes, trends, and key takeaways."
    ),
}
```

---

## 7. Cloud Backend — Full Specification

The cloud backend is a thin service handling three responsibilities: user authentication, credit management, and AI request proxying.

### 7.1 Tech Stack

```
Cloud Backend
├── FastAPI (Python) or Hono (TypeScript on Cloudflare Workers)
├── Database: Turso (SQLite at the edge, free tier: 9GB)
│   or Supabase (Postgres, free tier: 500MB)
├── Stripe (payment processing)
├── Anthropic SDK (AI API calls)
├── JWT (stateless auth)
└── Hosting: Railway ($5/mo) or Fly.io (free tier for low traffic)
```

### 7.2 Database Schema

```sql
CREATE TABLE users (
    id TEXT PRIMARY KEY,              -- UUID
    email TEXT UNIQUE NOT NULL,
    password_hash TEXT,               -- bcrypt, NULL if OAuth
    google_id TEXT,                   -- NULL if email/password
    credit_balance INTEGER DEFAULT 0, -- Credits in smallest unit
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_active TIMESTAMP
);

CREATE TABLE credit_transactions (
    id TEXT PRIMARY KEY,
    user_id TEXT REFERENCES users(id),
    amount INTEGER NOT NULL,          -- Positive = purchase, negative = usage
    type TEXT NOT NULL,               -- 'purchase', 'usage', 'bonus', 'refund'
    stripe_payment_id TEXT,           -- NULL for usage/bonus
    description TEXT,                 -- e.g., "Study guide: STAT-S350 Week 05"
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE usage_logs (
    id TEXT PRIMARY KEY,
    user_id TEXT REFERENCES users(id),
    feature TEXT NOT NULL,            -- 'study_guide', 'flashcards', etc.
    input_tokens INTEGER,
    output_tokens INTEGER,
    credits_charged INTEGER,
    model TEXT,                       -- 'claude-haiku-4-5'
    course_name TEXT,
    module_name TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE stripe_customers (
    user_id TEXT PRIMARY KEY REFERENCES users(id),
    stripe_customer_id TEXT UNIQUE NOT NULL
);
```

### 7.3 API Endpoints

```python
# Authentication
POST /v1/auth/register        # Email + password registration
POST /v1/auth/login           # Returns JWT
POST /v1/auth/google          # Google OAuth
POST /v1/auth/refresh         # Refresh JWT

# Credits
GET  /v1/credits/balance      # Current balance
GET  /v1/credits/history      # Transaction history
POST /v1/credits/estimate     # Estimate credits for a processing job
POST /v1/credits/checkout     # Create Stripe Checkout session
POST /v1/webhooks/stripe      # Stripe webhook (payment confirmation)

# AI Processing
POST /v1/ai/process           # Submit AI processing request
GET  /v1/ai/status/{job_id}   # Check processing status (for large jobs)

# Account
GET  /v1/account/profile      # User profile info
DELETE /v1/account             # Delete account + data
```

### 7.4 Stripe Integration

**Credit packs:**

| Pack | Price | Credits | Per-Credit Cost | Your Margin After Stripe + API |
|---|---|---|---|---|
| Starter | $3.00 | 10 | $0.30 | ~65% |
| Standard | $5.00 | 20 | $0.25 | ~70% |
| Bulk | $10.00 | 50 | $0.20 | ~75% |

At Haiku pricing ($1/$5 per MTok), one credit costs you roughly $0.06-0.08 in API fees. Selling at $0.20-0.30 per credit gives 60-75% gross margin even after Stripe's $0.30 + 2.9% transaction fee.

**Stripe Checkout integration:**
```python
import stripe

@app.post("/v1/credits/checkout")
async def create_checkout(pack: CreditPack, user: User = Depends(get_current_user)):
    PACKS = {
        "starter":  {"price_cents": 300,  "credits": 10,  "stripe_price_id": "price_xxx"},
        "standard": {"price_cents": 500,  "credits": 20,  "stripe_price_id": "price_yyy"},
        "bulk":     {"price_cents": 1000, "credits": 50,  "stripe_price_id": "price_zzz"},
    }

    pack_info = PACKS[pack.name]
    session = stripe.checkout.Session.create(
        customer=get_or_create_stripe_customer(user),
        payment_method_types=["card"],
        line_items=[{"price": pack_info["stripe_price_id"], "quantity": 1}],
        mode="payment",
        success_url="http://localhost:{port}/credits/success?session_id={CHECKOUT_SESSION_ID}",
        cancel_url="http://localhost:{port}/credits/cancel",
        metadata={"user_id": user.id, "credits": pack_info["credits"]}
    )
    return {"checkout_url": session.url}

@app.post("/v1/webhooks/stripe")
async def stripe_webhook(request: Request):
    payload = await request.body()
    sig_header = request.headers.get("stripe-signature")
    event = stripe.Webhook.construct_event(payload, sig_header, STRIPE_WEBHOOK_SECRET)

    if event["type"] == "checkout.session.completed":
        session = event["data"]["object"]
        user_id = session["metadata"]["user_id"]
        credits = int(session["metadata"]["credits"])

        # Add credits to user balance
        add_credits(user_id, credits, "purchase", session["id"])

    return {"status": "ok"}
```

**How payment feels to the user:**
1. User clicks "Buy Credits" in the app
2. Browser opens Stripe Checkout (a Stripe-hosted page with card/Apple Pay/Google Pay)
3. User pays → redirected back to the app
4. Credits appear in their balance immediately (webhook processes in <2 seconds)
5. User continues with AI processing

The user never enters card details into your app. All payment handling is on Stripe's hosted page, which is PCI compliant by default. You never touch card numbers.

### 7.5 Credit Estimation

```python
def estimate_credits(content: str, features: list[str], images: int = 0) -> int:
    """Estimate credits required for a processing job."""
    # Base: roughly 4 chars per token
    input_tokens = len(content) // 4

    # Each feature adds output tokens
    feature_output_estimates = {
        "study_guide": 2000,
        "flashcards": 1500,
        "practice_questions": 1800,
        "concept_glossary": 1200,
        "image_description": 200 * images,  # Per image
    }

    total_output = sum(feature_output_estimates.get(f, 0) for f in features)

    # Haiku pricing: $1/MTok input, $5/MTok output
    api_cost_usd = (input_tokens / 1_000_000 * 1.0) + (total_output / 1_000_000 * 5.0)

    # Convert to credits with 30% buffer for estimation variance
    credits = max(1, round(api_cost_usd / COST_PER_CREDIT * 1.3))

    return credits

# Where COST_PER_CREDIT is what 1 credit costs YOU in API fees
# e.g., if you sell 20 credits for $5, 1 credit = $0.25 to the user
# but 1 credit costs you ~$0.07 in API, leaving ~$0.18 margin
```

---

## 8. Credit System & Pricing Engine

### 8.1 Credit Definition

One credit is an abstract unit that maps to approximately $0.06-0.08 of Anthropic API cost. The abstraction serves two purposes: it decouples your pricing from Anthropic's (if they change rates, you adjust the mapping without changing user-facing prices), and it makes the math simpler for users ("5 credits per course" is easier to understand than "$0.47 estimated").

### 8.2 Typical Cost Per Course

For a course with 25 lectures averaging 30 slides each:

| Feature | Est. Input Tokens | Est. Output Tokens | API Cost | Credits |
|---|---|---|---|---|
| Study Guides (5 modules) | 200K | 10K | $0.25 | 3 |
| Flashcards (25 lectures) | 200K | 37K | $0.39 | 4 |
| Practice Questions (5 modules) | 100K | 9K | $0.15 | 2 |
| Concept Glossary (1 per course) | 200K | 6K | $0.23 | 2 |
| Image Descriptions (50 images) | 50K | 10K | $0.10 | 1 |
| **Full suite** | **~750K** | **~72K** | **~$1.12** | **~8-12** |

So a full course AI processing costs the user 8-12 credits (~$2-3 on the Standard pack). A full semester of 5 courses: 40-60 credits (~$10-15). The Standard or Bulk pack covers it.

### 8.3 Referral/Bonus Credits

To drive word-of-mouth growth:
- New user signup: 3 free credits (enough to fully process 1 course with 1-2 features)
- Referral: 3 credits to referrer + 3 to new user
- Feedback bonus: 2 credits for completing a feedback survey

The 3 free credits cost you ~$0.21 in API fees per new user. That's your customer acquisition cost.

---

## 9. GUI Design & User Experience

### 9.1 Layout

Single-page app with left sidebar navigation and main content area.

**Sidebar:**
- Dashboard (home)
- Courses (select + download)
- My Notes (browse converted files)
- AI Mode (toggle + features)
- Credits (balance, purchase, history)
- Settings (Canvas config, preferences)

### 9.2 Key Screens

**Dashboard:**
- Quick-sync buttons for recent courses
- Credit balance badge
- "New files available" notifications
- Last sync timestamps

**Course Selection:**
- Card grid of active courses
- File count badges per course (PPTX/PDF breakdown)
- Multi-select
- Search/filter

**File Review (pre-download):**
- Tree view by module with checkboxes
- File type icons + sizes
- Quick filter buttons
- Total download size estimate
- "Download & Convert" primary button

**Progress:**
- Overall progress bar
- Per-file status: Downloading → Converting → Complete/Error
- WebSocket-driven real-time updates
- "Open Folder" button on complete

**AI Mode:**
- Feature selector (checkboxes for each feature)
- Course/module selector (which content to process)
- Real-time credit estimate display (updates as selections change)
- Credit balance shown prominently
- "Generate" button (green if sufficient credits)
- "Buy Credits" button (if insufficient, opens Stripe inline)
- Processing progress per feature

**Credit Store:**
- Current balance displayed large
- Three credit packs as cards (Starter/Standard/Bulk)
- "Best value" badge on Bulk
- Transaction history table
- Referral code section

### 9.3 First-Run Experience (macOS)

1. Download `.dmg` from website
2. Drag `Canvas-MD.app` to Applications
3. Double-click → browser opens to Setup Wizard
4. Step 1: Canvas URL + API token (guided with screenshots + direct link)
5. Step 2: Validate connection, show user's name + course count
6. Step 3: Choose output directory (default: `~/Canvas Notes`)
7. Step 4: Optional — "Create a Canvas-MD account for AI features" (email/Google, can skip)
8. "You're all set!" → redirects to Course Selection

### 9.4 UX Principles

- **No terminal ever.** Everything through the browser GUI or native OS dialogs.
- **Progressive disclosure.** Study Mode is default. AI Mode is one sidebar click away but not forced.
- **Transparent pricing.** Always show estimated credits before any AI action. Never surprise the user.
- **Fail gracefully.** One failed file doesn't stop the batch. Errors shown inline with retry option.
- **Fast feedback.** WebSocket progress for all long operations. No unexplained spinners.

---

## 10. macOS Distribution

### 10.1 Build Pipeline

**Bundle:**
```bash
pyinstaller --name "Canvas-MD" --windowed --icon assets/icon.icns \
    --add-data "frontend/dist:frontend" \
    --osx-bundle-identifier com.canvasmd.app \
    canvas_md/main.py
```

**Sign:**
```bash
codesign --deep --force --verify --verbose \
    --sign "Developer ID Application: Your Name (TEAM_ID)" \
    --options runtime dist/Canvas-MD.app
```

**Notarize:**
```bash
ditto -c -k --keepParent dist/Canvas-MD.app Canvas-MD.zip
xcrun notarytool submit Canvas-MD.zip \
    --apple-id "your@email.com" --team-id "TEAM_ID" \
    --password "app-specific-password" --wait
xcrun stapler staple dist/Canvas-MD.app
```

**Create DMG:**
```bash
create-dmg --volname "Canvas-MD" --volicon "assets/icon.icns" \
    --window-pos 200 120 --window-size 600 400 --icon-size 100 \
    --icon "Canvas-MD.app" 150 190 --hide-extension "Canvas-MD.app" \
    --app-drop-link 450 190 --background "assets/dmg-background.png" \
    "Canvas-MD-Installer.dmg" "dist/Canvas-MD.app"
```

Result: Gatekeeper-approved, no warnings, standard macOS install experience.

### 10.2 Auto-Launch Behavior

1. App starts FastAPI on available port
2. Opens default browser to `localhost:{port}`
3. Menu bar icon appears (via `pystray`) with "Open Canvas-MD" and "Quit"

---

## 11. Windows Distribution

### 11.1 Build Pipeline

**Bundle:**
```bash
pyinstaller --name "Canvas-MD" --windowed --icon assets/icon.ico ^
    --add-data "frontend/dist;frontend" canvas_md/main.py
```

**Inno Setup installer** creates Start Menu + Desktop shortcuts, installs to Program Files, registers uninstaller. See `packaging/windows/canvas-md.iss`.

**Code signing via SignPath.io** (free for OSS, EV certificate) eliminates SmartScreen warnings.

---

## 12. Security Considerations

**Canvas API token:** Stored in system keychain (`keyring` library), never in plaintext config files. macOS Keychain Access, Windows Credential Manager.

**Cloud backend auth tokens:** JWTs with 7-day expiry, stored in keychain. Refreshed automatically.

**Anthropic API key (yours):** Environment variable on the cloud backend. Never bundled in the app binary. Never sent to the client.

**Payment data:** Never touches your servers. Stripe Checkout handles all card processing on their PCI-compliant hosted page.

**User content:** AI Mode sends markdown text to your cloud backend, which relays to Anthropic. Make this clear in your privacy policy. Study Mode never sends content anywhere.

**Rate limiting:** Cloud backend rate-limits AI requests per user (e.g., 10 requests/minute) to prevent abuse.

---

## 13. Full Project Structure

```
canvas-md/
├── .github/workflows/
│   ├── build-macos.yml
│   ├── build-windows.yml
│   └── test.yml
├── assets/
│   ├── icon.icns, icon.ico, icon.png
│   ├── dmg-background.png
│   └── setup-screenshots/
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── components/
│   │   │   ├── Sidebar.jsx
│   │   │   ├── CourseGrid.jsx
│   │   │   ├── FileTree.jsx
│   │   │   ├── ProgressTracker.jsx
│   │   │   ├── SettingsPanel.jsx
│   │   │   ├── AIModePanel.jsx
│   │   │   ├── CreditStore.jsx
│   │   │   ├── CostEstimator.jsx
│   │   │   └── SetupWizard.jsx
│   │   ├── hooks/
│   │   │   ├── useWebSocket.js
│   │   │   └── useApi.js
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Courses.jsx
│   │   │   ├── Downloads.jsx
│   │   │   ├── AiMode.jsx
│   │   │   ├── Credits.jsx
│   │   │   └── Settings.jsx
│   │   └── styles/globals.css
│   ├── package.json
│   ├── vite.config.js
│   └── tailwind.config.js
├── canvas_md/                     # Local backend
│   ├── __init__.py
│   ├── main.py                    # Entry point: start server + open browser
│   ├── server.py                  # FastAPI routes + WebSocket
│   ├── config.py
│   ├── auth.py                    # Canvas token + cloud JWT management
│   ├── canvas_client.py
│   ├── downloader.py
│   ├── converter.py               # Orchestration
│   ├── converters/
│   │   ├── pptx_converter.py
│   │   ├── pdf_converter.py
│   │   └── libreoffice.py
│   ├── image_handler.py
│   ├── ai_client.py               # Cloud backend communication
│   ├── manifest.py
│   └── utils.py
├── cloud/                         # Cloud backend (separate deployment)
│   ├── app.py                     # FastAPI app
│   ├── auth.py                    # JWT + user management
│   ├── credits.py                 # Credit balance + transactions
│   ├── ai_proxy.py                # Anthropic API relay
│   ├── stripe_handler.py          # Checkout + webhooks
│   ├── database.py                # DB connection + queries
│   ├── models.py                  # Pydantic models
│   ├── requirements.txt
│   └── Dockerfile
├── tests/
├── packaging/
│   ├── macos/
│   │   ├── entitlements.plist
│   │   ├── build.sh
│   │   └── Info.plist
│   └── windows/
│       ├── canvas-md.iss
│       └── build.bat
├── pyproject.toml
├── README.md
├── LICENSE
├── PRIVACY.md
└── CHANGELOG.md
```

---

## 14. Development Roadmap

### Sprint 1: Foundation (Weeks 1-2)
- [ ] Project scaffolding, pyproject.toml, git init
- [ ] Config module (TOML, first-run detection)
- [ ] Auth module (Canvas token, keychain storage)
- [ ] Canvas client (course listing, module/file enumeration)
- [ ] FastAPI server with initial routes
- [ ] React frontend scaffold (Vite + Tailwind)
- [ ] Setup Wizard component
- [ ] Course Grid component

### Sprint 2: Download Pipeline (Weeks 3-4)
- [ ] Async downloader with progress
- [ ] WebSocket progress endpoint
- [ ] File type filtering
- [ ] File Tree UI component
- [ ] Progress Tracker UI component
- [ ] Manifest for incremental sync
- [ ] Rate limit handling

### Sprint 3: Conversion Pipeline (Weeks 5-6)
- [ ] pptx2md integration
- [ ] markitdown integration
- [ ] LibreOffice .ppt fallback
- [ ] Image extraction (PPTX + PDF)
- [ ] Speaker notes extraction
- [ ] YAML frontmatter injection
- [ ] Conversion progress in UI

### Sprint 4: Cloud Backend + Credits (Weeks 7-9)
- [ ] Cloud backend scaffold (FastAPI on Railway)
- [ ] Database setup (Turso or Supabase)
- [ ] User registration/login (email + Google OAuth)
- [ ] JWT auth system
- [ ] Stripe integration (credit packs, Checkout, webhooks)
- [ ] Credit balance + transaction tracking
- [ ] Credit Store UI component
- [ ] Cost Estimator UI component

### Sprint 5: AI Mode (Weeks 10-12)
- [ ] AI proxy endpoint on cloud backend
- [ ] Anthropic SDK integration (Haiku)
- [ ] System prompts for each feature
- [ ] Study guide generation
- [ ] Flashcard generation + Anki export (genanki)
- [ ] Practice question generation
- [ ] Concept glossary generation
- [ ] Image description (vision)
- [ ] AI Mode UI panel
- [ ] Credit estimation + deduction flow

### Sprint 6: Packaging & Launch (Weeks 13-14)
- [ ] macOS PyInstaller bundle
- [ ] Code signing + notarization
- [ ] DMG creation
- [ ] Windows PyInstaller bundle
- [ ] Inno Setup installer
- [ ] SignPath code signing
- [ ] GitHub Actions CI/CD
- [ ] README + installation guide
- [ ] Privacy policy
- [ ] Beta testing with 5-10 non-technical friends
- [ ] Landing page (canvasmd.app)

---

## 15. Gotchas & Edge Cases

**Canvas rate limiting:** 700 req/10 min. Track headers, throttle when low. Downloads use S3 URLs (no limit).

**Pre-signed URLs expire:** ~1 hour. Enumerate and download in same session.

**Old .ppt files:** Detect, convert via LibreOffice, continue. If LibreOffice missing, skip with warning.

**Locked files:** 403 on download. Mark as "Unavailable", continue batch.

**Large courses:** 100+ files. Parallelize module item fetching. Show "Scanning..." spinner.

**Duplicate files:** Deduplicate by Canvas file ID. Symlink or copy for multi-module references.

**Token estimation accuracy:** Build in 30% buffer. Charge actual usage, not estimate. If actual < estimate, user keeps the difference in credits. If actual > estimate (rare with buffer), absorb the small loss.

**Stripe minimum charge:** $0.50 minimum. Starter pack at $3.00 is well above this.

**Offline resilience:** Study Mode works fully offline after download. AI Mode requires internet. Clear UI indication when cloud backend is unreachable.

**Port conflicts:** Find available port dynamically. Pass to browser URL.

---

## 16. Resource Index

### Canvas API
- REST API docs: https://canvas.instructure.com/doc/api/
- canvasapi Python: https://github.com/ucfopen/canvasapi
- canvasapi docs: https://canvasapi.readthedocs.io/

### Document Conversion
- MarkItDown: https://github.com/microsoft/markitdown
- pptx2md: https://github.com/ssine/pptx2md
- python-pptx: https://python-pptx.readthedocs.io/
- PyMuPDF: https://pymupdf.readthedocs.io/

### Cloud & Payments
- Stripe Checkout: https://stripe.com/docs/checkout
- Stripe Webhooks: https://stripe.com/docs/webhooks
- Railway: https://railway.app/
- Turso: https://turso.tech/
- Supabase: https://supabase.com/

### AI API
- Anthropic SDK: https://github.com/anthropics/anthropic-sdk-python
- Anthropic Pricing: https://platform.claude.com/docs/en/about-claude/pricing
- genanki: https://github.com/kerrickstaley/genanki

### Packaging
- PyInstaller: https://pyinstaller.org/
- create-dmg: https://github.com/create-dmg/create-dmg
- Inno Setup: https://jrsoftware.org/isinfo.php
- SignPath.io: https://signpath.io/
- Apple notarytool docs: https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution

### Frontend
- Vite: https://vitejs.dev/
- React: https://react.dev/
- Tailwind: https://tailwindcss.com/
- Stripe.js: https://stripe.com/docs/js
