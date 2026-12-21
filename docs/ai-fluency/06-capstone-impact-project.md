# AI Fluency Capstone — Impact Project

## Title
**Proof, Not Decoration: an honest AI workflow for applied ML**

## One claim
I can use AI as a thinking and building partner while keeping evidence, validation, account actions, and final decisions under human control.

## Problem
Junior candidates often show tools and polished text but not judgment. In content/search work, a flattering model score can also mislead editors if validation leaks client identity or future information. The project therefore had two linked goals: build a useful refresh-prioritization artifact and prove the AI workflow behind it was honest.

## What was built
- A data contract for 30,000 anonymized pages from 32 clients.
- Leakage controls excluding trend/outcome and future-period fields.
- A transparent baseline score with reason codes.
- Model comparison on a grouped-by-client holdout: 7 unseen clients.
- A demand-guarded action queue: 100 REFRESH_REVIEW, 900 REVIEW, 29,000 MONITOR.
- A public paper and inspectable repository.
- A local AI Fluency portfolio page connecting workflow audit, proof statement, prompt ladder, stack choice, and agent/MCP guardrails.

## Evidence
- Paper: https://eslam12o.github.io/flyrank-ml-internship-starter/
- Repository: https://github.com/eslam12o/flyrank-ml-internship-starter
- HGB grouped holdout: ROC-AUC 0.6616, Precision@100 0.70.
- Transparent baseline: ROC-AUC 0.5230, Precision@100 0.52.
- Test base rate: 51.1%.
- Random-split HGB score was higher (ROC-AUC 0.7942, Precision@100 0.99) and was rejected as the headline because the same clients appeared in train and test.

## Impact, stated honestly
The immediate impact is a reviewable decision artifact and a reusable quality process, not measured traffic recovery or revenue. Editors would still inspect intent, seasonality, accuracy, internal links, and changes after data export. A future prospective test on a new export is required before claiming operational impact.

## AI workflow
1. **Delegation:** AI helped research, draft, code, and compare options.
2. **Description:** tasks were framed with exact facts, constraints, accounts, files, and approval gates.
3. **Discernment:** inflated validation, low-demand queue entries, and unsupported claims were rejected.
4. **Diligence:** secrets stayed out of chat/files, external writes were approved, statuses were read back, and Submitted was not presented as Accepted.

## Hardest thing that broke
The first top-100 queue looked strong until inspection showed median prior impressions of only 7.5. Small-demand pages can swing by percentage without mattering much to editors. Adding a minimum prior-demand guard changed the queue and made the artifact more useful.

## Build write-up
Plain HTML/CSS on GitHub Pages was chosen for the portfolio because the proof is static, mobile-readable, free, versioned, and maintainable in limited time. No-code was rejected for weaker ownership; a framework was rejected because dependency maintenance would not improve the current evidence.

## Demo script (3–5 minutes, to record by Islam)
1. **0:00–0:30:** “My claim is honest applied ML, not tool decoration.”
2. **0:30–1:30:** Open the paper; show problem, data, and leakage controls.
3. **1:30–2:30:** Show grouped validation and why the random-split number was rejected.
4. **2:30–3:30:** Show the action queue and demand guard.
5. **3:30–4:30:** Show one AI workflow artifact: prompt ladder or agent/MCP approval chain.
6. **4:30–5:00:** State limitation and next prospective test; invite contact on LinkedIn.

## Build-in-public story draft
I joined FlyRank to build proof, not collect another course badge. The most useful moment was rejecting a beautiful validation score because it leaked client identity across train and test. The grouped score was lower and more honest. AI helped me move faster, but the work only became credible when I checked numbers, added a demand guard, and kept publishing/submission decisions explicit. Next I want a prospective test on a new export before claiming real editorial impact.

## Keep-building plan
- Publish the local portfolio page after approval.
- Record the demo in my own voice.
- Add one prospective validation when a later data export exists.
- Turn the workflow audit into a reusable checklist for data projects.
- Complete Anthropic AI Fluency separately; do not claim it until the certificate exists.

## Capstone blockers before official submission
- Public portfolio URL: missing until `index.html` is published.
- Demo video URL: missing until Islam records/uploads it.
- Build-in-public story URL: missing until Islam posts it.
- Custom domain / FlyRank graduate badge / showcase: not done; do not claim them.
- Islam must review and approve every public claim and link.
