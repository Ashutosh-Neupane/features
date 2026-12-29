# Features Page

A product features page in React, with a header, a grid of features and a footer. The Next.js version is in [features-nextjs](https://github.com/Ashutosh-Neupane/features-nextjs).

## Features

- Feature grid built from a reusable item component
- Shared header and footer

## Stack

React 19, Vite, Tailwind CSS 4

## Run it locally

You need Node.js 24 (see `.nvmrc`).

```bash
git clone https://github.com/Ashutosh-Neupane/features.git
cd features
npm install
npm run dev
```

Open <http://localhost:5173>.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Build for production into `dist/` |
| `npm run preview` | Serve the production build |
| `npm run lint` | Run ESLint |

## Structure

```
src/
├── App.jsx
├── Header.jsx
├── FeatureGrid.jsx
├── FeatureGridItem.jsx
└── Footer.jsx
```
