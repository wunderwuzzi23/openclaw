---
summary: "CLI reference for `openclaw security` (audit and fix common security footguns)"
read_when:
  - You want to run a quick security audit on config/state
  - You want to apply safe “fix” suggestions (chmod, tighten defaults)
title: "security"
---

# `openclaw security`

Security tools (audit + optional fixes).

Related:

- Security guide: [Security](/gateway/security)

## Audit

```bash
openclaw security audit
openclaw security audit --deep
openclaw security audit --fix
```

The audit warns when multiple DM senders share the main session and recommends **secure DM mode**: `session.dmScope="per-channel-peer"` (or `per-account-channel-peer` for multi-account channels) for shared inboxes.
It also warns when small models (`<=300B`) are used without sandboxing and with web/browser tools enabled.

## Code safety scan (skills + plugins)

When you run a deep audit (`openclaw security audit --deep`), OpenClaw also performs a **static code safety scan** of installed skills and plugins. This is a heuristic “smoke test” intended to catch common malicious patterns early.

Examples of what it flags:

- **Dangerous execution** (`child_process.exec/spawn`, `eval`, `new Function`)
- **Obfuscation indicators** (large base64 payloads, hex-encoded strings)
- **Invisible Unicode** (zero-width characters, variation selectors, Unicode tag characters, and bidirectional control characters that can enable “Trojan Source”-style visual deception)

If invisible Unicode is found, the report evidence is rendered with inline markers like `<U+202E RIGHT-TO-LEFT OVERRIDE>` so you can see exactly which code points are present.
