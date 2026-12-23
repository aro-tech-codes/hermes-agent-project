# Aro Agent — Personal AI Agent Project

> A self-hosted personal AI agent that stays mine whether or not I have a paid AI subscription. I speak or type a command from my phone or desktop, and the agent does the work — in the cloud, and on my own PC.

**Status (23 Dec 2026):** Hermes Agent live on AWS Sydney with personal ChatGPT as primary model and a verified free-model fallback chain (each fallback tested in isolation). Next: PC companion + voice app, built by the owner in Kotlin Multiplatform with Codex using [CODEX-PROMPT.md](CODEX-PROMPT.md). These are living documents — updated as work proceeds. See [STATUS.md](STATUS.md) for the dated progress log.

---

## 1. Purpose

I currently have ChatGPT Plus, but it may end. The goal is a personal agent of my own that:

- works **for free** when I have no paid tool,
- is **fast** while a paid subscription is active,
- can **operate my own PC** on command (files, projects, builds, tests) — visibly, so I can demo "this is my personal AI",
- keeps its **memory, files, and contact route under my control**, independent of any single model provider.

Key idea: **the agent is mine; the model is interchangeable.** Speed and quality come mainly from the model, not the server. The server is just the house.

## 2. Architecture

```mermaid
flowchart TD
    A[Voice / Text App<br/>KMP: Android + Desktop] -->|command| B[Hermes Agent<br/>AWS EC2, Sydney]
    T[Telegram Bot<br/>backup contact] -->|command| B
    B --> M{Model layer}
    M -->|primary| P[ChatGPT Plus]
    M -->|fallback 1| GE[Gemini free]
    M -->|fallback 2| O[OpenRouter free]
    M -->|fallback 3| Z[Z.AI GLM free]
    B -->|approved actions| H[PC Companion<br/>small program on my Windows PC]
    H --> PC[My PC: files, projects,<br/>build, test]
```

Plain-text version:

```
Mobile / Desktop App, KMP (voice or text command)
        |
        v
Hermes Agent on AWS EC2  <- brain, memory, scheduled work, 24/7
        |
        +--> Model: ChatGPT Plus now, free-model fallback chain after
        |
        +--> PC Companion (small helper program)
                    |
                    v
             My Windows PC: files, projects, build, test

Backup contact: Telegram bot (owner-only)
```

## 3. Components

### 3.1 Brain — Hermes Agent (cloud)
[Hermes Agent](https://hermes-agent.nousresearch.com) by Nous Research: an open-source personal agent you install and run yourself, connectable to many model providers. It holds memory, skills, scheduled jobs, and the tool-execution loop (the "harness": model = brain, harness = body and hands).

- Installed version: **Hermes Agent v1.0.8 (2026.9.24), stable**
- Install directory: `~/.hermes/hermes-agent`, config: `~/.hermes/config.yaml`, secrets: `~/.hermes/.env` (owner-only permissions)
- Runs on the cloud machine, **not** on my PC (PC disk space is low; a full Hermes install needs ~5 GB).

### 3.2 Model layer — paid primary, free fallback chain
| Priority | Provider | Why |
|---|---|---|
| Primary | ChatGPT Plus, personal account (`openai-codex` / `gpt-6-sol`) | Fastest/best quality while subscription lasts; switched from workspace account 22 Dec 2026 when its limit was reached |
| Fallback 1 | Gemini `gemini-3.5-flash-lite` | Verified in isolation: replied OK in ~4s |
| Fallback 2 | OpenRouter `nvidia/nemotron-3.5-lightning:free` | Verified in isolation: replied OK in ~4s |
| Fallback 3 | Z.AI `glm-4.5-flash` | Verified in isolation: replied OK in ~42s (slow, last resort) |

Design rule: if the primary model's limit ends, the agent **shifts down the chain automatically** instead of dying. Fallback order is fastest-first.

Hermes provider notes (verified on the machine, 22 Dec 2026):
- **Every fallback was tested separately, in isolation, with the rest of the chain cleared** — so no provider could silently fall through to another and fake a pass. All three replied to a real Hermes chat prompt.
- The first chain failed that test and was replaced: the original Groq model no longer existed (404) and Groq's free token-per-minute limit (8,000) is far below Hermes' system/tool overhead, so **Groq was removed from the chain**. The original Gemini model was slow/unreliable, the original OpenRouter free model was no longer free, and the original Z.AI model required balance. Lesson: a configured fallback is not a verified fallback — free-model names rot, re-test individually before relying on the chain.
- Env var names: `GEMINI_API_KEY` / `GOOGLE_API_KEY`, `OPENROUTER_API_KEY`, `GLM_API_KEY`. All keys are installed in `~/.hermes/.env` (chmod 600); values are never documented.
- `hermes fallback list` verifies the chain. Account switching works: `hermes auth list/status/remove/logout openai-codex`, re-add via `hermes auth add openai-codex --type oauth --no-browser` + device-code page — so a new ChatGPT account can replace the current one when a subscription ends.
- **Keys are entered by the owner directly on the server, never committed to git.**

Caution: Hermes on ChatGPT Plus also consumes the Plus/Codex allowance, so heavy coding stays in Codex; Hermes handles lighter, scheduled, and remote work.

### 3.3 Hand — PC companion (next; owner builds in KMP with Codex)
A small helper program on my Windows PC (megabytes, not gigabytes) that lets the cloud agent, with permission:

- read/edit files in approved folders,
- run commands, build, and test projects,
- visibly operate the PC during a demo (I speak from mobile, the PC screen does the work).

Safety model:
- Start with a **test folder only**; expand to project folders as trust builds.
- Read / build / test: allowed directly.
- Delete / install / send messages / other dangerous actions: **Allow/Deny approval** in the app first.
- No bank, client, or sensitive personal files in scope initially.
- PC must be on, awake, and online for PC work; if it is off, the agent says so while cloud work continues.

### 3.4 App — voice/text app in Kotlin Multiplatform (next; owner builds with Codex)
Decision (23 Dec 2026): skip the PWA-first route. The owner builds **both** the PC companion and the voice app himself in **one Kotlin Multiplatform project** (Android + Windows desktop, Compose), using the copy-paste build prompt in [CODEX-PROMPT.md](CODEX-PROMPT.md). The app is the **main contact route**:

- Mic button (voice → text shown before sending), chat with streaming replies, optional spoken replies (TTS).
- Allow/Deny approval buttons for dangerous PC actions.
- PC online/offline status, current model indicator, server settings with securely stored token. Single user.

Voice honesty: English commands transcribe cleanly; Urdu and mixed Urdu-English can have errors, so the recognized text is always shown before sending.

### 3.5 Telegram backup (planned)
- Official Telegram bot as the **backup** contact route when the app is unavailable.
- Owner-only allowlist: only my Telegram account can command the agent.
- WhatsApp was deliberately dropped: its unofficial bridge carries account-ban risk.

## 4. Hosting history — how we got to AWS

### 4.1 Oracle Cloud Always Free — tried, closed (Dec 2026)
Oracle's Always Free tier was the first choice (strongest permanent free offer). It did not work out:

- An old Oracle account had been suspended (Nov 2026) and terminated (Dec 2026).
- A fresh signup attempt failed: Oracle allows one free promotion per person.
- Oracle support confirmed in writing: the old account was in deleting status, could not be reactivated, and **Free Tier eligibility cannot be restored** — re-registering would be paid only.
- Decision: **Oracle route closed, do not retry.** Lesson: a "free forever" tier is only free if the provider lets you in.

### 4.2 AWS Free Plan — chosen (21 Dec 2026)
- New AWS account on the **Free plan** (not Paid): $100 signup credit, up to $100 more from five $20 activity credits; plan lasts up to 6 months or until credits are used.
- Region locked by the Free plan to **Asia Pacific (Sydney), ap-southeast-2**.
- A **$10/month budget alert** was created on day one (alerts at 85% actual, 100% actual, 100% forecasted).
- **Never upgrade to the Paid plan without an explicit budget decision.** Earn first, then spend.

### 4.3 Identity verification hold (21–22 Dec 2026)
- First EC2 launch attempt failed; AWS suspended the project pending identity verification and requested a government ID plus a recent payment-method statement via a secure upload link, with a deadline.
- Documents were uploaded by me personally through that link; AWS confirmed receipt the same day.
- Next day (22 Dec 2026) AWS emailed **"Project Access Restored"** — hold removed, all projects active.
- Lessons: new cloud accounts can be held for verification even after card + phone checks pass; keep ID/statement PDFs ready; upload sensitive documents yourself, only through the provider's own link; do not open a second account during review.

## 5. The machine

| Item | Value |
|---|---|
| Cloud | AWS EC2, Asia Pacific (Sydney) |
| Instance type | c7i-flex.large — 2 vCPU, 4 GiB RAM |
| OS | Ubuntu Server 24.04 LTS |
| Disk | 30 GiB gp3 |
| Access | SSH key pair only; security group allows SSH (22) only, no HTTP/HTTPS |
| Extras | No Elastic IP, no detailed monitoring, no paid add-ons |
| Cost | Covered by Free-plan credits (~$80/month of credit if always on; stop/start discipline preserves credit) |

The 4 GB size was a deliberate choice over a cheaper 2 GB option: the agent should feel fast in demos, and credit burn is managed by stopping the machine when idle for long stretches.

> Deliberately not documented here: public IP, account ID, key material, or any credential. Those live outside this repo.

## 6. Hermes installation (reproducible steps)

On a fresh Ubuntu 24.04 EC2 instance, as the `ubuntu` user (not root):

```bash
# 1. Install (official installer)
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash

# 2. If the installer pauses at a sudo password prompt for a system
#    dependency (we hit this with libatomic1): EC2 Ubuntu images have
#    passwordless sudo — verify and install the dependency, then re-run.
sudo -n true && sudo apt-get install -y libatomic1
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash

# 3. Verify
source ~/.bashrc
hermes --version
# -> Hermes Agent v1.0.8 (2026.9.24) · stable

# 4. Configure providers / fallbacks (interactive; enter keys yourself)
hermes setup          # primary provider (ChatGPT Plus sign-in done by owner)
hermes fallback add   # repeat per fallback provider, fastest first
hermes fallback list  # verify the chain
```

Notes:
- The installer auto-opens interactive setup; cancel it if you want to configure providers deliberately later.
- Secrets go in `~/.hermes/.env` (keep owner-only permissions, `chmod 600`). Never commit `.env`.

## 7. Security model

- **SSH key only**, no password login; only port 22 open; no public web ports.
- **No public unauthenticated gateway.** Hermes' API server, when enabled, requires a long random key and stays behind private networking (Tailscale planned) or TLS + auth.
- **Owner-only command routes:** app login + Telegram allowlist.
- **Approval gates** for dangerous PC actions (Allow/Deny).
- **Scoped PC access:** test folder first, sensitive files out of scope.
- **Secrets hygiene:** API keys entered by the owner directly on the server; never in chat, never in git. `.env` is git-ignored.
- **Backups:** weekly copy of Hermes memory/settings kept outside the cloud host, so changing hosts is a move, not a loss.
- **Cost guardrails:** budget alert from day one; no Paid-plan upgrade without an explicit decision.

## 8. Cost & credit management

- Current spend: **$0 out of pocket** (AWS Free-plan credits).
- Credit runway: $100 at signup + up to $100 from activity credits; 4 GB machine always-on burns roughly $80/month of credit, so the 6-month plan clock is the real limit.
- Remaining activity credits (EC2, Lambda, RDS/Aurora, Bedrock, Amplify, DynamoDB, Budgets — verify exact list in console) should be completed carefully with cleanup of temporary resources.
- After credits/6 months: decide then — small paid VPS, move to an office/home server, or a smaller free tier. Memory/settings backups make the move cheap. Earn first, then spend.

## 9. Roadmap / status checklist

- [x] Architecture & plan approved (21 Dec 2026)
- [x] Oracle route investigated and closed with evidence
- [x] AWS Free-plan account created, budget alert set
- [x] Identity verification completed, account restored
- [x] EC2 machine launched (Sydney, 4 GB, SSH-only)
- [x] Hermes Agent v1.0.8 installed and version-verified
- [x] ChatGPT Plus connected as primary (workspace first; switched to personal account 22 Dec 2026 after workspace limit)
- [x] Free-model fallback chain configured, keys installed, **each fallback verified in isolation** (Groq removed: model gone + free limits too small for Hermes)
- [x] Documentation uploaded to AroTech GitHub and separately to seekhlo2021 GitHub (approved 23 Dec 2026; living docs, updated as work proceeds)
- [ ] PC companion v1 (KMP desktop; test-folder scope, Allow/Deny) — owner builds with Codex, prompt in CODEX-PROMPT.md
- [ ] Voice/text app (KMP Android + desktop) — same project/prompt
- [ ] Telegram bot backup (owner-only)
- [ ] Hardening: restrict SSH, Tailscale private network, gateway auth, weekly backup job
- [ ] Remaining AWS activity credits completed + cleanup

## 10. Lessons learned

1. **Free tiers have gates.** Oracle's Always Free is excellent — for people it lets in. One-promotion-per-person rules and deleted-account history can close the door permanently; get the provider's answer in writing before building on hope.
2. **Verification holds are normal.** A brand-new AWS account passed card + phone checks and was still suspended at first launch. Budget a day for document review; keep ID + statement PDFs ready.
3. **The model is the speed.** A bigger server does not make a free model feel like a flagship. Spend effort on the model chain, not the machine.
4. **Fallbacks must be pre-configured.** The time to set up free-model fallbacks is while the paid model still works, not after it ends.
5. **Keys never travel through chat or git.** Owner enters secrets directly on the server; docs record variable names only.
6. **Test fallbacks in isolation.** The first fallback chain looked configured and provider APIs returned 200, yet most models were dead, paid, or too small for Hermes' overhead. Only one-by-one real-reply tests exposed it. A configured chain is not a verified chain.
7. **Document as you go.** Decisions (region, machine size, dropped WhatsApp, closed Oracle) are recorded with dates and reasons, so future-me doesn't re-litigate them.

## 11. Repository / publishing notes

This folder is repo-ready, **living documentation**: uploaded to the **AroTech** GitHub account and separately to the **seekhlo2021** GitHub account (owner approved 23 Dec 2026, to show a senior), and updated as each phase lands. Before any push: re-scan for secrets/IPs/account IDs (none should be present), confirm `.gitignore` covers `.env` and key files.

Suggested push commands (per account):

```bash
cd hermes-agent-project
git init
git add README.md STATUS.md CODEX-PROMPT.md .gitignore
git commit -m "Document Hermes personal agent project"
git branch -M main
git remote add origin <repo-url>
git push -u origin main
```

---

*Maintained by Muhammad Talha Hafeez (AroTech). Progress log: [STATUS.md](STATUS.md).*
