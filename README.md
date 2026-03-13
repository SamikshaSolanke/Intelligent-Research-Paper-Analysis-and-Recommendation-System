# 🧠 Smart Research System: Intelligent Research Paper Analysis

An AI-powered platform designed to help researchers quickly navigate, analyze, and understand large volumes of academic literature. 

---

## 🛑 The Problem & 💡 Solution

**The Problem:**
Researchers today face significant challenges in efficiently navigating academic literature:
* **Information Overload:** Thousands of research papers are published every year, making it difficult to identify the most relevant work.
* **Flat Search Results:** Traditional academic search engines (e.g., IEEE Xplore) provide simple lists of papers without meaningful categorization or insights.
* **Time-Consuming Analysis:** Understanding the current state of research requires reading and manually analyzing numerous papers before meaningful research can begin.

**Result:** Researchers spend excessive time searching and organizing literature instead of focusing on innovation.

**The Solution:**
We propose a **Smart Research System**, an AI-powered platform designed to solve these exact bottlenecks. The system works by:
1. **Retrieving Research Papers:** Querying academic databases like IEEE Xplore.
2. **AI-Based Analysis:** Processing paper abstracts using a Large Language Model (LLM).
3. **Automatic Categorization:** Structuring research papers into meaningful categories to reveal the research landscape at a glance.

**Outcome:** Researchers can rapidly understand existing work, current developments, and future research opportunities in a specific field.

---

## ✨ Key Features to Highlight

* **Intelligent Querying:** Programmatically fetches the top papers matching a given research topic directly from IEEE Xplore.
* **AI Synthesis:** Groups abstracts into overarching research categories utilizing strict LLM constraint prompting.
* **Multi-view UI:** Smooth, state-based routing between Search, Results, and Detail pages for an intuitive user experience.
* **History Tracking:** LocalStorage-based search history allows users to quickly revisit past queries and analysis.
* **Export Functionality:** Auto-generates a tabular PDF Literature Review Report complete with clickable citation links for offline reading and sharing.

---

## ⚙️ Methodology (The 3 Phases of Research)

Every research field generally spans three phases. Our core methodology involves using AI to automatically categorize papers into these distinct phases:

1. **Foundational (Research Already Done):** Seminal papers that established core theories, baselines, and initial paradigms.
2. **Active Development (Ongoing Research):** Papers working on current benchmarks, optimizations, and active problem-solving.
3. **Emerging (Future Scope):** Early-stage ideas, novel paradigms, and theoretical concepts indicating the future trajectory of the field.

### System Architecture (Sequence Flow)
1. The **User** enters a research topic on the Frontend.
2. The **Frontend** sends a `POST /api/research` request with the topic, start year, and end year.
3. The **Backend** contacts the **IEEE API** to fetch top papers (metadata & abstracts) matching the query.
4. The **Backend** formulates a prompt grouping the fetched abstracts into our 3 research categories and sends it to the **Groq LLM**.
5. The **Groq LLM** returns a structured JSON containing synthesized summaries and categorized lists.
6. The **Backend** formats and sends this response back to the **Frontend**.
7. The **Frontend** displays the categorized results and UI cards.
8. The **User** can click "Export Full Doc" to generate an automated PDF Literature Review Table using `jspdf-autotable`.

---

## 🛠️ Tech Stack

**Frontend:**
* **React:** Component-based UI formulation.
* **Vite:** Next-generation frontend tooling for rapid development.
* **jsPDF & jsPDF-AutoTable:** Client-side generation of complex, formatted PDF reports.
* **Axios:** Promise-based HTTP client for API requests.

**Backend:**
* **Python 3:** Core backend programming language.
* **FastAPI:** High-performance web framework for constructing RESTful APIs & robust routing.
* **Uvicorn:** Lightning-fast ASGI server.
* **Groq API:** Blazing-fast LLM inference for text synthesis and abstract categorization.
* **IEEE Xplore API:** Direct integration for querying and fetching academic papers.

---
*Elevating the academic research process from manual curation to AI-driven insights.*
