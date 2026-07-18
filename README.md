# Web-Search-AI-Agent

# Build a Web Search AI Agent with LangChain in Minutes

> YouTube tutorial: [Watch on YouTube](https://youtu.be/359s4VxAKaw)

![Websearch AI Agent Architecture](./websearch%20diagram.png)

A real-time web search AI agent built with **LangChain**, **LangGraph**, **OpenAI**, and **Serper**. Instead of relying only on the model's training cutoff, the agent can search the live web and return up-to-date answers.

This repo is the full code from the YouTube tutorial: **[Build a Web Search AI Agent with LangChain in Minutes](https://youtu.be/359s4VxAKaw)**.

## How It Works

1. You send a query (e.g. *"Which teams are playing in the World Cup finals?"*)
2. The **AI Agent** (powered by an **LLM**) decides it needs fresh info
3. It calls the **Websearch Tool** to retrieve results from the web
4. The agent returns a clear **User Result**

## Stack

- [LangChain](https://python.langchain.com/) — agent + tools
- [LangGraph](https://langchain-ai.github.io/langgraph/) — memory / checkpointer
- [OpenAI GPT-4o-mini](https://platform.openai.com/) — LLM
- [Serper](https://serper.dev/) — Google search API

## Setup

1. Clone this repo and install dependencies:

```bash
uv sync
```

2. Create a `.env` file with your keys:

```env
OPENAI_API_KEY=your_openai_key
SERPAPI_API_KEY=your_serper_key
```

3. Open and run `main.ipynb`.

## Project Structure

```
├── main.ipynb              # Full tutorial notebook
├── websearch diagram.png   # Architecture diagram
├── .env                    # API keys (not committed)
└── pyproject.toml          # Dependencies
```

## What You'll Build

- A custom `search_web` tool using Serper
- A LangChain agent with a system prompt
- In-memory conversation state via `InMemorySaver`
- Live queries that beat the LLM knowledge cutoff

## License

MIT
