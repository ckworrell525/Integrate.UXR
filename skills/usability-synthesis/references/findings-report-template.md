# Findings Report Template

Use this exact structure when generating the findings report. Replace all placeholder text. Remove sections that have no content (e.g., if there are no severity-4 findings, remove that section — don't leave it empty).

---

# Usability Findings: [Feature / Area Name]

## Study Metadata

| Field | Value |
|---|---|
| Study name | [name] |
| Researcher | [name] |
| Sessions conducted | [N] sessions — [date range] |
| Product area | [area] |
| Feature / initiative | [feature name] |
| PRD link | [link or "pending"] |
| Research plan link | [link or "see attached"] |

## Tags

- **Product area:** [e.g., Billing, Onboarding, Reporting, Admin]
- **Feature:** [specific feature name]
- **User segment:** [e.g., Admin, End user, IT buyer, New user]
- **Severity ceiling:** [highest severity in this report]
- **Study type:** Usability test
- **Quarter:** [e.g., Q2 2026]

---

## TL;DR

[2–4 sentences. Headline findings and what they mean for the product. What should a PM or designer do with this information?]

---

## Participants

| ID | Role | Experience with product | Notable context |
|---|---|---|---|
| P1 | [role] | [e.g., 6 months, power user] | [anything relevant] |
| P2 | | | |
| P3 | | | |
| P4 | | | |
| P5 | | | |

---

## Findings

> Nielsen Severity Scale: **4** = Catastrophic (blocks task) · **3** = Major (significant struggle) · **2** = Minor (confusion, recovers) · **1** = Cosmetic (minor annoyance)

---

[For each finding, use this block. Order findings by severity descending within each severity group.]

### Severity [N] — [Label]

#### F-[NN] | [Short, plain-language title]

**Severity:** [N] — [Label]  
**Affected task(s):** Task [N] — [task name]  
**Participants affected:** [N]/[total] — [P1, P3, P4]

**What happened:**  
[Behavioral description. What did users do? Where did they go? What went wrong? Be specific — "P2 spent 3 minutes on the Settings page looking for the Export function before giving up" is better than "users had trouble finding Export."]

**Evidence:**  
> "[Direct quote]" — P[N][, timestamp if available]

> "[Direct quote]" — P[N]

[Behavioral evidence if no quote available: "4/5 participants attempted to [action] before discovering [correct path]."]

**Recommendation:**  
[Specific, actionable, but not a finished design solution. Leave room for design exploration.]

---

## Patterns and Themes

[Cross-cutting observations that aren't captured by individual findings. Usually 2–4 patterns for a 5-person study.]

**[Pattern name]**  
[Description of the pattern and what it suggests about how users think about this area]

---

## What Worked Well

[Genuine positive signal. At least 2–3 things. Not just "the rest was fine."]

- [Task / element] — [why it worked, any supporting quotes]
- 

---

## Open Questions

[Things this study raised but didn't answer. Useful for planning follow-up research.]

1. 
2. 

---

## Next Steps

| Action | Owner | Priority |
|---|---|---|
| [Finding F-0X: design change / further exploration] | [name or TBD] | [Sev 4 → pre-launch / Sev 3 → sprint N / etc.] |
| | | |

---

## Jira Tickets Created

| Finding | Ticket | Status |
|---|---|---|
| [F-0X — title] | [ticket key + link] | Open |
