# llm-observability-datadog


# LLM Observability with Datadog

End-to-end observability for Large Language Model (LLM) applications using Datadog — tracing prompts, latency, errors, token usage, and cost in real time.

---

##  Problem Statement

As LLM-powered applications move into production, teams struggle with:

- Lack of visibility into prompt execution and latency
- Silent failures and hallucinations
- Rising and unpredictable token costs
- No unified way to trace LLM calls across microservices

Traditional observability tools do not natively capture LLM-specific signals such as prompts, completions, token usage, or model behavior.

---

##  Solution

This project introduces an **LLM Observability Layer** built on **Datadog**, providing:

-  Distributed tracing for LLM calls
-  Token usage & cost tracking
-  Error and timeout monitoring
-  Prompt & response logging (with redaction support)
-  Dashboards for latency, throughput, and model performance

All signals are correlated with application traces inside Datadog.

---

##  Architecture Overview


---

##  Tech Stack

- **Backend:** Python, FastAPI
- **LLM Providers:** OpenAI / Google Gemini (extensible)
- **Observability:** Datadog APM, Logs, Metrics
- **Deployment:** Docker
- **Cloud:** Google Cloud Platform (GCP)

---

##  Observability Signals Captured

- Request & response latency
- Prompt and completion metadata
- Token counts (input/output)
- Estimated cost per request
- Error types (timeouts, API failures)
- Trace correlation IDs

---

##  Example Use Cases

- Debug slow or failing LLM responses
- Monitor cost spikes in production
- Compare performance across models
- Detect anomalous prompt behavior
- Improve prompt engineering with data

---

##  Getting Started (Coming Soon)

- Local setup instructions
- Datadog configuration
- Sample dashboards
- Demo walkthrough

---

##  Hackathon Context

Built for the **AI Partner Catalyst Hackathon**  
Focus areas:
- Machine Learning / AI
- Cloud-native observability
- Production-ready LLM systems

---

##  License

MIT License


