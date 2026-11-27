# Skillstore (skillstore.io / aiskillstore/marketplace)

Submit at https://skillstore.io/submit. Repo: https://github.com/aiskillstore/marketplace. Researched 2026-11-27.

- **Fork PRs are not accepted** (CONTRIBUTING). The site finds the skill, runs its own security analysis, and the `ai-skill-store` bot opens a PR that is usually merged within a day.
- The bot labels each skill with a risk level. In November, "critical" and "high" risk skills had their PRs closed (#4378, #4372).
- npmscan's skills call a remote MCP server, so expect "medium" at worst. If one gets flagged, read the reason before resubmitting.
- Submit https://github.com/salemalem/npmscan-mcp-plugin. It has 5 skills under `skills/`: dependency-audit, package-trust-check, new-dependency-evaluation, incident-response, ci-pr-gate.
- Check whether the site takes one repo or each skill folder separately. It may need a skillstore account, which the user has to create.
