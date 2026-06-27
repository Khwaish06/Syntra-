# Syntra

**AI-Powered Personal Digital Twin for Health, Finance, and Career Optimization**

Syntra is a full-stack personal digital twin platform that connects a user's health, finance, career, goals, activity logs, simulations, AI insights, ARIA assistant, and weekly reports into one intelligent decision-support system.

Instead of tracking life domains separately, Syntra combines them and helps users understand how one area affects another. For example, poor sleep can reduce productivity, stress can increase spending, and inconsistent workouts can affect mood and long-term goals.

> One AI Twin. Three Life Domains. Smarter Decisions Every Day.

---

## Demo

**Demo Video:** Add your Google Drive demo link here  
`https://drive.google.com/file/d/1BQDkgwjibMu851AUL2Q8qy5fMVYBdv7n/view?usp=drivesdk`


---

## Table of Contents

- [About Syntra](#about-syntra)
- [Problem Statement](#problem-statement)
- [Core Features](#core-features)
- [Advanced Features](#advanced-features)
- [Architecture](#architecture)
- [Data Flow](#data-flow)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Environment Variables](#environment-variables)
- [Local Setup](#local-setup)
- [Key API Routes](#key-api-routes)
- [How Scoring Works](#how-scoring-works)
- [ARIA Assistant](#aria-assistant)
- [Reports and Growth Analytics](#reports-and-growth-analytics)
- [Security and Privacy](#security-and-privacy)
- [Roadmap](#roadmap)
- [Author](#author)

---

## About Syntra

Syntra is designed as a personal intelligence layer for everyday life. It collects data from different sources, stores it securely, analyzes patterns, predicts outcomes, and helps users take action.

The platform focuses on three core life domains:

- **Health:** sleep, workouts, stress, mood, energy, water, meals, activity
- **Finance:** savings, discretionary spending, impulse spending, expenses, assets/liabilities
- **Career:** study hours, productivity, courses, blockers, goals, skill progress

Syntra turns this data into:

- dashboard scores
- AI insights
- risk alerts
- recommendations
- what-if simulations
- goals and milestones
- XP, streaks, and badges
- weekly reports
- ARIA natural language actions

---

## Problem Statement

Most personal apps work in isolation:

- fitness apps only track health
- finance apps only track money
- productivity apps only track work or study
- goal apps track progress separately

But real life is interconnected.

Examples:

- Low sleep can reduce study performance.
- High stress can increase impulse spending.
- Poor health routines can affect career consistency.
- Financial pressure can increase stress and reduce focus.

Syntra solves this by creating a unified personal digital twin that analyzes these domains together and provides actionable intelligence.

---

## Core Features

### 1. Smart Dashboard

The dashboard is the main command center of Syntra.

It shows:

- health score
- finance score
- career score
- Syntra Core score
- current XP and streak
- badges
- recent activity timeline
- active goals
- AI insight feed

The dashboard reads data from MongoDB through the `/api/dashboard` route and displays the user's latest digital twin state.

---

### 2. Multi-Method Data Ingestion

Syntra supports multiple data entry methods:

- manual daily logs
- CSV upload
- Excel upload
- PDF and image document parsing
- OCR for scanned documents/images
- prototype integrations such as Google Fit, Apple Health, Bank Account, HungerBox, and Coursera-style data

Supported manual domains:

**Health**

- sleep hours
- workout minutes
- stress level
- mood score
- energy level
- calories
- water intake
- skipped meals
- meals eaten
- social activity

**Finance**

- amount saved
- discretionary spending
- impulse spending
- spending category
- biggest expense

**Career**

- study hours
- productivity rating
- sessions completed
- course name
- goal worked on
- blocker

All ingestion paths eventually create or update `Log` documents in MongoDB.

---

### 3. AI Insights Engine

The Insights Engine converts raw logs into intelligence.

It analyzes:

- weekly averages
- trends
- stress-spending patterns
- sleep-productivity relationship
- workout-mood relationship
- savings rate
- study consistency
- meal consistency
- risk alerts
- confidence score

Gemini is used for AI reasoning and personalized explanations. Deterministic logic is used for scoring, calculations, validation, and fallback behavior.

---

### 4. What-If Simulator

The What-If Simulator allows users to test life decisions before making them.

Users can simulate changes such as:

- increasing sleep
- changing workout frequency
- increasing study hours
- reducing discretionary spending
- redirecting dining expenses into SIP-style savings
- credit card clearance
- mortgage prepayment
- education SIP delay

The simulator produces:

- 6-month score projection
- cross-domain impact
- trade-offs
- risk assessment
- recommended next steps

Core projections are deterministic, while AI-style explanations can be generated using Gemini when enabled.

---

### 5. Goal Tracker and Gamification

Users can create SMART goals across health, finance, and career.

Goals include:

- title
- domain
- priority
- target date
- milestones
- progress indicators

Gamification includes:

- XP
- streaks
- badges
- achievements
- milestone rewards
- daily challenges

Example badges:

- Week Warrior
- Month Master
- Rising Twin
- Savings Streak
- Learning Machine

---

## Advanced Features

### 1. ARIA Assistant

ARIA stands for **Adaptive Reasoning Intelligence Assistant**.

ARIA is not just a chatbot. It is connected to Syntra's backend and can safely perform real actions after user confirmation.

ARIA can:

- answer questions
- explain scores
- create logs
- create goals
- complete milestones
- edit logs
- delete logs
- open pages
- start simulations
- explain dashboard or insights cards
- use conversation history
- use microphone input
- show confirmation cards
- show citations/debug context

ARIA stores conversations and messages in MongoDB so chat history survives refreshes.

---

### 2. Reports and Growth Analytics

Reports convert daily logs into weekly growth intelligence.

The Reports page shows:

- best habit
- weakest area
- recommended next actions
- activity heatmap
- habit streaks
- week-over-week comparison
- goal analytics
- anomalies
- score drivers
- XP and badge progress
- CSV/PDF exports

Reports are generated from stored logs, goals, scores, badges, and user activity.

---

## Architecture

Syntra follows a layered full-stack architecture.

```text
User Interface
  Dashboard, Ingestion, Goals, Simulator, Insights, Reports, Profile, ARIA

API Layer
  Next.js API routes, authentication checks, request validation

Service Layer
  Log service, goal service, ARIA action service, dashboard service,
  reports analytics service, simulator logic

Database Layer
  MongoDB + Mongoose models for users, logs, chat, goals, assets

Intelligence Layer
  Scoring engine, context builder, drift engine, Gemini prompts,
  simulator projections, report analytics

Output Layer
  Scores, insights, recommendations, ARIA responses, reports, exports
```

---

## Data Flow

Typical flow:

```text
User enters data
  -> Frontend sends request
  -> API route checks session
  -> Zod validates payload
  -> Service layer processes request
  -> MongoDB stores/updates data
  -> Scores, XP, streaks, and badges update
  -> AI/context services generate insights
  -> UI refreshes with new digital twin state
```

Example manual log flow:

```text
Ingestion form
  -> /api/log or /api/log/daily
  -> logService.recordDomainLog()
  -> Log.create()
  -> calculateHealthScore / calculateFinanceScore / calculateCareerScore
  -> update User.scores
  -> update User.gamification
  -> dashboard/insights/reports consume updated data
```

Example ARIA action flow:

```text
User: "Create a high priority career goal to study React daily"
  -> ChatWidget sends POST /api/chat
  -> backend parses action
  -> ARIA returns confirmation card
  -> user confirms
  -> POST /api/chat/action
  -> goalService creates goal
  -> MongoDB updates user.goals
  -> UI refreshes
```

---

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | Next.js, React, TypeScript | UI, routing, typed components |
| Backend | Next.js API Routes, Node.js | API layer and server logic |
| Database | MongoDB, Mongoose | Flexible storage for logs, users, goals, chat, reports |
| Authentication | NextAuth | Session management and protected routes |
| AI | Gemini API, Vercel AI SDK | AI reasoning, ARIA responses, recommendations |
| Validation | Zod | Runtime validation for forms, logs, AI actions |
| Visualization | Recharts | Charts and analytics views |
| UI Icons/Animation | Lucide React, Framer Motion | UI polish and interaction |
| Documents | pdf-parse, Tesseract.js, xlsx | PDF parsing, OCR, Excel parsing |
| Data Fetching | SWR | Client-side API fetching and caching |

---

## Project Structure

```text
src/
  app/
    page.tsx                         # Public landing page
    signup/                          # Signup UI
    login/                           # Login UI
    onboarding/                      # User onboarding
    dashboard/                       # Main dashboard
    ingestion/                       # Data ingestion portal
    goals/                           # Goals and gamification
    simulator/                       # What-if simulator
    insights/                        # AI insights page
    reports/                         # Weekly reports and analytics
    profile/                         # Profile page
    assets-liabilities/              # Financial assets/liabilities page
    api/                             # Backend API routes

  components/
    ChatWidget.tsx                   # ARIA chat assistant UI

  lib/
    auth.ts                          # NextAuth config
    mongodb.ts                       # MongoDB connection helper
    scoring.ts                       # Health, finance, career scoring logic
    simulator.ts                     # Core simulation engine
    aiContextBuilder.ts              # Converts logs into AI context
    confidenceScore.ts               # Data confidence scoring
    driftEngine.ts                   # Behavioral drift/risk analysis
    gemini.ts                        # Gemini API gateway
    validators.ts                    # Zod validation schemas
    prompts/                         # AI prompt builders

  models/
    User.ts                          # User, goals, gamification, profile
    Log.ts                           # Health/finance/career logs
    ChatConversation.ts              # ARIA conversations
    ChatMessage.ts                   # ARIA messages
    AssetLiability.ts                # Financial assets/liabilities
    Telemetry.ts                     # External/prototype telemetry

  services/
    logService.ts                    # Log creation, scoring, XP, badges
    goalService.ts                   # Goal creation
    dashboardService.ts              # Dashboard data aggregation
    ariaActionService.ts             # Safe ARIA actions
    growthAnalyticsService.ts        # Reports analytics
    terminalService.ts               # Context/user helpers
```

---

## Environment Variables

Create a `.env.local` file in the project root.

```env
# Database
MONGODB_URI=mongodb://127.0.0.1:27017/syntra

# NextAuth
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=replace-with-a-long-random-secret

# Gemini / Google AI
GEMINI_API_KEY=your-gemini-api-key

# Optional Google Fit OAuth
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret

# Optional demo setup route
DEMO_SECRET=replace-with-demo-secret

# Optional: enable Gemini-generated simulator explanations
# By default, simulator uses deterministic fallback analysis for speed/reliability.
USE_GEMINI_SIMULATOR_INSIGHT=false

# Optional encryption helper
ENCRYPTION_KEY=replace-with-32-byte-secret
```

Do not commit `.env.local` or real API keys.

---

## Local Setup

### Prerequisites

- Node.js 18+
- npm
- MongoDB local server or MongoDB Atlas
- Gemini API key

### Installation

```bash
git clone https://github.com/your-username/syntra.git
cd syntra
npm install
```

Create `.env.local` using the environment variables above.

Run the development server:

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

### Build

```bash
npm run build
npm start
```

### Type Check

```bash
npx tsc --noEmit
```

---

## Key API Routes

| Route | Purpose |
|---|---|
| `POST /api/auth/register` | Create new user |
| `GET /api/auth/session` | NextAuth session check |
| `GET /api/dashboard` | Dashboard scores, goals, logs, gamification |
| `POST /api/log` | Create domain log |
| `POST /api/log/daily` | Create combined daily log |
| `GET /api/log/latest` | Latest user logs |
| `POST /api/upload/csv` | CSV ingestion |
| `POST /api/upload/excel` | Excel ingestion |
| `POST /api/ingestion/upload` | PDF/image OCR + Gemini extraction |
| `POST /api/ingestion/sync-prototype` | Prototype app integrations |
| `GET/POST/PATCH/DELETE /api/goals` | Goal CRUD |
| `POST /api/goals/milestones/suggest` | AI milestone generation |
| `POST /api/goals/milestone` | Complete/update milestone |
| `GET/POST /api/simulate` | Simulator baselines and projections |
| `GET /api/ai/recommend` | AI insights and recommendations |
| `GET /api/ai/widgets` | AI domain widgets |
| `POST /api/chat` | ARIA conversation |
| `POST /api/chat/action` | Confirm and execute ARIA actions |
| `GET /api/chat/conversations` | ARIA conversation list |
| `GET /api/reports` | Weekly growth analytics |
| `GET /api/reports/export` | CSV/PDF-style exports |
| `GET /api/auth/google-fit/connect` | Google Fit OAuth start |
| `GET /api/auth/google-fit/callback` | Google Fit OAuth callback |

---

## How Scoring Works

Scores are stored in `User.scores`.

### Health Score

Calculated from:

- sleep hours
- workout minutes
- stress level
- water intake bonus/penalty

Good sleep and workouts increase the score. High stress reduces it.

### Finance Score

Calculated from:

- amount saved
- discretionary spending
- impulse spending flag

Savings increase the score. High discretionary spending and impulse spending reduce it.

### Career Score

Calculated from:

- study hours
- productivity rating

More focused study and higher productivity increase the score.

### Syntra Core Score

```text
Syntra Core = average(healthScore, financeScore, careerScore)
```

Scores are smoothed over time so one log does not completely overwrite the user's trend.

---

## ARIA Assistant

ARIA is built with:

- React chat widget
- `/api/chat`
- `/api/chat/action`
- MongoDB chat models
- local parsers
- Gemini structured output
- confirmation cards
- voice input
- conversation history

ARIA action safety:

```text
User request
  -> parse intent
  -> prepare action preview
  -> show confirmation card
  -> user confirms
  -> backend validates
  -> database updates
```

This prevents AI from silently modifying sensitive user data.

ARIA is currently **context-aware and memory-enabled**, not full vector RAG. It uses recent messages, conversation history, user logs, goals, and scores. Full vector-database RAG is part of the roadmap.

---

## Reports and Growth Analytics

Reports are generated by `growthAnalyticsService.ts`.

It calculates:

- 35-day activity heatmap
- weekly comparison
- anomalies
- goal progress
- at-risk goals
- habit streaks
- badge progress
- score drivers
- recommended next actions

Anomaly examples:

- stress spike
- sleep drop
- spending spike
- study drop

Reports help users understand what changed and what to do next.

---

## Security and Privacy

Implemented:

- NextAuth authentication
- protected API routes
- user-specific database queries
- Zod validation
- password hashing with bcrypt
- AI action confirmation
- rate limiting for AI-heavy endpoints
- CSV formula injection protection
- no direct AI execution without backend validation

Production roadmap:

- stronger app-level encryption at rest
- audit logs
- stricter document storage lifecycle
- deeper anonymization before AI calls
- role-based access control
- monitoring and alerting
- user data export/delete controls

---

## Roadmap

Planned improvements:

- full RAG over long-term user history
- deeper Google Fit and Apple Health sync
- bank statement automation
- calendar integration
- real learning platform integrations
- stronger AI citations
- long-term ARIA memory
- proactive reminders
- email report delivery
- monthly/yearly reports
- audit logs and admin observability
- production privacy controls

---

## Hackathon Context

Syntra was built for a hackathon theme focused on creating a personal digital twin with:

- multi-method data ingestion
- goal setting
- AI recommendation engine
- what-if simulator
- gamification
- dashboard UI
- security and privacy awareness
- optional advanced AI features

Syntra implements the MVP and extends it with ARIA and Reports as advanced end-to-end modules.

---

## Author

**Khwaish Goel**

---

## License

This project is licensed under the terms included in the repository's `LICENSE` file.
