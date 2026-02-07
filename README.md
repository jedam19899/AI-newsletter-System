# 🗞️ AI Newsletter System

An automated **AI-powered newsletter generation system** built with n8n that researches, writes, and delivers polished newsletters on any topic. Features multi-agent architecture with specialized Planning, Writing, and Editing agents.

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-orange)
![OpenRouter](https://img.shields.io/badge/OpenRouter-Multi--Model-purple)
![Tavily](https://img.shields.io/badge/Tavily-AI%20Search-blue)

---

## 🎯 What It Does

Set a topic and schedule, and the system automatically:

1. **Researches** current news and articles on your topic
2. **Plans** the newsletter structure with 3 focused sections  
3. **Writes** each section with proper citations
4. **Edits** everything into a cohesive, professional newsletter
5. **Delivers** the final draft to your inbox

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                        AI NEWSLETTER SYSTEM                                  │
└──────────────────────────────────────────────────────────────────────────────┘

┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Schedule   │ ──► │   Code      │ ──► │   Tavily    │
│  Trigger    │     │  (Topic     │     │  Initial    │
│             │     │   Rotation) │     │  Research   │
└─────────────┘     └─────────────┘     └─────────────┘
                                              │
                                              ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Structured │ ◄── │  Planning   │ ◄───│  Research   │
│  Output     │     │  Agent      │     │  Results    │
│  Parser     │     │  (GPT-5)    │     │             │
└─────────────┘     └─────────────┘     └─────────────┘
      │
      │ Outputs: Title + 3 Topic Areas
      ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Split Out  │ ──► │   Tavily    │ ──► │   Section   │
│  (Parallel) │     │   Deep      │     │   Writer    │
│             │     │   Research  │     │   Agent     │
└─────────────┘     └─────────────┘     └─────────────┘
                                              │
                         ┌────────────────────┘
                         ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Aggregate  │ ──► │   Editor    │ ──► │   Gmail     │
│  Sections   │     │   Agent     │     │   Draft     │
│             │     │  (GPT-5)    │     │             │
└─────────────┘     └─────────────┘     └─────────────┘
```

---

## 🤖 Agent Roles

| Agent | Model | Purpose |
|-------|-------|---------|
| **Planning Agent** | GPT-5-mini | Analyzes research, creates newsletter outline with 3 topics |
| **Section Writer** | GPT-5-mini | Writes individual sections with citations |
| **Editor Agent** | GPT-5 | Polishes, formats, ensures consistency, creates HTML output |

---

## ✨ Key Features

- **🔄 Topic Rotation** - Automatically cycles through different topics daily
- **📚 Real Citations** - All facts include verifiable, clickable source URLs
- **🎨 HTML Formatting** - Email-ready output with proper structure
- **⏰ Scheduled Delivery** - Set it and forget it automation
- **🔍 AI-Powered Research** - Uses Tavily for intelligent web search

---

## 📁 Repository Structure

```
ai-newsletter-system/
├── workflows/
│   └── AI Newsletter System.json   # Main n8n workflow
├── docs/
│   ├── architecture.md             # Detailed system design
│   └── screenshots/                # Workflow visuals
├── .env.example                    # Required credentials
└── README.md
```

---

## 🚀 Quick Start

### Prerequisites
- [n8n](https://n8n.io/) (Cloud or self-hosted)
- [Tavily API key](https://tavily.com) (free tier: 1,000 searches/month)
- [OpenRouter API key](https://openrouter.ai) (pay-per-use)
- Gmail account with OAuth2

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/jedam19899/ai-newsletter-system.git
   ```

2. **Import into n8n**
   - Open n8n → Workflows → Import from File
   - Select `workflows/AI Newsletter System.json`

3. **Configure credentials**
   - Add Tavily API key
   - Add OpenRouter API key
   - Connect Gmail OAuth2

4. **Set your topic**
   - Open the "Code" node
   - Edit the topics array with your preferred subjects

5. **Activate**
   - Toggle the workflow to Active
   - Wait for scheduled delivery!

---

## ⚙️ Configuration

### Changing Topics

Edit the Code node to customize your topic rotation:

```javascript
const topics = [
  "AI automation and workflow tools for business",
  "No-code low-code automation trends",
  "AI agents enterprise adoption",
  "Startup funding and VC news"
];
```

### Changing Schedule

Edit the Schedule Trigger node:
- Daily at 7am: `0 7 * * *`
- Weekly on Monday: `0 9 * * 1`
- Every weekday: `0 8 * * 1-5`

---

## 📊 Output Example

```
Subject: AI Automation Trends: Enterprise Adoption Accelerates

Preview: This week's developments in AI workflow tools and business automation...

<h2>Introduction</h2>
<p>This February 7, 2026 edition explores three key developments...</p>

<h2>Enterprise AI Adoption Hits New Milestone</h2>
<p>According to <a href="https://...">Gartner</a>, 65% of enterprises...</p>

<h2>No-Code Platforms Transform Development</h2>
<p>The rise of platforms like n8n and Make...</p>

<h2>Action Items for Business Leaders</h2>
<p>Based on this week's trends, consider...</p>

<h3>Sources</h3>
<ul>
  <li><a href="...">Forbes – AI Enterprise Report 2026</a></li>
  <li><a href="...">TechCrunch – No-Code Revolution</a></li>
</ul>
```

---

## 📄 License

MIT License - Feel free to use and modify for your own projects.

---

## 👤 Author

Built by **Jesse Dampare** as a demonstration of AI agent architecture and workflow automation.

[LinkedIn](https://www.linkedin.com/in/jesse-dampare-330866120) | [Email](mailto:damparejesse@gmail.com)
