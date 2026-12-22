# Code0 Product Management Assessment

| | |
| --- | --- |
| **Candidate** | Mansi Patil |
| **Role** | Product Management Intern - Frigga Cloud |
| **Product assessed** | Code0 VS Code extension |
| **Repository explored** | https://github.com/Mansee120/Interntrack12 (public MERN application) |
| **Date** | December 2026 |

---

## Table of contents

1. [Product experience report](#1-product-experience-report)
2. [Repository used for exploration](#2-repository-used-for-exploration)
3. [Product improvement opportunities (14)](#3-product-improvement-opportunities)
4. [Three feature proposals](#4-three-feature-proposals)
5. [PRD - Trusted Command Runner](#5-prd---trusted-command-runner)
6. [Code0 usage reflection](#6-code0-usage-reflection)
7. [Assumptions and limitations](#7-assumptions-and-limitations)

---

## 1. Product experience report

### 1.1 What I did

I installed the Code0 VS Code extension, connected an OpenRouter model (free tier), opened a
public MERN repository in VS Code and used Code0 for five concrete engineering tasks:

1. Trace a `GET /api/applications` request from a React click to MongoDB.
2. Review the JWT `httpOnly` cookie authentication flow for security gaps.
3. Analyse the integration test suite and find untested edge cases.
4. Explain how the dashboard handles search, status filtering and sorting.
5. Evaluate a proposed refactor of duplicated error handling in the controllers.

For each task I checked Code0's claims against the actual source files before trusting them.

### 1.2 What worked well

- **Reading the real working tree.** Code0 read local files directly, including uncommitted
  changes, instead of relying only on an index. That is the right default for day-to-day work.
- **Grounded, specific explanations.** Its walkthroughs cited concrete files and line numbers
  (for example `auth.controller.js:12` for `sameSite: 'lax'`), which made them easy to verify.
- **Structured output.** Tables of files per layer, severity-ranked issue lists and
  before/after refactor code were immediately usable.
- **Transparency of the agent loop.** Showing tool calls, "Thought for Xs", token counts and
  tool counts builds trust and helps the user judge the cost of each answer.
- **Git awareness.** Git tools (`git_status`, `git_diff`, `git_log`) were available, which
  matters for reviewing changes.
- **Session memory.** It saved notes to its "diary", so context carries between interactions.
- **Organisation-level context.** Index-backed search tools exist for questions that go
  beyond the current repository.

### 1.3 Where I experienced friction

| # | Friction | What actually happened | Impact on the developer |
| --- | --- | --- | --- |
| 1 | **Model connection setup** | The chat returned "OpenRouter is not connected. Connect your OpenRouter account from CodeZero's Settings view…" in the middle of the session | Blocks all work; the error appears in the chat instead of guiding me to a fix |
| 2 | **Shell / OS mismatch** | It ran `find /Users/Shree/...` on Windows (exit 255), then `ls -la C:/Users/...` (exit 1) | The agent cannot verify anything by running commands, so it loses an entire capability |
| 3 | **Repository not indexed** | "Read the overview of mansee120/interntrack - not an indexed repository", then it fell back to listing directories and reading files one by one | Slower answers and a shallower understanding of code relationships |
| 4 | **Unverified claims** | It reported "No password strength validation" in `auth.validators.js` (a file it had not read) - the file does enforce 8-72 characters | Erodes trust; the user must double-check every factual claim |
| 5 | **Scope drift** | Asked about tests, it answered with a description of its own tools | A wasted turn and tokens |
| 6 | **Overconfident fixes** | It counted "4× duplicated" code when there were 3, and its refactor defined `NotFoundError` twice in two files | Applying the output blindly would introduce bugs |
| 7 | **No test execution** | It proposed a sorting test but could not run the suite | The loop never closes: proposal without proof |
| 8 | **Long answers on free tier** | One analysis took 40 s and 82k tokens; another 28 s for 3 tool calls | Slow iteration and rate-limit pressure |

### 1.4 Overall assessment

Code0 is genuinely useful as a *codebase reader*. Its strongest moments were when it had to
digest many files and summarise relationships - something a human would take much longer to do.
Its weakest moments were when it had to *verify* something: it could not execute commands, and
some claims were stated with confidence without the corresponding file read.

The product gap is therefore not "more features" - it is **closing the loop between an answer
and proof**: running the code, citing the evidence and letting the user apply changes safely.
The proposals below are organised around that theme.

---

## 2. Repository used for exploration

- **Repository:** https://github.com/Mansee120/Interntrack12
- **What it is:** a MERN stack job-application tracker (React 18 + Vite, Express 4,
  Mongoose 8, MongoDB) with JWT cookie auth, per-user CRUD, dashboard statistics, search /
  filter / sort, Zod validation and a 15-test integration suite using `node:test` and
  `mongodb-memory-server`.
- **Why this repository:** it is public, medium-sized (about 50 files), and contains a backend,
  a frontend, tests and documentation - enough structure for Code0 to exercise file reading,
  code relationships and test analysis without being overwhelming.

---

## 3. Product improvement opportunities

### 3.1 Prioritisation method

Each opportunity is scored on **user impact** (how many developers it affects and how often)
and **feasibility** (effort, technical risk, dependencies on existing Code0 capabilities).
Priority: **P0** = high impact and feasible now, **P1** = strong impact, medium effort,
**P2** = valuable later.

### 3.2 Summary list

| # | Opportunity | Problem it solves | Impact | Feasibility | Priority |
| --- | --- | --- | --- | --- | --- |
| 1 | Trusted Command Runner | Code0 proposes but cannot run commands/tests | High | Medium | P0 |
| 2 | Verified Answers (citations for every claim) | Confident claims without file reads | High | Medium | P0 |
| 3 | One-click Repo Index + Architecture Map | "Not an indexed repository" fallback | High | High | P0 |
| 4 | Guided model connection onboarding | "OpenRouter is not connected" dead end | High | High | P0 |
| 5 | Diff-first output with Apply | Risky copy-paste of refactors | High | Medium | P1 |
| 6 | Test-result-aware follow-ups | Proposed tests are never executed | High | Medium | P1 |
| 7 | Scope guardrail ("did I answer the question?") | Off-topic answers waste turns | Medium | High | P1 |
| 8 | Multi-file change plan with per-file approval | Large refactors are hard to review | High | Medium | P1 |
| 9 | Automatic model fallback | Free-tier rate limits interrupt work | High | High | P1 |
| 10 | Session diary viewer/editor | Memory saved without user control | Medium | High | P1 |
| 11 | Live token / cost meter | Costs are only visible after the fact | Medium | Medium | P2 |
| 12 | Streaming outline for long analyses | 40 s of silence on long answers | Medium | High | P2 |
| 13 | Command permission policy centre | Repeated approvals for the same commands | Medium | Medium | P2 |
| 14 | Onboarding tour on a sample repository | New users do not know what to ask first | Medium | High | P2 |

### 3.3 Details

**1. Trusted Command Runner.** Code0 proposed a test but could not run it, and shell commands
failed on Windows. Developers need the agent to execute commands safely inside the workspace so
that answers can be verified. (Full PRD in section 5.)

**2. Verified Answers.** In the auth review, one of the twelve claims was wrong because the file
was never read ("No password strength validation"). If every factual claim carried a
`file:line` citation - and an explicit "not checked" marker otherwise - users could trust the
rest. A post-answer self-check ("claims without evidence") would make this visible.

**3. One-click Repo Index + Architecture Map.** When the repository was not indexed, Code0 fell
back to directory listing and single-file reads, which is slow and gives a shallow view of code
relationships. A single "Index this repository" action (with progress) plus a generated module
map (routes → controllers → models) would fix the most common first-run experience.

**4. Guided model connection onboarding.** The "OpenRouter is not connected" error appeared
inside the chat. A first-run wizard (pick provider → paste key → test connection → pick a model,
with free models clearly labelled) would remove the largest setup blocker.

**5. Diff-first output with Apply.** The error-handling refactor came back as several large code
blocks, one of which duplicated a class definition. A unified diff with an "Apply" button, a
conflict check and the ability to accept hunks one by one is safer than copy-paste.

**6. Test-result-aware follow-ups.** After the command runner exists, Code0 should read the
failure output, map it to the responsible file and propose a fix, then re-run the suite - the
classic red → green loop, with the human approving each step.

**7. Scope guardrail.** One reply ignored the question and described Code0's own tools. A cheap
pre-send check ("does the answer address the asked entities?") or a visible answer outline would
prevent wasted turns.

**8. Multi-file change plan with per-file approval.** For refactors that touch several files,
show a task list with a diff per file and approve/reject per file. This supports the "understand
every component" requirement that teams impose on AI-generated code.

**9. Automatic model fallback.** On the free tier, models can be unavailable or rate-limited.
Silently switching to an equivalent available model (with a notice) would avoid dead ends.

**10. Session diary viewer/editor.** "Saved 3 notes to Code-Zero's diary" is a good memory
mechanism, but the user cannot see or correct it. A viewer would make memory trustworthy.

**11. Live token / cost meter.** Token counts are shown after the fact. A running indicator with
a per-request breakdown helps users manage free-tier limits.

**12. Streaming outline for long analyses.** A short outline streamed first, then sections,
would reduce perceived latency in 30-40 s answers.

**13. Command permission policy centre.** Once commands are supported, users need a central
place to manage "always allow" patterns and review history.

**14. Onboarding tour on a sample repository.** A guided first session ("ask this, then this")
teaches users what Code0 is good at far better than an empty chat.

---

## 4. Three feature proposals

### Proposal A - Trusted Command Runner

**Problem statement.** Code0 can propose code and tests, but it cannot execute anything in this
environment: shell commands failed due to path/OS mismatch and there is no way to run `npm test`.
Developers therefore cannot trust that a suggested fix or test actually works - they must leave
the chat, run it manually, and paste the result back.

**Target users.** Developers using Code0 for debugging and reviews; teams that require evidence
before accepting AI changes; candidates and learners who want a closed verify loop.

**Proposed solution.** A controlled execution layer: Code0 proposes a command with its working
directory and timeout, the user approves it, it runs in a sandbox scoped to the workspace, and
the captured output is attached to the conversation. Test output is parsed into a summary card.

**User workflow.** Ask → Code0 proposes command → approval card → sandbox executes → summary →
on failure, Code0 proposes a diff fix → user applies → re-run.

**Expected benefits.** Verified answers instead of claims; faster debug loop; safer than
copy-paste; an audit trail of everything the agent ran.

**Technical considerations.** Sandboxing (container or OS job objects), filesystem scoping,
network toggle, shell detection (PowerShell on Windows), output truncation, interactive commands
disallowed by default, secret redaction, deny-list for destructive commands.

---

### Proposal B - Verified Answers

**Problem statement.** Code0 sometimes makes factual claims about files it never read (e.g. a
missing validation that actually exists) or overstates risks. Users currently cannot tell which
claims are grounded and which are guesses, so they must re-check everything - which removes
much of the time saved.

**Target users.** Reviewers, security-conscious teams, anyone using AI output as the basis of a
decision.

**Proposed solution.** Require a citation (`path:line`) or an explicit "not verified" tag for
every factual claim about the codebase. Render claims with hoverable sources, and add an
end-of-answer self-check that lists unsupported claims before sending.

**User workflow.** Ask a question → answer is rendered with inline citations → click a citation
to open the file at that line → claims marked "not verified" are visually distinct.

**Expected benefits.** Higher trust, faster verification, fewer wrong decisions; makes the
model's uncertainty visible instead of hidden.

**Technical considerations.** Tool-call traces already exist, so citations can be derived from
them; risk of citation noise; needs a UI convention (badge + hover) and a policy for summaries
that are not literally in one file.

---

### Proposal C - One-click Repo Index + Architecture Map

**Problem statement.** On first use, the repository was "not an indexed repository", and Code0
fell back to listing directories and reading files one at a time. That is slow and gives a
shallow understanding of modules and relationships - exactly the thing Code0 claims to be good
at.

**Target users.** New users opening a repository for the first time; developers joining an
unfamiliar codebase.

**Proposed solution.** A prominent "Index this repository" action with progress and an
incremental refresh. After indexing, generate an architecture view (layers, entry points,
dependency edges) that can be explored and used as context for chat.

**User workflow.** Open repo → banner "Not indexed - index now?" → progress → architecture map
→ click a module to see its files and relationships → ask questions grounded in the map.

**Expected benefits.** Faster, deeper answers from the first minute; a visible artefact the user
can navigate; fewer wasted tokens on directory listing.

**Technical considerations.** Embedding/indexing pipeline, incremental updates on git changes,
private-repo privacy guarantees, map layout for large repos, storage and staleness policy.

---

## 5. PRD - Trusted Command Runner

### 5.1 Problem statement and objectives

**Problem.** Code0 can reason about code but cannot execute it here. Shell commands failed
(`find /Users/...` on Windows → exit 255; `ls -la C:/...` → exit 1), and a proposed test could
not be run. Developers must manually copy commands, run them elsewhere and paste results back.

**Objectives.**

- Let Code0 propose, run and read back commands inside the workspace with explicit consent.
- Close the loop from "proposed fix" to "tests pass" without leaving VS Code.
- Never execute anything the user did not approve.

**Out of scope (v1).** Long-running servers, interactive programs that need stdin, commands
outside the workspace, and deployment commands.

### 5.2 Target personas and user stories

**Persona 1 - Arjun, 24, junior backend developer.** Onboarding into an unfamiliar repository.
- As Arjun, I want Code0 to run the test suite so I can see whether my change breaks anything.
- As Arjun, I want to see the exact command before it runs so I stay in control.
- As Arjun, when a test fails, I want Code0 to explain the failure and propose a fix.

**Persona 2 - Sara, 30, tech lead / reviewer.** Reviews AI-assisted changes.
- As Sara, I want an audit log of every command Code0 ran so I can trust the branch.
- As Sara, I want destructive commands to require explicit extra confirmation.
- As Sara, I want the fix shown as a diff, never applied automatically.

**Persona 3 - Mansi, 22, intern applicant / learner.** Uses Code0 to understand a codebase.
- As Mansi, I want Code0 to re-run a command after a change so I can see the before/after.
- As Mansi on Windows, I want commands that match my OS instead of failing on paths.

### 5.3 Functional requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-1 | Code0 may propose a command only with a working directory inside the workspace root. | Must |
| FR-2 | The approval card shows the exact command, working directory, timeout and shell. | Must |
| FR-3 | The user can approve once, always allow an exact command, or deny. | Must |
| FR-4 | Deny means nothing runs, and Code0 must propose an alternative or ask. | Must |
| FR-5 | Commands run in a sandbox with workspace-only filesystem access; network is off by default. | Must |
| FR-6 | stdout/stderr are captured, truncated with a "view full log" option, and attached to the chat. | Must |
| FR-7 | The shell and path syntax match the host OS (PowerShell on Windows). | Must |
| FR-8 | Test-runner output (`node:test`, Jest, pytest) is parsed into a pass/fail summary card. | Should |
| FR-9 | On failure, Code0 may propose a fix as a unified diff; it is never applied automatically. | Must |
| FR-10 | Every run is logged (command, exit code, duration, timestamp) for the session. | Must |
| FR-11 | A running command can be cancelled by the user. | Must |
| FR-12 | Re-run the last command in one click. | Should |
| FR-13 | Deny-listed patterns (e.g. recursive deletes, disk formatting) require a second explicit confirmation. | Must |
| FR-14 | `.env` values and obvious secrets are redacted from logs sent back to the model. | Must |

### 5.4 Non-functional requirements

| Category | Requirement |
| --- | --- |
| Safety | Zero commands executed without explicit approval; no filesystem access outside the workspace; deny-list enforced before approval UI |
| Latency | Approval card renders under 300 ms; command starts within 1 s of approval |
| Reliability | Command history survives a chat reload; a crashed command is reported, not silently dropped |
| Usability | A standard test command takes at most 2 clicks to approve |
| Privacy | Full logs stay local unless the user explicitly shares them; sandbox telemetry is opt-in |
| Compatibility | Windows, macOS and Linux; Node.js and Python projects supported in v1 |
| Accessibility | Approval card is keyboard-navigable and screen-reader friendly |

### 5.5 User journey

```
First use
  Developer opens repo ──► asks "do the tests pass?"
        │
        ▼
  Code0 proposes:  npm test   (cwd: server/, timeout 120s)
        │
        ▼
  Approval card ──► [Run once] [Always allow npm test] [Deny]
        │                                  │
        │ approved                         │ denied
        ▼                                  ▼
  Sandbox executes                 Code0 asks for an alternative
        │
        ├── success ──► summary card (15 passed) ──► done
        │
        └── failure ──► failure excerpt ──► Code0 proposes a diff fix
                                                   │
                                                   ▼
                                        User reviews diff ──► applies
                                                   │
                                                   ▼
                                        "Re-run tests" ──► green
```

### 5.6 Wireframes

**Approval card**

```
┌──────────────────────────────────────────────────────────┐
│ Code0 proposes a command                            [×]  │
├──────────────────────────────────────────────────────────┤
│  $ npm test                                              │
│  cwd: server/            shell: PowerShell   timeout: 120s│
│                                                          │
│  Why: run the integration suite before proposing a fix   │
│                                                          │
│  [ Run once ]   [ Always allow "npm test" ]   [ Deny ]   │
└──────────────────────────────────────────────────────────┘
```

**Test summary card**

```
┌─ Test results ───────────────────────────────────────────┐
│  ✔ 15 passed   ✘ 0 failed   9.5s                         │
│                                                          │
│  auth.test.js ............ 6/6                           │
│  applications.test.js .... 9/9                           │
│                                                          │
│  [ Show output ]   [ Ask Code0 to review the changes ]   │
└──────────────────────────────────────────────────────────┘
```

**Failure and fix flow**

```
┌─ Test results ───────────────────────────────────────────┐
│  ✔ 14 passed   ✘ 1 failed   9.8s                          │
│                                                          │
│  ✘ sorts by newest first                                 │
│      expected 3 applications, got 0                      │
│      at tests/applications.test.js:145                   │
│                                                          │
│  [ Show output ]   [ Propose a fix ]                     │
└──────────────────────────────────────────────────────────┘
            │
            ▼  (after Propose a fix)
┌─ Proposed diff ──────────────────────────────────────────┐
│  server/tests/applications.test.js                        │
│  - await agent.get('/api/applications?sort=newest')      │
│  + await agent.get('/api/applications')                  │
│                                                          │
│  [ Apply ]   [ Reject ]   [ Re-run tests after apply ]  │
└──────────────────────────────────────────────────────────┘
```

**Session log (sidebar)**

```
┌─ Command history ────────────────────────────────────────┐
│  14:02:11  npm test          exit 0   9.5s   ✔ approved  │
│  13:58:40  git status        exit 0   0.4s   ✔ approved  │
│  13:55:02  rm -rf node_modules   ✘ denied by user        │
└──────────────────────────────────────────────────────────┘
```

### 5.7 Implementation milestones

| Milestone | Duration | Scope | Exit criteria |
| --- | --- | --- | --- |
| M0 - Research | 2 weeks | Interview 8-10 Code0 users; review session logs; define sandbox constraints | Problem validation, command taxonomy |
| M1 - MVP | 6 weeks | Approval card, sandbox execution, output capture, Windows/macOS/Linux, Node projects | FR-1 to FR-7, FR-10, FR-11 |
| M2 - Test loop | 4 weeks | Test summary parsing, diff proposals, re-run | FR-8, FR-9, FR-12 |
| M3 - Hardening | 4 weeks | Deny-list, redaction, policy controls, audit export | FR-13, FR-14, security review passed |
| M4 - Beta | 3 weeks | 20 external users, metrics instrumentation, iteration | Success metrics evaluated |
| GA | - | Public release | Acceptance criteria met |

### 5.8 Success metrics

**North star:** share of Code0 answers that end with an *executed, passing* verification (test
run or build) - target ≥ 30% of coding sessions after GA.

| Metric | Target |
| --- | --- |
| First-try command success rate | ≥ 85% |
| Median time from question to verified result | -40% vs. manual copy-paste baseline |
| Command proposals approved by users | ≥ 70% |
| AI-proposed fixes that pass tests after applying | ≥ 60% in beta |
| Commands executed without approval | 0 (guardrail) |
| Sandbox escapes / security incidents | 0 (guardrail) |
| Sessions using at least one command (week 4 after GA) | ≥ 30% |
| Approval card interaction time (median) | < 15 s |

### 5.9 Acceptance criteria

- **Given** a Node project with a passing suite, **when** I ask "do the tests pass?", **then**
  Code0 proposes `npm test` showing cwd, shell and timeout, and after approval shows a parsed
  summary with pass/fail counts.
- **Given** a proposed command, **when** I click Deny, **then** nothing executes and Code0 asks
  how to proceed.
- **Given** a destructive command (e.g. `rm -rf .`), **when** it is proposed, **then** it
  requires a second explicit confirmation with a warning.
- **Given** a Windows workspace, **when** Code0 proposes a command, **then** it uses
  PowerShell-compatible syntax and workspace-relative paths.
- **Given** a failing test, **when** Code0 proposes a fix, **then** the fix is a diff and is not
  applied until I click Apply.
- **Given** an applied fix, **when** I click "Re-run tests", **then** both the previous and the
  new result are visible side by side.
- **Given** any executed command, **when** I open the session log, **then** I see command, exit
  code, duration and approval status.

---

## 6. Code0 usage reflection

Five concrete examples from my session. Each lists the goal, what Code0 did and what I
independently verified.

### 6.1 Tracing the request flow

- **Goal:** understand how `GET /api/applications` travels from React to MongoDB.
- **What Code0 helped with:** it read the repository files and produced a layer-by-layer
  walkthrough with a file table (Axios → Express app → `requireAuth` → route → controller →
  Mongoose → MongoDB → JSON).
- **What I verified:** I read `application.routes.js`, `middleware/auth.js`,
  `application.controller.js` and `models/Application.js` myself and followed the chain. I also
  noticed its shell commands failed (`find /Users/...` on Windows), so the answer was built
  purely from file reads - true, but worth knowing when judging confidence.

### 6.2 Security review of authentication

- **Goal:** get an expert-level review of the JWT cookie flow.
- **What Code0 helped with:** it traced the cookie lifecycle and produced 12 ranked issues
  (no logout revocation, no rate limiting, weak-secret risk, duplicated expiry config, …).
- **What I verified:** each claim against the code. Most were real (`index.js:8-11`,
  `auth.controller.js:7,19,46-50`). One was wrong - it said password validation was missing,
  but `auth.validators.js:6-9` enforces 8-72 characters - and one was overstated
  (`sameSite: 'lax'` already blocks cross-site POSTs).

### 6.3 Test coverage gap analysis

- **Goal:** find what the test suite does not cover.
- **What Code0 helped with:** it summarised the covered behaviour and flagged sorting, empty
  lists, invalid status filters, regex edge cases and maxlength as untested, then wrote a
  concrete sorting test in the suite's style.
- **What I verified:** I grepped the test file and confirmed `?sort=` is never exercised, and I
  checked that the suggested test follows the existing `agent`/`assert` conventions. I could
  not execute it - which is exactly the gap Proposal A addresses.

### 6.4 Dashboard state flow

- **Goal:** understand how search, filtering and sorting are wired in React.
- **What Code0 helped with:** it explained the 300 ms debounce, the `filters` → query-param
  mapping and the two selects, and suggested a clear (×) button in the search field.
- **What I verified:** I opened `DashboardPage.jsx` and confirmed the debounce (lines 19-24),
  the parameter mapping (26-33) and both selects (125-149). Its line references were accurate.

### 6.5 Evaluating a refactor proposal

- **Goal:** assess duplication in the controllers and error handling.
- **What Code0 helped with:** it proposed a `findOr404` utility with update/delete variants and
  a `NotFoundError` class, with before/after code.
- **What I verified:** I counted 3 duplicated blocks, not the 4 it claimed, and I found that
  its proposal defined `NotFoundError` in two different files - which would break `instanceof`
  checks in the error handler. I also confirmed the existing error handler already had the
  CastError/ValidationError branches it presented as new. The direction was sound; the code was
  not safe to apply as-is.

**Reflection.** Code0 is strongest at *breadth* - reading many files and summarising
relationships - and weakest at *proof*: executing, citing and self-checking. That is why the
three proposals focus on verification rather than on new capabilities.

---

## 7. Assumptions and limitations

- The exploration was done on one public repository with a free OpenRouter model; behaviour may
  differ with paid models or larger repositories.
- The shell-execution failures were observed on Windows; other platforms were not tested.
- Estimates of impact and feasibility are my judgement from one user's experience, not
  telemetry data - they should be validated with interviews (M0 in the PRD).
- The PRD covers v1 scope only; server processes, interactive commands and remote execution are
  explicitly deferred.
