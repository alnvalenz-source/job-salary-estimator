# Job Salary Estimator

A Claude plugin that tells you what a job is likely to pay, even when the posting doesn't say.

Paste a job link from LinkedIn, Indeed, Glassdoor, a company careers page or any job board, in any country, and Claude will:

1. Read the posting (title, company, location, seniority, work mode, any pay shown).
2. If no salary is shown, research it on Glassdoor, Indeed, LinkedIn Salary, Payscale, Levels.fyi and local salary sources for that country.
3. Convert everything to your currency and pay period, with gross vs net, 13th-month salaries, bonuses and contractor rates taken into account.
4. Give you a **low / likely / high** range, a confidence level, and the data points behind it, with links.
5. Compare it with your minimum and target salary (if you've told Claude), and suggest what to ask for.
6. Add the position to a salary tracker so you can compare offers over time.

## Example prompts

- "How much does this pay? https://www.linkedin.com/jobs/view/..."
- "Check the salary for these three postings: ..."
- "Is 70,000 EUR fair for this role in Berlin?"
- "What should I ask for in this interview? Here's the job link."

## Your personal settings

The plugin has no built-in location, currency or salary target, so anyone can use it. Tell Claude once, for example "I'm in Toronto, report in CAD per year, my minimum is 85K", or save it in your Claude preferences, and it will use those numbers.

## Privacy and fair use

The plugin only reads public pages and public search results. It never logs in to sites, never bypasses paywalls or bot checks, and never enters your credentials. Results are estimates from public data, not a guarantee of what an employer will offer.

## Install

- **Claude Code (one step):** `/plugin install job-salary-estimator --marketplace alnvalenz-source/job-salary-estimator`
- **Claude Code (two steps):** `/plugin marketplace add alnvalenz-source/job-salary-estimator`, then `/plugin install job-salary-estimator@job-salary-estimator`
- **Claude desktop app:** zip the `plugins/job-salary-estimator` folder, rename the zip to `job-salary-estimator.plugin`, and open it to install.

## Contents

- `plugins/job-salary-estimator/skills/job-salary-estimator/SKILL.md` - the workflow Claude follows
- `plugins/job-salary-estimator/skills/job-salary-estimator/references/salary-sources.md` - salary sources and pay conventions by country

## License

MIT
