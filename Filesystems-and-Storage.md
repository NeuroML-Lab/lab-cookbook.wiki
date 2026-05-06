# Filesystems & Storage

The lab has four storage locations across the two nodes — each with a different speed, size, and purpose. Getting this right from the start makes life a lot easier, so it's worth spending 5 minutes here before you start writing data anywhere.

---

## Storage overview

| Mount | Type | Size | Speed | Shared across nodes? | Use for |
|---|---|---|---|---|---|
| `/home/<user>` | ext4 RAID | ~438 GiB total (OS disk) | Medium | Yes | Dotfiles, conda envs, small configs |
| `/data` | ext4 NVMe RAID | 14 TiB | Fast | No (per-node) | Your code repos, training runs, checkpoints |
| `/scratch` | ext4 NVMe | 3.5 TiB | Very fast | No (per-node) | Temporary files during a job |
| `/mnt/cogsci` | NFS | 65 TiB | Slower | Yes | All shared datasets, common model weights, archival |

---

## Where to put what

### `/home/<username>` — your home directory
- Conda/uv environments, dotfiles (`.bashrc`, `.ssh`), small scripts
- **Don't** store datasets, checkpoints, or anything large here
- Try to stay under **50 GB** -- this is the OS disk and it's shared by everyone

### `/data` — your fast working storage
This is your main workspace. It's backed by NVMe drives in a RAID array, so it's fast and suitable for I/O-intensive training.

- **Clone your git repositories here**
- **Write training checkpoints and logs here**
- Intermediate outputs, eval results, per-experiment artifacts

Get started with:

```bash
mkdir -p /data/projects/$USER
```

Suggested layout:

```
/data/
└── <username>/
    ├── my-project/
    │   ├── checkpoints/
    │   ├── logs/
    │   └── results/
    └── another-project/
```

> There are no hard quotas right now, but please be considerate. If you're sitting on more than ~2 TiB in `/data`, please let me know.

### `/scratch` — per-node scratch space
- Fast local NVMe -- ideal for temporary files your job generates on the fly (cached batches, preprocessed shards, etc.)
- **Not shared across nodes** -- `/scratch` on `khoslalab-1` is completely separate from `khoslalab-2`
- Not persistent -- it won't be auto-cleared, but **don't rely on it** across sessions. Clean up when your job finishes.

### `/mnt/cogsci` — shared NFS storage
This is where **all shared datasets and common model weights** live. If multiple people in the lab might use it, it belongs here rather than sitting in someone's personal folder on `/data`.

- Datasets: ImageNet, COCO, NSD, fMRI data, any large public datasets
- Pretrained model weights: HuggingFace checkpoints, timm models, etc.
- Completed project archives

> **This volume is currently at 99% capacity.** 

NFS has higher latency than local disk, so **don't train directly from `/mnt/cogsci`** on large jobs — stage to `/scratch` first (see below).

Suggested layout:

```
/mnt/cogsci/
├── datasets/
│   ├── imagenet-1k/
│   ├── coco-2017/
│   └── <dataset-name>/
├── model-weights/
│   ├── huggingface/
│   ├── timm/
│   └── <model-family>/
└── archives/
    └── <username>/
```

---

## Using shared model weights (HuggingFace)

Point your HuggingFace cache at the shared location so weights are downloaded once and reused by everyone instead of being re-downloaded per user:

```bash
# Add these to your ~/.bashrc
export HF_HOME=/mnt/cogsci/model-weights/huggingface
export TRANSFORMERS_CACHE=/mnt/cogsci/model-weights/huggingface
```

After sourcing your `.bashrc`, `from_pretrained(...)` calls will use the shared cache automatically.

> **Before downloading anything large**, check `/mnt/cogsci/model-weights/` first -- it might already be there! 

---

## Checking disk usage

```bash
# All filesystems at a glance
df -h

# Your own usage
du -sh ~
du -sh /data/projects/$USER

# Breakdown by user in /data
du -sh /data/projects/*

# What's using space in /mnt/cogsci
du -sh /mnt/cogsci/*
```

---

## Permissions

When adding a new dataset or model weights to a shared location, make sure it's readable by everyone in the lab:

```bash
chmod -R 755 /mnt/cogsci/datasets/my-dataset
chgrp -R khoslalab /mnt/cogsci/datasets/my-dataset
```
---

