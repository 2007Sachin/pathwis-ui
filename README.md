# Pathwisse

Pathwisse is an AI-powered learning and career management system. This repository holds the product foundation: a responsive, 7-step onboarding flow designed to be completed by voice or by tapping, ending in career matches and a roadmap.

```mermaid
flowchart LR
    G[1 Goal] --> LP[2 Learner profile] --> CI[3 Career intent] --> CM[4 Career matches]
    CM --> PR[5 Learning preferences] --> R[6 Roadmap] --> U[7 Unlock journey]
    V[Voice assistant<br/>OpenAI Realtime, WebRTC] -. fills fields .-> G & LP & CI & PR
```

## Stack

- Next.js App Router, React, and TypeScript
- Tailwind CSS v4
- shadcn/ui conventions with local, owned components
- Zustand for onboarding state
- OpenAI Realtime API boundary for WebRTC session setup
- Environment placeholders for Supabase and Razorpay

## Getting started

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create the local environment file:

   ```bash
   copy .env.example .env.local
   ```

   On macOS or Linux, use `cp .env.example .env.local`.

3. Add the credentials required for the feature you are working on.

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open [http://localhost:3000/onboarding](http://localhost:3000/onboarding).

## Project structure

```text
app/
  api/realtime-session/   Server-only OpenAI Realtime handshake route
  onboarding/             Onboarding route
components/
  onboarding/             Onboarding composition and step UI
  voice/                  Voice experience components
  career/                 Future career feature components
  roadmap/                Future roadmap components
  ui/                     shadcn/ui components owned by the app
stores/
  onboarding-store.ts     Shared persisted state for UI and future assistant tools
lib/
  openai/                 Server-side OpenAI configuration
  realtime/               Shared WebRTC and Realtime constants
  tools/                  Future assistant tool registry
  career/                 Career-domain helpers
types/                     Reusable onboarding, voice, and career types
```

## Quality checks

```bash
npm run typecheck
npm run lint
npm run build
```

## Current status

- The voice assistant connects through a server-side OpenAI Realtime session (`app/api/realtime-session`) and a WebRTC client in `lib/realtime/`; assistant tool calls update onboarding fields, which are highlighted when changed by AI.
- Career matches and roadmaps come from local rules and templates in `lib/career/`.
- Payments are mocked (`lib/payments/mock-payment.ts`); Supabase and Razorpay variables in `.env.example` are placeholders for later phases.
