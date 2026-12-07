# Working in the LemcheNET organisation

Instructions for Claude Code (and other coding agents) working in any repository of the
[LemcheNET](https://github.com/LemcheNET) organisation. A repository's own `CLAUDE.md`,
`CONTRIBUTING.md` and `SECURITY.md` take precedence over this file where they are more specific.

Claude Code does not read this file from GitHub. It applies when the repositories are cloned side
by side and `CLAUDE.md` in their parent folder points here (see [Local setup](#local-setup)).

## The organisation

Open-source tools and infrastructure experiments by Valdemar Lemche, the only maintainer. Most
products are Linux desktop tools for KDE Plasma on Kubuntu, packaged as `.deb` and shipped through
one signed apt repository. `profile/README.md` in this repository is the authoritative list of
projects and which ones are archived.

| Repository | Role |
| :-- | :-- |
| `msol`, `mic-indicator`, `clauds-kde`, `git-ai`, `git-dco` | Active products, each with a `.deb` in the apt repository |
| `products.lemche.net` | Source of products.lemche.net and the LemcheNET apt repository (`apt/`) |
| `lemchenet.github.io` | Generated output of `products.lemche.net`, force-pushed by its Pages workflow. Never edit it |
| `lemche.net` | The personal site, lemche.net |
| `branding` | Logo, colours and type. The source for every logo copy elsewhere |
| `.github` | This file, and the organisation profile |
| `ansible-filters-ldif`, `docker-simplesamlphp`, `architecture` | Infrastructure and identity tools, maintained occasionally |
| `bash-completion-imcl`, `NPP-Docker`, `copilotdemo`, `template-wot-mods` | Archive. Change only when asked |

Related work lives in other organisations: Sovereign-AI-Workstation, HamsterProjekt, LinuxHello.
Their rules are their own.

## How changes reach `main`

`main` is protected in every product repository. Nothing is pushed to it directly.

1. Branch from an up-to-date `main`.
2. Commit with a DCO sign-off, signed: `git commit -s`. GitHub must show the commit as
   **Verified**. Never use `--no-verify`, never disable signing, never forge a `Signed-off-by:`.
3. End the commit message with the AI attribution trailer, for example
   `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`. The sign-off is the human's
   certification that they reviewed the change; the trailer says an agent wrote it.
4. Run the repository's checks locally before pushing (usually `make test`).
5. Open a pull request to `main`. Do not merge it yourself, and do not enable auto-merge, unless
   asked.

Branch rules on product repositories require: signed commits, a linear history (squash or rebase,
no merge commits), resolved conversations, and passing required checks. Missing sign-off on a
branch: `git rebase --signoff origin/main && git push --force-with-lease`. Commits by a bot or an
agent that cannot sign off are certified by the maintainer with
[`git dco <pr>`](https://github.com/LemcheNET/git-dco).

### Commit messages

- Imperative subject, sentence case, no trailing full stop, about 72 characters at most:
  `Download the keyring package to /tmp in the install steps`.
- Follow the repository's own history. `clauds-kde` uses Conventional Commit prefixes
  (`docs:`, `ci:`, `feat!:`); the others use plain subjects. Dependabot uses `ci`.
- The body explains why, not what the diff already shows.

## The product repository baseline

New product repositories copy this from `git-dco` or `git-ai`, the most complete examples.

| File | Content |
| :-- | :-- |
| `README.md` | What it does, Install (from the apt repository), Usage, a **Status** section, Licence |
| `CONTRIBUTING.md` | Set-up, local checks, the required checks table, releasing |
| `SECURITY.md` | Private vulnerability reporting, supported versions, how to verify a release |
| `LICENSE` | MIT, `Copyright (c) <year> LemcheNET` |
| `VERSION` | The version the next release gets |
| `Makefile` | At least `help`, `test`, `install`, `uninstall`, `deb` |
| `packaging/` | The nfpm configuration for the `.deb` |
| `sonar-project.properties` | Organisation `lemchenet`, project key `LemcheNET_<repo>`, `sonar.qualitygate.wait=true` |
| `site/` | The product page, served at `https://products.lemche.net/<repo>/` |
| `.github/dependabot.yml` | Weekly, grouped GitHub Actions updates, prefix `ci` |

Workflows: `dco`, `test`, `codeql`, `dependency-review`, `scorecard`, `sonarcloud`, `release`, and
`pages` when the repository has a `site/`.

### The Status section

The README's **Status** section says what was tested, how and when, and marks what was not tested
as untested. Update it in the same pull request as the change. Never claim a test you did not run.

## Workflows

- Pin every action to a full commit SHA with its version in a comment:
  `uses: actions/checkout@<sha> # v7.0.1`. Unpinned actions are refused.
- Set `permissions` at job level, to the least the job needs. Workflow tokens are read-only;
  only the job that publishes a release may write, and it runs only pinned actions and `gh`.
- A tool a workflow downloads is pinned to a version and checked against its sha256.
- SonarQube Cloud runs from GitHub Actions, not automatic analysis. The job skips Dependabot pull
  requests, which have no access to `SONAR_TOKEN` (as in `git-dco` and `mic-indicator`).

## Releases and the apt repository

- A release starts by raising `VERSION` in a pull request. When it reaches `main`, the `Release`
  workflow builds the `.deb`, attests its build provenance, creates the immutable release
  `v<VERSION>` with `SHA256SUMS`, and dispatches `apt-release` to
  `LemcheNET/products.lemche.net`. Release tags cannot be moved or deleted.
- Releases come only from CI, never from a laptop.
- The apt repository is built in `products.lemche.net/apt/`. To add a product, add a line to
  `apt/products.conf` and give its release workflow the dispatch step. Keyring changes raise
  `apt/keyring/VERSION`.
- The apt signing key (`421F 29A6 EE6F EFAE CF33  830D AE48 48F6 C2CB 503A`) and the secrets
  `APT_SIGNING_KEY` and `LEMCHENET_APT_DISPATCH_TOKEN` are the maintainer's. Never generate,
  rotate, read or print them.
- Install instructions download the keyring package to `/tmp` before `apt install`.

## Websites and branding

- Edit products.lemche.net in `products.lemche.net/site/`, and a product page in that product's
  `site/`. Never in `lemchenet.github.io`.
- Logos, favicons and colours come from `branding`. Copies elsewhere (such as `profile/` here)
  are changed in `branding` first, then copied. Pages use `tokens/tokens.css` and the system font
  stack; no web fonts, no trackers, no third-party scripts.
- The amber "customer" colour is used for one thing per picture, never as decoration.

## Writing

- British English: organisation, licence (noun), colour, behaviour.
- Plain and direct. No marketing words, no filler. Say what a thing does, then why.
- Tables for reference material, short paragraphs for explanations.

## Safety rules for agents

- No secrets, tokens, real account names, email addresses, ids or session files in code, tests,
  documentation or screenshots. Use obvious placeholders.
- No telemetry and no new network hosts without an issue that agrees to it first.
- Tests never call GitHub or other live services, and never touch the user's real configuration,
  clones or accounts. Use fakes, local bare repositories and throwaway keys.
- No new runtime dependency without an issue first: each one becomes a `Depends:` of the `.deb`.
- A security fix is not discussed in a public issue or pull request before the advisory.

### Ask before you do any of these

They are breaking, irreversible or outward-facing:

- changing rulesets, branch protection, required checks, repository settings or secrets;
- raising `VERSION` (it publishes a release), creating or deleting tags or releases;
- force-pushing to `main`, rewriting published history, deleting branches other than your own;
- merging a pull request, archiving or renaming a repository;
- anything touching the apt signing key or the keyring package.

Changes that are both non-breaking and reversible (a branch, a commit, a draft pull request,
documentation) do not need approval: do them, then report what you did and how to undo it.

## Local setup

The maintainer clones every repository side by side under one folder:

```text
~/projects/LemcheNET/
├── CLAUDE.md -> .github/CLAUDE.md
├── .github/
├── msol/
└── …
```

The symbolic link makes Claude Code load this file in every repository below that folder. To set
it up in a fresh checkout:

```bash
ln -s .github/CLAUDE.md ~/projects/LemcheNET/CLAUDE.md
```
