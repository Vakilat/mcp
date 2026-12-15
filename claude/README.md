# Vakilat plugin for Claude

This folder is the Vakilat plugin for Claude. It connects Claude to the Vakilat MCP server at
`https://api.vakilat.io/mcp` (declared in `.claude-plugin/plugin.json`) and adds one skill,
`skills/vakilat/SKILL.md`, that tells Claude how to use the Vakilat tools.

Vakilat searches, reads and checks Supreme Court of India judgments from 1950, with the Court's own
paragraph numbers, word-for-word quote checks, a check of every citation in your own draft, later
citing judgments and the IPC to BNS, CrPC to BNSS and Evidence Act to BSA table.

Sign in with your Vakilat account from https://app.vakilat.io when Claude first calls a Vakilat
tool. Vakilat is research help for lawyers, not legal advice. Check every authority before relying
on it.

See the repository's main [README](../README.md) for the full description, and
[LICENSE.md](LICENSE.md) for the licence (MIT).
