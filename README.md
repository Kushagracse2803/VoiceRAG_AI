# 🎙️ VoiceRAG Engine: Ultra-Low Latency Conversational AI Agent

[![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Framework](https://img.shields.io/badge/framework-Streamlit-FF4B4B.svg)](https://streamlit.io/)
[![Inference Engine](https://img.shields.io/badge/Inference-Groq%20LPU-orange.svg)](https://groq.com/)
[![Voice Generation](https://img.shields.io/badge/Voice-ElevenLabs-black.svg)](https://elevenlabs.io/)

VoiceRAG Engine is a next-generation, production-grade Audio-to-Audio (A2A) conversational assistant. Traditional voice applications suffer from heavy 4–6 second delays caused by sequential disk operations and slow cloud APIs. This architecture breaks that bottleneck, delivering **sub-second, contextually accurate voice-first conversations** by combining in-memory audio buffering, Groq's high-speed inference, and ElevenLabs neural speech.

---

## 🏗️ Core Architecture & Data Flow

The pipeline operates completely in-memory to bypass slow Disk I/O operations:

$$\text{User Microphone} \xrightarrow{\text{Raw Bytes}} \textbf{Groq Whisper-v3} \xrightarrow{\text{Text Query}} \textbf{LangChain + ChromaDB} \xrightarrow{\text{Context Vector}} \textbf{Groq Llama-3} \xrightarrow{\text{Short Answer}} \textbf{ElevenLabs Stream} \xrightarrow{\text{Audio Out}}$$

1. **Audio Capture:** Raw microphone audio arrays are captured via a lightweight Streamlit interface.
2. **In-Memory Streaming:** Audio data is converted directly into an in-memory binary stream using `io.BytesIO()`, skipping storage hardware.
3. **Sub-Second STT:** Groq’s LPU processes the binary chunk through `whisper-large-v3` with negligible transcription latency.
4. **Context Retrieval (RAG):** LangChain performs a similarity search across vectorized PDF data stored in a local persistent Chroma DB instance.
5. **Ultra-Fast LLM Inference:** Llama-3-8b synthesizes a precise, ground-truth response based on the fetched document context.
6. **Neural Voice Synthesis:** The text tokens are piped straight into ElevenLabs' stream endpoint, rendering human-like audio inflections.

---

## 📂 Project Structure

```text
voice-ai-assistant/
│
├── .env                    # 🔑 API Keys (Groq, ElevenLabs) - [Git-Ignored]
├── .gitignore              # 🚫 Files to ignore in version control
├── README.md               # 📄 Project description, setup guide & architecture
├── requirements.txt        # 📦 Python project dependencies
│
├── app.py                  # 🚀 Main entry point - Streamlit User Interface
│
├── core/                   # 🧠 Core Business Logic (Decoupled Services)
│   ├── __init__.py
│   ├── stt_engine.py       # 🎙️ Groq Whisper transcription logic
│   ├── llm_chain.py        # 🤖 LangChain RAG & Llama-3 processing
│   └── tts_engine.py       # 🔊 ElevenLabs audio pipeline orchestration
│
├── data/                   # 🗄️ Knowledge Base
│   ├── source_docs/        # 📄 Source unstructured documents (PDFs)
│   └── chroma_db/          # 🪹 Persistent Vector Database Store
│
└── utils/                  # 🛠️ System Helper Utilities
    ├── __init__.py
    └── audio_helpers.py    # 🎛️ In-memory audio byte conversions

🛠️ Installation & Setup
1. Clone the Repository
Bash

git clone [https://github.com/yourusername/voicerag-engine.git](https://github.com/yourusername/voicerag-engine.git)
cd voicerag-engine

2. Install Dependencies
Bash
pip install -r requirements.txt

3. Configure Environment Variables
Create a .env file in the root directory and append your secure API access keys:

Code snippet
GROQ_API_KEY=your_groq_api_key_here
ELEVENLABS_API_KEY=your_elevenlabs_api_key_here

4. Run the Application
Bash
streamlit run app.py
🚀 Key Optimization Features
Zero Disk I/O Overhead: Uses runtime byte arrays instead of traditional .wav file serialization, removing heavy storage bottlenecks.

Decoupled Architecture: Built using clean SOLID principles where the speech layer, inference tier, and retrieval structure operate independently.

Hallucination Guardrails: Employs precise vector search distance constraints to anchor response contexts firmly into verifiable local resources.
