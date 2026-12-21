# Prompt Ladder / FL-02 — One Layer at a Time

**Real task:** write a portfolio case-study card for the FlyRank ML project.  
**Rule:** each version adds exactly one layer. Outputs below are representative prepared examples, not screenshots of Islam's account; he should run the final prompt himself and attach that output.

## V0 — Weak baseline
**Prompt**
> Write an impressive description of my machine learning project for my portfolio.

**Typical output problem:** generic claims such as “cutting-edge AI solution” with no evidence, audience, metric, or limit.

## V1 — Add role
**Prompt**
> You are a skeptical hiring manager reviewing a junior ML portfolio. Write an impressive description of my machine learning project.

**What changes:** tone becomes more critical, but facts are still missing, so the model may invent impact.

## V2 — Add verified context
**Prompt**
> You are a skeptical hiring manager reviewing a junior ML portfolio. Write a project description using only these facts: 30,000 anonymized pages, 32 clients, grouped-by-client holdout with 7 unseen clients, HGB ROC-AUC 0.6616, Precision@100 0.70, transparent baseline ROC-AUC 0.5230 and Precision@100 0.52, test base rate 51.1%. The output is a human-reviewed refresh queue, not proof that refreshing causes recovery.

**What changes:** the card becomes evidence-led and stops claiming business impact that was not measured.

## V3 — Add audience and decision
**Prompt**
> You are a skeptical hiring manager deciding whether to interview a junior data/ML candidate. Using only the verified facts in V2, explain what decision the project supports, what skill it proves, and what it does not prove.

**What changes:** the text answers “why should I care?” instead of listing tools.

## V4 — Add format
**Prompt**
> You are a skeptical hiring manager deciding whether to interview a junior data/ML candidate. Using only the verified facts in V2, write: one headline, one 35-word summary, three evidence bullets, and one limitation line. No hype words.

**What changes:** a stranger can scan it in about 10 seconds; format exposes whether the claim is actually clear.

## V5 — Add constraints and self-check
**Final stranger-ready prompt**
> You are a skeptical hiring manager deciding whether to interview Eslam Reda for a junior data-analysis/applied-ML role. Write a portfolio case-study card using only these verified facts: 30,000 anonymized pages from 32 clients; grouped-by-client holdout on 7 unseen clients; histogram gradient boosting ROC-AUC 0.6616 and Precision@100 0.70; transparent baseline ROC-AUC 0.5230 and Precision@100 0.52; test base rate 51.1%; final queue contains 100 REFRESH_REVIEW, 900 REVIEW, and 29,000 MONITOR pages after a minimum prior-demand guard. State clearly that this prioritizes human review and does not prove refreshing causes traffic recovery. Format: headline, 35-word summary, three evidence bullets, one limitation. Do not invent clients, revenue, deployment, or certificates. Before answering, silently check every number against the facts; after the card, add “Numbers checked:” and list them.

## Honest comparison
- V0 optimizes adjectives.
- V1 improves viewpoint but not truth.
- V2 is the biggest jump: verified facts prevent invented impact.
- V3 connects evidence to a hiring decision.
- V4 makes the result usable.
- V5 adds guardrails and a number check, which matters more than sounding impressive.

## Reusable template
> You are a skeptical [audience] deciding [decision]. Use only these verified facts: [facts]. Write [format]. State [limitation]. Do not invent [forbidden claims]. Check every number before answering and list the numbers you used.

## Evidence still required from Islam
- Run V0 and V5 in his own AI account.
- Screenshot or exported chat showing both outputs.
- One sentence in his own words: which layer changed the output most and why.
