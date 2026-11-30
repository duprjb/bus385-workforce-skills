Hey Nick, I put together the exact tasks we need you to complete for our BUS 385 Workforce Skills Database for AI Reskilling Analytics project.

Our PostgreSQL database is already built and working. We have 50 synthetic respondents, 550 skill ratings, 11 skills, four target careers, and 24 career skill requirements. Shun finished the ERD and Windows database testing, and Justin completed the data validation, graphs, and skill-gap demonstration.

**Your main responsibility is verifying our career skill requirements using O*NET research and documenting the SQL analysis.**

### PART 1 — O*NET Research (Highest Priority)

Go to https://www.onetonline.org/

Research these four careers:

1. Business Analyst
2. Data Analyst
3. IT Analyst
4. Project Manager

For each career:

- Find the closest matching official O*NET occupation.
- Record the occupation title and SOC/O*NET code.
- Review its Tasks, Skills, Knowledge, and Technology Skills sections.
- Identify which skills correspond to the skills in our PostgreSQL database.
- Record relevant O*NET Level scores when available.
- Save the exact source URLs.

**Important:** We need evidence supporting the required proficiency levels already stored in our database. Don't simply assume the levels are correct.

### PART 2 — Verify Our 24 Skill Requirements

Our database has 24 role-skill requirements across four careers.

Create an Excel spreadsheet with these columns:

- Career
- O*NET occupation title
- O*NET occupation code
- Database skill
- Current required proficiency (1–5)
- O*NET skill or task evidence
- O*NET Level score (if available)
- Proposed requirement (1–5)
- Evidence type (O*NET Level / task-based estimate / project estimate)
- Source URL
- Explanation

Use the existing 24 requirements from GitHub or our PostgreSQL database. Do not invent different requirements.

**Our proposal's conversion method:**

- O*NET score 0–20 = Level 1
- Above 20–40 = Level 2
- Above 40–60 = Level 3
- Above 60–80 = Level 4
- Above 80–100 = Level 5

For example, an O*NET standardized Level score of 68 becomes a database proficiency requirement of 4.

If a skill such as SQL, Excel, or Power BI doesn't have a directly comparable O*NET Level score, explain how the career's tasks or technology requirements support the group's estimate.

Clearly label estimates. Don't present them as official O*NET scores.

### PART 3 — Explain Our SQL Analysis

The SQL queries are already working. You do not need to rebuild them.

Review these five scripts in our GitHub repository:

1. `01_skill_gap_analysis.sql`
2. `02_training_recommendations.sql`
3. `03_career_gap_summary.sql`
4. `04_most_missing_skills.sql`
5. `05_validation_queries.sql`

Write an explanation of:

- How the tables are joined.
- How required proficiency is compared with current proficiency.
- How the skill-gap calculation works.
- How training programs are recommended.
- How the SQL queries calculate average gaps and career comparisons.
- What the results tell us about our synthetic dataset.

Our formula is:

**Skill Gap = Required Proficiency − Current Proficiency**

A positive gap means below target, zero means the requirement is met, and a negative gap means above target.

Use our actual SQL results, not made-up results.

### PART 4 — Final Paper Contributions

Please prepare your sections for our shared Word report:

**Section 2 — Literature Review**

Research how AI is changing workforce skills, why organizations need reskilling, and how relational databases support skill-gap analysis.

Use credible scholarly sources and proper APA 7 citations. The complete group report needs at least eight scholarly sources.

**Section 4 — O*NET Methodology**

Explain the four occupational matches, how requirements were selected, the 1–5 conversion method, and the limitations of the estimates.

**Section 6 — SQL Analysis**

Explain the working SQL queries and their results.

**Experimental Comparison**

Coordinate with Shun to test two SQL query approaches or an indexing comparison. Include actual PostgreSQL results and explain any performance differences.

### PART 5 — Presentation and GitHub

For the PowerPoint, prepare a short O*NET slide explaining:

- The four careers researched.
- How O*NET was used.
- How our 1–5 skill requirements were determined.
- Which requirements are estimates.

Also prepare to explain our SQL skill-gap results during the presentation.

Upload your completed research, citations, and explanations to the GitHub repository under your own account so your contributions are visible.

GitHub: https://github.com/duprjb/bus385-workforce-skills

### WHAT TO SEND JUSTIN

When you're finished, please send:

1. An Excel file documenting all 24 verified or estimated skill requirements, with sources.
2. Your Word write-up covering the literature review, O*NET methodology, and SQL analysis.
3. The SQL experimental comparison results, coordinated with Shun.
4. Your O*NET slide content.
5. Confirmation that your files and commits are uploaded to GitHub.

Please prioritize the O*NET research first because that's the main missing piece we need for the professor's final requirements.

Make sure everything is based on verified sources and that you understand and can explain your own work. Once it's finished, we'll integrate it into the final report and presentation.
