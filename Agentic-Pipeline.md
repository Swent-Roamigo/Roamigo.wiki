# Agentic pipeline

We build Roamigo with AI coding agents next to people. This page is the summary; the full version, with every step, is [docs/agentic-workflow.md](https://github.com/Swent-Roamigo/Roamigo/blob/main/docs/agentic-workflow.md).

**Principle.** A person owns every line that is merged. AI-generated code follows the same architecture, test and review rules as human code, and AI assistance is acknowledged in commits and pull requests.

## The pipeline

Issue, then plan and read, then implement with tests, then verify locally, then **self-review**, then draft pull request, then green CI and Sonar, then teammate review, then merge.

The pipeline lives in the repository, so any Claude Code session that opens it follows it:

| Piece | Purpose |
|---|---|
| `CLAUDE.md` and `AGENTS.md` | Rules and conventions, loaded at the start of every session. Nested `AGENTS.md` files add rules for one area. |
| Skill `implement-task` | Read the issue and code, settle open decisions, implement the smallest change with tests |
| Skill `self-review` and agent `code-reviewer` | A fresh-context review of the diff against the [review checklist](https://github.com/Swent-Roamigo/Roamigo/blob/main/docs/review-checklist.md); every finding is verified before it is fixed |
| Skill `open-pr` | Template, issue link, no priority label, no private links, draft until green |
| Skill `review-teammate-pr` | Gate first, checklist, `Important`/`Question`/`Nitpick` prefixes, stale-review check |
| Skill `add-callable` | Function, rules, Android service and the allowed **and** refused tests, plus the deploy note |
| `pr-gate.sh` | Exits 0 only when the required checks (`CI`, `Priority label`, `SonarCloud Code Analysis`) have all reported and passed on the pull request's current head |
| Guard hook | Refuses pushing to `main` (also a bare `git push` while on it), committing secrets (also through `git add -A`), setting priority labels, session links, closing or merging pull requests, and approving a pull request that is not green. A precaution against accidents, not a security boundary; branch protection and CI remain the real enforcement |

## Other agents (Codex and others)

The rules (`AGENTS.md`), the procedure and the gate script work with any agent. Skill discovery, the reviewer subagent and the guard hook are Claude Code specific. With another agent, follow the same steps by hand and run `pr-gate.sh` yourself before approving; the forbidden-command list is **not** enforced there. Details: [Using it with another agent](https://github.com/Swent-Roamigo/Roamigo/blob/main/docs/agentic-workflow.md#using-it-with-another-agent-codex-and-others).

## Mistakes that produced a rule

| Mistake | Rule |
|---|---|
| A review was posted while CI was still running, then a new push made it stale | No review or approval until every check is green on the current head; re-check right before and after (`pr-gate.sh`, enforced by the hook) |
| A button was hidden in the UI but the backend still accepted the action | Every restriction is also enforced by rules or a callable, with a test for the refusal |
| Stacked pull requests could not be merged independently | Each pull request targets `main` and stands alone |
| A pull request failed the 95% coverage gate for new code | Self-review lists every new branch and checks a test exists |

Two more standing rules: priority labels come only from the issue's priority on the board, and private session links or credentials never go into commits, pull requests or comments.

## When you work with an agent

1. Give it the issue number. It reads the rules and the code first.
2. Decide the open questions it asks you; it will not guess a product decision.
3. Read the diff yourself. You are the author of record.
4. Ask for the pull request only when you are ready; it will open it as a draft.

## Changing the pipeline

A rule an agent learns from review (a repeated mistake, an unwritten convention) goes into `AGENTS.md`, a nested `AGENTS.md`, the review checklist or a skill, in the same pull request, so the next change gets it right the first time.
