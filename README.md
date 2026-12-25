# Job Hunter Agent

## Problem

Job searching manually is slow and repetitive. A candidate opens many job sites, reads every job description one by one, and still does not know which job actually matches their skills and experience level.

Most jobs on remote job boards are senior-level roles. An entry-level candidate wastes time applying to jobs where they have almost no chance, and misses the few jobs that are actually relevant for them.

## How Our Project Solves It

Job Hunter Agent automates the full process with a LangGraph multi-agent pipeline:

1. *Scout Agent* — Uses Playwright to fetch live jobs from RemoteOK for a given query, e.g. python.
2. *Analyst Agent* — Compares each job against the candidate profile extracted from their resume (PDF/DOCX) and gives a match score from 0 to 100 with a reason.
3. *Reporter Agent* — Returns a clean ranked table with title, company, score, reason, and apply link, so the candidate only applies to relevant jobs.

The scoring quality is also evaluated with an LLM-as-a-Judge on 10 jobs: 70% strict agreement and 100% tolerant agreement (±15), which shows the scores are reliable and not random.