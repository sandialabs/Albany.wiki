[CCI DRP](https://secure.cci.rpi.edu/wiki/index.php/DRP_Cluster)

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
mpirun -hostfile /tmp/hosts.$SLURM_JOB_ID -np $SLURM_NPROCS /gpfs/u/home/PGES/PGESjuha/barn/projects/Albany/build/src/AlbanyT inputT.xml
rm /tmp/hosts.$SLURM_JOB_ID
```