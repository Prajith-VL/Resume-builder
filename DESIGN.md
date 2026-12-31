# AI Resume Builder — v1 design

**Problem.** Students applying to multiple software roles spend hours tailoring the same resume and risk introducing unsupported claims, losing links or breaking the one-page layout.

**Target user.** Students and recent graduates applying for internships or entry-level software roles with an existing resume.

## Scope

1. Import a text-based PDF or DOCX and optional LaTeX source for links and layout preferences. Let the user correct and approve a reusable profile.
2. Compare one pasted job description with that profile. Flag eligibility conflicts, show evidence for matches and ask about missing facts. Report estimated alignment separately from actual qualifications.
3. Select relevant projects and draft editable bullets. Show changes, gaps and interview questions. Require a source or user confirmation for every factual claim.
4. Save versions and export editable LaTeX and a single-page, selectable-text PDF. Check contact links and extracted text. Ask before cutting content to fit.

**Non-goals.** Job discovery, automatic applications, application tracking, GitHub imports, mock interviews, arbitrary LaTeX execution, exact template replication and guaranteed ATS scores.

## Non-functional requirements

Proposed pilot targets, to be validated under load.

| Area | Acceptance target |
| --- | --- |
| Capacity | 100 accounts, 10 concurrent users, 3 simultaneous generations and 500 generations/month. Limit each file to 5 MB and each job description to 20,000 characters. |
| Latency | At pilot load, p95 under 300 ms for profile reads and saves, 2 s to acknowledge generation and 90 s from submission to preview, including queue time and excluding user input time. |
| Privacy | Require sign-in and owner checks on every document request. Encrypt stored and transmitted data. Exclude resume text from logs. Obtain consent before AI processing and omit contact details from AI requests. |
| Cost | Cap AI spend at ₹3 per generation including retries and ₹1,500/month across the pilot. Reserve budget before calls. If exhausted, pause generation and keep editing and saved exports available. |

## Failure modes

| Failure | Expected behavior |
| --- | --- |
| Invalid file or empty job description | Return 422 with the field and correction. Preserve valid inputs. Start no AI work. |
| Database unavailable | Return 503. Mark edits unsaved, retain them in the open tab and offer retry. Never acknowledge an uncommitted save. |
| AI timeout | After 30 s, retry once within budget. On a second timeout, mark the job failed and allow retry from the last saved step. |
| Duplicate submission | For the same user and request ID, return the existing job or result. Start no second run or charge. |
| Failed export checks | Block final export for unsupported claims, missing links, compilation errors or overflow. Identify the issue and retain the editable draft and last valid export. |
