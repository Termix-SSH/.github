# Governance

Termix is run by a small team. This file says who decides what, who does which job, and how the project keeps going if someone is away. It covers every repo in the [Termix-SSH](https://github.com/Termix-SSH) organization.

## Roles

| Role            | Who                                                                                | What they do                                                                                                                                                                                                         |
| --------------- | ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Lead maintainer | [LukeGus](https://github.com/LukeGus) (Luke Gustafson)                             | Sets direction, has the final say, reviews and merges changes, cuts releases, handles security reports, holds the offline root signing keys.                                                                         |
| Maintainers     | [ZacharyZcR](https://github.com/ZacharyZcR), [Xenthys](https://github.com/Xenthys) | Review and merge pull requests, triage issues and security reports, approve release runs (the `release` environment). ZacharyZcR is admin on the main repos and takes over releases and signing if the lead is away. |
| Contributors    | Anyone                                                                             | Open issues and pull requests, write community plugins, translate, help others on Discord.                                                                                                                           |
| Bots            | Termix CI (GitHub App), Dependabot, the Triage Bot                                 | Push release commits, keep dependencies current, label and review. They act only through workflows the maintainers control.                                                                                          |

## Who has access

| Who        | What they can reach                                                                                   |
| ---------- | ----------------------------------------------------------------------------------------------------- |
| LukeGus    | Owner of the GitHub organization. Every repo and setting, CI secrets, release environments, signing   |
|            | keys, domains, app store accounts, the package and image registries                                   |
| ZacharyZcR | Admin on the Termix, Mobile, Docs, Termix-Registry and .github repos, approves release runs, one      |
|            | offline root signing key                                                                              |
| Xenthys    | Write access to Termix                                                                                |
| P3RF3CTION | Maintain access to the private Discord support bot repo                                               |
| Bots       | Termix CI (GitHub App) pushes release commits, Dependabot opens updates, the Triage Bot labels issues |

Access is given by name, never by default. Everyone in the organization needs two factor sign in, and new members get
no access to any repo until the lead gives it.

Before anyone gets write or admin access, a secret or a signing key, the lead looks at their past work with the
project, checks the account is theirs and uses two factor sign in, talks with the other maintainers, and gives the
least access that does the job. Access is removed when it is no longer used.

## Repositories

| Repo                                                                           | What it is                                              | Status  |
| ------------------------------------------------------------------------------ | ------------------------------------------------------- | ------- |
| [Termix](https://github.com/Termix-SSH/Termix)                                 | Server, web app, desktop app, plugin SDK                | Active  |
| [Mobile](https://github.com/Termix-SSH/Mobile)                                 | iOS and Android app                                     | Active  |
| [Docs](https://github.com/Termix-SSH/Docs)                                     | docs.termix.site                                        | Active  |
| [Termix-Registry](https://github.com/Termix-SSH/Termix-Registry)               | Plugin index, signing keys, shared release workflows    | Active  |
| [Termix-Plugin-Template](https://github.com/Termix-SSH/Termix-Plugin-Template) | Starting point for community plugins                    | Active  |
| [Demo](https://github.com/Termix-SSH/Demo)                                     | demo.termix.site                                        | Active  |
| [.github](https://github.com/Termix-SSH/.github)                               | Organization files: security, governance, support       | Active  |
| [Test-Matrix](https://github.com/Termix-SSH/Test-Matrix)                       | SSH targets the test lab connects to                    | Active  |
| Triage-Bot, Discord-Bot, Lab, Videos                                           | Private tools for running the project, not in a release | Private |
| [CLI](https://github.com/Termix-SSH/CLI)                                       | The old command line tool                               | Retired |
| `Plugin-*`                                                                     | Old official plugins                                    | Retired |

## Secrets

Secrets are never in a repo. CI secrets live in GitHub environments limited to set branches, release secrets sit behind
an approval, and the root signing keys stay offline. Secret scanning and push protection are on for every public repo.
The full policy is in the [dependency and secrets docs](https://docs.termix.site/security/project-secrets).

Tasks the roles must do:

- Answer security reports within the times in [SECURITY.md](SECURITY.md).
- Make sure every change to `main` or a `dev-*` branch goes through a pull request with checks, or is a signed commit by the lead.
- Approve each release run before it signs anything.
- Follow and enforce the [Code of Conduct](CODE_OF_CONDUCT.md).

## What Termix is for

Termix has one goal: connect to and manage your servers from web, desktop and phone.

Since 27.1.0 there are no official plugins. The main features that used to be plugins are built into Termix, and the rest are no longer maintained. Their repos are archived, never deleted, and they stay installable. One is pulled from the registry only for a serious security hole. A community developer can take one over through the registry.

## How decisions are made

Most decisions happen in the open, in issues and pull requests. A maintainer can merge a change once its checks pass. When people disagree, the lead maintainer makes the call and says why.

Bigger changes get a public issue first: removing something people use, changing what plugins can rely on (which needs 6 months notice, except for security fixes), the security policy or the signing keys.

## If someone is away

The project must keep going if any one person can't continue.

- Maintainers can create and close issues and review and merge changes in every repo.
- ZacharyZcR is admin on the core, registry, docs and mobile repos and approves release runs, so they can cut releases if the lead maintainer is gone. The lead maintainer has arranged private access for ZacharyZcR to one of the offline root signing keys, so plugin and release signing can continue.
- The domains, the GitHub organization and the app store accounts are covered by the same private arrangement.

If the lead maintainer stops answering for 30 days, the maintainers decide together who leads.

## Becoming a maintainer

Contributors who have made good changes and reviews over a few months can be invited by the lead maintainer, after talking with the other maintainers. Maintainers who step back keep their credit and lose their access.

## Changing this file

Changes to this file go through a pull request and need the lead maintainer's approval.
