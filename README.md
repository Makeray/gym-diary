# Gym Diary

A minimalist workout notebook — two workouts, weights and notes. Nothing else.

**[▶ Open the live app](https://workout3-xi.vercel.app)**

## Features

- **A/B routines** — two alternating workouts, ready to start in one tap
- **Exercise variations** — swap an exercise for an alternative without breaking the plan
- **Machine photos** — see exactly which machine an exercise refers to
- **Progress history** — past weights and notes at a glance, so the next set is never a guess
- **Offline-first PWA** — installable, works in the gym with no signal
- **Cloud sync** — sign in with Google (Supabase) and pick up on any device

## Tech stack

- Vanilla HTML, CSS and JavaScript — a single `index.html`, no build step
- PWA: web app manifest + service worker (`sw.js`)
- [Supabase](https://supabase.com) for auth (Google sign-in) and cloud sync
- Deployed on [Vercel](https://vercel.com)

## Run locally

No dependencies and no build. Clone the repo and serve the folder over HTTP (a service worker needs `http://`, not `file://`):

```bash
git clone https://github.com/Makeray/gym-diary.git
cd gym-diary
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Any static server works just as well, e.g. `npx serve .`

---

Built by [Dmitry Usenko](https://github.com/Makeray) — a personal tool I actually use.
