# Chronos Pomodoro

A productivity web application inspired by the Pomodoro Technique, designed to help users organize focused work sessions and breaks. Built with React, TypeScript and Vite, it demonstrates component-based UI development, centralized state management and browser-based persistence.

## Features

- Named focus sessions with start and interrupt controls.
- Countdown timer driven by a Web Worker.
- Focus, short-break and long-break cycles, with configurable durations.
- Default timing: 25 minutes of focus, 5 minutes for a short break and 15 minutes for a long break.
- Task history with session status, sorting and a confirmation before resetting history.
- Local storage for task history, settings and theme preference.
- Light and dark themes.
- In-app toast notifications, completion sound handling and dynamic document title.
- Dedicated pages for the timer, history, settings and information about the Pomodoro Technique.

The interface is primarily in Brazilian Portuguese.

## Tech stack

| Technology | Purpose |
| --- | --- |
| React 19 | Component-based user interface |
| TypeScript | Typed application state and components |
| Vite | Development server and production build |
| React Router | Client-side navigation |
| Context API + useReducer | Centralized task state and actions |
| Web Workers | Countdown processing outside the main UI thread |
| Local Storage | Browser-based persistence |
| CSS Modules | Component-level styling |
| date-fns | Date-related utilities |
| Lucide React | Interface icons |
| React Toastify | Feedback and notifications |
| ESLint | Static code analysis |

## Getting started

Install a compatible version of Node.js and npm, then run:

```bash
git clone https://github.com/Tavares-Patrick/chronos-pomodoro.git
cd chronos-pomodoro
npm ci
npm run dev
```

Open the local URL displayed by Vite (typically http://localhost:5173).

### Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Type-check and create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Architecture

```text
src/
├── components/
│   └── contexts/TaskContexts/
├── models/
├── pages/
├── routers/
├── styles/
├── templates/
├── utils/
└── workers/
public/
└── workers/timerWorker.js
```

The task reducer manages session lifecycle actions, countdown updates and settings. A context provider shares this state across pages, communicates with the timer worker and persists data in the browser. Reusable UI components and dedicated utilities keep presentation and application logic separate.

## Deployment

The repository includes a Vercel rewrite configuration for the single-page application. A public deployment URL has not been documented here.

## Current limitations and future improvements

- Active sessions are reset when the application reloads; completed history and preferences are stored locally.
- Data is stored in the current browser, without account-based synchronization.
- Add automated tests for task lifecycle, cycle transitions, timer behavior and persistence.
- Add verified screenshots and a live demo link.

## Author

**Patrick Tavares** — Front-End Developer

[GitHub](https://github.com/Tavares-Patrick) · [LinkedIn](https://www.linkedin.com/in/patrick-tavares-62046a160/) · [Portfolio / TwoT](https://twot.com.br/)
