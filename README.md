# iDempiere Enhancement

The purpose of this repo is to hold the work instructions for planning and executing iDempiere changes — configuring a tenant through the Application Dictionary, writing the Groovy and SQL artifacts that carry a change, and moving that change between environments.

It matters because iDempiere is unforgiving about *where* a rule belongs: one requirement can be a callout, a model validator, or a process, and choosing wrong is expensive to undo. This README routes a need to the instruction that owns it; the skills themselves hold the detail.

## Discovering

The rest of this repo is self-describing — ask it rather than reading a list here:

```bash
ls *-tool.md                            # what tools this repo holds
rg -N '^description:' *-tool.md         # what each one is for
rg -l 'AD_InfoWindow' *-tool.md         # which tool covers a given AD table
```

## Credentials

REST API account credentials are not in this repo, and neither is the production address. Both live in a private skill — `idempiere-production-access-tool`, in your tenant's private `wi-idempiere-<your-tenant>` repo — whose loader reads them at source time, so the values never live in a repo. The `idempiere-rest-api-tool` skill owns authentication; the other skills that call the API point at it.

## Related Documentation

- Standards for these documents: `../wi-base/WORK_INSTRUCTIONS.md`
- Host-level Incus infrastructure (storage pools, networks, profiles): `wi-incus`
- Tenant-specific iDempiere vocabulary and production database access: `wi-idempiere-<your-tenant>`

Tags: #idempiere #application-dictionary #groovy #deploy
