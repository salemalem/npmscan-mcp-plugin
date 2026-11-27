# Claude-BugHunter (elementalsouls)

https://github.com/elementalsouls/Claude-BugHunter. Landing page: https://elementalsouls.github.io/Claude-BugHunter/. Researched 2026-11-27; shared research is in [security-skill-bundles.md](security-skill-bundles.md).

## Queue

- 25.4k stars and 2.6k forks, about 7 months old. MIT licensed. Pushed daily.
- 156 PRs merged, 61 closed and 12 open in total.
- The owner closes most outside PRs and **re-lands them in-house with credit**: "Shipped in `main` via #245 … Folded in-house; credited in CHANGELOG. Thanks @om29dev." **A closed PR here can still be a success.** `refresh.ts` will mark it `closed`, so read the last comment before recording the outcome.
- About 10 genuine outside merges in 30 days (Huzaifa60, udarshmarthala and others). rudycelekli has 55 merges and is effectively a co-maintainer.

## Rules (CONTRIBUTING.md)

- Small fix or docs improvement: open a PR directly. A **new skill** needs an issue first.
- Out of scope: changes to vendored upstream skills, live exploit payloads, and non-MIT dependencies. `supply-chain-attack-recon` is their own skill, not vendored.
- CI runs a leak guard (`scripts/scan_identifiers.py`). Run `python3 scripts/lint_skills.py` and `scripts/scan_identifiers.py` locally first.
- A row in the body doesn't change the skill description, so `gen_skill_index.py` doesn't need to run.

## Where npmscan fits

`skills/supply-chain-attack-recon/SKILL.md` covers recon only.

- Its **Tooling** table lists Confused, packj, Snyk vuln-db, OSSGadget and osv-scanner.
- The recon takeaways for ua-parser-js (§5) and event-stream (§6) tell the hunter to check the target's top npm dependencies by hand. That means maintainer changes in the last 90 days, 2FA, and install hooks. npmscan's `check_maintainer_changes`, `check_package_provenance` and `get_package` do that through MCP.

## Draft PR (needs the user's go-ahead)

Title: `docs(supply-chain-attack-recon): add npmscan to the tooling table`

Diff: add one row after `packj`:

```
| **`npmscan`** (MCP, free, no key) | npm maintainer/ownership changes, publish-provenance mismatches, install scripts and known vulns per version, from inside the agent session: `claude mcp add --transport http npmscan https://npmscan.com/api/mcp` |
```

Optionally add one sentence to the §6 recon takeaway: "npmscan's `check_maintainer_changes` returns the recent-maintainer-change signal for a package directly."

Body:

> Adds npmscan to the Tooling table in `supply-chain-attack-recon`. The §5/§6 recon takeaways ask for maintainer-change, 2FA/provenance and install-hook checks on a target's top npm dependencies. npmscan is a free, read-only MCP server (no API key) that returns those signals per package, so Claude can run them in-session instead of hand-rolled `npm view` loops. It's recon only and never publishes anything.
>
> Disclosure: I maintain npmscan. Leak guard and lint_skills pass locally.
