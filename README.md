# Eric (Ikalus)

I build AI-agent infrastructure and industrial systems that can be audited: failure memory for coding agents, retrieval over robot manuals, and a format-first kernel for a robot cell simulator. The rule across all of them is the same — every answer, action and claim carries evidence, or it does not ship.

## Three systems

### [MisakaNet](https://misakanet.org) — failure memory for coding agents
A Git-backed MCP knowledge base of verified debugging lessons: **1,200 lessons, 568 stars, 13 hosted clients, #13 of 2,074 on Glama**. The architecture is the point — a provenance gate in CI rejects a cited source that does not resolve, four required checks run on `main`, and the corpus plus every benchmark query set is published with per-file SHA-256 so a retrieval number can be re-run without asking anyone.

### Industrial RAG — retrieval over FANUC robot manuals
Feishu-native RAG over **190+ manuals and 230k+ chunks**, with hybrid BM25 + vector retrieval, entity indexes, RRF fusion and a four-layer quality loop. Lookup measured **120–360× faster** than the manual workflow it replaced. Corpus stays private; the build journal and the design trade-offs are public.

### ROBOGUIDE stack — a format-first kernel + MCP control
Two layers on one interface. **rgx** is a Rust kernel that reads and writes ROBOGUIDE cell formats without the original application; format round-trip is the gate, and a file must come back byte-identical before anything is built on top of it. **roboguide-mcp** exposes **46 MCP tools across 4 channels** so an agent can reach a real cell simulator — while any write to a real cell keeps a human at the decision point.

## Also shipping

[Decompile-pcode](https://github.com/Ikalus1988/Decompile-pcode) — KAREL p-code → recompilable `.kl`, gated by KTRANS recompilation plus a semantic fingerprint, so "it looks right" never counts. · [pre-commit-dco](https://github.com/Ikalus1988/pre-commit-dco) — a 43-line, zero-dependency DCO hook built for supply-chain autonomy and edge-case reliability. · [fatal-guard](https://github.com/Ikalus1988/MisakaNet/tree/main/packages/fatal-guard) — non-invasive crash capture for Node.js, zero dependencies. · [pensieve](https://github.com/Ikalus1988/pensieve) — procedural memory for agents, injected as a path plus anchor instead of a wall of text.

## Selected writing

- [Five Failures That Passed Every Check](https://ikalus1988.github.io/cases/five-failures-that-passed-every-check.html) — the September log: four green PRs citing a repository that did not exist, a tokenizer that silently dropped every Chinese query, and three holes in the gate built to prevent exactly that.
- [Ranked 13th of 2,074](https://ikalus1988.github.io/cases/ranked-13th-of-2074.html) — the arithmetic behind a ranking, the relevance multiplier that cost six places, and what did not move.
- [rgx: replacing a cell simulator from the format layer up](https://ikalus1988.github.io/cases/rgx-format-layer-strangler.html) — why the boring layer has to be proven first.
- [Industrial RAG: from 190 manuals to a retrieval loop](https://ikalus1988.github.io/rag-journey/) — the full build journal.

## Contact

Open to technical discussions and Staff / AI-Infrastructure opportunities.

**eric@misakanet.org** · [LinkedIn](https://www.linkedin.com/in/%E6%81%92%E9%BE%99-%E8%B4%BE-8b81b9104/) · [Portfolio](https://ikalus1988.github.io) · [X](https://x.com/emeifeng1990)
