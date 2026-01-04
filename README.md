# Compass-AI

🧭 **Compass AI** is an AI-powered career guidance application designed to help beginners and college students discover IT career paths without confusion or pressure.

> "Start your personalized career path in just a few clicks."

---

## 🚀 What is Compass AI?

Compass AI helps users gain clarity about IT careers by routing them through a short, intent-based flow instead of overwhelming them with generic advice.

It delivers **personalized guidance** based on:
- Career path preference (Coding / Non-Coding)
- Experience level (Beginner / Intermediate / Curious)
- Available time and intent

The focus is **direction first, not noise**.

---

## 💡 Why I Built This

I’m a student, and I noticed a common belief among my peers:

> “You can only get an IT job if you master coding.”

Because of this mindset, many students:
- Don’t know where to start
- Feel discouraged if they’re not good at coding
- Are unaware of non-coding or hybrid IT roles

Compass AI was built to challenge this belief and show that **IT has multiple valid entry paths**.

---

## 🧠 Core Features

- Intent-based career routing  
- AI-powered reasoning (agent-driven)  
- RAG-backed responses to avoid generic advice  
- Simple question flow for beginners  
- Clean, minimal, AI-first UI  

---

## 🧑‍💻 Developer View

### 🎨 Frontend
- Built using **HTML and CSS**
- UI created through **AI-assisted (vibe) coding with Claude**
- Focused on clarity, minimalism, and fast iteration
- Collects user inputs and triggers backend requests

### 🔁 Frontend → Backend Communication
- User inputs are sent as a **POST request**
- Requests are sent to an **n8n Webhook URL**
- Communication is stateless and event-driven

### ⚙️ Backend (n8n)
- **Webhook node** receives incoming requests
- Inputs are validated and structured inside the workflow
- Data is forwarded to an AI Agent for reasoning

### 🤖 AI Agent + RAG Architecture
- **AI Agent** handles intent understanding and decision-making
- **RAG Agent (Google Gemini RAG)** provides grounded, domain-specific knowledge
- **n8n** orchestrates communication between components

### 🔄 Request–Response Flow
1. Frontend sends POST request  
2. n8n Webhook receives input  
3. AI Agent processes intent  
4. RAG Agent retrieves relevant data  
5. AI Agent generates final response  
6. Response is returned to the frontend  

### 🧠 Architecture Principles
- Intent-based routing over keyword matching
- Grounded responses to reduce hallucinations
- Modular design for easy iteration and extension

Compass AI is structured as a **small, agent-based AI system**, not a static chatbot.

---

## ⚙️ Tech Stack (Conceptual)

- Frontend: HTML, CSS  
- AI Reasoning: Claude  
- Orchestration: n8n  
- Knowledge Layer: Google Gemini RAG  

---

## 🧑‍💻 About the Builder

Built by **Buvanesh** — a student and AI automation builder exploring:
- AI agents
- Workflow orchestration
- No-code / low-code AI systems

---
