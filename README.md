# 🤝 Mitra — AI Customer Support Dashboard

\<p align="center">   \<strong>Smarter Support. Faster Resolutions. Better Customer Experiences.\</strong> \</p>

\<p align="center">   An AI-powered customer support platform that transforms customer conversations into intelligent, actionable insights. \</p>

---

## 🌟 Overview

**Mitra** is an AI-powered customer support and troubleshooting platform designed to make customer service smarter, faster, and more efficient.

It combines an intelligent, context-aware AI support assistant with a real-time agent dashboard to help customers resolve issues through empathetic, step-by-step guidance while empowering support teams with meaningful insights.

Powered by knowledge-grounded AI, conversation intelligence, sentiment analysis, and automated case summarization, Mitra helps support agents understand customer needs, identify urgent issues, and recommend appropriate resolutions.

From understanding customer problems to preparing safe escalations, Mitra brings the entire support workflow into one intelligent workspace.

> **Our Vision:** Make customer support more human, intelligent, and efficient through AI.

## ✨ Key Features

- **🤖 AI-Powered Support Chat:** Provides empathetic, context-aware, step-by-step customer assistance.
- **📚 Knowledge-Grounded Responses:** Uses approved support articles and uploaded `.txt` and `.md` guides to generate reliable answers.
- **📊 Sentiment & Intent Analysis:** Identifies customer sentiment, intent, category, urgency, and key entities.
- **🚨 Severity Scoring:** Helps agents prioritize critical customer issues.
- **📝 Intelligent Case Summaries:** Generates conversation summaries, highlights missing information, and suggests next steps.
- **⚡ Real-Time Agent Dashboard:** Monitors customer conversations and dashboard events through WebSockets.
- **💡 AI-Generated Action Plans:** Recommends resolution strategies and safe escalation steps.
- **🎫 Ticket & Action Management:** Demonstrates ticket creation, refund requests, and discount actions.
- **🔐 Basic Data Redaction:** Detects common email, payment-card-like, password, and OTP patterns.
- **📱 Responsive Interface:** Provides a clean and accessible experience across different screen sizes.

## 🧠 AI & Prompt Engineering

Mitra uses the **Featherless AI API** through an OpenAI-compatible chat-completions interface.

Its AI workflow is designed around multiple specialized prompt instructions:

- **Assistant Persona:** Maintains an empathetic, concise, and customer-friendly communication style.
- **Knowledge Grounding:** Uses approved support information and conversation history to generate relevant answers.
- **Conversation Classification:** Identifies sentiment, intent, urgency, category, and relevant entities.
- **Case Summarization:** Converts lengthy conversations into structured and understandable summaries.
- **Action Planning:** Recommends safe, practical next steps while identifying missing information.
- **Safety Instructions:** Prevents requests for passwords, OTPs, and complete payment-card information.

When an external AI key is unavailable, Mitra uses local rule-based responses to keep the demo functional.

## 🛠️ Technology Stack

| Component         | Technologies                         |
| ----------------- | ------------------------------------ |
| Frontend          | React, Vite, CSS                     |
| Backend           | Python, FastAPI                      |
| Validation        | Pydantic                             |
| API Communication | HTTPX                                |
| Real-Time Updates | WebSockets                           |
| AI Integration    | Featherless AI API                   |
| AI Model          | Meta-Llama-3.1-8B-Instruct (default) |
| Icons             | Lucide React                         |

## 🔄 How Mitra Works

1. A customer submits a query through the AI support chat.
2. Mitra retrieves relevant information from its approved knowledge base.
3. The AI generates a context-aware response using conversation history.
4. The conversation is classified based on sentiment, intent, and urgency.
5. The agent dashboard receives live updates and displays case insights.
6. Mitra generates a case summary and suggested resolution plan.
7. Support agents can review and initiate simulated actions.

## ⚙️ Demo Status & Limitations

> **Note:** Mitra is currently a demonstration prototype.

- Chats, tickets, uploaded guides, and actions are stored in memory and reset when the backend restarts.
- Refunds and discounts are simulated and do not involve real financial transactions.
- External AI responses require a valid Featherless API key.
- Local rule-based responses are available when external AI is not configured.
- No production authentication, persistent database, or audit logging is currently implemented.

## 👨‍💻 Project Goal

Mitra aims to bridge the gap between traditional customer support and intelligent AI-driven assistance.

By combining conversational AI with real-time agent insights, the platform demonstrates how AI can help support teams reduce manual effort, understand customer concerns, and deliver better support experiences.

---

\<p align="center">
&#x20; ⭐ \<strong>Enjoying Mitra?\</strong>\<br/>
&#x20; If you find this project useful, consider giving the repository a star!
\</p>

\<p align="center">
&#x20; \<strong>Built with ❤️ using React, Python, FastAPI, and Featherless AI.\</strong>
\</p>
