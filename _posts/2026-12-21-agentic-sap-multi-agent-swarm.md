---
layout: post
title: "Agentic SAP: From Functional Spec to Ready-to-Transport with a Governed Multi-Agent Swarm"
date: 2026-12-21
author: Tamit Kumar Das Sharma
categories:
  - "Technology"
tags:
  - "ABAP Development"
  - "Clean Core"
  - "AI Agents"
  - "SAP S/4HANA"
excerpt: "Connecting one AI agent to ADT is solved. agentic-sap is an open, client-neutral Claude Code swarm that takes a Functional Spec through Clean Core design, specialist CDS/RAP/ABAP OO builds, independent unit tests, a bounded review loop, and documentation, with three human gates and a file-to-live ADT adapter."
description: "Connecting one AI agent to ADT is solved. agentic-sap is an open, client-neutral Claude Code swarm that takes a Functional Spec through Clean Core design, specialist CDS/RAP/ABAP OO builds, independent unit tests, a bounded review loop, and documentation, with three human gates and a file-to-live ADT adapter."
image: /images/blog/agentic-sap/01-hero-agentic-sap.png
image_alt: "Caricature of Tamit conducting a swarm of specialist agents in front of a whiteboard showing a Functional Spec flowing to Clean Core S/4HANA"
original_url: https://community.sap.com/t5/technology-blog-posts-by-members/agentic-sap-from-functional-spec-to-ready-to-transport-with-a-governed/ba-p/14545822
---

*agentic-sap: a governed, multi-agent path from Functional Spec to ready-to-transport in the SAP Activate Realize phase.*

## The hook: one agent in ADT is solved. Governance is not.

Connecting an AI coding agent to ABAP development is no longer the hard part. SAP has published the ABAP development tools MCP server, and two official posts are a good starting point:

- [ABAP from the terminal: Getting started with Claude Code and ADT 1.2](https://community.sap.com/t5/technology-blog-posts-by-sap/abap-from-the-terminal-getting-started-with-claude-code-and-adt-1-2/ba-p/14518472) by Amin Almarsafy (SAP, November 2026)
- [ABAP development tools MCP server: Major update available!](https://community.sap.com/t5/technology-blog-posts-by-sap/abap-development-tools-mcp-server-major-update-available/ba-p/14496064) by Thomas Alexander Ritter (SAP, October 2026)

Those setups give you a capable single agent that can read, create, and activate objects. They do not give you a repeatable delivery process for the SAP Activate *Realize* phase: turning a Functional Spec into a reviewed, tested, documented package that a human can sign off and transport.

That gap shows up as familiar questions. Was the spec understood before anything was built? Was the solution chosen at the lowest-risk level of the project's hierarchy, and was its Clean Core tier agreed? Did someone other than the author write the tests and review the code? Is the Technical Spec consistent with what was delivered? And who decides when the work is ready to move?

[agentic-sap](https://github.com/dassharma/agentic-sap) is my open-source answer: a client-neutral Claude Code template with eight specialist agents, one orchestrator skill, three human gates, and a pluggable adapter for SAP access. It runs natively in Claude Code, with no external orchestration framework.

## The architecture: eight specialists, one staged pipeline

The swarm is a **staged pipeline**, not an open-ended swarm, for determinism, auditability, and bounded cost. The skill `/swarm-r2b` is the orchestrator: it sequences the agents, carries artifacts between them, pauses at the gates, and enforces the review loop cap.

| # | Agent | Responsibility | Main output |
| --- | --- | --- | --- |
| 1 | `swarm-requirement-analyst` | Splits the FS into atomic requirements with Given/When/Then acceptance criteria, module ownership, and flagged ambiguities | Requirement breakdown for **Gate 1** |
| 2 | `swarm-solution-architect` | Checks feasibility, applies engagement compliance gates, picks the lowest-risk level of the solution hierarchy, assigns a Clean Core tier, plans artifacts | Solution design and artifact plan for **Gate 2** |
| 3a | `swarm-dev-cds` | CDS views, annotations, analytical models | CDS source and a dev note |
| 3b | `swarm-dev-rap` | Behavior definitions, business objects, projections, services | RAP source and a dev note |
| 3c | `swarm-dev-abap-oo` | Classes, interfaces, BAdI and enhancement implementations | ABAP OO source and a dev note |
| 4 | `swarm-unit-test-engineer` | Writes unit tests against the acceptance criteria; runs them when the adapter allows | Test classes and a result summary |
| 5 | `swarm-code-reviewer` | Reviews code and tests against standards and the approved Clean Core tier; classifies findings by severity | Findings and a `VERDICT` |
| 6 | `swarm-doc-writer` | Produces the Technical Spec and the Unit Test Document from templates | TS, UT doc, handover summary for **Gate 3** |

Design choices worth calling out:

- **The analyst never invents business rules.** If the FS is silent, it records a question; if the FS cannot be read, it stops.
- **The architect argues for the lowest-risk option.** It walks the solution-preference hierarchy (SAP standard, configuration, released APIs, CDS extension, released BAdIs, RAP, ABAP Cloud, side-by-side on BTP, custom ABAP) and justifies why each lower-risk level was skipped.
- **The builders run in parallel** when a requirement spans artifact types, and are serialized only where one depends on another, for example when RAP behavior needs the CDS model first.
- **Every builder writes a dev note** stating the released APIs used, the Clean Core tier honored, and any deviation from the design.

![Split doodle comparing one overwhelmed agent juggling every task with a tidy relay of specialist agents](/images/blog/agentic-sap/02-single-vs-swarm.png)

*One generalist agent juggling the whole lifecycle versus a relay of specialists, each with a narrow job.*

```
FS → Analyst ─ GATE 1 (human) → Architect ─ GATE 2 (human) → [CDS | RAP | ABAP-OO builders, parallel]
   → Unit Test Engineer → Reviewer ⇄ (max 3 cycles) → Doc Writer ─ GATE 3 (human) → READY TO TRANSPORT
```

## Three human-in-the-loop gates

**Gate 1: Requirements sign-off.** The analyst's breakdown is presented with its open questions. The human approves it, edits the requirements, or answers the ambiguities. Nothing is designed until this is confirmed, which is where a vague FS is caught before it becomes rework.

**Gate 2: Solution path and Clean Core tiering.** The architect presents the design, the Clean Core tier of each item (Green, Yellow, or Red), and the artifact plan. Yellow items are called out as needing design-board approval; Red items as needing a documented exception. A Critical finding, such as a compliance violation, a data-integrity risk, or a core modification, stops the run and requires a redesign. Development starts only after the human approves the path.

**Gate 3: Final review, then ready to transport.** The documentation writer hands over the Technical Spec, the Unit Test Document, and a short handover summary. On approval the package is declared **ready to transport**. The release stays manual, and the swarm never claims that anything is deployed.

![Doodle flow through three checkpoint gates with Tamit stamping approval at the final gate](/images/blog/agentic-sap/03-three-human-gates.png)

*Gate 1 confirms scope, Gate 2 approves the solution and its Clean Core tier, and Gate 3 signs off the package. AI builds. Humans release.*

Why keep humans in charge of exactly these three points? Because they carry accountability. Scope is a business decision. A Clean Core trade-off, especially a Yellow or Red one, has upgrade and operations consequences that outlive the sprint. And a transport release is a change-management act. Agents can prepare these decisions well; they should not make them.

## Independent tests and a review loop with a hard cap

The **unit test engineer** writes tests from the acceptance criteria agreed at Gate 1: one test method per criterion, positive, negative, and boundary cases, and test doubles to isolate the code from the database and external calls. A test that cannot be satisfied is reported as a defect; it is never weakened to pass.

The **code reviewer** checks correctness, standards (OOP only, no obsolete constructs, method size and nesting limits, exception classes, authorization checks at entry points), and Clean Core, and flags any silent escalation beyond the tier approved at Gate 2. It has read-only tools: it reviews, it does not edit. Its verdict is one of three:

- `PASS`: move on to documentation.
- `FAIL (cycle n/3)`: findings go back to the owning builder, then the tester and reviewer run again.
- `ESCALATE`: after the third failed cycle, stop and hand the case to a human with a summary of why it is not converging.

The cap prevents open-ended token burn, and non-convergence is itself a signal that the design or the requirement needs a human look.

![Doodle of CDS, RAP and ABAP OO builders handing off to an independent tester and reviewer in a capped loop](/images/blog/agentic-sap/04-review-loop-tests.png)

*Builders, an independent test engineer, and a reviewer in a loop capped at three cycles, with escalation to a human.*

## Built for real consulting landscapes

**`Project_Profile.md`: one config layer per engagement.** The profile is resolved once per run and injected into every agent. It holds the engagement, SAP version, active modules, the authoritative naming standard, code standards (baseline guides plus customer overrides, where the override wins), the Clean Core policy (`strict` or `balanced`), the solution hierarchy, optional compliance gates for sensitive domains, and the ADT adapter mode. New engagement, swap the profile, same agents. Its golden rule: trust the real artifacts over scaffold documentation, and flag discrepancies rather than guess.

**`ADT_Adapter_Contract.md`: file mode by default, live mode when available.** The swarm never talks to SAP directly; it talks to an adapter with two interchangeable modes.

| Logical operation | Live mode | File mode (default) |
| --- | --- | --- |
| Look up objects, read source | `mcp__adt__*` tools | Read exports and source files in the project folders |
| Create or modify objects | `mcp__adt__*` tools | Write or edit source files under the engineering folder |
| Activate | `mcp__adt__activate` | Marked "requires human activation in ADT" |
| Run unit tests | `mcp__adt__run_unit_tests` | Test class plus an "expected results" note, marked "run pending in ADT" |
| Transport assembly | `mcp__adt__transport_*` | Out of scope; the swarm stops at ready-to-transport |

Live mode is used only when `mcp__adt__*` tools are present **and** the profile says `live`; otherwise the agents fall back to file mode. In file mode, every artifact that needs a system action carries an `ADT ACTION REQUIRED` banner, and a test is never reported as passed if it could not be run.

This matters in consulting, where many landscapes do not allow an MCP bridge on day one. File mode keeps the swarm usable as a design, code, test, and documentation engine whose outputs a developer applies and activates in ADT. When a bridge is approved, set the mode to `live` and the endpoint, and the agents switch without any other change.

I have tested the swarm end to end with live ADT MCP on a sample Functional Spec.

![Split doodle of file mode and live ADT MCP mode joined by a switch, with Tamit holding a plug-in profile card](/images/blog/agentic-sap/05-file-to-live-adapter.png)

*One adapter contract, two modes. The Project Profile is the single plug-in card that retargets the swarm to an engagement.*

## Answering the four tough architect questions

**1. Isn't eight agents over-engineered?**
Each agent has a different job, different inputs, and different permissions. The reviewer is read-only, the analyst may not design, and the builders implement only what the approved design assigns to them. Splitting CDS, RAP, and ABAP OO gives each builder a narrower rule set and lets independent artifacts be built in parallel. The coordination cost is handled by a fixed staged pipeline rather than agents negotiating freely. For a trivial single-object change a single agent is fine; the swarm earns its keep on multi-artifact requirements where review, testing, and documentation discipline matter.

**2. Who owns accountability and transport safety?**
The humans at the gates. The swarm stops at ready-to-transport, release stays manual, and nothing is reported as deployed. The artifact ledger shown at each gate, the dev notes, the review history, and the Technical Spec give the approver a traceable record of what was built and why.

**3. Who validates the FS against real business processes?**
The humans at Gate 1, supported by the analyst. It decomposes the FS, writes testable acceptance criteria, marks sensitive domains, and lists every ambiguity as a question, and it is forbidden to invent business rules. Whether a requirement matches how the business really works is confirmed by the functional experts and process owners who sign off Gate 1.

**4. Why a separate unit test engineer instead of letting the builder write its own tests?**
If the same agent writes code and tests from the same understanding, its misreadings tend to appear in both, and the tests confirm the mistake. A separate test engineer works from the acceptance criteria agreed at Gate 1, not from the implementation, and the reviewer checks that the tests are meaningful. It does not remove every blind spot, but it removes the most common shared one.

## Quick start

![Tamit holding a clipboard beside three quick-start steps and the GitHub repository URL](/images/blog/agentic-sap/06-quickstart-cta.png)

*Clone, configure the Project Profile, run `/swarm-r2b`.*

1. **Clone the repository:**
   ```bash
   git clone https://github.com/dassharma/agentic-sap.git
   ```
2. **Install and configure.** Copy `agents/*` to `<project-root>/.claude/agents/` and `skills/swarm-r2b/` to `<project-root>/.claude/skills/swarm-r2b/`. Copy `config/*` and `templates/*` to a shared project folder, adjust the paths in `Project_Profile.md`, and fill in the profile for your engagement. Reload Claude Code so the agents and the skill are discovered.
3. **Run it:**
   ```
   /swarm-r2b <path-to-functional-spec>
   ```
   Approve or adjust at each of the three gates, then collect the artifacts, the Technical Spec, and the Unit Test Document.

## Open source: fork it, test it, improve it

The repository is a template with placeholder identifiers, released so SAP architects and developers can adapt it to their own standards.

- Try it in **file mode** first on a sample Functional Spec, then in **live mode** if your landscape allows an ADT MCP bridge.
- Challenge the gates, the Clean Core tiering, and the review criteria, and tell me where the process does not match how your projects run.
- Contribute. One idea on my list is a `PreToolUse` write-guard hook for live mode, so write operations against the system are checked by a hard rule and not only by agent instructions.

Repository: [github.com/dassharma/agentic-sap](https://github.com/dassharma/agentic-sap)

Also published on [SAP Community](https://community.sap.com/t5/technology-blog-posts-by-members/agentic-sap-from-functional-spec-to-ready-to-transport-with-a-governed/ba-p/14545822).
