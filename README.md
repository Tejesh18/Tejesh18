<h1 align="center">Hi, I'm Tejesh 👋</h1>

<p align="center">
  <b>AI Engineer @ Auerbach Grayson</b> · Richmond, VA<br/>
  I ship LLM systems against messy real-world data, and I measure whether they actually work.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/tejeshannavarapu/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <img src="https://img.shields.io/badge/MS_CS-VCU_·_3.80-2f3640?style=flat-square" alt="MS CS, VCU, 3.80"/>
  <img src="https://img.shields.io/badge/focus-RAG_·_LLM_apps_·_evals-238636?style=flat-square" alt="Focus: RAG, LLM apps, evals"/>
</p>

---

### 🏢 Right now

On a small team at Auerbach Grayson working directly with the CTO, building for the firm's research analysts and leadership:

- **Morning Brief**, a tool I pitched and built for the trading desk: every daily standup becomes a summary, tracked action items and a linked wiki of people and companies. It grew from a prototype I demoed to leadership into a tool that runs every day.
- **Hybrid retrieval** (TF-IDF + bge-small) over ~9,200 transcript chunks, with LLM-answered search over the full archive
- **Kept LLM costs under control in production**: after ~$45 in two days, every call goes through one gateway with a hard daily cap, Claude → Groq fallback, and retries that never overwrite a good result
- **The client research platform** (Next.js, NestJS, PostgreSQL), where institutional investors find research, analysts and covered companies from partner brokers in 120+ markets, request meetings and register for events. I built auth & role-based access, org and user management, onboarding imports, and events.
- **The research pipeline console**, as its largest contributor: automatic ingestion of partner research from sites with logins, JavaScript viewers and zip bundles, and intake rules that separate real reports from noise

🔨 **Building on the side:** *Readout*, which checks biotech trial-result press releases against what the trial actually registered on ClinicalTrials.gov.

---

### 🚀 Things I've built

<table>
<tr>
<td width="50%" valign="top">

**[AI Hype Checker](https://github.com/Tejesh18/ai-hype-checker)** · [live ↗](https://tejesh18.github.io/ai-hype-checker/)

<a href="https://tejesh18.github.io/ai-hype-checker/"><img src="assets/ai-hype-checker.jpg" alt="AI Hype Checker: each company's AI sentences as highlighter marks"/></a>

How much of what big companies say about AI can be checked? Labels every AI sentence in SEC 10-K filings.

- **Only 15%** of 1,177 AI sentences are checkable claims
- Apple: 6 → 47 AI sentences in a year, **none checkable**
- Embeddings + logistic regression (0.73 macro F1) beat fine-tuning on 252 hand-labeled sentences
- Hourly AWS pipeline, all in Terraform

`python` `nlp` `aws lambda` `terraform` `react`

</td>
<td width="50%" valign="top">

**[Recall Checker](https://github.com/Tejesh18/recall-checker)** · [live ↗](https://tejesh18.github.io/recall-checker/)

<a href="https://tejesh18.github.io/recall-checker/"><img src="assets/recall-checker.jpg" alt="Recall Checker results for a sample order history"/></a>

Checks your Amazon order history against every U.S. product recall since 2016, entirely in your browser.

- Hand-labeled **350** listing/recall pairs
- Baseline flagged 1 in 5 ordinary products; final matcher: **1.00 precision, 0 false alarms** on 2,000 random listings
- Recall list rebuilds from cpsc.gov every morning

`python` `entity matching` `typescript` `react`

</td>
</tr>
</table>

**[wiki-search](https://github.com/Tejesh18/wiki-search)**: a Wikipedia search engine built from scratch in Rust. BM25 that matches Anserini on NQ, block-max MaxScore for 3x faster queries, and a hand-written HNSW vector index:

| HNSW, ef=64 | recall@10 | p50 latency |
|---|---|---|
| **mine** | **0.954** | **0.34 ms** |
| hnswlib | 0.947 | 0.35 ms |
| FAISS | 0.949 | 0.33 ms |

---

### 🛠️ Stack

<p>
  <img src="https://skillicons.dev/icons?i=py,rust,ts,nextjs,nestjs,postgres,aws,terraform,githubactions&perline=9" alt="Python, Rust, TypeScript, Next.js, NestJS, PostgreSQL, AWS, Terraform, GitHub Actions"/>
</p>

Plus: RAG, embeddings & vector search (HNSW) · Claude and Groq APIs · scikit-learn · evaluation design

---

<p align="center"><sub>Originally from Hyderabad. Off the clock I'm watching or playing pretty much any sport.</sub></p>
