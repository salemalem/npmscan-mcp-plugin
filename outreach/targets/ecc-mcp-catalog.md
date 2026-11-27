# ECC MCP catalog (affaan-m/ECC)

https://github.com/affaan-m/ECC. File: `mcp-configs/mcp-servers.json`. Researched 2026-11-27; shared research is in [security-skill-bundles.md](security-skill-bundles.md).

## Queue

- 311k stars. 93 outside merges in 30 days and 124 open PRs.
- Maintainers merge in batches ("integrate 44 reviewed contributor PRs").
- Every PR gets ECC Tools audit comments (Security Evidence, Risk Taxonomy, Hosted Promotion Readiness) plus CodeRabbit and Greptile reviews.
- Third-party hosted MCP entries from outsiders were merged recently: `arcmira` (#3895, Nov 8), `deja-vu` (Nov 1) and `mnemosyne-os` (Oct 25).
- Entries also get removed: Serply and Squish were dropped on 2026-09-12 (#3094).
- `getyoutubetranscript` (#4069) is open now.
- The catalog has no supply-chain or security server. The closest is `codescene`.

## Rules

- CONTRIBUTING: "prefer ECC-native … over new default third-party dependencies", and "do not ship a skill whose main value is telling users to install an unvetted package".
- So we add an **opt-in catalog entry only**: no new skill, and no change to default connectors.
- The PR body follows the #4069 shape: What Changed / Why / Testing Done.

## Draft entry

Place it next to `codescene`.

```json
"npmscan": {
  "type": "http",
  "url": "https://npmscan.com/api/mcp",
  "description": "npm supply-chain checks before install: maintainer/ownership changes, publish-provenance mismatches, install scripts and known vulnerabilities per package version, plus package.json/lockfile audits. Free and read-only; no API key."
}
```

## Draft PR (needs the user's go-ahead)

Title: `feat(mcp): add npmscan server catalog entry`

> ## What Changed
> Adds an opt-in `npmscan` entry to `mcp-configs/mcp-servers.json`. It points at npmscan's hosted, read-only MCP server. No key is needed, so there is no headers block. Default connectors are unchanged.
>
> ## Why
> ECC ships `mcp-dependency-review` for MCP config pinning and `security-review` for code, but the catalog has nothing that checks an npm package itself before an agent installs it. npmscan returns maintainer-change, provenance and install-script signals plus OSV/GHSA vulnerabilities per version.
>
> ## Testing Done
> - The file parses as JSON.
> - The entry used as-is: `initialize` and `tools/list` succeed, and `get_package` for `left-pad` returns maintainers and scripts.
>
> Disclosure: I maintain npmscan.

Run the JSON parse and a live `initialize` before opening the PR.
