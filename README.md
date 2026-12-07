# Daybook

A personal organizer: a daily work and home log, routines, tasks, calendar, goals, notes, reminders and bank-statement spending tracking.

It's a single page (`index.html`). Sign in with your email to sync across devices: data is stored in a Supabase project (`daybook_docs` table, protected by row-level security so each account can only read and write its own rows). Without signing in, data stays in the browser on that device.

The Supabase key in the page is the publishable (public) key, which is safe to ship in client code.

To use it on your phone, open the GitHub Pages address and choose **Add to Home Screen**.

## Features

- **Daily log** with Day, Month, Topics and People views. File notes under colour-coded topics (projects or stakeholders) by picking one or typing `#Topic`; the Topics board shows one card per topic with open follow-ups and recent notes, and the day view can group notes by topic. Mention people with `@Name` to see when you last talked, with optional nudges.
- **Handwriting**: tap Handwrite in the capture box for an endless, scrolling page (scroll with one finger once the Pencil is used, two before; long pages save as up to four images). Write with an Apple Pencil (palm rejection once the Pencil is used) or a finger, with pen colours and sizes, highlighter, eraser, undo/redo and clear. Done adds the page to the note as an image; save it like any other note. For typed text, write straight into any text box with the Pencil and iPadOS Scribble converts it.
- **Meeting transcripts**: in Meeting mode, add a Zoom or Teams transcript (.vtt or .txt, or paste it). The speakers fill in who was there, and the meeting gets a Transcript view with who spoke, possible action items to turn into to-dos, the meeting notes, and a searchable transcript. In the Claude version, Summarise with Claude writes the summary, decisions and actions.
- **Routines** for things you do every so often (groceries, cleaning, haircuts). Daybook learns your usual rhythm from ticks, your log and your bank spending, and nudges you when one is due. Daily habits live here too.
- **Money plan**: safe to spend until payday, monthly allowances that refill on payday (with pace), this week's spending ring, every bill and payment coming up with a projected balance, yearly costs with a monthly set-aside, and bills spotted automatically in your statements. Can import bills and allowances from the older Expenditure_App backup.
- **Money spending**: import CSV bank statements (the balance column updates your balance), automatic categories and monthly trends.
- **Quick add**: a + button on every screen for a note, task, spend or reminder.
- **Reminders** for events, log entries and daily check-ins.
- **Morning news**: a daily Claude scheduled task writes a 10-story brief (Ireland, politics, world, sport), sent as a push notification and shown on Today. See [docs/news-routine.md](docs/news-routine.md).
- **Found in your Gmail**: a morning Claude scheduled task adds appointments and bookings from Gmail for you to review. See [docs/gmail-routine.md](docs/gmail-routine.md).
