# Multi-Agent Research Assistant
I'm Anvit Devadiga, an AI engineer. I build and test AI systems, and what I care about most is whether they hold up in practice: measuring how they behave, catching what breaks, and fixing it. I work mostly in *Python*, *PostgreSQL* and *TypeScript*, and I'm an open-source contributor to projects across the AI ecosystem. Everything I've built is in my pinned repositories, so please read the code and judge it for yourself. If you'd like to work together, talk about a project, or audit any of my work, email me at [contact.anvit@icloud.com](mailto:contact.anvit@icloud.com).
A 100% headless, LangGraph-driven multi-agent research pipeline that crawls the web, aggregates sources, synthesizes data, identifies contradictions, and delivers consumer-friendly reports.

I'm Anvit Devadiga, an AI engineer. I build and test AI systems, and what I care about most is whether they hold up in practice: measuring how they behave, catching what breaks, and fixing it. I work mostly in $\color{#D4AF37}{\textsf{\textbf{\textit{Python}}}}$, $\color{#D4AF37}{\textsf{\textbf{\textit{PostgreSQL}}}}$ and $\color{#D4AF37}{\textsf{\textbf{\textit{TypeScript}}}}$, and I'm an open-source contributor to projects across the AI ecosystem. Everything I've built is in my pinned repositories, so please read the code and judge it for yourself. If you'd like to work together, talk about a project, or audit any of my work, email me at [contact.anvit@icloud.com](mailto:contact.anvit@icloud.com).

### Hi, I'm Anvit Devadiga

I'm an AI engineer, and the question I care about most is simple: does it actually work? I build and test AI systems, measure how they behave, catch what breaks, and fix it.
I mostly write Python, PostgreSQL, and TypeScript, and I contribute to open-source projects across the AI ecosystem.
Everything I've built is pinned below. Have a look, poke at it, and tell me what you think.
Want to collaborate, talk through a project, or audit my work? Email me at [contact.anvit@icloud.com](mailto:contact.anvit@icloud.com).

### Hi, I'm Anvit Devadiga

I'm an AI engineer, and the question I care about most is simple: does it actually work? I build and test AI systems, measure how they behave, catch what breaks, and fix it.

I mostly write Python, PostgreSQL, and TypeScript, and I contribute to open-source projects across the AI ecosystem.

Everything I've built is pinned below. Have a look, poke at it, and tell me what you think.

Want to collaborate, talk through a project, or audit my work? Email me at [contact.anvit@icloud.com](mailto:contact.anvit@icloud.com).

Hi, I'm Anvit Devadiga, an AI engineer and open-source contributor. I build and test AI systems to make sure they actually work.

I work in Python, PostgreSQL, and TypeScript. See my pinned repos below, or email me at contact.anvit@icloud.com.

## Architecture

The backend is built with FastAPI and orchestrated by LangGraph, utilizing the powerful reasoning capabilities of **Google Gemini 1.5 Flash**.

The workflow consists of four dedicated agents:
1. **Search Agent**: Scours the web using DuckDuckGo to aggregate raw intelligence.
2. **Summarizer Agent**: Processes raw web pages to extract key facts and distinct metrics.
3. **Critic Agent**: Reviews all intelligence to identify and flag any contradictions or anomalies.
4. **Report Agent**: Synthesizes the verified data into a flowing, professional Perplexity.ai-style report.

## The Dashboard

The UI is built on Streamlit with a highly polished "Deep Canopy Jungle" aesthetic. It cleanly decouples the pure markdown narrative from the system diagnostics (such as the Confidence Score and Anomaly Detection metrics), resulting in a premium, commercial-grade user experience.

## Running the Application

### 1. Setup Environment
Ensure your `.env` file contains your Google API key:
```bash
GOOGLE_API_KEY=your_key_here
```

### 2. Start the FastAPI Backend
```bash
uvicorn app.api:app --host 127.0.0.1 --port 8080 --reload
```

### 3. Start the Streamlit Dashboard
Open a new terminal window and run:
```bash
streamlit run dashboard.py
```
