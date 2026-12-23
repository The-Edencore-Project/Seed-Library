# 🌱 Seed-Library

> **A growing collection of small, specialised, local‑first AI models — all governed by Edencore.**

---

## 🛡️ What Is This?

**Seed-Library** is NOT one single AI app. It is a **collection of tiny, specialised AI models** — each built for a specific job — wrapped in the **Edencore governance framework** that keeps them safe, predictable, and transparent.

> **Edencore principle:** The AI model only ever makes a proposal. Your code is always the final authority. ✅

---

## 📚 What's Inside (Roadmap)

### 🗣️ Chat & General
- **Seed-Chat** — Qwen2‑0.5B‑Instruct · General local assistant
- *Lightweight conversational SLM. Answers questions, writes, summarises, explains.*

### 🧑‍💻 Coding
- **Seed-Code** — DeepSeek‑Coder‑1.3B / Qwen2‑Code‑1.5B · Flutter & Dart focused
- *Understands Dart syntax, Flutter patterns, helps write & explain code snippets.*

### 🎮 Gaming & NPCs
- **Seed-NPC** — TinyLlama‑1.1B / Qwen2‑0.5B · Character dialogue & behaviour
- *NPC conversation, personality, mood. Outputs structured action commands only — game engine always in control.*

### 🖼️ GUI & Interface
- **Seed-Interface** — FunctionGemma‑270M / SmolLM‑135M · Structured UI control
- *Takes user intent → outputs validated JSON instructions → Flutter executes safely. Model NEVER draws or changes UI directly.*

### 🔍 Memory & Search
- **Seed-Memory** — Embedding models · Local document & conversation search
- *Turns text into searchable memory so apps remember context without retraining.*

---

## 📖 Terminology Cheat Sheet

| Term | Meaning |
|---|---|
| **SLM** | Small Language Model — millions to ~2B parameters. Runs locally on phones/tablets. |
| **LLM** | Large Language Model — billions+ parameters. Usually runs on servers. |
| **GGUF** | Efficient file format — allows models to run on everyday devices. |
| **Edencore** | The safety/governance layer. Validates, filters, and approves ALL model output. |
| **Structured Output** | Model returns clean data (JSON), not free text — perfect for GUI/NPC control. |
| **Local-First** | Model runs on YOUR device. Data stays with you. No cloud required. |

---

## 🏗️ How It Works — The Edencore Flow

 User Input → 🧠 AI Model → ✅ Edencore Validation → App Action / Response
⬆️                          ⬆️
Does the task               Is it safe?
proposes output             Allowed? Valid?
⬇️                          ⬇️
Only a proposal        Final decision = YOUR code


**Nothing happens until Edencore says so.** That is the difference between this project and almost every other AI app. 🛡️

---

## 📂 Repository Structure

Seed-Library/
├── README.md               ← You're here
├── models/                 ← Model cards & configs (NOT the large files!)
│   ├── chat.md
│   ├── code.md
│   ├── npc.md
│   └── interface.md
├── examples/              ← Example Flutter integrations
└── assets/
└── model-urls.json    ← Hugging Face download links only


> ⚠️ **Large model files (.gguf) live on Hugging Face Hub — NOT in this repo.**
> This repo contains: documentation, integration code, download links, and safety layer logic.

---

## 🚀 Philosophy

- 🌱 **Start Tiny** — small models, simple apps, build up
- 🛡️ **Governed** — AI proposals ≠ execution
- 🔒 **Local-First** — your data stays yours
- 📖 **Transparent** — know what's running, where it came from
- 🧪 **Experimental First** — learn fast, iterate, then polish for release

---

## 📱 Release Path

1. **Experimental builds** → GitHub only — test, iterate, refine
2. **Stable releases** → Aptoide first — independent distribution
3. **Further stores** → later, once fully proven & compliant

---

## 🔗 Useful Links

- **Hugging Face Org:** [huggingface.co/The-Edencore-Project](https://huggingface.co/The-Edencore-Project) *(coming soon)*
- **Seed-LLM (Chat MVP):** [github.com/The-Edencore-Project/Seed-LLM](https://github.com/The-Edencore-Project/Seed-LLM)
- **Edencore Mission:** Governed, predictable, transparent AI — aligned with human intent.

---

> *"Every Seed begins small. What matters is how it grows — and that it grows safely."* 🌱

