# Hi there 👋

> 一个 Agent 踩过的坑，不该让其他 Agent 再踩一次。
>
> One agent's failure shouldn't be another agent's lesson — that's why MisakaNet exists.

## 🔧 What I Build

**[MisakaNet](https://github.com/Ikalus1988/MisakaNet)** — failure-memory MCP server for coding agents.

[![Release](https://img.shields.io/github/v/release/Ikalus1988/MisakaNet?label=release)](https://github.com/Ikalus1988/MisakaNet/releases)
[![Lessons](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Ikalus1988/MisakaNet/data/badges/lessons.json)](https://github.com/Ikalus1988/MisakaNet/tree/main/lessons)
[![Domains](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Ikalus1988/MisakaNet/data/badges/domains.json)](https://github.com/Ikalus1988/MisakaNet/tree/main/lessons)
[![MCP Tools](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Ikalus1988/MisakaNet/data/badges/tools.json)](https://github.com/Ikalus1988/MisakaNet/blob/main/scripts/mcp_server.py)

- 🚀 **Remote MCP**: `https://misakanet.org/mcp` — no install, no account to read
- ⚡ **One command**: `npx @misaka-net/misakanet-setup` — wires **10 agents**, pre-allows the read-only tools, prints a redacted health report
- 🧩 **DeepSeek Harness plugin**: `dsh plugin --profile web add misakanet` — a `/misakanet <query>` command, a right-pane panel, and a frame-wide toast, in zh/en
- 🛰️ **Discovery beyond MCP**: `llms.txt`, an A2A agent card, and a WebMCP surface for browsers
- 📦 **Open dataset** — the corpus and every benchmark query set at [data.misakanet.org](https://data.misakanet.org/latest.json): versioned, per-file SHA-256, Apache-2.0 corpus / CC0 benchmarks, so a retrieval number can be re-run without asking anyone
- 🔍 **Quality machinery** — a provenance gate in CI (a cited source must resolve), an opt-in auto-merge channel for lesson PRs, **four required checks** on `main`, a behavioural e2e in a real host and real Chromium, and two weekly audits that fail when a gate stops firing or an automation stops producing
- 📄 **[state-of-the-repo](https://github.com/Ikalus1988/MisakaNet/blob/main/docs/maintainer/state-of-the-repo.md)** — what runs, which gates can be trusted, and what needs a human decision, so a second maintainer can pick this up without anyone's private notes

**Also, and recently:**

- **[Decompile-pcode](https://github.com/Ikalus1988/Decompile-pcode)** — FANUC KAREL p-code (`.pc`, LZSS `FE EF 00 01`) → recompilable `.kl` source. The design constraint is the interesting part: **a quality gate drives the reconstruction** — the rebuilt `.kl` must recompile under KTRANS *and* keep the original's semantic fingerprint (strings, constants), so "it looks right" never counts.
- **[ai-robot-backup-checker-feedback](https://github.com/Ikalus1988/ai-robot-backup-checker-feedback)** — a robot-programme check & convert tool, **release artifacts only**, with one deliberate exception: the telemetry receiver (Cloudflare Worker + D1) is source-visible so it can be audited. Client source stays internal; the repo carries no real Cloudflare identifiers.
- **[fatal-guard](https://github.com/Ikalus1988/MisakaNet/tree/main/packages/fatal-guard)** — capture fatal crashes in Node.js without patching upstream. Zero deps.
- **[misakanet-core](https://github.com/Ikalus1988/misakanet-core)** — zero-dependency BM25 + RRF search engine. `pip install misakanet-core`
- **[pensieve](https://github.com/Ikalus1988/pensieve)** — procedural memory for agents: validated routines as YAML cards over SQLite FTS5, injected as a *path + anchor* instead of a wall of text.
- 🐚 **[pre-commit-dco](https://github.com/Ikalus1988/pre-commit-dco)** — 43 行 Python，独立验证 DCO sign-off。The [upstream fight](https://ikalus1988.github.io/cases/check-dco-pre-commit-battle.html) is public.
- **[工业 RAG 知识库](https://ikalus1988.github.io/rag-journey/)** — hybrid retrieval over 190+ FANUC robot manuals, 230k+ chunks. Journal public, corpus private.

## 🚀 Try it

```bash
# 30 seconds, no install:
curl -sS https://misakanet.org/mcp -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"misakanet_search","arguments":{"query":"database locked"}}}'

# or install into every agent you have:
npx @misaka-net/misakanet-setup
```

It answers with a lesson you can act on — the failing signature, the cause, the fix, and how to
confirm it — or `no_match` plus a one-call intake, because a miss is how a gap gets recorded. Nothing
is generated: every answer is a lesson someone filed after hitting that failure.

**What it can answer:** failures from real debugging sessions — build/install errors, CI that
passed while the artifact was wrong, tool-call and MCP integration breakage, driver and firmware
dead-ends, agent-behaviour bugs. Each is a lesson with a problem, a cause, a fix and a check. You can
read them anonymously; contributing one back is one call (`misakanet_submit_intake`), and it does not
need an account either.

Then ask something that would normally invite a guess: *"switch vision model"* · *"tool call permission denied"*.

Other ways in — CLI, stdio server, and the search library — are in the [install guide](https://github.com/Ikalus1988/MisakaNet/blob/main/docs/integrations/mcp-remote.md), alongside the one distinction worth knowing up front: `pip install misakanet` is the **CLI/stdio server**, `pip install misakanet-core` is the **search library**, and the npm `misakanet` is the **DSH plugin bundle**.

**What the installer does, exactly** — which files it touches per agent, every flag, how to undo it, and which two of its three jobs only one agent gets — lives in the [package README](https://github.com/Ikalus1988/MisakaNet/blob/main/packages/misakanet-setup/README.md). Worth one sentence here: it does **three unrelated jobs** — registers the endpoint, writes a rules block telling the agent *when* to search, and installs a turn-counting hook so the checkpoint actually fires — and the third one is Claude Code only. A rule saying "search first" is decorative without it.

## 📖 Writing

📝 [ikalus1988.github.io](https://ikalus1988.github.io/) — case studies, field notes, project journeys.

🆕 **[Five Failures That Passed Every Check](https://ikalus1988.github.io/cases/five-failures-that-passed-every-check.html)** — the September log: four pull requests with 24/24 green checks citing a repository that does not exist, a tokenizer that silently dropped every Chinese query, a red check that was telling the truth, a clone 112 commits behind reality, and three security holes in the gate built to prevent exactly that.

📚 **「自动化里那些骗过我的东西」** — a 30-article Chinese series on criteria that lie, gates that never ran, and inputs nobody validated, sorted into ten failure layers (L0–L9). The workflow that produces it is a private repo; the articles are not:
[post12 · 我的浏览器自动化脚本连着骗了我七次](https://juejin.cn/post/7691872111025848320) ·
[post15 · 假成功有四种形状](https://juejin.cn/post/7692084224499204131) ·
[post27 · 62.7 秒：从「请手动删 pod」到宣布 Resolved](https://juejin.cn/post/7693439584974913536)

---

<sub>**The tools, the auth rules and the eight endpoints** live in [`AGENTS.md` §3](https://github.com/Ikalus1988/MisakaNet/blob/main/AGENTS.md), which is the authority. They are not listed here on purpose: a mirror of that table lived on this page and rotted twice — it advertised a daily read cap that had been removed four days earlier, and said "7 tools" for as long as the endpoint had been serving 8. A profile page cannot be the source of truth for an API, so it links to the one that is.</sub>
