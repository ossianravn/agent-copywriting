---
max_turns: 25
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Agent]
---

We're adding a block to the Sitecheck landing page, right under the hero. Same style as the rest of the page: a short two-column list, the status name on the left and one sentence on the right, then one line about the score. Base it on our definitions:

- pass: the evidence satisfies the rule, and the finding cites it.
- fail: the evidence shows the rule is violated, and the finding cites it.
- unknown: the rule applies, but the evidence is missing or inconclusive (e.g. content behind a login).
- n/a: the rule does not apply to the URL (e.g. no forms on the page).
- Score: 0–100, pass / (pass + fail). Only rendered when at least 60 % of applicable findings are determinate; otherwise the report shows coverage instead.

For context: a run crawls up to 500 URLs and evaluates each against our 64 rules (a WCAG 2.2 AA subset). Evidence is a DOM snippet plus a screenshot crop.
