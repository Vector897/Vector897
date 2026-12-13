### Vector897 — AI agent systems engineer

I build AI agent systems that have to keep working outside a demo: several agents sharing one task, agents that remember across sessions, and agents that run for days under a budget and recover when something fails.

> 🏆 **Gemini 3 Hackathon — Grand Prize.** Globot ranked **#1 of 4,499 projects** built by **35,508 participants** worldwide.

**Research interest:** deadlock detection and recovery in multi-agent systems. When agents wait on each other in a cycle, which ones must give way? This is the minimum feedback vertex set of the wait-for graph. I study it with autonomous vehicles at intersections.

#### What I work on

- **Multi-agent coordination**: task division, human approval gates, deadlock recovery
- **Agent memory**: long-term memory, consolidation, conflict handling, crash-safe checkpoints
- **Agent reliability**: cost limits, model routing, audit trails, root-cause analysis
- **Agents in the physical world**: robots, drones, AR glasses, camera boards, edge-device inference

#### Selected projects

<table>
<tr>
<td width="200"><a href="https://github.com/Vector897/Globot"><img src="https://raw.githubusercontent.com/Vector897/Globot/main/docs/assets/demo.gif" width="200" alt="Globot"></a></td>
<td><b><a href="https://github.com/Vector897/Globot">Globot</a></b><br>Multi-agent decision support for supply-chain disruptions. A human approves every recommendation before it is acted on.<br><sub>Grand Prize, Gemini 3 Hackathon (#1 of 4,499 projects, 35,508 participants) · CI on every PR · MIT</sub></td>
</tr>
<tr>
<td width="200"><a href="https://github.com/Vector897/Palimpsest"><img src="https://raw.githubusercontent.com/Vector897/Palimpsest/main/architecture.png" width="200" alt="Palimpsest"></a></td>
<td><b><a href="https://github.com/Vector897/Palimpsest">Palimpsest</a></b><br>Memory layer for agents on CockroachDB: turns raw events into long-term facts, keeps the history of changed facts, survives crashes. Any agent connects over MCP.<br><sub><a href="https://palimpsest-swart.vercel.app">Live demo</a> · end-to-end tests</sub></td>
</tr>
<tr>
<td width="200"><a href="https://github.com/Vector897/JarvisQwen"><img src="https://raw.githubusercontent.com/Vector897/JarvisQwen/main/JQ.gif" width="200" alt="JarvisQwen"></a></td>
<td><b><a href="https://github.com/Vector897/JarvisQwen">JarvisQwen</a></b><br>Long-running agent for knowledge work: routes each task to a cheap or strong model, stops at a budget cap, resumes from checkpoints, logs every action.<br><sub>Unit tests for routing, redaction, circuit breaker, checkpoint and budget</sub></td>
</tr>
<tr>
<td width="200" align="center"><a href="https://github.com/Vector897/AgentsMeristem"><img src="https://raw.githubusercontent.com/Vector897/AgentsMeristem/main/Logo.png" width="110" alt="AgentsMeristem"></a></td>
<td><b><a href="https://github.com/Vector897/AgentsMeristem">AgentsMeristem</a></b><br>When data breaks, an agent follows the DataHub lineage graph upstream to the real cause, checks the data and files an incident back in DataHub.<br><sub>Runnable freshness and data-quality examples · MCP client example · benchmark</sub></td>
</tr>
<tr>
<td width="200"><a href="https://github.com/Vector897/ARC_2026"><img src="https://raw.githubusercontent.com/Vector897/ARC_2026/main/Website_Page.png" width="200" alt="ARC_2026"></a></td>
<td><b><a href="https://github.com/Vector897/ARC_2026">ARC_2026</a></b><br>Coordinates drones, ground robots and an aerostat after a disaster, with Gemma 4 reasoning on edge devices.<br><sub>Tests · runs the model locally with LiteRT</sub></td>
</tr>
</table>

#### Hardware AI projects

<table>
<tr>
<td width="200"><a href="https://github.com/Vector897/A2R-PaymentPolicy"><img src="https://raw.githubusercontent.com/Vector897/A2R-PaymentPolicy/main/docs/demo.gif" width="200" alt="A2R-PaymentPolicy"></a></td>
<td><b><a href="https://github.com/Vector897/A2R-PaymentPolicy">A2R-PaymentPolicy</a></b> · <i>PineaCAM camera board (OpenBMB) + robot arm</i><br>Payment protocol for agents that hire robots: credits are held in escrow and paid only after the camera, running MiniCPM-V, confirms the job was done.<br><sub>Tests in CI · prompt-injection defences · camera verification tested on real photos</sub></td>
</tr>
<tr>
<td width="200"><a href="https://github.com/Vector897/Rokid"><img src="https://raw.githubusercontent.com/Vector897/Rokid/main/docs/demo.gif" width="200" alt="Rokid first-aid assistant"></a></td>
<td><b><a href="https://github.com/Vector897/Rokid">Rokid first-aid assistant</a></b> · <i>Rokid AR glasses</i><br>Hands-free first-aid guide: answer by nodding or shaking your head, follow CPR with an on-screen metronome, get AED steps, and ask a voice assistant (Agora conversational AI) about anything the 14 scripted procedures do not cover.<br><sub>Demo recording · procedures taken from public first-aid guidelines, not yet reviewed by medical professionals</sub></td>
</tr>
</table>

#### Also built

<table>
<tr>
<td width="200" align="center"><a href="https://github.com/Vector897/Fettle"><img src="https://raw.githubusercontent.com/Vector897/Fettle/main/web/public/brand/fettle-wordmark-light.png" width="160" alt="Fettle"></a></td>
<td><b><a href="https://github.com/Vector897/Fettle">Fettle</a></b><br>Overnight health checks and repairs for AI agents, with a benchmark gate before any fix is kept.</td>
</tr>
<tr>
<td width="200" align="center">⚖️</td>
<td><b><a href="https://github.com/Vector897/whetstone">whetstone</a></b><br>Multi-agent training tool for junior lawyers, built in collaboration with King's College, Cambridge.</td>
</tr>
<tr>
<td width="200" align="center"><a href="https://github.com/Vector897/boya"><img src="https://raw.githubusercontent.com/Vector897/boya/main/icon.png" width="64" alt="boya"></a></td>
<td><b><a href="https://github.com/Vector897/boya">boya</a></b><br>Turns what you saved and wrote on Zhihu into a searchable personal knowledge archive.</td>
</tr>
</table>

#### Open-source contributions

- [cockroachlabs/cockroachdb-skills#17](https://github.com/cockroachlabs/cockroachdb-skills/pull/17): skill for designing agent-memory schemas (open)
- [datahub-project/datahub-skills#32](https://github.com/datahub-project/datahub-skills/pull/32): incident triage skill (open)

#### Tools

Python · TypeScript · FastAPI · React / Next.js · MCP · PostgreSQL / CockroachDB · PyTorch · Docker

#### Contact

Open to research collaborations and engineering discussions. Reach me through GitHub issues or discussions on any of the repositories above.
