# Unbiased Career & Exam Path Explorer

An interactive, mobile-friendly, zero-ad career and competitive exam explorer tailored for Indian students. Compare honest selection odds, realistic preparation timelines, in-hand salaries, 5-year growth, syllabus overlaps, and Plan-B backup options across **20 verified career & exam paths**.

## Features

- **15-Second Live Eligibility Filter**: Filter by highest qualification (`10th Pass`, `12th Pass`, `Graduate`, `Graduate + B.Ed`, `Post-Graduate`), stream, target state, and age slider (`18–45`).
- **Category Tabs**: Browse across `Govt & PSU`, `Teaching & Academic`, and `Private & Skill-Based` paths with live eligible counts.
- **Reality Check & Plan-B Modal**: Honest, coaching-free breakdown of each path's hurdles, eligibility, syllabus overlaps (tap any overlap to jump directly to it), Plan-B exit ramps, and official portal link.
- **Side-by-Side Comparator**: Pin any 2 paths to compare odds, timelines, pay, 5-year growth, effort level, and Plan-B safety—plus one-tap **Copy Comparison for WhatsApp**.
- **Offline-Ready & Zero Build Step**: Single self-contained `index.html` with the full 20-path dataset embedded directly (also mirrored in `careers.json` for easy editing).

## Paths Covered (20)

- **Govt & PSU (8)**: SSC CGL, SSC CHSL, RRB NTPC, IBPS PO, IBPS Clerk, WBPSC Clerkship, WBCS, UPSC Civil Services
- **Teaching & Academic (5)**: CTET, KVS / NVS TGT, WBSSC SLST, UGC NET, CBSE / ICSE / International School Teacher
- **Private & Skill-Based (7)**: Junior Software / Frontend Developer, Business / Data Analyst, Digital & Performance Marketing Specialist, EdTech Content Writer & Curriculum Designer, UI/UX Product Designer, Private Bank Operations & Relationship Officer, Accounting, GST & Tally Executive

## Local Preview

Open `index.html` directly in any browser—no build tools or server required.

## Data Schema

`careers.json` holds the raw dataset used inside `index.html`:

- `id`, `title`, `category`, `state`
- `min_qualification`, `allowed_streams`, `age_min`, `age_max`
- `effort_tag`, `selection_odds`, `avg_timeline_months`
- `in_hand_salary`, `five_year_growth`
- `syllabus_overlap`, `reality_check`, `plan_b`, `official_url`
