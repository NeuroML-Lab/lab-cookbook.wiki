# Khosla Lab — Server Cookbook 

Welcome! This wiki is meant to be an informal reference for everything compute-related in the NeuroML Lab -- getting set up, finding datasets, running experiments, and fixing things when they go sideways.

If something's missing or outdated, feel free to flag it. And if you're stuck on anything, just reach out directly.

**Server Manager:** Chaitanya Kapoor -- [chkapoor@ucsd.edu](mailto:chkapoor@ucsd.edu)  
**Nodes:** `khoslalab-1.ucsd.edu` (direct SSH) · `ssrde.ucsd.edu` (Slurm cluster)
**GPUs:** 8x NVIDIA A40 per node (16 total)

---

## Quick links

| Section | What's in it |
|---|---|
| [Account Requests & Onboarding](Account-Requests-and-Onboarding) | How to get access, SSH setup, new member checklist |
| [Server Resources & Hardware](Server-Resources-and-Hardware) | Node specs, GPU info, how to check availability |
| [Filesystems & Storage](Filesystems-and-Storage) | Mount points, where to put what, quotas |
| [SSRDE Cluster & Slurm](SSRDE-Cluster-and-Slurm) | Job submission, GPU requests, job arrays, cluster storage |
| [Dataset Management](Dataset-Management) | Naming conventions, permissions, archival policy |
| [Software & Environments](Software-and-Environments) | Conda/uv setup, git + GitHub proxy, Jupyter |
| [Troubleshooting & FAQs](Troubleshooting-and-FAQs) | Common errors, SSH issues, disk/GPU problems |

---

## A few ground rules

These keep things running smoothly for everyone -- please read before your first session:

- **Don't store datasets or model weights in your home directory.** Use `/mnt/cogsci` for shared data and `/data` for your own work.
- **Don't hoard GPUs.** Check `nvidia-smi` before launching and release resources when you're not actively training.
- **Never `sudo pip install`.** Always activate a conda or uv environment first.
- **When in doubt, ask.** Email [chkapoor@ucsd.edu](mailto:chkapoor@ucsd.edu) -- it's much faster than debugging alone.

---
