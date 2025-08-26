# YouTube RAG API 🎥🤖

A FastAPI-based REST API that creates Retrieval-Augmented Generation (RAG) systems from YouTube videos. Upload a YouTube URL, ask questions about the video content, and get intelligent responses based on the video's transcript.

### [API LINK](https://youtube-rag-api.gentleground-01910a49.westus2.azurecontainerapps.io)

## ✨ Features

- 🎯 **Create RAG sessions** from any YouTube video with transcripts
- 💬 **Conversational AI** with memory - ask follow-up questions
- 🔍 **Semantic search** through video transcripts using FAISS vector store
- 🧠 **Azure OpenAI integration** for intelligent responses
- 📱 **REST API** with FastAPI and automatic OpenAPI documentation
- 🐳 **Docker support** for easy deployment
- ☁️ **Azure-ready** deployment configuration


## 🏗️ Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   YouTube URL   │───▶│  Transcript API  │───▶│ Text Splitting  │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                                         │
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   User Query    │───▶│   FAISS Vector   │◀───│   Embeddings    │
└─────────────────┘    │      Store       │    └─────────────────┘
         │              └──────────────────┘              │
         │                        │                       │
         ▼                        ▼                       ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│  Azure OpenAI   │◀───│   RAG Pipeline   │───▶│ Memory Context  │
│   (GPT Model)   │    │   (LangChain)    │    │ (Conversation)  │
└─────────────────┘    └──────────────────┘    └─────────────────┘
         │
         ▼
┌─────────────────┐
│   Response      │
└─────────────────┘

- [LangChai
