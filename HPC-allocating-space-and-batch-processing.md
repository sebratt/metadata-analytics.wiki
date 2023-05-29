Welcome! If you've never used High Performance Computing (HPC), here are linux commands to help you manage your jobs.

**Job commands: **
https://public.confluence.arizona.edu/display/UAHPC/Running+Jobs+with+SLURM#RunningJobswithSLURM-SLURMandSystemCommands
seff Job ID

nodes-busy
elgato


https://public.confluence.arizona.edu/display/UAHPC/Running+Jobs+with+SLURM#RunningJobswithSLURM-examplerequestsNodeTypes/ExampleResourceRequests
module load R Rscript.R 

**Set specifications**
sbatch # takes job request moves it on compute node and runs behind the scenes 
piping its results back into your account. 
Creates a slurm file. You can run a lot of jobs. But you need to split up your file into an input file. 
Doing that in R studio. 

Examples: https://ua-researchcomputing-hpc.github.io/R-Examples/