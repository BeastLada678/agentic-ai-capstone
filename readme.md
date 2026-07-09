# 🚀 Tech-Trend Multi-Agent Analyzer

**Learners' Space 2026 - Agentic AI Capstone Project**

## 📌 Problem Statement
Staying updated with rapidly evolving technology trends (like Quantum Computing or Agentic AI) is overwhelming. Professionals need concise, analyzed, and business-focused summaries of raw news. This project solves this by employing a multi-agent system to automate the research, analysis, and formatting of emerging tech trends. 

This genuinely needs multiple agents coordinating, not just a single agent with extra steps, because:
1. **Research** requires searching and extracting raw facts (divergent thinking).
2. **Analysis** requires synthesizing facts into business impact (convergent reasoning).
3. **Editing** requires formatting the insights into a digestible, professional report (formatting and presentation).

## 🧠 Orchestration Design
This system utilizes a **Pipeline Orchestration Pattern** built with **LangGraph** and **LangChain**. 

The workflow is strictly sequential, passing a shared state between three distinct agents:
1. **Researcher Agent**: Takes the user's topic, uses a search tool to gather the latest information, and saves it to the state.
2. **Analyst Agent**: Reads the raw research, extracts key business impacts, and structures an analysis.
3. **Editor Agent**: Takes the analysis and formats it into a clean, ready-to-publish Markdown report.

## 🛠️ Technical Execution
* **Framework**: LangGraph (for state and pipeline management) & LangChain.
* **LLM**: GPT-4o-mini.
* **Tools**: DuckDuckGoSearchRun (for live internet access).

## 🚀 How to Run

1. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt