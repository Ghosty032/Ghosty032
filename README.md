# Hey, I'm Sanskaar 👋

I turn manual business workflows into production AI and automation systems, from discovery to deployment.
B.Tech in Electronics and Communication with an AI minor, MAIT (2026).

Currently a **Forward Deployed Engineer at Durbeen Fintech**, where I work with internal teams to build and ship the tools they use every day.

---

### What I'm working on

**[Durbeen Fintech](https://durbeen-calculator.vercel.app/)** | Forward Deployed Engineer | March 2026 to present

*Automation and integrations* &nbsp;`n8n` `RPA` `Headless Chromium` `Telegram Bot API` `WhatsApp API` `Docker Compose`

- **RPA factsheet pipeline:** auto-downloads monthly factsheets from 34 AMC websites using URL probing, hidden APIs and headless Chromium (Browserless), then splits them into per-fund PDFs across 12 sectors. Runs as a 4-service Docker Compose stack and streamlined fund research for the business development and analyst teams
- **News automation pipeline:** polls 3 news sources every 30 minutes, classifies headlines into 6 sectors with a database-driven rule engine, and delivers twice-daily PDF digests and 5 LLM-drafted X posts (Groq) via Telegram and WhatsApp, streamlining updates for the client relationship managers and social media team
- **PPTX generator:** automated presentation generation for internal reporting

*Financial planning platform* &nbsp;`Next.js 16` `React 19` `FastAPI` `SQLAlchemy` `Postgres` `TypeScript`

- Shipped a full-stack platform with 5 interactive financial calculators used company-wide, deployed on Vercel and Railway behind a GitHub Actions CI gate (18 tests) that caught a missing production dependency before it shipped
- Ported the authoritative Python calculation engine to client-side TypeScript and validated both against shared test vectors, so on-screen figures provably match the backend
- 5-stage LLM pipeline that turns an uploaded portfolio into a narrated report, orchestrating 2 NVIDIA NIM models (70B text, 12B vision) with token-streamed NDJSON/SSE

---

### Projects

### 📚 [VaultFlow.ai](https://github.com/Ghosty032/Vaultflow-ai)
Multi-format AI knowledge base and learning roadmap generator
`Next.js` `FastAPI` `Supabase` `pgvector` `NVIDIA NIM` `NetworkX`

- Ingests 7 file types (PDF, DOCX, PPTX, VTT, Markdown, YouTube, web articles) plus Google Drive OAuth import
- RAG over heterogeneous academic material using pgvector, matching concepts across documents that use different terminology
- Interprets diagram-only slides and turns visuals into knowledge graph nodes
- Auto-generates prerequisite learning roadmaps with NetworkX, pointing to exact pages, slides and timestamps

### 🛍️ [FashAr-V2](https://github.com/Ghosty032/FashAr-V2)
AI styling and outfit recommendation platform
`Next.js` `FastAPI` `LangGraph` `NVIDIA NIM` `Pinecone` `RAG`

- Vision pipeline using Qwen2.5-VL-72B to extract clothing metadata from images in under 10 seconds, 30% faster than V1
- RAG over a live fashion catalog via Pinecone for shoppable, context-aware recommendations
- 40% smaller API payloads through client-side compression without losing visual detail
- LangGraph state machine where each node has one scoped task, keeping LLM output on track

### 🧠 [Retinal OCT Classifier](https://github.com/Ghosty032/retinal-oct)
Deep learning model for early retinal disease detection
`Python` `CNN` `TensorFlow` `Flask` `Tailwind CSS`

- 92% accuracy on CNV, DME and DRUSEN classification from OCT scans
- Handled class imbalance with SMOTE and custom loss functions, improving F1 on minority classes
- Clinical dashboard with secure file upload, replacing a Streamlit prototype

---

### Stack

**Languages:** Python · TypeScript · JavaScript · Java · SQL
**Automation & Integrations:** n8n · RPA · Headless Chromium (Browserless) · REST APIs · Webhooks · Telegram Bot API · WhatsApp API
**AI/ML:** RAG pipelines · LangGraph · NVIDIA NIM · Groq · Transformers · CNNs · TensorFlow · Scikit-learn
**Backend:** FastAPI · Flask · SQLAlchemy · PostgreSQL
**Frontend:** Next.js · React · Tailwind CSS
**Data:** Supabase · pgvector · Pinecone · Pandas · NumPy · NetworkX
**Infra & Tools:** Docker · Docker Compose · GitHub Actions · Vercel · Railway · Tailscale · Git

---

### Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Ghosty032&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&theme=tokyonight" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ghosty032&layout=compact&langs_count=8&hide_border=true&theme=tokyonight" alt="Top languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Ghosty032&hide_border=true&theme=tokyonight" alt="GitHub streak" />
</p>

<p align="center">
  <a href="https://leetcode.com/u/LEETCODE_USERNAME/">
    <img src="https://leetcard.jacoblin.cool/LEETCODE_USERNAME?theme=dark&font=Inter&ext=heatmap" alt="LeetCode stats" />
  </a>
</p>

---

### Connect

Open to Forward Deployed Engineer, AI Automation and AI Engineer roles. Happy to talk about what I'm building or what you're working on.

- 📧 tsanskaar@gmail.com
- [LinkedIn](https://www.linkedin.com/in/sanskaar-thukral-128118253/)
- [Portfolio](https://portfolio-website-wheat-delta.vercel.app/)
- [LeetCode](https://leetcode.com/u/LEETCODE_USERNAME/)
