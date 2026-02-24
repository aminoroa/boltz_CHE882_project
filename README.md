Introduction
Boltz-2 was first set up based on the official GitHub repository:
https://github.com/jwohlwend/boltz/blob/main/README.md?plain=1
This repository provides the installation instructions, inference workflow, and required dependencies for running the Boltz-2 biomolecular interaction prediction model.
Input Preparation
Input files for eight different proteins were prepared as individual .yaml configuration files.
All input files were organized in the following directory:
~/boltz_inputs
The directory contains eight separate YAML files, each corresponding to one protein target.
Job Submission on HPCC
Inference was executed on the High Performance Computing Cluster (HPCC).
A SLURM job script named:
boltz2_protein.sb
was submitted to the cluster to run Boltz-2 on the prepared input directory.
# boltz_CHE882_project
