<p align="center">
  <img src="assets/banner-contributing.svg" alt="Contributing: from an idea to a merged pull request." width="100%">
</p>

Thank you for helping. This guide applies to every repository of [Robertwlt03](https://github.com/Robertwlt03) that
has no `CONTRIBUTING.md` of its own. Each repository's README says in **Contribute** how to set it up and which
commands run its checks; its `CLAUDE.md` holds the same rules for working with Claude.

## <img src="assets/icons/steps.svg" height="33" align="absmiddle" alt="">The way of a change

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pictures/contributing-flow-dark.svg">
  <img src="assets/pictures/contributing-flow-light.svg" alt="1 Issue: for anything bigger than a small fix, agree on the idea first. 2 Branch: from main, named after the kind of change. 3 Commits: small steps in Conventional Commits. 4 Pull request: CI green, then it is squashed into main." width="100%">
</picture>

1. **Issue first** for anything bigger than a typo or a small fix, so nobody builds something that is not wanted.
2. **A branch from `main`**, named after the kind of change: `feat/short-topic`, `fix/short-topic`, `docs/…`.
3. **Commits** in [Conventional Commits](https://www.conventionalcommits.org): a kind, maybe a part in brackets,
   then what changed, such as `fix(banner): keep the footer when a banner exists`.
4. **A pull request** that fills in the template. It is merged as one squashed commit once CI is green.

## <img src="assets/icons/rules.svg" height="33" align="absmiddle" alt="">What every change keeps

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pictures/contributing-rules-dark.svg">
  <img src="assets/pictures/contributing-rules-light.svg" alt="English: code, comments, docs and commits in American English. Checked: the repository's checks pass, and new logic comes with a test. Lean: no new dependency without a reason the pull request names. Noted: anything a user notices gets a line in CHANGELOG.md." width="100%">
</picture>

- Run the repository's checks before you push; the pull request's CI runs the same ones.
- A visible change shows before and after in the pull request, in light and dark mode if the project has both.
- Never commit passwords, tokens or private data, not even in a test.

## <img src="assets/icons/issues.svg" height="33" align="absmiddle" alt="">Bugs and ideas

Open an issue with the form for a bug or for an idea. A security problem never goes into an issue; see
[SECURITY.md](SECURITY.md).

## <img src="assets/icons/community.svg" height="33" align="absmiddle" alt="">How we treat each other

Kindly and patiently, as the [code of conduct](CODE_OF_CONDUCT.md) describes.

<p align="center">
  <img src="assets/banner-footer.svg" alt=".github, free and open source by Robert Walter" width="480">
</p>
