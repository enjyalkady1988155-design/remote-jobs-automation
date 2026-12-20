![Remote Jobs Automation](banner.svg)

# Remote Jobs — Job Search Automation (case study)

![Remote Jobs case study](docs/screenshot.svg)

A structured remote-job search system: role-family targeting, tailored application packs and a tracking pipeline. **Case study only** — CVs, cover letters and the live tracker are personal documents and are not published. This is deliberately **not** an auto-apply bot.

## What it does

Turns chaotic job hunting into a pipeline: pick role families first, keep a tailored CV variant per family, build an application pack per posting, and track every application from submission to interview with a dated next step.

## The problem

Remote job hunting across platforms is chaotic: one generic CV for every role, no tracking, no tailoring, and follow-ups that depend on memory. Volume without targeting produces rejections; targeting without tracking produces lost threads.

## How it works

1. **Target role families first** — two families chosen deliberately (Customer Success and Project Coordinator) instead of applying to everything.
2. **One CV variant per family** — each variant leads with the experience that family screens for, so tailoring starts from the right base instead of from scratch.
3. **Tailored pack per posting** — cover letter and application answers adapted to the specific posting, built from the matching family variant.
4. **Tracker pipeline** — every application recorded with stage (applied → screening → interview → outcome) so nothing depends on memory.
5. **Dated follow-up** — each live application carries a next step and date; stale threads surface instead of silently expiring.

## Quick start — case study: how the system worked

There is nothing to install here. To run the same system:

1. Choose 1–2 role families you can credibly fill; write one CV variant per family.
2. For each posting, assemble a pack (variant CV + tailored cover letter + answers) — never send the generic version.
3. Log every application in one tracker the day you send it, with stage and next-step date.
4. Review the tracker on a fixed cadence; follow up or close out stale applications.

## Example output

Illustrative application-pack checklist (not a real application):

```text
Posting:        <role> at <company>
Role family:    Customer Success
Pack:           CV variant (Customer Success) + tailored cover letter + answers
Tracker stage:  applied -> next step: follow-up on <date>
```

## Features (of the documented system)

- Role-family targeting instead of spray-and-pray applying
- Two maintained CV variants (Customer Success, Project Coordinator)
- Per-posting tailored application packs
- Single tracker from application to interview, with dated next steps
- Human-sent applications — no automated mass-applying, no platform scraping

## Tech stack

Process design, document tailoring, spreadsheet tracking. No code is published in this repository.

## Tests

No automated tests — this is a process case study. Verification is operational: the system is in active use for live applications (details private).

## Original vs ready-made

Job boards and tracker apps exist and are fine at listing postings and storing rows. What they do not do is decide your role-family strategy, maintain CV variants, or tailor each application — the parts that actually change response rates. The original work here is that operating system around the tools: targeting, variants, packs and follow-up discipline, kept deliberately manual where platforms require a human applicant.

## Status

Case study of a working personal system, in active use. Personal documents and the live tracker are intentionally not published, so outcomes are not claimed here.

## Privacy

This repository contains no CVs, no cover letters, no tracker data, no credentials and no personal contact details.

---
Part of the portfolio of **Enjy Alkady** — AI operations & automation for small businesses (Egypt / GCC). More projects: https://github.com/enjyalkady1988155-design
