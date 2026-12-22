# SaaS model audit: a 19-test method

How I audit SaaS forecast models before they reach a board pack. The output is an issue log a CFO can act on.

A showcase of the method, not a download.

## The problem

Forecast models fail quietly: a balance check can pass while cash is wrong. In the fictional model below, FY2027 showed break-even EBITDA. With the formula errors fixed it was about EUR 1.3M negative.

## How it works

19 fixed tests, run in order on every model, reading formulas and not just values. Two rules:

- A finding needs the cell, what it does, what it should do and the tie-out it breaks
- Anything I cannot prove from the model goes under "To verify"

Tests and default severities: [CHECKLIST.md](CHECKLIST.md)

## What an audit delivers

**1. Coverage.** All 19 tests, each marked Pass, Fail, Partial or Not applicable. Nothing is skipped silently.

![Coverage](example/01-coverage.png)

**2. Issue log.** One row per finding: test, cell, severity, impact and the fix.

![Issue log](example/02-issue-log.png)

**3. Reported vs corrected.** What the findings do to the headline numbers.

![Reported vs corrected](example/03-reported-vs-corrected.png)

**4. CFO bottom line.** What changes in the story and what must happen before the board pack.

![CFO bottom line](example/04-cfo-bottom-line.png)

Corrected figures are provisional. Two points sit under "To verify", not as errors:

- **V-01, billings.** The renewal share is applied to opening ARR that already includes customers invoiced earlier in the year. A cohort check gives about EUR 696,000 less deferred revenue at FY2027 Q4, so corrected cash is probably too high by a similar amount.
- **V-02, equity.** EUR 1.5M of new equity lands in FY2027 Q1 with no evidence in the model. Without it, FY2027 closing cash is EUR 1.79M at the 24% win rate.

Full workbook, including the To verify list: [example workbook](example/LindenCloud_FICTIONAL_model_audit.xlsx)

## How it is tested

I run it on a fictional company, LindenCloud, whose model has 12 planted errors and an answer key. Result: 12 of 12 caught.

The first run caught one error, US deferred revenue translated in the wrong direction, by judgement only. I added a rate direction check to the multi-entity test (v1.1) and re-ran the same model. The checklist now catches it.

AI does the execution. I decide which tests matter, what counts as an error and how severe it is.

## In this repo

- [CHECKLIST.md](CHECKLIST.md): the 19 tests
- [example/](example/): the four outputs above and the full workbook
- [prompts.md](prompts.md): the scheduled agent that runs the audit on weekday mornings, scrubbed of IDs and names

Not published: the step-by-step procedure and red flags behind each test. All data is fictional.

## Work with me

I build and review FP&A models for SaaS companies: [currentfpna.com](https://currentfpna.com)

Melissa Lim Current FP&A Consulting
