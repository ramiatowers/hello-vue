# Hello Vue Landing Page

A clean, responsive one‑page landing built with **Vue 3 + Vite**. This project recreates the “Welcome to Vue.js” layout from a Figma mockup, showcasing a simple but polished UI, modern frontend tooling, and tidy asset organization.

## What this app delivers

- **Hero-first landing** with clear hierarchy, strong visual focus, and a single CTA.
- **Three value cards** (Performant, Approachable, Versatile) laid out to match the reference design.
- **Fully responsive behavior**: stacked flow on mobile and consistent vertical structure on desktop.
- **Asset-driven build**: all icons and images live in a dedicated `src/images` folder for easy scaling.

## Tech stack

- **Vue 3** (Composition API)
- **Vite** for fast dev server and production builds
- **HTML + CSS** (no external UI libraries)

## Project structure

```
src/
  images/        # Figma-exported assets
  App.vue        # Single-component landing
  main.js        # App bootstrap
```

## Getting started

Install dependencies:

```sh
npm install
```

Run the app locally:

```sh
npm run dev
```

Build for production:

```sh
npm run build
```

## Notes

This repo is intentionally kept to a **single component** for the lab scope. It’s a solid base for extracting reusable Vue components in future iterations.