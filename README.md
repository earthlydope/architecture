# Architecture

Cloud and data-platform architecture skills for Claude, kept side by side. Each skill is its own repository and is linked here as a git submodule, so each keeps its own history and visibility.

| Folder | Repository | Visibility | Covers |
|---|---|---|---|
| `azure-architecture/` | [earthlydope/azure-architecture-skill](https://github.com/earthlydope/azure-architecture-skill) | public | Azure and Microsoft Fabric architectures |
| `aws-architecture/` | [earthlydope/aws-architecture-skill](https://github.com/earthlydope/aws-architecture-skill) | private | AWS architectures (icons release 31 Jul 2026, research 9 Dec 2026) |
| `databricks-architecture/` | [earthlydope/databricks-architecture-skill](https://github.com/earthlydope/databricks-architecture-skill) | private | Databricks architectures on AWS, Azure or GCP (research 9 Dec 2026; no Databricks artwork bundled) |

Clone with both skills:

```bash
gh repo clone earthlydope/architecture -- --recurse-submodules
```

Update both to their latest commits:

```bash
git submodule update --remote --merge
```

This repository holds only the links and this README. The AWS repository contains AWS Architecture Icons, which are AWS Marks: keep it private (see `aws-architecture/references/icons.md`). The Databricks skill reads cloud icons from the sibling `aws-architecture` and `azure-architecture` folders (`databricks-architecture/scripts/icon_packs.py`), so clone with submodules.
