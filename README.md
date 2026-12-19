# Fair Turns

Roommate chore and waste app for a 5-person house in Jersey City.

Roommates: Piyush (Manager), Mamta, Revanth, Prajakta, Prateek.

## Live app

GitHub Pages serves `index.html` from the `main` branch root of the `Roommates-cleaning-app` repo.
Live URL:

`https://piyushnandwana.github.io/Roommates-cleaning-app/`

Share that link with the house. On iPhone, open it in Safari, tap Share, then Add to Home Screen. On Android, open it in Chrome and tap Install app or Add to Home screen.

## How updates work

Tell Muse what to change in plain words, for example:

- "Swap Mamta and Revanth next week"
- "Add a deep clean on Saturday"
- "Change trash day points to 2"

Muse edits `index.html`, commits, and pushes to `main`. GitHub Pages redeploys automatically, usually within a minute. Everyone just reopens the same link. No app store, no rebuild.

## Rules in the app

- Trash / Recycle Run: Tue Trash, Fri Trash, Sun Recycle, 1 pt.
- Kitchen Clean: weekly, 3 pts. Microwave inside, sink inside, stove and counters, refrigerator.
- Bathroom Scrub: weekly, 3 pts. Toilet, sink, mirror, shower, mop.
- Living Space and Stairs: twice a month, 2 pts.
- Trash not full: take Recycle instead for +1 pt. Sunday Recycle is covered early and Sunday's person shifts forward to the next Tuesday.
- Took both Trash and Recycle: +2 pts, same Sunday shift.
- I'm Out: next person covers, absent person gets +1 debt and owes 2x payback.
- Flag Still Full: point revoked, +1 penalty debt, red warning banner.
- Swap Turns: tap Swap on any upcoming turn to request an exchange with another person's turn, or ask someone to take it. Nothing changes until the other person opens the app, taps their name, and chooses Accept or Decline. A Share Request button sends the request on WhatsApp so they know. Points move with the chore.
- Mamta threw Recycle on Dec 6 and Dec 13, 2026, so her cleaning is pushed later: first cleaning is Kitchen Clean on Jan 9, 2027, then Living Space on Jan 14. Schedule runs through Jan 17, 2027.

Monthly effort target is 40 pts across 4 weeks, 8 pts each. The Balanced badge only shows when the spread is 3 pts or less.

## Current limitation

This version stores state in each phone's browser (`localStorage`). That means marking Done on one phone does not sync to the other phones yet. The schedule itself is the same for everyone, and calendar export (.ics) works per person.

Next step for real multi-user sync and push alarms: connect Supabase (free tier) with households, memberships, chores, chore instances, push subscriptions, and an audit log, plus a scheduled Edge Function for the 6 PM / 7 PM / 9 PM / 10 PM trash reminder ladder.

## Files

- `index.html` - the whole app, vanilla HTML/CSS/JS, no build step
- `manifest.webmanifest` and `icon.svg` - installable PWA metadata
- `SPEC.md` - full product handoff spec
