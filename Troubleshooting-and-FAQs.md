# Troubleshooting & FAQs

Something not working? Check here first -- most issues should have a quick fix. If you've tried these and you're still stuck, please let me know.

---

## SSH issues

### "Connection refused" or timing out

- **Are you on the UCSD network?** Both nodes require it. If you're off-campus, connect to the [UCSD VPN](https://blink.ucsd.edu/technology/network/vpn/index.html) first.
- **Try the other node** — one may be rebooting or under maintenance.
- Double-check your SSH config: `cat ~/.ssh/config` — make sure the hostname is `khoslalab-1.ucsd.edu` or `khoslalab-2.ucsd.edu`.

### "Permission denied (publickey)"

- Try specifying the key explicitly: `ssh -i ~/.ssh/id_ed25519 <user>@khoslalab-1.ucsd.edu`
- Check that your key permissions are correct (SSH is strict about this):
  ```bash
  chmod 700 ~/.ssh
  chmod 600 ~/.ssh/id_ed25519
  chmod 644 ~/.ssh/id_ed25519.pub
  ```

### "Host key verification failed"

This usually happens after a server reinstall — the stored host key is stale. Fix it with:

```bash
ssh-keygen -R khoslalab-1.ucsd.edu
```

Then reconnect and accept the new key.

---

## GPU issues

### `torch.cuda.is_available()` returns `False`

1. Confirm you're actually on a lab node, not your local machine.
2. Run `nvidia-smi` — if that fails too, the driver may be down. 
3. Check that your PyTorch build matches the CUDA version on the node:
   ```bash
   python -c "import torch; print(torch.version.cuda)"
   nvidia-smi  # CUDA version shown top-right
   ```
4. Reinstall PyTorch with the correct CUDA flag -- see [Software & Environments](Software-and-Environments).

### All GPUs look busy

Check what's running on them:

```bash
nvidia-smi
# Look at the "Processes" section for PIDs and users
ps -u <username>   # see what a specific user is running
```

If a process looks idle (0% utilization but holding a GPU), try reaching out to that user. If they're unresponsive, email or slack me.

### `CUDA out of memory`

- Reduce your batch size — the most common fix.
- Check for other processes using the same GPU: `nvidia-smi`.
- If running interactively, `torch.cuda.empty_cache()` between runs can help.
- Consider spreading across multiple GPUs with `DataParallel` or `DistributedDataParallel`.

---

## Disk issues

### "No space left on device" on `/home` or `/`

Your home directory or the OS disk is full. Check what's using space:

```bash
du -sh ~
df -h /
```

Common culprits:
- **Conda envs** in `~/miniconda3/envs/` -- move large ones to `/data/projects/$USER/envs/`
- **Checkpoints accidentally saved to `~`** -- move to `/data`
- **pip cache:** `pip cache purge`
- **conda cache:** `conda clean --all`

### `/mnt/cogsci` is full

The NFS share is at 99% capacity :(  

### `/scratch` is full

Scratch fills up when people forget to clean up after jobs. Remove your old temp files:

```bash
du -sh /scratch/$USER/*   # see what you have
rm -rf /scratch/$USER/old-job/
```

---

## Job / process issues

### My job died when I disconnected

You ran it without `screen` or `tmux`. Wrap all long-running jobs going forward:

```bash
screen -S my-job
# start your job
# Ctrl+A, D to detach safely
screen -r my-job  # reattach later
```

See [Server Resources & Hardware](Server-Resources-and-Hardware#persistent-sessions-please-use-these) for details.

### A GPU process crashed but it's still showing in `nvidia-smi`

Kill the zombie process:

```bash
# Get the PID from nvidia-smi output
nvidia-smi

# Kill it
kill -9 <PID>
```

### `conda: command not found` after login

Your shell didn't source the conda init. Run:

```bash
source ~/.bashrc
```

If that doesn't fix it, add this to the bottom of your `~/.bashrc` manually:

```bash
export PATH="$HOME/miniconda3/bin:$PATH"
```

---

## NFS / `/mnt/cogsci` issues

### "Stale file handle" errors

The NFS mount lost its connection. Commands may hang or throw this error. It usually resolves on its own within a few minutes. 

### Reads from `/mnt/cogsci` are very slow

This is expected -- NFS has higher latency than local disk. For training jobs, always stage data to `/scratch` first. See [Dataset Management](Dataset-Management#staging-datasets-for-fast-training).

---

## Git / GitHub issues

### `ssh: connect to host github.com port 22: Connection refused`

The server blocks outbound port 22. Make sure your `~/.ssh/config` has the UCSD proxy config set up correctly — see [Software & Environments](Software-and-Environments#step-4--set-up-the-ucsd-proxy-in-your-ssh-config).
---

## Still stuck?

Email [chkapoor@ucsd.edu](mailto:chkapoor@ucsd.edu) or slack me with:

1. Which node you're on (`khoslalab-1` or `khoslalab-2`)
2. The **exact** error message 
3. What you were trying to do
4. What you already tried

---
