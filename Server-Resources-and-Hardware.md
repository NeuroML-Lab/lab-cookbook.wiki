# Server Resources & Hardware

Here's everything you need to know about the lab's compute nodes -- what's in them, how to check what's free, and how to be a good citizen when resources are shared.

---

## Node overview

The lab has two nodes. They share the same NFS storage, so files you write there are visible from either machine.

| | `khoslalab-1.ucsd.edu` | `khoslalab-2.ucsd.edu` |
|---|---|---|
| **GPUs** | 8x NVIDIA A40 (48 GiB each) | 8x NVIDIA A40 (48 GiB each) |
| **Total GPU memory** | 384 GiB | 384 GiB |
| **Local scratch** | 3.5 TiB NVMe (`/scratch`) | 3.5 TiB NVMe (`/scratch`) |
| **Local data** | 14 TiB NVMe RAID (`/data`) | 14 TiB NVMe RAID (`/data`) |
| **Shared NFS** | `/mnt/cogsci` (65 TiB) | `/mnt/cogsci` (65 TiB) |

> `/scratch` and `/data` are exceptions -- they are local to each node and **not shared**. Everything else (`/mnt/cogsci`, home directories) is visible from both nodes.

---

## Checking GPU availability

Before launching a job, always check what's free:

```bash
# Quick overview of all 8 GPUs
nvidia-smi

# Live view — refreshes every 2 seconds
watch -n 2 nvidia-smi

# Compact summary: GPU index, memory used/total, utilization
nvidia-smi --query-gpu=index,name,memory.used,memory.total,utilization.gpu --format=csv
```

To see who's using a GPU:

```bash
# Shows processes attached to each GPU
nvidia-smi | grep -A2 "Processes"
```

---

## Checking CPU and memory

```bash
nproc        # number of CPU cores
htop         # interactive CPU + memory view
free -h      # memory summary
```

---

## Port forwarding (Jupyter, TensorBoard, etc.)

Since the nodes aren't directly accessible from your browser, you'll use SSH port forwarding to tunnel traffic to your local machine.

```bash
# On your local machine — forward local port 8888 to the node
ssh -N -f -L localhost:8888:localhost:8888 <user-name>@khoslalab-1.ucsd.edu

# Then on the node, start your service
jupyter notebook --port=8888
# or
tensorboard --logdir /data/projects/$USER/my-run/logs --port=8888
```

Open `http://localhost:8888` in your browser and you're in.
---

## Persistent sessions (please use these!)

Any process running in a plain SSH session will be killed the moment you disconnect. Always wrap long-running jobs in `screen` or `tmux`:

**screen:**

```bash
screen -S my-experiment      # start a named session
# ... launch your job ...
# Ctrl+A, then D to detach (job keeps running)

screen -ls                   # list active sessions
screen -r my-experiment      # reattach
```

**tmux:**

```bash
tmux new -s my-experiment    # start a named session
# ... launch your job ...
# Ctrl+B, then D to detach

tmux ls                      # list sessions
tmux attach -t my-experiment # reattach
```

Both work great and identical to one another.

---

## GPU etiquette

We're sharing 8 GPUs per node across the whole lab, so a little consideration goes a long way:

- **Check before you launch.** A quick `nvidia-smi` takes 2 seconds and tells you what's available.
- **Don't request more GPUs than your job needs.** If you're running a single-GPU experiment, don't grab 4.
- **Kill idle GPU processes.** A process with 0% utilization that's sitting on a GPU blocks everyone else.
- **Coordinate for big runs.** If you need all 8 GPUs for a multi-day job, give the lab a heads-up. 

---
