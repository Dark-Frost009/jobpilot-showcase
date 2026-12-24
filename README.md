# JobPilot

Paste a job post and get a fit score, a one-page resume and a cover letter that use only
facts you have approved. JobPilot never applies or sends anything: you approve the exact
files first, and you submit them yourself.

**Stack:** Python, LangGraph, FastAPI, Next.js, Postgres, Docker, Azure Container Apps,
Groq (`gpt-oss-120b`), Langfuse, MCP, GitHub Actions.

| Check the extracted job | Approve the exact documents |
| --- | --- |
| ![Extracted requirements, each with its quote from the post](images/review-job.png) | ![Fit table, draft documents and cover letter waiting for approval](images/approve-documents.png) |

*Screenshots use a made-up candidate and job, with scripted model answers.*

## The problem

An AI that writes your resume can invent experience, and a job post is untrusted text that
can carry instructions for the AI. So in JobPilot the model reads and ranks, code writes
and checks, and a person decides.

## How it works

```mermaid
flowchart LR
    post[Job post<br/>untrusted text] --> intake[Read the post<br/>LLM + quote checks]
    profile[(Approved profile)] --> fit
    intake --> fit[Score the fit<br/>rules, no LLM]
    fit --> evidence{{You review<br/>the evidence}}
    evidence --> weak{{Weak fit?<br/>You decide}}
    weak --> draft[Pick approved claims<br/>LLM returns IDs only]
    draft --> render[Write DOCX and PDF<br/>code]
    render --> approve{{You approve<br/>the exact files}}
    approve --> files[Final files]
```

LangGraph runs these steps and saves each pause in Postgres, so a run can wait for your
decision and survive a restart.

## Measured results

| What | Result |
| --- | --- |
| Reading job posts | 10 of 10 fictional posts parsed, with every required skill found. The first version, with a smaller model on 6 of these posts, parsed 8 of 18 attempts |
| Prompt injection, model fully fooled | 16 attack posts: false text in a document fell from 6 to 0, changed job details from 16 to 4 |
| Prompt injection, real model | 0 of 16 attacks changed the result; no false warnings on 8 normal posts |
| Cover letters | 5 of 5 without an invented skill or number |
| Finding evidence in the profile | recall@3 on 40 held-out cases: 0.79 with a fine-tuned 33M-parameter embedding model (mean of 3 training runs), 0.62 before fine-tuning, 0.44 with keyword search |
| Cost | About $0.0007 to read a post at list price; hosting runs on free tiers |
| Tests | About 1,100 automated tests; tests and offline evals run on every pull request |

The test sets are small and were used while building, so these numbers catch regressions.
They are not a promise for unseen posts.

## Design choices

- **The model never writes facts.** It returns IDs of approved statements. Code builds the
  letter from them, so a made-up skill has no way in.
- **Every extracted field needs a quote** that appears in the post, or it is rejected.
- **Rules decide the fit**, not the model, so the same input gives the same score and a
  reason for each line.
- **Approval is tied to file hashes.** If a file changes after you approve it, it is not
  released.
- **No email or calendar access.** Follow-ups open as prefilled Gmail and Google Calendar
  links, and you press Send or Save.
- **Logs and traces hold metadata only:** steps, timing, tokens and error types, never job
  or profile text.
- **A small fine-tuned model finds the evidence.** It was trained on made-up examples written
  by an LLM, on a CPU, and shrunk from 133 MB to 34 MB so it runs on the free live site.
  Weak matches are hidden.
- **Measured, then left out:** a cheaper model for some steps, hybrid search and a reranker.
  None beat the simpler option.

## Known limits

- The injection phrase list is English. A note in another language can add a wrong skill to
  the parsed job, which you see and check. It cannot become a claim in a document.
- One user and one profile per deployment, behind a shared access code.

## About this repository

This page is a project overview. The code is in a private repository, and I am happy to
walk through it or give a live demo in an interview.
