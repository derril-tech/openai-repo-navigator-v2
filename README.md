# 🔍 RepoNavigator

**Powered by OpenAI GPT-4.1 + GitHub REST API**

🌐 **[View Live Application](https://openai-repo-navigator.vercel.app)**

> **Turn any GitHub repository into an intelligent, interactive conversation.** Paste a repo URL, ask questions like _"Where is auth handled?"_ or _"How does the routing work?"_ and get comprehensive answers with source files—in seconds. ⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Next.js](https://img.shields.io/badge/Next.js-16-black.svg)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB.svg)](https://react.dev/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4.1--mini-green.svg)](https://openai.com/)
[![Railway](https://img.shields.io/badge/Deploy-Railway-blueviolet.svg)](https://railway.app/)

---

## ✨ What It Does

RepoNavigator is an AI-powered code exploration platform that uses **OpenAI GPT-4.1-mini** with intelligent tool calling to:

1. **Navigate Repositories** — Explore file structures, understand project organization
2. **Read & Analyze Code** — Deep-dive into any file with intelligent context
3. **Search Patterns** — Find specific implementations, functions, or patterns
4. **Generate Insights** — Get comprehensive explanations with source references

All in a single, beautiful interface with no page reloads—just elegant state transitions.

---

## 🎯 Core Features

### 🤖 **AI-Powered Analysis**
- **Real OpenAI Integration** — GPT-4.1-mini for intelligent, contextual responses
- **Strategic Tool Calling** — AI decides when to list files, read content, or search
- **Smart Source Tracking** — Every answer cites specific file paths
- **Follow-up Suggestions** — 3 contextual questions after each response

### 📊 **Rich Interface**
- **Interactive File Tree** — Lazy-loaded, expandable directory browser
- **Code Search** — Search code patterns across the repository
- **Syntax Highlighting** — Beautiful code blocks with theme support
- **Streaming Responses** — Text appears smoothly in real-time

### 🎨 **Modern UI/UX**
- **Single-Page Architecture** — Smooth state-driven transitions
- **Dark/Light Mode** — Beautiful themes with system preference support
- **Mobile-First** — Responsive design with bottom navigation
- **Video Backgrounds** — Immersive hero section with theme-aware videos

### 📱 **Full Feature Set (22 Features)**

| Feature | Description |
|---------|-------------|
| 🔍 **Natural Language Queries** | Ask questions about any codebase in plain English |
| 📁 **Interactive File Tree** | Expandable directory browser with file icons |
| 🎙️ **Voice Input** | Ask questions using your microphone |
| 💬 **Suggested Follow-ups** | AI generates 3 relevant next questions |
| 📝 **Markdown Rendering** | Rich text with syntax-highlighted code blocks |
| 📊 **Repository Stats** | Stars, forks, languages at a glance |
| ⚡ **Streaming Responses** | Text appears character-by-character |
| 📋 **Copy to Clipboard** | One-click copy for responses and code |
| ⌨️ **Keyboard Shortcuts** | Power user shortcuts (Ctrl+Enter, etc.) |
| 📤 **Export Conversation** | Download chat as Markdown file |
| 🔗 **Shareable Links** | Generate unique URLs for conversations |
| 🔍 **Smart Code Search** | Search code across the repository |
| 📈 **Analytics Dashboard** | Real-time usage statistics |
| 🔄 **Typing Indicator** | Context-aware progress messages |
| 🌙 **Theme Toggle** | Light/Dark mode with persistence |
| 📱 **Mobile Navigation** | Hamburger menu + bottom nav |
| 🎬 **Video Backgrounds** | Theme-aware hero videos |
| 🔐 **Service Health** | Real-time connectivity status |
| ⚙️ **Detailed Health Check** | Latency and service monitoring |
| 🗄️ **Conversation History** | Persistent chat storage |
| 🎯 **Quick Questions** | Sample questions to get started |
| 💾 **Redis Caching** | Fast responses with intelligent cache |

---

## 🏗️ Tech Stack

### **Frontend** ⚛️
| Technology | Purpose |
|------------|---------|
| **Next.js 16** | React 19.2 with App Router |
| **TypeScript** | Type-safe development |
| **Tailwind CSS** | Utility-first styling |
| **shadcn/ui** | Beautiful component library |
| **Radix UI** | Accessible primitives |
| **Lucide Icons** | Modern icon set |

### **Backend** 🐍
| Technology | Purpose |
|------------|---------|
| **FastAPI** | High-performance Python API |
| **OpenAI SDK** | GPT-4.1-mini with function calling |
| **GitHub REST API** | Repository browsing & search |
| **Pydantic v2** | Data validation |
| **httpx** | Async HTTP client |

### **Data & Cache** 💾
| Technology | Purpose |
|------------|---------|
| **Supabase** | PostgreSQL persistence |
| **Upstash Redis** | Job queue & caching |

### **Deployment** 🚀
| Platform | Service |
|----------|---------|
| **Vercel** | Frontend hosting |
| **Railway** | Backend API |

---

## 🔄 How It Works

```
┌─────────────────────────────────────────────────────────────┐
│                    USER INPUT                               │
│            Repository URL + Question                        │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│              OPENAI GPT-4.1-MINI                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  list_files  │  │   get_file   │  │ search_code  │      │
│  │  (Structure) │  │   (Content)  │  │  (Patterns)  │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│                                                             │
│         AI orchestrates tools based on question             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                       OUTPUT                                │
│  • Comprehensive answer with markdown formatting            │
│  • Source file citations (clickable links)                  │
│  • 3 suggested follow-up questions                          │
│  • Related files sidebar                                    │
└─────────────────────────────────────────────────────────────┘
```

---

## 📖 User Guide

### Getting Started

1. **Enter Repository URL** — Paste any public GitHub repo URL
2. **Ask a Question** — e.g., "How does authentication work?"
3. **Explore Results** — Click sources, use follow-up suggestions
4. **Go Deeper** — Browse file tree, search code, ask more questions

### Understanding Your Results

| Section | What It Shows |
|---------|---------------|
| **Answer** | Comprehensive explanation with markdown formatting |
| **Sources** | Files the AI analyzed to generate the answer |
| **Follow-ups** | 3 suggested questions to explore further |
| **File Tree** | Interactive repository browser |
| **Code Search** | Find patterns across the codebase |

### Pro Tips

- **Be specific** — "How does user authentication work?" > "How does this work?"
- **Use follow-ups** — They're designed to help you explore deeper
- **Browse the file tree** — Click any file to ask about it
- **Use keyboard shortcuts** — `Ctrl+Enter` to send, `Ctrl+K` to focus input
- **Export your session** — Download the conversation for later reference

---

## 🎨 Customization

### Theme Options
- ☀️ **Light Mode** — Clean, professional interface
- 🌙 **Dark Mode** — Easy on the eyes, with dark video background
- 🖥️ **System** — Follows OS preference

### Keyboard Shortcuts
- `Ctrl/Cmd + Enter` — Send message
- `Ctrl/Cmd + K` — Focus input
- `Ctrl/Cmd + /` — Show shortcuts
- `Escape` — Clear input

---

## 📊 Performance

| Metric | Value |
|--------|-------|
| Analysis Time | ~5-15 seconds |
| Frontend Bundle | Optimized |
| Mobile Ready | ✅ Full support |
| Voice Input | ✅ Web Speech API |
| Offline Support | ❌ Requires connection |

---

## 🛡️ Security

- ✅ No code stored permanently (analysis is ephemeral)
- ✅ API rate limiting (10 requests/minute)
- ✅ CORS protection for API endpoints
- ✅ Environment variables for all secrets
- ✅ Input sanitization and validation
- ✅ GitHub token optional (uses public API limits)

---

## 👨‍💻 Creator

**Derril Filemon**

This project demonstrates proficiency in:
- 🤖 **AI/ML Integration** — OpenAI GPT-4.1 with intelligent tool calling
- ⚛️ **Modern React** — Next.js 16, React 19.2, App Router, Server Components
- 🐍 **Python Backend** — FastAPI, async/await, Pydantic, HTTPX
- 🎨 **UI/UX Design** — Responsive design, animations, accessibility (WCAG AA)
- ☁️ **Cloud Architecture** — Supabase, Redis, Railway, Vercel
- 🔧 **DevOps** — CI/CD, environment management, health monitoring

---

## 🙏 Acknowledgments

- **[OpenAI](https://openai.com/)** — GPT-4.1-mini API
- **[GitHub](https://github.com/)** — REST API for repository access
- **[Supabase](https://supabase.com/)** — Database & persistence
- **[Upstash](https://upstash.com/)** — Redis caching
- **[Railway](https://railway.app/)** — Backend deployment
- **[Vercel](https://vercel.com/)** — Frontend hosting
- **[shadcn/ui](https://ui.shadcn.com/)** — Beautiful components
- **[Radix UI](https://radix-ui.com/)** — Accessible primitives

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">


[Live Demo](https://openai-repo-navigator.vercel.app) 

Made with ❤️ and ☕ by [Derril Filemon](https://github.com/derril-tech)

</div>
