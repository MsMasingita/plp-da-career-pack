# Mock Interview Reflection

## Session Details
- **Interviewer:** Victor (Peer Mock Interviewer)
- **Date:** December 8, 2026
- **Duration:** 20 minutes
- **Topics Covered:** Capstone project overview, CDC BRFSS data reliability, Excel exploration, missing values and duplicates, SQL filtering, Python libraries (`pandas`, `NumPy`, `Matplotlib`, `Seaborn`, `SciPy`), chart selection, correlation and income t-tests, and explaining results to non-technical stakeholders.

---

## What Went Well
- **Connecting Tools to the Question:** Instead of just naming Python libraries or Excel features, I explained why I used each one, from checking the CDC BRFSS documentation before cleaning to running statistical tests in Python.
- **Choosing the Right Charts and Tests:** I explained clearly why I used a line chart for the 2011 to 2016 obesity trend (27.59% to 29.83%), a scatterplot and Pearson correlation ($r = 0.58, p < 0.001$) for obesity and physical inactivity, and a paired-samples t-test to compare income groups across the same states.
- **Being Honest About What the Data Can Show:** I was careful not to claim that physical inactivity or income directly causes obesity, and I translated the findings into plain language for someone without a technical background.

---

## What I Will Improve
- **Managing Nerves, Breathing, and Pacing:** I felt nervous at the start of the call, which made me rush through a few sentences. Taking a steady breath before answering and slowing my pace will help me sound calmer and give me a second to organise my thoughts.
- **Being Exact About Group-Level Data:** Because the BRFSS dataset reports state-level prevalence rather than individual people, I need to say "geographic areas with higher physical inactivity estimates" rather than "people with less physical activity," and note that unweighted state averages differ from population-weighted national rates.
- **Keeping Comparison Numbers Consistent:** I need to be careful not to mix up my 2016 paired t-test gap (7.81 percentage points between the lowest and highest income groups) with my six-year descriptive average gap across 2011 to 2016 (8.47 percentage points).
- **Clarifying Example SQL Names:** When writing a sample SQL query on the spot, I should mention when I am using illustrative table and column names versus the actual names in my SQLite database (`public_health.db`).

---

## Concrete Practice Plan
1. **Slow-Down and Breathing Drill (Before every practice session):** Before answering any question, pause for two seconds, take one calm breath, and speak at a steady pace instead of rushing to fill the silence.
2. **Five-Minute Talking Point Review (Next 3 days):** Practise stating three details from my capstone out loud until they feel natural: state-level prevalence vs. individual behaviour, unweighted state averages vs. national population-weighted rates, and the 2016 income gap (7.81 percentage points) vs. the 2011 to 2016 multi-year gap (8.47 percentage points).
3. **Short SQL and Missing-Data Drills (3 times a week for 2 weeks):** Practise writing `SELECT`, `WHERE`, `GROUP BY`, and `LEFT JOIN` queries out loud using my `public_health.db` schema, and practise explaining when to drop, keep, or avoid replacing missing values with averages in under 45 seconds.
4. **One More 20-Minute Mock Interview (Within 10 days):** Do another timed 20-minute session focused on unfamiliar business case questions (like investigating a sudden drop in sales) and two STAR behavioural stories while actively monitoring my pacing.

**Mock Interview Recording:** [https://drive.google.com/file/d/1PzDoKmnuh_Venx8RoAgWHOovVwWBo7XJ/view?usp=drive_link]
