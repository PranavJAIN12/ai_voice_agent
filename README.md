# CoachLume — AI Voice Agent

AI-powered voice coaching and resume-based interview web application built with **Next.js**, **Convex**, **Stack Auth**, **OpenAI**, and **RecordRTC**.

**Live Demo:** [coachlume.vercel.app](https://coachlume.vercel.app)

---

## Overview

CoachLume provides interactive discussion rooms and resume-aware interview practice with browser audio capture, speech synthesis, AI-powered assistant/ATS API routes (`gpt-4.1-mini`), and session summaries stored in Convex.

## Key Features

- **Discussion Rooms** — Interactive coaching sessions persisted in Convex (`convex/DiscussionRoom.js`)
- **Resume-Based Interviews** — Tailored interview workflow under `app/(main)/resumeBasedInterview`
- **Voice Capture & Speech** — Browser audio recording via `recordrtc` (dynamically imported) and browser speech synthesis (`speechSynthesis`)
- **AI API Routes** — Server routes under `app/api/assistant` (Q&A with `loadKnowledge`) and `app/api/ats-check` (resume analysis) powered by OpenAI `gpt-4.1-mini`
- **Session Summaries** — Review session feedback in `app/(main)/view-summary`
- **Authentication** — User auth and protected routes via Stack Auth (`@stackframe/stack`, `middleware.js`)
- **Theming & UI** — Light/dark theme support built with Tailwind CSS and Radix/ShadCN UI components

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | Next.js (App Router), React, Tailwind CSS, Radix / ShadCN UI, Lucide Icons, Sonner, React Markdown |
| **Backend & Data** | Convex, Next.js API Routes |
| **Auth** | Stack Auth (`@stackframe/stack`) |
| **AI & Audio** | OpenAI API (`gpt-4.1-mini`), `recordrtc`, Web Speech API |

## Project Structure

```text
app/
├── (main)/
│   ├── dashboard/                # Main workspace and session launcher
│   ├── discussionRoom/           # Interactive coaching room
│   ├── resumeBasedInterview/     # Resume-driven interview flow
│   ├── view-summary/             # Post-session summaries
│   └── _components/              # Shared authenticated UI components
├── api/
│   ├── assistant/                # OpenAI Q&A route
│   └── ats-check/                # OpenAI resume ATS check route
├── handler/[...stack]/           # Stack Auth route handler
└── utils/embeddings.js           # Embedding helpers
convex/                           # Database schema & functions
components/ui/                    # ShadCN / Radix primitives
data/                             # Local knowledge files
services/                         # Client service configuration
utils/loadKnowledge.js            # Knowledge loader helper
```

## Getting Started

### Prerequisites

- Node.js 18+
- A [Convex](https://www.convex.dev/) project
- A [Stack Auth](https://stack-auth.com/) project
- An OpenAI API key

### Installation

```bash
git clone https://github.com/PranavJAIN12/ai_voice_agent.git
cd ai_voice_agent
npm install
```

### Environment Variables

Create a `.env.local` file in the project root with your own credentials:

```env
NEXT_PUBLIC_CONVEX_URL=
NEXT_PUBLIC_OPEN_AI_KEY=
```

*(Also configure your Stack Auth and Convex CLI environment variables as required by your local project setup.)*

> **Security Note:** Rename `NEXT_PUBLIC_OPEN_AI_KEY` to a server-only variable (e.g., `OPENAI_API_KEY`) in production—the `NEXT_PUBLIC_` prefix is reserved for values safe to expose to the browser.

### Run Locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

- `npm run dev` — Start the development server (`next dev --turbopack`)
- `npm run build` — Build for production
- `npm run start` — Start the production server
- `npm run lint` — Run ESLint

## Contributing

Contributions and bug reports are welcome. Please open an issue to discuss significant changes before submitting a pull request.
