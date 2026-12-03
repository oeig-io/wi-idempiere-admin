---
name: idempiere-tenant-repo-tool
description: Create or grow your tenant's private wi-idempiere-<tenant> repo — the companion to this public repo that holds what its skills leave out, namely production access, your vocabulary, how your people operate iDempiere, and -tenant- overrides of the skills here. Use when a skill here says to source the loader from idempiere-production-access-tool and you do not have it yet, when setting up iDempiere work instructions for a new tenant, or when your tenant performs an admin task differently than a skill here describes.
compatibility: opencode
metadata:
  type: tool
  original_file: idempiere-tenant-repo-tool.md
  category: setup
  scope: idempiere
---

# iDempiere Tenant Repo Tool

The purpose of this tool is to help you create and grow `wi-idempiere-<tenant>`, the private repo that holds your tenant's iDempiere work instructions.

This is important because this repo is public and holds only patterns: no host, no account name, no secret path, and no tenant's way of working. Your tenant still needs all of those, so they live in one private repo whose skills sit beside the skills here and, where you choose, override them.

## TOC

- [Create the Repo](#create-the-repo)
- [What It Holds](#what-it-holds)
- [Overrides](#overrides)
- [What It Does Not Hold](#what-it-does-not-hold)

## Create the Repo

1. [ ] Create a **private** repo named `wi-idempiere-<tenant>`, where `<tenant>` is your tenant's short name in lowercase with dashes (for example, `wi-idempiere-acme`). Use `github-repo-management-tool` (`wi-github`) for how.
2. [ ] Add a `README.md` that says the repo is private because it holds your production access details and your way of working.
3. [ ] Add the `idempiere-production-access-tool` skill described below.

## What It Holds

| Kind | What it is | Name |
|------|------------|------|
| Access (required) | The production API address and the accounts that sign in | Fixed: `idempiere-production-access-tool` |
| Vocabulary | Your business terms mapped to iDempiere tables and columns | Fixed: `idempiere-terminology-tool` |
| Operations | How your people get work done in iDempiere, such as assigning an invoice header or line to a project | Your choice, usually a `-task` (for example, `idempiere-ap-invoice-project-task`) |
| Overrides | Your standard for work a skill here already covers | `<base-name>-tenant-tool` (see [Overrides](#overrides)) |

The skills in this repo look up the fixed names, so don't rename them. Operations tasks combine the tools here with your rules. Name the tools a task uses rather than restating them. Set `metadata.scope: idempiere` on every skill so it groups with this repo's skills.

`idempiere-production-access-tool` is a directory skill with a loader at `env-var/idempiere-api-load-env.sh`. When sourced, the loader exports:

| Variable | What it is |
|----------|------------|
| `IDEMPIERE_API_URL` | The production REST API base URL |
| `IDEMPIERE_SYSTEM_USER` / `IDEMPIERE_SYSTEM_PASSWORD` | The system account |
| `IDEMPIERE_ADMIN_USER` / `IDEMPIERE_ADMIN_PASSWORD` | The tenant (client) admin account |

The loader holds vault paths, never values. `load-env-file-tool` (`wi-secrets`) owns how to write it.

## Overrides

The purpose of an override is to apply your tenant's standard where it differs from, or is stricter than, a skill in this repo. Examples include how you write Groovy scripts or which entity type your custom objects use.

**Name.** To override `idempiere-X-tool`, publish `idempiere-X-tenant-tool`. To override a task, publish `idempiere-X-tenant-task`. The literal word `tenant` lets any skill refer to an override without knowing your tenant's name, and it puts the pair side by side in the skill index.

**Mode.** You choose how much an override changes, and the override must say which mode it uses:

- **Extends:** the base skill still applies, and the override states only what it changes.
- **Replaces:** the override stands alone, and the base skill does not apply.

**Description.** A model always sees a skill's description, so the description must lead with how the override relates to its base skill:

```
<Replaces|Extends> <base-skill> for this tenant — load it whenever <base-skill> applies; where they differ, this skill wins. <What is different, in one sentence.>
```

**Opening.** The body opens with the same statement, followed by one instruction for the mode: "Read the base skill first, then apply the changes below" (Extends), or "Do not follow the base skill" (Replaces).

When an override would help every tenant, file an issue against this repo (`github-issue-tool`, `wi-github`) and retire the override once the change lands here.

> ⚠️ **Warning** - The names of the skills here are part of the override contract. Renaming one silently breaks every override of it, and this public repo cannot see those private overrides. Announce a rename before making it.

## What It Does Not Hold

| Content | Where it goes instead |
|---------|-----------------------|
| Patterns every tenant can use | This repo |
| Secret values | OpenBao (your repo holds vault paths only) |
| Deploy scripts and code | Your tenant's deploy repo |

> ⚠️ **Warning** - Skill names must be unique across a workspace, so a workspace can deploy only one `wi-idempiere-<tenant>` repo at a time.

Tags: #idempiere #tenant #setup #override
