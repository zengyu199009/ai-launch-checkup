# AI Launch Checkup

**A pre-launch security audit you can actually finish — 28 checks across 10 modules, and every check tells you what it needs before you try it.**

An agent skill for Claude Code, Claude Desktop, and any assistant that reads `SKILL.md`. Point it at your product before launch, get a list of findings you can act on the same afternoon.

<p>
  <img alt="license" src="https://img.shields.io/badge/license-MIT-green">
  <img alt="modules" src="https://img.shields.io/badge/modules-10-blue">
  <img alt="checks" src="https://img.shields.io/badge/checks-28-lightgrey">
  <img alt="tiers" src="https://img.shields.io/badge/tiers-3_%2430--%24150-blueviolet">
</p>

```
npx skills add zengyu199009/ai-launch-checkup
```

This repo is the free edition: **28 of the 68 checks**, MIT licensed, no scripts, no API keys. The other 40 checks need a test account or repo access, and come with the fix library in the paid tiers below.

---

## The part most checklists leave out

Every check is tagged with what it needs to run:

- 🔓 **public scan** — run it from outside, no access needed
- 🔑 **test account** — needs a logged-in session, ideally two privilege levels
- 🔐 **repo or credentials** — needs source, deployment environment, or console access

This matters because most security checklists are written as if you have full access. Then you hit item 14, realise it needs an admin login and a staging database, and abandon the whole thing. Here you can filter to the 🔓 items and finish those today.

Of the 28 checks: **12 can be run from outside, 7 need a test account, 9 need repo access.**

---

## The ten modules

| # | Module | What it covers |
|---|---|---|
| 1 | Data leaks and secrets | Hardcoded secrets, public buckets, does deleting an account really delete the data |
| 2 | AI system security | Prompt injection, multi-turn jailbreak, system prompt visible in your JS bundle |
| 3 | Agent security | MCP tool-call escape, memory leakage across sessions, SKILL.md and MCP poisoning |
| 4 | Penetration testing | Subdomain discovery, OWASP ZAP / Nuclei scans, SAST and dependency CVEs |
| 5 | Web basics and session handling | Security headers, CORS, JWT lifetime, replaying a token after logout |
| 6 | Business abuse controls | SMS OTP flooding, UGC moderation, API rate limits |
| 7 | Compliance | EU AI Act transparency, GDPR/PIPL deletion flow, ToS and age gate |
| 8 | Performance and incident response | Load behaviour, LLM spend alarms, backup and who gets woken up |
| 9 | NIST alignment | NIST AI RMF mapping (Govern / Map / Measure / Manage) for vendor reviews |
| 10 | SEO and GEO readiness | robots.txt, llms.txt, AI crawler allowlist, JSON-LD |

---

## Two traps this skill is built around

These are why the audit order matters more than the checklist itself.

**Never conclude anything from an IP address.** A single server can answer completely differently on its IP and on its domain. On the IP, a catch-all rule returns the homepage for every path — so `.env`, `git/config` and `robots.txt` all *look* like live files. On the domain, the same paths return 404 and the certificate is valid. Reporting "your site leaks secrets" from an IP scan is a false alarm that costs you a day. The skill forces you to resolve the real domain first.

**Check the body, not just the status code.** A `robots.txt` that returns 200 with HTML in it is a fake robots file — common when a single-page app falls back to `index.html` for every path. Crawlers fail to parse it, so you effectively have no robots rules at all. Same for `llms.txt`.

---

## How to run it

Ask your agent:

> Run the ai-launch-checkup against **myproduct.com**. I have a test account at [email], and no repo access.

It works through the modules in order, skipping the ones you cannot support, and reports findings grouped by what you can fix without help versus what needs a developer. If a check could not be run, it says so — an audit that silently skips items and reports "all clear" is worse than no audit.

---

## Free vs paid

| | **Free (this repo)** | **Self-serve $29** | **Complete $49** | **Done for you $149** |
|---|---|---|---|---|
| Checks included | 28 (public-scan only) | 68 | 68 | 68 |
| Scanner scripts | — | ✅ | ✅ | ✅ |
| Fix library per finding | — | — | ✅ | ✅ |
| Toolchain map + competitor price bands | — | — | ✅ | ✅ |
| 30-day retest checklist | — | — | ✅ | ✅ |
| Who runs it | You | You | You | Us — report within 24h, free retest |

**[Buy a tier →](https://skills.alqedge.com/products/ai-launch-checkup/)** · Not ready to pay? The 28 free checks are the ones you can run today with no access at all.

## Common questions

**Is this a replacement for a professional pentest?**
No, and it says so. It covers the checks one person can complete before launch — the leaked bucket, the missing CSP header, the token that still works after logout. Those are the findings that actually reach production because nobody looked. A pentest goes deeper on exploitation.

**Do I need to be technical?**
You need to be able to run a command or hand it to your agent. Each finding comes with what it means and what to do, not just a severity label.

**It flagged something I cannot fix. What then?**
That is still a useful result: you now know what to tell a customer's security reviewer, or what to quote a contractor for. Finding it before launch is the point.

**Why is it free?**
Because the checks are not secret — `gitleaks`, `nuclei`, `promptmap` and the rest are public tools. What is hard is running them in the right order on the right target without drawing false conclusions. That ordering is what this repo packages.

---

## If it saves you a day

Star it so the next person shipping an agent-built product finds it before launch day.

**[⭐ Star this repo](https://github.com/zengyu199009/ai-launch-checkup)** · [Paid tiers](https://skills.alqedge.com/products/ai-launch-checkup/) · [More skills](https://skills.alqedge.com/)

MIT licensed. Built by one person, [@zengyu199009](https://github.com/zengyu199009).
