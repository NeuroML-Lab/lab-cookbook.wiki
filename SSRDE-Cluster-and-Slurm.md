# SSRDE Cluster & Slurm

`khoslalab-2` has been migrated to the UCSD SSRDE cluster, which uses **Slurm** to schedule jobs. This is a bit different from the free-for-all style of `khoslalab-1`. Instead of SSHing in and running things directly, you submit jobs to a queue and the scheduler allocates resources for you.

---

## Logging in

The cluster is accessed through the SSRDE login node, and **not** directly through `khoslalab-2`:

```bash
ssh <username>@ssrde.ucsd.edu
```

> You'll need to be on the UCSD network or VPN, same as the other nodes.

**Important:** The login node is a shared gateway - **don't run compute jobs directly on it.** Use it only for submitting jobs, editing scripts, and moving files. Everything computationally intensive goes through Slurm.

---

## Storage on the cluster

The lab's storage on SSRDE is mounted at `/labs/khoslalab`. Your home directory is symlinked there automatically, that is:

```
/home/<username> --> /labs/khoslalab/home/<username>
```

So your home directory works just like on `khoslalab-1`. 

## How Slurm works (the TLDR version)

Instead of running `python train.py` directly, you now write a short **job script** that describes what resources you need and what to run. You then hand it to Slurm with `sbatch`, and the scheduler queues it and runs it when resources are free.

```
You write a job script --> sbatch myscript.sh -->  Slurm queues it  -->  runs on a compute node --> output saved to a log file
```

There are two basic modes:
- **Batch jobs** (`sbatch`) - fire-and-forget scripts. This is what you'll use for training runs.
- **Interactive jobs** (`srun --pty`) - get a live shell on a compute node. Great for debugging and prototyping.

---

## Checking what's available

```bash
sinfo -o "%n %P %G %t"
```

On SSRDE, the lab's node looks like this:

```
HOSTNAMES     PARTITION  GRES             STATE
ssrde-c-k02   khosla     gpu:a40:8        idle   ← our node
ssrde-c-a01   general*   gpu:rtx6000ada:2 mix
ssrde-c-a02   general*   gpu:rtx6000ada:2 mix
ssrde-c-b01   general*   gpu:rtx6000ada:1 mix
ssrde-c-c01   general*   (null)           mix
```

Node states to know:
- `idle` - fully free, ready to go
- `mix` - some resources in use, some available
- `alloc` - fully occupied
- `drain` - offline for maintenance

---

## Interactive jobs (for debugging)

When you just want to poke around on a compute node interactively, such as running a quick test, checking your data loads, debugging a crash, use `srun --pty`:

```bash
# Request 1 GPU interactively
srun -p khosla --gres=gpu:a40:1 -c 4 --mem=32G --pty bash -i

# Your prompt will change to the compute node once resources are allocated
# Run your code as normal, then exit when done (or CTRL + D)
exit
```

One can think of this as the Slurm equivalent of `ssh`-ing into a node directly. 

---

## Batch jobs (for real training runs)

For anything longer than a quick test, one should write a job script and submit it with `sbatch`. Here's a basic template to get started:

```bash
#!/bin/bash

# Slurm job options 
#SBATCH --job-name=my-experiment
#SBATCH -p khosla                    # partition name 
#SBATCH --gres=gpu:a40:1             # number of GPUs
#SBATCH -c 8                         # CPU cores
#SBATCH --mem=64G                    # RAM
#SBATCH --time=12:00:00              # wall time limit (HH:MM:SS)
#SBATCH -o logs/slurm-%j.out         # stdout log (%j = job ID)
#SBATCH -e logs/slurm-%j.err         # stderr log
#SBATCH --mail-user=<email>@ucsd.edu # (optional) email for job status
#SBATCH --mail-type=FAIL             # email only when the job fails


# environment setup 
source ~/.bashrc
conda activate my-env
# or: source /labs/khoslalab/projects/$USER/my-project/.venv/bin/activate

# run experiment 
python train.py \
    --data /labs/khoslalab/datasets/imagenet-1k \
    --output /labs/khoslalab/projects/$USER/my-run/checkpoints
```

Submit it:

```bash
# Create the logs directory first if it doesn't exist
mkdir -p logs

sbatch my_job.sh
```

You'll get back a job ID:

```
Submitted batch job 60735877
```

Your script runs on the compute node and output is written to the log file - you don't need to stay connected.

---

## Requesting resources

### GPUs

```bash
#SBATCH --gres=gpu:a40:1   # 1 A40 GPU
#SBATCH --gres=gpu:a40:2   # 2 A40 GPUs
```

### CPUs

```bash
#SBATCH -c 8           # 8 CPU cores per task
```

A reasonable rule of thumb: **4–8 CPU cores per GPU** is typicall enough for data loading. 

### Memory

```bash
#SBATCH --mem=64G      # 64 GB RAM for the whole job
```

If you're not sure with how much resources you need, it would be reasonable to start with an overestimate, and then check actual usage after the job completes:

```bash
sacct -j <JOBID> -o JobID,JobName,State,ReqMem,MaxRSS --units=G
```

`MaxRSS` shows the peak memory used, which can now be used to tune future jobs.

### Time limits

```bash
#SBATCH --time=24:00:00   # 24 hours
#SBATCH --time=2-00:00:00 # 2 days
```

Typically, one sets this to be a bit longer than expected for the. Jobs are killed when the time limit is reached.

---

## Monitoring your jobs

```bash
# see your running and pending jobs
squeue --me

# watch it live
watch -n 10 squeue --me
```

Output columns:
- `JOBID` - unique job identifier
- `ST` - status: `R` (running), `PD` (pending), `CG` (completing)
- `TIME` - how long it's been running
- `NODELIST(REASON)` - node it's on, or why it's still pending (`Resources` = waiting for a free GPU, `Priority` = someone ahead of you in the queue)

```bash
# detailed info on a specific job
scontrol show job <JOBID>

# history of past jobs (today by default)
sacct
sacct -j <JOBID> -o JobID,JobName,AllocCPUs,NodeList,Elapsed,State
```

---

## Cancelling jobs

```bash
scancel <JOBID>              # cancel a specific job
scancel <JOBID1>,<JOBID2>    # cancel multiple
scancel -u $USER             # cancel all your jobs
```

---

## Job arrays (for hyperparameter sweeps)

If you're running the same script many times with different inputs (e.g. a hyperparameter sweep, or processing many files), job arrays let you submit all of them in one go.

### Example: sweep over learning rates

```bash
#!/bin/bash
#SBATCH --job-name=lr-sweep
#SBATCH -p khosla
#SBATCH --gres=gpu:a40:1
#SBATCH -c 4
#SBATCH --mem=32G
#SBATCH --time=06:00:00
#SBATCH -o logs/sweep-%A-%a.out   # %A = array job ID, %a = task index
#SBATCH -a 0-4                    # 5 tasks, indices 0..4

source ~/.bashrc
conda activate my-env

# map task index to a learning rate
LR_VALUES=(1e-2 1e-3 1e-4 5e-4 5e-5)
LR=${LR_VALUES[$SLURM_ARRAY_TASK_ID]}

echo "Task $SLURM_ARRAY_TASK_ID — learning rate: $LR"

python train.py \
    --lr $LR \
    --output /labs/khoslalab/projects/$USER/sweep/lr_${LR}
```

Submit with `sbatch sweep.sh`. Slurm now creates 5 jobs, each with its own `SLURM_ARRAY_TASK_ID` (0 through 4).

### Example: process a list of files

```bash
#!/bin/bash
#SBATCH --job-name=process-files
#SBATCH -p khosla
#SBATCH --gres=gpu:a40:1
#SBATCH -c 4
#SBATCH --mem=16G
#SBATCH -o logs/proc-%A-%a.out
#SBATCH -a 1-10                   # 10 tasks (1-indexed for sed)

source ~/.bashrc
conda activate my-env

INPUT_FILE=file_list.txt
NUM_LINES=$(wc -l < $INPUT_FILE)
MY_LINE_NUMS=( $(seq $SLURM_ARRAY_TASK_ID $SLURM_ARRAY_TASK_COUNT $NUM_LINES) )

for LINE_IDX in "${MY_LINE_NUMS[@]}"; do
    INPUT=$(sed "${LINE_IDX}q;d" $INPUT_FILE)
    python process.py --input $INPUT
done
```

This is great for processing many subjects/files/seeds independently, where each array task handles a chunk of the list.

---

## Checkpointing for long jobs

If your job might exceed the time limit, or you're running on a preemptable partition, save checkpoints regularly so you can resume:

```python
# In your training loop — save every N steps
if step % checkpoint_interval == 0:
    torch.save({
        'step': step,
        'model_state_dict': model.state_dict(),
        'optimizer_state_dict': optimizer.state_dict(),
        'loss': loss,
    }, f'/labs/khoslalab/projects/{os.environ["USER"]}/my-run/ckpt_step{step}.pt')
```

To resume from the latest checkpoint at job start, load it before your training loop begins.

## Automatic requeue on preemption or node failure

Jobs on shared or preemptable partitions can be interrupted mid-run, either because a higher-priority job needs the node, or because a node goes down unexpectedly. With a little setup, Slurm can automatically requeue your job so it picks up from the last checkpoint rather than starting over.

### Enabling requeue

Add these two flags to your job script:

```bash
#SBATCH --requeue           # requeue the job if it's preempted or the node fails
#SBATCH --open-mode=append  # append to the log file instead of overwriting it
```

`--requeue` tells Slurm to put the job back in the queue automatically if it gets preempted or if the node crashes. `--open-mode=append` makes sure subsequent runs append to the same log file rather than clobbering previous output, which is especially helpful for tracing what happened across restarts.

### Detecting a restart in your script

When Slurm requeues a job, it sets the environment variable `SLURM_RESTART_COUNT` to the number of times the job has been restarted (0 on the first run, 1 on the first restart, and so on). You can use this in your training script to decide whether to resume from a checkpoint:

```python
import os
import torch

restart_count = int(os.environ.get("SLURM_RESTART_COUNT", 0))
checkpoint_path = f'/labs/khoslalab/projects/{os.environ["USER"]}/my-run/ckpt_latest.pt'

if restart_count > 0 and os.path.exists(checkpoint_path):
    print(f"restarted (attempt {restart_count}) — loading checkpoint from {checkpoint_path}")
    ckpt = torch.load(checkpoint_path)
    model.load_state_dict(ckpt['model_state_dict'])
    optimizer.load_state_dict(ckpt['optimizer_state_dict'])
    start_step = ckpt['step'] + 1
else:
    print("fresh run; starting from scratch")
    start_step = 0
```

### Saving a "latest" checkpoint

Rather than saving a new file every N steps (which fills up disk quickly), keep a rolling `ckpt_latest.pt` that gets overwritten each time:

```python
CHECKPOINT_INTERVAL = 500  # save every 500 steps

if step % CHECKPOINT_INTERVAL == 0:
    ckpt = {
        'step': step,
        'model_state_dict': model.state_dict(),
        'optimizer_state_dict': optimizer.state_dict(),
        'loss': loss,
    }
    # Write to a temp file first, then rename — avoids a corrupt checkpoint
    # if the job is killed mid-write
    tmp_path = checkpoint_path + '.tmp'
    torch.save(ckpt, tmp_path)
    os.replace(tmp_path, checkpoint_path)
```

The `os.replace()` trick is important -- it is what is called an _atomic operation_ on Linux, so you won't end up with a half-written checkpoint if the job gets preempted exactly while saving.

### Full requeue-ready job script template

Here's a somewhat complete template that puts it all together:

```bash
#!/bin/bash

# Slurm job options
#SBATCH --job-name=my-experiment
#SBATCH -p khosla
#SBATCH --gres=gpu:a40:1
#SBATCH -c 8
#SBATCH --mem=64G
#SBATCH --time=24:00:00
#SBATCH --requeue
#SBATCH --open-mode=append
#SBATCH -o logs/slurm-%j.out
#SBATCH -e logs/slurm-%j.err
#SBATCH --mail-user=<email>@ucsd.edu
#SBATCH --mail-type=FAIL

# environment setup
source ~/.bashrc
conda activate my-env

echo "SLURM_RESTART_COUNT: ${SLURM_RESTART_COUNT:-0}"
echo "Job ID: $SLURM_JOB_ID — Node: $SLURMD_NODENAME"

python train.py \
    --data /labs/khoslalab/datasets/imagenet-1k \
    --output /labs/khoslalab/projects/$USER/my-run \
    --resume-from /labs/khoslalab/projects/$USER/my-run/ckpt_latest.pt
```

> **Tip:** Make your training script check for `--resume-from` at startup and skip loading if the file doesn't exist yet - that way the same script handles both fresh runs and restarts without any changes.

### Manually requeuing a job

You can also requeue a running or suspended job yourself:

```bash
scontrol requeue <JOBID>
```

This is useful if a job gets stuck on a bad node - cancel the current allocation and let Slurm reschedule it on a healthy one.

---
## Quick reference

| Command | What it does |
|---|---|
| `sinfo -o "%n %P %G %t"` | Show cluster nodes, partitions, GPUs, and state |
| `sbatch job.sh` | Submit a batch job |
| `srun -p khosla --gres=gpu:a40:1 --pty bash -i` | Start an interactive job with 1 GPU |
| `squeue --me` | Show your running/pending jobs |
| `scancel <JOBID>` | Cancel a job |
| `scontrol requeue <JOBID>` | Manually requeue a job |
| `sacct -j <JOBID>` | Show stats for a completed/running job |
| `scontrol show job <JOBID>` | Detailed job info |

---
