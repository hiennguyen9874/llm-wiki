# Knowledge Base Scope

Instance configuration under the base contract [`AGENTS.md`](AGENTS.md). Initialize or re-scope it with the `wiki-init` skill.

## Identity

- **Name:** Pi Roam knowledge base
- **Purpose:** Understand, evaluate, run, and extend Pi Roam, Earendil's self-hosted, multiplayer agent platform.
- **Inclusion test:** a source or question is in scope when it yields durable knowledge about Pi Roam: its architecture, plugins and widgets, deployment, access control and security, Pi Radius, usage workflows, or comparisons with alternatives. Pi, Pi Durable, and Chord qualify only as far as they explain Pi Roam.
- **Exclusions:** standalone Pi Durable internals (kept in the `kbs/pi-durable` branch); general LLM, RAG, or agent material with no Pi Roam connection; material the human marks as off-limits.

## Domains

Domains emerge from ingested knowledge. Register a domain when it recurs across several concepts, needs its own rules, or selects domain tooling.

| Domain | Focus | Course profile | Rules |
| --- | --- | --- | --- |
| `pi-roam` | Pi Roam platform, plugins and widgets, deployment, security, Pi Radius, and comparisons | `general` | Use `stale_after` for features, APIs, pricing, and compatibility. Label vendor and social-post claims as Reported unless checked against code or docs. |

- Name domains as the human does; they may be broad (`health`) or narrow (`home-network`).
- A concept belongs to its primary domain through tags and, once groups exist, its group path.
- Domain rules cover things like citation style, verification expectations, or staleness windows.
- An unregistered domain uses the defaults below.

## Conventions

| Setting | Value |
| --- | --- |
| Default interaction mode | `autonomous` |
| Concept prose language | Match the human's request; keep technical terms in their original language. |
| Course prose language | Vietnamese, with technical keywords in English and an English gloss on first use. |
| Default course profile | `general` |

Course profiles live in `.pi/skills/wiki-learn/references/profiles/`. A domain without a matching profile uses `general`.

## Governance

- Registering a new domain or course-profile mapping needs no approval; record it here in the same change as the first affected concept.
- Narrowing scope, adding exclusions, or adding domain rules that change meaning, governance, or human control requires human approval, as defined in the base contract's contract evolution section.
