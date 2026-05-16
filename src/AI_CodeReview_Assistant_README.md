# 🔍 AI Code Review Assistant

[![.NET](https://img.shields.io/badge/.NET_8-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![React](https://img.shields.io/badge/React_18-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=for-the-badge&logo=openai&logoColor=white)](https://openai.com/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)

An AI-powered web application that performs intelligent code reviews — identifying bugs, security vulnerabilities, performance bottlenecks, and best practice violations. Paste your code, select the language, and get structured, actionable feedback in seconds.

> **Works without an API key!** A built-in demo mode returns realistic review results so you can explore the full UI immediately.

![Demo](https://via.placeholder.com/900x500/0d1117/58a6ff?text=AI+Code+Review+Assistant+Demo)

---

## ✨ Features

| Feature | Description |
|---|---|
| **AI-Powered Analysis** | Leverages OpenAI GPT models to analyze code for real-world issues |
| **Multi-Language Support** | C#, JavaScript, TypeScript, Python, Java |
| **Severity Classification** | Issues categorized as Critical, Warning, or Info |
| **Category Tagging** | Bug, Security, Performance, Best Practice labels |
| **Quality Score** | Overall code quality score (0–100) with visual ring chart |
| **Line References** | Each issue pinpoints the exact line(s) in your code |
| **Review History** | Browse past reviews stored locally in the browser |
| **Demo Mode** | Fully functional without an OpenAI API key |
| **Dark Theme** | Beautiful developer-focused dark interface |
| **Responsive Design** | Works on desktop, tablet, and mobile |

---

## 🏗️ How It Works

```
┌──────────────┐     POST /api/review     ┌──────────────────┐     OpenAI API     ┌──────────────┐
│              │  ──────────────────────▶  │                  │  ───────────────▶  │              │
│   React UI   │     { code, language }    │   .NET 8 API     │    Structured      │   GPT-4o     │
│   (Vite)     │  ◀──────────────────────  │   (Controller →  │  ◀───────────────  │   Mini       │
│              │     CodeReviewResponse    │    Service →      │    JSON Response   │              │
└──────────────┘                           │    PromptBuilder) │                    └──────────────┘
                                           └──────────────────┘
                                                    │
                                                    ▼
                                           No API key configured?
                                           Return demo response ✓
```

1. **Paste Code** — Write or paste code into the editor and select the programming language
2. **AI Analyzes** — The backend constructs a specialized prompt and sends it to OpenAI's GPT model
3. **Get Feedback** — Receive structured feedback with severity levels, categories, line references, and actionable suggestions

---

## 🛠️ Tech Stack

### Backend
| Technology | Purpose |
|---|---|
| .NET 8 (ASP.NET Core) | REST API framework |
| HttpClient | OpenAI API integration |
| Swagger / OpenAPI | API documentation |
| Dependency Injection | Service layer architecture |

### Frontend
| Technology | Purpose |
|---|---|
| React 18 | UI framework |
| TypeScript | Type safety |
| Vite | Build tool & dev server |
| Lucide React | Icon library |
| localStorage | Review history persistence |

---

## 📁 Project Structure

```
AI-CodeReview-Assistant/
├── README.md
├── .gitignore
├── backend/
│   └── AICodeReview.API/
│       ├── AICodeReview.API.csproj
│       ├── Program.cs                    # App startup, DI, middleware
│       ├── appsettings.json              # Configuration (API key, CORS)
│       ├── Controllers/
│       │   └── ReviewController.cs       # POST /api/review endpoint
│       ├── Models/
│       │   ├── CodeReviewRequest.cs      # Input DTO
│       │   ├── CodeReviewResponse.cs     # Output DTO with stats
│       │   ├── ReviewIssue.cs            # Individual issue model
│       │   └── ReviewSeverity.cs         # Critical | Warning | Info
│       ├── Services/
│       │   ├── ICodeReviewService.cs     # Service interface
│       │   ├── CodeReviewService.cs      # OpenAI integration + demo fallback
│       │   ├── IPromptBuilder.cs         # Prompt builder interface
│       │   └── PromptBuilder.cs          # System & user prompt construction
│       └── Configuration/
│           └── OpenAISettings.cs         # Strongly-typed settings
├── frontend/
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   ├── index.html
│   └── src/
│       ├── main.tsx
│       ├── App.tsx
│       ├── App.css                       # Complete dark-themed styles
│       ├── types/
│       │   └── Review.ts                 # TypeScript interfaces
│       ├── services/
│       │   └── reviewApi.ts              # API client + localStorage
│       ├── components/
│       │   ├── Header.tsx
│       │   ├── CodeEditor.tsx            # Editor with line numbers
│       │   ├── LanguageSelector.tsx
│       │   ├── ReviewResults.tsx         # Score ring + stats + issues
│       │   ├── IssueCard.tsx             # Color-coded issue display
│       │   └── LoadingSpinner.tsx        # Animated loading state
│       └── pages/
│           ├── HomePage.tsx              # Main review interface
│           └── HistoryPage.tsx           # Past reviews browser
```

---

## 🚀 Getting Started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js 18+](https://nodejs.org/)
- (Optional) [OpenAI API Key](https://platform.openai.com/api-keys)

### Backend Setup

```bash
cd backend/AICodeReview.API

# (Optional) Add your OpenAI API key
# Edit appsettings.json → "OpenAI" → "ApiKey": "sk-..."

# Run the API
dotnet run
```

The API will start at `http://localhost:5000` with Swagger UI at `http://localhost:5000/swagger`.

### Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Start the dev server
npm run dev
```

The app will open at `http://localhost:5173`.

---

## ⚙️ Configuration

### Environment Variables / Settings

| Setting | Location | Default | Description |
|---|---|---|---|
| `OpenAI:ApiKey` | `appsettings.json` | `""` (empty) | Your OpenAI API key |
| `OpenAI:Model` | `appsettings.json` | `gpt-4o-mini` | OpenAI model to use |
| `OpenAI:MaxTokens` | `appsettings.json` | `2048` | Max tokens in response |
| `OpenAI:Temperature` | `appsettings.json` | `0.3` | Response creativity (0–1) |
| `Cors:AllowedOrigins` | `appsettings.json` | `localhost:5173` | Allowed frontend origins |

### Demo Mode

When no OpenAI API key is configured, the application automatically returns a realistic demo review response. This allows you to:

- Explore the full UI without any API costs
- Test the frontend during development
- Demonstrate the application in presentations

---

## 📡 API Reference

### `POST /api/review`

Submit code for AI-powered review.

**Request:**
```json
{
  "code": "public void Process() { var x = null; x.ToString(); }",
  "language": "csharp"
}
```

**Response:**
```json
{
  "id": "a1b2c3d4-...",
  "reviewedAt": "2024-01-15T10:30:00Z",
  "language": "csharp",
  "summary": "This code has a critical null reference issue...",
  "overallScore": 35,
  "isDemoMode": false,
  "stats": {
    "totalIssues": 3,
    "criticalCount": 1,
    "warningCount": 1,
    "infoCount": 1
  },
  "issues": [
    {
      "line": "3",
      "description": "Calling ToString() on a null reference will throw NullReferenceException",
      "suggestion": "Add a null check before accessing methods on the variable",
      "severity": "Critical",
      "category": "Bug"
    }
  ]
}
```

### `GET /api/review/health`

Health check endpoint.

---

## 🧠 AI Prompt Engineering

The application uses a carefully crafted system prompt that instructs the AI to:

- Return structured JSON (no markdown or extra text)
- Classify issues by severity: **Critical** (bugs, crashes, security), **Warning** (performance, potential bugs), **Info** (style, best practices)
- Tag categories: **Bug**, **Security**, **Performance**, **Best Practice**
- Provide specific line references
- Give actionable, concrete suggestions

---

## 📸 Screenshots

> Replace with actual screenshots after running the app

| Home — Code Editor | Review Results |
|---|---|
| ![Editor](https://via.placeholder.com/400x300/0d1117/58a6ff?text=Code+Editor) | ![Results](https://via.placeholder.com/400x300/0d1117/3fb950?text=Review+Results) |

| Review History | Mobile View |
|---|---|
| ![History](https://via.placeholder.com/400x300/0d1117/a855f7?text=Review+History) | ![Mobile](https://via.placeholder.com/400x300/0d1117/d29922?text=Mobile+View) |

  
---

## 👤 Author

**Vivek Parekh - Senior Specialist Software Engineer**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vivek-parekh-3b11a08a/)

---

## 📄 License

**Proprietary & Confidential**

Copyright (c) 2026 Vivek. All rights reserved.

This project and its source code are the exclusive intellectual property of Vivek. Authorized personal viewing on GitHub is permitted strictly for evaluation, peer-review, and educational purposes. 

Unauthorized copying, cloning, downloading, modifying, or distributing of this software via any medium is strictly prohibited. For full legal terms, please refer to the [LICENSE](./LICENSE) file in the root directory.


<p align="center"><i><b>"Building scalable solutions today, architecting intelligent systems for tomorrow."</b></i></p>