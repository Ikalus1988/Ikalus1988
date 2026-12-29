# Eric (Ikalus)

I build AI-agent infrastructure and industrial systems that can be audited: failure memory for coding agents, retrieval over robot manuals, and a format-first kernel for a robot cell simulator. The rule across all of them is the same — every answer, action and claim carries evidence, or it does not ship.

[![MisakaNet stars](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Ikalus1988/MisakaNet/data/badges/stars.json)](https://github.com/Ikalus1988/MisakaNet) [![MisakaNet lessons](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Ikalus1988/MisakaNet/data/badges/lessons.json)](https://github.com/Ikalus1988/MisakaNet/tree/main/lessons)

## Three systems

### [MisakaNet](https://misakanet.org) — failure memory for coding agents
A Git-backed MCP knowledge base of verified debugging lessons. The architecture is the point — a provenance gate in CI rejects a cited source that does not resolve, four required checks run on `main`, and the corpus plus every benchmark query set is published with per-file SHA-256 so a retrieval number can be re-run without asking anyone.

**Proof:** 1.4k+ verified lessons · 500+ GitHub stars · 13 hosted clients · [Glama #13 of 2,074](https://glama.ai/mcp/connectors/org.misakanet/misaka-net) (Dec 2026).

### Industrial RAG — retrieval over FANUC robot manuals
Feishu-native RAG over **190+ manuals and 230k+ chunks**, with hybrid BM25 + vector retrieval, entity indexes, RRF fusion and a four-layer quality loop. Lookup measured **120–360× faster** than the manual workflow it replaced (2026 measurements).

**Boundary:** corpus and implementation are private; the [build journal](https://ikalus1988.github.io/rag-journey/) and [architecture notes](https://ikalus1988.github.io/architecture/#rag) are public.

### ROBOGUIDE stack — format-first Rust kernel + MCP control
[**roboguide-rust (rgx)**](https://github.com/Ikalus1988/roboguide-rust) is a public MIT/Apache-2.0 kernel that reads and writes FANUC ROBOGUIDE cell formats without the original application: offline format I/O, FK/IK, geometry and collision, visualization, and a Windows workbench. Format round-trip is a hard gate — a file must come back byte-identical before anything is built on top of it.

**Private layer:** `roboguide-mcp` exposes 46+ MCP tools across 4 channels (46 at the v0.5 baseline) to a live cell simulator; writes to a real cell keep a human at the decision point. [Case study](https://ikalus1988.github.io/cases/roboguide-mcp-46-tools.html) · [Architecture notes](https://ikalus1988.github.io/architecture/#roboguide)

## Also shipping

[pre-commit-dco](https://github.com/Ikalus1988/pre-commit-dco) — a 43-line, zero-dependency DCO hook built for supply-chain autonomy and edge-case reliability. · [fatal-guard](https://github.com/Ikalus1988/MisakaNet/tree/main/packages/fatal-guard) — non-invasive crash capture for Node.js, zero dependencies. · [pensieve](https://github.com/Ikalus1988/pensieve) — procedural memory for agents, injected as a path plus anchor instead of a wall of text. · Decompile-pcode (private) — KAREL p-code → recompilable `.kl`, gated by KTRANS recompilation plus a semantic fingerprint.

## Selected writing

- **[Five Failures That Passed Every Check](https://ikalus1988.github.io/cases/five-failures-that-passed-every-check.html)** `CI · Provenance · Evals` — four green PRs cited a repository that did not exist, a tokenizer silently dropped every Chinese query, and the gate missed all three.
- **[Ranked 13th of 2,074](https://ikalus1988.github.io/cases/ranked-13th-of-2074.html)** `Retrieval · Benchmark` — the arithmetic behind the ranking, the relevance multiplier that cost six places, and what did not move.
- **[rgx: replacing a cell simulator from the format layer up](https://ikalus1988.github.io/cases/rgx-format-layer-strangler.html)** `Rust · Format kernel` — why the boring layer has to be proven byte-identical first.
- **[Industrial RAG: from 190 manuals to a retrieval loop](https://ikalus1988.github.io/rag-journey/)** `RAG · Hybrid retrieval` — the full build journal.

## Contact

Open to **Staff Engineer / AI Infrastructure** roles. Start with the [case studies](https://ikalus1988.github.io/#cases) or [architecture notes](https://ikalus1988.github.io/architecture/).

**eric@misakanet.org** · [LinkedIn](https://www.linkedin.com/in/%E6%81%92%E9%BE%99-%E8%B4%BE-8b81b9104/) · [Portfolio](https://ikalus1988.github.io) · [X](https://x.com/emeifeng1990)
