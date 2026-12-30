<div align="center">

<img src="assets/logo-rounded.svg" width="84" alt="Gym Diary icon">

# Gym Diary

**A notebook, not a coach.**

A dark, offline-first workout log that answers one question at a glance:
what weight am I lifting today?

[![Live app](https://img.shields.io/badge/Live-workout3--xi.vercel.app-ffffff?style=flat-square&labelColor=1c1c1e)](https://workout3-xi.vercel.app)
[![PWA](https://img.shields.io/badge/PWA-installable-ffffff?style=flat-square&labelColor=1c1c1e)](https://workout3-xi.vercel.app)
[![Offline](https://img.shields.io/badge/Offline-after_first_load-ffffff?style=flat-square&labelColor=1c1c1e)](#privacy-and-your-data)
[![No build step](https://img.shields.io/badge/Build-none-ffffff?style=flat-square&labelColor=1c1c1e)](#under-the-hood)

[**Open the app**](https://workout3-xi.vercel.app) ·
[Design case study](https://dmitryusenko.com/case-gym.html) ·
[How it works](#how-it-works) ·
[Privacy](#privacy-and-your-data)

<table align="center">
  <tr>
    <td align="center"><strong>1 glance</strong><br><sub>last weight, in the list</sub></td>
    <td align="center"><strong>0.5 kg</strong><br><sub>stepper precision</sub></td>
    <td align="center"><strong>0 accounts</strong><br><sub>required to start</sub></td>
    <td align="center"><strong>100% offline</strong><br><sub>after the first load</sub></td>
  </tr>
</table>

</div>

Most fitness apps bury last session's weight under feeds, streaks, programs
and subscription funnels. Gym Diary keeps the part that matters in the gym —
working weight, warm-up weight, the variation you actually used — and leaves
the rest out. Open, glance, lift, put the phone away.

## A quick tour

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/gym-list.svg" alt="Gym Diary workout list with exercise photos and weights">
      <br><br>
      <strong>The list is the answer.</strong> Every exercise shows its photo,
      variation, warm-up and working weight without opening anything.
      Scanning a column of weights takes a second.
    </td>
    <td width="50%" valign="top">
      <img src="assets/gym-card.svg" alt="Expanded Gym Diary exercise card with variation chips and weight steppers">
      <br><br>
      <strong>Editing is two numbers.</strong> Tap a card, switch variation if
      the rack is busy, nudge the weights, save. The card collapses and the
      list is calm again.
    </td>
  </tr>
</table>

- **Workouts that fit your split** — start with A and B, tap **+** to add a
  training day, long-press a tab to rename or delete it.
- **Variations, not a library** — rack taken? Switch the chip (Barbell,
  Goblet, Machine) and see the weight for that variation.
- **Sets and reps, only if you want them** — `3×10` lives behind a quiet
  collapsible row in the card; never touch it and it never asks.
- **Photos of your actual machines** — tap the thumbnail for full-screen,
  replace or remove it from the card menu.
- **Notes and history, kept quiet** — seat height, a sore elbow, a grip that
  worked; history never competes with today's weight.

## How it works

1. **Open** [the app](https://workout3-xi.vercel.app) — no sign-up, no tour.
   Workout A arrives with five seeded exercises so it never starts empty.
2. **Glance** at the list: variation, warm-up, working weight.
3. **Adjust** in the expanded card with 0.5 kg steppers, or type the number.
4. **Save.** The card folds away with a spring, and you are done.
5. **Install it** from the browser menu ("Add to Home screen") and it behaves
   like a native app, offline included.

## Privacy and your data

- **Local by default.** Workouts, weights, notes and photos are stored in
  your browser's `localStorage` on your device. Nothing leaves the phone.
- **No account wall.** The notebook is fully useful signed out, forever.
- **Sync is optional.** Sign in with Google and your data syncs through
  Supabase (Auth + Postgres with row-level security, Storage for photos), so
  a lost phone does not mean a lost training log.
- **No tracking, no ads, no feed.** There is nothing here to sell your
  attention to.

## Deliberately not included

| Left out | Why |
| --- | --- |
| Streaks, badges, social feed | Consistency is not a game loop here |
| Program marketplace, coach tips | Your routine already exists; this records it |
| Exercise library | Busy equipment needs a switch, not a catalogue |
| Charts on every card | History exists, but the glance stays clean |
| Light theme, settings screen | One dark theme, chosen on purpose and kept |
| Subscription funnel | A notebook should open before it asks for anything |

## Under the hood

- **Single-file app** — `index.html` with inline CSS/JS, no framework, no
  build step. Serve the folder with any static server and it runs.
- **[Motion](https://motion.dev)** for spring card and press animations,
  bundled locally so they work in a basement gym with no signal.
- **PWA** — manifest + service worker cache the shell, photos and motion
  library for offline use; installable on Android and iOS.
- **Supabase** — optional Google sign-in, Postgres sync with row-level
  security, Storage for uploaded exercise photos.
- **Vercel** — hosting for the live version.

```text
gym-diary/
├── index.html      the whole app
├── sw.js           offline cache
├── manifest.json   PWA install metadata
├── icon.svg        app icon
├── motion*.js      animation library, bundled
├── photos/         default exercise photos
└── assets/         README screenshots and rounded logo
```

## Status

Gym Diary is a personal product, built for one lifter's full-body routine
and tuned on a real phone in a real gym. It is shared as-is: the design
decisions, trade-offs and subtraction passes are documented in the
[case study](https://dmitryusenko.com/case-gym.html).

If you train the same way — open, glance, lift — it might fit you too.
