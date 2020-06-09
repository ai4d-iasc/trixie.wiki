Trixie is a GPU cluster consisting of 29 nodes, each with NVIDIA V100 GPU and a fast, Infiniband FDR Interconnect (is this correct)

Accessible from the research (orange) networkCurrently in testing - onboarding of projects to start in Dec 2019Hardware and OS managed by NRC-KITS with NRC DT as the application maintainerRuns CentOS 7 as the base operating systemUses Slurm for job scheduling - https://slurm.schedmd.com/Type of GPUs: NVidia Tesla V100 - https://www.nvidia.com/en-us/data-center/tesla-v100/Nodes : 36 compute nodes, 2 head nodesEach compute node consists of:4 NVidia V100 GPUs2 Intel Xeon Gold 6130 CPU clocked at 2.1GHZ16 cores / CPU for 32 cores per node192 GB memoryEach head node consists of:2 Intel Xeon Gold 6130 CPU clocked at 2.1GHZ16 cores / CPU for 32 cores per node96 GB memory1 PB of GPFS storage

# Headnode
* RAM = 
* 


# Node profile
* number of processors =
* RAM = 
* GPU = V100 with 32 GB 
* nGPU = 
local scratch size = 

# Filesystem

* /home/username
User space. Not backed up

* /project/PROGRAM/project_id
Shared space for sharing files between users within a project. Each project has a default quota of 1 TB. If additional space is needed projects can make an official request. Space is not backed up.

* /scratch/username
User controlled space for running jobs. Not backed up. Subject to [[Purge policy]]



