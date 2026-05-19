# Daily Remote Job Scout — Setup, Troubleshooting & Iteration

> Throughout this doc, `<your-username>` refers to your macOS short username
> (the name of your home folder under `/Users/`). Run `whoami` in Terminal to find it.
> Replace every occurrence of `<your-username>` with that value when you run commands.

## Part 1 — Setup procedure

Do these in order. Don't skip steps even if you've done some before — order matters.

### 1.1 — Verify Claude Desktop and Cowork are current

1. Open the Claude app on your Mac.
2. In the menu bar: **Claude → Check for Updates**. If there's an update, install it and relaunch.
3. After relaunch, confirm you see three modes in the sidebar: **Chat**, **Code**, and **Cowork**.
   - If you only see Chat: re-download from https://claude.com/download and reinstall (allow it to replace the existing app when prompted).
4. Open **Settings → General** and verify "Computer use" is **enabled**. This is required for Cowork to control Chrome.
   - **Gotcha:** macOS will ask for Accessibility and Screen Recording permissions the first time. Grant both. (System Settings → Privacy & Security → Accessibility / Screen Recording → toggle Claude on.)
5. Open **Settings → Connectors** (or "Extensions") and confirm **Claude in Chrome** is listed and active. If not, you'll add it in step 1.2.

### 1.2 — Verify Claude in Chrome extension

1. Open Chrome → click the puzzle-piece icon top-right → pin Claude in Chrome.
2. Click the Claude in Chrome icon → sign in with the same Anthropic account as your desktop app.
3. **Gotcha:** if you have multiple Chrome profiles (work / personal), the extension must be installed and signed in on the profile you'll use for the job search. Cowork drives whichever Chrome profile is the default. Pick one profile and stick with it.

### 1.3 — Create the folder structure

Open **Terminal** (Cmd+Space → type "Terminal" → Enter) and paste:

```bash
mkdir -p ~/jobsearch/daily
```

That's it. The `~` expands to `/Users/<your-username>` automatically.

Verify it worked:

```bash
ls -la ~/jobsearch
```

You should see a `daily` folder.

### 1.4 — Personalize and save your profile.md

1. Open `profile.template.md` from this repo.
2. Save a copy as `profile.md` and fill in every `<angle bracket>` placeholder with your real info — your roles, stack, salary floor, dealbreakers, scoring rubric, etc.
3. **Critical:** the "What I've Actually Shipped" section is the single biggest lever for scoring quality. Spend 10–15 minutes writing specific bullets (verb + system + concrete outcome with numbers) about your real work. Vague placeholders produce vague matches.
4. Move the finished file to: `/Users/<your-username>/jobsearch/profile.md`
   - Finder way: navigate to your home folder → jobsearch → drag profile.md in.
   - Terminal way: `mv ~/Downloads/profile.md ~/jobsearch/profile.md`
5. Verify: `cat ~/jobsearch/profile.md | head -20` — should print the first 20 lines with your real info, not the template placeholders.

### 1.5 — Create the Cowork Skill

1. Open Claude Desktop → switch to **Cowork** mode (sidebar).
2. Find **Skills** in the Cowork interface (usually a section in the left sidebar or under a "+" menu — exact UI may have moved; look for "Skills" or "Saved Tasks").
3. Click **New Skill** (or similar).
4. **Name:** `Daily Remote Job Scout`
5. **Description:** `Visits 5 remote job boards, filters by my profile, scores listings, writes CSV.`
6. **Prompt:** open `skill_prompt.md` from this repo and **first do a find-and-replace** of `<your-username>` to your actual macOS username (run `whoami` in Terminal if you don't know it). Then paste the **entire** content between the `=== SKILL PROMPT START ===` and `=== SKILL PROMPT END ===` markers (NOT including those marker lines themselves) into the Skill prompt field.
7. **Save.**

   **Gotcha:** Skills in Cowork are stateless — if you accidentally delete this Skill, the prompt is gone unless you've kept the `skill_prompt.md` file. Keep a copy in your jobsearch folder: `cp skill_prompt.md ~/jobsearch/skill_prompt.md`

### 1.6 — Manual test run (BEFORE scheduling)

Never schedule something you haven't tested manually.

1. Make sure Chrome is open with at least one tab.
2. In Cowork, find your saved Skill → click **Run** (or trigger it manually).
3. Watch the first ~5 minutes carefully:
   - Does it read profile.md? (You should see Cowork reference the file.)
   - Does it open the first job board in Chrome successfully?
   - Does Claude in Chrome correctly type into the board's search box?
4. **You don't need to babysit the full 60 minutes** — once you've confirmed it's working in the first board, switch tabs and do something else. Cowork will keep going.
5. When it finishes, check `~/jobsearch/daily/` for today's CSV.
6. Open the CSV in Numbers or Excel. Look at the top 5 listings.

   **What "working" looks like on the first run:**
   - CSV exists, has at least a few rows
   - The top listings genuinely look like roles you'd consider applying to
   - The `why_it_matches` column reads sensibly — names specific skills, doesn't say generic stuff like "good fit overall"

   **What "needs tuning" looks like:**
   - All results are barely related (rubric is too generous → see iteration plan)
   - 0–1 results (rubric is too strict, OR boards weren't loaded properly → check the summary message for "boards skipped" notes)
   - Same role appears multiple times (dedupe failed → see troubleshooting)

### 1.7 — Schedule the daily run (only after a successful manual test)

1. In Cowork, find your Skill → look for a **Schedule** or **Recurring** option.
2. Set: **Daily at the time you want**, **every day** (or weekdays only — your call).
3. Save the schedule.

   **Gotcha #1 — Mac must be awake:** if your Mac is asleep at trigger time, the run won't fire. Two options:
   - Run `nohup caffeinate -i -d > /dev/null 2>&1 &` in Terminal at the start of each workday — keeps your Mac awake persistently until you log out.
   - System Settings → Battery → "Prevent automatic sleeping when the display is off" → ON.

   **Gotcha #2 — Chrome must be running.** If Chrome is fully quit at trigger time, Claude in Chrome can't act. Just keep Chrome open with at least one tab.

   **Gotcha #3 — laptop closed on a desk:** if your Mac is a laptop and it's closed, it sleeps regardless of caffeinate settings unless an external monitor is connected. Either keep it open at trigger time, or use a "clamshell" setup with external display + power.

### 1.8 — Set up Dispatch (optional iPhone trigger)

1. Install or update the Claude iOS app on your iPhone.
2. Sign in with the same Anthropic account.
3. In the iOS app, find **Dispatch** in settings.
4. Pair it with your Mac (the desktop app must be running and signed in).
5. From the iPhone, you should now see your Mac as a target and your "Daily Remote Job Scout" Skill as a runnable task.

   **Reality check:** Dispatch sends the task to your Mac, but your Mac still has to be awake and running. Dispatch doesn't wake a sleeping Mac.

---

## Part 2 — Troubleshooting

### Symptom: "Profile not found" error or the Skill bails immediately

- Verify the path: `ls -la ~/jobsearch/profile.md` should show the file.
- Verify the filename — `Profile.md` (capital P) is a different file on macOS in some Finder configurations.
- Verify the Skill prompt has the path spelled correctly with your username, no typos.

### Symptom: Chrome session times out mid-run

- This happens when a board takes too long to load or hits a slow Cloudflare challenge.
- The Skill prompt instructs the Skill to write a partial CSV and note which board failed — check the summary message.
- Fix: re-run manually, or just accept partial runs as a fact of life (lose 1 board out of 5 ≈ 20% fewer raw listings, usually still enough to produce a quality result).

### Symptom: Boards changed their layout and the Skill is missing listings

- Job boards redesign their search/filter UI periodically.
- Symptoms: Skill reports "Raw listings collected: 0" on a board that usually returns dozens.
- Fix: open that board manually in Chrome, find the new filter or search location, and update the Skill prompt's URL or instructions for that board. Re-paste the prompt into the Skill.
- **Don't try to fix this preemptively.** Just deal with it the morning it breaks.

### Symptom: Scoring is too generous (all results look mediocre)

- Usually means profile.md is too vague — the scorer has nothing specific to discriminate against.
- Fix: edit `profile.md` → "What I've Actually Shipped" → make the bullets MORE specific. Mention exact tools, dataset sizes, types of problems. The scorer will then penalize listings that ask for tools/problems you don't have.
- Also: tighten the rubric — raise the cutoff threshold in your profile.md.

### Symptom: Scoring is too strict (0–3 listings most days)

- First check: is the Skill actually visiting all boards, or skipping most of them? Check the summary message.
- If boards are visiting fine but scores are low: relax seniority penalties, or lower the cutoff temporarily.
- Or: review what's getting filtered out at "auto-reject" — you might have a dealbreaker that's too aggressive.
- **Reality check:** for niche profiles, "0–3 listings per day" may simply be the actual size of your hiring market on these 5 boards. Tuning won't manufacture listings that don't exist.

### Symptom: Token usage higher than expected (hitting Pro limits)

- 5 boards/day on Pro is borderline — some days will run hot.
- Mitigations:
  - Run Mon/Wed/Fri instead of daily — most listings stay up for multiple days; you won't miss much.
  - Cut to 3 boards (drop the lowest-yield two for your profile).
  - Move to Max 5x — comfortable headroom for daily 5-board runs.
- Don't run twice in one day — you'll burn limits without adding much.

### Symptom: Scheduler didn't fire at trigger time

- Most common cause: Mac was asleep. Check Activity Monitor or `pmset -g log` in Terminal for sleep/wake events around the trigger time.
- Second most common: Claude Desktop wasn't running. The desktop app must be open (it can be backgrounded, but not quit).
- Third: Chrome was fully quit. Keep Chrome running.
- Fix: run `nohup caffeinate -i -d > /dev/null 2>&1 &` at the start of each workday. Add it to your login items if you want it automated.

### Symptom: Same listing appearing 2–3 times across runs (different days)

- That's fine — listings stay up for days. The dedupe is *within* a single run, not across runs.
- If you don't want to see yesterday's listings again, manually scan the previous day's CSV before opening today's.

### Symptom: CSV has weird characters or breaks in Numbers/Excel

- Likely a CSV escaping bug from a listing with a comma or quote in the title.
- Fix: open the CSV in a plain text editor first to confirm the rows are sane; if they are, the spreadsheet app is misreading the encoding. In Numbers: File → Open → make sure encoding is UTF-8.

---

## Part 3 — Iteration plan (first 1–2 weeks)

### Days 1–3: observe, don't tune

- Run the Skill manually each day at your chosen time.
- Open the CSV. Look at the top 5 results.
- For each, rate it honestly: would you actually apply? (Yes / Maybe / No)
- Don't change anything yet. Three days of data tells you what's actually happening; one day tells you noise.

### Day 4: first tuning pass

Based on what you saw:

- **If 80%+ of top 5 are "Yes" or "Maybe":** the rubric is working. Move to scheduled mode. Don't touch profile.md.
- **If 50–80% are good:** small tweaks. Likely your "What I've Actually Shipped" section needs more specifics. Spend 15 minutes editing it. Re-run next day.
- **If <50% are good:** something is structurally off. Most likely cause: the role bucket weighting doesn't match your real interests. Edit profile.md to mark which bucket is primary vs secondary.

### Days 5–7: tighten the cutoff

- If you're consistently getting many results: raise cutoff. You want to see fewer great listings, not more okay ones.
- If you're getting too few: lower cutoff, OR review the auto-reject filters — you might be losing decent listings to over-aggressive filtering.

### Days 8–14: schedule and forget

- Switch from manual runs to the scheduler.
- Don't tune anything for at least a week. Two weeks of stable rubric data will tell you more than two weeks of constant fiddling.
- At end of week 2, do a retrospective: across the CSVs, how many listings did you actually apply to? If very few, the rubric is too strict OR your criteria are tighter than this automation can serve — reconsider the floor or the role buckets.

### When to retire this workflow

- You got hired. Disable the schedule, archive the CSVs, save profile.md for next time.

---

## Part 4 — File map (where everything lives on your Mac)

```
/Users/<your-username>/jobsearch/
├── profile.md              ← Your personalized profile (edit when criteria change)
├── skill_prompt.md         ← Optional backup copy of the Skill prompt
└── daily/
    ├── 2026-01-15.csv
    ├── 2026-01-16.csv
    └── ...                 ← One CSV per run, dated
```

That's it. No databases, no scripts, no cron — just files, a Skill in Cowork, and one scheduled task.
