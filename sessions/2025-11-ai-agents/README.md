# AI agents that read your email

**Higher Education Commission, Generative AI Training, module 5: What is an AI agent?** 17 November 2025

Taught by Hassan Mehmood and Muhammad Ibrahim Qasmi, half each. Ibrahim led the practical with n8n and CrewAI. [Watch the class](https://www.youtube.com/watch?v=kHUx3yBPe6I) (2:05).

## What we built

An agent that goes through your inbox and tells you what matters, without writing code.

```mermaid
flowchart LR
    A["Your last emails<br/><i>'Invoice due Friday'<br/>'Lunch tomorrow?'</i>"]:::eg --> B["<b>Combine</b><br/>all emails into one text"]:::key
    B --> C["<b>AI agent</b> with Gemini<br/>finds tasks, urgency,<br/>mood and topics"]:::key
    C --> D["<b>Write the report</b><br/>Markdown, then HTML"]:::key
    D --> E["Your report<br/><i>Urgent: pay the invoice<br/>Can wait: lunch</i>"]:::eg
    classDef key fill:#0ea5e9,stroke:#0369a1,color:#ffffff
    classDef eg fill:#fef9c3,stroke:#ca8a04,color:#1f2937
```

A chatbot waits for your question. An agent gets a goal and the tools to reach it. Here the goal is a useful report, and the tool is your Gmail.

## Use the workflow

1. Open [n8n](https://n8n.io/) and choose *Import from file*.
2. Pick [`gmail-agent.json`](gmail-agent.json).
3. Connect your own Gmail account and your own Gemini key. The file holds no keys.
4. Set a limit in the Gmail step for the first try, then press *Execute workflow*.

> Emails are private. What the agent reads is sent to the Gemini API, so try it with a test account first.

## More

- [Slides and LangGraph notebook](https://github.com/HassanMehmood413/GenAI-Session-AgenticAI), in Hassan's repo
- The rest of the course: [HEC Cohort 1 playlist](https://www.youtube.com/playlist?list=PL9YwHWTveiYZG4JJ2yBfJlr8okkto_jyN)
