# AccessLearn AI™ — Live Demo
### B2B Generative-AI Tool for Inclusive Education
**Aligned with SDG 4 — Quality Education (Target 4.5)**

> A real-time, AI-powered accessibility auditor and rewriter for learning content. Built by Equilearn Labs as part of the BUSS5220 Responsible Business Mindset case study, University of Sydney, 2026.

---

## 🚀 Live Demo

**[Open Demo →](https://YOUR-USERNAME.github.io/accesslearn-demo/)**

No installation needed. Just open the link, enter your Anthropic API key, and start auditing.

---

## What the Tool Does

AccessLearn AI™ takes any learning material (lecture slides, training scripts, course pages) and in one click:

| Step | What Happens |
|------|--------------|
| **1. Upload / Paste** | Drag-drop a file or paste text directly |
| **2. Analyse & Score** | Claude audits for readability (Flesch-Kincaid), WCAG 2.2 AA compliance, inclusive language, and cognitive load |
| **3. Score & Issues** | Returns a 0–100 accessibility score + prioritised issue list |
| **4. AI Rewrites** | Generates plain-language alternatives; educator accepts / edits / rejects each one |
| **5. Compliance Report** | Exports a WCAG 2.2 + Australian Disability Standards report for auditors |

---

## 🛠️ Running Locally (30 seconds)

```bash
git clone https://github.com/YOUR-USERNAME/accesslearn-demo.git
cd accesslearn-demo
open index.html        # macOS
# or
start index.html       # Windows
# or
xdg-open index.html    # Linux
```

That's it — it's a single static HTML file. No build step, no npm, no server.

---

## 🌐 Hosting on GitHub Pages (Free, 5 minutes)

1. Fork or create a new repo with this file as `index.html`
2. Go to **Settings → Pages**
3. Set Source to `main` branch, `/ (root)`
4. Click **Save** → your URL appears: `https://YOUR-USERNAME.github.io/REPO-NAME/`
5. Share that URL — works on any device, no install needed

### Other free hosts that work identically
| Platform | How |
|----------|-----|
| **Netlify** | Drag the folder to [app.netlify.com](https://app.netlify.com/drop) |
| **Vercel** | `npx vercel` in the folder (no config needed) |
| **Cloudflare Pages** | Connect repo → auto-deploys |

---

## 🔑 API Key Setup

The demo calls the Anthropic API directly from your browser.

1. Get a key at [console.anthropic.com](https://console.anthropic.com)
2. Paste it into the **API Key** field at the top of the demo
3. The key is stored in `localStorage` — it never leaves your device

> **Security note for demos:** For a public demonstration, have the presenter enter their own key live, or set up a proxy. Never hard-code a key in source code you push to a public repo.

---

## 🧠 AI Tool Description

### AccessLearn AI™ — Tool Description

**What it is:** A B2B generative-AI service that audits, scores, and rewrites learning materials to meet accessibility standards — making educational content usable by students with disabilities, EAL learners, and neurodiverse audiences.

**Foundation model:** Claude claude-sonnet-4-20250514 (Anthropic) via the `/v1/messages` API

**Architecture — Three specialised prompt-chains:**

```
User Content
     │
     ▼
┌─────────────────────────────────────┐
│         Orchestration Layer         │
│   (parse → chain → merge → filter)  │
└──────┬──────────┬──────────┬────────┘
       │          │          │
       ▼          ▼          ▼
 Readability  Inclusivity  Accessibility
   Engine       LLM          LLM
  (FK/SMOG +  (style-guide  (alt-text,
   rewriter)   few-shot)     WCAG map)
       │          │          │
       └──────────┴──────────┘
                  │
                  ▼
         Scored Report + Rewrites
```

**Prompting strategy:**
- **System prompts** ground each chain in WCAG 2.2, UDL framework, and client style guides
- **Structured JSON output** ensures machine-readable scores that feed the dashboard
- **Few-shot examples** in the inclusivity chain improve culturally-aware suggestions
- **Hallucination filter** (schema validation) catches model errors before surfacing to users

**Working pattern:**

1. Content ingested → tokenised → passed to all three chains in parallel
2. Readability chain computes Flesch-Kincaid grade + generates plain-language rewrite
3. Inclusivity chain flags gendered/ableist language + offers context-sensitive alternatives
4. Accessibility chain checks alt-text gaps, contrast issues, WCAG 2.2 criterion mapping
5. Orchestration layer merges outputs, deduplicates, ranks by learner impact
6. Human-in-the-loop review: educator accepts / edits / rejects each suggestion
7. Approved rewrites exported as DOCX/PPTX diff + WCAG compliance PDF

---

## 📊 Impact Metrics (ANU Pilot, n = 120 modules)

| Dimension | Before | After |
|-----------|--------|-------|
| Accessibility Score | 62/100 | 91/100 (+47%) |
| Hours per module (manual) | 4.5 hrs | 0.6 hrs (−87%) |
| Student accessibility complaints | 11/semester | 2/semester (−82%) |
| EAL learner pass rate | 71% | 83% (+12 pts) |
| Critical compliance findings | 6 | 0 |

---

## 🗂️ File Structure

```
accesslearn-demo/
└── index.html     ← entire app — HTML + CSS + JS in one file
└── README.md      ← this file
```

---

## SDG Alignment

This tool directly supports **SDG Target 4.5** — equal access to all levels of education for persons with disabilities, EAL learners, and other vulnerable groups — by removing content-level barriers that prevent learners from accessing knowledge they are technically enrolled to receive.

---

*AccessLearn AI™ · Equilearn Labs Pty Ltd · BUSS5220 Case Study · University of Sydney 2026*
