---
title: Kenfigure MCP server changelog
layout: default
---

[Kenfigure home](https://kenfigure.com) · [Kenfigure MCP server](mcp.html)

# Kenfigure MCP server changelog

Changes to the [Kenfigure MCP server](mcp.html) that you'd notice, newest first. Changes to the
Kenfigure format itself are in the
[Kenfigure changelog](https://github.com/kennovation1/kenfigure/blob/main/CHANGELOG.md).

## 2026-12-20

The Kenfigure MCP server is now generally available, with four tools:

- `lint_kenfigure` lints the Kenfigure files you're editing.
- `lint_kenfigure_git` validates and lints a branch or commit of your Git repository.
- `update_feature_flags` turns a Benchling feature flag export into `Feature_flags.yaml`, or
  updates the one you have.
- `diff_feature_flags` compares the feature flags of two environments.

You connect by signing in to Kenfigure, from [Benchling AI](mcp_benchling_ai.html) or from a
[coding assistant such as Claude Code](mcp.html#connect-claude-code).
