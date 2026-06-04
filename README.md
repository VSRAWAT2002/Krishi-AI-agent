# KRISHI AI AGENT (AI-Powered Smart Farming Agent)

An enterprise-grade, conversational AI-driven agritech solution designed to provide real-time, data-driven crop diagnostics and sustainable treatment guidance for farmers, land managers, and agricultural professionals.

---

## 🚀 Proposed Solution
The proposed solution is an AI-powered Smart Farming Agent—**KRISHI AI AGENT**—built using **IBM watsonx Orchestrate, IBM watsonx.ai, and Granite Models** to provide personalized, real-time agricultural guidance. The system addresses challenges in crop disease identification, pest control, and sustainable farming through an intelligent, modular architecture.

At its core, the solution uses a Retrieval-Augmented Generation (RAG) pipeline to fetch accurate agronomy data from trusted agricultural and crop protection datasets. This data is embedded and stored securely, enabling the system to retrieve and summarize treatment details (organic remedies, chemical guidelines) using Granite models.

---

## 🎯 Project Objectives
The solution is designed to deliver a robust, automated ecosystem that accomplishes the following:
*   **Personalized Treatment Plans** – Recommend remedies based on crop type, disease symptoms, severity, and localized conditions.
*   **Agronomy RAG Retrieval** – Fetch and summarize plant health data (organic remedies, chemical guidelines) from reliable sources.
*   **Symptom Logging & Feedback** – Allow users to log crop issues via text descriptions, and provide instant diagnostic analysis.
*   **Preventive Crop Focus** – Suggest actions for seasonal disease management (e.g., pest prevention or crop rotation plans).
*   **Execution Playground** – Show real-time diagnosis tables, confidence scores, and structured markdown action steps.

---

## 🛠️ Technology Stack & Architecture
This project is built natively inside the IBM ecosystem to meet strict enterprise performance and governance requirements:

*   **Orchestration Engine:** IBM watsonx Orchestrate (ReAct reasoning and tool-calling framework)
*   **AI Engine Platform:** IBM watsonx.ai
*   **Foundation LLM:** `Granite-4.0-8B-Instruct` (Fast, highly efficient for real-time instruction following and structural text schema formatting)
*   **Frontend UI:** Web Chat Client Component (HTML5 / Tailwind CSS / React)

### Horizontal Data Workflow
```text
[1. CHAT INPUT] ──► [2. IBM WATSONX AI AGENT] ──► [3. BEHAVIOR COMPONENT] ──► [4. CHAT OUTPUT]
