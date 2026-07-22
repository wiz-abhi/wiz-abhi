<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=200&section=header&text=Abhishek%20Gupta&fontSize=68&fontColor=ffffff&fontAlignY=32&desc=Software%20Engineer%20%C2%B7%20AI%20Systems%20%C2%B7%20Full-Stack&descSize=18&descAlignY=54&animation=fadeIn" width="100%" />

<a href="https://devv-abhishek.vercel.app/">
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3200&pause=900&color=3FB1A8&center=true&vCenter=true&width=720&lines=I+build+AI+systems+that+survive+contact+with+reality.;Graph+fraud+detection+%E2%80%A2+CI%2FCD+for+agent+memory+%E2%80%A2+RAG+at+scale;Ship+it%2C+measure+it%2C+then+claim+it." alt="Typing SVG" />
</a>

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://devv-abhishek.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abhishek-gupta-4b03b9276/)
[![X](https://img.shields.io/badge/Twitter-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/abbhiiisshhekk)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/Abhishek8318/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:abhishekg8318@gmail.com)

<img src="https://komarev.com/ghpvc/?username=wiz-abhi&style=flat-square&color=3fb1a8&label=profile+views" alt="profile views" />

</div>

---

## 👋 About

```ts
const abhishek = {
  role:      "Software Engineer — AI systems & full-stack",
  studying:  "B.Tech, Computer Science (AI specialization)",
  focus:     ["Agentic AI", "RAG & vector search", "Graph databases", "Observability"],
  building:  "hackathon-grade prototypes that actually run — live demos, real metrics",
  principle: "if I can't measure it, I don't claim it",
};
```

I like working close to the product — experimenting, shipping, and proving it works. Most of what's
below started as a hackathon build and ended up with a live URL, a validation script, or both.

---

## 🚀 Featured Work

<table>
<tr>
<td width="50%" valign="top">

### 🧠 [SOBER](https://github.com/wiz-abhi/SOBER) — CI/CD for Agent Brains
`Python` · `Cognee` · `Gemini` · `LanceDB`

**Git, pipelines, canary deploys and Dependabot — for memory.**
Treats a knowledge graph as a versioned, testable, revertable artifact.

- 🔒 **Forbidden-knowledge tests** — a retracted secret stays retracted, proven every build
- 🪓 **`brain bisect`** — git-bisect for memory, finds the poisoning batch in `O(log n)`
- 🌙 **CI-gated `improve()`** — the brain opens its own PR, only behind a green gate
- 📉 Leak rate on adversarial probes: **12/12 → 0/12**

[**▶ Live demo**](https://wiz-abhi-sober.hf.space) · [Research note](https://github.com/wiz-abhi/SOBER/blob/main/research/memory_ci_vs_rag.md)

</td>
<td width="50%" valign="top">

### 🛡️ [Kavach](https://github.com/wiz-abhi/Kavach) — Fraud Ring Detection
`Neo4j AuraDB` · `Next.js 16` · `Express` · `WebSocket`

**Banks flag fraud one account at a time. Real fraud works in rings.**
Multi-hop Cypher traversal + union-find, scored by transaction edge density.

- 🎯 **100% recall, 0 false positives** on seeded ground truth (`npm run validate`)
- ⚖️ **"Why Graph?"** panel — same query in Cypher *and* SQL, live, side by side
- 🤖 Analyst Copilot: plain English → real Cypher → answer
- ⚡ Inject a ring on stage, detect it in real time

[**▶ Live demo**](https://kavach-woad-beta.vercel.app) · [🎥 Video](https://youtu.be/EZZLWpmqrS0)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🇮🇳 [TruRank](https://github.com/wiz-abhi/TruRank) — Candidate Ranking at 100K
`Python 3.11` · `sentence-transformers` · `BM25` · `Cross-encoder`

**Ranks 100,000 candidates the way a great recruiter would — by *fit*, not keywords.**
Aspect-based retrieval → RRF fusion → cross-encoder rerank.

- 📊 Silver-label **NDCG@10 = 0.952**, **~27s** for the full pool (budget: 300s)
- 🍯 Catches **80+ honeypots**, keeps them out of the top 100
- 🧪 **67 tests**, deterministic, CPU-only, network hard-locked off
- 🐳 Sealed Docker reproduction, one command

[**▶ Streamlit demo**](https://trurank-indiaruns.streamlit.app/)

</td>
<td width="50%" valign="top">

### 🌙 [Quiet Hours](https://github.com/wiz-abhi/Quiet-Hours) — On-Call Agent for Humans
`Slack Bolt` · `RTS API` · `MCP` · `Node 22`

**An on-call agent that protects the human, not just the service.**
Notices when someone's been firefighting alone since 2 a.m. — and steps in.

- 🔍 Transparent **4-signal heuristic**, never a black-box "burnout score"
- 📝 AI-drafted handoff note, then pages a *rested* backup via a PagerDuty MCP server
- 🤝 Consent-first: keep-going and snooze are always one click away
- 💯 **The honesty principle** — every number shown is observed, never inferred

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎙️ [RealPrep AI](https://github.com/wiz-abhi/RealPrep-AI) — Interview Prep with Emotion
`React` · `Express` · `Prisma` · `pgvector` · `Hume AI`

AI interviewer with **real-time facial emotion detection** — voice, text, and a
Monaco code editor, plus resume-grounded questions.

- 🧠 Live confidence / stress / nervousness tracking through the session
- 📈 Reports with a prioritized, personalized improvement plan
- 🎭 Technical, Behavioral and System Design personas

</td>
<td width="50%" valign="top">

### 📚 [BookBuddy](https://github.com/wiz-abhi/BookWise-AI) — RAG Book Companion
`Next.js 16` · `Neon + pgvector` · `Gemini` · `Bull`

Upload a book, then have a **citation-backed** conversation with it.

- 📄 PDF / EPUB / TXT ingestion with **OCR fallback** for scanned pages
- 🔎 Semantic search over pgvector, answers carry accurate citations
- 🎭 Persona modes: Scholar, Friend, Quizzer

</td>
</tr>
</table>

<details>
<summary><b>🗂️ More things I've built</b> — click to expand</summary>

<br/>

| Project | What it is | Stack |
|---|---|---|
| 🧭 [**Navigator**](https://github.com/wiz-abhi/Navigator-Agent) | Developer intelligence dashboard — GitHub, Gmail, Calendar, Todoist and weather in one place, queried by **one NL question across 7 sources**. Every answer shows its compiled SQL, so it can't hallucinate. | Coral · FastAPI · React · Gemini |
| 🪸 [**Rakshak**](https://github.com/wiz-abhi/Rakshak) | Personal dependency health agent — scans your repos' manifests, matches CVE/GHSA advisories to your **exact pins**, scores risk on a heatmap, and pings you on Telegram. | Coral · FastAPI · SQLite · Gemini |
| ⚡ [**Zipper**](https://github.com/wiz-abhi/Zipper) | Drop your chaos, download your structure. A **zero-upload** file organizer: 3-layer classifier (rules → TF-IDF/k-means → in-browser MiniLM) that never reads file *content*. Nothing leaves your device. | Next.js · Zustand · transformers.js |
| ♟️ [**Project-P**](https://github.com/wiz-abhi/Project-P) | A UCI chess engine from scratch — magic bitboards, PVS + TT + LMR, tapered eval heading to NNUE, perft-validated. Aiming at a Lichess rating climb. | C++20 · bitboards · NNUE |
| 📡 [**SigNoz Warm-Up**](https://github.com/wiz-abhi/Signoz) | *"My AI agent took 21 seconds to answer 2 + 2 — SigNoz found out why in two clicks."* OpenTelemetry GenAI semantic conventions, a deliberately buggy agent, and an AI agent debugging an AI agent over MCP. | Python · OTel · SigNoz · MCP |
| ✈️ [**Travellopedia**](https://github.com/git-sakshii/Travellopedia) | AI travel planner with smart itinerary generation. [Live](https://travellopedia-blue.vercel.app) | Next.js · MongoDB · Clerk |

</details>

---

## 🛠️ Tech I Reach For

<div align="center">

**Languages**

<img src="https://skillicons.dev/icons?i=ts,js,python,cpp,java,html,css&theme=dark" />

**Frontend & Backend**

<img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,nodejs,express,fastapi,prisma&theme=dark" />

**Data & AI**

<img src="https://skillicons.dev/icons?i=postgres,mongodb,sqlite,redis,supabase,sklearn,pytorch&theme=dark" />

**Infra & Tooling**

<img src="https://skillicons.dev/icons?i=docker,git,github,githubactions,vercel,linux,vscode&theme=dark" />

<br/>

`RAG` &nbsp;·&nbsp; `Agentic AI` &nbsp;·&nbsp; `MCP` &nbsp;·&nbsp; `Neo4j / Cypher` &nbsp;·&nbsp; `pgvector` &nbsp;·&nbsp; `OpenTelemetry` &nbsp;·&nbsp; `Cross-encoders` &nbsp;·&nbsp; `WebSockets`

</div>

---

## 📊 GitHub in Numbers

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=wiz-abhi&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&theme=tokyonight&title_color=3fb1a8&icon_color=3fb1a8&bg_color=0d1117" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=wiz-abhi&layout=compact&langs_count=8&hide_border=true&theme=tokyonight&title_color=3fb1a8&bg_color=0d1117" />

<br/>

<img src="https://streak-stats.demolab.com?user=wiz-abhi&hide_border=true&theme=tokyonight&background=0d1117&ring=3fb1a8&fire=e8a13a&currStreakLabel=3fb1a8" height="165" />

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=wiz-abhi&theme=tokyo-night&hide_border=true&bg_color=0d1117&color=3fb1a8&line=3fb1a8&point=e8a13a&area=true" width="100%" />

</div>

---

## 🎯 Currently

- 🔭 Building **Project-P**, a C++ chess engine, one phase at a time — perft first, rating later
- 🌱 Going deeper on **agent memory, evaluation harnesses, and observability for LLM systems**
- 🤝 Open to collaborating on **AI-heavy products** and interesting open-source problems
- 💬 Ask me about graph databases, RAG pipelines that cite their sources, or why your agent is slow

---

<div align="center">

### Let's build something.

[![Portfolio](https://img.shields.io/badge/devv--abhishek.vercel.app-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://devv-abhishek.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abhishek-gupta-4b03b9276/)
[![Email](https://img.shields.io/badge/Say_hi-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:abhishekg8318@gmail.com)

<br/>

*"Code, create, collaborate — then prove it works."*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2C5364,50:203A43,100:0F2027&height=120&section=footer" width="100%" />

</div>
