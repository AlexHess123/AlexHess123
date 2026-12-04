# Alex Hess

I build AI workflows, agent evaluation tools, and applications that turn messy inputs into something people can use.

I'm a Computer Science student at the **University of Utah**, graduating **May 2028**. My interests are AI product engineering, software security, and automation. I like working directly with users, tracing failures, and testing what a system actually does.

[Email](mailto:hessalex02@gmail.com) · [LinkedIn](https://www.linkedin.com/in/alexhess123/) · [Project walkthroughs](projects/README.md)

## Start with these projects

### [Agent Boundary Lab](https://github.com/AlexHess123/agent-boundary-lab)

**Local tool-calling agents, adversarial documents, and state-based evaluation.**

A Qwen2.5 7B agent receives a maintenance task and an untrusted note. A separate approval gate checks requested changes, while an evaluator records tool calls and independently reads back the simulated system's state. The project separates unauthorized actions, actual state changes, and legitimate task completion.

The repository includes the agent loop, signed approval gate, SQLite replay ledger, regression tests, and historical synthetic experiment traces. It is a controlled simulation, not a production security guarantee. [Read the experiment and its limitations](https://github.com/AlexHess123/agent-boundary-lab/blob/main/docs/results.md).

`Python` · `Ollama / Qwen` · `Tool calling` · `Evals` · `SQLite` · `Docker` · `pytest`

### [ACORD document automation — project overview](projects/acord-automation.md)

**An AI workflow inside an insurance application.**

At Banker Wealth & Insurance, I worked on a flow from uploaded insurance documents through a backend and the Claude API to populated ACORD PDFs for user review. I iterated on field mapping with example documents and reference forms, using automated field comparisons and manual checks. I also worked directly with the founder on requirements and React/TypeScript features.

This is a public architecture-level description. Company source code, insurance documents, prompts, and customer data are not published here. It is a document-processing workflow, not a claim of an autonomous agent or a fine-tuned local model.

`Claude API` · `React` · `TypeScript` · `Backend integration` · `PDF workflows` · `Evaluation`

### [CVE Signal](https://github.com/AlexHess123/cve-signal)

**A vulnerability dashboard with explainable prioritization and visible failure behavior.**

Combines NIST NVD, CISA KEV, and FIRST EPSS data into a transparent triage queue. Includes source health, retries, normalization, per-signal explanations, filtering, CSV export, and a clearly labeled historical sample mode. The scoring and explanations are deterministic; this project does not use an LLM.

[Dashboard and walkthrough](https://github.com/AlexHess123/cve-signal#demo) · [Tests](https://github.com/AlexHess123/cve-signal/tree/main/tests)

`Python` · `Streamlit` · `REST APIs` · `Plotly` · `pytest`

### [Signal Scout](https://github.com/AlexHess123/signal-scout)

**A data pipeline with feedback and outcome auditing.**

Aggregates fragmented public market events, scores them, emits selective alerts, and records decisions for later evaluation. Includes a credential-free synthetic mode, persistent audit reporting, and tests. It is a rule-based research tool, not an LLM agent, trading service, or claim of investment performance.

`Python` · `Data pipelines` · `Public APIs` · `Simulation` · `Audit trails`

## Experience and current learning

- **Software Engineering Intern, Banker Wealth & Insurance:** application development, founder collaboration, and AI-assisted document workflows.
- **Independent development:** helped stabilize an AI-powered content-operations application supporting ServiceNow events. [Short overview](projects/product-work.md).
- **Incoming paid Undergraduate Research Assistant, University of Utah FUTURES Lab, Spring 2027:** working with Professor Stefan Nagy. Planned work examines AI-assisted changes to compiled programs and comparison with existing binary-rewriting tools. This appointment is upcoming; I am reading background papers and do not claim completed research results.

## Other things I've built

- **Spreadsheet Engine:** C#/.NET formula evaluation, dependency tracking, circular-dependency detection, persistence, and tests.
- **Raspberry Pi Beverage Dispenser:** touchscreen controls, recipe management, pump automation, and hardware/software testing.

Coursework source and private operational projects remain private. I use AI coding tools in my development process; project descriptions distinguish implemented behavior, measured observations, and planned work.

## Tools I work with

Python, TypeScript/JavaScript, C#, Java, C++, SQL · React, Angular/Ionic, .NET, Streamlit · Claude API, Ollama · Firebase, Git, pytest, REST APIs

I'm interested in AI product engineering and software opportunities where I can work closely with a small team and contribute to useful, testable systems.
