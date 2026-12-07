# Titan — 1st Place, Photon Sponsor Track, HackUTD 2026

**Your protections know it's you. Titan asks whether you're being coached.**

Titan is a scam-intervention prototype built at HackUTD 2026 (Nov 7–8, 2026, UT Dallas). It watches for scammer-coached account changes on a simulated carrier account — the moment a customer is talked through turning off Port Out Protection or requesting a transfer PIN — pauses the risky action, investigates, and reaches the customer through iMessage and voice to guide recovery.

- 🏆 **1st Place, Photon Sponsor Track — HackUTD 2026** 
- [Devpost](https://devpost.com/software/titan-vx59lz) 
- **[Live demo](https://titan-guard.vercel.app)** — open [`/console`](https://titan-guard.vercel.app/console), play a scenario, then watch [`/guardian`](https://titan-guard.vercel.app/guardian). It replays recorded stories (no real texts or calls), and the first click can take up to a minute while the server wakes.

## How it works

1. **Pause the risky action.** A deterministic gate can hold a transfer PIN request or pause a protection change before waiting for an LLM.
2. **Investigate the context.** Context, Risk, Verifier, and Response agents gather evidence, score the sequence, check claims against tool results, and coordinate the response.
3. **Reach the customer.** Photon delivers plain-language iMessages; the voice integration connects a Photon line through LiveKit SIP to a Pipecat conversation.
4. **Recover one step at a time.** Each approval applies to one pending protective recovery action. Voice approvals require the current question to finish playing; transcripts are audit records, not approvals.
5. **Explain what happened.** The Guardian dashboard streams agent steps, evidence, messages, and recovery status (Server-Sent Events). The customer incident page explains actions and next steps.

Customers can also text STATUS, LOCK, or HELP. Text commands can strengthen protection; they cannot disable it or generate a transfer PIN.

## The ML component

- **XGBoost fraud-risk classifier** with isotonic calibration and feature explanations, plus exported pure-Python inference and a rules fallback.
- The classifier's probabilities matched on **121/121 evaluation cases** within numerical tolerance.
- Frozen evaluation on **138 synthetic cases**: the hybrid (ML + rules) caught **30/30 coached cases** (rules: 21/30) and **12/12 bots** (rules: 0/12). Rules caught **28/30 scam texts** (hybrid: 6/30). Overall exact-class accuracy was 76.1% hybrid vs 83.3% rules, with 9/33 false alerts on legitimate hard negatives — which is why the final routing was selected after these results, not before.
- **NVIDIA Nemotron** models support context gathering, risk reasoning, verification, customer responses, and speech interpretation.

Reproducible results and provenance are in `evals/`.

## Repo layout

- `web/` — Next.js / React / TypeScript customer portal, Guardian dashboard, and incident pages.
- `watcher/` — Python service supporting the repeat-call workflow.
- `voice/` — LiveKit voice-call lane (Photon line → Pipecat conversation, Nemotron ASR, ElevenLabs TTS).
- `evals/` — frozen evaluation results and provenance.

## Run the portal

```bash
cd web
npm install
npm run dev
```

## Deploy (public demo)

The hosted demo is two pieces: the web app on Vercel and the brain on Render, running in MOCK mode (it replays the recorded demo stories; no API keys, no real texts or calls).

1. **Push first.** Both hosts build from GitHub, so `render.yaml`, `agent/Dockerfile` and `.dockerignore` must be on the branch they deploy.
2. **Brain on Render.** New > Blueprint > pick this repo. `render.yaml` builds `agent/Dockerfile` from the repo root and sets `MOCK=1`. When it is live, open `https://<your-brain>.onrender.com/health` and check it returns `"ok": true`.
3. **Web on Vercel.** New Project > import this repo > set **Root Directory** to `web`. Add the environment variable `NEXT_PUBLIC_BRAIN_URL=https://<your-brain>.onrender.com` (https, no trailing slash) and deploy. The value is baked in at build time, so redeploy after changing it.
4. **Try it.** Open `/console` on the Vercel URL, play a scenario, then watch `/guardian`.

Limits to know about:

- Keep `MOCK=1` on any public URL. The brain's API has no login, so `MOCK=0` would let anyone spend the NVIDIA key and trigger outbound messages.
- All visitors share one in-memory demo state, and anyone can reset it. It also clears when the brain restarts.
- Render's free plan sleeps after about 15 minutes idle; the first request after that takes up to a minute.
- Voice, messaging and the watcher are not part of the hosted demo.

## Team

- Ishan Sowgathali ([Ish0212](https://github.com/Ish0212))
- Sai Karthik Battula ([saikarthikbattula](https://github.com/saikarthikbattula))
- Yuvan Muruganandham ([yuvanmuru-dev](https://github.com/yuvanmuru-dev))
- Krishang Reddy Mandala ([rigshank](https://github.com/rigshank))

## Links

- Live demo: https://titan-guard.vercel.app
- Devpost: https://devpost.com/software/titan-vx59lz
- HackUTD 2026 (ZeroDay): Nov 7–8, 2026, UT Dallas
