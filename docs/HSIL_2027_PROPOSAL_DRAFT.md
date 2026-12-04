# HSIL Hackathon 2027 — ShasthoNote AI Project Proposal Draft

> **Status:** Preparation draft only. This document is not an application submission, acceptance notice, clinical approval, or claim of measured impact. The application confirmation email identifies the Bangladesh, Dhaka hub and the event dates as 16–17 April 2027. Final participation is subject to the hub's selection decision and instructions.

## Working title

**ShasthoNote AI — Bilingual Consultation Readiness and Health-Information Continuity**

## One-sentence summary

A Bangla-English, patient-controlled workspace that helps people organise their health concerns, medicine and allergy context, reports, and questions into a concise, reviewable consultation brief—so that a conversation with a healthcare professional can start with clearer context.

## Fit with the HSIL 2027 theme

The hackathon theme is **Building High-Value Health Systems: Leveraging Artificial Intelligence**.

This concept approaches high-value care through preparation and communication rather than automated diagnosis. Fragmented patient-reported information can make consultations harder to navigate, especially when documents, dates, medicine lists, and questions are spread across different places or when people are more comfortable communicating in Bangla than in English.

ShasthoNote AI aims to make relevant information easier for a patient to organise and explain. It does not claim to reduce clinical workload, improve health outcomes, or increase efficiency until those effects are evaluated in an appropriate real-world study.

## Problem statement

Before a consultation, a patient may need to remember and explain:

- What changed, when it began, and how it has changed.
- Existing medicines, allergies, and relevant personal context.
- Which reports or measurements relate to the current concern.
- What they want to ask the healthcare professional.

These details are often recorded in separate notes, paper reports, messages, or memory. Language and health-literacy barriers can make it more difficult to communicate a concise history. Important details may be omitted or difficult to locate during a short appointment.

## Proposed solution

ShasthoNote AI organises user-entered information into a **patient-reviewed consultation preparation pack**.

The proposed workflow is:

1. **Capture:** The user records concerns, dates, context, current medicines/allergies, and questions in Bangla or English.
2. **Organise:** The workspace groups the user's notes, appointments, documents, and self-recorded measurements into a timeline.
3. **Prepare:** AI may help turn selected user-entered notes into a structured draft with clear sections and references to the source notes.
4. **Review:** The user checks every statement against the original information and edits or removes anything inaccurate.
5. **Share by choice:** The user may export a concise brief to discuss with a healthcare professional. No information is shared automatically.
6. **Continue:** After the visit, the user can record follow-up questions or appointments in their own workspace.

## Intended users and setting

- People preparing for an outpatient consultation.
- Bangla-speaking users who prefer a bilingual way to organise health information.
- Caregivers helping a family member prepare questions and collect documents, where the patient has agreed to that help.
- Healthcare professionals who choose to review a patient-prepared summary as one input to a consultation.

This is a patient-facing preparation concept, not a clinical workflow replacement or an electronic health-record integration.

## Existing project foundation

The current ShasthoNote AI repository describes a prototype with code for:

- Bangla-English consultation notes and patient/clinician-facing summary flows.
- Document upload and selected-content explanation requests.
- Appointment organisation and printable visit packs.
- User-entered measurement and medication schedule tracking.
- Research and learning tools based on selected material.
- Firebase Authentication, Firestore-backed records, and account-scoped data access.
- Optional Gemini-backed endpoints with a consent-cookie control.

These are **repository-described capabilities**. The README and engineering review explicitly state that code being present does not prove live Firebase/Gemini integration, deployment, clinical validation, or complete end-to-end behaviour. Those limitations must remain visible in the hackathon demo and pitch.

## Proposed hackathon MVP

Prioritise a small, testable experience rather than expanding every feature.

### Must-have

- A clear Bangla-English intake form for concerns, timeline, relevant context, medicines/allergies, and consultation questions.
- A source-linked consultation brief generated from selected synthetic or user-entered notes.
- A review screen that lets the user edit, remove, or reject every AI-suggested statement.
- A simple timeline showing the original note date and the source of each item.
- A downloadable, privacy-conscious one-page summary.
- Clear labels distinguishing user-entered facts, extracted document text, synthetic demo records, and AI-generated draft wording.

### Nice-to-have only if the core flow is stable

- A patient-controlled selection screen for what to include in an export.
- A plain-language explanation of unfamiliar terms from a selected source passage.
- A low-connectivity-friendly way to reopen previously loaded, non-sensitive demo content.

Do not build automated triage, diagnosis, risk prediction, treatment recommendations, or medication changes as part of this hackathon concept.

## AI's bounded role

AI is an optional drafting aid. It may organise selected text into a structured summary or explain wording from a selected source passage. It must not:

- Diagnose a condition or predict an individual health outcome.
- Recommend, start, stop, or alter medication or treatment.
- Convert missing information into assumed facts.
- Present an uncertain extraction as a verified result.
- Replace a clinician's judgement or emergency service.

Every AI-produced statement should be visibly labelled as a draft, linked to the source note or selected passage where possible, and editable by the user. If a source cannot be identified or the information is ambiguous, the product should show that uncertainty rather than invent an answer.

## Privacy, safety, and trust requirements

- Use synthetic records for public demos and judging unless a formally approved process permits otherwise. Do not place identifiable patient information in the public repository, issue tracker, screenshots, demo video, or presentation.
- Collect only the information necessary for the selected consultation brief.
- Keep the workspace private by default. No automatic sharing, public links, or third-party analytics containing health details.
- Explain what selected content is sent to an AI provider before an AI request; provide a meaningful opt-out.
- Keep API keys on the server. Never put secrets in a browser bundle or Git commit.
- Preserve original user-entered notes separately from AI-generated drafts.
- Make export selective and user initiated; explain that deleting an export from the app cannot remove copies already saved elsewhere.
- Do not call the system clinically validated, certified, diagnostic, or production-ready.
- Direct urgent or emergency concerns to appropriate local emergency services and qualified professionals; do not use the AI assistant as an emergency response service.

The repository's current privacy, security, and deployment limitations must be reviewed before presenting any real-person data flow.

## Evaluation plan for the hackathon

Use synthetic scenarios and volunteer usability feedback only where permitted by the organisers and with appropriate consent. Do not claim clinical impact from a small hackathon test.

Suggested prototype measures:

| Measure | How to assess it | What it can and cannot show |
|---|---|---|
| Task completion | Can a tester prepare and export a brief from a synthetic case? | Basic usability, not clinical benefit |
| Preparation time | Record time for a defined synthetic task, with and without the prototype | Early workflow signal only |
| Source traceability | Check whether each summary item points to a source note or is marked uncertain | Whether the draft is auditable |
| Omission/error rate | Compare the generated draft with a synthetic reference checklist | Prototype extraction/summary quality, not diagnostic accuracy |
| User control | Check whether a tester can edit, remove, or decline AI suggestions | Whether review controls are usable |
| Language clarity | Ask bilingual reviewers to identify unclear or mistranslated phrases | Language quality for tested examples only |

Record the number of scenarios, test conditions, and failures. Do not generalise from a tiny sample to the wider population.

## Two-day build plan

### Before the event

- Confirm selection, hub instructions, team status, and the official judging criteria.
- Freeze a narrow MVP and prepare synthetic demo cases.
- Verify the deployed demo, authentication assumptions, export flow, and privacy notice.
- Prepare a short screen-recording fallback in case the venue network is unreliable.

### Day 1 — 16 April 2027

- Agree on one user journey and acceptance criteria.
- Implement or stabilise bilingual intake and source-linked brief generation.
- Add the mandatory review/edit/remove flow.
- Add synthetic test cases and measure basic task completion.
- Conduct a safety and privacy review before connecting any external AI provider.

### Day 2 — 17 April 2027

- Stabilise the one-page export and demo data reset.
- Run the evaluation checklist and record actual results.
- Fix high-impact usability and correctness issues.
- Prepare a demo showing original notes, AI draft, human review, and final export.
- Present only verified implementation and measured results.

## Demo outline (approximately 3 minutes)

1. **Problem (25 seconds):** Show how a synthetic patient's information is spread across multiple notes and reports.
2. **Capture (35 seconds):** Enter a short concern timeline and consultation questions in Bangla or English.
3. **Prepare (45 seconds):** Generate a structured draft and show the source links.
4. **Human review (40 seconds):** Correct one item, remove another, and show the uncertainty label.
5. **Export (25 seconds):** Select which sections to include and generate a one-page consultation brief.
6. **Trust (10 seconds):** State the limits: no diagnosis, no prescribing, synthetic demo data, and no clinical validation.

## Draft pitch (approximately 90 seconds)

"ShasthoNote AI is a bilingual consultation-readiness workspace. People may have their concerns, report dates, medicine lists, and questions spread across paper documents and separate apps. That makes it harder to prepare a clear account before a consultation, particularly when a person is more comfortable communicating in Bangla.

Our prototype helps users organise their own information and prepare a concise, source-linked consultation brief. AI is used only as a drafting aid: the user can inspect, edit, or remove every suggested statement before choosing to export it. The original notes remain separate, and the product does not diagnose, prescribe, or replace a healthcare professional.

For this hackathon, we will evaluate the prototype using synthetic scenarios and transparent measures such as task completion, preparation time, source traceability, and summary errors. Our goal is a practical, privacy-conscious way to help people arrive at healthcare conversations better prepared—not an automated clinical decision-maker."

## Team and submission details to complete

Do not invent these fields. Complete them only after the hub confirms selection and the team is final:

- Team name:
- Team members and each member's application status:
- Local hub contact / mentor:
- Agreed roles:
- Official judging criteria:
- Final demo URL:
- Final repository commit:
- Test scenarios and actual results:
- AI-use disclosure:
- Any required consent, privacy, or safety forms:

## Pre-submission checklist

- [ ] Check the hub's acceptance email and official participant instructions.
- [ ] Confirm every team member has submitted an application with the same team name, if applying as a team.
- [ ] Confirm judging criteria, demo duration, deliverables, and in-person attendance requirements.
- [ ] Verify the deployed demo and record the exact tested commit.
- [ ] Test the full synthetic-data journey from intake to reviewed export.
- [ ] Test Bangla and English wording with appropriate reviewers.
- [ ] Confirm AI consent, data minimisation, source traceability, and fail-closed behaviour.
- [ ] Remove all secrets, personal data, and identifiable health information from the repo and demo assets.
- [ ] Record actual tests, limitations, and AI assistance honestly.
- [ ] Do not claim clinical outcomes, clinical validation, or production readiness.

## References within this repository

- [README.md](../README.md) — current project description and setup.
- [ARCHITECTURE.md](../ARCHITECTURE.md) — data flow and system structure.
- [PRIVACY.md](../PRIVACY.md) — privacy boundaries.
- [SECURITY.md](../SECURITY.md) — security notes.
- [FEATURE_ROADMAP.md](../FEATURE_ROADMAP.md) — implementation status and remaining verification.
- [docs/AI_DISCLOSURE.md](./AI_DISCLOSURE.md) — truthful AI-use disclosure.

---

**Reminder:** The HSIL application confirmation is not an acceptance. Participation in the event is stated to be free and equity-free; travel, accommodation, and personal expenses for the in-person Dhaka hub are the participant's responsibility.
