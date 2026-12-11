# Hi, I'm Sajitha Mathi 👋

### Software engineer building reliable AI agents · Open source contributor to Microsoft and Google

<p align="center"><img src="https://komarev.com/ghpvc/?username=sajithamathi19&color=blueviolet&style=flat" alt="Profile views" /></p>

**I ship LLM-powered systems to production, not demos.**

As a **founding software engineer** at an early-stage AI startup in New York, I build AI agents that run real business workflows: MCP tools that keep working when a data provider goes down, and dispatch systems that never send duplicates. I took an offline text-to-SQL engine from **39.7% to 96.8%** accuracy on questions it had never seen, and I've had code merged into **Microsoft's PyRIT** and **Google's KerasHub**.

**MS Computer Engineering, NYU** · I care about the parts of AI that make it reliable: retries, fallbacks, and evals that prove a change actually helped.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-sajitha--mathi-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sajitha-mathi/)
[![Email](https://img.shields.io/badge/Email-sajisanchu1913%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:sajisanchu1913@gmail.com)

---

## ⚡ Highlights

- **AI agents that survive outages:** MCP tools that automatically fail over across three data providers, so the agent keeps working when one goes down
- **Never double-sends:** retry-safe dispatch with idempotency keys and exponential backoff, after measuring a 6.4 min median posting lag and moving dispatch to a 1 min cadence
- **NYU research:** raised offline text-to-SQL accuracy from **39.7% to 96.8%** on 63 held-out questions, with an eval harness, a sealed test set, and a fully local LLM ([repo](https://github.com/sajithamathi19/On-Device-GenAI-Retail-Analytics-Offline-RAG-Pipeline-over-Hybrid-OLTP-DW-Architecture))
- **Open source:** 3 merged PRs in **Microsoft PyRIT** and 1 in **Google KerasHub**

---

## 🌱 Open Source

**[Microsoft PyRIT](https://github.com/microsoft/PyRIT)**, Microsoft's AI red-teaming toolkit
- [#2301](https://github.com/microsoft/PyRIT/pull/2301) · merged · Bijection Attack converters ([arXiv:2410.01294](https://arxiv.org/abs/2410.01294)) for testing LLM safety filters
- [#1831](https://github.com/microsoft/PyRIT/pull/1831) · merged · async loader for the SALT-NLP Moral Integrity Corpus, with disk caching and deduplication
- [#1910](https://github.com/microsoft/PyRIT/pull/1910) · merged · fixed a temp-file leak and race condition in audio serialization

**[Google KerasHub](https://github.com/keras-team/keras-hub)**
- [#3076](https://github.com/keras-team/keras-hub/pull/3076) · merged · fixed BART checkpoint loading by resolving safetensors tied-weight aliases

---

## 🛠️ Featured Projects

| Project | What it does | Stack |
|---|---|---|
| **[Reddit Agent](https://github.com/sajithamathi19/reddit-agent)** | AI agent that drafts posts from real subreddit rules, checks them through a 5-stage review pipeline, and schedules them with a PostgreSQL job queue | Python · FastAPI · Gemini · PostgreSQL |
| **[ScriptMD](https://github.com/sajithamathi19/voice-prescription)** | Turns a doctor's spoken notes into structured prescriptions, with RxNorm drug matching and JWT role-based access | React · Node.js · Spring Boot · Llama 3 |

---

## 🧰 Tech Stack

**Languages:** Python · TypeScript · JavaScript · SQL · Java<br>
**Backend:** FastAPI · Node.js · Spring Boot · REST · WebSockets<br>
**Data:** PostgreSQL · MySQL · Redis · Kafka · ClickHouse · dbt · Databricks · Supabase<br>
**AI/LLM:** Claude API · OpenAI · MCP · Ollama · Qwen · Mistral · Llama 3 · LLM evals<br>
**Infra:** AWS · Docker · GitHub Actions · Vercel · Railway

---

<sub>Note: this is my new GitHub account. My previous one was accidentally deleted, so my older PyRIT PRs show the author as "ghost," but the commits are still attributed to my original commit email.</sub>
