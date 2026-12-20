---
title: Kenfigure MCP server
layout: default
toc: true
---

[Kenfigure home](https://kenfigure.com)

# Kenfigure MCP server

*Included with [Kenfigure Pro™](kenfigure_pro.html) · Go2 Software LLC*

If you keep your Benchling configuration as Kenfigure YAML, your AI assistant can work on it with
Kenfigure's tools directly. Kenfigure provides a remote [MCP](https://modelcontextprotocol.io)
server that Benchling AI, Claude Code and other MCP-capable assistants can call. You ask in plain
language; the assistant picks the tool and shows you the result.

No AI runs on our side. The server runs the same code as Kenfigure Tool and returns the results
to your assistant. None of the tools changes anything in Benchling or in your Git repository.

See the [changelog](mcp_changelog.html) for what's new.

## Tools

| Tool | What it does | Guide |
|---|---|---|
| `lint_kenfigure` | Lints the Kenfigure files you're editing, including edits you haven't committed | [Schema lint](mcp_lint.html) |
| `lint_kenfigure_git` | Runs the full import check (validation and lint) on a branch or pull request in your Git repository | [Schema lint](mcp_lint.html#lint-a-branch-or-pull-request) |
| `update_feature_flags` | Turns a Benchling feature flag export (`.xlsx` or `.csv`) into `Feature_flags.yaml`, or updates the one you have | [Feature flags](mcp_feature_flags.html) |
| `diff_feature_flags` | Compares the feature flags of two environments, such as Prod and Test (or Preview) | [Feature flags](mcp_feature_flags.html#compare-two-environments) |

## What you need

- A Kenfigure Pro subscription for your Benchling tenant.
- A Kenfigure account with access to that tenant. It's the same account you use for Kenfigure
  Diagram. If you don't have one, email info@go2.software.

You connect by signing in to Kenfigure in your browser. Each person signs in with their own
account, and each connection works in one tenant, which you choose when you sign in.

## Connect Benchling AI

A tenant admin adds Kenfigure as an AI connector, and then each user connects with their own
Kenfigure account. See [Connect Kenfigure to Benchling AI](mcp_benchling_ai.html) for the steps.

## Connect Claude Code

```bash
claude mcp add --scope user --transport http kenfigure https://canvas.kenfigure.com/mcp
```

Then start Claude Code, run `/mcp`, choose `kenfigure` and sign in. Your browser opens a Kenfigure
page where you choose the tenant and click **Connect**.

If you work in more than one tenant, add the server once for each, under its own name:

```bash
claude mcp add --scope user --transport http kenfigure-prod https://canvas.kenfigure.com/mcp
claude mcp add --scope user --transport http kenfigure-test https://canvas.kenfigure.com/mcp
```

Sign in to each one and choose its tenant. The tools then act on the tenant you name in your
request.

## Connect another assistant

Add a Streamable HTTP server at `https://canvas.kenfigure.com/mcp` and choose OAuth if it asks how
to authenticate. The assistant registers itself, so you don't need a client ID or secret. We've
tested Benchling AI and Claude Code. If another one doesn't connect, please let us know.

## How long a connection lasts

A connection ends after 90 days without use, and after a year in any case. Connect again to
continue. Changing your Kenfigure password ends all your connections. To end a single one, remove
it in your assistant, and email us if you want it revoked on our side too.

## Connect without a browser

A client that can't open a browser, such as a CI job, uses an API token instead. Email
info@go2.software with your Benchling tenant (for example `acme.benchling.com`) and the email
address you sign in to Kenfigure with.

- Each token belongs to one person and one tenant.
- Tokens expire after 90 days unless we agree on something else.
- Treat the token like a password. Keep it in your secret store, not in your repository. If one is
  exposed, please let us know and we'll revoke it.

Send the token in an `Authorization: Bearer` header. In Claude Code, for example:

```bash
claude mcp add --transport http kenfigure https://canvas.kenfigure.com/mcp \
  --header "Authorization: Bearer $KENFIGURE_TOKEN"
```

Questions or feedback: info@go2.software.
