# Daybook

A personal organizer: daily work and home log, tasks, habits, calendar, goals, notes, reminders and bank-statement spending tracking.

It's a single page (`index.html`). Sign in with your email to sync across devices: data is stored in a Supabase project (`daybook_docs` table, protected by row-level security so each account can only read and write its own rows). Without signing in, data stays in the browser on that device.

The Supabase key in the page is the publishable (public) key, which is safe to ship in client code.

To use it on your phone, open the GitHub Pages address and choose **Add to Home Screen**.
