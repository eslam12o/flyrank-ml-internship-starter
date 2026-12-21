# FL-05 — Agent Concepts & MCP Basics

## Workflow vs agent
- A **workflow** follows steps I define in advance: collect facts, draft, check numbers, ask approval, publish, verify.
- An **agent** can choose tools and next steps toward a goal. That flexibility is useful only when the goal, allowed tools, budget, stop conditions, and approval gates are explicit.
- **MCP (Model Context Protocol)** is a standard way for an AI application to connect to tools/data through a server, instead of relying only on pasted text.

## Real example from my FlyRank ML work
The ML notebooks and paper were prepared locally, then specific files were pushed to my GitHub repository through a GitHub MCP-backed connector after I approved the repository selection and the exact submission. The important fluency lesson was not “the agent did it”; it was the guardrail chain:

1. Name the account/repository/branch.
2. Name the exact files.
3. Separate local preparation from external publishing.
4. Require approval before a write.
5. Verify the commit and the public paper URL.
6. Submit only the named assignment cards and verify each status.
7. Report Submitted honestly; do not call it Accepted.

## Tool map
| Need | Tool type | Human gate |
|---|---|---|
|Read repository/files|GitHub read tool|Confirm correct repo/account.|
|Push selected files|GitHub write tool via MCP connector|Approve exact files, branch, and message.|
|Publish static paper|GitHub Pages settings|I sign in and approve enabling Pages.|
|Submit assignment|FlyRank portal browser|Approve exact card, links, and notes.|
|Check status|Portal read-back|Report exact status, including blockers.|

## Failure modes and controls
- **Wrong account/repo:** stop; never publish to a similar name.
- **Secret leakage:** passwords/codes only through secure entry or my own takeover; never in chat or files.
- **Overclaiming:** verify status words exactly; Submitted is not Accepted.
- **Silent scope creep:** one named task at a time; new external action needs new approval.
- **Tool error:** inspect current state before retrying a write, because the first attempt may have succeeded.
- **Data leakage in ML:** exclude future/outcome fields; grouped validation beats a flattering random split.

## Agent upgrade path I would allow next
A read-only weekly checker that lists assignment status, broken public links, and missing evidence, then prepares a draft report. It would not publish, submit, message anyone, spend money, or change account settings. I would review the report and decide the next action.

## Evidence still required from Islam
- Screenshot from his own GitHub/FlyRank account showing the repository or Submitted status, with private details cropped out.
- If the card specifically requires connecting an MCP server in his own Claude/other account, he must do that account step himself and screenshot the connected tool list; this pack does not claim he personally configured a local MCP server.
- His one-sentence rule for when an agent may write externally.
