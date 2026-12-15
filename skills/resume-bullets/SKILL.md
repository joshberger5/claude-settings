---
name: resume-bullets
description: Rules for writing or editing resume bullets for SWE and AI Forward Deployed Engineer roles. Use whenever drafting, shortening or reviewing resume bullet points.
---

# Resume Bullet Writing Rules (SWE / AI FDE, ~2.5 YOE)

Applies to bullets for my internship and full-time role. Written for FAANG SWE and AI Forward Deployed Engineer (Palantir-style) targets.

Sourcing note: the XYZ formula comes from Google recruiter guidance. Most FDE resume advice comes from interview-prep and resume-service companies, not from Palantir, OpenAI or Anthropic; their own job postings describe the role, not how to write a resume. The 1-2 line limit is sourced (Emory career center, TopResume). The no-coworker-comparison rule comes from Claude and the three people who reviewed my resume, not published guidance. The no-unmeasured-numbers rule is my own. See "Sources and biases" at the end.

## Voice
- Implied first person. No "I", "we", "my", "our". Ask a Manager confirmed in Aug 2026 that the convention still holds. (The Aced/Exponent FDE guide says write "I" instead of "we"; show ownership through the verb instead.)
- Past tense for anything completed, including work shipped in my current role. Present tense only for work still in progress. (Wake Tech career center: achievements in the current job use past tense. The Muse career coach: past-tense bullets can sit under the current job.)
- Show ownership through the verb: Built, Designed, Shipped, Owned, Led, Migrated, Automated.
- Don't open with "Responsible for", "Worked on", "Helped with", "Participated in".
- Don't repeat the same opening verb within a role.
- Never compare myself to coworkers or imply others failed. Describe my own actions and the result. (Source: Claude and three human resume reviewers, see Sources and biases.)

## Structure
- SWE bullets use Google's XYZ pattern: Accomplished [X] as measured by [Y], by doing [Z]. Example: Cut API p95 latency from 800ms to 320ms by adding caching and removing redundant database calls.
- FDE-leaning bullets: verb first, same as SWE bullets, with customer or stakeholder context added. Pattern: [Verb] + [what was built or owned] + [stakeholder and constraint] + [measured outcome]. (Aced/Exponent FDE guide uses this order and does not say to lead with the problem.)
- Use the full XYZ structure on the strongest 3-5 bullets. Sources disagree on whether every bullet needs it (Bock says every accomplishment; Auburn's write-up warns against pasting the formula onto every line). Supporting bullets can be shorter but still lead with a result or clear scope.
- Each bullet is 1-2 lines. One idea per bullet. (Emory career center: 2 lines is a typical max. TopResume: no more than one to two lines.)
- Bullet count: guides suggest 3-5 per role, and one ex-Meta recruiter guide says 3 or fewer. Apply these counts only when the resume lists multiple roles. Merge or cut the weakest bullets before trimming words.
- Count matters less with only one full-time position. What matters is that every bullet is strong: evaluators average rather than add, so adding mildly favorable information to highly favorable information lowers the overall impression (Weaver, Garcia and Schwarz, "The Presenter's Paradox," Journal of Consumer Research, 2012). Replace a bullet that is clearly weaker than the rest with a stronger one instead of cutting it to hit a number.

## Content
- Lead with the outcome, not the activity.
- Include scale where it exists: requests/sec, users, data volume, teams served, latency, cost, reliability, time saved.
- Show what I personally designed or decided, not just what the team did.
- For FDE: production deployment, integrations with messy or legacy systems, working directly with stakeholders and across teams, and for AI work: evaluation, rollout, reliability, access control. (Sourced from OpenAI's own FDE postings: production rollout, prototype to stable production, success measured by adoption and eval-driven feedback, and judgment on AI evaluation, security and reliability. Resume guides from IGotAnOffer, Scaler and Infinite Resume also say to show evaluation and reliability work.)
- Mirror keywords from the target posting only where they are true.
- Cut fluff words ("successfully", "various", "robust", "cutting-edge") unless backed by evidence. ("Successfully" is sourced; the other three are my own picks.)

## Metrics
- Use exact figures. Never estimate or invent.
- Only use numbers that were actually measured or recorded. No estimated durations or counts.
- State the before and after (800ms to 320ms) or the percentage, not just "improved".
- If no number exists, use concrete scope instead (number of services, teams, endpoints).

## Sanitization
- No internal system, service, proxy, project, or product names. Use generic descriptions.
- No client, customer, or employee names, and no internal URLs.
- Keep technical metrics. For confidential business figures, use a relative figure or range.

## Quality bar
- Every bullet must be defensible in an interview: the design, the tradeoffs, and how the metric was measured.

## Before / After

### 1. Priority-1 outage
- Before: Pinpointed the failure in 30 seconds in a priority-1 outage that broke cross-system sync for every client after the tech leads had been stuck for hours; ran the full four service UI-to-Kafka path locally to rule out application logic and demoed it to the team, traced the cause to a library upgrade that broke a case-sensitive message header, and shipped case-insensitive header handling across two services so the upgrade could be reapplied.
- After: Pinpointed the cause of a priority-1 outage that broke cross-system sync for every client by running the four-service UI-to-Kafka path locally; shipped case-insensitive Kafka header handling across two services so the library upgrade could be reapplied.
- Alignment with research:
  - Voice: leads with a past-tense verb, no pronouns.
  - XYZ: X is the resolved outage, Z is the local reproduction and the fix. Y is the severity (priority-1, every client) because no measured number is recorded.
  - Weakness: it has no measured metric, so it only partly meets XYZ. Add a number if one exists (outage duration, number of clients or messages affected, time to resolution from incident records).
  - Metrics: the "30 seconds" figure was never measured, so it was removed.
  - Length: cut from about four lines to about two.
  - Tone: the "tech leads had been stuck" comparison was removed (Claude and three resume reviewers flagged it).

### 2. Metadata drafting tool (split into two bullets)
- Before: Enabled a 62-person team across two departments to close 96 metadata tickets in a one-day push, eliminating 30 to 45 minutes of manual work per ticket, by building the Java RAG pipeline and Claude 3.7 Sonnet API integration behind a tool that drafts metadata for legacy mainframe UI fields, grounded on 34,000+ field descriptions extracted in Python by matching 3,100+ HTML documentation pages to 1,700+ views despite no shared identifiers.
- After:
  - Enabled a 62-person team across two departments to close 96 metadata tickets in one day, saving 30–45 minutes each, by building a Java RAG pipeline with Claude 3.7 Sonnet that drafts metadata for legacy mainframe UI fields.
  - Extracted 34,000+ field descriptions in Python by matching 3,100+ HTML pages to 1,700+ views with no shared identifiers, grounding the tool's output.
- Alignment with research:
  - XYZ: X is 96 tickets closed in one day, Y is 30–45 minutes saved per ticket, Z is the RAG pipeline and Claude integration.
  - One idea per bullet: the original packed the outcome and the data-extraction work into about five lines, so it is split.
  - FDE fit: "across two departments" is kept because FDE guides weight stakeholder and cross-team scope.
  - Keywords: RAG and Claude are named, which is relevant for AI FDE roles.

### 3. Reopening closed tasks
- Before: Shipped reopening closed tasks across four services before a client's production launch deadline, including syncing with a legacy mainframe task system, and fixed two bugs it exposed: a stale API contract that turned any list containing a reopened task into a 500, and an infinite Kafka retry loop triggered by a stale message schema, which I made non-retryable before it reached production.
- After: Delivered task reopening across four services, including mainframe sync, in time for a client's production launch; fixed two bugs it exposed: a stale API contract that caused 500s on any list with a reopened task, and an infinite Kafka retry loop.
- Alignment with research:
  - Voice: the "I" is removed.
  - Outcome-first: it now leads with delivery against a client deadline, not just "shipped".
  - Weakness: it has no measured metric, so it only partly meets XYZ. Add a number if one exists (users, tasks, or requests affected).
  - Detail kept: the 500 and retry-loop details stay because they show debugging depth.

## Sources and biases

Primary sources (employers and recognized authorities):
- Laszlo Bock, "My Personal Formula for a Winning Resume" (LinkedIn, Sep 2014). Origin of XYZ. Bias: one company's former HR head, written in 2014, not SWE-specific.
- Ask a Manager, "are we still not supposed to use 'I' or 'my' on a resume?" (Aug 2026). https://www.askamanager.org/2026/08/are-we-still-not-supposed-to-use-i-or-my-on-a-resume.html Bias: independent columnist, sells nothing here, but writes for general office jobs, not tech.
- OpenAI FDE job postings (Dec 2026), e.g. https://openai.com/careers/forward-deployed-engineer-(fde)-sf-san-francisco/ and https://openai.com/careers/forward-deployed-engineer-%28fde%29-healthcare-sf/ Bias: recruiting copy that describes the job, not resume advice; aimed at 5+ years of experience.
- Palantir FDSE postings on jobs.lever.co. Same caveat: they describe the role, not the resume.
- Anthropic FDE postings on job-boards.greenhouse.io. Aimed at 4+ years of experience.
- Weaver, Garcia and Schwarz, "The Presenter's Paradox," Journal of Consumer Research 39(3), 2012, pp. 445-460. https://doi.org/10.1086/664497 Bias: peer-reviewed, sells nothing, but its studies used product bundles, fines and gifts, not resumes; no resume-specific test was found.

University career centers (no product to sell, but written mostly for students, not tech):
- Emory (1-2 lines): https://cpd.emory.edu/resources/creating-impressive-resume-bullets/
- Illinois, Wake Tech (tense); BU, UC, Marshall, SLU ("Responsible for", repeated verbs); Auburn (XYZ caveat).

Interview-prep and resume companies (sell a product; treat as common practice, not proof):
- Aced/Exponent FDE resume guide: sells FDE interview prep.
- Formation ex-Meta/Google recruiter guide (last modified May 2024): sells an interview-prep program; older than the rest.
- IGotAnOffer, Scaler, Infinite Resume (AI FDE evaluation/reliability): coaching, edtech and resume-builder businesses.
- TopResume, Teal, Enhancv, Resume Genius, Huntr: resume writers or builders.
- Tech Interview Handbook: free guide, but links to a paid resume handbook.
- techinterview.org (NDA guidance): publisher unknown.

Non-published sources:
- No-coworker-comparison rule: a Claude session (Dec 14, 2026) and three people who reviewed my resume. Bias: personal opinions, not hiring data. The Claude session agreed with a friend's feedback rather than citing a source.
- No-unmeasured-numbers rule: my own.
