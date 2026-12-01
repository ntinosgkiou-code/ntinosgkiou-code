### Konstantinos

Athens. I build backend systems around LLMs: booking and back-office software, agents that call real tools, and the
controls around them. Most of my time goes into the part after the demo: what an agent is allowed to do, what gets
recorded, and how someone else can check it.

**Stack:** Python (Flask, FastAPI, asyncio), SQLite, Stripe, Twilio, Vapi, the Anthropic API, Merkle logs and
Ed25519, Docker, GitHub Actions.

---

**[Ran-Tevu](https://github.com/ntinosgkiou-code/ran-tevu)** &nbsp;`Flask` `SQLite` `Stripe` `Vapi`<br>
Booking and back-office platform for small clinics in Greece. LLM chat booking against real availability, invoicing
with Greek VAT rules, encrypted clinical notes, Stripe billing, a voice receptionist, FHIR R4 export. It ran on
Railway until October 2026 and did not reach paying customers; the README says what I would build differently.

**[agentdryrun](https://github.com/ntinosgkiou-code/agentdryrun)** &nbsp;`Python` `zero dependencies`<br>
Replays a coding agent's tool calls from Claude Code history against a rules file and reports what would have
needed approval or been refused. I ran the rules over 2,000 public agent runs; 14 of the first 49 flags were false
alarms in my own matcher, now fixed with regression tests.

**[OmniOS](https://github.com/ntinosgkiou-code/omnios)** &nbsp;`FastAPI` `RFC 9162` `Ed25519`<br>
Approval gateway for AI agents: per-tenant rules, N distinct approvers, an append-only Merkle log with signed
checkpoints, witnesses that refuse a rewritten history, and evidence bundles verified offline. 175 tests. Paused.

**[Base-QuantLab](https://github.com/ntinosgkiou-code/base-quantlab)** &nbsp;`asyncio` `web3` `backtesting`<br>
Replays real Base L2 logs with fees, gas and block delay. I wrote the pass/fail gates before running 14 strategy
configurations; none passed, and the write-up explains why, including eight bugs the harness caught in my own code.

**[CRA Desk](https://github.com/ntinosgkiou-code/cra-desk)** &nbsp;`Python` `SBOM` `EU CRA`<br>
Self-hosted desk for EU Cyber Resilience Act Article 14: watches SBOMs against CISA KEV and ENISA EUVD, keeps signed
decision records, runs the 24 h / 72 h / 14 day reporting clocks.

**[voiceover-sync-skill](https://github.com/ntinosgkiou-code/voiceover-sync-skill)** &nbsp;`ffmpeg` `faster-whisper`<br>
Retimes a screen recording to a voiceover so every click lands on its spoken word, with captions and a QA report.

---

Open to AI engineering and forward-deployed roles, and to fixed-scope automation work.
ntinosgkiou@gmail.com
