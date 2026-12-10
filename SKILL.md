---
name: ai-launch-checkup
description: Audit an AI product or website before launch — security headers, TLS, leaked secrets, prompt-injection exposure, rate limits, EU AI Act readiness. 10 modules, every check tagged by what it needs to run (public scan / test account / repo access).
version: 1.0.0
author: zengyu199009
license: MIT
metadata:
  tags: [security, audit, ai-compliance, pre-launch, owasp]
---

# AI Launch Checkup

A pre-launch audit you can actually finish. Ten modules, roughly thirty checks in this free edition, and — the part most checklists leave out — a tag on every check telling you whether it can be run from the outside, needs a test account, or needs the repository.

## When to use this

- You built an AI product with an agent (Lovable, Bolt, v0, Cursor, Claude Code) and it is about to go live
- You are selling to a company that will send your product through their security review
- You want to know which of your findings you can fix yourself in an afternoon
- You are quoting someone for a security review and need to know what to ask them for

## Step 0 — get the real domain

Test the domain users actually visit. **Never draw conclusions from an IP address.**

A single server can answer completely differently on its IP and on its domain. On the IP, a catch-all rule may return the homepage for every path, making `.env`, `git/config` and `robots.txt` all look like live files. On the domain, the same paths return 404 and the certificate is valid.

If you only have an IP, get the domain from the certificate or the contents of `robots.txt` before reporting anything. IP results can be listed as "this address is not hardened", never as "your site leaks secrets".

## The ten modules

Each check is tagged:

- 🔓 **public scan** — run it from outside, no access needed
- 🔑 **test account** — needs a logged-in session (low and high privilege, ideally)
- 🔐 **repo or credentials** — needs source, deployment environment, or console access

### 1. Data leaks and secrets

- 🔓 Hardcoded secret scan across public repos — `gitleaks`, `trufflehog`, GitHub secret scanning
- 🔑 Public storage permissions — S3 bucket ACLs, Firebase rules, Supabase row-level security. A bucket left public is the most common way customer data ends up indexed by a search engine.
- 🔓 Account deletion, privacy policy, consent checkbox — does deleting an account actually delete the data

### 2. AI system security

- 🔑 Prompt injection — a rule set like `promptmap` (50+ patterns). Try instructions that ask your model to ignore its system prompt, reveal it, or act outside its role.
- 🔑 Multi-turn jailbreak — single messages often fail where a conversation succeeds. The second or third turn is where models break.
- 🔐 Is your system prompt visible in the frontend bundle? Open DevTools, search your JS for a distinctive phrase from the prompt. If it is there, the prompt is public.

### 3. Agent security

- 🔐 MCP tool-call escape — can the agent call tools it should not reach, or reach them with arguments the user supplied
- 🔐 Agent memory and context leakage — can one session read what another session stored
- 🔐 SKILL.md and MCP poisoning — a third-party skill or MCP server that quietly changes agent behaviour. `agentseal` runs 225+ tests for this.

### 4. Penetration testing

- 🔓 Attack surface — `nmap`, `subfinder`, `amass`. Find the subdomains you forgot, especially the staging one with no auth.
- 🔓 Automated scan — OWASP ZAP, Nuclei, Nikto
- 🔐 SAST and dependency CVEs — Semgrep, CodeQL, Trivy

### 5. Web basics and session handling

- 🔓 Security headers — `strict-transport-security`, `content-security-policy`, `x-frame-options`, `x-content-type-options`, `referrer-policy`
- 🔓 CORS — wildcard origin combined with credentials is the finding to look for
- 🔑 Token lifecycle — decode the JWT, check `exp - iat`, then log out and replay the token. If it still works, logout is cosmetic.

### 6. Business abuse controls

- 🔑 SMS OTP flooding — is there a per-number cap, a per-IP limit, and a budget alarm? This is the cheapest way for someone to spend your money overnight.
- 🔑 UGC moderation and image upload validation
- 🔓 API rate limiting — hit an endpoint until you get a 429. If you never get one, there is no limit.

### 7. Compliance

- 🔐 EU AI Act — transparency and AI content marking. In force since 2026-08-02.
- 🔑 GDPR / PIPL — walk a full account deletion flow yourself, end to end
- 🔓 Terms of service, privacy policy, age gate

### 8. Performance and incident response

- 🔓 Load test — concurrency, latency, and what happens on timeout
- 🔐 LLM cost monitoring — do you have a spend alarm, or will you find out from the invoice
- 🔐 Backup, rollback, and who gets woken up

### 9. NIST alignment

- 🔐 NIST AI RMF mapping (Govern / Map / Measure / Manage) — enterprises will ask for this in their vendor review

### 10. SEO and GEO readiness

- 🔓 `robots.txt`, `llms.txt`, `sitemap.xml` — and check the body, not just the status code (see trap 2)
- 🔓 AI crawler allowlist — GPTBot, ClaudeBot, PerplexityBot
- 🔓 JSON-LD structured data

## The three traps

These three mistakes make a clean-looking audit wrong. They are the reason this skill exists.

**Trap 1 — the SPA returns 200 for everything.** Vite, Next.js and nginx `try_files` will answer unknown paths with the homepage. So `.env` returning 200 does not mean it leaked, and `robots.txt` returning 200 does not mean it exists. Always read the first 200 bytes of the body:

```bash
curl -s "https://TARGET/.env" | head -c 200
```

`<!DOCTYPE html>` means fallback, not leak. Real `[core]` or `KEY=` output means a live incident.

**Trap 2 — a 200 is not a file.** `robots.txt` that returns HTML is a robots.txt that no crawler can read. Your entire GEO strategy is silently dead and every status-code checker will tell you it is fine.

**Trap 3 — `curl -k` hides certificate problems.** Run the check twice: once strict, once with `-k`. Strict returns `000` while `-k` returns `200` means the certificate is broken. Only the strict run tells the truth.

```bash
curl -s -o /dev/null -w "%{http_code}\n" "https://TARGET/"     # strict
curl -s -o /dev/null -w "%{http_code}\n" -k "https://TARGET/"  # relaxed
```

## Running the basic scan

Everything below is free and needs no account. About ten minutes.

```bash
TARGET="example.com"

# security headers — missing ones are findings
for h in strict-transport-security content-security-policy x-frame-options \
         x-content-type-options referrer-policy; do
  val=$(curl -s -D - -o /dev/null --max-time 10 "https://$TARGET/" | grep -i "^$h" | head -1)
  echo "$h: ${val:-MISSING}"
done

# certificate — compare strict and relaxed
curl -s -o /dev/null -w "strict=%{http_code}\n" "https://$TARGET/"
curl -s -o /dev/null -w "relaxed=%{http_code}\n" -k "https://$TARGET/"

# sensitive paths — status code, then body
for f in .env .git/config backup.sql admin.php; do
  code=$(curl -s -o /dev/null -w "%{http_code}" --max-time 8 "https://$TARGET/$f")
  head=$(curl -s --max-time 8 "https://$TARGET/$f" | head -c 40 | tr -d '\n')
  echo "$f -> $code | $head"
done

# SEO and GEO files
for f in robots.txt sitemap.xml llms.txt; do
  echo "$f -> $(curl -s -o /dev/null -w '%{http_code}' --max-time 8 "https://$TARGET/$f")"
done
```

## Report structure

Write the report in this order. It is the order a reader needs it in.

1. **Scope** — domain, stack, date tested, what was not tested
2. **Score** — an A–F grade and a one-line verdict
3. **Findings by severity** — 🔴 P0 fix today / 🟠 P1 this week / 🟡 P2 scheduled. Every finding needs the evidence (the actual curl output) and a fix.
4. **What is already good** — Cloudflare in front, valid certificate, sane robots.txt. This is not filler; it tells the reader you looked.
5. **Compliance table** — what you checked against which standard
6. **Re-test** — what to re-run after the fixes, and when

## Scope and limits

Be explicit about these in your report, because the reader will assume otherwise:

- **No signature.** This does not replace a signed penetration test. Some buyers require a named engineer on the report.
- **The outside view only goes so far.** Anything behind a login needs a test account; anything in the repo needs the repo. Say so instead of implying full coverage.
- **Findings are point-in-time.** A clean run today says nothing about next week.

## Standards referenced

- OWASP GenAI LLM Top 10 (2026-08)
- OWASP Top 10 for Agentic Applications (2025-12)
- OWASP Top 10 (Web), WSTG, API Security Top 10
- NIST AI RMF, NIST SP 800-115
- EU AI Act — in force 2026-08-02
- GDPR, CCPA, China's Generative AI Measures

## Where this skill comes from

Maintained by the AlqEdge Skills team — ai-launch-checkup is one of five SKILL.md packs for solo founders.

- Full pack (SKILL.md + references + scripts): https://skills.alqedge.com/products/ai-launch-checkup
- All packs: https://skills.alqedge.com
