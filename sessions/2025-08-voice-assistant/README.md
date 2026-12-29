# Building with advanced AI models

**Pakistan Engineering Council, Generative AI Course, Cohort 3, week 3, main session 1.** 31 August 2025

Taught by Hassan Mehmood (part 1) and Muhammad Ibrahim Qasmi (part 2).

| Watch | Length | Trainer |
|---|---|---|
| [Part 1](https://www.youtube.com/watch?v=BGYUFq5274g) | 1:14 | Hassan Mehmood |
| [Part 2](https://www.youtube.com/watch?v=4gPhVVLUyEM) | 0:41 | Muhammad Ibrahim Qasmi |

## What we built in part 2

An app you can talk to. You ask a question out loud, and it answers out loud.

```mermaid
flowchart LR
    A["Your voice<br/><i>'What is a transformer?'</i>"]:::eg --> B["<b>Speech to text</b><br/>whisper-large-v3"]:::key
    B --> C["<b>A language model answers</b><br/>on Groq"]:::key
    C --> D["<b>Text to speech</b><br/>playai-tts"]:::key
    D --> E["You hear the answer<br/><i>'A transformer moves power<br/>between two circuits...'</i>"]:::eg
    classDef key fill:#0ea5e9,stroke:#0369a1,color:#ffffff
    classDef eg fill:#fef9c3,stroke:#ca8a04,color:#1f2937
```

Three small models in a row do what looks like one big trick. That is the idea to take home.

## Run it

1. Get a free API key at [console.groq.com](https://console.groq.com/keys).
2. Save it as `GROQ_API_KEY`: in Colab under *Secrets*, on Hugging Face under *Settings, Secrets*. Never write it in the code.
3. Install and start:

```bash
pip install -r requirements.txt
```

```bash
python app.py
```

> The models here are from August 2025. If Groq says that a model is retired, pick a current one from [its list](https://console.groq.com/docs/models) and change the name in `app.py`.

## Files

- [`app.py`](app.py): the finished app, also on [Hugging Face Spaces](https://huggingface.co/spaces/ibrahim313/audio-to-audio)
- [Notebook of part 1](https://github.com/HassanMehmood413/Develop-GenAI-Applications-Using-Advanced-Models): Gemini, Groq and image generation, in Hassan's repo
