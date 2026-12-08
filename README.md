<p align="center">
  <img src="docs/images/banner.png" alt="QuestLife — a life operating system that turns goals, habits and finances into an RPG" width="100%" />
</p>

<p align="center">
  <img src="docs/images/badges/next-js-15-000000-9ec130.svg" alt="Next.js 15" />
  <img src="docs/images/badges/typescript-5-3178c6-501e40.svg" alt="TypeScript" />
  <img src="docs/images/badges/firebase-auth-firestore-dd2c00-864dd9.svg" alt="Firebase" />
  <img src="docs/images/badges/genkit-gemini-8e75b2-02ebdd.svg" alt="Genkit with Gemini" />
  <img src="docs/images/badges/tests-vitest-6e9f18-600c18.svg" alt="Vitest" />
  <img src="docs/images/badges/tailwind-css-3-06b6d4-49570f.svg" alt="Tailwind CSS" />
</p>

QuestLife is a self-improvement app built like a role-playing game. The user is the main character with six stats (physical, mental, intellectual, financial, social and spiritual). Finishing quests, keeping habits and learning skills earns experience points and coins that level those stats up. Generative AI acts as the game master: it scores new quests, builds skill trees, writes the user's story and powers a set of financial, health and wellbeing tools. The interface is in Thai.

The source code is private. This repository presents the project: what it does, how it is built, and screenshots.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/images/landing.png" alt="Landing page" /></td>
    <td width="50%"><img src="docs/images/login.png" alt="Sign-in page" /></td>
  </tr>
</table>

## Features

| Area | What it does |
|---|---|
| Character and stats | Six life stats with levels, experience points and coins, plus buffs and achievements |
| Quests | Daily, weekly and one-time quests; AI reads the title and description and sets the stat, reward and difficulty |
| Boss quests | Larger goals framed as bosses with hit points that drop as sub-quests are completed |
| Goals and habits | Goals broken into AI-generated milestones; habit tracking |
| Skill trees | AI builds a learning path for any skill the user wants to develop |
| Finance | Income and spending overview, bank statement import from text or a photo, and 13 calculators: FIRE, retirement, DCA, investment return, compound interest, dividend growth, debt payoff, loan, emergency fund, financial goal, education, tax and time value of money |
| Health | Meal analysis from text or a photo, body composition notes and a skincare routine generator |
| Mind and journal | Journal, self-insight and personality analysis, burnout check, daily coach and a wellness chat |
| Story and party | An AI narrator turns progress into a story; party mode with a group coach |

## AI flows

The app has 36 Genkit flows on Google Gemini in `src/ai/flows`, grouped by area:

| Group | Flows |
|---|---|
| Game master | quest analysis, quest auto-generator, milestone generator, skill tree generator, plan generator, onboarding story, life story narrator |
| Finance | financial analyst, financial autopilot, statement parser (text and image), and one flow per calculator |
| Health and mind | meal analyst (text and image), body composition, skincare routine, burnout detector, self-insight, personality, daily insight, daily coach, wellness chat, party coach, catalyst questions |

## Tech stack

- **Framework:** Next.js 15 (App Router), React 18, TypeScript
- **Backend:** Firebase Authentication (email and guest sign-in), Cloud Firestore with security rules and indexes, Firebase Admin on the server, App Check with reCAPTCHA
- **AI:** Genkit with Google Gemini, including image input
- **UI:** Tailwind CSS, shadcn/ui (Radix), Framer Motion, Recharts, dnd-kit; design system in `DESIGN.md`
- **Testing:** Vitest unit tests for the levelling, buff and achievement logic
- **Hosting:** Firebase App Hosting (`apphosting.yaml`)

## Architecture

```mermaid
flowchart LR
    U[User] --> APP["Next.js app<br/>39 pages"]
    APP --> AUTH[Firebase Auth]
    APP --> ENG["Game engine<br/>levels, buffs, achievements"]
    ENG --> FS[(Cloud Firestore)]
    APP --> FS
    APP --> FLOWS["Genkit flows<br/>36 AI tasks"] --> GM["Gemini<br/>text and image"]
```

## Author

Built by **Waramet Densaimat** ([@MIDBEER](https://github.com/MIDBEER)).
