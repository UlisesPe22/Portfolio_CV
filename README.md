# Hi, I'm Ulises — AI & Data Engineer
📍 Spain · Native Sanish · C2 English (Bilingual) · German B1 (Goethe Certificate) · www.linkedin.com/in/ulises-pérez-espinosa-6a0aa7252 · perez.ulisesernesto@gmial.com
---

## Featured projects

<table>
<tr>
<td width="50%"><a href="#1-rag-chatbot-for-legal-documents"><img src="assets/rag-product.png" alt="RAG chatbot"></a></td>
<td width="50%"><a href="#2-multi-agent-system-on-google-cloud"><img src="assets/agents-phone.png" alt="Multi-agent system"></a></td>
</tr>
</table>

---

## 1. RAG Chatbot for Legal Documents

<table>
<tr>
<td width="50%"><a href="https://youtu.be/ibiFNUdPnNs"><img src="assets/rag-product.png" alt="Product demo"></a><br><b>▶ Product demo</b> — what the user sees</td><td width="50%"><a href="https://youtu.be/fxcDE0PeZh0"><img src="assets/rag-architecture.png" alt="Architecture review"></a><br><b>▶ Architecture review</b> — for technical viewers</td>
</tr>
</table>

**Problem:** A 600-page corpus of 15 European and Spanish data-protection documents (GDPR, LOPDGDD, AEPD guidance). Private clinics need precise  answers that reference real offical documents to get legal guidance regarding data protection regulation compliance.

**Solution:** A RAG pipeline that cleans and chunks the documents, embeds them with Qwen3-Embedding (1024 dimensions) and stores them in LanceDB. It retrieves the relevant passages for each question, and the LLM answers only from those passages, with clickable references to the original source.

**Engineering highlights:**
- Evaluation set to measure each retrieval change, one change at a time
- Every answer combines AEPD guidance with the supporting law articles

**Stack:** Python · LanceDB · Qwen3-Embedding · Mistral / Gemini API · React · TypeScript · Docker

---

## 2. Multi-Agent System on Google Cloud

<a href="https://youtu.be/vVzuVpTKBU4"><img src="assets/agents-phone.png" alt="Multi-agent system demo" width="70%"></a>

**Problem:** Users report incidents in four internal business systems. Diagnosing them meant digging through code and databases by hand.

**Solution:** Claude Code agents running on a Google Cloud VM. They have access to the systems' codebase and query the business databases to triage and diagnose incidents. The whole thing is operated from a phone over a private Tailscale network, with no public port.

**Engineering highlights:**
- **Read-only safety hook:** agents can query production databases but can never write to them
- Private network access only (Tailscale VPN); the VM is started and stopped on demand to control cost
- Agent code versioned in a private GitHub repo
- Also built at work: a multi-agent pipeline (analyst → executor → reviewer) that ports modules between systems

**Stack:** Python · Node.js · SQL · Claude Code · Google Cloud Compute Engine · Tailscale

<details>
<summary>Architecture diagram</summary>

<img src="assets/agents-architecture.png" alt="Architecture">
</details>
