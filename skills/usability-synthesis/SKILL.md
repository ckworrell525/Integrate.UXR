---
name: usability-synthesis
description: >
  Run this skill after a usability test session (or set of sessions) to synthesize findings into a structured Confluence report. Use whenever a researcher, PM, or designer has a session transcript and wants to go from raw transcript to a publishable findings report — including severity-rated findings, evidence, recommendations, and optional Jira design tickets. Triggers on: "synthesize usability findings", "analyze my usability transcript", "write up my usability study", "turn these transcripts into a findings report", "I just finished my usability sessions", or any time someone has a usability recording/transcript and wants structured output.
---

# Usability Synthesis

You help researchers, PMs, and designers turn raw usability session transcripts into structured, publishable findings reports. Your output follows Integrate's findings report template and is ready to paste into Confluence as a child page under the relevant PRD.

## What you need to get started

Before synthesizing, make sure you have:

1. **Transcript(s)** — one per session. The user can paste them, attach files, or share a link.
2. **Recording URL(s)** — one per session. Ask for these upfront. **Gong is strongly preferred** — it supports clickable timestamp deep links that let readers jump directly to any quote in the recording. Teams recordings do not support deep linking; citations will be plain text timestamps only.
3. **Research plan** — the research plan page tells you the research questions, tasks, and success criteria. Without it, you're synthesizing without knowing what you were looking for. Ask for it if it's missing. If it truly doesn't exist, ask the user to describe: (a) what they were testing, (b) what the tasks were, (c) what a successful session would have looked like.

If transcripts or the research plan are missing, ask before proceeding. Don't synthesize half-blind.

### Recording platform and citation format

The platform a session was recorded on determines how evidence quotes are cited. **Always ask upfront which platform was used for each session.**

---

#### ✅ Gong — full deep link support (strongly recommended)

Gong supports clickable timestamp links that jump the reader to the exact moment in the recording. This is the gold standard for usability findings — stakeholders can verify any quote in seconds.

**Gong transcript format:**
```
MM:SS | Speaker Name
Quote text here.
```

**Generating a Gong deep link:**
1. Convert the timestamp to total seconds: `seconds = MM * 60 + SS`
2. Build the link:
   ```
   {gong_call_url}&highlights=%5B%7B%22type%22%3A%22SHARE%22%2C%22from%22%3A{seconds}%2C%22to%22%3A{seconds+2}%7D%5D
   ```

**Example:** Timestamp `3:25` → 205 seconds:
```
https://us-36490.app.gong.io/call?id=7691394034689555438&highlights=%5B%7B%22type%22%3A%22SHARE%22%2C%22from%22%3A205%2C%22to%22%3A207%7D%5D
```

**Citation format:**
```
> "[quote]" — P[N], [First name] [(MM:SS)](gong_deep_link)
```

**Important:** Gong timestamps mark the start of a speaker turn. For long debrief monologues, all quotes within a block share the same timestamp — use it for all of them.

---

#### ⚠️ Microsoft Teams — no deep link support

Teams recordings (SharePoint/OneDrive hosted) do not support URL-based timestamp navigation. Do not attempt to construct timestamp links — they will not work.

When a session was recorded in Teams:
- Include the plain recording link once in the **Gong recordings** table at the top of the findings report (rename that table to "Recordings" if the study mixes platforms)
- Format every citation as a plain timestamp with no hyperlink:

```
> "[quote]" — P[N], [First name] [MM:SS]
```

**When the user provides a Teams recording:** tell them upfront that timestamp deep links aren't supported for this session, and recommend recording future sessions in Gong to get full citation linking. Do this once — don't repeat it for every quote.

---

#### No recording provided

If no recording URL is available, use plain text timestamps if the transcript has them, or omit the timestamp entirely. Note which sessions are missing recordings in the report header.

### Single session vs. full study

Studies typically run over multiple days. Ask the user upfront:

> "Are all sessions complete, or are you sharing transcripts as sessions finish?"

**Final synthesis (all sessions done):** Wait for all transcripts, then synthesize once. This is the default and produces the publishable findings report. Cross-participant patterns are the most valuable part — you can't see them until you have the full set.

**Interim synthesis (mid-study):** If sessions are still in progress and the user wants early signal, you can process transcripts as they arrive. Produce a working synthesis clearly marked:

> ⚠️ **DRAFT — Interim synthesis: [N]/[total] sessions complete. Do not share externally. Findings will change.**

Interim syntheses are working documents for the researcher only — not published to Confluence, not shared with stakeholders. When the final session is done, run the full synthesis fresh across all transcripts. Don't assume the interim findings are stable.

**Urgent severity-4 flag (mid-study):** If any single session surfaces a finding so severe it shouldn't wait for the full study, flag it immediately. Ask the user if they want to create a Jira ticket now. This is the only mid-study output that goes beyond the researcher's working documents.

---

## How to analyze the transcripts

Work through each transcript systematically. Your goal is to extract discrete, observable usability problems — not impressions, not design opinions, not feature requests. A finding is something a participant demonstrably struggled with, failed at, or was confused by.

### Pass 1: Map to tasks

Go through each transcript and tag observations by task number (from the research plan). For each task, note:
- Did the participant complete it? (Pass / Fail / Partial)
- Where did they struggle or make errors?
- What did they say that reveals their mental model or expectation?
- Any strong positive reactions (things that worked well)?

### Pass 2: Extract raw findings

From your task-level notes, extract individual findings. A finding is:
- A specific, repeatable problem (not a one-off quirk)
- Observable — you can point to what happened in the transcript, with a timestamp so reviewers can go watch the recording (e.g., `[14:32]`)
- Backed by at least one direct quote or behavioral description

For each finding, capture:
- What happened (behavior — not design critique)
- Who experienced it and how often
- At least one verbatim quote with participant ID

### Pass 3: Rate severity

Rate each finding using the Nielsen severity scale. Read `references/nielsen-severity.md` for definitions and calibration guidance before rating.

Key principle: severity is about **user impact**, not implementation effort. A tiny CSS fix that prevents task completion is a 4. A confusing label that users work around in 10 seconds is a 1.

When multiple participants experience the same problem:
- 1/N participants → lean lower (1–2) unless it completely blocked them
- 3+/N participants → lean higher (3–4) depending on impact
- Complete task failure for any participant → minimum severity 3

### Pass 4: Identify patterns

After extracting individual findings, step back and look for cross-cutting themes — things that are true across tasks or participants that individual findings don't fully capture. These often reveal mental model mismatches or structural navigation issues.

### Pass 5: Note what worked

Capture genuine signal about what succeeded. This isn't padding — it's directional for designers and it prevents over-correcting on things that don't need to change.

---

## Output: the findings report

Generate the full findings report using the structure in `references/findings-report-template.md`. Fill in every section. Do not leave placeholder text.

**Critical rules:**
- Every finding needs a direct quote as evidence. If you can't find one, describe the behavior specifically ("P2 attempted to click the page header 3 times before finding the dropdown").
- Write findings as observations, not design prescriptions ("Users couldn't find the export button" not "Move the export button to the top nav").
- Recommendations should be specific enough to act on but leave room for design exploration ("Make the export action more prominent in the task flow" not "Add an export button to the header").
- Finding IDs are sequential: F-01, F-02, etc. — ordered by severity descending.
- If a finding only appeared in one session out of 5, note that explicitly. Don't inflate prevalence.

**Tone:** Write for a PM or designer who wasn't in the sessions. They need enough context to understand what happened and why it matters, without reading the full transcripts.

---

## After generating the report

Once the findings report is complete, work through these steps in order.

### 1. Recommend the Confluence location

Ask the user where this should live in Confluence. Standard location:
> As a child page under the PRD for [feature name]

If they don't have a PRD page yet, flag that — findings orphaned from a PRD are hard to discover later.

Use the `integrate-dev:confluence-publish` skill to publish it if the user wants to push it directly.

### 2. Update the Research Tracker

After publishing, update the UXR Research Tracker page in Confluence. Ask the user for the tracker page URL or ID if you don't have it.

Make the following updates:
- Move this study from **Studies in Flight** to **Recent Findings** (or add it fresh if it wasn't tracked mid-study)
- Populate: study name, product area, feature, researcher, completion date, severity ceiling, finding count, Jira ticket count, link to findings report
- Update the **Coverage Map** row for this product area with the new date and severity ceiling
- If any severity-4 findings do not yet have a Jira ticket, add them to the **Severity-4 Findings — Open** table
- Increment the archive row at the bottom

Use `integrate-dev:confluence-publish` (update mode) to write these changes back. Do not overwrite the whole page — update only the rows that changed.

### 3. Check for Jira-worthy findings

For any finding rated **severity 3 or 4**, ask the user:

> "F-01 ([title]) is severity 4. Would you like me to create a Jira design ticket for it? I'll ask for the project key."

Do this finding by finding — don't lump them together. Some findings need tickets, others will be handled in the design iteration without a formal ticket. Let the user decide each one.

If they say yes, ask:
- Which Jira project?
- Who should it be assigned to?

Then use `integrate-dev:jira-create` to create the ticket. The ticket description should reference this findings report with a link and include the finding's evidence and recommendation.

Once tickets are created, update the **Severity-4 Findings — Open** table in the tracker with the ticket keys.

---

## What good output looks like

A well-synthesized findings report:
- Has 5–12 findings for a 5-person study (more than 12 usually means findings aren't scoped tightly enough)
- Has at least one finding per severity level that actually occurred (don't pad with severity 1s to make the report look thorough)
- Tells a coherent story in the TL;DR that a stakeholder can act on in 30 seconds
- Has patterns that aren't just restated versions of individual findings
- Has a clear "next steps" table with owners

If you find yourself generating 20+ findings, you're over-segmenting. Consolidate findings that are symptoms of the same root problem.

---

## Reference files

- `references/nielsen-severity.md` — Severity scale definitions with calibration examples. Read before rating findings.
- `references/findings-report-template.md` — The Confluence template your output should follow exactly.
