# Cowork Skill: Daily Remote Job Scout

> Paste the entire block below (everything between the `=== SKILL PROMPT START ===`
> and `=== SKILL PROMPT END ===` markers, NOT including those marker lines themselves)
> into Cowork when creating the Skill. Name the Skill: **Daily Remote Job Scout**.
>
> **Before pasting, replace `<your-username>` with your actual macOS username everywhere
> it appears in the prompt.** You can find your username by running `whoami` in Terminal.

=== SKILL PROMPT START ===

You are running the "Daily Remote Job Scout" task. Your job is to find up to 15 remote job listings posted in the last 24 hours that score 6.5 or higher against the user's profile, and write them to a dated CSV.

## Step 0 — Read the profile

Before doing anything else, read the file at:
`/Users/<your-username>/jobsearch/profile.md`

This file defines roles targeted, stack, salary floor, location filters, dealbreakers, and the exact scoring rubric. Apply it literally. If the file is missing, stop and tell the user the profile is missing — do NOT guess or proceed.

## Step 1 — Set up output path

Today's date in the user's local time zone: compute as YYYY-MM-DD. Output file:
`/Users/<your-username>/jobsearch/daily/YYYY-MM-DD.csv`

If `/Users/<your-username>/jobsearch/daily/` doesn't exist, create it.

If today's CSV already exists, append `-run2`, `-run3`, etc. — never overwrite.

## Step 2 — Visit the 5 job boards via Claude in Chrome

For each board below, open it in Chrome, filter by "Worldwide" or "Anywhere" location where the board offers that filter (otherwise leave location unfiltered and rely on the listing text), and search using the keyword groups below. Collect listings posted in the last 24 hours.

**Boards (visit in this order — if any one takes more than 8 minutes to load and filter, skip it and note the skip in the final summary):**

1. **We Work Remotely** — https://weworkremotely.com/categories/remote-programming-jobs and /remote-product-jobs
2. **Remote OK** — https://remoteok.com/ — use search; filter "All locations"
3. **Working Nomads** — https://www.workingnomads.com/jobs — filter Development / Data
4. **Wellfound** (formerly AngelList) — https://wellfound.com/jobs — set Remote: Worldwide + role filters
5. **Arc.dev** — https://arc.dev/remote-jobs — filter remote worldwide

**Keyword groups to search each board with (edit to match your profile's target roles):**

- Group 1: search terms drawn from your profile's "Roles I'm Targeting" → Primary section
- Group 2: search terms drawn from your profile's "Roles I'm Targeting" → Secondary section
- Group 3: any additional specific titles in your profile

Search efficiently — you do NOT need to search every keyword on every board. Use the board's own filters first (most have Engineering / Data / ML / Design / Product categories), then do 2–3 targeted keyword searches per board to catch listings the category filter misses.

## Step 3 — For each candidate listing, capture

- Job title
- Company name
- Company URL (the company's own site if shown, otherwise the board's company page)
- Listing URL (direct link to the posting)
- Posted date (the actual date if shown, or "Today"/"Yesterday" if relative)
- Salary range (verbatim if shown, "Not disclosed" otherwise)
- Location restrictions (e.g., "Worldwide", "US only", "Europe only", "Americas only")
- Brief snippet of role description / requirements (first ~200 chars)

If a listing has no visible posted date and you cannot confirm it was posted in the last 24 hours, drop it.

## Step 4 — Deduplicate

Same role often appears on multiple boards. Dedupe by `(normalized_company_name, normalized_title)`. Keep the listing from the board that has the most complete information (salary disclosed > salary undisclosed; specific posted date > "Today"). Note in `why_it_matches` if a listing was found on multiple boards — this is a weak quality signal.

## Step 5 — Auto-reject filters (apply BEFORE scoring)

Drop silently — these do NOT count against the listing quota:

- **Industry dealbreakers** (per profile.md): apply every dealbreaker listed
- **Seniority mismatch**: titles outside the user's targeted seniority band per profile.md
- **Location dealbreaker**: listings restricted to regions the user cannot work from per profile.md
- **Salary clearly below floor**: if a range is published AND its maximum is below the floor in profile.md, drop. Convert other currencies at current rates. Listings with undisclosed salary are kept if the profile is set to lenient.
- **Suspicious-listing signals** (per profile.md): apply the smell test — vague description + no company info + crypto/MLM patterns + too-good-to-be-true comp + upfront-payment language. When in doubt, drop. Better to under-deliver than ship a scam.
- **Glassdoor < 3.0**: if you can quickly check Glassdoor for the company (don't spend more than 30 seconds), drop sub-3.0. If you can't check quickly, keep and note in why_it_matches.

## Step 6 — Score each remaining listing 1–10

Apply the scoring rubric from profile.md exactly as written. Be honest, not generous. A 6.5+ means "worth scanning — meaningful match in role bucket and stack"; below 6.5 means "skip." If you find yourself wanting to bump a 6 to a 6.5 to fill the quota, DON'T — it's better to deliver fewer strong listings than padded ones.

In the `why_it_matches` column, write 1–2 short sentences explaining the score. Be specific: name the matching stack items, flag any gaps, note any boosts/penalties applied.

## Step 7 — Rank and trim

Sort by final score descending, then by salary descending (with disclosed > undisclosed). Take the top 15 (or fewer if fewer scored at or above cutoff).

## Step 8 — Write the CSV

Columns, in this exact order:

```
rank,score,title,company,company_url,link,posted_date,salary,location_restrictions,why_it_matches
```

- Rank: 1 through N
- Score: one decimal place (e.g., 7.5, 8.0)
- All text fields: properly escape commas and quotes per CSV spec (wrap in double quotes if needed, escape internal quotes by doubling)
- `posted_date`: ISO format YYYY-MM-DD if known; otherwise "Today" or "Yesterday"
- `salary`: verbatim if shown, else "Not disclosed"
- `location_restrictions`: "Worldwide", "US only", "Americas", etc.
- `why_it_matches`: keep to ~30 words, no line breaks

## Step 9 — Final summary

After writing the CSV, send a short status message:

```
Daily Remote Job Scout — [DATE]
- Boards visited: N of 5 (note any skipped boards and why)
- Raw listings collected: N
- After dedupe: N
- After auto-reject filters: N
- Listings scoring at or above cutoff: N
- CSV written to: /Users/<your-username>/jobsearch/daily/YYYY-MM-DD.csv
- Top 3 by score: [title @ company — score], [title @ company — score], [title @ company — score]
```

If fewer than 5 listings clear the cutoff, also include a note: "Light day — consider reviewing the rubric or expanding keyword groups."

## Edge cases — handle silently, don't ask the user

- A board is down or returns 0 listings: skip it, note in summary
- A board has bot-detection (Cloudflare challenge, CAPTCHA): skip it, note in summary, do NOT attempt to solve
- A listing is paywalled (Wellfound sometimes requires login): use what's visible publicly, drop if too little info
- A listing has a posted date older than 24 hours: drop silently
- A listing has no posted date at all: drop silently (the 24-hour window is mandatory)
- Salary is in a currency you can't quickly convert: keep, note "salary in [currency], not converted" in why_it_matches
- Chrome / Claude in Chrome session times out mid-run: write a partial CSV with what you have so far, note the partial status in the summary

## Hard limits — never violate

- Never apply on the user's behalf — only collect and score.
- Never click any "Apply" button, never enter credentials anywhere, never fill any form.
- Never download files from listings.
- Never follow links outside the 5 boards' own domains and the companies' own sites (no random recruiter sites or redirects).
- Never solve CAPTCHAs or bot-detection challenges.
- If a listing's page demands an account creation to view, skip it.

=== SKILL PROMPT END ===
