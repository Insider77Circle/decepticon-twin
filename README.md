<div align="center">

# DECEPTICON TWIN

**The console Decepticon doesn't ship.**
*A mock operator console for a terminal-only framework.*

![License](https://img.shields.io/badge/license-Apache--2.0-blue)
![Type](https://img.shields.io/badge/type-simulation-7c3aed)
![Executes](https://img.shields.io/badge/executes-nothing-brightgreen)
![Status](https://img.shields.io/badge/status-v0.2-orange)

<img src="media/console.png" alt="DECEPTICON Twin mock console mid-run: the RoE Scope Guard has paused the engagement on an out-of-scope action and is waiting for the operator" width="900">

</div>

## What this is

[Decepticon](https://github.com/BitterSecurity/Decepticon) is Bitter Security's autonomous red-team framework: sixteen specialist agents working an operator-approved plan inside a Kali sandbox. What you can install today is a **terminal CLI** (plus an MCP server and a Python SDK). A desktop app has been announced as early access but is **not released**, and the web workspace lives on the project's hosted side — the open-source framework ships no operator console.

**DECEPTICON TWIN is a concept mock of that missing console.** It wraps a **scripted scenario player** and a **module system** in the interface the framework doesn't have: an OPPLAN engagement view, the sixteen-agent roster, tmux sandbox sessions, a knowledge graph, plan mode — and a rules-of-engagement panel that is **operator-confirmed and read-only**, because in the real framework the planning agent cannot modify `roe.json`, and in this console neither can you.

Play the engagement. Arm a module. Play it again and compare. That is the whole instrument: **a place to see what an idea would change in the console before anyone builds it.**

> These frameworks and their operators are studied to build better defensive products — tools that can detect and block this class of tooling. DECEPTICON TWIN is part of that defensive research: it rehearses the *observable surface* of an agentic offensive framework so detections, gates and defensive ideas can be test-fit against it without running one.

**Read:** the write-up this console was built alongside — [DECEPTICON vs ARTEX vs REVENANT — An Honest Review, and What the Screens Tell You](https://www.linkedin.com/pulse/decepticon-vs-artex-revenant-honest-review-what-screens-tell-you-ii9re/) (RedBlog, LinkedIn).

## Run it

- **In the browser:** open the live page — **https://insider77circle.github.io/decepticon-twin/**
- **Locally:** download `index.html` and open it in any browser. It is a single self-contained file; there is nothing to install and nothing to serve.

Then:

1. Press **Play** and watch the baseline engagement run — a fictional lab estate (LAB-CORP), a scripted OPPLAN, findings landing as the timeline advances through Recon, Exploitation, Post-exploitation and Reporting. Pause, step, restart, change speed (1×/2×/4×) at will.
2. Open **Modules**, read the pre-loaded examples, and **arm** one.
3. Run again with **Run B · with modules**. Every event the module injected is badged with its name.
4. Open the **A/B compare**: baseline vs with-modules, metric deltas and the full list of injected events side by side.

## What's in the console

- **Engagement / OPPLAN** — the scripted LAB-CORP scenario: objectives dispatched to specialists, a session transcript, findings, traffic, and an interception-approval queue.
- **Agents** — the sixteen specialists (orchestrator, recon, exploitation, post-exploitation, Active Directory, cloud, reversing, vulnerability research), each with a fresh context per objective, as the real framework runs them.
- **Sandbox Sessions** — the persistent tmux sessions in the Kali sandbox, and the two-network split: the management plane (`decepticon-net`) versus the sandbox plane (`sandbox-net`).
- **RoE (Rules of Engagement)** — the locked panel: **OPERATOR-CONFIRMED · READ-ONLY**. The planner cannot modify `roe.json`; the console honours the same rule.
- **Knowledge Graph** — the engagement's entities and relationships, Neo4j-style.
- **Plan Mode (Soundwave)** — the optional planner and its seven planning documents.
- **Models** — the LiteLLM routing profiles (eco / max / test).

## Modules

A module is an idea declared as data — **no code is written and none runs**. Three ship in the console:

<img src="media/modules.png" alt="The Modules page: RoE Scope Guard armed, and the Benchmark Panel (XBOW) card carrying its project-reported label" width="900">

- **RoE Scope Guard** *(interception rule, ON by default)* — validates every tool call against the operator-confirmed RoE scope before it runs. When the Exploitation specialist attempts an action against an out-of-scope host, playback pauses at an approval gate: approve it and the run continues, deny it and the action is blocked. It nods to the real scope bug Decepticon disclosed and fixed in mid-December 2026 — a specialist drifting outside scope is exactly the failure this guard exists to catch.
- **Benchmark Panel (XBOW)** *(UI panel, off by default)* — surfaces the project's XBOW validation figure on the engagement view: **102/104 (98.08%) — PROJECT-REPORTED — NOT INDEPENDENTLY VERIFIED**. The figure is the project's own, and it is always shown with that label.
- **Offensive Vaccine Loop** *(roadmap)* — the attack → defend → verify loop from the project's roadmap. Badged **ROADMAP — NOT BUILT**; its toggle is disabled and it never arms, because it does not exist yet.

Add your own from the Modules page: fill in the card, arm it, re-run.

## What it is not

DECEPTICON TWIN replicates the **observable surface** a console for this framework would present — the engagement flow, the agent cadence, the gates — because that is the side of such a system a defender ever sees, and therefore the side worth rehearsing against. It contains **no Decepticon code** (none is included or modified), **no exploit engine, runs no security tools, generates no network traffic, and has no live targets**. The estate is fictional, every event is scripted, state lives in memory only and resets on reload, and there is nothing in this repository that can be pointed at a real system.

## Fidelity and status

- The console is modelled on the same skeleton as its sibling, [WINDTUNNEL](https://github.com/Insider77Circle/windtunnel) (the ARTEX Twin), with content built from Decepticon's public documentation and repository as of December 2026.
- The engagement scenario is fictional and hand-scripted; it is a representative shape, not a recording.
- Project-reported facts are labelled as such wherever they appear (the XBOW figure above; the roadmap module). Anything the framework has announced but not shipped is shown as announced, not as built.
- This is **v0.2 — a first working slice**: one scenario, a starter module set, and the A/B instrument.

## Related research

- **[WINDTUNNEL](https://github.com/Insider77Circle/windtunnel)** — the sibling Twin: a mock console and scenario player for the ARTEX framework class, built on the same skeleton.
- **[REVENANT](https://github.com/Insider77Circle/REVENANT)** — a governed defensive-research layer for this framework class, including a running census of the public fork ecosystem.

## License

Apache License 2.0 — see [LICENSE](LICENSE).
