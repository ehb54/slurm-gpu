# slurm-gpu

GPU jobs through Slurm on demeler9 (3 x Tesla V100S). GPUs are a Slurm *generic resource* (GRES) on node0;
there is no separate GPU partition, jobs go to the default `batch` partition with `--gres=gpu:N`.

Set up again and tested 2026-11-30.
The 2021 text described a one-node setup (node `localhost`, slurmdbd, cgroups). Those settings were
gone by October 2022, before the cluster became two nodes (node0 = this host, node1 = a compute host).
Do **not** copy the old conf files over /etc/slurm; only the lines below are needed.

Slurm does not see GPU jobs started outside it, so a
GPU job can land on a busy card and run out of GPU memory; check `nvidia-smi` first.

## verify
 - regular job, one cpu core
```
srun -n1 hostname
```
 - gpu job, one gpu one cpu core. Slurm binds the job to its gpu by setting CUDA_VISIBLE_DEVICES
   (nvidia-smi still lists all gpus, no cgroup device limits are used)
```
srun --gres=gpu:1 -n1 bash -c 'echo gpu=$CUDA_VISIBLE_DEVICES; nvidia-smi -L'
```
 - node should show the gres
```
sinfo -N -o "%N %T %G"
```
 - `--gres` can go on the command line or in `#SBATCH` lines. There must be no `SBATCH_GRES` in the environment: it overrides the
   `#SBATCH` line. `/etc/profile.d/slurm.sh` used to export `SBATCH_GRES=gpu:0`, which silently removed the gpu from such jobs;
   it was removed on 2026-11-30. Shells and services started before that still have it (`echo $SBATCH_GRES`): log in again or restart them.
 - a job without `--gres` has CUDA_VISIBLE_DEVICES unset, so CUDA would see all three cards: always request the gpus you use
 - `--mem` up to 439G is accepted (RealMemory=450000 is in MB; 450G is refused)

Tested on 2026-11-30 with trivial jobs: plain srun and sbatch (8 and 128 tasks); srun and sbatch (command line and `#SBATCH`) with 1 gpu, 2 gpus
(by type), 4 or 10 cpus, `--gpus=1`, `--mem` with and without a gpu, `--mem-per-cpu` with and without a gpu;
three 1-gpu jobs at once with a fourth queued; 4 gpus refused. Each of these got the expected CUDA_VISIBLE_DEVICES.
No GPU computation and no production application job was run.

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
sbatch --gres=gpu:1 gpu-test.slurm
```

## interactive job
 - interactive session (i.e. a regular linux command line), 1 gpu, 4 cpu cores for 0 hours and 10 minutes:
```
$ env PS1="slurm $ " srun --pty --gres=gpu:1 -n 4 -t 00:10:00 bash
```
 You will get a ```slurm $``` prompt which will let you know you are running under slurm.
 - be sure to exit when you are done to free the resources.
## how it is set up

### slurm.conf, /etc/slurm/slurm.conf on this host
Two lines, both on the controller (node0). The node line is the existing two-node line with `Gres=` added;
keep the other fields as they are.
```
GresTypes=gpu
NodeName=node0 NodeAddr=<node0 address> NodeHostname=<node0 name> Weight=1 Procs=128 RealMemory=450000 Gres=gpu:tesla:3 State=UNKNOWN
```
 - RealMemory (MB) is set below the physical memory so that `--mem` requests work (the default is 1 MB, which refuses any `--mem`).
   Memory is not tracked or enforced (SelectTypeParameters=CR_Core): several large `--mem` jobs can run at once.
 - node1 has no gpus and needs no gres line. If slurm.conf differs between the nodes, `DebugFlags=NO_CONF_HASH` hides the mismatch.

### gres.conf, /etc/slurm/gres.conf on this host
The node name must match slurm.conf (the 2021 file has `localhost`, from the one-node setup).
```
NodeName=node0 Name=gpu Type=tesla File=/dev/nvidia[0-2]
```

### slurmd must not depend on the NVIDIA driver
If `/dev/nvidia0..2` do not exist when slurmd starts (a kernel without the driver built, for example), slurmd waits
20 s and exits with "can't stat gres.conf file", and then **no** jobs run on node0, gpu or not. The driver is installed from the
.run file without DKMS, so this can happen after any kernel update. A drop-in creates the device nodes
(so slurmd starts and non-gpu jobs run; gpu jobs will fail until the driver is back). It ran cleanly with the
devices present; the mknod branch has not been exercised:
```
# /etc/systemd/system/slurmd.service.d/nvidia-devices.conf
[Service]
ExecStartPre=-/bin/sh -c 'for i in 0 1 2; do [ -e /dev/nvidia$$i ] || mknod -m 666 /dev/nvidia$$i c 195 $$i; done'
```

### apply
Only when no jobs are running. Back up slurm.conf and gres.conf first (`/etc/slurm/backup/`).
```
sudo systemctl daemon-reload
sudo systemctl restart slurmctld
sudo systemctl restart slurmd
```
A configuration error in either file stops slurmd or slurmctld, so check before and after:
`sinfo -N -o "%N %T %G"`. To undo, restore the two files, remove the drop-in, and restart the same two services.

### not used now
 - cgroup.conf / allowed_devices.conf (device limits, core and memory confinement), slurmdbd accounting
   (`AccountingStorageEnforce=associations` would refuse every user without an sacctmgr account, including the LIMS),
   and `--mem` limits. The old files remain in this repo for reference.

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
