# Claude for AI Governance and Privacy Legal

Reference agents, skills, and data connectors for in-house privacy and AI governance legal workflows, plus a trust-gated hub for finding and installing community legal skills.

> **New here?** Start with [QUICKSTART.md](QUICKSTART.md) — install in 60 seconds. This README is the full reference.

Everything here installs as a [Claude Cowork](https://claude.com/product/cowork) or [Claude Code](https://claude.com/product/claude-code) plugin.

## Getting started in Cowork

- [Install Claude Desktop](https://claude.com/download)
- Get access to Claude Cowork
- Follow the instructions in the video below:

<https://github.com/user-attachments/assets/51394f0a-5277-4fe2-b81c-5c5e9ac876b5>

> [!IMPORTANT]
> **Every output from these plugins is a draft for attorney review — not legal advice, not a legal conclusion, not a substitute for a lawyer.** They are built with guardrails that reflect that: source attribution on every citation, conservative defaults on privilege and subjective legal calls, jurisdiction assumptions surfaced, and explicit gates before anything is filed, sent, or relied on. A lawyer reviews, verifies, and takes professional responsibility for anything that leaves the building. These plugins make that review faster; they do not replace it.
>
> **These plugins do not represent Anthropic's legal positions.** They are tools that help lawyers analyze issues. Where a skill includes a checklist item, a suggested framework, a risk flag, or a characterization of case law or regulatory guidance, that is an aid to the reviewing attorney's own analysis, not a statement of Anthropic's view of the law. The law in many of these areas is unsettled and evolving. The attorney using the plugin — not the plugin, and not Anthropic — is responsible for the legal positions taken in their work product.

What's in the repo:

- **Two practice-area plugins**, `privacy-legal` and `ai-governance-legal`. Each is built around a cold-start interview that learns your playbook and a `CLAUDE.md` practice profile that every skill reads from.
- **`legal-builder-hub`**, for finding, vetting, and installing community legal skills behind a security review gate.
- **MCP connectors** for Slack, Google Drive, and Lawve AI.
- **[Named agents](#agents)**: end-to-end workflow agents (DSAR Responder, DPA Reviewer, AI Impact Assessor, …), each run with a single command.

## Agents

Each agent is named for the workflow it runs. Start with the ones that match your work, then tune the underlying skill, the practice profile, and the connectors to how your team does it.

| Agent | What it does | Plugin | Command |
| --- | --- | --- | --- |
| **DSAR Responder** | Drafts DSAR acknowledgments and substantive responses within statutory timelines | `privacy-legal` | `/privacy-legal:dsar-response` |
| **DPA Reviewer** | Reviews a DPA against your playbook as controller or processor | `privacy-legal` | `/privacy-legal:dpa-review` |
| **PIA Generator** | Generates a Privacy Impact Assessment in house format for a new feature or activity | `privacy-legal` | `/privacy-legal:pia-generation` |
| **Privacy Triager** | Decides whether a processing activity needs a PIA, a mandatory GDPR DPIA, or can proceed | `privacy-legal` | `/privacy-legal:use-case-triage` |
| **Privacy Reg Gap Checker** | Diffs a new or changed regulation against current privacy policy and practice | `privacy-legal` | `/privacy-legal:reg-gap-analysis` |
| **Privacy Policy Monitor** | Sweeps saved PIAs, DPA reviews, and triage results for policy drift | `privacy-legal` | `/privacy-legal:policy-monitor` |
| **AI Use Case Triager** | Classifies proposed AI use cases against your registry | `ai-governance-legal` | `/ai-governance-legal:use-case-triage` |
| **AI Impact Assessor** | Runs an AIA across the regimes in scope | `ai-governance-legal` | `/ai-governance-legal:aia-generation` |
| **Vendor AI Reviewer** | Reviews vendor AI terms for training-on-data, liability, model-change, and policy gaps | `ai-governance-legal` | `/ai-governance-legal:vendor-ai-review` |
| **AI Reg Gap Checker** | Diffs a new AI regulation against your current governance posture | `ai-governance-legal` | `/ai-governance-legal:reg-gap-analysis` |
| **AI Inventory Keeper** | EU AI Act per-system register of role and risk tier | `ai-governance-legal` | `/ai-governance-legal:ai-inventory` |
| **Skill Registry Browser** | Search watched registries for community legal skills | `legal-builder-hub` | `/legal-builder-hub:registry-browser` |
| **Skill Installer** | Install a community skill with trust checks and skills-QA | `legal-builder-hub` | `/legal-builder-hub:skill-installer` |
| **Skill QA** | Evaluate a skill against the Legal Skill Design Framework | `legal-builder-hub` | `/legal-builder-hub:skills-qa` |
| **Community Skill Recommender** | Suggest community skills based on recent activity in other plugins | `legal-builder-hub` | `/legal-builder-hub:related-skills-surfacer` |
| **Community Skill Updater** | Check for updates to installed community skills | `legal-builder-hub` | `/legal-builder-hub:auto-updater` |
| **Registry Sync** | Periodic check of watched registries for new and updated skills | `legal-builder-hub` | scheduled agent |
| **Lawve AI** | Contract review assist and clause libraries | `legal-builder-hub` | Customer subscription |
| **AI Policy Monitor** | Sweeps saved AIAs, triage results, and vendor reviews for AI-policy drift | `ai-governance-legal` | `/ai-governance-legal:policy-monitor` |

## Repository Layout

```text
ai-governance-legal/      # AI use-case triage, AIAs, vendor AI review, AI reg gap-check, AI inventory
privacy-legal/            # DPA, DSAR, PIA, privacy triage, policy monitor
legal-builder-hub/        # community skill discovery and install with a trust gate
references/               # shared templates (company profile, dashboard) used by both plugins
.claude-plugin/
  marketplace.json        # plugin registry
```

Each plugin directory has the same shape:

```text
<plugin>/
  .claude-plugin/plugin.json
  .mcp.json               # MCP connectors
  CLAUDE.md               # template practice profile — filled in by /<plugin>:cold-start-interview
  README.md
  skills/                 # skills — each is a /<plugin>:<skill> slash command
  references/             # plugin-specific reference material (e.g. currency-watch.md)
  agents/                 # scheduled agents (if any)
  hooks/                  # pre- and post-tool hooks (if any)
```

## Getting Started

### Claude Cowork

In Cowork:

1. Open the **Cowork** tab.
2. Click **Customize** in the left sidebar.
3. Click **Browse plugins** and install the ones you want, **or** upload a custom plugin file (any plugin directory zipped up).

After install, skills fire automatically when relevant, slash commands are available via `/`, and the scheduled agents run on the cadence set in their frontmatter.

### Claude Code

```bash
# Add the marketplace (use the absolute path to this repo or a GitHub URL)
/plugin marketplace add <path-to-this-repo>

# Install the plugins you need
/plugin install privacy-legal@claude-for-ai-governance-and-privacy-legal
/plugin install ai-governance-legal@claude-for-ai-governance-and-privacy-legal
/plugin install legal-builder-hub@claude-for-ai-governance-and-privacy-legal

# Restart Claude Code, then run setup for each plugin you installed.
# This writes your practice profile to ~/.claude/plugins/config/claude-for-legal/<plugin>/CLAUDE.md
/privacy-legal:cold-start-interview
/ai-governance-legal:cold-start-interview
```

**Run the cold-start interview first.** Every other skill in a plugin reads from the practice profile it writes. Skipping setup is the single most common reason a skill produces generic output. The interview takes 10–20 minutes per plugin and will ask you to point at seed documents (your privacy policy, a DPA template, a reference PIA, your AI policy, a reference impact assessment, key vendor AI agreements). More seed material is better; a **quick start** option is available if you want to be productive in 2 minutes and refine later.

Updates: `/plugin update`.

## How It Fits Together

| | What it is | Where it lives |
| --- | --- | --- |
| **Plugins** | Self-contained bundles: skills, agents, hooks, and a template practice profile. Install the ones you need. | `<plugin>/` |
| **Skills** | Domain expertise, conventions, and step-by-step methods Claude draws on automatically when relevant, plus slash actions you trigger explicitly: `/privacy-legal:dsar-response`, `/ai-governance-legal:aia-generation`. | `<plugin>/skills/<skill>/SKILL.md` |
| **Agents** | Scheduled workflows (e.g. the hub's registry sync). Run in the background. | `<plugin>/agents/` |
| **Practice profile** | Plain-English `CLAUDE.md` describing your playbook, escalation rules, and house style. Every skill reads from it. | `~/.claude/plugins/config/claude-for-legal/<plugin>/CLAUDE.md` |
| **Connectors** | [MCP servers](https://modelcontextprotocol.io/) that wire Claude to your data. | `.mcp.json` (per plugin) |

Everything is markdown and JSON. No build step.

## Plugins

Each plugin's cold-start interview is what tailors it to your team. Start there.

| Plugin | What it adds |
| --- | --- |
| **[privacy-legal](./privacy-legal)** | Privacy triage (PIA vs DPIA vs proceed), PIA generation, DPA review as controller or processor, DSAR response. Policy monitor watches drift between policy and practice. |
| **[ai-governance-legal](./ai-governance-legal)** | AI use-case triage against your registry. Impact assessments across regimes in scope. Vendor AI review. Reg-to-policy gap analysis. EU AI Act per-system inventory. AI usage policy starter. |
| **[legal-builder-hub](./legal-builder-hub)** | Community skill discovery and install with a real trust layer — watched registries, a QA framework (`/legal-builder-hub:skills-qa`), SHA-pinned updates, and a mandatory trust check before anything lands in your environment. |

## The trust layer for community legal skills

The community is building legal skills fast — registries like LegalOps Consulting's `lpm-skills` and Lawvable already list dozens. But nobody certifies community skills, and a lawyer installing a random skill from GitHub is installing code that runs with access to their matter files, their practice profile, and their research connectors.

`legal-builder-hub` gives the ecosystem the trust layer it's missing:

- **Security review** — hidden-content scan, injection detection, structural trust check on every install
- **Allowlist** — restrictive-by-default source gate (registries, publishers, connectors, licenses)
- **License gate** — deployment-context-aware license policy (personal / firm-internal / product-embedding)
- **Freshness gate** — tracks whether bundled reference content (regulations, statutes, procedures) has passed its verification window, and warns at invocation
- **Re-scan at update** — a skill that was clean at v1.0 and poisoned at v1.1 gets caught
- **Install log** — an auditable record of what's installed, from where, under what license, with what review verdict

The allowlist is restrictive by default. Permissive mode is an explicit choice. A non-lawyer gets routed to their attorney contact, not an "install anyway" button.

Community skills go through the same design review (`/legal-builder-hub:skills-qa`) as the first-party plugins. If you build for lawyers, run the QA against your own skill before publishing. It's the review a lawyer would do if they could read code.

## MCP Connectors

All three plugins ship with Slack and Google Drive in their default `.mcp.json`. A connector gives Claude the ability to read from and (where scoped) write to your data; the skills use them.

| Connector | What it gives Claude | Plugins | Notes |
| --- | --- | --- | --- |
| **Slack** | Read channels, search, send messages and canvases | all | Your workspace |
| **Google Drive** | Read docs, sheets, slides; fetch by link | all | Your account |
| **Lawve AI** | Curated library of community legal AI skills | `legal-builder-hub` | Customer subscription |

> **Citations.** None of the plugins ships a legal research connector. Citations from model knowledge alone are flagged `[verify]`, and the reviewer note above the deliverable records that sources weren't verified. Add a research connector to a plugin's `.mcp.json` (or via `claude mcp`) if you want citations checked against current databases.
>
> **Building a connector?** See [CONNECTORS.md](./CONNECTORS.md) for what a good legal MCP server looks like and how to submit yours for inclusion.

## Claude for Microsoft 365

Lawyers live in Word. **The contract-touching skills in this repo (`privacy-legal:dpa-review` and `ai-governance-legal:vendor-ai-review`) are authored to work in the Claude for Word sidebar, with tracked changes as the output mode.** A reviewer accepts or rejects each change exactly as they would for a human markup. Numbering, defined terms, cross-references, and styles are preserved.

Install Claude for Microsoft 365 from **[Microsoft AppSource](https://marketplace.microsoft.com/en-us/product/office/wa200010453)**. Once installed, the skills from any plugin you've enabled are available from the sidebar via `/`, and connectors are reachable from the same surface.

For IT admins deploying the add-in against your own cloud (Vertex AI, Bedrock, or an internal gateway) rather than Anthropic's API, see the separate [`claude-for-msft-365-install`](https://github.com/anthropics/financial-services/tree/main/claude-for-msft-365-install) tooling.

## Making It Yours

These are reference templates. They get better when you tune them to how your team works, and the customization mechanism is the plugin itself, not a config file buried in a repo.

- **Run the cold-start interview.** It **is** the customization mechanism. It asks how your practice works, reads your seed documents, and writes your practice profile. Every other skill reads from that profile.
- **Edit the practice profile.** Your profile lives at `~/.claude/plugins/config/claude-for-legal/<plugin>/CLAUDE.md`. Edit it directly for small fixes, or run `/<plugin>:customize` to change one thing with guidance. It survives plugin updates.
- **Re-run setup.** `/<plugin>:cold-start-interview` again for a full re-interview when your practice shifts materially (new jurisdiction, new policy, new regime in scope).
- **Swap connectors.** Point `.mcp.json` at your DMS, ticketing system, or research platform. Skills fall back gracefully when a connector isn't configured.
- **Bring your playbook and templates.** Drop your terminology, house style, and branded templates into the plugin's `CLAUDE.md` and `references/`. The skills will pick them up.
- **Fork skills for house style.** Every skill is a markdown file under `skills/`. Edit the steps, the gates, the output format.

No build step. Everything is markdown and JSON.

## Skill & Command Reference

The cold-start interview is the first thing to run in any plugin.

### ai-governance-legal

| Command | Skill | What it does |
| --- | --- | --- |
| `/ai-governance-legal:cold-start-interview` | cold-start-interview | Cold-start — learns your AI governance practice |
| `/ai-governance-legal:ai-inventory` | ai-inventory | EU AI Act per-system inventory — track each system's role and risk tier |
| `/ai-governance-legal:use-case-triage` | use-case-triage | Classify AI use case — approved, conditional, or no |
| `/ai-governance-legal:aia-generation` | aia-generation | Run an AI impact assessment in house format |
| `/ai-governance-legal:vendor-ai-review` | vendor-ai-review | Review vendor AI terms against governance positions |
| `/ai-governance-legal:reg-gap-analysis` | reg-gap-analysis | Diff a new AI regulation against your governance posture |
| `/ai-governance-legal:policy-monitor` | policy-monitor | Keep the AI policy current with practice |
| `/ai-governance-legal:policy-starter` | policy-starter | Draft a firm AI usage policy from published model policies, adapted to your practice profile |
| `/ai-governance-legal:customize` | customize | Change one part of your practice profile without re-running setup |
| `/ai-governance-legal:matter-workspace` | matter-workspace | Manage matter workspaces (practice-level) |

### privacy-legal

| Command | Skill | What it does |
| --- | --- | --- |
| `/privacy-legal:cold-start-interview` | cold-start-interview | Cold-start — learns your privacy practice |
| `/privacy-legal:use-case-triage` | use-case-triage | Determine PIA vs GDPR DPIA vs proceed |
| `/privacy-legal:pia-generation` | pia-generation | Generate a Privacy Impact Assessment in house format |
| `/privacy-legal:dpa-review` | dpa-review | Review a DPA — auto-detects controller vs processor |
| `/privacy-legal:dsar-response` | dsar-response | Walk a DSAR and draft response — verify, locate, assess |
| `/privacy-legal:reg-gap-analysis` | reg-gap-analysis | Diff a regulation against current policy and practice |
| `/privacy-legal:policy-monitor` | policy-monitor | Keep the privacy policy current with practice |
| `/privacy-legal:customize` | customize | Change one part of your practice profile without re-running setup |
| `/privacy-legal:matter-workspace` | matter-workspace | Manage matter workspaces (practice-level) |

### legal-builder-hub

| Command | Skill | What it does |
| --- | --- | --- |
| `/legal-builder-hub:cold-start-interview` | cold-start-interview | Practice profile interview and starter-pack recommendation |
| `/legal-builder-hub:registry-browser` | registry-browser | Search watched registries for community legal skills |
| `/legal-builder-hub:skill-installer` | skill-installer | Install a community skill with trust checks |
| `/legal-builder-hub:skills-qa` | skills-qa | Evaluate a skill against the Design Framework |
| `/legal-builder-hub:related-skills-surfacer` | related-skills-surfacer | Suggest community skills from activity in other plugins |
| `/legal-builder-hub:auto-updater` | auto-updater | Check for updates to installed community skills |
| `/legal-builder-hub:disable` | skill-manager | Disable a community skill without removing files |
| `/legal-builder-hub:uninstall` | skill-manager | Uninstall a community skill installed via the hub |
| scheduled | registry-sync (agent) | Periodic check of watched registries for updates |

## Contributing

Everything here is markdown and JSON. Fork, edit, PR. See [CONTRIBUTING.md](CONTRIBUTING.md).

- **New skill** → add it under `<plugin>/skills/<skill-name>/SKILL.md` with the frontmatter the existing skills use (`name`, `description`, `argument-hint`). Keep the description under 1024 characters; it's the trigger signal. The skill is invokable as `/<plugin>:<skill-name>`. Mark pure-reference skills `user-invocable: false`.
- **New agent** → add `<plugin>/agents/<name>.md` with scheduling frontmatter and the system prompt.
- **Community skills** → use `/legal-builder-hub:skill-installer` to test a community skill in your environment. The hub runs `/legal-builder-hub:skills-qa` against every skill before installing — it scores the skill against the Legal Skill Design Framework (nine design parameters, three legal failure modes, a trust-surface check) and rejects anything that fails.
- **Validate before pushing** → `claude plugin validate .claude-plugin/marketplace.json` and `claude plugin validate <plugin>` for each plugin.

## License

Licensed under the [Apache License, Version 2.0](LICENSE).

Copyright 2026 Anthropic PBC.
