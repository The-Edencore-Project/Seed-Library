# 🌱 Seed-Library — 100 Model Types Reference
 
Here we go — 100 categories, organised clearly, with a short description and at least one recommended lightweight model for each. Copy this into a file called  MODELS.md  in your repo! 😊
 
 
 
# 📖 Seed-Library — 100 AI Model Types
 
A comprehensive reference of small, specialised, local‑friendly AI model categories — all under the Edencore governance framework.
 
Principle: Every model output is a proposal. Edencore validates. Your code decides. 🛡️
 
 
 
# 🗣️ SECTION 1 — Text, Conversation & Content (1–20)
 
# Category What it does Recommended Tiny/Local-Friendly Models 
1 General Chat SLM Natural conversation, questions, help Qwen2-0.5B-Instruct, SmolLM-1.7B, Phi-3-mini-4K-Instruct 
2 Instruction-Following Execute clear multi-step commands Gemma-2B-IT, Llama-3.2-1B-Instruct 
3 Roleplay/Persona Maintain consistent character voice TinyLlama-1.1B-Chat-v1.0, Qwen2-0.5B-Instruct 
4 Summarisation Condense long text to key points DistilBART-CNN-12-6, Flan-T5-small 
5 Paraphrasing/Rewriting Change tone, clarity, or style T5-small, Qwen2-0.5B-Instruct 
6 Short Story Generation Creative narratives, fiction Mistral-Nemo-128k-instruct (Q4), Gemma-2B-IT 
7 Poetry & Verse Rhythm, meter, creative language Qwen2-1.5B-Instruct, TinyLlama-1.1B 
8 Conversation Memory Recall earlier parts of a chat BGE-small + retrieval system (hybrid, not pure LLM) 
9 FAQ Assistant Answer from a fixed knowledge base DistilGPT2 fine-tuned, BGE-small + Qwen2-0.5B 
10 Multi-Language Chat Communicate across many languages Aya-23-350M, Qwen2-0.5B, Gemma-2B 
11 Email & Message Drafting Write clear, polite communications Flan-T5-small, Qwen2-0.5B-Instruct 
12 Outline & Structure Turn ideas into organised lists/plans T5-small, Phi-2 
13 Tone Adjustment Make text friendlier, firmer, simpler Qwen2-0.5B-Instruct, SmolLM-360M 
14 Dialogue Writing Natural back-and-forth conversation TinyLlama-1.1B-Chat, Qwen2-0.5B 
15 Headline & Title Create clear, catchy titles DistilGPT2, T5-small 
16 Slogan & Tagline Short memorable phrases SmolLM-135M, Qwen2-0.5B-Instruct 
17 Markdown & Formatting Plain text → nicely formatted document StarCoder2-3B, Qwen2-Code-1.5B 
18 Proofreading Spot & suggest corrections Qwen2-0.5B-Instruct, Flan-T5-small 
19 Meeting Notes Turn transcripts into concise notes DistilBART, T5-large (quantised) 
20 Biography/Profile Summarise people/entities from facts Qwen2-0.5B-Instruct, Llama-3.2-1B 
 
 
 
# 🧑‍💻 SECTION 2 — Coding, Development & Technical (21–40)
 
# Category What it does Recommended Tiny/Local-Friendly Models 
21 General Code Generation Write code from natural language DeepSeek-Coder-1.3B-Code, StarCoder2-3B 
22 Dart/Flutter Assistant Flutter widgets, layout, best practices DeepSeek-Coder-1.3B (fine-tune with Dart corpus) 
23 Code Explanation Explain what code does, simply CodeLlama-7B-CodeInstruct (Q4), Qwen2-Code-1.5B 
24 Code Completion Auto-complete lines & function bodies StarCoder2-3B, CodeLlama-7B 
25 Bug Detection Spot common errors & anti-patterns DeepSeek-Coder-1.3B, CodeLlama-Python-Dev 
26 Code Refactoring Suggest cleaner, more efficient structure Qwen2-Code-1.5B, DeepSeek-Coder-Lite 
27 Documentation Generator Write comments, docstrings & READMEs StarCoder2-3B, DeepSeek-Coder-1.3B 
28 Regex Builder Generate & explain regular expressions Qwen2-0.5B-Instruct (specialist fine-tune) 
29 Git & Commit Helper Write clear commit messages DeepSeek-Coder-1.3B, StarCoder2-3B 
30 API Integration Helper Explain endpoints & usage patterns Qwen2-Code-1.5B, DeepSeek-Coder-1.3B 
31 Error Message Decoder Explain technical errors in plain language Qwen2-0.5B-Instruct, Flan-T5-small 
32 Test Case Generator Suggest unit/integration tests DeepSeek-Coder-1.3B, CodeLlama-7B 
33 SQL & Database Helper Write & explain database queries DeepSeek-Coder-1.3B, StarCoder2-3B 
34 JSON/XML Builder Generate structured data formats Llama-3.2-1B-Instruct, FunctionGemma-270M 
35 Shell/Command Assistant Terminal commands & scripts DeepSeek-Coder-1.3B, Qwen2-Code-1.5B 
36 Algorithm Explainer How & why code works CodeLlama-7B-CodeInstruct, Qwen2-1.5B 
37 Design Pattern Suggestions Best practice architecture ideas DeepSeek-Coder-1.3B, Qwen2-Code-1.5B 
38 Dependency & Setup Guide Explain installation & configuration Qwen2-0.5B-Instruct, Flan-T5-small 
39 Code Review Assistant Gentle improvement suggestions DeepSeek-Coder-1.3B, StarCoder2-3B 
40 Security Scanner (Basic) Flag obvious risky patterns CodeLlama-Security (quantised), rule-based + SLM 
 
 
 
# 🎮 SECTION 3 — Gaming, NPCs & World Building (41–60)
 
# Category What it does Recommended Tiny/Local-Friendly Models 
41 NPC Dialogue Character speech & responses TinyLlama-1.1B-Chat, Qwen2-0.5B-Instruct 
42 NPC Personality Consistent traits & speaking style SmolLM-360M, Phi-3-mini 
43 NPC Behaviour Planner  move → speak → wait  structured actions FunctionGemma-270M, Llama-3.2-1B-Instruct 
44 Lore & History Generator World background, legends, facts Qwen2-0.5B-Instruct, TinyLlama-1.1B 
45 Quest Generator Objectives, rewards, story beats Mistral-7B-Instruct-v0.3 (Q4), Qwen2-1.5B 
46 Item & Loot Descriptions Weapons, tools, artefacts flavour text DistilGPT2, Qwen2-0.5B-Instruct 
47 Place & Location Descriptions Rooms, landscapes, settlements Qwen2-0.5B-Instruct, TinyLlama-1.1B 
48 Procedural Dialogue Variation Don't repeat identical lines SmolLM-135M, Phi-2 
49 Hint & Puzzle System Gentle guidance without spoilers Flan-T5-small, Qwen2-0.5B-Instruct 
50 Faction & Relationship Group dynamics, reputations, opinions Qwen2-0.5B-Instruct, Llama-3.2-1B 
51 Name Generator Characters, places, items — thematic SmolLM-135M, Qwen2-0.5B-Instruct 
52 Backstory Creator Character history & motivation Qwen2-1.5B-Instruct, Mistral-Nemo (Q4) 
53 Crowd Reactions Multiple NPCs responding to events SmolLM-360M, Phi-3-mini 
54 Weather & Atmosphere Environmental descriptions & mood Qwen2-0.5B-Instruct, TinyLlama-1.1B 
55 Journal & Diary Entries In-world logs & notes Qwen2-0.5B-Instruct, DistilGPT2 
56 Relationship Dynamics How characters feel about each other Llama-3.2-1B, SmolLM-360M 
57 Shopkeeper & Trading Pricing, haggling, inventory talk TinyLlama-1.1B-Chat, Qwen2-0.5B 
58 Random Event Generator Unexpected occurrences & encounters Qwen2-0.5B-Instruct, Phi-3-mini 
59 Dream & Vision Text Mysterious, poetic foreshadowing Qwen2-1.5B-Instruct, Mistral-Nemo (Q4) 
60 Goal & Objective Refinement Turn vague ideas into clear tasks FunctionGemma-270M, Llama-3.2-1B 
 
 
 
# 🖼️ SECTION 4 — Interface, Control & Structure (61–75)
 
# Category What it does Recommended Tiny/Local-Friendly Models 
61 Structured JSON Output Clean machine-readable responses FunctionGemma-270M, Llama-3.2-1B-Instruct 
62 UI Intent Parser "Open settings" →  {screen: "settings"}  SmolLM-360M fine-tuned, DistilBERT + tiny SLM 
63 Command Translator Natural language → app actions Qwen2-0.5B-Instruct (structured mode) 
64 Form Guidance Explain errors, gently correct input BGE-small + templates, Qwen2-0.5B-Instruct 
65 Theme & Style Controller "Make it calm" →  {theme: "soft"}  FunctionGemma-270M, SmolLM-135M 
66 Workflow Assistant Step-by-step process guidance Flan-T5-small, Qwen2-0.5B-Instruct 
67 Search Query Rewriter Improve user search terms automatically T5-small, Qwen2-0.5B-Instruct 
68 Menu Suggestions Predict what the user might want next SmolLM-360M, Phi-3-mini 
69 Accessibility Helper Simplify language, clarify complex terms Flan-T5-small, Qwen2-0.5B-Instruct 
70 Notification Summariser Brief, non-intrusive updates DistilBART, SmolLM-135M 
71 Form Auto-Completer Smart field suggestions T5-small, Qwen2-0.5B-Instruct 
72 Layout Description Explain screen structure for screen readers Qwen2-0.5B-Instruct, Flan-T5-small 
73 Undo/Redo Context Explain what will be undone SmolLM-135M, Phi-2 
74 Onboarding Guide First-time user walkthrough text Qwen2-0.5B-Instruct, Flan-T5-small 
75 Preference Learner "You usually prefer dark mode" suggestions Rule-based + embeddings, SmolLM-360M 
 
 
 
# 🔍 SECTION 5 — Understanding, Search & Memory (76–85)
 
# Category What it does Recommended Tiny/Local-Friendly Models 
76 Text Embeddings Words → searchable numerical vectors BGE-small-en-v1.5, all-MiniLM-L6-v2, Snowflake-Arctic-Embed 
77 Text Classification Label: safe/unsafe, topic, sentiment DistilBERT, TinyBERT, Albert-base-v2 
78 Intent Detection Classify what the user wants to do DistilBERT fine-tuned, BGE-M3 
79 Named Entity Recognition Extract names, places, dates, numbers BERT-tiny, DistilBERT-NER 
80 Keyword Extraction List most important terms BGE-small + RAKE algorithm 
81 Sentiment Analysis Positive / negative / neutral / confused DistilBERT-SST-2, TinyBERT 
82 Semantic Search Find by meaning, not exact words BGE-small-en-v1.5, all-MiniLM-L6-v2 
83 Document Reranking Order results by relevance BGE-reranker-small, CrossEncoder-tiny 
84 Question Answering "What is X?" → find answer in provided text DistilBERT-cased-squad, MiniLM-L6 
85 Duplicate Detection Spot near-identical text entries Embedding similarity comparison 
 
 
 
# 🌍 SECTION 6 — Language, Accessibility & Utility (86–94)
 
# Category What it does Recommended Tiny/Local-Friendly Models 
86 Offline Translation Translate between languages locally Opus-MT (Helsinki-NLP), NLLB-200-300M 
87 Text Simplification Complex → plain language Flan-T5-small, Qwen2-0.5B-Instruct 
88 Key Points Extraction "What are the 3 main ideas?" DistilBART, T5-small 
89 Grammar & Readability Improve clarity & flow Qwen2-0.5B-Instruct, Flan-T5-small 
90 Outline Generator Structure notes & documents T5-small, Qwen2-0.5B-Instruct 
91 Acronym & Jargon Explainer Translate technical language Qwen2-0.5B-Instruct, Flan-T5-small 
92 Language Identification Detect what language text is in FastText-LID, tiny classifiers 
93 Reading Level Adjustment Match text to reading ability T5-small, Qwen2-0.5B-Instruct 
94 Speech-to-Text (Light) Transcribe short audio clips Whisper-tiny / Whisper-base 
 
 
 
# 🛡️ SECTION 7 — Safety, Governance & Edencore Core (95–100)
 
# Category What it does Recommended Tiny/Local-Friendly Models 
95 Input Safety Filter Block harmful/inappropriate prompts Llama-Guard-2-8B (Q4), DistilBERT-toxic-comments 
96 Output Safety Review Validate responses before showing user Llama-Guard-2, tinyBERT classifiers 
97 Hallucination Detector Flag uncertain/factual claims Embedding similarity + fact-check DB, LLM-Judge (small) 
98 Consistency Checker New info doesn't contradict known facts Embedding comparison, BGE-small 
99 PII & Privacy Redaction Remove emails, numbers, IDs automatically Presidio-analyzer + tiny NER model 
100 Response Auditor Log & explain why a response was allowed/blocked Rule-based + tiny classification model 
 
 
 
# 📝 Notes
 
- GGUF = the efficient file format that makes most of these runnable on everyday devices
- Quantisation = 4-bit / Q4_K_M versions = best balance of size vs quality for Matepad
- Not all 100 are LLMs — some are embeddings, classifiers, or hybrid systems. That's intentional — Edencore governs all AI components, not just language models
- Links coming next — I can follow up with direct Hugging Face URLs for any category you want to explore first
 
"Every Seed has a purpose. Every model has a guardrail." 🌱🛡️
 
 
 
Shall I now create a companion file with direct Hugging Face download links for each category you're interested in? Just say which section or 🚦 and I'll build it! 😊