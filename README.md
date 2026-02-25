# AI Resume & Job Description Matcher

A lightweight AI-powered application that evaluates how well a resume matches a job description using Large Language Models (LLMs).

## Tech Stack
- Java (Spring Boot – API Orchestration)
- Python (FastAPI – AI/LLM Processing)
- JavaScript (Frontend)
- OpenAI GPT

## Architecture
Frontend → Java API → Python AI Service → LLM

## Features
- Resume–JD match scoring
- Skill gap identification
- AI-generated improvement suggestions
- Microservice-based AI integration

## How to Run

### 1. Start AI Service
```bash
cd python-ai
pip install -r requirements.txt
export OPENAI_API_KEY=your_key_here
uvicorn ai_service:app --reload