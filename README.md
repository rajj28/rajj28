<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/receipts-compact-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/receipts-compact-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/receipts-dark.svg">
  <img src="assets/receipts-light.svg" width="100%" alt="Terminal. whoami: Ruturaj Sonkamble, AI engineer, Pune. I build agents that act on real systems, then measure if they got it right. tail receipts.log: argus, 0 LLM calls over 10 runs and 5 of 5 hidden bugs caught; racelab, 0 of 50 bad commits versus 45 to 48 of 50 for blind retry; verdict, judge-bias correction raised rank agreement from tau 0.669 to 0.877; anomaly, 38 times faster than real time on a 6 GB laptop GPU.">
</picture>

At **Concentrix** I built the retrieval, tool calling and order API integration for a voice agent that handles **500–2,000 live customer calls a day**, and cut its backend response time from **500 ms to 100 ms**.

**Twice a winner at IIT Bombay:** 1st of 200+ teams in NPCI's DigiPay Pro (Techfest 2024), and the Eureka AWS Hackathon (E-Summit 2025).

### Watch them work

<table>
<tr>
<td width="50%" valign="top"><a href="https://youtu.be/q6cub8XBAmU"><img src="assets/cover-argus-video.png" width="100%" alt="Argus: 5 of 5 planted bugs caught, 0 false alarms. Play the demo."></a><br><sub><a href="https://github.com/rajj28/argus">Code</a> · <a href="https://rajj28.github.io/argus-live/">Recorded evidence</a></sub></td>
<td width="50%" valign="top"><a href="https://youtu.be/EuBbR1fjryw"><img src="assets/cover-verdict-video.png" width="100%" alt="VERDICT: rank agreement rose from tau 0.669 to 0.877. Play the demo."></a><br><sub><a href="https://github.com/rajj28/verdict">Code</a> · <a href="https://verdict-vercel-eight.vercel.app">Live preview</a></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://youtu.be/J3jybSyzpRE"><img src="assets/cover-continuity-video.png" width="100%" alt="Continuity: 87 release checks across 5 markets. Play the demo."></a><br><sub><a href="https://github.com/rajj28/continuity">Code</a></sub></td>
<td width="50%" valign="top"><a href="https://youtu.be/gXOd0potqp4"><img src="assets/cover-untangle-video.png" width="100%" alt="Untangle: $28,100 of invoices settled by moving $2,200 in a sandbox demo. Play the demo."></a><br><sub><a href="https://github.com/rajj28/untangle">Code</a></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://youtu.be/ShTWKqChFVQ"><img src="assets/cover-xp-video.png" width="100%" alt="xp: agent flag reads took half the time over MCP. Play the demo."></a><br><sub><a href="https://github.com/rajj28/xp">Code</a> · <a href="https://rajj28.github.io/xp/">Results</a></sub></td>
<td width="50%" valign="top"><a href="https://youtu.be/l9waQI26_Lg"><img src="assets/cover-rayba-video.png" width="100%" alt="RAYBA Business Suite: 50 stores, one engineer, 467 automated tests. Play the demo."></a><br><sub>Client work, private code</sub></td>
</tr>
</table>

### More builds

<table>
<tr>
<td width="50%" valign="top"><a href="https://rajj28.github.io/racelab/"><img src="assets/cover-racelab.png" width="100%" alt="RaceLab: 0 of 50 bad commits against 45 to 48 of 50 for blind retry."></a><br><sub><a href="https://github.com/rajj28/racelab">Code</a> · <a href="https://rajj28.github.io/racelab/">Live demo</a></sub></td>
<td width="50%" valign="top"><a href="https://github.com/rajj28/cardboard-nle"><img src="assets/cover-cardboard-nle.png" width="100%" alt="Cardboard NLE: 0 wrong out of 12,522 frames checked."></a><br><sub><a href="https://github.com/rajj28/cardboard-nle">Code</a></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/rajj28/bolna-collections-agent"><img src="assets/cover-bolna-collections-agent.png" width="100%" alt="Hinglish collections voice agent with a 22-case red-team suite."></a><br><sub><a href="https://github.com/rajj28/bolna-collections-agent">Code</a></sub></td>
<td width="50%" valign="top"><a href="https://github.com/rajj28/gpu-fleet-operator"><img src="assets/cover-gpu-fleet-operator.png" width="100%" alt="GPU fleet operator: 56 tests that need no cluster."></a><br><sub><a href="https://github.com/rajj28/gpu-fleet-operator">Code</a></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://gigspaid.com"><img src="assets/cover-gigspaid.png" width="100%" alt="GigsPaid: paid gigs where the first claim wins, 318 tests."></a><br><sub><a href="https://github.com/rajj28/gigspaid">Code</a> · <a href="https://gigspaid.com">Live site</a></sub></td>
<td width="50%" valign="top"><a href="https://github.com/rajj28/creviio"><img src="assets/cover-creviio.png" width="100%" alt="Creviio: brand deals for creators, 400+ users."></a><br><sub><a href="https://github.com/rajj28/creviio">Code</a></sub></td>
</tr>
</table>

### How I build

- **Measure, then claim.** My open-source numbers come from runs you can repeat, like [Argus's recorded results](https://github.com/rajj28/argus/tree/main/site_data).
- **Keep the failures in the write-up.** [RaceLab](https://github.com/rajj28/racelab/blob/main/docs/METHODOLOGY.md) lists the predictions it falsified, and the [anomaly detector](https://github.com/rajj28/ahc-hackathon#what-didnt-work-and-was-not-shipped) documents the model I didn't ship.
- **Agents read the verdict; they don't write it.** In [Continuity](https://github.com/rajj28/continuity), agents reach Grafana through a write-disabled MCP server.

### Merged upstream

[Eclipse Theia](https://github.com/eclipse-theia/theia/pulls?q=is%3Apr+author%3Arajj28+is%3Amerged) · [fontTools](https://github.com/fonttools/fonttools/pulls?q=is%3Apr+author%3Arajj28+is%3Amerged) · [e2e](https://github.com/e2e-inc/e2e/pulls?q=is%3Apr+author%3Arajj28+is%3Amerged) · [Eclipse Thing-Web](https://github.com/eclipse-thingweb/domus-tdd-api/pull/27) · [rust-ffmpeg-sys](https://github.com/zmwangx/rust-ffmpeg-sys/pull/121)

### Stack

**Agents and voice:** LangGraph, MCP, Pinecone, Qdrant, OpenEvals, ElevenLabs, Whisper, Bolna<br>
**Backend:** Python, TypeScript, Go, FastAPI, Django, Hono, PostgreSQL, Redis, Kafka, Temporal<br>
**Frontend and infra:** React, Next.js, Playwright, Docker, Kubernetes, AWS, GCP, Cloudflare Workers

**Writing:** [Teaching AI to read financial tables: fine-tuning LayoutLMv3](https://medium.com/@ruturajsonkamble29/teaching-ai-to-read-financial-tables-fine-tuning-layoutlmv3-on-10-k-filings-and-invoices-dcb0c93c448d)

[ruturaj.is-a.dev](https://ruturaj.is-a.dev) · [LinkedIn](https://www.linkedin.com/in/ruturaj29) · [YouTube](https://www.youtube.com/@RuturajSonkamble) · [ruturajsonkamble29@gmail.com](mailto:ruturajsonkamble29@gmail.com)
