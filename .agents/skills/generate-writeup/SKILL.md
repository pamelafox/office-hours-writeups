---
name: generate-writeup
description: "Generate a structured Q&A write-up from a weekly Python + AI Office Hours recording. Use when asked to create an office-hours write-up, extract questions and answers, or process a recording for a specific date."
argument-hint: "Office-hours date (YYYY-MM-DD) and, if needed, the YouTube URL"
---

# Generate Office Hours Write-up

Create an easy-to-read, searchable Q&A write-up for a weekly Python + AI Office Hours recording.

## Inputs

- The office-hours date, normally supplied as `YYYY-MM-DD`
- The YouTube URL, either supplied by the user or available in that date's existing files

If the date is not explicit, infer it only when the target date is unambiguous from the current context or existing office-hours directory. Otherwise, ask for it.

## Procedure

1. If `office-hours/YYYY_MM_DD/transcript.md` already exists, use it. Otherwise, use the `youtube-transcript` skill to fetch the recording transcript with timestamps and save the unmodified result there.
2. Use the `youtube-live-chat` skill to fetch the live chat. Save it as `office-hours/YYYY_MM_DD/live_chat.md`. If YouTube has no chat replay, check `raw.md` for pasted Discord chat and use that as supplemental context.
3. Read the transcript and chat, identify the main questions and answers, distinguish follow-up questions from new topics, and identify substantive discussions, demos, and announcements that are not questions.
4. Write `office-hours/YYYY_MM_DD/questions_answers.md` using the format below.
5. Check that every heading has the correct timestamp link (seconds in `&t=` must equal the `MM:SS` label) and that factual claims and shared links are grounded in the transcript or chat.
6. When the speaker hedges a claim about how Microsoft products work or integrate (for example, "I believe" or "I think"), verify it with the Microsoft Learn MCP tools when available. If the docs confirm it, state it with a link to the doc. If the docs refine it, use the more precise version. If you can't verify it, keep the hedge.
7. Review for unnecessary speaker-led narration. Rewrite it as direct explanation where possible, while preserving meaningful attribution and uncertainty.

## Output Rules

- Begin with a descriptive title such as `# July 21, 2026 Office Hours Q&A`.
- Use `##` headings for main questions and `###` headings for follow-up questions.
- When a substantive segment is not a question, use a descriptive `## Discussion: ...`, `## Demo: ...`, or `## Announcement: ...` heading in the appropriate place in the session chronology. Subtopics within a discussion or demo may use descriptive `###` headings.
- Write question headings that capture what the asker actually wanted to know, using specific, searchable terms. Avoid vague headings like "What about the knowledge?"
- Keep a topic together even when its answer arrives later in the session. For example, if a question is asked at 29:02 but answered at 35:14, keep it in one section and add a `###` heading with its own timestamp for the later answer.
- Put a linked video timestamp immediately below every `##` or `###` heading, and only there. Never leave a bare timestamp without a heading.
- Summarize answers clearly rather than reproducing the transcript verbatim.
- Add inline links to natural words or phrases in the answer text.
- Add a `Links shared:` list only for links that do not have an obvious inline anchor.
- Remove locale segments such as `/en-us/` from Microsoft Learn links (use `https://learn.microsoft.com/azure/...`, not `https://learn.microsoft.com/en-us/azure/...`).
- Foundry IQ and Azure AI Search are the same product, so always call it Foundry IQ. You may add "(Azure AI Search)" in parentheses on the first reference in the body text, but never in headings. This applies even when the speaker or a doc says "Azure AI Search."
- Do not include upcoming events as a write-up section.
- Only link public URLs. `raw.md` open tabs often include private links (OneDrive, SharePoint, Azure portal, localhost, StreamYard), so skip those.
- Preserve meaningful caveats, uncertainty, and distinctions from the spoken answer.

## Writing Style

- Write a useful reference for readers, not a report of what the speaker said. Lead with the answer, fact, explanation, or recommendation.
- Avoid repetitive speaker-led framing such as "Pamela discussed," "Pamela highlighted," "she explained," and "she recommended." Do not merely replace these with passive phrases like "it was discussed."
- State supported facts directly. Present advice directly when its meaning does not depend on who gave it.
- Keep attribution where it matters: personal experience, opinions, participant anecdotes, disagreements, or unconfirmed expectations. Do not turn tentative claims into established facts.
- Don't name participants. Refer to them generically, such as "a participant" or "one attendee." Pamela and colleagues she quotes may still be named when attribution matters.
- Don't add recommendations, steps, or analysis that weren't in the session, even if they seem helpful. Clarifying how the session's advice applies is fine. Inventing new advice is not.
- Prefer present tense for current capabilities and general guidance. Use past tense for events and observations from the session.

Examples:

- Instead of "Pamela discussed the arrival of Model X in Foundry," write "Model X is now available in Foundry."
- Instead of "Pamela recommended starting with expected outputs," write "Start with expected outputs."
- Keep "Pamela had not tested this herself" or "A participant reported a tenfold speedup" because the attribution limits the claim.
- Instead of "Pamela said both products integrate both ways" (spoken as "I believe…"), verify it in the docs and state the precise documented behavior, or keep it hedged: "Pamela believed…".

## Format

```markdown
# Month D, YYYY Office Hours Q&A

## Question 1?

📹 [12:34](https://youtube.com/watch?v=VIDEO_ID&t=754)

Answer to question 1 with a natural [inline link](https://example.com).

Links shared:

* [Link without a natural inline anchor](https://example.com)

### Follow-up question 1a?

📹 [15:20](https://youtube.com/watch?v=VIDEO_ID&t=920)

Answer to the follow-up question.

## Question 2?

📹 [18:45](https://youtube.com/watch?v=VIDEO_ID&t=1125)

Answer to question 2.

## Demo: Using a new agent tool

📹 [24:10](https://youtube.com/watch?v=VIDEO_ID&t=1450)

Summary of what the demo showed.

## Discussion: Agent security practices

📹 [31:05](https://youtube.com/watch?v=VIDEO_ID&t=1865)

Summary of the discussion, including uncertainty and differing viewpoints.

## Announcement: New Python release

📹 [45:30](https://youtube.com/watch?v=VIDEO_ID&t=2730)

Summary of the announcement.
```