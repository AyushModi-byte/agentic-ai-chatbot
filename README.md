# Agentic AI Chatbot

## Introduction
The **Agentic AI Chatbot** allows users to interact with AI-powered agents using advanced LLMs. It integrates **LangGraph, FastAPI, Streamlit, and Tavily Search** for an interactive chatbot experience with optional real-time web search capabilities.

## Features
- Select AI models from Groq (Llama-3.3, Mixtral-8x7b) or OpenAI (GPT-4o-mini).
- Chat with AI agents using a user-friendly Streamlit interface.
- Enable web search functionality to gather more relevant, up-to-date responses.
- Backend built with FastAPI for scalability and efficiency.
- LangChain and LangGraph power intelligent agent interactions.

## Architectural Diagram
<p align="center">
  <img alt="Architectural Diagram" width="550" src="https://github.com/AyushModi-byte/agentic-ai-chatbot/blob/main/architecture%20diagram.png?raw=true">
</p>

**Figure:** Architecture of the Agentic AI Chatbot project.

## Installation and Setup Guide

### Using pipenv
1. Install pipenv (if not already installed):
   ```sh
   pip install pipenv
   ```

### .env File
- Create a **.env** file to store your API keys for Groq, Tavily, and OpenAI.
- Load environment variables with: `pipenv shell`

### Phase 1 — Create AI Agent

1. Create `ai_agent.py` and set up LLM Tools and AI Agent with Search Tool functionality.
2. Install dependencies:
   ```sh
   pipenv install langchain_groq langchain_openai langchain_community langgraph
   ```

### Phase 2 — Setup Backend with FastAPI

1. Create `backend.py` and set up Pydantic schema validation and AI Agent routing.
2. Install dependencies:
   ```sh
   pipenv install pydantic fastapi uvicorn
   ```

### Phase 3 — Setup Frontend

1. Create `frontend.py` and build the Streamlit UI connected to the backend.
2. Install dependency:
   ```sh
   pipenv install streamlit
   ```

## How to Run

```sh
# Load environment variables
pipenv shell

# Terminal 1 — Start backend
python backend.py

# Terminal 2 — Start frontend
streamlit run frontend.py
```

## Tools & Technologies

| Layer | Technology |
|---|---|
| Agent Orchestration | LangGraph ReAct Agents |
| Backend API | FastAPI + Uvicorn |
| LLM Providers | Groq (Llama-3.3, Mixtral) + OpenAI (GPT-4o-mini) |
| Frontend | Streamlit |
| Tools / Search | LangChain + Tavily Search |
| Language | Python |

---

## 📫 Developer Contact

**Ayush Modi**

🔗 [LinkedIn](https://www.linkedin.com/in/ayush-modi-a6178228a/)
⭐ [GitHub](https://github.com/AyushModi-byte)
