# NagarMitra

**A civic-complaint app for Gandhinagar that keeps following up.** Photograph a pothole, a leak or a dead streetlight. NagarMitra classifies it with Gemini, drafts a formal complaint in English, Hindi and Gujarati, and drafts the next, stronger letter for as long as the issue stays open.

[**Open the live app**](https://nagarmitra-967605381609.asia-southeast1.run.app/) · [How it works](#how-it-works) · [Run it locally](#run-it-locally) · [Limits](#limits)

![NagarMitra's report page: upload a photo, or start from one of four sample issues](docs/images/report.jpg)

Built solo by [Sankalp Turankar](https://sankalpturankar.vercel.app) for the Vibe2Ship hackathon (Coding Ninjas and Google for Developers, June 2026), Problem Statement 2: Community Hero.

> This is a hackathon prototype. It drafts letters for a citizen to send. It is not connected to the Gandhinagar Municipal Corporation and files nothing on anyone's behalf.

## Why

Reporting a problem takes a minute. Chasing it for a month is where people give up. NagarMitra concentrates on what happens after the complaint: who to write to next, when, and what to say.

## What it does

- **Reads a photo or a note.** Gemini returns the issue type, a severity from 1 to 5, the visible hazards and a confidence score, in a fixed JSON format.
- **Takes voice.** Dictate the note in English, Hindi or Gujarati, in browsers that support speech recognition.
- **Drafts the complaint in three languages**, addressed to the department responsible for that kind of issue.
- **Merges repeat reports.** A report within 60 metres of an open one in the same category joins it as a co-witness.
- **Escalates on a schedule.** Four stages, each with its own letter (see the table below).
- **Lets citizens disagree.** Disputing a "resolved" ticket moves it to the next stage.
- **Shows the whole city.** A map coloured by severity, a 0 to 100 health score for each ward, and alerts when one ward collects several issues of the same kind.
- **Answers questions** about complaints, the RTI Act, SWAGAT 2.0 and CPGRAMS in a chat tab.

### The escalation ladder

| Days open | What it drafts | Addressed to |
|---|---|---|
| 7 | First notice | Executive Engineer |
| 14 | Second notice | Deputy Municipal Commissioner |
| 21 | RTI application, SWAGAT 2.0 petition and CPGRAMS grievance | Public Information Officer, and the state and national grievance portals |
| 28 | Final notice | Municipal Commissioner |

Nobody wants to wait 28 days for a demo, so the dashboard has a virtual clock. Press **+7**, **+14** or **+21 days** to run the escalation check at that date, and **Reset state** to go back.

| Map | Dashboard |
|---|---|
| ![Map of Gandhinagar with reports coloured by severity](docs/images/civic-map.jpg) | ![Dashboard with the escalation watchdog and ward alerts](docs/images/dashboard.jpg) |

## How it works

```mermaid
flowchart LR
  A[Photo, voice or text] --> B[Gemini classifies<br/>type, severity, hazards]
  B --> C[Pick ward and department]
  C --> D{Open report within 60 m,<br/>same category?}
  D -- yes --> E[Join it as a co-witness]
  D -- no --> F[Draft the complaint<br/>EN, HI, GU]
  F --> G[(Firestore)]
  E --> G
  G --> H[Escalation check<br/>day 7, 14, 21, 28]
  H --> I[Draft the next letter]
  I --> G
```

- **One server holds the key.** The browser calls an Express API, and only the server talks to Gemini. If one Flash model is unavailable, it tries the next in a list.
- **It degrades instead of breaking.** With no key, or when Gemini does not answer in time, local rules and letter templates take over, so the whole flow still completes.
- **Data survives an outage.** Tickets live in Firestore, with a copy in the browser's local storage as a fallback.
- **Basic protection.** Per-IP rate limits, signed session tokens (HMAC-SHA256) on the photo endpoint, image-type and coordinate checks, and a cap on photo analyses per minute and per day.

## Built with

| Part | Technology |
|---|---|
| Interface | React 19, TypeScript, Tailwind CSS 4, Motion |
| Map | Leaflet with OpenStreetMap |
| Voice | Web Speech API |
| Server | Node.js, Express |
| AI | Gemini Flash models through `@google/genai`, with Google Search grounding for legal references |
| Data | Cloud Firestore, with local storage as a fallback |
| Hosting | Google Cloud Run |
| Made in | Google AI Studio (Build mode) |

## Run it locally

You need Node.js 22 or newer.

```bash
git clone https://github.com/sankalp567/nagarmitra.git
cd nagarmitra
npm install
npm run dev
```

Open http://localhost:3000. Without a key the app runs on its local rules and templates. To use Gemini, pass a [Gemini API key](https://aistudio.google.com/apikey) when you start it:

```bash
GEMINI_API_KEY=your_key npm run dev
```

The repository points at the demo's own Firestore database, so reports you submit appear in the live demo. To keep your data separate, put your own Firebase project in `firebase-applet-config.json`.

For a production build:

```bash
npm run build
NODE_ENV=production GEMINI_API_KEY=your_key npm start
```

`npm run lint` type-checks the project.

## Where things are

```
server.ts                      Express server and API routes
server/civicEngine.ts          Gemini calls, prompts, and the local fallbacks
server/security.ts             Rate limits, session tokens, input checks
src/components/ReportIssue     Report form, voice note, duplicate check
src/components/Dashboard       Ward scores, alerts, virtual clock
src/components/TicketDetail    One ticket: letters, timeline, dispute
src/components/CivicMap        Leaflet map
src/utils/reportStore.ts       Firestore, local copy, escalation stages
docs/SUBMISSION_DOC.md         The original hackathon submission
```

## Limits

- **Nothing is sent.** You copy each letter, or open it in your own email app.
- **The escalation check runs when someone presses the clock on the dashboard.** There is no background job yet.
- **Wards are approximate.** They come from simple coordinate rules, not official boundaries. Ward contacts and populations are demo data, not an official directory.
- **The tickets on the live map are demo and test reports.**
- **Read before you send.** The letters are machine-drafted and are not legal advice.
- **The Firestore rules are open for the demo:** anyone can create or edit a ticket. A real deployment needs sign-in and stricter rules.

Next steps would be a scheduled escalation job, official ward boundaries, and accounts for citizens and ward staff.

## Hackathon

<img src="certificate.jpg" alt="Vibe2Ship certificate of participation for Sankalp Turankar" width="420">
