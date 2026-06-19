<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F0C29,100:7B2FF7&height=220&section=header&text=BizGen&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=AI-Powered%20Website%20Builder%20for%20Modern%20Small%20Businesses&descAlignY=58&descSize=18" width="100%"/>

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Coming_Soon-black?style=for-the-badge&logo=vercel)](#)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

[![Frontend](https://img.shields.io/badge/Frontend-Next.js-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![Backend](https://img.shields.io/badge/Backend-FastAPI-009688?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/)
[![Database](https://img.shields.io/badge/Database-SQLite-blue?style=for-the-badge&logo=sqlite)](#)

[![TypeScript](https://img.shields.io/badge/TypeScript-Ready-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![AI Powered](https://img.shields.io/badge/AI-OpenRouter-purple?style=flat-square)](#)
[![Firebase Auth](https://img.shields.io/badge/Auth-Firebase-orange?style=flat-square&logo=firebase)](#)
[![Tailwind CSS](https://img.shields.io/badge/UI-TailwindCSS-06B6D4?style=flat-square&logo=tailwindcss)](#)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](CONTRIBUTING.md)

</div>

---

# 📖 Overview

**BizGen** is a next-generation AI-powered SaaS platform that enables small businesses to generate, customize, and deploy professional websites within minutes.

Designed for salons, restaurants, gyms, consultants, agencies, clinics, and local businesses, BizGen combines powerful AI generation, real-time visual editing, intelligent branding, and autonomous AI chatbots into a single platform.

Instead of spending weeks designing websites, businesses can describe their brand and let AI generate a complete production-ready web presence.

---

# 🎯 Mission

> Empower every small business with enterprise-grade digital presence through intelligent AI automation.

---

# ✨ Key Features

| Feature                    | Description                                           |
| -------------------------- | ----------------------------------------------------- |
| 🚀 AI Website Generator    | Generate complete websites from business descriptions |
| 🎨 Visual Builder          | Drag-and-drop editor with real-time preview           |
| 🤖 AI Section Regeneration | Modify individual sections using natural language     |
| 💬 AI Sales Chatbot        | Autonomous assistant trained on website content       |
| 📱 Responsive Preview      | Desktop, Tablet, and Mobile simulators                |
| 🎯 Branding Studio         | Automated themes, colors, typography, and styling     |
| 📊 Analytics Dashboard     | Website metrics, visitors, projects, and leads        |
| 🔄 Real-Time Generation    | WebSocket-powered AI progress tracking                |
| 🌐 One-Click Publishing    | Deploy websites instantly                             |
| ⚡ SaaS Workspace           | Manage multiple websites from one dashboard           |

---

# ⚙️ Tech Stack

<div align="center">

| Layer            | Technology                      |
| ---------------- | -------------------------------- |
| Frontend         | Next.js 16 + React + TypeScript |
| Styling          | Tailwind CSS v4                 |
| UI Components    | Radix UI                        |
| Animations       | Framer Motion                   |
| State Management | Zustand                         |
| Backend          | FastAPI                         |
| Database         | SQLite + SQLAlchemy             |
| Authentication   | Firebase Auth                   |
| AI Engine        | OpenRouter LLMs                 |
| Real-Time        | WebSockets                      |
| Deployment       | Vercel / Netlify                |
| Automation       | Supervity Workflows             |

</div>

---

# 🏗️ Architecture

```text
Business Owner
       │
       ▼
  BizGen Dashboard
       │
       ▼
 AI Generation Studio
       │
 ┌─────┼──────────────┐
 ▼     ▼              ▼

Website AI      Branding AI     SEO AI
Generator       Enhancer        Optimizer

       │
       ▼

Visual Website Builder
       │
       ▼

FastAPI Backend
       │
 ┌─────┼─────────────┐
 ▼     ▼             ▼

Database   OpenRouter AI   Firebase Auth

       │
       ▼

Deployment Engine
(Vercel / Netlify)

       │
       ▼

Live Website + AI Chatbot
```

---

# 🚀 Core Platform Modules

| Module              | Description                   |
| -------------------- | ------------------------------ |
| AI Studio           | Website generation wizard     |
| Visual Builder      | Live editing environment      |
| Website Manager     | Project management dashboard  |
| AI Chatbot Engine   | Lead engagement assistant     |
| Analytics Dashboard | Traffic and lead monitoring   |
| Theme Studio        | Branding and design controls  |
| Deployment System   | Publish and hosting workflows |
| Automation Engine   | Supervity integrations        |

---

# 🤖 AI Capabilities

BizGen leverages advanced AI models to automate the entire website creation lifecycle.

### AI Website Generation

* Business Analysis
* Content Generation
* SEO Optimization
* Branding Suggestions
* Layout Selection
* CTA Creation

### AI Section Regeneration

Users can instruct AI to:

* Rewrite content
* Redesign layouts
* Improve conversions
* Change tone and messaging
* Generate new sections

### AI Sales Chatbot

The embedded chatbot can:

* Answer customer inquiries
* Explain services
* Capture leads
* Provide pricing information
* Schedule appointments
* Guide visitors through sales funnels

---

# 📊 Dashboard Features

### Website Analytics

* Live Websites
* Monthly Visitors
* Conversion Metrics
* Lead Captures
* AI Credit Usage

### Project Management

* Website Status
* Publish Controls
* Draft Management
* Quick Actions
* Deployment Tracking

---

# ⚡ Real-Time AI Generation Engine

BizGen includes a WebSocket-powered generation workflow:

```text
Branding
   ↓
Structure
   ↓
Content
   ↓
SEO
   ↓
Theme
   ↓
Deployment
   ↓
Complete
```

Users receive live progress updates and generation telemetry directly inside the dashboard.

---

# 📸 Screenshots

<img src="assets/dashboard.png" width="100%" />

<img src="assets/ai-studio.png" width="100%" />

<img src="assets/builder.png" width="100%" />

<img src="assets/chatbot.png" width="100%" />

> Add screenshots, walkthrough GIFs, or product demo videos here.

---

# 🚀 Quick Start

## Prerequisites

* Node.js 18+
* Python 3.10+
* npm
* Firebase Project
* OpenRouter API Key

---

## 1️⃣ Clone Repository

```bash
git clone <repository-url>
cd bizgen
```

---

## 2️⃣ Frontend Setup

```bash
cd frontend

npm install

npm run dev
```

Runs on:

```text
http://localhost:3001
```

---

## 3️⃣ Backend Setup

```bash
cd backend

python -m venv venv

source venv/bin/activate
# Windows:
# .\venv\Scripts\activate

pip install -r requirements.txt

uvicorn main:app --reload
```

Runs on:

```text
http://localhost:8001
```

---

## 4️⃣ Configure Environment Variables

### Frontend

```env
NEXT_PUBLIC_API_URL=
NEXT_PUBLIC_WS_URL=

NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
```

### Backend

```env
OPENROUTER_API_KEY=

DATABASE_URL=

FIREBASE_PROJECT_ID=

SUPERVITY_API_TOKEN=
SUPERVITY_WORKFLOW_ID=
SUPERVITY_SOURCE=
```

---

# 📁 Project Structure

```bash
bizgen/

├── frontend/
│   ├── app/
│   ├── components/
│   ├── hooks/
│   ├── lib/
│   └── styles/
│
├── backend/
│   ├── api/
│   ├── services/
│   ├── models/
│   ├── schemas/
│   ├── ai/
│   └── db/
│
└── docs/
```

---

# 🔌 API Overview

| Endpoint                 | Purpose                 |
| ------------------------- | ------------------------- |
| POST /auth/verify        | Verify Firebase user    |
| POST /ai/generate-site   | Generate website        |
| POST /chatbot/message    | AI chatbot conversation |
| PUT /sites/{id}          | Save draft              |
| POST /sites/{id}/publish | Publish website         |
| WS /ws/{client_id}       | Generation progress     |

---

# 🛣️ Roadmap

* [ ] AI Landing Page Optimization
* [ ] Multi-Page Website Generation
* [ ] AI Blog Generator
* [ ] Multi-Language Website Creation
* [ ] AI SEO Assistant
* [ ] White Label Platform
* [ ] Team Collaboration
* [ ] Built-in CRM
* [ ] Lead Analytics Dashboard
* [ ] AI Marketing Assistant

---

# 👥 Team

<div align="center">

| Member             | Role                                         |
| ------------------ | ---------------------------------------------- |
| **Saif Ur Rahman** | Founder, Full Stack Developer & AI Architect |

</div>

---

# 📚 Documentation

Comprehensive documentation is available inside the `docs/` directory.

* System Architecture
* API Documentation
* Database Design
* AI Workflow Design
* Deployment Guide
* Security Practices
* Development Guidelines
* Scaling Strategy

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7B2FF7,100:0F0C29&height=120&section=footer" width="100%"/>

### ⚡ Building the Future of AI-Powered Business Websites

Generate Faster • Design Smarter • Deploy Instantly

Built with ❤️ by Saif Ur Rahman

</div>
