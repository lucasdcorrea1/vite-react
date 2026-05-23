# vite-react

[![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![ESLint](https://img.shields.io/badge/ESLint-9-4B32C3?logo=eslint&logoColor=white)](https://eslint.org/)

A minimal, opinionated starter for **React + TypeScript** projects bootstrapped with **Vite**. Use it as a clean baseline to spin up new front-end work without the usual boilerplate friction.

## Why this starter

- Fast cold start and HMR powered by [Vite](https://vitejs.dev/).
- Type-safe by default with a strict TypeScript setup.
- Sensible ESLint config tailored for React + Hooks + Refresh.
- Zero runtime dependencies beyond React itself — add only what your project needs.

## Tech stack

| Layer        | Tool                                                    |
| ------------ | ------------------------------------------------------- |
| Build tool   | Vite 5                                                  |
| UI library   | React 18                                                |
| Language     | TypeScript 5                                            |
| Linting      | ESLint 9 + `eslint-plugin-react-hooks` + `react-refresh`|

## Requirements

- [Node.js](https://nodejs.org/) **18+** (LTS recommended)
- A package manager: `npm`, `pnpm`, or `yarn`

## Getting started

```bash
# Clone
git clone https://github.com/lucasdcorrea1/vite-react.git
cd vite-react

# Install
npm install

# Run the dev server (http://localhost:5173)
npm run dev
```

## Available scripts

| Script            | What it does                                  |
| ----------------- | --------------------------------------------- |
| `npm run dev`     | Starts Vite in development mode with HMR.     |
| `npm run build`   | Type-checks the project and bundles for prod. |
| `npm run preview` | Serves the production build locally.          |
| `npm run lint`    | Runs ESLint over the project.                 |

## Project structure

```
.
├── public/              # Static assets served as-is
├── src/
│   ├── assets/          # Imported assets (icons, images, etc.)
│   ├── App.tsx          # Root component
│   ├── main.tsx         # App entry point
│   ├── App.css          # Component-level styles
│   ├── index.css        # Global styles
│   └── vite-env.d.ts    # Vite type declarations
├── eslint.config.js     # ESLint flat config
├── tsconfig*.json       # TypeScript configuration
├── vite.config.ts       # Vite configuration
└── index.html           # HTML entry
```

## Environment variables

Variables exposed to the browser must be prefixed with `VITE_`. Place them in a `.env.local` file at the project root — this file is git-ignored on purpose. If you want to publish defaults for collaborators, create a `.env.example` and commit only that.

```env
# .env.local (ignored by git)
VITE_API_URL=https://api.example.com
```

## Deploy

The production build (`npm run build`) emits a fully static bundle under `dist/`, deployable to any static host: Vercel, Netlify, Cloudflare Pages, GitHub Pages, S3 + CloudFront, and so on.

## Author

**Lucas Damas Correa**
- GitHub: [@lucasdcorrea1](https://github.com/lucasdcorrea1)
- LinkedIn: [lucas-damas](https://www.linkedin.com/in/lucas-damas/)

---

Feel free to fork, adapt, and use this template in your own projects.
