---
name: job-salary-estimator
description: This skill should be used when the user shares a job posting link (LinkedIn, Indeed, Glassdoor, a company careers page, any country) or pasted posting text and asks "how much does this pay", "check the salary", "estimate the salary", "is this offer fair", "what should I ask for", or "track this position". Estimates the likely pay range from public salary sources and logs it in a salary tracker.
---

# Job Salary Estimator

Estimate what a job likely pays when the posting doesn't say, check posted pay against the market, and keep a running tracker of every position checked. Works for any country and currency.

## Step 0 - Settle the user's context (once per conversation)

Use no built-in location, currency or salary target. Get them in this order:

1. From the posting itself (location, currency, pay period).
2. From what the user already said in this conversation or in their saved preferences/memory (home city, currency, minimum salary, target ask, current salary).
3. If still unknown and it changes the answer, ask ONE short question, e.g. "What currency and pay period should I report in, and do you have a minimum salary in mind?" If the user isn't available to answer, default to the posting's local currency and the pay period customary in that country, and skip the target comparison.

Never assume the user lives where the job is: a remote role may be paid on the employer's country scale or on the worker's.

## Step 1 - Read the posting

1. Try WebFetch on the link first.
2. LinkedIn and some job boards hide content behind a login. If WebFetch returns little or a login wall, open the link in an available browser and read the page text. Never type passwords and never solve CAPTCHAs; if still blocked, ask the user to paste the posting text.
3. Extract: job title, company, location (city, country), work mode (on-site / hybrid / remote, and for remote which countries are eligible), seniority, employment type (employee, contractor, agency/outsourcing), language requirements, key skills, posted date, and **any salary shown**. Many US states, Canadian provinces and EU countries require pay ranges in postings: check the whole page, including footers.

## Step 2 - If the posting shows a salary

Record it, normalize it (Step 4), and still run a quick market check (2-3 sources) to say whether it is low, fair or high.

## Step 3 - If no salary is shown, research it

Search each source separately (one WebSearch per source, sent in the same turn), from most to least specific:

1. exact title + company + city/country
2. exact title + city/country
3. close title variant + city/country

Use the global sources everywhere, plus the regional sources for the job's country. The full source list by country is in `references/salary-sources.md`; read it when the job is outside the regions you already know well.

**Global sources:** Glassdoor (company salaries + reviews mentioning pay), Indeed Salaries (country site), LinkedIn Salary, Payscale, Levels.fyi (tech and large international companies), Talent.com, and comparable live postings for the same title and city that DO show pay.

Rules:
- Fetch the actual pages when snippets are thin. Some sites (Glassdoor, LinkedIn) block automated fetches: use their public search snippets or a browser view of public pages. Never log in, never bypass paywalls or bot checks, and respect each site's terms.
- Prefer company-specific data over generic title data, and recent data (last 12-18 months) over older.
- For each data point keep: source, link, figure as published, currency, period, gross or net, date.

## Step 4 - Normalize

- Convert to the user's currency and pay period (Step 0). Look up today's exchange rate and state it.
- Annual / 12 for monthly. Hourly x the local standard full-time hours (e.g. ~2,080 h/year in the US); state the assumption.
- Say whether each figure is gross or net. If a source gives net, flag it and convert only approximately.
- Watch local pay conventions (see `references/salary-sources.md`): 13th/14th-month salaries, CTC vs in-hand pay, base vs total compensation, contractor rates vs employee salaries.
- Note benefits that change the real value when mentioned (bonus, equity, meal vouchers, private health insurance, extra paid leave).

## Step 5 - Estimate

Give a **low / likely / high** range and a confidence level:
- **High**: posted salary, or 3+ recent company-specific data points
- **Medium**: some company data plus solid title + city data
- **Low**: only generic title data, or few or old data points

Adjust for seniority, location (pay differences between cities), language requirements, company size, and whether the employer pays on its home-country or local-market scale. Say which adjustments were made.

## Step 6 - Compare with the user's targets (only if known)

- Likely pay below the user's minimum: say so clearly.
- Range around the minimum/target: suggest asking at the target if the posting or company suggests room to negotiate.
- Range above the target: suggest an ask near the top of the likely range, backed by the data.

If no target is known, suggest an ask based on the market range alone.

## Step 7 - Track it

Keep a running salary tracker so the user can compare positions over time. Use, in this order: a tracker the user already has; a document in their current project if they work in one; otherwise a spreadsheet or markdown file named `salary-tracker`. Read it first, then add or update a row (same link = update the existing row). Columns:

`Date checked | Title | Company | Location / mode | Link | Posted salary | Currency & period | Est. low | Est. likely | Est. high | Confidence | Meets target? | Suggested ask | Sources`

## Output to the user

Keep it short and in the user's language:
1. One line: role, company, location.
2. Estimated range (currency, period, gross/net) and confidence; whether it meets their target, if known.
3. Suggested ask.
4. A compact list of the data points used (source + figure), with links.

For several links at once, use one small table instead. Always add one line saying this is an estimate from public data, not a guarantee of what the employer will offer.
