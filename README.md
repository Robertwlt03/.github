<p align="center">
  <img src="assets/banner-readme.svg" alt=".github: shared files for every public repository." width="100%">
</p>

The files every public repository of [Robertwlt03](https://github.com/Robertwlt03) shares. GitHub uses them in any
repository that has no file of the same kind of its own, so each repository only adds what is really its own.

## <img src="assets/icons/contents.svg" height="33" align="absmiddle" alt="">What is in here

| File | What it does |
|---|---|
| [CONTRIBUTING.md](CONTRIBUTING.md) | How a change gets from an idea to `main` |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | How we work together |
| [SECURITY.md](SECURITY.md) | How to report a security problem privately |
| [`.github/ISSUE_TEMPLATE`](.github/ISSUE_TEMPLATE) | Forms for a bug and for an idea; a security problem is sent to SECURITY.md |
| [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) | What every pull request says |

## <img src="assets/icons/defaults.svg" height="33" align="absmiddle" alt="">How the defaults work

- A repository with its own file of a kind, such as its own `CONTRIBUTING.md`, uses its own; this one steps back.
- Issue forms and the pull request template apply only to repositories without a `.github/ISSUE_TEMPLATE` folder or
  a template of their own.
- The graphics are drawn with [markdown-graphics](https://github.com/Robertwlt03/markdown-graphics) from
  `docs/pictures`; CI checks that they match. To draw them again:

```bash
pip install git+https://github.com/Robertwlt03/markdown-graphics@v0.1.0
```

```bash
markdown-graphics pictures
```

## <img src="assets/icons/license.svg" height="33" align="absmiddle" alt="">License

[AGPL-3.0-or-later](LICENSE), Copyright (C) 2026 Robert Walter. Whoever shares a changed
version, or runs one as a service for others, publishes its source code under the same license.

<p align="center">
  <img src="assets/banner-footer.svg" alt=".github, free and open source by Robert Walter" width="480">
</p>
