---
title: Feature flags from your AI coding assistant
layout: default
toc: true
---

[Kenfigure home](https://kenfigure.com) · [Kenfigure MCP server](mcp.html)

# Feature flags from your AI coding assistant

*Included with [Kenfigure Pro™](kenfigure_pro.html) · Go2 Software LLC*

Feature flags are part of your tenant's configuration. They're back-end settings, most of which
only Benchling can change, and they decide part of how Benchling behaves for you. Good
configuration management means having visibility into every setting that affects your
environment, and feature flags are easy to leave out: to see them, you ask Benchling Support or
your TAM for an export, and you get back a spreadsheet.

Kenfigure keeps feature flags as YAML (see [Feature Flags](annotated.html#feature-flags) in the
Kenfigure documentation), in Git next to the rest of your configuration. You and your tools then
have a fuller picture of your tenant:

- **Differences are easy to see, over time and across tenants.** Git history shows every change
  to a flag in an environment, and comparing Prod with Preview is one request, not two
  spreadsheets side by side.
- **AI agents can take them into account.** When an agent helps you design a schema or plan a
  feature change, the flags tell it how your tenant actually behaves.

Two tools on the [Kenfigure MCP server](mcp.html) do the work:

- `update_feature_flags` turns an export into your feature flags file, or updates the one you
  have.
- `diff_feature_flags` compares two environments, such as Prod and Preview.

Neither tool changes anything in Benchling. A flag you can't change yourself still goes through
Benchling Support.

## What you need

The [Kenfigure MCP server](mcp.html#what-you-need) connected to your assistant, with a token that
includes the feature flag tools.

## Update from an export

Save the export Benchling sent you (`.xlsx` or `.csv`) where your assistant can read it, and ask.
For example:

- "Update `prod/Feature_flags.yaml` from the feature flag export in my Downloads folder."
- "Create a Kenfigure feature flags file for Preview from this export."

Your assistant sends the export, and your current file if there is one. It gets back the new
file, writes it in place of the old one, and shows you what changed:

- flags added and removed
- flags whose value (`Current`) changed
- flags whose description, default, visibility or editability changed
- what happened to your `Planned` values (below)

The file is written in a fixed order, so a Git diff of the update shows only real changes. Commit
it, and you have a history of every flag change in that environment.

### Planned values

`Planned` is a field you add yourself, to record a value you want a flag to have. It's the
natural way to keep a list of changes you're asking Benchling for. When you update from a new
export:

- **The export wins** for every other field. It's what Benchling actually has.
- **A Planned value is kept** while it still differs from the exported `Current`. The change is
  still pending.
- **A Planned value is removed** once `Current` equals it, and reported as applied. Benchling
  made the change.
- **If a flag is no longer in the export**, the flag and its Planned value are removed, and the
  Planned value is reported so you can follow it up.

## Compare two environments

Ask with the two files. For example:

- "Compare the feature flags in `prod/` and `preview/` with Kenfigure."
- "Which feature flags differ between our Test and Prod tenants?"

Your assistant gets back each difference: flags whose value differs, and flags that are in only
one of the two. A few things to know:

- **Only the value is compared.** Descriptions and the other fields are shown for context, and
  you're told when they disagree.
- **`TRUE`, `true` and `True` are equal**, since exports aren't consistent about it.
- **Some flags are skipped** because they differ between environments on purpose: the navigation
  bar color (`ENABLE_COLORED_NAVBAR`, `NAVBAR_COLOR`) and `NOTIFICATION_SUBJECT_PREFIX`. The
  result lists them.
- **To see what a new export changes** in one environment, update from it instead. Its summary is
  that comparison.


Questions or feedback: info@go2.software.
