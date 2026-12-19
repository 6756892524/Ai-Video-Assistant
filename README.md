
<img width="1672" height="853" alt="Screenshot 2026-12-17 134016" src="https://github.com/user-attachments/assets/69697556-69ff-44b9-90bc-66eb1a07eefd" />

<img width="1506" height="713" alt="Screenshot 2026-12-17 135829" src="https://github.com/user-attachments/assets/60ef5883-ab3f-49be-895f-f14182f05193" />

<img width="1396" height="787" alt="Screenshot 2026-12-17 140300" src="https://github.com/user-attachments/assets/c9ea0aa8-1bcf-41a7-a619-7c53f08b1f47" />

<img width="1837" height="828" alt="Screenshot 2026-12-17 140333" src="https://github.com/user-attachments/assets/68e0bccf-af51-46c4-94e5-a17b960d78d4" />


# 🎥 AI Video Assistant | Multilingual Transcription, Meeting Intelligence & RAG

An AI-powered application that transforms YouTube videos and audio/video recordings into structured meeting insights. Supports multilingual transcription, LLM-based summarization, automated action item extraction, and conversational question answering using Retrieval-Augmented Generation (RAG).


## ✨ Key Features

- **Multi-Source Input:** Accepts YouTube URLs and audio/video file uploads.
- **Multilingual Transcription:** Uses OpenAI Whisper for English and Sarvam AI for Hindi and Hinglish transcription.
- **AI Summarization:** Generates concise, structured meeting summaries using Gemini AI.
- **Action Item Extraction:** Identifies tasks, owners, and deadlines.
- **Decision Extraction:** Captures key meeting decisions and outcomes.
- **Open Questions:** Extracts unresolved questions and follow-up points.
- **RAG-Based Conversational Q&A:** Enables context-aware interaction with meeting transcripts using LangChain and ChromaDB.
- **Report Export:** Downloads structured meeting reports in PDF and TXT formats.

## 🏗️ Architecture & Workflow

```text
YouTube URL / Audio / Video
           |
           ▼
     Audio Processing
           |
           ▼
   Multilingual Transcription
      /             \
   Whisper         Sarvam AI
   (English)      (Hindi/Hinglish)
      \             /
           ▼
        Transcript
           |
           ▼
      Gemini AI
           |
     ┌─────┼─────────┐
     ▼     ▼         ▼
  Summary Actions  Decisions &
          Items    Open Questions
           |
           ▼
    Text Chunking
           |
           ▼
 HuggingFace Embeddings
           |
           ▼
       ChromaDB
           |
           ▼
   LangChain LCEL
      RAG Pipeline
           |
           ▼
   Context-Aware Q&A
           |
           ▼
    Streamlit UI
           |
           ▼
       PDF / TXT
```

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Language | Python |
| Speech Recognition | OpenAI Whisper, Sarvam AI |
| LLM | Gemini AI |
| AI Orchestration | LangChain LCEL |
| Retrieval | RAG, Semantic Search |
| Vector Database | ChromaDB |
| Embeddings | HuggingFace Embeddings |
| Frontend & Deployment | Streamlit |
| Output | PDF, TXT |

## 🧠 RAG Implementation

The application implements a Retrieval-Augmented Generation pipeline to enable intelligent question answering over meeting transcripts.

1. Splits transcripts into smaller text chunks.
2. Generates embeddings using HuggingFace Embeddings.
3. Stores vector representations in ChromaDB.
4. Retrieves relevant context based on user queries.
5. Uses LangChain LCEL and Gemini AI to generate context-aware responses.

## 📂 Project Structure

```text
AI-Video-Assistant/
│
├── core/
│   ├── transcriber.py
│   ├── summarizer.py
│   ├── extractor.py
│   ├── vector_store.py
│   └── rag_engine.py
│
├── utils/
│   └── audio_processor.py
│
├── main.py
├── app.py
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/AI-Video-Assistant.git
cd AI-Video-Assistant
```

**2. Create and activate a virtual environment**

```bash
python -m venv venv
```

Windows:
```bash
venv\Scripts\activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Configure environment variables**

Create a `.env` file:

```env
MISTRAL_API_KEY=your_mistral_api_key
SARVAM_API_KEY=your_sarvam_api_key
```

**5. Run the application**

```bash
streamlit run app.py
```

## 🎯 Use Cases

- Meeting summarization and documentation.
- Lecture and educational video analysis.
- Automated task and follow-up tracking.
- Information retrieval from lengthy recordings.
- Multilingual meeting analysis.

## 🔮 Future Enhancements

- Speaker identification and diarization.
- Timestamp-based information retrieval.
- Persistent meeting history.
- Enhanced multilingual RAG capabilities.

## 👩‍💻 Author

**Pratiksha Kumari**

B.Tech | Computer Science and Engineering (Artificial Intelligence)

[GitHub Profile](https://github.com/6756892524)

---

⭐ If you find this project useful, consider giving it a star!
