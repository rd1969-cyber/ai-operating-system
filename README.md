# AI Operating System (AIOS)

Master copy of the AIOS governance, registries and capabilities. Platform-neutral: Claude, Copilot, HubSpot, GitHub, custom apps and future platforms.

Layers: Governance -> Capabilities -> Applications -> Operations.

| Folder | Holds |
|---|---|
| 00-governance | Standards GOV-001 to GOV-010 and the Governance Pack |
| 10-registry | Asset, skill, workflow, agent and application registers |
| 20-capabilities | Skills, workflows, agents (neutral), with `impl/<platform>` per capability |
| 30-applications | User interfaces that expose capabilities |
| 40-knowledge | Templates, playbooks, training, decks |
| 50-domains | Domain profiles (InXpress is the first): brand, carriers, systems, rule packs |
| 60-operations | Domain schedules and run config. Run logs live in storage, not here |
| 70-projects | Time-boxed change work |
| 90-archive | Retired assets, kept by original ID |

Rules: no passwords, tokens or keys in this repo (GOV-004). Change the master here, bump the version, add a dated note (GOV-009). Synced copy on the PC: `OneDrive\InXpress\Claude Collab\00 System\Governance\`.
