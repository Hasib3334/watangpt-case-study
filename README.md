# WatanGPT: case study

ChatGPT-style AI assistant on Telegram for Dari speakers, with conversation memory, live streamed replies, web search with sources, link summaries and voice messages.

> **My own product.** The source code is private. This page describes the product, the architecture and my role.

## My role

Sole developer: bot design, LLM integration, search, voice, storage and deployment on Render.

## What it does

- Full conversations with memory of earlier messages
- Replies stream live while they are written
- Automatic web search for current questions, with sources
- Reads and summarises links the user sends
- Understands voice messages and can read answers aloud in a natural Persian voice
- Model choice in `/settings`; works in groups through mentions or replies
- Admin controls: allowed users, daily message limits and usage stats
- Proxy support for networks where Telegram or the LLM API is filtered

## Architecture

```mermaid
flowchart LR
  U[Telegram user] --> T[python-telegram-bot]
  T --> L[LLM module: Groq]
  T --> S[Search module: web search and page reader]
  T --> V[Voice module: Whisper speech-to-text, Edge text-to-speech]
  T --> M[Storage: memory, limits, stats, backups]
```

## Stack

Python · python-telegram-bot · Groq API (LLM and Whisper) · DuckDuckGo search · BeautifulSoup · edge-tts · Render
