# Server Resources & Hardware

This page describes the lab's compute nodes, GPU specs, and how to check resource availability before starting a job.

---

## Nodes

| Hostname | CPUs | RAM | GPUs | OS |
|---|---|---|---|---|
| `khoslalab-1.ucsd.edu` | TBD | TBD | 8 × NVIDIA A40 (48 GB each) | Ubuntu/Debian |
| `khoslalab-2.ucsd.edu` | TBD | TBD | 8 × NVIDIA A40 (48 GB each) | Ubuntu/Debian |

> Fill in CPU and RAM specs by running `lscpu` and `free -h` on each node.

Both nodes are independent — jobs running on node 1 do not affect node 2 and vice versa. They share the NFS mount at `/mnt/cogsci` and have separate local `/scratch` and `/data` volumes.

---

## GPU specs — NVIDIA A40

| Property | Value |
|---|---|
| VRAM | 48 GB GDDR6 |
| Architecture | Ampere |
| CUDA Compute Capability | 8.6 |
| NVLink | No (PCIe only between GPUs on same node) |
| Tensor Cores | Yes (3rd gen) |

Each node has **8 A40s**, giving 384 GB of total GPU memory per node.

---

## Checking GPU availability

Before launching a job, always check what's free:

```bash
# Quick overview of all GPUs — usage, memory, processes
nvidia-smi

# More compact view showing per-GPU memory and utilisation
nvidia-smi --query-gpu=index,name,memory.used,memory.free,utilization.gpu --format=csv

# See which users are currently using GPUs
nvidia-smi pmon -c 1
```
I personally prefer using `nvitop` to see GPU utilization, just because the UI is significantly better than `nvidia-smi` and is dynamic! This can be installed as a python package ([instructions here])(https://github.com/XuehaiPan/nvitop).

> **Lab etiquette:** If someone else is using a GPU, please do not start a job on it without checking with them first. 

---

## CPU and memory

```bash
# CPU count and architecture
lscpu | grep -E "^CPU\(s\)|Model name|Thread|Socket"

# Available RAM
free -h

# Current CPU and memory usage by user
top -b -n1 | head -20
htop   # if installed
```

---

## Checking disk space

```bash
# All mounted filesystems
df -hT | grep -v tmpfs

# Usage of a specific directory
du -sh /data/*
du -sh /scratch/*
```

See [Filesystems & Storage](Filesystems-and-Storage) for a full description of each mount point.

---

## Port forwarding

If you run a service on a server (Jupyter notebook, TensorBoard, etc.) and want to access it from your local browser:

```bash
# On your local machine — forward remote port 8888 to local port 8888
ssh -L 8888:localhost:8888 <your-username>@khoslalab-1.ucsd.edu

# Then open http://localhost:8888 in your browser
```

For TensorBoard:
```bash
# On the server — launch TensorBoard on a specific port
tensorboard --logdir=./runs --port=6006

# On your local machine — forward that port
ssh -L 6006:localhost:6006 <your-username>@khoslalab-1.ucsd.edu
```
---

## Node status and uptime

```bash
# System uptime and load average
uptime

# Who is logged in and what they're running
w

# Recent system messages (useful for diagnosing hardware issues)
dmesg | tail -50
journalctl -xe | tail -50
```

Please contact **chkapoor@ucsd.edu** if you notice a node is down or behaving unexpectedly.
