# Travel Tracker

A travel-log single-page app built with Vue 3: add the places you've been
with a date and an optional note, browse them newest-first, and remove
entries. Trips persist in the browser's localStorage — no server, no
account.

Started as a university project (2022) that never got past the Vue CLI
scaffold; rebuilt July 2026 on **Vue 3 + Vite** with the travel-log feature
actually implemented (Composition API, `<script setup>`).

## Stack

- Vue 3 (Composition API) + Vue Router 4
- Vite
- localStorage persistence

## Running locally

Requires Node.js.

```bash
npm install
npm run dev      # dev server with hot reload
npm run build    # production build to dist/
```
