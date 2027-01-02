# Skills

A Claude Code plugin marketplace of skills shared across projects. The [README](README.md) lists
the plugins and how to install them.

## Layout

- `.claude-plugin/marketplace.json`: the list of plugins.
- `plugins/<name>/.claude-plugin/plugin.json`: a plugin's manifest.
- `plugins/<name>/skills/<skill>/SKILL.md`: a skill.

## Rules

- This repo is public, and its skills load in many projects. Keep them generic: no rules, paths or
  names that belong to one project.
- To add a plugin, follow [_Add a plugin_](README.md#add-a-plugin), and add it to the table in the
  README.
- `.gitignore` ignores everything that it doesn't list. To commit a file outside the folders it
  allows, add an exception for it there.

## Before you commit

CI runs these checks, so run them first:

- **Plugins:** `claude plugin validate .`, then the same command on each folder in `plugins/`.
- **Skills:** `agnix`, with Claude Code as the target.
- **Shell scripts:** `shellcheck --severity=warning` on every `.sh` file.
- **Workflows:** `actionlint`.
