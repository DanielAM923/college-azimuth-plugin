# College Cost Calculator by College Azimuth

Where could you study, and could you afford it? This plugin lets Claude answer both with real numbers, using the Financial GPS from [College Azimuth](https://collegeazimuth.com/) and the federal student loan rules in force since July 1, 2026.

You don't need a college in mind. Start with:
- **a career:** see the bachelor's fields that can lead to it, then pick one to explore;
- **a major:** find programs by what graduates earn four years out, or by lowest net price;
- **a budget:** search a field by the price you can cover, at your family's income;
- **a college:** check it, or find cheaper places to study the same field.

For a school and a field of study, it then works out:
- what a student would owe when repayment starts;
- the payment that clears that debt in ten years;
- how much of their pay above basic living costs the payment takes.

The share comes with a plain label: Excellent, Good, Concerning or High risk. Parents get the same check for Parent PLUS on a stricter scale (Safe, Caution, High pressure), plus what the standard plan would actually bill, and at what ages. It can also compare living at home with campus housing, price a fifth year, and show the same payment against first-year pay.

The figures come from College Scorecard data served by College Azimuth, and from the current federal rates. Claude doesn't do the math. The server computes every result in code, with the same rules as the [Financial GPS](https://collegeazimuth.com/financial-gps/) on College Azimuth's website, so the results are deterministic: the same school and inputs give the same numbers every time. Claude's job is to explain them.

One difference: for Parent PLUS, Claude assumes payments are put off until six months after the student leaves school, with interest building in the meantime. The website's Financial GPS starts them when each loan is paid out, though its parent check lets you defer them instead. Both are federal options, and they give different monthly payments. Figures built from a school's median debt are the same in both.

## What's in it

- **A connector** to [College Azimuth's server](https://mcp.collegeazimuth.com/mcp). It has eleven read-only tools:

  | Tool | What it does |
  |---|---|
  | `find_top_programs` | Programs in a field, by median earnings four years after graduating. A career returns the fields that can lead to it |
  | `find_affordable_programs` | Programs in a field, by lowest annual school net price |
  | `find_alternatives` | Cheaper schools for the same field, closest earnings first |
  | `find_school` | Finds a school |
  | `get_school` | A school's costs, debt, earnings and fields, with living-cost and fifth-year comparisons |
  | `student_check` | The student check |
  | `parent_check` | The Parent PLUS check |
  | `family_check` | The family check: paying for school, then who repays what |
  | `compare_schools` | Compares two to four schools on the same inputs |
  | `review_award_letter` | Totals an award letter and flags loans dressed as aid |
  | `get_loan_rules` | The dated federal loan rules |

- **A skill, `financial-gps`.** It teaches Claude:
  - how to start from a career, a major, a budget or a college;
  - when to use each tool;
  - the July 2026 loan rules;
  - how to read an award letter;
  - how to present results without overstating them.

## Use it

Ask in your own words. For example:

- "I want to become a registered nurse. What could I study?"
- "Which nursing programs in Illinois have the highest four-year median earnings?"
- "I qualify for Illinois tuition. Where is nursing affordable in Illinois on $83,000 family income?"
- "I live in Illinois. Where can I study biology at a lower net price than Duke?"
- "Is biology at UIC affordable if I borrow about $4,000 a year?"
- "My parents are thinking about Parent PLUS for Duke, around $7,000 a year. They make $120,000 and my dad is 55."
- "Here's my award letter from Boston University. What does it really cost?" (then paste the lines)
- "Compare UIC, Duke and Auburn for biology if I borrow $5,000 a year."
- "What's RAP, and how is it different from IBR?"
- "Can my mom put a new Parent PLUS loan on an income-driven plan?"

## Explore programs on the web

Start with the rankings for [nursing](https://collegeazimuth.com/rankings/best-nursing-colleges/), [engineering](https://collegeazimuth.com/rankings/best-engineering-colleges/) or [computer science](https://collegeazimuth.com/rankings/best-computer-science-colleges/). Pick two schools and [compare colleges side by side](https://collegeazimuth.com/compare/). Then ask the plugin how much you would owe each month at each school using your actual aid offers.

## Connect the plugin

On claude.ai and in Cowork, connect the College Azimuth connector from the plugin's Connectors tab after adding the plugin. In Claude Code, add it from Claude's plugin directory.

The connector connects when the plugin loads. No account or sign-in is needed.

## What data it sends, and where

- When Claude calls a tool, the tool's inputs go to [College Azimuth's server](https://mcp.collegeazimuth.com/mcp). Inputs include a school, a field or career, your home state, a budget, borrowing amounts, grants and living costs, household income, an age, or award-letter lines you share.
- The server reads College Azimuth's own data API to get the school's figures, computes the results, and returns them to Claude.
- Nothing you send is stored. The server doesn't log tool inputs such as incomes, ages or amounts.
- Its logs keep only the tool name, the school, whether the call worked and how long it took, for 30 days.
- The plugin itself runs no code on your computer and reads none of your files or conversations.

## Privacy

See [collegeazimuth.com/privacy](https://collegeazimuth.com/privacy/#ai-assistants) for the full privacy policy, including its section on College Azimuth in AI assistants.

## Who it's for

It's intended for adults (18+): students and parents using Claude to plan for college. It's educational analysis, not financial, tax or legal advice, and not a prediction of any one person's outcome.

## What it doesn't do yet

- **Repayment-plan payments:** it explains RAP and the new standard plan. The only plan bill it calculates is the standard plan's for Parent PLUS, in the parent and family checks. It doesn't estimate RAP or income-driven payments, or a standard-plan bill for a student's own loans. Choosing a repayment plan is a different question from whether a school is worth it.
- **Local living costs after graduating:** the basic-expense allowance is a national figure.
- **Salaries by city, job guarantees and overall rankings:** the searches order one field at a time, by earnings or by price. The fields listed for a career are examples from a federal crosswalk, not the only route, and they don't cover licensing.
- **Personal prices:** net prices are historical school averages, not an offer. Public prices assume in-state tuition.
- **Graduate and professional programs.**

## About College Azimuth

[College Azimuth](https://collegeazimuth.com/) is a free, independent research site showing what each college costs after aid, what graduates earn and who it serves. No account is needed to read it.

- [Financial GPS](https://collegeazimuth.com/financial-gps/): the web version of this plugin's checks, on the same rules apart from the Parent PLUS timing above.
- [AI tools](https://collegeazimuth.com/ai-tools/): the College Cost Calculator for AI assistants, with setup help.
- [Rankings](https://collegeazimuth.com/rankings/): colleges by program, state and region.
- [Data Hub](https://collegeazimuth.com/explore/): every ranking list and data tool in one place.
- [Methodology](https://collegeazimuth.com/methodology/): the ranking pillars, earnings cohorts, data sources and limitations.
- [Numbers and Narratives](https://collegeazimuth.com/analysis/): analysis of college costs, graduate earnings, debt and economic mobility.

## Support

Questions, problems or security reports: daniel@collegeazimuth.com. Setup help and troubleshooting: [collegeazimuth.com/help-claude](https://collegeazimuth.com/help-claude/).

## License

MIT. See [LICENSE](LICENSE).
