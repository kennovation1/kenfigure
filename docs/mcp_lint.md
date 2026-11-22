---
title: Schema lint from your AI coding assistant
layout: default
toc: true
---

[Kenfigure home](https://kenfigure.com)

# Schema lint from your AI coding assistant

*Included with [Kenfigure Pro™](kenfigure_pro.html) · Go2 Software LLC*

If you keep your Benchling configuration as Kenfigure YAML in Git, you can check your edits
against Kenfigure's schema lint rules without leaving your editor. Kenfigure provides a remote
[MCP](https://modelcontextprotocol.io) server with two tools that MCP-capable coding assistants,
such as Claude Code, can call:

- `lint_kenfigure` lints the files you're working on, including edits you haven't committed.
- `lint_kenfigure_git` checks a branch or pull request in your Kenfigure Git repository. This is
  the complete check: the same validation and lint as an import through Kenfigure Tool.

It runs the same lint rules as an export from Kenfigure Tool, and it reads your
`schema_lint.yaml` suppressions the same way Kenfigure Diagram does. No AI runs on our side: the
server lints the files and returns the findings.

## What you need

- A Kenfigure Pro subscription that includes import for your Benchling tenant.
- To lint branches: your Git repository set up in the Kenfigure Tool app's
[Advanced Settings](kenfigure_tool_user_guide.html#advanced-settings), with a
[Git Access Token](kenfigure_tool_user_guide.html#git-access-token) that can read it. If Import
from Git works in the Kenfigure canvas, you're set.
- A Kenfigure API token. During this early release we issue tokens by request: email
info@go2.software with your Benchling tenant (for example `acme.benchling.com`) and the email
address you sign in to Kenfigure with. Each token belongs to one person and one tenant and
expires after 90 days.

Treat the token like a password. Keep it in an environment variable or your secret store, not
in your repository. If one is exposed, tell us and we'll revoke it.

## Connect Claude Code

```bash
export KENFIGURE_TOKEN=kfp_...        # better: load it from your secret store
claude mcp add --transport http kenfigure https://canvas.kenfigure.com/mcp \
  --header "Authorization: Bearer $KENFIGURE_TOKEN"
```

Other MCP clients connect the same way: a Streamable HTTP server at
`https://canvas.kenfigure.com/mcp`, with the token in an `Authorization: Bearer` header.

## Lint the files you're editing

Ask your assistant in plain language. For example:

- "Lint the dropdown file I'm editing with Kenfigure."
- "Run Kenfigure lint on the files I've changed on this branch."
- "Lint the whole Kenfigure model in `test/` and summarize the findings by rule."

The assistant sends the files' current contents, including unsaved and uncommitted edits, and
gets back each finding's rule ID, object, field or option, message and file.

A few things to know:

- **Send the whole model for a complete check.** Most rules look at one schema or dropdown at a
time. A few compare objects with each other, such as duplicate names and conflicts between
schemas. Those only see the files you send. The result tells you when its coverage was partial.
- **Suppressions.** If your model directory has a `schema_lint.yaml`, send it along and
suppressed findings are left out. Ask for "all findings, including suppressed" to see what the
suppressions are hiding.
- **Lint only.** This checks the lint rules. It does not validate files against the Kenfigure
JSON Schema or check references to dropdowns and schemas that weren't sent. Linting a branch
(below) does both.
- **Large trees.** Your assistant sends each file's contents as part of its request, so linting
a large model this way uses a lot of its context. Lint the files you changed here, and lint the
branch once you've pushed.
- **Kenfigure Diagram.** Diagram highlights lint findings in context on the diagram, and its
Lint Viewer lists them and lets you suppress the ones you've decided to accept. Suppressions
saved there go into `schema_lint.yaml`, which this tool reads.

## Lint a branch or pull request

Once your changes are pushed, ask for the full check. For example:

- "Run Kenfigure's Git lint on my branch."
- "Check pull request 42 with Kenfigure before I merge it."
- "Lint the main branch of our Kenfigure repo and list anything an import would reject."

Kenfigure reads the files from the repository in your Advanced Settings, so nothing passes
through your assistant but the branch name or commit. It's the same check as an import through
Kenfigure Tool:

- **Validation.** Everything an import would refuse: the Kenfigure JSON Schema, duplicate field
names, and the other model checks. You get every problem at once, not just the first.
- **Lint.** Every rule, over the whole model, with your repository's `schema_lint.yaml`
suppressions applied.
- **`import_includes` and `import_excludes`** are applied first, just as an import applies them.

A few things to know:

- **Committed and pushed changes only.** For edits you haven't pushed, use the first tool.
- **Branch or commit.** Give a branch name, or a full commit SHA, such as a pull request's head
commit. If you give neither, the branch in your Advanced Settings is linted. Your assistant can
find a pull request's head commit for you. If your Git host won't serve a commit by its SHA, name
the pull request's branch instead.
- **Your repository only.** The repository always comes from your Advanced Settings. The tool
can't be pointed anywhere else.

## What's next

- A command-line upload of a whole working tree, for your own machine and for pull-request
checks in CI.
- Self-service API tokens.

Questions or feedback: info@go2.software.
