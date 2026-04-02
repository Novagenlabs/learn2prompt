# Learn2Prompt

Interactive platform for learning prompt engineering through gamified courses. Built with Next.js and powered by Claude AI for real-time exercise evaluation and streaming feedback.

## Features

- **4 Specialized Courses** -- Business Prompting, Creative Writing, Kids Adventures (ages 8-14), and Senior Basics (65+)
- **AI-Powered Evaluation** -- Exercises graded in real time by Claude with streaming feedback
- **Image Generation Exercises** -- Generate images from prompts via OpenRouter and Gemini 2.5 Flash
- **Full Gamification** -- XP, levels, daily streaks, hearts system, achievements, and leagues
- **Course Progress Tracking** -- Per-user progress with lesson history and completion certificates
- **Certificate Generation** -- Downloadable certificates upon course completion
- **Authentication** -- Google, GitHub, and email/password sign-in via NextAuth
- **Internationalization** -- English and French
- **Mobile App** -- Expo/React Native companion app with feature parity

## Tech Stack

### Web

| Layer | Technology |
|-------|------------|
| Framework | Next.js 16.0.0, React 19.2.0, TypeScript |
| Database | PostgreSQL with Prisma ORM |
| Auth | NextAuth (Google, GitHub, email/password) |
| AI | Anthropic Claude (evaluation, streaming), OpenRouter + Gemini 2.5 Flash (image generation) |
| Styling | Tailwind CSS, Radix UI, Framer Motion |
| Testing | Vitest, Playwright, Testing Library, MSW |

### Mobile

| Layer | Technology |
|-------|------------|
| Framework | Expo 54, React Native 0.81.5 |
| Styling | NativeWind |
| Navigation | Expo Router |

## Project Structure

```
learn2prompt/
  app/                  # Next.js routes, API endpoints, auth
  components/           # React components
    features/           # Feature-specific components
    hooks/              # Custom React hooks
    ui/                 # Shared UI primitives (Radix-based)
  content/
    courses/            # Course definitions
      business.ts
      creative.ts
      kids.ts
      elderly.ts
  lib/                  # Shared utilities
    auth                # Authentication helpers
    prisma              # Database client and helpers
    ai                  # Claude and OpenRouter integrations
    game logic          # XP, levels, streaks, hearts
    scoring             # Exercise evaluation logic
  prisma/
    schema.prisma       # Database schema
    seed.ts             # Seed script
  mobile/               # Expo/React Native app
  translations/         # i18n JSON files (en.json, fr.json)
  scripts/              # Translation and asset generation scripts
  public/               # Static assets
```

## Getting Started

### Prerequisites

- Node.js >= 20.9.0
- npm >= 10.0.0
- PostgreSQL instance

### Installation

```bash
git clone git@github.com:Novagenlabs/learn2prompt.git
cd learn2prompt
npm install
```

### Environment Variables

Create a `.env` file in the project root:

```env
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/learn2prompt"
DIRECT_URL="postgresql://user:password@localhost:5432/learn2prompt"

# Auth
NEXTAUTH_SECRET="your-secret"
NEXTAUTH_URL="http://localhost:3000"

# OAuth Providers
GOOGLE_CLIENT_ID="..."
GOOGLE_CLIENT_SECRET="..."
GITHUB_ID="..."
GITHUB_SECRET="..."

# AI
ANTHROPIC_API_KEY="..."
OPENROUTER_API_KEY="..."
```

### Database Setup

```bash
npm run db:generate   # Generate Prisma client
npm run db:push       # Push schema to database
npm run db:seed       # Seed initial data (courses, units, lessons)
```

### Run the Development Server

```bash
npm run dev
```

The app will be available at `http://localhost:3000`.

### Prisma Studio

```bash
npm run db:studio
```

Opens a visual database browser at `http://localhost:5555`.

## Database

The schema is defined in `prisma/schema.prisma`. Core models:

- **User** -- Authenticated user with optional OAuth accounts
- **Course** -- Top-level course (Business, Creative, Kids, Senior)
- **Unit** -- Section within a course
- **Lesson** -- Individual lesson with exercises
- **CourseProgress** -- Per-user course completion state
- **LessonHistory** -- Record of completed lessons and scores
- **GameProgress** -- XP, level, streak, hearts, league
- **Achievement / UserAchievement** -- Unlockable badges and milestones

## Testing

### Unit and Integration Tests

```bash
npm run test              # Run once
npm run test:watch        # Watch mode
npm run test:coverage     # With coverage report
npm run test:ui           # Vitest browser UI
```

### End-to-End Tests

```bash
npm run test:e2e          # Headless Playwright
npm run test:e2e:headed   # With visible browser
npm run test:e2e:ui       # Playwright UI mode
npm run test:e2e:debug    # Debug mode
```

### Run All Tests

```bash
npm run test:all
```

## Mobile App

The mobile app lives in the `mobile/` directory and is built with Expo.

```bash
cd mobile
npm install
npx expo start
```

From there, scan the QR code with Expo Go or press `i` / `a` to open in an iOS or Android simulator.

## Internationalization

Translations are stored as JSON files in `translations/`:

- `en.json` -- English (default)
- `fr.json` -- French

To regenerate the French translation from the English source:

```bash
npm run translate:fr
```

## License

This project is proprietary software. All rights reserved.
