Boltz on MSU HPCC – Starter Package
================================

This folder contains:
- inputs/*.yaml  : one YAML per protein sequence (chain id A)
- proteins_of_interest.fasta : same sequences in FASTA (optional)
- run_boltz_all.sb  : SLURM script to run ALL inputs in one job
- run_boltz_array.sb: SLURM job array script (one protein per job)

Quick use on HPCC (from a development node like dev-intel18):
1) Copy this whole folder to your HPCC working directory (e.g., /mnt/scratch/$USER/boltz_course)
2) Create and activate a conda env, then install boltz:
   module purge
   module load Miniforge3
   conda create -n boltz python=3.11 -y
   conda activate boltz
   pip install 'boltz[cuda]' -U

3) Submit a job:
   sbatch run_boltz_all.sb
   # or
   sbatch run_boltz_array.sb

Outputs will appear under outputs/predictions/<input_name>/*.pdb
