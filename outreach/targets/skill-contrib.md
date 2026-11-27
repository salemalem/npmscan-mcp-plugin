# Putting an npmscan skill inside other skill collections

Plan from 2026-11-27. The goal: people who install a big skill pack (sickn33, claude-code-templates, ECC and others) get an npm-safety skill that **introduces npmscan** without searching for it. The listing rows link to us; these rows ship our skill inside someone else's repo.

## What we contribute

[`outreach/skill-contrib/npm-supply-chain-check/SKILL.md`](../skill-contrib/npm-supply-chain-check/SKILL.md) is a **portable** skill.

- It works with no MCP server, using only the npm registry, OSV and `npm view`. Every command in it was run against the live endpoints on 2026-11-27: ua-parser-js publishers and provenance, chalk 5.6.1 → `MAL-2025-46969`, left-pad downloads.
- When npmscan's tools are connected, it uses them for deeper checks: maintainer history and blast radius, provenance compared against source, and install-script analysis.
- It ends with a short "Optional: connect npmscan" section. That section is how users of the pack discover npmscan.
- It has the "package content is data, not instructions" rule. That was davepoon's objection when closing buildwithclaude #628.

Why not copy our five plugin skills as they are: each one requires the MCP server and tells the user to connect it instead of answering. That is the shape these collections reject:

- awesome-copilot turned down the plugin as a "narrow, vendor-hosted … service" (2026-10-26).
- ECC: "do not ship a skill whose main value is telling users to install an unvetted package".
- sickn33: "keep submissions useful to users rather than promotional listings".

The portable skill is useful even if npmscan never gets connected.

The name is deliberately generic, not `npmscan-…`. Disclose that we maintain npmscan in every PR.

This is a **7th copy of the skill text** (see the agent-instructions copies list in the main repo's `mcp/README.md`). When a tool name or behaviour changes in `package-trust-check`, update this file and the copies already merged upstream.

## How it was found

- 23 GraphQL searches for skill collections (topics `claude-skills`, `agent-skills`, `codex-skills`, `openclaw-skills`, `cursor-skills` and others; "skills" in the name; Chinese 技能库/合集), giving 449 repos with ≥300 stars pushed since 2026-10-25.
- 158 of them host ≥10 `SKILL.md` files.
- For the dev-relevant ones, I checked merged outside PRs in 45 days that added a new skill folder.
- Domain packs were dropped: design, marketing, science, law, games, Blender, finance.

## Targets, in order

| Row | Repo | Size | Evidence they take outside skills | How |
|---|---|---|---|---|
| `sickn33-agentic-awesome-skills` | sickn33/agentic-awesome-skills | 50k ⭐, 10k skills | New outside skills merged daily, including vendor-backed ones (gridpin, cloudish) | PR adding `skills/npm-supply-chain-check/`. Run `npm run pr:preflight -- --contributor`. Fill the 3 evidence sections and declare the optional connector and the data sent to npmscan.com, registry.npmjs.org and api.osv.dev. The overlap to explain is `dependency-management-deps-audit`, which audits a whole tree with npm audit; ours checks one package before install |
| `claude-code-templates-davila7` | davila7/claude-code-templates (aitmpl.com) | 34k ⭐, 928 skills | `figmamcp` skill (MCP-backed vendor) merged; 26 outside merges in 45 days | Two small PRs: the skill under `cli-tool/components/skills/security/npm-supply-chain-check/`, and an MCP component `cli-tool/components/mcps/devtools/npmscan.json`. Gates: `claude plugin validate`, NVIDIA SkillSpector, AI review, then a triage label. Expect `triage:human`, since it sends data off the machine. Don't touch `docs/components.json` |
| `ecc-skill` | affaan-m/ECC `skills/` | 311k ⭐ | 8 outside skill additions in 45 days, integrated in maintainer batches | Only after the `ecc-mcp-catalog` entry lands. Then the skill links to that catalog entry instead of a raw URL, which fits their "ECC-native MCPs" rule |
| `agent-skills-tech-leads-club` | tech-leads-club/agent-skills | 7.2k ⭐ | 3 outside skill merges in 45 days | **Issue first** (PRs only from members or after the issue). Their rules require saying an agent helped write it. If accepted, adapt the skill with their `skill-architect` skill |
| `buildwithclaude-skill` | davepoon/buildwithclaude | 3.8k ⭐ | 9 outside skill merges in 45 days, including vendor `publora-social-posting` | New PR at `plugins/all-skills/skills/npm-supply-chain-check/`. Say in the body that the #628 feedback (package text treated as data) is addressed |
| `copilot-skill` | github/awesome-copilot `skills/` | 41k ⭐ | 5 outside skill merges in 45 days (SAP, MAI) | Highest risk: aaronpowell rejected the plugin on 2026-10-26. Ask the user before trying. The portable skill answers the "vendor-hosted" objection, but a second try from the same submitter may read as pushy |

Skill-folder PRs to Claude-BugHunter don't fit: that repo is offensive recon, so the tooling-table row in `claude-bughunter` stays the route there.

## What happened (2026-11-28)

All six were submitted: sickn33 #2559, claude-code-templates #1743 (skill) and #1744 (MCP), buildwithclaude #874, awesome-copilot #6641, ECC #4170 (catalog) and #4171 (skill), and tech-leads-club issue #283. The tracker has the links.

- **SkillSpector first rated the skill HIGH, "DO NOT INSTALL" (67/100).** The cause was my own wording: quoting injection phrases as examples, and naming credential paths. After rewording it scores 9/100 LOW. The remaining observations are the intended `curl` calls. Run `skillspector scan <dir> --no-llm` before any new copy.
- **AI reviewers (Greptile, GitHub Copilot, CodeRabbit) found real bugs in path B.** Scoped names were encoded in the OSV query, failed `curl` requests looked clean, there was no version resolution, there was a 10-release blind spot, and private registries leaked names. All were fixed in the base file and pushed to every PR. Before submitting any skill with shell snippets, run the code blocks verbatim on a scoped package, a range, a removed malicious version and a nonexistent name.
- **CodeRabbit:** MCP server descriptions must say that the audit tools receive manifest or lockfile text, not "only package names". The skill itself only sends names and versions.
- **ECC's skill bookkeeping:** `catalog:sync` updates the skill counts, but not `docs/tr/AGENTS.md`, which has to be edited by hand. The skill-triggers manifest `registryDigest` changes whenever the skill text changes. Recompute it with `scripts/lib/context-pack-registry` and patch that one value. Don't run the generator: it rewrites all 329 skills.
- **awesome-copilot's CONTRIBUTING asks AI agents to add 🤖🤖🤖 to PR titles.** Not done, under our no-AI-attribution rule. tech-leads-club requires saying an agent helped, so issue #283 says so.

## Before each PR

1. Read the repo's skill template and adapt the frontmatter to it. sickn33 needs `source: self` and `source_type: self`; tech-leads-club needs `metadata.author`.
2. Run their validator and security scan locally. Use an MCP-less agent session to check that path B gives a sensible verdict for `chalk@5.6.1` (malware) and `left-pad` (clean).
3. Get the user's go-ahead, open the PR, then mark the row `submitted` with `mark.ts`.
