---
title: Kenfigure MCP server
layout: default
toc: true
---

[Kenfigure home](https://kenfigure.com)

# Kenfigure MCP server

*Included with [Kenfigure Pro™](kenfigure_pro.html) · Go2 Software LLC*

If you keep your Benchling configuration as Kenfigure YAML, your AI coding assistant can work on
it with Kenfigure's tools directly. Kenfigure provides a remote
[MCP](https://modelcontextprotocol.io) server that Claude Code and other MCP-capable assistants
can call. You ask in plain language; the assistant picks the tool and shows you the result.

No AI runs on our side. The server runs the same code as Kenfigure Tool and returns the results
to your assistant.

## Tools

| Tool | What it does | Guide |
|---|---|---|
| `lint_kenfigure` | Lints the Kenfigure files you're editing, including edits you haven't committed | [Schema lint](mcp_lint.html) |
| `lint_kenfigure_git` | Runs the full import check (validation and lint) on a branch or pull request in your Git repository | [Schema lint](mcp_lint.html#lint-a-branch-or-pull-request) |
| `update_feature_flags` | Turns a Benchling feature flag export (`.xlsx` or `.csv`) into `Feature_flags.yaml`, or updates the one you have | [Feature flags](mcp_feature_flags.html) |
| `diff_feature_flags` | Compares the feature flags of two environments, such as Prod and Preview | [Feature flags](mcp_feature_flags.html#compare-two-environments) |

## What you need

- A Kenfigure Pro subscription for your Benchling tenant.
- A Kenfigure API token. During this early release we issue tokens by request: email
info@go2.software with your Benchling tenant (for example `acme.benchling.com`) and the email
address you sign in to Kenfigure with.
  - Each token belongs to one person and one tenant. If you work in Prod and Preview, ask for a
    token for each.
  - Tokens expire after 90 days.

Treat the token like a password. Keep it in an environment variable or your secret store, not
in your repository. If one is exposed, tell us and we'll revoke it.

## Connect Claude Code

```bash
export KENFIGURE_TOKEN=kfp_...        # better: load it from your secret store
claude mcp add --transport http kenfigure https://canvas.kenfigure.com/mcp \
  --header "Authorization: Bearer $KENFIGURE_TOKEN"
```

With a token for each tenant, add each one under its own name, such as `kenfigure-prod` and
`kenfigure-preview`. The tools then act on the tenant you name in your request.

Other MCP clients connect the same way: a Streamable HTTP server at
`https://canvas.kenfigure.com/mcp`, with the token in an `Authorization: Bearer` header.


Questions or feedback: info@go2.software.
