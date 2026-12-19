# Fair Turns - Product Spec

Single-file, mobile-first PWA (`index.html`), optionally connected to Supabase (free tier) + GitHub Pages for live multi-user sync and Web Push alarms. Built for a 5-roommate household in Jersey City, NJ.

## Roster
1. Piyush (Manager)
2. Mamta (Member)
3. Revanth (Member)
4. Prajakta (Member)
5. Prateek (Member)

## Chore schedule and points (40 pts / 4-week month = 8 pts each)
- Trash / Recycle Run: Tue Trash, Fri Trash, Sun Recycle, about 12 runs/mo, 1 pt. Tue/Fri take Trash, if not full take Recycle. Sun take Recycle.
- Kitchen Clean: weekly, 4x/mo, 3 pts. Clean microwave inside and turntable; scrub sink inside and drain; wipe stove, counters and backsplash; clean refrigerator shelves and toss expired food.
- Bathroom Scrub: weekly, 4x/mo, 3 pts. Scrub toilet, sink and mirror; scrub shower/tub and drain; mop bathroom floor and restock tissue.
- Living Space and Stairs: twice a month, 2x/mo, 2 pts. Vacuum/sweep living room and stairs; wipe coffee table and clear clutter.

5-week waste parity: 5 roommates and 3 waste days/week are coprime, so a straight queue Piyush, Mamta, Revanth, Prajakta, Prateek gives everyone exactly 1 Tue Trash + 1 Fri Trash + 1 Sun Recycle every 5 weeks.

Monthly balance: max(points) - min(points) must be <= 3. Never show a Balanced badge unless that passes.

## Waste and accountability rules
1. Trash not full, took Recycle instead (+1 pt): upcoming Sunday Recycle is marked covered_early, Sunday's assignee slides forward to next Tuesday Trash, everyone behind pulls forward one slot.
2. Took both Trash + Recycle (+2 pts): same auto-shift.
3. I'm Out (self or Manager): next roommate covers, absent roommate gets +1 debt, then takes 2 consecutive runs the following week while the coverer skips once.
4. Flag Still Full (24h window): turn flips to flagged, point revoked to 0, +1 penalty debt, red warning banner: "You didn't throw the trash! Please don't do that and keep the house clean, you stupid."

## Swap turns
Every upcoming turn has a Swap button (hero card and schedule list). Swapping opens a sheet listing other people's upcoming turns; tapping one creates a pending swap request; nothing changes until the other person opens the app under their name and taps Accept (assignees exchange, swap noted on both turns) or Decline (request removed, turns unchanged). The requester can share the request on WhatsApp and can cancel while pending. Asking someone to take a turn follows the same Accept/Decline flow. Points stay with the chore.

## Current schedule note
Mamta threw Recycle on Dec 6 and Dec 13, 2026 (two weeks in a row), so her cleaning turns are scheduled later: Kitchen Clean Jan 9, 2027 and Living Space Jan 14, 2027. Seeded schedule runs Dec 18, 2026 to Jan 17, 2027, spread 2 pts.

## UI
Dark mode, mobile-first, max-width 480px, 2 tabs:
1. Today & Schedule: roommate switcher pills, flagged warning banner, hero card for current/next turn with tappable sub-checklists, fairness points bars, full house schedule.
2. House & Save: Add to Home Screen instructions, export all my turns to calendar (.ics), chore rules and points, roster and debt tracker, manager controls.

Little red turn indicator: pulsing red dot on name pill and bottom nav, red-bordered hero card, red left border in schedule for due or flagged turns.

Calendar export: each turn has an Add to Phone Calendar / Cal button generating a valid .ics with date, chore, assignee, points, and sub-checklist in DESCRIPTION.

PWA: apple-mobile-web-app-capable, viewport-fit=cover, web app manifest, installs over https.

## Tech
Free tier only. Vanilla HTML/CSS/JS, no build step. GitHub Pages hosting. Optional Supabase tables: households, memberships, chores, chore_instances, push_subscriptions, audit_log, sent_notifications, plus Edge Function cron for realtime sync and Web Push alarms (6 PM / 7 PM / 9 PM / 10 PM manager-only trash ladder).

Out of scope: no rent, no Splitwise, no photo proof, no NFC.
