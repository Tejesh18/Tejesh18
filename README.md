### Hi, I'm Tejesh 👋

AI engineer in Richmond, VA. I ship LLM systems against messy real-world data, and I measure whether they actually work.

Currently an **AI Engineer at Auerbach Grayson**, on a small team working directly with the CTO: a RAG pipeline over three decades of institutional research, an LLM meeting-intelligence app used across the firm, and research ingestion for the client portal. MS Computer Science, VCU (3.80).

🔨 **Currently building:** Readout, which checks biotech trial-result press releases against what the trial actually registered on ClinicalTrials.gov.

Originally from Hyderabad. Off the clock I'm watching or playing pretty much any sport.

---

### Things I've built

**[AI Hype Checker](https://github.com/Tejesh18/ai-hype-checker)** · [live](https://tejesh18.github.io/ai-hype-checker/)  
How much of what big companies say about AI can actually be checked? Labels every AI sentence in SEC 10-K filings.  
→ Only 15% of 1,177 AI sentences are checkable claims. Apple went from 6 to 47 AI sentences in a year, none of them checkable.  
→ bge-small embeddings + logistic regression (0.73 macro F1) beat fine-tuning on 252 hand-labeled sentences. Terraform-managed AWS pipeline (EventBridge, Lambda, S3, CloudFront) picks up new filings hourly.

**[Recall Checker](https://github.com/Tejesh18/recall-checker)** · [live](https://tejesh18.github.io/recall-checker/)  
Checks your Amazon order history against every U.S. product recall since 2016, entirely in the browser.  
→ Labeled 350 listing/recall pairs. Went from a baseline that flagged 1 in 5 ordinary products to 1.00 precision with 0 false alarms on 2,000 random listings.

**[wiki-search](https://github.com/Tejesh18/wiki-search)**  
A Wikipedia search engine built from scratch in Rust.  
→ BM25 that matches Anserini on NQ, block-max MaxScore for 3x faster queries, and a hand-written HNSW index: 0.954 recall@10 at 0.34 ms, vs hnswlib 0.947 and FAISS 0.949.

---

**Stack:** Python · Rust · TypeScript · RAG & vector search (pgvector) · Claude / Groq APIs · scikit-learn · PostgreSQL · AWS + Terraform

---

[LinkedIn](https://www.linkedin.com/in/tejeshannavarapu/)
