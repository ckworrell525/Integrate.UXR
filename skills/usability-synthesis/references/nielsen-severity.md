# Nielsen Severity Scale — Reference and Calibration Guide

Use this scale to rate every finding. Severity is about **user impact** — how much does this problem hurt the user's ability to accomplish their goal? It is not about how hard the problem is to fix.

---

## The Scale

### 4 — Catastrophic
The user cannot complete the task, or would be so badly misled that the outcome is harmful.

**Criteria:**
- Task completion rate for this finding: 0% or close to it
- The user gives up, goes around the product, or makes a consequential error
- Even with effort, most users cannot recover

**Examples at Integrate:**
- A required field has no clear validation error — user submits a form thinking it went through, but it didn't
- Navigation for a core workflow is invisible to all participants — no one can find where to start
- A destructive action (delete, revoke access) has no confirmation and is triggered accidentally

**Rule:** If this were in production, it would generate support tickets or cause data/business problems. Fix before launch. No exceptions.

---

### 3 — Major
The user struggles significantly and may fail, but some users eventually succeed with effort or luck.

**Criteria:**
- Most participants (3+/5) experience confusion or failure
- Users who succeed take noticeably longer than expected, backtrack, or express frustration
- Users who fail don't try again — they move on or ask for help

**Examples at Integrate:**
- A key action is buried 3 levels deep — most users find it eventually but spend >2 minutes searching
- Terminology mismatch: the product uses a term users don't recognize, causing them to skip a relevant section
- An important error state doesn't explain what went wrong or how to fix it

**Rule:** These should be in a sprint before launch. If they can't be fixed pre-launch, they need a design ticket and a plan.

---

### 2 — Minor
The user is momentarily confused or slowed but recovers without help and completes the task.

**Criteria:**
- Fewer than half of participants experience it, OR all participants experience it but recover quickly
- The user notices something is off, pauses, but self-corrects
- No task failures directly attributable to this problem

**Examples at Integrate:**
- A button label is slightly ambiguous — users hover or pause but correctly guess what it does
- An empty state has no explanation — users briefly confused but find their way
- Information hierarchy makes users scan twice before finding what they need

**Rule:** Fix these in normal design iteration. They won't block launch but they compound over time.

---

### 1 — Cosmetic
Minor annoyance with no real impact on task completion.

**Criteria:**
- User notices it and may mention it, but it doesn't slow them down
- Could be a wording preference, a minor visual inconsistency, or a missing nice-to-have

**Examples:**
- Inconsistent capitalization in a form
- A tooltip that could be more helpful but isn't needed
- A slightly awkward but understandable label

**Rule:** Fix if time allows. Don't let these crowd out severity 3–4 findings in prioritization.

---

### 0 — Not a problem
You observed something but on reflection it's not a usability issue.

**Criteria:**
- Happened once and was clearly an anomaly (user was distracted, made a typo, etc.)
- User didn't react negatively and it had no effect on task outcome
- You noted it during observation but can't articulate a problem statement

**Rule:** Don't include 0s in the findings report unless you're explicitly tracking "things we checked and ruled out." They dilute signal.

---

## Calibration Notes

### Severity vs. frequency

Frequency affects severity but doesn't determine it. Ask two questions:

1. Of the participants who hit this problem, how badly were they affected? (impact)
2. How many participants hit it? (reach)

A problem that blocks 1 participant completely is more severe than a problem that mildly annoys all 5.

| Impact per user | 1–2 participants | 3–4 participants | 5/5 participants |
|---|---|---|---|
| Task failure | 3 | 4 | 4 |
| Significant struggle | 2 | 3 | 3–4 |
| Minor confusion | 1 | 1–2 | 2 |
| No real impact | 0 | 0–1 | 1 |

This is a guide, not a formula. Use judgment.

### When to split vs. combine findings

**Combine** when: multiple observations are symptoms of the same root problem (e.g., users confused by two different labels in the same flow → one finding about terminology in that flow).

**Split** when: observations occur at different points in the flow, affect different tasks, or have meaningfully different recommendations.

### Avoid inflation

It's tempting to rate everything 3–4 to make the report feel urgent. Resist. If everything is critical, nothing is. A well-calibrated report with 1 severity-4 finding and 3 severity-2 findings is more credible and actionable than one where 8 findings are all rated 3 or 4.
