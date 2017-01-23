[CCI DRP](https://secure.cci.rpi.edu/wiki/index.php/DRP_Cluster)

## Setup

```
module load cmake/3.3.2 simmetrix/simModSuite/10.0-160524 gcc/4.7.4_1 openmpi/1.8.1_1
```

## TPLS

[tpls.md](https://github.com/gahansen/Albany/wiki/drp-scripts/tpls.md)

## Trilinos

[config-trilinos.sh](https://github.com/gahansen/Albany/wiki/drp-scripts/config-trilinos.sh)

## Albany

[config-albany.sh](https://github.com/gahansen/Albany/wiki/drp-scripts/config-albany.sh)

## Job Submission

```
sbatch -t 30 -p debug -n 1 srun.sh
```

This is what srun.sh contains:

```
#!/bin/bash -x 
srun hostname -s > /tmp//hosts.$SLURM_JOB_ID
if [ "x$SLURM_NPROCS" = "x" ] 
then
  if [ "x$SLURM_NTASKS_PER_NODE" = "x" ] 
  then
    SLURM_NTASKS_PER_NODE=1
  fi
  SLURM_NPROCS=`expr $SLURM_JOB_NUM_NODES \* $SLURM_NTASKS_PER_NODE`
fi

#this is a hack to silence warnings at startup
ln -s /usr/lib64/libslurm.so.27 libslurm.so.26
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$PWD

mpirun -hostfile /tmp/hosts.$SLURM_JOB_ID -np $SLURM_NPROCS /gpfs/u/home/PGES/PGESjuha/barn/projects/Albany/build/src/AlbanyT inputT.xml
rm /tmp/hosts.$SLURM_JOB_ID
```