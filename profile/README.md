<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LemcheNET/.github/main/profile/lemchenet-lockup-dark.svg">
    <img src="https://raw.githubusercontent.com/LemcheNET/.github/main/profile/lemchenet-lockup.svg" alt="Lemche.NET" height="56">
  </picture>
</p>

Open-source tools and infrastructure experiments by [Valdemar Lemche](https://lemche.net). Most of them started as a problem on my own desk that nobody else had bothered to solve, or had solved in a way I could not live with.

## Linux desktop

| Project | What it does |
| :-- | :-- |
| [msol](https://github.com/LemcheNET/msol) | Microsoft 365 web apps as separate windows on KDE Plasma, sharing one sign-in |
| [mic-indicator](https://github.com/LemcheNET/mic-indicator) | A Plasma 6 panel widget that shows whether the microphone is muted, live, or in use |
| [light-dark-switch](https://github.com/LemcheNET/light-dark-switch) | A Plasma 6 panel widget that switches the desktop between light and dark, open GTK and Electron apps included |
| [clauds-kde](https://github.com/LemcheNET/clauds-kde) | Switches the Claude desktop app between accounts from the system tray |

Related projects live in their own organisations: [HamsterProjekt](https://github.com/HamsterProjekt), a revival of the Hamster time tracker, and [Linux Hello](https://github.com/LinuxHello), passkeys for the Linux desktop.

## Git tools

| Project | What it does |
| :-- | :-- |
| [git-ai](https://github.com/LemcheNET/git-ai) | `git ai` drafts a commit message for the staged changes with a local model; cloud models only if you allow it |
| [git-dco](https://github.com/LemcheNET/git-dco) | `git dco` certifies pull requests opened by an agent or a bot: your DCO sign-off, signed with your key |

Everything above is described at [products.lemche.net](https://products.lemche.net). msol, mic-indicator, light-dark-switch, clauds-kde, git-ai and git-dco install from one signed [apt repository](https://products.lemche.net/#apt) (Debian, Ubuntu, Kubuntu, KDE neon).

## Architecture

The [Sovereign AI Workstation](https://github.com/Sovereign-AI-Workstation) has its own organisation: a bare-metal AI workstation that keeps private work local and uses cloud models on purpose, documented as if it were an enterprise. Start with the [public reference repository](https://github.com/Sovereign-AI-Workstation/sovereign-ai-workstation).

## Infrastructure and identity

| Project | What it does |
| :-- | :-- |
| [ansible-filters-ldif](https://github.com/LemcheNET-Ansible/ansible-filters-ldif) | Ansible filters to read and write LDIF |
| [docker-simplesamlphp](https://github.com/LemcheNET/docker-simplesamlphp) | A SimpleSAMLphp image for testing federated sign-on |
| [mkcert](https://github.com/LemcheNET/mkcert) | Generates scripts to create and manage certificates and keys |

## The archive

Older tools, kept for the record. Some of them predate the word DevOps.

[sluwlu](https://github.com/LemcheNET/sluwlu) aligns local users and groups with LDAP · [fwfallover](https://github.com/LemcheNET/fwfallover) makes two firewalls fail over across a serial cable · [bash-completion-imcl](https://github.com/LemcheNET/bash-completion-imcl) completes IBM Installation Manager commands · [NPP-Docker](https://github.com/LemcheNET/NPP-Docker) adds Dockerfile highlighting to Notepad++ · [copilotdemo](https://github.com/LemcheNET/copilotdemo) walks new users through GitHub Copilot

---

[lemche.net](https://lemche.net) · [products.lemche.net](https://products.lemche.net) · [Blog](https://valdemar.lemche.net)
