# Morning news (Claude scheduled task)

A Claude scheduled task, **Daybook morning news**, runs every day at 06:47 (Europe/Dublin). It searches
reputable outlets (RTÉ, The Irish Times, Irish Independent, TheJournal.ie, BBC, Reuters, The Guardian, AP)
and writes a 10-story brief: Ireland, Politics, World and Sport (Irish sport first).

- **Push notification:** the first line lists the three biggest headlines; tap it to read the full brief.
- **Daybook card (optional):** if the task has the **Supabase** connector, it also saves the brief to
  `public.daybook_news`, and Daybook's web version shows a **Morning news** card on the Today page with
  links to each article.

## Turn on the Daybook card

1. In claude.ai, open your scheduled tasks and edit **Daybook morning news**.
2. Turn on the **Supabase** connector (nothing else is needed) and save.

The task's prompt already says what to do when Supabase is available, so no other changes are needed.

## Change or stop it

Edit the task's time, prompt or notifications in claude.ai's scheduled tasks, or pause or delete it there.
You can also ask Claude to change it.

## How it fits together

- Table `public.daybook_news`: one row per day (`user_id`, `day`, `items` as a JSON array of
  `{section, headline, summary, source, url}`).
- Row-level security lets the app read and delete only its own rows. Only the server-side task inserts.
- The app shows today's brief, or yesterday's if today's hasn't arrived yet, and only links `https://` URLs.
