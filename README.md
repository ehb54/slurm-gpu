# slurm-gpu

GPU jobs through Slurm on demeler9 (3 x Tesla V100S). The GPUs are a Slurm *generic resource* (GRES) on their own Slurm node,
`gpunode`, on the same machine as node0. LIMS and other CPU jobs use partition `batch` (node0); GPU jobs use partition `gpu`
(higher priority) or `gpulow` (lower priority), with `--gres=gpu:N`, N = 1 to 3. They do not wait for each other.

Set up again and tested 2026-11-30.
The 2021 text described a one-node setup (node `localhost`, slurmdbd, cgroups). Those settings were
gone by October 2022, before the cluster became two nodes (node0 = this host, node1 = a compute host).
Do **not** copy the old conf files over /etc/slurm; only the lines below are needed.

Slurm does not see GPU work started outside it: it still gives out that card, and the job can land on a busy card and run
out of GPU memory. Please run GPU work through Slurm, including programs that start GPU processes themselves; check `nvidia-smi` first.

## verify
 - regular job, one cpu core
```
srun -n1 hostname
```
 - gpu job, one gpu one cpu core (`-p gpu` is required; `-p gpulow` gives lower priority). Slurm binds the job to its gpu by setting CUDA_VISIBLE_DEVICES
   (nvidia-smi still lists all gpus, no cgroup device limits are used)
```
srun -p gpu --gres=gpu:1 -n1 bash -c 'echo gpu=$CUDA_VISIBLE_DEVICES; nvidia-smi -L'
```
 - node should show the gres
```
sinfo -N -o "%N %T %G"
```
 - without `-p gpu` or `-p gpulow`, a gpu request goes to `batch` and is refused: node0 has no gpus
 - `--gres` can go on the command line or in `#SBATCH` lines. There must be no `SBATCH_GRES` in the environment: it overrides the
   `#SBATCH` line. `/etc/profile.d/slurm.sh` used to export `SBATCH_GRES=gpu:0`, which silently removed the gpu from such jobs;
   it was removed on 2026-11-30. Shells and services started before that still have it (`echo $SBATCH_GRES`): log in again or restart them.
 - a job without `--gres` has CUDA_VISIBLE_DEVICES unset, so CUDA would see all three cards: always request the gpus you use
 - `--mem` up to 439G is accepted (RealMemory=450000 is in MB; 450G is refused)

Tested on 2026-11-30 with trivial jobs, after the split: `batch` srun with 8 and 128 tasks and sbatch with 8; in `gpu` 1 and 2 gpus, 3 gpus
(typed, with `--gres` and with `--gpus`); `gpulow` with 10 cores and 24G; a gpu request without `-p` and a 4-gpu request refused; an srun step
inside a gpu batch job; and with three gpu jobs running and a fourth waiting, an 8-task `batch` job started at once.
Each gpu job got the expected CUDA_VISIBLE_DEVICES. The layout was also migrated and tested in a container with the same Slurm
version (LIMS jobs up to 128 tasks, gpu jobs while LIMS jobs wait, missing `/dev/nvidia*`).

Also on 2026-11-30, with real GPU work (neural network training in `gpulow`, one GPU per job): each job got the expected card;
a job submitted to `gpu` while all three cards were busy started as soon as one was released, before the `gpulow` job waiting for
the same card; a job that ended by itself and submitted the next one continued in that one. Not tested: what happens to running
jobs when the machine reboots.

## submit with slurm
 - gpu job, 1 gpu, 10 cores
   - create gpu-test.slurm containing
```
#!/bin/bash                                                                                                                                                                                                           
#SBATCH --job-name=gpu-test                                                                                                                                                                                            
#SBATCH --output=stdout.%j                                                                                                                                                                                            
#SBATCH --error=stderr.%j                                                                                                                                                                                             
#SBATCH --ntasks=1                                                                                                                                                                                                    
#SBATCH --cpus-per-task=10                                                                                                                                                                                            
#SBATCH --time=01:00:00                                                                                                                                                                                               
                                                                                                                                                                                                                      
echo Start = `date`                                                                                                                                                                                                   
echo JOB ID = $SLURM_JOB_ID                                                                                                                                                                                           
nvidia-smi                                                                                                                                                                                                            
echo Finish = `date`
```
  - submit
```
sbatch -p gpu --gres=gpu:1 gpu-test.slurm
```

## sharing the gpus
 - `gpu` jobs start before `gpulow` jobs, otherwise in order of submission. A running job is never stopped to make room, so a
   waiting job starts when a running one ends.
 - set a time limit (`-t`, `#SBATCH --time`). There is no default and no maximum: a job without one can hold a card for days.
 - for long work, use short jobs that stop by themselves and continue from saved files. The job checks its time, ends cleanly
   before its limit and submits the next one with `sbatch`; a job that just ran goes behind everyone waiting, so others get a turn.
   Use `gpulow` for this. `--dependency=singleton` (one job at a time with the same name) and `--signal=B:USR1@300` (a warning
   5 minutes before the limit) help.
 - a chain like this keeps submitting itself: stop it (or its script) when done, and before changes to the Slurm configuration.

## interactive job
 - interactive session (i.e. a regular linux command line), 1 gpu, 4 cpu cores for 0 hours and 10 minutes:
```
$ env PS1="slurm $ " srun -p gpu --pty --gres=gpu:1 -n 4 -t 00:10:00 bash
```
 You will get a ```slurm $``` prompt which will let you know you are running under slurm.
 - be sure to exit when you are done to free the resources.
## how it is set up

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
 - RealMemory (MB) is below the physical memory so `--mem` works (the default of 1 MB refuses any `--mem`). Memory is not tracked.
 - `AllocNodes` limits the GPU partitions to jobs submitted from this host (the name the controller records for it); other
   hosts of the cluster get "Access/permission denied". Adding a submission host means adding its name. `scontrol reconfigure` applies it.
 - list the batch nodes explicitly: `Nodes=ALL` would include gpunode.
 - `DebugFlags=NO_CONF_HASH` hides differences between the nodes' slurm.conf files.

### gres.conf, /etc/slurm/gres.conf and /etc/slurm-gpu/gres.conf
```
NodeName=gpunode Name=gpu Type=tesla File=/dev/nvidia[0-2]
```

### gpunode's slurmd
 - /etc/slurm-gpu/slurm.conf: same as /etc/slurm/slurm.conf, with its own `SlurmdSpoolDir`, `SlurmdPidFile` and `SlurmdLogFile`
 - systemd unit slurmd-gpu.service: runs `slurmd -N gpunode` with `SLURM_CONF=/etc/slurm-gpu/slurm.conf`, after creating any
   missing `/dev/nvidia0..2` (mknod, major 195). Without the device files gpunode's slurmd exits; node0's keeps running (tested in a container).
   Change both slurm.conf files, or neither.

### apply a change
Only when no jobs are running. Back up the files first (`/etc/slurm/backup/`), then
`sudo systemctl restart slurmctld slurmd slurmd-gpu` and check `sinfo -N -o "%N %P %T %G"`.
Config errors stop the daemons, so check that the three are active. To undo, restore the files and restart again.

### not used now
 - cgroup.conf / allowed_devices.conf (device limits, core and memory confinement) and slurmdbd accounting
   (`AccountingStorageEnforce=associations` would refuse every user without an sacctmgr account, including the LIMS).
   The old files remain in this repo for reference.

## possible improvements
 - bind GPUs to the CPU cores near them (gpu0: cores 32-47, gpu1: 112-127, gpu2: 64-79 by `nvidia-smi topo -m`), see [here](https://github.com/dholt/slurm-gpu)
 - limit GPU jobs to their devices with cgroups (ConstrainDevices), needs the batch jobs' limits reviewed first

# Software List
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

Checked 2026-11-30 with ldd only, nothing was run:
 - not usable now, removed from the table: openmm/7.5.0, python/anaconda3 (there is python/miniforge3), amber/20 (module present, but /opt/amber/amber20 is gone)
 - unresolved libraries
   - gromacs/2020.5: libcufft.so.10
   - gromacs/2020.5-mpi: libcufft.so.10, libmpi.so.12
   - gromacs/2020.5-plumed: libcufft.so.10, libmpi.so.12, libmpicxx.so.12
   - gromacs/2020.5-double: libmpi.so.12
   - lammps/double, lammps/single: libmpi.so.12, libmpicxx.so.12
 - all libraries resolve: namd/2.14, namd/3.0
