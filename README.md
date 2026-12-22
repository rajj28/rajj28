I'm Ruturaj, an AI engineer in Pune. I build agents that act on real systems, then measure if they got it right.

At **Concentrix** I built the retrieval, tool calling and order API integration for a voice agent that handles **500–2,000 live customer calls a day**, and cut its backend response time from **500 ms to 100 ms**.

**Twice a winner at IIT Bombay:** 1st of 200+ teams in NPCI's DigiPay Pro (Techfest 2024), and the Eureka AWS Hackathon (E-Summit 2025).

### Things I've built

<table>
<tr>
<td width="50%" valign="top"><a href="https://youtu.be/q6cub8XBAmU"><img src="assets/argus.jpg" width="100%" alt="Argus checking a drone cockpit against the simulator"></a><br><b>Argus</b>: tests a live drone cockpit and caught 5 of 5 planted bugs with no false alarms.<br><sub><a href="https://youtu.be/q6cub8XBAmU">Video</a> · <a href="https://github.com/rajj28/argus">Code</a> · <a href="https://rajj28.github.io/argus-live/">Recorded runs</a></sub></td>
<td width="50%" valign="top"><a href="https://youtu.be/l9waQI26_Lg"><img src="assets/rayba.jpg" width="100%" alt="RAYBA Business Suite sign-in screen"></a><br><b>RAYBA</b>: billing, stock and factory system for 50 stores. I am the only engineer.<br><sub><a href="https://youtu.be/l9waQI26_Lg">Video</a> · client work, private code</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://gigspaid.com"><img src="assets/gigspaid.jpg" width="100%" alt="GigsPaid home page"></a><br><b>GigsPaid</b>: paid tech gigs where the first claim wins.<br><sub><a href="https://gigspaid.com">Live site</a> · <a href="https://github.com/rajj28/gigspaid">Code</a></sub></td>
<td width="50%" valign="top"><a href="https://github.com/rajj28/creviio"><img src="assets/creviio.jpg" width="100%" alt="Creviio dashboard"></a><br><b>Creviio</b>: brand deals, inbox and invoices for creators. 400+ users.<br><sub><a href="https://github.com/rajj28/creviio">Code</a></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://youtu.be/EuBbR1fjryw"><img src="assets/verdict.jpg" width="100%" alt="VERDICT home page"></a><br><b>VERDICT</b>: hackathon judging that corrects for harsh and lenient judges.<br><sub><a href="https://youtu.be/EuBbR1fjryw">Video</a> · <a href="https://verdict-vercel-eight.vercel.app">Live preview</a> · <a href="https://github.com/rajj28/verdict">Code</a></sub></td>
<td width="50%" valign="top"><a href="https://youtu.be/gXOd0potqp4"><img src="assets/untangle.jpg" width="100%" alt="Untangle home page"></a><br><b>Untangle</b>: finds loops of unpaid invoices and cancels them. Sandbox demo: $28,100 settled by moving $2,200.<br><sub><a href="https://youtu.be/gXOd0potqp4">Video</a> · <a href="https://github.com/rajj28/untangle">Code</a></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://rajj28.github.io/racelab/"><img src="assets/racelab.jpg" width="100%" alt="RaceLab demo page"></a><br><b>RaceLab</b>: what agents do when the data changes mid-decision. 0 of 50 bad commits, against 45 to 48 for blind retry.<br><sub><a href="https://rajj28.github.io/racelab/">Live demo</a> · <a href="https://github.com/rajj28/racelab">Code</a></sub></td>
<td width="50%" valign="top"><a href="https://youtu.be/J3jybSyzpRE"><img src="assets/continuity.jpg" width="100%" alt="Continuity release control room"></a><br><b>Continuity</b>: 87 release checks for a film across 5 markets.<br><sub><a href="https://youtu.be/J3jybSyzpRE">Video</a> · <a href="https://github.com/rajj28/continuity">Code</a></sub></td>
</tr>
</table>

**No screen to show, but worth reading**

- [Hinglish collections voice agent](https://github.com/rajj28/bolna-collections-agent): call flow, tools and a red-team suite, with the cases I ran marked.
- [GPU fleet operator](https://github.com/rajj28/gpu-fleet-operator): Go control plane for GPU hosts, with 56 tests that need no cluster.
- [xp](https://github.com/rajj28/xp): run any shell command as an A/B experiment. [Video](https://youtu.be/ShTWKqChFVQ) · [Results](https://rajj28.github.io/xp/)
- [Cardboard NLE](https://github.com/rajj28/cardboard-nle): browser video editor, 0 wrong out of 12,522 frames checked.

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
