# 🤝 MITRA — AI-Powered Customer Support Intelligence Platform

<p align="center">
  <img src="https://img.shields.io/badge/AI-Powered-8B5CF6?style=for-the-badge&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/React-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Featherless-AI-FFB347?style=for-the-badge" />
</p>

<p align="center">
  <strong>Smarter Support. Faster Resolutions. More Human Experiences.</strong>
</p>

<p align="center">
  An intelligent customer support ecosystem that transforms conversations into actionable insights, automates support workflows, and empowers agents with AI-driven decision-making.
</p>

<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-key-capabilities">Features</a> •
  <a href="#-system-architecture">Architecture</a> •
  <a href="#-technology-stack">Tech Stack</a> •
  <a href="#-getting-started">Installation</a>
</p>

---

## 🚀 Overview

**Mitra** is an AI-powered customer support and troubleshooting platform built to redefine how businesses interact with their customers.

Traditional customer support often involves repetitive queries, delayed resolutions, manual ticket handling, and disconnected workflows.

Mitra addresses these challenges through an intelligent combination of:

- Conversational AI
- Knowledge-grounded assistance
- Customer sentiment intelligence
- Automated case analysis
- Real-time agent monitoring
- AI-generated resolution strategies

It provides two connected experiences:

**For Customers:** An intelligent AI assistant that understands problems and delivers empathetic, contextual, step-by-step solutions.

**For Support Agents:** A centralized intelligence dashboard that transforms customer conversations into structured insights, urgency indicators, case summaries, and actionable recommendations.

> **Our Mission:** Turn every customer conversation into an opportunity for faster resolution, smarter decisions, and better experiences.

---

## ✨ Key Capabilities

### 🤖 1. Intelligent AI Support Assistant
- Context-aware conversational assistance.
- Empathetic and customer-friendly responses.
- Multi-turn conversation understanding.
- Step-by-step troubleshooting guidance.
- Conversation history awareness.

### 📚 2. Knowledge-Grounded AI
- Uses approved support documentation.
- Supports uploaded `.txt` and `.md` knowledge guides.
- Generates responses using relevant support information.
- Reduces unsupported or irrelevant AI answers.

### 🧠 3. Conversation Intelligence
Automatically analyzes conversations to identify:

| Intelligence | Purpose |
|---|---|
| Sentiment Analysis | Understands customer emotions |
| Intent Detection | Identifies what the customer needs |
| Urgency Detection | Recognizes time-sensitive problems |
| Category Classification | Groups related support issues |
| Entity Extraction | Identifies important conversation details |

### 🚨 4. Intelligent Severity Scoring
- Evaluates customer issue severity.
- Highlights potentially critical cases.
- Helps agents prioritize important conversations.
- Supports faster escalation decisions.

### 📝 5. AI-Powered Case Summarization
Transforms lengthy customer conversations into structured case insights:

- Problem description
- Customer concerns
- Key conversation details
- Missing information
- Recommended next steps

### 📡 6. Real-Time Agent Intelligence Dashboard
- Live conversation monitoring.
- WebSocket-powered dashboard updates.
- Customer sentiment visibility.
- Urgency and severity indicators.
- Centralized support activity monitoring.

### 💡 7. AI-Generated Action Plans
Mitra assists support agents by recommending:
- Troubleshooting procedures.
- Appropriate resolution strategies.
- Follow-up questions.
- Escalation recommendations.
- Safe customer support actions.

### 🎫 8. Support Workflow Simulation
Demonstrates common customer support operations:
- Ticket creation.
- Refund request handling.
- Discount action simulation.
- Agent-side action management.

### 🔐 9. Privacy-Aware Data Redaction
Detects common sensitive information patterns, including:
- Email addresses.
- Payment-card-like numbers.
- Password-related patterns.
- OTP-related patterns.

---

## 🖥️ Platform Experience

Mitra brings customer assistance and agent intelligence together in one connected ecosystem.

| Customer Experience | Agent Experience |
|---|---|
| AI-powered support chat | Real-time monitoring |
| Contextual troubleshooting | Sentiment analysis |
| Knowledge-based answers | Severity assessment |
| Conversational assistance | Intelligent case summaries |
| Guided problem resolution | AI-generated action plans |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Customer] --> B[React Support Interface]
    B --> C[FastAPI Backend]

    C --> D[Conversation Manager]
    D --> E[Knowledge Base]
    D --> F[AI Intelligence Engine]

    F --> G[Featherless AI API]
    F --> H[Rule-Based Fallback]

    C --> I[Sentiment & Intent Analysis]
    C --> J[Severity Scoring]
    C --> K[Case Summarization]

    I --> L[Agent Intelligence Dashboard]
    J --> L
    K --> L

    C --> M[WebSocket Events]
    M --> L

    L --> N[Agent Actions & Escalations]
```

---

## 🔄 How Mitra Works

```mermaid
flowchart LR
    A[Customer Query] --> B[Knowledge Retrieval]
    B --> C[AI Response Generation]
    C --> D[Conversation Analysis]
    D --> E[Sentiment & Intent]
    E --> F[Severity Assessment]
    F --> G[Case Summary]
    G --> H[Agent Dashboard]
    H --> I[Resolution / Escalation]
```

**The workflow:**

1. Customer submits a support query.
2. Mitra identifies relevant information from its knowledge base.
3. AI generates an empathetic and contextual response.
4. Conversation intelligence analyzes sentiment, intent, and urgency.
5. Severity scoring helps identify important cases.
6. The agent dashboard receives real-time updates.
7. AI generates case summaries and recommended actions.
8. Support agents review and initiate appropriate simulated operations.

---

## 🧠 AI & Prompt Engineering

Mitra integrates the **Featherless AI API** through an OpenAI-compatible chat-completions interface.

**Default Model:** `Meta-Llama-3.1-8B-Instruct`

The platform uses specialized prompt instructions for different AI responsibilities:

| AI Module | Responsibility |
|---|---|
| Support Assistant | Customer-facing conversations |
| Knowledge Grounding | Context-based answer generation |
| Conversation Classifier | Sentiment and intent detection |
| Case Summarizer | Structured case generation |
| Action Planner | Resolution recommendations |
| Safety Layer | Sensitive information protection |

**Fallback Intelligence:** When an external AI API key is unavailable, local rule-based responses keep the demonstration functional.

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, CSS |
| Backend | Python, FastAPI |
| Data Validation | Pydantic |
| API Communication | HTTPX |
| Real-Time Communication | WebSockets |
| AI Integration | Featherless AI |
| AI Model | Meta-Llama-3.1-8B-Instruct |
| Icons | Lucide React |

---

## ⚙️ Getting Started

### Prerequisites

- Python 3.10+
- Node.js and npm
- Featherless AI API key (optional for external AI functionality)

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd YOUR_PROJECT_FOLDER
```

### 2. Backend Setup

```bash
cd backend

python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the backend:

```bash
uvicorn main:app --reload
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend

npm install
npm run dev
```

### 4. Configure AI Integration

Create a `.env` file in the backend directory and configure your API key using the environment variable name expected by your application.

Example:

```env
FEATHERLESS_API_KEY=your_api_key
```

**Note:** Never commit API keys or other secrets to GitHub.

---

## 🔒 Demo Status & Current Limitations

Mitra is currently a functional demonstration prototype.

| Component | Current Status |
|---|---|
| AI Support Chat | Implemented |
| Knowledge Guide Upload | Implemented |
| Sentiment & Intent Analysis | Implemented |
| Severity Scoring | Implemented |
| Case Summarization | Implemented |
| WebSocket Dashboard Updates | Implemented |
| Ticket & Action Simulation | Demonstration |
| Persistent Database | Not implemented |
| Production Authentication | Not implemented |
| Audit Logging | Not implemented |

**Important limitations:**
- Application data is stored in memory and resets when the backend restarts.
- Refund and discount operations are simulated.
- External AI functionality requires a valid API key.
- Rule-based fallback responses are available.
- Production-grade authentication and persistent storage are not yet included.

---

## 🔮 Future Roadmap

Mitra has the potential to evolve into a complete AI customer experience management platform.

- [ ] Persistent database integration.
- [ ] Secure agent authentication and role-based access.
- [ ] Multilingual customer support.
- [ ] Voice-based AI support assistant.
- [ ] Advanced analytics and performance reports.
- [ ] CRM and third-party ticketing integrations.
- [ ] Human-in-the-loop AI approval workflows.
- [ ] Advanced customer behavior and satisfaction analytics.

---

## 🎯 Project Impact

Mitra demonstrates how modern AI can improve customer support operations by connecting conversational intelligence with actionable agent insights.

**Key objectives:**

- Reduce repetitive manual support work.
- Improve customer query understanding.
- Identify urgent issues more efficiently.
- Generate structured and actionable case information.
- Support better human-agent decision-making.
- Deliver more consistent customer experiences.

---
## 👨‍💻 Authors & Contributors

### 🚀 Mohammad Jubaid
**Role: Frontend Developer**

- Designed and developed the frontend of Mitra.
- Built the user interface using React and Vite.
- Developed responsive layouts and UI components.
- Worked on styling, dashboard design, and user experience.
- Integrated frontend components with backend APIs.

**Profiles:**
- [GitHub](https://github.com/mohammadjubaid76-collab)

### ⚙️ Tanya Garg
**Role: Backend Developer**

- Developed the backend using Python and FastAPI.
- Implemented API endpoints and backend logic.
- Worked on AI integration using Featherless AI.
- Implemented WebSocket-based real-time communication.
- Worked on conversation processing and support workflows.

**Profiles:**
-[GitHub](https://github.com/Tanya-garg10)

---

<p align="center">
  <strong>🤝 Built with ❤️ by Mohammad Jubaid & Tanya Garg</strong>
</p>

<p align="center">
  <i>Combining intelligent AI with seamless user experiences.</i>
</p>

## 👨‍💻 Built With

<p align="center">
  <strong>React • Python • FastAPI • Featherless AI • WebSockets</strong>
</p>

<p align="center">
  Built with ❤️ to make customer support smarter and more human.
</p>

<p align="center">
  ⭐ If you find Mitra interesting, consider giving this repository a star!
</p>
