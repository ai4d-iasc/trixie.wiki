Trixie use the slurm scheduler to manage jobs

<code>
#!/bin/bash
#SBATCH -J helloworld

module load conda
srun python ~/hello.py
</code>

In order for a job to run on Trixie, it must be "billed" against an approved project. Users are able to charge different projects depending on what their activity is for.

See here for the [[Project Codes]]

