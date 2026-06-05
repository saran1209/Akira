# Akira — Personal Voice Research Agent

Akira is a desktop voice assistant that listens for your voice, searches the web in real time, and speaks answers back to you. Talk to it like you would a person — no typing required.

---

## How it works

Say **"Hey Akira"** followed by your question. Akira transcribes your voice, decides whether to search the web or answer from its knowledge, and speaks the response back to you.

---

## Features

- Wake word activation — just say "Hey Akira"
- Real-time web search for current information
- Speaks answers back in a natural voice
- Remembers your name and preferences
- First-launch setup — bring your own Gemini API key

---

## Built with

- [Flet](https://flet.dev) — desktop UI
- [Google Gemini](https://aistudio.google.com) — AI brain (free tier)
- [Whisper](https://github.com/openai/whisper) — speech to text (runs locally)
- [edge-tts](https://github.com/rany2/edge-tts) — text to speech (free)
- [DuckDuckGo Search](https://pypi.org/project/duckduckgo-search/) — web search (no API key needed)

---

## Get started

```bash
git clone https://github.com/saran1209/Akira.git
cd Akira
pip install -r requirements.txt
python main.py
```

On first launch, Akira will ask for your name and a free [Gemini API key](https://aistudio.google.com).
