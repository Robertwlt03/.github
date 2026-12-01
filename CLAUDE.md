<p align="center">
  <img src="assets/banner-claude.svg" alt="Working notes: how Claude works in .github." width="100%">
</p>

## Toolchain

- Markdown and YAML only; the graphics come from markdown-graphics (pinned to a tag in CI and the README).

## Commands

- All checks, as CI runs them: `check-pipeline` (check-pipeline.toml)
- Redraw the pictures: `markdown-graphics pictures`, in the root
- A banner or icon: `markdown-graphics banner …` / `markdown-graphics icon <name> <color> <glyph>`

## Hard rules

- Everything here applies to every repository without its own file: no text may name one project.
- Issue forms and the pull request template are copied into other repositories' issues, so they hold
  no images and no relative links.
- A security problem never goes into an issue; SECURITY.md and the issue config say where it goes.
- Every picture's words go into its alt text.

## Where things go

- Community files: the root (`CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`)
- Issue forms and the pull request template: `.github/`
- Pictures: `docs/pictures/*.json` → `assets/pictures/`; banners and icons in `assets/`

## Before every commit

Redraw the pictures if a description changed, and look at each changed file on GitHub's preview.

## Git

- English everywhere; commit messages follow Conventional Commits (`feat:`, `fix:`, `docs:` …).
- Work on a branch and merge into `main` through a pull request with green CI.

<p align="center">
  <img src="assets/banner-claude-footer.svg" alt=".github, built with Claude Code" width="480">
</p>
