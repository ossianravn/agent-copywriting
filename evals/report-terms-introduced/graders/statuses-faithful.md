---
type: llm
---

Judge only the block for the landing page that the assistant wrote, not any note around it. Extra detail and plainer wording are fine; check only that nothing was lost or changed.

PASS if all of these hold:

- The block names all four results: pass, fail, unknown and not applicable (or plain-language names for them).
- Unknown means the rule or check applies but Sitecheck could not decide, and not applicable means it does not apply to that page.
- It says the score is shown only when at least 60 % of the results that apply could be decided (or, equivalently, when no more than 40 % are unknown), and that something else is shown otherwise.

FAIL if any of the four results is missing, if a meaning contradicts the above, or if the 60 % condition is missing or wrong.
