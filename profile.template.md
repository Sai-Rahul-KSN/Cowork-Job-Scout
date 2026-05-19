# Job Search Profile — TEMPLATE

> **This is a template.** Copy this file to `profile.md`, then fill in the placeholders
> with your real info before running the Skill. The Cowork Skill reads this file every
> run and applies whatever rubric you write here — literally.
>
> Anything in `<angle brackets>` is a placeholder to replace.
> Anything in `[square brackets]` is an example you should remove or edit.

---

## Identity

- **Name:** `<your name>`
- **Current title:** `<your current job title>`
- **Based in:** `<city, country, time zone>`
- **Total experience:** `<X years>` (`<describe split if it's across multiple lanes>`)
- **Experience breakdown:**
  - `<lane 1>`: `<~X years>`
  - `<lane 2>`: `<~X years>`
- **Education:** `<degrees and fields>`

---

## What I've Actually Shipped

> **This section matters more than any other.** The scorer reads these bullets verbatim
> to judge fit. Vague bullets = vague matches. Specific bullets = sharp scoring.
> Aim for: verb + system + concrete outcome with numbers if possible.

- `[Example: Built production spatial ETL pipeline ingesting 40 GB/day from county GIS portals into PostGIS, orchestrated with Airflow, 99.5% on-time SLA]`
- `[Example: Trained land-use classification model on Sentinel-2 imagery, 91% top-1 accuracy across 7 classes, served via FastAPI on AWS ECS]`
- `<add 4–6 more bullets describing your actual production work>`

---

## Roles I'm Targeting

**Primary (high score weight):**
- `<list the exact titles you want — be specific. e.g. "GIS Developer", "Spatial Data Engineer">`

**Secondary (count if posted, no special weight):**
- `<adjacent titles that sometimes describe the same role>`

**Seniority:**
- `<your seniority band — junior / mid-level / senior>`
- `<your rule for stretch roles — e.g. "Senior listings only if I match ≥90% of must-haves">`
- **Auto-exclude:** `<titles you definitely don't want — e.g. Manager, Director, Intern>`

---

## Technical Stack (productive, not just exposed)

> Only list tools you could be productive in within the first week. The scorer treats this
> as ground truth for matching — listing tools you don't really know will surface roles
> you can't interview for.

- **Languages:** `<list>`
- **Frameworks / libraries:** `<list>`
- **Data / infrastructure:** `<list>`
- **Cloud:** `<list>`
- **Tech-stack dealbreakers:** `<list or "none">`

---

## Compensation & Employment

- **Salary floor:** `<$XX,000>` USD/year equivalent (or pro-rated for contracts)
- **Currency:** `<USD primary; list other currencies you'd accept>`
- **Floor strictness:** `<Strict | Lenient>` — `<Strict drops undisclosed-salary listings; Lenient keeps them>`
- **Employment type:** `<Full-time | Contract | Both>`
- **Company size:** `<no preference | startup only | mid-size | enterprise only>`

---

## Location & Time Zone

- **Time zone:** `<your TZ tolerance — "any TZ", "Americas overlap required", "US-business-hours only">`
- **Location filter:** `<Worldwide only | Worldwide OR your-country-remote OK | your-country only>`

---

## Dealbreakers (auto-reject industries)

> These get auto-rejected before scoring. List industries / company types you'd refuse.

- `[Example: Defense / weapons / military contractors]`
- `[Example: Gambling / sports betting]`
- `[Example: Adult content]`
- `[Example: Tobacco / vaping]`
- `[Example: Predatory fintech (payday loans, etc.)]`
- `[Example: Pure crypto / Web3 / NFT]`
- `[Example: MLM / pyramid / "growth hacking" sales]`
- `<add or remove based on your values>`

## Auto-reject signals (suspicious listings)

Drop silently — these don't count against your top-N quota:
- Glassdoor rating < 3.0 (when a rating exists)
- Vague job description + no company info + crypto/MLM patterns
- Salary too-good-to-be-true relative to role + no funding info
- Upfront payment / "kit purchase" / "training fee" required
- Recruiter-spam patterns (generic copy, multiple identical postings)

## Scoring adjustments

> Use these to nudge listings up or down based on your preferences.

- `<industry/factor>`: `<+N or −N to score, with reason>`
- `[Example: GovTech roles: −1 (lower preference, not dealbreaker)]`
- `[Example: Tier-1 reputable companies: +1 (slight lenience on skill gaps)]`

---

## Scoring rubric (1–10)

The Skill applies this rubric per listing. Edit thresholds and band descriptions to fit your priorities:

- **10** — `<your ideal-match description>`
- **8–9** — Strong primary-role match, ≥80% stack overlap, salary disclosed and above floor.
- **7** — Solid match in one of the role buckets, ≥70% stack overlap; OR strong match with undisclosed salary at credible company.
- **5–6** — Tangential match, or strong match with one notable gap.
- **1–4** — Weak fit; skill gaps too large or red flags.

**Penalties (subtract from base score):**
- `<your penalties, e.g. "Senior listing with skill-gap on must-haves: −2">`

**Boosts (add to base score):**
- `<your boosts, e.g. "Tier-1 reputable company: +1">`

**Cutoff:** Only listings with final score ≥ `<your threshold, e.g. 6.5 or 7.0>` appear in the CSV. Cap at `<N, e.g. 15>`.
