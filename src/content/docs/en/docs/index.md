---
title: enbu documentation
description: Get started with end-to-end encrypted .env and file sharing.
---

enbu is an end-to-end encrypted `.env` manager.
It shares the `.env` and any other file your team needs, such as certificates and config files, encrypted for each team member's device, and stores only ciphertext in your storage: GitHub Container Registry (GHCR), another OCI registry, or S3-compatible object storage.
You do not need Git, and the desktop app walks you through every step.

## Install enbu Desktop

Download the installer for your platform from the [enbu website](/en/#download) or [GitHub Releases](https://github.com/enbu-net/enbu/releases/latest).
If you have not used a terminal before, start here.

## Install the CLI

**macOS / Linux**

```sh
curl -fsSL https://enbu.net/install.sh | sh
```

**Windows (PowerShell)**

```powershell
irm https://enbu.net/install.ps1 | iex
```

Or install with Go:

```sh
go install github.com/enbu-net/enbu@latest
```

## Create a workspace

A workspace holds your team's files and members.
Only one person creates it; everyone else [joins with an invite code](#add-a-team-member).

In the desktop app, sign in to GitHub, open your project folder and choose **Or create a new workspace**.
With the CLI, run this in your project folder:

```shell
enbu auth login
enbu init
```

`auth login` shows a code to enter in your browser, so it works over SSH too.
enbu stores the workspace on GHCR: beside the repository when the folder is a GitHub repository, otherwise under your account, named after the folder.

GHCR creates the package private to you. Teammates leave their join request in the package, so they need write access to it: open the package's settings on GitHub, connect the repository and turn on "Inherit access from repository", or add them to the package. `init` prints this reminder, and a teammate without access is told which package to ask you about.

Anywhere else, name the storage with `--storage`. Other OCI registries use your Docker credentials, and S3 uses the AWS SDK's default credential chain; options go in the URL:

```shell
enbu init --storage oci://registry.example.com/team/secrets
enbu init --storage "s3://your-bucket/team/workspace?region=ap-northeast-1"
```

`enbu init` writes `enbu.toml`, which only says where the workspace is and holds no secret. The first device becomes the workspace admin.

## Share files

Every file works the same way, the `.env` as much as a certificate:

```shell
enbu add .env certs/server.pem   # start sharing these files
enbu status                      # which files changed here or in the environment
enbu push                        # send what you changed (shows the list first)
enbu pull                        # save the environment's files in this folder
enbu rm certs/server.pem         # stop sharing it; your copy stays
```

In the desktop app, the **Files** screen has the same actions.
When someone else changed the same file since your last pull, `push` merges the two: a `.env` by variable, any other text file by line.
A change that does not merge sends nothing and names the file: keep a copy of your change, run `enbu pull --replace`, apply your change again and push, or run `enbu push --force` to send your version over theirs.

A pull saves each file readable only by you and adds it to `.gitignore`.
It asks before saving at a path this computer has not used yet, never writes into places such as `.git` or `.vscode`, and never replaces a file you changed without `--replace`.

To use the secrets without writing them to disk, run a command through enbu:

```shell
enbu run -- npm start
```

## Environments

A workspace can have environments such as `dev` and `prod`, each with its own files:

```shell
enbu switch -c prod   # create prod and switch to it
enbu switch -l        # list environments
enbu pull --env dev   # use another environment once
```

The environment's own `.env` is `.env` for `default` and `.env.NAME` otherwise.

## Add a team member

1. An admin runs `enbu member invite` (or chooses **Invite** on the desktop app's Members screen) and sends the code by chat or email. The code holds no secret.
2. The new member runs `enbu join CODE` in any folder (or pastes the code in the desktop app). On GHCR, enbu signs them in to GitHub first.
3. enbu shows the device's fingerprint. The member sends it to the admin over another channel.
4. The admin runs `enbu member approve` (or uses the approval list on the Members screen) and approves once the fingerprint matches.
5. `enbu join` waits for the approval, and then the member runs `enbu pull`.

The private key remains on the device, in TPM 2.0 or the Secure Enclave when available, otherwise in the operating system's secure storage.

## Who can read and write

By default every member reads and writes every environment, and an admin manages members.
To keep an environment such as `prod` to a few people, restrict it and give those people a role on it:

```shell
enbu switch --restrict prod          # only prod's viewers and editors read it
enbu member role editor --env prod   # pick a member who may read and change prod
enbu member role viewer --env prod   # pick a member who may only read prod
```

| Role | What it allows |
| --- | --- |
| `admin` | Approve and remove members, give and take roles, restrict environments, change the policy. It reads nothing by itself |
| `member` | Read and write every environment that is not restricted |
| `viewer` (per environment) | Read that environment |
| `editor` (per environment) | Read and write that environment |

The rules are enforced with keys: each environment has its own key, wrapped only for the devices that may read it, and only a device that can already read an environment can let someone else read it.
Someone who may not read an environment does not see its name, only how many are hidden.
The rules come from a [Rego](https://www.openpolicyagent.org/docs/policy-language) policy you can inspect with `enbu policy show` and change with `enbu policy set`.

Removing a member or taking access away replaces the keys, but cannot make a device forget what it already read.
`enbu history exposed --env NAME` (or the desktop app's History tab) lists those values; change them where they come from.
