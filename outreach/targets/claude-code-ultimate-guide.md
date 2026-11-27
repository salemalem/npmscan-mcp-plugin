# Claude Code Ultimate Guide (FlorianBruniaux)

https://github.com/FlorianBruniaux/claude-code-ultimate-guide (7.5k stars). Target section: `guide/ecosystem/mcp-servers-ecosystem.md` → "Validated community servers" → "Security & code analysis". Only Semgrep is listed there now. Researched 2026-11-27.

## Route

A GitHub issue with the `[Content]:` prefix and template. The owner scores each suggestion out of 5 and writes it up in `docs/resource-evaluations/`. e2e got in this way through #112: it was vendor-authored, scored 3/5, and got a short entry.

## Rejection reasons seen in November 2026

All were closed politely with "feel free to suggest it again later":

- #96 and #104: about a month old with a small user base. The page wants tools with an independent adoption record.
- #107: out of Claude Code scope.
- #109: closed source and paid, so they had no way to review it.

## How we answer those

- npmscan is free and read-only, and the plugin repo is MIT. The server is closed source; say so plainly.
- Adoption record: Anthropic's Claude plugin directory, ChatGPT Apps, the official MCP Registry, and about 50 other listings (see `tracker.csv` rows with status `listed`).
- Age: the server has been live since about mid-2026. Check the first release date before sending.

## Draft issue (needs the user's go-ahead)

Title: `[Content]: Evaluate npmscan for "Security & code analysis" (npm supply-chain MCP)`

> **What:** npmscan, a free, read-only remote MCP server (`https://npmscan.com/api/mcp`, no key) plus a Claude Code plugin with 5 skills. It checks npm packages before install: maintainer/ownership changes, Sigstore provenance mismatches, install scripts, and OSV/GHSA vulnerabilities per version. It also audits package.json and lockfiles, and gives a PASS/WARN/FAIL PR gate.
>
> **Why it fits:** the Security section covers SAST (Semgrep) but nothing that answers "is this npm package safe to add or install?" That question comes up constantly now that agents run `npm install` themselves.
>
> **Adoption:** listed in Anthropic's plugin directory, ChatGPT Apps and the official MCP Registry. The plugin source is MIT at salemalem/npmscan-mcp-plugin; the server is hosted and closed source.
>
> **Disclosure:** I maintain npmscan.
