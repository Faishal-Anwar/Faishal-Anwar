# Faishal Anwar — AI & ML Systems Engineer

I engineer production-ready **n8n AI automation**, **self-hosted Docker pipelines**, **grounded RAG systems**, and **Computer Vision (YOLO)** solutions—built with deterministic validation, PostgreSQL audit trails, and instant error alerting so nothing fails silently.

- **Upwork Profile:** [Hire me on Upwork](https://www.upwork.com/freelancers/~019bc5a8fe0ec0a195)
- **Core Stack:** `n8n` · `Python` · `FastAPI` · `Docker` · `PostgreSQL` · `OpenAI / Claude / Gemini` · `YOLO / OpenCV` · `Prometheus & Grafana`
- **Community:** Mentored **50+ developers** in Generative AI (IDCamp)

---

## Featured Production Systems (Docker + n8n + PostgreSQL)

All 3 systems below are reproducible 1-command Docker Compose stacks with automated end-to-end test suites, dedicated Error Trigger alerts, and zero vendor lock-in.

| System | Core Engineering & Guards | Repository |
|---|---|---|
| **AI Lead Qualification & CRM Sync Engine** | Multi-source webhook intake, case-insensitive PostgreSQL duplicate guard, 0–100 HOT/WARM/COLD scoring, instant sales alerts | [n8n-ai-lead-qualification-engine](https://github.com/Faishal-Anwar/n8n-ai-lead-qualification-engine) |
| **AI Invoice PDF Extractor & Math Audit Pipeline** | Real PDF text/line-item extraction, deterministic JS subtotal + tax verification catching overcharges, `(vendor, invoice_number)` double-pay blocker, accounting CSV export | [n8n-ai-invoice-extractor-pipeline](https://github.com/Faishal-Anwar/n8n-ai-invoice-extractor-pipeline) |
| **Enterprise AI RAG Support Assistant** | Grounded knowledge-base retrieval with `[Document, p.X]` citations, `< 0.42` confidence abstention guard blocking hallucinations, automatic human escalation alerts | [n8n-ai-rag-support-assistant](https://github.com/Faishal-Anwar/n8n-ai-rag-support-assistant) |

### Live Ops Console Previews

<table>
  <tr>
    <td width="33%" align="center">
      <b>AI Lead Qualification Engine</b><br/>
      <a href="https://github.com/Faishal-Anwar/n8n-ai-lead-qualification-engine">
        <img src="https://raw.githubusercontent.com/Faishal-Anwar/n8n-ai-lead-qualification-engine/main/docs/live_dashboard.png" alt="AI Lead Qualification Engine" />
      </a>
    </td>
    <td width="33%" align="center">
      <b>AI Invoice PDF Extractor</b><br/>
      <a href="https://github.com/Faishal-Anwar/n8n-ai-invoice-extractor-pipeline">
        <img src="https://raw.githubusercontent.com/Faishal-Anwar/n8n-ai-invoice-extractor-pipeline/main/docs/live_dashboard.png" alt="AI Invoice PDF Extractor" />
      </a>
    </td>
    <td width="33%" align="center">
      <b>Enterprise RAG Support Assistant</b><br/>
      <a href="https://github.com/Faishal-Anwar/n8n-ai-rag-support-assistant">
        <img src="https://raw.githubusercontent.com/Faishal-Anwar/n8n-ai-rag-support-assistant/main/docs/live_dashboard.png" alt="Enterprise RAG Support Assistant" />
      </a>
    </td>
  </tr>
</table>

---

## Engineering Principles

1. **Deterministic Guards Around Every LLM:** Strict JSON schema validation, deduplication, math verification, and confidence thresholds—never blindly piping raw LLM text into production databases.
2. **Zero Silent Failures:** Dedicated n8n Error Trigger workflows and Prometheus/Grafana monitoring wired directly to Slack, Telegram, or Email.
3. **100% Client Ownership:** Self-hosted Docker Compose deployments on your own VPS with clean exported workflow JSON and plain-language README handover docs.

---

### Let's Build Something Reliable
Looking to automate a workflow, migrate off Zapier/Make to self-hosted Docker n8n, or deploy a grounded RAG / Computer Vision pipeline?
**[Message me on Upwork →](https://www.upwork.com/freelancers/~019bc5a8fe0ec0a195)**
