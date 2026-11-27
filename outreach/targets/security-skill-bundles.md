# Security skill bundles (Claude-BugHunter and lookalikes)

Research from 2026-11-27. The trigger was [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) (25k stars, 2.6k forks, a top post on daily.dev). It's an 85-skill Claude Code bundle for bug bounty work. Repos like it have grown very fast since mid-2026. Many of them already include a **supply-chain or dependency skill** that tells the agent to run `npm audit`, osv-scanner, Snyk or packj. That section is where npmscan belongs.

The pitch is the same for all of them. Those skills tell the agent to "check maintainer changes in the past 90 days", "look at install scripts" and "check provenance" by hand. npmscan's free, keyless MCP server (`https://npmscan.com/api/mcp`) does exactly those checks.

## How the sweep was done

- 51 GitHub GraphQL searches: `topic:claude-skills security|pentesting|bug-bounty`, `topic:agent-skills security`, "claude pentest skills", "codex skills security", "supply chain skill", "slopsquatting", "awesome security skills", and the Chinese phrases 红队 / 渗透测试 skills.
- That gave 2,000+ repos. After keeping those with ≥40 stars, pushed since 2026-10-15, and not in the tracker, targets or `screened-repos.txt`, about 190 were left.
- I hand-picked 41 skill bundles and lists where an npmscan mention could fit. For each I checked outside merges in the last 30 days, the open-PR backlog, CONTRIBUTING, and whether its file tree has a supply-chain or dependency file.
- These kinds of repo were dropped without a deeper look: runtime guards (nono, tirith, cc-safety-net, sage, rampart, node9), skill and MCP scanners (NVIDIA SkillSpector, cisco skill-scanner, snyk agent-scan, ramparts), competing supply-chain tools (SlopSquatShield, aguara, step-security dev-machine-guard), and CTF, reverse-engineering, IoT and SOC bundles. They're in `screened-repos.txt`.

## Tiers

| id | Repo | Stars | Outside merges (30 d) | Slot for npmscan | Route | Odds |
|---|---|---|---|---|---|---|
| `claude-bughunter` | elementalsouls/Claude-BugHunter | 25.4k | ~10 (most outside PRs are closed and **re-landed in-house with credit**) | Row in the Tooling table of `skills/supply-chain-attack-recon/SKILL.md` | github_pr | Good: small docs PRs are in scope. Expect "shipped in-house, credited" rather than a merge |
| `ecc-mcp-catalog` | affaan-m/ECC | 311k | 93 | Opt-in entry in `mcp-configs/mcp-servers.json`, the catalog of remote MCP servers. It has no supply-chain server yet | github_pr | Good: arcmira, memxus and deja-vu got in Oct–Nov. Bots (ECC Tools, CodeRabbit, Greptile) audit every PR |
| `skillstore` | skillstore.io (aiskillstore/marketplace) | 501 | form → bot PRs merged daily | Submit the 5 npmscan skills from the plugin repo | form | Good: it's automated. Risk: the security scanner flags skills that call the network |
| `claude-code-ultimate-guide` | FlorianBruniaux/claude-code-ultimate-guide | 7.5k | 4 | "Security & code analysis" under validated community servers in `guide/ecosystem/mcp-servers-ecosystem.md`. Only Semgrep is listed there now | github_issue (`[Content]:` template) | Moderate. The owner turns down tools that are under ~2 months old, closed source and paid, or lack an "independent adoption record" (#96, #104, #107, #109). We have the Anthropic and ChatGPT directory listings and the MCP Registry to show |
| `secskills-daoyisec` | DaoYiSec/SecSkills | 1.3k | 2 (merged in batches, sometimes months after opening) | Row in 代码审计 (code audit) or MCP | github_pr, in Chinese | Moderate, slow |
| `claude-red` | SnailSploit/Claude-Red | 11.6k | 3; 32 PRs waiting | "Dependency scanning" defensive line in `Skills/supply-chain/offensive-supply-chain/SKILL.md` | github_pr | Low: it's an offensive library with a backlog |

## Looked at and skipped

These have a supply-chain skill but nobody from outside got merged in 30 days. Re-check after 2027-02.

- trailofbits/skills: staff only.
- Rune-kit/rune: team only.
- briiirussell/cybersecurity-skills, agamm/claude-code-owasp, tanviet12/vbsec, AgriciDaniel/pya, kaivyy/perseus, waybarrios/opencode-power-pack, wellwelwel/lagune: solo, or outside PRs closed.
- shuvonsec/claude-bug-bounty, the upstream that BugHunter vendors: 13 PRs open, none merged.
- gadievron/raptor: it has its own SCA engine, so adding us would be a code integration, not a listing.

## Order

1. ECC and BugHunter. They're the biggest and quickest, and each is a one-line PR.
2. skillstore form.
3. Ultimate Guide issue and SecSkills PR.
4. Claude-Red only if the others land, since a merge elsewhere gives it some social proof.

Every PR and issue needs the user's go-ahead first. Disclose that we maintain npmscan.
