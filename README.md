# 🎙️ AI-Powered YouTube Research Assistant with Voice AI

Every day, YouTube creators upload hours of valuable content — AI discussions, startup podcasts, technical tutorials, and research breakdowns. But realistically, nobody has time to watch everything.

So I built an AI-powered YouTube intelligence assistant that can:

- 🔍 Search subscribed YouTube channels
- 📄 Read video transcripts automatically
- 🤖 Summarize videos using AI
- 💬 Answer questions conversationally
- 🎤 Respond back using Voice AI

Instead of watching long videos manually, users can simply ask:

> “What did AI creators say about OpenAI this week?”

or

> “Summarize the latest Lex Fridman podcast.”

The system automatically searches relevant videos, extracts transcripts, processes them using Large Language Models (LLMs), and returns a conversational voice response.

---

You can find the working demo : [YouTube Demo](https://youtu.be/2Vh4NXfWi8Y)

# ⚙️ How the System Works

The workflow is designed as a multi-agent AI pipeline:

```text
Voice Input
    ↓
Webhook Trigger
    ↓
AI Agent → Search Videos
    ↓
YouTube APIs
    ↓
Transcript Extraction
    ↓
AI Agent → Summarization + Q&A
    ↓
Voice Response
```

The entire workflow is connected to ElevenLabs Voice AI, creating a fully conversational experience where users can literally **talk to YouTube content**.

---

# 🧠 Multi-Agent Workflow

The system uses two separate AI agents.

## Agent 1 — Retrieval & Search

This agent handles:

- Understanding user intent
- Searching subscribed channels
- Fetching relevant videos
- Orchestrating API calls

---

## Agent 2 — Transcript Intelligence

This agent handles:

- Transcript understanding
- Summarization
- Contextual reasoning
- Question answering

Separating responsibilities makes the workflow more scalable, modular, and accurate.

---

# 📜 Transcript Extraction

One of the most powerful parts of the workflow is transcript extraction.

The system automatically converts YouTube captions into machine-readable text:

```json
{
  "transcript": "Today we are discussing the future of AI agents..."
}
```

This allows AI models to analyze videos like searchable documents instead of raw media.

---

# 🚀 Why This Is Interesting

This project transforms YouTube from a passive video platform into an interactive AI knowledge system.

Instead of spending hours consuming content manually, users can instantly retrieve insights using natural language and voice interaction.

The workflow combines:

- 🎤 Voice AI
- 📺 YouTube APIs
- 📄 Transcript extraction
- 🧠 Multi-agent orchestration
- 🤖 Large language models

into a single intelligent assistant.

---

# 🔮 Future Scope

The system can be expanded further using:

- Vector databases for semantic search
- RAG pipelines
- Multi-video trend analysis
- Personalized memory
- Automated AI news digests

Eventually, workflows like this could evolve into full-scale AI research copilots capable of understanding and summarizing internet-scale video content in real time.

---

# 🛠️ Tech Stack

- ElevenLabs Voice AI
- YouTube APIs
- OpenAI / Gemini Models
- Transcript APIs
- Multi-Agent Workflow Automation
- LLM-based Summarization

---

# 📌 Example Use Cases

- AI News Summarization
- Podcast Intelligence
- Creator Monitoring
- Educational Video Summaries
- Research Assistance
- Personalized Knowledge Retrieval

```
