# Project Status Log — Aro Agent (Hermes Personal Agent)

Dated progress log. Newest first. No secrets, IPs, or account IDs in this file.

## 2026-12-23 — Docs go live; companion + voice app move to owner-built KMP
- Current truth: Hermes Agent v1.0.8 live on AWS EC2 Sydney (c7i-flex.large, Ubuntu 24.04, SSH-only, Free-plan credits, no Paid upgrade).
- Primary model: owner's **personal** ChatGPT account (`openai-codex` / `gpt-6-sol`), switched 22 Dec 2026 after the workspace account hit its limit; test replied OK. Account sign-out/sign-in swap confirmed working.
- Verified fallback chain (each tested **in isolation** with a real reply, chain cleared so nothing could mask a failure): Gemini `gemini-3.5-flash-lite` (OK ~4s) → OpenRouter `nvidia/nemotron-3.5-lightning:free` (OK ~4s) → Z.AI `glm-4.5-flash` (OK ~42s). **Groq removed**: its model no longer exists and its free token-per-minute limit is far below Hermes' overhead. All keys installed server-side (chmod 600); no values in docs. Free-model names rot — re-test individually before relying on the chain.
- Owner decision: PC companion + voice app will be built by the owner himself in **one Kotlin Multiplatform project** (Android + Windows desktop) with Codex. Copy-paste build prompt added: [CODEX-PROMPT.md](CODEX-PROMPT.md). PWA-first route dropped.
- Owner approved uploading this documentation now — to AroTech GitHub and separately to seekhlo2021 GitHub — and updating it as work proceeds (living docs), instead of waiting for project completion.
- Still planned: Telegram bot backup (owner-only), hardening (restrict SSH, Tailscale/private networking, gateway auth, weekly memory/settings backup), AWS credit-activity completion + cleanup, credit-burn discipline (~$80/month of credit if the 4 GB machine runs always-on).

## 2026-12-22 — Hermes live on AWS
- AWS emailed "Project Access Restored": identity-verification hold removed, all projects active.
- EC2 machine launched in Sydney: c7i-flex.large (2 vCPU / 4 GiB), Ubuntu 24.04 LTS, 30 GiB gp3, SSH-only security group, existing key pair, no Elastic IP / detailed monitoring / paid extras.
- Hermes Agent installed via official installer as `ubuntu` user. Installer paused at a sudo prompt for the `libatomic1` dependency; resolved via EC2 passwordless sudo (`sudo -n true`), dependency installed, installer re-run cleanly.
- Verified: **Hermes Agent v1.0.8 (2026.9.24) · stable**. Interactive setup cancelled deliberately; no credentials configured yet.
- Fallback design finalized: ChatGPT Plus primary → Groq → Gemini → OpenRouter free → Z.AI GLM (fastest first). Provider/env-var research done on-machine (Groq = custom OpenAI-compatible provider). Non-secret fallback config structure being prepared; owner will enter keys himself.
- Documentation written (README.md + this log). GitHub upload to AroTech + seekhlo2021 planned later, not yet.

## 2026-12-21 — Plan approved, Oracle closed, AWS chosen, verification hold
- Purpose settled: free personal agent for when no paid tool is available; must operate my own PC; own voice app primary, Telegram backup, WhatsApp dropped (ban risk).
- Full plan approved and written (brain in cloud + PC companion hand + voice PWA → KMP + Telegram backup).
- Oracle: signup failed (one free promotion per person); support confirmed old account deleting, Free Tier eligibility cannot be restored, re-register paid only. **Oracle route closed — do not retry.**
- AWS Free plan chosen instead. Account created: Free plan, $100 credits, region locked to Sydney, $10 budget alert set. 4 GB machine chosen knowing credit burns faster.
- First EC2 launch blocked: AWS suspended project for identity verification (government ID + payment statement, secure upload link, deadline next day). No machine created, no cost incurred.
- Documents uploaded by owner; AWS confirmed receipt same day ("Documents Received").

## 2026-12-21 (earlier) — Research & decisions
- Compared Muse / Hermes / Claude Duet: keep Muse as main agent; Hermes as own backup agent; no extra subscription purchase ($0 rule).
- Speed conclusion: model decides speed/quality, server is just the house. ChatGPT Plus can power Hermes; free models are the post-Plus fallback.
- Hermes not to be installed on my PC (low disk); cloud brain + small PC companion instead.
- Free-hosting research: Oracle Always Free (strongest, later closed), Google e2-micro (1 GB, too small), Azure/AWS/Google trial credits, Kaggle/Colab (sessions, not persistent).
- Office local-AI server idea noted as tentative only (not approved/bought).

## Next up
1. Owner builds PC companion + voice app in KMP with Codex (CODEX-PROMPT.md); MVP first, test-folder scope, Allow/Deny approvals.
2. Define/connect the backend contract between app/companion and cloud Hermes (authenticated, no public unauthenticated port).
3. Telegram bot backup (owner-only allowlist).
4. Hardening: restrict SSH, Tailscale, gateway auth, weekly memory/settings backup.
5. Complete remaining AWS activity credits with cleanup; watch credit burn.
6. Keep README/STATUS updated after each phase and push to both GitHub accounts.

## Account switching requirement (2026-12-22)
- If ChatGPT Plus ends on one account, Talha must be able to sign out/remove that account from Hermes and sign in a new account (same device-code flow). Exact Hermes auth commands to be confirmed on the machine and documented here + NEXT-STEPS.txt on server.
- Confirmed on machine: `hermes auth list openai-codex`, `hermes auth status openai-codex`, `hermes auth remove openai-codex <index|label|id>`, `hermes auth logout openai-codex`, new sign-in `hermes auth add openai-codex --type oauth --no-browser` + https://auth.openai.com/codex/device. Also in server ~/NEXT-STEPS.txt.

## 2026-12-22 afternoon — Hermes live
- AWS verification approved (Project Access Restored email 15:19 PKT). EC2 c7i-flex.large Ubuntu 24.04 Sydney launched, running, 3/3 checks, $100 credits / 183 days at launch. No Paid upgrade.
- Hermes Agent v1.0.8 installed + version-verified.
- Fallback chain configured (structure, no keys): Groq llama-3.3-70b-versatile → Gemini gemini-3.8-flash → OpenRouter inclusionai/ring-2.6-1t:free → Z.AI glm-5. Keys pending (Talha enters himself in ~/.hermes/.env).
- ChatGPT Plus connected via device-code OAuth (workspace device-code permission enabled by Talha as admin), primary openai-codex / gpt-6-sol, test prompt replied OK.
- Account switching confirmed/documented. Documentation prepared in this folder; upload to AroTech + seekhlo2021 GitHub separately AFTER project completion (Talha order), to show a senior.

## 2026-12-22 evening — fallback keys installed
- All four keys installed in ~/.hermes/.env (chmod 600), direct provider API checks 200 for Groq/Gemini/OpenRouter/Z.AI. Accounts: Gemini existing arotechie, OpenRouter NEW free arotechie, Z.AI NEW free arotechie, Groq existing seekhlo2021. Keep note "AWS" updated at Talha's instruction.
- Caveat: Hermes-level tiny chat tests via fallback providers timed out (60-90s) — provider auth proven, Hermes fallback chat path not yet proven; investigate timeout/model choice next.
- 2026-12-22 evening: workspace ChatGPT limit reached; switched Hermes primary to Talha's Personal ChatGPT account (device-code enabled in personal Security Settings), verified logged in, primary openai-codex/gpt-6-sol, test replied OK, fallback chain intact.
- Fallback isolated tests 2026-12-22 evening: original models mostly dead/unavailable (Groq model 404 + free TPM 8000 too small for Hermes overhead → Groq removed from chain; Gemini 3.8 slow; OpenRouter ring model unavailable free; Z.AI glm-5 no balance). Fixed chain verified isolated: Gemini gemini-3.5-flash-lite OK 4s → OpenRouter nvidia/nemotron-3.5-lightning:free OK 4s → Z.AI glm-4.5-flash OK 42s. Primary personal ChatGPT restored, test OK 5s.
