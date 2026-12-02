# slurm-gpu

How to use the GPUs on demeler9. GPU programs run as Slurm jobs, which give each job its own GPUs.

## how it is set up
 - 3 GPUs (Tesla V100S). A job gets 1, 2 or 3 whole GPUs, and waits in a queue until they are free.
 - GPU jobs use partition `gpu` or `gpulow`, from this host. Other jobs use `batch`, the default partition; GPU jobs and other jobs do not wait for each other.

| partition | use it for | 
| --- | --- |
| `gpu` | interactive sessions, tests, and normal jobs that will finish. Goes first. |
| `gpulow` | long or unattended work that can wait. Goes after the `gpu` jobs that are waiting. |

Both use the same three GPUs and anyone can use either.

## run a job
Create gpu-test.slurm:
```
#!/bin/bash
#SBATCH --job-name=gpu-test
#SBATCH --partition=gpu
#SBATCH --gres=gpu:1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=10
#SBATCH --time=01:00:00
#SBATCH --output=stdout.%j
#SBATCH --error=stderr.%j

echo GPU = $CUDA_VISIBLE_DEVICES
nvidia-smi
```
and submit it:
```
sbatch gpu-test.slurm
```
 - `--gres=gpu:N` is how many GPUs you want, 1 to 3. Always ask for the GPUs you use.
 - `--time` is the longest the job may run. Always set it: there is no default, and a job without one can hold a GPU for days.
 - to use low priority, write `--partition=gpulow`.

Interactive session, 1 GPU, 4 cores, 10 minutes (you get a `slurm $` prompt; type `exit` when done, it frees the GPU):
```
env PS1="slurm $ " srun -p gpu --pty --gres=gpu:1 -n 4 -t 00:10:00 bash
```

Look at the queue, stop a job, check the GPUs:
```
squeue -p gpu,gpulow
scancel <job id>
sinfo -N -o "%N %T %G"
```

## sharing the GPUs
 - Please run every GPU program through Slurm, including programs that start GPU processes themselves (CryoSPARC: see [below](#cryosparc)).
   Slurm does not see work started outside it, and gives out that GPU anyway: jobs then collide on it and run out of GPU memory.
 - A running job is never stopped to make room. A `gpu` job can wait for a `gpulow` job to end.
 - When a GPU is freed, waiting `gpu` jobs go first, then `gpulow`, each in order of submission. If `gpu` jobs keep coming, `gpulow` jobs wait.
 - For long work, use short jobs in `gpulow` that save their state, stop by themselves before their limit and submit the next one:
   others get a turn in between. `--dependency=singleton` (one job at a time with the same name) and `--signal=B:USR1@300` (a warning 5 minutes
   before the limit) help. Stop the chain when you are done, it keeps submitting itself.

## if something goes wrong
 - the job is refused: it needs `-p gpu` or `-p gpulow`, and at most 3 GPUs. `--mem` can be up to 439G.
 - the job runs but has no GPU: `echo $SBATCH_GRES` must print nothing. If it prints something, log out and in again. It overrides the `#SBATCH --gres` line.
 - the job waits, reason `(Resources)` or `(Priority)`: it is waiting for a GPU or for the jobs ahead of it.
 - the program sees other GPUs: `nvidia-smi` lists all three, also inside a job. Yours are in `CUDA_VISIBLE_DEVICES`, and the program
   should use the devices numbered from 0.

## cryosparc
Choose the lane `slurm-gpu` when you queue a job. CryoSPARC then submits it to the `gpu` partition (jobs without a GPU go to `batch`). Jobs in other lanes
do not go through Slurm: please do not use them for GPU jobs.
 - Your job is in `squeue` under the CryoSPARC user, with its project and job number as name. While it waits, CryoSPARC shows it as launched.
 - A job can run 1 day. If it needs more (or if you know it needs less), set `time_limit` in the queue dialog, for example `3-00:00:00` or `02:00:00`.
   At its limit Slurm stops the job.
 - To stop a job, kill it in CryoSPARC. A waiting job that is cancelled with `scancel` stays launched in CryoSPARC until you kill it there.
 - If a job stops without an explanation, look at `job.log.slurm` in its directory, for example for a reached time limit.

## software
| Module Name | Prerequisites | Description | 
|  ---  | --- | --- |
| gromacs/2020.5 | - | thread-MPI support; command : gmx|
| gromacs/2020.5-double | mpi/mpich-x86_64 | double precision; not supports GPU; command : gmx_mpi_d | 
| gromacs/2020.5-mpi | mpi/mpich-x86_64 | MPI support; command : gmx_mpi |
| gromacs/2020.5-plumed | mpi/mpich-x86_64; plumed/2.7.0 | Coupled with PLUMED for enhanced-sampling; command : gmx_mpi |
| lammps/double | mpi/mpich-x86_64 | version 2020; double precision; command : lmp|
| lammps/single | mpi/mpich-x86_64 | version 2020; single precision; command : lmp|
| namd/2.14 | mpi/mpich-x86_64 | command : namd2|
| namd/3.0 | mpi/mpich-x86_64 | command : namd3|

Some libraries are missing (checked with ldd only, nothing was run), so these may not start:
 - gromacs/2020.5: libcufft.so.10
 - gromacs/2020.5-mpi: libcufft.so.10, libmpi.so.12
 - gromacs/2020.5-plumed: libcufft.so.10, libmpi.so.12, libmpicxx.so.12
 - gromacs/2020.5-double: libmpi.so.12
 - lammps/double, lammps/single: libmpi.so.12, libmpicxx.so.12

namd/2.14 and namd/3.0 have all their libraries.

# For administrators
Everything below is about the setup, the configuration files and how it was tested. Users do not need it.

## configuration
Do **not** copy the old conf files of this repository over /etc/slurm (see [history](#history)); only the lines below are needed.

### slurm.conf, /etc/slurm/slurm.conf on the controller (node0)
`gpunode` is a second Slurm node on the same machine; it is a name for Slurm only. It has the address of node0, its own port
(not 6819, which slurmdbd uses) and its own slurmd. The scheduler plans waiting jobs per node, so a separate node keeps LIMS and gpu
jobs from holding each other up. Cores are counted but not pinned, and gpunode shares node0's cores; memory is not tracked.
```
GresTypes=gpu
NodeName=node0 NodeAddr=<address> NodeHostname=<hostname> Weight=1 Procs=128 RealMemory=450000 State=UNKNOWN
NodeName=gpunode NodeAddr=<address> NodeHostname=gpunode Port=6830 Weight=1 Procs=128 RealMemory=450000 Gres=gpu:tesla:3 State=UNKNOWN
PartitionName=batch Nodes=node[0-1] Default=YES MaxTime=INFINITE State=UP
PartitionName=gpu Nodes=gpunode Default=NO MaxTime=INFINITE State=UP PriorityTier=2 AllocNodes=<submit host>
PartitionName=gpulow Nodes=gpunode Default=NO MaxTime=INFINITE State=UP PriorityTier=1 AllocNodes=<submit host>
```
 - GPUs are a Slurm *generic resource* (GRES). Slurm binds a job to its GPUs by setting CUDA_VISIBLE_DEVICES; no cgroup device limits are used.
   A job without `--gres` has it unset, so CUDA would see all three cards. A GPU request without `-p gpu` or `-p gpulow` goes to `batch` and is
   refused: node0 has no GPUs.
 - `RealMemory` (MB) is below the physical memory so `--mem` works (the default of 1 MB refuses any `--mem`; 450G is refused, since 450000 is in MB).
 - `AllocNodes` limits the GPU partitions to jobs submitted from this host (the name the controller records for it); other
   hosts of the cluster get "Access/permission denied". Adding a submission host means adding its name. `scontrol reconfigure` applies it.
 - list the batch nodes explicitly: `Nodes=ALL` would include gpunode.
 - `DebugFlags=NO_CONF_HASH` hides differences between the nodes' slurm.conf files.
 - `sched/backfill` with `priority/basic`, no preemption. `PriorityTier` is what puts `gpu` before `gpulow`. Backfill can start a short job with a
   time limit earlier, on a GPU that the jobs ahead of it cannot use yet, if that does not delay them (not tested here).

### gres.conf, /etc/slurm/gres.conf and /etc/slurm-gpu/gres.conf
```
NodeName=gpunode Name=gpu Type=tesla File=/dev/nvidia[0-2]
```

### gpunode's slurmd
 - /etc/slurm-gpu/slurm.conf: same as /etc/slurm/slurm.conf, with its own `SlurmdSpoolDir`, `SlurmdPidFile` and `SlurmdLogFile`
 - systemd unit slurmd-gpu.service: runs `slurmd -N gpunode` with `SLURM_CONF=/etc/slurm-gpu/slurm.conf`, after creating any
   missing `/dev/nvidia0..2` (mknod, major 195). Without the device files gpunode's slurmd exits; node0's keeps running (tested in a container).
   Change both slurm.conf files, or neither.
 - `/etc/profile.d/slurm.sh` must not export `SBATCH_GRES=gpu:0`, which silently removed the GPU from `#SBATCH --gres` jobs. It was removed;
   shells and services started before that still have it, and must be restarted.

### apply a change
Only when no jobs are running. Stop any chain that resubmits itself first (see [sharing the GPUs](#sharing-the-gpus)).
Back up the files (`/etc/slurm/backup/`), then
`sudo systemctl restart slurmctld slurmd slurmd-gpu` and check `sinfo -N -o "%N %P %T %G"`.
Config errors stop the daemons, so check that the three are active. To undo, restore the files and restart again. Then check that jobs work:
```
srun -n1 hostname
srun -p gpu --gres=gpu:1 -n1 bash -c 'echo gpu=$CUDA_VISIBLE_DEVICES; nvidia-smi -L'
sinfo -N -o "%N %T %G"
```

### after a reboot
Slurm can show the jobs that were running as still running, and hold their cards and cores. `sudo systemctl restart slurmd slurmd-gpu`, half a minute
or more after the boot, makes it notice. Jobs then start again from the beginning about 2 minutes later, also in `batch`; those submitted with
`--no-requeue` end as NODE_FAIL. Without the restart it can take about half an hour. Waiting jobs stay in the queue.

### not used now
 - cgroup.conf / allowed_devices.conf (device limits, core and memory confinement) and slurmdbd accounting
   (`AccountingStorageEnforce=associations` would refuse every user without an sacctmgr account, including the LIMS).
   The old files remain in this repo for reference.
 - not usable now, removed from the software table: openmm/7.5.0, python/anaconda3 (there is python/miniforge3), amber/20 (module present, but
   /opt/amber/amber20 is gone)

### possible improvements
 - bind GPUs to the CPU cores near them (gpu0: cores 32-47, gpu1: 112-127, gpu2: 64-79 by `nvidia-smi topo -m`), see [here](https://github.com/dholt/slurm-gpu)
 - limit GPU jobs to their devices with cgroups (ConstrainDevices), needs the batch jobs' limits reviewed first

## connect cryosparc
Connected as a *cluster lane*, CryoSPARC submits each job with `sbatch` and Slurm gives the job its cards. Do this as the user that owns the CryoSPARC
installation, on this host. Written from the CryoSPARC [cluster](https://guide.cryosparc.com/setup-configuration-and-management/how-to-download-install-and-configure/downloading-and-installing-cryosparc)
and [script](https://guide.cryosparc.com/setup-configuration-and-management/how-to-download-install-and-configure/cryosparc-cluster-integration-script-examples)
documentation and checked against the code of the installed version (v5 has other commands for removing a worker). On this host the lane `slurm-gpu` is
connected and the old worker lane is removed, so every CryoSPARC job goes through Slurm.

 1. A CryoSPARC started before 2026-12 may still have `SBATCH_GRES=gpu:0` in its environment, which silently removes the GPU from its jobs (they
    then use cards 0 to N-1, whoever has them). The `env -u SBATCH_GRES` below removes it, so no restart is needed for it.
 2. Make a new directory with two files (`cryosparcm cluster example slurm` writes templates to compare with). cluster_info.json, with
    the real path of the worker. Add the worker's `cache_path` (and `cache_quota_mb`, `cache_reserve_mb`), see `cryosparcm cli "get_scheduler_targets()"`:
    on a lane without it, jobs with SSD caching on fail. Two lanes can share the directory:
```
{
    "name": "slurm-gpu",
    "worker_bin_path": "/path/to/cryosparc_worker/bin/cryosparcw",
    "send_cmd_tpl": "{{ command }}",
    "qsub_cmd_tpl": "/usr/bin/env -u SBATCH_GRES /usr/bin/sbatch {{ script_path_abs }}",
    "qstat_cmd_tpl": "/usr/bin/squeue -j {{ cluster_job_id }}",
    "qdel_cmd_tpl": "/usr/bin/scancel {{ cluster_job_id }}",
    "qinfo_cmd_tpl": "/usr/bin/sinfo -p gpu"
}
```
and cluster_script.sh:
```
#!/usr/bin/env bash
#SBATCH --job-name=cryosparc_{{ project_uid }}_{{ job_uid }}
{%- if num_gpu|int > 0 %}
#SBATCH --partition=gpu
#SBATCH --gres=gpu:{{ num_gpu }}
{%- else %}
#SBATCH --partition=batch
#SBATCH --nodelist=node0
{%- endif %}
#SBATCH --ntasks=1
#SBATCH --no-requeue
#SBATCH --cpus-per-task={{ num_cpu }}
#SBATCH --time={{ time_limit | default("1-00:00:00", true) }}
#SBATCH --output={{ job_log_path_abs }}.slurm

{{ run_cmd }}
```
 3. In that directory, run `cryosparcm cluster connect`. The lane `slurm-gpu` appears in the queue dialog. Connecting again with the same
    name updates the lane.
 4. `cryosparcm cluster validate slurm-gpu --projects_dir <directory>` (writable by the CryoSPARC user) submits two 5-second jobs without a GPU and cancels
    the second. It can warn about unexpected output only because it looks before the first has ended: test_cluster_qsub.txt should end with
    `Validation success!`. `cryosparcm cluster remove slurm-gpu` removes the lane again.
 5. Test with a small job: while it runs, `squeue -o "%i %P %j %b %T %R"` should show it with `gpu:1` (or the number of cards it asked for).
 6. When the lane works and nothing is queued or runs on the old one, remove the old worker's lane, or its jobs will still run outside Slurm.
    Keep the output of the first two commands, they are needed to connect the worker again. Removing the lane also removes its worker and takes
    the lane off each user's list of allowed lanes; removing only the worker (`remove_scheduler_target_node`) would leave the lane in the queue
    dialog with nothing to run its jobs:
```
cryosparcm cli "get_scheduler_lanes()"
cryosparcm cli "get_scheduler_targets()"
cryosparcm cli "remove_scheduler_lane('<lane>')"
```

 - CryoSPARC uses devices 0 to N-1 of the cards Slurm gives it. The script must not set CUDA_VISIBLE_DEVICES or look for free cards itself.
 - Jobs with more than 3 GPUs are refused. Memory is not tracked, so the script has no `--mem`.
 - Jobs without a GPU go to `batch`, so they do not wait for GPU jobs. They share its cores with the LIMS jobs, like any other `batch` job.
   `--nodelist=node0` keeps them on this host, where CryoSPARC is installed.
 - `--no-requeue`: without it, Slurm runs the job again from the start after a reboot.
 - Cancelling, or reaching the limit, ends the processes of the job. A program that moves itself to another process group is not ended, and Slurm
   gives its card to the next job: if a card stays in use after a cancelled job (`nvidia-smi`), end that process by hand.

## tests
 - Trivial jobs, after `gpunode` was split off: `batch` srun with 8 and 128 tasks and sbatch with 8; in `gpu` 1 and 2 gpus, 3 gpus
   (typed, with `--gres` and with `--gpus`); `gpulow` with 10 cores and 24G; a gpu request without `-p` and a 4-gpu request refused; an srun step
   inside a gpu batch job; and with three gpu jobs running and a fourth waiting, an 8-task `batch` job started at once.
   Each gpu job got the expected CUDA_VISIBLE_DEVICES.
 - The layout was migrated and tested in a container with the same Slurm version (LIMS jobs up to 128 tasks, gpu jobs while LIMS jobs
   wait, missing `/dev/nvidia*`).
 - Real GPU work (neural network training in `gpulow`, one GPU per job): each job got the expected card; a job submitted to `gpu` while all
   three cards were busy started as soon as one was released, before the `gpulow` job waiting for the same card; a job that ended by
   itself and submitted the next one continued in that one.
 - CryoSPARC lane on this host: connected, the existing lane unchanged, `cluster validate`: a job without a GPU ran in `batch` on node0, and a
   waiting one was cancelled from CryoSPARC. A real job with 1 GPU ran on the card Slurm gave it, and no CryoSPARC process used a card outside Slurm.
   Removing the old lane left the running job and a queued one on `slurm-gpu` as they were.
 - CryoSPARC lane, with a stand-in for CryoSPARC in the container, the same script except its output lines: 1, 2, 3 and no GPUs
   (4 refused), an empty and a given time limit, `SBATCH_GRES=gpu:0` in the environment, cancel, the time limit, a reboot. A job without a GPU
   started in `batch` while a GPU job waited, ran beside a 64-core `batch` job, and waited for node0 when node1 had free cores.
 - Reboot, in the container (daemons and jobs killed, then started again with a new boot time): the jobs stayed `RUNNING` until slurmd was restarted
   or registered again, then as described in [after a reboot](#after-a-reboot). Restarting only the daemons left running jobs running.
 - Not tested: a reboot of the machine itself, and a CryoSPARC job with more than 1 GPU.

## history
 - 2021: one-node setup (node `localhost`, slurmdbd, cgroups). Its settings were gone by October 2022, before the cluster became two nodes
   (node0 = this host, node1 = a compute host). The old conf files in this repository are from that time.
 - 2026-11-30: GPU jobs set up again and tested: GRES, the two partitions, `gpunode` on its own slurmd, `SBATCH_GRES` removed from
   `/etc/profile.d/slurm.sh`.
 - 2026-12-01: CryoSPARC connected as the lane `slurm-gpu`. 2026-12-02: its first GPU job ran; the old worker lane removed.
