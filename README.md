# AI Launch Checkup

> **Install in one line:** `npx skills add zengyu199009/ai-launch-checkup`
>
> **Full pack** (references, scripts, demo report) → [skills.alqedge.com/products/ai-launch-checkup](https://skills.alqedge.com/products/ai-launch-checkup)
>
> Free Lite version is this repo. The paid pack is for people who want the calculators, the real 2026 baselines and a worked example — not a paywall on the basics.

---

A pre-launch audit for AI products and vibe-coded sites — ten modules, each check tagged by what it needs to run.

Most security checklists assume you have a pentest team and two weeks. Most people shipping an AI product with an agent have neither. This is the version that fits in an afternoon.

## What it does

| Module | What gets checked |
|---|---|
| 1. Data leaks and secrets | Hardcoded secrets in public repos, public storage buckets, whether account deletion actually deletes |
| 2. AI system security | Prompt injection, multi-turn jailbreak, system prompt leaking into the frontend bundle |
| 3. Agent security | MCP tool-call escape, agent memory leakage, SKILL.md and MCP poisoning |
| 4. Penetration testing | Attack surface, automated scanning, SAST and dependency CVEs |
| 5. Web basics and sessions | Security headers, CORS, JWT lifecycle, does logout actually revoke the token |
| 6. Business abuse controls | SMS OTP flooding, UGC moderation, whether rate limits exist at all |
| 7. Compliance | EU AI Act transparency, GDPR deletion flow, terms and privacy pages |
| 8. Performance and incident response | Load behaviour, LLM spend alarms, backup and rollback |
| 9. NIST alignment | AI RMF mapping for enterprise vendor reviews |
| 10. SEO and GEO readiness | robots.txt, llms.txt, sitemap, AI crawler allowlist, JSON-LD |

Every check carries one of three tags, and this is the part that makes the list usable:

- 🔓 **public scan** — no access needed, run it right now
- 🔑 **test account** — needs a logged-in session
- 🔐 **repo or credentials** — needs source or console access

If you are quoting a client for a review, those tags tell you exactly what to ask them for before you start.

## Why it exists

Three mistakes make an otherwise careful audit wrong. All three are easy to make and hard to notice.

**A 200 is not a file.** Vite, Next.js and nginx `try_files` answer unknown paths with the homepage. So `.env` returning 200 does not mean it leaked — and `robots.txt` returning 200 does not mean it exists. A robots.txt that returns HTML is a robots.txt no crawler can read, which means the whole GEO strategy is dead while every status-code checker reports it healthy.

**The IP address lies.** The same server can answer completely differently on its IP and on its domain. On the IP a catch-all rule returns the homepage for everything, so `.env`, `.git/config` and `robots.txt` all look like live files. On the domain the certificate is valid and every one of those paths is a 404. Audit an IP and you write a report full of fake criticals.

**`curl -k` hides certificate problems.** Run strict and relaxed, compare. Strict says `000` while `-k` says `200` means the certificate is broken. One run alone will not tell you.

These are not edge cases. They are the default behaviour of a modern frontend deployment, and they are why this skill spends more words on how to read a result than on how to produce one.

## What's included

```
SKILL.md      the methodology — 10 modules, ~30 checks in this free edition,
              the three traps, a runnable curl scan, report structure
LICENSE       MIT
```

## Install

```bash
npx skills add zengyu199009/ai-launch-checkup
```

Or clone it and point your agent at `SKILL.md`:

```bash
git clone https://github.com/zengyu199009/ai-launch-checkup.git
```

Works with any agent that reads a `SKILL.md` — Claude Code, Claude Desktop, Cursor, Codex, Gemini CLI, and others.

## Use it like this

```
Run a launch checkup on https://example.com — use the ai-launch-checkup skill.
Report findings as P0/P1/P2 with the evidence for each.
```

The agent runs the public scans, sorts findings by severity, and tells you which ones need a test account before it can go further.

## Scope and limits

- This does not replace a signed penetration test. Some buyers want a named engineer on the report.
- The public-scan tier cannot see behind a login. Anything in module 2, 3 or 6 that needs an account is marked 🔑 for that reason.
- Findings are point-in-time. A clean run today says nothing about next week.

## License

MIT

---

More skills: [skills.alqedge.com](https://skills.alqedge.com)
