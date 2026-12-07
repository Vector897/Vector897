### Vector897 — AI agent systems engineer

I build AI agent systems that have to keep working outside a demo: several agents sharing one task, agents that remember across sessions, and agents that run for days under a budget and recover when something fails.

> 🏆 **Gemini 3 Hackathon — Grand Prize.** Globot ranked **#1 of 4,499 projects** built by **35,508 participants** worldwide.

**Research interest:** deadlock detection and recovery in multi-agent systems. When agents wait on each other in a cycle, which ones must give way? This is the minimum feedback vertex set of the wait-for graph. I study it with autonomous vehicles at intersections.

#### What I work on

- **Multi-agent coordination**: task division, human approval gates, deadlock recovery
- **Agent memory**: long-term memory, consolidation, conflict handling, crash-safe checkpoints
- **Agent reliability**: cost limits, model routing, audit trails, root-cause analysis
- **Agents in the physical world**: robots, drones, edge-device inference

#### Selected projects

| Project | What it does | What you can check |
| --- | --- | --- |
| [Globot](https://github.com/Vector897/Globot) | Multi-agent decision support for supply-chain disruptions. A human approves every recommendation before it is acted on. | Grand Prize, Gemini 3 Hackathon (#1 of 4,499 projects, 35,508 participants) · CI on every PR · MIT |
| [Palimpsest](https://github.com/Vector897/Palimpsest) | Memory layer for agents on CockroachDB: turns raw events into long-term facts, keeps the history of changed facts, survives crashes. Any agent connects over MCP. | [Live demo](https://palimpsest-swart.vercel.app) · end-to-end tests |
| [JarvisQwen](https://github.com/Vector897/JarvisQwen) | Long-running agent for knowledge work: routes each task to a cheap or strong model, stops at a budget cap, resumes from checkpoints, logs every action. | Tests for routing, redaction, circuit breaker, checkpoint and budget · [demo GIF](https://github.com/Vector897/JarvisQwen/blob/main/JQ.gif) |
| [AgentsMeristem](https://github.com/Vector897/AgentsMeristem) | When data breaks, an agent follows the DataHub lineage graph upstream to the real cause, checks the data and files an incident back in DataHub. | Runnable freshness and data-quality examples · MCP client example |
| [A2R-PaymentPolicy](https://github.com/Vector897/A2R-PaymentPolicy) | Payment protocol for agents that hire robots: credits are held in escrow and paid only after a camera check confirms the job was done. | Tests · prompt-injection defences · runs on real robot-arm hardware |
| [ARC_2026](https://github.com/Vector897/ARC_2026) | Coordinates drones, ground robots and an aerostat after a disaster, with Gemma 4 reasoning on edge devices. | Tests · runs the model locally with LiteRT |

Also built: [Fettle](https://github.com/Vector897/Fettle) (overnight health checks and repairs for agents), [whetstone](https://github.com/Vector897/whetstone) (multi-agent legal training), [boya](https://github.com/Vector897/boya) (personal knowledge archive from Zhihu).

#### Open-source contributions

- [cockroachlabs/cockroachdb-skills#17](https://github.com/cockroachlabs/cockroachdb-skills/pull/17): skill for designing agent-memory schemas (open)
- [datahub-project/datahub-skills#32](https://github.com/datahub-project/datahub-skills/pull/32): incident triage skill (open)

#### Tools

Python · TypeScript · FastAPI · React / Next.js · MCP · PostgreSQL / CockroachDB · PyTorch · Docker

#### Contact

Open to research collaborations and engineering discussions. Reach me through GitHub issues or discussions on any of the repositories above.
