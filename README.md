# Daybook

A personal organizer: a daily work and home log, routines, tasks, calendar, goals, notes, reminders and bank-statement spending tracking.

It's a single page (`index.html`). Sign in with your email to sync across devices: data is stored in a Supabase project (`daybook_docs` table, protected by row-level security so each account can only read and write its own rows). Without signing in, data stays in the browser on that device.

The Supabase key in the page is the publishable (public) key, which is safe to ship in client code.

To use it on your phone, open the GitHub Pages address and choose **Add to Home Screen**.

## Features

- **Daily log** with Day, Month and People views. Mention people with `@Name` to see when you last talked, with optional nudges.
- **Routines** for things you do every so often (groceries, cleaning, haircuts). Daybook learns your usual rhythm from ticks, your log and your bank spending, and nudges you when one is due. Daily habits live here too.
- **Money**: import CSV bank statements, automatic categories, budgets and monthly trends.
- **Reminders** for events, log entries and daily check-ins.
- **Found in your Gmail**: a morning Claude scheduled task adds appointments and bookings from Gmail for you to review. See [docs/gmail-routine.md](docs/gmail-routine.md).
