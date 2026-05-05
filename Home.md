# NeuroML Lab — Server Cookbook

Welcome to the NeuroML Lab server wiki! This is the central reference for everything related to lab computing infrastructure -- accounts, storage, datasets, software, and troubleshooting.

**Server Manager:** Chaitanya Kapoor ([chkapoor@ucsd.edu](chkapoor@ucsd.edu))

---

## Quick Links

| I want to… | Go to |
|---|---|
| Get a server account | [Account Requests & Onboarding](Account-Requests-and-Onboarding) |
| Understand the filesystems | [Filesystems & Storage](Filesystems-and-Storage) |
| Store or access a dataset | [Dataset Management](Dataset-Management) |
| Check server specs & GPUs | [Server Resources & Hardware](Server-Resources-and-Hardware) |
| Set up Python / conda | [Software & Environments](Software-and-Environments) |
| Fix a common problem | [Troubleshooting & FAQs](Troubleshooting-and-FAQs) |

---

## Lab Servers at a Glance

| Hostname | GPUs | Local fast storage | NFS |
|---|---|---|---|
| `khoslalab-1.ucsd.edu` | 8 x NVIDIA A40 | 3.5T NVMe (`/scratch`) | `/mnt/cogsci` |
| `khoslalab-2.ucsd.edu` | 8 x NVIDIA A40 | 3.5T NVMe (`/scratch`) | `/mnt/cogsci` |

Both nodes share a 14T RAID array at `/data` and mount the lab NFS at `/mnt/cogsci`.

---

## Some General Rules

- **Do not store large datasets in your home directory.** Use `/data` or `/mnt/cogsci` as appropriate.
- **Do not use `/scratch` for long-term storage.** It is per-node and not backed up.
