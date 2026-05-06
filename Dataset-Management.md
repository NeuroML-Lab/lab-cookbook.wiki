# Dataset Management

A few simple conventions here go a long way toward keeping shared storage organized and avoiding duplicated 500 GiB downloads. Please take a few minutes to read this before adding any new datasets.

---

## Where datasets live

All shared datasets belong on `/mnt/cogsci` -- not in anyone's personal `/data` folder. This way there's one canonical copy that everyone can use.

| Type | Location |
|---|---|
| Any shared dataset (public or lab-collected) | `/mnt/cogsci/datasets/` |
| Common pretrained model weights | `/mnt/cogsci/model-weights/` |
| Active training (fast reads) | Stage to `/scratch/$USER/` first |
| Completed project archives | `/mnt/cogsci/archives/<username>/` |

> **Before downloading anything**, check `/mnt/cogsci/datasets/` and `/mnt/cogsci/model-weights/` first -- chances are it's already there. 

---

## Set permissions after adding data

After adding a new dataset or model weights, make sure the rest of the lab can read it:

```bash
chmod -R 755 /mnt/cogsci/datasets/my-dataset
chgrp -R khoslalab /mnt/cogsci/datasets/my-dataset
```
---

## Archiving completed projects

When a project wraps up, archive it to `/mnt/cogsci/archives/` to free up space on `/data`:

```bash
# Compress your project
tar -czvf my-project.tar.gz /data/projects/$USER/my-project/

# Move to your archive folder
mkdir -p /mnt/cogsci/archives/$USER
mv my-project.tar.gz /mnt/cogsci/archives/$USER/

# Verify it before deleting the original
tar -tzvf /mnt/cogsci/archives/$USER/my-project.tar.gz | head

# Then remove the original
rm -rf /data/projects/$USER/my-project/
```

---

## Deleting shared data

Please don't delete anything in `/mnt/cogsci/datasets/` or `/mnt/cogsci/model-weights/` without checking with users first — other people may be relying on it. You're free to manage and clean up your own stuff in `/data/projects/<username>/` as you see fit.

---
