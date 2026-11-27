# SecSkills (DaoYiSec)

https://github.com/DaoYiSec/SecSkills (1.3k stars). A Chinese list of security agents, skills and MCP servers, with 103 entries in categories such as 代码审计 and MCP. Researched 2026-11-27.

- Outside PRs get merged in batches. On 2026-11-25 the owner merged PRs that had been open since 2026-07-31 and 2026-10-09. Expect weeks or months.
- There's no CONTRIBUTING file. Rows are `| 名称 | 描述 | 链接 |`. Write the PR in Chinese, as with the other CN lists (see README lessons).
- The README opens with an ad for an LLM API relay. That's harmless for us, but this is a personal list.

## Draft PR (needs the user's go-ahead)

Add to 代码审计, after the last row, and bump that category's count in the 分类目录 (directory) at the top:

```
| npmscan | npm 依赖供应链安全检查（MCP 服务器 + 5 个 Skills）：维护者/所有权变更、Sigstore 发布来源不一致、安装脚本、按版本的已知漏洞（OSV/GHSA），支持 package.json/lockfile 审计与 PR 合并门禁；免费、只读、无需 API Key | [salemalem/npmscan-mcp-plugin](https://github.com/salemalem/npmscan-mcp-plugin) |
```

Title: `添加 npmscan 到代码审计分类` ("Add npmscan to the code audit category")

Body:

> 新增 npmscan：npm 依赖供应链检查的远程 MCP 服务器（https://npmscan.com/api/mcp，免费、无需 Key）和配套 Claude Code Skills。声明：我是 npmscan 的维护者。

(In English: adds npmscan, a free remote MCP server for npm supply-chain checks that needs no key, plus its Claude Code skills. Disclosure: I maintain npmscan.)
