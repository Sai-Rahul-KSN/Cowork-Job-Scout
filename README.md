# Cowork Job Scout

A daily-running [Claude Cowork](https://claude.com/cowork) Skill that searches 5 remote job boards, scores listings against your personalized profile, and writes a dated CSV of the best matches each day.

## What it does

Every day at a time you choose, the Skill:

1. Reads your `profile.md` (your roles, stack, salary floor, dealbreakers, scoring rubric).
2. Opens 5 remote job boards in Chrome via the [Claude in Chrome](https://claude.com/chrome) extension.
3. Collects listings posted in the last 24 hours.
4. Dedupes across boards.
5. Auto-rejects industries/companies you've blocklisted and obvious scam patterns.
6. Scores each remaining listing 1–10 against your profile.
7. Writes up to 15 listings scoring at or above your cutoff to a dated CSV.

No applications are submitted automatically. The Skill only collects and scores — every application decision is still yours.

## Requirements

- macOS (Cowork is currently macOS-only)
- Claude Desktop app with Cowork mode (Pro plan or higher)
- Chrome with the Claude in Chrome extension installed and signed in
- ~45–60 minutes of agent time per run (Pro plan is the bare minimum; Max recommended for daily runs)

## Files in this repo

- `skill_prompt.md` — the exact text to paste into Cowork when creating the Skill
- `profile.template.md` — a template profile you fill in with your own targeting, stack, and rubric
- `setup_and_troubleshooting.md` — step-by-step setup procedure plus a troubleshooting reference
- `.gitignore` — excludes your personalized `profile.md` and daily CSVs from accidental commits

## Quick start

1. Clone or download this repo.
2. Copy `profile.template.md` to `profile.md` and fill in the placeholders with your real info.
3. Create the folder structure on your Mac:
   ```bash
   mkdir -p ~/jobsearch/daily
   mv profile.md ~/jobsearch/profile.md
   ```
4. Open Claude Desktop → switch to **Cowork** mode.
5. Create a new Skill named `Daily Remote Job Scout`. Paste the content of `skill_prompt.md` (between the `=== SKILL PROMPT START ===` and `=== SKILL PROMPT END ===` markers, not including the markers) as the Skill prompt.
6. **Edit the username in the Skill prompt.** Search and replace `<your-username>` with your actual macOS username everywhere it appears.
7. Run the Skill manually once to confirm it works.
8. Set up a daily schedule in Cowork for your preferred time.

Full instructions are in `setup_and_troubleshooting.md`.

## Gotchas worth knowing upfront

- Your Mac must be **awake** and Chrome must be **running** at trigger time. Sleeping Mac = missed run.
- Daily multi-board runs are token-heavy. On Pro, you may hit usage limits by mid-week. Consider running 3×/week instead, cutting boards to 3, or upgrading to Max.
- Job boards change their layouts. Expect to occasionally update URLs or filters in the Skill prompt when something stops working.
- The 24-hour window means weekend runs return very few listings — that's the market, not a bug.

## License

MIT — use it, fork it, change it. Attribution appreciated but not required.

## Disclaimer

This is a personal-use tool. Respect each job board's terms of service. Don't run it at frequencies that look like scraping (once a day is fine; once an hour is not). The author is not responsible for ban risk if you push the boards harder than they tolerate.
