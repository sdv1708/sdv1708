# Sanjay DV

**Software engineer building applied AI and backend systems.**

I work on document review, model evaluation, and agent workflows. I’m interested in how these systems handle incomplete evidence and how a reviewer can trace a result back to its source.

[Portfolio](https://portfolio-shell-etr.pages.dev/) · [LinkedIn](https://www.linkedin.com/in/sanjay-dv/) · [Email](mailto:reach.sdv1708@gmail.com) · [Repositories](https://github.com/sdv1708?tab=repositories)

## Current work

### Virtual Gold · Software Engineer, AI

*August 2026 – present*

I’m the sole engineer on a move-in compliance review application for a property-management client. It reads lease PDFs, reconciles them with ledger records, and tests them against versioned rules. Three decisions shape it.

- **Read with templates first.** Document templates read routine fields from the PDF and record an evidence box for every value. A vision model for the hard page regions is designed but not built yet.
- **Make findings reproducible.** A deterministic rule engine applies versioned rules to typed facts and records a decision trace for each finding. Missing evidence gives “Details missing” and names the missing fact instead of a guess. The same facts and rule version produce the same outcome.
- **Keep reviewers in control.** Each finding links to the exact PDF region or ledger row behind it. Reviewers can inspect the relevant document regions, correct an observation, and rerun the checks before signing off.

## Selected projects

### Performance & Quality Lab

I built a performance studio for comparing model-serving projections against workload requirements and a benchmark suite for testing when a small set of questions is enough for a go/no-go decision. The two-stage policy starts with a stratified probe and runs the full set when the confidence interval leaves the decision uncertain.

In a preregistered replay on saved grades from **28 held-out LiveCodeBench models**, the policy passed all three criteria. Across 61 thresholds, it used **43.3% of the estimated tokens for a full run**. Of 1,708,000 replayed decisions, 601 differed from the full-set result. Near the target score, the policy often needed the full run.

[Repository](https://github.com/sdv1708/ai-model-benchmark) · [Methods and results](https://github.com/sdv1708/ai-model-benchmark/blob/main/docs/results.md) · [Performance Studio](https://ai-model-quality-challenge-rho.vercel.app/) · [EvalScope adapters](https://github.com/sdv1708/evalscope-pruning)

### PostMortem AI

A six-stage incident analysis pipeline that proposes competing causes, challenges them against the full evidence, and verifies citations down to the source line. The on-call reviewer inspects the objections and makes the final root-cause decision.

[Repository](https://github.com/sdv1708/postmortem) · [Evaluation results](https://github.com/sdv1708/postmortem#measured-results) · [Demo](https://postmortem-frontend-euyq.onrender.com/incidents)

### More projects

- **Executive Intelligence Copilot** turns meeting documents into cited briefs and grounded answers. LangGraph runs parallel research and records the retrieval trace so readers can see what supported the brief. [Repository](https://github.com/sdv1708/intelligence-copilot)
- **Concurrent Reservation API** protects nightly inventory with PostgreSQL row locks and uses signed Stripe webhooks to finalize bookings. One inventory module owns availability and hold transitions. [Repository](https://github.com/sdv1708/concurrent-reservation)
- **Distributed Key-Value Store** has a checksummed write-ahead log with configurable `fsync` and crash recovery. It also prototypes quorum reads and writes and vector-clock conflict detection. [Repository](https://github.com/sdv1708/distributed-kv-store)
- **Portfolio** draws an animated line figure for each project and has an AI assistant that answers from the same profile data as the page. It uses TypeScript without a framework and runs on Cloudflare. [Live site](https://portfolio-shell-etr.pages.dev/) · [Repository](https://github.com/sdv1708/portfolio-shell)
- **GPT from Scratch** implements backpropagation in NumPy and normalization in PyTorch. The current focus is attention and transformer blocks. [Repository](https://github.com/sdv1708/gpt-scratch)

## Open source

I contributed two merged adapters to EvalTrust so teams can audit evaluation exports directly. The adapters detect native export formats, report records without usable scores, and include fixtures for ingestion and routing. [LangSmith adapter](https://github.com/k-dickinson/evaltrust/pull/62) · [Ragas adapter](https://github.com/k-dickinson/evaltrust/pull/77)

## Earlier experience

- **Connyct / CampusAI · Software Engineer Intern, AI** (Sep–Dec 2025). Shipped a retrieval-augmented recommendation service with Elasticsearch, Redis, Amazon Bedrock, and AWS ECS. Added CI/CD gates for relevance, groundedness, hallucinations, and latency.
- **University of Maryland, Community Preservation Trust · Software Development Engineer** (Feb–Dec 2025). Built Flask APIs and React workflows for a multi-tenant rental application platform, with JWT authentication and role-based access.
- **IQVIA · Software Development Engineer, AI and Backend** (Mar 2022–Jul 2024). Improved regulatory Q&A extraction accuracy from about 55% to 95%. Built document extraction pipelines with OCR, confidence-based routing, and Airflow, along with event-driven services on Azure Service Bus and FastAPI services backed by PostgreSQL.

## Education

- **M.S. in Information Systems**, University of Maryland, Robert H. Smith School of Business (2026)
- **B.S. in Electronics Engineering**, PES University (2022)

---

I’m open to backend, applied AI, and ML infrastructure roles in the United States. Outside work, I follow MMA, cook, and am turning my motorcycle into a café racer.
