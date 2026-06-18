# ReAct-StructuAgent

A high-performance **ReAct (Reasoning and Acting)** agentic framework built on top of **LangChain** and **Google’s Gemini API**. This project demonstrates the orchestration of Large Language Models (LLMs) to perform complex, multi-step reasoning tasks and domain-specific tool execution.

---

## 🏗 Architectural Overview
The core of this system is the `Agent` class, which manages stateful conversation history and implements a continuous execution loop. 

*   **Reasoning Engine:** Powered by `gemini-2.5-flash`, the model is prompted to follow a strict `Thought -> Action -> PAUSE -> Observation` cycle[cite: 9].
*   **Tool Orchestration:** The agent dynamically parses structured text responses to identify and invoke Python-based tool functions (e.g., mathematical calculations, material density estimation)[cite: 9].
*   **State Management:** The `Agent` class maintains a `SystemMessage` and message history (Human/AI) to ensure context retention throughout the iterative process[cite: 9].

---

## 🚀 Key Features
*   **Iterative Execution Loop:** Implements `max_iterations` control to prevent infinite loops and manage API costs[cite: 9].
*   **Regex-Based Action Extraction:** Uses robust regular expressions to parse model output and trigger external function calls[cite: 9].
*   **Modular Tooling:** Easily extendable `known_actions` dictionary allows for quick integration of new domain-specific tools[cite: 9].

---

## ⚙️ Technical Stack
*   **LLM:** `ChatGoogleGenerativeAI` (Gemini 2.5-flash)[cite: 9]
*   **Framework:** `LangChain`[cite: 9]
*   **Language:** Python 3.12+[cite: 9]

---

## 📥 Installation

1. **Clone the repository:**
```bash
   git clone [https://github.com/your-username/react-structuagent.git](https://github.com/your-username/react-structuagent.git)
   cd react-structuagent
