# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Understand for VS Code is the VS Code extension for Understand. Commit
subjects without `internal:` become build notes that users read.

## Commit messages

The shared commit, GitHub and comment rules come from
[stinb/agent-standards](https://github.com/stinb/agent-standards), loaded by the
`stinb-standards` plugin that `.claude/settings.json` turns on. What is specific
to this repo:

- Area prefixes: `Graph:`, `AI Chat:`, `Explore Violations:`. Don't use
  conventional prefixes like `fix:` or `chore:`.
- Build, dependency, release and docs changes are always `internal:`: Makefile
  and npm script fixes, `npm audit` bumps, dev-only CVE fixes, version bumps and
  README edits.
- The build-note reader uses the extension and has never seen the code; name the
  view, panel, command, setting or button. A new button, view, setting or export
  is user-facing even when it is one step of a larger feature. If a step isn't
  ready for users, say so in the subject of the commit that finishes it.
- An `internal:` subject names the npm script, Makefile target or source area.

Good: `Graph: Save a graph as PNG or SVG`
Good: `Add settings to turn off views you don't use, to speed up large projects`
Good: `Keep sidebar views in step with the active editor #44`
Good: `internal: Fix npm run build on Windows`
Good: `internal: Release 1.1.4`
Bad:  `Improve sync #44`
      (sync of what? the user can't tell what changed)
Bad:  `Add options to increase performance by disabling unused features`
      (which options, and where does the user find them?)
Bad:  `internal: save graph as raster or svg`
      (a feature users would want to hear about, hidden from the build notes)
Bad:  `fix makefile`, `1.1.3`, `fix: bump lodash via npm audit fix`
      (build and release work shipped as build notes)

## Text users see

Every string the extension shows goes through VS Code's localization:
`vscode.l10n.t()` in TypeScript, `t()` in webview scripts, and a `%key%` in
package.json. Never show a bare English literal. Translators work in the
`vscode/` folder of stinb/sti-translations, and the sync carries translations
both ways, so a translation can be fixed in `package.nls.<lang>.json` or
`l10n/bundle.l10n.<lang>.json` here too. `l10n/README.md` explains the sync.
