# Portfolio Build Instructions — Keerthi Charan Reddy
> Hand this file directly to your vibe coding AI. All content is taken strictly from the resume — no hallucination.

---

## 🎯 Goal
Build a personal portfolio website for **Keerthi Charan Reddy** — an AI Engineer with real production projects. The portfolio must feel **trustworthy, technically sharp, and professional** — not flashy or over-designed. Recruiters should be able to scan it in 30 seconds and immediately trust this person.

---

## 🎨 Design Direction

- **Theme:** Dark background (deep navy or near-black `#0a0f1e`) with clean white text and a single sharp accent color — use **electric cyan `#00d4ff`** for highlights, links, and tags
- **Aesthetic:** Refined dark tech — like a senior engineer's portfolio. Think clean, structured, confident. Not childish, not over-animated
- **Font:** Use **Sora** (display/headings) + **Inter** (body) from Google Fonts — clean and modern without being generic
- **Layout:** Single-page scrollable. Fixed navbar at top. Sections flow naturally downward
- **Animations:** Subtle only — fade-in on scroll for sections, smooth hover effects on cards and buttons. NO heavy animations or particle effects
- **Mobile:** Fully responsive — stacks cleanly on mobile
- **Photo:** Place profile photo in Hero section — circular crop, with a subtle cyan border glow
- **NO:** gradients everywhere, purple tones, glowing blobs, excessive motion, emoji overuse

---

## 📁 File Structure

```
portfolio/
├── index.html
├── style.css
├── script.js
└── assets/
    └── keerthi.jpg   ← (rename and place the WhatsApp photo here)
```

---

## 🧱 Sections — Build in This Order

---

### 1. NAVBAR
- Fixed at top, slight blur background on scroll
- Logo left: **`<CR/>`** in cyan monospace font
- Nav links right: About · Skills · Experience · Projects · Contact
- Smooth scroll to each section on click
- Hamburger menu on mobile

---

### 2. HERO SECTION

**Left side (text):**
```
Hi, I'm
Keerthi Charan Reddy
AI Engineer · LLM, RAG & MCP Systems
```
- Subtext: `"Building AI systems that work in the real world — not just demos."`
- Two buttons:
  - **View Projects** → scrolls to Projects section (filled cyan button)
  - **Download Resume** → links to resume PDF (outlined button)
- Contact icons row: Gmail · LinkedIn · GitHub (use SVG icons, link them)
  - Email: charanreddy.9246@gmail.com
  - LinkedIn: (link text — user will fill actual URL)
  - GitHub: (link text — user will fill actual URL)

**Right side:**
- Circular profile photo (`assets/keerthi.jpg`)
- Subtle cyan ring/glow border around photo

---

### 3. ABOUT SECTION

**Heading:** `About Me`

**Content (use exactly this — taken from resume):**
```
I'm a final-year B.Tech student in Computer Science (AI & ML) at Siddharth 
Institute of Engineering & Technology, Puttur — graduating in 2026 with a 
CGPA of 9.29/10.

I specialise in LLM integration, RAG pipelines, and MCP systems. Currently 
interning at Alamaticz Solutions, Chennai, where I've built and deployed 
production AI automation systems used by real business teams — reducing 
manual data-entry time by 95%.

I don't just prototype — I ship.
```

**3 highlight stat cards below the text:**
| Stat | Label |
|---|---|
| 95% | Manual Effort Reduced |
| 4+ | Production Projects Shipped |
| 9.29 | CGPA / 10.0 |

---

### 4. SKILLS SECTION

**Heading:** `Technical Skills`

Display as **tag/badge groups** under category labels. Use cyan-outlined pill badges.

**Languages**
`Python` `JavaScript` `SQL` `HTML` `CSS`

**AI & LLM**
`LLM API Integration` `OpenAI GPT-4o` `Groq LLaMA 3.3-70B` `Anthropic Claude` `RAG` `Prompt Engineering` `Groq Whisper` `Structured Output Parsing`

**AI Protocols**
`Model Context Protocol (MCP)` `MCP SDK` `Tool/Function Calling` `LangChain-compatible Design`

**Backend**
`FastAPI` `Flask` `Node.js` `REST API Design` `OAuth 2.0` `Zod Validation` `Axios` `Uvicorn`

**Frontend & Deployment**
`React` `Vite` `Vanilla JS` `CSS3 Glassmorphism` `Responsive Design` `Netlify` `Render`

**Database & Cloud**
`Supabase (PostgreSQL + Storage)` `Zoho CRM API v7` `CRM Automation`

**Dev Tools**
`VS Code` `Cursor` `Lovable AI` `Git` `GitHub` `Postman` `Google Colab`

---

### 5. EXPERIENCE SECTION

**Heading:** `Experience`

**One experience card:**

```
AI Engineer Intern
Alamaticz Solutions — Chennai, Tamil Nadu
Feb 2026 – Present
```

Bullet points (use exactly these from resume):
- Built Project Nexus — an AI pipeline using Groq Whisper (audio) and GPT-4o (document vision) to automate Zoho CRM data entry, cutting processing time from 30+ min to under 30 sec per record (95% reduction)
- Built a Zoho CRM MCP Server with 18 AI-callable tools, letting LLM agents (Claude, LangChain, AutoGen) handle full CRUD, search, and lead-conversion via natural language
- Implemented LLM API integrations with OpenAI (GPT-4o, GPT-3.5), Groq (LLaMA 3.3-70B, Whisper), and Anthropic Claude — including fallback routing, prompt engineering, and structured output parsing
- Built and deployed the Loan Report Dashboard (React + FastAPI + Supabase) on Render and Netlify, automating Excel-to-dashboard transformation for a live finance team
- Built a human-in-the-loop review workspace for AI-extracted CRM data, ensuring 100% accuracy before syncing to Zoho

---

### 6. PROJECTS SECTION

**Heading:** `Projects`

Display as **cards in a 2-column grid** (1 column on mobile). Each card has: Project name, short description, tech stack tags, and a Live button (if live link exists).

---

**Card 1: Project Nexus — AI CRM Automation Pipeline**
- Badge: `🟢 Live & In Production`
- Description: A dual-track AI pipeline — Lead Nexus converts field audio recordings into Zoho CRM leads via Groq Whisper, and Meeting Nexus converts PDF/image documents into Zoho Calendar events via GPT-4o. Includes multilingual dialect support. Reduced CRM data-entry time by 95%.
- Tech tags: `FastAPI` `Groq Whisper` `GPT-4o` `Zoho CRM API` `React` `Netlify` `Render`
- Live link: *(user will paste their new production URL here — leave a placeholder `YOUR_LIVE_URL`)*

---

**Card 2: Zoho CRM MCP Server**
- Description: An AI-to-CRM bridge using the Model Context Protocol, exposing 18 tools for CRUD, search, lead conversion, and metadata — compatible with Claude, LangChain, and AutoGen agents. Includes OAuth 2.0 with automatic token refresh and Zod input validation on all tools.
- Tech tags: `MCP SDK` `Node.js` `OAuth 2.0` `Zod` `Zoho CRM API v7`
- No live link (internal tool)

---

**Card 3: Loan Report Dashboard**
- Badge: `🟢 Live`
- Description: A full-stack dashboard that ingests .xlsx loan reports, auto-detects misaligned headers using fuzzy matching, and renders interactive state-month comparison charts. Uses Supabase for persistent report history. Actively used by a live loan management team.
- Tech tags: `React` `FastAPI` `Supabase` `PostgreSQL` `Netlify` `Render`
- Live link: `https://capitable-solutions-loan-report.netlify.app`

---

**Card 4: SmartSearch AI — Real-Time LLM Search Assistant**
- Description: An AI chat interface that performs live web search on every query, synthesises the top 5 DuckDuckGo results through LLaMA 3.3-70B (Groq), and returns cited summaries in real time. Built with a dual-provider LLM fallback system (Groq → OpenAI) for near-100% uptime.
- Tech tags: `Groq LLaMA 3.3-70B` `OpenAI` `DuckDuckGo API` `FastAPI` `Vanilla JS`
- No live link

---

### 7. EDUCATION SECTION

**Heading:** `Education`

```
B.Tech — Computer Science (AI & ML)
Siddharth Institute of Engineering & Technology
Puttur, Andhra Pradesh
2022 – 2026
CGPA: 9.29 / 10.0
Specialisation: Artificial Intelligence & Machine Learning
```

Relevant Coursework tags:
`Artificial Intelligence` `Data Structures & Algorithms` `Database Management Systems` `Computer Networks` `Operating Systems` `Web Technologies`

---

### 8. ACHIEVEMENTS SECTION

**Heading:** `Achievements`

Display as a clean list with a cyan left-border accent per item:

- Prize winner in Group Discussion event at Siddharth Institute of Engineering & Technology — recognised for communication, leadership, and structured argumentation
- Delivered 4 production-level AI projects as a pre-final year undergraduate — including 2 live deployed applications used by real business teams
- Reduced enterprise CRM data-entry time by 95% (30 min → 30 sec) at Alamaticz Solutions, Chennai
- Adopted industry-standard AI protocols (MCP, RAG, OAuth 2.0) in internship projects, aligning with practices at leading AI companies

---

### 9. CONTACT SECTION

**Heading:** `Get In Touch`

Subtext: `"Open to full-time AI Engineer roles, internships, and freelance projects."`

Display 3 contact cards side by side:
- 📧 **Email** — charanreddy.9246@gmail.com (clickable mailto link)
- 💼 **LinkedIn** — linkedin.com/in/[user fills this]
- 🐙 **GitHub** — github.com/[user fills this]

---

### 10. FOOTER

```
Keerthi Charan Reddy · Built with passion · 2026
```
Small centered text. No extra clutter.

---

## ⚙️ Technical Instructions

- **Pure HTML + CSS + JS** — no frameworks needed (keeps it simple for deployment)
- Use **Google Fonts** CDN: `Sora` + `Inter`
- Use **Font Awesome** CDN for icons (email, LinkedIn, GitHub, etc.)
- Smooth scroll: `scroll-behavior: smooth` on html
- Fade-in on scroll: use `IntersectionObserver` in script.js — add class `visible` when section enters viewport
- Active nav highlight: highlight current section's nav link on scroll
- **Deploy on Netlify** — just drag and drop the folder

---

## 🚫 Strict Rules

- Do NOT invent any detail not listed above
- Do NOT add fake testimonials, fake company logos, or fake metrics
- Do NOT use purple gradients or glowing blob backgrounds
- Do NOT make it look like a template — it should feel personal
- All live links must open in a new tab (`target="_blank"`)
- Photo must be circular, not square

---

## ✅ Final Checklist Before Deploying

- [ ] Profile photo loads correctly
- [ ] All nav links scroll to correct sections
- [ ] Live project links work
- [ ] Resume download button works (link the actual PDF)
- [ ] Mobile layout looks clean
- [ ] No spelling errors
- [ ] Replace all placeholder URLs (LinkedIn, GitHub, Project Nexus live link)

---

*Instructions prepared based strictly on resume content. No hallucination. All details verified.*
