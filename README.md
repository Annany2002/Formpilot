# FormPilot

An intelligent Google Form auto-fill agent. Paste a form URL, let AI generate answers from your personal knowledge base, review them, and submit -- all in one flow.

## How It Works

1. **Paste** a Google Form URL
2. **Playwright** scrapes every question (type, label, options, required)
3. **GPT-4** assembles context from your profile + uploaded documents
4. **AI generates answers** with confidence scores (green / yellow / red)
5. **Review** answers in a side-by-side preview UI -- edit, comment, or request re-generation per question
6. **Submit** -- Playwright fills and submits the form on your behalf

## Tech Stack

| Layer              | Technology                                |
| ------------------ | ----------------------------------------- |
| Framework          | Next.js 15 (App Router, TypeScript)       |
| Styling            | Tailwind CSS v4 (dark theme, glassmorphism) |
| Database           | SQLite via Prisma ORM                     |
| AI                 | OpenAI GPT-4                              |
| Browser Automation | Playwright                                |
| Auth               | NextAuth.js (Google OAuth for Drive access) |

## Project Structure

```
src/
  app/
    api/
      forms/parse/       POST - accepts form URL, returns parsed questions
      forms/answer/      POST - generates AI answers from user context
      forms/submit/      POST - fills & submits form via Playwright
      profile/           CRUD - user profile management
      documents/         CRUD - knowledge base document management
    (pages)/
      dashboard/         main landing, recent submissions
      profile/           user profile editor
      forms/[id]/review/ review generated answers before submission
  lib/
    db.ts                Prisma client singleton
    openai.ts            OpenAI client singleton
    types.ts             shared TypeScript types
  services/
    form-parser.ts       Playwright-based Google Form scraper
    answer-engine.ts     LLM context assembly + answer generation
    form-submitter.ts    Playwright-based form filler + submitter
```

## Data Models

| Model           | Purpose                                                  |
| --------------- | -------------------------------------------------------- |
| **User**        | Name, email, bio, personal details (flexible JSON field) |
| **Document**    | Uploaded files/text forming the user's knowledge base    |
| **FormSession** | One per form URL attempt (parsed form + generated answers) |
| **FormAnswer**  | Individual question-answer pairs per session             |

## Getting Started

```bash
# Install dependencies
npm install

# Set up the database
npx prisma migrate dev

# Run the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see the app.

## Design

- Dark theme with glassmorphism (frosted glass cards, subtle gradients)
- Confidence indicators on each answer (green / yellow / red)
- Premium, polished feel
- Responsive, mobile-friendly
