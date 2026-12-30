# Gym Diary

Minimal workout log PWA: dynamic workout tabs (add with +, long-press a tab to rename/delete), exercise variations, working and warm-up weights, optional sets and reps steppers behind a collapsible toggle, exercise photos, notes, and optional Google sign-in sync via Supabase.

Live: https://workout3-xi.vercel.app

## Run locally

Serve this folder with any static file server and open `index.html`. The app works offline after the first load (service worker) and stores data in `localStorage`; signing in with Google syncs it through Supabase.

## Stack

- Single-file HTML/CSS/JS app (`index.html`), no build step
- [Motion](https://motion.dev) for card and press animations (bundled locally)
- Supabase Auth (Google) + Postgres row-level security for sync, Storage for uploaded photos
- Vercel hosting
