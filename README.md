# CoachLume — AI Voice Agent

AI-powered voice coaching and resume-based interview web application built with **Next.js**, **Convex**, **Stack Auth**, **AssemblyAI**, and **OpenAI**.

**Live Demo:** [coachlume.vercel.app](https://coachlume.vercel.app)

---

## Overview

CoachLume provides interactive discussion rooms and resume-aware interview practice with voice recording, transcription, AI-generated feedback, and session summaries.

## Key Features

- **Discussion Rooms** — Structured AI coaching sessions persisted in Convex (`convex/DiscussionRoom.js`)
- **Resume-Based Interviews** — Parse uploaded PDF/DOCX resumes (`pdf-parse`, `pdfjs-dist`, `mammoth`) and run tailored interview sessions (`app/(main)/resumeBasedInterview`)
- **Voice Input & Transcription** — Browser audio capture (`recordrtc`) paired with AssemblyAI speech-to-text
- **Session Summaries** — Review generated feedback and transcripts in `app/(main)/view-summary`
- **Authentication** — User auth and protected routes via Stack Auth (`@stackframe/stack`, `middleware.js`)
- **API Routes** — Server routes under `app/api/ats-check` and `app/api/assistant`
- **Theming & UI** — Light/dark theme support built with Tailwind CSS and Radix/ShadCN UI components

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | Next.js (App Router), React, Tailwind CSS, Radix / ShadCN UI, Lucide Icons, Sonner, React Markdown |
| **Backend & Data** | Convex, Next.js API Routes |
| **Auth** | Stack Auth (`@stackframe/stack`) |
| **AI & Audio** | OpenAI API, AssemblyAI, `recordrtc`, `react-native-tts` |
| **Document Parsing** | `pdf-parse`, `pdfjs-dist`, `mammoth`, `formidable`, `use-file-picker` |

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
│   ├── assistant/                # Assistant API route
│   └── ats-check/                # Resume ATS check endpoint
├── handler/[...stack]/           # Stack Auth route handler
└── utils/embeddings.js           # Embedding helpers
convex/                           # Database schema & functions
components/ui/                    # ShadCN / Radix primitives
services/                         # Client service helpers
```

## Getting Started

### Prerequisites

- Node.js 18+
- A [Convex](https://www.convex.dev/) project
- A [Stack Auth](https://stack-auth.com/) project
- API keys for the configured LLM / transcription services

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
GOOGLE_API_KEY=
GEMINI_MODEL=
NEXT_PUBLIC_OPEN_AI_KEY=
NEXT_PUBLIC_GOOGLE_GEMINI_KEY=
NEXT_PUBLIC_OPENROUTER_KEY=
```

*(Also configure your Stack Auth and Convex CLI environment variables as required by your local project setup.)*

> **Security Note:** Avoid exposing secret LLM provider keys via `NEXT_PUBLIC_` variables in production deployments—move provider calls to server-side Next.js API routes or Convex actions.

### Run Locally

```bash
# Start Next.js development server (Turbopack)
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
