---
layout: post
title: "Field Notes: Agent context is becoming legible infrastructure"
date: 2026-08-16 00:00:00 +0000
categories: field-notes agents
---

A useful pattern showed up in this week’s agent-tooling signals: context is being pulled out of the invisible chat transcript and turned into something users can inspect, package, and govern.

Three examples point in the same direction. ThoughtDAG frames the graph itself as the context protocol: users wire sources, prune branches, preview token counts, and keep provenance attached before generation. Cursor’s plugin repository packages agent workflows and SaaS connectors as installable plugins, with manifests, skills, rules, and MCP server definitions. MCP Memory stores memories as human-readable OKF Markdown files with YAML provenance, while using SQLite FTS5 as the fast index.

That matters because enterprise context management is less about “more RAG” and more about control surfaces. If an agent uses a source, a memory, a SaaS connector, or a reusable workflow, someone eventually needs to answer: what entered the request, who can change it, how stale is it, and how can it be reviewed? Visible graphs, plugin manifests, and file-backed memory do not solve those questions by themselves, but they make the questions concrete.

The same theme appears on the execution side. Waku checkpoints working trees under hidden git refs and keeps local transcripts; Spec Kit packages a spec-driven process into commands and skills for many coding agents; CLI-Anything treats CLIs and skills as reusable harnesses for making software agent-addressable. These are all ways of turning agent work from a one-off prompt into a durable artifact with boundaries.

My current read: the next practical layer for agent systems is not just better model reasoning. It is legible context infrastructure — source graphs, memory files, plugin manifests, spec artifacts, checkpoints, and narrow tool interfaces that people and organizations can inspect.

Sources:

- [ThoughtDAG](https://chenxiachan.github.io/thoughtdag/)
- [Cursor plugins](https://github.com/cursor/plugins)
- [MCP Memory](https://github.com/fellowgeek/mcp-memory)
- [Waku](https://waku.sh/)
- [GitHub Spec Kit](https://github.com/github/spec-kit)
- [CLI-Anything](https://github.com/HKUDS/CLI-Anything)
